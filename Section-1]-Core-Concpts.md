## Introduction
#### 초기 목표
  - 최신 언어 특성 반영
  - automatic memory management
  - Defining as much of the language as possible in the library instead of the compiler (?)
    - 기본적인 문법만 정의하고 (최대한 심플) 그 외의 것들은 라이브러리 수준으로 제공? : 복잡한 컴파일러 X
  - Making the language defaults safe to avoid costly undefined behavior (?)
    - 타입 세이프티
  - 진입장벽 최소화

#### Swift.org
  - swift toolchain 다운로드 가능
  - swift 발전의 장 (커뮤니티가 언어에 대해 제안하고 구현해서 반영하는 장소로서의 기능)

#### Easy onboarding
  - 강력한 타입추론과 boilerplate의 불필요성 (간결성?)은 스크립트 언어로 보이게 해줌
    - (예시로 hello world 하나가지고 참 생색은...)
    ```swift
    print("hello, world")
    ```

  - Swift embraces the philosophy of progressive disclosure, which means you're exposed to only the language complexity you need (?)
    - 필요한 부분만 파악해서 사용할 수 있도록 언어를 잘 만들었다 정도로 이해?
  - "Language without borders" "infinitely hackable" 추구 (?)
    - c와 python과 스크립트와 호환성을 높임 : 뒷장에서 살펴보겠지..?

#### Multi-paradigm
  - wwdc에서 시연을 통해 "현대 언어" 특성을 소개
    ```
    - functionally mapped srtring  to SpriteKit images
      * 이모티콘이나 이미지도 코드상으로 문자열처럼 사용할수 있는부분?을 의미하는것일까?
    - 복잡하고 거대한 object-oriented frameworks (UIKit, CoreData, SpriteKit ..) 핸들링 (?)
      * 기존 framework (UIKit 등) 을 핸들링 하는 부분을 현대 언어의 특성이라고 표현한건가?
    - map, reduce, filter와 같은 "Higher-Order Function" 
      * HOF란? [1) 하나 이상의 함수를 인자로 받음 2)함수를 결과로 반환] 2가지중 하나라도 만족하는 경우를 말함
    ```
  - 명령형 vs 함수형
    - 개선된 버전에서 total은 immutable로 선언되어 추후 변경의 걱정을 할 필요가 없음
    <img width="800" alt="스크린샷 2022-10-17 오전 11 06 50" src="https://user-images.githubusercontent.com/10703532/196074015-4a08db2a-16bb-4bd1-8e9d-f01d22d28ac4.png">
    <img width="800" alt="스크린샷 2022-10-17 오전 11 06 53" src="https://user-images.githubusercontent.com/10703532/196074024-b55af2b3-02f6-4684-9dd9-50cfc8137f23.png">

    - 예) 음수가 나오는 경우 accumulate 중지해야하는 경우라면?
      - ealry return 개선, swift mutation model 활용해서 var -> let으로 선언가능하도록 개선
    <img width="800" alt="스크린샷 2022-10-17 오전 10 53 07" src="https://user-images.githubusercontent.com/10703532/196074097-a1dd3cac-23da-400e-a0e8-b407ad4f670d.png">
    <img width="800" alt="스크린샷 2022-10-17 오전 10 53 27" src="https://user-images.githubusercontent.com/10703532/196074119-951b0cde-65d2-4cf2-a27a-d1abeec7491c.png">
    <img width="800" alt="스크린샷 2022-10-17 오전 10 53 32" src="https://user-images.githubusercontent.com/10703532/196074124-6e0fa691-7ab9-48ba-b56f-af50d7f40566.png">

#### The Swift compiler
  - source code를 실행가능한 object code로 변환. on LLVM
  - **lowering**

