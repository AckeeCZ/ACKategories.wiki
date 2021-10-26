# Extensions on UIColor

## Initializers

### `init(hex:)`

Initialize color from hex int (eg. 0xff00ff).

``` swift
convenience init(hex: UInt32) 
```

#### Parameters

  - hex: Hex int to create color from

### `init(hexString:)`

Initialize color from hex string (eg. "\#ff00ff"). Leading '\#' is mandatory.

``` swift
convenience init(hexString: String) 
```

#### Parameters

  - hexString: Hex string to create color from

## Properties

### `hexString`

Returns color as hex string (eg. '\#ff00ff') or nil if RGBA components couldn't be loaded.
Monochrome check included (works for white/black/clear).

``` swift
var hexString: String? 
```

### `isLight`

Returns true for light colors. When light color is used as background, you should use black as a text color.

``` swift
var isLight: Bool 
```

### `isDark`

Returns true for dark colors. When dark color is used as background, you should use white as a text color.

``` swift
var isDark: Bool 
```

## Methods

### `random()`

Create random color

``` swift
static func random() -> UIColor 
```

### `brightened(by:)`

Make color lighter with defined amount.

``` swift
func brightened(by amount: CGFloat = 0.25) -> UIColor 
```

#### Parameters

  - amount: Defines how much lighter color is returned. Should be from 0.0 to 1.0

### `darkened(by:)`

Make color darker with defined amount.

``` swift
func darkened(by amount: CGFloat = 0.25) -> UIColor 
```

#### Parameters

  - amount: Defines how much darker color is returned. Should be from 0.0 to 1.0

### `image(of:)`

Create image from color with defined size.

``` swift
func image(of size: CGSize = CGSize(width: 1, height: 1)) -> UIImage 
```
