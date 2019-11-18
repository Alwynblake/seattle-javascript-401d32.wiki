


React hello world
> https://reactjs.org/docs/hello-world.html

* JSX is a syntax extension to JavaScript. It’s recommend using it with React to describe what the UI should look like. 

* When React sees an element representing a user-defined component, it passes JSX attributes to this component as a single object. We call this object “props”.

* For example, this code renders “Hello, Sara” on the page:

``` 
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

const element = <Welcome name="Sara" />;
ReactDOM.render(
  element,
  document.getElementById('root')
);
```

* A recap of what happened in the example above:

1.	We call ReactDOM.render() with the <Welcome name="Sara" /> element.
2.	React calls the Welcome component with {name: 'Sara'} as the props.
3.	Our Welcome component returns a <h1>Hello, Sara</h1> element as the result.
4.	React DOM efficiently updates the DOM to match <h1>Hello, Sara</h1>


## Extracting Components

•	Don’t be afraid to split components into smaller components.
•	For example, consider this Comment component: 


```
function Comment(props) {
  return (
    <div className="Comment">
      <div className="UserInfo">
        <img className="Avatar"
          src={props.author.avatarUrl}
          alt={props.author.name}
        />
        <div className="UserInfo-name">
          {props.author.name}
        </div>
      </div>
      <div className="Comment-text">
        {props.text}
      </div>
      <div className="Comment-date">
        {formatDate(props.date)}
      </div>
    </div>
  );
}
```

•	It accepts author (an object), text (a string), and date (a date) as props, and describes a comment on a social media website.
•	This component can be tricky to change because of all the nesting, and it is also hard to reuse individual parts of it. Let’s extract a few components from it.
•	First, extract Avatar:

```
function Avatar(props) {
  return (
    <img className="Avatar"
      src={props.user.avatarUrl}
      alt={props.user.name}
    />
  );
}
```

•	The Avatar doesn’t need to know that it is being rendered inside a Comment. This is why we have given its prop a more generic name: user rather than author.
•	We recommend naming props from the component’s own point of view rather than the context in which it is being used.
•	We can now simplify Comment a tiny bit: 


```
function Comment(props) {
  return (
    <div className="Comment">
      <div className="UserInfo">
        <Avatar user={props.author} />
        <div className="UserInfo-name">
          {props.author.name}
        </div>
      </div>
      <div className="Comment-text">
        {props.text}
      </div>
      <div className="Comment-date">
        {formatDate(props.date)}
      </div>
    </div>
  );
}
```

•	Next, we extract a UserInfo component that renders an Avatar next to the user’s name:

```
function UserInfo(props) {
  return (
    <div className="UserInfo">
      <Avatar user={props.user} />
      <div className="UserInfo-name">
        {props.user.name}
      </div>
    </div>
  );
}
```

•	This lets us simplify Comment even further:

```
function Comment(props) {
  return (
    <div className="Comment">
      <UserInfo user={props.author} />
      <div className="Comment-text">
        {props.text}
      </div>
      <div className="Comment-date">
        {formatDate(props.date)}
      </div>
    </div>
  );
}
```

### Handling events
https://reactjs.org/docs/handling-events.html