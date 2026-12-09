[전체 목차](../README.md) · [← 14주차](../week14/README.md)

# 15주차 · 게임잼 · 메카 전투와 강하 연출

자체 엔진의 애니메이션·물리 질의·파티클·카메라·Lua·UI를 메카 전투와 강하 컷신으로 연결했다.

**핵심 주제:** Lock-on · Dash Slash · Charge Attack · VFX/SFX · Cutscene

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [minggong222/Techlab4_Week15_Team2](https://github.com/minggong222/Techlab4_Week15_Team2) | 비공개 🔒 | [fe6dac6](https://github.com/minggong222/Techlab4_Week15_Team2/tree/fe6dac69a0d9a99aab1c778749f81ed4d5e3f5e4) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 메카 이동과 전투 상태

메카 이동 연출과 3단계 충전 검기, HP·AP·역장 방어를 구현하고 돌진 베기·충돌·피해·쿨다운·취소 처리를 확장했다. Combat·Movement·Health·LockOn·SpringArm 컴포넌트와 Lua 입력을 연결해 스킬 상태가 이동·카메라·HUD에 반영되도록 했다.

### 2. 대상 선택과 락온 시점

피해 수신 컴포넌트에서 적격 대상을 찾고 거리·화면 안 투영·가시성 레이 검사를 통과한 후보를 평가한다. 화면 중심 거리와 월드 거리 가중치로 최초 대상을 고르고 방향/휠 입력으로 대상을 전환한다. 대상 포인터를 역참조하기 전에 레벨 소속·UUID·삭제 대기·사망 상태를 확인하는 경로를 둔다.

### 3. 강하 컷신과 전투 피드백

거점 보상에 1인칭 위기→어깨 시점 강하→파일럿 시점 착지를 연결했다. 애니메이션의 본 자세 보정과 구름·안개·사운드·자막을 조합하고 이후 대사·오디오를 개선했다. 이동·부스트 이펙트, 조준·적중 HUD, 검 궤적과 최대 충전 관통도 후속 커밋으로 확장했다.

### 4. 적 대응·전투맵과 통합 수정

보스의 비행 대응·배리어 패턴, 역장에 대한 적 대응 AI, 보스 전투맵·벽 투명화와 장애물 회피 보완을 작업했다. 팀의 기존 게임 진행 위에 추가한 변경으로 기록하며 게임 전체를 개인 제작물로 분류하지 않는다.

## 근거 커밋과 코드

- [feat: 로봇 돌진 베기와 락온 전투 시스템 구현](https://github.com/minggong222/Techlab4_Week15_Team2/commit/fd597b99ddd809d5af1abfa41bfb643170fdadf0) · `fd597b9`
- [feat: 거점 점령 보상에 메카 강하 컷신 연동](https://github.com/minggong222/Techlab4_Week15_Team2/commit/7ae787f39f4e33ef8c3036aec34d8ab9398308d3) · `7ae787f`
- [feat: 메카 AC6 이동 연출 및 3단계 충전 검기 구현](https://github.com/minggong222/Techlab4_Week15_Team2/commit/4fc22245906e0cfc5027081d7aa6143595894b39) · `4fc2224`
- [feat: 메카 전투 HUD 개선 및 조준·적중 피드백 추가](https://github.com/minggong222/Techlab4_Week15_Team2/commit/cce76bfd22b31ff0e7e08712eebbaaeb602d9176) · `cce76bf`
- [fix: 적 장애물 회피 개선 및 메카 탑승 후 증원 조정](https://github.com/minggong222/Techlab4_Week15_Team2/commit/1f75fc9c78f63ec14da9ea570dbe2a6c3cc50edb) · `1f75fc9`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [Source/Runtime/Components/MechaLockOnComponent.cpp](https://github.com/minggong222/Techlab4_Week15_Team2/blob/fd597b99ddd809d5af1abfa41bfb643170fdadf0/Source/Runtime/Components/MechaLockOnComponent.cpp)
- [Source/Runtime/Components/MechaCombatComponent.h](https://github.com/minggong222/Techlab4_Week15_Team2/blob/fd597b99ddd809d5af1abfa41bfb643170fdadf0/Source/Runtime/Components/MechaCombatComponent.h)
- [Source/Runtime/Components/MechaMovementComponent.cpp](https://github.com/minggong222/Techlab4_Week15_Team2/blob/fd597b99ddd809d5af1abfa41bfb643170fdadf0/Source/Runtime/Components/MechaMovementComponent.cpp)
- [Source/Runtime/Gameplay/Animation/MechaAnimInstance.cpp](https://github.com/minggong222/Techlab4_Week15_Team2/blob/7ae787f39f4e33ef8c3036aec34d8ab9398308d3/Source/Runtime/Gameplay/Animation/MechaAnimInstance.cpp)
- [Source/Runtime/Script/LuaBindingsGameplay.cpp](https://github.com/minggong222/Techlab4_Week15_Team2/blob/7ae787f39f4e33ef8c3036aec34d8ab9398308d3/Source/Runtime/Script/LuaBindingsGameplay.cpp)

## 언리얼과 비교

언리얼의 CameraManager·Component·Physics query·Animation·UI와 같은 책임을 조합해 게임 기능을 만드는 방식과 비교할 수 있다. 본 게임의 락온 점수·돌진 단계·Lua 컷신은 자체 로직이다. 일부 파일명에 GAS가 나타나더라도 그 이름만으로 Unreal Gameplay Ability System 전체를 구현했다고 주장하지 않는다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/APlayerCameraManager?application_version=5.8)

## 검증 범위와 읽을 때의 주의점

원본은 비공개다. 공개 문서에는 개인 작업의 요약과 권한이 필요한 근거 링크를 제공하고 소스·에셋·실행 파일을 복사하지 않는다. 약 1분의 공개 시연 영상 URL은 제공받지 않아 임의 영상을 연결하지 않았다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
