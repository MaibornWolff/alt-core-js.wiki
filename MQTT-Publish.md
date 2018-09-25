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