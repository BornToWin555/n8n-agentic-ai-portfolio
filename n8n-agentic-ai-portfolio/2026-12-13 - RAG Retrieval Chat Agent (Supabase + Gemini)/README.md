<div align="center">

<sub><a href="../README.md">← Back to portfolio</a></sub>

# RAG Retrieval Chat Agent (Supabase + Gemini)

<sub>13 Dec 2026</sub>

<img src="https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white" alt="n8n" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white" alt="Google Gemini" />
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase" />

</div>

A chat-based RAG agent in n8n: answers questions grounded in whatever was ingested by the [RAG Ingestion pipeline](../2026-12-13%20-%20RAG%20Ingestion%20to%20Supabase%20%28Gemini%29/), using **Supabase vector search** for retrieval and **Gemini** for generation, with short-term conversation memory.

## 🖼️ Workflow canvas

![RAG Retrieval Chat Agent workflow canvas in n8n](./assets/workflow-screenshot.png)

**🎬 [Watch it execute node-by-node →](./assets/execution-demo.mp4)**

## What it does

[**RAG Chat - Supabase Retrieval Agent (Gemini) - Part 2**](./workflows/RAG%20Chat%20-%20Supabase%20Retrieval%20Agent%20%28Gemini%29%20-%20Part%202.json)

**Pipeline:** `When chat message received` → **RAG Agent** (a LangChain agent node), wired to:
- **Gemini Model – Agent** — the chat model that drives reasoning and responses
- **Supabase Vector Store – Retrieve** — fetches the most relevant chunks for the question, using **Embeddings Google Gemini** to embed the query
- **Window Buffer Memory** — keeps recent turns of the conversation in context

## ✅ How to use

1. **Run the ingestion workflow first** — this agent only answers well once its Supabase vector store has been populated (see [RAG Ingestion to Supabase (Gemini)](../2026-12-13%20-%20RAG%20Ingestion%20to%20Supabase%20%28Gemini%29/)).
2. **Import** [`workflows/RAG Chat - Supabase Retrieval Agent (Gemini) - Part 2.json`](./workflows/RAG%20Chat%20-%20Supabase%20Retrieval%20Agent%20%28Gemini%29%20-%20Part%202.json) into n8n.
3. **Connect credentials** for Google Gemini (chat model + embeddings) and Supabase, pointing the retrieve node at the same table/column the ingestion workflow wrote to.
4. Open the **Chat** panel (bottom-left "Open chat" in n8n) to test — the trigger node `When chat message received` activates the panel.
5. Ask a question about the ingested documents; the agent retrieves matching chunks from Supabase and answers using Gemini, remembering the last few turns via the buffer memory.

## 📄 Templates
[`templates/`](./templates/) holds the earlier/baseline export of this workflow, kept as a reusable starting point.

---

<div align="center"><sub><a href="../README.md">← Back to portfolio index</a></sub></div>
