# Viewer System

The Repository tab embeds a multi-format viewer that routes each file to a specialized renderer. There are **12 renderers** total.

## Architecture

```
File selected in FileTreePanel
         ↓
fileNodeToArtifact() → Artifact{viewer_kind, path, extension}
         ↓
ViewerShell (wrapping layout)
         ↓
ViewerRouter.selectRenderer(artifact)
         ↓
Extension + viewer_kind → Renderer component
         ↓
Renderer fetches /api/file?path=... (lazy-loaded via React.Suspense)
```

## Routing Rules

`src/components/viewer/ViewerRouter.tsx`:

1. **`viewer_kind` field** (primary):
   - `'image'` → ImageRenderer
   - `'video'` → VideoRenderer
   - `'code'` → CodeRenderer
   - `'html'` → HtmlRenderer
   - `'web'` → WebRenderer (external URL)
   - `'markdown'` → MarkdownRenderer
   - `'text'` → TextRenderer
   - `'document'` → extension-based fallback

2. **Extension fallback** (`selectRendererByExtension`):
   - `.pdf` → PdfRenderer
   - `.docx` → DocxRenderer
   - `.pptx` → PptxRenderer
   - `.xlsx`, `.xls` → XlsxRenderer
   - `.hwp`, `.hwpx` → HwpRenderer
   - `.md`, `.markdown` → MarkdownRenderer
   - image ext → ImageRenderer
   - video ext → VideoRenderer
   - `.html`, `.htm` → HtmlRenderer
   - 35+ code/config extensions → CodeRenderer
   - `.txt`, `.log`, `.csv`, `.tsv` → TextRenderer
   - default → TextRenderer

3. **`source_type` + `type` field** (final fallback)

## Renderers

### TextRenderer
**Handles:** `.txt`, `.log`, `.csv`, `.tsv`, `.nfo`, `.readme`, and document fallback

- Line-numbered display (sticky left column)
- **WRAP/NOWRAP toggle** (whitespace-pre-wrap vs whitespace-pre + horizontal scroll)
- Encoding + file size + line count metadata strip
- Pagination: 5000 lines initial, then 2000/page

### CodeRenderer
**Handles:** `.py`, `.ts`, `.tsx`, `.js`, `.jsx`, `.swift`, `.java`, `.go`, `.rs`, `.c`, `.cpp`, `.cs`, `.php`, `.lua`, `.scala`, `.dart`, `.ex`, `.exs`, `.sh`, `.yml`, `.yaml`, `.json`, `.toml`, `.ini`, `.cfg`, `.env`, `.css`, `.scss`, `.sql`, `.graphql`, `.proto`, `.xml`, and ~35 more

- Syntax highlighting via **react-syntax-highlighter** (`atomOneDark` theme)
- Language auto-detection from extension (maps to hljs languages)
- **WRAP/NOWRAP toggle** (wrapLongLines prop)
- Sticky metadata strip: LANG, ENC, SIZE, LINES + toggle button
- Line numbers, 3000 line initial limit

### MarkdownRenderer
**Handles:** `.md`, `.markdown`

- **react-markdown** + **remark-gfm** for GitHub Flavored Markdown
- Tables, task lists (`- [ ]`), strikethrough, autolinks
- `@tailwindcss/typography` prose styling
- Custom prose colors for dark theme (prose-invert)
- Encoding + file size metadata strip

### HtmlRenderer
**Handles:** `.html`, `.htm`

- **Rendered/Source toggle** button
- Rendered mode: `<iframe srcDoc>` with strict sandbox + DOMPurify sanitization (XSS protection)
- Source mode: syntax-highlighted XML via SyntaxHighlighter + atomOneDark theme
- Encoding + file size metadata strip

### ImageRenderer
**Handles:** `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.heic`, `.svg`, `.bmp`

- 8-step zoom controls (25% → 300%)
- Reset button
- Mouse wheel support
- Error handling (broken image fallback)

### VideoRenderer
**Handles:** `.mp4`, `.mov`, `.webm`, `.m4v`

- HTML5 `<video controls>` with MIME auto-detection
- Fullscreen support via native browser controls

### WebRenderer
**Handles:** External URLs (`viewer_kind='web'`, `path` starts with `http://`)

- Sandboxed iframe with `allow-scripts allow-popups allow-forms`
- Top toolbar with URL + open-in-new-tab button

### PdfRenderer
**Handles:** `.pdf`

- **react-pdf** library (pdfjs-dist worker)
- Page-by-page navigation (ChevronLeft/Right)
- Annotation + text layer rendering
- Bottom nav bar (ViewerShell-themed, `bg-surface` + `border-white/5`)
- Shows `pageNumber / numPages`

### DocxRenderer
**Handles:** `.docx`

- **docx-preview** library
- Renders in iframe with inline styles
- Fallback to `artifact.preview` on load failure

### PptxRenderer
**Handles:** `.pptx`

- **@jvmr/pptx-to-html** converter
- Slide-by-slide navigation (`슬라이드 N / total`)
- ViewerShell-themed nav bar

### XlsxRenderer
**Handles:** `.xlsx`, `.xls`

- **xlsx** library (SheetJS)
- Sheet tabs at top
- Grid view with freeze panes support

### HwpRenderer
**Handles:** `.hwp`, `.hwpx`

HWP is a Korean word processor format without browser-native rendering. Instead of fetching the binary, HwpRenderer calls **`/api/file/extracted`** which returns the **indexed text chunks** already stored in the RAG pipeline.

- Shows chunks with heading_path anchors
- 40 chunks initial, "더 보기" button expands by 40
- Shows `X / total_chunks` count
- Native open button in footer (opens raw HWP in system default)

## HTTP Headers from `/api/file`

When text files are served, custom response headers expose metadata:

- **`X-Detected-Encoding`** — utf-8, utf-8-sig, cp949, euc-kr, utf-16, latin-1
- **`X-File-Size`** — bytes
- **`Access-Control-Expose-Headers`** — makes above readable from browser JS

Renderers read these via `res.headers.get('X-Detected-Encoding')` and display them in the metadata strip.

## Performance

All renderers are **lazy-loaded** via `React.lazy()` + Suspense, so their bundles only download when the file type is opened. This keeps the initial bundle under ~200KB gzipped.

Large files use pagination to prevent blocking the main thread:
- TextRenderer: 5000 lines initial
- CodeRenderer: 3000 lines initial (syntax highlighting is CPU-heavy)
- HwpRenderer: 40 chunks initial

## See Also

- [[Web Interface]] — Repository workspace layout
- [[API Reference]] — `/api/file` and `/api/file/extracted` endpoints
