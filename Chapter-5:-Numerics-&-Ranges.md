### Objective

To investigate properties of integers and floating-point numbers


### Representing numbers

In base-10 number (10-radix), `123.75` is representing as

<p align="center">
<img width="358" src="https://user-images.githubusercontent.com/10703532/208334474-dc54f938-f2c5-42dd-bae1-a3f94fc9ab9c.png">
</p>

Computer transistors act like high-speed switches that can either on or off (be matched to `1` or `0`)

If `123.75` represented in binary (2-radix)

<p align="center">
<img width="497" src="https://user-images.githubusercontent.com/10703532/208335071-ef932e68-4486-4f63-bab4-41c82b2602cc.png">
</p>

decimal number is less efficient in terms of space and computing

each digit wastes ```4-log2(10) = 0.678``` bits

##### Terms
  - **MSB** - most significant bit, **LSB** - least significant bit

### Integers

Swift supports all the standard integer sizes (Int8, UInt8, Int16, UInt16, Int32, UInt32, Int64, UInt64)

<p align="center">
<img width="629" alt="스크린샷 2022-12-19 오후 12 00 33" src="https://user-images.githubusercontent.com/10703532/208351216-8e22bb5e-c203-4e6f-85a4-eda23fd297ee.png">
</p>

If you use Int in day-to-day programming, it is 32 bit on older 32-bit hardware and 64 bits on 64-bit hardware

Swift will halt when meet a overflow (if use `&` with operation prefix, swift won't halt)

#### Protocol oriented integers

Swift's integer types are _struct_-based values that wrap an LLVM numeric built-in type.
- Can define properties and methods and conform to protocols

##### Integer's protocol hierarchy
<p align="center">
<img width="665" src="https://user-images.githubusercontent.com/10703532/208351926-940a2c49-a708-4b06-972d-75138a3cdd7e.png">
</p>

<p align="center">
<img width="388" src="https://user-images.githubusercontent.com/10703532/208352186-81eb0263-1e84-4b3d-a441-3a7430f978a9.png">
</p>


#### Two's complement

All modern hardware uses two's complement representation
  * every bit pattern has a unique value 
  * Also, addition and subtraction use the same hardware circuit

<p align="center">
<img width="483" src="https://user-images.githubusercontent.com/10703532/208352962-db85eb93-9758-4f98-906a-361769d98967.png">
</p>

###### Ref
https://st-lab.tistory.com/189

#### Endian operations

The term of `endian` comes from "Gulliver's Travels"
- Two competing ideologies whether should crack the little end or big end of an egg.

In computer number representation, the endian describes whether the smallest or largest byte appears first or last

Everything in a hardware echosystem like Apple's is little-endian, but you'll find needing to deal with both endians. (ex PNG format)

Swift integer types make it easy. (Thanks to `BinaryInteger` protocol)

#### Arithmetic operations

`AdditiveArithmetic` and `Numeric` protocol give basic addition, subtraction and multiplication

`FixedWidthInteger` introduces the notion of operations that wrap
  * ex) `UInt8.max + 1` will halt program, but `UInt8.max &+ 1` will wrap it around back to zero
  * `&+` operation is not fast. because of compiler need additional checks

##### Bit Reverse operation

`Divide and conquer` approach

[v1]

```swift
private extension UInt8 {
  mutating func reverseBits() {
    self = (0b11110000 & self) >> 4 | (0b00001111 & self) << 4
    self = (0b11001100 & self) >> 2 | (0b00110011 & self) << 2
    self = (0b10101010 & self) >> 1 | (0b01010101 & self) << 1
  }
}

extension FixedWidthInteger {
  var bitReversedV1: Self {
    var reversed = byteSwapped
    withUnsafeMutableBytes(of: &reversed) { buffer in
      buffer.indices.forEach { buffer[$0].reverseBits() }
    }
    return reversed
  }
}
```

[Improved]
```swift
extension FixedWidthInteger {
  var bitReversed: Self {
    precondition(MemoryLayout<Self>.size <= MemoryLayout<UInt64>.size)
    var reversed = UInt64(truncatingIfNeeded: self.byteSwapped)
    reversed = (reversed & 0xf0f0f0f0f0f0f0f0) >> 4 | (reversed & 0x0f0f0f0f0f0f0f0f) << 4
    reversed = (reversed & 0xcccccccccccccccc) >> 2 | (reversed & 0x3333333333333333) << 2
    reversed = (reversed & 0xaaaaaaaaaaaaaaaa) >> 1 | (reversed & 0x5555555555555555) << 1
    return Self(truncatingIfNeeded: reversed)
  }
}
```

### Floating-point

#### The floating-point protocols

<p align="center">
<img width="644" src="https://user-images.githubusercontent.com/10703532/208647782-7309b517-f215-4208-a4d8-d59a090fd5be.png">
</p>


#### Uderstanding IEEE-754

The idea of variable precision

`(-1 ^ sign) * significand * (radix ^ exponent)`

