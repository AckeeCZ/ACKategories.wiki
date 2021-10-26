# Extensions on UIViewController

## Properties

### `safeArea`

Layout guide compatibility extension for iOS 11 safe area

``` swift
@available(iOS, deprecated: 11, renamed: "view.safeAreaLayoutGuide")
    public var safeArea: UILayoutGuide 
```

On iOS 11+ is the same as `view.safeAreaLayoutGuide`.

On older systems it fallbacks to `topLayoutGuide.bottom` and `bottomLayoutGuide.top`, side constraints are equal to superview.

## Methods

### `display(childViewController:in:)`

Display `childViewController` in given `view`.

``` swift
public func display(childViewController: UIViewController, in view: UIView? = nil) 
```

If `view` is `nil` (by default) then controller is displayed in `self.view`.

### `remove(childViewController:)`

Remove child view controller from controller hierarchy, nothing happens if `self` is not `parent` of `childViewController`

``` swift
public func remove(childViewController: UIViewController) 
```