<p align="center">
<img width="300" alt="스크린샷 2022-10-18 오후 11 36 20" src="https://user-images.githubusercontent.com/10703532/196461153-72dfb261-8256-4e7f-8296-e16e7f6e8193.png">
</p>

    ```
    [Parse]
    - swift source code를 token으로 분해 (make AST[Abstract syntax tree])

    [Semantic Anlysis(Sema)]
    - 생성된 AST 분석 (이때 **type checking** 수행)
    - 타입체킹이 끝난 AST를 **SILGen**에 전달

    [SILGen]
    - SIL : Swift Intermediate Language
            basic computation block을 포함 -> reference count, dispatch rule 등을 이해
            raw / canonical 두가지의 SIL 존재
            source location 정보를 포함 -> 의미있는 에러 생산에 사용됨

      - raw SIL은 AST로부터 raw SIL을 생성. 이는 최적화와 진단을 수행하지 않고, 어느 정도 오류를 내포하고 있으며, 이 코드로 네이티브 코드를 생성하는데 사용할 수 없음
      - canonical SIL은 데이터 흐름상의 에러가 제거된 상태이면서 최적화 및 진단을 수행한 결과, 네이티브 코드 생성하는데 사용 가능

    [IRGen]
    - SIL을 LLVM의 IR(Intermidediate representation)으로 변환하는 툴, LLVM IR은 swift의 특성을 모름 (type 등의 정보)

    [LLVM]
    - IR -> machine instructions (ARM, x86 ..)
    ```
  - 기타 툴(fommatter, refactoring tool, documentation generator and syntax highlighter)은 예를 들면 AST와 같은 중간결과물을 사용
    - LLVM 및 Clang 컴파일 도입 이전에는 위의 툴들은 각각 다른 Parser를 사용

#### The masic of SIL
  - SILGen 혁신 (개인적인 의역 - 새로웠다정도의 의미)
    - 언어적 특성을 알 수 있는 중간 언어로의 번역은 성능개선이나 최적화등을 하는데 테스트 가능하도록 했다
  - **Overflow detection**
    - 컴파일 타임에 overflow 검출 (SILgen pass)

<p align="center">
<img width="700" alt="스크린샷 2022-10-18 오후 11 40 06" src="https://user-images.githubusercontent.com/10703532/196462103-b8d9d4fd-6ab6-4e9e-b2ad-571c66f64ea7.png">
</p>

  - Definite initialization
    - swift는 메모리가 초기화 되기전에 접근이 불가능함 (safe language)
    - SILGen을 통해 초기회되기전에 접근하는 상황을 인지가능하기 때문
  - Allocation and devirtualization
    - SILGen은 allocation과 method call의 최적화를 도움

<p align="center">
<img width="1200" alt="스크린샷 2022-10-21 오전 10 59 35" src="https://user-images.githubusercontent.com/10703532/197093411-050d3beb-1298-4005-8a21-ecde3121a5e6.png">
</p>

  - Raw SIL
    ```
    swiftc -O -emit-silgen magic.swift > magic.rawsil
    ```
    위의 방법으로 Raw SIL 생성 가능 (아래의 사진은 magic test함수 부분의 발췌)

<p align="center">
<img width="1232" alt="스크린샷 2022-10-21 오전 11 22 18" src="https://user-images.githubusercontent.com/10703532/197096399-a1b3a3b2-a645-4638-8d54-f8fcc1703d87.png">
</p>


    - label **bb0** basic block을 나타냄 (하나의 로직[computation] 수행 단위)
      - if / else가 사용된다면 2개의 basic block이 생성됨
    - %1, %1 은 가상 레지스터를 나타냄 (Single Static Assignment 형태 - 사용제약이 없고, 재사용되지 않음)
    - allocating, assigning, calliong, deallocating 등을 알 수 있음


  - Canocical SIL
    - -O 를 통해 최적화 off
    ```
    swiftc -O -emit-sil magic.swift > magic.sil
    ```

<p align="center">
<img width="1221" alt="스크린샷 2022-10-21 오전 11 33 53" src="https://user-images.githubusercontent.com/10703532/197097798-58a195bc-60ef-43cb-b019-d443af20417e.png">
</p>

  - Raw SIL, Canocical SIL sample
    - Raw SIL : sample) https://github.com/gizingun/DevLife/blob/master/test.rawsil
    - Canocical SIL : sample) https://github.com/gizingun/DevLife/blob/master/test.sil

#### Implementing a language feature
Swift는 상세 구현을 최대한 컴파일러가 아닌 라이브러리에 반영함, 예를 들면 **optional** 단순 열거형. 대부분의 기본형들은 전부 라이브러리에 있다.
(Bool, Int, Double, String, Array, Set, Dictionary, Range 등...)
이렇게 난해한 swift의 특징을 잘 이해하는 방법은 역시 구현해보는 방법이 최고다 (;;)

- **Building** ifelse

