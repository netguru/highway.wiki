## Description
Used to run `carthage` for your project.

## Parameters:
### command
Command that should be used.

- **Required:** False
- **Type:** Enum("bootstrap", "update")
- **Default:** "bootstrap"

### github_token
Your GitHub access token.

- **Required:** False
- **Type:** String

### platforms
Define which platform to build for.

- **Required:** True
- **Type:** Set(Enum("macos", "ios", "tvos", "watchos"))

## Example

```
bootstrap:
    default:
        - carthage:
            command: "bootstrap"
            platforms:
                - ios
                - watchos
```