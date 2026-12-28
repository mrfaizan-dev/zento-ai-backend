<div align="center">
  <div align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0F172A,45:134E4A,100:0D9488&amp;height=220&amp;section=header&amp;text=GENTS%20AI%20CONCIERGE&amp;fontSize=40&amp;fontColor=F8FAFC&amp;fontAlignY=36&amp;desc=Agentic%20AI%20%7C%20RAG%20%7C%20Grooming%20%26%20Wholesale&amp;descAlignY=58&amp;descSize=16&amp;animation=fadeIn"
    width="100%"
    alt="GENTS AI Concierge — Agentic AI, RAG, Grooming and Wholesale"
  />
</div>
  <br />
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=18&pause=1200&color=0D9488&center=true&vCenter=true&width=780&lines=An+LLM-powered+grooming+and+wholesale+assistant;Business-grounded+answers+with+local+document+retrieval;Python+%7C+FastAPI+%7C+LangGraph+%7C+Groq" alt="Animated project tagline" />
  <br /><br />
  <a href="https://zentoo-ai.vercel.app/chat"><img src="https://img.shields.io/badge/OPEN%20LIVE%20DEMO-Try%20Zento-0D9488?style=for-the-badge&logo=vercel&logoColor=white" alt="Open live demo" /></a>
  <a href="https://www.linkedin.com/in/mrfaizan-dev/"><img src="https://img.shields.io/badge/CONNECT-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" /></a>
  <br /><br />
  <img src="https://img.shields.io/badge/Python-Backend-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-API-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/LangGraph-Agent%20Orchestration-1C3C3C?style=flat-square" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-Tool%20Integration-1C3C3C?style=flat-square" alt="LangChain" />
  <img src="https://img.shields.io/badge/Groq-LLM%20Inference-F55036?style=flat-square" alt="Groq" />
  <img src="https://img.shields.io/badge/RAG-Local%20Knowledge%20Retrieval-7C3AED?style=flat-square" alt="RAG" />
</div>

---

## At a glance

**GENTS AI Concierge** is a business-focused conversational AI proof of concept built for **GENTS Barbershop & Spa**. Its assistant, **Zento**, helps customers explore grooming products, understand store policies, calculate US order rewards, follow a traditional shaving routine, and learn how to start a wholesale enquiry.

The backend combines a **LangGraph ReAct agent**, a **Groq-hosted LLM**, **LangChain tools**, locally retrieved company knowledge, a curated product catalogue, and deterministic reward calculations. Common greetings and straightforward product searches are handled directly in Python, so those requests do not need an LLM call.

<div align="center">
  <a href="https://zentoo-ai.vercel.app/chat">
    <img src="https://cdn.dribbble.com/userupload/32362451/file/still-964956b01c383c79d1540d5d02dacdbd.gif?resize=400x0" width="240" alt="Decorative animated virtual-assistant visual" />
  </a>
  <br />
  <sub>Decorative assistant animation, not a screenshot of the GENTS application. Visual inspiration: <a href="https://dribbble.com/boroskograzina/collections/7109925-Voice-assistant">Dribbble voice-assistant collection</a>.</sub>
</div>

<div align="center">
  <h3>Explore the live concierge</h3>
  <a href="https://zentoo-ai.vercel.app/chat"><strong>https://zentoo-ai.vercel.app/chat</strong></a>
</div>

## What Zento can do

| Capability | What it does |
|---|---|
| **Product discovery** | Searches a curated 23-product catalogue by product type, category, tags, variants, and customer budget. |
| **Business knowledge Q&A** | Retrieves relevant passages from supplied GENTS documentation for shipping, returns, company information, shaving guidance, rewards, and wholesale FAQs. |
| **US rewards calculation** | Applies explicit order thresholds and calculates the 25% discount using decimal arithmetic. |
| **Traditional shaving guide** | Explains the complete five-step routine: Soften, Lather, Shave, Rinse, and Finish. |
| **Wholesale guidance** | Provides trade information and points barbershops or spas to the official wholesale channel. |
| **Contextual chat** | Uses a conversation `thread_id` with LangGraph's in-process `MemorySaver` checkpointing while the backend process remains alive. |