<p align="center">
<img width="668" src="https://user-images.githubusercontent.com/10703532/208649509-7a32987d-2a16-4548-9fb6-0dd509dd2a54.png">
</p>

For any `BinaryFloatingPoint`, the radix is two
  - A radix of two is a very efficient but can't exactly represent some common numbers such as 0.1

The exponent is computed by taking a **bias** value and subtracting the magnitude of the exponent bits
  - `bias = 2 ^ (exponentBitCount - 1) - 1`

<p align="center">
<img width="578" src="https://user-images.githubusercontent.com/10703532/208657420-847612e0-4fbc-4808-abce-2ae2f2e8419b.png">
</p>

#### Subnormals

Values can either be **normal** or **subnormal** or neither in the case of zero
  - A subnormal assumes the zero leading bit and support really small numbers
  - Subnormal numbers were a controversial part of the IEEE-754 spec
    * implemented on Intel and newer ARM devices, not implemented on all version of ARM (ARMv7 and earlier)

#### Special values

Floating-point numbers can represent special values that integers can't
  - infinity, NaN, Signaling NaN, greatestFiniteMagnitude, leastNomalMagnitude, leastNonzeroMagnitude
    * signaling NaN : may cause a hardware trap if operate on it (but, Many hardware will immediately convert a signaling NaN into a quite one)

#### What is `ulp`?
  - unit of least precision

The code below is will happen the value is large enough
```swift
if value == value + 1 { 
  fatalError("Can this happen?") 
}
```
```swift
let testValue = Float16.greatestFiniteMagnitude // 6604 (ulp is 32)
if testValue == testValue - 1 {
  fatalError("Can this happen?")
}
```
<p align="center">
<img width="773" src="https://user-images.githubusercontent.com/10703532/208797597-4e227997-1107-4e41-b149-cb3b37795340.png">
</p>

Although `BinaryFloatingPoint` types are great for overall range and precision, they're ill-suited to things like currency
  - Should use `Decimal` type : can represent 0.1 exactly

###### Ref

About float
- https://m.blog.naver.com/winzone/70175202044
- https://codetorial.net/articles/floating_point.html
- https://zeddios.tistory.com/481

About `isCanonical`
- https://developer.apple.com/documentation/swift/floatingpoint/iscanonical

About `ulp`
- https://developer.apple.com/documentation/swift/floatingpoint/ulp

About `subnormal`
- http://egloos.zum.com/studyfoss/v/4960394

### Full generic programming with floating-point

`BinaryFloatingPoint` protocol is useful but lacks methods, such as logs, exponents, trig functions

If you want to go further, use `Numerics` package
  - https://www.swift.org/blog/numerics/

The Swift Numerics package adds important protocols to the standard library (including `AlgebraicField`, `ElementaryFunctions`, `RealFunctions` and `Real`)

<p align="center">
<img width="506" src="https://user-images.githubusercontent.com/10703532/208673836-8a0ae658-7814-453e-9861-456c5d626087.png">
</p>

Numeric package make empty protocol called `Real` that combines all the interesting protocols (so you can write generic numeric algorithms)
```swift
func compute<RealType: Real>(input: RealType) -> RealType {
  // ...
}
```

example) In Numeric package > Float16+Real.swift
```swift
@available(macOS 11.0, iOS 14.0, tvOS 14.0, watchOS 7.0, *)
extension Float16: Real {
  @_transparent
  public static func cos(_ x: Float16) -> Float16 {
    Float16(.cos(Float(x)))
  }
  
  @_transparent
  public static func sin(_ x: Float16) -> Float16 {
    Float16(.sin(Float(x)))
  }
.
.
.
```

The Swift Numerics package also introduces a `Complex` number type that consists of two floating-point types conforming to `Real`

#### What is the Mandelbrot set?

A collection of complex numbers are not diverged even if repeatedly squared

### What is SIMD?

Single-Instruction-Multiple-Data (SIMD)

<p align="center">
<img width="682" src="https://user-images.githubusercontent.com/10703532/209054457-b4e5ee88-0683-4424-8168-55295a8bf612.png">
</p>

###### Ref
- https://m.blog.naver.com/fs0608/221650925743

### Range

Range is a generic struct with a `lower` and `upper` of type `Bound` that conforms to Comparable
- Part of the ever extensible, standard library

Partial Range

<p align="center">
<img width="945" src="https://user-images.githubusercontent.com/10703532/209055145-357776c0-cb7a-4796-ad06-1b76a947a95e.png">
</p>


#### Range expressions

If writing a function that takes a range as an input, It's recommended to use the `RangeExpression` protocol
- `RangeExpression` can be used to unify the different range types

<p align="center">
<img width="647" alt="스크린샷 2022-12-22 오후 1 20 49" src="https://user-images.githubusercontent.com/10703532/209055157-bbbcefff-1c7a-43ba-8e51-29851b2cbdc4.png">
</p>



