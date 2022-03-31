# Publishers.ZipMany

A publisher created by applying the zip function to an arbitrary number of upstream publishers.

``` swift
public struct ZipMany<Upstream>: Publisher where Upstream: Publisher 
```

## Inheritance

`Publisher`

## Nested Type Aliases

### `Output`

The kind of values published by this publisher.

``` swift
public typealias Output = [Upstream.Output]
```

This publisher uses an array of its upstream publishers' common output type.

### `Failure`

The kind of errors this publisher might publish.

``` swift
public typealias Failure = Upstream.Failure
```

This publisher uses its upstream publishers' common failure type.

## Initializers

### `init(_:)`

Creates a publisher created by applying the zip function to an array of upstream publishers.

``` swift
public init(_ upstreams: [Upstream]) 
```

#### Parameters

  - upstream: An array containing zero or more publishers to zip with this publisher.

### `init(_:)`

Creates a publisher created by applying the zip function to an arbitrary number of upstream publishers.

``` swift
public init(_ upstreams: Upstream...) 
```

#### Parameters

  - upstream: A variadic parameter containing zero or more publishers to zip with this publisher.

## Methods

### `receive(subscriber:)`

``` swift
public func receive<S>(subscriber: S) where S: Subscriber, Self.Failure == S.Failure, Self.Output == S.Input 
```
