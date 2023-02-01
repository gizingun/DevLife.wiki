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

Swift provide different pointer type. (Each own control safety level or unsafety levels)

**Raw Pointer**
* basic pointer on a specific byte
* can't work on reference or non-trivial types
  - UnsafeRawPointer / UnsafeRawBufferPointer = read only
  - UnsafeMutableRawPointer / UnsafeMutableRawBufferPointer = for read & write

**Typed Pointer**
* knows the type of the object it points at
  - UnsafePointer<Type> / UnsafeBufferPointer<Type> = read only
  - UnsafeMutablePointer<Type> / UnsafeMutableBufferPointer<Type> = for read & write

#### Raw Pointers

```swift
var int16Value: UInt16 = 0x1122 // 4386
MemoryLayout.size(ofValue: int16Value) // 2
MemoryLayout.stride(ofValue: int16Value) // 2
MemoryLayout.alignment(ofValue: int16Value) // 2
```

```swift
let int16bytesPointer = UnsafeMutableRawPointer.allocate(
  byteCount: 2,
  alignment: 2)
defer {
  int16bytesPointer.deallocate()
}
int16bytesPointer.storeBytes(of: 0x1122, as: UInt16.self)
```

For pointers, you're taking care of everything (allocating the memory and deallocating it)

```swift
let firstByte = int16bytesPointer.load(as: UInt8.self)  // 34 (0x22)

let offsetPointer = int16bytesPointer + 1
let secondByte = offsetPointer.load(as: UInt8.self)     // 17 (0x11)
```
This is because value are stored in `little-endian` format in most of apple devices

#### Unsafety of raw pointers

Swift won't stop because it's your responsibility

```swift
let offsetPointer2 = int16bytesPointer + 2
let thirdByte = offsetPointer2.load(as: UInt8.self)  // Undefined
```

```swift
offsetPointer2.storeBytes(of: 0x3344, as: UInt16.self)
```

Misaligned error
- Reading the value using a type that has an alignment of two from an address in odd location

```swift
let offsetPointer = int16bytesPointer + 1
let misalignedUInt16 = offsetPointer.load(as: UInt16.self)

// Fatal error: load from misaligned raw pointer
```

#### Raw buffer pointers
```swift
let size = MemoryLayout<UInt>.size // 8
let alignment = MemoryLayout<UInt>.alignment // 8

let bytesPointer = UnsafeMutableRawPointer.allocate(
  byteCount: size,
  alignment: alignment)
defer {
  bytesPointer.deallocate()
}
bytesPointer.storeBytes(of: 0x0102030405060708, as: UInt.self)


let bufferPointer = UnsafeRawBufferPointer(
  start: bytesPointer,
  count: 8)
for (offset, byte) in bufferPointer.enumerated() {
  print("byte \(offset): \(byte)")
}


// byte 0: 8
// byte 1: 7
// byte 2: 6
// byte 3: 5
// byte 4: 4
// byte 5: 3
// byte 6: 2
// byte 7: 1
```

#### Typed pointers

A typed pointer means that the compiler tracks the data type for this pointer and reads the number of bytes matching the type's size to give you a proper value

```swift
let count = 4

let pointer = UnsafeMutablePointer<Int>.allocate(capacity: count) // 1
pointer.initialize(repeating: 0, count: count) // 2
defer {
  pointer.deinitialize(count: count)
  pointer.deallocate()
}
// 3
pointer.pointee = 10001
pointer.advanced(by: 1).pointee = 10002
(pointer+2).pointee = 10003
pointer.advanced(by: 3).pointee = 10004

pointer.pointee // 10001
pointer.advanced(by: 1).pointee // 10002
(pointer+1).pointee // 10002
pointer.advanced(by: 2).pointee // 10003
(pointer+3).pointee // 10004
// 4
let bufferPointer = UnsafeBufferPointer(
  start: pointer,
  count: count)
for (offset, value) in bufferPointer.enumerated() {
  print("value \(offset): \(value)")
}

// value 0: 10001
// value 1: 10002
// value 2: 10003
// value 3: 10004
```

Once you create a raw pointer, you can bind it to a type by ceating a typed pointer and use it normally
Also, you can rebind a typed pointer to a different type.

### Memory binding

Memory binding means specifying an area in memory as a value of a specific type

- Type punning
- Related types
- Strict aliasing
- Layout compatibility

#### Punning

Type punning is when a part of memory is bound to a type, then you bind it to a different and unrelated type

```swift
let rawPointer = UnsafeMutableRawPointer.allocate(byteCount: 2, alignment: 2)
defer {
  rawPointer.deallocate()
}

let float16Pointer = rawPointer.bindMemory(to: Float16.self, capacity: 1)
let uint8Pointer = rawPointer.bindMemory(to: UInt8.self, capacity: 2)

float16Pointer.pointee = 0xABC0 // 43968

uint8Pointer.pointee // 0x5E = 94
uint8Pointer.advanced(by: 1).pointee // 0x79 = 121
```

#### Related types

To rebind from one type to another type safely, both types should be `related` and `layout compatible`, and should respect `strict aliasing` rules

To say two types are related
- Both types are identical or one is a `typealias` of the other
- One type may be a tuple, a struct of an enum that contains the other type
- One type may be an existential (a protocol) that conforming types will contain the other type
- Both types are classes, and one is a subclass of the other

#### Strict aliasing

If you have two pointers of value or class type, the both must be related. This means that changing the value of one pointer changes the other pointer in the same way

One reason it's important to ensure the two types are `related` and not only `layout compatible` is to make sure that compiler optimizations don't break your code in future version

