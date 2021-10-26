# Extensions on UISearchBar

## Properties

### `textField`

Shorthand for contained textField

``` swift
@available(iOS, deprecated: 13, renamed: "searchTextField")
    var textField: UITextField! 
```

On iOS 13+ this just calls `searchTextField`, and if you're targeting iOS 13+,
you should use that as you get `UISearchTextField` instead of just `UITextField`.