### Example customer requests

- “Show me shaving kits under $60.”
- “Recommend a standalone safety razor.”
- “What is your return policy for DOVO razors?”
- “Explain the five-step traditional shave.”
- “What rewards apply to a $75 US order?”
- “How can my barbershop enquire about wholesale?”

## Architecture

The request path is intentionally split between fast deterministic routes and the LLM agent. This keeps simple catalogue lookups and greetings independent of an LLM tool-call round trip, while more conversational business questions can use the LangGraph agent and its tools.

```mermaid
flowchart TD
    U[Customer] --> UI[Web chat interface]
    UI --> API[FastAPI<br/>POST /chat]
    API --> ROUTE{Request type?}

    ROUTE -->|Greeting| GREET[Direct greeting response]
    ROUTE -->|Recognized product query| DIRECT[Direct catalogue routing]
    ROUTE -->|Business question or complex request| AGENT[LangGraph ReAct agent]

    DIRECT --> CATALOG[Product search engine]
    CATALOG --> PRODUCTS[(products.json<br/>23 curated products)]

    AGENT <--> LLM[Groq-hosted LLM]
    AGENT <--> MEMORY[MemorySaver<br/>thread_id checkpoint]
    AGENT --> TOOLS{LangChain tools}
    TOOLS --> RAG[Company knowledge retrieval]
    TOOLS --> SEARCH[Product catalogue search]
    TOOLS --> REWARDS[US rewards calculator]

    RAG --> DOCS[(company_docs.txt)]
    SEARCH --> PRODUCTS

    GREET --> RESULT[Structured chat response]
    PRODUCTS --> RESULT
    DOCS --> RESULT
    REWARDS --> RESULT
    AGENT --> RESULT
    RESULT --> API
    API --> UI

    classDef app fill:#0f766e,stroke:#115e59,color:#ffffff,stroke-width:1.5px;
    classDef ai fill:#6d28d9,stroke:#5b21b6,color:#ffffff,stroke-width:1.5px;
    classDef data fill:#f1f5f9,stroke:#94a3b8,color:#0f172a,stroke-width:1.2px;
    classDef tool fill:#e0f2fe,stroke:#0284c7,color:#0f172a,stroke-width:1.2px;
    class UI,API,ROUTE,GREET,DIRECT,RESULT app;
    class AGENT,LLM,MEMORY ai;
    class PRODUCTS,DOCS data;
    class TOOLS,RAG,SEARCH,REWARDS,CATALOG tool;
```

### Request lifecycle

1. The frontend sends a message and optional `thread_id` to the FastAPI `/chat` endpoint.
2. FastAPI validates the request and creates a thread identifier when one was not supplied.
3. The backend handles simple greetings and recognized product-search requests directly.
4. Other requests are passed to the LangGraph ReAct agent, which can call the knowledge, product, or rewards tool.
5. The backend returns a structured response containing `Answer`, `Thread_Id`, and `Products`.

## AI and business tools

### 1. Local RAG-style company knowledge retrieval

The `get_rag_context` tool searches the supplied `company_docs.txt` file and returns relevant excerpts for the agent to use as context.

The current runtime retriever is deliberately lightweight and local:

- Splits source material into paragraph-based chunks and keeps short headings with their content.
- Normalizes text into searchable terms and removes common stop words.
- Expands selected terms with business-domain synonyms (for example, shipping/delivery and return/refund).
- Scores passages using term overlap and query coverage, then returns the strongest matches.
- Includes a special retrieval path to return the complete five-step shaving routine together.
- Applies a source limitation for shipping questions when the standard fee or exact delivery time is not documented.

**Implementation note:** this is lexical, document-grounded retrieval. It does not currently generate embeddings at runtime or query a vector database. The supplied company document is searched locally, with no embedding API key required.

