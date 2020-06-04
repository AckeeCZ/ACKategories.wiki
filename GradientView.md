# GradientView

This view creates a gradient view with the defined colors

``` swift
open class GradientView: UIView
```

> Warning: Please note that if one of your colors is clear, you should usually define to which "clear color" it should go to - i.e. if you want to go from white to clear, write:

`[UIColor.white, UIColor.white.withAlphaComponent(0)]`

## Inheritance

`UIView`

## Initializers

### `init(colors:axis:)`

Creates a gradient view with colors and axis

``` swift
public init(colors: [UIColor], axis: NSLayoutConstraint.Axis)
```

#### Parameters

  - colors: - colors: The colors to be used for the gradient.
  - axis: - axis: The axis of the gradient: `.vertical` for bottom-to-top gradient, `.horizontal` for left-to-right gradient.

### `init?(coder:)`

``` swift
required public init?(coder aDecoder: NSCoder)
```

## Properties

### `layerClass`

``` swift
var layerClass: Swift.AnyClass
```
