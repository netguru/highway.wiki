## Description
Used to run `cocoapods` for your project.

## Parameters:
### command
Command that should be used.

- **Required:** False
- **Type:** Enum("install", "update")
- **Default:** "install"

### update_specs_repo
Indicates whether `--repo-update` flag should be added and when.

- **Required:** False
- **Type:** Enum("always", "never", "on-error")
- **Default:** "never"

## Example

```
bootstrap:
    default:
        - cocoapods:
            command: "install"
```