### 2. Product catalogue search

The `search_gents_products` tool searches the local `products.json` catalogue. The current catalogue contains **23 curated product records** across safety razors, shavettes, straight razors, shaving kits, beard kits, and accessories.

- Matches product names, categories, descriptions, tags, search terms, and variants.
- Supports a maximum USD budget and returns up to eight results.
- Uses category-aware handling for shaving kits, beard kits, and razors.
- A plain razor request returns standalone razors rather than bundles that merely contain a razor.
- Returns structured product fields, including price, variants, description, image URL, and product URL when present.
- Does not claim live inventory availability; the catalogue is a curated snapshot.

### 3. Deterministic US rewards calculator

The `calculate_gents_rewards` tool uses Python `Decimal` arithmetic and explicit thresholds rather than asking the LLM to perform financial calculations.

| Original merchandise subtotal | Published reward |
|---:|---|
| **$20+** | Free US shipping |
| **$25+** | 25% off the order |
| **$60+** | Free travel bag and Arctic Breeze body soap |
| **$100+** | Free GENTS watch |

The calculator requires the order to be confirmed as shipping within the United States. Thresholds are based on the original merchandise subtotal before tax and shipping. The actual reward application is confirmed by Shopify checkout.

## Technology stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi&theme=light" alt="Python and FastAPI icons" />
  <br />
  <img src="https://img.shields.io/badge/LangGraph-Agent%20Orchestration-1C3C3C?style=for-the-badge" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-Tool%20Integration-1C3C3C?style=for-the-badge" alt="LangChain" />
  <img src="https://img.shields.io/badge/Groq-LLM%20Provider-F55036?style=for-the-badge" alt="Groq" />
  <img src="https://img.shields.io/badge/Pydantic-Validation-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic" />
</div>

| Area | Technologies |
|---|---|
| Language | Python |
| API | FastAPI, Uvicorn |
| Agent orchestration | LangGraph ReAct agent, `MemorySaver` |
| LLM and tool integration | Groq, `langchain-groq`, LangChain Core |
| Knowledge retrieval | Custom local lexical retrieval, paragraph chunking, synonym expansion |
| Business tools | Product catalogue search, deterministic rewards calculator |
| Validation and configuration | Pydantic v2, `python-dotenv` |
| Testing | Python `unittest` |
| Deployment setup | Vercel frontend, Railway-oriented FastAPI backend configuration |

## Backend structure

```text
gents-ai-concierge/
└── backend/
    ├── main.py                       # FastAPI app and chat endpoints
    ├── agent.py                      # LangGraph agent, routing and thread memory
    ├── prompts.py                    # Zento persona and business-grounding rules
    ├── requirements.txt              # Python dependencies
    ├── .env.example                  # Environment variable template
    ├── data/
    │   ├── company_docs.txt          # Supplied GENTS knowledge source
    │   └── products.json             # Curated 23-product catalogue
    ├── tools/
    │   ├── product_lookup_tool.py    # Product search tool
    │   ├── rag_tool.py               # Local company knowledge retrieval
    │   └── rewards_calculate_tool.py # Deterministic rewards calculation
    ├── rag/
    │   ├── rag_main.py               # Compatibility wrapper for local retrieval
    │   ├── bm25_folder/               # Packaged retrieval artefacts
    │   └── embed_folder/              # Packaged index artefacts
    └── tests/
        ├── test_direct_product_routing.py
        └── test_local_tools.py
```

## API

### Health check

```http
GET /health
```

Example response:

```json
{
  "ok": true,
  "service": "GENTS AI Concierge",
  "mode": "direct",
  "agent_configured": true
}
```

### Chat

```http
POST /chat
Content-Type: application/json
```

Request:

```json
{
  "query": "Show me shaving kits under $60",
  "thread_id": null
}
```

Response shape:

