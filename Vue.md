One of the frameworks I'll be talking about is Vue. Vue is a Javascript framework that can be used to build UI interfaces through the use of components. The structure of Vue files is very similar to HTML files in that it consists of elements. Just like how you can write elements, scripts and styles in HTML, you have a `<template>`, `<script>` and `<style>` in Vue. The order of the tags is a matter of preference, so anything works.  
Inside the `<style>` you write any styling as you would with a normal CSS file. In the `<script>` you write any functions you need to show the data in `<template>`. Then in the `<template>` you write normal HTML with the variable containing whatever data you want to display.  
In Vue, you work with something called reactivity. In a nutshell, reactivity means that a variable is always kept up-to-date. If a value in a reactive function changes, the function is automatically rerun and the end result is instantly updated in the template.  
Let's try it out with some simple code.

```vue
<script>
 import { ref } from 'vue'
 export default {
  name: 'RandomNumberGenerator',
  setup() {
    const randoNumber = ref()
    function rng() {
      randoNumber.value = Math.random()
    }
    return {
      randoNumber,
      rng,
    }
  },
}
</script>
```  
Going through the code, the first thing that happens is importing the ref() from vue. This is necessary to use it later. `export default()` is where we will write the functions and component definitions, starting with the latter. As we're working on a random number generator component, that's what the `name:` will be.  
Inside the `setup()` is where the functions will go. Basically, anything written in here will be run as a normal JS script.  
Next we use the previously imported ref() to define the `randoNumber` variable. This makes the variable reactive. Reactive variables are accessed through varName.value, which is pretty important when trying to modify the contents of the variable. This is something we do in the next function. The function `rng()` randomly generates a new number updates the randoNumber value with it. That's it for the Vue script, next we can start writing the HTML in the template to show the number.

```vue
<template>
  <div>
    <nav-bar />
    <section>
      <h1>Random number generator</h1>
      <button @click="rng">Generate</button>
      <p>{{ randoNumber }}</p>
    </section>
  </div>
</template>
```  
Not getting too fancy with the design, we have a simple title for the generator, a button to generate the numbers and a `<p>` tag to show the number. The button has an @click binding, which is an eventlistener binding from Vue itself. We're binding the `rng` function to the click, so it will activate whenever someone clicks the button. After the button we use the `{{ }}` syntax to bind the randoNumber to the `<p>` tag. This is a reactive variable, so whenever the function is run, the number updates both in the variable and in the browser.  
Lastly, let's add some simple styling:

```vue 
<style>
button {
  background-color: lightgrey;
  margin: 20px 0;
  padding: 5px 30px;
  border-radius: 10px;
}

div section {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 100px;
}
</style>
```
This styling is written as standard CSS, so there's not much to explain here. Usually when using frameworks, you don't write a lot of CSS. Instead, you use CSS frameworks like Tailwind CSS to style elements. Since this isn't a very complicated CSS framework, I'll explain how this works briefly. Basically, you don't need to use any `<style>` tags or write any selectors like in CSS. Instead you go straight to the element you want to give a certain styling and give it a class. Writing the previously shown style in Tailwind CSS would look something like this:  
```vue
<template>
  <div>
    <nav-bar />
    <section>
      <h1>Random number generator</h1>
      <button @click="rng">Generate</button>
      <p>{{ randoNumber }}</p>
    </section>
  </div>
</template>
``` 