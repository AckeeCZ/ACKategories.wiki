# Extensions on UIImage

## Methods

### `fixedOrientation()`

Fix image orientation when sending e.g. to API

``` swift
public func fixedOrientation() -> UIImage 
```

Taken from http://stackoverflow.com/questions/10850184/ios-image-get-rotated-90-degree-after-saved-as-png-representation-data

### `resized(maxDimension:)`

Resize image to `maxDimension`

``` swift
public func resized(maxDimension: CGFloat) -> UIImage? 
```

If greater dimension is larger than `maxDimension` image will be resized to match it respection its aspect ratio.
