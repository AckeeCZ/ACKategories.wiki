# UserDefault

A type safe property wrapper to set and get values from UserDefaults with support for defaults values.

``` swift
@propertyWrapper
public final class UserDefault<Value: Codable> 
```

Usage:

``` 
@UserDefault("has_seen_app_introduction", default: false)
var hasSeenAppIntroduction: Bool
```

[Apple documentation on UserDefaults](https://developer.apple.com/documentation/foundation/userdefaults)

## Initializers

### ``init(_:`default`:userDefaults:errorLogger:)``

``` swift
public init(
        _ key: String,
        `default`: Value,
        userDefaults: UserDefaults = .standard,
        errorLogger: ((Error) -> Void)? = { print($0) }
    ) 
```

  - Parameters:
      - key: Key for which the value should be saved
      - default: Default value to be used
      - userDefaults: `UserDefaults` where value should be saved into. Default is `UserDefaults.standard`
      - errorLogger: Closure that is triggered with error from encoding/decoding values from setter/getter

### ``init(_:`default`:userDefaults:)``

``` swift
convenience init<Wrapped>(_ key: String, `default`: Optional<Wrapped> = nil, userDefaults: UserDefaults = .standard) where Value == Optional<Wrapped> 
```

## Properties

### `wrappedValue`

``` swift
public var wrappedValue: Value 
```

### `projectedValue`

``` swift
@available(iOS 13.0, macOS 10.15, *)
    public var projectedValue: AnyPublisher<Value, Never> 
```
