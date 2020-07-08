# Overview

In this article, I will talk about how we set up our configuration for NgRx. 

As was probably mentioned before, the front-end team during the first sprint of this project made very heavy use of the NgRx framework and Redux design patterns when organizing this app. The benefits of using NgRx include

 - Clearer picture of what is going on, since our data-binding and event-handling takes place in one store object.
 - Better testability, as we can just test whether a component dispatched a particular action rather than testing whether the action itself occurred.
 - If you install Redux DevTools extension in your browser, every action dispatched is logged automatically, so debugging is easier.

That being said, NgRx code might be hard to understand to those who are picking up the project after the first sprint. If you are an associate who is picking up this project after my sprint, my advice to you is to spend some time reading up on Redux design principles and @ngrx/store, @ngrx/store-devtools, @ngrx/effects and @ngrx/router-store pages in the documentation.

I will also write wiki pages for you, for more in-depth look at how this front-end works.

In this article, we will talk about 

 - what Ngrx packages we used
 - how we defined our state, actions, reducers, selectors, effects
 - how we registered the reducers and effects in `app.module.ts`
 - the directory structure of `src/app/store` 