[전체 목차](../README.md) · [← 5주차](../week05/README.md) · [7주차 →](../week07/README.md)

# 6주차 · PIE · 실행 세션과 게임 뷰포트

에디터 안에서 플레이를 시작·일시정지·재개·종료하는 상태와 뷰포트 연결을 구성했다.

**핵심 주제:** Play In Editor · World Context · Viewport Client · 입력 캡처

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [PortalCube/Week6_Team8_Oiiaii](https://github.com/PortalCube/Week6_Team8_Oiiaii) | 공개 | [cfdbae1](https://github.com/PortalCube/Week6_Team8_Oiiaii/tree/cfdbae19cdab50840b3247cd2d0c399d3b0b5d09) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 요청과 세션 상태 분리

PIEManager가 Stopped·Starting·Running·Paused·Stopping 상태를 관리한다. UI 요청 시 대상 뷰포트를 확정하고, 시작 요청을 보관했다가 ProcessRequests에서 소비한다. 시작 대기 중 종료가 요청되면 대기 요청부터 취소해 상태 전이를 일관되게 처리한다.

### 2. 게임 뷰포트와 월드 연결

UEditorEngine에서 플레이용 WorldContext와 게임 클라이언트를 만들고 선택한 에디터 뷰포트에 연결한다. 종료 시 게임 클라이언트를 분리하고 플레이 월드의 CleanupWorld·파괴를 수행한다. 에디터 카메라 대신 게임 클라이언트 카메라를 사용하도록 후속 수정했다.

### 3. 커서 캡처와 편집 복귀

PIE 뷰포트에 커서 캡처·해제 상태를 추가하고 창·뷰포트의 입력 흐름에 연결했다. 툴바의 재생·일시정지·중지 버튼이 실제 세션 상태를 제어하도록 구현했다.

## 근거 커밋과 코드

- [feat(editor): PIE 뷰포트 커서 캡처 및 해제 기능 추가](https://github.com/PortalCube/Week6_Team8_Oiiaii/commit/10f3b2aa7da0e9a153206ed8260ac6642755ac85) · `10f3b2a`
- [feat(pie): 게임 뷰포트 연결 및 재생·일시정지·종료 제어 추가](https://github.com/PortalCube/Week6_Team8_Oiiaii/commit/f78135b75b1921d9b95bce2639b3f6c7ce336225) · `f78135b`
- [feat(pie): PIE Manager 초기 구조 및 시작 요청 처리 추가](https://github.com/PortalCube/Week6_Team8_Oiiaii/commit/7193eaeb64a85ed56d4bd86e563443e16dbb944d) · `7193eae`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [Source/Editor/EditorViewport/SEditorViewport.h](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/10f3b2aa7da0e9a153206ed8260ac6642755ac85/Source/Editor/EditorViewport/SEditorViewport.h)
- [Source/Editor/Engine/UEditorEngine.cpp](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/10f3b2aa7da0e9a153206ed8260ac6642755ac85/Source/Editor/Engine/UEditorEngine.cpp)
- [Source/Editor/UI/Imgui/FImguiEditorViewportWindow.cpp](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/10f3b2aa7da0e9a153206ed8260ac6642755ac85/Source/Editor/UI/Imgui/FImguiEditorViewportWindow.cpp)
- [Source/Editor/UI/Imgui/FImguiEditorViewportWindow.h](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/10f3b2aa7da0e9a153206ed8260ac6642755ac85/Source/Editor/UI/Imgui/FImguiEditorViewportWindow.h)
- [Source/Runtime/ApplicationCore/FWindow.cpp](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/10f3b2aa7da0e9a153206ed8260ac6642755ac85/Source/Runtime/ApplicationCore/FWindow.cpp)
- [Source/Runtime/Engine/FGameViewportClient.h](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/10f3b2aa7da0e9a153206ed8260ac6642755ac85/Source/Runtime/Engine/FGameViewportClient.h)
- [Source/Editor/Core/EditorConstant.h](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/f78135b75b1921d9b95bce2639b3f6c7ce336225/Source/Editor/Core/EditorConstant.h)
- [Source/Editor/Core/FEditor.cpp](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/f78135b75b1921d9b95bce2639b3f6c7ce336225/Source/Editor/Core/FEditor.cpp)
- [Source/Editor/Core/FEditor.h](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/f78135b75b1921d9b95bce2639b3f6c7ce336225/Source/Editor/Core/FEditor.h)
- [Source/Editor/EditorViewport/SEditorViewport.cpp](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/f78135b75b1921d9b95bce2639b3f6c7ce336225/Source/Editor/EditorViewport/SEditorViewport.cpp)
- [Source/Editor/PlayInEditor/FPlayInEditorManager.cpp](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/f78135b75b1921d9b95bce2639b3f6c7ce336225/Source/Editor/PlayInEditor/FPlayInEditorManager.cpp)
- [Source/Editor/PlayInEditor/FPlayInEditorManager.h](https://github.com/PortalCube/Week6_Team8_Oiiaii/blob/f78135b75b1921d9b95bce2639b3f6c7ce336225/Source/Editor/PlayInEditor/FPlayInEditorManager.h)

## 언리얼과 비교

언리얼 UEditorEngine도 PlaySessionRequest를 보관하고 PIE 월드를 만들며, CreatePIEWorldByDuplication API를 제공한다. 요청을 나중에 처리하고 Editor/Play 월드를 구분하는 책임은 유사하지만 이 주차의 복제 범위는 더 제한적이다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Editor/UnrealEd/Editor/UEditorEngine/CreatePIEWorldByDuplication?application_version=5.5)

## 검증 범위와 읽을 때의 주의점

대표 구현 커밋의 StartPIESession에는 편집 월드 복제가 TODO로 남고 빈 월드·테스트 액터를 사용하는 단계가 보인다. PIE 제어 구현과 완전한 편집 월드 복제를 구분한다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
