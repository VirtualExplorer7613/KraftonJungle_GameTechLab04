[전체 목차](../README.md) · [← 3주차](../week03/README.md) · [5주차 →](../week05/README.md)

# 4주차 · Macaw · 객체 순회와 뷰포트 복원

주어진 두 저장소의 관계를 함께 남기고, Macaw의 개인 커밋에서 객체 이터레이터와 마지막 뷰포트 설정 복원을 정리했다.

**핵심 주제:** TObjectIterator · 객체 핸들 · 타입 검사 · Editor Settings

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [HyeokJo/Week04](https://github.com/HyeokJo/Week04) | 공개 | [297315f](https://github.com/HyeokJo/Week04/tree/297315fd08f90791b8c5f65a0a23869c69bb9642) |
| [wewe231223/Macaw](https://github.com/wewe231223/Macaw) | 공개 | [680fbc6](https://github.com/wewe231223/Macaw/tree/680fbc6007283c76f5450635bceb5aa6e156c466) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 살아 있는 객체를 찾는 이터레이터

객체 레지스트리의 슬롯 인덱스와 generation을 담은 핸들을 얻고 Resolve로 실제 객체를 찾는 TObjectIterator를 추가했다. 빈 슬롯이나 대상 타입이 아닌 객체는 건너뛰고, 역참조·증가·감소와 범위 기반 순회를 제공했다. 당시 타입 조건은 isExactlyA이므로 파생 타입까지 모두 포함하는 순회와 구별한다.

### 2. Control Panel에 순회 API 적용

패널에서 객체를 탐색하는 부분을 새 이터레이터로 연결했다. 자료구조의 접근 규칙을 UI에서 반복 구현하는 대신 객체 시스템의 순회 인터페이스로 모은 변경이다.

### 3. 마지막 뷰포트 배치 복원

뷰포트 레이아웃과 분할 비율, 호스트 창 상태를 EditorSettings의 직렬화 항목에 추가했다. 종료·초기화 흐름과 연결해 다음 실행에 이전 편집 배치를 복원하도록 확장했다. 씬 내용 저장과 사용자 편집 환경 저장은 별개의 책임이다.

## 근거 커밋과 코드

- [apply iterator on controlPanel](https://github.com/wewe231223/Macaw/commit/680fbc6007283c76f5450635bceb5aa6e156c466) · `680fbc6`
- [feat: Add Save Last Viewport Settings](https://github.com/wewe231223/Macaw/commit/79b5878ec5bf3655efebbe628ac135bd5d542ca8) · `79b5878`
- [fix: Move iterator](https://github.com/wewe231223/Macaw/commit/8c6e6426e5929693fe15019232e5f46a202a28b7) · `8c6e642`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [Render/Panel/FControlPanel.cpp](https://github.com/wewe231223/Macaw/blob/680fbc6007283c76f5450635bceb5aa6e156c466/Render/Panel/FControlPanel.cpp)
- [TObjectIterator.h](https://github.com/wewe231223/Macaw/blob/680fbc6007283c76f5450635bceb5aa6e156c466/TObjectIterator.h)
- [Macaw.cpp](https://github.com/wewe231223/Macaw/blob/79b5878ec5bf3655efebbe628ac135bd5d542ca8/Macaw.cpp)
- [Render/EditorView/FViewportPresetLayout.cpp](https://github.com/wewe231223/Macaw/blob/79b5878ec5bf3655efebbe628ac135bd5d542ca8/Render/EditorView/FViewportPresetLayout.cpp)
- [Render/EditorView/FViewportPresetLayout.h](https://github.com/wewe231223/Macaw/blob/79b5878ec5bf3655efebbe628ac135bd5d542ca8/Render/EditorView/FViewportPresetLayout.h)
- [Render/Panel/FViewportHostWindow.cpp](https://github.com/wewe231223/Macaw/blob/79b5878ec5bf3655efebbe628ac135bd5d542ca8/Render/Panel/FViewportHostWindow.cpp)
- [Render/Panel/FViewportHostWindow.h](https://github.com/wewe231223/Macaw/blob/79b5878ec5bf3655efebbe628ac135bd5d542ca8/Render/Panel/FViewportHostWindow.h)
- [Serialize/FEditorSettings.h](https://github.com/wewe231223/Macaw/blob/79b5878ec5bf3655efebbe628ac135bd5d542ca8/Serialize/FEditorSettings.h)
- [Core/Base/UObject.h](https://github.com/wewe231223/Macaw/blob/8c6e6426e5929693fe15019232e5f46a202a28b7/Core/Base/UObject.h)
- [Core/Base/UObjectSystem.cpp](https://github.com/wewe231223/Macaw/blob/8c6e6426e5929693fe15019232e5f46a202a28b7/Core/Base/UObjectSystem.cpp)

## 언리얼과 비교

언리얼 TObjectIterator는 지정 기반 클래스를 상속하는 객체를 순회하고, PIE에서는 Editor·PIE 월드 객체가 함께 나올 수 있다고 문서화한다. 이 구현은 당시 exact-type 필터와 자체 핸들 레지스트리를 사용하므로 동일 API 이름이 동일 동작을 뜻하지 않는다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/CoreUObject/TObjectIterator)

## 검증 범위와 읽을 때의 주의점

HyeokJo/Week04의 현재 기본 브랜치에는 계정에 매핑된 작성 커밋이 조회되지 않았다. 개인 기여는 wewe231223/Macaw의 9월 작업 커밋을 근거로 작성했다. Macaw는 이후에도 개발되어 현재 HEAD를 Week4 결과물로 간주하지 않는다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
