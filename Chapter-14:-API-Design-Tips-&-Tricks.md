### What developer consider a good API
#### What do developer want?
- It should be obvious
- It should be well-documented
- Reduces mental load
- Being mordern

### How to separate and encapsulate your implementation details from your public API using access levels

#### What is the core of your API?

#### Using access levels properly

<img width="848" alt="스크린샷 2023-03-21 오후 1 32 57" src="https://user-images.githubusercontent.com/10703532/226517759-463343ae-fef5-4f5e-89e1-f51587a681ac.png">


### Powerful language features with examples you can leverage for your APIs, including examples from Swift itself: Literals, Dynamic Member Lookup, Dynamic Callable, Property Wrappers and others

#### Literals

```swift
public struct Path: ExpressibleByStringLiteral {
  private let path: String
    
  public init(stringLiteral value: StringLiteralType) {
    self.path = value
  }
    
  public func relativePath(to path: Path) -> Path {
    // Implementation ...
  }
}

// Option 1
Path("/Users/freak4pc/Work/")

// Option 2
let path: Path = "/Users/freak4pc/Work/
```

```swift
public struct AlphabeticArray<Element: Comparable>: Collection, ExpressibleByArrayLiteral {
  // Additional collection boilerplate here
  let values: [Element]
    
  public init(arrayLiteral elements: Element...) {
    self.values = elements.sorted(by: <)
  }
}

public func presentContacts(_ contacts: AlphabeticArray<String>) {
  print(contacts)
}

presentContacts(["Shai", "Elia", "Ethan"]) // Prints Elia, Ethan, Shai
```

```swift
public struct Headers {
  private let headers: [String: String]
  // Many other pieces of headers-specific functionality
}

extension Headers: ExpressibleByDictionaryLiteral {
  public init(dictionaryLiteral elements: (Header, String)...) {
    self.headers = Dictionary(uniqueKeysWithValues: elements.map { ($0.rawValue, $1) })
  }
  
  public enum Header: String {
    case accept = "Accept"
    case contentType = "Content-Type"
    case authorization = "Authorization"
    case language = "Accept-Language"
    // Additional headers
  }
}
```

#### Dynamic member lookup
```swift
extension SearchBar {  
  var isEnabled: Bool {
    get { textField.isEnabled }
    set { textField.isEnabled = newValue }
  }
  
  var keyboardType: UIKeyboardType {
    get { textField.keyboardType }
    set { textField.keyboardType = newValue }
  }
  
  // About 20 more of these ...
}
```

```swift
@dynamicMemberLookup
class SearchBar: UIControl {
  private var textField: UITextField

  subscript<T>(
    dynamicMember keyPath: WritableKeyPath<UITextField, T>
  ) -> T {
    get { textField[keyPath: keyPath] }
    set { textField[keyPath: keyPath] = newValue }
  }
}


let searchBar = SearchBar(...)
searchBar.isEnabled = true
searchBar.returnKeyType = .go
searchBar.keyboardType = .emailAddress
// etc, etc...
```

#### Dynamic member lookup
```swift
extension SearchBar {  
  var isEnabled: Bool {
    get { textField.isEnabled }
    set { textField.isEnabled = newValue }
  }
  
  var keyboardType: UIKeyboardType {
    get { textField.keyboardType }
    set { textField.keyboardType = newValue }
  }
  
  // About 20 more of these ...
}
```

Once you add the `@dynamicMemberLookup` annotation to SearchBar, Swift will look for both string-based and key path-based subscripts

```swift
@dynamicMemberLookup
class SearchBar: UIControl {
  private var textField: UITextField

  subscript<T>(
    dynamicMember keyPath: WritableKeyPath<UITextField, T>
  ) -> T {
    get { textField[keyPath: keyPath] }
    set { textField[keyPath: keyPath] = newValue }
  }
}
```

#### Dynamic callable

```swift
@dynamicCallable
struct Command {
  let base: String
  
  init(_ base: String) {
    self.base = base
  }
  
  func dynamicallyCall(withArguments args: [String]) {
    print(#line, base, args.joined(separator: " "))
  }
}

struct Shell {
  static let swift = Command("swift")
}


Shell.swift("--version")
```

#### Property wrappers

```swift
@propertyWrapper
struct AppStorage<Value> {
  var wrappedValue: Value {
    get { defaults.object(forKey: key) as? Value ?? fallback }
    set { defaults.setValue(newValue, forKey: key) }
  }
  
  private let key: String
  private let defaults: UserDefaults
  private let fallback: Value
  
  init(wrappedValue fallback: Value,
       _ key: String,
       store: UserDefaults = .standard) {
    self.key = key
    self.defaults = store
    self.fallback = fallback
    
    if defaults.object(forKey: key) == nil {
      self.wrappedValue = fallback
    }
  }
}

@AppStorage("counter") var counter = 4
@AppStorage("thing", store: customDefaults) var thing = "hello

```

### Documenting your API using Swift's powerful markup syntax

### A few important concepts and ideas related to the process of shipping your API to the world