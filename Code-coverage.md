# Code coverage with Android + Jacoco

## Step 1 :: Enable test coverage in file `/app/build.gradle`

```
buildTypes {
    debug {
        testCoverageEnabled true
    }
        ...
}
```

## Step 2 :: Run task with Gradle

```
$gradlew clean createDebugCoverageReport
$gradlew clean cDCR
```

See report of code coverage in `/app/build/reports/coverage/androidTest/debug/connected/index.html`

