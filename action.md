## Description
Used to run Fastlane action.

## Parameters:
### name
Defines action/lane name to run.

- **Required:** True
- **Type:** String

### options
Defines dictionary with action options.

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