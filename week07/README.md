[전체 목차](../README.md) · [← 6주차](../week06/README.md) · [8주차 →](../week08/README.md)

# 7주차 · 노멀 매핑 · 에셋부터 셰이더까지

MTL의 노멀 텍스처를 읽고 탄젠트를 계산해 픽셀 라이팅에 반영하는 전체 경로를 연결했다.

**핵심 주제:** TBN · Tangent Sign · Normal Strength · Shader Resource Binding

## 원본과 기준 버전

| 저장소 | 공개 범위 | 참조 버전 |
| --- | --- | --- |
| [VirtualExplorer7613/Techlab4_Week07_Team2](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2) | 공개 | [c4bc5f0](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/tree/c4bc5f077aef3a8e1bcf3b43c1045b4136a6e0e4) |

분석 기준일은 **2026-12-09**, 개인 기여 기준 계정은 **VirtualExplorer7613 · 이재용(JaeyongLEE)**이다. 팀 공동 결과물과 개인 변경을 구분한다.

## 개인 기여

### 1. 임포트와 탄젠트 생성

OBJ/MTL importer에서 map_Bump·bump·norm 및 -bm 강도를 읽고 재질 슬롯에 전달했다. 삼각형 위치·UV 차이로 T/B를 계산해 공유 정점에 누적한다. 퇴화 UV·삼각형은 제외하고 정점 노멀에 대해 탄젠트를 직교화한 뒤 handedness를 tangent.w에 저장한다.

### 2. 탄젠트 공간 노멀의 월드 변환

버텍스 셰이더가 노멀의 역전치 변환과 탄젠트의 월드 변환을 수행한다. 픽셀 셰이더에서 T를 다시 직교화하고 B=sign·cross(N,T)로 기저를 만든다. RGB를 [-1,1]로 복원해 xy 강도를 적용한 후 TBN 조합으로 월드 노멀을 얻는다. 음수 스케일에 의한 determinant 부호도 반영한다.

### 3. 재질 편집과 레지스터 충돌 수정

노멀 텍스처와 강도 값을 재질·Details Panel·렌더 상수에 연결했다. 초기 t1 바인딩이 다른 리소스와 겹치는 문제를 t3로 변경하고 CPU 측 바인딩도 맞췄다. 텍스처를 추가하는 작업이 임포트·버텍스 포맷·상수·셰이더 슬롯까지 연결되어야 함을 보여준다.

## 근거 커밋과 코드

- [feat: Normal Mapping 구현](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/commit/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa) · `70f135b`
- [fix: Shader Register 중복 수정](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/commit/284f755d8ecf22b6a9233a3ac16dd93f83279849) · `284f755`
- [update: Detail Panel에 Normal Strength 추가](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/commit/15ff175247ffbd0b845abfc218b09419d5735132) · `15ff175`

주요 코드 진입점은 해당 변경 당시 경로로 연결한다. 후속 이동·이름 변경이 있어도 커밋 링크에서는 원래 위치를 확인할 수 있다.

- [Resources/Shader/UberLit.hlsl](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Resources/Shader/UberLit.hlsl)
- [Source/Editor/Details/DetailsPanel.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Editor/Details/DetailsPanel.cpp)
- [Source/Runtime/Asset/AssetManager.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Runtime/Asset/AssetManager.cpp)
- [Source/Runtime/Asset/ObjImporter/ObjImporter.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Runtime/Asset/ObjImporter/ObjImporter.cpp)
- [Source/Runtime/Asset/ObjImporter/ObjInfo.h](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Runtime/Asset/ObjImporter/ObjInfo.h)
- [Source/Runtime/Asset/ObjImporter/StaticMeshBake.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Runtime/Asset/ObjImporter/StaticMeshBake.cpp)
- [Source/Runtime/Render/Material.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Runtime/Render/Material.cpp)
- [Source/Runtime/Render/Material.h](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Runtime/Render/Material.h)
- [Source/Runtime/Render/RenderCommand.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Runtime/Render/RenderCommand.cpp)
- [Source/Runtime/Render/Renderer.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Runtime/Render/Renderer.cpp)
- [Source/Runtime/Render/StaticMeshData.cpp](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Runtime/Render/StaticMeshData.cpp)
- [Source/Runtime/Render/StaticMeshData.h](https://github.com/VirtualExplorer7613/Techlab4_Week07_Team2/blob/70f135b71786fbf6f44ccd71cd47ddfebbdda1aa/Source/Runtime/Render/StaticMeshData.h)

## 언리얼과 비교

언리얼 Material의 Normal 입력도 정점을 늘리지 않고 픽셀별 표면 방향을 바꿔 디테일을 만든다. 본 구현은 자체 MTL 파싱·고정 셰이더 분기에 TBN 처리를 직접 연결한 것으로, 언리얼 Material 컴파일 파이프라인과는 다르다.

- [Epic 공식 참고 문서](https://dev.epicgames.com/documentation/unreal-engine/material-inputs-in-unreal-engine?lang=en-US)

## 검증 범위와 읽을 때의 주의점

대표 셰이더에서는 Unlit·Gouraud 분기에서 노멀 맵 픽셀 계산을 적용하지 않는다. 모든 라이팅 모드에서 같은 효과를 낸다고 설명하지 않는다.

이번 정리는 원본 문서·선별 커밋·코드의 **정적 분석**이다. 엔진 빌드·플레이·성능·청취 결과를 새로 측정한 보고서는 아니다. [기여 판정과 검증 기준](../docs/methodology.md)을 참고한다.
