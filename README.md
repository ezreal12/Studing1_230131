# Studing1_230131

Unreal Engine 5.1 기반 Blueprint 프로젝트입니다. `Barbarian` 캐릭터 에셋과 Blueprint, Enhanced Input 에셋을 포함합니다.

Last updated: 2026-12-20

## 주요 구성

- **엔진 버전**: Unreal Engine 5.1 (`Studing1_230131.uproject`의 `EngineAssociation: "5.1"`)
- **프로젝트 유형**: C++ 소스 폴더(`Source/`) 없이 `Content/`의 Blueprint 및 에셋으로 구성된 Blueprint 프로젝트
- **캐릭터 에셋 (`Content/Barbarian/`)**: `SK_CharM_Barbarous` 메시·스켈레톤, `M_Char_Barbrous` 머티리얼, 텍스처(D/N/MetalMask), 달리기·걷기·대기 애니메이션, 발걸음 사운드
- **Blueprint (`Content/BP/`)**: `BP_Barbarian`, `BP_Barbarian1`, `BP_GM`, `BP/Anim/BP_Anim`
- **입력 (`Content/Input/`)**: Enhanced Input 에셋 `IA_Input`, `IA_Jump`, `IA_Look`, `IA_Move`
- **맵**: `Content/NewMap.umap`
- **프로젝트 플러그인**: `ModelingToolsEditorMode` (Editor 전용, `Studing1_230131.uproject`에서 활성화)
- **렌더링 설정 (`Config/DefaultEngine.ini`)**: DirectX 12(Shader Model 6), Lumen Dynamic Global Illumination 및 Reflection, Virtual Shadow Maps, Desktop 타깃

## 사용법

1. Unreal Engine 5.1이 설치된 환경에서 저장소를 clone합니다. `Content/*`가 Git LFS로 추적되므로 Git LFS가 필요합니다.
   ```powershell
   git lfs install
   git clone <repo-url>
   ```
2. `Studing1_230131.uproject`를 Unreal Engine 5.1 에디터에서 엽니다.
3. 에디터에서 `Content/NewMap` 또는 `Content/BP`의 Blueprint를 열어 확인합니다.

> `Config/DefaultEngine.ini`의 `GameDefaultMap`은 `/Engine/Maps/Templates/OpenWorld`로 설정되어 있습니다.

## 저장소 구조

```
Studing1_230131.uproject    # UE 5.1 프로젝트 파일
Config/
  DefaultEngine.ini         # 렌더링·맵·그래픽스 설정
  DefaultGame.ini           # 프로젝트 설정
  DefaultInput.ini          # Enhanced Input 기본 클래스 설정
  DefaultEditor.ini
Content/
  NewMap.umap
  Barbarian/
    Animations/             # Anim_Sword_Idle, Sword_Run_Forward, Sword_Walk_Foward 등
    Materials/              # M_Char_Barbrous
    Meshes/                 # SK_CharM_Barbarous, SK_Mannequin_Skeleton, PA_Mannequin_Physics
    Sounds/                 # A_Character_Step01~05
    Textures/               # T_CharM_Barbarous_D/N/MetalMask
  BP/
    BP_Barbarian, BP_Barbarian1, BP_GM
    Anim/BP_Anim
  Input/                    # IA_Input, IA_Jump, IA_Look, IA_Move
.gitattributes              # Content/* Git LFS 설정
.gitignore
```

## 요구사항 및 주의사항

- Unreal Engine 5.1 기준 프로젝트입니다(`EngineAssociation: "5.1"`).
- `Content/*` 바이너리 에셋은 Git LFS로 추적됩니다(`.gitattributes`). clone 전 `git lfs install`이 필요합니다.
- C++ 모듈이 없으므로 별도의 컴파일 없이 에디터에서 열 수 있습니다.
- `Config/DefaultEngine.ini`에 Android File Server 관련 `SecurityToken` 값이 포함되어 있습니다. 공개 저장소이므로 이 값을 그대로 재사용하지 마세요.
