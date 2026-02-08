# claude-skills

Claude Code용 재사용 가능한 슬래시 커맨드 스킬 모음.

## 스킬 목록

| 스킬 | 설명 | 의존성 |
|------|------|--------|
| [img](img/) | Gemini API 이미지 생성/편집/투명배경 | curl, PowerShell, Python+Pillow+numpy |
| [ue](ue/) | UE5 에디터 Python 원격 제어 | Unreal Engine 5, Python |

## 설치

원하는 스킬 폴더의 `.claude/commands/` 디렉토리를 프로젝트의 `.claude/commands/`에 복사(또는 심볼릭 링크)합니다.

### img 스킬

```powershell
# 방법 1: 심볼릭 링크 (권장)
New-Item -ItemType Junction -Path ".claude\commands\img" -Target "D:\Rust\claude-skills\img\.claude\commands\img"

# 방법 2: 파일 복사
Copy-Item -Recurse "D:\Rust\claude-skills\img\.claude\commands\img" ".claude\commands\img"
```

프로젝트 루트에 `.env` 파일을 생성합니다:

```env
GEMINI_API_KEY=your-api-key-here
GEMINI_MODEL=gemini-2.5-flash-image
```

`.env.example`을 참조하세요.

### ue 스킬

```powershell
# 방법 1: 심볼릭 링크 (권장)
New-Item -ItemType Junction -Path ".claude\commands\ue" -Target "D:\Rust\claude-skills\ue\.claude\commands\ue"

# 방법 2: 파일 복사
Copy-Item -Recurse "D:\Rust\claude-skills\ue\.claude\commands\ue" ".claude\commands\ue"
```

UE5 프로젝트의 `Content/Python/`에 서버 및 스킬 파일을 복사합니다:

```powershell
Copy-Item "D:\Rust\claude-skills\ue\server\init_unreal.py" "Content\Python\"
Copy-Item -Recurse "D:\Rust\claude-skills\ue\skills" "Content\Python\skills"
```

## 라이선스

MIT License. img 스킬은 [Nano-Banana-MCP](https://github.com/ConechoAI/Nano-Banana-MCP)의 standalone port입니다.
