Node.js supports JavaScript language. So, JavaScript syntax on Node.js is similar to the browser's JavaScript syntax.

FileName convention for JS:

* Use all lowercase filenames.
* Don't use spaces in the filename.
* A dash is OK for a word separator


Examples:

`jquery-1.4.2.min.js`

`jquery.plugin-0.1.js`

`myapp.invoice.js`

`product-name.plugin-ver.sion.filetype.js`

**Advantages of Node.js**:

 1. Node.js is an open-source framework under MIT license. (MIT license is a free software license originating at the Massachusetts Institute of Technology (MIT).)

 2. Uses JavaScript to build entire server side application.

 3. Lightweight framework that includes bare minimum modules. Other modules can be included as per the need of an application.

 4. Asynchronous by default. So it performs faster than other frameworks.

 5. Cross-platform framework that runs on Windows, MAC or Linux


Module in Node.js is a simple or complex functionality organized in single or multiple JavaScript files which can be reused throughout the Node.js application.

**Module Types**:

Node.js includes three types of modules:

`1. Core Modules`

`2. Local Modules`

`3. Third Party Modules`

**1. Core Modules**:

The core modules include bare minimum functionalities of Node.js. These core modules are compiled into its binary distribution and load automatically when Node.js process starts. However, you need to import the core module first in order to use it in your application.


`var module = require('module_name');`

`e.g. var http = require('http');`

The require() function will return an object, function, property or any other JavaScript type, depending on what the specified module returns.

**2. Local Modules**:

Local modules are modules created locally in your Node.js application. These modules include different functionalities of your application in separate files and folders. You can also package it and distribute it via NPM, so that Node.js community can use it. For example, if you need to connect to MongoDB and fetch data then you can create a module for it, which can be reused in your application.


Let's write simple logging module which logs the information, warning or error to the console.

In Node.js, module should be placed in a separate JavaScript file. So, create a Log.js file and write the following code in it.

`file Log.js`:

`var log = {`

            `info: function (info) { `

                `console.log('Info: ' + info);`

            `},`

            `warning:function (warning) { `

                `console.log('Warning: ' + warning);`

            `},`

            `error:function (error) { `

                `console.log('Error: ' + error);`

            `}`

    `};`


`module.exports = log`


In the above example of logging module, an object with three functions - info(), warning() and error(). At the end, it has assigned this object to module.exports. The module.exports in the above example exposes a log object as a module.

The module.exports is a special object which is included in every JS file in the Node.js application by default. Use module.exports or exports to expose a function, object or variable as a module in Node.js.

Now, let's use the above logging module in our application.

To use local modules in your application, you need to load it using require() function in the same way as core module. However, you need to specify the path of JavaScript file of the module.

The following example demonstrates how to use the above logging module contained in Log.js.

app.js

`var myLogModule = require('./Log.js');`

`myLogModule.info('Node.js started');`

In the above example, app.js is using log module. First, it loads the logging module using require() function and specified path where logging module is stored. Logging module is contained in Log.js file in the root folder. So, we have specified the path './Log.js' in the require() function. The '.' denotes a root folder.

The require() function returns a log object because logging module exposes an object in Log.js using module.exports. So now you can use logging module as an object and call any of its function using dot notation e.g myLogModule.info() or myLogModule.warning() or myLogModule.error()


**3. Third Party Modules**:

Use the following command to install any third party module in your local Node.js project folder.

C:\>npm install <package name>

Update NPM to the latest version using the following command.

`npm install npm -g`

All the modules installed using NPM are installed under node_modules folder. The above command will create ExpressJS folder under node_modules folder in the root folder of your project and install Express.js there.

**Add Dependency into package.json:**

Use --save at the end of the install command to add dependency entry into package.json of your application.

For example, the following command will install ExpressJS in your application and also adds dependency entry into the package.json.

`C:\MyNodeProj> npm install express --save`

The package.json of NodejsConsoleApp project will look something like below.

**package.json**

The package.json of NodejsConsoleApp project will look something like below.

`package.json`

`{`

  `"name": "NodejsConsoleApp",`

  `"version": "0.0.0",`

  `"description": "NodejsConsoleApp",`

  `"main": "app.js",`

  `"author": {`

    `"name": "Dev",`

    `"email": ""`

  `},`

  `"dependencies": {`

    `"express": "^4.13.3"`

  `}`

`}`


**Install Package Globally**:

NPM can also install packages globally so that all the node.js application on that computer can import and use the installed packages. NPM installs global packages into /<User>/local/lib/node_modules folder.

Apply -g in the install command to install package globally. For example, the following command will install ExpressJS globally.

C:\MyNodeProj> npm install -g express

**Update Package:**

To update the package installed locally in your Node.js project, navigate the command prompt or terminal window path to the project folder and write the following update command.

C:\MyNodeProj> npm update -<package name>-


**Uninstall Packages:**

Use the following command to remove a local package from your project.

C:\>npm uninstall -<package name>-

**NodeJS Debugging:**

You can debug Node.js application using various tools including following:

1. Core Node.js debugger
2. Node Inspector
3. Built-in debugger in IDEs

Use node inspector tool to debug a simple Node.js application contained in app.js file.

**Core Node.js Debugger**:

Node.js provides built-in non-graphic debugging tool that can be used on all platforms. It provides different commands for debugging Node.js application.

Consider the following simple Node.js application contained in app.js file.

app.js

var fs = require('fs');

fs.readFile('test.txt', 'utf8', function (err, data) {
    
    debugger;

    if (err) throw err;
    
    console.log(data);
});

Write debugger in your JavaScript code where you want debugger to stop. For example, we want to check the "data" parameter in the above example. So, write debugger; inside callback function as above.

Now, to debug the above application, run the following command.

The above command starts the debugger and stops at the first line.

The following table lists important debugging commands:

* Command	Description
* next	Stop at the next statement.
* cont	Continue execute and stop at the debugger statement if any.
* step	Step in function.
* out	Step out of function.
* watch	Add the expression or variable into watch.
* watcher	See the value of all expressions and variables added into watch.
* Pause	Pause running code.

Install Node Inspector:

`npm install -g node-inspector`

Run it using node-inspector command as shown below:

`node-inspector --web-port=5500`

Now, open Google Chrome browser and enter the URL given by above command:

e.g.  `http://127.0.0.1:8080/?ws=127.0.0.1:8080&port=5858`

open another terminal window or command prompt in Windows and start debugging using the following command.

> node --debug-brk app.js

Refresh the browser and you will see that it stops at the first line of the program as shown below

**Enums in Node.JS**:

`export enum FindByType {`


  `XPATH = 'XPATH',`

  `ID = 'ID',`

  `NAMe = 'NAME',`

  `CSSSelector = 'CSSSelector',`
  
`}`