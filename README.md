# Hi, I'm Exeryze

**AI/ML Engineer building grounded, verifiable LLM systems: RAG agents, document AI, and evaluation pipelines.**

I focus on turning LLM and document parsing workflows into reliable, measurable software with deterministic verification, structured schemas, and production observability. Every system ships with offline evaluation suites, strict static typing, and inspectable telemetry.

[![Portfolio](https://img.shields.io/badge/Portfolio-exeryze.vercel.app-C9A66B?style=flat&logo=vercel&logoColor=white)](https://exeryze.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-Exryz-181717?style=flat&logo=github&logoColor=white)](https://github.com/Exryz)
[![helpdesk-agent](https://img.shields.io/badge/helpdesk--agent-RAG%20%2B%20MCP-0F766E?style=flat&logo=github&logoColor=white)](https://github.com/Exryz/helpdesk-agent)
[![docextract](https://img.shields.io/badge/docextract-Document%20AI-1D4ED8?style=flat&logo=github&logoColor=white)](https://github.com/Exryz/docextract)
[![Furi-Web](https://img.shields.io/badge/Furi--Web-Floorp%2012-7C3AED?style=flat&logo=firefox&logoColor=white)](https://github.com/Exryz/Furi-Web)

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Exryz/helpdesk-agent">helpdesk-agent</a></h3>
      <p><em>Production-style IT support agent combining hybrid RAG citations, MCP ticketing tools, and telemetry.</em></p>
      <ul>
        <li><strong>Hybrid Retrieval + Reranking:</strong> Combines BM25 and dense Qdrant/fastembed search with Reciprocal Rank Fusion and cross-encoder reranking (<code>hybrid_rerank</code> Hit@4 <strong>100.0%</strong>, MRR <strong>0.966</strong>; dense MRR <strong>0.982</strong> across 37 labelled queries).</li>
        <li><strong>Agent &amp; MCP Tooling:</strong> LangGraph workflow executing ticket operations over <code>stdio</code> MCP, with Playwright portal scraping/autofill and confirmation before ticket mutations.</li>
        <li><strong>Integrations &amp; Ops:</strong> SSE token streaming, Chainlit UI, HMAC-verified Slack/Teams webhooks, SLA breach detection, KB hot-reload watcher, and SQLite telemetry with InfluxDB export.</li>
        <li><strong>Quality:</strong> Backed by <strong>89 passing offline tests</strong> and GitHub Actions CI.</li>
      </ul>
      <p><sub><strong>Stack:</strong> Python, LangGraph, LiteLLM, FastAPI, Qdrant, fastembed, MCP, Playwright, SQLite, InfluxDB, Chainlit</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Exryz/docextract">docextract</a></h3>
      <p><em>Verified invoice and receipt Document AI pipeline pairing LLM extraction with deterministic financial checks.</em></p>
      <ul>
        <li><strong>Ingest &amp; Hybrid Layout:</strong> Magic-byte MIME validation, <code>pypdfium2</code> word bounding boxes, projection deskew, and CPU ONNX OCR fallback for scans.</li>
        <li><strong>Grounded Extraction &amp; Rules:</strong> LiteLLM Pydantic schema extraction with repair loop, bounding-box grounding, and deterministic <code>Decimal</code> math, tax, date, and ISO-7064 IBAN mod-97 validation.</li>
        <li><strong>Review Queue &amp; Delivery:</strong> Multi-signal field confidence, SQLModel state machine + audit log, FastAPI + Jinja2/HTMX review UI with clickable SVG bbox overlays, HMAC webhooks, and CSV/JSON export.</li>
        <li><strong>Verification &amp; Evals:</strong> Dockerized, <code>mypy --strict</code>, <strong>46 passing tests</strong>; <strong>100.0% fault-injection catch rate</strong> and <strong>99.1% bbox grounding coverage</strong> on the 24-document offline synthetic benchmark.</li>
      </ul>
      <p><sub><strong>Stack:</strong> Python, FastAPI, Pydantic, LiteLLM, pypdfium2, RapidOCR, SQLModel, Jinja2, HTMX, Docker, mypy</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Exryz/portfolio">portfolio</a> · <a href="https://exeryze.vercel.app">live</a></h3>
      <p><em>Interactive Next.js 15 App Router workbench in a dark painterly aesthetic, backed by live API sandboxes.</em></p>
      <ul>
        <li><strong>Live Route-Handler Sandboxes:</strong> Interactive <a href="https://exeryze.vercel.app/sandboxes/rag"><code>/sandboxes/rag</code></a> (BM25 + 10D cosine + RRF + <code>stdio</code> MCP) and <a href="https://exeryze.vercel.app/sandboxes/docextract"><code>/sandboxes/docextract</code></a> (OCR bbox canvas + 7 <code>BigInt</code> rules).</li>
        <li><strong>Architecture Deep Dives:</strong> 5-stage SSG pipeline explorers for <a href="https://exeryze.vercel.app/projects/helpdesk-agent"><code>helpdesk-agent</code></a> and <a href="https://exeryze.vercel.app/projects/docextract"><code>docextract</code></a> with verified eval ledgers and trade-offs.</li>
        <li><strong>Verification:</strong> TypeScript <code>--strict</code>, <strong>27 Vitest tests</strong>, and Node E2E smoke suite deployed on Vercel.</li>
      </ul>
      <p><sub><strong>Stack:</strong> TypeScript, Next.js 15, React 19, Tailwind CSS v4, Vitest, Vercel</sub></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Exryz/Furi-Web">Furi-Web</a></h3>
      <p><em>Custom Sousou no Frieren build for Floorp 12 with floating browser chrome, vertical tabs, and matching startpage.</em></p>
      <ul>
        <li><strong>Floating Browser Chrome:</strong> Minimal rounded viewport layout, centered URL pill, Sidebery v5 vertical tabs, and dark/light CSS themes.</li>
        <li><strong>Startpage Extension:</strong> Custom Blue Moon-weed new tab extension (<code>releases/frieren_startpage.xpi</code>) with clock, weather, search, and quicklinks.</li>
        <li><strong>Desktop Integration:</strong> Optional Floorp AutoConfig script and taskbar branding (<code>フリー・ウェブ</code>) with PowerShell/batch install helpers.</li>
      </ul>
      <p><sub><strong>Stack:</strong> CSS (userChrome / Sidebery), JavaScript, WebExtensions, Floorp AutoConfig, PowerShell</sub></p>
    </td>
  </tr>
</table>

---

## Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,ts,nextjs,fastapi,docker,githubactions,sqlite,postgres,git,linux&perline=10" alt="Core Tech Icons" />
</p>

| Category | Technologies |
|---|---|
| **Languages & Core** | Python 3.11, TypeScript, Pydantic, SQLModel |
| **AI & LLM** | LangGraph, LiteLLM, RAG, MCP (`stdio`), Gemini |
| **Retrieval & Vision** | Qdrant, BM25 (`rank-bm25`), FastEmbed, Cross-Encoder Reranking, `pypdfium2`, RapidOCR (ONNX) |
| **Backend & Web** | FastAPI, Next.js 15, React 19, Tailwind CSS, SSE Streaming, Webhooks (HMAC-SHA256), Playwright, Jinja2, HTMX |
| **Infra & Telemetry** | Docker, GitHub Actions, Vercel, SQLite, PostgreSQL, InfluxDB, Linux |
| **Testing & Quality** | `pytest`, `mypy --strict`, `ruff`, Vitest, Git |

---

## GitHub Metrics

<p align="center">
  <img width="370" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Exryz&theme=tokyonight" alt="Exryz GitHub Stats" />
  <img width="370" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Exryz&theme=tokyonight" alt="Exryz Most Commit Languages" />
</p>
<p align="center">
  <img width="744" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Exryz&theme=tokyonight" alt="Exryz GitHub Profile Details" />
</p>
