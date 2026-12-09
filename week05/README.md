[전체 목차](../README.md) · [← 4주차](../week04/README.md) · [6주차 →](../week06/README.md)

# 5주차 · SIMD · 수학과 프러스텀 판정

행렬 연산과 프러스텀/AABB 판정의 데이터 배치를 SIMD에 맞춰 변경했다.

**핵심 주제:** SSE · SoA · Affine Inverse · Frustum/AABB

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [ppika-chu/gametech_week5_team4](https://github.com/ppika-chu/gametech_week5_team4) | 공개 | [24e5dfb](https://github.com/ppika-chu/gametech_week5_team4/tree/24e5dfb33df3c3c9636a13dd90865b659cd17c4c) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 네 평면을 동시에 검사하는 프러스텀

평면별로 x·y·z·w를 묶어 PlaneX/Y/Z/W 두 그룹에 저장했다. 첫 그룹은 Left·Right·Bottom·Top, 두 번째는 Near·Far와 두 개의 무효 평면이다. AABB 중심·extent를 lane에 복제해 거리와 투영 반경을 계산하고 movemask로 바깥 평면의 존재를 확인한다.

### 2. 아핀 역행렬의 SIMD 경로

3×3 선형 부분의 여인수를 cross 연산으로 구하고 determinant와 역행렬을 구성했다. 이동은 행벡터 규약에 따라 -tA⁻¹로 복원한다. determinant가 작은 경우 Zero를 반환한다. 이 함수는 아핀 행렬용이므로 일반 투영행렬 역산과 구분해야 한다.

### 3. 벡터·행렬 곱과 회전 계산

벡터 성분을 broadcast하고 행렬의 각 행을 곱해 더하는 SSE 경로를 추가했다. 회전에서는 DirectXMath의 XMVectorSinCos를 이용해 각도의 sin/cos를 계산한다. loadu/storeu를 쓰는 경로와 구조체 정렬 조건을 구분했다.

## 근거 커밋과 코드

- [update: operator*, rotate SIMD 적용](https://github.com/ppika-chu/gametech_week5_team4/commit/b7e95112f87e89595c42d29939b3eec1aa33e54b) · `b7e9511`
- [feat: SIMD Inverse](https://github.com/ppika-chu/gametech_week5_team4/commit/8519d97a4cd31448369fd7f199658415cfe7affb) · `8519d97`
- [update: Frustum SIMD 개선](https://github.com/ppika-chu/gametech_week5_team4/commit/d2bfc1dca5bcd654bbf857049e39c81b8dbc192a) · `d2bfc1d`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [week5_team4-main/WEEK5TEAM4/Matrix.h](https://github.com/ppika-chu/gametech_week5_team4/blob/b7e95112f87e89595c42d29939b3eec1aa33e54b/week5_team4-main/WEEK5TEAM4/Matrix.h)
- [week5_team4-main/WEEK5TEAM4/EngineMathLibrary.h](https://github.com/ppika-chu/gametech_week5_team4/blob/d2bfc1dca5bcd654bbf857049e39c81b8dbc192a/week5_team4-main/WEEK5TEAM4/EngineMathLibrary.h)

## 언리얼과 비교

언리얼 FConvexVolume은 일반 Planes와 SSE/Altivec용 PermutedPlanes를 분리하고 Init에서 빠른 판정용 평면 배치를 만든다. 평면 정보를 미리 재배열해 반복 질의를 줄이는 방향이 같다. 실제 수학 타입·정밀도·플랫폼 추상화는 서로 다르다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FConvexVolume)

## 검증 범위와 읽을 때의 주의점

SIMD 도입 사실은 변경 코드로 확인했다. 스칼라 버전 대비 처리 시간·전체 FPS 개선 비율을 새로 측정하지 않았으므로 정량 성과를 기재하지 않았다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
