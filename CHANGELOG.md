# Changelog

## 0.1.0 (2026-02-08)

### Added
- **img** skill set: Gemini API 기반 이미지 생성/편집/투명배경 추출
  - `/img:generate` - 텍스트 프롬프트로 이미지 생성
  - `/img:edit` - 기존 이미지 편집
  - `/img:continue` - 최근 이미지 계속 편집
  - `/img:status` - API 키 상태 확인
  - `/img:transparent` - 투명 배경 PNG 생성 (Two-Pass Alpha Extraction)
- **ue** skill set: UE5 에디터 Python 원격 제어
  - `/ue:actor` - 액터 조작
  - `/ue:blueprint` - Blueprint 생성/수정
  - `/ue:function` - Blueprint 함수 관리
  - `/ue:graph` - Blueprint 그래프 노드 조작
  - `/ue:material` - 머티리얼 작업
  - `/ue:pie` - PIE 모드 제어
  - `/ue:spawn` - 물리 액터 스폰
  - `/ue:structure` - 구조물 생성
  - `/ue:variable` - Blueprint 변수 관리
