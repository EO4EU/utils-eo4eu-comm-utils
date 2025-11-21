Comms and Dispatchers
=====================

The `eo4eu_comm_utils.comms` submodule allows you to define a single :class:`eo4eu_comm_utils.comms.Dispatcher` object for handling all your message sending needs. These might be logging, sending data to other components, exposing metrics and so on. The dispatcher object allows you to define groups of comms and easily send the same message to all of them. :class:`eo4eu_comm_utils.comms.Dispatcher` will work with user-defined classes, as long as they fulfill the simple :class:`eo4eu_comm_utils.comms.Comm` interface.

Dispatcher as logger
--------------------

The dispatcher may be used as a regular logger:

.. code-block:: python

   import logging
   from eo4eu_comm_utils.comms import Dispatcher, LogComm


   patch = Dispatcher.one(LogComm(logging.getLogger("main")))

   patch.debug("debug message")
   patch.info("info message")
   patch.warning("warning message")
   patch.error("error message")
   patch.critical("critical message")


If you need to send different messages to different loggers (perhaps one of them goes to an external service or something like that), you can do it as such:


.. code-block:: python

   import logging
   from eo4eu_comm_utils.comms import Dispatcher, LogComm


   patch = Dispatcher.many(
       local = LogComm(logging.getLogger("local")),
       extern = LogComm(logging.getLogger("extern")),
       everyone = ["local", "extern"]
   )

   patch.local.debug("local debug message")
   patch.local.info("local info message")

   patch.local.error("something went wrong: (long error description)")
   patch.extern.error("something went wrong")

   patch.everyone.warning("this will be sent to all loggers")


Dispatcher as producer
----------------------

You can use dispatchers to wrap kafka producers:

.. code-block:: python

   import json
   from eo4eu_comm_utils.kafka import KafkaProducer
   from eo4eu_comm_utils.comms import Dispatcher, TopicComm


   producer = KafkaProducer(...)
   kafka_key = "component_name"

   patch = Dispatcher.many(
       out_0 = TopicComm(
           producer = producer,
           topic = "output.first",
           key = kafka_key
       ),
       out_1 = TopicComm(
           producer = producer,
           topic = "output.second",
           key = kafka_key
       ),
       side = TopicComm(
           producer = producer,
           topic = "system.logs",
           key = kafka_key
       ),
       all_outputs = ["out_0", "out_1"]
   )

   patch.out_0.send(json.dumps({"preamble": "Lorem ipsum dolor..."}))
   patch.side.send(json.dumps({
       "level": "INFO",
       "content": "sent preamble to output.first"
   }))

   patch.all_outputs.send(json.dumps({"finished": True, "outputs": [...]}))
   patch.side.send(json.dumps({"level": "INFO", "content": "Finished"}))

Of course, the dispatcher can fill the roles of many loggers and many producers at the same time


Integration with the notification component
-------------------------------------------

This library makes it easy for your component to communicate with the EO4EU notification component. This done using a :class:`eo4eu_comm_utils.comms.MonitoringComm`, which is basically a modified version of a :class:`eo4eu_comm_utils.comms.TopicComm`:

.. code-block:: python

   from eo4eu_comm_utils.kafka import KafkaProducer
   from eo4eu_comm_utils.comms import Dispatcher, MonitoringComm

   
   producer = KafkaProducer(...)
   
   monitor = Dispatcher.one(MonitoringComm(
       producer = producer,
       component_name = "your components name",
       workflow_name = "the workflow name",
       # any other keywords you put here will be placed as JSON
       # fields in the message
   ))

You can then use this much like you would a logger. For example:

.. code-block:: python

   monitor.info("Info message")

Will send:

.. code-block:: json

   {
       "component_name": "your components name",
       "workflow_name": "the workflow name",
       "status": "INFO",
       "description": "Info message",
       "timestamp": "added automatically",
       "optional": {
           "pod": "added automatically",
       }
   }

Or:

