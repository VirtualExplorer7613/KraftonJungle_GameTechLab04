[전체 목차](../README.md) · [Week13](../week13/README.md)

# Physics Asset과 래그돌의 데이터·공간·수명

## 하드코딩에서 에셋으로

초기 실험은 특정 캐릭터의 팔과 전신에 바디를 배치하는 방식이었다. 이후 본별 충돌체·질량·제약을 Physics Asset 데이터로 옮기고 에디터에서 생성·조정·시뮬레이션할 수 있게 확장했다.

| 구분 | 저장하는 것 | 수명 |
| --- | --- | --- |
| UPhysicsAsset | BodySetup·제약 정의·충돌 비활성 쌍 | 재사용하는 에셋 정의 |
| UBodySetup | 본 이름·충돌 모양·물리 설정 | 에셋의 정의 데이터 |
| FPhysicsAssetInstance | 본↔바디 매핑·바디·관절·grab 상태 | 컴포넌트의 실행 상태 |
| FBodyInstance / PhysX actor | pose·속도·Shape·시뮬레이션 상태 | 물리 Scene에 등록된 실행 객체 |

## 관계

```mermaid
flowchart TD
    M["SkeletalMeshComponent"] --> A["PhysicsAsset 정의"]
    M --> I["PhysicsAssetInstance"]
    A --> B["BodySetup"]
    A --> C["Constraint 정의"]
    I --> P["PhysX 바디"]
    I --> J["D6 관절"]
    B -. 생성 설정 .-> P
    C -. 생성 설정 .-> J
    P --> R["본 pose 복원"]
    R --> M
```

이 그림은 책임 관계를 보여준다. 에셋 정의와 PhysX 실행 바디를 같은 객체로 취급하지 않는다.

## 생성 순서

1. 에셋과 본 계층, 본 이름·프레임·제약 설정을 검증한다.
2. 본의 월드 변환에서 바디를 만든다.
3. 본 인덱스↔바디 인덱스와 본/바디 사이 오프셋을 저장한다.
4. 모든 바디가 생긴 뒤 Child/Parent 바디에 D6 관절을 연결한다.
5. collision disable table과 kinematic/simulated 정책을 반영한다.

바디 배열 순서가 스켈레톤 계층 순서와 같다고 가정하지 않는다. 코드에는 양의 균일 스케일과 shear 없는 변환을 요구하는 검사도 있으므로 모든 스케일을 지원한다고 설명하지 않는다.

## 본과 바디가 같은 좌표를 쓰지 않는 이유

관절 본의 원점과 충돌체 중심은 다를 수 있다. 바디의 pose를 그대로 본 pose로 넣으면 메시가 틀어진다.

행벡터 규약에서 코드가 저장하는 오프셋을 O, 초기 본 월드 행렬을 B₀, 초기 바디 월드 행렬을 P₀라고 하면 다음과 같다.

$$
O=B_0P_0^{-1}
$$

시뮬레이션 후 바디 월드 행렬이 P이고 컴포넌트 월드 행렬이 C이면 목표 본의 컴포넌트 공간 행렬은 다음이다.

$$
B_{component}=OPC^{-1}
$$

다음으로 부모 본의 새 컴포넌트 변환을 역으로 적용해 local transform을 얻고, 부모부터 자식 순서로 pose를 재구성한다. 바디가 없는 본은 기존 local transform을 이어 쓴다.

근거: [PhysicsAssetInstance.cpp](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/3c764a19c67f82a5e4837e5ccc8a1e6f6588e5c0/Source/Runtime/Physics/PhysicsAssetInstance.cpp).

## 애니메이션↔물리 전환

물리를 켜기 직전에 최신 애니메이션 pose를 바디에 동기화하고, 시뮬레이션할 바디의 kinematic 설정을 해제한 뒤 초기 속도를 적용한다. 에셋에서 Kinematic으로 지정한 바디는 계속 kinematic으로 남는다.

물리 pose를 적용할 때는 바디의 월드 pose를 위의 공간 변환으로 본에 반영한다. 기본 Scene 동기화가 본 바디 하나의 위치로 컴포넌트 전체를 이동시키지 않도록, 바디 생성에서 일반 컴포넌트 소유 경로와 구별한다.

## 자동 생성과 편집

Builder는 스켈레톤 길이·정점 가중치·본별 역할 등을 이용해 box·sphere·capsule을 구성한다. Humanoid 경로에는 본 이름 분류와 가중 정점 범위, 작은 helper·finger/end 본을 처리하는 정책이 있다. 따라서 모델 이름 규칙과 가중치가 생성 품질에 영향을 준다.

에디터에서는 바디 크기·제약 프레임을 조절하고 Swing/Twist 제한과 COM을 시각화한다. grab은 단순히 바디 pose를 순간이동시키는 조작과 구분해 물리 핸들로 반응을 확인하는 기능이다.

## 수명 오류의 원인과 수정

종료 순서에서 PhysicsAsset의 Outer가 먼저 해제될 수 있었다. 소멸자에서 Outer를 곧바로 Cast하면 클래스 정보를 읽는 순간 해제된 메모리에 접근할 수 있다.

수정은 Outer의 null 여부와 GUObjectArray 등록을 확인한 뒤 Cast하는 방식이다. [수정 커밋](https://github.com/gusdldi300/Techlab4_Week13_Team9/commit/e7427cacd0a6d635dd51986766659a71032f4811).

## 언리얼 비교

언리얼 Physics Asset 역시 Skeletal Mesh의 강체·제약 집합을 정의하고 전용 에디터에서 편집한다. 에셋 정의와 컴포넌트별 실행 상태를 구분하는 관점이 같다.

여기서 PhysX actor·PxD6Joint의 생성과 공간 변환은 자체 엔진 코드다. UE5의 Physics Asset 개념과 PhysX API 구현을 혼용하지 않으며, PhysX 세부 구현 비교에는 UE4 계열이 적절한 참고 대상이다.

[Epic: Physics Asset Editor](https://dev.epicgames.com/documentation/en-us/unreal-engine/physics-asset-editor-in-unreal-engine)

## 확인 범위

실제 구현·가드·변환식은 코드로 대조했다. 원본의 lifetime·generation·constraint·grab 검증 코드 존재와 이번 세션에서 테스트를 실행했다는 사실은 구분한다. 이번 문서에서는 안정성·모든 모델 지원·시뮬레이션 성능을 새로 측정하지 않았다.
