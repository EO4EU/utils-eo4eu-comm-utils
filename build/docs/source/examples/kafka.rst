Kafka functionality
===================

To enable kafka support, use one of the two option when installing:

.. code-block:: bash

   pip install eo4eu-comm-utils[kafka]

   pip install eo4eu-comm-utils[full]


Consumer
--------
You must first write a handler which accepts UTF-8 encoded strings and does whatever you want with them. For a description of the kafka consumer configuration dict, refer to https://docs.confluent.io/platform/current/clients/confluent-kafka-python/html/index.html#pythonclient-configuration

.. code-block:: python

   from eo4eu_comm_utils.kafka import KafkaConsumer

   input_topic = "input"
   kafka_config = {...}
   handler = ...
   
   consumer = KafkaConsumer(
       topics = [input_topic],
       config = kafak_config,
       handler = handler,
       logger = ...  # optional user-specified logger
   )
   consumer.consume() # this will consume messages forever


Producer
--------
Producers allow you to send kafka messages to different topics. This can be done in a number of ways:

.. code-block:: python

   from eo4eu_comm_utils.kafka import KafkaProducer

   kafka_config = {...}

   producer = KafkaProducer(
       topic = "default.topic",
       config = kafka_config,
       logger = ...  # optional user-specified logger
   )
   
   # old way
   producer.set_topic("relevant.topic")
   producer.send_message(
       key = "component_name",
       msg = "something happened"
   )
   
   # new way
   producer.send_message(
       key = "component_name",
       msg = "something happened",
       topic = "relevant.topic"
   )

For a description of the kafka producer configuration dict, refer to https://docs.confluent.io/platform/current/clients/confluent-kafka-python/html/index.html#pythonclient-configuration
