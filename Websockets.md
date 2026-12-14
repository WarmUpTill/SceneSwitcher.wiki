# Websockets
It is possible to use the [macro](Macros) system to communicate with remote OBS instances using version 5.0 of the obs-websockets plugin.  
Since version 28 of OBS the obs-websocket plugin is shipped with OBS itself so there is no need to install anything for this functionality.  

To receive messages the [macro](Macros) condition "Websocket" can be used.  
To send messages to other OBS instances the [macro](Macros) action "Websocket" can be used.  

## Message types

The supported message types that can be used with the "Websocket" action and condition are "Requests" and "Events".  
 * Requests (1) are sent to one specific target via the specified connection.
 * Events (2) are sent to all clients that are connected to the obs-websocket server the event is emitted from.

![RequestEvent](https://user-images.githubusercontent.com/19472752/190868973-9bbd28e4-5130-4a9d-9b7d-1ee136ac597d.png)

## Websocket condition

![WebsocketCondition](https://user-images.githubusercontent.com/19472752/186740224-38f1d111-0aef-41e0-aa1c-56c77e5088ab.PNG)

This condition type will allow you to perform actions if certain messages or patterns are received from other OBS instances.

Simply enter the desired message into the text field (1).  
If applicable check (2) to interpret the message as pattern to match incoming messages against.  

If a matching message was received the condition will return true for the interval the message was received in.  

## Websocket action

![WebsocketAction](https://user-images.githubusercontent.com/19472752/186740247-e0994824-2a5b-497d-920a-eff5417ea7da.PNG)

This action type will allow you to send messages to other OBS instances which could then trigger [macros](Macros) on the remote OBS instance.  

First select the connection you want to send the message to (1).  
For more details on how to configure connections have a look at the upcoming sections.
Next enter the message you want to send in the text field at (2).  

## Connections
### Adding new connections

A new connection can be added to a websocket request action or websocket event condition by clicking on the "Add new connection" entry in the connection selection menu.  

![AddConnection](https://user-images.githubusercontent.com/19472752/186740289-c8782b92-68c5-444f-af4d-4166f86e1213.png)

When selecting this entry a dialog will open in which you will have to enter the connection details:

![AddConnectionDialog](https://user-images.githubusercontent.com/19472752/186740360-055b39c3-8f5d-4107-959f-5de9d0a59cd7.PNG)

* Unique name for this new connection (1).
* The address to connection to (2).
* The port to connect to on the specified address (3).
* The password required to connect to the websocket server (4).
* If you would like the plugin to automatically attempt to connect on OBS startup check (5).
* If you want the plugin to automatically attempt to reconnect once the connection is lost check (6) and enter the desired time after which reconnecting should be attempted.
* Finally you can check if the entered connection details are valid by clicking on the "Test connection" button (7).  
If the status message reports "Connected and authenticated" all is well.

### Modifying existing connections

![ModifyConnection](https://user-images.githubusercontent.com/19472752/186740377-68bfaaa6-e43c-4163-929d-2c3012b7287d.png)

To modify the connection details of an existing connection simply select it in the drop down menu of a websocket action and click the marked gear symbol.  
Next click the "Properties" entry and a dialog like described above will open in which you can modify the connection's settings.  

The gear icon will also allow you to rename or remove existing connections.


## Sending messages to the scene switcher from external tools via websocket requests

The scene switcher is using the [obs-websocket protocol](https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md#callvendorrequest) to send and receive messages.  
This can also be used by external tools to send messages, which can be processed by the plugin and thus trigger macros.  

To send a message with the contents `testing` one has to create a `CallVendorRequest` type message using a `vendorName` of `AdvancedSceneSwitcher` and a `requestType` of `AdvancedSceneSwitcherMessage` and add the "message" field with the desired contents to the `requestData`.

```
{
    "d": {
        "requestData": {
            "requestData": {
                "message": "testing"
            },
            "requestType": "AdvancedSceneSwitcherMessage",
            "vendorName": "AdvancedSceneSwitcher"
        },
        "requestId": "someUniqueIdHere",
        "requestType": "CallVendorRequest"
    },
    "op": 6
}
```

### Example "Bitfocus Companion"

Below is an example configuration that can be used to send message Requests from "Bitfocus Companion" to the Advanced Scene Switcher plugin.  

| Field | Value |
| -----------  | ----------- |
| Request Type | CallVendorRequest |
| Request Data | {"requestData":{"message":"testing"},"requestType":"AdvancedSceneSwitcherMessage","vendorName":"AdvancedSceneSwitcher"} |

![Websocket](https://user-images.githubusercontent.com/19472752/189492814-8bb944aa-21ee-4cef-8033-87948f893937.PNG)

## Receiving messages from the scene switcher in external tools via websocket events

An example event emitted by the Advanced Scene Switcher containing the message "testing" would be the following:

```
{
    "d": {
        "eventData": {
            "eventData": {
                "message": "testing"
            },
            "eventType": "AdvancedSceneSwitcherEvent",
            "vendorName": "AdvancedSceneSwitcher"
        },
        "eventIntent": 512,
        "eventType": "VendorEvent"
    },
    "op": 5
}
```

## Sending OBS websocket messages (not specific to the advanced scene switcher)

You will have to construct the message body in accordance with the [OBS websocket protocol](https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md#message-types-opcodes).  
So you your message must at least include an `op` and `d` field and in most cases also the `requestId`.  
Here is an example who to send the websocket message to start a recording:  

![image](https://github.com/WarmUpTill/SceneSwitcher/assets/19472752/bb1cc3ae-04b7-4c9d-afbb-b5860919602b)

## Triggering macros and setting variables using VendorRequests

It is also possible to directly run a macro and (optionally) set variables using the `AdvancedSceneSwitcherRunMacro` vendor request:

```
{
    "op": 6,
    "d": {
        "requestType": "CallVendorRequest",
        "requestId": "request-id",
        "requestData": {
            "vendorName": "AdvancedSceneSwitcher",
            "requestType": "AdvancedSceneSwitcherRunMacro",
            "requestData": {
                "name": "Macro 3",
                "variables": [
                    {
                        "name": "My Variable",
                        "value": "Text (GDI+)"
                    }
                ]
            }
        }
    }
}
```

Optional fields of the `requestData`:
* `variables`: Variables to set before the macro runs.
* `runElseActions`: Set to `true` to run the macro's else actions instead of its actions.
* `clientRunId`: Any string you choose. It is returned in the response and in the `AdvancedSceneSwitcherMacroFinished` event, so you can match them to your request.

The response contains:
* `status`: One of `completed`, `failed`, `stopped`, `paused`, `skipped` or `startedInParallel`.
* `runId`: A unique ID of this run.
* `clientRunId`: Only if it was set in the request.

```
{
    "status": "completed",
    "runId": 42,
    "clientRunId": "my-run-1"
}
```

To just modify the value of variables you can use the `AdvancedSceneSwitcherSetVariables` vendor request:

```
{
    "op": 6,
    "d": {
        "requestType": "CallVendorRequest",
        "requestId": "request-id",
        "requestData": {
            "vendorName": "AdvancedSceneSwitcher",
            "requestType": "AdvancedSceneSwitcherSetVariables",
            "requestData": {
                "variables": [
                    {
                        "name": "My Variable",
                        "value": "Some value"
                    },
                    {
                        "name": "Another Variable",
                        "value": "Something else"
                    }
                ]
            }
        }
    }
}
```

To read the values of variables you can use the `AdvancedSceneSwitcherGetVariables` vendor request.  
Leave out the `variables` field to get all variables:

```
{
    "op": 6,
    "d": {
        "requestType": "CallVendorRequest",
        "requestId": "request-id",
        "requestData": {
            "vendorName": "AdvancedSceneSwitcher",
            "requestType": "AdvancedSceneSwitcherGetVariables",
            "requestData": {
                "variables": [
                    {
                        "name": "My Variable"
                    }
                ]
            }
        }
    }
}
```

The response contains the name and value of each requested variable.  
Variables that do not exist are skipped.

```
{
    "variables": [
        {
            "name": "My Variable",
            "value": "Some value"
        }
    ]
}
```

## Controlling the plugin using VendorRequests

The following vendor requests do not need any `requestData`.  
Send them the same way as the requests above, using a `vendorName` of `AdvancedSceneSwitcher`.

| Request type | Description | Response |
| ----------- | ----------- | ----------- |
| `AdvancedSceneSwitcherStart` | Starts the plugin | None |
| `AdvancedSceneSwitcherStop` | Stops the plugin | None |
| `IsAdvancedSceneSwitcherRunning` | Checks if the plugin is running | `{"isRunning": true}` |
| `AdvancedSceneSwitcherVersion` | Returns the plugin version | `{"version": "1.30.0", "commit": "d529fdc9..."}` |
| `AdvancedSceneSwitcherReloadConfiguration` | Reloads the plugin settings from the scene collection file | `{"success": true}` |

For example, to stop the plugin:

```
{
    "op": 6,
    "d": {
        "requestType": "CallVendorRequest",
        "requestId": "request-id",
        "requestData": {
            "vendorName": "AdvancedSceneSwitcher",
            "requestType": "AdvancedSceneSwitcherStop",
            "requestData": {}
        }
    }
}
```

### Reloading the settings

`AdvancedSceneSwitcherReloadConfiguration` reads the plugin settings from the current scene collection file on disk and replaces the macros, variables and other plugin settings with them.  
The rest of the scene collection is not affected.  
This is meant for external tools that edit the plugin settings in the scene collection file.

* If the plugin was running it is stopped, the settings are loaded and the plugin is started again. If it was stopped it stays stopped.
* The request fails while the Advanced Scene Switcher settings window is open.
* OBS writes the scene collection file whenever it saves, which overwrites changes made by other tools. Send the request right after modifying the file.

On failure the response contains an error description:

```
{
    "success": false,
    "error": "settings window is opened"
}
```

## Vendor events

Besides `AdvancedSceneSwitcherEvent` the plugin emits these vendor events:

| Event type | When | Event data |
| ----------- | ----------- | ----------- |
| `AdvancedSceneSwitcherStarted` | The plugin was started | None |
| `AdvancedSceneSwitcherStopped` | The plugin was stopped | None |
| `AdvancedSceneSwitcherMacroFinished` | A macro finished running its actions | See below |

`AdvancedSceneSwitcherMacroFinished` is only sent if the option "Send websocket event when a macro finishes running its actions" is enabled in the macro settings.  
It is not sent for nested macros.  
It can generate many events if macros run frequently.

```
{
    "d": {
        "eventData": {
            "eventData": {
                "name": "Macro 3",
                "runId": 42,
                "clientRunId": "my-run-1",
                "elseActions": false,
                "status": "completed"
            },
            "eventType": "AdvancedSceneSwitcherMacroFinished",
            "vendorName": "AdvancedSceneSwitcher"
        },
        "eventIntent": 512,
        "eventType": "VendorEvent"
    },
    "op": 5
}
```

* `elseActions`: `true` if the else actions were run.
* `status`: Same values as in the `AdvancedSceneSwitcherRunMacro` response.
* `clientRunId`: Only included if the macro was started by an `AdvancedSceneSwitcherRunMacro` request that set it.