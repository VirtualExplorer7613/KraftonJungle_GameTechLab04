[전체 목차](../README.md) · [← 10주차](../week10/README.md) · [12주차 →](../week12/README.md)

# 11주차 · 애니메이션 역재생과 본 가중치 시각화

재생 시간을 뒤로 이동시키는 기능을 Notify·NotifyState·Root Motion·전환 조건까지 확장했다.

**핵심 주제:** Negative Play Rate · NotifyState · Root Motion · Bone Weight Heatmap

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [rurain7763/WEEK11TEAM3](https://github.com/rurain7763/WEEK11TEAM3) | 공개 | [ad3df05](https://github.com/rurain7763/WEEK11TEAM3/tree/ad3df0507dc0a9e1704edd8626688232595e2374) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 음수 재생 속도와 이벤트 경계

시퀀스 뷰어·Sequence Player·BlendSpace Player·PlayAnimation에 역재생을 연결했다. 0초를 넘는 역방향 루프를 구간으로 나누고 Notify를 역순으로 검사한다. 단발 이벤트는 지나간 시점을, State는 겹치는 구간과 종료 경계를 사용해 수집한다.

### 2. Root Motion과 상태 전환

양수 시간만 처리하던 Root Motion 추출에 음수 시간 경로를 추가했다. 시작점에서 0초까지의 이동을 추출한 뒤 반복이면 Duration부터 남은 음수 구간을 계속 처리한다. State Machine의 Exit Time도 진행 방향을 고려하도록 수정했다. 포즈를 역순으로 보여주는 것과 이벤트·이동까지 역방향으로 맞추는 작업을 구분한다.

### 3. 본 가중치 히트맵

스켈레톤 트리에서 선택한 본의 인덱스를 프리뷰·스켈레탈 메시 컴포넌트·SceneProxy·셰이더로 전달했다. 정점의 해당 본 influence를 색으로 보여줘 스키닝 가중치 분포를 확인할 수 있게 했다. 애니메이션 오류를 포즈와 가중치 문제로 나눠 관찰하는 도구다.

## 근거 커밋과 코드

- [feat: Skeletal Mesh Viewer에 Bone Weight 히트맵 추가](https://github.com/rurain7763/WEEK11TEAM3/commit/decc2e715668fd3119bd88e4ac701faa9102d7eb) · `decc2e7`
- [feat: 애니메이션 역재생 시 AnimNotify 및 Exit Time 처리](https://github.com/rurain7763/WEEK11TEAM3/commit/55021b3d2fb0f4d89383be7793e610fbee84eb48) · `55021b3`
- [feat: Root Motion 및 AnimNotifyState 역재생](https://github.com/rurain7763/WEEK11TEAM3/commit/2c7ccaa4787ba3dbc0686eb5828201aaaaccbccb) · `2c7ccaa`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [Resources/Shader/UberLit.hlsl](https://github.com/rurain7763/WEEK11TEAM3/blob/decc2e715668fd3119bd88e4ac701faa9102d7eb/Resources/Shader/UberLit.hlsl)
- [Source/Editor/SkeletalMeshEditor/SkeletalMeshPreviewTab.cpp](https://github.com/rurain7763/WEEK11TEAM3/blob/decc2e715668fd3119bd88e4ac701faa9102d7eb/Source/Editor/SkeletalMeshEditor/SkeletalMeshPreviewTab.cpp)
- [Source/Editor/SkeletalMeshEditor/SkeletalMeshPreviewTab.h](https://github.com/rurain7763/WEEK11TEAM3/blob/decc2e715668fd3119bd88e4ac701faa9102d7eb/Source/Editor/SkeletalMeshEditor/SkeletalMeshPreviewTab.h)
- [Source/Runtime/Component/SkeletalMeshComponent.cpp](https://github.com/rurain7763/WEEK11TEAM3/blob/decc2e715668fd3119bd88e4ac701faa9102d7eb/Source/Runtime/Component/SkeletalMeshComponent.cpp)
- [Source/Runtime/Component/SkeletalMeshComponent.h](https://github.com/rurain7763/WEEK11TEAM3/blob/decc2e715668fd3119bd88e4ac701faa9102d7eb/Source/Runtime/Component/SkeletalMeshComponent.h)
- [Source/Runtime/Engine/PrimitiveSceneProxy.cpp](https://github.com/rurain7763/WEEK11TEAM3/blob/decc2e715668fd3119bd88e4ac701faa9102d7eb/Source/Runtime/Engine/PrimitiveSceneProxy.cpp)
- [Source/Runtime/Engine/PrimitiveSceneProxy.h](https://github.com/rurain7763/WEEK11TEAM3/blob/decc2e715668fd3119bd88e4ac701faa9102d7eb/Source/Runtime/Engine/PrimitiveSceneProxy.h)
- [Source/Runtime/Animation/AnimNodes/AnimNode_SequencePlayer.cpp](https://github.com/rurain7763/WEEK11TEAM3/blob/55021b3d2fb0f4d89383be7793e610fbee84eb48/Source/Runtime/Animation/AnimNodes/AnimNode_SequencePlayer.cpp)
- [Source/Runtime/Animation/AnimNodes/AnimNode_StateMachine.cpp](https://github.com/rurain7763/WEEK11TEAM3/blob/55021b3d2fb0f4d89383be7793e610fbee84eb48/Source/Runtime/Animation/AnimNodes/AnimNode_StateMachine.cpp)
- [Source/Runtime/Animation/AnimSequenceBase.cpp](https://github.com/rurain7763/WEEK11TEAM3/blob/55021b3d2fb0f4d89383be7793e610fbee84eb48/Source/Runtime/Animation/AnimSequenceBase.cpp)
- [Source/Runtime/GameFramework/Actor/RootMotionTestActor.cpp](https://github.com/rurain7763/WEEK11TEAM3/blob/55021b3d2fb0f4d89383be7793e610fbee84eb48/Source/Runtime/GameFramework/Actor/RootMotionTestActor.cpp)
- [Source/Runtime/Animation/AnimNodes/AnimNode_AssetPlayerBase.h](https://github.com/rurain7763/WEEK11TEAM3/blob/2c7ccaa4787ba3dbc0686eb5828201aaaaccbccb/Source/Runtime/Animation/AnimNodes/AnimNode_AssetPlayerBase.h)

## 언리얼과 비교

언리얼 SequencePlayer·BlendSpacePlayer의 PlayRate는 음수일 때 역재생을 지원한다고 API에 명시한다. 자체 엔진은 그 개념을 참고해 Notify 수집·Root Motion·Exit Time의 방향 처리를 직접 확장했다. 이벤트 세부 의미까지 언리얼과 완전히 일치한다고 단정하지 않는다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Animation/FAnimNode_SequencePlayer?application_version=5.5)
- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/AnimGraphRuntime/AnimNodes/FAnimNode_BlendSpacePlayer_Stand-/GetPlayRate?application_version=5.5)

## 검증 범위와 읽을 때의 주의점

테스트 씬과 Hit NotifyState 확인 커밋은 원본 이력으로 남긴다. 이번 정리에서는 엔진 실행이나 모든 루프 경계 조합의 재검증을 수행하지 않았다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
