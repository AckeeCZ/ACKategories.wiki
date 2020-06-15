# UserDefault

A type safe property wrapper to set and get values from UserDefaults with support for defaults values.

``` swift
@propertyWrapper public struct UserDefault<Value: Codable>
```

Usage:

``` 
@UserDefault("has_seen_app_introduction", default: false)
var hasSeenAppIntroduction: Bool
```

[Apple documentation on UserDefaults](https://developer.apple.com/documentation/foundation/userdefaults)

## Initializers

### ``init(_:`default`:userDefaults:)``

``` swift
public init(_ key: String, `default`: Value, userDefaults: UserDefaults = .standard)
```

#### Parameters

  - key: - key: Key for which the value should be saved
  - default: - default: Default value to be used
  - userDefaults: - userDefaults: `UserDefaults` where value should be saved into. Default is `UserDefaults.standard`

### ``init(_:`default`:userDefaults:)``

``` swift
init<Wrapped>(_ key: String, `default`: Optional<Wrapped> = nil, userDefaults: UserDefaults = .standard) where Value == Optional<Wrapped>
```

## Properties

### `key`

``` swift
let key: String
```

### `defaultValue`

``` swift
let defaultValue: Value
```

### `userDefaults`

``` swift
var userDefaults: UserDefaults
```

### `wrappedValue`

``` swift
var wrappedValue: Value
```
