When calling the initializer of `DependencyContainer()`, you can pass a configuration block that will be called right after the initialization. This allows you to have a nice syntax to do all your `register` calls in there, instead of having to do them separately.

It may not seem to provide much, but it gets very useful, because instead of having to setup the container like this:

```swift
let container: DependencyContainer = {
    let container = DependencyContainer()
    //register components here
    return container
    }()
```

you can instead write this exact equivalent code, which is more compact, and indent better in Xcode (as the final closing bracket is properly aligned):

```swift
let container = DependencyContainer { container in
    //register components here
}
```

