# API Reference

JARVIS exposes a FastAPI backend at `http://localhost:8000` and a WebSocket endpoint for streaming.

## HTTP Endpoints

### Core Q&A

#### `POST /api/ask`
Standard text query with RAG.

**Body:**
```json
{ "text": "다이어트 식단표에서 3일차 저녁 메뉴 알려줘", "session_id": "uuid-xyz" }
```

**Response:** `AskResponse { response, answer, guide }`
- `response.citations`: `Citation[]` with source_path, relevance_score, quote, heading_path
- `response.has_evidence`: boolean
- `answer.text`: the generated answer
- `answer.kind`: `'retrieval_result' | 'utility_result' | 'action_result' | 'live_data_result' | 'capability_gap'`
- `guide.artifacts`: documents to surface in UI
- `guide.presentation`: structured layout hint
- `guide.clarification_prompt`: question to ask user if underspecified

#### `POST /api/ask/vision`
Multimodal Q&A with image (Gemma 4 E4B).

**Body (multipart/form-data):**
- `text`: string (question)
- `image`: File (PNG/JPG/GIF/WebP/BMP, <20MB)
- `model`: string (optional, default `"gemma4:e4b"`)

**Response:**
```json
{ "answer": "...", "model_id": "mlx-community/gemma-4-E4B-it-4bit", "elapsed_ms": 7399 }
```

#### `POST /api/normalize`
Normalize Korean query text (punctuation, spacing, identifier restoration).

**Body:** `{ "text": "..." }`
**Response:** `{ "normalized_query": "..." }`

### Runtime & Health

#### `GET /api/health`
Service health check with subsystem status.

**Response:** `{ health: { healthy, message, checks: {...}, details: {...}, chunk_count, knowledge_base_path } }`

#### `GET /api/runtime-state`
Current LLM runtime info (which model loaded, tier, memory state).

### File & Directory

#### `GET /api/browse?path=<relative_path>`
List directory contents within knowledge_base.

**Response:**
```json
{
  "path": "coding",
  "entries": [
    { "name": "pipeline.py", "path": "coding/pipeline.py", "type": "file", "extension": ".py", "size": 2048 },
    { "name": "utils", "path": "coding/utils", "type": "directory" }
  ]
}
```

**Security:** path traversal blocked (403 if outside knowledge_base), hidden files filtered.

#### `GET /api/file?path=<relative_path>`
Fetch file content. Text files are decoded; binary served as FileResponse.

**Custom headers on text responses:**
- `X-Detected-Encoding`: utf-8 / utf-8-sig / cp949 / euc-kr / utf-16 / latin-1
- `X-File-Size`: bytes
- `Access-Control-Expose-Headers: X-Detected-Encoding, X-File-Size`

#### `GET /api/file/extracted?path=<path>&limit=<n>`
Return indexed text chunks for binary documents (HWP, DOCX, PDF). Handles macOS NFD/NFC Unicode normalization automatically.

**Response:**
```json
{
  "path": "한글문서파일형식.hwp",
  "document_id": "cec06100-...",
  "total_chunks": 4106,
  "chunks": [
    { "chunk_id": "...", "text": "...", "heading_path": "table-summary-표 자료형" }
  ]
}
```

### Skills & Action Maps

#### `GET /api/skills`
List all skill profiles.
**Response:** `{ catalog: SkillCatalog }`

#### `POST /api/skills`
Create a new skill profile.
**Body:** `SkillProfileCreateInput`
**Response:** `{ catalog: SkillCatalog }` (refreshed)

#### `PUT /api/skills/{skill_id}`
Update an existing skill.
**Body:** `SkillProfileInput`

#### `GET /api/action-maps`
List workflow action maps.
**Response:** `{ maps: ActionMap[] }`

#### `POST /api/action-maps` / `PUT /api/action-maps/{map_id}`
Create / update workflow graph.

### Learning System

#### `GET /api/learned-patterns?retrieval_task=<task>`
List learned query patterns (optionally filtered by task).

**Response:**
```json
{
  "patterns": [
    {
      "pattern_id": "pat-abc123",
      "canonical_query": "다이어트 식단표 3일차 저녁 메뉴",
      "failed_variants": ["다이어트 식단 알려줘"],
      "retrieval_task": "table_lookup",
      "entity_hints": { "row_ids": ["3"], "fields": ["dinner"] },
      "reformulation_type": "specialization",
      "success_count": 2,
      "citation_paths": ["/kb/diet.xlsx"],
      "created_at": 1712345678,
      "last_used_at": 1712349876
    }
  ],
  "total": 1
}
```

#### `POST /api/learned-patterns/forget`
Delete learned patterns.

**Body:** `{ "pattern_id": "pat-abc123" }` (omit or null to delete all)
**Response:** `{ "deleted": 1 }`

## WebSocket

#### `/ws/{session_id}`
Bidirectional streaming for long-running queries.

**Message format:**
```json
{ "request_id": "...", "request_type": "ask_text", "payload": {...} }
```

Responses stream as JSON frames. Used for streaming token-by-token LLM generation.

## Type Definitions

See the frontend `src/types.ts` for complete TypeScript types:
- `Message`, `Citation`, `Artifact`, `Asset`
- `GuideDirective`, `Presentation`, `Block`, `Exploration`
- `SkillCard`, `SkillCatalog`, `ActionMap`, `ActionMapNode`, `ActionMapEdge`
- `FileNode`, `BrowseResponse`
- `LearnedPatternSummary`, `LearnedPatternsResponse`
- `ExtractedTextChunk`, `ExtractedTextResponse`
- `AnswerKind`, `ViewState`

## CORS Configuration

Backend allows:
- `http://localhost:3000`
- `http://127.0.0.1:3000`

Configured in `web_api.py` via `CORSMiddleware`.

## Error Responses

All endpoints use FastAPI's standard error format:

```json
{ "detail": "Error message" }
```

Common status codes:
- `400` — Bad request (invalid path, unsupported image type)
- `403` — Path outside knowledge_base
- `404` — Document not indexed, file not found
- `413` — Image too large (>20MB)
- `500` — Knowledge base path not configured, DB unavailable

## See Also

- [[Web Interface]] — Frontend consuming these APIs
- [[Viewer System]] — `/api/file` and `/api/file/extracted` usage
- [[Session Query Learning]] — `/api/learned-patterns` details
- [[Retrieval Pipeline]] — what `/api/ask` does internally
