# Web Interface

JARVIS ships a React/TypeScript single-page application at `ProjectHub-terminal-architect/` that connects to the FastAPI backend. It's the primary user-facing interface, launching at **http://localhost:3000**.

## Launch

```bash
cd ProjectHub-terminal-architect
./scripts/start.sh
```

This starts both the Python backend (`:8000`) and the Vite dev server (`:3000`). Logs at `.pids/backend.log` and `.pids/frontend.log`.

## Layout

Five-tab shell navigation on the left; main content on the right.

```
┌─────┬──────────────────────────────────────────────────┐
│ 🏠  │                                                   │
│ 💻  │                                                   │
│ 📁  │           Active Workspace                        │
│ 🔧  │                                                   │
│ 📊  │                                                   │
└─────┴──────────────────────────────────────────────────┘
  Home · Terminal · Repository · Skills · Admin
```

## Workspaces

### 1. Home

Entry dashboard with Terminal chat + quick-access buttons. Same `TerminalWorkspace` component in `mode="home"`.

### 2. Terminal

The main chat interface.

**Features:**
- Chat messages with Markdown rendering (ReactMarkdown)
- Answer kind badges: `Utility Result`, `Action Result`, `Live Data`, `Document Answer`, `Capability Notice`
- Citation chips — click to navigate to Repository at that file
- Suggested replies from `guide.suggested_replies`
- Clarification prompts with interactive reply buttons
- **Image attachment** — ImagePlus button opens file picker, preview thumbnail, sends to Gemma 4 vision endpoint
- Error display with ShieldAlert icon
- Loading state: LoaderCircle spinner + "System Thinking..."
- System logs panel (optional, collapsible)

**Image Q&A Flow:**
1. Click 📷 ImagePlus button next to input
2. Select PNG/JPG/GIF/WebP/BMP file (<20MB)
3. Preview thumbnail appears above input
4. Enter question about the image (or leave empty)
5. Submit → `POST /api/ask/vision` with multipart form → Gemma 4 E4B response

### 3. Repository

File browser + embedded viewer for `knowledge_base/`.

**Layout:**
- **Left (384px)**: Lazy-loaded file tree (`FileTreePanel`)
- **Right (flex)**: Multi-renderer viewer (`ViewerShell`)

**Features:**
- Extension-based file icons (FileCode, FileSpreadsheet, FileImage, FileText)
- Click directory to expand (lazy-loads children via `/api/browse`)
- Selected file highlighted; loads in right pane
- Terminal citation → auto-expand tree to file + select it
- 12 format-specific renderers (see [[Viewer System]])

### 4. Skills

Skill registry management + workflow action maps.

**Tabs:**
- **Registry**: list SkillCard entries, create/edit skill profiles, backlog of unimplemented queries
- **Action Maps**: visual graph editor (nodes = skills, edges = transitions, 220x76 node size, canvas-based)

Skill profile fields: title, parent_skill_id, summary, local_app_name, launch_target, api_provider, api_scopes, tags, linked_intents, custom_fields, status flags (automation_ready, requires_live_data, requires_retrieval).

### 5. Admin

System observability.

**Sections:**
- System Health Header — ONLINE/OFFLINE, region, uptime, load average
- Health Panel — CPU, Memory, Network IO bars
- Active Workers Grid — worker name, PID, CPU%, state
- Event Logs — info/warning/error events in reverse chronological order
- **Learned Patterns Panel** — view/delete patterns from [[Session Query Learning]]

## State Management (Zustand)

`src/store/app-store.ts` exports a single store:

**Chat state:** `messages`, `assets`, `logs`, `citations`, `guide`, `presentation`, `hasEvidence`
**Session:** `sessionId`, `isLoading`, `error`
**Repository:** `fileTree`, `fileTreeCache`, `selectedFilePath`, `expandedDirs`

**Actions:** `addMessage`, `setAssets`, `setCitations`, `setFileTree`, `toggleExpandedDir`, `expandToPath`, etc.

## API Client

`src/lib/api-client.ts` exposes 15 methods. See [[API Reference]] for the full list.

## Responsive Design

- **Desktop**: Sidebar nav (5 tabs) + main workspace
- **Tablet**: Hides secondary panes (e.g., Document Library sidebar at <1024px)
- **Mobile**: Icon-only sidebar, stacked layouts

## Tech Stack

- React 19, TypeScript ~5.8, Vite 6
- Zustand 5 (state), Tailwind CSS v4, Framer Motion (animations)
- react-markdown + remark-gfm (GFM tables/strikethrough/tasklists)
- react-syntax-highlighter (atomOneDark theme)
- DOMPurify (HTML XSS sanitization)
- Lucide React (icons)
- react-pdf, docx-preview, @jvmr/pptx-to-html, xlsx

## Environment Variables

- `VITE_JARVIS_API_URL` — defaults to `http://localhost:8000`
- `JARVIS_MENU_BAR_MODEL_CHAIN` — backend model routing (e.g., `"exaone3.5:7.8b,stub"`)
- `JARVIS_KNOWLEDGE_BASE` — override knowledge base path

## See Also

- [[Viewer System]] — Renderer details
- [[API Reference]] — HTTP endpoints
- [[Session Query Learning]] — Learned Patterns admin UI
