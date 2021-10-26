# Base

Just namespace for all base classes

``` swift
public enum Base 
```

## Properties

### `memoryLoggingEnabled`

Turn on/off logging of init/deinit of base classes

``` swift
public static var memoryLoggingEnabled: Bool = true
```

### `viewModelMemoryLoggingEnabled`

Turn on/off logging of init/deinit of all VMs
⚠️ Has no effect when Base.memoryLoggingEnabled is true

``` swift
public static var viewModelMemoryLoggingEnabled: Bool = true
```
