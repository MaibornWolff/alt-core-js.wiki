Action templates define unique steps which can then be reused and combined into bigger scenarios. Depending on the `type` of the action (REST, Timer, MQTT, etc.), different parameters may be defined. All parameters defined in the template can be `overridden` in the scenario configuration! Moreover templates provide various handy features, which can be found in the [Features](todo) section.

# REST

A REST action is basically a (synchronous) HTTP call to given endpoint. Example:

```yaml
type: REST
service: my-service
endpoint: /api/stuff
method: POST
headers:
  Content-Type: application/json
data:
  action: "something awesome"
  offset: 237
  location:
    latitude: 11.11
    longitude: 22.22
responseValidation:
- "res.id !== null"
- "res.status === 'done'"
variables:
  userId: "res.id"
```

Following parameters are allowed:
- `type` - determines the type of the action. Use `REST` for REST actions
- `service` - host to which the HTTP request will be send. Must be listed in the [environment config](todo)
- `endpoint` - endpoint path which should be called on the given host
- `method` - REST method that should be executed (GET, PUT, POST, etc.)
- `headers` - (optional) HTTP headers that should be send in the request
- `data` - (optional) body payload that should be send with the request (will be converted to JSON format automatically)
- `form` - (optional) form payload if necessary (content-type: `application/x-www-form-urlencoded`)
- `responseValidation` - (optional) list of validation rules that should be applied to the response (variable: `res`) - if the rule evaluates to `false` the pipeline for the scenario will fail!
- `variables` - (optional) for storing data between multiple actions of one scenario (scenario-cache)

# Websocket

Simple WS client publishing an optional message on connect and listening to incoming messages. Example:

```yaml
type: WEBSOCKET
service: my-service
endpoint: /api/updates/live
headers:
  userId: abc123
data:
  ping: request
expectedNumberOfMessages: 3
messageFilter:
- "msg.ping === 'response'"
- "msg.state === 'updated'"
```

Following promoters are allowed:
- `type`: use WEBSOCKET here
- `service`: host to which it should be connected
- `endpoint`: endpoint of the WS server on the host
- `headers`: (optional) key-value parameters which will be converted into `query` params and will be attached to the server url
- `data`: (optional) payload which will be converted into JSON message and will be send to server if successfully 
connected
- `expectedNumberOfMessages`: after successful connection, the WS connection will be preserved (even reconnections are handled) until the end of the whole scenario and the action will listen to incoming messages and count (uniquely) those which meet the filter criteria defined in `messageFilter` parameter. At the end of the scenario, it will compare the counted number with this param and log `ERROR` if the expected number is not equal to it
- `messageFilter`: (optional) list of filter criteria which should be met when accepting the incoming WS messages. All list elements are `OR`-combined. If no filter is defined, all messages will be accepted / counted.