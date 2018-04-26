WebDriverJS (and thus, Protractor) APIs are entirely asynchronous. All functions return promises. WebDriverJS maintains a queue of pending promises, called the control flow, to keep execution organized.

Control flow maintains creates a queue of promises while executing our code.

e.g. 


`describe('Control flow explanation example spec', function() {`
    `it('should find an element by text input model', function () {`
        `browser.get('http://www.angularjs.org');`
        `element(by.model('yourName')).sendKeys('Jane Doe');`
        `var welcomeText = element(by.binding('yourName')).getText();`
        `expect(welcomeText).toEqual('Hello Jane Doe!');`
    `});`
`});`


Protractor will arrange the above code as chain of promises to let it execute in a sequential way. So that our code will hit the browser in a synchronous manner as written line by line. 

The protractor converted code will look like below.


`describe('Control flow explanation example spec', function () {`
    `it('should find an element by text input model', function () {`
        `browser.get('http://www.angularjs.org')`
            `.then(function () {`
                `return element(by.model('yourName')).sendKeys('Jane Doe');`
            `}).then(function () {`
                `return element(by.binding('yourName')).getText();`
            `}).then(function (welcomeText) {`
                `expect(welcomeText).toEqual('Hello Jane Doe!');`
            `});`
    `});`
`});`