# String.Side

``` swift
public enum Side
```

## Enumeration Cases

## both

``` swift
case both
```

## leading

``` swift
case leading
```

## trailing

``` swift
case trailing
```

## Properties

## firstLetter

Returns first letter of self

``` swift
var firstLetter: String?
```

## isNumeric

Returns true if string contains just numeric characters

``` swift
var isNumeric: Bool
```

## Methods

## isValidEmail(regex:)

Check if `self` is valid email with default regex

``` swift
public func isValidEmail(regex: String = "[A-Z0-9a-z._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,64}") -> Bool
```

## leftPadding(toLength:withPad:)

Fill string with padding character to mach given length

``` swift
public func leftPadding(toLength: Int, withPad character: Character) -> String
```

## localized()

Uses self as key to Localizable.strings and returns it's localized value or self

``` swift
public func localized() -> String
```

## matchesRegex(\_:)

Returns **true** if `self` matches `regex`

``` swift
public func matchesRegex(_ regex: String) -> Bool
```

## normalized()

Normalizes string - removes interpuction etc.

``` swift
public func normalized() -> String
```

## removingDiacritics(\_:)

Removes diacritics from string using given locale

``` swift
public func removingDiacritics(_ locale: Locale = Locale.current) -> String
```

If no locale is given `Locale.current` is used

## trimmed(characterSet:from:)

Removes characters in `characterSet` from sides of string

``` swift
public func trimmed(characterSet: CharacterSet = .whitespacesAndNewlines, from side: Side = .both) -> String
```

## trimmed(charactersIn:from:)

Removes characters in `characterSet` from sides of string

``` swift
public func trimmed(charactersIn string: String, from side: Side = .both) -> String
```
