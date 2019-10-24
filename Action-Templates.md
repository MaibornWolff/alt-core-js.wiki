Action templates define unique steps which can then be reused and combined into bigger scenarios. Depending on the `type` of the action (REST, Timer, MQTT, etc.), different parameters may be defined. All parameters defined in the template can be `overridden` in the scenario configuration! Moreover templates provide various handy features, which can be found in the [Features](https://github.com/MaibornWolff/alt-core-js/wiki/Features) section.

# REST

A REST action is basically a (synchronous) HTTP call to given endpoint. Example:

```yaml
type: REST
service: my-service
endpoint: /api/stuff
method: POST
queryParameters:
  size: 9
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
- "head.location !== null"
variables:
  userId: "res.id"
  cookie: "head.cookie"
```

Following parameters are allowed:
- `type` - determines the type of the action. Use `REST` for REST actions
- `service` - host to which the HTTP request will be send. Must be listed in the [environment config](todo)
- `endpoint` - endpoint path which should be called on the given host
- `method` - REST method that should be executed (GET, PUT, POST, etc.)
- `queryParameters` - params which will be appended to the url in the format: ...?key=value&key2=value2
- `headers` - (optional) HTTP headers that should be send in the request
- `data` - (optional) body payload that should be send with the request (will be converted to JSON format automatically)
- `form` - (optional) form payload if necessary (content-type: `application/x-www-form-urlencoded`)
- `responseValidation` - (optional) list of validation rules that should be applied to the response body (variable: `res`) or response headers (variable `head`) - if the rule evaluates to `false` the pipeline for the scenario will fail!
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
- `expectedNumberOfMessages`: after successful connection, the WS connection will be preserved (even reconnections are handled) until the end of the whole scenario and the action will listen to incoming messages and count (uniquely) those which meet the filter criteria defined in `messageFilter` parameter. At the end of the scenario, it will compare the counted number with this param and log `ERROR` if the expected number is not equal to it. This will be changed in the future that the action fails if the number of messages is not equal.
- `messageFilter`: (optional) list of filter criteria which should be met when accepting the incoming WS messages. All list elements are `OR`-combined. If no filter is defined, all messages will be accepted / counted.

# MQTT Subscribe

[MQTT](https://mqtt.org) client which can subscribe to a broker an listen to incoming messages. Example:

```yaml
type: MQTT
url: "tcp://localhost:1883"
username: admin
password: admin123
durationInSec: 60
topic: "home/temperature/kitchen"
messageType: proto
protoFile: "src/proto/atHome.proto"
protoClass: Home
expectedNumberOfMessages: 1
messageFilter:
- "msg.user.userId === 'uuid1123'"
```

Following attributes can be used here:
- `type`: use MQTT here
- `url`: broker address where to connect to
- `username`: (optional) username if connection requires authentication
- `password`: (optional) password if connection requires authentication
- `durationInSec`: since it's an asynchronous action, you have to define how long the subscription should be active. The client closes the connection after that time and will no longer receive messages.
- `topic`: [mqtt topic](https://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices) where to subscribe to
- `messageType`: encoding type of the incoming messages - must be one of [`json`, `proto`]
- `protoFile`: (optional) if `messageType` was set to `proto`, all incoming messages will be decoded using the schema defined in the .proto file where this path directs to
- `protoClass`: (optional) main message type needed for the decoding of `proto` messages
- `expectedNumberOfMessages`: (optional) if set, incoming messages will be counted and the actual number of received messages will be compared to this expectation and if they are unequal a log message is printed. Currently the scenario does fail. This might be changes in the future.
- `messageFilter`: (optional) list of evaluations which will be applied to incoming messages before counting them. Only messages which pass the evaluation will be counted & logged. If not set, ALL messages will be counted as relevant!

# MQTT Publish

[MQTT](https://mqtt.org) client which can publish a defined message to the broker and finish afterwards. Example:

```yaml
type: MQTT_PUBLISH
url: "tcp://localhost:1883"
username: admin
password: admin123
topic: "home/temperature/kitchen"
data:
  sensor_id: l-1
  temp: 18.33
protoFile: "src/proto/atHome.proto"
protoClass: Home
```

Following promoters are allowed:
- `type`: use MQTT_PUBLISH here
- `url`: absolute connection url to the MQTT broker
- `username`: (optional) username if connection requires authentication
- `password`: (optional) password if connection requires authentication
- `topic`: topic where the message should be posted after successful connection
- `data`: payload which will be converted into either JSON or [protobuf](https://developers.google.com/protocol-buffers) - depending on the `proto*` parameters
- `protoFile`: (optional) path to the protobuf schema needed for encoding the `data` structure. If not existing, `data` will be encoded as JSON
- `protoClass`: (optional) outer / main class from the `protoFile` definition, which will be used for encoding

# AMQP Listen