# Extensions on Publisher

## Methods

### `weakAssign(to:on:)`

Weakifies `Root` object and assigns `Output` to `keyPath` on `Root`.

``` swift
public func weakAssign<Root: AnyObject>(to keyPath: ReferenceWritableKeyPath<Root, Output>, on object: Root) -> AnyCancellable 
```

### `flatMapLatest(_:)`

``` swift
public func flatMapLatest<T: Publisher>(_ transform: @escaping (Self.Output) -> T) -> Publishers.SwitchToLatest<T, Publishers.Map<Self, T>> 
```
