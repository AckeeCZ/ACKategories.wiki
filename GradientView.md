# GradientView

This view creates a gradient view with the defined colors

``` swift
open class GradientView: UIView 
```

> 

`[UIColor.white, UIColor.white.withAlphaComponent(0)]`

## Inheritance

`UIView`

## Initializers

### `init(colors:axis:)`

Creates a gradient view with colors and axis

``` swift
public init(colors: [UIColor] = [], axis: NSLayoutConstraint.Axis = .vertical) 
```

#### Parameters

  - colors: The colors to be used for the gradient.
  - axis: The axis of the gradient: `.vertical` for bottom-to-top gradient, `.horizontal` for left-to-right gradient.

### `init?(coder:)`

``` swift
required public init?(coder aDecoder: NSCoder) 
```

## Properties

### `layerClass`

``` swift
override open class var layerClass: Swift.AnyClass 
```

### `axis`

The axis of the gradient:​ `.vertical` for bottom-to-top gradient, `.horizontal` for left-to-right gradient.

``` swift
public var axis: NSLayoutConstraint.Axis 
```

Default value is `.vertical`

### `colors`

The colors to be used for the gradient

``` swift
public var colors: [UIColor] 
```

## Methods

### `traitCollectionDidChange(_:)`

``` swift
open override func traitCollectionDidChange(_ previousTraitCollection: UITraitCollection?) 
```
