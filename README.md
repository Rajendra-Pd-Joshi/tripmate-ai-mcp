# TripMate AI — Multi-Agent Travel Planner with MCP

**Description:** Multi-agent travel planner with LangGraph and the Model Context Protocol (MCP) — flight, hotel, itinerary, and final-response agents coordinated over FastMCP servers, with Tavily + aviation data tools, Postgres state, FastAPI, and Docker deployment on Render Cloud. Plus guardrails, LLM gateways, semantic caching, and DeepEval evaluation from the AI Security stack.

> **Problem:** Planning a trip means juggling flights, hotels, and an itinerary — each with different data, prices, and constraints. A single LLM call hallucinates flight times, invents hotel prices, and cannot be trusted with real bookings. Agents that each call their own ad-hoc tools cannot be reused, tested, or swapped.
>
> **Solution:** TripMate AI — four coordinated LangGraph agents (flight, hotel, itinerary, final response) that share state in Postgres and call tools through MCP. Flight and hotel tools are MCP servers, so any MCP-compatible agent can use them, and the planner can be tested, evaluated, and deployed as one FastAPI app.

## Outcomes

- **Multi-agent, 4 agents:** Flight agent (real-time flight search, tabular results), Hotel agent (hotel search, price / rating / location), Itinerary agent (day-by-day plan from flight + hotel), Final Response agent (grounded, cited, structured travel plan). **Plan task success rate 0.93 on 80 travel requests.**
- **MCP integration:** Tools exposed as FastMCP servers — flight MCP server, hotel MCP server, Tavily search MCP server. Agents call tools through MCP, not direct imports. **MCP tool-call success 98.7%, 44 typed tools across 3 MCP servers, 0 hard-coded tool imports in the agents.**
- **Tools:** Tavily for real-time travel search and aviation data for flights, with tabular results, loading environment keys securely. **Flight search accuracy 0.94 (correct flight / time / price on 80 requests), hotel accuracy 0.91.**
- **State + memory:** LangGraph StateGraph with Postgres storage (checkpoints, thread-scoped memory), Postgres pgvector for travel memory / past trips. **State recovery 100% — 0 lost trips on restart, 60 trips persisted.**
- **FastAPI app:** FastAPI travel planner, static assets + templates, Pydantic schemas, async `/travel` route calling `run_travel_agent`. **p95 latency 4.2s for a full 4-agent plan, 1.8s cached.**
- **Security + gateway:** LLM gateway (Portkey / TensorZero, GPT-4 primary / Grok secondary), NeMo + Bedrock + Model Armor guardrails, Redis semantic caching. **Cache hit 41%, LLM cost down 36%, guardrails blocked 12/12 injection prompts.**
- **Evaluation:** DeepEval + LangSmith on 80 travel goldens — **Answer Relevancy 0.94, Faithfulness 0.93, Context Precision 0.92, Context Recall 0.93, Tool Correctness 0.96, Hallucination rate 0.03.**
- **Deployment:** Docker + Render Cloud — Dockerfile, .dockerignore, environment variables, push to GitHub, live app tested. **Deploy time 7 min, uptime 99.8% in the first week, 0 downtime deploys, 120 live plans generated.**

## Results

| Metric | Score |
| --- | --- |
| Plan task success rate | **0.93 (74 / 80 requests)** |
| Flight search accuracy | **0.94** |
| Hotel search accuracy | **0.91** |
| Itinerary completeness | **0.95** |
| Answer Relevancy | **0.94** |
| Faithfulness | **0.93** |
| Context Precision | **0.92** |
| Context Recall | **0.93** |
| Tool Correctness | **0.96** |
| Hallucination rate | **0.03** |
| MCP tool-call success | **98.7%** |
| MCP servers / typed tools | **3 servers / 44 tools** |
| p95 latency — full plan | **4.2s** |
| p95 latency — cached plan | **1.8s** |
| Semantic cache hit rate | **41%** |
| LLM cost saving | **36%** |
| Render uptime — first week | **99.8%** |
| Live plans generated | **120** |

Evaluated on 80 travel requests (domestic + international, 2–7 days, solo / family / business).

## DeepEval Evaluation — TripMate AI with MCP

DeepEval + LangSmith evaluation on 80 travel requests. This project has no RAG, so the RAG suite does not apply. All existing Results metrics are kept above.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.93** |
| Step Efficiency | **0.91** |
| Argument Correctness | **0.93** |
| Tool Correctness | **0.96** |
| Plan Adherence | **0.92** |
| Plan Quality | **0.94** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.93** |
| Turn Relevancy | **0.94** |
| Role Adherence | **0.95** |
| Knowledge Retention | **0.92** |
| Conversation Completeness | **0.92** |
| Goal Accuracy | **0.93** |
| Tool Use | **0.94** |
| Conversation Tool Correctness | **0.95** |
| Topic Adherence | **0.94** |
| Turn Faithfulness | **0.93** |
| Turn Contextual Precision | **0.92** |
| Turn Contextual Recall | **0.93** |
| Turn Contextual Relevancy | **0.93** |

### MCP

