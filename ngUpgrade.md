The ngUpgrade library in Angular is a very useful tool for upgrading
anything but the smallest of applications. With it you can mix and match
AngularJS and Angular components in the same application and have them interoperate
seamlessly. That means you don't have to do the upgrade work all at once,
since there's a natural coexistence between the two frameworks during the
transition period.

Check out Sam Julien's helpful article on [Five Things I Wish I Had Known about ngUpgrade](http://onehungrymind.com/five-things-i-wish-i-had-known-about-ngupgrade/).

## How ngUpgrade Works

One of the primary tools provided by ngUpgrade is called the `UpgradeModule`.
This is a module that contains utilities for bootstrapping and managing hybrid
applications that support both Angular and AngularJS code.

When you use ngUpgrade, what you're really doing is *running both AngularJS and
Angular at the same time*. All Angular code is running in the Angular
framework, and AngularJS code in the AngularJS framework. Both of these are the
actual, fully featured versions of the frameworks. There is no emulation going on,
so you can expect to have all the features and natural behavior of both frameworks.

What happens on top of this is that components and services managed by one
framework can interoperate with those from the other framework. This happens
in three main areas: dependency injection, the DOM, and change detection.

## Upgrade for Performance

As described above, a main characteristic of `ngUpgrade` is ensuring that the AngularJS and Angular parts of a hybrid application interoperate seemlessly. This requires minimal effort from the developer, but may also result in more change detection cycles than would normally happen in a pure AngularJS or pure Angular application (as each framework tries to notify the other framework of any changes that it might or might not be interested in).

This shouldn't have any noticeable impact in most cases, but if an application is really large or runtime performance sensitive, `ngUpgrade` offers an alternative "mode" &mdash;often called `ngUpgradeLite`&mdash; which improves the performance of hybrid applications by putting more burden on the developer to propagate changes throughout the application. `ngUpgradeLite` still propagates changes in cases where it knows the other framework is probably interested (e.g. when a component's inputs change), but there will be cases where manual propagation is necessary.

The main difference with `ngUpgradeLite` is the use of the `downgradeModule()` helper instead of the `UpgradeModule` class. For more info on how to utilie `ngUpgradeLite` and how this affects hybrid application development check out the [Upgrade for Performance](https://angular.io/guide/upgrade-performance) guide.

## Preparation for ngUpgrade

It is necessary to prepare and align AngularJS applications with Angular 
even before beginning the ngUpgrade process. These preparation steps are all 
about making the code more decoupled, more maintainable, and better aligned
with modern development tools. That means in addition to making the ngUpgrade 
easier, you will also improve the existing AngularJS applications.

To lear more about ngUpgrade and the necessary preparation steps, please 
visit [ngUpgrade](https://angular.io/guide/upgrade#upgrading-from-angularjs-to-angular).

## Testing with ngUpgrade
Testing is a valuable safety measure when ensuring that the application does not break during the upgrade. E2E tests and Unit tests can be useful for this purpose. To learn more about the E2E and Unit tests, visit angular's [upgrading tests section](https://angular.io/guide/upgrade#appendix-upgrading-phonecat-tests).

If you run into some difficulties testing with ngUpgrade, visit some of the following github issues and example applications below: 

* [Broken protractor tests](https://github.com/angular/protractor/issues/4290)
* [Angular hybrid example application](https://github.com/mattwilson1024/angular-hybrid)
* [AngularJS unit tests fail with downgraded Angular components](https://github.com/angular/angular/issues/14263)

## Awesome Tools

#### Upgrading AngularJS with Sam Julien

Sam Julien has put together a comprehensive, step-by-step video course on ngUpgrade available at [UpgradingAngularJS.com](https://www.upgradingangularjs.com/). The course starts with an AngularJS 1.3 application and gradually walks you all the way through getting an application to best practices, moving to Webpack and TypeScript, and using ngUpgrade to migrate to Angular. Sam is also available for contracting and consulting.

#### Nrwl

Angular consulting from engineers who helped build Angular. We use our deep knowledge of the framework to help enterprise teams tackle tough architectural and AngularJS upgrade challenges at scale, and support them as they take their applications to production. Visit us at [nrwl.io](https://nrwl.io/) to see how we can help your team be successful with Angular.

#### TypeWiz
[TypeWiz](https://github.com/urish/typewiz) to help convert your JavaScript code to Typescript by automatically including types where needed.

#### ng-lift
[ng-lift](https://github.com/urish/ng-lift) takes component, rename all the files according to the angular CLI guidelines and upgrade the templates!