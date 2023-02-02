React, unlike Vue, is not a framework but a library. The concept is similar to frameworks in that you compose pages using components. Vue uses reactivity to load and update things in the template. Ironically, React doesn't use this kind of reactivity to update the template, instead it creates states, which it then updates.  
React doesn't work with the `<template>`, `<script>` and `<style>` tags like Vue. Instead it uses something called JSX to return the HTML tags from functions. JSX is a combination of Javascript and XML language. This is one of the reasons why Vue is usually a lot easier to learn compared to React, since React doesn't have the usual HTML structure. Re-using the same concept as before, let's create a random number generator just like we did with Vue, except now in React. 
```js
import React, { useState } from "react";

function Rng() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Random number generator</h1>
      <button onClick={() => setCount(Math.random())}>Generate</button>
      <p>{count}</p>
    </div>
  );
}

export default Rng;
```
Because React is a library and not a framework, you work in a normal .js file and have to import React whenever you want to use it in a new file.  
Next thing we do is create a function called Rng(). The `useState(0)` is used to declare the initial state variable. The `count` is used to refer to the variable and `setCount` is used to update the state of this variable.  
Next we write the return statement. As mentioned earlier, this is where the JSX goes. JSX looks very similar to HTML, but there's a few small differences. For example if you want to add a class to an element, you use `className` instead of `class`.  
We write the title, button and number that will be generated. Similarly to Vue, we bind the event listener to the button itself, this time with `onClick`. Inside this we call on `setCount` to update the value of `count` with `Math.random()`.  
Then we load the `count` inside the `<p>` tag.
Lastly, we export the function. This is important when you want to use it as component in other files. In order to use it in other files, you have to import it just like we imported React in this component. Then you render the component into the page like so:  
```js
import React from "react";
import ReactDOM from "react-dom/client";
import "./index.css";
import Rng from "./components/Rng";

// ========================================

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<Rng />);
```
Now the Rng component is being rendered into the browser and we can use it to generate numbers!

<img width="259" alt="image" src="https://user-images.githubusercontent.com/74138768/215808824-0131c325-1b59-4212-9fef-0d8215f828be.png">

This is one way to write a component, but theres another. We used a function here, but the other way is to write a class. Converting this function to a class will look like this:

```js
class Rng extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count: 0,
    };
  }

  render() {
    return (
      <div>
        <h1>Random number generator</h1>
        <button onClick={() => this.setState({ count: Math.random() })}>
          Generate
        </button>
        <p>{this.state.count}</p>
      </div>
    );
  }
}

export default Rng;
```
The result in the browser is the same, it's largely a matter of preference which method you use. The class method used to be superior due to functions not being able to use hooks like useState(), but this was changed with an update so now both can use it. The differences between the two are quite small, but still worth mentioning. 
- Functions tend to be shorter to write, which helps readability and accessibility.  
- Classes can use the `extends` keyword, which lets you extend variables and functions in the class scope to child components. Functions however only allow use of inner variables inside the function.

### Components & props  
Lastly, let's add the rounded number to the generator. Just like with the Vue example, we'll do this with a seperate component. We'll be working with the function method again from now on to keep things more organized.

**Rounded.js**
```js
import React from "react";

function Rounded(props) {
  const roundedNmb = Math.round(props.number * 100) / 100;

  return (
    <div>
      <p>{roundedNmb}</p>
    </div>
  );
}

export default Rounded;
```
Here we create a new `Rounded` component that takes the number generated and rounds it. Most of this code speaks for itself, the `props` is what will contain the number generated in the parent file. `Math.round` is used to round the number, then this value is returned in a `<p>`.  
Next thing we need to do is to load this component and pass the number to it. This will happen in the previous file.  

```js
import React, { useState } from "react";
import Rounded from "./Rounded";

function Rng() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Random number generator</h1>
      <button onClick={() => setCount(Math.random())}>Generate</button>
      <p>{count}</p>
      <Rounded number={count} />
    </div>
  );
}

export default Rng;
```
First we have to import the component to this file, then we can return it anywhere as a JSX tag. We pass the prop to it as `number`. When doing so, the `number` will be added to the `prop` parameter in Rounded.js, so to access it, we need to do `props.number`.  
The generator should now properly show the rounded number whenever a new number is generated.  
Because we set a default state for `count`, the rounded value here doesn't show NaN on initial load, instead it just shows 0. When the initial load is always going to be 0 though, this doesn't really add much value, so lets hide both these numbers until the button is pressed and a new value is generated
```js
render() {
    return (
      <div>
        <h1>Random number generator</h1>
        <button onClick={() => this.setState({ count: Math.random() })}>
          Generate
        </button>
        {count !== 0 && <><p>{count}</p><Rounded number={count} /></>}
      </div>
    );
  }
```
In this block we basically create a condition that checks if `count` is not 0. The last part is an expression, which returns if the initial condition was true. If not, this part is skipped. The empty tags around the expression are used to group the two elements into one single expression. Now it won't show the two numbers anymore.

This was a short tutorial about the basics of React. Again, there's much more to learn about this but you can find the documentation about it online.  
