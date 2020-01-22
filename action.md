## Description
Used to run action or lane from Fastlane.

## Parameters:
### name
Defines action/lane name to run.

- **Required:** True
- **Type:** String

### options
Defines dictionary with action/lane options.

- **Required:** false
- **Type:** Hash

## Example

```
test:
    default:
        - action:
            name: "gcovr"
            options: 
                html: true,
                html_details: true,
                output: "./code-coverage/report.html"
```