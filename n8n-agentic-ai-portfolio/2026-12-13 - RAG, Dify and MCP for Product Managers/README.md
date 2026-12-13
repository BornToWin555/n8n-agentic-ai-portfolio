<div align="center">

<sub><a href="../README.md">← Back to portfolio</a></sub>

# RAG, Dify and MCP for Product Managers

<sub>13 Dec 2026</sub>

<img src="https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white" alt="n8n" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white" alt="Google Gemini" />
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase" />
<img src="https://img.shields.io/badge/Pinecone-000000?style=flat&logo=pinecone&logoColor=white" alt="Pinecone" />

</div>

Hands-on session building a Retrieval-Augmented Generation (RAG) pipeline in n8n: ingesting documents into a vector store, then answering chat questions grounded in them — plus a second, simpler approach using Pinecone's hosted Assistant API for comparison.

## Workflows

### 📥 [`workflows/rag-ingest/`](./workflows/rag-ingest/) — Document ingestion (Part 1)

Two variants of the same ingestion pipeline, differing only in where the source document comes from:
- [**Class 2 - RAG Ingestion - Google Drive to Supabase (Gemini) - Part 1**](./workflows/rag-ingest/Class%202%20-%20RAG%20Ingestion%20-%20Google%20Drive%20to%20Supabase%20%28Gemini%29%20-%20Part%201.json) — pulls files from a Google Drive folder.
- [**RAG Ingestion - Doc to Supabase (Gemini) - Part 1**](./workflows/rag-ingest/RAG%20Ingestion%20-%20Doc%20to%20Supabase%20%28Gemini%29%20-%20Part%201.json) — ingests a single supplied document.

<details>
<summary><sub>Pipeline steps</sub></summary>
<br>

list files in the Drive folder → filter out sub-folders → download the file → extract its text → attach file metadata → split the text into chunks (recursive character splitter) → embed each chunk with **Google Gemini embeddings** → insert the vectors into a **Supabase vector store** → summarize the ingestion run. Triggered manually.
</details>

### 🌲 [`workflows/rag-pinecone/`](./workflows/rag-pinecone/) — Pinecone Assistant chat (alternative approach)
- [**n8n - RAG - PineCone Assistant Based**](./workflows/rag-pinecone/n8n%20-%20RAG%20-%20PineCone%20Assistant%20Based.json)
- [**n8n - RAG - PineCone Assistant Based (Prod)**](./workflows/rag-pinecone/n8n%20-%20RAG%20-%20PineCone%20Assistant%20Based%20%28Prod%29.json)

A lighter-weight path: instead of managing embeddings and a vector store directly, this workflow receives a chat message and forwards it via an HTTP request to a pre-built **Pinecone Assistant**, which handles retrieval and generation on Pinecone's side. Useful as a point of comparison against the self-managed Supabase approach below.

### 💬 [`workflows/rag-retrieve/`](./workflows/rag-retrieve/) — Retrieval chat agent (Part 2)
- [**RAG Chat - Supabase Retrieval Agent (Gemini) - Part 2**](./workflows/rag-retrieve/RAG%20Chat%20-%20Supabase%20Retrieval%20Agent%20%28Gemini%29%20-%20Part%202.json)

Receives a chat message → a LangChain **agent** node (backed by a **Gemini chat model**) answers it, using a **Supabase vector store** (in retrieval mode) with **Gemini embeddings** to fetch relevant chunks from whatever was ingested in Part 1, and a **window buffer memory** to keep short-term conversation context.

## 🧩 Two retrieval approaches, compared

<table>
<tr>
  <th align="left"></th>
  <th align="left">Supabase + Gemini<br><sub>(rag-ingest / rag-retrieve)</sub></th>
  <th align="left">Pinecone Assistant<br><sub>(rag-pinecone)</sub></th>
</tr>
<tr><td><strong>Vector store</strong></td><td>Self-managed (Supabase)</td><td>Managed by Pinecone</td></tr>
<tr><td><strong>Embeddings</strong></td><td>Google Gemini, called explicitly</td><td>Handled internally by Pinecone</td></tr>
<tr><td><strong>Workflow complexity</strong></td><td>Higher — ingestion + retrieval built node-by-node</td><td>Lower — single HTTP call to the Assistant</td></tr>
<tr><td><strong>Control / customization</strong></td><td>Full control over chunking, memory, prompts</td><td>Limited to what the Assistant API exposes</td></tr>
</table>

## 📄 [`templates/`](./templates/)
Baseline/earlier exports of these same workflows, kept as reusable starting points for future projects rather than the final versions used above:
- [Class 2 - RAG Ingestion - Google Drive to Supabase (Gemini) - Part 1](./templates/Class%202%20-%20RAG%20Ingestion%20-%20Google%20Drive%20to%20Supabase%20%28Gemini%29%20-%20Part%201.json)
- [RAG Ingestion - Doc to Supabase (Gemini) - Part 1](./templates/RAG%20Ingestion%20-%20Doc%20to%20Supabase%20%28Gemini%29%20-%20Part%201.json)
- [n8n - RAG - PineCone Assistant Based](./templates/n8n%20-%20RAG%20-%20PineCone%20Assistant%20Based.json)
- [RAG Chat - Supabase Retrieval Agent (Gemini) - Part 2](./templates/RAG%20Chat%20-%20Supabase%20Retrieval%20Agent%20%28Gemini%29%20-%20Part%202.json)

## ⚙️ Setup notes
These exports assume n8n credentials are already configured for: Google Drive, Google Gemini (PaLM/Gemini API), Supabase, and (for the Pinecone variant) a Pinecone Assistant endpoint. Import a workflow, then re-attach each node's credentials before running it — credentials are never exported in the JSON.

---

<div align="center"><sub><a href="../README.md">← Back to portfolio index</a></sub></div>
