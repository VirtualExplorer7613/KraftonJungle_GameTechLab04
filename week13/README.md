[전체 목차](../README.md) · [← 12주차](../week12/README.md) · [14주차 →](../week14/README.md)

# 13주차 · Physics Asset·래그돌·편집 도구

하드코딩한 래그돌 실험을 본별 바디·제약 데이터와 전용 에디터를 사용하는 구조로 확장했다.

**핵심 주제:** PhysX · PhysicsAsset · PxD6Joint · Pose Sync · Editor Preview

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [gusdldi300/Techlab4_Week13_Team9](https://github.com/gusdldi300/Techlab4_Week13_Team9) | 공개 | [3c764a1](https://github.com/gusdldi300/Techlab4_Week13_Team9/tree/3c764a19c67f82a5e4837e5ccc8a1e6f6588e5c0) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 에셋 정의와 런타임 인스턴스 분리

PhysicsAsset에 본별 충돌체와 제약 설정을 저장하고 PhysicsAssetInstance가 PhysX 바디·관절을 생성한다. Build·SyncFromAnimation·SetSimulating·ApplyToMesh 경로로 애니메이션과 물리 상태를 연결한다. 바디 좌표와 본 좌표의 오프셋을 저장해 바디 pose를 본 pose로 되돌릴 때 보정한다.

### 2. 자동 생성과 전용 편집기

PhysicsAssetBuilder의 자동 생성과 바디 편집 기능을 추가하고 전용 탭·편집 모델·프리뷰를 연결했다. 충돌체 크기, 제약 Child/Parent 프레임, 바닥·중력·시뮬레이션 설정을 편집하고 종료 시 기존 포즈로 복원하는 흐름을 구성했다.

### 3. 제약·질량중심과 물리 드래그

Swing 원뿔·Twist 부채꼴로 관절 제한을 표시하고 COM 마커와 질량 표시를 추가했다. 시뮬레이션 중 Ctrl+좌클릭으로 바디를 잡아 움직이는 물리 핸들을 연결해 설정을 실제 반응으로 관찰할 수 있게 했다.

### 4. 종료 시 참조 수명 오류 수정

PhysicsAsset 소멸자에서 Outer를 Cast하기 전에 객체 레지스트리에 살아 있는지 검사하도록 수정했다. 종료 과정에서 Outer가 먼저 파괴될 수 있어 이미 해제된 객체의 클래스 정보를 읽던 경로를 막는다. 데모 씬과 수명 검증 코드도 같은 변경에 포함했다.

[구현 원리·도식·검증 관점 상세 보기](../docs/physics-asset.md)

## 근거 커밋과 코드

- [feat: Physics Asset 에디터 및 에셋 기반 래그돌 구현](https://github.com/gusdldi300/Techlab4_Week13_Team9/commit/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8) · `da0d10c`
- [feat: Physics Asset 자동 생성 및 바디 편집 추가](https://github.com/gusdldi300/Techlab4_Week13_Team9/commit/f219508cfa14829f3ed89a458e893105d8db8ea4) · `f219508`
- [feat: 관절 제한 시각화를 Swing 원뿔과 Twist 부채꼴로 개선](https://github.com/gusdldi300/Techlab4_Week13_Team9/commit/3cf1f7f2d9fda90146568d85976d419133cc4d2c) · `3cf1f7f`
- [feat: 래그돌 데모 씬 추가 및 종료 시 크래시 수정](https://github.com/gusdldi300/Techlab4_Week13_Team9/commit/e7427cacd0a6d635dd51986766659a71032f4811) · `e7427ca`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [Source/Editor/AssetEditor/AssetEditor.cpp](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/AssetEditor/AssetEditor.cpp)
- [Source/Editor/AssetEditor/AssetEditor.h](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/AssetEditor/AssetEditor.h)
- [Source/Editor/AssetEditor/EditorManager.cpp](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/AssetEditor/EditorManager.cpp)
- [Source/Editor/AssetEditor/EditorManager.h](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/AssetEditor/EditorManager.h)
- [Source/Editor/ContentDrawer/ContentDrawerPanel.cpp](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/ContentDrawer/ContentDrawerPanel.cpp)
- [Source/Editor/Details/DetailsPanel.cpp](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/Details/DetailsPanel.cpp)
- [Source/Editor/KurisuEd/EditorEngine.cpp](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/KurisuEd/EditorEngine.cpp)
- [Source/Editor/PhysicsAssetEditor/PhysicsAssetEditModel.cpp](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/PhysicsAssetEditor/PhysicsAssetEditModel.cpp)
- [Source/Editor/PhysicsAssetEditor/PhysicsAssetEditModel.h](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/PhysicsAssetEditor/PhysicsAssetEditModel.h)
- [Source/Editor/PhysicsAssetEditor/PhysicsAssetEditor.cpp](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/PhysicsAssetEditor/PhysicsAssetEditor.cpp)
- [Source/Editor/PhysicsAssetEditor/PhysicsAssetEditor.h](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/PhysicsAssetEditor/PhysicsAssetEditor.h)
- [Source/Editor/PhysicsAssetEditor/PhysicsAssetEditorTab.cpp](https://github.com/gusdldi300/Techlab4_Week13_Team9/blob/da0d10c7b52473ef5cc8981884d8c12a36a0fdf8/Source/Editor/PhysicsAssetEditor/PhysicsAssetEditorTab.cpp)

## 언리얼과 비교

언리얼 Physics Asset도 Skeletal Mesh의 강체·제약 집합을 정의하고 전용 에디터에서 조정한다. 본 프로젝트는 PhysX 바디와 D6 관절을 만드는 자체 런타임을 사용한다. UE5 Physics Asset 개념 비교와 PhysX 백엔드 구현 비교는 구분하며, PhysX API 세부를 볼 때는 UE4 계열을 참고 대상으로 삼는다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/en-us/unreal-engine/physics-asset-editor-in-unreal-engine)

## 검증 범위와 읽을 때의 주의점

차량·천·기본 물리 시스템 전체는 팀 공동 결과물이다. 개인 기여는 래그돌·Physics Asset·편집/진단과 해당 통합 수정으로 제한한다. 자동 생성 품질·안정성은 모델과 바디/관절 설정에 따라 달라진다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
