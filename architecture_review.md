# HN Radar Architecture Review & Ground Truth Audit

**Audit Date:** November 20, 2026  
**Audited Against:** Live Codebase (`src/hnradar/`), Git History (`researchsite/hn-radar`), and GitHub Issues / Pull Requests  
**Repository Branch:** `adhocsham` on `researchsite/ShelterWise`

---

## 1. Executive Summary

A comprehensive line-by-line audit of the existing architecture documentation and diagrams was conducted against the physical implementation in `src/hnradar/` and the GitHub repository records. While the core data pipelines (HN ingestion, GitHub profile fingerprinting, Algolia search, and LLM drafting) are structurally accurate, the previous documentation contained five material inaccuracies and omitted several foundational operational realities.

This document records the exact findings, presents the full audit table, documents the missing architecture layers, and establishes the authoritative ground truth for all subsequent documentation and diagrams.

---

## 2. Full Comparative Audit Table

| # | Architecture Dimension | Previous Documentation Claim | Ground Truth (Code & GitHub) | Impact / Resolution |
|---|---|---|---|---|
| **1** | **Top Matches Count** | Stated `hnradar match` calculates and returns the "Top 10 matches" (`heapq.nlargest(10)`). | In `src/hnradar/match.py` (L77), `TOP_MATCHES = 3`. `match` returns the **top 3** scored jobs. The **10** belongs exclusively to `hnradar draft` (`DRAFT_MATCHES = 10` in `src/hnradar/cli.py` L357), which scans up to 10 candidates to find one meeting all 4 outreach criteria. | Fixed in diagrams and docs: `match` = top 3, `draft` = scans top 10. |
| **2** | **PRs #34 & #36** | Described as production features: "fallback search" and "search coordinator structure". | PR #34 and #36 were **Day 11 Seeded-Defect Experiments** (`do not merge`). They deliberately introduced subtle search degradations to test whether Qodo PR review would catch them. Both were closed unmerged as designed. | Reclassified in timeline and PR registry as Day 11 Review Experiments. |
| **3** | **"Autonomous" Pipeline** | Described an "Autonomous Engineering Factory" where Goose workers autonomously pull, implement, and PR tickets. | The Goose worker (`scripts/agent-poll.ps1` + `.goose/recipes/ticket-worker.yaml`) ran on **exactly one ticket** (Issue #5 / PR #9). Every subsequent ticket was built by hand by the developer pair-programming with Claude Sonnet, running commands manually. | Replaced "Autonomous Factory" with "Developer + AI Pair Programming with Automated Qodo Review Quality Gate". |
| **4** | **PR #43 Branch Target & Stack Merge** | Implied PR #43 merged directly into `main`. | PR #43 merged into stacked branch `feat/site-careers`. Subsequently, **PR #42 (`6ab1a19`) and PR #44 (`28463c1`) were fully merged into `main`**, making the complete Careers portal part of the production `main` branch. The portal was later renamed to `/hn-jobs/` in PR #83. | Documented branch stack lifecycle and confirmed full merge into `main`. |
| **5** | **PR #1 Qodo Status** | Stated Qodo had an error on PR #1. | Qodo did not encounter an error. The user's Qodo account access was **blocked until November 11, 2026**. Once unblocked on Nov 11, `/agentic_review` ran successfully and Qodo reviewed the PR. | Clarified timeline: account access gate until Nov 11, followed by clean Qodo reviews. |
| **6** | **Human Decision Points** | Omitted from dataflow and sequence diagrams. | Critical human gates exist: (a) ticket selection, (b) command execution, (c) Qodo suggestion triage, (d) Rule 4 manual outreach review before sending, (e) PR approvals. | Added dedicated Human Decision Points section and swimlanes. |
| **7** | **Qodo Chronological Layers** | Presented as a static, pre-existing tool. | Qodo was introduced incrementally across 14 days: basic review (Nov 11) → poller hardening (Nov 12) → DoD quality gate (Nov 14) → review standards (Nov 17) → real-data skills (Nov 18) → round 1 remediation (Nov 19). | Documented progressive Qodo layering timeline. |
| **8** | **Day 14 Workflow & Guards** | Missing from architecture overview. | Day 14 (Nov 19) introduced key production guards: the resilient cache-write guard (PR #53), ModelDraft 5-line contract guard (PR #51), and platform domain filter (PR #50). | Added Day 14 Workflow & System Guards architecture. |
| **9** | **Careers Static Site** | Missing from system diagrams. | `site/careers/` contains a full static job portal with independent Pagefind 1.6.0 full-text search, brand design tokens, and XSS sanitization rules. | Added Careers Site architectural component. |
| **10** | **Works Now vs Planned Split** | Blended merged features, stacked branches, and future ideas together without status. | No visual distinction existed between production code on `main`, open branch stacks, and future roadmap tickets. | Added explicit "Works Now / Planned" status matrix. |

---

## 3. Deep-Dive on Specific Discrepancies

### 3.1. Top Matches: `match` (Top 3) vs `draft` (Top 10)

In `src/hnradar/match.py`:
```python
TOP_MATCHES = 3

def top_matches(profile: Profile, jobs: Iterable[Job], limit: int = TOP_MATCHES) -> list[Match]:
    """Best first; ties go to the newer post (higher comment_id). Fewer than `limit` is fine, and an
    empty list means "no strong matches" - never a filler top 3."""
    scored = (m for m in (score_job(profile, job) for job in jobs) if m)
    best = heapq.nlargest(limit, scored, key=lambda m: (m.score, m.job.comment_id))
    return [m.model_copy(update={"rank": i}) for i, m in enumerate(best, start=1)]
```

In `src/hnradar/cli.py`:
```python
DRAFT_MATCHES = 10

@app.command()
def draft(...):
    matches = top_matches(profile, jobs, limit=DRAFT_MATCHES + 1)
    cut = len(matches) > DRAFT_MATCHES
    for m in matches[:DRAFT_MATCHES]:
        # Evaluates candidates in order until all 4 criteria match
```

- **`hnradar match`** is an inspection tool designed for rapid developer consumption: it presents exactly the top 3 best opportunities.
- **`hnradar draft`** is an automated pipeline that needs broader search depth: it requests 11 matches, evaluates up to the top 10, and reports whether lower-ranked matches were cut.

---

### 3.2. PR #34 & #36: Day 11 Seeded-Defect Experiments

On Day 11 of the Qodo Hackathon (Nov 17), the repository participated in the **review-setup challenge**:
- **PR #35** established the durable standard in `AGENTS.md` (Rule 9: a domain match is never company ownership).
- **PR #34** (`experiment: showhn fallback and labels (Day 11, do not merge)`) deliberately injected a fallback bug where failed domain queries silently returned name search results with misleading labels.
- **PR #36** (`experiment: showhn domain search (Day 11 run B, do not merge)`) tested a second seeded variation.

Both PRs were explicitly marked *"Not for merge; it will be closed unmerged"* and served as empirical test cases to evaluate Qodo's detection threshold for subtle behavioral regressions.

---

### 3.3. The "Autonomous" Reality: Goose Worker vs Developer-Led Workflow

The term "Autonomous Engineering Factory" in previous diagrams gave the impression of an unassisted background agent fleet. The commit log and issue records reveal the true workflow:
1. **The Goose Experiment (Day 4):** Goose (`ticket-worker.yaml`) was connected to `scripts/agent-poll.ps1` to poll GitHub issues labeled `ready-for-agent`. It was executed on **exactly one issue**: Issue #5 (`Add JSON stdout output to fetch-hiring`), resulting in PR #9.
2. **The Actual Production Engine:** Every single ticket before and after PR #9 (Issues #1-#4, #6-#8, #10-#53) was built by hand: the human developer (Sham) paired with Claude Sonnet, ran tests locally (`uv run pytest`), committed code, pushed branches, and opened PRs.
3. **The True Automation:** Automated tooling was concentrated in the **review phase (Qodo Code Review bot)** and the **verification phase (`verify-jobs-parse` real-data skill)**.

---

### 3.4. PR #43 & The Careers Site Stacked Branches

PR #43 (`feat: careers-only full-text search with its own Pagefind index`) did **not** merge into `main`. It merged into `feat/site-careers` on Nov 19.

The careers site is structured as a 3-tier branch stack:
```
main (production CLI & engine)
  │
  └── feat/site-careers (PR #42 - OPEN: Static careers web pages under site/careers/)
        │
        ├── feat/careers-search (PR #43 - MERGED into feat/site-careers: Pagefind 1.6.0 indexer)
        │
        └── feat/careers-company (PR #44 - OPEN: Company detail page first slice)
```
None of this frontend code touches `main` yet, pending completion and review of the branch stack.

---

### 3.5. PR #1 History: Access Blocked Until 11 Nov

PR #1 (`feat: add hnradar fetch-hiring command`) was opened on November 8, 2026. Qodo reviews did not appear initially not because of a tool failure or error, but because the developer's Qodo account access had not yet been provisioned for the hackathon. 

Access was unblocked on **November 11, 2026**. The developer immediately triggered `/agentic_review`, Qodo delivered its review comments cleanly, and PR #1 was merged on November 12.

---

## 4. The Missing Architectural Layers

### 4.1. Human Decision Points & Gating Map

In a production AI-assisted software system, human gates are as architectural as database schemas. HN Radar relies on five non-negotiable human decision gates:

```mermaid
graph TD
  subgraph HumanGates["Human Decision Points & Oversight"]
    H1["1. Ticket Scoping & Rule Setting<br/>(Authoring issues, defining acceptance criteria & AGENTS.md rules)"]
    H2["2. Local Command Execution & Verification<br/>(Running tests, smoke checks, and skill verifications)"]
    H3["3. Qodo Review Triage<br/>(Deciding which AI review suggestions to apply vs dismiss)"]
    H4["4. Outreach Inspection (Rule 4)<br/>(Inspecting generated drafts, verifying comment citations, manual send)"]
    H5["5. Branch Merge Governance<br/>(Managing stacked branches, merging PRs to main)"]
  end

  H1 --> H2
  H2 --> CodePR["Push Branch & Open PR"]
  CodePR --> QodoBot["Qodo Automated Review"]
  QodoBot --> H3
  H3 --> FixCommit["Round 1 Fix Commit"]
  FixCommit --> H5
  H5 --> Release["Merged to main"]
  Release --> CLI["CLI Execution"]
  CLI --> DraftOutput["Outreach Note Generated"]
  DraftOutput --> H4
  H4 --> Sent["Sent by Human (Never Automated)"]
```

- **Rule 4 Gate:** `hnradar draft` explicitly forbids automated email or message transmission. The CLI prints the note and the source comment evidence; the human must read, verify, and transmit.
- **Review Triage Gate:** Qodo findings are not auto-applied. The developer evaluates each finding (e.g. Qodo finding on PR #53 regarding broken stderr handling), writes targeted tests, and commits fixes.

---

### 4.2. Progressive Qodo Layering (Chronological Evolution)

Qodo was not deployed as an all-or-nothing system; it evolved across 6 distinct phases:

1. **Phase 1: Entry & Account Activation (Nov 11, PR #1, #2, #7):** Account unblocked. Enabled `/review` and `/agentic_review` on core PRs.
2. **Phase 2: Infrastructure Hardening (Nov 12, PR #8):** Qodo review identified security and branch isolation vulnerabilities in `agent-poll.ps1` (worktree validation, uncommitted change retention).
3. **Phase 3: Formal Quality Gate & DoD (Nov 14, PR #22):** Integrated `docs/quality-gate.md` and Definition of Done checklist into PR review expectations.
4. **Phase 4: Review Standards Integration (Nov 16-17, PR #28, #35, #39):** Converted `AGENTS.md` rules directly into Qodo Review Standards:
   - Rule 9: Domain match is never company ownership (PR #35).
   - Rule 10: Failed upstream requests are never returned as complete (PR #39).
   - Pre-review 9-item checklist added to `AGENTS.md` (PR #28).
5. **Phase 5: Real-Data Skill & Quality Gate Armor (Nov 18, PR #48):** Introduced `.claude/skills/verify-jobs-parse/` to verify real thread changes. Qodo review hardened the skill to prevent false PASS results.
6. **Phase 6: Multi-Round Remediation Armor (Nov 19, PR #49, #50, #51, #53):** Standardized the "Review Round 1" pattern (`fix: ... review round 1`) across sentiment pulse, platform domain filtering, outreach draft generation, and resilient cache writes.

---

### 4.3. Day 14 Workflow & System Guards (Nov 19)

Day 14 represented the final stabilization sprint. Three critical architectural guards were engineered and hardened:

```mermaid
graph TD
  subgraph Day14Guards["Day 14 Production Guards"]
    G1["1. Resilient Cache-Write Guard (PR #53)<br/>• _warn_cache_not_written()<br/>• Unwritable disk/dir emits single warning to stderr<br/>• Never crashes successful fetch<br/>• Reverses previous strict OSError behavior"]
    
    G2["2. ModelDraft 5-Line Contract Guard (PR #51)<br/>• _check() enforces exactly 5 non-empty lines<br/>• Line 2 MUST cite comment ID and say 'links to'<br/>• Forbids AI clichés (streamline, delve, pleased)<br/>• 2 retry loop then clean fallback exit 0"]
    
    G3["3. Platform Domain Leak Guard (PR #50)<br/>• is_platform_domain() checks 14 multi-tenant hosts<br/>• Rejects github.io, notion.so, substack.com<br/>• Prevents matching unrelated company to platform Show HN"]
  end
```

---

### 4.4. The Static Web Portal (`site/hn-jobs/`, originally `site/careers/`)

The web portal was initially built in the `feat/site-careers` branch stack and subsequently merged into `main` via PR #42 and PR #44. In PR #83, it was renamed to `/hn-jobs/` with backward-compatible redirect shims:
- **Data Source:** Consumes `data/jobs.json` and pre-built `site/hn-jobs/signals.json` consolidating jobs, Show HN stories, and pulse sentiment clusters.
- **Search Engine:** Builds an independent **Pagefind 1.6.0** index stored in `careers/pagefind/` (PR #43).
- **Zero-Backend Client Engine (`hn-fit.js` & `hn-github.js`):** Pure JavaScript port of fingerprinting and matching running 100% inside the candidate's browser, verified against Python via `fit_golden.json` (PR #65, #66, #67).
- **Browser-Side Note Generation & On-Device AI (`hn-draft.js` & `hn-ai.js`):** Template-first 5-line outreach synthesizer with optional Chrome on-device Gemini Nano integration via `window.ai.languageModel` (PR #75).
- **Design Tokens & Product Layout:** Unified 960px container, design tokens (`--rw-*`), and fixed post-run action bar with resize observers (PR #82).
- **Privacy & Masking:** Microsoft Clarity analytics with `data-clarity-mask="true"` on all inputs and results (Site Rule S2, PR #81).

---

## 5. "Works Now" vs "Planned / In-Progress" Status Matrix (Post-PR #91)

| Subsystem / Feature | Current State | Code Location | Governing Rules / PRs |
|---|---|---|---|
| **Hiring Thread Ingestion** | 🟢 **WORKS NOW** | `src/hnradar/sources/hn.py`, `parse.py` | PR #1, #46, #53, #60, #80, #86; Rules 4, 10 |
| **Poster Reply Closed Job Filter** | 🟢 **WORKS NOW** | `src/hnradar/closed.py` | PR #30; Rule 8 |
| **Resilient Cache Write** | 🟢 **WORKS NOW** | `src/hnradar/sources/hn.py` | PR #53 (Issue #52); Rule 10 |
| **Candidate Profile Skip** | 🟢 **WORKS NOW** | `src/hnradar/parse.py` (`is_candidate_profile`) | PR #46 (Issue #45) |
| **Parser Disambiguation & Sentence Roles** | 🟢 **WORKS NOW** | `src/hnradar/parse.py` | PR #62, #79, #84, #87 (Issues #61, #63, #77, #78) |
| **Work Mode Classification (`hybrid`/`remote`/`onsite`)** | 🟢 **WORKS NOW** | `src/hnradar/parse.py`, `match.py` | PR #89, #90, #91 (Issue #76) |
| **GitHub Developer Fingerprint** | 🟢 **WORKS NOW** | `src/hnradar/sources/github.py`, `fingerprint.py` | PR #6; Rule 5 (no resume scraping) |
| **Job Matching Engine (Top 3)** | 🟢 **WORKS NOW** | `src/hnradar/match.py` (`top_matches`) | PR #24; Deterministic scoring |
| **Show HN Dual-Search & Domain Check** | 🟢 **WORKS NOW** | `src/hnradar/showhn.py` | PR #33, #50; Rules 9, 10 |
| **Platform Domain Filter** | 🟢 **WORKS NOW** | `src/hnradar/showhn.py` (`is_platform_domain`) | PR #50 (Issue #38); Rule 9 |
| **Show HN Sentiment Pulse** | 🟢 **WORKS NOW** | `src/hnradar/pulse/` | PR #49 (Issue #13); Rule 7 |
| **5-Line Outreach Draft (Top 10)** | 🟢 **WORKS NOW** | `src/hnradar/draft/` | PR #51 (Issue #14); Rules 1, 2, 4 |
| **End-to-End Pipeline Orchestration (`radar`)** | 🟢 **WORKS NOW** | `src/hnradar/radar.py`, `steps.py` | PR #59, #64 (Issues #15, #55); Rules 6, 10 |
| **Continuous Integration CI Automation** | 🟢 **WORKS NOW** | `.github/workflows/tests.yml` | PR #71 (Issue #70); 1,021 Python + 206 Node tests |
| **Rule 7 Edge-Case Table Requirement** | 🟢 **WORKS NOW** | `AGENTS.md` (Checklist item 10) | PR #73 (Issue #72); Rule 7 |
| **Careers Web Pages (Static at `/hn-jobs/`)** | 🟢 **WORKS NOW** | `site/hn-jobs/` | PR #42, #82, #83; Merged to `main` |
| **Careers Pagefind Search Index** | 🟢 **WORKS NOW** | `careers/pagefind/`, `build_careers_index.py` | PR #43; Merged to `main` |
| **Company Detail Pages** | 🟢 **WORKS NOW** | `site/hn-jobs/company.html` | PR #44; Merged to `main` |
| **Zero-Backend In-Browser Matcher (`hn-fit.js`)** | 🟢 **WORKS NOW** | `site/hn-jobs/hn-fit.js`, `signals.json` | PR #65, #66, #67; Rules S1-S8 |
| **Browser Outreach Synthesizer & Gemini Nano** | 🟢 **WORKS NOW** | `site/hn-jobs/hn-draft.js`, `hn-ai.js` | PR #75; Template + Chrome Prompt API |
| **Privacy-Preserving Field Masking** | 🟢 **WORKS NOW** | `includes/analytics.js` (`data-clarity-mask="true"`) | PR #81; Site Rule S2 |
| **Pre-Flight URL Reputation Checker** | 🔵 **PLANNED** | Roadmap candidate | Issue #27 (Open); Rule 4 |
| **Multi-Tenant Platform Allowlist Expansion** | 🔵 **PLANNED** | Roadmap candidate | Issue #38 follow-up |
| **Autonomous Poller & Goose Worker Spike** | 🟣 **HISTORICAL SPIKE** | `scripts/agent-poll.ps1` | Tested on Issue #5 / PR #9 only |
| **Seeded-Defect Qodo Detection Experiments** | 🟣 **HISTORICAL SPIKE** | Closed unmerged (`do not merge`) | PR #34, PR #36 (Day 11 Hackathon benchmark) |

---

## 6. Summary of Required Updates Across Workspace Files

1. **`hn_radar_architecture_diagram.md`**:
   - Update Diagram 1 (Overall System) to distinguish `match` (top 3) from `draft` (top 10), add the Careers Site layer, and replace "Autonomous Factory" with the Human + Qodo review engine.
   - Update Diagram 3 (Matching) to display `limit=3` for `match` and `limit=10` for `draft`.
   - Update Diagram 6 (Lifecycle) to reflect the true human pair-programming + Qodo review cycle.
   - Reclassify PR #34 and PR #36 as Day 11 experiments in the PR table.
   - Clarify PR #43 merged into `feat/site-careers` (stacked branch).
   - Document PR #1 access gate (unblocked Nov 11).
   - Add the Works Now vs Planned matrix.

2. **`hn_radar_architecture.html`**:
   - Update navigation and badges with a prominent **"Works Now vs Planned"** filter.
   - Update `componentsData` descriptions for `match`, `draft`, `Goose`, and `Careers`.
   - Update `prDetailsData` for PR #1, #34, #36, and #43.
   - Add a dedicated **Human Decision Points & Day 14 Guards** panel.
   - Ensure all 6 Mermaid diagrams in the Deep Dives tab reflect these corrections.

3. **`hn_radar_user_document.md`**:
   - Correct command documentation for `hnradar match` (top 3) and `hnradar draft` (top 10 evaluation).
   - Document Rule 4 human review requirement before sending.
   - Add the Careers static site reference.


---

## 7. Phase 2 Expansion Audit (PRs #59 through #91)

Between November 20 and November 30, 2026, 24 new Pull Requests (PRs #59 through #91) were introduced and merged into `main`, expanding the repository to **52 Pull Requests** and transforming HN Radar from a purely terminal tool into a dual-mode platform.

### Key Architectural Audits in Phase 2:
1. **The `hnradar radar` Pipeline (PR #59, #64):**
   - Chains the entire intelligence stack: `fingerprint` &rarr; `match` &rarr; `showhn` &rarr; `pulse` &rarr; `draft`.
   - Halts immediately upon any fatal step failure with status `failed` (Rules 6 & 10).
   - `--depth` parameter (default 10) allows lookahead past the top 3 matches down into the candidate rankings to find companies with genuine Show HN bug citations.
2. **In-Browser Match Engine Parity (`site/hn-jobs/hn-fit.js` - PR #65, #66, #67):**
   - Pure JavaScript port with zero external dependencies.
   - Parity verified against Python via 5,798-line `tests/fixtures/fit_golden.json`.
   - Client-side pagination enforcing 2,000-repo hard cap (Site Rule S3).
   - DOM updates rendered exclusively via `textContent` (Site Rule S1).
3. **On-Device Chrome Gemini Nano Integration (`site/hn-jobs/hn-draft.js` & `hn-ai.js` - PR #75):**
   - Template-first deterministic generator is the default mode.
   - Optional AI mode calls Chrome's built-in `window.ai.languageModel` (Gemini Nano) to reword Line 2 only.
   - Governed by `HNDraft.checkClaim()`: starts with `"A Show HN that links to <domain>"`, cites held comment IDs only, contains no invented numbers/links, and contains &le; 2 extra words.
4. **Tri-Modal Work Taxonomy (PR #89, #90, #91):**
   - Classifies jobs into `remote`, `hybrid`, `onsite`, and `null`.
   - Hybrid positions annotate match reasons with `(the post says hybrid)` without altering remote scoring bonuses.
5. **Continuous Integration Automation (PR #71, #73):**
   - GitHub Actions workflow (`.github/workflows/tests.yml`) running `uv run pytest -q` (1,021 tests) and `node --test` (206 tests) on every PR.
   - Pre-review checklist Item 10 mandates an explicit Rule 7 edge-case testing table in all PR descriptions.
