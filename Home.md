Welcome to the qcforce-frontend wiki! 
This document was created on June 27, 2020.

Here I will give a list of all the libraries we used for this project in addition to Angular. 

This document is primarily intended for Revature Software Developers who pick up this project after us,
or anyone else who is interested.

We assume you know how to use Angular. Here is the link to the [Angular Docs](https://angular.io/docs) just in case.

The first thing is that this project uses NgRx.
NgRx is a library that helps to implement Redux principles in Angular projects.

If you don't know what Redux principles are, I recommend the link to the [Redux Docs](https://redux.js.org/introduction/three-principles/).
Finally, to know about NgRx, I recommend the [NgRx Docs](https://ngrx.io/docs).

For this project in particular, we used `@ngrx/store`, `@ngrx/store-devtools`, `@ngrx/effects` and `@ngrx/router-store`.

We also make heavy use of RxJs concepts, such as observables, piping and mappings. 
RxJs stands for Reactive Extensions for Javascript, and it is built in to any Angular app.
Please refer to [here](https://rxjs-dev.firebaseapp.com/guide/overview) for more on RxJs.

We also used [Ng2-Charts](https://valor-software.com/ng2-charts/) for the graph visuals, 
[Compodoc](https://compodoc.app/) to automatically generate documentation, and the built in Karma-Jasmine libraries for testing.

