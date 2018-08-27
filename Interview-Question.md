[Protractor ](http://www.protractortest.org/#/)

### What is protractor?
Protractor is a NodeJS program which is written in JavaScript and runs with Node to identify the web elements in AngularJS applications, and it also uses WebDriver to control the browser with user actions.

### Can Protractor handle windows based pop up?
Protractor is a web automation testing tool which supports only web application testing. Therefore, windows pop up cannot be handled using Protractor.

### What are the advantages of Automation framework in Protractor ?
1. Re-usability of code
1. Maximum coverage
1. Recovery scenario
1. Low cost maintenance
1. Minimal manual intervention
1. Easy Reporting
1. Logging for debugging
1. Easy Coding

# JavaScript 

### What is JavaScript? 
JavaScript is a scripting language most often used for client-side web development.

### List some features of JavaScript. 
Some of the features of JavaScript are:
◦Lightweight
◦Interpreted programming language
◦Good for the applications which are network-centric
◦Complementary to Java
◦Complementary to HTML
◦Open source
Cross-platform 

### Enumerate the differences between Java and JavaScript? 
### Java
1. Java is a complete programming language. 
1. Java is an object - oriented programming (OOPS) or structured programming language like C++ or C

### Javascript
1. JavaScript is a coded program that can be introduced to HTML pages. These two languages are not at all inter-dependent and are designed for the different intent.  
1. JavaScript is a client-side scripting language. 

Key differences between Java and JavaScript: •Java is an OOP programming language while Java Script is an OOP scripting language.
•Java creates applications that run in a virtual machine or browser while JavaScript code is run on a browser only.
•Java code needs to be compiled while JavaScript code are all in text.
•They require different plug-ins.


### What is 'this' keyword in JavaScript? 
'This' keyword refers to the object from where it was called. 

### What are JavaScript Cookies? 
Cookies are the small test files stored in a computer and it gets created when the user visits the websites to store information that they need. Example could be User Name details and shopping cart information from the previous visits.

### What is the 'Strict' mode in JavaScript and how can it be enabled? 
Strict Mode adds certain compulsions to JavaScript. Under the strict mode, JavaScript shows errors for a piece of codes, which did not show an error before, but might be problematic and potentially unsafe. Strict mode also solves some mistakes that hamper the JavaScript engines to work efficiently. 

Strict mode can be enabled by adding the string literal "use strict" above the file. 

### How will you explain closures in JavaScript? When are they used? 
Closure is a locally declared variable related to a function which stays in memory when the function has returned. 
### Similar to  
In JavaScript, we need closures when a variable which is defined outside the scope in reference is accessed from some inner scope
### Similar to 
Closures are the combination of lexical environment and function within which the function was declared. This allows JavaScript programmers to write better, more creative, concise and expressive codes. The closure will consist of all the local variables that were in scope when the closure was created. Sure, closures appear to be complex and beyond the scope, but after you read this article, closures will be much more easy to understand and more simple for your every day JavaScript programming tasks. JavaScript is a very function-oriented language it gives the user freedom to use functions as the wish of the programmer.

### What is the difference between .call() and .apply()? 
The function .call() and .apply() are very similar in their usage except a little difference. .call() is used when the number of the function's arguments are known to the programmer, as they have to be mentioned as arguments in the call statement. On the other hand, .apply() is used when the number is not known. The function .apply() expects the argument to be an array. 

The basic difference between .call() and .apply() is in the way arguments are passed to the function. 

### How do we add JavaScript onto a web page? 
There are several way for adding JavaScript on a web page, but there are two ways which are commonly used by developers
 If your script code is very short and only for single page, then following ways are the best:
 a) You can place <script type="text/javascript"> tag inside the <head> element. 

### Is JavaScript case sensitive? 
Yes!
 A function getElementById is not the same as getElementbyID.

### What are the types used in JavaScript? 
String, Number, Boolean, Function, Object, Null, Undefined. 

### What is the difference between “==” and “===”? 
“==” checks equality only, 
“===” checks for equality as well as the type.

### What does isNaN function do? 
It returns true if the argument is not a number.

