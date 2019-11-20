### setState

* setState() is the only legitimate way to update state after the initial state setup. Let’s say we have a search component and want to display the search term a user submits.

```
import React, { Component } from 'react'

class Search extends Component {
  constructor(props) {
    super(props)

    state = {
      searchTerm: ''
    }
  }
}
```

*We’re passing an empty string as a value and, to update the state of searchTerm, we have to call setState().

```
setState({ searchTerm: event.target.value })
```
* Here, we’re passing an object to setState(). The object contains the part of the state we want to update which, in this case, is the value of searchTerm. React takes this value and merges it into the object that needs it. It’s sort of like the Search component asks what it should use for the value of searchTerm and setState() responds with an answer.

* This is basically kicking off a process that React calls reconciliation. The reconciliation process is the way React updates the DOM, by making changes to the component based on the change in state. When the request to setState() is triggered, React creates a new tree containing the reactive elements in the component (along with the updated state). This tree is used to figure out how the Search component’s UI should change in response to the state change by comparing it with the elements of the previous tree. React knows which changes to implement and will only update the parts of the DOM where necessary. This is why React is fast.
That sounds like a lot, but to sum up the flow:
•	We have a search component that displays a search term
•	That search term is currently empty
•	The user submits a search term
•	That term is captured and stored by setState as a value
•	Reconciliation takes place and React notices the change in value
•	React instructs the search component to update the value and the search term is merged in
* The reconciliation process does not necessarily change the entire tree, except in a situation where the root of the tree is changed like this:
```
// old
<div>
  <Search />
</div>

// new
<span>
  <Search />
</span>
```
* All <div> tags become <span> tags and the whole component tree will be updated as a result.
* The rule of thumb is to never mutate state directly. Always use setState() to change state. Modifying state directly, like the snippet below will not cause the component to re-render.
```
// do not do this
this.state = {
  searchTerm: event.target.value
}
```
* But what if we wanted to increment or decrement by 3 instead? We could try to call setState() three times in the handleDecrement and handleIncrement functions like this:
```
handleIncrement = () => {
  this.setState({ count: this.state.count + 1 })
  this.setState({ count: this.state.count + 1 })
  this.setState({ count: this.state.count + 1 })
}

handleDecrement = () => {
  this.setState({ count: this.state.count - 1 })
  this.setState({ count: this.state.count - 1 })
  this.setState({ count: this.state.count - 1 })
}
```

* If you are coding along at home, you might be surprised to find that doesn’t work.
## Functional vs Class-Components in React

```
function Welcome(props) {
return <h1>Hello, {props.name}</h1>;
}
```
* It’s just a function which accepts props and returns a React element.

```
class Welcome extends React.Component {
render() {
return <h1>Hello, {this.props.name}</h1>;
}
}
```

## Handling Events

>https://reactjs.org/docs/handling-events.html



