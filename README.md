<div align="center">

# 🤖 Local AI Automation Suite

### 100% Offline, Privacy-First Local AI Workflows (`$0` Cloud API Cost)

[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](docker-compose.yml)
[![n8n](https://img.shields.io/badge/Orchestration-n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](workflows/)
[![Ollama](https://img.shields.io/badge/Local_LLM-Ollama_(qwen3.5--local)-000000?style=for-the-badge&logo=ollama&logoColor=white)](#tech-stack)
[![Qdrant](https://img.shields.io/badge/Vector_DB-Qdrant-DC244C?style=for-the-badge)](#tech-stack)
[![JavaScript](https://img.shields.io/badge/Guardrails-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#included-workflows)
[![Privacy](https://img.shields.io/badge/Privacy-100%25_Offline-10B981?style=for-the-badge)](#security--privacy-architecture)

*Self-hosted enterprise RAG assistants and structured order-to-Excel pipelines running entirely on local hardware with deterministic anti-hallucination guardrails.*

[Visual Showcase](#-visual-workflow-showcase) • [Architecture](#-system-architecture) • [Workflows](#included-workflows) • [Quick Start](#-quick-start) • [Privacy](#security--privacy-architecture)

</div>

---

## 🎬 Visual Workflow Showcase

<div align="center">
  <img src="assets/rag-workflow-demo.gif" alt="Private Company RAG n8n Workflow Live Local Execution" width="90%" />
  <br />
  <sub><b>Live Local RAG Execution:</b> n8n + Qdrant Cosine Vector Search + JS Similarity Filter + Local Ollama (<code>qwen3.5-local</code>)</sub>
</div>

<br />

| Full n8n RAG Canvas (`1.28s` End-to-End · `0.85s` LLM) | Strict Grounding & Out-of-Scope Refusal (Anti-Hallucination Guardrail) |
| :---: | :---: |
| <img src="assets/rag-n8n-canvas.png" alt="n8n Dual-Pipeline Private Company RAG Canvas" width="100%" /> | <img src="assets/rag-mobile-antihallucination.png" alt="Mobile Chat Out-of-Scope Refusal Guardrail Verification" width="100%" /> |

---

> [!IMPORTANT]
> **Why Run Local AI Instead of Cloud APIs?**
> - **Zero Recurring Cloud Costs (`$0/month`):** Unlimited document indexing, chat queries, and batch order extractions on your own machine — no per-token billing or rate limits.
> - **Strict Data Sovereignty:** Confidential pricing sheets, HR policies, and customer phone numbers never leave your local network.
> - **Deterministic Anti-Hallucination Guardrails:** Combines Qdrant cosine similarity filtering (`score >= 0.30`) with low-temperature (`0.1`) literal-grounding prompts so out-of-scope queries trigger an exact escalation response instead of fabricated answers.
> - **Real-World Hardware Benchmarked:** Verified on a standard mobile workstation (**6 GB VRAM GPU**) achieving **`~1.28s` end-to-end RAG latency** (`~0.85s` LLM generation).

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Docker["🐳 Docker Compose Stack (Localhost)"]
        direction TB
        FS["Mounted Local Files<br/>./sample-data → /files<br/>(Restricted File Access)"]
        N8N["n8n Workflow Engine<br/>:5678 · Africa/Cairo"]
        QDRANT["Qdrant Vector Database<br/>:6333 · Collection: company_kb<br/>(1024-dim Cosine)"]
        FS <--> N8N
        N8N <--> QDRANT
    end

    subgraph Host["💻 Host Machine (GPU Accelerated)"]
        OLLAMA["Ollama Local Runtime<br/>host.docker.internal:11434<br/>• qwen3-embed:latest (1024d)<br/>• qwen3.5-local:latest (temp 0.1)"]
    end

    N8N <-->|"Local HTTP Bridge"| OLLAMA
    USER["📱 Web Chat / Mobile /<br/>WhatsApp / Telegram Trigger"] <-->|"Real-Time Q&A"| N8N
    N8N -->|"Clean Structured Output"| XLSX["📊 /files/clean_orders.xlsx"]
```

---

## Included Workflows

### 1. Private Company RAG Assistant (`workflows/private-company-rag.json`)

Solves the core enterprise AI dilemma: giving teams and customers instant 24/7 answers from internal policies without uploading private files to third-party clouds or risking hallucinated prices.

| Stage | Pipeline Details (Verified from Workflow JSON) |
| :--- | :--- |
| **Input** | Internal company policy files in `/files/company_docs/*` (bundled samples: `pricing_and_hr.txt`, `shipping_and_returns.txt`) + live user chat queries via n8n Public Chat Trigger. |
| **Ingestion Pipeline** | `Manual Trigger` → `Read/Write Files from Disk` → `Default Data Loader` + `Recursive Character Text Splitter` (`chunkSize: 400`, `chunkOverlap: 80`) → `Embeddings Ollama` (`qwen3-embed:latest`, 1024d) → `Qdrant Vector Store` (`company_kb`). |
| **Real-Time Q&A Pipeline** | `Chat Trigger` → `Qdrant Vector Store` (cosine retrieval via `qwen3-embed:latest`) → `JavaScript Code Node` (filters retrieved chunks to `score >= 0.30`) → `Basic LLM Chain` + `Ollama Chat Model` (`qwen3.5-local:latest`, `think: false`, `temperature: 0.1`). |
| **Business Output** | Grounded Arabic policy answers in `~1.28s` with **Strict Grounding & Out-of-Scope Refusal (Anti-Hallucination Guardrail)** — out-of-scope queries (e.g., asking for unsupported international Dubai shipping) trigger the exact official management escalation phrase instead of fabricated figures. Swap the trigger node to deploy directly to **Telegram** or **WhatsApp Business Cloud API**. |

---

### 2. AI Order Extractor (`workflows/ai-order-extractor.json`)

Eliminates manual copy-pasting of unstructured, typo-heavy Arabic WhatsApp/Facebook orders into spreadsheets.

| Stage | Pipeline Details (Verified from Workflow JSON) |
| :--- | :--- |
| **Input** | Unstructured Arabic customer order messages in `/files/raw_orders.txt` containing mixed Arabic-Indic numerals (`٠١١...`), quantities, unit prices, cities, and optional notes. |
| **Processing Pipeline** | `Manual Trigger` → `Read/Write Files from Disk` → `Extract from File` (`text`) → `Basic LLM Chain` + `Ollama Chat Model` (`qwen3.5-local:latest`, `temperature: 0.1`, strict JSON Array schema: `customer_name`, `phone`, `product`, `quantity`, `total_price`, `city`, `notes`) → `JavaScript Code Node` (JSON regex guard, `+20` Egyptian international phone normalization, fallback `"لا يوجد"` for blank notes) → `Convert to File` (`xlsx`) → `Write File`. |
| **Business Output** | Clean, dispatch-ready Excel workbook written to `/files/clean_orders.xlsx` with standardized `+20...` phone numbers and automatically calculated order totals (see `sample-data/raw_orders.txt` vs. `sample-data/clean_orders.xlsx`). |

<details>
<summary><b>🎬 View AI Order Extractor Demo GIF &amp; Generated Excel Output</b></summary>
<br />
<div align="center">
  <img src="assets/order-extractor-demo.gif" alt="AI Order Extractor Demo: Messy Arabic Orders to Clean Excel" width="88%" />
  <br />
  <sub><b>Before → After:</b> Unstructured Arabic customer messages automatically parsed, normalized, calculated, and exported to <code>clean_orders.xlsx</code></sub>
</div>
<br />
<div align="center">
  <img src="assets/order-extractor-result.png" alt="Clean Orders Excel Output Table" width="88%" />
</div>
</details>

---

## Tech Stack

| Layer | Component | Configuration |
| :--- | :--- | :--- |
| **Orchestration** | `n8nio/n8n:latest` | Self-hosted Docker container on port `5678` (`TZ=Africa/Cairo`) |
| **Vector Database** | `qdrant/qdrant:latest` | Local persistent volume on port `6333` (1024-dim Cosine collection `company_kb`) |
| **Local Chat LLM** | Ollama (`qwen3.5-local:latest`) | 100% GPU inference, `temperature: 0.1`, `think: false` |
| **Local Embeddings** | Ollama (`qwen3-embed:latest`) | 1024-dimensional dense embeddings |
| **Guardrails & Parsing** | JavaScript (`n8n Code Nodes`) | Similarity threshold (`>= 0.30`), JSON validation, `+20` phone normalization |

<details>
<summary><b>📂 Repository Structure</b></summary>

```text
local-ai-automation-suite/
├── docker-compose.yml                     # Self-hosted n8n + Qdrant stack with local volume isolation
├── workflows/
│   ├── private-company-rag.json           # Decoupled ingestion + anti-hallucination RAG chat workflow
│   └── ai-order-extractor.json            # Unstructured Arabic text -> validated Excel pipeline
├── sample-data/
│   ├── company_docs/
│   │   ├── pricing_and_hr.txt             # Sample internal wholesale discount & HR policy document
│   │   └── shipping_and_returns.txt       # Sample shipping zones & 14-day return policy document
│   ├── raw_orders.txt                     # Sample messy Arabic WhatsApp/Facebook orders
│   └── clean_orders.xlsx                  # Verified Excel output generated by AI Order Extractor
└── assets/                                # Curated workflow demo GIFs & verified screenshots
```

</details>

---

## 🚀 Quick Start

### Prerequisites
- **Docker** & **Docker Compose** installed.
- **Ollama** running on the host machine (`http://localhost:11434`) with your local chat model (`qwen3.5-local:latest`) and embedding model (`qwen3-embed:latest`) available.

### Step 1: Clone & Start Infrastructure

```bash
git clone https://github.com/Farrr123/local-ai-automation-suite.git
cd local-ai-automation-suite

# Start n8n (:5678) and Qdrant (:6333) in the background
docker compose up -d
```

### Step 2: Initialize the Qdrant Vector Collection (`1024-dim` Cosine)

```bash
curl -X PUT "http://localhost:6333/collections/company_kb" \
  -H "Content-Type: application/json" \
  -d '{"vectors": {"size": 1024, "distance": "Cosine"}}'
```

### Step 3: Import & Connect Workflows in n8n

1. Open **`http://localhost:5678`** in your browser.
2. Import both JSON workflows from the `workflows/` directory (`private-company-rag.json` and `ai-order-extractor.json`).
3. Configure your local credentials inside n8n:
   - **Ollama API Base URL:** `http://host.docker.internal:11434`
   - **Qdrant URL:** `http://qdrant:6333` (or `http://host.docker.internal:6333`)
4. Execute the **Ingestion Pipeline** once to index `/files/company_docs/*` into `company_kb`, then test live Q&A or run **AI Order Extractor** on `/files/raw_orders.txt`.

---

## Security & Privacy Architecture

> [!NOTE]
> - **Sandboxed File Access:** `docker-compose.yml` explicitly enforces `N8N_RESTRICT_FILE_ACCESS_TO=/files`, restricting container filesystem access strictly to the mounted `./sample-data` directory.
> - **Zero External Telemetry or Cloud Calls:** Both embedding generation (`qwen3-embed`) and LLM inference (`qwen3.5-local`) execute locally over the Docker host gateway (`host.docker.internal:11434`).
> - **Persistent Local Storage:** Workflow state (`n8n_data`) and vector indices (`qdrant_data`) remain stored in dedicated Docker volumes on your local disk.

---

<div align="center">

**Need a private offline AI assistant, RAG knowledge base, or automated data pipeline?**  
Explore my full engineering portfolio or connect directly:

[![Live Portfolio](https://img.shields.io/badge/🌐_Live_Portfolio-farrr123.github.io-0A66C2?style=for-the-badge)](https://farrr123.github.io)
[![GitHub Profile](https://img.shields.io/badge/GitHub-Farrr123-181717?style=for-the-badge&logo=github)](https://github.com/Farrr123)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Saad_Hany-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saad-hany-offic1al)

<sub>Engineered with Docker, n8n, Ollama &amp; Qdrant · 100% Offline · $0 API Cost</sub>

</div>
