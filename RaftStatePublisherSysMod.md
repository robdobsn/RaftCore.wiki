# StatePublisher SysMod

## Overview
The `StatePublisher` module is responsible for handling the publication of state information from other SysMods. It supports subscriptions, dynamic updates, and efficient data transfer by using a hashing mechanism to detect changes in state that might trigger publishing. The module is highly configurable via JSON, allowing for flexible publication settings.

Any SysMod can be a publisher of state information.

### Publication Records

To do it's job of publishing state, the StatePublisher utilizes a list of PubRecord which must be intitialized from JSON configuration and each PubRecord must have a unique PubTopic. It is not possible to add PubRecords after configuration and this is by design because, in order to generate data related to a publication record, code needs to be used to define what to publish and this is needed at compile time. A SysMod with data to publish must register with the StatePublisher quoting the PubTopic under which it wants to publish its data.

For further information see [Registering a Data Source for Publishing](RegisteringAsADataSource)

## JSON Configuration

The `StatePublisher` is configured using JSON settings, which define the Publication Records containing information on the data that is published. Each publication record specifies the topic name and default trigger type. **Publishing now requires explicit subscription via the REST API for ALL interfaces** (including BLE and serial). Subscriptions can override the default trigger type and specify publishing rate and minimum time between messages.

See [StatePublisher Settings](RaftStatePublisherSettings)

### Example JSON Configuration for StatePublisher

In the following example the StatePublisher is set up to look for a data source called MyStatus. The `trigger` field defines when a publish event should occur - the default is "timeorchange" which means that publishing will occur when data changes and at specified time intervals ("time" and "change" are other valid options).

Note that this configuration only defines the available publication topics. **Clients must explicitly subscribe via the REST API** to receive data on any interface (including BLE, WebSocket, and serial).

```json
"Publish": {
    "enable": 1,
    "pubList": [
        {
            "topic": "MyStatus",
            "trigger": "timeorchange"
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

Subscriptions are created and updated through the `/subscription` REST API endpoint. This allows clients to dynamically subscribe to specific messages based on the publication name, interface, and rate. **All publishing now requires explicit subscription** - there are no pre-configured automatic publications.

- **Subscription Request**: The client sends a request to the `/subscription` endpoint with the details of the publications they want to subscribe to. The request contains:
  - `action`: The type of action to perform (only `update` is provided and this will either update an existing record or create a new one if one matching `topic` doesn't exist)
  - `pubRecs`: The publication records to subscribe to, including the topic, rate, and optional trigger and minimum time between messages.

Subscriptions are specific to the communication channel on which the request is made.

Example Subscription Request:

```json
{
    "action": "update",
    "pubRecs": [
        {
            "topic": "devjson",
            "rateHz": 1.0,
            "trigger": "timeorchange",
            "minTimeBetweenMs": 100
        }
    ]
}
```

**Subscription Parameters:**
- `topic` (required): Topic name to subscribe to (must match a configured publication topic)
- `rateHz` (required): Publishing rate in Hz, or 0 to disable the subscription
- `trigger` (optional): Override the default trigger type ("change", "time", "timeorchange")
- `minTimeBetweenMs` (optional): Minimum interval between messages in milliseconds

### Connection State Management

The StatePublisher includes sophisticated connection state tracking and automatic retry logic with progressive backoff:

- **ACTIVE**: Publishing normally
- **LOST**: Connection lost, attempting fast retry
- **BACKOFF_STAGE_1**: Slower retry interval (5 seconds)
- **BACKOFF_STAGE_2**: Even slower retry (30 seconds)
- **BACKOFF_STAGE_3**: Slowest retry (60 seconds)

When publishing fails, the system tracks consecutive failures and progressively backs off to reduce overhead. When the connection is restored, publishing resumes at the normal rate. This replaces the previous suppression mechanism and provides more robust handling of unreliable connections.
