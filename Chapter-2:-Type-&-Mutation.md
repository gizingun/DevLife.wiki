### The fundametal types

Swift type system consists of a small number of fundametal types
  - named types
    * protocols, enumerations, structures and classes
  - compound types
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

4) Heap versus stack

`class` uses heap memory, `struct` and `enum` use stack memory
- value types fast because stack allocations are orders of magnitude faster than heap allocation

  * Each thread of execution has its own stack, allocating and deallocating onto a stack doesn't require expensive concurrency locks or fancy allocation strategies. (alloc and dealloc can be performed with single add or subtract instruction in a single clock tick)

  * Even though heap allocation has been highly optimized, the OS must protect against **heap fragmentation**, allocation & deallocation in heap memory require thousands of even million of instructions perform

  * The Swift compiler starts by allocating everything on the heap and then reasons about the object's lifetime to determine whether it can be allocated on the stack

    - Whether it is assigned to a heap or a stack depends on the lifetime
    - ex) escaping closure, class instance in a scope

5) Lifetime and identity

Value types don't have the notion of a lifetime or intrinsic identity
  - It's possible to give a value type identity by specifying a unique property (ex: @State)

Reference types automatically have an intrinsic identity
  - Because reside at a specific place in memory

6) Inheritance

classes use to realize runtime polymorphism
  - Classes dispatch their methods dynamically, whereas this doesn't happen for structures
  - Use `final` keyword, can have a side effect of devirtualizing them and making faster (hints for compiler)

7) Value semantics is composable

For example, an array of `struct` is also have value semantics.
Code synthesis happens during the type-checking phase of the compiler

### Functions and methods

Mutating and self
  - With a type method, compiler pass `self`(invisible parameter)
  - With a mutating method, compiler pass `self`(inout self)

### Enumerations

Enumerations are powerful value type that can model a finite set of states

### Types as documetation

Types can serve as documentation (high level abstraction)

### Improving type ergonomics

One of the great things about Swift is how you can extend the functionality and interoperability of existing types that you don’t even have the source for

### Associated values

Enumerations in Swift are quite powerful because they let you associate information with a particular case
  - model the valid states (example> Shape)
    ```swift
    enum Shape {
        case point(Point)
        case segment(start: Point, end: Point)
        case circle(center: Point, radius: Double)
        case rectangle(Rectangle)
    }
    ```

### Using `RawRepresentable`

Rather than having a property like `isValid`, it's better if you can make your custom type's initializer failable either
  - This explicit failure mode allows you to set up your code so the compiler forces you to check for error

### Copy-on-Write (CoW)

A resource-management technique used in computer programming to efficiently implement a "duplicate" or "copy" operation on modifiable resources