.. code-block:: python

   monitor.warning(
       "Something went wrong",
       verbose_description = "Something went wrong because of this and that",
       optional = {
           "stack": ["log message 0", "log message 1"],
       }
   )

Will send:

.. code-block:: json

   {
       "component_name": "your components name",
       "workflow_name": "the workflow name",
       "status": "WARNING",
       "description": "Something went wrong",
       "verbose_description": "Something went wrong because of this and that",
       "timestamp": "added automatically",
       "optional": {
           "pod": "added automatically",
           "stack": [
               "log message 0",
               "log message 1"
           ]
       }
   }

There are also the special `start` and `success` messages, which inform the notification component of what's going on. In general, your component should send either a SUCCESS or a CRITICAL at the end of its run.

.. code-block:: python

   monitor.start("Processing started")

   try:
       do_thing()
       monitor.success("Processing finished")
   except Exception as e:
       monitor.critical("Processing failed")


The monitor can also be just one comm in a dispatcher, like so:

.. code-block:: python

   import logging
   from eo4eu_comm_utils.kafka import KafkaProducer
   from eo4eu_comm_utils.comms import Dispatcher, MonitoringComm, LogComm

   
   producer = KafkaProducer(...)
   
   patch = Dispatcher.many(
       logger = LogComm(logging.getLogger("main")),
       monitor = MonitoringComm(
           producer = producer,
           component_name = "your components name",
           workflow_name = "the workflow name",
       ),
       everyone = ["logger", "monitor"]
   )

   patch.everyone.start("Processing started")

   try:
       do_thing()
       patch.everyone.success("Processing finished")
   except Exception as e:
       patch.logger.critical(f"Processing failed: {e}")
       patch.monitor.critical("Processing failed")


Integration with Prometheus monitoring
--------------------------------------

To enable prometheus integration, install the library in one of the following ways:

.. code-block:: bash

   pip install eo4eu-comm-utils[prometheus]

   pip install eo4eu-comm-utils[full]

This will make sure the Python Prometheus client is installed (see https://prometheus.github.io/client_python/)

As it stands, this library can only handle Prometheus counters and gauges. You are expected to define an enum with all the possible metrics to be exposed. For example:

.. code-block:: python

   from enum import Enum
   from eo4eu_comm_utils.comms import Dispatcher
   from eo4eu_comm_utils.comms.prometheus import (
       Gauge,
       Counter,
       PrometheusComm
   )
   
   
   class Metric(Enum):
       UPLOAD_FAILURE
       DOWNLOAD_FAILURE
       NUM_OF_FILES
       # etc
   
   prom_comm = PrometheusComm({
       Metric.UPLOAD_FAILURE: Counter(
           "component_upload_failure",
           "failed to upload"
       ),
       Metric.DOWNLOAD_FAILURE: Counter(
           "component_download_failure",
           "failed to download"
       ),
       Metric.NUM_OF_FILES: Gauge(
           "num_of_files",
           "the number of files on disk"
       )
       # ...
   })
   
   # wrap it in a dispatcher
   patch = Dispatcher.one(prom_comm)
   
   # increment the upload failure counter
   patch.add(Metric.UPLOAD_FAILURE)
   # many times, if you want
   patch.add(Metric.DOWNLOAD_FAILURE, value = 5)
   # or multiple metrics at the same time
   patch.add(Metric.UPLOAD_FAILURE, Metric.DOWNLOAD_FAILURE)
   
   # you can use send for gauges as well. The following calls
   # the Gauge.set method with the value 3
   patch.send(Metric.NUM_OF_FILES, value = 3)

The overall comm and dispatcher API was not made with Prometheus in mind, and thus this functionality is quite limited. In the future, it may be expanded. For this reason, you may access the underlying `prometheus_client` instances like so:

.. code-block:: python

   prom_comm = patch.get_comm("default")

   num_of_files = prom_comm.get(Metric.NUM_OF_FILES)
   # do anything prometheus_client allows you to
   num_of_files.inc()
   num_of_files.dec(2)
   num_of_files.set(6)
