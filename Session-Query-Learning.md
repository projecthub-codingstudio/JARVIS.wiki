# Session Query Learning

A research-grounded system that learns from in-session query reformulations. Captures `failure → success` query pairs, extracts entity hints, and injects them into future similar queries — **independent of the generation LLM** so model swaps don't invalidate learned knowledge.

## Research Foundation

| Source | Contribution |
|--------|--------------|
| **Intent-Aware Neural Query Reformulation** (arXiv 2507.22213, 2025) | In-session detection: `initial → reformulated → successful engagement` triples |
| **RQ-RAG** (arXiv 2404.00610) | Query refinement taxonomy (rewrite / decompose / disambiguate) |
| **Query Reformulation Mining** (Springer Discover Computing 2010) | 4-class classification, 92% accuracy |
| **Conversational Search Survey** (arXiv 2410.15576, 2024) | Retrieval metrics as implicit success signals |

**Key insight**: Within one session, if a query is reformulated and the final variant produces strong engagement (`answer` outcome + citations), that pair is worth learning.

## Architecture (3 Layers)

```
┌─────────────────────────────────────────────────┐
│  Layer 3: Hint Injection (pre-Planner)          │
│  new query → similar-pattern lookup → hints     │
├─────────────────────────────────────────────────┤
│  Layer 2: Pattern Store                          │
│  SQLite (metadata) + in-memory vector index     │
├─────────────────────────────────────────────────┤
│  Layer 1: Session Event Capture                  │
│  Every query outcome → SessionEvent             │
│  Batch job: detect failure→success pairs        │
└─────────────────────────────────────────────────┘

Generation LLM (EXAONE / Gemma 4) only sees Layer 3's enriched prompt.
Swapping the generation LLM never invalidates learned patterns.
```

## Package: `jarvis.learning`

| Module | Responsibility |
|--------|---------------|
| `session_event.py` | `SessionEvent`, `ReformulationPair` dataclasses |
| `learned_pattern.py` | `LearnedPattern`, `ReformulationType` enum |
| `pattern_store.py` | SQLite CRUD (events + patterns), dedup logic |
| `event_capture.py` | Records query outcomes into the store |
| `reformulation_detector.py` | Finds `failure→success` pairs within session |
| `pattern_extractor.py` | 4-class classification + entity hint extraction |
| `pattern_matcher.py` | Cosine-similarity index (BGE-M3 embeddings) |
| `hint_injector.py` | Merges learned hints with explicit entities (explicit wins) |
| `coordinator.py` | Facade wiring all components |
| `embedding_adapter.py` | Bridge to JARVIS's existing EmbeddingRuntime |
| `batch_scheduler.py` | 10-minute background analysis loop |

## 4-Class Reformulation Taxonomy

| Type | Detection Rule | Example | Learn? |
|------|---------------|---------|--------|
| **Specialization** | success has **more** entities than failure | "식단" → "식단표 3일차 저녁 메뉴" | ✓ |
| **Generalization** | success has **fewer** entities | "파이썬 3.11 typing" → "파이썬 typing" | ✗ info loss |
| **Error Correction** | similarity ≥ 0.85, entities identical | typo fix, spacing | ✓ |
| **Parallel Move** | same retrieval_task, different entity values | "3일차" → "4일차" | ✓ |

Only `specialization`, `error_correction`, and `parallel_move` patterns are persisted.

## Thresholds (Research-Grounded)

| Parameter | Value | Source |
|-----------|-------|--------|
| Temporal window | **5 minutes** | Intent-Aware 2025 session window standard |
| Pair detection similarity | **cosine ≥ 0.5** | Paraphrase-detection floor |
| Match injection similarity | **cosine ≥ 0.75** | Paraphrase-matching standard |
| Pattern decay | 30 days unused | Recency bias |

## Data Model

### SQLite: `session_events`

```sql
CREATE TABLE session_events (
    event_id        TEXT PRIMARY KEY,
    session_id      TEXT NOT NULL,
    turn_id         TEXT NOT NULL,
    query_text      TEXT NOT NULL,
    retrieval_task  TEXT,
    entities_json   TEXT,
    outcome         TEXT NOT NULL,  -- 'answer' | 'abstain' | 'clarify'
    reason_code     TEXT,
    citation_paths  TEXT,
    confidence      REAL,
    created_at      INTEGER NOT NULL,
    analyzed_at     INTEGER         -- NULL until batch detector processes
);
```

