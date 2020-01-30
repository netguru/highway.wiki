## Description
Used to run tests in your project.

## Parameters:
### clean
Indicates whether build folder should be cleaned.

- **Required:** False
- **Type:** Bool
- **Default:** True

### code_coverage
Indicates whether code coverage should be generated.

- **Required:** False
- **Type:** Bool

### configuration
Build configuration.

- **Required:** False
- **Type:** String

### device
The name of the simulator type you want to run tests on (e.g. 'iPhone 6')

- **Required:** False
- **Type:** String

### flags
Build flags.

- **Required:** False
- **Type:** Array(String)
- **Default:** []

### project
Your project or workspace name.

- **Required:** True
- **Type:** String

### scheme
Scheme that should be used.

- **Required:** True
- **Type:** String

### skip_build
Indicates whether debug build should be skipped before test build. This means that if there is a built product in DerivedData, it will use it instead of recompiling your app.

- **Required:** False
- **Type:** Bool
- **Default:** False

### settings
Custom settings that will be used.

- **Required:** False
- **Type:** Hash(String)
- **Default:** {}

## Example

```
test:
    default:
        - xcode_test:
            project: $(XCODEBUILD_PROJECT)
            scheme: $(XCODEBUILD_SCHEME)
            settings: 
                _BUILD_NUMBER: $(ENV:BITRISE_BUILD_NUMBER)
```