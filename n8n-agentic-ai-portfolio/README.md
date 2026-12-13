<div align="center">

# 🔧 n8n Agentic AI Portfolio

Hands-on practice projects built while learning to design agentic AI systems with **n8n** — RAG pipelines, chat agents, MCP, and related workflow automation.

<img src="https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white" alt="n8n" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white" alt="Google Gemini" />
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase" />
<img src="https://img.shields.io/badge/Pinecone-000000?style=flat&logo=pinecone&logoColor=white" alt="Pinecone" />

</div>

---

## 📁 Repo structure

Every pipeline gets its **own standalone project folder** — each with its own README, workflow exports, and a screenshot of the canvas — so any one of them can be shared on its own (e.g. a single LinkedIn link) without pulling in the rest of the portfolio:

```
n8n-agentic-ai-portfolio/
└── YYYY-MM-DD - Project Title/
    ├── README.md         — what it does, the workflow canvas screenshot, and how to use it
    ├── workflows/        — the finished n8n workflow export(s) for this pipeline
    ├── templates/         — earlier/baseline or reusable workflow export(s) kept as a starting point
    └── assets/            — screenshot(s) of the workflow canvas / a live test run
```

> **To import a workflow:** open n8n → Workflows → Import from File → pick the `.json` from a project's `workflows/` folder.

## 📂 Projects

<table>
<tr>
  <th align="left">Date</th>
  <th align="left">Project</th>
  <th align="left">Summary</th>
</tr>
<tr>
  <td valign="top"><sub>2026-12-13</sub></td>
  <td valign="top"><a href="./2026-12-13%20-%20RAG%20Ingestion%20to%20Supabase%20%28Gemini%29/README.md"><strong>RAG Ingestion to Supabase (Gemini)</strong></a></td>
  <td valign="top">Pulls documents from Google Drive / a direct source, chunks and embeds them with Gemini, and writes vectors into Supabase</td>
</tr>
<tr>
  <td valign="top"><sub>2026-12-13</sub></td>
  <td valign="top"><a href="./2026-12-13%20-%20RAG%20Retrieval%20Chat%20Agent%20%28Supabase%20%2B%20Gemini%29/README.md"><strong>RAG Retrieval Chat Agent (Supabase + Gemini)</strong></a></td>
  <td valign="top">Chat agent that answers questions grounded in the ingested documents, via Supabase vector search + Gemini + conversation memory</td>
</tr>
<tr>
  <td valign="top"><sub>2026-12-13</sub></td>
  <td valign="top"><a href="./2026-12-13%20-%20RAG%20Pinecone%20Assistant%20Chat/README.md"><strong>RAG Pinecone Assistant Chat</strong></a></td>
  <td valign="top">Minimal chat workflow that proxies to a pre-built Pinecone Assistant — retrieval and generation handled entirely on Pinecone's side</td>
</tr>
</table>

<sub><em>New rows get added here as projects are synced.</em></sub>
