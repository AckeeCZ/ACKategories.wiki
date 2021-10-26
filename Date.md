# Extensions on Date

## Methods

### `toString(with:)`

String from date formatted with given template

``` swift
@available(macOS 10.10, *)
    public func toString(with template: String) -> String 
```

Uses cached date formatter, so no need to worry about performance. See `DateFormatter.cached(for template:)`

### `random()`

``` swift
public static func random() -> Date 
```

### `random(min:max:)`

``` swift
public static func random(min: Int = 0, max: Int = Int.max) -> Date 
```

  - Parameters:
      - min: Minimum `timeIntervalSince1970`
      - max: Maxium `timeIntervalSince1970`
  - Returns: Random date
