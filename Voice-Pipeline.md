# Voice Pipeline

JARVIS provides fully local voice interaction — speech-to-text, LLM processing, and text-to-speech — all running on Apple Silicon without cloud APIs.

## Voice State Machine

```mermaid
stateDiagram-v2
    [*] --> DORMANT
    DORMANT --> LISTENING: Start recording
    LISTENING --> PROCESSING: Audio captured
    PROCESSING --> SPEAKING: Response generated
    SPEAKING --> DORMANT: Playback complete
    SPEAKING --> LISTENING: Live loop continues
    PROCESSING --> DORMANT: Error / No response
```

## Three Voice Modes

| Mode | CLI Flag | Behavior | Use Case |
|------|----------|----------|----------|
| **File** | `--voice-file=<path>` | Process a pre-recorded audio file | Batch processing, testing |
| **PTT Once** | `--voice-ptt` | Record → transcribe → respond → exit | Quick single question |
| **Live Loop** | Menu bar live loop | Continuous conversation cycle | Hands-free assistant |

### File Mode

Process a pre-recorded audio file and optionally generate TTS output:

```bash
# Transcribe and answer
python -m jarvis --voice-file=question.wav

# Transcribe, answer, and speak
python -m jarvis --voice-file=question.wav --voice-output=answer.wav
```

### Push-to-Talk Once

Record from the microphone for a set duration, then process:

```bash
# Record for 8 seconds (default), then answer
python -m jarvis --voice-ptt

# Custom duration
JARVIS_PTT_SECONDS=15 python -m jarvis --voice-ptt

# Specific microphone
python -m jarvis --voice-ptt --voice-device="External Microphone"
```

### Live Loop (Menu Bar)

Continuous voice conversation through the macOS menu bar app:
1. Click the microphone button in the menu bar
2. Speak your question
3. JARVIS responds with audio
4. Loop continues until stopped

## Components

### STT: whisper.cpp

| Property | Value |
|----------|-------|
| Engine | whisper.cpp |
| Acceleration | Metal (Apple Silicon native) |
| Model | Configurable via `JARVIS_STT_MODEL` |
| Input | WAV audio (via afrecord) |
| Output | Transcribed text |

### TTS: Qwen3-TTS

| Property | Value |
|----------|-------|
| Engine | Qwen3-TTS |
| Voice | Configurable via `JARVIS_TTS_VOICE` (default: "Sora") |
| Language | Korean + English |
| Output | WAV audio |

### Audio Recording: afrecord

JARVIS uses macOS's built-in `afrecord` command for microphone capture:

- **TCC Permission**: Requires macOS microphone access (prompted on first use)
- **Device selection**: Specific microphone via `--voice-device` or `JARVIS_PTT_DEVICE`
- **Permission preflight**: Checks TCC permission before attempting to record

## Memory Management

Voice models follow the **sequential loading strategy**:

```
[Record Audio]
    ↓
[Load whisper.cpp] → Transcribe → [Unload whisper.cpp]
    ↓
[Query through Orchestrator pipeline - LLM loaded/unloaded here]
    ↓
[Load Qwen3-TTS] → Synthesize → [Unload Qwen3-TTS]
    ↓
[Play Audio]
```

Each model is loaded only when needed and unloaded immediately after — peak memory usage is limited to one model at a time.

## Configuration

| Setting | Environment Variable | Default |
|---------|---------------------|---------|
| STT model | `JARVIS_STT_MODEL` | Built-in whisper model |
| TTS voice | `JARVIS_TTS_VOICE` | `Sora` |
| Recording duration | `JARVIS_PTT_SECONDS` | `8` seconds |
| Mic device | `JARVIS_PTT_DEVICE` | System default |

## Known Limitations (Beta 1)

- **File input and PTT once** are fully functional
- **Live loop** is implemented in the menu bar but needs polish
- **Mic device selection** not yet exposed in menu bar UI
- **Voice activity detection (VAD)** — Silero VAD is planned but not yet integrated into the live loop
- **Animated feedback** (waveform visualization) is deferred

## Related Pages

- [[Menu Bar App]] — Voice integration in the SwiftUI menu bar
- [[Security Model]] — Microphone TCC permissions
- [[Getting Started]] — Quick start with voice modes

---

## :kr: 한국어

# 음성 파이프라인

JARVIS는 완전 로컬 음성 인터랙션을 제공합니다 — STT, LLM 처리, TTS 모두 Apple Silicon에서 실행됩니다.

### 음성 상태 머신

```
대기(DORMANT) → 청취(LISTENING) → 처리(PROCESSING) → 발화(SPEAKING) → 대기
```

### 세 가지 음성 모드

| 모드 | 명령 | 동작 |
|------|------|------|
| 파일 | `--voice-file=<경로>` | 녹음된 오디오 파일 처리 |
| PTT 1회 | `--voice-ptt` | 한 번 녹음 → 전사 → 응답 → 종료 |
| 라이브 루프 | 메뉴바 앱 | 연속 대화 사이클 |

### 메모리 관리

음성 모델은 **순차 로딩** 전략을 따릅니다:
1. whisper.cpp 로드 → 전사 → 언로드
2. LLM 로드 → 생성 → 언로드
3. Qwen3-TTS 로드 → 합성 → 언로드

각 모델은 필요할 때만 로드하고 즉시 언로드 — 피크 메모리는 한 모델 분량으로 제한됩니다.

### 알려진 제한 (Beta 1)

- 파일 입력과 PTT 1회는 완전 동작
- 라이브 루프는 메뉴바에 구현되었으나 폴리시 필요
- 마이크 장치 선택이 UI에 미노출
