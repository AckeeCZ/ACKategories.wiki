# Extensions on UIView

## Properties

### `safeArea`

Layout guide compatibility extension for iOS 11 safe area

``` swift
@available(iOS, deprecated: 11, renamed: "safeAreaLayoutGuide")
    public var safeArea: UILayoutGuide 
```

On iOS 11+ is the same as `safeAreaLayoutGuide`.

On older systems it fallbacks to superview bounds

## Methods

### `forceIntrinsic()`

Make `self` require its intrinsic size.

``` swift
func forceIntrinsic() 
```

Sets its `contentHuggingPriority` and `contentCompressionResistancePriority` to `UILayoutPriority.required`.
