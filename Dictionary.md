# Extensions on Dictionary

## Properties

### `nilsRemoved`

Removes nils from dictionary

``` swift
public var nilsRemoved: [Key: Value.WrappedValue] 
```

## Methods

### `value(for:)`

Simulation of classic valueForKeyPath method.

``` swift
public func value<T>(for keyPath: String) -> T? 
```

#### Parameters

  - keyPath: Dot separated key path
