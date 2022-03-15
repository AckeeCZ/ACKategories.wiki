# Extensions on UICollectionView

## Methods

### `dequeueCell(for:type:)`

Dequeues `UICollectionViewCell` generically according to expression result type

``` swift
public func dequeueCell<T>(for indexPath: IndexPath, type: T.Type = T.self) -> T where T: UICollectionViewCell 
```

Cell doesn't need to be registered as this method registers it before use.

### `prototypeCell(type:)`

Get prototype cell of given type

``` swift
public func prototypeCell<T>(type: T.Type = T.self) -> T where T: UICollectionViewCell 
```

### `dequeueSupplementaryView(ofKind:for:type:)`

Dequeues `UICollectionReusableView` generically according to expression result type

``` swift
public func dequeueSupplementaryView<T>(ofKind kind: String, for indexPath: IndexPath, type: T.Type = T.self) -> T where T: UICollectionReusableView 
```

View doesn't need to be registered as this method registers it before use.

### `prototypeSupplementaryView(ofKind:type:)`

``` swift
public func prototypeSupplementaryView<T>(ofKind kind: String, type: T.Type = T.self) -> T where T: UICollectionReusableView 
```
