[전체 목차](../README.md) · [← 7주차](../week07/README.md) · [9주차 →](../week09/README.md)

# 8주차 · CSM · 경계 블렌딩과 그림자 진단

방향광 그림자를 캐스케이드로 나누고 경계·bias·컬링·통계까지 보완했다.

**핵심 주제:** Texture2DArray · Cascade Blend · BVH Culling · World-space Bias

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [VirtualExplorer7613/Techlab4_Week08_Team6](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6) | 공개 | [0401f06](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/tree/0401f068021133e8880ae1a397646ed7863347b1) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 깊이 맵 배열과 캐스케이드 렌더

FCascadeShadowMaps에 동일 크기의 depth texture array를 만들고 각 slice의 DSV·SRV 및 전체 배열 SRV를 구성했다. 캐스케이드별 투영 범위와 미리보기, 개수·해상도·분포 설정을 렌더러와 UI에 연결했다.

### 2. 경계와 bias 안정화

인접 캐스케이드가 겹치는 영역을 렌더하고 전환 구간에서 그림자 visibility를 보간한다. 경계 이후까지 블렌딩 영역을 확장하는 후속 작업도 있다. bias는 캐스케이드 0의 값에 종속시키는 방식에서 고정 월드 거리와 각 투영의 깊이 범위로 환산하는 방식으로 수정해 범위 변화의 영향을 줄였다.

### 3. 캐스케이드별 후보 수집과 통계

카메라 가시 목록만 재사용하지 않고, 광원 투영 영역과 겹치는 후보를 Scene BVH에서 구한다. 화면 밖 caster가 화면 안으로 그림자를 드리울 수 있기 때문이다. 실제 그림자 렌더와 미리보기, 뷰별 비용을 관찰할 수 있도록 stat shadow와 프레임 집계 경로를 확장했다.

[구현 원리·도식·검증 관점 상세 보기](../docs/csm.md)

## 근거 커밋과 코드

- [feat(shadow): CSM 경계 블렌딩 추가](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/commit/f06dc1dce5c3881880aadd2c49e05f7b7d252a56) · `f06dc1d`
- [update(shadow): CSM Cascade별 BVH 컬링 적용](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/commit/ca2cd2d43d9345708da2809fcc7222f73048fde2) · `ca2cd2d`
- [fix(shadow): CSM bias를 월드 거리 기준으로 보정](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/commit/19c2211da8364e7a0f1b70f35c6afe7d876d3212) · `19c2211`
- [feat(stats): stat shadow 진단 통계 확장 및 프레임 집계 오류 수정](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/commit/2e9049121d9fc522e6dbd7fec35d609649898e40) · `2e90491`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [Resources/Shader/UberLit.hlsl](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/f06dc1dce5c3881880aadd2c49e05f7b7d252a56/Resources/Shader/UberLit.hlsl)
- [Source/Editor/HitoriEd/EditorEngine.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/f06dc1dce5c3881880aadd2c49e05f7b7d252a56/Source/Editor/HitoriEd/EditorEngine.cpp)
- [Source/Runtime/Render/Renderer.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/f06dc1dce5c3881880aadd2c49e05f7b7d252a56/Source/Runtime/Render/Renderer.cpp)
- [Source/Runtime/Render/Renderer.h](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/f06dc1dce5c3881880aadd2c49e05f7b7d252a56/Source/Runtime/Render/Renderer.h)
- [Source/Editor/Viewports/ViewportsPanel.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/2e9049121d9fc522e6dbd7fec35d609649898e40/Source/Editor/Viewports/ViewportsPanel.cpp)
- [Source/Runtime/Core/Stats/LightweightStats.h](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/2e9049121d9fc522e6dbd7fec35d609649898e40/Source/Runtime/Core/Stats/LightweightStats.h)
- [Source/Runtime/Core/Stats/ShadowStats.h](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/2e9049121d9fc522e6dbd7fec35d609649898e40/Source/Runtime/Core/Stats/ShadowStats.h)
- [Source/Runtime/Render/Shadow/CascadeShadowMaps.h](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/2e9049121d9fc522e6dbd7fec35d609649898e40/Source/Runtime/Render/Shadow/CascadeShadowMaps.h)
- [Source/Runtime/Render/Shadow/ShadowRenderer.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/2e9049121d9fc522e6dbd7fec35d609649898e40/Source/Runtime/Render/Shadow/ShadowRenderer.cpp)
- [Source/Runtime/Render/Shadow/ShadowRenderer.h](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/2e9049121d9fc522e6dbd7fec35d609649898e40/Source/Runtime/Render/Shadow/ShadowRenderer.h)
- [Tests/ShadowRenderingStatsTests.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/2e9049121d9fc522e6dbd7fec35d609649898e40/Tests/ShadowRenderingStatsTests.cpp)
- [Tests/ShadowStatsTests.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/2e9049121d9fc522e6dbd7fec35d609649898e40/Tests/ShadowStatsTests.cpp)

## 언리얼과 비교

언리얼 CSM도 카메라 프러스텀을 여러 구간으로 나누고 근거리 그림자에 높은 밀도를 배정하며 Cascade Transition Fraction 등의 설정을 제공한다. 여기서는 DX11 texture array와 자체 BVH·상수·셰이더를 사용한다. VSM 구현과 구분한다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/en-us/unreal-engine/directional-lights-in-unreal-engine)

## 검증 범위와 읽을 때의 주의점

블렌딩 최초 커밋과 최종 필터·영역 정책이 다르므로 초기 3×3 PCF 코드를 최종 유일한 필터라고 설명하지 않는다. 테스트 파일 존재와 과거 문서의 결과를 이번 실행 검증 결과로 취급하지 않았다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
