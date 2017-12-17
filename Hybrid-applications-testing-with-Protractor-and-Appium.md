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

	rootElement:'app',
	`framework: 'jasmine',`

	`multiCapabilities:`

	`[`

        `{`   
		`browserName: '',`
		`name: 'Nexus_5X_API_27:5554-English',`
		`logName: 'Nexus_5X_API_27:5554-English',`
		`platformName: 'Android',//iOS`
		`platformVersion: '5.1',`
		`appPackage: 'com.cic.banking',`
		`deviceName: 'Android Emulator',`
		`automationName: 'Appium',`
		`autoWebview: true,`
		`autoGrantPermissions: true,`
		`nativeWebScreenshot: true,`
		`//avd: 'emulator-5554',`//not really reqd
		`//udid: '[ONLY_FOR_iOS=THE_UDID_OF_DEVICE]',`
		`dontStopAppOnReset: false,`
		`bundleId: '[com..]',`
		`appActivity: 'com.cic.banking.MainActivity',`
		`appWaitActivity: 'com.cic.banking.MainActivity',`
		`waitForPackage: 'com.cic.banking.MainActivity',`
		`newCommandTimeout: '5000',`
		`app: '/Users/user123/Documents/Workspace/apps/facebookSNAPSHOT.apk',`
		
		`shardTestFiles: true, //for parallel run`
		`autoWebviewTimeout: 10000,`
                `autoAcceptAlerts: 'true'`
	     `},`

 `    suites:`
	`{`
	`unit: 'test/unit/*.js'`

	`},`
	`//To run one spec file`
	`//specs: ['spec/*.js']`

**protractor-cucumber-framework**:

Add the following to the exports.config for integrating cucumber.

`framework: 'custom',`

    `frameworkPath: require.resolve('protractor-cucumber-framework'),`

    `cucumberOpts: {`

        `require: ['features/step_definitions/*_steps.js', 'features/support/*.js'],`

        `format: 'pretty'`

        `//,tags: '@dev'`

    `},`
