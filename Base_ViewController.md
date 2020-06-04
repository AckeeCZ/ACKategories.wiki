# Base.ViewController

Base class for all view controllers

``` swift
open class ViewController: UIViewController
```

## Inheritance

`UIViewController`

## Initializers

### `init()`

``` swift
public init()
```

### `init?(coder:)`

``` swift
required public init?(coder aDecoder: NSCoder)
```

## Properties

### `hasNavigationBar`

Navigation bar is shown/hidden in viewWillAppear according to this flag

``` swift
var hasNavigationBar: Bool
```

### `firstWillAppearOccurred`

``` swift
var firstWillAppearOccurred
```

### `firstDidAppearOccurred`

``` swift
var firstDidAppearOccurred
```

## Methods

### `viewWillAppear(_:)`

``` swift
override open func viewWillAppear(_ animated: Bool)
```

### `viewDidAppear(_:)`

``` swift
override open func viewDidAppear(_ animated: Bool)
```

### `viewWillFirstAppear(_:)`

Method is called when `viewWillAppear(_:)` is called for the first time

``` swift
open func viewWillFirstAppear(_ animated: Bool)
```

### `viewDidFirstAppear(_:)`

Method is called when `viewDidAppear(_:)` is called for the first time

``` swift
open func viewDidFirstAppear(_ animated: Bool)
```
