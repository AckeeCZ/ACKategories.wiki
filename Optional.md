# Extensions on Optional

## Nested Type Aliases

### `WrappedValue`

``` swift
public typealias WrappedValue = Wrapped
```

## Properties

### `isEmpty`

Return `true` if `self` is empty or nil

``` swift
public var isEmpty: Bool 
```

### `isNotEmpty`

Return `true` if `self` is not empty and not nil

``` swift
public var isNotEmpty: Bool 
```

### `nonEmpty`

Return `self` if it is not empty and not nil, otherwise return nil

``` swift
public var nonEmpty: Wrapped? 
```

### `optional`

``` swift
public var optional: WrappedValue? 
```
