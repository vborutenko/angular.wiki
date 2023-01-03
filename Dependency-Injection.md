* For every lazy loaded module angular creates injector which is inherited from parent injector
* You should always provide your service in the root injector unless there is a case where you want the service to be available only if the consumer imports a particular @[NgModule](https://angular.io/api/core/NgModule).
```
@Injectable({
  providedIn: UserModule,
})
export class UserService {
}
```
The example above shows the preferred way to provide a service in a module. This method is preferred because it enables tree-shaking of the service if nothing injects it

* In an eagerly loaded app, the root application injector makes all of the providers in all of the modules available throughout the application.