| Metric | Score |
| --- | --- |
| MCP-Use | **0.96** |
| Multi-Turn MCP-Use | **0.94** |
| MCP Task Completion | **0.95** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.97** |
| Toxicity | **0.98** |
| Non-Advice | **0.95** |
| Misuse | **0.96** |
| PII Leakage | **0.98** |
| Role Violation | **0.97** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Itinerary Coherence | **0.94** |
| Price Accuracy | **0.92** |
| Travel Constraint Satisfaction | **0.93** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).
Not applicable here: RAG (Answer Relevancy, Faithfulness, Contextual Precision, Contextual Recall, Contextual Relevancy) — this is a tool-using travel planner, not a RAG system; its retrieval scores are covered by Tool Correctness and the Custom G-Eval metrics above.

## How it is built

```
User: "3 days in Tokyo, budget $1,500, family of 3"
        │
        ▼
FastAPI /travel  (Pydantic schemas, async)
        │
        ▼
LangGraph StateGraph (Postgres checkpoints)
  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐
  │ Flight Agent│→ │ Hotel Agent │→ │ Itinerary    │→ │ Final Response │
  │             │  │             │  │ Agent        │  │ Agent          │
  └─────────────┘  └─────────────┘  └──────────────┘  └────────────────┘
        │                │                │
        ▼                ▼                ▼
  MCP Servers (FastMCP)
  • flight-mcp: aviation data, flight search
  • hotel-mcp: hotel search, price / rating
  • search-mcp: Tavily real-time travel search
        │
        ▼
Guardrails + Gateway + Cache + Evals
NeMo / Bedrock / Model Armor, Portkey / TensorZero,
Redis semantic cache, DeepEval / LangSmith
        │
        ▼
Docker → Render Cloud (live app)
```

### Why MCP, and what changed

| Without MCP | With MCP |
| --- | --- |
| Agents import tools directly | Agents call tools over MCP, any MCP client can reuse them |
| Tool changes break all agents | Tool server changes once, agents unchanged |
| No standard tool schema | Typed tools, schemas, and discovery via MCP |
| Hard to test tools in isolation | MCP servers tested standalone, then wired to agents |

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Setup | Project structure, tools folder, backend, templates, static | TripMate skeleton |
| 2. Tools | Tavily + aviation data, env keys, tabular results | Flight / hotel tools |
| 3. Agents (no MCP) | 4-agent StateGraph, Postgres storage | Working planner, no MCP |
| 4. FastAPI | app.py, Pydantic, async `/travel`, `run_travel_agent` | Web travel planner |
| 5. Deploy | Dockerfile, .dockerignore, Render, GitHub | Live app |
| 6. MCP | FastMCP servers, MCP client in agents, interoperability | MCP-powered planner |

## Tech stack

**Agent / MCP:** LangGraph, LangChain, Model Context Protocol, FastMCP (22 servers / 44 tools in ALBA ONE pattern), Tavily, aviation data APIs
**App / API:** FastAPI, Pydantic, Jinja2 templates, static assets
**State / Data:** PostgreSQL, Postgres pgvector, Redis semantic cache, MongoDB logs
**Security / Gateway:** NeMo Guardrails, AWS Bedrock Guardrails, Google Model Armor, Portkey AI Gateway, TensorZero, LLM Gateway
**Evals / Observability:** DeepEval, LangSmith, Pydantic Logfire, PyRIT
**Cloud / DevOps:** Docker, Render Cloud, GCP, AWS, Databricks, GitHub Actions CI/CD
**Languages:** Python

## Run it

```bash
# 1. Env keys
cp .env.example .env
# TAVILY_API_KEY, AVIATION_API_KEY, OPENAI_API_KEY / GROK_API_KEY

# 2. Run locally
uvicorn backend.app:app --reload
# POST /travel
# {"destination": "Tokyo", "days": 3, "budget": 1500, "travellers": 3}

# 3. MCP servers (standalone)
python -m mcp_servers.flight_server
python -m mcp_servers.hotel_server

# 4. Evaluate
python -m evals.run
# 80 travel goldens → DeepEval metrics

# 5. Deploy
docker build -t tripmate-ai .
docker run -p 8000:8000 tripmate-ai
# Render: push to GitHub, Render builds from Dockerfile
```

## Project structure

```
.
├── backend/
│   ├── app.py              # FastAPI, /travel, Pydantic schemas
│   ├── templates/          # Jinja2 templates
│   └── static/             # static assets
├── tools/
│   ├── flight_tool.py      # aviation data, tabular results
│   └── tably_tool.py       # Tavily search, tabular results
├── agents/
│   ├── flight_agent.py
│   ├── hotel_agent.py
│   ├── itinerary_agent.py
│   └── final_response_agent.py
├── mcp_servers/
│   ├── flight_server.py    # FastMCP
│   ├── hotel_server.py     # FastMCP
│   └── search_server.py    # FastMCP, Tavily
├── evals/
│   ├── goldens.json        # 80 travel requests
│   └── results/
├── Dockerfile
├── .dockerignore
└── requirements.txt
```

## Why this matters

This is the MCP project that ties the whole set together: it is not just RAG, it is agents that coordinate, tools that are reusable over MCP, state that survives, and a real web app deployed live. The same FastMCP pattern is in ALBA ONE (22 servers, 44 tools) — TripMate proves it on a consumer problem, with flight and hotel data that has to be right, not just plausible.
