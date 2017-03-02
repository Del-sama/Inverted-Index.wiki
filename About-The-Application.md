#About The Application

- [Features](#features)
- [Dependencies](#dependencies)
- [Installation and Setup](#installation-and-setup)

**To use this application, upload any JSON file of your choice that has the format below:**

``` 
[
  {
    "title": "Alice in Wonderland",
    "text": "Alice falls into a rabbit hole and enters a world full of imagination."
  },
  {
    "title": "The Lord of the Rings: The Fellowship of the Ring.",
    "text": "An unusual alliance of man, elf, dwarf, wizard and hobbit seek to destroy a powerful ring."
  }
]
``` 
This application creates an Inverted Index from each text property of the JSON file. After creating the index, you can search for a word (or multiple words) in a single file or all files.

##Features

- Users should be able to click an 'Upload File' to upload book files
- Users should be able to click a 'Create Index' button to create an Inverted for uploaded files
- Users should be able to search through files that have been indexed
- A table similar to that displayed in the Inverted Index resource should be displayed when an Index is created
- All search results should be displayed in a similar format with the table displayed above
- The application will allow users upload a JSON file

##Dependencies

- [Node js](https://nodejs.org/en/) is a JavaScript runtime built on Chrome's V8 JavaScript engine.
- [Bootstrap](http://getbootstrap.com/) makes styling responsive web pages faster and easier.
- [Gulp](https://gulpjs.com)is a handy toolkit for automating painful or time-consuming tasks in your development workflow.
- [Mocha](https://mochajs.org/)is a feature-rich JavaScript test framework running on Node.js and in the browser used for asynchronous testing.
- [Chai](http://chaijs.com/) is a BDD / TDD assertion library for node and the browser that can be paired with any javascript testing framework.
- [Istanbul](https://istanbul.js.org/) instruments your ES5 and ES2015+ JavaScript code with line counters, so that you can track how well your unit-tests exercise your codebase.
- [Eslint](http://eslint.org/) provides a pluggable linting utility for JavaScript.
- [Hound CI](https://houndci.com/) comments on style violations in GitHub pull requests.
- [Travis CI](https://travis-ci.org/) a hosted continuous integration and delivery service for GitHub projects.
- [Express js](http://expressjs.com/) handles backend routing.
- [BrowerSync](https://browsersync.io/) allows synchronized browser testing.
- [Nodemon](https://nodemon.io/)monitors any changes in your source and restarts the browser.
- [Coveralls](https://coveralls.io/) shows the parts of your code that are not covered by your test suite.

##Installation and Setup
- Navigate to directory of choice on terminal.
- Clone this repository on that directory.

   - Using SSH;

     > git clone git@github.com:Andela-ddiei/inverted-index.git
   - Using HTTP;

     > https://github.com/Andela-ddiei/inverted-index.git
- Navigate  to the repo's folder on your computer.
``` cd inverted-index/ ```
- Ensure you have [Node.js](https://nodejs.org/en/) installed.
- Install the app's dependencies using npm. 
   ``` npm install```
- Run tests in your terminal.
   ``` npm test```
- Start the application.
   ``` npm start```
This launches the app on your default browser on http://localhost:3030



