[전체 목차](../README.md) · [Week14](../week14/README.md)

# Landscape: 화면 크기 LOD·Geomorphing·경계 접합

## 지형 데이터와 공유 격자

정점마다 완성된 위치를 따로 저장하는 대신 격자 좌표와 subsection 번호를 공유 버텍스 버퍼에 넣고 VertexFactory 셰이더가 높이를 읽는다. FLandscapeVertex는 네 개의 uint8 값으로 격자·subsection 좌표를 표현한다.

높이 텍스처의 RG 두 채널은 16비트 높이를 담고 BA는 노멀의 XY를 담는다. 셰이더의 로컬 높이 복원은 다음이다.

$$
h=\frac{H_{16}-32768}{128}
$$

실제 월드 높이는 이후 컴포넌트/액터 변환의 영향을 받는다. 노멀은 morph 후 위치에서 LOD0 데이터의 네 샘플을 bilinear 보간하고, 양의 Z를 복원해 정규화한다.

같은 격자 설정의 컴포넌트는 버텍스 버퍼와 LOD별 인덱스 버퍼를 공유한다. 설정 키별 weak cache를 사용하며 참조가 남은 리소스는 재사용한다.

## 실제 LOD 판정식

[BuildViewLODs](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/2c07ec7510e0bb6b70c1d48cbffd9a9d16f0a86c/Source/Runtime/Landscape/LandscapeComponentSceneProxy.cpp)는 **컴포넌트 proxy별** 바운딩 구와 뷰 정보를 사용한다.

| 기호 | 코드 값 | 의미 |
| --- | --- | --- |
| R | Bounds.Extent.Length() | AABB를 감싸는 구 반경 |
| d | Length(Bounds.Center − CameraPosition) | 카메라와 중심의 거리 |
| p | sqrt(ProjectionScaleSquared) | 투영행렬에서 전달한 스케일 |
| n | NearZ | 근거리 분모 보호에 쓰는 값 |
| s₀ | LOD0ScreenSize | LOD0의 기준 화면 크기 |
| D | LODDistribution | LOD 단계의 크기 분포 |
| N | NumLODs | 지원 LOD 수 |

원근 뷰의 화면 크기 지표는 다음이다. 실제 픽셀 지름을 직접 계산한 값이라고 부르지 않는다.

$$
s=\frac{pR}{\max(d,\max(n,1))}
$$

직교 뷰는 거리 분모를 1로 사용한다. 따라서 거리로 크기가 줄어들지 않고 직교 투영 스케일에 따라 결정된다. FOV의 영향은 p에 들어 있는 투영 스케일을 통해 반영된다.

[SelectLOD](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/2c07ec7510e0bb6b70c1d48cbffd9a9d16f0a86c/Source/Runtime/Landscape/LandscapeRender.cpp)의 자동 LOD는 다음과 같다.

$$
L=\operatorname{clamp}\left(
\frac{\log_2(\max(s_0,0.001)/\max(s,10^{-6}))}
{\log_2(\max(D,1.01))},\ 0,\ N-1
\right)
$$

예를 들어 s₀=0.5, D=2이면 s=0.5에서 L=0, s=0.25에서 L=1, s=0.125에서 L=2다. 예시 값은 식을 설명하기 위한 것이며 측정 결과가 아니다. ForcedLOD가 있으면 자동 식 대신 유효 범위로 제한한 강제값을 쓴다.

## 정수 LOD와 소수 LOD의 역할

| 값 | 사용 |
| --- | --- |
| k=floor(L) | 인덱스 버퍼·기본 topology |
| α=frac(L) | 현재 topology와 다음 topology의 위치 보간 |
| NeighborLODs | 컴포넌트 외곽 경계의 접합 목표 |

한 subsection의 원래 정점 수가 V라면 LOD k의 quad 수는 (V >> k)−1이다. 인덱스가 공유 버퍼의 2ᵏ 배수 좌표를 참조하고 셰이더가 이를 subsection 전체 물리 범위로 다시 대응시킨다.

따라서 ‘LOD1은 기존 정점의 월드 좌표에서 단순히 한 칸씩 건너뛴다’는 설명만으로는 부족하다. 높이 mip의 해상도와 전체 subsection 크기의 대응도 같이 봐야 한다.

## Geomorphing은 높이만 보간하지 않는다

셰이더는 현재 LOD 위치 Pₖ와 다음 LOD 위치 Pₖ₊₁을 구해 다음과 같이 보간한다.

