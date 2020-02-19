# Base

Just namespace for all base classes

``` swift
public enum Base
```

## Nested Types

[`Base.ViewModel`](Base_ViewModel)

## Initializers

## init()

``` swift
public init()
```

## Properties

## memoryLoggingEnabled

Turn on/off logging of init/deinit of base classes

``` swift
var memoryLoggingEnabled: Bool = true
```

## viewModelMemoryLoggingEnabled

Turn on/off logging of init/deinit of all VMs
⚠️ Has no effect when Base.memoryLoggingEnabled is true

``` swift
var viewModelMemoryLoggingEnabled: Bool = true
```
