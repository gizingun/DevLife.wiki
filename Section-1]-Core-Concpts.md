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