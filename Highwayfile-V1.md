# Highwayfile V1

### Structure
```
version: 1

variables:

bootstrap:

test:

deploy:

report:

```

***

### Variables
Here you can specify available variables for each preset.

```
variables:
    default:
        XCODEBUILD_SCHEME: Development
        XCODEBUILD_PROJECT: ./Baby Monitor.xcworkspace
    staging:
        XCODEBUILD_SCHEME: Staging
    release:
        XCODEBUILD_SCHEME: Production
```