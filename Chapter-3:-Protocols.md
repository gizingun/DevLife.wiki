### Protocol refresher

- Hiding information

  * **Protocol** is **a type system tool** that allows **multiple types to be used as the same super type** by hiding information about the type. (like `interface`)

- Encoding semantics

  * Protocol is used to describe semantic requirements

- Protocol syntax

  * Every type in Swift can implement a protocol (structs, classes and even enums)

  * Inheritance in protocols work similarly to classes

  * Protocol have to use `mutating` keyword for method, that change its property for struct. (but, Classes are already mutable by default)

  * Protocol can conform types using **extensions**

  * Not all members of protocol need to be required (by implementation at extending the protocol itself)

  * You can limit a protocol to be conformed to only by classes (by inheriting the `AnyObject` protocol)

  * You can limit a protocol to only subclasses of a specific class

    - example
      ```swift
      protocol LocalizableViewController where Self: UIViewController {
        func showLocalizedAlert(text: String)
      }
      ```
### Behind the scenes of protocols

- Static and dynamic dispatch

  * Swift finds a function name, it jumps to the address of that function and starts executing the code

  * `Static dispatch` is fairly straightforward

    - It happens when you know for sure that a function will never change (global functions, methods declared in structs, and methods on `final` classes)

      * `inline` : replaces a function call with the full body of that function at compile time

  * `Dynamic dispatch`

    - non-final class instance can be declared in multiple possible places. This means **the compiler can't know ahead of time what the exact address of a function will be**.

    - Instead, it uses `witness table` (`v-table` or `virtual table`)

    - Every type that implements a protocol gets its own **protocol witness tablr**

  * Dealing with extensions

    - extension methods rely entirely on static dispatch

      * Added method at protocol extension that is not part of the protocol : rules static dispatch

    - If you want to override the extension method, you have to add it as a protocol requirement

### Protocols and the type system 

  * Existential types allow you to use protocol as `type` (method parameters, array elements, variables and other data sturctures)

      ```swift
      // Greetable is protocol, GermanGreeter is concrete type
      let greeter: Greetable = GermanGreeter()
      ```

  * Compose multiple protocol

      ```swift
      // Greeter & Localizable are protocols
      func localizedGreet(with greeter: Greeter & Localizable)
      ```

  * Can define an extension of all subclasses of a class that also conform to a protocol

      ```swift
      extension UITableViewDelegate where Self: UIViewController {
        func showAlertForSelectedCell(at index: IndexPath) {
          // ...
        }
      }
      ```

  * Can drill down to extend generic types where their generic parameter conforms to a protocol

      ```swift
      extension Array where Element: Greetable {
        var allGreetings: String {
          self.map { $0.greet() }.joined()
        }
      }
      ```

  * Can add conformance to a protocol for a generic type whose generic parameter conforms to a protocol

      ```swift
      extension Array: Localizable where Element: Localizable {
        static var supportedLanguages: [Language] {
          Element.supportedLanguages
        }
      }
      ```

### Synthesized protocol conformance

* Swift generates a synthesized protocol implementation (Equatable, Hashable, Compareable, Codable[Encodable & Decodable])

  - Swift can generate conformance to a protocol only if all properties also confirm to that protocol

### Tip & Converntion for delegate pattern

* Define the `delegate` as inheriting from AnyObject

* Use `weak` keyword when define a delegate variable

* Methods that return a value are named after the value they return

* Methods that perform side effects, are named after the delegate's source object