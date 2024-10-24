# StatePublisher SysMod

## Overview
The `StatePublisher` module is responsible for handling the publication of state information from other SysMods. It supports subscriptions, dynamic updates, and efficient data transfer by using a hashing mechanism to detect changes in state that might trigger publishing. The module is highly configurable via JSON, allowing for flexible publication settings.

Any SysMod can be a publisher of state information.

## JSON Configuration

The `StatePublisher` is configured using JSON settings, which define the publications, triggers, rates, and interfaces. Interfaces, such as a BLE connection, can be pre-subscribed so that publication messages are automatically sent, or, alternatively they can subscribe once connected using the subscription API (see below).

See [StatePublisher Settings](RaftStatePublisherSettings)

## Example

[Here is an example of both registering a data source and the configuration required for publishing that source](RegisteringAsADataSource)

### Subscription Mechanism

Subscriptions are created and updated through the `/subscription` REST API endpoint. This allows clients to dynamically subscribe to specific messages based on the publication name, interface, and rate.

- **Subscription Request**: The client sends a request to the `/subscription` endpoint with the details of the publications they want to subscribe to. The request contains:
  - `action`: The type of action to perform (only `update` is provided and this will either update an existing record or create a new one if one matching `name` doesn't exist)
  - `pubRecs`: The publication records to subscribe to, including the name and rate of the publication.

Example Subscription Request:

```json
{
    "action": "update",
    "pubRecs": [
        {
            "name": "devjson",
            "rateHz": 1.0
        }
    ]
}
```
