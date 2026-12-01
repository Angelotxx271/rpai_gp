# Pricing, Product-Market Fit & Metrics

**Version:** 1.0, 2026-11-26  
**Purpose:** Evidence record backing the mandatory Economics slide for Group Presentation II (`downloads/final-project-guide.md`, §§1, 3, 5; Sessions 26–27). Every figure is explicitly labelled **Measured**, **Target**, **Estimate**, or **Hypothesis**.

---

## 1. Unit Cost & Delivery Price Floor

Source: [`prototype/cost-benchmark.md`](../prototype/cost-benchmark.md). Development spend (~\$47.30 in spike/judge/smoke API calls + coding-agent time) is tracked separately and excluded from the delivery price floor.

| Cost layer (1,000 final-year students, AWS `eu-south-2` Multi-AZ) | Sonnet 5.5 *(current C2)* | Narrowed + Cached Sonnet 5.5 *(target)* | Opus 5.5 *(high-cost ceiling)* | Label |
|---|---:|---:|---:|---|
| **AI running cost / check** *(with 1.25× retry margin)* | \$0.49 | ~\$0.26 | \$0.68 | Measured (spike) / Estimate (narrowed) |
| **AI running cost / student / academic year** *(4 checks + 4 re-checks + 15 asks + 8 Haiku compactions, incl. 1.25× retry)* | \$2.63 | ~\$1.44 | \$3.99 | Estimate from measured spike rates |
| **Operations + Hosting / student / academic year** *(AWS `eu-south-2` Multi-AZ \$2,544/yr + 40 h academic pack maintenance \$1,300/yr ÷ 1,000 students)* | \$3.84 | \$3.84 | \$3.84 | Estimate (`eu-south-2` list rates) |
| **Full delivery cost / student / academic year (Delivery Price Floor)** | **\$6.47** (~€6.00) | **~\$5.28** (~€4.90) | **\$7.83** (~€7.25) | **Estimate** |
| **Full delivery cost / check or re-check task** *(8,000 tasks/yr)* | **\$0.81** | **~\$0.66** | **\$0.98** | **Estimate** |

---

## 2. Pricing Strategy & Packaging (`HYPOTHESIS` — Untested With Buyer)

*No university administrator or student has reacted to a price yet. Every pricing decision below is an explicit **Hypothesis**, not validated willingness to pay.*

