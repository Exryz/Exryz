# Exeryze

AI/ML engineer building retrieval systems, MCP tool workflows, and deterministic verification layers around LLMs. Focused on typed schemas, reproducible offline evaluation suites, and interactive tooling.

- Portfolio: [exeryze.vercel.app](https://exeryze.vercel.app)
- Live Sandboxes: [RAG + MCP](https://exeryze.vercel.app/sandboxes/rag) · [DocExtract Validator](https://exeryze.vercel.app/sandboxes/docextract)

## Projects

### [portfolio](https://github.com/Exryz/portfolio) ([live](https://exeryze.vercel.app))
Interactive Next.js 15 App Router portfolio with live route-handler sandboxes and architecture deep dives (`TypeScript --strict`, Vitest, E2E smoke tests).

### [helpdesk-agent](https://github.com/Exryz/helpdesk-agent)
IT support agent combining Okapi BM25 lexical search, embedded Qdrant dense vectors, RRF (`k=60`), and MiniLM cross-encoder reranking with LangGraph routing, `stdio` MCP ticket tools, Playwright portal automation, SSE streaming, and SQLite/InfluxDB telemetry.
- Retrieval eval (37 labelled queries): `100.0%` Hit@4, `0.982` dense MRR, `0.966` hybrid rerank MRR
- Verified by 89 offline `pytest` + Chromium Playwright tests

### [docextract](https://github.com/Exryz/docextract)
Invoice and receipt Document AI pipeline pairing `pypdfium2` + CPU ONNX `RapidOCR` layout parsing and `[0, 1]` bbox grounding with a Pydantic repair loop, exact `Decimal` financial rules, ISO-7064 IBAN mod-97 checks, and a FastAPI + Jinja2/HTMX review queue.
- Offline synthetic pipeline check (24 docs): `100.0%` fault-injection catch rate, `99.1%` bbox grounding coverage
- Checked with `mypy --strict`, `ruff`, Docker, and 46 `pytest` tests

### [Furi-Web](https://github.com/Exryz/Furi-Web)
Custom *Sousou no Frieren* build for Floorp 12 featuring floating browser chrome, auto-expanding Sidebery vertical tabs, and a matching startpage extension.

## Stack

- **Languages & Web:** Python, TypeScript, Next.js, FastAPI, Pydantic, Jinja2, HTMX
- **AI & Retrieval:** LangGraph, LiteLLM, MCP (`stdio`), Qdrant, `rank-bm25`, FastEmbed, Cross-Encoder Reranking, RapidOCR (ONNX), `pypdfium2`, Playwright
- **Storage, Tooling & CI:** SQLModel, SQLite, InfluxDB, Docker, GitHub Actions, `pytest`, `mypy`, `ruff`, Vitest
