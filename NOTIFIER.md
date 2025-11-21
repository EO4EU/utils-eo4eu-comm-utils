# Sending messages to the notifier component

For easily sending messages to `monitoring.notify`, you can use the monitoring comm. First, you must install `eo4eu_comm_utils` from [PyPI](https://pypi.org/project/eo4eu-comm-utils/). To use the newest functionality, you should do something like:

```sh
pip install eo4eu_comm_utils[kafka]~=1.6
```

If you don't want to use the dispatcher described in the [README](https://git.apps.eo4eu.eu/eo4eu/eo4eu-provision-handler/eo4eu-comm-utils/-/blob/main/README.md) for sending any other messages, you can do the following:

```py
from eo4eu_comm_utils.comms import Dispatcher


KAFKA_CONFIG = {
    "bootstrap.servers": "...",
    # ...
}

notifier = Dispatcher.notifier(
    kafka_config = KAFKA_CONFIG,
    component_name = "the WFE node ID of your component",
    workflow_name = "the UUID of your workflow",
    # any other keywords you put here will be placed at the top level
    # of the JSON sent to monitoring.notify
)
```

Which can then be used to send messages to `monitoring.notify`, much like a logger would:

```py
notifier.info("Start of processing")
notifier.error("Something bad happened")
notifier.success("Successfully finished processing")
notifier.critical("Failed spectacularly")
```

Generally, any component is supposed to send a `start` message when they get the message to being their work, and either a `success` message if the work was completed successfully or a `critical` message if there was a critical error that puts the entire workflow in an error state. If any component sends a `critical` message, the Notification Manager will inform the Provision Service that it should be stopped, and the user will see the workflow encountered an error. All components must send a `success` message when they finish their work, otherwise the workflow resources will not be cleaned up! Example:

```py
notifier.start("Processing started")
# ...
notifier.success("Processing finished")
```

The notifier will send messages with the appropriate form. For example:

```py
notifier.start("Start of processing")
# will send
{
    "component_name": notifier.component_name,
    "workflow_name": notifier.workflow_name,
    "level": "START",
    "description": "Start of processing",
    "verbose_description": None,
    "timestamp": "automatically generated",
    "extra": {
        "pod": "automatically filled",
    }
}
```

Or: 

```py
notifier.error("Something bad happened")
# will send
{
    "component_name": notifier.component_name,
    "workflow_name": notifier.workflow_name,
    "level": "ERROR",
    "description": "Start of processing",
    "verbose_description": None,
    "timestamp": "automatically generated",
    "extra": {
        "pod": "automatically filled",
    }
}
```

You can specify a different `verbose_description`, if you want:

```py
notifier.error(
    "Something bad happened",
    verbose_description = "Some different message"
)
# will send
{
    "component_name": notifier.component_name,
    "workflow_name": notifier.workflow_name,
    "level": "ERROR",
    "description": "Start of processing",
    "verbose_description": "Some different message",
    "timestamp": "automatically generated",
    "extra": {
        "pod": "automatically filled",
    }
}
```

Further changes to the spec will be incorporated into the library, and you likely won't have to worry about them beyond keeping the version up to date.
