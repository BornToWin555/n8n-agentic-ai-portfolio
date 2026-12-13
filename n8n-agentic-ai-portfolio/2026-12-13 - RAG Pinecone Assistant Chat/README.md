<div align="center">

<sub><a href="../README.md">← Back to portfolio</a></sub>

# RAG Pinecone Assistant Chat

<sub>13 Dec 2026</sub>

<img src="https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white" alt="n8n" />
<img src="https://img.shields.io/badge/Pinecone-000000?style=flat&logo=pinecone&logoColor=white" alt="Pinecone" />

</div>

A lightweight chat workflow that hands off retrieval and generation entirely to a pre-built **Pinecone Assistant**, instead of managing a vector store and embeddings directly in n8n — a minimal alternative to the [Supabase + Gemini retrieval agent](../2026-12-13%20-%20RAG%20Retrieval%20Chat%20Agent%20%28Supabase%20%2B%20Gemini%29/).

## 🖼️ Workflow canvas + live test

![Pinecone Assistant workflow canvas and chat test in n8n](./assets/workflow-screenshot.png)

The screenshot shows a live test run: the Assistant was asked about skills in a reference document and answered from content it already has indexed (in this test, a resume/profile document) — demonstrating retrieval + generation happening entirely on Pinecone's side.

**🎬 [Watch it execute node-by-node (animated walkthrough) →](./assets/execution-demo.mp4)**
**📹 [Watch the actual live run (screen recording) →](./assets/screen-recording.mp4)**

## What it does

- [**n8n - RAG - PineCone Assistant Based (Prod)**](./workflows/n8n%20-%20RAG%20-%20PineCone%20Assistant%20Based%20%28Prod%29.json) — production endpoint variant

**Pipeline:** `When chat message received` → `HTTP Request` (POST to the Pinecone Assistant's chat endpoint) → `Edit Fields` (reshape the response) → `Chat` (send the reply back to the user).

## ✅ How to use

1. **Create a Pinecone Assistant** in your Pinecone project and upload the documents you want it to answer from.
2. Note the Assistant's chat endpoint URL and API key.
3. **Import** [`n8n - RAG - PineCone Assistant Based (Prod).json`](./workflows/n8n%20-%20RAG%20-%20PineCone%20Assistant%20Based%20%28Prod%29.json) into n8n.
4. In the `HTTP Request` node, set the URL to your Assistant's endpoint and attach your Pinecone API key as the auth header.
5. Open the **Chat** panel in n8n and ask a question — the message is forwarded to the Assistant, which retrieves and generates the answer, and the response is relayed back in the n8n chat.

## 📄 Templates
[`templates/`](./templates/) holds the earlier/baseline export of this workflow, kept as a reusable starting point.

---

<div align="center"><sub><a href="../README.md">← Back to portfolio index</a></sub></div>
