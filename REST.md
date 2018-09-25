A REST action is basically a (synchronous) HTTP call to given endpoint. Example:

```yaml
type: REST
service: trip-service
endpoint: /member-api/trips
method: POST
headers:
  Content-Type: application/json
  IDToken: "{{memberToken}}"
data:
  fleetId: CN-CTU
  plannedPickupLocation:
    latitude: 11.11
    longitude: 22.22
responseValidation:
- "res.tripId !== null"
- "res.state === 'estimate_requested'"
variables:
  tripId: "res.tripId"
```

Following parameters are allowed:
- `type` - determines the type of the action. Use `REST` for REST actions
- `service` - host to which the HTTP request will be send. Must be listed in the `/environments/*.yaml`
- `endpoint` - endpoint which should be called on the given host
- `method` - REST method that should be executed (GET, PUT, POST, etc.)
- `headers` - (optional) HTTP headers that should be send in the request
- `data` - (optional) body payload that should be send with the request (will be converted to JSON format automatically)
- `form` - (optional) form payload if necessary (content-type: `application/x-www-form-urlencoded`)
- `responseValidation` - (optional) list of validation rules that should be applied to the response (variable: `res`) - if
the rule evaluates to `false` the pipeline for the scenario will fail!
- `variables` - (optional) for storing data between multiple actions of one scenario (scenario-cache)
