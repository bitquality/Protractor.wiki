**Hybrid applications testing with Protractor and Appium**

Protractor is an end-to-end testing framework for AngularJS(react/ionic) applications. Protractor runs tests against your application running in a real browser.

“Appium is an open source test automation framework for use with native, hybrid and mobile web apps. It drives iOS, Android, and Windows apps using the WebDriver protocol.” 

Steps needed to test Hybrid applications with Protractor and Appium:

**Pre-requisites**:

IDE(VSCode/Sublime or any IDE of your choice that supports JS development)

NodeJS

ProtractorJS

Appium/Saucelabs

Device/Emulator


Protractor Configuration(e.g. protractor.android.conf.js) for device testing:


`exports.config = {`
	`seleniumAddress: 'http://0.0.0.0:4723/wd/hub',`
	`framework: 'jasmine',`
	`multiCapabilities:`
	`[`
        `{`
        `browserName: '',`
        `app: '[ABSOLUTE_PATH_TO_APK/ABSOLUTE_PATH_TO_APP]',`
        `bundleId: '[com..],`
        `deviceName: '[ACTUAL_DEVICE_NAME]',`
        `platformName: '[Android/iOS]',`
        `platformVersion: '[ANDROID_VERSION/iOS_VERSION]',`
        `udid: '[ONLY_FOR_iOS=THE_UDID_OF_DEVICE]'`
        `autoWebview : true,`
        `autoWebviewTimeout: 10000,`
        `autoAcceptAlerts: 'true'`
    `},`



