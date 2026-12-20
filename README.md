# Local AI Automation Suite (100% Offline • $0 API Cost)

Production-ready local AI automation workflows built with **n8n**, **Ollama**, **Qdrant**, and **Docker** — engineered for businesses that need **strict data privacy**, **zero recurring API costs**, and **deterministic anti-hallucination guardrails**.

> **Benchmarked Hardware:** Standard mobile workstation (6GB VRAM GPU) — running 100% locally with sub-second LLM inference.

---

## Included Workflows

### 1. Private Company RAG Assistant (`workflows/private-company-rag.json`)
**The Problem:** Businesses want AI assistants trained on confidential pricing, HR rules, and shipping policies, but cannot risk uploading private documents to cloud LLMs or letting a chatbot hallucinate wrong prices to customers.

**Decoupled Dual-Pipeline Architecture:**

    [Ingestion Pipeline — Run on Doc Updates]
    Local Docs (/files/company_docs/*) -> 400-char Splitter -> Ollama (qwen3-embed, 1024d) -> Qdrant DB

    [Real-Time Q&A Pipeline — Runs Per Message]
    User Query -> Qdrant Cosine Search -> JS Similarity Score Filter -> Strict Prompt + Local Qwen3.5 -> Answer

* **End-to-End Response Time:** `~1.28s` (`~0.85s` LLM generation).
* **Anti-Hallucination Verified:** Passed out-of-scope trap tests (e.g., asking for unsupported international shipping) by refusing to invent figures and returning the exact official escalation policy.
* **Channel-Ready:** Tested live on mobile via Public Web Chat; swap the trigger node to deploy on **Telegram** or **WhatsApp Business Cloud API**.

---

### 2. AI Order Extractor (`workflows/ai-order-extractor.json`)
**The Problem:** E-commerce teams waste hours manually copying messy, typo-heavy WhatsApp/Facebook orders into Excel spreadsheets.

**Pipeline:**
`raw_orders.txt` -> `n8n File Reader` -> `Local LLM (Structured JSON)` -> `JS Validation & Normalization` -> `clean_orders.xlsx`

* Automatically converts Arabic numerals (`٠١١...`) into standardized international phone formats (`+20...`).
* Computes `total_price` (`unit_price x quantity`) automatically.
* Handles missing notes cleanly without breaking Excel columns (see `sample-data/raw_orders.txt` vs `sample-data/clean_orders.xlsx`).

---

## Tech Stack
| Layer | Tool / Model |
| :--- | :--- |
| **Workflow Orchestration** | n8n (Self-hosted via Docker) |
| **Local LLM** | Ollama (`Qwen3.5` quantized — 100% GPU) |
| **Embeddings** | Ollama (`Qwen3-Embedding` — 1024 dimensions) |
| **Vector Database** | Qdrant (Cosine similarity) |
| **Guardrails & Cleaning** | JavaScript (n8n Code Nodes) |

---

## Quick Start

    # 1. Start n8n and Qdrant
    docker compose up -d

    # 2. Initialize the Qdrant collection (1024-dim)
    curl -X PUT "http://localhost:6333/collections/company_kb" \
      -H "Content-Type: application/json" \
      -d '{"vectors": {"size": 1024, "distance": "Cosine"}}'

Open `http://localhost:5678`, import the JSON files from `workflows/`, and connect Ollama at `http://host.docker.internal:11434`.

---

## Custom Deployment & Inquiries
Need a private offline AI assistant, RAG knowledge base, or automated data pipeline deployed for your business? Reach out via GitHub or LinkedIn for custom implementations (WhatsApp / Telegram / Web / Excel).
