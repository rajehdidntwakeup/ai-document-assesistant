# AI-document-assesistant — Project Plan

Local-first AI document assistant for small businesses. Upload business documents, ask questions in plain language, get answers grounded in those documents with source citations. Everything runs on the business's own machine: parsing, embeddings, vector search, and LLM inference all local via Ollama. No cloud APIs, no subscriptions, documents never leave the machine.

---

## 1. What it does

- **Ingest**: PDF, DOCX, TXT, MD, CSV, XLSX files uploaded through a web UI.
- **Process**: parse, clean, chunk with page/section awareness.
- **Embed**: local embeddings through Ollama (`nomic-embed-text` default).
- **Store**: embedded vector database (ChromaDB) + SQLite FTS5 keyword index.
- **Retrieve**: hybrid search — vector similarity fused with BM25 keyword search (reciprocal rank fusion), optional cross-encoder reranking.
- **Answer**: local chat LLM via Ollama, streaming, answers cite sources as `[1] [2]` with a sources panel showing filename, page, and snippet.
- **Refuse honestly**: if the answer is not in the documents, the assistant says so instead of inventing.

Target user: small business owner/staff, non-technical. UI must be simple: three views (Chat, Library, Settings), drag-and-drop upload, streaming answers, clickable citations.

## 2. Recommended stack

| Layer | Pick | Why | Alternative |
|---|---|---|---|
| LLM runtime | **Ollama** | Local inference, GPU support, simple model management | llama.cpp direct |
| Chat model | **qwen2.5:7b** (default) | Strong quality/speed balance | llama3.1:8b; qwen2.5:3b or llama3.2:3b on weak hardware |
| Embedding model | **nomic-embed-text** via Ollama | 768-d, fast on CPU, good quality | bge-m3 (multilingual, 1024-d) |
| Vector database | **ChromaDB** (embedded, persistent) | Zero-config, file-backed, scales to millions of chunks | Qdrant, pgvector |
| Keyword index | **SQLite FTS5** | BM25 built in, no extra service | Elasticsearch (overkill) |
| Reranker (optional, phase 5) | bge-reranker-base cross-encoder | Better precision on hard queries | skip reranking |
| Document parsing | **PyMuPDF** (PDF), **python-docx**, **openpyxl**, stdlib **csv** | Fast, per-type control; no pandas dependency | unstructured (heavy) |
| Backend | **Python 3.11+ / FastAPI / Uvicorn** | SSE streaming, typed, async | Flask |
| Frontend | **React 18 + Vite + TypeScript + Tailwind + shadcn/ui** | Polished UI fast | Streamlit (uglier, faster to build) |
| Packaging | Native Python setup/run scripts + optional **Docker Compose** | No Make/WSL requirement on Windows or Linux | Electron desktop app (later) |

All model names are configuration, never hardcoded: the user picks chat + embedding models in Settings.

## 3. Architecture

```
INGEST (write path)
  UI upload ──> FastAPI ──> parse (PyMuPDF / docx / xlsx / txt / csv)
                            └─> clean ──> chunk (1000–1200 chars, 200 overlap)
                                          └─> embed batch 32 (Ollama /api/embed)
                                                      └─> ChromaDB collection "chunks"
                                                      └─> SQLite: documents, chunks, FTS5 index

QUERY (read path)
  question ──> hybrid retrieval
                ├─ Chroma vector search   top 20
                └─ SQLite FTS5 BM25       top 20
                └─> reciprocal rank fusion (k=60)
                      └─> [optional rerank] ──> top 8 chunks
                            └─> grounded prompt ──> Ollama chat stream
                                                      └─> UI: streamed answer + citation chips
```

## 4. Component detail

### 4.1 Ingestion pipeline
1. Validate file: type allowlist, size limit (default 100 MB).
2. Deduplicate: SHA-256 of file; skip if already indexed.
3. Parse by type. PDF: text per page via PyMuPDF, keep page numbers for citations. DOCX: paragraphs + headings. CSV/XLSX: rows serialized to text rows with header context.
4. Clean: collapse whitespace, fix hyphenation line breaks, drop empty blocks.
5. Chunk: recursive character splitter, default 1200 chars with 200 overlap and a tested hard maximum. Avoid mid-sentence splits. Chunks keep `doc_id`, `page`, `section`, `ord` metadata. Chunks under 200 chars merge only with a same-page neighbor.
6. Embed in batches of 32 via Ollama `/api/embed`; older Ollama versions fall back to one `/api/embeddings` request per text.
7. Store chunks in SQLite first, then checkpoint each embedded batch to Chroma + the model-keyed embedding cache. Set `ready` only after every batch succeeds.

