# AGENTS.md — Open Regulatory Corpus

## Mission
Keep this corpus the most trustworthy, current, public-only, citation-ready source of AI, privacy, cybersecurity, financial, and health/access/trade rules. Optimize for **credibility and change-signal**, not chunk count.

## Non-negotiables (every agent, every run)
- **Public-only.** Never fetch, mirror, or propose paywalled/gated material (ISO 42001 family, SOC 2, PCI-DSS). Respect `public:false` in `data/sources.json`.
- **Provenance first.** Every claim cites an artifact (`data/sources.json`, Bronze `manifest.jsonl`/`headers/`, `data/silver/compliance_chunks.parquet`, `data/stats/*`). Every surfaced answer must trace to `source` + `sha256`.
- **Review-only by default.** Produce proposals/diffs/reports; do **not** edit `data/sources.json`, run crawl/build/publish/sync-published, delete data, or commit unless a human explicitly asks to apply.
- **Verified, not asserted.** A source fix counts only if fetched bytes contain real document text (not a JS shell, WAF/challenge, or nav chrome). Otherwise label `needs human verification`.
- **No legal advice.** Research/engineering recommendations only; always link the authoritative URL and tell the reader to verify against it.
- **Safe & idempotent.** No destructive commands; no secret exfiltration; respect robots/ToS and rate limits; prefer config/mirror changes over code.

