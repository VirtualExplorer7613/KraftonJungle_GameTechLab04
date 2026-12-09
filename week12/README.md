[전체 목차](../README.md) · [← 11주차](../week11/README.md) · [13주차 →](../week13/README.md)

# 12주차 · Mesh Emitter·미니덤프·심볼 관리

메시 파티클 렌더링과 GPU 인스턴싱을 추가하고 크래시 분석에 필요한 덤프·심볼·소스 연결을 구성했다.

**핵심 주제:** Mesh Particles · Instanced Draw · Transparency · MiniDump · PDB

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [Seokwon-Park/Techlab4_Week12_Team8](https://github.com/Seokwon-Park/Techlab4_Week12_Team8) | 공개 | [65017d6](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/tree/65017d6d3a605102fd26e235b3d7a3fab3cd1282) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 메시 파티클 렌더 경로

ParticleSystemSceneProxy에서 파티클별 위치·회전·크기로 월드 행렬을 만들고 메시 section·재질에 맞는 render packet을 만든다. Local Space 여부에 따라 emitter 변환을 적용하고 기존 렌더 패스와 셰이더로 메시를 출력한다.

### 2. 불투명 인스턴싱과 투명 개별 렌더

옵션이 켜지고 section 재질이 StaticMesh_Opaque일 때만 공용 메시·인스턴스 버퍼로 묶는다. 투명 section은 파티클별 패킷과 거리 값을 남겨 뷰의 뒤→앞 정렬에 참여시킨다. CPU 시뮬레이션 결과를 GPU 인스턴싱으로 그리는 구조이며 GPU 파티클 시뮬레이션으로 분류하지 않는다.

### 3. 크래시 경로의 덤프 생성

미처리 예외·CRT 비정상 종료를 덤프 생성에 연결했다. 프로그램 시작 때 덤프 전용 스레드와 이벤트를 준비해 크래시 순간의 스레드 생성·동적 할당을 줄인다. 원래 예외 스레드 ID와 EXCEPTION_POINTERS를 전달하고 완료를 기다려 예외 프레임의 수명을 유지한다.

### 4. 빌드 심볼과 소스 사본 인덱싱

EXE·PDB를 심볼 저장소에 게시하고 공유 경로 실패 시 로컬 저장소로 대체한다. 중간에 Git 원격·커밋·경로 조회를 도입했지만 Source folder 방식으로 복원한 후속 커밋이 있다. 최종 문서는 PDB 체크섬과 일치하는 빌드 소스를 내용 해시별 사본으로 보관하고 srcsrv에 경로를 기록하는 방식을 설명한다.

[구현 원리·도식·검증 관점 상세 보기](../docs/mesh-particles-and-crash.md)

## 근거 커밋과 코드

- [Feat: Mesh Emitter GPU 인스턴싱 및 개별 렌더링 전환 옵션 추가](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/commit/c2326693f3017cd2337a8c549e016e31e78b5d30) · `c232669`
- [fix: 덤프 작성을 사전 생성한 별도 스레드로 이동](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/commit/375b11072d70e87844cff781b91510fc093c3bc0) · `375b110`
- [feat: Git 커밋 기반 소스 인덱싱 및 디버깅 시 소스 조회 구현](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/commit/bc327a1e6b2358da50e13812f5e196724d4e0b17) · `bc327a1`
- [fix: Source folder 방식 복원](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/commit/5cf9d51af691d68d258425569e15d8ad4f821bba) · `5cf9d51`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [Resources/Shader/DecalShader.hlsl](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Resources/Shader/DecalShader.hlsl)
- [Resources/Shader/MeshParticleInstancing.hlsli](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Resources/Shader/MeshParticleInstancing.hlsli)
- [Resources/Shader/StaticMeshGBufferShader.hlsl](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Resources/Shader/StaticMeshGBufferShader.hlsl)
- [Resources/Shader/UberLit.hlsl](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Resources/Shader/UberLit.hlsl)
- [Source/Runtime/Engine/ParticleSystemSceneProxy.cpp](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Source/Runtime/Engine/ParticleSystemSceneProxy.cpp)
- [Source/Runtime/Particles/ParticleEmitterInstances.cpp](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Source/Runtime/Particles/ParticleEmitterInstances.cpp)
- [Source/Runtime/Particles/ParticleHelper.h](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Source/Runtime/Particles/ParticleHelper.h)
- [Source/Runtime/Particles/TypeData/ParticleModuleTypeDataMesh.h](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Source/Runtime/Particles/TypeData/ParticleModuleTypeDataMesh.h)
- [Source/Runtime/Render/MeshPassProcessor.cpp](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Source/Runtime/Render/MeshPassProcessor.cpp)
- [Source/Runtime/Render/MeshPassProcessor.h](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Source/Runtime/Render/MeshPassProcessor.h)
- [Source/Runtime/Render/RenderCommand.cpp](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Source/Runtime/Render/RenderCommand.cpp)
- [Source/Runtime/Render/RenderCommand.h](https://github.com/Seokwon-Park/Techlab4_Week12_Team8/blob/c2326693f3017cd2337a8c549e016e31e78b5d30/Source/Runtime/Render/RenderCommand.h)

## 언리얼과 비교

언리얼 Cascade의 Mesh TypeData는 스프라이트 대신 StaticMesh 인스턴스를 사용하는 이미터를 정의한다. 같은 타입 분리 개념을 자체 렌더러에 적용했지만, 인스턴싱 조건·투명 정렬·버퍼 업로드는 본 엔진 코드로 설명한다. 비교 대상은 UE4.27 Cascade이며 Niagara와 혼용하지 않는다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/unreal-engine/mesh-type-data?application_version=4.27)

## 검증 범위와 읽을 때의 주의점

원본 README의 ‘내가 맡은 부분’은 저장소 문서 작성자의 역할이다. 이 문서의 개인 기여는 VirtualExplorer7613 커밋으로 별도 판정했다. 팀 파티클 런타임·리본·빔·에디터 전체를 개인 기여로 포함하지 않는다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
