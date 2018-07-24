## Migration Map

![diagram_ migration paths](https://user-images.githubusercontent.com/27384475/42713232-8fdd0a1a-86a3-11e8-9e3e-58613230b759.png)

## Paths Overview

There are several ways to migrate from AngularJS to Angular, whether it is through incremental migration or rewriting entirely from scratch. Incremental migration is used in ngUpgrade, hybrid routing, angular elements, code conversion, and partial rewriting of code. Rewriting from scratch means learning Angular and writing your AngularJS application anew in Angular. Keep in mind that you can use one or multiple of these migration paths for your application.

Here is a quick overview of each migration path to help you decide what is right for you. To learn more about each individual migration path, visit their pages found in the sidebar.

## Incremental Migration

Incremental migration allows AngularJS and Angular code to interoperate seamlessly. This means you don't have to do the upgrade work all at once, since there's a natural coexistence between the two frameworks during the transition period. This makes it possible to upgrade even large and complex applications without disrupting other business, because the work can be done collaboratively and spread over a period of time.

The incremental approach could be right for you if you find that you need to continue releasing new features while slowly migrating from AngularJS to Angular. Developers who are eager to begin using Angular, while still needing to maintain older AngularJS applications find that the incremental approach is more feasible. For large applications that would take years to rewrite, they depend on incremental migration techniques. 

While you can choose which migration path is best for your application and team, know that some paths are reliant on the use of other paths. For example, using a hybrid routing migration path is implemented in adjacent with ngUpgrade. Likewise, you can use code conversion tools to help prepare and execute ngUpgrade. 

### [ngUpgrade](https://github.com/ellamaolson/ngMigration-Forum/wiki/ngUpgrade)

The ngUpgrade library in Angular is a very useful tool for upgrading anything but the smallest of applications. With it you can build a hybrid application where you can bootstrap your AngularJS application from an Angular application. This allows you to mix and match AngularJS and Angular components in the same application and have them interoperate seamlessly. 

Some applications will be easier to upgrade than others, and there are many ways to make it easier for yourself. It is necessary to prepare and align your AngularJS application with Angular even before beginning the upgrade process. These preparation steps are all about making the code more decoupled, more maintainable, and better aligned with modern development tools.

### Angular Elements

Angular elements are Angular components packaged as custom elements, a web standard for defining new HTML elements in a framework-agnostic way. Transforming a component to a custom element provides an easy path to creating dynamic HTML content in your Angular app. You can use these to either create new features or replace old AngularJS components with Angular components. 

With Angular elements, you can begin building your Angular app alongside downgrading Angular components into your existing AngularJS application. This incremental migration path offers easy transitioning between components through generic HTML elements. You will need to use ngUpgrade in conjunction with angular elements to upgrade services, providers, and dependency injection. 

### Routing

When developing Angular applications, you have the opportunity to build single-page applications (SPAs) using a router. SPAs load a single HTML page and dynamically updates the page as the user interacts with it. This in turn means that when you are migrating to Angular, you have to also migrate your router. There are a couple approaches to migrating your router, one is through hybrid routing and the other is a direct change. 

Hybrid routing means that you have both an AngularJS router and Angular router running at the same time on your application. This allows for an incremental migration through a hybrid application that hosts both frameworks at the same time, eventually leading to the final switch to your Angular router. The direct change approach means that you have two applications running at once, your AngularJS and Angular application and after upgrading all your AngularJS components to the Angular application, you switch to using the Angular router. This approach less commonly taken, though can be successful for smaller applications not needing a hybrid application. 

### Code Conversion

You can use code converters to help with the incremental migration process. Though this technology is relatively new, automation can speed up the upgrading process and identify bugs. Check out these tools for code conversion:

* [TypeWiz](https://github.com/urish/typewiz) to help convert your JavaScript code to Typescript by automatically including types where needed.
* [ng-lift](https://github.com/urish/ng-lift) takes component, rename all the files according to the angular CLI guidelines and upgrade the templates!

## Rewriting From Scratch

Though incremental migration can be great for large applications, smaller apps can find rewriting from scratch to be a simpler approach. Rewriting offers some unique benefits in that you can choose to do things differently this time and implement better practices along the way. You can restructure your application, refactor until your heart's content, and throw away unnecessary code. You have the safety of knowing that Angular is a support platform where you can get help in any stage of your process because there is so much more content today about developing Angular applications than ever before.

However, medium and large applications will have a difficulty with rewriting from scratch because they cannot spend years 


## Other

### ng-metadata

* Check out this github repo [ng-metadata](https://github.com/ngParty/ng-metadata) to use this opensource tool.