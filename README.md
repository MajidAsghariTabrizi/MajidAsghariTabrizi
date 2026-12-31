<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile/hero-dark.svg">
  <img src="assets/profile/hero-light.svg" alt="Majid Asghari Tabrizi — Product and Technology Leader. Marketplace Economics, AI Systems, Platform Architecture. I turn complex business problems into measurable products and dependable systems." width="100%">
</picture>

# Majid Asghari Tabrizi

**Product & Technology Leader** — Marketplace Economics · AI Systems · Platform Architecture

I work at the boundary between product economics and system architecture: marketplace monetization and retail media on one side, agent infrastructure and verifiable execution on the other. I build the systems myself so strategy and implementation share the same evidence.

[Quantiviq](https://quantiviq.xyz/) · [Leadership & Résumé](https://quantiviq.xyz/leadership) · [LinkedIn](https://www.linkedin.com/in/majid-asghari/) · [Selected Systems](#03--selected-systems) · [majid@quantiviq.xyz](mailto:majid@quantiviq.xyz)

---

## 01 — Identity

I am the founder of [Quantiviq](https://quantiviq.xyz/), a studio focused on AI-native product and engineering decisions. My background combines senior product leadership in e-commerce, marketplace, and ad-tech domains (sanitized; no employer names, dates, or internal figures published here) with hands-on systems engineering in agent context, model routing, verification, and decision systems.

The common thread is a single thesis: **economics before features, evidence before assumptions, reliability before automation.**

---

## 02 — What I Do

| Domain | Focus | Selected evidence |
|---|---|---|
| **Product & Marketplace Systems** | Marketplace monetization, retail media, vendor ecosystems, platform incentives, and product strategy with economic responsibility. | [Quantiviq leadership](https://quantiviq.xyz/leadership) · [Marketplace monetization note](https://quantiviq.xyz/en/insights/marketplace-monetization-incremental-value) |
| **AI & Agent Infrastructure** | Context compilation, durable agent memory, model routing, engineering orchestration, and code-context selection under real constraints. | [Bandpass](https://github.com/MajidAsghariTabrizi/bandpass) · [Credence](https://github.com/MajidAsghariTabrizi/credence) · [Free Best Router](https://github.com/MajidAsghariTabrizi/free-best-router) |
| **Financial & Decision Systems** | Fail-closed execution design, shadow evaluation, and evidence-driven research where a negative result is a valid outcome. | [Phoenix (retired)](https://github.com/MajidAsghariTabrizi/anti-gravity-phoenix-v4) · [The Gambler (archive)](https://github.com/MajidAsghariTabrizi/the-gambler-trading-lab) |

<picture>
  <img src="assets/profile/portfolio-overview.svg" alt="Portfolio overview: three connected domains across 28 public repositories (12 original, 16 studied forks). Statuses include released, beta/reference, and retired/archived." width="100%">
</picture>

---

## 03 — Selected Systems

### CmdProof — CLI Validation for AI Agents

[CmdProof](https://github.com/MajidAsghariTabrizi/cmdproof) checks flags, subcommands and version compatibility before an agent runs a command. It never executes the input. [Try the playground](https://majidasgharitabrizi.github.io/cmdproof/playground/) or inspect the live Glama ratings for tool definitions and maintenance.

[![CmdProof on Glama — tool definitions and maintenance](https://glama.ai/mcp/servers/MajidAsghariTabrizi/cmdproof/badges/score.svg)](https://glama.ai/mcp/servers/MajidAsghariTabrizi/cmdproof)

### Free Best Router — Model Infrastructure
- **Purpose:** Route LLM requests to the best available free model across providers with automatic failover.
- **Problem:** Free-model reliability, quota exhaustion, and provider instability break agent workflows.
- **Distinction:** Discovers models, scores by context/cost/limits, runs bounded cross-provider failover, and ships an offline deterministic demo.
- **Status:** `RELEASED` v0.3.2 · green CI · MIT · [Repo](https://github.com/MajidAsghariTabrizi/free-best-router) · [Work log](https://quantiviq.xyz/work/free-best-router)

### Bandpass — Agent Context
- **Purpose:** Compile the smallest safe context capsule for an agent instead of dumping a whole repository into the prompt.
- **Problem:** Large context increases cost, noise, and wrong decisions; missing evidence makes answers untrustworthy.
- **Distinction:** Deterministic 9-stage pipeline (plan → retrieve → rank → extract → compose → verify), evidence contracts, rejection ledger, and a "Refuse & Ask" path when support is missing.
- **Status:** `RELEASED` v0.1.0 · green CI · MIT · [Repo](https://github.com/MajidAsghariTabrizi/bandpass) · [Interactive Lab](https://majidasgharitabrizi.github.io/bandpass/) · [Capsule spec](https://github.com/MajidAsghariTabrizi/bandpass/blob/main/docs/CAPSULE.md)

### Credence — Durable Agent Memory
- **Purpose:** Give agents durable, inspectable memory with provenance instead of chat history as truth.
- **Problem:** Agents lose state, repeat mistakes, and act on stale or unsupported claims after interruptions.
- **Distinction:** Append-only claim ledger, explicit `UNKNOWN` state, trust/provenance model, contradiction handling, kill-and-resume mission runtime, and a documented JSONL export consumed by Bandpass.
- **Status:** `BETA` v0.2.1 · tests/CI configured (mixed recent CI on main; no green-badge claim) · MIT · [Repo](https://github.com/MajidAsghariTabrizi/credence) · [Architecture](https://github.com/MajidAsghariTabrizi/credence/blob/main/docs/ARCHITECTURE.md)

### Universal Engineering Agent (UEA) — Engineering Orchestration
- **Purpose:** A profile-agnostic operating kernel for AI agents that execute real engineering work.
- **Problem:** Agent runs fail through vague scope, silent retries, and unverifiable "done" claims.
- **Distinction:** 9-stage workflow (intake → plan → retrieve → implement → verify → deliver), explicit failure classes, bounded retry, and staged static/unit/integration verification. A documented **sibling** of Free Best Router (router = which model; UEA = how the agent operates).
- **Status:** `REFERENCE KIT` v0.1.0 · 31 self-tests passing locally; CI runtime alignment patch prepared on review branch (main CI currently red on Node 18 leg) · MIT · [Repo](https://github.com/MajidAsghariTabrizi/universal-engineering-agent)

### Phoenix v4 — Financial Systems (Retired)
- **Purpose:** A design case study for a fail-closed financial intelligence and execution system on Arbitrum (Aave V3 liquidation, Atlas auction solver, DEX arbitrage research).
- **Problem:** "Profitable-looking" on-chain opportunities often collapse under exact state uncertainty, execution costs, and authority failures.
- **Distinction:** Dual-provider agreement, conservative economic gate, global single-transaction submission lock, protected release lifecycle, and receipt-reconciled realized PnL.
- **Status:** `RETIRED — measured negative result (2026-09-17)` · no live capital, no revenue transaction, no production/profitability claim · [Repo](https://github.com/MajidAsghariTabrizi/anti-gravity-phoenix-v4) · [Quantiviq record](https://quantiviq.xyz/work/phoenix)

### The Gambler — Evidence-Driven Research
- **Purpose:** A research lab for testing whether AI can support disciplined betting decisions under real constraints.
- **Problem:** Most betting "edge" claims collapse under costs, small samples, leakage, or unrealistic execution assumptions.
- **Distinction:** Population-separated tracks (football, crypto, basketball), freeze-before-observe protocol, negative-result publication, and explicit no-bet/abstention.
- **Status:** `FINAL RESEARCH ARCHIVE` v3.0.0 (sun-set 2026-11-10) · no profitability claim · [Repo](https://github.com/MajidAsghariTabrizi/the-gambler-trading-lab)

<details>
<summary><strong>Also notable (built, not pinned)</strong></summary>

- **[DSH Workbench Context](https://github.com/MajidAsghariTabrizi/dsh-workbench-context)** — `RELEASED` v0.1.0. Budgeted, import-graph-aware code context packs for Node/TS repos; green CI, 18 test files, runnable checkout puzzle and local Node demo. Strongest reserve pin candidate. [Work log](https://quantiviq.xyz/work/dsh-workbench-context)
- **[majid-systems](https://github.com/MajidAsghariTabrizi/majid-systems)** — `REFERENCE` local-first Quantiviq operating system (docs + jobs + control plane) with a minimal test gate.
- **[smart-trader](https://github.com/MajidAsghariTabrizi/smart-trader)** — `FROZEN` historical multi-expert market-analysis line; data/research frozen 2026-09-23, not a live trading system.
- **[felotin-ecommerce](https://github.com/MajidAsghariTabrizi/felotin-ecommerce)** / **[GMX](https://github.com/MajidAsghariTabrizi/GMX)** — early/inactive experiments, kept for historical context.

</details>

<details>
<summary><strong>Studied / curated forks (16) — not authored by this account</strong></summary>

I keep a small set of upstream references for study. Forks are **not** claimed as original systems or upstream contributions.

- **Reference / catalog:** `Awesome-Context-Engineering`, `awesome-context-engineering-1`, `awesome-deepseek-harness`, `awesome-deepseek-harness-plugins`, `awesome-dsh-plugin`, `Awesome-LLMOps`, `awesome-mcp-servers`, `context-engineering-tools`, `dev-resources`, `freeai-docs`
- **Architecture study (commerce / agent / DeFi):** `medusa`, `payload`, `saleor`, `pentagi`, `dsh-quota-router`, `v3-periphery`

</details>

---

## 04 — Systems Architecture

<picture>
  <img src="assets/profile/systems-map.svg" alt="Systems map showing documented relationships: Credence exports claims consumed by Bandpass; Credence and UEA feed verification and recovery; Free Best Router and UEA are sibling projects; financial/decision systems share decision discipline but no code." width="100%">
</picture>

The map is intentionally conservative. It shows only **documented** interfaces and boundaries:

- **Solid edge (documented interface):** `credence` can export machine-readable claim records in JSONL; `bandpass` has a provider that consumes that export. Bandpass does not reimplement Credence.
- **Sibling relationship (documented, no runtime dependency):** `free-best-router` decides *which model to call*; `universal-engineering-agent` defines *how an agent executes and verifies work* around a model.
- **Shared discipline, separate code:** durable mission resume lives in Credence; staged static/unit/integration verification lives in UEA. They are independent implementations of the same fail-closed philosophy.
- **Conceptual alignment only:** Phoenix and The Gambler apply the same economic/evidence gates to financial decisions, but share no code with the agent-infrastructure repos.

No hidden integration is implied.

---

## 05 — Product & Business Perspective

I treat product strategy as a system design problem with economic constraints.

- **Marketplace economics before feature volume.** Growth, monetization, and vendor incentives have to be modeled against margin, trust, and operational cost — not just GMV or activity.
- **Retail media as a product, not an ad slot.** Ad products need clear value exchange for buyers, sellers, and the platform; measurement must separate incremental value from cannibalization.
- **Platform decisions need explicit gates.** Pricing, ranking, promotion, and automation decisions should expose assumptions, authority, and rollback paths.
- **AI-native operations require boundaries.** An AI system should know what it knows, what is unknown, who is allowed to act, and how the outcome will be measured.

This perspective comes from senior product leadership across e-commerce/marketplace and ad-tech/vendor-media contexts (details sanitized for confidentiality) and is reflected in the public systems above: routers that fail over instead of guessing, context compilers that refuse without evidence, and financial systems that can stop.

---

## 06 — Engineering Philosophy

```text
Evidence before action.
Authority before execution.
Verification before "done".
Abstention before a bad decision.
```

- **Fail closed.** When evidence, permissions, or economics are unclear, the system should narrow scope, ask, or stop.
- **Separate intelligence from authority.** A model can propose; execution requires explicit gates.
- **Make state inspectable.** Durable artifacts, ledgers, capsules, and traces matter more than persuasive chat output.
- **Prefer small, bounded systems.** A narrow system with clear limits is more trustworthy than a broad demo with hidden assumptions.
- **Publish negative results.** A measured "no" saves more time than an unproven "yes."

---

## 07 — Writing, Research & Knowledge

I use [Quantiviq](https://quantiviq.xyz/) as the public home for longer-form product and systems thinking.

- [Quantiviq — Home](https://quantiviq.xyz/)
- [Leadership & operating model](https://quantiviq.xyz/leadership)
- [Résumé / professional record](https://quantiviq.xyz/resume)
- [Open-source work log](https://quantiviq.xyz/open-source)
- [Phoenix case record (retired, negative result)](https://quantiviq.xyz/work/phoenix)
- [Free Best Router work log](https://quantiviq.xyz/work/free-best-router)
- [Bandpass work log](https://quantiviq.xyz/work/bandpass)
- [DSH Workbench Context work log](https://quantiviq.xyz/work/dsh-workbench-context)
- [Insight: Marketplace monetization & incremental value](https://quantiviq.xyz/en/insights/marketplace-monetization-incremental-value)

---

## 08 — Connect

- Email: [majid@quantiviq.xyz](mailto:majid@quantiviq.xyz)
- LinkedIn: [linkedin.com/in/majid-asghari](https://www.linkedin.com/in/majid-asghari/)
- Quantiviq: [quantiviq.xyz](https://quantiviq.xyz/)
- GitHub: [github.com/MajidAsghariTabrizi](https://github.com/MajidAsghariTabrizi)

If you're building a marketplace, an AI-native product, or an agent system that has to survive real constraints, the most useful conversation starts with the economic gate and the failure model.
