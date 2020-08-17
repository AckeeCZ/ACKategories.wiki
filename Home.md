# Types

  - [Base](./Base):​
    Just namespace for all base classes
  - [LoggerCategory](./LoggerCategory):​
    Contains pre-defined OSLog categories
  - [Logger](./Logger):​
    Wrapper class for os\_log function
  - [Base.ViewModel](./Base_ViewModel):​
    Base class for all view models
  - [UserDefault](./UserDefault):​
    A type safe property wrapper to set and get values from UserDefaults with support for defaults values.
  - [String.Side](./String_Side)

# Protocols

  - [OptionalProtocol](./OptionalProtocol)
  - [PropertyListValue](./PropertyListValue):​
    Taken from:​ https:​//github.com/guillermomuntaner/Burritos/blob/master/Sources/UserDefault/UserDefault.swift
    A type than can be stored in `UserDefaults`.
  - [Randomizable](./Randomizable):​
    Mark a type Randomizable
    to get automatically synthesized `.random()` method for `Collection`s
  - [Reusable](./Reusable)

# Operators

  - [=?(variable:​value:​)](./=%3F\(variable:​value:​\)):​
    Set value of left-hand side only if right-hand side differs from `nil`
  - [=?(variable:​value:​)](./=%3F\(variable:​value:​\)):​
    Set value of left-hand side only if right-hand side differs from `nil`
  - [+(lhs:​rhs:​)](./+\(lhs:​rhs:​\)):​
    Merge two dictionaries, if `lhs` contains same key as `rhs` it will be overwritten by `rhs` value
