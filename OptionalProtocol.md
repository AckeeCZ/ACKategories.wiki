# OptionalProtocol

``` swift
public protocol OptionalProtocol
```

## Requirements

## \+(lhs:rhs:)

Merge two dictionaries, if `lhs` contains same key as `rhs` it will be overwritten by `rhs` value

``` swift
public func +<Key, Value>(lhs: [Key: Value], rhs: [Key: Value]) -> [Key: Value]
```

## nilsRemoved

Removes nils from dictionary

``` swift
var nilsRemoved: [Key: Value.WrappedValue]
```

## optional

``` swift
var optional: WrappedValue?
```

## optional

``` swift
var optional: WrappedValue?
```

## value(for:)

Simulation of classic valueForKeyPath method.

``` swift
public func value<T>(for keyPath: String) -> T?
```

### Parameters

  - keyPath: Dot separated key path

## WrappedValue

``` swift
public typealias WrappedValue = Wrapped
```
