# Menu Bar App

JARVIS includes a native macOS menu bar application built with SwiftUI that provides quick access to queries, voice interaction, and system health — all without opening a terminal.

## Architecture

```mermaid
flowchart LR
    subgraph SwiftUI
        A[Menu Bar Icon] --> B[Query Input]
        A --> C[Voice Button]
        A --> D[Health Status]
        A --> E[Approval Panel]
    end

    subgraph Python
        F[menu_bridge.py] --> G[RuntimeContext]
        G --> H[Orchestrator]
        G --> I[Voice Session]
        G --> J[Health Checks]
    end

    B --> |"subprocess call"| F
    C --> |"subprocess call"| F
    D --> |"subprocess call"| F
    F --> |"JSON stdout"| B
```

### One-Shot Subprocess Model

The menu bar app communicates with Python through **one-shot subprocess calls** — each interaction spawns a new Python process, sends input, and reads JSON output. This is simpler and more reliable than a long-running daemon:

- **No connection management** — no sockets, no reconnection logic
- **Clean state** — each request starts fresh
- **Crash isolation** — a Python crash doesn't take down the menu bar

## JSON Bridge Protocol

### Request (CLI arguments)

```bash
python -m jarvis.cli.menu_bridge ask --query "검색어" --model "qwen3:14b"
```

### Response Envelope

All responses are wrapped in a `CommandEnvelope`:

```json
{
  "kind": "queryResult",
  "queryResult": {
    "query": "보고서의 핵심 결론은?",
    "response": "보고서의 핵심 결론은...",
    "hasEvidence": true,
    "citations": [
      {
        "label": "[1]",
        "sourcePath": "knowledge_base/report.pdf",
        "sourceType": "PDF",
        "quote": "핵심 결론은...",
        "state": "VALID",
        "relevanceScore": 0.95
      }
    ],
    "status": {
      "mode": "NORMAL",
      "safeMode": false,
      "degradedMode": false,
      "generationBlocked": false,
      "writeBlocked": false,
      "rebuildIndexRequired": false
    }
  }
}
```

### Response Types

| Kind | Struct | When |
|------|--------|------|
| `queryResult` | `MenuResponse` | Text query answered |
| `exportResult` | `ExportResponse` | Draft export completed |
| `transcriptionResult` | `TranscriptionResponse` | Voice transcription only |
| `healthResult` | `HealthResponse` | Health check response |
| `error` | `String` | Error occurred |

## Swift Models

Six Codable structs handle JSON serialization:

| Struct | Key Fields |
|--------|-----------|
| `MenuCitation` | label, sourcePath, sourceType, quote, state, relevanceScore |
| `MenuStatus` | mode, safeMode, degradedMode, generationBlocked, writeBlocked |
| `MenuResponse` | query, response, hasEvidence, citations, status |
| `ExportResponse` | destination, approved, success, errorMessage |
| `TranscriptionResponse` | transcript |
| `HealthResponse` | healthy, message, checks, details, chunkCount, statusLevel |

## Features

### Text Query
Type a question in the menu bar → Python processes through the full orchestrator pipeline → response with citations displayed inline.

### Voice Interaction
- **PTT Once**: Click mic button → record → transcribe → answer
- **Live Loop**: Continuous voice conversation through the menu bar

### Health Status
Real-time system health display:
- 11 health checks (4 core + 5 runtime + 2 bridge-layer)
- Memory, swap, thermal, battery status
- Chunk count, vector index status
- Governor mode indicator

### Approval Panel
When a tool requests write access (e.g., `draft_export`), an approval dialog appears in the menu bar UI before execution.

## RuntimeContext

The `RuntimeContext` class provides a **shared factory** that works for both CLI and menu bar modes:

```python
# Both CLI and menu bar use the same RuntimeContext
ctx = RuntimeContext(config)
orchestrator = ctx.orchestrator
health = ctx.health_checker
```

This ensures consistent behavior regardless of the interface.

## Build & Run

1. **Open in Xcode**: `macos/JarvisMenuBar/` (open `Package.swift`)
2. **Set signing team**: Xcode → Target → Signing & Capabilities
3. **Build & Run**: ⌘R
4. **Menu bar icon appears**: Click to interact

### Requirements
- Xcode 15+ with Swift 5.9+
- macOS Tahoe (26.x) or later
- Python JARVIS must be installed (the menu bar calls `python -m jarvis`)

## Related Pages

- [[Voice Pipeline]] — Voice mode details
- [[Architecture Overview]] — How the menu bar fits in the system
- [[Security Model]] — Approval gate for writes

---

## :kr: 한국어

# 메뉴바 앱

JARVIS는 SwiftUI로 만든 네이티브 macOS 메뉴바 앱을 포함합니다. 터미널 없이 쿼리, 음성, 시스템 상태에 빠르게 접근할 수 있습니다.

### 아키텍처

메뉴바 앱은 Python과 **원샷 서브프로세스 호출**로 통신합니다. 각 인터랙션마다 새 Python 프로세스를 생성하고, JSON 출력을 읽습니다.

- **연결 관리 불필요** — 소켓, 재연결 로직 없음
- **깨끗한 상태** — 매 요청이 새로 시작
- **충돌 격리** — Python 충돌이 메뉴바에 영향 없음

### JSON 브리지 프로토콜

모든 응답은 `CommandEnvelope`로 감싸집니다. `kind` 필드로 응답 유형을 구분하고, 각 유형별 데이터가 포함됩니다.

### 기능

- **텍스트 쿼리**: 메뉴바에서 질문 입력 → 출처와 함께 답변
- **음성**: PTT 1회 + 라이브 루프
- **헬스 상태**: 메모리, 스왑, 발열, 배터리, 청크 수, 벡터 인덱스 상태
- **승인 패널**: 쓰기 도구 요청 시 승인 다이얼로그

### 빌드 방법

1. Xcode에서 `macos/JarvisMenuBar/` 열기
2. 서명 팀 설정
3. ⌘R로 빌드 및 실행
