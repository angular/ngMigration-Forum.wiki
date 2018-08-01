## How Angular Elements Works

Angular elements are Angular components packaged as _custom elements_, a web standard for defining new HTML elements in a framework-agnostic way. Custom elements bootstrap automatically when they are added to the DOM and are automatically destroyed when removed from the DOM. It looks and behaves like any other HTML element and does not require any special know of Angular terms or usage conventions. 

Angular elements allow you to replace old AngularJS components with new Angular components and build new features in Angular. Essentially, you are downgrading an Angular component and placing into an AngularJS application. This allows you to maintain your legacy app, while incrementally moving to an Angular application. 

Use the createCustomElement() function to convert an Angular component, together with its dependencies, into a class that can be registered with the browser as a custom element. After you register your configured class with the browser's custom-element registry, you can use the new element just like a built-in HTML element in content that you add directly into the DOM. The content is provided by the component's template, which uses Angular template syntax, and is rendered using the component and DOM data. Input properties in the component correspond to input attributes for the element.

To learn more about using Angular Elements in your application, visit [angular.io/guide/elements](https://angular.io/guide/elements#angular-elements-overview).

## Awesome Tools

#### [Example: A Popup Service](https://angular.io/guide/elements#example-a-popup-service)
The provided example on angular.io for how to implement angular elements. 