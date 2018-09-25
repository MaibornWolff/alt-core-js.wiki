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