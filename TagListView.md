# TagListView

View to show collection of views in flow layout style

``` swift
@objc(ACKTagListView)
open class TagListView: UIView 
```

## Inheritance

`UIView`

## Initializers

### `init(frame:)`

``` swift
override public init(frame: CGRect) 
```

### `init?(coder:)`

``` swift
@available(*, unavailable)
    required public init?(coder: NSCoder) 
```

## Properties

### `horizontalSpacing`

Horizontal spacing between elements in the list

``` swift
open var horizontalSpacing: CGFloat = 0
```

### `verticalSpacing`

Vertical spacing between elements in the list

``` swift
open var verticalSpacing: CGFloat = 0
```

### `tagViews`

Assign views you want to show to this property

``` swift
open var tagViews: [UIView] = [] 
```

### `intrinsicContentSize`

``` swift
override public var intrinsicContentSize: CGSize 
```

## Methods

### `layoutSubviews()`

``` swift
override public func layoutSubviews() 
```
