### The basics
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
Next we use the previously imported ref() to define the `randoNumber` variable. This makes the variable reactive. Reactive variables are accessed through varName.value, which is pretty important when trying to modify the contents of the variable. This is something we do in the next function. The function `rng()` randomly generates a new number and updates the randoNumber value with it. That's it for the Vue script, next we can start writing the HTML in the template to show the number.

```vue
<template>
  <div>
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
The generator should now look something like this:  
![Schermafbeelding 2023-01-06 095051](https://user-images.githubusercontent.com/74138768/210967590-959765f8-d080-4d4c-9f44-bb386d3d58ad.png)

This styling is written as standard CSS, so there's not much to explain here. Usually when using frameworks, you don't write a lot of CSS. Instead, you use CSS frameworks like Tailwind CSS to style elements. Since this isn't a very complicated CSS framework, I'll explain how this works on [this page.](https://github.com/MaylinnK/frameworks/wiki/Tailwind)

### Computed properties
In Vue, there's something called computed properties. These properties are similar to the randoNumber property in that they're reactive, but instead of using a static function call to change a reactive value, it uses a reactive function. When using `computed()`, any actions happening inside will automatically be rerun when a reactive value inside changes. To demonstrate this, let's add another variable called `rounded`. This variable will show the rounded version of the randomly generated number.  
```vue
<script>
import { ref, computed } from 'vue'
export default {
  name: 'RandomNumberGenerator',
  setup() {
    const randoNumber = ref()
    function rng() {
      randoNumber.value = Math.random()
    }
    const rounded = computed(() => {
      return Math.round(randoNumber.value * 100) / 100
    })
    return {
      randoNumber,
      rounded,
      rng,
    }
  },
}
</script>
```
First we import the `computed()` so we can use it. We create a new variable called `rounded` and define it using `computed()`. The external value used in this computed property is `randoNumber`, so whenever this number changes, `rounded` will be rerun. Now whenever the button is pressed, a new value is generated, showing both the exact number and the new rounded number. Theres just one little issue left, which is that the rounded value has no number to round if you haven't clicked the button yet, so it shows NaN.  
![Schermafbeelding 2023-01-07 180219](https://user-images.githubusercontent.com/74138768/211162246-a2d90166-7e42-466a-ae17-499116546981.png)

This can be fixed by using conditional rendering. Similar to how you can use an if-statement in Javascript for conditional functions, in frameworks you can use them for conditionally rendering certain elements in the template. 
```vue
<template>
  <div>
    <section class="flex flex-col items-center mt-24">
      <h1>Random number generator</h1>
      <button class="bg-lightgrey my-5 py-1.5 px-7 rounded-3xl" @click="rng">
        Generate
      </button>
      <p>{{ randoNumber }}</p>
      <p v-if="randoNumber" class="mt-4">Rounded value: {{ rounded }}</p>
    </section>
  </div>
</template>
```  
By using the v-if with a condition, this element is only loaded if the condition is true. Just like normal if-statements, theres also a `v-if-else` and a `v-else`. In this case, because the condition is not true until the button is pressed and `randoNumber` gains a value, the rounded value isn't shown until then.

### Props and components
The last thing I'll be explaining Vue is importing components with props. Props, short for properties, is basically data you send from one component/page to a child component. In this case, we'll be moving the rounded number into its own child component and send the randomly generated number to it as a prop.

**RoundedNumber.vue**
```vue
<template>
  <div>
    <p v-if="randoNumber" class="mt-4">Rounded value: {{ rounded }}</p>
  </div>
</template>
<script lang="ts">
import { computed } from 'vue'
export default {
  name: 'RoundedNumber',
  props: {
    randoNumber: {
      type: Number,
      default: null,
    },
  },
  setup(props) {
    const rounded = computed(() => {
      return Math.round(props.randoNumber * 100) / 100
    })
    return {
      rounded,
    }
  },
}
</script>
```
Moving the code for the rounded variable over to a different component will look something like this. With the `props: {}` you load in whatever props are sent to this component. You give them to the `setup()` as parameter, then you can use them like any other variable. Note that even though props are reactive and can be used in the template, you don't need to add `.value` at the end of them like with normal reactive variables, so we can remove that. Once thats done, we can import this component in the page file from before.

```vue
<template>
  <div>
    <nav-bar />
    <section class="flex flex-col items-center mt-24">
      <h1>Random number generator</h1>
      <button class="bg-lightgrey my-5 py-1.5 px-7 rounded-3xl" @click="rng">
        Generate
      </button>
      <p>{{ randoNumber }}</p>
      <rounded-number :rando-number="randoNumber" />
    </section>
  </div>
</template>

<script>
import { ref } from 'vue'
import RoundedNumber from '../components/RoundedNumber.vue'
export default {
  name: 'RandomNumberPage',
  components: {
    RoundedNumber,
  },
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
Here you see the component we created is being imported. After registering it as a component, we can use it in the template. To give the random number to the component, we have to bind it. The long way to write this would be `v-bind:rando-number: randoNumber`, but usually we use the shorthand method, which is just `:rando-number: randoNumber`. This way the component will be loaded in the same way as before. Dividing things into seperate components like this will keep your project organized and accessible when working in a team.

These are some of the basics of how to use Vue to build interfaces. There are more things to learn about it like for example lifecyle hooks, watchers and bindings, but those are also documented quite well in the official Vue documentation, which should be a little easier to understand now that you know a little more about what frameworks are.