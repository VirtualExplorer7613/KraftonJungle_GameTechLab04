[전체 목차](../README.md) · [← 8주차](../week08/README.md) · [10주차 →](../week10/README.md)

# 9주차 · 카메라 프레임워크·사운드·델리게이트

플레이어의 최종 카메라 시점, 연출 효과와 게임 사운드를 엔진의 수명·갱신 흐름에 연결했다.

**핵심 주제:** PlayerCameraManager · Modifier · Perlin Shake · GameInstance Audio

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [Kimyoungkyun-jg/week9team4](https://github.com/Kimyoungkyun-jg/week9team4) | 공개 | [d264094](https://github.com/Kimyoungkyun-jg/week9team4/tree/d2640944e858a02cff0cdc5ef04899802227e93c) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 최종 시점의 책임을 CameraManager로 이동

PlayerController·ViewTarget·PlayerCameraManager가 시점 계산을 연결하고 GameViewportClient가 최종 결과를 사용하도록 구성했다. ViewTarget 블렌딩과 소멸 대응, Modifier·페이드, Spring Arm 기반 1·3인칭 전환을 확장했다.

### 2. 사인파·펄린 노이즈 카메라 셰이크

축별 진폭·주파수와 시드를 사용하고, 블렌드 인·아웃으로 효과를 시작·종료한다. 여러 셰이크의 offset을 같은 입력 카메라 로컬 공간에서 모은 뒤 한 번 적용해 순서에 따른 변환 오차를 줄인다. Head Bob·Idle 호흡과 피격 HitStop 연출도 카메라 경로로 연결했다.

### 3. 재생 수명과 실제 이동에 맞춘 사운드

GameInstance가 음원 캐시와 재생 인스턴스를 소유해 코인 액터 삭제 후에도 효과음이 유지되게 했다. 발걸음은 입력 유무만 보지 않고 충돌 처리 후 실제 이동을 기준으로 판정한다. 월드 일시정지·씬 종료와 오디오 정리도 연결했다.

### 4. 방송 중 변경을 고려한 델리게이트

멀티캐스트 엔트리를 unique pointer로 보관해 배열 재할당과 엔트리 주소를 분리했다. 콜백을 복사해 호출하던 경로를 직접 호출로 바꾸고, 중첩 Broadcast 깊이와 pending-remove를 이용해 제거를 지연한다.

## 근거 커밋과 코드

- [feat: PlayerCameraManager 기반 카메라 시점 계산 및 뷰포트 연동](https://github.com/Kimyoungkyun-jg/week9team4/commit/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c) · `3dfd328`
- [feat: 사인파·펄린 노이즈 기반 Camera Shake 구현](https://github.com/Kimyoungkyun-jg/week9team4/commit/54f2413ec9bf4db9998a03abc488c9fbe38f80ce) · `54f2413`
- [feat: 사운드 시스템 구현 및 게임 효과음 연동](https://github.com/Kimyoungkyun-jg/week9team4/commit/f7a4203a7acd31658f9208e76f221db82d7c5d26) · `f7a4203`
- [fix(delegate): 멀티캐스트 콜백 복사 제거 및 엔트리 주소 안정화](https://github.com/Kimyoungkyun-jg/week9team4/commit/f7758a70d02d1e9b3be5533bdfbbc72ce1b5ae7c) · `f7758a7`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [Source/Runtime/Camera/CameraComponent.cpp](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/Camera/CameraComponent.cpp)
- [Source/Runtime/Camera/CameraComponent.h](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/Camera/CameraComponent.h)
- [Source/Runtime/Camera/PlayerCameraManager.cpp](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/Camera/PlayerCameraManager.cpp)
- [Source/Runtime/Camera/PlayerCameraManager.h](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/Camera/PlayerCameraManager.h)
- [Source/Runtime/CameraTypes.h](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/CameraTypes.h)
- [Source/Runtime/Engine/GameViewportClient.cpp](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/Engine/GameViewportClient.cpp)
- [Source/Runtime/Engine/GameViewportClient.h](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/Engine/GameViewportClient.h)
- [Source/Runtime/Engine/World.cpp](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/Engine/World.cpp)
- [Source/Runtime/GameFramework/Actor.cpp](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/GameFramework/Actor.cpp)
- [Source/Runtime/GameFramework/Actor.h](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/GameFramework/Actor.h)
- [Source/Runtime/GameFramework/PlayerController.cpp](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/GameFramework/PlayerController.cpp)
- [Source/Runtime/GameFramework/PlayerController.h](https://github.com/Kimyoungkyun-jg/week9team4/blob/3dfd328a7030ff2590ab3b4a4d0024cf0e70600c/Source/Runtime/GameFramework/PlayerController.h)

## 언리얼과 비교

언리얼 APlayerCameraManager는 플레이어의 카메라를 관리하고 UCameraModifier를 최종 POV에 적용한다. 자체 엔진도 이 책임 분리를 참고했지만 셰이크 샘플링·핸들·오디오 관리와 델리게이트 저장 구조는 자체 구현이다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/APlayerCameraManager?application_version=5.8)
- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/Camera/APlayerCameraManager/ApplyCameraModifiers?application_version=5.5)

## 검증 범위와 읽을 때의 주의점

사운드 원본 문서의 과거 테스트·빌드 기록과 이번 정적 분석을 구분했다. 이 문서 작성 과정에서 청취·장치 제거·새 PC 빌드를 재현하지 않았다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