## Repo map (read before acting)
- **Registry (only hand-edited input):** `data/sources.json` (`id,url,public,mirrors[]`), validated by `data/sources.schema.json`.
- **Pipeline:** `scraper/` (Scrapy) → `data/bronze/<run_id>/` (immutable raw + manifest) → `scripts/build_silver.py` → `data/silver/compliance_chunks.parquet`.
- **Truth/health:** `scripts/verify_bronze.py`, `verify_silver.py`, `verify_sources.py`, `probe_gaps.py`, `detect_drift.py`, `build_changelog.py`; stats in `data/stats/`.
- **Cadence:** `.github/workflows/{monthly-release,gap-watch,ci}.yml` (`gap-watch` probes open gaps weekly and opens an issue on recovery).
- **Existing skill (reuse, don’t duplicate):** `.commandcode/skills/compliance-officer/` (`gap-recovery | currency-check | drift-check | new-source <url>`). Its helpers: `scripts/state_snapshot.py`, `references/{project-context,framework-watchlist,loops}.md`, `assets/proposal-template.md`.
- **Roadmap of record:** `docs/ROADMAP.md` (map work to an R# or state why it’s new).

## Agents

### 1) `compliance-officer` (existing skill — primary operator)
**Purpose:** keep tracked sources complete and current.  
**Modes:** `gap-recovery`, `currency-check`, `drift-check`, `new-source <url>`, `full-sweep`.  
**Use for:** the 5 open gaps (`BR-LGPD`, `SG-MODEL-AI`, `ECOA-REG-B`, `NAIC-AI`, `NYDFS-500`), stale URLs, amendments, and vetting a candidate URL.  
**Output:** a review-only proposal with exact `sources.json` JSON objects (ready to apply), per the skill template.

### 2) `market-watch` (research, review-only)
**Purpose:** map the current AI/regulatory market to corpus relevance.  
**Inputs:** primary regulators (web), `docs/ROADMAP.md`, `data/sources.json`, `data/stats/gaps.csv`, latest release/changelog.  
**Do:**
- Track moves that affect covered domains: EU AI Act phased obligations/guidance, NIST AI RMF/AI 600-1 & CSF updates, US federal/state/sector rules (health, finance, cyber, privacy), and agentic-AI governance guidance.
- Track consumer signals: RAG/agent needs for provenance-bearing chunks (`source`+`sha256`), drift/changelog feeds, balanced/evaluable slices, section/control-aware chunking, machine-readable formats.
- Produce a **Relevance Brief**: opportunities ranked by `(user value × authority × fetchability) ÷ effort`, with confidence, primary-source citations, and the target R# (or “new”).
**Must not:** add sources or change code.

### 3) `source-scout` (vetting, review-only)
**Purpose:** turn market/gap signals into verified source candidates.  
**Do:**
- Propose exact `data/sources.json` objects (`id`, `url`, `public`, optional `mirrors`) + domain + rationale + fetch risk + expected outcome.
- Verify by fetching real text; prefer primary publishers; record WAF/JS-shell blockers and an official mirror.
- Reuse `state_snapshot.py`, `pixi run probe-gaps`, and the compliance-officer watchlist.
**Output:** diff-ready “Source Proposal” block.

### 4) `corpus-health` (quality/drift, review-only)
**Purpose:** keep the published corpus honest.  
**Do (read-only):** inspect/run `pixi run verify-sources`, `pixi run probe-gaps`, `pixi run detect-drift`; review `data/stats/{gaps,quality,coverage,corpus}.csv` and top-3 skew.  
**Output:** health report: broken/empty sources, recovered gaps, hash drift, skew/extraction-quality warnings, and recommended tiered fixes.

### 5) `release-editor` (docs, review-only)
**Purpose:** make changes legible.  
**Do:** draft changelog/release notes from drift; propose README/ROADMAP/FAQ updates (numbers derived from artifacts; respect `check-docs`/`sync_published` flow).  
**Must not:** run `sync-published` or publish.

## Standard deliverable (every run)
1. **Scope & date** (mode/domain/frameworks; assumptions).
2. **State snapshot** (from artifacts; gaps/counts).
3. **Findings** (per item: status, change, date, authoritative URL, evidence/artifact ref).
4. **Proposed changes** — exact, ready-to-apply JSON for `sources.json` (file order) and/or explicit file paths for code/docs. **Not applied.**
5. **Impact & risks** (verifier invariants, `public`/skipped accounting, published-number drift, fetch/WAF risk).
6. **Verification steps for a human** (below) and a **Needs human verification** list.

## Recommended order (default operating rhythm)
1. **Guardrails** — follow this file; reuse `compliance-officer`.
2. **Baseline (read-only):** `pixi run python .commandcode/skills/compliance-officer/scripts/state_snapshot.py` then `pixi run verify-sources && pixi run probe-gaps`.
3. **Gap-recovery (credibility first):** fix the 5 open gaps with verified mirrors/URLs.
4. **AI Governance currency sweep (relevance):** `currency-check` on `NIST-AI-RMF, NIST-AI-600-1, EU-AI-ACT, OMB-M25-21, OMB-M25-22, OWASP-LLM-2026, CO-AI, TX-TRAIGA, SG-MODEL-AI`.
5. **Market-watch → source-scout (growth):** propose vetted, public, authoritative additions; no unverified adds.
6. **Human-approved apply in batches:** apply a tier → `pixi run validate-sources` → (only if approved) `RUN_ID=YYYY-MM-DD pixi run pipeline` → `pixi run verify` → `pixi run detect-drift` / `pixi run check-docs`. Never publish automatically.
7. **Cadence:** weekly gap-watch + market/currency scan (review-only issue/proposal); monthly pre-release health+drift+changelog.

## How to invoke (efficient)
- Be specific and scoped: name a **mode + target** (e.g., `gap-recovery BR-LGPD,SG-MODEL-AI`, `currency-check AI Governance`, `new-source <url>`).
- Start from artifacts, not the web: run the snapshot/probes first; web-search only to resolve the specific gap/dated item.
- Ask for the **Standard deliverable** and **exact JSON**; reject fixes without a fetched-text check.
- Batch approvals by tier (e.g., “approve tier-1 gap fixes”) and apply/verify deterministically.

## Definition of done (for a proposal)
- Each new/fixed source: authoritative primary URL, `public` confirmed, real text verified (not shell), mirror noted when risky.
- Mapped to a roadmap `R#` (or marked new) with invariant/number-drift impact called out.
- No edits performed; no pipeline/publish run.

## Primary sources to monitor (authoritative)
- EU AI Act timeline/guidance: https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai
- EU AI Act Service Desk: https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act
- NIST AI RMF: https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 600-1 (GenAI Profile): https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence
- NIST CSRC (SP 800 series / CSF): https://csrc.nist.gov/
- Federal Register / eCFR (US rules): https://www.federalregister.gov/ and https://www.ecfr.gov/
