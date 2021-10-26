# Extensions on UITableView

## Methods

### `dequeueCell(for:type:)`

Dequeues `UITableViewCell` generically according to expression result type

``` swift
public func dequeueCell<T>(for indexPath: IndexPath, type: T.Type = T.self) -> T where T: UITableViewCell 
```

Cell doesn't need to be registered as this method registers it before use.

### `prototypeCell(type:)`

Get prototype cell of given type

``` swift
public func prototypeCell<T>(type: T.Type = T.self) -> T where T: UITableViewCell 
```

### `dequeueHeaderFooterView(type:)`

Dequeues `UITableViewHeaderFooterView` generically according to expression result type

``` swift
public func dequeueHeaderFooterView<T>(type: T.Type = T.self) -> T where T: UITableViewHeaderFooterView 
```

View doesn't need to be registered as this method registers it before use.
