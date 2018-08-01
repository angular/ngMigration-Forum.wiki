## Hybrid Routing vs Direct Change 

If you are using a router for your AngularJS application, then you will need to migrate to an Angular router. The two ways of migrating routers are to have either both routers present as in a hybrid routing approach or to directly switch routers. If you are incrementally migrating your application, a hybrid routing approach may be the only possible solution in order to support your existing AngularJS application and your new Angular parts. If you are rewriting from scratch, than a direct transition to the Angular router is the right approach for you. 

Whether you built your single-page application (SPA) using the built-in AngularJS router or the AngularJS UI-router, you can migrate to an Angular router using the hybrid approach. The built-in AngularJS router collaborates with the built-in Angular router to host a hybrid application and the AngularJS UI-router does the same with the Angular UI-router. 

One thing to keep in mind is that just because you used on AngularJS router over another does not mean you are married to it. You can always choose to use another AngularJS router before migrating to an Angular router. This switch just means some partial rewrites of the router. Then, you can begin hosting both the AngularJS and Angular frameworks from a hybrid routing approach. 

Additionally, the hybrid routing approach for both the built-in routers and the Ui-routers is reliant on [ngUpgrade](https://github.com/ellamaolson/ngMigration-Forum/wiki/ngUpgrade) to help migrate the rest of the app.

## Built-in Hybrid Routing

When adding the built-in Angular router to your SPA, you have to wait until you have replaced all AngularJS components with their Angular counterparts, even though you're still serving them from the AngularJS router. To begin setting up the Angular router, you need to add the <router-outlet> in a root component at the top of the applications component tree. To learn more about using the built-in Angular router in your application, visit [Adding the Angular Router and Bootstrap](https://angular.io/guide/upgrade#adding-the-angular-router-and-bootstrap).

Additionally, you can learn more about the built-in angular router at [angular.io/guide/router](https://angular.io/guide/router).

## UI Router Hybrid Routing

Your app will be hosted by AngularJS while you incrementally upgrade it to Angular. With @uirouter/angular-hybrid you can use either an Angular component or an AngularJS component/template as the view in a state definition. To learn more about using the UI-router Angular hybrid approach, visit [UI-Router angular-hybrid](https://github.com/ui-router/angular-hybrid).

Additionally, you can learn more about the UI-router at [ui-router])https://ui-router.github.io/).

## Awesome Tools