### SQLite: `learned_patterns`

```sql
CREATE TABLE learned_patterns (
    pattern_id          TEXT PRIMARY KEY,
    canonical_query     TEXT NOT NULL,
    failed_variants     TEXT,
    retrieval_task      TEXT NOT NULL,
    entity_hints_json   TEXT NOT NULL,
    reformulation_type  TEXT NOT NULL,
    success_count       INTEGER DEFAULT 1,
    citation_paths      TEXT,
    created_at          INTEGER NOT NULL,
    last_used_at        INTEGER NOT NULL
);
```

Stored at `~/.jarvis-menubar/jarvis.db` alongside conversation history.

## Flow

### Recording

Every query outcome fires a hook in `Orchestrator.handle_turn()` → `LearningCoordinator.record_outcome()` → `SessionEventCapture.record()` → SQLite insert.

Dedup: `(session_id, query_text)` — so model-chain fallbacks (EXAONE→stub) don't create duplicates.

### Detection (Batch, every 10 min)

`BatchScheduler._loop()` runs `coordinator.analyze_unanalyzed(before=now-5min)`:
1. Pull unanalyzed events grouped by session
2. For each session, find `(failure, success)` pairs within 5-min window + cosine ≥ 0.5
3. Classify each pair (4-class)
4. Extract pattern: canonical_query, entity_hints, reformulation_type
5. Store pattern, mark events as analyzed

### Injection

`Planner.analyze()` calls `coordinator.inject_hints()` before returning QueryAnalysis:
1. Embed incoming query (BGE-M3)
2. Cosine search in in-memory pattern index (filtered by retrieval_task)
3. If top match ≥ 0.75, merge `entity_hints` into `QueryAnalysis.entities`
4. **Explicit always wins** — user-specified entities override learned ones

Merged entities carry `__source_map: {key: "learned_pattern"}` for provenance tracking.

## Privacy

- **Storage location**: `~/.jarvis-menubar/jarvis.db` (local only)
- **Failed query storage**: verbatim, but **never transmitted externally**
- **Forget API**: `POST /api/learned-patterns/forget` with optional `pattern_id`
- **TTL option**: configurable `pattern_ttl_days` for auto-expiration

## Admin UI

The **Admin** workspace in the web interface has a `LearnedPatternsPanel`:

- List all patterns with reformulation_type badge, success_count, timestamps
- Color-coded types: specialization (emerald), error_correction (blue), parallel_move (amber)
- Delete individual or all patterns
- Refresh button

## API Endpoints

- `GET /api/learned-patterns?retrieval_task=<task>` — List (filtered)
- `POST /api/learned-patterns/forget` body `{pattern_id?: string}` — Delete one or all

## Model Independence

The learning layer uses **only BGE-M3 embeddings** for detection and matching. The generation LLM (EXAONE / Gemma / future models) never touches pattern storage or retrieval.

**Swap path:**
```
EXAONE 3.5 7.8B → Gemma 4 E4B → future model X
            ↓
    learned patterns unchanged ✓
```

When you change `JARVIS_MENU_BAR_MODEL_CHAIN`, previously learned patterns continue to steer the planner.

## Limitations

1. **Intent override bypass** — some queries are intercepted before the orchestrator (by `_intent_override_response`), so learning misses those
2. **EXAONE rarely abstains** — instruction-tuned Korean LLMs answer confidently, reducing the number of failure→success pairs captured
3. **Single-session learning** — doesn't yet merge patterns across sessions for the same user intent
4. **Cold-start** — first few days of usage yield no hints; patterns accumulate over weeks

## Monitoring

Weekly check via the Admin UI:

| Metric | Healthy Range |
|--------|---------------|
| Learned patterns count | +5-20/week |
| Specialization ratio | > 50% |
| Avg success_count | > 2 |
| 30-day unused | < 20% |

## See Also

- [[Retrieval Pipeline]] — where hints get injected into the planner
- [[API Reference]] — `/api/learned-patterns` endpoints
- [[Web Interface]] — Learned Patterns Admin UI
