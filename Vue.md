One of the frameworks I'll be talking about is Vue. Vue is a Javascript framework that can be used to build UI interfaces through the use of components. The structure of Vue files is very similar to HTML files in that it consists of elements. Just like how you can write elements, scripts and styles in HTML, you have a `<template>`, `<script>` and `<style>` in Vue. The order of the tags is a matter of preference, so anything works. Inside the `<style>` you write any styling as you would with a normal CSS file. In the `<script>` you write any functions you need to show the data in `<template>`. Then in the `<template>` you write normal HTML with the variable containing whatever data you want to display.  
In Vue, you work with something called reactivity. In a nutshell, reactivity means that a variable is always kept up-to-date. If a value in a reactive function changes, the function is automatically rerun and the end result is instantly updated in the template. Let's try it out with some simple code.

```js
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
```