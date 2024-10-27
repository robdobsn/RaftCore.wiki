# StatePublisher SysMod

## Overview
The `StatePublisher` module is responsible for handling the publication of state information from other SysMods. It supports subscriptions, dynamic updates, and efficient data transfer by using a hashing mechanism to detect changes in state that might trigger publishing. The module is highly configurable via JSON, allowing for flexible publication settings.

Any SysMod can be a publisher of state information.

### Publication Records

To do it's job of publishing state, the StatePublisher utilizes a list of PubRecord which must be intitialized from JSON configuration and each PubRecord must have a unique PubTopic. It is not possible to add PubRecords after configuration and this is by design because, in order to generate data related to a publication record, code needs to be used to define what to publish and this is needed at compile time. A SysMod with data to publish must register with the StatePublisher quoting the PubTopic under which it wants to publish its data.

For further information see [Registering a Data Source for Publishing](RegisteringAsADataSource)

## JSON Configuration

The `StatePublisher` is configured using JSON settings, which define the Publication Records containing information on the data that is published. Each publication record can also define one or more pre-subscribed interface-rate records which determines the interfaces over which publishing will be done automatically. Additonal interface-rate records may get added as external subscribers can request data using the subscription API (see below). As well as the interface to be used, each interface-rate record defines the triggers & rates that control publishing. 

See [StatePublisher Settings](RaftStatePublisherSettings)

### Example JSON Configuration for StatePublisher

In the following example the StatePublisher is set up to look for a data source called MyStatus (the msgID is the actual field used and name is the name used for the actual record - often they are the same thing but sometimes it is required to have multiple records referring to the same msgID). The `trigger` field defines when a publish event should occur - the default is "timeorchange" which means that publishing will occur when data changes and at specified time intervals ("time" and "change" are other valid options).

The `rates` array is often empty which means that publishing will only be done to subscribed clients. However, a "push" mechanism can be applied by inserting entries into the `rates` array. In the cases below interfaces called "my_ws" which is assumed to be a named WebSocket provided by the RaftWebServer and the BLEManager are specified as recipients of any data that changes.

```json
"Publish": {
    "enable": 1,
    "pubList": [
        {
            "topic": "MyStatus",
            "trigger": "timeorchange",
            "rates": [
                {
                    "if": "ws",
                    "protocol": "RICJSON",
                    "rateHz": 0.1
                },
                                {
                    "if": "BLE",
                    "protocol": "RICJSON",
                    "rateHz": 10.0
                }
            ]
        }
    ]
}
```

### StatePublisher publishing operation

Once the state change is detected, the system calls the `msgGenCB` to generate the actual data to be published. This message is then sent through the appropriate communication channel.

Here’s the flow for publishing data:
1. **Check Interface**: Before publishing, the system checks whether the specified communication channel is available for sending data.
2. **Generate Message**: The `msgGenCB` is invoked to generate the message content.
3. **Send Data**: The message is sent using the `CommsCoreIF::outboundHandleMsg` function.

### Subscription Mechanism

Subscriptions are created and updated through the `/subscription` REST API endpoint. This allows clients to dynamically subscribe to specific messages based on the publication name, interface, and rate.

- **Subscription Request**: The client sends a request to the `/subscription` endpoint with the details of the publications they want to subscribe to. The request contains:
  - `action`: The type of action to perform (only `update` is provided and this will either update an existing record or create a new one if one matching `name` doesn't exist)
  - `pubRecs`: The publication records to subscribe to, including the topic and rate of the publication.

Example Subscription Request:

```json
{
    "action": "update",
    "pubRecs": [
        {
            "topic": "devjson",
            "rateHz": 1.0
        }
    ]
}
```
