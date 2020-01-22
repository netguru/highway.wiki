## Description
Used to copy artifacts which arose during Highway work.

## Parameters:
### path
Path where artifacts should be copied.

- **Required:** True
- **Type:** String

## Example

```
report:
  default:
    - copy_artifacts:
        path: $(ENV:BITRISE_DEPLOY_DIR)
```