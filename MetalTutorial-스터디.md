
## Hello, Metal!
### MetalView
* MetalKit은 Metal사용을 쉽게해주는 framework
* MetalKit에는 **MTKView**가 있음
  * convenience methods for loading textures, working with Metal buffers and interfacing with another useful framework: Model I/O
 
#### The Model
* Model I/O는 Metal + SceneKit
  * 주 목적은 3D 모델의 로드 (made by 블랜더 마야 등의 3D 모델 툴)

#### Queue, Buffers and Encoders
* 각 Frame은 commands로 구성
* commands는 render command encoder가 구성
* command buffer는 command encoder들을 구성 
* command queue는 command buffer들을 구성
  * command queue와 device는 보통 앱 시작전에 구성

<img width="1000" alt="스크린샷 2022-09-29 오후 1 47 53" src="https://user-images.githubusercontent.com/10703532/192941304-105ecc88-632c-4324-9cc0-9e9831127792.png">

* 매 Frame에서는 최소 한개의 command buffer와 command encoder 생성
  * light weight 객체 (shader func이나 pipeline state등을 point)

<img width="1000" alt="스크린샷 2022-09-29 오후 1 53 08" src="https://user-images.githubusercontent.com/10703532/192941986-d546e8b9-efe4-4f01-8a3c-5d50185ce583.png">


#### 3D Rendering이란?


- 3차원 데이터로 2차원 이미지를 생성하는 과정

#### Vertex란?
- 3차원 공간상의 좌표

#### Metal의 렌더링에 대해
- device: MTLDevice은 GPU 하드웨어의 abstraction
- Model 데이터(vertices)를 load -> GPU에게 vertices 전달 -> GPU는 vertices를 가지고 최종 이미지를 생성 (with sahder functions) -> 결과물을 CPU에 전달 -> 화면에 표시
- 데이터(vertices)로 부터 화면에 보이지는 최종 이미지를 생성하는 과정을 **rendering pipeline** 라고 함
- **rendering pipeline**은 programmable / non-programmable function을 포함
- programmable functions은 **vertex functions**와 **fragment functions**로 나뉨
- 간단한 Metal 랜더링 과정
  - **Intialize Metal -> Load a model -> Set up the pipeline -> Render**

#### Frame이란 무엇인가
- 영상을 구성하는 하나의 이미지 (개념적으로 영상은 단위 시간당 이미지로 생각할 수 있음)

#### Queue, Bufferes and Encoders
- 매 frame에 command buffer를 만들고 최소 한개의 render command encoder를 만든다.
  - 미리만든 shader functions나 pipeline states와 같은 객체를 가리키는 lightweight 객체

#### Shader Functions란
- GPU에서 수행되는 작은 프로그램
- C++의 subset인 Metal Shading Language로 작성

#### Pipeline state
- GPU에 pipeline state를 셋팅하면, state가 바뀌기기전에는 아무것도 바뀌지 않을것이라는 걸 알려줌
  - 더 효율적으로 렌더링

## 3D Models

#### 3D File Formats
- .obj
  - 거의 대부분의 3D 앱이 지원. animation과 vertext color를 지원하지 않음
- .glTF
  - Khronos 그룹에서 개발 (OpenGL, Vulkan), strong community support, animated model 지원
- .blend
  - Blender의 파일
- .fbx
  - Autodesk의 독점 형식. 단일 표준이 없음. animation 지원
- .usd
  - Pixar 에서 도입한 확장 가능한 오픈소스. USD는 많은 모델과 파일을 참조하는 파일, .usdz 는 USD의 아카이프 파일. 애플에서는 USDZ 포맷을 AR 모델로 사용


