[전체 목차](../README.md) · [Week8](../week08/README.md)

# CSM: 가까운 그림자의 해상도와 경계 연속성

## 해결하려던 문제

하나의 방향광 그림자 맵으로 넓은 카메라 영역을 덮으면 가까운 영역의 texel 밀도가 낮아진다. CSM은 카메라 깊이 구간을 나눠 각각 깊이 맵을 만들고, 픽셀의 깊이에 맞는 맵을 선택하는 방식이다.

개인 변경은 CSM 리소스·렌더 연결과 이후의 경계 블렌딩·bias·BVH 후보 수집·진단에 걸쳐 있다. [대표 커밋 목록](../week08/README.md#근거-커밋과-코드)

## 리소스와 데이터 관계

```mermaid
flowchart TD
    V["카메라 프러스텀"] --> C0["Cascade 0 범위"]
    V --> C1["Cascade 1 범위"]
    C0 --> L0["Light VP 0"]
    C1 --> L1["Light VP 1"]
    L0 --> T["Depth Texture2DArray"]
    L1 --> T
    T --> P["픽셀 깊이에 맞는 slice"]
    P --> B["경계에서 인접 visibility 보간"]
```

도식은 두 구간만 보여준다. 실제 개수는 설정에 따른다. FCascadeShadowMaps는 typeless 깊이 텍스처 배열과 slice별 DSV/SRV를 만들고 전체 배열 SRV를 셰이더에 전달한다. 전체 배열을 샘플링하는 용도와 개별 slice에 깊이를 쓰는 용도를 분리한다.

## 카메라에 보이는 물체만 그리면 안 되는 이유

카메라 밖의 물체도 광원 방향으로 화면 안에 그림자를 드리울 수 있다. 따라서 메인 카메라의 가시 목록만 shadow caster 목록으로 쓰면 그림자가 빠질 수 있다.

변경 코드는 캐스케이드의 광원 투영 영역과 AABB의 X/Y 겹침을 Scene BVH에서 검사해 후보를 수집한다. 이 시점에는 깊이를 제한하지 않고, 수집한 caster를 이용해 광원 쪽 깊이 경계를 확장한다. receiver 범위와 caster 탐색의 목적을 구분한 것이다.

근거: [캐스케이드별 BVH 수집](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/commit/ca2cd2d43d9345708da2809fcc7222f73048fde2).

## 경계 블렌딩

한 구간에서 다음 구간으로 맵이 즉시 바뀌면 해상도·필터 차이가 경계 띠로 보일 수 있다. 전환 영역에서 두 맵의 shadow visibility를 계산해 섞는다.

$$
t=\operatorname{saturate}\left(\frac{z-b_0}{b_1-b_0}\right),\qquad
V=(1-t)V_i+tV_{i+1}
$$

여기서 z는 카메라 기준 깊이, b₀·b₁은 전환 영역의 시작·끝이다. visibility를 섞는 식이며 서로 다른 투영의 raw depth를 그대로 보간하는 식이 아니다.

블렌딩 영역에서는 두 캐스케이드가 같은 위치의 그림자를 계산할 수 있어야 한다. CPU가 겹치는 영역까지 렌더할 범위를 만들고 셰이더의 전환 범위도 맞춰야 한다. 초기 커밋의 구간 끝 10% 설정은 도입 단계이며 이후 경계 이후로 영역을 확장한 변경과 구분한다.

## bias를 월드 거리로 해석한 수정

정규화 깊이의 같은 수치가 캐스케이드마다 같은 월드 거리를 뜻하지 않는다. 코드에서는 UI bias를 고정 월드 거리로 보고 각 직교 투영의 깊이 범위에 맞게 환산한다.

$$
b_{\mathrm{depth},i}\approx \frac{b_{\mathrm{world}}}{f_i-n_i}
$$

코드는 최종 LightVP의 깊이 열 벡터 길이로 역 깊이 범위를 구한다. 다음 캐스케이드 샘플에도 그 캐스케이드의 bias를 사용한다. 초기에 Cascade 0의 깊이·texel 크기를 기준 삼던 의존성을 제거한 변경이다.

근거: [월드 거리 기준 bias](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/commit/19c2211da8364e7a0f1b70f35c6afe7d876d3212).

## 진단과 확인할 조건

| 조건 | 확인하려는 것 |
| --- | --- |
| 카메라가 split 경계를 지남 | 그림자 띠·튀는 전환 |
| caster는 카메라 밖, receiver는 화면 안 | 그림자 누락 |
| cascade 수·거리·해상도를 변경 | bias·투영 안정성 |
| 메인 뷰·미리보기를 함께 표시 | 프레임 통계의 중복 집계 |
| shadow 옵션을 끔 | 실제 실행 패스와 통계의 일치 |

위 표는 재검증 관점이다. 이번 문서 작성 중 GPU 캡처·성능 측정을 수행하지 않았다. 원본의 [ShadowStats 문서](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6/blob/0401f068021133e8880ae1a397646ed7863347b1/Tests/ShadowStats.md)에는 별도의 검증 절차·기록이 있다.

## 언리얼 비교

언리얼 Directional Light도 CSM 분포·거리·전환 설정을 제공한다. 구간별 밀도 배분과 경계 완화의 목적은 같다. 이 구현은 자체 DX11 리소스·BVH·패스·HLSL을 사용하며 언리얼의 전체 그림자 시스템이나 Virtual Shadow Maps를 재현한 것은 아니다.

[Epic: Directional Lights](https://dev.epicgames.com/documentation/en-us/unreal-engine/directional-lights-in-unreal-engine)
