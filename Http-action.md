## HTTP action

The "HTTP" [macro](Macros) action allows you to send HTTP requests.  

### Configuration
* Select the request method (GET, POST, PUT, PATCH or DELETE) and enter the URL.
* Optionally check "Set headers" to add HTTP headers.
* Optionally check "Set parameters" to add URL parameters.
* If needed, enter the content type and the message body.
* Configure a timeout for the request. No timeout is used if 0 seconds is selected.

All text fields support [variables](Variables#using-variables).

### Reply
The reply is available as [macro properties](Macro-properties#http):
* Status code
* Message body
* Error, which is empty if no error occurred

So you can, for example, store the reply in a [variable](Variables) and extract a value from it using the "Query JSON" option of the Variable action.

### HTTP (legacy)
Macros created with older versions of the plugin use the "HTTP (legacy)" action type, which is kept for backwards compatibility.  
For new macros use the "HTTP" action type.

## HTTP condition

The "HTTP" [macro](Macros) condition allows you to trigger macros by sending HTTP requests to OBS, for example from other programs, scripts or devices on your network.

### Setting up a server
The condition receives requests through an HTTP server run by the plugin.  
Select an existing server in the condition or choose "Add HTTP server" to create a new one.  
Each server has a name and a port, and can be started automatically when the settings are loaded.  
All servers are listed on the "HTTP Servers" tab, which also shows whether each server is currently listening.

### Configuration
* Select the request method to react to, or "any" to accept all methods.
* Enter the path the request must match, for example `/scene`.
* Enter the body the request must match.

The path and the body must match exactly, unless the regular expression option next to them is enabled.  
To accept any body, enable the regular expression option and enter `.*`.

The method, path and body of the received request are available as [macro properties](Macro-properties#http-1).

### Example
With a server listening on port 8080 and the condition set to react to POST requests on the path `/scene` with the body regular expression `.*`, the following command would trigger the macro:

```
curl -X POST http://localhost:8080/scene -d "Gaming"
```

The value `Gaming` could then be read from the "Message body" macro property and used to switch to the scene with that name.
