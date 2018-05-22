**Welcome to the Protractor wiki!**

selenium webdriver for js:

**http://seleniumhq.github.io/selenium/docs/api/javascript/index.html**


http://flashquartermaster.com/2016/08/02/automated-cross-platform-testing-of-ios-and-android-hybrid-ionic-cordova-angular-apps-using-cucumber-protractor-chai-and-appium/

Protractor tries to find the elements by switching the context to WebView ? Try the below code and find out.

When using NPM, the first thing to do is an `npm init` for existing/new project, which will set up a package.json file for us based off our answers to its survey. This package.json describes our module, and in it we can see a list of all installed dependencies and devDependencies that we have installed and added to our project.

The difference between these two, is that devDependencies are modules which are only required during development, while dependencies are modules which are also required at runtime.

To save a dependency as a devDependency on installation we need to do an npm install --save-dev, instead of just an npm install --save. A nice shorthand for installing a devDependency that I like to use is npm i -D. The shorthand for saving a regular dependency is -S instead of -D.



**Prerequisites**:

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


**Setting up protractor VSCode project**:

Open VSCode , Add Folder to Workspace

Run the command `npm init` and add a configuration like below to the package.json:

`"name": "npm",`
  `"version": "1.0.0",`
  `"description": "",`
  `"main": "config.js",`
  `"scripts": {`
    `"test": "echo \"Error: no test specified\" && exit 1"`
  `},`

Any dependency you will install now will be added to a local node_modules folder after you run ` npm install`, if this folder doesn't exist it will create it on any dependency installation. If your package.json is empty and no dependencies defined then it wont create node_modules folder.

Add a dependency to your package.json and whenever you do this run npm install command and it will install dependencies and create node_modules folder.

`"author": "",`
  `"license": "ISC",`
  `"dependencies": {`
    `"protractor": "^5.2.2"`
  `}`


**Sample config.js you need to add** :


`exports.config = {`
    
	`setTimeout:50000,`
	`seleniumAddress: 'http://0.0.0.0:4723/wd/hub',`
    `framework: 'jasmine',`
    `specs: ['mytest.js'],`

`**    rootElement: '.ng-app',**`

    `capabilities: {`

        `platformName: 'Android',`

        `automationName: 'Appium',`

        `browserName: '',`

        `autoWebview: true,`

        `deviceName: 'emulator-5554',`

		`app: '/Users/gkml/Downloads/android-debug.apk',`

    `},`

    `baseUrl: '',`

    `// configuring wd in onPrepare`
    `// wdBridge helps to bridge wd driver with other selenium clients`
    `// See https://github.com/sebv/wd-bridge/blob/master/README.md`
    `onPrepare: function () {`
        `var wd = require('wd'),`
            `protractor = require('protractor'),`
            `wdBridge = require('wd-bridge')(protractor, wd);`

        `wdBridge.initFromProtractor(exports.config);`

        `//To navigate using file:// rather than http://`
        `var defer = protractor.promise.defer();`

         `browser.executeScript('return window.location;').then( function(location){`
             `browser.resetUrl = 'file://';`
             `browser.baseUrl = location.origin + location.pathname;`
             `defer.fulfill();`
         `});`

         `return defer.promise;`
    `}`
`};`

**Sample mytest.js script**: 


describe('angularjs hybrid app demo', function() {

    beforeEach(function() {
        console.log('started...');
    });

    it('enter data in any input field', function() {
        element.all(by.xpath('//input')).last().sendKeys('Gopi');
        
    });
});


**Running protractor tests:**

`webdriver-manager update`

`webdriver-manager start `

In another Terminal Window:

`protractor conf.js`

## Extras:

**Run Grunt**:

Grunt is a task-based command line build tool for JavaScript projects. Here's the idea: when working on a JavaScript project, there are a bunch of things you'll want to do regularly.


AngularJS Install Commands:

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

`"configurations": [`

        `{`

            `"type": "node",`

            `"request": "launch",`

            `"name": "Launch Program VSCode",`

            `"program": "${workspaceRoot}/node_modules/protractor/bin/protractor",`

            `"stopOnEntry": true,`

            `"args":[`

                `"${workspaceFolder}/cloud-conf-android.js"`
            `]`

        `},`

If you are using the node_modules from your nodejs project then make sure you update driver and start driver if you want to `run tests Locally`:

`node_modules/protractor/bin/webdriver-manager update`

`node_modules/protractor/bin/webdriver-manager start`


**Protractor global variables**

browser: e.g. browser.get()

element and by: e.g. element(by.model('yourName'))

protractor: e.g. protractor.Key


**Single/multiple element search**:

For Single element :` element( by.binding('appName') );`
For multiple elements : 
`element.all( by.css('[ng-click="openPage()"]') ).get(2).click(); // clicks the 3rd element`


**Angular-specific locators**:

by.binding :
`element( by.binding('myModel') );`
angular HTML is 
`<span ng-bind="myModel"></span>`
`<!-- or -->`
`<span>{{myModel}}</span>`

by.model :
`element( by.model('myModel') );`
angular HTML is 
`<input ng-model="myModel" />`

by.repeater :

`element( by.repeater('user in users').row(0).column('name') );`

`<ul>`
  `<li ng-repeat="user in users">`
      `<span>{{user.name}}</span>`
  `</li>`
`</ul>`

by.css:

`<button ng-click="sendMail()">Send mail!</button>`

`element( by.css('[ng-click="sendMail()"]') );`

SendKeys with EnterKey Actions:

`element( by.model('commentText') ).sendKeys("Hi!", protractor.Key.ENTER);`


