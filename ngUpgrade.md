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

To learn more about ngUgprade, visit [angular.io/guide/upgrade](https://angular.io/guide/upgrade).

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

To learn more about ngUpgrade and the necessary preparation steps, please 
visit [ngUpgrade](https://angular.io/guide/upgrade#upgrading-from-angularjs-to-angular).

## Testing with ngUpgrade
Testing is a valuable safety measure when ensuring that the application does not break during the upgrade. E2E tests and Unit tests can be useful for this purpose. To learn more about the E2E and Unit tests, visit angular's [upgrading tests section](https://angular.io/guide/upgrade#appendix-upgrading-phonecat-tests).

If you run into some difficulties testing with ngUpgrade, visit some of the following github issues and example applications below: 

* [Broken protractor tests](https://github.com/angular/protractor/issues/4290)
* [Angular hybrid example application](https://github.com/mattwilson1024/angular-hybrid)
* [AngularJS unit tests fail with downgraded Angular components](https://github.com/angular/angular/issues/14263)

## Awesome Tools

#### [TypeWiz](https://github.com/urish/typewiz)
TypeWiz to help convert your JavaScript code to Typescript by automatically including types where needed.

#### [ng-lift](https://github.com/urish/ng-lift)
ng-lift takes component, rename all the files according to the angular CLI guidelines and upgrade the templates!

#### [ngMigration Assistant](https://www.npmjs.com/package/ngma)
ngma will assist you in finding a migration path and identify which files need to be corrected to prepare for using ngUpgrade.

## Examples

#### [Todo App](https://github.com/angular-upgrade-examples/todo-app/)
This simple, component-based todo app starts out as an AngularJS app and is converted to a pure Angular app using the ngUpgrade library. Each commit is a step in the upgrade process.

#### [Phonecat ngUpgrade Example](https://angular.io/guide/upgrade#phonecat-upgrade-tutorial) 
The provided example in the angular.io docs to help exemplify the ngUgprading steps. 

#### [ng-rosetta project](https://github.com/thomsonreuters/FEF/tree/master/ng-rosetta) 
A series of projects to demonstrate the various changes required to evolve an AngularJS application to Angular.

#### [AngularJS to Angular](https://github.com/vizjerai/angularjs-to-angular)
An example application setting up an AngularJS application into a hybrid Angular application with tests. 