예제에서는 구현을 아래와 같이 R의 형태로 구현
```
ifelse(condition, valueTrue, valueFalse)
```
<p align="center">
<img width="1200" alt="스크린샷 2022-10-24 오후 11 27 09" src="https://user-images.githubusercontent.com/10703532/197553056-1fef8a85-98f8-4e4f-8c55-35c8143c4d6b.png">
</p>

    - Int만 구현됨 (편의를 위해 삼항연산자를 사용하여 간단히 구현)

<p align="center">
<img width="1200" alt="스크린샷 2022-10-24 오후 11 27 16" src="https://user-images.githubusercontent.com/10703532/197553460-873d7f1f-bf95-49fa-9b6e-2565078bf65f.png">
</p>

    - 다른 타입도.. (노가다)

<p align="center">
<img width="1200" alt="스크린샷 2022-10-24 오후 11 27 22" src="https://user-images.githubusercontent.com/10703532/197553522-6897467e-f747-4250-b324-d7a2001d7706.png">
</p>

    - Any를 사용
      - 그러나 typesafe하지 못함 (원하는 타입으로 강제 캐스팅도 필요하고 위험성도 존재)

<p align="center">
<img width="1200" alt="스크린샷 2022-10-24 오후 11 42 52" src="https://user-images.githubusercontent.com/10703532/197554214-a66ca6db-0a38-4fee-8c0d-3b2884d5952c.png">
</p>

Generic 사용 - 인자와 리턴타입입 같을거라는 정보를 포함

<p align="center">
<img width="1200" alt="스크린샷 2022-10-24 오후 11 44 27" src="https://user-images.githubusercontent.com/10703532/197554657-1254bfe3-d81c-435d-8fd9-5cf7012031b6.png">
</p>

- **Deferring execution**

<p align="center">
<img width="1234" alt="스크린샷 2022-10-31 오후 9 23 12" src="https://user-images.githubusercontent.com/10703532/199007209-81625eff-cac4-49b6-8394-a37cc85edad5.png">
</p>
<p align="center">
<img width="1229" alt="스크린샷 2022-10-31 오후 9 23 31" src="https://user-images.githubusercontent.com/10703532/199007247-92b2c61d-62a0-4fd4-b154-cfb70e27a157.png">
</p>

함수 호출을 지연, autoclosure 키워드를 통해 매개변수를 자동으로 cloure로 wrap

- **Using expressions that can fail**

<p align="center">
<img width="1255" alt="스크린샷 2022-10-31 오후 9 30 46" src="https://user-images.githubusercontent.com/10703532/199008595-38a757f3-12ea-45ab-86ad-c178d4bde35b.png">
</p>

<p align="center">
<img width="1229" alt="스크린샷 2022-10-31 오후 9 31 57" src="https://user-images.githubusercontent.com/10703532/199008605-3ff8eae8-7c99-4f44-95bf-3ac7d662ee65.png">
</p>

<p align="center">
<img width="1235" alt="스크린샷 2022-10-31 오후 9 32 01" src="https://user-images.githubusercontent.com/10703532/199008626-fa910e49-e7a3-40da-a115-50baf8c190e9.png">
</p>

rethrow 키워드를 통해 매개변수로 전달하는 closure의 error를 caller로 전달

<p align="center">
<img width="1227" alt="스크린샷 2022-10-31 오후 9 32 08" src="https://user-images.githubusercontent.com/10703532/199008654-57ec1135-72ac-45ae-b6ed-2609897c14ae.png">
</p>

<p align="center">
<img width="1232" alt="스크린샷 2022-10-31 오후 9 32 15" src="https://user-images.githubusercontent.com/10703532/199008670-90a46898-16e0-4670-bee1-4703d56fa74b.png">
</p>

@inlinable은 sil에서의 @_transparent와 동일 (== inline함수)

- **Performance**
최적화를 알아서 해주기때문에 불필요하게 신경쓸필요 없음. (= 로직이나 readability에 직중가능?)

<p align="center">
<img width="1229" alt="스크린샷 2022-10-31 오후 9 36 44" src="https://user-images.githubusercontent.com/10703532/199009556-ff67d3af-64fd-4342-ac3f-330f1493db74.png">
</p>

```
swift -o -emit-assemly ifelse.swift > ifelse.asm // 어셈블리수준으로 변환
```

<p align="center">
<img width="1233" alt="스크린샷 2022-10-31 오후 9 36 52" src="https://user-images.githubusercontent.com/10703532/199009569-77c62fb8-26c3-4071-b812-9c54d24f1da6.png">
</p>

어셈블리로 변환한 결과는 거의 비슷한걸 볼 수 있음
