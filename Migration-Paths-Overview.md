There are many ways to migrate from AngularJS to Angular and sometimes it can be challenging to know which path is right for you. Luckily, we have consolidated all the main paths we know of today for migrating and awesome tools to help you upgrade. Please update this list if you think we are missing an awesome tool needing to be shared with the upgrade community. When adding new tools to the list, please follow these simple guidelines.

### Guidelines

1. Include a link to the tool.
2. A short (1-3) sentence description of what the tool does, who maintains it (open source or private), and use case for the tool.
**Example**
     * [Angular.io](https://angular.io/) is an open source guide to the Angular framework. It provides documentation, resources, a blog, and more supported by Google. Helpful to any web developer building a large or small Angular application. 

## Migration Map

![diagram_ migration paths](https://user-images.githubusercontent.com/27384475/42713232-8fdd0a1a-86a3-11e8-9e3e-58613230b759.png)

## Paths Overview

There are several ways to migrate from AngularJS to Angular, whether it is incrementally upgrading, incrementally downgrading, or rewriting from scratch. Incrementally upgrading involves ngUpgrade, hybrid routing, and code conversion. Incrementally downgrading includes angular elements and hybrid routing. Keep in mind that you can use one or multiple of these migration paths for your application.

Here is a quick overview of each migration path to help you decide what is right for you. To learn more about each individual migration path, visit their pages found in the sidebar.

## Incremental Migration

Incremental migration allows AngularJS and Angular code to interoperate seamlessly. This means you don't have to do the upgrade work all at once, since there's a natural coexistence between the two frameworks during the transition period. This makes it possible to upgrade even large and complex applications without disrupting other business, because the work can be done collaboratively and spread over a period of time.

The incremental approach could be right for you if you find that you need to continue releasing new features while slowly migrating from AngularJS to Angular. Developers who are eager to begin using Angular, while still needing to maintain older AngularJS applications find that the incremental approach is more feasible. For large applications that would take years to rewrite, they depend on incremental migration techniques. 

While you can choose which migration path is best for your application and team, know that some paths are reliant on the use of other paths. For example, using a hybrid routing migration path is implemented in adjacent with ngUpgrade. Likewise, you can use code conversion tools to help prepare and execute ngUpgrade. 

#### Nrwl

Angular consulting from engineers who helped build Angular. We use our deep knowledge of the framework to help enterprise teams tackle tough architectural and AngularJS upgrade challenges at scale, and support them as they take their applications to production. Visit us at [nrwl.io](https://nrwl.io/) to see how we can help your team be successful with Angular.

### ngUpgrade

The ngUpgrade library in Angular is a very useful tool for upgrading anything but the smallest of applications. With it you can mix and match AngularJS and Angular components in the same application and have them interoperate seamlessly.

It is necessary to prepare and align AngularJS applications with Angular even before beginning the ngUpgrade process. These preparation steps are all about making the code more decoupled, more maintainable, and better aligned with modern development tools. 

### Angular Elements

### Hybrid Routing

### Code Conversion

You can use code converters to help with the incremental migration process. Though this technology is relatively new, automation can speed up the upgrading process and identify bugs. Check out these tools for code conversion:
* [Angular Copilot's](https://angulardoc.github.io/#/products) free version or premium software will convert your legacy app to an Angular app for you.
* [TypeWiz](https://github.com/urish/typewiz) to help convert your JavaScript code to Typescript by automatically including types where needed.
* [ng-lift](https://github.com/urish/ng-lift) takes component, rename all the files according to the angular CLI guidelines and upgrade the templates!

## Rewriting From Scratch

Though incremental migration can be great for large applications, smaller apps can find rewriting from scratch to be a simpler approach. Rewriting offers some unique benefits in that you can start new 

## Other

### ng-metadata

* Check out this github repo [ng-metadata](https://github.com/ngParty/ng-metadata) to use this opensource tool.