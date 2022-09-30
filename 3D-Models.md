### 3D File Formats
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

### The `.obj` File Format
- mtllib : 연관된 `.mtl` 파일이름
- g : vertices 그룹 시작점
- v : vertex
- vn : surface normal
- vt : uv 좌표
- usemtl : material 이름 (surface 정보를 제공하는 - label정도로 인식하면 될듯)
- f : face를 정의 (vertex/texture/normal index)
- s : smoothing

### The `.mtl` File Format
- newmtl [material 이름] : 해당 이름의 material 정보 그룹을 나타냄
- kd : diffuse color
- ka : ambient color
- ks : specular color

### Vertex descriptor
- object를 생성하는 일반적인 방법
  * format (ex - float3인지 float2인지?)
  * offset(지정된 버퍼에서 데이터를 로드하기 위해 시작하는 위치)
  * bufferIndex (어느 버퍼를 사용할지) 
    - Metal에서 버퍼는 31개 가능
  * stride (개별 데이터의 bytes간격)

### Metal Coordinate System
- NDC (Normalized Device Coordinate) system
  * 2-unit wide by 2-unit wide by 1-unit deep box

<img width="1000" alt="스크린샷 2022-09-30 오전 10 30 58" src="https://user-images.githubusercontent.com/10703532/193170721-b299fa09-1950-4b21-bf79-f317a345d898.png">

### Submeshes
- plane (with 4 vertices, 2 materials)
  * (아래그림)2번째 material정보는 버퍼의 시작으로부터 Uint * 3 떨어진 위치에서 시작

<img width="1000" alt="스크린샷 2022-09-30 오전 10 41 02" src="https://user-images.githubusercontent.com/10703532/193171788-b784ea73-f379-44af-ae3b-c91de445483d.png">
<img width="1000" alt="스크린샷 2022-09-30 오전 10 41 06" src="https://user-images.githubusercontent.com/10703532/193171795-31d84118-f8d3-42a1-af6c-7fcae1ded0c8.png">

### Winding Order
- vertex order
  * .obj에서는 일반적으로 반시계 (counter-clockwise)
  * 반시계로 구성되야 face가 나를 향함

### 3D Models에 대해
- 3d 모델은 vertex들로 구성
  * 각 vertex는 3d 공간상에서의 position
- 3d 모델링 앱에서 face를 polygons, quards 등 다양하게 만들수는 있지만 Model I/O를 통해 import 시에는 triangle로 로드
- Triangle이 GPU 기본 형식
- 3D 모델 형식의 종류는 많음. Apple의 AR모델은 USD format 사용 (in USDZ)
- Vertex descriptor는 버퍼의 format에 대한 정보를 알려주는 역할 (describe)
- model은 최소 하나의 submesh로 구성
- GPU는 NDC(Normalized Device Coordinates)에 렌더링