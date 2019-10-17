## Fs module docks
< https://nodejs.org/dist/latest-v6.x/docs/api/fs.html#fs_file_system

* The asynchronous form always takes a completion callback as its last argument. The arguments passed to the completion callback depend on the method, but the first argument is always reserved for an exception. If the operation was completed successfully, then the first argument will be null or undefined.
When using the synchronous form any exceptions are immediately thrown. You can use try/catch to handle exceptions or allow them to bubble up.

## Buffer API
* fs functions support passing and receiving paths as both strings and Buffers. The latter is intended to make it possible to work with filesystems that allow for non-UTF-8 filenames. For most typical uses, working with paths as Buffers will be unnecessary, as the string API converts to and from UTF-8 automatically.
* The listener callback provided to fs.watch() receives the returned FSWatcher's change events.

## Understanding error first callbacks
< https://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/

* fs.readFile() takes in a file path to read from, and calls your callback once it has finished. If all goes well, the file contents are returned in the data argument. But if somethings goes wrong (the file doesn’t exist, permission is denied, etc) the first err argument will be populated with an error object containing information about the problem.
* handle this error. You can throw your entire application to shutdown. Or if you’re in the middle of some asynchronous flow you can propagate that error out to the next callback. The choice depends on both the situation and the desired behavior.
* When a function passes its errors to a callback it no longer has to make assumptions on how that error should be handled.
 readFile() propagates it back for you to handle.


## Eloquent Javascript – chapter 11
< https://eloquentjavascript.net/Eloquent_JavaScript.pdf  

1. Asynchronicity - In a synchronous programming model, things happen one at a time. When you call a function that performs a long-running action, it returns only when the action has finished and it can return the result. This stops your program for the time the action takes. An asynchronous model allows multiple things to happen at the same time. When you start an action, your program continues to run. When the action finishes, the program is informed and gets access to the result (for example, the data read from disk). 

2. CallBacks - One approach to asynchronous programming is to make functions that perform a slow action take an extra argument, a callback function. The action is started, and when it finishes, the callback function is called with the result. As an example, the setTimeout function, available both in Node.js and in browsers, waits a given number of milliseconds (a second is a thousand milliseconds) and then calls a function.

3. Promises - In the case of asynchronous actions, you could, instead of arranging for a function to be called at some point in the future, return an object that represents this future event.
The easiest way to create a promise is by calling Promise.resolve. This function ensures that the value you give it is wrapped in a promise. If it’s already a promise, it is simply returned—otherwise, you get a new promise that immediately finishes with your value as its result. 

** let fifteen = Promise.resolve(15); fifteen.then(value => console.log(`Got ${value}`)); // → Got 15

4. Failure - promises have a catch method that registers a handler to be called when the promise is rejected, similar to how then handlers handle normal resolution. It’s also very much like then in that it returns a new promise, which resolves to the original promise’s value if it resolves normally and to the result of the catch handler otherwise. If a catch handler throws an error, the new promise is also rejected.

## Async/Await
< https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

1. The async function declaration defines an asynchronous function, which returns an AsyncFunction object. An asynchronous function is a function which operates asynchronously via the event loop, using an implicit Promise to return its result.

## Understanding Jest Mocks
< https://medium.com/@rickhanlonii/understanding-jest-mocks-f0046c68e53c

1. Mocking is a technique to isolate test subjects by replacing dependencies with objects that you can control and inspect. A dependency can be anything your subject depends on, but it is typically a module that the subject imports.
* For JavaScript mocking libraries: 
__ < https://github.com/testdouble/testdouble.js
__ < https://sinonjs.org/

* The goal for mocking is to replace something we don’t control with something we do.

2. There are three main types of module and function mocking in Jest:
* jest.fn: Mock a function
* jest.mock: Mock a module
* jest.spyOn: Spy or mock a function

