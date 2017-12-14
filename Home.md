**Welcome to the Protractor wiki!**

Protractor tries to find the elements by switching the context to WebView ? Try the below code and find out.

**Instructions for automating webview app**:

Prerequisites:
apk with setWebContentsDebuggingEnabled flag set to true,
desktop chrome browser to inspect elements

Java code for automating hybrid apps:

`// Switching to webview`

`Set<String> contextNames = driver.getContextHandles();`

`for (String contextName : contextNames) {`

	`System.out.println(contextNames); //prints out something like [NATIVE_APP, WEBVIEW_<APP_PKG_NAME>]`

`}`

`driver.context(contextNames.toArray()[1]); // set context to WEBVIEW_<APP_PKG_NAME>`

`//	do web testing`

`String myText = driver.findElement(By.cssSelector(".green_button")).click();`

`//	Switching back to NATIVE_APP`

`driver.context("NATIVE_APP");`

`// 	do more native testing if we want`

 `driver.findElement(By.name("home")).click();`

`Inspecting WEBVIEW elements of application:`

`Refer link:https://developer.chrome.com/devtools/docs/remote-debugging#configure-webview`

`Appium comes with built-in hybrid support via Chromedriver. Appium also uses Selendroid under the hood for webview support on devices older than 4.4. (In that case, you’ll want to specify "automationName": "selendroid" as a desired capability).`

`Make sure setWebContentsDebuggingEnabled is set to true.`




Protractor is based on selenium webdriverjs and uses JavaScript for test development. Protractor has handy element location support for angularjs, and provides an end to end test framework for AngualrJS applications.

Install Node.js

Install npm install -g protractor

npm install -g protractor

webdriver-manager update

To install the latest official version, use NPM:

npm install jasmine-node -g

**bower install** :

please make sure git is installed 

npm install -g bower

node package manager will install node packages.

browser package manager libraries need to run client side code to run.

**Run Grunt**:

Grunt is a task-based command line build tool for JavaScript projects. Here's the idea: when working on a JavaScript project, there are a bunch of things you'll want to do regularly.


**Running protractor tests:**

protractor conf.js

webdriver-manager start

e.g. protractor will start 

localhost:4444/wd/hub/static/resource/hub.html


AngularJS Install Command:
npm install -g @angular or 
npm install -g @angular/cli


## Protractor Locators:

by.id

by.linkText

by.name

by.tagName

by.xPath

by.addLocator


Specific Locators:

1.by.binding('name')

<div>{{name}}</div>

2.by.model('name')

<input ng-model="name">


3.by.css('.primary.header')

<div class="primary header">Welcome User</div>


4.by.buttonText('Submit')	

<button>Submit</button>


5.by.repeater('u in users')

 <li> ng-repeat="u in users">{{u.name}}</li>

6.select ng-options="r for r in SalaryType">
  </select>

  by.options('r for r in SalaryType')


## Page Object Model:

Import POM:

var LoginPage = require('./pages/loginpage.js')

Usage:

var loginPage = new LoginPage();

console.log(loginPage.learnbutton.getText())

Declare POM:

`module.exports=function(){`

	`this.loginbutton = element(by.model('person.login'));`

        `this.learnbutton = element(by.partialLinkText('LEARN'));`

`}`

## Suites in protractor: 

Run a particular Suite in Protractor

protractor configuration.js --suite=smoke,regression

configuration.js suites details:

`suites: {`

    `smoke: './smoke/*.spec.js',`

     `all : './**/*.spec.js',`

     `regression: './regression/*.spec.js'`
`}`

**Wait command in protractor**:

browser.driver.sleep(10000);


### Sample code:

**Sample protractor config:**

`exports.config = {`
     `seleniumAddress: 'http://localhost:4444/wd/hub',`
    `// specs: ['./**/*.Spec.js'],`
     `specs: ['spec/HomePageObjectSpec.js'],`
     `onPrepare: function () {`
        `browser.driver.manage().window().setSize(1680, 1050);`
     `},`
  `}`

**Sample POM page:**


