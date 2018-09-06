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

* A React application can be seen as a **component tree** having one root component (App or App.js) and a potentially infinite amount of nested child components.
* Every component must return or render **JSX** code. This defines the HTML code React will render to the DOM.
  * JSX **is not** HTML. It is "syntactic sugar" for JavaScript which allows you to write HTML-like code instead of several `React.createElement();` calls.
  * Every component has a built-in `render()` method that calls `React.createElement()` on every JSX element inside of it automatically.
* JSX does yield some restrictions:
  * Because JavaScript has certain reserved keywords that cannot be used in JSX. For example, to assign a class to a JSX element, `className` must be used rather than `class`.
```javascript
    <div className="App">
```
  * Each `return()` method can only contain **one root element**. This means in order to return multiple adjacent elements with a single `return()` method, a higher-order component (HOC) must be used as a wrapper.
    * An example of this can be seen in the repository `src\hoc\Auxiliary.js` which simply returns the child elements within it. An example usage of this HOC can be seen below.
```javascript
class App extends Component {
  render() {
    return (
      <Auxiliary>
        <div className="App">
          <h1>This is a React App</h1>
        </div>
      </Auxiliary>
    )
  }
}
```

## Create-React-App Notes
* After cloning the repository to your local machine, navigate to the folder in your terminal/command line and type `npm install`. This will install all dependencies that were not pushed to GitHub thanks to the .gitignore file.
* After `npm install` is finished, you can run the command `npm start` which will launch the development environment as well as open the live preview in your default web browser which will update every time a file in the folder is modified and saved.
* If you would like to shut down the server without closing the terminal window, you can press `CTRL+C` twice.

## Useful Notes/Common Practices
### React
* Every React component has a built-in **props.children** argument.
* Method references can be passed as props to other components.

* Both Firefox and Chrome have a React Developer Tools plugin that makes live development much easier.
* If you are using Visual Studio Code as an IDE, there are some very helpful extensions.
  * **Icons Pack**: [Material Icons](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)
  * **Syntax Highlighting**: [Sublime Babel](https://marketplace.visualstudio.com/items?itemName=joshpeng.sublime-babel-vscode)

### ES6/ES7 JavaScript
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