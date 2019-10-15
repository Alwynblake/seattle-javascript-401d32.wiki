## Principal Topics


## Node Module Wrapper:
A. Before a module's code is executed, Node.js will wrap it with a function wrapper that looks like the following:

* (function(exports, require, module, __filename, __dirname) {
* // Module code actually lives in here
* });
### With this Node.js achieves a few things
* It keeps top-level variables (defined with var, const or let) scoped to the module rather than the global object.
* It helps to provide some global-looking variables that are actually specific to the module, such as:
1. The module and exports objects that the implementor can use to export values from the module.
2. The convenience variables __filename and __dirname, containing the module's absolute filename and directory path.


##  A gentle intro to tdd in js
B. "Pay attention. This is the most important step of all. Do not try to solve one big problem. You will cry. Instead, break it into sub-problems. These sub-problems are much easier to solve. Then, solve each sub-problem one by one. Begin with the simplest. Simplest means you know the answer (or are closer to that answer).After that, simplest means this sub-problem being solved doesn’t depend on others being solved. Once you solved every sub-problem, connect the dots."

### The 5 Whys and Hows:
4. The five whys are used for drilling down into a problem and the five hows are used to develop the details of a solution to a problem. Both are designed to bring clarity and refinement to a problem statement or a potential solution and get to the root cause or root solution.
> http://asq.org/healthcare-use/why-quality/five-whys.html