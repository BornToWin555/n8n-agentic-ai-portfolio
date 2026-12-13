# RAG, Dify and MCP for Product Managers — 13 Dec 2026

Hands-on session building a Retrieval-Augmented Generation (RAG) pipeline in n8n: ingesting documents into a vector store, then answering chat questions grounded in them — plus a second, simpler approach using Pinecone's hosted Assistant API for comparison.

## Workflows

### `workflows/rag-ingest/` — Document ingestion (Part 1)
Two variants of the same ingestion pipeline, differing only in where the source document comes from:
- **Class 2 - RAG Ingestion - Google Drive to Supabase (Gemini) - Part 1** — pulls files from a Google Drive folder.
- **RAG Ingestion - Doc to Supabase (Gemini) - Part 1** — ingests a single supplied document.

Pipeline: list files in the Drive folder → filter out sub-folders → download the file → extract its text → attach file metadata → split the text into chunks (recursive character splitter) → embed each chunk with **Google Gemini embeddings** → insert the vectors into a **Supabase vector store** → summarize the ingestion run. Triggered manually.

### `workflows/rag-pinecone/` — Pinecone Assistant chat (alternative approach)
- **n8n - RAG - PineCone Assistant Based** / **(Prod)** variant

A lighter-weight path: instead of managing embeddings and a vector store directly, this workflow receives a chat message and forwards it via an HTTP request to a pre-built **Pinecone Assistant**, which handles retrieval and generation on Pinecone's side. Useful as a point of comparison against the self-managed Supabase approach below.

### `workflows/rag-retrieve/` — Retrieval chat agent (Part 2)
- **RAG Chat - Supabase Retrieval Agent (Gemini) - Part 2**

Receives a chat message → a LangChain **agent** node (backed by a **Gemini chat model**) answers it, using a **Supabase vector store** (in retrieval mode) with **Gemini embeddings** to fetch relevant chunks from whatever was ingested in Part 1, and a **window buffer memory** to keep short-term conversation context.

## `templates/`
Baseline/earlier exports of these same workflows, kept as reusable starting points for future projects rather than the final versions used above.

## Setup notes
These exports assume n8n credentials are already configured for: Google Drive, Google Gemini (PaLM/Gemini API), Supabase, and (for the Pinecone variant) a Pinecone Assistant endpoint. Import a workflow, then re-attach each node's credentials before running it — credentials are never exported in the JSON.