- **Who pays (Buyer):** **IE University (institutional B2B license)**, not individual students — consistent with `evidence-log/ERRC.md` (Falsifier 2) and `evidence-log/market-research.md`. Students already pay for general AI (Claude/ChatGPT) or stick to free tiers and strongly resist a second personal subscription, whereas IE already pays for campus-wide AI tooling (`market-sources.md` #1, #3, #181) and owns the official TFG guidelines.
- **What we charge for & how we package it:** **Annual per-student institutional seat license** billed per programme or across all final-year bachelor students (minimum 1 programme cohort / 100 seats; campus tier at 1,000+ seats). Includes:
  - Preloaded, maintained programme guideline packs (syllabus, template, rubrics, milestone dates).
  - Up to **15 full checks/re-checks per student per academic year** + unlimited cited stage questions (enforced by daily & annual fair-use caps so a single power user cannot break unit margins).
  - Optional **Bring-Your-Own-Compute / IE GPU Cluster** deployment mode if IE prefers to run vetted open-weights models on its own infrastructure once quality clears the miss-rate bar.
- **Delivery price floor:** **€6.00 / student / academic year** (Sonnet 5.5 + AWS `eu-south-2` Multi-AZ + ops at 1,000 students; **€7.25** ceiling on Opus 5.5; **€4.90** target once narrowed).
- **Proposed institutional price (`HYPOTHESIS`):** **€18 / final-year student / academic year** (campus-wide 1,000-student license = **€18,000 / year**; pilot single-programme 100-student pack = **€2,500 / year** due to higher per-student fixed hosting overhead).
  - **Expected gross margin at 1,000 students:** **67% on Sonnet 5.5** (`(€18 - €6.00) / €18`), **60% on Opus 5.5**, and **73% on narrowed Sonnet** — aligned with Bessemer's 50–60% AI software gross margin benchmark (Sessions 26–27) with buffer for token spikes and support.
  - **Value anchor vs. buyer alternative:** Saves supervisor re-review time across repeated low-level formatting/scope rounds (advisor persona `ai-persona-04`: supervisors spend minutes per student across heavy cohorts) and avoids costly student rework between deliverable meetings, for roughly **0.07% of one year's IE undergraduate tuition**.
- **What would falsify this pricing:** IE refuses to fund or maintain TFGPT (Falsifier 2), or demands a price below €8/student/year while requiring Opus-tier cloud models without narrowing.

---

## 3. Product-Market Fit Evidence & Next Test

### Strongest evidence today (honest evidence strength)

| Signal / Test | Result | Evidence label & limit | Source |
|---|---|---|---|
| **Round 2 Phase 1 `coexist` test (local Docker build, 2026-11-30)** | **6 of 10** final-year BDBA students finished the check in TFGPT and revised because of a flag (met 6/10 bar → **ITERATE**); `9/10` finished in TFGPT, `7/10` named a helpful flag and stated reuse intention (`6` alongside, `1` instead) | **Observed (`MEDIUM`)** — one 35-min classroom session on a local Docker build (URL mix-up vs. Railway; server telemetry lost when container stopped); knife-edge pass (`6/10`), 22-flag & credit-limit failures kept visible | `evidence-log/user-feedback.md` |
| **Round 3 Advisor-view mock-up (Test 2, 2026-11-30)** | **2 of 3** TFG advisors (2 CS, 1 BDBA) would use a flags-only pre-meeting view with conditions (passed at locked 2/3 bar; Advisor C = `No`); none objected to flags-only visibility; all 3 asked for real miss/wrong-flag rates & no chats/auto usage metrics | **Stated intention (`LOW–MEDIUM`)** — 3 advisors, written answers after viewing static mock-up with fictional data (no click-through), 2/3 previously spoke with team, knife-edge pass (`2/3`) | `evidence-log/user-feedback.md` (Round 3), `evidence-log/decision-record.md` |
| **Wizard-of-Oz simulated chat (Round 1, late Sep 2026)** | **6 of 10** final-year IE students completed all 3 TFG tasks without opening their own AI (met pre-set 6/10 bar → `CONTINUE`); 2 more paired TFGPT alongside their own AI (`8/10` finished in TFGPT) | **Measured (`MEDIUM`)** — single 20-min simulated session, not repeated real-deliverable use; no-verdict UI not yet tested | `evidence-log/experiment-card.md` |
| **Fake-door landing page signups** | **19 signups:** 11 said *alongside* their own AI, 2 *instead*, 6 *probably not* | **Reported signal (`LOW`)** — stated intention from same class group, no pre-set bar; shifted our positioning from "instead" to **coexist** | `evidence-log/recruitment.md`, `evidence-log/assumptions.md` |
| **Real student & advisor interviews** | Late drift & rework reported across CS cohort (`Participant 01`); scattered guidelines observed first-hand (`ai-persona-03`); time-starved advisor confirmed bottleneck (`Advisor A`, contrasted with `Advisor B`) | **Reported / Observed (`LOW–MEDIUM`)** — small sample (`n=6` entries; Round 3 mock-up reactions logged in `user-feedback.md`) | `evidence-log/interview-evidence.md` |
| **Field comparison + Advisor spike v2** | Field comparison caught 9/9 advisor points on one proposal (`n=2`); Protocol v2 judge first pass shows Opus C2 catches 7/18 (61% miss rate — triggers narrowing if humans agree) | **Feasibility only (`LOW` as demand)** — human blind scoring incomplete (`adriFCM` scored alone; `sheet-v1.csv`/`v3.csv` returned 2026-12-01, `sheet-v2.csv` duplicated on export; single-scorer trial only, not headline, per `evidence-log/spikes.md`) | `evidence-log/spikes.md` |

### Next test that would strengthen fit
1. **Post-narrowing Railway retest (`evidence-log/user-feedback.md` Loop 2):** After blind human spike counts land and `advisor/prompts/check.md` is narrowed, repeat the `coexist` test directly on the Railway production build (`https://web-production-6bb30ece.up.railway.app`) with pre-funded credits and live Postgres telemetry (`python -m tfgpt_eval online`) across repeated real-deliverable revisions.
2. **Institutional buyer check (Falsifier 2 ladder, `private/advisor-spike/f2-ie-commitment.draft.md`):** After human spike counts land, test willingness to endorse/pilot with supervisor + BDBA Capstone Director (currently parked pending academic-pass email to the professor).

---

## 4. Metrics: One Main Metric & Three Guardrails

| Role | Metric | Exact definition | Target | Data source | Status |
|---|---|---|---|---|---|
| **Main Metric** | **Actionable Check Rate ("Coexist Value")** | `%` of tested final-year students who run a proposal check in TFGPT (with their own AI free to use) **and** resolve ≥1 cited flag on re-check (or edit their draft due to a flag) | **≥ 60%** (`≥ 6 / 10` per `specs/roadmap.md`) | `advisor.flags` (`status = 'solved'` on re-check) + `evidence-log/user-feedback.md` session logs | **Observed: 60% (`6/10`) in Round 2 (one 35-min local Docker session, `user-feedback.md`); Railway production cohort telemetry still pending** |
| **Guardrail 1 · Quality & Safety** | **Grounding Integrity & Advisor Miss Rate** | (a) `0%` unverified quotes/sections displayed; (b) `0` prompt-injection approvals (`c14`, `q10`); (c) `≤ 40%` miss rate on advisor ground truth (`ERRC.md` Falsifier 3) & `≤ 1` wrong flag / synthetic check | **0%** unverified shown · **0** injections obeyed · **≤ 40%** miss rate | `advisor.messages` (`hidden`), `tfgpt_eval run` JSON results, advisor-spike human sheets | **(a–b) Verified offline (83 tests) & live smoke (0 hidden); (c) Provisional 61% Opus C2 first pass + Round 2 wrong "missing literature review" flag on `"State of the art"` — human counts & narrowing pending** |
| **Guardrail 2 · Unit Economics** | **AI Running Cost per Check & Budget Cap Compliance** | Mean AI running cost per completed check/re-check + count of daily budget breaches (`DAILY_BUDGET_USD=\$15`, `10 checks/student/day`) | **≤ \$0.50/check** now (**≤ \$0.25/check** post-narrowing) · **0** cap breaches | `harness.runs` (`cost_usd`, `tokens_in`, `tokens_out`, `fallback_used`) + `python -m tfgpt_eval online` | **Measured on spike (\$0.395 Sonnet / \$0.543 Opus C2) & smoke (\$0.061 synthetic); Round 2 hit a credit/spending limit early on local Docker (pre-funding required before Railway retest)** |
| **Guardrail 3 · User Trust & UX** | **Flag Dismissal Rate & Check Latency** | `%` of shown flags dismissed by students as `"Not relevant"` + p95 check completion time (with live SSE progress) | **≤ 25%** dismissed · **p95 ≤ 180 s** | `advisor.flags` (`status = 'dismissed'`), `harness.runs` (`seconds`), `tfgpt_eval online` | **Latency measured on spike (188–228 s) & live smoke (65 s); Round 2 observed 3/10 reporting wrong/irrelevant flags & dismissal used, but exact rate awaits Railway DB telemetry** |