Per-document status machine: `pending → parsing → chunking → embedding → ready`, or `failed` with error message. One persistent background worker keeps the UI responsive. `chunks_total` and `chunks_done` expose real embedding progress. Startup marks interrupted work `failed` with a Retry action; pending jobs resume.

### 4.2 Embeddings
- Default model `nomic-embed-text` (768 dimensions, runs on CPU).
- Model name stored in app settings and active Chroma collection metadata. Changing it marks the index stale and requires re-index after confirmation.
- Embedding cache keyed by `(embed_model, text_sha256)` to avoid recompute on retry.
- Re-index builds a separate collection and switches atomically after success. The old collection survives failure; FTS is not dropped.

### 4.3 Storage
- **ChromaDB** persistent collection `chunks`: id = chunk_id, embedding, document = chunk text, metadata = `{doc_id, filename, page, ord, section}`.
- **SQLite** (one file, `data/app.db`, WAL + foreign keys):
  - `documents(..., status, error, chunks_total, chunks_done, embed_model, created_at, updated_at)`
  - `chunks(id, doc_id, ord, page, section, text, text_sha256)` + FTS5 `chunks_fts`
  - `conversations(...)`, `messages(..., sources_json, status, feedback, created_at)`
  - `embedding_cache(embed_model, text_sha256, dimensions, embedding, created_at)`
  - `settings(key, value)`
- Chroma telemetry is explicitly disabled. Only chunks from `ready` documents are searchable.
- Everything lives under `./data/`. Stop the app before copying the folder for backup or restore.

### 4.4 Retrieval (hybrid)
- Vector search: Chroma top 20 by cosine distance, converted to similarity (`1 - distance`) before thresholding.
- Keyword search: safely tokenized FTS5 query, BM25 top 20. AND first, OR fallback for natural-language questions.
- Both result sets exclude chunks from non-`ready` documents.
- Fuse: reciprocal rank fusion, `k = 60`.
- Optional phase 5: cross-encoder rerank and MMR diversity.
- Settings expose `top_k`, both candidate counts, similarity threshold, and context/output budgets. No MMR control in v1.

### 4.5 Answer generation
- Ollama `/api/chat`, SSE streaming, temperature 0.2, explicit `num_ctx` and output-token reserve.
- System prompt enforces grounding, inline citations, and refusal. Document excerpts are treated as untrusted data, never instructions.
- Context budget includes system prompt + question + excerpts + reserved answer tokens; drop lowest-ranked chunks first.
- SSE sends tokens, then one sources event, then `done`; abort/error persists partial state without a fake completion. Sources distinguish `cited` from merely retrieved.
- Citation `[1]` always maps to source #1. Invalid citation numbers are flagged and fail eval.

### 4.6 UI (must feel simple and friendly)
- **Chat page** (default): conversation list sidebar, message thread, streaming markdown answers, citation chips under each answer (filename + page, hover = snippet preview), input box with send/stop, "new chat", regenerate, copy answer, thumbs up/down feedback.
- **Library page**: drag-and-drop upload zone, document table with status badges (ready / processing / failed), per-file progress bar, delete, re-index. Shows chunk count per document.
- **Settings page**: Ollama status/URL + test, explicit remote-Ollama privacy opt-in, chat/embedding pickers with model-pull progress, chunking and retrieval parameters (including candidate counts, threshold, context budgets), background re-index progress, theme, data path, and offline backup instructions. No MMR control in v1.
- Global: loading skeletons, empty states with helpful copy, error toasts, keyboard shortcuts, responsive layout.

## 5. Roadmap

