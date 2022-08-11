# Hello, Metal!

## What is Rendering?

3D Rendering이란?
- 3차원 데이터로 2차원 이미지를 생성하는 과정

Vertex란?
- 3차원 공간상의 좌표

Metal의 렌더링에 대해
- device: MTLDevice은 GPU 하드웨어의 abstraction
- Model 데이터(vertices)를 load -> GPU에게 vertices 전달 -> GPU는 vertices를 가지고 최종 이미지를 생성 (with sahder functions) -> 결과물을 CPU에 전달 -> 화면에 표시
- 데이터(vertices)로 부터 화면에 보이지는 최종 이미지를 생성하는 과정을 **rendering pipeline** 라고 함
- **rendering pipeline**은 programmable / non-programmable function을 포함
- programmable functions은 **vertex functions**와 **fragment functions**로 나뉨
- 간단한 Metal 랜더링 과정
  - **Intialize Metal -> Load a model -> Set up the pipeline -> Render**

Frame이란 무엇인가
- 영상을 구성하는 하나의 이미지 (개념적으로 영상은 단위 시간당 이미지로 생각할 수 있음)

Shader Functions란
- GPU에서 수행되는 작은 프로그램
- C++의 subset인 Metal Shading Language로 작성
