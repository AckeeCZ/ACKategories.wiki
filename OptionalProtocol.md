# OptionalProtocol

``` swift
public protocol OptionalProtocol
```

## Requirements

## optional

``` swift
var optional: WrappedValue?
```

## WrappedValue

``` swift
public typealias WrappedValue = Wrapped
```

## optional

``` swift
var optional: WrappedValue?
```

## \+(lhs:rhs:)

Merge two dictionaries, if `lhs` contains same key as `rhs` it will be overwritten by `rhs` value

``` swift
public func +<Key, Value>(lhs: [Key: Value], rhs: [Key: Value]) -> [Key: Value]
```

## value(for:)

Simulation of classic valueForKeyPath method.

``` swift
public func value<T>(for keyPath: String) -> T?
```

### Parameters

  - keyPath: Dot separated key path

## nilsRemoved

Removes nils from dictionary

``` swift
var nilsRemoved: [Key: Value.WrappedValue]
```
