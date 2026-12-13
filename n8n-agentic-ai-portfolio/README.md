# n8n Agentic AI Portfolio

Hands-on practice projects built while learning to design agentic AI systems with **n8n** — RAG pipelines, chat agents, MCP, and related workflow automation. Each project is a self-contained folder with the exported n8n workflows, any reusable starting templates, and a short write-up.

## How this repo is organized

```
n8n-agentic-ai-portfolio/
└── YYYY-MM-DD - Project Title/
    ├── README.md        — what the project does, the workflows in it, and setup notes
    ├── workflows/        — the finished n8n workflow exports for this project
    │   └── <sub-topic>/  — one subfolder per workflow/pipeline when a project has several
    └── templates/        — earlier/baseline or reusable workflow exports kept as starting points
```

Each new practice project gets its own dated folder following this same pattern, so the repo reads as a chronological portfolio. The date prefix (`YYYY-MM-DD`) keeps folders sorted in the order they were built; the title after it names the subject.

**To import a workflow:** open n8n → Workflows → Import from File → pick the `.json` from a project's `workflows/` folder.

## Projects

| Date | Project | Summary |
|---|---|---|
| 2026-12-13 | [RAG, Dify and MCP for Product Managers](./2026-12-13%20-%20RAG%2C%20Dify%20and%20MCP%20for%20Product%20Managers/) | Building a document ingestion + retrieval RAG pipeline (Supabase + Gemini) and a parallel Pinecone-Assistant-based chat workflow |

*(New rows get added here as projects are synced.)*