$$
P=(1-\alpha)P_k+\alpha P_{k+1}
$$

P는 XYZ 위치다. XY 격자 대응과 높이 모두 변한다. 정수 LOD를 바꾸기 전에 정점이 다음 topology에 가까워지므로 갑작스러운 실루엣 변화를 줄인다.

## 이웃 LOD와 경계 처리

```mermaid
flowchart TD
    V["뷰별 component LOD"] --> A["자동 이웃 차이 조정"]
    F["명시적 ForcedLOD"] --> K["강제값 유지"]
    A --> N["자기·이웃 LOD 상수"]
    K --> N
    N --> C["현재 topology 경계 접기"]
    N --> P["부모 topology 경계 접기"]
    C --> M["소수 LOD로 위치 보간"]
    P --> M
```

CPU는 자동 LOD의 이웃 차이가 1 이하가 되도록 더 거친 이웃을 refine한다. 우선순위 큐로 변경을 전파하고 명시적 강제 LOD는 바꾸지 않는다.

셰이더는 컴포넌트 외곽에서 max(자기 기본 LOD, 이웃 실수 LOD)를 기준으로 경계 정점을 더 거친 쪽에 맞춘다. 현재 topology와 부모 topology에 각각 경계 규칙을 적용한다. 내부 정점도 morph 중 거친 경계에 접힐 수 있기 때문에 원래 경계 여부만 검사하면 인덱스 전환 시 불연속이 남을 수 있다.

같은 LOD 부근에서 경계 보간과 전체 morph가 중복 적용되지 않도록 OwnMorph 기여를 보정한다. 코드가 큰 강제 LOD 차이를 처리하는 경로를 제공하는 것과 모든 조합의 무균열을 실행 검증했다는 주장은 구분한다.

[VertexFactory 셰이더](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/2c07ec7510e0bb6b70c1d48cbffd9a9d16f0a86c/EngineResources/Shaders/VF_Landscape.hlsli)

## DDA 피킹

렌더 LOD가 바뀌어도 피킹은 원본 높이맵 LOD0 셀을 기준으로 검사한다. AABB와 레이의 진입·이탈 구간을 구하고 XY 격자에서 다음 경계까지 진행한다. 방문 셀의 두 삼각형을 검사해 가까운 교점을 갱신한다.

그리드 선에 평행하거나 코너를 통과하는 경우에는 끝점에 닿는 셀까지 보수적으로 포함하는 supercover 방식으로 누락을 줄인다. 전체 지형 삼각형을 매번 모두 검사하는 방식과 다르다.

[LandscapePicking.cpp](https://github.com/Y0ngjun/GTL4WEEK14TEAM1/blob/2c07ec7510e0bb6b70c1d48cbffd9a9d16f0a86c/Source/Runtime/Landscape/LandscapePicking.cpp)

## 언리얼과 같고 다른 점

| 항목 | 본 프로젝트 | 언리얼 공식 기술 가이드 |
| --- | --- | --- |
| 구조 | Component와 subsection·quad | Component와 Section/Subsection·quad |
| LOD 결정 | component proxy마다 하나의 실수 LOD | Section/Subsection을 LOD 계산의 기본 단위로 설명 |
| subsection | component의 LOD 값을 공유 | component 안에서 1개 또는 2×2 구성 |
| 높이 기반 표현 | 공유 격자와 높이·노멀 texture | component 높이 texture와 mip 구성 |
| 세부 경계 정책 | 이웃 LOD 조정·셰이더 edge collapse | 본 코드와 동일한 수식·경계 정책이라고 단정하지 않음 |

비슷한 구조를 참고했다는 사실과 엔진의 실제 계산 단위가 같다는 것은 다르다. [Epic: Landscape Technical Guide](https://dev.epicgames.com/documentation/en-us/unreal-engine/landscape-technical-guide-in-unreal-engine)

## 검증할 때 볼 항목

카메라 거리·FOV·직교 전환, 자동/강제 LOD, 컴포넌트 경계와 네 코너, 비대칭 높이맵, LOD freeze 후 morph·draw topology를 확인한다. stat landscape의 렌더 청크와 실제 메인 패스 Draw를 분리해 관찰한다.

이번 문서는 코드와 식을 대조한 결과다. 새 엔진 빌드·GPU 캡처·모든 경계 조합 테스트를 실행한 결과는 아니다.
