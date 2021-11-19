# Extensions on Int

## Initializers

### `init?(safe:)`

Optionally create `Int` checking if `double` is not Nan nor infinity

``` swift
init?(safe double: Double) 
```

### `init?(safe:)`

Optionally create `Int` checking if `float` is not Nan nor infinity

``` swift
init?(safe float: Float) 
```

### `init?(safe:)`

Optionally create `Int` checking if `cgFloat` is not Nan nor infinity

``` swift
init?(safe cgFloat: CGFloat) 
```

## Methods

### `random()`

``` swift
public static func random() -> Int 
```
