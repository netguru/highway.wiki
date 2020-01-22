## Description
Used to upload your application to HockeyApp.

## Parameters:
### api_token
Your HockeyApp API token.

- **Required:** True
- **Type:** String

### app_id
Your application ID on HockeyApp.

- **Required:** True
- **Type:** String

### notify
Indicates whether notification should be send.

- **Required:** False
- **Type:** Bool
- **Default:** False

## Example

```
deploy:
    staging:
        - hockeyapp:
            api_token: $(HOCKEYAPP_API_TOKEN)
            app_id: $(HOCKEYAPP_APP_ID)
```