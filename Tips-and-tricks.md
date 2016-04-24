### Tips and tricks

####Runtime arguments and auto-wiring

When using [auto-wiring](auto-wiring) we effectively create definition with a factory that accepts runtime arguments, so that there are two ways to resolve the component - with auto-wiring just calling `resolve()` or by calling `resolve(withArguments:...)` and providing those runtime arguments. To make an intention clear specify names and types of dependencies that are supposed to be passed as arguments to `resolve(withArguments:)` and not resolved by auto-wiring.

```swift
//use such registration style when you plan to use auto-wiring to resolve `APIClient`
container.register { APIClientImp(credentialsStorage: $0) as APIClient }

//use such registration style when you plan to pass dependency as runtime argument
container.register { (url: NSURL) in APIClientImp(url: url) as APIClient }
```

When you will read your configuration after some time the intention will be clear for you. Also you will directly see what are the types of runtime arguments.

####Registering existing instances

It is possible to register existing instances in the container:

```swift
let keychain = ...
container.register { keychain as KeychainService }
```

Note that scope will be ignored in this case and this component will be always resolved to the registered instance, making it equivalent to `.Singleton` scope.

####Resolving multiple instances

With [named definitions](named-definitions) you can register alternative implementations for the same protocol. Here is how you can resolve all of them as array:

```swift
enum Services: String, DependencyTagConvertible {
  case GMail, Yahoo, Outlook
  let allValues: [Services] = [.GMail, .Yahoo, .Outlook]
}
container.register(tag: Services.GMail) { GmailService() as ThirdPartyEmailService }
container.register(tag: Services.Yahoo) { YahooService() as ThirdPartyEmailService }
container.register(tag: Services.Outlook) { OutlookService() as ThirdPartyEmailService }

let allServices: [ThirdPartyEmailService] = try Services.allValues.map({ try container.resolve(tag: $0) })
```

####Registering values
TODO

####Service local anti-pattern
TODO

####Implementing composition root
TODO

####Constructor over-injection
TODO