# ES6
[Interview1](https://www.onlineinterviewquestions.com/es6-interview-questions/)
[Interview2](https://www.onlineinterviewquestions.com/advanced-javascript-interview-questions/)

### What is ES6?
Es6 or ECMASCRIPT 2015 is sixth major release of ECMAScript language which comes with a lot of new features and syntax for writing web applications in javascript. As currently, not all browsers support ES6, they support pre-versions of ES6.SO to write web applications in ES6 that will support all Browsers we needed tools like Babel and Webpack.

### List some new features of ES6
New Features in ES6.
1.Support for constants (also known as “immutable variables”)
2.Block-Scope support for both variables, constants, functions
3.Arrow Functions
4.Extended Parameter Handling
5.Template Literals
6.Extended Literals
7.Enhanced Regular Expression
8.Enhanced Object Properties
9.Destructuring Assignment
10.Modules, Classes, Iterators, Generators
11.Support for Map/Set & WeakMap/WeakSet
12.Promises, Meta-Programming ,Internationalization & Localization

### What is the use of let & const?
In modern javascript let & const are different ways of creating variables.Earlier in javascript, we use the var keyword for creating variables. let & const keyword is introduced in version ES6 with the vision of creating two different types of variables in javascript one is immutable and other is mutable.

### const 
It is used to create an immutable variable. Immutable variables are variables whose value is never changed in the complete life cycle of the program.

### let
let is used to create a mutable variable. Mutable variables are normal variables like var that can be changed any number of time.

### Explain Arrow functions?
An arrow function is consise and short way to write function expressions in Es6 or above .Arrow functions cannot be used as constructors and also does not supports this, arguments, super, or new.target keywords. It is best suited for non-method functions .In general an arrow function looks like `const function_name= ()=>{}`

### What are exports and imports?
Imports and exports helps us to write modular javascript code. Using Imports and exports we can split our code in to multiple files. Imports allows to take only some specific variables or methods of a file. We can import methods or variables that are exported by a module.See the below example for more detail.

### What is difference between module.exports and export?
The module is a plain JavaScript object with an exports property. Exports is a plain JavaScript variable that happens to be set to module.exports. At the end of your file, node.js will basically ‘return’ module.exports to the require function. A simplified way to view a JS file in Node could be this:

`var module = { exports: {} };`
`var exports = module.exports;`
`// your code`
`return module.exports;`

If you set a property on exports, like exports.a = 9;, that will set module.exports.a as well because objects are passed around as references in JavaScript, which means that if you set multiple variables to the same object, they are all the same object; so then exports and module.exports are the same object.
 But if you set exports to something new, it will no longer be set to module.exports, so exports and module.exports are no longer the same objects.

### Explain “use strict” ?

“use strict” is a javascript directive that is introduced in Es5. The purpose of using “use strict” directive is to enforce the code is executed in strict mode. In strict mode we can’t use a variable without declaring it. “use strict” is ignored by earlier versions of Javascript.

Next generation javascript refers to javascript features that introduced after ES5 or 5th Edition of ECMAScript, features like arrow functions, classes, let, const, export/import, spread and rest operators, Destructuring operators and many more that comes in versions like ES6 and ES7. In today’s world, these next-generation Javascript is used by frameworks like Angular 2 or above, ReactJs, Vue.
 etc.

### What is Babel?
Babel is one of the most popular JavaScript transpilers and becomes the industry standard. It allows us to write ES6 code and convert it back in pre-Es6 JavaScript that browser supports.

### What is Webpack?
Webpack allows you to run an environment that hosts babel. Webpack is opensource javascript module bundler which takes modules with dependencies and generates static assets representing those modules.

### List benefits of using Webpack?
Constants also are known as immutable variables are a special type of variables whose content is not changed. In Es6 a constant is defined using const keyword. Constants in Es6 enable protection to overwrite a variable value, improve performance and helps programmers to write readable and cleaner code.

### What are template literals in Es6?
Template literals are the string with embedded code and variables inside. Template literal allows concatenation and interpolation in much more comprehensive and clear in comparison with prior versions of ECMAScript.

Let see an example of concatenating a string in JavaScript.
`var a="Hello";`
`var b="John";`
`var c = a+ " " + b;`
`Console.log(c); //outputs Hello John;`


In ES6 concatenation and interpolation is done by backtick “ in a single line. To interpolate a variable simply put in to {} braces forwarded by $ sign.>/p>

// In ES6
`let a="Hello";`
`let b="John";`
`let c=`${a} ${b}`;`
`console.log(c); //outputs Hello John;`

# NodeJS

### What is Node.js?
Node.js is a very powerful JavaScript based platform or framework which is built on Google Chrome's JavaScript V8 Engine.
or
Node.js is a Server side scripting which is used to build scalable programs. Its multiple advantages over other server side languages, the prominent being non-blocking I/O.

### How node.js works?
Node.js works on a v8 environment, it is a virtual machine that utilizes JavaScript as its scripting language and achieves high output via non-blocking I/O and single threaded event loop.

### What do you mean by the term I/O ?
I/O is the shorthand for input and output, and it will access anything outside of your application. It will be loaded into the machine memory to run the program, once the application is started.

### Why to use Node.js?
It is used to develop I/O intensive web applications like video streaming sites, single page applications (SPA) and other web applications. Node.js is open source and used by thousands of developers around the world.

### What does event-driven programming mean?
In computer programming, event driven programming is a programming paradigm in which the flow of the program is determined by events like messages from other programs or threads. It is an application architecture technique divided into two sections 1) Event Selection 2) Event Handling

