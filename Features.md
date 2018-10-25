# Variables

It is possible to set variables which can be used in multiple actions. Variables have a scope of a scenario and can be set in multiple ways:

## Example 1: setting variables for a scenario programmatically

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

# Response Validation

todo