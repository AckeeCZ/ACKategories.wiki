# PropertyListValue

Taken from:​ https:​//github.com/guillermomuntaner/Burritos/blob/master/Sources/UserDefault/UserDefault.swift
A type than can be stored in `UserDefaults`.

``` swift
public protocol PropertyListValue 
```

  - From UserDefaults;
    The value parameter can be only property list objects: NSData, NSString, NSNumber, NSDate, NSArray, or NSDictionary.
    For NSArray and NSDictionary objects, their contents must be property list objects. For more information, see What is a
    Property List? in Property List Programming Guide.
