### Objective

Learn how swift can control `Pointer`


### What is `Safe` code in Swift?

Swift is a memory-safe and type-safe language.

- Cannot access uninitialized memory and can only treat an instance as the type it was created

Safe code means the behavior is always expected even if the input is unexpected

- Crashing is considered a safe behavior if the input is not allowed

### Memory layout

Each type has `size`, `alignment` and `stride` that control how its memory is allocated.

The compiler actively tries to avoid `misaligned` value

### Trivial types

In Swift, `Int`, `Float`, `Double` and `Bool` are all trivial types

#### Ordering properties

```swift
struct IntBoolStruct {
  var intValue: Int
  var boolValue: Bool
}

MemoryLayout<IntBoolStruct>.size // 9
MemoryLayout<IntBoolStruct>.alignment // 8
MemoryLayout<IntBoolStruct>.stride // 16
```

<p align="center">
<img width="650" alt="스크린샷 2023-01-26 오후 3 53 39" src="https://user-images.githubusercontent.com/10703532/214774863-7289b38d-444f-428c-a239-92345754ae46.png">
</p>

```swift
struct BoolIntStruct {
  var boolValue: Bool
  var intValue: Int
}

MemoryLayout<IntBoolStruct>.size // 16
MemoryLayout<IntBoolStruct>.alignment // 8
MemoryLayout<IntBoolStruct>.stride // 16
```

<p align="center">
<img width="700" alt="스크린샷 2023-01-26 오후 3 53 44" src="https://user-images.githubusercontent.com/10703532/214774874-0e2e006b-d6c7-4cb1-9080-c548c339d297.png">
</p>

For the struct to be aligned, all the properties inside it must also be aligned.

#### Allocating for alignment
```swift
struct EmptyStruct {}

MemoryLayout<EmptyStruct>.size    // 0
MemoryLayout<EmptyStruct>.alignment    // 1
MemoryLayout<EmptyStruct>.stride    // 1
```

Anything in memory should have a size. Thus, one byte is allocated to the EmptyStruct (this value is represented in the stride)

#### Reference types

Reference types have a quite difference memory layout. When you have a pointer of such a type, you're pointing to a reference of that value and **not** the value itself

```swift
class IntBoolClass {
  var intValue: Int = 0
  var boolValue: Bool = false
}

MemoryLayout<IntBoolClass>.size       // returns 8
MemoryLayout<IntBoolClass>.alignment  // returns 8
MemoryLayout<IntBoolClass>.stride     // returns 8

class BoolIntClass {
  var boolValue: Bool = false
  var intValue: Int = 0
}

MemoryLayout<BoolIntClass>.size       // returns 8
MemoryLayout<BoolIntClass>.alignment  // returns 8
MemoryLayout<BoolIntClass>.stride     // returns 8

class EmptyClass {}

MemoryLayout<EmptyClass>.size       // returns 8
MemoryLayout<EmptyClass>.alignment  // returns 8
MemoryLayout<EmptyClass>.stride     // returns 8
```

### Pointer types
