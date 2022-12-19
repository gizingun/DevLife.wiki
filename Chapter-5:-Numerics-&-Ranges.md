### Objective

To investigate properties of integers and floating-point numbers

### Representing numbers

In base-10 number (10-radix), `123.75` is representing as

<p align="center">
<img width="358" src="https://user-images.githubusercontent.com/10703532/208334474-dc54f938-f2c5-42dd-bae1-a3f94fc9ab9c.png">
</p>

Computer transistors act like high-speed switches that can either on or off (be matched to `1` or `0`)

if `123.75` represented in binary (2-radix)

<p align="center">
<img width="497" src="https://user-images.githubusercontent.com/10703532/208335071-ef932e68-4486-4f63-bab4-41c82b2602cc.png">
</p>

decimal number is less efficient in terms of space and computing

each digit wastes ```4-log2(10) = 0.678``` bits


[Terms]
  - **MSB** - most significant bit, **LSB** - least significant bit

### Integers

Swift supports all the standard integer sizes (Int8, UInt8, Int16, UInt16, Int32, UInt32, Int64, UInt64)

<p align="center">
<img width="629" alt="스크린샷 2022-12-19 오후 12 00 33" src="https://user-images.githubusercontent.com/10703532/208351216-8e22bb5e-c203-4e6f-85a4-eda23fd297ee.png">
</p>

If you use Int in day-to-day programming, it is 32 bit on older 32-bit hardware and 64 bits on 64-bit hardware

Swift will halt when meet a overflow (if use `&` with operation prefix, swift won't halt)