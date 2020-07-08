# Overview

In this page, I will walk you through our process for implementing the filter buttons of our application.

As was probably mentioned before, the front-end team during the first sprint of this project made very heavy use of the NgRx framework and Redux design patterns when organizing this app. The benefits of using NgRx include 

 - Clearer picture of what is going on, since our data-binding and event-handling takes place in one store object.
 - Better testability, as we can just test whether a component dispatched a particular action rather than testing whether the action itself occurred.
 - If you install Redux DevTools extension in your browser, every action dispatched is logged automatically, so debugging is easier.

That being said, NgRx code might be hard to understand to those who are picking up the project after the first sprint. If you are an associate who is picking up this project after my sprint, my advice to you is to spend some time reading up on Redux design principles and @ngrx/store, @ngrx/store-devtools, @ngrx/effects and @ngrx/router-store pages in the documentation.

My team did a lot of work in the last couple of days of our sprint to get everything to connect to the back end. Thus, we don't have a lot of comments or tests in our code. 
The purpose of these and other articles is to explain our thought process, which ranges between different files, so that the following sprint can understand our process.

# What is a filter button

Our code is currently hosted here - [http://qcforce-frontend.s3-website.us-east-2.amazonaws.com](http://qcforce-frontend.s3-website.us-east-2.amazonaws.com). 

If you go to the website, and click on Reports in the header menu, you see the following page

(Image here)

In particular, up top you see the filter buttons, or filter navitems.

(Image here)