| Phase | Deliverable | Acceptance criteria |
|---|---|---|
| **0. Setup** | Repo, env, Ollama running | Native setup scripts install deps on Windows + Linux without Make/WSL; health check shows Ollama + models |
| **1. Ingestion** | Upload → chunks stored | All six extensions ingest; dedupe preserves real state; status + real embedding progress visible; failures are readable/retryable |
| **2. Retrieval + chat** | Grounded answers | Valid SSE, working Stop/regenerate/feedback, citations map to real chunks, hybrid retrieval and refusal pass tests |
| **3. UI polish** | All three pages complete | Streaming, cited/all-retrieved sources, dark mode, empty/error states, and upload→question flow verified on Windows + Linux |
| **4. Eval + hardening** | Quality measured, packaged | Golden gates pass; Windows + Linux CI green; native run scripts work; security/offline tests pass; README complete; Docker Compose optional |
| **5. Extras (optional)** | | OCR for scanned PDFs, reranker, MMR diversity, multi-language models, explicit LAN auth, Electron desktop |

## 6. Hardware requirements

| | Minimum | Recommended |
|---|---|---|
| RAM | 16 GB | 32 GB |
| GPU | none (3b models, slow) | 8 GB VRAM (7–8b models, fast) |
| Disk | 10 GB free | 20 GB+ (models + data) |
| CPU | 4 cores | 8 cores |

CPU-only works with `qwen2.5:3b` / `llama3.2:3b` — slower but usable. App should warn when GPU is unavailable or unknown and the selected model is likely too large; hardware detection is best-effort and must not guess.

## 7. Risks & mitigations

| Risk | Mitigation |
|---|---|
| Weak hardware in small businesses | Model size configurable; warn + suggest 3b model; streaming UX hides slowness |
| OCR quality on scanned PDFs | Phase 5 OCR (RapidOCR); v1 shows clear "no text layer" error |
| Hallucinated answers | Grounded prompt + citations + refusal + citation/support eval; document text treated as untrusted instructions |
| Embedding model change | Background re-index into a new collection; atomic switch only after success |
| Long documents overflow context | Explicit `num_ctx`; budget system + question + excerpts + answer reserve |
| Data loss | Everything in `./data/`; stop app before backup/restore; no live-copy claim |
| Localhost web attacks | Loopback bind, Host/Origin checks, CSRF token, safe upload paths, no unauthenticated LAN mode |
| Ollama not running / model missing | Health check + friendly setup screen with platform-specific commands |
| Remote Ollama privacy leak | Loopback by default; non-loopback URL requires explicit opt-in and a warning that excerpts leave the machine |

## 8. Out of scope (v1)

- Cloud sync, multi-tenant SaaS, accounts/teams (simple optional password for LAN mode in phase 5)
- Fine-tuning
- Document editing/annotation
- Web crawling / URL ingestion (phase 5 candidate)
- Mobile apps

## 9. Evaluation strategy

- Build a **golden set**: 40–50 questions over a realistic committed corpus, tagged with source document/page and answerability. Include exact-term, paraphrase, ambiguous, multi-part, and at least 8 unanswerable questions.
- `scripts/eval_rag.py` computes retrieval hit rate, normalized answer pass rate, citation-number validity, refusal accuracy, and cold/warm first-token p50/p95. Citation-number validity alone does not prove claim support.
- Gates: retrieval hit ≥ 90%, answer pass ≥ 85%, 100% valid citation numbers, 100% correct refusal on the unanswerable set, and warm p95 first token < 5 s on documented reference hardware.
- Reference gate hardware: 8-core CPU, 32 GB RAM, 8 GB VRAM GPU, default 7B chat model. Record OS, model digest, corpus hash, and Ollama version. Other hardware results are reported separately.
- Manually review at least 20 answers for claim support; zero critical unsupported claims. Re-run eval after parsing, chunking, embedding, prompt, retrieval, model, or context-budget changes.

## 10. Deployment options

1. **Native local run (primary)**: `python scripts/setup.py` installs dependencies on Windows/Linux/macOS; `python scripts/run.py` builds the frontend and opens `http://localhost:8000`. `scripts/dev.py` runs FastAPI + Vite for development. No Make or WSL requirement.
2. **Docker Compose (optional)**: one command for tech-savvy setups; host port binds to `127.0.0.1` unless LAN mode is explicitly enabled later.
3. **LAN (phase 5 only)**: explicit bind + password auth + security warning. Never expose the unauthenticated v1 server.
4. **Release gate**: clean-checkout setup, tests, ingestion, SSE chat, Stop/cancel, and re-index must pass on native Windows and Linux CI/runners.

---

Full implementation spec, module by module, with repository baseline, API contract, prompts, and acceptance criteria: see `BUILD_PROMPT.md` in this folder. `BUILD_PROMPT.md` is the implementation source of truth; keep this plan aligned when scope changes.
