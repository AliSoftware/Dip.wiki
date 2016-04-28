Dip provides 4 _scopes_ (or _life-time strategies_) that you can use to register dependencies:

* The `.Prototype` scope will make the `DependencyContainer` resolve your type as _a new instance every time_ you call `resolve`. It's a default scope.
* The `.ObjectGraph` scope is like `.Prototype` scope but it will make the `DependencyContainer` to reuse resolved instances while resolving an objects graph. When graph is resolved all resolved instances will be discarded and next call to `resolve` will produce new instances. This scope _must_ be used to properly resolve circular dependencies.
* The `.Singleton` and `.EagerSingleton` scopes will make the `DependencyContainer` retain the instance once resolved the first time, and always reuse it during the container lifetime. `.EagerSingleton` scope makes the `DependencyContainer` to resolve dependencies registered with this scope when you call `bootstrap` method. Container will release singleton instances when it is reset.

You specify scope when you register dependency:

```swift
container.register() { ServiceImp() as Service } //.Prototype is a default
container.register(.ObjectGraph) { ServiceImp() as Service }
container.register(.Singleton) { ServiceImp() as Service }
```

> Note: `.Singleton` and `.EagerSingleton` scopes are not the same as Singleton pattern. There will be only one instance of the component registered with these scopes per container. But they will be not shared between containers and you will be able to create another instance manually.

> Warning: Make sure that components registered with `.ObjectGraph`, `.Singleton` or `.EagerSingleton` scope are thread-safe or are accessed only from a single thread.