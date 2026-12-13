# LinkedIn post series — RAG build (post in this order, a few days apart)

Links use GitHub's blob view so the video/screenshot preview renders inline when LinkedIn unfurls the link.

### Quick links (for your own reference — GitHub renders these, LinkedIn won't)
- 📁 [Full portfolio](https://github.com/BornToWin555/n8n-agentic-ai-portfolio/tree/main/n8n-agentic-ai-portfolio)
- 1️⃣ [RAG Ingestion to Supabase (Gemini)](https://github.com/BornToWin555/n8n-agentic-ai-portfolio/tree/main/n8n-agentic-ai-portfolio/2026-12-13%20-%20RAG%20Ingestion%20to%20Supabase%20%28Gemini%29)
- 2️⃣ [RAG Retrieval Chat Agent (Supabase + Gemini)](https://github.com/BornToWin555/n8n-agentic-ai-portfolio/tree/main/n8n-agentic-ai-portfolio/2026-12-13%20-%20RAG%20Retrieval%20Chat%20Agent%20%28Supabase%20%2B%20Gemini%29)
- 3️⃣ [RAG Pinecone Assistant Chat](https://github.com/BornToWin555/n8n-agentic-ai-portfolio/tree/main/n8n-agentic-ai-portfolio/2026-12-13%20-%20RAG%20Pinecone%20Assistant%20Chat)

---

## Post 1 of 3 — RAG Ingestion to Supabase (Gemini)

**Video:** `n8n-agentic-ai-portfolio/2026-12-13 - RAG Ingestion to Supabase (Gemini)/assets/execution-demo.mp4`

```
Most "RAG" conversations jump straight to the chatbot. The part that actually decides whether your AI gives trustworthy answers happens earlier — at ingestion.

Spent this session in n8n building the ingestion half of a RAG pipeline: pull documents from Google Drive → chunk them → embed each chunk with Google Gemini → write the vectors into a Supabase (pgvector) store.

The techno-functional lens that mattered here:
→ Chunking strategy is a product decision, not just a parameter — too coarse and retrieval loses precision, too fine and you lose context.
→ Metadata attached at ingestion (source, file, timestamp) is what makes an answer explainable later — critical for any regulated or enterprise use case.
→ A "Summarize Ingestion Run" step turns a black-box batch job into something a non-technical stakeholder can audit.

This is post 1 of a 3-part build: Ingest → Retrieve → Compare (self-managed vs. managed vector search). Full workflow JSON (import-ready), a node-by-node execution replay, and the write-up are on GitHub.

🔗 github.com/BornToWin555/n8n-agentic-ai-portfolio/tree/main/n8n-agentic-ai-portfolio/2026-12-13 - RAG Ingestion to Supabase (Gemini)

#AgenticAI #RAG #AIProductManagement #n8n #GenerativeAI
```

---

## Post 2 of 3 — RAG Retrieval Chat Agent (Supabase + Gemini)

**Video:** `n8n-agentic-ai-portfolio/2026-12-13 - RAG Retrieval Chat Agent (Supabase + Gemini)/assets/execution-demo.mp4`

```
Part 2 of the RAG build: what happens after ingestion — the agent that actually answers.

This n8n workflow takes an incoming chat message, embeds the question (Gemini), retrieves the closest-matching chunks from the Supabase vector store built in Part 1, and lets a Gemini-backed agent reason over them before replying — with a window-buffer memory keeping short-term conversational context.

The functional question I kept coming back to, wearing a product hat rather than a builder hat: retrieval quality is the product. The model can reason beautifully and still give a bad answer if the retrieval step hands it the wrong three paragraphs. Grounding, not generation, is where trust is won or lost in enterprise AI.

A few things worth calling out for anyone evaluating a RAG design for production:
→ The retrieval step is a single swappable node — the agent logic doesn't care if the vector store is Supabase, Pinecone, or something else (more on that in Part 3).
→ Memory and retrieval are separate concerns — conflating "what did we just discuss" with "what do we know" is a common design mistake.

Import-ready workflow JSON + execution replay + write-up on GitHub.

🔗 github.com/BornToWin555/n8n-agentic-ai-portfolio/tree/main/n8n-agentic-ai-portfolio/2026-12-13 - RAG Retrieval Chat Agent (Supabase + Gemini)

#AgenticAI #RAG #VectorDatabase #AIProductManagement #GenerativeAI
```

---

## Post 3 of 3 — RAG Pinecone Assistant Chat

**Video:** `n8n-agentic-ai-portfolio/2026-12-13 - RAG Pinecone Assistant Chat/assets/execution-demo.mp4`

```
Closing out the RAG build with the question every AI PM eventually has to answer: build it yourself, or buy the managed version?

Parts 1 and 2 of this series were a self-managed pipeline — n8n orchestrating Gemini embeddings into a Supabase vector store, then a LangChain agent retrieving from it. This workflow does the same job in 4 nodes: hand the chat message to a pre-built Pinecone Assistant over HTTP, reshape the response, send it back.

Same outcome, completely different build-vs-buy trade-off:

| | Self-managed (Parts 1–2) | Managed (Pinecone Assistant) |
|---|---|---|
| Control | Full — chunking, prompts, memory | Limited to what the API exposes |
| Time to ship | Days of node-by-node design | One HTTP call |
| Where the IP lives | In your pipeline | In the vendor's black box |

Neither is "right" — it's a classic platform decision: control and defensibility vs. speed to value. That trade-off call is exactly the kind of decision an AI Product Manager owns, and it's why I built both versions rather than picking a side on a slide.

Full workflow JSON, execution replay, and write-up (all 3 parts) on GitHub.

🔗 github.com/BornToWin555/n8n-agentic-ai-portfolio/tree/main/n8n-agentic-ai-portfolio/2026-12-13 - RAG Pinecone Assistant Chat
🔗 Full portfolio: github.com/BornToWin555/n8n-agentic-ai-portfolio/tree/main/n8n-agentic-ai-portfolio

#AgenticAI #RAG #AIProductManagement #Pinecone #GenerativeAI
```

---

### Notes
- Each "🔗" line: paste the actual GitHub URL (LinkedIn will auto-unfurl a preview card from the repo's README once pasted — give it a second after pasting before you finish the post).
- Hashtag count kept to 4–5 per LinkedIn's 2026 guidance (more reads as spam to the ranking model); swap in `#AIProductManager` or `#ProductManagement` on whichever post you most want recruiters to find.
- Post order matters for narrative, not for algorithm — space them a few days apart so each gets its own visibility window rather than competing with each other.
