## Higher-Order Functions

A higher-order function takes one or more functions as a parameter or use function as a return type

### As a parameter

#### Closures

As a parameter, closure and function both are the same practically.

Useful when you want to pass in as a parameter to the higher order function doesn't match the parameter signature.


#### Higher-order functions in the standard library

map, compactMap, flatMap, filter, reduce, sorted, split

`map` : applies an operation on all the elements, the result is a new array of the same size

`compactMap` : like `map` but the result array doesn't need to be the same size as the original

`flatMap` : like a map, but result is flatten

`filter` : filter a collection of many items based on criteria

`reduce` : merge a group of elements

`sorted` : sorts an array of elements

* The Swift standard library, use "Timsort", whith is a stable sorting algorithm

  - Here, stable means that if two elements have the same ordering score, then the order in which they appeared in the original set is maintained in the final ordered result

`split` : Split a string into pieces based on a given condition (like `components(separatedBy:)`)


### As a return type

#### Currying

The technique of break down a function that takes multiple parameters into a chain of functions in which each takes a single parameter

#### A generic currying function

```swift
func curry<A, B, C>(
  _ originalMethod: (A, B) -> C
) -> (A) -> (B) -> C
```

```swift
func curry<A, B, C>(
  _ originalMethod: @escaping (A, B) -> C
) -> (A) -> (B) -> C {
  return { a in
    { b in
      originalMethod(a, b)
    }
  }
}
```


#### Generic argument flipping

```swift
func flip<A, B, C>(
  _ originalMethod: @escaping (A) -> (B) -> C
) -> (B) -> (A) -> C {
  return { b in { a in originalMethod(a)(b) } }
}
```

#### Example of currying & flipping

```swift
extension Int {
  func word() -> String? {
    let formatter = NumberFormatter()
    formatter.numberStyle = .spellOut
    return formatter.string(from: self as NSNumber)
  }
}

==================================================

1.word() // one
2.word() // two
3.word() // three

==================================================

Int.word // (Int) -> () -> Optional<String>

==================================================

Int.word(1)() // one
Int.word(2)() // two
Int.word(3)() // three

==================================================

flip(Int.word)()(1)  // one

==================================================

var flippedWord = flip(Int.word)()

==================================================

[1, 2, 3, 4, 5].map(flippedWord)
// ["one", "two", "three", "four", "five"]
```

```swift
func reduce<A, C>(
  _ originalMethod: @escaping (A) -> () -> C
) -> (A) -> C {
  return { a in originalMethod(a)() }
}

var reducedWord = reduce(Int.word)
```

