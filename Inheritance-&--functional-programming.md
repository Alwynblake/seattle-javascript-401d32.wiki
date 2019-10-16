## Inheritance

### 3 Different Kinds of Prototypal Inheritance: ES6+ Edition
* Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances.

1. Delegation / Differential Inheritance --`Object.create()` - In JavaScript, any function can create new objects. When it’s not a constructor function, it’s called a factory function:
 e.g.- 
* const proto = {
* hello () {
*   return `Hello, my name is ${ this.name }`;
* }
* };
* const greeter = (name) => Object.assign(Object.create(proto), {
* name
* });
* const george = greeter('george');
* const msg = george.hello();
* console.log(msg);

2. Cloning is a great way to store default state for objects: This process is commonly achieved using `Object.assign()`.
e.g.-
* const proto = {
* hello: function hello() {
* return `Hello, my name is ${ this.name }`;
* }
* };
* const george = Object.assign({}, proto, {name: 'George'});
* const msg = george.hello();
* console.log(msg); // Hello, my name is George

3. Functional Inheritance -- The primary advantage of using functions for extension is that it allows you to use the function closure to encapsulate private data. In other words, you can enforce private state.
> https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9

## Functional Programming
* Functional Programming avoids changing-state and mutable data.
https://eloquentjavascript.net/1st_edition/chapter6.html

