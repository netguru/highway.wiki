## Description
Used to run shell command.

## Parameters:
### command
Command to run.

- **Required:** True
- **Type:** String

## Example

```
bootstrap:
    default:
        - sh:
            command: "cp .env.sample .env"
        - cocoapods:
            command: "install"
```