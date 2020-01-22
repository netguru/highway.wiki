## Description
Used to send Slack report.

## Parameters:
### avatar
URL or emoji for avatar visible on Slack.

- **Required:** False
- **Type:** AnyOf(URL, String)

### channel
Slack channel on which report will appear.

- **Required:** True
- **Type:** String

### username
Slack username which will send report.

- **Required:** False
- **Type:** String
- **Default:** "Highway"

### webhook
Webhook URL address.

- **Required:** True
- **Type:** URL

## Example

```
report:
  default:
    - slack:
        avatar: ":highway:"
        webhook: $(ENV:SLACK_WEBHOOK_URL)
        channel: "#notify-project-xd"
```