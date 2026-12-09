[전체 목차](../README.md) · [← 2주차](../week02/README.md) · [4주차 →](../week04/README.md)

# 3주차 · 텍스처·한글 텍스트·인스턴싱

텍스처 매핑에서 출발해 아틀라스 기반 텍스트와 한글 처리, 반복 큐브의 인스턴싱 렌더링을 확장했다.

**핵심 주제:** Font Atlas · UTF-8 · 한글 조합 · Index Buffer · Instancing

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [ksang9609/week3](https://github.com/ksang9609/week3) | 비공개 🔒 | [787851c](https://github.com/ksang9609/week3/tree/787851c6f1e6a9f1536774fd0e6106977c5be853) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 아틀라스 기반 텍스트 렌더링

폰트 아틀라스의 글리프 영역을 quad의 UV로 대응시키고 인덱스 버퍼로 삼각형을 재사용했다. 문자열 변화에 따라 버퍼 크기를 바꾸는 경로와 글자 간격을 추가했다. FontResource·TextMesh·Renderer와 폰트 셰이더를 연결해 이름 표시 데이터가 화면 텍스트로 이어지게 했다.

### 2. UTF-8 및 한글 표시

문자열을 바이트 단위로 곧바로 글리프에 대응시키지 않고 UTF-8 디코딩을 추가했다. 한글 아틀라스와 조합 렌더 경로를 연결하고, 완성형 외에 자음·모음만 입력된 경우를 후속 커밋에서 수정했다. 이름 변경에 한글이 반영되는 경로를 작업했으며 ImGui 자체 폰트 설정과 엔진의 월드 텍스트 렌더링을 구분한다.

### 3. 반복 큐브 인스턴싱과 기본 메시

같은 큐브를 반복 그릴 때 공통 기하 데이터와 인스턴스별 데이터를 사용하는 렌더 경로를 추가했다. 큐브·구의 인덱스 데이터와 텍스처 매핑도 정리했다. 커밋 메시지의 ‘큐브 1만 개 프레임 유지’는 당시 작성자의 관찰 기록이며, 이 문서 작성 과정에서 동일 환경의 FPS를 재측정한 결과는 아니다.

## 근거 커밋과 코드

- [feat: 한글 적용 완료](https://github.com/ksang9609/week3/commit/901db3f892cca26099fb3764ee3acc8f88d07dc9) · `901db3f`
- [feat: cube instancing](https://github.com/ksang9609/week3/commit/9601be0cbc88e0f8d56e64e54b5afd9d34e6e52f) · `9601be0`
- [feat: Add index buffer for font](https://github.com/ksang9609/week3/commit/424043a1b3a62418b30543dc766548a6e9f67531) · `424043a`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [EngineApp/App/LaunchEngineLoop.cpp](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineApp/App/LaunchEngineLoop.cpp)
- [EngineLib/Engine/Actor.cpp](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineLib/Engine/Actor.cpp)
- [EngineLib/Engine/Components/NameComponent.cpp](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineLib/Engine/Components/NameComponent.cpp)
- [EngineLib/Engine/Components/NameComponent.h](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineLib/Engine/Components/NameComponent.h)
- [EngineLib/Rendering/FontResource.cpp](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineLib/Rendering/FontResource.cpp)
- [EngineLib/Rendering/FontResource.h](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineLib/Rendering/FontResource.h)
- [EngineLib/Rendering/GraphicsManager.cpp](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineLib/Rendering/GraphicsManager.cpp)
- [EngineLib/Rendering/Renderer.cpp](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineLib/Rendering/Renderer.cpp)
- [EngineLib/Rendering/Renderer.h](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineLib/Rendering/Renderer.h)
- [EngineLib/Rendering/TextMesh.cpp](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineLib/Rendering/TextMesh.cpp)
- [EngineLib/ShaderFontMSDF.hlsl](https://github.com/ksang9609/week3/blob/901db3f892cca26099fb3764ee3acc8f88d07dc9/EngineLib/ShaderFontMSDF.hlsl)
- [EngineLib/Core/Object/ObjectFactory.cpp](https://github.com/ksang9609/week3/blob/9601be0cbc88e0f8d56e64e54b5afd9d34e6e52f/EngineLib/Core/Object/ObjectFactory.cpp)

## 언리얼과 비교

언리얼도 일반 메시와 인스턴스 메시를 구분하며, 텍스트는 폰트 에셋과 텍스트 렌더 경로를 사용한다. 이 주차의 한글 아틀라스·조합 처리를 언리얼 Slate의 전체 문자 조판과 같은 수준으로 설명하지 않는다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/en-us/unreal-engine/instanced-static-mesh-component-in-unreal-engine)

## 검증 범위와 읽을 때의 주의점

인덱스 버퍼 도입 초기 파일 경로와 후속 EngineLib 경로가 다르다. 근거 링크는 변경 당시 커밋에 고정했다. 원본은 비공개이므로 링크 열람에 권한이 필요하다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
