[전체 목차](../README.md) · [← 1주차](../week01/README.md) · [3주차 →](../week03/README.md)

# 2주차 · 엔진 기초 · 씬 저장과 에디터 UI

프리미티브 기반 엔진에 객체 생성, 씬 저장·복원과 속성 편집을 연결해 편집 결과를 다시 사용할 수 있게 했다.

**핵심 주제:** Object Factory · JSON Scene · 소유권 · ImGui

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [rlawhdrhs/Week2_Engine](https://github.com/rlawhdrhs/Week2_Engine) | 비공개 🔒 | [693ecd7](https://github.com/rlawhdrhs/Week2_Engine/tree/693ecd7e3a1946055327f52d9a6a3bc99a4e26cc) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 씬 소유권과 저장·복원

FScene이 프리미티브 포인터 배열을 소유하도록 만들고, 제거·Clear·소멸 과정에서 객체를 해제한다. raw pointer를 소유하는 씬의 복사는 금지한다. FSceneManager가 새 씬·로드·저장을 제공하고 FSceneLoader와 FSceneSaver가 JSON 변환을 담당한다. 저장 데이터에는 버전, 다음 UUID, 타입과 위치·회전·크기가 들어간다.

### 2. 에디터 상태와 객체 속성 편집

FEditorController가 선택 객체와 편집 상태를 관리하고 FEditorUI가 Control Panel·Property Window를 그리도록 연결했다. DragFloat3에서 편집한 값을 프리미티브의 변환 setter에 전달한다. 새 씬·씬 로드 전에 선택 포인터를 비워 이전 씬 객체를 계속 참조하지 않도록 처리했다.

### 3. 팩토리와 편집 작업의 연결

FObjectFactory로 타입에 맞는 객체를 생성하고 UUID를 부여한 뒤 현재 씬에 등록한다. UI 생성 요청, 씬 데이터, 메인 렌더링 경로를 연결했으며 디버그 콘솔과 화면 비율 보정도 추가했다. 기즈모 전체 구현을 개인 기여로 분류하지 않고, 선택 초기화 수정과 UI 연결 범위로 구분한다.

## 근거 커밋과 코드

- [feat: Add FScene & FSceneManager](https://github.com/rlawhdrhs/Week2_Engine/commit/5b1dd1b6da9f4e4e81880eb5b509332d7ce341ca) · `5b1dd1b`
- [feat: Add Property Window](https://github.com/rlawhdrhs/Week2_Engine/commit/f8e298a4e6dbb435b96cae08e1f89f6d84958025) · `f8e298a`
- [feat: Add FObjectFactory](https://github.com/rlawhdrhs/Week2_Engine/commit/d404d02f75d5232d3242d8fed7dd804f0a18944b) · `d404d02`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [Core/Serialization/FScene.cpp](https://github.com/rlawhdrhs/Week2_Engine/blob/5b1dd1b6da9f4e4e81880eb5b509332d7ce341ca/Core/Serialization/FScene.cpp)
- [Core/Serialization/FSceneLoader.cpp](https://github.com/rlawhdrhs/Week2_Engine/blob/5b1dd1b6da9f4e4e81880eb5b509332d7ce341ca/Core/Serialization/FSceneLoader.cpp)
- [Core/Serialization/FSceneSaver.cpp](https://github.com/rlawhdrhs/Week2_Engine/blob/5b1dd1b6da9f4e4e81880eb5b509332d7ce341ca/Core/Serialization/FSceneSaver.cpp)
- [UI/FEditorController.cpp](https://github.com/rlawhdrhs/Week2_Engine/blob/f8e298a4e6dbb435b96cae08e1f89f6d84958025/UI/FEditorController.cpp)
- [UI/FEditorState.h](https://github.com/rlawhdrhs/Week2_Engine/blob/f8e298a4e6dbb435b96cae08e1f89f6d84958025/UI/FEditorState.h)
- [UI/FEditorUI.cpp](https://github.com/rlawhdrhs/Week2_Engine/blob/f8e298a4e6dbb435b96cae08e1f89f6d84958025/UI/FEditorUI.cpp)

## 언리얼과 비교

언리얼은 World·Level·Actor·Component와 에디터의 선택·Details 편집을 구분한다. 여기서는 FScene이 프리미티브를 직접 소유하고 JSON으로 저장하는 작은 구조로 같은 편집 흐름을 구성했다. 언리얼의 패키지 직렬화와 동일한 구현은 아니다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-in-unreal-engine)

## 검증 범위와 읽을 때의 주의점

JSON 구조 검증 이후 기존 씬을 비우는 방식이다. 개별 객체 복원 도중 실패하면 씬을 비우므로, 기존 씬을 보존하는 완전한 트랜잭션 로드라고 설명하지 않는다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
