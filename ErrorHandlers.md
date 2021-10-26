# ErrorHandlers

Set of handlers for some undefined behaviors in the framework

``` swift
public enum ErrorHandlers 
```

## Properties

### `rootViewControllerDeallocatedBeforeStop`

Called when `rootViewController` of the respective flow coordinator
is deallocated before the actual stop method logic is called

``` swift
public static var rootViewControllerDeallocatedBeforeStop: (() -> Void)?
```
