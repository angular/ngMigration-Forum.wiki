The ngUpgrade library in Angular is a very useful tool for upgrading
anything but the smallest of applications. With it you can mix and match
AngularJS and Angular components in the same application and have them interoperate
seamlessly. That means you don't have to do the upgrade work all at once,
since there's a natural coexistence between the two frameworks during the
transition period.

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


## Preparation for ngUpgrade

It is necessary to prepare and align AngularJS applications with Angular 
even before beginning the ngUpgrade process. These preparation steps are all 
about making the code more decoupled, more maintainable, and better aligned
with modern development tools. That means in addition to making the ngUpgrade 
easier, you will also improve the existing AngularJS applications.

One of the keys to a successful upgrade is to do it incrementally,
by running the two frameworks side by side in the same application, and
porting AngularJS components to Angular one by one. This makes it possible
to upgrade even large and complex applications without disrupting other
business, because the work can be done collaboratively and spread over
a period of time. 

There are six key steps for preparing your app for ngUpgrade from AngularJS to Angular that fall under three categories. 

[Follow the AngularJS Style Guide](#follow-the-angularjs-style-guide)

1. [Rule of 1](#rule-of-1)
2. [Feature-By-Feature](#feature-by-feature)
    
[Language Updates](#language-updates)

3. [Using a Module Loader](#using-a-module-loader)
4. [Migrating to TypeScript](#migrating-to-typescript)
5. [Package Manager](#package-manager)
     
[Architectural Changes](#architectural-changes)

6. [Updating AngularJS](#updating-angularjs)


### Follow the AngularJS Style Guide

The [AngularJS Style Guide](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md)
collects patterns and practices that have been proven to result in
cleaner and more maintainable AngularJS applications. It contains a wealth
of information about how to write and organize AngularJS code - and equally
importantly - how **not** to write and organize AngularJS code.

Angular is a reimagined version of the best parts of AngularJS. In that
sense, its goals are the same as the AngularJS Style Guide's: To preserve
the good parts of AngularJS, and to avoid the bad parts. There's a lot
more to Angular than just that of course, but this does mean that
*following the style guide helps make your AngularJS app more closely
aligned with Angular*.

There are a few rules in particular that will make it much easier to do
*an incremental upgrade* using the Angular `upgrade/static` module:


#### Rule of 1
The [Rule of 1](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#single-responsibility)
states that there should be one component per file. This not only makes
components easy to navigate and find, but will also allow us to migrate
them between languages and frameworks one at a time. In this example application,
each controller, component, service, and filter is in its own source file.


#### Feature-By-Feature
The [Folders-by-Feature Structure](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#folders-by-feature-structure)
and [Modularity](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#modularity)
rules define similar principles on a higher level of abstraction. Different parts of the
application should reside in different directories and NgModules.

When an application is laid out feature per feature in this way, it can also be
migrated one feature at a time. For applications that don't already look like
this, applying the rules in the [AngularJS style guide](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md) is a highly recommended
preparation step. And this is not just for the sake of the upgrade - it is just
solid advice in general!

### Language Updates


#### Using a Module Loader
When you break application code down into one component per file, you often end
up with a project structure with a large number of relatively small files. This is
a much neater way to organize things than a small number of large files, but it
doesn't work that well if you have to load all those files to the HTML page with
&lt;script&gt; tags. Especially when you also have to maintain those tags in the correct
order. That's why it's a good idea to start using a *module loader*.

Using a module loader such as [SystemJS](https://github.com/systemjs/systemjs),
[Webpack](http://webpack.github.io/), or [Browserify](http://browserify.org/)
allows us to use the built-in module systems of TypeScript or ES2015.
You can use the `import` and `export` features that explicitly specify what code can
and will be shared between different parts of the application. For ES5 applications
you can use CommonJS style `require` and `module.exports` features. In both cases,
the module loader will then take care of loading all the code the application needs
in the correct order.

When moving applications into production, module loaders also make it easier
to package them all up into production bundles with batteries included.


#### Migrating to TypeScript
Since you will switching to Typescript for the Angular upgrade, it makes 
sense to bring in the TypeScript compiler even before the upgrade itself begins.
This means you can start using TypeScript features in your AngularJS code.

Since TypeScript is a superset of ECMAScript 2015, which in turn is a superset
of ECMAScript 5, "switching" to TypeScript doesn't necessarily require anything
more than installing the TypeScript compiler and renaming files from
`*.js` to `*.ts`. But just doing that is not hugely useful or exciting, of course.
Additional steps like the following can give us much more bang for the buck:

* For applications that use a module loader, TypeScript imports and exports
  (which are really ECMAScript 2015 imports and exports) can be used to organize
  code into modules.

* Type annotations can be gradually added to existing functions and variables
  to pin down their types and get benefits like build-time error checking,
  great autocompletion support and inline documentation.

* JavaScript features new to ES2015, like arrow functions, `let`s and `const`s,
  default function parameters, and destructuring assignments can also be gradually
  added to make the code more expressive.

* Services and controllers can be turned into *classes*. That way they'll be a step
  closer to becoming Angular service and component classes, which will make
  life easier after the upgrade.
  

#### Package Manager
Make sure you are using either npm or yarn as your package manager instead of Bower, Babel, or anything else. 


### Architectural Changes

 
####  Updating AngularJS
There is a large shift in the architecture of AngularJS between versions 1.4 and 1.5. In order to prepare for ngUpgrade, you need to be using AngularJS versions 1.5+ and follow the guidelines for directive attributes. 


##### Introducing Component Directives

    component(name, options);

In AngularJS version 1.5, [Component Directive](https://docs.angularjs.org/guide/component) are introduced to bridge the gap between AngularJS v1.4 
[Directives](https://docs.angularjs.org/guide/directive) and Angular v2.0+ [Components](https://angular.io/guide/displaying-data).

Component directives (also known as AngularJS components) are a shorthand for registering a special type of directive,
which represents a self-contained UI component in your application. Applications built with component directives 
are much easier to migrate to Angular than applications built with lower-level features like `ng-controller`,  `ng-include`, 
and scope inheritance. 

Here is a comparison to show the transitions happening between AngularJS directives to Angular components.

|  AngularJS v1.4-   |  AngularJS v1.5   |  Angular v2.0+    |
|:-----------------:|:-----------------:|:-----------------:|
|  Directive        |Component Directive|      Component    |
| are markers on a DOM element (i.e. attribute, element name, comment or CSS class) that tell AngularJS's HTML compiler to manipulate the DOM element and its children.  | are directives that define their own templates, controllers, and input/output bindings - the same things that Angular components define. | the main primitive from which user interfaces are built. You define the different portions of the UI as components and compose them into a full user experience. |


##### Do's and Don'ts 
Within component directives, there are some Do's and Don't you should follow to be Angular compatible. All of the following
guidelines fall within the definition of component directives. Redefine your 

To be Angular compatible, an AngularJS component directive **should** configure these attributes as follows:
* `restrict: 'E'`. This is the default of restrict and should be the only way of writing the attribute. Components are always restricted to elements (i.e. restrict: 'E').
* `scope: {}`. Components are always isolated (i.e. scope: {}).
* `bindToController: {}`. Component inputs and outputs should be bound to the controller instead of using the `$scope`.
* `controller` and `controllerAs`. Components have their own controllers.
* `template` or `templateUrl`. Components have their own templates.

Component directives **may** also use the following attributes:

* `transclude: true/{}`, if the component needs to transclude content from elsewhere.
* `require`, if the component needs to communicate with some parent component's
  controller.

Component directives **should not** use the following attributes:

* `compile`. This will not be supported in Angular.
* `replace: true`. Angular never replaces a component element with the component template. This attribute is also deprecated in AngularJS.
* `priority` and `terminal`. While AngularJS components may use these, they are not used in Angular and it is better not to write code that relies on them.

##### Other Resources for Preparation

It is a good idea to use this [API](https://docs.angularjs.org/guide/component) for component directives for several reasons:

* It requires less boilerplate code.
* It enforces the use of component best practices like `controllerAs`.
* It has good default values for directive attributes like `scope` and `restrict`.

For more examples, and an in-depth guide, see the component [guide](https://angular.io/guide/displaying-data).



#### Awesome Tools
* [ngUpgrade](https://angular.io/guide/upgrade#upgrading-from-angularjs-to-angular) documentation will guide you on how to use this migration path. 
* Sam Julien's paid video [tutorial](https://scotch.io/tutorials/get-started-with-ngupgrade-going-from-angularjs-to-angular) guide on how to upgrade using ngUpgrade.
    * What you will need to do [prior](https://gallery.mailchimp.com/9556ec987f9b89587e7f69706/files/058d5082-e859-41dc-8161-d8ba6723c628/UpgradeRoadmapChecklist.pdf) to upgrading through ngUpgrade.
* [TypeWiz](https://github.com/urish/typewiz) to help convert your JavaScript code to Typescript by automatically including types where needed.
* [ng-lift](https://github.com/urish/ng-lift) takes component, rename all the files according to the angular CLI guidelines and upgrade the templates!