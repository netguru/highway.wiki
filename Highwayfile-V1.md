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
Here you can specify available variables for each preset. These variables can be referenced in step parameters and in other variables. Also supports interpolation and doesn't interfere with environment variables.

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