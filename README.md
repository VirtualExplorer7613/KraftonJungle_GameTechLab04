# KraftonJungle_GameTechLab04

**이재용 · [VirtualExplorer7613](https://github.com/VirtualExplorer7613)**

크래프톤 정글 **Game Tech Lab 4기 · C++ / DirectX 11 게임 엔진·에디터 개발 기록**

DirectX 게임 제작에서 시작해 자체 엔진의 편집·렌더링·애니메이션·파티클·물리 기능을 확장하고 게임잼에 적용한 기록이다. **무엇을 구현했는지, 왜 그렇게 설계했는지, 어떤 문제를 고쳤는지**를 개인 작성 커밋과 코드에 연결했다.

[Landscape](week14/README.md) · [Physics Asset / 래그돌](week13/README.md) · [Mesh Emitter / 크래시 분석](week12/README.md) · [CSM](week08/README.md) · [메카 게임잼](week15/README.md)

## 주요 기여

| 분야 | 직접 구현·개선한 내용 | 상세 기록 |
| --- | --- | --- |
| 엔진·에디터 | 씬 소유권·JSON 저장/복원, 속성 편집, 객체 순회, 뷰포트 복원, PIE 세션·입력 연결 | [Week2](week02/README.md) · [Week4](week04/README.md) · [Week6](week06/README.md) |
| 렌더링·최적화 | 폰트·한글 렌더링과 큐브 인스턴싱, 행렬·프러스텀 SIMD, 노멀 매핑, CSM 경계·bias·BVH·통계 | [Week3](week03/README.md) · [Week5](week05/README.md) · [Week7](week07/README.md) · [Week8](week08/README.md) |
| 카메라·게임 기반 | PlayerCameraManager·ViewTarget·Modifier·셰이크, 게임 사운드 수명과 발걸음, 델리게이트 변경 안정성 | [Week9](week09/README.md) |
| FBX 에셋 | Skin 연결로 메시를 분류하고 바이너리 캐시, 변형 후 피킹과 프리뷰 뷰어를 연결 | [Week10](week10/README.md) |
| 애니메이션 | 음수 재생 속도, Notify/NotifyState·Root Motion·Exit Time의 역방향 처리, 본 가중치 히트맵 | [Week11](week11/README.md) |
| 파티클·디버깅 | Mesh Emitter 렌더링·불투명 인스턴싱·투명 정렬, 덤프 전용 스레드, 심볼 게시·소스 인덱싱 | [Week12](week12/README.md) |
| 물리·지형 | Physics Asset·래그돌·전용 편집기, 공유 격자 지형·연속 LOD·경계 접합·DDA 피킹·통계 | [Week13](week13/README.md) · [Week14](week14/README.md) |
| 게임 제작 | 서바이벌 게임 UI·상태·사운드·풀링, 메카 전투·락온·강하 컷신·VFX/SFX·HUD | [Week1](week01/README.md) · [Week15](week15/README.md) |

## 주차별 목차

4기 과제 순서에 따라 정리했다. 🔒 표시가 있는 원본은 열람 권한이 필요하다.

| 주차 | 정리 주제 | 원본 |
| --- | --- | --- |
| [Week1](week01/README.md) | The Last Circle · 게임 흐름과 사운드 | [JungleTechLabWeek1CLK](https://github.com/JungleTechLabWeek1CLK/TheLastCircle) |
| [Week2](week02/README.md) | 엔진 기초 · 씬 저장과 에디터 UI | [rlawhdrhs](https://github.com/rlawhdrhs/Week2_Engine) 🔒 |
| [Week3](week03/README.md) | 텍스처·한글 텍스트·인스턴싱 | [ksang9609](https://github.com/ksang9609/week3) 🔒 |
| [Week4](week04/README.md) | Macaw · 객체 순회와 뷰포트 복원 | [HyeokJo](https://github.com/HyeokJo/Week04) · [wewe231223](https://github.com/wewe231223/Macaw) |
| [Week5](week05/README.md) | SIMD · 수학과 프러스텀 판정 | [ppika-chu](https://github.com/ppika-chu/gametech_week5_team4) |
| [Week6](week06/README.md) | PIE · 실행 세션과 게임 뷰포트 | [PortalCube](https://github.com/PortalCube/Week6_Team8_Oiiaii) |
| [Week7](week07/README.md) | 노멀 매핑 · 에셋부터 셰이더까지 | [VirtualExplorer7613](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2) |
| [Week8](week08/README.md) | CSM · 경계 블렌딩과 그림자 진단 | [VirtualExplorer7613](https://github.com/VirtualExplorer7613/Techlab4_Week08_Team6) |
| [Week9](week09/README.md) | 카메라 프레임워크·사운드·델리게이트 | [Kimyoungkyun-jg](https://github.com/Kimyoungkyun-jg/week9team4) |
| [Week10](week10/README.md) | FBX 임포트 · 바이너리 캐시 · 스키닝 피킹과 뷰어 | [dlrudgh07](https://github.com/dlrudgh07/Week10_team9) 🔒 |
| [Week11](week11/README.md) | 애니메이션 역재생과 본 가중치 시각화 | [rurain7763](https://github.com/rurain7763/WEEK11TEAM3) |
| [Week12](week12/README.md) | Mesh Emitter·미니덤프·심볼 관리 | [Seokwon-Park](https://github.com/Seokwon-Park/Techlab4_Week12_Team8) |
| [Week13](week13/README.md) | Physics Asset·래그돌·편집 도구 | [gusdldi300](https://github.com/gusdldi300/Techlab4_Week13_Team9) |
| [Week14](week14/README.md) | Landscape · 연속 LOD와 경계 처리 | [Y0ngjun](https://github.com/Y0ngjun/GTL4WEEK14TEAM1) |
| [Week15](week15/README.md) | 게임잼 · 메카 전투와 강하 연출 | [minggong222](https://github.com/minggong222/Techlab4_Week15_Team2) 🔒 |

10주차는 세 작업 브랜치에서 확인한 FBX 임포트·스키닝·뷰어 구현을 담았다. [브랜치별 근거](week10/README.md)

## 구현 상세 문서

| 문서 | 설명 |
| --- | --- |
| [개발 내용의 연결](docs/engineering-map.md) | 주차를 넘어 이어지는 책임·데이터·갱신·렌더링 관점 |
| [CSM 설계](docs/csm.md) | 캐스케이드 리소스, 경계 블렌딩, caster 수집, bias |
| [Mesh Emitter와 크래시 분석](docs/mesh-particles-and-crash.md) | CPU 시뮬레이션과 GPU 인스턴싱의 구분, 투명 정렬, 덤프·PDB |
| [Physics Asset과 래그돌](docs/physics-asset.md) | 에셋/인스턴스 분리, 본↔바디 공간 변환, 제약·수명 |
| [Landscape LOD](docs/landscape.md) | 실제 LOD 식, geomorphing, 경계 접합, 피킹, 언리얼 비교 |
| [엔진 배포와 저장소 관리](docs/delivery.md) | 실행 순서, 브랜치와 독립 사본 관리, 코드 주석 읽기 |
| [기여 판정·검증 기준](docs/methodology.md) | 작성자·버전·공개 범위와 정적 분석의 한계 |
| [원본 버전 목록](sources.json) | 원본 URL·참조 커밋·대표 변경의 기계 판독 목록 |

## 원본과 기여를 읽는 방법

- 이 저장소는 **기술 문서와 원본 링크를 모은 포트폴리오**다. 팀 엔진 소스·에셋·빌드 파일은 원본 저장소에서 관리한다.
- 개인 기여는 `VirtualExplorer7613`에 매핑된 작성 커밋의 실제 변경과 코드로 정리했다. Merge 수행만으로 포함된 모든 기능을 개인 구현으로 간주하지 않는다.
- 🔒 원본은 열람 권한이 필요하다. 비공개 원본의 코드·에셋은 이 공개 저장소에 복사하지 않았다.
- 주차별 엔진은 서로 다른 팀 코드베이스를 사용한다. 모든 주차를 하나의 동일 엔진·클래스 계층으로 묶지 않는다.
- 원본의 빌드·시연 방법은 주차별 참조 버전에서 확인한다. 이 저장소 자체는 엔진 실행 프로젝트가 아니다.
- 게임잼 시연 영상과 에디터 배포본은 LMS 제출 자료로 별도 제공한다.

## 기록 기준

**2026-12-09** 기준. 기본 브랜치의 원본 상태와 선별한 개인 커밋을 대조했다. Week4 Macaw는 이후 개발과 구분하기 위해 당시 작업 커밋을 별도 참조한다.

문서 작성 중 엔진 전체 빌드·플레이·성능 측정을 새로 수행하지 않았다. 실제 화면 확인·성능 수치·과거 테스트 기록을 구분하며, 확인하지 못한 범위는 해당 문서에 남겼다.

양식 참고: [DDing-Ho / KraftonJungle_GameTechLab03](https://github.com/DDing-Ho/KraftonJungle_GameTechLab03). 주차별 목차·개인 기여·근거 커밋의 구성 방식을 참고했으며, 구현 설명은 본인의 원본 이력으로 별도 작성했다.
