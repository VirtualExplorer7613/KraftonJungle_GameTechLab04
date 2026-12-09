[전체 목차](../README.md) · [← 9주차](../week09/README.md) · [11주차 →](../week11/README.md)

# 10주차 · FBX 임포트에서 스켈레탈 메시 뷰어까지

FBX 파일을 처음 열 때는 정점과 본 계층을 해석해야 한다. 다시 열 때는 이미 변환한 에셋을 사용할 수 있고, 포즈를 바꾸면 화면에 보이는 메시와 마우스로 선택하는 삼각형이 함께 움직여야 한다. 이 세 시점을 연결하는 에셋 로딩·스키닝·뷰어 경로를 작업했다.

## 원본과 버전

| 원본 브랜치 | 확인한 작업 |
| --- | --- |
| [feat/JYL-FBX-Import](https://github.com/dlrudgh07/Week10_team9/commit/c0424178b6e64d393dc63448f827f1087239e4ed) | SDK 설정, 스켈레톤 임포터와 에디터 로드 UI |
| [feat/JYL-FBX-Mesh](https://github.com/dlrudgh07/Week10_team9/commit/a46741e2a6ad63de78b65c937ff18dab5f589ebe) | StaticMesh 등록, Skin 유무에 따른 임포트 분기 |
| [Jaeyong/skeletal-mesh-bake-integration-viewer](https://github.com/dlrudgh07/Week10_team9/commit/ffc66770315b25250cdae611a6dca54c6f5c7fd6) | 메시 Bake, 포즈 갱신, 피킹, 에셋 뷰어 |

[팀 원본 main](https://github.com/dlrudgh07/Week10_team9/tree/0a589f44546b949b927726637d3b3370d2de7d9e)과 세 브랜치를 대조했다. 세 브랜치에 있고 이 main에는 없는 이재용(JaeyongLEE) 작성 일반 커밋은 중복 제거 후 15개다. 아래 기능의 기준 버전은 작업 브랜치다. 원본은 비공개로, 코드 링크를 열려면 저장소 권한이 필요하다.

## 개인 기여

### 1. FBX 메시의 종류를 판별하고 변환 결과 재사용하기

하나의 FBX에 본 노드가 있어도 모든 메시가 그 본으로 변형되는 것은 아니다. 메시의 Skin 연결을 따라 스켈레탈 메시 여부를 판별하고 본 계층을 수집했다. 임포트를 마친 정적·스켈레탈 메시를 바이너리로 저장해 다음 로드에서 사용하도록 했다. 캐시를 읽을 때 헤더의 버전과 원본 파일 정보를 검사한다. [메시 분류 변경](https://github.com/dlrudgh07/Week10_team9/commit/1f21a69b13d338b748715297f1aa9189874c45db) · [Bake 파일 읽기·쓰기](https://github.com/dlrudgh07/Week10_team9/blob/bb9592c7693c82e9440371530251941e3d8dde32/Source/Runtime/Asset/FbxImporter/FbxMeshBake.cpp)

### 2. 변형된 메시를 클릭했을 때 보이는 위치가 선택되도록 하기

본 포즈를 바꾸면 GPU에 보낼 정점뿐 아니라 선택 검사에 쓰는 데이터도 달라진다. 처음에는 변형 직후 바운드와 삼각형 BVH를 함께 재구성했다. 후속 변경에서는 초기 포즈 메시를 공유하고, 실제 변형 시 인스턴스의 정점과 AABB를 먼저 갱신한다. BVH에는 갱신이 필요하다는 표시를 남겨 다음 피킹 직전에 재구성한다. 선택하지 않는 프레임에서는 이 작업을 건너뛸 수 있다. [피킹 동기화](https://github.com/dlrudgh07/Week10_team9/commit/b0ac54c07acad7f4ae044a22d2032856d540bf74) · [후속 변경의 스키닝 경로](https://github.com/dlrudgh07/Week10_team9/blob/d074f35bcb87cce9f9671747f1f03cd4ba1b548b/Source/Runtime/Components/SkinnedMeshComponent.cpp)

```mermaid
flowchart LR
  P[본 포즈 변경] --> S[CPU 스키닝]
  S --> R[정점 버퍼와 AABB 갱신]
  S --> D[BVH 갱신 필요 표시]
  D --> Q[다음 피킹 질의]
  Q --> B[현재 삼각형으로 BVH 갱신]
  B --> H[레이 교차 검사]
```

### 3. 에디터에서 임포트 결과 확인하기

콘텐츠 드로어에서 스켈레탈 메시를 열면 뷰어가 프리뷰 컴포넌트에 에셋을 연결한다. 뷰어는 자체 뷰포트와 카메라 입력을 관리한다. 씬을 복원할 때는 포즈와 렌더 리소스를 다시 초기화하는 경로도 추가했다. [뷰어 구현](https://github.com/dlrudgh07/Week10_team9/blob/ffc66770315b25250cdae611a6dca54c6f5c7fd6/Source/Editor/SkeletalMeshViewer/SkeletalMeshViewerPanel.cpp) · [씬 로드 후 초기화](https://github.com/dlrudgh07/Week10_team9/commit/3326034c66ebb4ae1a0e211ba90688c9278f2c0c)

## 주석으로 읽는 갱신 순서

- **공유 경계** — 초기 자세의 렌더 메시는 에셋이 제공한다. 인스턴스 하나의 포즈를 바꿀 때는 그 인스턴스의 정점을 갱신해야 다른 인스턴스의 자세가 보존된다.
- **갱신 시점** — AABB를 갱신해도 BVH에 저장한 삼각형 좌표까지 바뀌지는 않는다. 스키닝과 피킹 사이의 갱신 표시가 두 표현을 연결한다.

위 설명은 작성 커밋과 소스에서 확인한 동작이다. 캐시 로드 시간과 피킹 비용의 수치는 측정하지 않았다.