```json
{
  "Answer": "I found matching GENTS products. You can compare them below.",
  "Thread_Id": "generated-thread-id",
  "Products": []
}
```

`Products` contains matching catalogue records when the request is a product search. The exact response key casing shown above is the API contract used by this backend.

Interactive API documentation is available at `/docs` when the backend is running.

## Run the backend locally

> The supplied ZIP contains the backend application. The public chat interface is hosted separately at the live demo link above.

### 1. Create and activate a virtual environment

```bash
cd backend
python -m venv .venv
```

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Copy `.env.example` to `.env` and add your own Groq API key or keys.

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**Linux / macOS**

```bash
cp .env.example .env
```

Example configuration:

```env
GROQ_API_KEYS=your_groq_api_key_1,your_groq_api_key_2
GROQ_MODEL=openai/gpt-oss-20b
CORS_ORIGINS=http://localhost:3000
LOG_LEVEL=INFO
```

A single `GROQ_API_KEY` is also supported. When multiple keys are configured, the backend rotates through them when attempting provider requests. Never commit real API keys or `.env` files to source control.

### 4. Start the API

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8800
```

The API will be available at:

- Base URL: `http://127.0.0.1:8800`
- Health: `http://127.0.0.1:8800/health`
- API docs: `http://127.0.0.1:8800/docs`

## Tests

Run the included backend tests from the `backend` directory:

```bash
python -m unittest discover -s tests
```

The tests cover local retrieval and business-tool behavior, including:

- Complete five-step shaving-routine retrieval.
- Shipping answers that do not invent an undocumented standard fee.
- Return-policy retrieval, including the DOVO final-sale restriction.
- Budget-constrained product search and product-category filtering.
- Reward thresholds and confirmation of US shipping country.
- Direct greeting and product-query routing.
- Requested product counts, follow-up category handling, and standalone razor matching.

## Deployment notes

The supplied backend README describes a Railway deployment configuration. For a hosted backend:

1. Set the service root directory to `backend`.
2. Configure `GROQ_API_KEYS` or `GROQ_API_KEY` and `GROQ_MODEL` as needed.
3. Set `CORS_ORIGINS` to the exact frontend origin.
4. Use the start command:

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

The public frontend demo is hosted at [zentoo-ai.vercel.app/chat](https://zentoo-ai.vercel.app/chat).

## Scope and technical boundaries

This is an independently developed proof of concept prepared to demonstrate a tailored AI concierge for a real business context. It was not purchased or officially adopted as a GENTS production system.

To keep the demo transparent, the following are **not** claimed as implemented:

- Live Shopify inventory synchronisation or guaranteed stock status.
- Customer checkout, payment processing, order placement, cancellation, or refund execution.
- Live order tracking or automated email notifications.
- Automatic submission or storage of wholesale leads.
- Persistent conversation history across backend restarts or multiple backend replicas.
- Embedding-based vector retrieval in the current runtime knowledge-search path.

Conversation checkpoints use LangGraph `MemorySaver`, which lives in backend process memory. They remain available while the same process is running, but are cleared when the process restarts and are not shared between separate replicas. A persistent checkpointer would be needed for durable, horizontally scaled conversations.

## About the developer

**Muhammad Faizan Raza** — Python Backend & Applied AI Developer

I build Python backend systems and practical AI applications, including LLM-powered tools, agentic workflows, RAG-based knowledge assistants, and intelligent automation.

<div align="center">
  <a href="https://mrfaizan-dev.vercel.app/"><img src="https://img.shields.io/badge/PORTFOLIO-Visit%20Website-0F766E?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/mrfaizan-dev/"><img src="https://img.shields.io/badge/LINKEDIN-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/mrfaizan-dev"><img src="https://img.shields.io/badge/GITHUB-View%20Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</div>

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,45:134E4A,100:0D9488&height=110&section=footer" width="100%" alt="Decorative footer" />
  <sub>Designed and developed by Muhammad Faizan Raza · Python Backend & Applied AI Developer</sub>
</div>
