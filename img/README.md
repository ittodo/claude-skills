# img - Gemini 이미지 생성 스킬

Gemini API를 사용하여 Claude Code에서 이미지를 생성/편집하는 스킬셋.

[Nano-Banana-MCP](https://github.com/ConechoAI/Nano-Banana-MCP)의 standalone port.

## 커맨드

| 커맨드 | 설명 |
|--------|------|
| `/img:generate` | 텍스트 프롬프트로 이미지 생성 |
| `/img:edit` | 기존 이미지 편집 |
| `/img:continue` | 최근 이미지 계속 편집 |
| `/img:status` | API 키 상태 및 최근 이미지 확인 |
| `/img:transparent` | 투명 배경 PNG 생성 (Two-Pass Alpha Extraction) |

## 의존성

- **curl** (Windows 내장)
- **PowerShell** 5.1+
- **Python 3** + `Pillow` + `numpy` (transparent 커맨드에만 필요)

```bash
pip install Pillow numpy
```

## 설정

프로젝트 루트(또는 스크립트 상위 디렉토리)에 `.env` 파일을 생성합니다:

```env
GEMINI_API_KEY=your-api-key-here
GEMINI_MODEL=gemini-2.5-flash-image
GEMINI_IMAGE_SIZE=1K
GEMINI_ASPECT_RATIO=1:1
NANO_BANANA_OUTPUT=./
```

| 변수 | 설명 | 기본값 |
|------|------|--------|
| `GEMINI_API_KEY` | Google AI Studio API 키 (필수) | - |
| `GEMINI_MODEL` | 사용할 모델 | `gemini-2.5-flash-image` |
| `GEMINI_IMAGE_SIZE` | 이미지 크기 (1K/2K/4K) | API 기본값 |
| `GEMINI_ASPECT_RATIO` | 이미지 비율 | API 기본값 |
| `NANO_BANANA_OUTPUT` | 출력 경로 | `%APPDATA%\nano-banana` |

### 모델 선택

| 모델 | 특징 |
|------|------|
| `gemini-2.5-flash-image` | 빠르고 저렴 |
| `gemini-3-pro-image-preview` | 최고 품질, 텍스트 렌더링 우수 |

## .env 탐색 로직

PowerShell 스크립트는 `$PSScriptRoot`에서 시작하여 상위 디렉토리를 순회하며 `.env` 파일을 찾습니다. 프로젝트 루트에 `.env`를 배치하면 자동으로 인식됩니다.

## 라이선스

MIT License. 원본: [Nano-Banana-MCP](https://github.com/ConechoAI/Nano-Banana-MCP) by ConechoAI.
