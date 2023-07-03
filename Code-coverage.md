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

See report of code coverage in `app/build/reports/coverage/androidTest/debug/connected/index.html`

## Step 3 :: Add code and run test + coverage

3.1 Add file `app/src/main/Hello.kt`
```
import java.lang.RuntimeException

class Hello {
    fun divide(a: Int, b: Int):Int {
        if(b == 0) {
            throw RuntimeException("Error :: Divide by zero")
        }
        return a/b
    }
}
```

3.2 Add Unit test file `app/src/test/HelloTest.kt`
```
import org.junit.Assert.assertEquals
import org.junit.Test

internal class HelloTest {

    @Test
    fun divide() {
        var h = Hello()
        assertEquals(2, h.divide(4, 2));
    }
}
```

3.3 Run test + coverage

```
$gradlew clean createDebugCoverageReport
$gradlew clean cDCR
```

See report of code coverage in `app/build/reports/coverage/androidTest/debug/connected/index.html`

## Step 4 :: Enable Jacoco for Unit test and Android test


4.1 Create file 'app/jacoco.gradle'

```
apply plugin: 'jacoco'

tasks.create(name: "testCoverageReport", type: JacocoReport, dependsOn: ["test", "createDebugCoverageReport", "connectedProdDebugAndroidTest"]) {
    group = "Verification" // existing group containing tasks for generating linting reports etc.
    description = "Generate Jacoco coverage reports for the 'local' debug build."

    reports {
        html.required = true
        // human readable (written into './build/reports/jacoco/unitTestCoverageReport/html')
        xml.required = true
        // CI-readable (written into './build/reports/jacoco/unitTestCoverageReport/unitTestCoverageReport.xml')
    }

    // Execution data generated when running the tests against classes instrumented by the JaCoCo agent.
    executionData.from = fileTree(dir: "$buildDir", includes: [
            "outputs/unit_test_code_coverage/debugUnitTest/*.exec",
            "outputs/code-coverage/debugAndroidTest/connected/*coverage.ec"
    ])

    // Compiled Kotlin class files are written into build-variant-specific subdirectories of 'build/tmp/kotlin-classes'.
    // JaCoCo execution data is a record of the (offsets of?) executed bytecode instructions which are looked up in the class files.
    classDirectories.from = "${project.buildDir}/tmp/kotlin-classes/prodDebug"

    // To produce an accurate report, the bytecode is mapped back to the original source code.
    sourceDirectories.from = "${project.projectDir}/src/main/java"
}

// Necessary for coverage to be collected for tests executed by 'RobolectricTestRunner'.
tasks.withType(Test) {
    jacoco.includeNoLocationClasses = true
    jacoco.excludes = ['jdk.internal.*']
}
```

4.2 Reference to `jacoco.gradle` in file `app/build.gradle`
```
plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}

apply from: 'jacoco.gradle'

...
```

4.3 Run test + coverage

```
$gradlew clean createDebugCoverageReport
$gradlew clean cDCR
```

See report of code coverage in `app/build/reports/coverage/androidTest/debug/connected/index.html`
