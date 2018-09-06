<div align="center"><img src="https://www.import.io/wp-content/uploads/2017/10/React-logo.png"/></div>





## React Features
* React uses the latest JavaScript features (known as ES6 or more recently, ES7)
  * Babel is the compiler that converts ES6/ES7 code to browser-friendly JS
* React makes handling UI state much easier, which allows for the easy development of single-page applications (SPA).
  * With an SPA, only **one** HTML page is produced and loaded, afterwards everything is managed by React and (re)rendered on the user's machine.
  * This also allows for extremely efficent and fast web applications.

## React Basics
* React is based upon **component** design for making user interfaces
  * A component can be compared to a lego brick, allowing us to build upon other components to make full web applications.

![React Components Example](https://i.imgur.com/h5E4048.png)
###### Photo by: Maximilian Schwarzmüller

## Useful Notes/Common Practices
* Use `let` or `const` instead of `var`
  * `let` is used for standard variables
  * `const` for constant, unchanging values
  * `var` still works, but it is recommended to avoid using it

* Use arrow functions to keep the scope of the `this` keyword
  * Example:
```javascript
//Normal function syntax
const myFunction = function(arg) {
    console.log(arg);
}

//Arrow function syntax
const myFunction = (arg) => {
    console.log(arg);
}


//If an arrow function has only one argument, the parentheses can be omitted
const myFunction = arg => {
    console.log(arg);
}

//If the function has no arguments, empty parentheses must be used
const myFunction = () => {
    console.log('arg');
}


//If the function is only returning a value, this can be used
const myFunction = arg => arg;

//Which is equal to:
const myFunction = arg => {
    return arg;
}
```
* Use the spread operator for pulling elements from an array or pulling properties from an object
  * Example
```javascript
const oldArray = [1, 2, 3];
const newArray = [...oldArray, 4, 5]; //This is now [1, 2, 3, 4, 5]


const oldObject = {
    name: 'Ryan'
};
const newObject = {
    ...oldObject,
    school: 'MSU'
};

//newObject becomes this:
{
    name: 'Ryan',
    school: 'MSU'
}
```
* Every React component has a built-in **props.children** argument
* Method references can be passed as props to other components

* Both Firefox and Chrome have a React Developer Tools plugin that makes live development much easier.