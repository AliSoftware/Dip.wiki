Dip can inject dependencies defined as optionals (both with `?` and `!`) either in constructor or in property. That can be handy if you don't want to explicitly specify the type that you want to resolve and to rely on Swift type inference.

Let's say you have some service with optional constructor or property dependency:

```swift
class Service {
   var logger: Logger!
   init(client: Client?) { ... }
}

container.register { Client() }
container.register { Logger() }
```

You could register `Service` explicitly providing types of its dependencies:

```swift
container.register { try Service(client: container.resolve() as Client) }
  .resolvingProperties { container, service in
    service.logger = try container.resolve() as Logger
}
```

But as Dip can resolve optionals we can omit those types:

```swift
container.register { try Service(client: container.resolve()) }
  .resolvingProperties { container, service in
    service.logger = try container.resolve()
}
```

Compiler will infer types to resolve as `Client?` and `Logger!` and Dip will resolve them using definitions that you registered for `Client` and `Logger` type.