<!--
  CHAM.AI — AURORA GLASS PROJECT README
  ─────────────────────────────────────
  Dark:  #0b1220 panel · #f5f7ff text · blue #0a84ff · cyan #64d2ff
  Light: #f7f9fc page · #141a24 text · blue #0066cc
  Rhythm: hero → badges → hackathon → what → journeys → features →
          agent council → architecture → stack → quickstart → env →
          testing → docs → license.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img alt="Cham.ai — AI-powered wealth collective with community savings circles, gig escrow, and PayPal payouts governed by an AI agent council" src="./assets/hero.svg" width="100%">
</picture>

<br/>

<div align="center">

[![PayPal AI Hackathon 2026](https://img.shields.io/badge/PayPal%20AI%20Hackathon-2026-003087?style=for-the-badge&logo=paypal&logoColor=white)](HACKATHON_SUBMISSION.md)
[![Next.js 14](https://img.shields.io/badge/Next.js-14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![LangChain](https://img.shields.io/badge/LangChain-OpenAI-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://www.langchain.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![PayPal](https://img.shields.io/badge/PayPal%20Payouts-PYUSD-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://developer.paypal.com/)
[![MCP](https://img.shields.io/badge/MCP%20%2B%20ACP-agent%20discovery-6E56CF?style=for-the-badge)](SPEC-mcp-server.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-0a84ff?style=for-the-badge)](LICENSE)

</div>

<br/>

> **Cham.ai** reimagines the traditional community savings circle (chama / tontine) for the digital age — pooling money, deciding together through an AI financial copilot and a three-agent governance council, and settling instantly with **PayPal Payouts** and **PYUSD**.

**Built for:** PayPal AI Hackathon 2026 · Category: *Best Use of PayPal + AI*

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ what-it-is`

| Primitive | What it does |
|---|---|
| **Savings circles** | Members contribute on a schedule into a shared ledger; funds are distributed by transparent rules |
| **Investment pools** | Treasury is allocated by AI recommendations with human approval |
| **Gig escrow** | Payments locked per milestone and released on approval — with AI-assisted dispute resolution |
| **AI financial copilot** | LangChain agent on OpenAI models for recommendations, risk analysis, and planning |
| **Agent council** | Trust, Compliance, and Treasury agents vote before any money moves |
| **Agentic commerce** | MCP server + ACP discovery manifest expose financial tools to external AI assistants |

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ core-journeys`

```mermaid
flowchart LR
    A["1 · Open a circle<br/>name · amount · cadence · invite link"] --> B["2 · Contribute<br/>PayPal Checkout + webhook confirmation"]
    B --> C["3 · Agent proposes split"]
    C --> D{"4 · Agent Council<br/>Trust · Compliance · Treasury"}
    D -->|"consensus"| E["5 · Human approves once"]
    D -->|"reject"| C
    E --> F["6 · PayPal Payouts settles<br/>PYUSD on Arbitrum / Solana"]
    F --> G["Receipts for every member"]
```

Every step produces a shared ledger entry — no spreadsheets, no manual reconciliation.

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ the-agent-council`

Three specialist agents deliberate on every transaction and vote before execution:

<table>
<tr>
<td width="33%" valign="top">

### 🛡️ Trust Agent
Scores members on contribution history, community feedback, and behavioural patterns.

</td>
<td width="33%" valign="top">

### ⚖️ Compliance Agent
Checks PayPal's regulatory constraints and screens for fraud patterns.

</td>
<td width="33%" valign="top">

### 🏦 Treasury Agent
Verifies fund availability and PYUSD stablecoin liquidity.

</td>
</tr>
</table>

> Streamed in real time to the UI (`POST` deliberation via SSE) — the user watches each agent think, vote, and reach consensus.

```mermaid
sequenceDiagram
    participant U as Circle Member
    participant C as Copilot
    participant T as Trust Agent
    participant K as Compliance Agent
    participant R as Treasury Agent
    participant P as PayPal

    U->>C: Request distribution
    C->>T: Analyze member trust
    C->>K: Check regulatory + fraud rules
    C->>R: Verify PYUSD / fund liquidity
    T-->>C: APPROVE / REJECT
    K-->>C: APPROVE / REJECT
    R-->>C: APPROVE / REJECT
    C->>U: Consensus + proposed split
    U->>P: One-tap approval
    P-->>U: Payout receipts
```

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ features`

- **Circle management** — invite links, shared ledger from minute one, contribution cadence
- **PayPal Checkout** — webhook signature validation and idempotent confirmation
- **Payouts API** — batch distributions to members with automatic receipts
- **PYUSD stablecoin** — USD-pegged settlement on Arbitrum / Solana
- **Gig milestone escrow** — lock per milestone, release on approval, AI dispute resolution
- **AI copilot** — streaming chat with financial tools (`/copilot` workspace)
- **Trust scoring engine** — dynamic reputation, unit-tested (`trust-score.test.ts`)
- **MCP server** — SSE transport + `llms.txt` manifest, API-key auth, rate limits
- **ACP discovery** — `.well-known/agentic-commerce.json` exposes the platform to external agents
- **Analytics** — treasury performance, contribution rhythm, member growth (Recharts)
- **Auth** — Neon Better Auth with signup, login, password reset, and middleware-protected routes
- **Accessibility-first** — semantic HTML, aria-labels on icon buttons, focus-visible rings, `prefers-reduced-motion` honoured

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ architecture`

```mermaid
flowchart LR
    subgraph WEB["Next.js 14 App Router"]
        L["Landing<br/>GSAP + liquid glass"]
        D["Dashboard<br/>communities · copilot · gigs · analytics"]
        API["API routes<br/>Zod-validated"]
    end

    subgraph PY["FastAPI backend/main.py"]
        COP["Copilot<br/>LangChain + OpenAI"]
        COUNCIL["Agent Council<br/>Trust · Compliance · Treasury"]
        SKILL["CommunitySavingsSkill<br/>trust + distribution logic"]
    end

    subgraph DATA["Data"]
        PG[("PostgreSQL · Neon<br/>Drizzle ORM")]
        REDIS[("Upstash Redis<br/>cache + limits")]
        SB[("Supabase<br/>storage")]
    end

    subgraph PAY["Payments"]
        PP["PayPal REST SDK<br/>Checkout · Payouts · Webhooks"]
        USD["PYUSD stablecoin"]
    end

    ACP["MCP server + ACP manifest<br/>external AI agents"]

    L --> D --> API
    API --> PG
    API --> REDIS
    API --> PP
    API --> COP
    COP --> COUNCIL --> SKILL
    COUNCIL --> PP
    PP --> USD
    ACP --> API
```

| Workspace | Path | Purpose |
|---|---|---|
| Landing | `src/app/page.tsx` | Marketing site — hero, features, pricing, FAQ, trust bar |
| Dashboard | `src/app/(dashboard)/dashboard` | Circle overview and actions |
| Communities | `src/app/(dashboard)/communities` | Create circles, contribute, distribute |
| Copilot | `src/app/(dashboard)/copilot` | AI financial chat + agent council |
| Gigs | `src/app/(dashboard)/gigs` | Milestone escrow |
| Analytics | `src/app/(dashboard)/analytics` | Treasury + growth charts |
| Agent surface | `src/app/api/mcp/*`, `.well-known/agentic-commerce.json` | MCP + ACP |

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ stack`

| Layer | Technology | Purpose |
|---|---|---|
| Framework | Next.js 14 (App Router), React 18, TypeScript | SSR + type-safe UI |
| Styling | Tailwind CSS, shadcn/ui, Radix primitives | Design system |
| Motion | GSAP, Framer Motion | Scroll reveals, transitions (reduced-motion safe) |
| Charts | Recharts | Treasury + analytics |
| AI | LangChain + OpenAI (GPT-4o class) | Copilot, agent council |
| AI backend (demo) | FastAPI + LangChain (`backend/main.py`) | Streaming deliberation + tools |
| Payments | PayPal REST SDK, Payouts, PYUSD | Checkout, payouts, stablecoin |
| Database | PostgreSQL (Neon) + Drizzle ORM | Relational ledger |
| Cache | Upstash Redis | Query cache + rate limits |
| Auth | Neon Better Auth, Supabase | Sessions + user management |
| Agent discovery | MCP (SSE), ACP manifest | External agent access |
| Testing | Vitest, Testing Library, Playwright | Unit, component, E2E |

<div align="center">
<img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,fastapi,python,postgres,redis,supabase,git" height="40" alt="Next.js, React, TypeScript, Tailwind, FastAPI, Python, PostgreSQL, Redis, Supabase">
</div>

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ quickstart`

```bash
git clone https://github.com/Veeresh-Math/chama-ai.git
cd chama-ai
npm install

cp .env.example .env.local        # fill in the variables below
npm run db:push                   # push Drizzle schema to Neon Postgres
npm run dev                       # http://localhost:3000
```

**Python agent backend (optional — streaming agent council):**

```bash
pip install -r requirements.txt
uvicorn backend.main:app --reload --port 8000
```

<details>
<summary><b>Environment variables</b></summary>
<br/>

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string (Neon) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anonymous key |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key |
| `OPENAI_API_KEY` | OpenAI key for the LangChain agent |
| `PAYPAL_MODE` | `sandbox` or `production` |
| `PAYPAL_CLIENT_ID` | PayPal REST client ID |
| `PAYPAL_CLIENT_SECRET` | PayPal REST client secret |
| `PAYPAL_WEBHOOK_ID` | PayPal webhook ID |
| `NEON_AUTH_BASE_URL` | Neon Better Auth base URL |
| `NEON_AUTH_COOKIE_SECRET` | Auth cookie signing secret |

> Never commit real credentials — keep them in `.env.local` (git-ignored).

</details>

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ testing`

```bash
npm test              # Vitest unit + integration suites
npm run test:e2e      # Playwright end-to-end
npm run test:mcp      # MCP protocol tests only
npm run typecheck     # tsc --noEmit
npm run lint          # next lint
```

Suites cover auth, dashboard, homepage discovery, communities, gigs, trust scoring, MCP server/SSE protocol, llms.txt, and integration flows.

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

## `$ docs`

| Document | What's inside |
|---|---|
| [PRODUCT.md](PRODUCT.md) | Product spec, personas, journeys, success metrics |
| [DESIGN.md](DESIGN.md) | Visual system, tokens, accessibility rules |
| [HACKATHON_SUBMISSION.md](HACKATHON_SUBMISSION.md) | Submission checklist + integration highlights |
| [DEMO_SCRIPT.md](DEMO_SCRIPT.md) | 3-minute demo walkthrough |
| [SPEC-mcp-server.md](SPEC-mcp-server.md) | MCP server protocol specification |
| [SPEC-trust-score-util.md](SPEC-trust-score-util.md) | Trust scoring algorithm spec |
| [docs/](docs/) | MCP inspector notes + security review |

<details>
<summary><b>Demo walkthrough</b></summary>

1. **Create account → start circle** — register, name the circle, set contribution amount and cadence, invite members by link.
2. **Members contribute → trust scoring** — contributions land in the shared ledger; trust scores update dynamically.
3. **AI analyses treasury → council consensus** — the copilot proposes a split; Trust, Compliance, and Treasury agents deliberate and vote.
4. **Approve → PayPal payout executes** — one human approval triggers PayPal Payouts / PYUSD settlement with receipts.

</details>

<br/>

## `$ project-map`

```
chama-ai/
├── src/
│   ├── app/
│   │   ├── page.tsx                 # Landing
│   │   ├── (dashboard)/             # dashboard · communities · copilot · gigs · analytics
│   │   ├── api/                     # communities · copilot · gigs · mcp · users · analytics
│   │   ├── .well-known/agentic-commerce.json/   # ACP discovery
│   │   └── login · signup · reset-password · settings
│   ├── components/
│   │   ├── landing/                 # hero · features · pricing · FAQ · trust bar
│   │   ├── ui/                      # shadcn/ui primitives
│   │   └── animations/              # GSAP FadeIn · ScrollReveal · Stagger
│   ├── db/                          # Drizzle schema
│   ├── lib/                         # utils, auth, helpers
│   └── tests/                       # Vitest suites
├── backend/main.py                  # FastAPI agent council + PayPal flows
├── backend/requirements.txt
├── docs/                            # MCP spec, security review
├── landing-page/                    # Standalone landing variant
├── design/tokens.json               # Design tokens
├── playwright.config.ts
├── drizzle.config.ts
├── package.json
└── README.md
```

<br/>

<img src="https://raw.githubusercontent.com/Veeresh-Math/Veeresh-Math/main/assets/divider.svg" width="100%" alt="">

<div align="center">

### 💡 Design principle

> Real money demands real trust — **AI proposes, agents verify, humans approve.**

**MIT Licence** · Built for the **PayPal AI Hackathon 2026**

<sub>Designed &amp; built by <strong>Veeresh Math</strong> · 2026 · Aurora Glass system</sub>

</div>
