[전체 목차](../README.md) · [Week12](../week12/README.md)

# Mesh Emitter와 크래시 분석 경로

## 메시 파티클에서 분리한 책임

파티클 시뮬레이션은 위치·회전·크기·색상·수명을 갱신한다. Mesh Emitter는 그 결과로 메시별 렌더 데이터를 만든다. GPU 인스턴싱은 그리기 제출 방식이며, 시뮬레이션이 GPU로 이동했다는 의미가 아니다.

| 단계 | 역할 | 주요 코드 |
| --- | --- | --- |
| Emitter runtime | 활성 파티클·stride·TypeData 유지 | ParticleEmitterInstances |
| SceneProxy | 파티클 월드 변환·메시 section·재질을 조합 | ParticleSystemSceneProxy |
| Render packet | 개별 Model 또는 인스턴스 span 전달 | RenderPacket |
| Renderer / shader | 인스턴스 버퍼 업로드·Draw·변환 복원 | Renderer, MeshParticleInstancing |

[개별 렌더에서 인스턴싱으로 확장한 커밋](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/commit/c2326693f3017cd2337a8c549e016e31e78b5d30)

## 모든 파티클을 한 번에 묶지 않은 이유

```mermaid
flowchart TD
    S["메시의 section·재질"] --> C{"인스턴싱 옵션 + Opaque?"}
    C -->|예| I["공유 메시·인스턴스 배열"]
    C -->|아니오| P["파티클별 packet·거리"]
    I --> D["인스턴싱 Draw"]
    P --> O["뷰의 뒤에서 앞으로 정렬"]
    O --> E["개별 Draw"]
```

조건은 section별로 판단한다. 같은 메시에서도 불투명 section은 묶고 투명 section은 개별 패킷으로 남을 수 있다. 이 덕분에 투명 파티클이 다른 투명 요소와 함께 뷰 거리 순서에 참여한다.

개별 패킷은 파티클 변환을 Queue에 보관하고, 메시 중심을 월드로 옮긴 뒤 카메라와의 거리 제곱을 정렬 키에 사용한다. 인스턴싱 경로는 변환의 세 열과 색상을 인스턴스 데이터로 모으고 셰이더에서 행렬을 복원한다.

인스턴스별 크기가 다르면 노멀의 변환도 단순 회전과 구분해야 한다. 셰이더는 3×3 선형 부분의 여인수·determinant를 이용하는 노멀 변환을 제공하며 특이 변환에 대한 대체값도 둔다.

## 비교할 비용

N개 파티클·S개 불투명 section이라는 단순 조건에서는 개별 제출이 대략 N×S, 인스턴싱 제출은 S 형태가 될 수 있다. 이는 구조를 설명하는 예시이며 실제 프레임의 모든 패스·배치·투명 section을 포함한 측정 수치가 아니다.

인스턴싱 후에도 CPU 시뮬레이션과 인스턴스 생성·업로드, GPU 정점 처리 비용은 남는다. 성과를 평가할 때는 같은 메시·재질·개수·장면에서 실제 Draw 수와 CPU/GPU 시간을 각각 측정해야 한다.

## 크래시 순간에 덤프를 남기는 방식

크래시 처리기 안에서 스레드를 만들거나 많은 메모리를 할당하는 일을 줄이기 위해 초기화 때 덤프 스레드·이벤트를 만든다. 처리기는 원래 예외 스레드 ID와 예외 포인터를 공유하고 이벤트로 요청한다.

덤프 스레드가 MiniDumpWriteDump를 수행하는 동안 원래 예외 처리 프레임은 대기한다. 그래야 EXCEPTION_POINTERS가 참조하는 메모리가 유지된다. InterlockedCompareExchange로 중복 덤프 요청을 막고 덤프 스레드 자체의 실패에서는 자기 자신을 기다리지 않는다.

근거: [덤프 전용 스레드로 이동](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/commit/375b11072d70e87844cff781b91510fc093c3bc0).

## EXE·PDB·소스의 대응

| 자료 | 역할 |
| --- | --- |
| DMP | 예외·스레드·메모리 등 크래시 당시 상태 |
| 빌드에 맞는 EXE/DLL | 코드 이미지와 모듈 정보 |
| 정확히 일치하는 PDB | 주소를 심볼·소스 위치에 연결 |
| 빌드 당시 소스 | 해당 위치의 실제 코드 확인 |

PDB가 존재하는 것과 크래시 모듈에 정확히 맞는 것은 다르다. 이름이 같은 PDB를 임의로 연결하는 방식으로 해결하지 않는다.

최종 소스 인덱싱은 **소스 사본 기반**이다. 빌드 소스를 PDB 체크섬과 대조하고, 내용 해시별로 사본을 보관해 srcsrv에 경로를 기록한다. 중간 Git 조회 방식은 [복원 커밋](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/commit/5cf9d51af691d68d258425569e15d8ad4f821bba)에서 되돌렸다. [최종 원본 설명](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/65017d6d3a605102fd26e235b3d7a3fab3cd1282/Scripts/SourceIndexing.md)을 기준으로 읽는다.

## 언리얼 비교와 검증 한계

UE4.27 Cascade Mesh TypeData는 스프라이트 대신 StaticMesh 인스턴스를 사용하는 타입이다. 본 구현도 공통 파티클 데이터와 메시 출력 방식을 분리하지만, 실제 배치 조건·투명 정렬·버퍼 생성은 자체 DX11 경로다.

[Epic: Mesh Type Data](https://dev.epicgames.com/documentation/unreal-engine/mesh-type-data?application_version=4.27)

미니덤프·심볼 기능은 별개의 디버깅 도구 작업이다. 이번 정리에서는 실제 크래시 생성·덤프 열기·네트워크 심볼 조회·렌더 성능을 재검증하지 않았다.
