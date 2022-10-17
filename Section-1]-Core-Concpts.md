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
    ```
    [Parse]
    - swift source code를 token으로 분해 (make AST[Abstract syntax tree])

    [Semantic Anlysis(Sema)]
    - 생성된 AST 분석 (이때 **type checking** 수행)
    - 타입체킹이 끝난 AST를 **SILGen**에 전달

    [SILGen]
    - SIL : Swift Intermediate Language

    ```



