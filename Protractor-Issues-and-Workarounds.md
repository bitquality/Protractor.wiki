**Issue & Solution**:

 var childElement = element(by.id('parentElement')).element(by.css('span')); 



// close a modal dialog, which causes an ajax view update
`modal.closeButton.click();`
// expect the ajax view to be updated
`expect(element(by.id('viewbox').getText()).toEqual('updated value');`
This fails: "Expected 'previous value' to equal 'updated value'." Protractor simply isn't waiting for the actions initiated by the click() to finish before firing the expect().

The solution:

`modal.closeButton.click().then(function(){`
    `expect(element(by.id('viewbox').getText()).toContain('updated value');`
`});`
`My tests are now chock full of lines that look like`

`}).then(function(){`
    `return x.y.z()`
`}).then(function(){`
    `return a.b.c()`
`}).then(function(){`
    `return expect(a.b).toBe(q)`


Issue & Solution:


Try this,

`element.all(by.css('.parent')).all(by.css('.NONEXISTENT'))`

`orderElements.then(function(orders){`
    `orders[1].all(by.css('tr')).then(function (orderItems) { //<-Note  the difference`
    `orderItems[1].$$('td').count().then(function(e) {console.log(e);});`
  `});`
`});`


**UserDefined function with Promise**:

For creating a promise in protractor, you have to write:

var deferred = protractor.promise.defer();

*Success*
The "on success" callbacks are invoked when the promise is resolved successfully:

deferred.fulfill(value);

*Failure*
The "on failure" callbacks are invoked when the promise is resolved successfully:

deferred.reject(new Error('a problem occurs'));

e.g.

`// Get the text of an element and convert to an integer.`
`// Returns a promise.`
`function getTextAsInteger(element, radix) {`
  `// Specify a default radix for the call to parseInt.`
  `radix = radix || 10;`
  `// Create a promise to be fulfilled or rejected later.`
  `var deferred = protractor.promise.defer();`
  `// Get the text from the element. The call to getText`
  `// returns a promise.`
  `element.getText().then(`
    `function success(text) {`
      `var num = parseInt(text, radix);`
      `if (!isNaN(num)) {`
        `// Successfully converted text to integer.`
        `deferred.fulfill(num);`
      `} else {`
        `// Error converting text to integer.`
        `deferred.reject('could not parse "" into an integer'`
          `.replace('', text));`
      `}`
    `},`
    `function error(reason) {`
      `// Reject our promise and pass the reason from the getText rejection.`
      `deferred.reject(reason);`
    `});`

  `// Return the promise. This will be resolved or rejected`
  `// when the above call to getText is resolved.`
  `return deferred.promise;`
`}`

The function takes element as an argument and calls its getText() method which itself returns a promise. On a successful call to getText(), parse the text as an integer and fulfill the promise. If getText() rejects, we pass the reason to our own reject call.

To use this function, pass in an element promise:

`var numField = element(by.id('num-field'));`
`getTextAsInteger(numField).then(`
    `function success(num) {`
        `console.log(num);`
    `}, `
    `function error(reason) {`
        `console.error(reason);`
    `});`

or:

`var numField = element(by.id('num-field'));`
`expect(getTextAsInteger(numField)).toEqual(jasmine.any(Number));`
`expect(getTextAsInteger(numField)).toBeGreaterThan(0);`

**How to identify color of icon or Text**: 


get the css class of element and read the color attribute of css class from its styles and split it with # and match it with expected color.

 String textColor = driver.findElement(By.xpath("//*[@id='pageFooter']/div[3]/div/span")).getCssValue("color");
    String bkgColor = driver.findElement(By.xpath("//*[@id='pageFooter']/div[3]/div/span")).getCssValue("background-color");
  
**Get the highlighted Text:**

WebElement activeElement = driver.switchTo().activeElement();

element(by.css('.element')).getCssValue('border-top').then(...)

**Get element and get text in chrome console window**:

$x('//*[@class="attrValue"]/text()');


**Running browser tests with protractor:**

Enable Allow Remote Connection in Develop menu for Safari browser.

`npm install -g appium-mac-driver`

`webdriver-manager update`

`webdriver-manager start`

`describe('When you do x', function () {`
    `beforeEach(function () {`
      `console.log('started...');`
      `browser.waitForAngularEnabled(false);`
      `browser.get("http://www.bing.com");`

    `});`
   
    `it(' should happen', function () {`
        `element(by.id('sb_form_q')).sendKeys('Gopi');`
        `browser.sleep(5000);`
        `element(by.id('sb_form_q')).click();`

    `});`

    `afterEach(function () {`
        `browser.ignoreSynchronization = true;`
      `});`

  `});`


  capabilities: {

        'browserName': 'safari',
    
    },

