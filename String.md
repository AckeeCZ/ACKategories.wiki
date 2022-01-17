# Extensions on String

## Properties

### `firstLetter`

Returns first letter of self

``` swift
public var firstLetter: String? 
```

### `isNumeric`

Returns true if string contains just numeric characters

``` swift
public var isNumeric: Bool 
```

## Methods

### `random()`

``` swift
public static func random() -> String 
```

### `random(minLength:maxLength:allowedCharacters:)`

``` swift
public static func random(minLength: Int = 5,
                              maxLength: Int = 10,
                              allowedCharacters: String = "abcdefghijklmnopqrstuvwxyzěščřžýáíéABCDEFGHIJKLMNOPQRSTUVWXYZĚŠČŘŽÝÁÍÉ0123456789") -> String 
```

  - Parameters:
      - minLength: Minimum length of a returned String
      - maxLength: Maxium length of a returned String
      - allowedCharacters: Letters that will be used in the randomization
  - Returns: Randomized String

### `localized(comment:value:tableName:bundle:)`

Uses `self` as key in stringsfile and returns its localized value or `self`

``` swift
public func localized(comment: String = "", value: String = "", tableName: String? = nil, bundle: Bundle = .main) -> String 
```

#### Parameters

  - comment: Comment to string usage, is displayed if `key` is missing in table and `value` is empty string
  - value: Value to be displayed if `key` is missing, if empty string then `key` is displayed
  - tableName: Name of strings table
  - bundle: Bundle where localization table is stored

### `normalized()`

Normalizes string - removes interpuction etc.

``` swift
public func normalized() -> String 
```

### `matchesRegex(_:)`

Returns **true** if `self` matches `regex`

``` swift
public func matchesRegex(_ regex: String) -> Bool 
```

### `isValidEmail(regex:)`

Check if `self` is valid email with default regex

``` swift
public func isValidEmail(regex: String = "[A-Z0-9a-z._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,64}") -> Bool 
```

### `leftPadding(toLength:withPad:)`

Fill string with padding character to mach given length

``` swift
public func leftPadding(toLength: Int, withPad character: Character) -> String 
```

### `trimmed(characterSet:from:)`

Removes characters in `characterSet` from sides of string

``` swift
public func trimmed(characterSet: CharacterSet = .whitespacesAndNewlines, from side: Side = .both) -> String 
```

### `trimmed(charactersIn:from:)`

Removes characters in `characterSet` from sides of string

``` swift
public func trimmed(charactersIn string: String, from side: Side = .both) -> String 
```

### `removingDiacritics(_:)`

Removes diacritics from string using given locale

``` swift
public func removingDiacritics(_ locale: Locale = Locale.current) -> String 
```

If no locale is given `Locale.current` is used
