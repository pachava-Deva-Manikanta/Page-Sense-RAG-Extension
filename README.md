# PageSense

PageSense is a lightweight Chrome extension + Python backend that lets you "chat with any webpage": extract page text, index it locally, and answer user questions using Retrieval-Augmented Generation (RAG). When the page content isn't sufficient, a small tool-enabled agent can run a live web search and recompose the answer.

This repository contains two main parts:
- `extension/` — the Chrome extension (Manifest V3) that extracts page text and provides a UI.
- `backend/` — the FastAPI backend that embeds, indexes, searches, and queries an LLM.

Key goals: privacy-first local RAG, fast retrieval, clear multi-turn conversational context per browser tab, and graceful fallback to live web search when needed.

**Contents**
- [Overview & Architecture](#overview--architecture)
- [Features](#features)
- [Quickstart — Run Locally](#quickstart---run-locally)
- [Development & Contributing](#development--contributing)
- [Security & Privacy](#security--privacy)
- [Files of Interest](#files-of-interest)

---

## Overview & Architecture

At a high level:

- The extension extracts page text (DOM) and sends a chat request to the backend.
- The backend splits text into chunks, computes embeddings, indexes them in FAISS, and runs a similarity search to gather context.
- used groqLLM with a model= llama-3.3-70b-versatile (via an API) receives the user query + retrieved context and returns the answer. If the LLM decides it needs external information, a web-search tool is invoked and results are provided back to the model.

Mermaid sequence (high level):

```mermaid
sequenceDiagram
    actor User
    participant Ext as Chrome Extension
    participant API as FastAPI Backend
    participant DB as FAISS
    participant LLM as LLM API

    User->>Ext: Ask question
    Ext->>API: POST /chat (page_text, query, session_id)
    API->>DB: similarity_search(query)
    DB-->>API: top-k context
    API->>LLM: prompt(context + query)
    alt LLM needs web
        API->>Search: web_search(query)
        Search-->>API: snippets
        API->>LLM: prompt(search + context + query)
    end
    LLM-->>API: answer
    API-->>Ext: JSON {answer}
    Ext-->>User: display
```

---

## Features

- Chat with any webpage: extract and index the visible page text.
- Per-tab conversational memory (sliding window, configurable size).
- Local vector search with FAISS for sub-second context retrieval.
- Agent fallback to live web search when context is insufficient.
- Minimal, dependency-light Chrome extension (Manifest V3).

---

## Quickstart — Run Locally

These steps assume Windows (PowerShell) and Python 3.10+. Adjust commands for your platform.

1) Create a Python virtual environment and install backend dependencies

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r backend/requirements.txt
```

2) Start the backend API (uvicorn)

```powershell
cd backend
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Notes:
- The backend may read model/embedding configuration from environment variables or a small config in `backend/`.
- If you use a hosted LLM provider (Groq, OpenAI, etc.) ensure you set the required API keys as environment variables before starting.

3) Load the extension in Chrome

- Open `chrome://extensions`, enable Developer Mode, click "Load unpacked" and select the `extension/` folder from this repo.
- Open any webpage, click the PageSense icon, and ask a question.

4) Configure the extension backend URL (if needed)

- If the extension UI needs a backend URL override, update it in [extension/popup.js](extension/popup.js#L1) or similar configuration variable there.

---

## Development

- Backend entry: [backend/main.py](backend/main.py#L1)
- RAG prototype and helpers: [backend/rag_prototype.py](backend/rag_prototype.py#L1)
- Extension files: [extension/manifest.json](extension/manifest.json#L1), [extension/content.js](extension/content.js#L1), [extension/popup.js](extension/popup.js#L1)

Recommended workflow:

1. Start backend locally with `uvicorn`.
2. Load the unpacked extension in Chrome and use the console for debugging.
3. Update chunking, embedding, or search parameters in `backend/rag_prototype.py` while iterating.

Testing tips:

- Use small pages or paste page text to simulate long articles.
- Monitor backend logs for embedding and FAISS index timing.

---

## Configuration & Environment

- Backend config: set API keys and runtime flags via environment variables.
- Common variables: `LLM_API_KEY`, `EMBEDDING_MODEL`, `BACKEND_HOST`, `BACKEND_PORT`.
- If using a hosted embedding/LLM provider, consult `backend/requirements.txt` and `backend/main.py` to confirm provider-specific env names.

---

## Security & Privacy

- Page text is extracted in the browser and sent to your configured backend — avoid pointing the extension to unknown public endpoints.
- Session history is stored in-memory in the backend and scoped per browser tab. Persisted storage is not used by default.
- Limit sensitive content: do not use PageSense to send secrets, authentication tokens, or private PII to third-party LLM providers unless you understand the privacy implications.

---

## Limitations & Notes

- The quality of answers depends on the LLM and the retrieved context. For very large pages or highly structured data, consider preprocessing or increasing chunk overlap.
- Live web-search fallbacks rely on search result snippets; verify facts from primary sources when accuracy is critical.

---

## Contributing

Contributions, bug reports, and improvements are welcome. Suggested workflow:

1. Fork the repo.
2. Create a branch: `feature/your-change`.
3. Open a PR with a clear description.

Please include tests or manual reproduction steps for any behavioral changes.

---

## Files of Interest
- [backend/main.py](backend/main.py#L1) — FastAPI app and endpoints
- [backend/rag_prototype.py](backend/rag_prototype.py#L1) — RAG helper functions (chunking, embedding, FAISS)
- [extension/manifest.json](extension/manifest.json#L1) — Chrome extension manifest
- [extension/content.js](extension/content.js#L1) — DOM extraction and messaging
- [extension/popup.js](extension/popup.js#L1) — UI + call to backend

---

