# Configuration
Highway is using YAML file for configuration. You'll need to create `Highwayfile.yml` in your project's root directory.

## Highwayfile

### Example
```
# Highway configuration file version.
version: 1

# Variables available for presets.
variables:
    default:
        XCODEBUILD_SCHEME: Development
        XCODEBUILD_PROJECT: ./Project.xcworkspace
    staging:
        XCODEBUILD_SCHEME: Staging
    release:
        XCODEBUILD_SCHEME: Production

# Bootstrap stage.
bootstrap:
    default:
        - carthage:
            command: "bootstrap"
            platforms:
                - ios
        - sh:
            command: "cp .env.sample .env"
        - cocoapods:
            command: "install"

# Test stage.
test:
    default:
        - xcode_test:
            project: $(XCODEBUILD_PROJECT)
            scheme: $(XCODEBUILD_SCHEME)

# Deploy stage.
deploy:
    staging:
        - xcode_archive:
            project: $(XCODEBUILD_PROJECT)
            scheme: $(XCODEBUILD_SCHEME)
            method: "enterprise"
        - appcenter:
            api_token: $(APPCENTER_API_TOKEN)
            owner_name: $(APPCENTER_ORG_NAME)
            app_name: $(APPCENTER_APP_NAME)
            distribution_group: $(APPCENTER_DISTRIBUTION_GROUP)
            notify: false

# Report stage.
report:
  default:
    - copy_artifacts:
        path: $(ENV:BITRISE_DEPLOY_DIR)
    - slack:
        webhook: $(ENV:SLACK_WEBHOOK_URL)
        channel: "#notify-project-xxx"
```
***
First of all you'll need to define version of configuration that you'll be using by key `version`. Then you can define different stages available in given configuration. Every configuration can have many stages. You can read more about that in [Highwayfile versions](https://github.com/netguru/highway/wiki/Highwayfile-versions).