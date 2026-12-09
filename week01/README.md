[전체 목차](../README.md) · [2주차 →](../week02/README.md)

# 1주차 · The Last Circle · 게임 흐름과 사운드

DirectX 11 기반 2D 탑다운 서바이벌 게임에서 게임 상태, ImGui UI, 투사체 관리와 사운드를 연결했다.

**핵심 주제:** 게임 상태 · 업그레이드 UI · 오브젝트 풀 · DirectXTK Audio

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [JungleTechLabWeek1CLK/TheLastCircle](https://github.com/JungleTechLabWeek1CLK/TheLastCircle) | 공개 | [db6ab58](https://github.com/JungleTechLabWeek1CLK/TheLastCircle/tree/db6ab588a3fe24d8ca1311304a59d2a00d0efd00) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 게임 진행과 업그레이드 UI

게임 시작·일시정지·재시작·결과 화면과 레벨업 선택 화면을 게임 상태에 연결했다. 선택지 배열을 UI에 전달하고 카드별 이름·설명·선택 버튼을 분리했다. 초기 UI 커밋에는 선택 효과가 비어 있는 단계도 있으므로, 카드 표시를 추가한 시점과 후속 선택 처리의 완성을 구분해 읽어야 한다.

### 2. 투사체 재사용과 정리 책임

SpawnProjectile에서 비활성 투사체를 검색하고, 플레이어·적·도끼 종류가 맞는 객체를 재사용하도록 변경했다. 재사용할 때 위치·속도·피해량·수명·관통 상태를 다시 설정하고, 가용 객체가 없을 때만 배열을 확장해 생성한다. 제거는 비활성화로 바꾸고 실제 삭제는 관리자 종료 시 수행한다. 매번 생성·삭제하던 경로의 할당을 줄이려는 선택이며 성능 개선 수치는 별도로 측정하지 않았다.

### 3. 음원과 재생 인스턴스의 수명 관리

DirectXTK의 AudioEngine·SoundEffect·SoundEffectInstance를 사용해 효과음과 반복 BGM을 분리했다. 음량 설정, BGM 일시정지·재개, 전체 오디오 suspend/resume을 API로 제공하고 게임 UI에 연결했다. 초기 XAudio2 직접 파싱 실험과 후속 DirectXTK 경로를 같은 완성 기능으로 묶지 않았다.

## 근거 커밋과 코드

- [update: Apply Object Pooling](https://github.com/JungleTechLabWeek1CLK/TheLastCircle/commit/3e71dbb497af16dc537d565f94a323a37691d2d4) · `3e71dbb`
- [feat: Add SoundManager](https://github.com/JungleTechLabWeek1CLK/TheLastCircle/commit/16ae646b59f06bcc69503ab42a97adbab53415f8) · `16ae646`
- [feat: Add UpgradeUI](https://github.com/JungleTechLabWeek1CLK/TheLastCircle/commit/837a822479a04aa0979fc8dc7d318445c1d0c2f2) · `837a822`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [TheLastCircle/Week0/GameManager.cpp](https://github.com/JungleTechLabWeek1CLK/TheLastCircle/blob/3e71dbb497af16dc537d565f94a323a37691d2d4/TheLastCircle/Week0/GameManager.cpp)
- [TheLastCircle/Week0/SoundManager.cpp](https://github.com/JungleTechLabWeek1CLK/TheLastCircle/blob/16ae646b59f06bcc69503ab42a97adbab53415f8/TheLastCircle/Week0/SoundManager.cpp)
- [TheLastCircle/Week0/SoundManager.h](https://github.com/JungleTechLabWeek1CLK/TheLastCircle/blob/16ae646b59f06bcc69503ab42a97adbab53415f8/TheLastCircle/Week0/SoundManager.h)
- [TheLastCircle/Week0/WavManager.cpp](https://github.com/JungleTechLabWeek1CLK/TheLastCircle/blob/16ae646b59f06bcc69503ab42a97adbab53415f8/TheLastCircle/Week0/WavManager.cpp)
- [TheLastCircle/Week0/WavManager.h](https://github.com/JungleTechLabWeek1CLK/TheLastCircle/blob/16ae646b59f06bcc69503ab42a97adbab53415f8/TheLastCircle/Week0/WavManager.h)
- [TheLastCircle/Week0/GameUI.cpp](https://github.com/JungleTechLabWeek1CLK/TheLastCircle/blob/837a822479a04aa0979fc8dc7d318445c1d0c2f2/TheLastCircle/Week0/GameUI.cpp)

## 언리얼과 비교

게임 흐름·오디오의 책임을 게임 객체와 재생 객체로 나눈 점을 언리얼의 게임플레이 프레임워크와 비교할 수 있다. 이 프로젝트는 자체 상태 열거형·관리자와 DirectXTK를 사용하며 언리얼의 오디오 런타임을 사용하지 않는다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-in-unreal-engine)

## 검증 범위와 읽을 때의 주의점

풀의 비활성 객체 탐색은 선형 검색이다. 재사용 시 상태 초기화 누락과 게임 재시작 시 잔여 상태를 확인하는 것이 핵심이다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
