### Application State

## Redux
> https://www.freecodecamp.org/news/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6/

Free download: >https://gumroad.com/d/99032e9b162659b77a1619dffc72ae53

* The CASHIER is to the bank what the REDUCER is to REDUX 
* Whenever you need to change/update the state of your Redux application, you need to dispatch an action. 
* To update the state of your application (like you do with setState in React,) your actions must always be sent off (DISPATCHED) to the reducers to get your NEW STATE. 
* The most important Redux actors are: THE STORE, THE REDUCER, and an ACTION. 



## Testing with redux and enzyme

>https://medium.com/netscape/testing-a-react-redux-app-using-jest-and-enzyme-b349324803a9


Install dependencies:
```js
"dependencies": {
"babel-preset-es2015": "^6.18.0",
"babel-preset-react": "^6.16.0",
"babel-preset-stage-0": "^6.16.0",
"react": "^15.4.1",
"react-dom": "^15.4.1",
"react-redux": "^5.0.1",
"redux": "^3.6.0"
},
"devDependencies": {
"babel-jest": "^18.0.0",
"babel-loader": "^6.2.10",
"babel-plugin-transform-decorators-legacy": "^1.3.4",
"enzyme": "^2.7.0",
"jest": "^18.1.0",
"react-addons-test-utils": "^15.4.1",
"react-test-renderer": "^15.4.1",
"redux-mock-store": "^1.2.1",
"webpack": "^1.14.0",
"webpack-dev-server": "^1.16.2"
}
```
* Run tests:
`yarn test`

* Connected Components:
`import ConnectedHome,{Home} from '../src/js/components/Home`
` import configureStore from 'redux-mock-store`


```js
//*******************************
	describe('>>>H O M E --- REACT-REDUX (Shallow + passing the {store} directly)',()=>{
	    const initialState = {output:100}
	    const mockStore = configureStore()
	    let store,container
	

	    beforeEach(()=>{
	        store = mockStore(initialState)
	        container = shallow(<ConnectedHome store={store} /> )  
	    })
	

	    it('+++ render the connected(SMART) component', () => {
	       expect(container.length).toEqual(1)
	    });
	

	    it('+++ check Prop matches with initialState', () => {
	       expect(container.prop('output')).toEqual(initialState.output)
	    });
	

	});

```

* Testing with actual store:-

```js
//*************************************
describe('>>>H O M E --- REACT-REDUX (actual Store + reducers) more of Integration Testing',()=>{
    const initialState = {output:10}
    let store,wrapperbeforeEach(()=>{
        store = createStore(calculatorReducers)
        wrapper = mount( <Provider store={store}><ConnectedHome /></Provider> )
    })it('+++ check Prop matches with initialState', () => {
        store.dispatch(addInputs(500))
       expect(wrapper.find(Home).prop('output')).toBe(500)
    });});
```


## Testing reducers

> https://medium.com/@netxm/testing-redux-reducers-with-jest-6653abbfe3e1

```js
import reducer from './getPostReducer';
	import * as actions from '../actions/posts/getPost';
	import { UPDATE_POST_SUCCESS } from '../actions/posts/updatePost';
	import expect from 'expect';
	import getPostMock from '../mocks/getPostMock';
	

	describe('post reducer', () => {
	  it('should return the initial state', () => {
	    expect(reducer(undefined, {})).toEqual({});
	  });
	

	  it('should handle GET_POST_START', () => {
	    const startAction = {
	      type: actions.GET_POST_START
	    };
	    // it's empty on purpose because it's just starting to fetch posts
	    expect(reducer({}, startAction)).toEqual({});
	  });
	

	  it('should handle GET_POST_SUCCESS', () => {
	    const successAction = {
	      type: actions.GET_POST_SUCCESS,
	      post: getPostMock.data, // important to pass correct payload, that's what the tests are for ;)
	    };
	    expect(reducer({}, successAction)).toEqual(getPostMock.data);
	  });
	

	  it('should handle UPDATE_POST_SUCCESS', () => {
	    const updateAction = {
	      type: UPDATE_POST_SUCCESS,
	      post: getPostMock.data,
	    };
	    expect(reducer({}, updateAction)).toEqual(getPostMock.data);
	  });
	

	  it('should handle GET_POST_FAIL', () => {
	    const failAction = {
	      type: actions.GET_POST_FAIL,
	      error: { success: false },
	    };
	    expect(reducer({}, failAction)).toEqual({ error: { success: false } });
	  });
	});
import reducer from './getPostReducer';
	import * as actions from '../actions/posts/getPost';
	import { UPDATE_POST_SUCCESS } from '../actions/posts/updatePost';
	import expect from 'expect';
	import getPostMock from '../mocks/getPostMock';
	

	describe('post reducer', () => {
	  it('should return the initial state', () => {
	    expect(reducer(undefined, {})).toEqual({});
	  });
	

	  it('should handle GET_POST_START', () => {
	    const startAction = {
	      type: actions.GET_POST_START
	    };
	    // it's empty on purpose because it's just starting to fetch posts
	    expect(reducer({}, startAction)).toEqual({});
	  });
	

	  it('should handle GET_POST_SUCCESS', () => {
	    const successAction = {
	      type: actions.GET_POST_SUCCESS,
	      post: getPostMock.data, // important to pass correct payload, that's what the tests are for ;)
	    };
	    expect(reducer({}, successAction)).toEqual(getPostMock.data);
	  });
	

	  it('should handle UPDATE_POST_SUCCESS', () => {
	    const updateAction = {
	      type: UPDATE_POST_SUCCESS,
	      post: getPostMock.data,
	    };
	    expect(reducer({}, updateAction)).toEqual(getPostMock.data);
	  });
	

	  it('should handle GET_POST_FAIL', () => {
	    const failAction = {
	      type: actions.GET_POST_FAIL,
	      error: { success: false },
	    };
	    expect(reducer({}, failAction)).toEqual({ error: { success: false } });
	  });
	});
```