`var HomePage = function() {`
      `this.centerStageButtons = element(by.css(".center.stage-buttons"));`

      `this.viewOnGitHubButton = this.centerStageButtons.all(by.css(".btn.btn-large")).get(0);`
      `this.downloadButton = this.centerStageButtons.element(by.css(".btn-primary"));`
      `this.designDocsButton = this.centerStageButtons.element(by.css(".btn-warning"));`
   `};`

**Sample spec file:**

`var LoginPage = require('././pages/loginpage.js')`

`describe('Test angularjs.org Website:', function() {`

     `beforeEach(function() {`
        `var loginPage=new LoginPage();`
        `//browser.get('https://angularjs.org/');`
        `browser.get(loginPage.url);`

        `browser.waitForAngular();`

     `});`

`describe('When Home Page is ready',function(){`


     `it('click on button',function(){`
       `var links = element.all(by.tagName('a'));`
       `links.each(function (item) {`
         `item.getText().then(function(label){`
           `//if(label.indexOf('LEARN') !== -1) {`
           `if(label=='LEARN') {`
             `console.log(label);`
             `expect(label).toMatch('LEARN');`
             `item.click();`
               `// Yup, I have EUR in me.`
             `}`
         `});`

       `});`

     `});`
`});`
    `// it('should have a three buttons', function() {`
      `//  expect(homePage.viewOnGitHubButton.isDisplayed()).toBe(true);`
     `//});`


  `});`


**Jasmine DataProvider Test**:

To install the module  Jasmine Data Provider:

`$ npm install jasmine-data-provider --save-dev`

Sample data to run data driven test:

'use strict';

`module.exports = {`

    `twitterInfo: {`

        `'Andrew Owen': {handle: 'modusAndrew'},`

        `'Steve Dalgetty': {handle: 'stevedalgetty'},`

        `'Dave Ackerman': {handle: 'dmackerman'},`

        `'Fake Jay Garcia': {handle: 'notjaygarcia'}`

    `}`

`}`


**Sample spec file to test above data:**

`var employee = require('./employeeData.module.js');`
`var using = require('jasmine-data-provider');`

`describe('find Modus twitter accounts', function() {`

    `beforeEach(function() {`
        `browser.ignoreSynchronization = true;`
        `browser.get('https://moduscreate.com/about');`
    `});`

    `using(employee.twitterInfo, function(data, description) {`

        `it("Twitter found for " + description, function() {`
            `expect(element(by.cssContainingText('.name', description)).isPresent()).toBeTruthy(`
                `'Employee not found'`
            `);`
            `expect(element(by.css('a[href="http://www.twitter.com/' + data.handle + '"]')).isPresent()).toBeTruthy(`
                `'Employee does not have twitter linked'`
            `);`
            `element(by.css('a[href="http://www.twitter.com/' + data.handle + '"]')).click();`
            `expect(browser.getTitle()).toEqual(description + " (@" + data.handle + ") | Twitter"); `
        `})`
    `});`

    `afterEach(function() {`
        `browser.ignoreSynchronization = false;`
    `})`
`})`


**Create Launch Configuration for Visual Studio Code**:

Click on the Debugging icon in the View Bar on the side of VS Code. Click on the Configure gear icon on the Debug view top bar, choose Node.js as the debug environment and VS Code will generate a launch.json file under your workspace's .vscode folder.

give the configuration information like shown below:

` "configurations": [`
        `{`
            `"name": "Launch Local Web",`
            `"type": "node",`
            `"request": "launch",`
            `"program": "/Users/user12/Documents/Work/automationdir/node_modules/protractor/bin/protractor",`
            `"stopOnEntry": false,`
            `"args": ["/Users/user12/Documents/Work/automationdir/conf.js"],`
            `"cwd": "${workspaceRoot}",`
            `"preLaunchTask": null`
        `},`


If you are using the node_modules from your nodejs project then make sure you update driver and start driver:

node_modules/protractor/bin/webdriver-manager update
node_modules/protractor/bin/webdriver-manager start