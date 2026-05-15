# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **Retrieval-Augmented Generation (RAG) AI tutor** for a laser physics course at NYCU. It has two distinct parts:

1. **Offline Python pipeline** (`scripts/`) — one-time PDF ingestion: parse lecture PDFs → chunk → embed → store in Supabase
2. **Runtime Next.js app** (`web/`) — serves three learning modes: Q&A Chat, Teaching Mode, Quiz Mode

---

## Development Commands

All frontend commands run from the `web/` directory:

```bash
cd web
npm install         # install dependencies
npm run dev         # start dev server at http://localhost:3000
npm run build       # production build
npm run lint        # run ESLint
```

Python scripts (one-time data pipeline):

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r scripts/requirements.txt

python scripts/parse_pdfs.py       # PDF → Markdown via Gemini Vision
python scripts/chunk_and_embed.py  # chunk → embed → upload to Supabase
python scripts/extract_slides.py   # upload slide images to Supabase Storage
```

There is no automated test suite.

---

## Environment Setup

Copy `web/.env.example` to `web/.env.local` and populate:

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
GOOGLE_GENERATIVE_AI_API_KEY=
BRAVE_SEARCH_API_KEY=
# Optional — defaults to gemini-2.5-flash / gemini-embedding-001
CHAT_MODEL=
EMBEDDING_MODEL=
VISION_MODEL=
```

Database: apply `supabase/migrations/001_initial.sql` once in the Supabase SQL Editor. This enables the `pgvector` extension, creates 4 tables (`lecture_chunks`, `student_profiles`, `student_state`, `chat_messages`), and defines the `match_chunks` RPC function used for similarity search.

---

## Architecture

### Runtime Data Flow

**Chat (`POST /api/chat`)**
1. Client sends a message via Vercel AI SDK `DefaultChatTransport`
2. Route extracts the query string, lazily creates an anonymous `student_profiles` row (UUID stored in `localStorage`)
3. **Teaching mode**: fetches all chunks for a specific `week + page` directly by ID
4. **Q&A mode**: embeds the query with `gemini-embedding-001`, calls the `match_chunks` Supabase RPC (cosine similarity, threshold 0.65, top 6 results)
5. Injects retrieved chunks into a system prompt and streams Gemini 2.5 Flash via `streamText`
6. Two tools are available to the model during generation:
   - `updateStudentModel` — writes concept mastery (0–1 float) to `student_state`
   - `webSearch` — calls Brave Search API as a fallback when lecture content is insufficient
7. After streaming completes, persists `chat_messages` row with chunk IDs

**Quiz (`POST /api/quiz`)**
- `action=generate`: fetches weak concepts (mastery < 0.6) from `student_state`, RAG-retrieves up to 3 chunks per concept, calls `generateObject` with a Zod schema to produce 3 MC + 2 short-answer questions
- `action=grade`: calls `generateObject` to score answers (0 / 0.5 / 1), then updates mastery with `new_mastery = 0.6 * current + 0.4 * quiz_score`

**Lectures (`GET /api/lectures`)**
- Without params: returns all distinct week numbers and page counts for the sidebar
- With `?week=N&page=M`: returns chunk content + slide image URLs for that page

### Key Source Files

| File | Role |
|------|------|
| `web/src/app/api/chat/route.ts` | Core RAG + streaming + tool-calling logic |
| `web/src/lib/rag.ts` | `retrieveChunks()` — query embedding + Supabase RPC call |
| `web/src/lib/supabase/server.ts` | Service-role Supabase client (used in API routes) |
| `web/src/app/api/quiz/route.ts` | Structured quiz generation and grading |
| `web/src/app/api/lectures/route.ts` | Lecture content fetch for teaching mode |
| `web/src/components/chat.tsx` | Q&A chat UI using `useChat` |
| `web/src/components/teaching-mode.tsx` | Slide viewer + inline AI explanation |
| `web/src/components/quiz-mode.tsx` | Quiz UI (generate/submit/review) |
| `web/src/components/markdown-renderer.tsx` | Markdown + KaTeX rendering with counterexample styling |
| `scripts/parse_pdfs.py` | PDF page → PNG → Gemini Vision → Markdown/JSON |
| `scripts/chunk_and_embed.py` | Section-split chunks → `gemini-embedding-001` → Supabase |
| `supabase/migrations/001_initial.sql` | Full DB schema + `match_chunks` RPC |

### Database Schema

```
lecture_chunks   — parsed lecture text + 768-dim embeddings, indexed with IVFFlat (cosine)
student_profiles — anonymous student record (auto-created on first message)
student_state    — (student_id, concept) → mastery_score float, misconceptions text
chat_messages    — full chat history + referenced chunk IDs
```

### Embedding Details

- Model: `gemini-embedding-001`, 768 dimensions, L2-normalized
- Chunks split on `^## ` section headers; metadata includes week, page, section title, content type
- Content types flagged during chunking: `counterexample` (⚠️ marker), `formula_heavy`

---

## Key Conventions

- **Supabase clients**: use `web/src/lib/supabase/server.ts` (service role) in API routes; `web/src/lib/supabase/client.ts` (anon key) in browser components
- **Student identity**: anonymous UUID generated client-side, stored in `localStorage`, sent as `studentId` in request bodies — no auth system
- **Streaming**: all chat responses use Vercel AI SDK's `streamText` + `UIMessageStreamResponse`; never buffer the full response
- **Structured outputs**: quiz generation and grading use `generateObject` with Zod schemas, not free-form text
- **LaTeX**: all math must be wrapped in `$...$` (inline) or `$$...$$` (display); the `MarkdownRenderer` component handles rendering via KaTeX
- **Counterexample styling**: blocks containing `⚠️` receive amber border/background in `MarkdownRenderer`
- **Rate limiting (scripts)**: `parse_pdfs.py` uses exponential backoff (2s, 4s, 8s) for Gemini Vision calls; Gemini free tier is 15 RPM
- **Batch uploads**: `chunk_and_embed.py` uploads to Supabase in batches of 50 to avoid request-size limits

---

## Tech Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 15 (App Router), React 19, Tailwind CSS v4 |
| AI SDK | Vercel AI SDK (`ai`, `@ai-sdk/react`, `@ai-sdk/google`) |
| LLM / Embeddings | Google Gemini 2.5 Flash + `gemini-embedding-001` |
| Vector DB | Supabase (PostgreSQL + pgvector) |
| Validation | Zod v4 |
| Math rendering | KaTeX + react-markdown + remark-math + rehype-katex |
| Deployment | Vercel (auto-detects Next.js, uses Turbopack) |
| PDF ingestion | pypdfium2 + Gemini Vision (Python scripts, offline) |
