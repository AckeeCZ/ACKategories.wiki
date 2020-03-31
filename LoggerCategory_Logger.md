# LoggerCategory.Logger

Wrapper class for os\_log function

``` swift
@available(iOS 10.0, macOS 10.12, *) public struct Logger
```

## Methods

## appLog()

Create app log

``` swift
public static func appLog() -> OSLog
```

## lifecycleLog()

Create lifecycle log

``` swift
public static func lifecycleLog() -> OSLog
```

## networkingLog()

Create networking log

``` swift
public static func networkingLog() -> OSLog
```

## osLog(subsystem:category:)

Create OSLog with subsystem and category

``` swift
public static func osLog(subsystem: String = Bundle.main.bundleIdentifier ?? "-", category: String) -> OSLog
```
