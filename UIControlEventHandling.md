# UIControlEventHandling

``` swift
public protocol UIControlEventHandling 
```

## Default Implementations

### `on(_:handler:)`

Register action block to be executed on defined events.

``` swift
func on(_ events: UIControl.Event, handler: @escaping (Self) -> Void) 
```

#### Parameters

  - events: Events to fire action block
  - handler: Actionblock to be executed

### `on(handler:)`

Register action block to be executed on primary action.

``` swift
@available(iOS 9.0, *)
    func on(handler: @escaping (Self) -> Void) 
```

#### Parameters

  - handler: Actionblock to be executed

### `off(_:)`

Removes registered action block for defined events.

``` swift
func off(_ events: UIControl.Event) 
```

off... We are not stupid, drunk and neither high, we know it's really shity name for this method, but we saw it in Tactile and we found it so funny that we had to use it 😄

#### Parameters

  - events: Events to fire action block
