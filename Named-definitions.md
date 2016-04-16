Sometimes you need to register different factories or different implementations of the same protocol. `DependencyContainer` does not capture the concrete type that you register or any implementation details of registered factory, so if you try this the latest definition will override a previous one:

```swift
container.register() { URLSessionNetworkLayer(baseURL: "http://prod.myapi.com/api/") as NetworkLayer }
container.register() { URLSessionNetworkLayer(baseURL: "http://dev.myapi.com/api/") as NetworkLayer }

let network = try! container.resolve() as NetworkLayer
print(network.baseURL) // http://dev.myapi.com/api/
```

To solve that you can use _named definitions_.

* If you provide a `tag` in the parameter to `register`, it will associate that definition with this tag;
* When you provide a `tag` value to `resolve`, it will try to find a matching definition associated with this tag. If it doesn't find any, it will fallback to a matching definition not associated with any tag.
* Tags can be of any type that conforms to `DependencyTagConvertible` protocol. `String` and `Int` conform to this protocol, `RawRepresentable` type with `String` or `Int` types of raw value provides default implementation of `DependencyTagConvertible`.


```swift
enum Environment: String, DependencyTagConvertible {
    case Production
    case Development
}

container.register(tag: Environment.Production) { URLSessionNetworkLayer(baseURL: "http://prod.myapi.com/api/") as NetworkLayer }
container.register(tag: Environment.Development) { URLSessionNetworkLayer(baseURL: "http://dev.myapi.com/api/") as NetworkLayer }

let networkLayer = try! container.resolve(tag: Environment.Production) as NetworkLayer
print(network.baseURL) // http://prod.myapi.com/api/
```

