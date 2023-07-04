# Working with Appium

## Step 1 :: Install appium server and driver
```
$npm i -g appium@next
$appium driver install uiautomator2
```

## Step 2 :: Install [Appium Inspector](https://github.com/appium/appium-inspector)

## Step 3 :: Start appium server
```
$appium
```

## Step 4 :: Start Appium Inspector 

### Example for Android
* Remote Path = '/wd/hub'

```
{
  "platformName": "Android",
  "app": "path to APK file",
  "deviceName": "id/name",
  "automationName": "UiAutomator2"
}
```
