### Introduction
* 초기 목표
  - 최신 언어 특성 반영
  - automatic memory management
  - Defining as much of the language as possible in the library instead of the compiler (?)
    - 기본적인 문법만 정의하고 (최대한 심플) 그 외의 것들은 라이브러리 수준으로 제공? : 복잡한 컴파일러 X
  - Making the language defaults safe to avoid costly undefined behavior (?)
    - 타입 세이프티
  - 진입장벽 최소화

* Swift.org
  - swift toolchain 다운로드 가능
  - swift 발전의 장 (커뮤니티가 언어에 대해 제안하고 구현해서 반영하는 장소로서의 기능)

* Easy onboarding
  - 강력한 타입추론과 boilerplate의 불필요성 (간결성?)은 스크립트 언어로 보이게 해줌
    - (예시로 hello world 하나가지고 참 생색은...)
    ```swift
    print("hello, world")
    ```

  - Swift embraces the philosophy of progressive disclosure, which means you're exposed to only the language complexity you need (?)
    - 필요한 부분만 파악해서 사용할 수 있록 언어를 잘 만들었다 정도로 이해?
  - "Language without borders" "infinitely hackable" 추구 (?)
    - c와 python과 스크립트와 호환성을 높임 : 뒷장에서 살펴보겠지..?

* Multi-paradigm
  - wwdc에서 시연을 통해 "현대 언어" 특성을 소개
    ```
    - functionally mapped srtring  to SpriteKit images
      - 이모티콘도 문자열처럼 사용할수 있는부분?
    - 복잡하고 거대한 object-oriented frameworks (UIKit, CoreData, SpriteKit ..) 핸들링 (?)
      - 기존 framework (UIKit 등) 을 핸들링 하는 부분을 현대 언어의 특성이라고 표현한건가?
    - map, reduce, filter와 같은 "Higher-Order Function" 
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

* The Swift compiler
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

* The masic of SIL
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