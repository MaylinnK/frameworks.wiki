One of the frameworks I'll be talking about is Vue. Vue is a Javascript framework that can be used to build UI interfaces through the use of components. The structure of Vue files is very similar to HTML files in that it consists of elements. Just like how you can write elements, scripts and styles in HTML, you have a `<template>`, `<script>` and `<style>` in Vue. The order of the tags is a matter of preference, so anything works.  
Inside the `<style>` you write any styling as you would with a normal CSS file. In the `<script>` you write any functions you need to show the data in `<template>`. Then in the `<template>` you write normal HTML with the variable containing whatever data you want to display.  
In Vue, you work with something called reactivity. In a nutshell, reactivity means that a variable is always kept up-to-date. If a value in a reactive function changes, the function is automatically rerun and the end result is instantly updated in the template.  
Let's try it out with some simple code.

```vue
<script>
 import { ref } from 'vue'
 export default {
   name: 'counter'
   setup() {
     const counter = ref()
     function count() {
       counter.value = Math.random()
     }
     return {
       counter,
     }
   },
 }
</script>
```  
Going through the code, the first thing that happens is importing the ref() from vue. This is necessary to use it later. `export default()` is where we will write the functions and component definitions, starting with the latter. As we're working on a counter component, that's what the `name:` will be.  
Inside the `setup()` is where the functions will go. Basically, anything written in here will be run as a normal JS script.  
Next we use the previously imported ref() to define the `counter` variable. This makes the variable reactive. Reactive variables are accessed through varName.value, which is pretty important when trying to modify the contents of the variable. This is something we do in the next function.