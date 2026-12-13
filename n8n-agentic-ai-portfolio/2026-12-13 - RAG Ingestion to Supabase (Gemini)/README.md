<div align="center">

<sub><a href="../README.md">← Back to portfolio</a></sub>

# RAG Ingestion to Supabase (Gemini)

<sub>13 Dec 2026</sub>

<img src="https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white" alt="n8n" />
<img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white" alt="Google Gemini" />
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase" />
<img src="https://img.shields.io/badge/Google_Drive-4285F4?style=flat&logo=googledrive&logoColor=white" alt="Google Drive" />

</div>

An n8n pipeline that pulls source documents, chunks them, embeds the chunks with **Google Gemini**, and writes the vectors into a **Supabase** (pgvector) table — the ingestion half of a RAG system.

## 🖼️ Workflow canvas

![RAG Ingestion workflow canvas in n8n](./assets/workflow-screenshot.png)

**🎬 [Watch it execute node-by-node (animated walkthrough) →](./assets/execution-demo.mp4)**
**📹 [Watch the actual live run (screen recording) →](./assets/screen-recording.mp4)**

## What it does

Two variants of the same pipeline, differing only in the document source:

| Workflow | Source |
|---|---|
| [**Class 2 - RAG Ingestion - Google Drive to Supabase (Gemini) - Part 1**](./workflows/Class%202%20-%20RAG%20Ingestion%20-%20Google%20Drive%20to%20Supabase%20%28Gemini%29%20-%20Part%201.json) | Scans a whole Google Drive folder |
| [**RAG Ingestion - Doc to Supabase (Gemini) - Part 1**](./workflows/RAG%20Ingestion%20-%20Doc%20to%20Supabase%20%28Gemini%29%20-%20Part%201.json) | Ingests a single supplied document |

**Pipeline:** `Manual Trigger` → `List Files in Drive Folder` → `Filter Out Folders` → `Download File` → `Extract from File` → `Attach File Metadata` → `Text Splitter` (recursive character splitter) → `Embeddings Google Gemini` → `Supabase Vector Store - Insert` → `Summarize Ingestion Run`.

## ✅ How to use

1. **Import** the workflow: n8n → Workflows → Import from File → pick one of the files in [`workflows/`](./workflows/).
2. **Connect credentials** for:
   - Google Drive (OAuth2)
   - Google Gemini API (for embeddings)
   - Supabase (project URL + service role key, with a `pgvector`-enabled table)
3. **Point it at your data** — set the Drive folder ID in `List Files in Drive Folder` (or the file ID in `Download File` for the single-doc variant).
4. **Match your vector table** — set the Supabase table/column names in `Supabase Vector Store - Insert` to match your schema.
5. Click **Execute workflow** to run ingestion, then check `Summarize Ingestion Run`'s output (or query Supabase directly) to confirm the rows/vectors landed.

## 📄 Templates
[`templates/`](./templates/) holds the earlier/baseline exports of these same workflows, kept as reusable starting points for future ingestion projects.

---

<div align="center"><sub><a href="../README.md">← Back to portfolio index</a></sub></div>
