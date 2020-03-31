# Base.FlowCoordinator

Handles view controllers connections and flow

``` swift
open class FlowCoordinator<DeepLinkType>: NSObject, UINavigationControllerDelegate, UIAdaptivePresentationControllerDelegate
```

``` 
Starts with one of `start()` methods and ends with `stop()`.

All start methods are supposed to be overriden and property `rootViewController` must be set in the end of the overriden implementation to avoid memory leaks.
Don't forget to call super.start().
```

## Inheritance

`NSObject`, `UIAdaptivePresentationControllerDelegate`, `UINavigationControllerDelegate`

## Nested Types

[`Base.FlowCoordinator.NoDeepLink`](Base_FlowCoordinator_NoDeepLink)

## Initializers

## init()

``` swift
override public init()
```

## Properties

## rootViewController

First VC of the flow. Must be set when FC starts.

``` swift
var rootViewController: UIViewController!
```

## activeChild

Currently active coordinator

``` swift
var activeChild: FlowCoordinator?
```

## navigationController

Reference to the navigation controller used within the flow

``` swift
var navigationController: UINavigationController?
```

## childCoordinators

Array of child coordinators

``` swift
var childCoordinators = [FlowCoordinator]()
```

## parentCoordinator

Parent coordinator

``` swift
var parentCoordinator: FlowCoordinator?
```

## Methods

## removeChild(\_:)

``` swift
public func removeChild(_ flowController: FlowCoordinator)
```

## navigationController(\_:didShow:animated:)

``` swift
public func navigationController(_ navigationController: UINavigationController, didShow viewController: UIViewController, animated: Bool)
```

## stop(animated:)

Clean up. Must be called when FC finished the flow to avoid memory leaks and unexpcted behavior.

``` swift
open func stop(animated: Bool = false)
```

## presentationControllerDidDismiss(\_:)

``` swift
public func presentationControllerDidDismiss(_ presentationController: UIPresentationController)
```

## start()

Just start and return rootViewController. Object calling this method will connect returned view controller to the flow.

``` swift
@discardableResult open func start() -> UIViewController
```

## start(from:)

Start by presenting from given VC. This method must be overriden by subclass.

``` swift
open func start(from viewController: UIViewController)
```

## addChild(\_:)

``` swift
public func addChild(_ flowController: FlowCoordinator)
```

## handleDeeplink(\_:)

Handle deep link with currently active coordinator. If not handled, function returns false

``` swift
@discardableResult open func handleDeeplink(_ deeplink: DeepLinkType) -> Bool
```

## start(in:)

Start in window. Window's root VC is supposed to be set.

``` swift
open func start(in window: UIWindow)
```

## start(with:)

Start within existing navigation controller.

``` swift
open func start(with navigationController: UINavigationController)
```
