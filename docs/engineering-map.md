[전체 목차](../README.md)

# 주차를 넘어 연결되는 구현 관점

주차별로 팀과 코드베이스가 달라진다. 아래는 단일 엔진의 확정된 전체 클래스도 대신, 실제 개인 작업에서 반복되는 책임과 연결점을 묶은 지도다.

## 데이터와 실행 객체의 분리

| 입력·정의 데이터 | 실행 중 객체 | 결과 | 사례 |
| --- | --- | --- | --- |
| JSON 씬의 타입·변환·UUID | Scene이 소유하는 Primitive | 편집·렌더링·재저장 | [Week2](../week02/README.md) |
| 글리프 아틀라스·문자열 | 텍스트 메시·동적 GPU 버퍼 | 한글·이름 표시 | [Week3](../week03/README.md) |
| 재질·노멀 텍스처 | tangent·TBN·셰이더 상수 | 픽셀별 라이팅 방향 | [Week7](../week07/README.md) |
| 셰이크 설정·시드 | Shake Instance·Modifier | 최종 카메라 POV | [Week9](../week09/README.md) |
| FBX Skin·본 계층 | 스키닝 인스턴스·변형 정점·피킹 BVH | 포즈 표시와 마우스 선택 | [Week10](../week10/README.md) |
| Particle TypeData·공유 Mesh | Emitter Instance·렌더 데이터 | 개별/인스턴스 Draw | [Week12](../week12/README.md) |
| Physics Asset·본 매핑 | PhysicsAssetInstance·PhysX 바디 | 물리 pose·진단 | [Week13](../week13/README.md) |
| Heightmap·격자 설정 | SharedBuffers·SceneProxy·뷰별 LOD | 지형 Draw·피킹 | [Week14](../week14/README.md) |

정의 데이터와 실행 상태를 나누면 한 에셋을 여러 인스턴스가 사용할 수 있다. 다만 표는 각 주차의 책임 구분이며, 원본 전체가 같은 소유권 모델을 사용한다는 뜻은 아니다.

## 수명과 상태를 함께 기록한 이유

- 씬 교체: 객체를 파괴하기 전에 에디터 선택을 해제해야 한다.
- 오브젝트 풀: 재사용 시 위치뿐 아니라 피해·수명·관통 등 상태도 초기화해야 한다.
- PIE: UI 요청과 실제 World 생성·해제를 분리하고 게임 뷰포트를 분리해야 한다.
- 카메라 락온: 대상 소멸 뒤에도 포인터가 남을 수 있으므로 유효성 검사가 필요하다.
- 물리 에셋: 종료 시 Outer가 먼저 파괴될 수 있으므로 소멸자에서도 참조 수명을 확인해야 한다.
- 덤프: 예외 포인터가 가리키는 프레임이 유지되는 동안 덤프 작성이 끝나야 한다.

## 렌더링 최적화의 서로 다른 축

| 최적화 | 줄이려는 비용 | 그대로 남는 비용·제약 |
| --- | --- | --- |
| 큐브·메시 파티클 인스턴싱 | 반복 Draw 제출·공통 메시 중복 | 인스턴스 데이터 갱신·GPU 정점 처리·투명 정렬 |
| SIMD | 반복 수학 연산·평면 판정 | 메모리 접근·분기·전체 엔진의 다른 병목 |
| CSM별 BVH 수집 | 관련 없는 caster 탐색·제출 | 캐스케이드별 깊이 패스·경계 샘플링 |
| Landscape LOD | 지형 인덱스·정점 처리량 | 높이 샘플·경계 정합·LOD 계산 |

최적화를 추가한 코드와 전체 프레임 성능이 좋아졌다는 측정 결과는 별개의 근거다.

## 언리얼을 참고한 방식

Object/World·ViewportClient·CameraManager·Particle TypeData·Physics Asset·Landscape에서 대응하는 책임을 비교했다. 클래스 이름이 비슷해도 동작 범위가 다르다.

대표적으로 객체 순회의 exact-type 조건, PIE 월드 복제 범위, Landscape의 LOD 판정 단위, CPU 파티클 시뮬레이션과 GPU 인스턴싱의 구분을 문서에서 명시했다. 기능별 공식 참고 링크는 각 주차 문서에 연결한다.
