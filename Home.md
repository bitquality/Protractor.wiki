**Welcome to the Protractor wiki!**

Protractor is an end to end test framework for AngualrJS applications.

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