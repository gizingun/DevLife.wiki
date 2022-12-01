### Generic syntax

#### The function generic

  - The name of T is just user-defined
  - Once define the type parameter, also can use it in the rest of the function's declaration and body
  - If function is very generic, it's fine to use single letter type parameter, if not it's best to use more descriptive type name (like **Element**, **Value**, **Output**, etc)

```swift
func replaceNilValues<T>(from array: [T?], with element: T) -> [T] {
  array.compactMap {
    $0 == nil ? element : $0
  }
}
```

  - Swift allows you to add constraints to your generic types

```swift
func max<T: Comparable>(lhs: T, rhs: T) -> T {
  return lhs > rhs ? lhs : rhs
}
```

#### Generic types

  - Array, dictionaries and Combine publishers are all generic types
  - Like generic functions, generic types also have type parameters

```swift
struct Preference<T> {
  let key: String

  var value: T? {
    get {
      UserDefaults.standard.value(forKey: key) as? T
    } set {
      UserDefaults.standard.setValue(newValue, forKey: key)
    }
  }
}
```

  - **specialization** : The process of replacing a type parameter with a concrete type value

```swift
var volume = Preference<Float>(key: "audioVolume")
volume.value = 0.5
```

  - Generic types itself is not a type, more like a blueprint
    * If you try to use Generic type as the type of variable, you get a compiler error

#### Protocols with associated types (PATs)

  - PATs are structured a little differently
    * Instead of the generic type being a parameter of the protocol, it's one of the protocol's requirements

```swift
protocol Request {
  associatedtype Model
  func fetch() -> AnyPublisher<Model, Error>
}
```

  - Don't need to add typealias as long as use the type when implementing on of the protocol's methods
    * Swift can infer the associated type

```swift
struct TextRequest: Request {
  typealias Model = String

  func fetch() -> AnyPublisher<Model, Error> {
    Just("")
      .setFailureType(to: Error.self)
      .eraseToAnyPublisher()
  }
}
```

```swift
struct TextRequest: Request {
  func fetch() -> AnyPublisher<String, Error> {
    // ...
  }
}
```

  - Like generic types, **PATs are not types**!
    * The error below is due to Swift needs to have a concrete type to work with at compile-time
    * Depending on the type parameters, method and property implementations can change, and the object itself can be laid out differently in memory

<img width="1000" src="https://user-images.githubusercontent.com/10703532/204948144-4229cea6-267c-41f1-8c1e-b22fe28384d9.png">

#### Extending generics

  * Can extends generics, with the added benefit that you get access to the type parameters inside the extension

```swift
extension Preference {
  mutating func save(from untypedValue: Any) {
    if let value = untypedValue as? T {
      self.value = value
    }
  }
}
```

  * Like protocol extensions, you can also constrain extensions of generic types

```swift
extension Preference where T: Decodable {
  mutating func save(from json: Data) throws {
    let decoder = JSONDecoder()
    self.value = try decoder.decode(T.self, from: json)
  }
}
```

  * Can also constrain a single method

```swift
extension Preference {
  mutating func save(from json: Data) throws where T: Decodable {
    let decoder = JSONDecoder()
    self.value = try decoder.decode(T.self, from: json)
  }
}
```
#### Self and meta-types

  - `self` inside an instance method is instance of that type (class, struct, enum ...)
  - `self` in a class method is the class itself - **value of current type**
    * because there is no instance

  - In the example below. "Network" is `meta-type`. (hold all subtypes of Networker)
```swift
class Networker {
  class func whoAmI() {
    print(self)
  }
}

Networker.whoAmI() // "Networker
```

  - To use a type itself as a value, you need to use **Type.self**

```swift
let networkerType: Networker.Type = Networker.self
```

  - `Self` is always an alias to the concrete type of the scope it appears in
    * `Self` is useful when you want to return the current concrete type

```swift
extension Request {
  func whoAmI() {
    print(Self.self)
  }
}

TextRequest().whoAmI() // "TextRequest
```
