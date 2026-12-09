[전체 목차](../README.md) · [← 13주차](../week13/README.md) · [15주차 →](../week15/README.md)

# 14주차 · Landscape · 연속 LOD와 경계 처리

높이맵 기반 공유 격자 렌더링을 구축하고 화면 크기 LOD·Geomorphing·경계 접합·DDA 피킹과 진단을 연결했다.

**핵심 주제:** Heightmap · Shared Grid · Continuous LOD · Edge Stitching · DDA

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [Y0ngjun/GTL4WEEK14TEAM1](https://github.com/Y0ngjun/GTL4WEEK14TEAM1) | 공개 | [2c07ec7](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/tree/2c07ec7510e0bb6b70c1d48cbffd9a9d16f0a86c) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 공유 격자와 높이 데이터

격자 정점에 좌표와 subsection 정보를 압축해 넣고 높이·노멀 texture와 전용 VertexFactory로 실제 지형을 만든다. 같은 설정의 정점·LOD별 인덱스 버퍼는 캐시해 공유한다. subsection 크기와 1×1·2×2 구성을 지원하고 로드·복제 때 컴포넌트를 재생성한다.

### 2. 화면 크기 기반 연속 LOD

바운딩 구 반경, 카메라 거리, projection scale로 투영 크기를 구하고 LOD0ScreenSize·LODDistribution으로 실수 LOD를 계산한다. 정수 부분은 인덱스 버퍼를 선택하고 소수 부분은 현재·상위 LOD 위치 보간에 사용한다. 최종 판정은 component proxy별 하나의 LOD이며 subsections는 이를 공유한다.

### 3. 이웃 보정과 경계 접합

뷰별 LOD 데이터를 먼저 만들고 자동 LOD 이웃의 실수 차이가 1 이하가 되도록 더 거친 쪽을 조정한다. 강제 LOD는 유지한다. 셰이더는 경계에서 자신과 이웃 중 더 거친 LOD를 기준으로 정점을 접고 보간하며, 부모 topology에도 경계 규칙을 적용해 인덱스 전환 순간의 단절을 완화한다.

### 4. 피킹·편집 모드·통계

높이맵 LOD0 셀을 DDA로 순회하고 셀의 두 삼각형에 레이를 검사한다. 그리드 선·코너에 걸치는 구간을 보수적으로 포함한다. Landscape 편집 패널과 모드 전환, LOD 색상·고정·경계 검증 명령, 뷰별 청크·실제 메인 패스 draw call 통계를 추가했다.

[구현 원리·도식·검증 관점 상세 보기](../docs/landscape.md)

## 근거 커밋과 코드

- [feat: Landscape 다중 서브섹션 및 거리 기반 LOD 지원](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/commit/8a729219770503d611b561446fe82365a688e8bb) · `8a72921`
- [update: LOD 수정](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/commit/e3ced9e122cdbc7db7c8c6f41030862b1d449109) · `e3ced9e`
- [feat: DDA 기반 Landscape 클릭 피킹 구현](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/commit/bcd1de49f7190e02853408cfea633ba8eafd3a22) · `bcd1de4`
- [feat: Landscape 청크 및 드로우 콜 통계 추가](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/commit/f646d26415c33d161331815ee8d577f08d1df406) · `f646d26`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [EngineResources/Shaders/VF_Landscape.hlsli](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/EngineResources/Shaders/VF_Landscape.hlsli)
- [Source/Editor/Rendering/OutLineRenderer.cpp](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Editor/Rendering/OutLineRenderer.cpp)
- [Source/Editor/Rendering/OutLineRenderer.h](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Editor/Rendering/OutLineRenderer.h)
- [Source/Editor/Viewports/ViewportToolbar.cpp](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Editor/Viewports/ViewportToolbar.cpp)
- [Source/Runtime/Landscape/LandscapeComponent.h](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Runtime/Landscape/LandscapeComponent.h)
- [Source/Runtime/Landscape/LandscapeComponentSceneProxy.cpp](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Runtime/Landscape/LandscapeComponentSceneProxy.cpp)
- [Source/Runtime/Landscape/LandscapeComponentSceneProxy.h](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Runtime/Landscape/LandscapeComponentSceneProxy.h)
- [Source/Runtime/Landscape/LandscapeProxy.cpp](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Runtime/Landscape/LandscapeProxy.cpp)
- [Source/Runtime/Landscape/LandscapeProxy.h](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Runtime/Landscape/LandscapeProxy.h)
- [Source/Runtime/Landscape/LandscapeRender.cpp](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Runtime/Landscape/LandscapeRender.cpp)
- [Source/Runtime/Landscape/LandscapeRender.h](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Runtime/Landscape/LandscapeRender.h)
- [Source/Runtime/Landscape/LandscapeVertexFactory.cpp](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/8a729219770503d611b561446fe82365a688e8bb/Source/Runtime/Landscape/LandscapeVertexFactory.cpp)

## 언리얼과 비교

언리얼의 기술 가이드는 Component를 렌더링·가시성·충돌의 기본 단위, Section/Subsection을 LOD 계산의 기본 단위로 설명한다. 본 코드도 구조·공유 격자·높이 데이터·LOD 전환 개념을 참고했지만 현재 LOD 결정값은 component 단위다. 두 엔진의 계산 단위를 동일하다고 설명하지 않는다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/en-us/unreal-engine/landscape-technical-guide-in-unreal-engine)

## 검증 범위와 읽을 때의 주의점

NavMesh와 지형 물리의 전체 구현은 팀 범위로 구분한다. 개인 코드에 있는 HeightField overlap 검사 형상 제외 수정은 통합 문제 해결로 기록한다. 정적 분석으로 확인한 동작이며 crack-free 전 조건을 이번 세션에서 실행 증명하지 않았다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
