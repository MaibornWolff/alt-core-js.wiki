# Variables

It is possible to set variables which can be used in multiple actions. Variables have a scope of a scenario and can be set in multiple ways:

## Example 1: setting variables for a scenario statically

```yaml
description: "test description"
variables:
  test-user: 1371
actions:
  - name: do-something
    method: POST
    data:
      userId: {{test-user}}
```

Here a variable `test-user` is being set for the scope of the whole scenario and it can be referenced in any action by `{{{test-user}}}`.

## Example 2: setting variables dynamically

```yaml
description: "test description"
actions:
  - name: create-user
    data:
      name: "Alice"
      job: "Teacher"
    variables:
      aliceId: "res.id"
  - name: activate-user
    data:
      userId: {{aliceId}}
```

This time, a variable `aliceId` is being created & set at runtime after successful execution of `crate-user` action. The value is going to be retrieved directly from the response (referenced ALWAYS by `res`) - assuming the payload contains an `id` field. All subsequent actions (which execute **after** `create-user`) can reference the value by `{{aliceId}}`. This is possible because variables will be resolved **at runtime** (e.g. when the payload of the `activate-user` action is being evaluated for the REST call). 

# Response Validation

For [REST actions](https://github.com/MaibornWolff/alt-core-js/wiki/Action-Templates#rest) it is possible to send validation rules, which should be applied on the response payload:

## Example 3: applying response validation

```yaml
...
actions:
  - name: search-for-user
    data:
      nameLike: "john"
    responseValidation:
    - "res.length >== 0"
    - "res[0].lastName !== null"
...
```

All rules specified under `responseValidation` will be applied to the payload coming from the REST call. The data itself can be referenced by `res` variable. If one of the rules fails, the whole action and thus the wrapping scenario will count as failed!