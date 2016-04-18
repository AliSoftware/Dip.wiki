If you use storyboards and segues to instantiate view controller then you don't have an option of constructor injection for controller, because their instances will be created by UIKit. But you can still use property injection. To let `DependencyContainer` intercept the process of creating view controller you need to follow few steps:

- add [Dip-UI](https://github.com/AliSoftware/Dip-UI) extension to your project

`pod "Dip-UI"` or `github "AliSoftware/Dip-UI"`

- in Interface Builder set a user-defined attribute for view controller where you want to inject properties to with name `dipTag` and some unique value

![](https://github.com/AliSoftware/Dip-UI/blob/master/adding-dip-tag-in-ib.png?raw=true)

- when you configure you container you need to register view controller using the tag that you used for `dipTag` attribute in Interface Builder. Provide `resolveDependencies` block that will perform property injection (you can also use [auto-injection](wiki/auto-injection))

```swift
container.register(tag: "myVC") { MyViewController() }
      .resolveDependencies { container, controller in ... }
```

- set the container as the one to be used for components created from storyboard (you can use it not only for view controller but for any `NSObject` that you put on storyboard)

```swift
DependencyContainer.uiContainer = container
```

- make your view controller to conform to `StoryboardInstantiatable`. You don't need add anything to conform to this protocol, because Dip-UI already provides the default implementation for `NSObject` (check Dip-UI [readme](https://github.com/AliSoftware/Dip-UI/blob/master/README.md) for mo info about `StoryboardInstantiatable`).

```swift
extension MyViewController: StoryboardInstantiatable { }
```
