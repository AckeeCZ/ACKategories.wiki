# Reusable

``` swift
public protocol Reusable
```

## Requirements

## dequeueAnnotationView(for:)

Dequeues `MKAnnotationView` generically according to expression result type.

``` swift
public func dequeueAnnotationView<T>(for annotation: MKAnnotation) -> T where T: MKAnnotationView
```

Annotation view doesn't need to be registered as this method registers it before usage.

For iOS versions lower than `iOS 11.0` the Annotation view is dequeued at first and then created if non-exitent.

## reuseIdentifier

Reuse identifier

``` swift
var reuseIdentifier: String
```
