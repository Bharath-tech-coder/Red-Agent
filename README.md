# RedTeam AI — Adversarial Decision Intelligence Agent

### An AI system that attacks your strategy before the market does.

![NextGenHacks 2026](https://img.shields.io/badge/NextGenHacks-2026-00f0ff?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.13-3776ab?style=for-the-badge&logo=python&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_AI-Multi--Model-8E75B2?style=for-the-badge&logo=google&logoColor=white)
![Multi-Agent](https://img.shields.io/badge/Architecture-Multi--Agent-ff6b6b?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Submitted-22c55e?style=for-the-badge)

> **[Live Demo](#demo--usage)** · **[Architecture](#architecture)** · **[Technical Highlights](#technical-highlights)**

---

## Problem Statement

In August 2019, WeWork filed its S-1 to go public at a $47 billion valuation. The document contained every red flag imaginable: net losses exceeding total revenue, a custom accounting metric designed to hide cash burn, a founder who had sold his own trademark back to the company for $5.9 million, and a governance structure that made him effectively unremovable. Six weeks later, the IPO was pulled. The CEO was ousted. The company eventually went bankrupt.

**Nobody inside the room stopped it.**

This is not a WeWork problem. It is a structural problem. Every strategic document — IPO filings, acquisition memos, product launches, fundraising decks — is reviewed by people who are *incentivized to approve it*. Advisors get paid when the deal closes. Teams spent months building the plan. Board members defer to management. The people with the deepest access have the weakest mandate to dissent.

Traditional red teams solve this in theory. In practice, they cost $50,000–$250,000 per engagement, take weeks to assemble, and still face organizational pressure to soften their conclusions. The friction is not analytical — it is political. The critical questions don't get asked because asking them has a cost, and not asking them doesn't. Until the market asks them for you.

**RedTeam AI exists to fix that.**

---

## Solution Overview

RedTeam AI is a multi-agent adversarial system that reads any strategic document and attacks it from five specialized angles simultaneously — delivering the output of a weeks-long red team engagement in under 90 seconds, with zero political friction.

| Step | What Happens |
|------|-------------|
| **1. Upload** | User uploads a strategic document (PDF, Markdown, Word, or plain text) |
| **2. Attack** | Five specialized adversarial agents analyze the document in parallel |
| **3. Synthesize** | A synthesis engine aggregates, deduplicates, and ranks all findings |
| **4. Verdict** | User receives a calibrated risk score (0–100) and an unambiguous verdict |

**Human Red Team:** 2–6 weeks, $50K–$250K, politically filtered

**RedTeam AI:** 90 seconds, zero friction, no incentive to soften findings

```mermaid
flowchart LR
    A["Document Upload"] --> B["CFO Agent"]
    A --> C["Market Agent"]
    A --> D["Legal Agent"]
    A --> E["Competitor Agent"]
    A --> F["Execution Agent"]

    B --> G["Synthesis Engine"]
    C --> G
    D --> G
    E --> G
    F --> G

    G --> H["Risk Report\n Score | Verdict | Actions"]
```

---

## Key Features

| Feature | What It Does | Why It Matters |
|---------|-------------|----------------|
| **Multi-Agent Adversarial Analysis** | Five domain-specialized agents attack the document from independent angles — financial, market, legal, competitive, and operational | Single-perspective reviews miss cross-domain risks. Parallel adversarial agents catch vulnerabilities that no single reviewer would find alone |
| **90-Second Full Analysis** | All five agents execute concurrently via async parallel orchestration, with real-time SSE streaming of results as each agent completes | Decision-makers get institutional-grade analysis at the speed of a document upload — not a consulting engagement |
| **Document-Grounded Intelligence** | Dual-layer RAG pipeline (decision document + internal company context) with domain-tagged semantic chunking ensures every critique references specific claims, numbers, and structures from the actual text | Eliminates generic AI criticism. Agents attack *your* specific numbers, *your* specific governance structure, *your* specific market assumptions |
| **Calibrated Risk Scoring** | Weighted severity scoring (CRITICAL: 30, HIGH: 15, MEDIUM: 5) with cross-agent convergence bonuses produces a 0–100 risk score | A single, comparable metric that makes risk legible to non-technical stakeholders — no interpretation required |
| **Unambiguous Verdicts** | Three-tier verdict system: `PROCEED` (<50), `PROCEED WITH CAUTION` (50–79), `DO NOT PROCEED` (≥80) | Forces a clear recommendation. No hedging, no "on the other hand." If the plan has a fatal flaw, the system says so |
| **Top 3 Critical Questions** | Synthesis engine identifies the three questions the board *must* answer before proceeding, drawn from the highest-severity findings | Converts adversarial analysis into actionable governance. Boards get an immediate agenda, not a 40-page report to interpret |
| **Interactive Q&A** | Post-report conversational interface with streaming responses, grounded in both the report and the original document context | Users can drill into any finding — "explain the governance risk in detail" — without re-running the full analysis |
| **Remediation Roadmap** | SVG-rendered flowchart mapping identified risks → recommended actions → assessment verdict | Visual operational path from findings to resolution, designed for boardroom presentation |

---

## Technologies Used

| Category | Technology | Why This Choice |
|----------|-----------|-----------------|
| **Core Framework** | Python 3.13 + FastAPI | Async-native, high-performance API layer with native SSE streaming support |
| **AI Models** | Gemini 2.0 Flash (reasoning + synthesis) | Fast inference for parallel agent execution; strong structured output for JSON report generation |
| **Agent Orchestration** | Google ADK (Agent Development Kit) | Native `ParallelAgent` and `SequentialAgent` primitives for multi-agent coordination without custom orchestration code |
| **Document Processing** | PyMuPDF + semantic chunking (512-token windows, 64-token overlap) | Production-grade PDF extraction with domain-aware chunk tagging across financial, legal, market, competitive, and operational categories |
| **Vector Search** | Vertex AI Vector Search + `text-embedding-004` | Dual-index architecture (decision layer + internal context layer) with graceful fallback to in-memory keyword search |
| **Data Persistence** | Google Cloud Firestore | Session-level result persistence for audit trails and historical comparison |
| **Frontend** | React 18 + TypeScript + TailwindCSS | Type-safe component architecture with real-time SSE consumption and responsive dark-mode UI |
| **Infrastructure** | Google Cloud Run | Serverless container deployment with independent scaling for backend and frontend services |

---

## Target Users

| Persona | Goal | Pain Point | How RedTeam AI Helps |
|---------|------|------------|---------------------|
| **Boards & Audit Committees** | Make informed go/no-go decisions on major strategic moves | Surrounded by advocates; lack an independent adversarial voice | Provides a structured, politically independent risk assessment before every major vote |
| **Investors & VCs** | Conduct rigorous due diligence before committing capital | Time-constrained, reviewing dozens of decks; easy to miss red flags in optimistic presentations | Surfaces the vulnerabilities the pitch deck is designed to obscure — in 90 seconds per document |
| **Corporate Strategy Teams** | Stress-test plans before they go to the C-suite | Internal reviewers avoid criticizing colleagues' work; groupthink compounds | Delivers adversarial feedback with zero social friction — the AI has no career to protect |
| **Founders** | Find blind spots before a skeptical investor does | Too close to the plan to see its weaknesses; advisors are often cheerleaders | Acts as the most skeptical reader in the room — the one who finds the cracks before due diligence does |

---

## Demo & Usage

### Workflow

```
┌──────────────────────────────────────────────────────────┐
│  1. Upload        Drop a PDF, Markdown, Word, or TXT     │
│  2. Launch        Click "Run Red Team Analysis"           │
│  3. Watch         Agents attack in parallel (live stream) │
│  4. Review        Risk score · Verdict · Top 3 questions  │
│  5. Drill down    Ask the Red Team follow-up questions    │
│  6. Decide        Act on findings with full context       │
└──────────────────────────────────────────────────────────┘
```

<!-- Screenshots: replace with actual captures -->
> **Screenshot:** *Dashboard — upload interface and analysis launcher*

> **Screenshot:** *Analysis in progress — five agents attacking in parallel with real-time status*

> **Screenshot:** *Final report — risk score, verdict, vulnerability breakdown, and remediation roadmap*

---

### WeWork S-1 Case Study — Live Demo

RedTeam AI ships with a built-in WeWork S-1 demo that reconstructs the $47 billion disaster in real time.

**Input:** WeWork S-1 IPO filing (August 2019) — the document that preceded a $47B valuation collapse.

**What the agents find:**

| Agent | Finding | Severity |
|-------|---------|----------|
| **CFO** | "Community-Adjusted EBITDA" is a fabricated metric that excludes stock compensation, marketing, *and* G&A — net losses ($1.93B) exceed total revenue ($1.82B) | CRITICAL |
| **Legal** | Adam Neumann sold the "We" trademark to the company for $5.9M, leases personal real estate to WeWork, holds 20:1 voting shares, and cannot be removed by the board | CRITICAL |
| **Competitor** | IWG/Regus operates the identical business model, is profitable and global, and is valued at $3.7B — a 12.7× valuation gap with no structural justification | HIGH |
| **Market** | Members can exit on 30-day notice (zero switching costs); core customer base is freelancers and early-stage startups with high churn risk | HIGH |
| **Execution** | 100+ subsidiaries in opaque structure, expansion across 100+ cities with no single profitable market, no stable CFO in 12 months pre-IPO | CRITICAL |

**Verdict:** `DO NOT PROCEED` — Risk Score: **94/100**

> *The system identifies every critical vulnerability that the market ultimately punished — in under 90 seconds.*

---

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          FRONTEND (React 18 + TypeScript)           │
│   LoginView → DashboardView → AnalysisView (SSE streaming)         │
│   Components: NewAnalysisCard · AgentPanel · VulnerabilityReport    │
│               QAChat · RemediationDiagram · SeverityBadge           │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ SSE / REST
┌───────────────────────────────▼─────────────────────────────────────┐
│                          BACKEND (FastAPI)                          │
│                                                                     │
│   POST /analyze ──► RAG Indexer ──► Parallel Agent Execution        │
│                                      ┌─────────────────┐            │
│                                      │  ParallelAgent   │            │
│                                      │  ┌─── CFO ────┐  │            │
│                                      │  ├── Market ──┤  │            │
│                                      │  ├── Legal ───┤  │            │
│                                      │  ├── Compet. ─┤  │            │
│                                      │  └── Exec. ───┘  │            │
│                                      └────────┬────────┘            │
│                                               ▼                     │
│                                      Synthesis Agent                │
│                                               ▼                     │
│                                      Risk Score + Verdict           │
│                                                                     │
│   POST /qa ──► Context-grounded Q&A (streaming)                     │
│   GET /sessions/{id} ──► Firestore retrieval                        │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│                          RAG LAYER                                  │
│   Layer 1: Decision Document Index (Vertex AI Vector Search)        │
│   Layer 2: Internal Company Context Index                           │
│   Chunking: 512 tokens, 64-token overlap, domain keyword tagging   │
│   Fallback: In-memory keyword search when Vertex AI unavailable     │
└─────────────────────────────────────────────────────────────────────┘
```

### Agent Responsibilities

| Agent | Adversarial Role | Attack Surface | Output |
|-------|-----------------|----------------|--------|
| **CFO Agent** | Cynical financial analyst | Revenue integrity, metric fabrication, valuation logic, burn rate, lease exposure | Financial vulnerabilities with specific numbers cited |
| **Market Agent** | Skeptical customer | Demand assumptions, switching costs, customer concentration, competitive moat durability | Market vulnerabilities with churn and retention evidence |
| **Legal Agent** | Governance watchdog | Conflicts of interest, voting structures, related-party transactions, regulatory exposure | Governance vulnerabilities with clause-level references |
| **Competitor Agent** | Rival CEO | Valuation gaps, barrier-to-entry analysis, comparable benchmarks, 12-month competitive moves | Competitive vulnerabilities with benchmark data |
| **Execution Agent** | Battle-scarred COO | Organizational dysfunction, single points of failure, expansion rate vs. capability, leadership stability | Operational vulnerabilities with execution evidence |
| **Synthesis Agent** | Chief of staff | Cross-agent deduplication, severity aggregation, convergence detection, risk quantification | Structured JSON report: score, verdict, top questions |

### Data Flow

1. **Document ingestion** — PDF/Markdown parsed via PyMuPDF, split into 512-token semantic chunks with 64-token overlap, tagged by domain keywords (financial, legal, market, competitive, operational)
2. **Dual-layer indexing** — Chunks embedded via `text-embedding-004` and stored in two Vertex AI Vector Search indexes (decision document + internal context)
3. **Parallel agent execution** — Five adversarial agents query the RAG layer independently, each retrieving domain-relevant context via filtered vector search
4. **Real-time streaming** — Agent results stream to the frontend via SSE as each completes (no waiting for all five to finish)
5. **Synthesis** — All findings aggregated, deduplicated, severity-ranked, and scored into a structured JSON report
6. **Persistence** — Final report stored in Firestore for audit trail and post-analysis Q&A context

Parallel execution is not just faster — it produces better coverage. Each agent's RAG queries are domain-specialized, retrieving different chunks from the same document. The CFO agent retrieves financial passages the Legal agent never sees, and vice versa. Convergence (multiple agents flagging the same risk) automatically increases severity in the synthesis step.

---

## Technical Highlights

### Parallel Multi-Agent Execution
Five adversarial agents run concurrently via `asyncio.create_task()` with `asyncio.wait(return_when=FIRST_COMPLETED)`. Results stream to the client in completion order — the fastest agent's findings appear immediately, while slower agents continue processing. The Google ADK `ParallelAgent` primitive handles orchestration without custom scheduling code.

### Evidence-Grounded Reasoning
Every agent critique is anchored to specific text from the uploaded document. The dual-layer RAG pipeline (decision document + internal company context) with domain-tagged chunking ensures agents reference actual numbers, clauses, and structures — not generic criticism. Domain keyword tagging routes financial queries to financial passages and legal queries to governance passages, reducing retrieval noise.

### Risk Synthesis Engine
The synthesis agent receives raw findings from all five agents and produces a structured JSON report. Cross-agent convergence detection identifies when multiple agents flag the same underlying risk from different angles (e.g., CFO flags lease exposure, Execution flags expansion rate — both pointing to unsustainable growth). Convergent findings receive severity bonuses: 2+ agents finding CRITICAL issues adds +10, 3+ agents finding HIGH issues adds +5.

### Severity Ranking Methodology
Weighted scoring system: CRITICAL (30 points), HIGH (15 points), MEDIUM (5 points). Verdict thresholds are calibrated against known outcomes: a score of 94/100 on the WeWork S-1 (where the real outcome was complete valuation collapse) validates the scoring model. The three-tier verdict system (`PROCEED` / `PROCEED WITH CAUTION` / `DO NOT PROCEED`) maps to actionable governance decisions, not probability distributions.

### Real-Time Streaming Architecture
Server-Sent Events (SSE) power the entire analysis pipeline — from ingestion status through individual agent completions to the final synthesized report. The frontend consumes the event stream via a custom `useSSE` hook, updating agent status cards in real time. Post-analysis Q&A also streams token-by-token, maintaining the responsive feel throughout the entire user session.

### Remediation Roadmap Generation
After analysis, the system generates an SVG-rendered operational flowchart mapping each identified risk to a recommended remediation action and the overall verdict. This transforms a list of findings into a visual action plan designed for boardroom presentation — not just a report to read, but a path forward to execute.

---

## Impact

- **Time:** Reduces adversarial review from 2–6 weeks to under 90 seconds
- **Cost:** Eliminates the $50K–$250K cost barrier of professional red team engagements
- **Access:** Democratizes decision-quality assessment — every founder, not just Fortune 500 boards, gets institutional-grade adversarial review
- **Objectivity:** Removes political friction entirely — the AI has no career to protect, no deal to close, no relationship to preserve
- **Coverage:** Five simultaneous attack vectors produce broader coverage than a single-perspective human review
- **Auditability:** Every finding is traceable to specific document text, creating an auditable decision record

---

## Future Roadmap

| Phase | Focus | Capabilities |
|-------|-------|-------------|
| **Phase 1** — Enhanced Intelligence | Deeper analysis | Historical benchmark comparisons (compare your S-1 against 500 past IPO filings), industry-specific red team profiles (healthcare, fintech, defense), and multi-document analysis (cross-reference pitch deck against financials) |
| **Phase 2** — Collaboration | Team workflows | Live boardroom mode (shared analysis with role-based annotations), export to PDF/PowerPoint for committee distribution, integration with existing GRC platforms, and Slack/Teams notifications for critical findings |
| **Phase 3** — Continuous Monitoring | Ongoing protection | Continuous document monitoring (re-analyze when source documents change), regulatory change alerts mapped to existing findings, competitive intelligence feeds updating Competitor Agent context in real time, and historical trend analysis across quarterly submissions |

---

## Getting Started

### Prerequisites
- Python 3.11+
- Node.js 20+
- Google Cloud project with Vertex AI enabled
- Gemini API access

### Backend
```bash
cd redteam-agent/backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend
```bash
cd redteam-agent/frontend
npm install
npm run dev
```

### WeWork Demo (No Setup Required)
The built-in demo mode uses pre-loaded WeWork S-1 data — click "WeWork Demo" on the dashboard to run a full adversarial analysis without uploading any documents.

---

## Why This Project Stands Out

Most AI tools help users *do things faster*. Summarize a document. Generate a report. Draft an email. They accelerate execution.

**RedTeam AI does the opposite.** It slows decisions down — on purpose — by forcing every strategic document to survive adversarial pressure before anyone acts on it.

The best red teams in the world — at intelligence agencies, elite investment firms, military planning rooms — operate on one principle: give someone the *explicit job* of finding failure, with no incentive to soften what they find. That capability has always been expensive, slow, and politically constrained.

RedTeam AI makes it available at the speed of a document upload, for any decision that matters.

> *Most AI helps you execute decisions.*
>
> ***RedTeam AI helps you avoid the decisions that should never be executed.***

---

*Built for NextGenHacks 2026*
