### The fundametal types

Swift type system consists of a small number of fundametal types
  - named types
    * protocols, enumerations, structures and classes
  - compund types
    * functions and tuples

The standart library types (Bool, Int, Double, String, Optional, Array and Dictionary) are compositions of fundametal types


### Differences of `struct` and `class`

1) Automatic initialization

`class` must define at least one initializer, `struct` has a **member-wise initializer** without define initializer
- For `struct` | If you want compiler generated intializer and a custom one. define custom initializer in an extension

2) Copy semantics

`class` has **reference semantics**, `struct` has **value semantics**

3) Scope of mutation

Swift supports an **instance-level** mutation model
- If use `let` keyword instead of `var` keyword, you can lock down an instance from mutation

Value semantics through immutability
- `class` can have value semantics through use `let` keyword to it's properties
- Objective-C uses a **type-level** mutation (ex: NSString / NSMutableString)





