### What is application modularization?
- 모듈화란 코드를 재사용 하거나 팀간 서로 분리해서 작업하기 위해 코드베이스를 나누는 일

#### GRIPiOS 모듈화 작업전 다른 방법 리서치 내용
1) **multi 프로젝트 방식 (depoend only submodule)**
    * 각 모듈의 의존성 이슈로 프로토타입 진행하지 않음 (skip)
      - 페이지 하단의 그림과 같이 참조되어야 하므로 적합하지 않은 방식이라고 판단

2) **cocoapods[development pod with submodule]** 
    * submodule과 메인 프로젝트를 하나의 xcode로 개발 및 관리 가능
    * submodule의 소스 변경(새파일 추가는 예외)이 있어도 별도의 빌드과정이 필요하지 않음
    * submodule과 메인 프로젝트의 형상 관리는 각각 적용 가능
    * 장점 - 각 모듈의 의존성 주입 수월, 일원화된 의존성 관리 툴 사용 (모듈화 작업전 GRIPiOS는 cocoapods로 관리중)
    * 단점 - submodule에 파일 추가 및 삭제시 pod install로 development pod 프로젝트의 프로젝트 파일 재구성이 필요함
      - cocoapdos의 경우 pod에서 .proj파일을 생성하기 때문

3) **SwiftPackageManager[local package with submodule]**
    * 종속성 관리를 위한 공식 도구
    * 장점 - development pod의 단점이 spm에서는 해당하지 않음, 점점 좋아질일만 남음(정말일지는....)
    * 단점 - 미지원 라이브러리 존재 가능 (only cocoapod이 종종 존재), SPM의 MetalCompiler설정 불가 [swift-tools-version 5.6까지는 미지원], 상대적으로 짧은 역사만큼 몇몇 버그가 있음

  
#### GRIP-IOS 모듈화
- 위의 리서치를 바탕으로 Local SwiftPackageManager방식을 사용해서 모듈을 나누고 관리하기로 결정
  * GRIPCommon
    - GRIP-iOS 및 GRIP-cloud-ios(송출앱) 혹은 추후의 다른 앱에서공통으로 util이나 공통 view와 같이 reuse되는 코드 개발 및 관리
    - FoundationExtension, UIKitExtension, RxExtension 등
      * Rx관련 의존성은 cocoapod에서 spm으로 이동
  * GRIPBroadcast
    - 카메라 렌더링 및 방송 송출 (rtmp protocol) 구현부 개발 및 관리


<p align="center">
<img width="800" alt="GRIPiOS 모듈화" src="https://user-images.githubusercontent.com/10703532/173515272-691c53f6-49b2-4e72-92c1-e0a42e9a5291.png">
</p>

#### 협업시 주의점
- 소스코드 pull시 submodule의 commit상태 확인 및 last commit 값을 잘 봐야함 (source tree 버그..혹은 이상동작?)
- 다른 의존성 툴(cocoapod등)과 중복되지 않도록 해야함
  * 예를 들면 spm에도 RxSwift가 있고 Podfile에도 RxSwift가 포함된 경우 빌드 성공 및 실행도 되지만 런타임에 crash발생


#### GRIPBroadcast?
- https://gripcorp.atlassian.net/wiki/spaces/GRIPIOS/pages/15237155/GRIPBroadcast

#### 참고
- https://blog.asamaru.net/2015/10/21/xcode-create-sub-module-using-cocoapods/
- https://albertodebortoli.com/2014/03/11/cocoapods-working-with-internal-pods-without-hassle/
- https://minsone.github.io/ios/mac/swift-package-manager-proxy-modular

