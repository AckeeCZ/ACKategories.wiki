# Extensions on Publisher

## Methods

### `weakAssign(to:on:)`

Weakifies `Root` object and assigns `Output` to `keyPath` on `Root`.

``` swift
public func weakAssign<Root: AnyObject>(to keyPath: ReferenceWritableKeyPath<Root, Output>, on object: Root) -> AnyCancellable 
```
