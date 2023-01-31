When searching online about what frameworks are as a starting front-ender, you're gonna end up finding texts like:

'Using a software framework to develop applications lets you focus on the high-level functionality of the application. This is because any low-level functionality is taken care of by the framework itself.' 

You might as well be translating something from the bullshit generator. As a starting front-ender, this makes no sense.  
Especially when starting out writing static HTML pages, it can be confusing to understand what frameworks are for.  
So let's compare the two to see why frameworks are so useful.

When you start building a website based on a design, you usually start at the navigation bar. This is something thats the same on most pages of the website, so on static HTML pages, you would copy paste the code from one page to another. If something were to bug in this navigation bar, you will need to change it manually on every single page, which is obviously a huge pain.  
Another example would be for example styling. On websites, you tend to use the same styling to keep things consistent. On static HTML pages, you need to manually add this styling to each element on the website, including repeated designs.  
In frameworks, theres a fix for all these problems, components. Unlike how static HTML writes a single page in a single HTML file, frameworks compose a page using different components. This way if something goes wrong in for example the navigation bar, you can simply edit that component and it will adjust on all pages. And because you load in these components on multiple pages, there's no need to repeat the same styling if you use something like Tailwind to style elements. I'll explain more about this later.

![static vs framework graph](https://user-images.githubusercontent.com/74138768/210177352-d2f5f5e2-55a4-4607-b4b2-dfc41683c2bb.png)  
In this image you can see more clearly the structure of framework components. Each component is loaded in to compose a single page. In the Main.vue component theres a Gallery.vue component loaded in, which uses the Button.vue component. The HTML is loaded in each of the components, which makes it easier to debug and more organized when working in a team. 
In this way, frameworks also have files for ex. for fetching data. Multiple components might need this data, so it's fetched once and can then be imported in different components.  
Quickly explained, this is the use of frameworks when building websites. There's way more to explain in regards to the back-end perks of using a framework, but for a front-end developer just starting to learn about frameworks, this is something you can learn about later.