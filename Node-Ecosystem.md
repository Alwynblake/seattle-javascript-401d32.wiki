## Principal Topics


## Node Module Wrapper:
**A.** Before a module's code is executed, Node.js will wrap it with a function wrapper that looks like the following:

* (function(exports, require, module, __filename, __dirname) {
* // Module code actually lives in here
* });
### With this Node.js achieves a few things
* It keeps top-level variables (defined with var, const or let) scoped to the module rather than the global object.
* It helps to provide some global-looking variables that are actually specific to the module, such as:
1. The module and exports objects that the implementor can use to export values from the module.
2. The convenience variables __filename and __dirname, containing the module's absolute filename and directory path.


##  A gentle intro to tdd in js:
**B.** TDD is an approach to writing software where you write tests before you write application code. The basic steps are:
* Red: Write a test and make sure it fails.
* Green: Write the simplest, easiest possible code to make the test pass.
* Refactor: Optimise and/or simplify the application code, making sure that all the tests still pass.
* (These three steps form the TDD mantra: ‘red, green, refactor’).

### TDD strongly encourages one to:
1. Write tests; and
2. Write smaller, easier-to-understand units of code.

> https://jrsinclair.com/articles/2016/gentle-introduction-to-javascript-tdd-intro/

## Getting started with nodeJS on travisCI:
**c.**  The easiest way to specify Node.js versions is to use one or more of the latest releases in your .travis.yml

> https://docs.travis-ci.com/user/languages/javascript-with-nodejs