### Where can we use node.js?
Node.js can be used for the following purposes
a)      Web applications ( especially real-time web apps )
b)      Network applications
c)       Distributed systems
d)      General purpose applications

### What are the two types of API functions in Node.js ?
The two types of API functions in Node.js are
a)      Asynchronous, non-blocking functions
b)      Synchronous, blocking functions

### What are the features of Node.js?
Below are the features of Node.js –
1. Very Fast
1. Event driven and Asynchronous 
1. Single Threaded but highly Scalable

### Why Node.js is single threaded?
For async processing, Node.js was created explicitly as an experiment. It is believed that more performance and scalability can be achieved by doing async processing on a single thread under typical web loads than the typical thread based implementation.

### What are the pros and cons of Node.js?
Pros:
a)      If your application does not have any CPU intensive computation, you can build it in Javascript top to bottom, even down to the database level if you use JSON storage object DB like MongoDB.
b)      Crawlers receive a full-rendered HTML response, which is far more SEO friendly rather than a single page application or a websockets app run on top of Node.js.

Cons:
a)       Any intensive CPU computation will block node.js responsiveness, so a threaded platform is a better approach.
b)      Using relational database with Node.js is considered less favourable

### What is the command that is used in node.js to import external libraries?
Command “require” is used for importing external libraries, for example, “var http=require (“http”)”.  This will load the http library and the single exported object through the http variable.

### 5) Explain REPL in Node.js?
REPL stands for Read Eval Print Loop. Node.js comes with bundled REPL environment which performs the following desired tasks –
1. Eval
1. Print
1. Loop
1. Read

### Explain NPM in Node.js?
NPM stands for Node Package Manager (npm) and there are two functionalities which NPM takes care of mainly and they are –
1. Online repositories for node.js modules or packages, which can be searched on search.nodejs.org
1. Dependency Management, Version Management and command line utility for installing Node.js packages.

### What is ‘Callback’ in node.js?
Callback function is used in node.js to deal with multiple requests made to the server. Like if you have a large file which is going to take a long time for a server to read and if you don’t want a server to get engage in reading that large file while dealing with other requests, call back function is used. Call back function allows the server to deal with pending request first and call a function when it is finished.

### Explain callback in Node.js?
Callback is called once the asynchronous operation has been completed. Node.js heavily uses callbacks and all API’s of Node.js are written to support callbacks.

### How Node.js can be made more scalable?
Node.js works good for I/O bound and not CPU bound work. For instance if there is a function to read a file, file reading will be started during that instruction and then it moves onto next instruction and once the I/O is done or completed it will call the callback function. So there will not be any blocking.

### Explain Package.JSON?
This will be present in the root directory of any Node module/application and will be used to define the properties of a package.

### Explain “Callback hell”?
“Callback hell” will be referred to heavily nested callbacks which has become unreadable or unwieldly

### What are “Streams” in Node.JS?
“Streams” are objects which will let you read the data from source and write data to destination as a continuous process.

### Explain “Console” in Node.JS?
“Console” is a global object and will be used for printing to stderr and stdout and this will be used in synchronous manner in case of destination is either file or terminal or else it is used in asynchronous manner when it is a pipe

### What you mean by “process”?
“process” is a global object and will be used to represent a node process.

### NodeJS is client side server side language?
NodeJS is a runtime system, which is used for creating server-side applications.

### What are the advantages of NodeJS?
Below are the list of advantages of NodeJS –
1. Javascript – It’s a javascript which can be used on frontend and backend.
1. Community Driven - NodeJS has great open source community which has developed many excellent modules for NodeJS to add additional capabilities to NodeJS applications.

### What you mean by JSON?
JavaScript Object Notation (JSON) is a practical, compound, widely popular data exchange format. This will enable JavaScript developers to quickly construct APIs.



