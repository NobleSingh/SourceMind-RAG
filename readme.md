# Chithhi LM (NotebookLM Clone)

An open source Retrieval Augmented Generation workspace developed and maintained by Noble Singh. Upload documents, paste text, or add web pages, then chat with your sources using a hybrid RAG pipeline that grounds every answer in your own materials with inline citations.

## Key Features

* **Multi format ingestion:** Supports PDF, DOCX, TXT, CSV, pasted text, and web URLs with SSRF protection.
* **Grounded streaming chat:** Real time Server Sent Events (SSE) responses with clickable inline source citations.
* **Advanced RAG pipeline:** Hybrid BM25 and vector search, Reciprocal Rank Fusion (RRF), LLM reranking, query routing, and corrective RAG with a relevance floor.
* **Interactive workspace:** Pin, rename, or delete dialogues and manage uploaded sources cleanly.
* **Long term memory:** Per user facts combined with episodic graph memory powered by Neo4j.
* **Observability and evaluations:** Request tracing, LLM as judge scoring, golden datasets, and an admin evaluation dashboard.
* **Authentication and security:** JWT and bcrypt authentication, request validation, rate limiting, and security headers.

## Technology Stack

* **Frontend:** React 19 (Vite), Zustand, Tailwind CSS v4, Radix UI
* **Backend API:** Bun, Express 5
* **Worker:** Node.js, BullMQ (Redis)
* **Databases:** MongoDB (Mongoose), Qdrant (vector search), Neo4j (memory graph), Redis (queues)
* **Storage:** S3 and Cloudflare R2 presigned uploads
* **AI Orchestration:** OpenAI SDK, LangChain.js

## Local Setup

Prerequisites include Bun, Node 18 or newer, and running instances of MongoDB, Redis, and Qdrant (with Neo4j and S3 optional for extended features).

1. Clone the repository:
   ```bash
   git clone https://github.com/NobleSingh/NotebookLM-Clone.git
   cd NotebookLM-Clone
   ```
2. Start the Backend API (Bun):
   ```bash
   cd backend
   bun install
   cp .env.example .env
   bun run dev
   ```
3. Start the background Worker (Node.js):
   ```bash
   cd backend/worker
   node index.js
   ```
4. Start the Frontend (Vite):
   ```bash
   cd frontend
   npm install
   cp .env.example .env
   npm run dev
   ```

## Author

**Noble Singh**
Computer Engineering Graduate, Guru Nanak Dev University, Amritsar
* GitHub: [NobleSingh](https://github.com/NobleSingh)
* LinkedIn: [Noble Singh](https://www.linkedin.com/in/noble-singh-6248aa295)
* Email: noblesingh2003@gmail.com

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
