# Base.FlowCoordinator

Handles view controllers connections and flow

``` swift
open class FlowCoordinator<DeepLinkType>: NSObject, UINavigationControllerDelegate, UIAdaptivePresentationControllerDelegate 
```

``` 
Starts with one of `start()` methods and ends with `stop()`.

All start methods are supposed to be overridden and property `rootViewController` must be set in the end of the overridden implementation to avoid memory leaks.
Don't forget to call super.start().
```

## Inheritance

`NSObject`, `UIAdaptivePresentationControllerDelegate`, `UINavigationControllerDelegate`

## Initializers

### `init()`

``` swift
override public init() 
```

## Properties

### `navigationController`

Reference to the navigation controller used within the flow

``` swift
public weak var navigationController: UINavigationController?
```

### `rootViewController`

First VC of the flow. Must be set when FC starts.

``` swift
public weak var rootViewController: UIViewController! 
```

### `parentCoordinator`

Parent coordinator

``` swift
public weak var parentCoordinator: FlowCoordinator?
```

### `childCoordinators`

Array of child coordinators

``` swift
public var childCoordinators 
```

### `activeChild`

Currently active coordinator

``` swift
public weak var activeChild: FlowCoordinator?
```

## Methods

### `start()`

Just start and return rootViewController. Object calling this method will connect returned view controller to the flow.

``` swift
@discardableResult
        open func start() -> UIViewController 
```

### `start(in:)`

Start in window. Window's root VC is supposed to be set.

``` swift
open func start(in window: UIWindow) 
```

### `start(with:)`

Start within existing navigation controller.

``` swift
open func start(with navigationController: UINavigationController) 
```

### `start(from:)`

Start by presenting from given VC. This method must be overridden by subclass.

``` swift
open func start(from viewController: UIViewController) 
```

### `stop(animated:completion:)`

Clean up. Must be called when FC finished the flow to avoid memory leaks and unexpected behavior.

``` swift
open func stop(animated: Bool = false, completion: (() -> Void)? = nil) 
```

### `addChild(_:)`

``` swift
open func addChild(_ flowController: FlowCoordinator) 
```

### `removeChild(_:)`

``` swift
open func removeChild(_ flowController: FlowCoordinator) 
```

### `navigationController(_:didShow:animated:)`

``` swift
open func navigationController(_ navigationController: UINavigationController, didShow viewController: UIViewController, animated: Bool) 
```

### `navigationController(_:interactionControllerFor:)`

``` swift
open func navigationController(_ navigationController: UINavigationController, interactionControllerFor animationController: UIViewControllerAnimatedTransitioning) -> UIViewControllerInteractiveTransitioning? 
```

### `navigationController(_:animationControllerFor:from:to:)`

``` swift
open func navigationController(_ navigationController: UINavigationController, animationControllerFor operation: UINavigationController.Operation, from fromVC: UIViewController, to toVC: UIViewController) -> UIViewControllerAnimatedTransitioning? 
```

### `presentationControllerDidDismiss(_:)`

``` swift
open func presentationControllerDidDismiss(_ presentationController: UIPresentationController) 
```

### `handleDeeplink(_:)`

Handle deep link with currently active coordinator. If not handled, function returns false

``` swift
@discardableResult open func handleDeeplink(_ deeplink: DeepLinkType) -> Bool 
```
