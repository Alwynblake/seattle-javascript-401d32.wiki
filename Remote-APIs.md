### Remote APIs
## Async actions

> https://redux.js.org/advanced/async-actions

* When you call an asynchronous API, there are two crucial moments in time: the moment you start the call, and the moment when you receive an answer (or a timeout).
* Each of these two moments usually require a change in the application state; to do that, you need to dispatch normal actions that will be processed by reducers synchronously. Usually, for any API request you'll want to dispatch at least three different kinds of actions:

**An action informing the reducers that the request began.**
The reducers may handle this action by toggling an `isFetching` flag in the state. This way the UI knows it's time to show a spinner.

**An action informing the reducers that the request finished successfully.**
The reducers may handle this action by merging the new data into the state they manage and resetting `isFetching`. The UI would hide the spinner, and display the fetched data.

**An action informing the reducers that the request failed.**
The reducers may handle this action by resetting `isFetching`. Additionally, some reducers may want to store the error message so the UI can display it.
You may use a dedicated status field in you

## Redux thunk
> https://alligator.io/redux/redux-thunk/
* Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object. That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.
The most common use-case for Redux Thunk is for communicating asynchronously with an external API to retrieve or save data. Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external API.
For instance, given the common example of a todo app, creating a new todo item normally involves first dispatching an action to indicate that a todo item creation as started, then, if the todo item is successfully created and returned by the external server, dispatching another action with the new todo item. In the case where there’s an error and the todo fails to be saved on the server, an action with the error can be dispatched instead.

Installation & Setup
```js
$ yarn add redux-thunk

# or, using npm:
$ npm install redux-thunk
```
* And now apply the middleware when creating your app’s store using Redux’s applyMiddleware:
```js
import React from 'react';
import ReactDOM from 'react-dom';
import { createStore, applyMiddleware } from 'redux';
import { Provider } from 'react-redux';
import thunk from 'redux-thunk';

import rootReducer from './reducers';
import App from './App';

// use applyMiddleware to add the thunk middleware to the store
const store = createStore(rootReducer, applyMiddleware(thunk));

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```


## Suspense(alpha/beta)
> https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8/
> https://www.youtube.com/watch?v=6g3g0Q_XVb4

* Suspense is a new React feature that was announced recently at the JSConf Conference in Iceland. It aims to help with handling async operations respectively in regard to CPU power and data fetching.
* Suspense allows you to defer rendering part of your application tree until some condition is met (for example, data from an endpoint or a resource is loaded).
* The key module that makes Suspense work is the createFetcher function. Available on npm as the simple-cache-provider, it works as outlined below:
•	In the render() method, read a value from the cache
•	If the value is already cached, the render continues like normal
•	If the value is not already cached, the cache throws an error
•	When the promise resolves, React continues from where it stopped

