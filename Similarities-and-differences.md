We've talked a little about both Vue and React now. They serve similar purposes, but have some pretty big differences in how to use them.  
One big difference is that React is a library, while Vue is a framework. The easiest way to notice the difference between these is that in Vue, you use files that end in .vue. With React your files will just be .js. Vue files have their own file structure with the `<template>`, `<script>` and `<style>` tags, but with React, you are essentially just writing Javascript with some JSX.  

Using a library like React gives you a lot of freedom. React doesn't force the user to follow any guidelines, you can import the library whenever you need it but can choose to not do so if it isn't necessary.  
This is different when using a framework. Vue forces the user to follow the Vue structure. Take for example reactivity, you cannot show anything in the template unless it is reactive. This means this value will always automatically update when something changes and there is no manual way to prevent it. Because React doesn't force this, it makes it more flexible that way.  
On the other hand, you could also say Vue's reactivity helps the user automate things that would normally take more effort to build. This is why Vue is generally more recommmended for building less complicated applications. If you want to build something that has complicated implementations and flows, its better to use React's flexibility.  

Moving away from the technical facts a bit, React has been used longer than Vue. This means there's a larger community using it, leading to more support in terms of package/modules. React was made by Meta, the company that made Facebook and currently also owns Whatsapp and Instagram. This obviously gives the library more popularity as well. Facebook was also built on the React library, so it's safe to say that React has stable support from the developers and won't be abandoned any time soon.  
Vue on the other hand, was made by Evan You and his Vue team. This framework had a slower start due to not being made by an already popular company. The simpleness of the syntax is what is making it more and more attractive to new users. Vue is a lot easier to use than React, so even if someone has no experience with Vue, they could learn this within a week.  
In terms of finding people for a project, it's fairly easy for both React and Vue. React is the most used libraries in the world, so there's a lot of people with experience with this. Vue has less people, but as explained earlier, it is very easy to learn, while React is known to be much more complicated, also due to having bad documentation.

So quickly summarized: 

**Vue:**  
* +Good documentation
* +Fast and easy to learn
* +Still growing in popularity
* +Good for simpler projects
* -Less flexible than a library
* -Smaller community
* -Less packages/modules

**React:**  
* +Made by stable company
* +Large community
* +Easy to find new developers
* +Lots of packages/modules
* +Good for complicated projects
* +Flexible
* -Harder to learn
* -Bad documentation

Both have their strengths and weaknesses. Which one you use mainly depends on what kind of project you plan to work on.