You can follow the documentation on the Tailwind CSS website to install this CSS framework: https://tailwindcss.com/docs/installation  
When using Tailwind CSS you don't need to use any `<style>` tags or write any selectors like in CSS. Instead you go straight to the element you want to give a certain styling and give it a class. Writing the CSS shown on the Vue page in Tailwind CSS would look something like this:  

**Standard CSS**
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
**Tailwind CSS**
```vue
<template>
  <div>
    <nav-bar />
    <section class="flex flex-col items-center mt-24" >
      <h1>Random number generator</h1>
      <button class="bg-lightgrey my-5 py-1.5 px-7 rounded-3xl" @click="rng">Generate</button>
      <p>{{ randoNumber }}</p>
    </section>
  </div>
</template>
``` 
The classes have styles attached to them, letting you style them accordingly. For responsive design, you can use something called responsive breakpoints. Instead of writing a mediaquery with a certain number of pixels, you can simply write `lg:flex`. This would apply the `display: flex` style as long as the screen is above 1024px wide. There's a number of set breakpoints like these that you can use to make your website more responsive. All of which can be found in the Tailwind CSS documentation. 

Especially when working with big websites and in teams its very useful to use Tailwind CSS instead of standard CSS. There's no need to write long, extremely specific selectors to get to the element you're looking for without conflicting with other elements/styles. The overall readability, and with that, accessibility is much better than a long CSS file.  
Because Tailwind doesn't work with the raw values like in normal CSS and instead has a new set value to use, it helps keep your website more consistent. In CSS its more temping to style something in exact amounts of pixels to make it fit just right, usually leading to a lot of elements having a slightly different values. In Tailwind theres only 1 value to use instead of having pixels, em, etc.  
The documentation for Tailwind's classes is pretty good and easy to navigate. Similar to learning CSS, it's a matter of just using it a lot to remember what class is attached to which style.
A downside about Tailwind is that inspecting elements in the browser looks less organized.  

**Tailwind CSS**  
![Schermafbeelding 2023-01-07 123006](https://user-images.githubusercontent.com/74138768/211148174-1b59236e-def6-4fb2-8d1b-cb153a4d1a72.png)

**Standard CSS**  
![Schermafbeelding 2023-01-07 123108](https://user-images.githubusercontent.com/74138768/211148430-2866c38e-e454-4da0-a828-1fdae9d34025.png)  
As you can see, instead of having a single or maybe 2 or 3 sections containing all the styles for that element, there's a long list of them. This is because each class applies a different style, so it's shown like this. It can be a little annoying when debugging, but it's something you get used to over time, plus you can always use the search option to find the style you're looking for.

Those are some of the ups and downs of using Tailwind CSS for styling. Whether you use this, standard CSS or some other way to style your elements is up to you. When working with multiple different files for just one page though, its definitely nice to have the relevant styles in that same file.

