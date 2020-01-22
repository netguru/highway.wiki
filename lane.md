## Description
Used to run Fastlane lane.

## Parameters:
### name
Defines lane name to run.

- **Required:** True
- **Type:** String

### options
Defines dictionary with lane options.

- **Required:** false
- **Type:** Hash

## Example

```
deploy:
    default:
        - lane:
            name: "upload_app"
            options: 
                notify: true
```