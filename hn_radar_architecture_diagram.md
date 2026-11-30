# HN Radar — End-to-End System Architecture Specification

> **Document Type:** System Architecture & Technical Design Document  
> **Source Repository:** [researchsite/hn-radar](https://github.com/researchsite/hn-radar)  
> **Synthesis Scope:** Complete integration across all 52 Pull Requests (#1 through #91) and Qodo Bot Review Diagrams.

---

## 1. Executive Summary & Core Mission

**HN Radar** is an autonomous intelligence and matchmaking engine designed around a single guiding principle: **"Arrive with the fix."**

Instead of sending generic job applications or cold outreach messages, HN Radar connects developers to high-signal opportunities on Hacker News by:
1. Ingesting monthly *"Ask HN: Who is hiring?"* threads, parsing job postings, discarding candidate self-pitches, and verifying active status against poster replies.
2. Generating a privacy-respecting **Developer Fingerprint** from public GitHub repositories (languages, topics, notable repos).
3. Deterministically **scoring and matching** jobs against the developer profile with transparent, cited evidence (Rule 1).
4. Discovering relevant **Show HN** product posts for target companies with domain-restricted search, strict ownership semantics (Rule 9), and platform domain risk filtering (PR #50).
5. Extracting actionable sentiment—**pros, bugs, and asks**—from Show HN comments using a local LLM (Ollama), requiring comment-ID citations for every claim.
6. Generating an exact **5-line cited outreach note** via `hnradar draft` (PR #51) that pairs an authentic user-reported bug with the developer's specific open-source repository.
7. Providing **resilient on-disk caching** (PR #53) where read-only or permission-denied cache paths warn safely to stderr and never abort successful data fetches.
8. Orchestrating the full intelligence chain via **`hnradar radar`** (PR #59, #64), scanning up to `--depth` matches to find companies with verified Show HN bugs and drafting outreach with timing instrumentation.
9. Delivering a **zero-backend in-browser engine** (`site/hn-jobs/`) with pure JavaScript ports of fingerprinting and matching (`hn-fit.js`), consolidated signals (`signals.json`), and browser-based 5-line drafting with Chrome's built-in **Gemini Nano** (`window.ai`, PR #75).
10. Hosting a **static product web portal** at `/hn-jobs/` (PR #42, #82, #83) with Pagefind full-text search, company pulse profiles, and backward-compatible redirect shims from `/careers/`.
11. Supporting a **tri-modal work taxonomy** (`remote`, `hybrid`, `onsite`, PR #89, #90, #91) preserving work modes across CLI and browser tables.
12. Enforcing **privacy-preserving client analytics** (Microsoft Clarity with `data-clarity-mask="true"` on all inputs and results, Site Rule S2, PR #81).
13. Automating regression testing via **GitHub Actions CI** (`.github/workflows/tests.yml`, PR #71) executing 1,021 Python tests and 206 Node.js browser tests on every PR.
14. Governing all human and AI code changes through a disciplined **Human + AI Pair Programming Factory** (Goose ticket-worker spike, real-data verification skills, and Qodo automated code reviews enforcing the 10 Python rules and 8 Site rules of `AGENTS.md`).

---

## 2. High-Level Unified System Architecture

The following diagram unifies the entire HN Radar ecosystem, mapping external APIs, source adapters, storage layers, processing pipelines, user CLI commands, security boundaries, and the autonomous agent factory.

```mermaid
graph TB
  %% External Services
  subgraph ExternalServices["External Services & APIs"]
    AlgoliaAPI["Hacker News Algolia REST API<br/>(hn.algolia.com/api/v1)"]
    GitHubAPI["GitHub Public REST API<br/>(api.github.com/users/repos)"]
    LocalOllama["Local / Remote Ollama Server<br/>(localhost:11434 / qwen2.5:7b)"]
  end

  %% Network & Caching Adapters
  subgraph SourceLayer["Source Adapters & Disk Cache (src/hnradar/sources/)"]
    HNSource["sources/hn.py<br/>• find_latest_hiring_story()<br/>• search_show_hn()<br/>• fetch_item()<br/>• Resilient cache write (PR #53)"]
    GHSource["sources/github.py<br/>• fetch_repos()<br/>• Rate limit check<br/>• Hard limit: 2000 repos"]
    OllamaSource["sources/ollama.py<br/>• OllamaClient.complete()<br/>• format: schema<br/>• num_predict: 2048"]
    
    HNCache[("data/cache/hn_*.json<br/>Atomic tempfile+rename<br/>Warns on failure (PR #53)")]
    GHCache[("data/cache/github_*.json<br/>TTL: 1 hour")]
  end

  AlgoliaAPI <-->|HTTP GET| HNSource
  GitHubAPI <-->|"HTTP GET (Bearer Token)"| GHSource
  LocalOllama <-->|HTTP POST /api/chat| OllamaSource
  HNSource <-->|Read / Atomic Write| HNCache
  GHSource <-->|Read / Atomic Write| GHCache

  %% Ingestion & Parsing Subsystem
  subgraph IngestionSubsystem["Ingestion & Data Normalization"]
    ParseComment["parse_comment()<br/>• Pipe header extraction<br/>• Tech stack regex (_STACK, _GO_RE)<br/>• Remote status & URL extraction"]
    CandidateFilter["is_candidate_profile()<br/>• Drops job-seeker pitches<br/>• First-person / Resume heuristics"]
    ClosedDetector["closing_reply_id()<br/>• Scans poster replies<br/>• Natural language clause parser<br/>• Bisect condition checking"]
    JobsJSON[("data/jobs.json<br/>Validated Job Records")]
  end

  HNSource -->|Raw Comment HTML| ParseComment
  ParseComment -->|Parsed Candidate| CandidateFilter
  CandidateFilter -->|Not Candidate| ClosedDetector
  ClosedDetector -->|Enriched with closed_id| JobsJSON

  %% User Fingerprinting Subsystem
  subgraph FingerprintSubsystem["Developer Profiling"]
    ProfileBuilder["build_profile()<br/>• Filters out all forks<br/>• Top 5 languages by byte size<br/>• Top 10 repository topics<br/>• Top 5 notable repos by stars"]
    ProfileJSON[("data/profiles/{user}.json<br/>Pydantic Profile")]
  end

  GHSource -->|Own Repositories| ProfileBuilder
  ProfileBuilder -->|"Validate & Save"| ProfileJSON

  %% Matching Engine Subsystem
  subgraph MatchingSubsystem["Scoring & Recommendation Engine"]
    NormAliases["_norm() Tech Alias Normalizer<br/>(k8s ↔ kubernetes, golang ↔ go)"]
    Scorer["score_job() & top_matches()<br/>• 20 pts per matching language<br/>• 10 pts per matching topic<br/>• 5 pts remote bonus<br/>• Max 100 points"]
    TopMatches["Deterministic Scorer Output<br/>• match command: Top 3 opportunities<br/>• draft command: Evaluates top 10 candidates"]
  end

  JobsJSON --> Scorer
  ProfileJSON --> Scorer
  NormAliases -. Normalizes terms .-> Scorer
  Scorer --> TopMatches

  %% Show HN & Pulse Subsystem
  subgraph PulseSubsystem["Company Radar & AI Pulse Intelligence"]
    ShowHNRanker["showhn.py / build_result()<br/>• URL-restricted Algolia query<br/>• Domain match precedence<br/>• is_platform_domain() check (PR #50)<br/>• Rule 9: Links to domain != ownership"]
    PulseClusterer["pulse/cluster.py<br/>• Selects longest comments (max 60)<br/>• JSON array injection defense<br/>• Pydantic schema validation<br/>• 2-attempt retry loop"]
    PulseVerify["Citation Validator<br/>• Verifies cited comment_ids in thread"]
    PulseJSON[("data/pulse/{story_id}.json<br/>Pros, Bugs, Asks")]
  end

  HNSource --> ShowHNRanker
  HNSource --> PulseClusterer
  OllamaSource <--> PulseClusterer
  PulseClusterer --> PulseVerify
  PulseVerify --> PulseJSON

  %% Outreach Draft Synthesizer Subsystem (PR #51)
  subgraph DraftSubsystem["Outreach Draft Synthesis (PR #51)"]
    DraftMatchLoop["Top 10 Match Evaluator<br/>• Non-platform domain required<br/>• Domain-linked Show HN required<br/>• Cited bug required"]
    DraftWriter["draft/write.py (write_draft)<br/>• System prompt: 5 exact lines<br/>• ModelDraft Pydantic validation<br/>• Line 2 comment citation<br/>• Names developer repo<br/>• Rejects ownership claims (Rule 9)"]
    DraftResultOut["5-Line Outreach Draft<br/>+ Line-by-Line Evidence Citations"]
  end

  TopMatches --> DraftMatchLoop
  ShowHNRanker --> DraftMatchLoop
  PulseJSON --> DraftMatchLoop
  DraftMatchLoop --> DraftWriter
  OllamaSource <--> DraftWriter
  DraftWriter --> DraftResultOut

  %% CLI Layer
  subgraph CLILayer["User Interface (CLI Layer via Typer)"]
    FetchHiringCLI["hnradar fetch-hiring<br/>[--limit, --out, --json]"]
    FingerprintCLI["hnradar fingerprint<br/>[<user> --out-dir]"]
    MatchCLI["hnradar match<br/>[<user> --jobs --json]"]
    ShowHNCLI["hnradar showhn<br/>[<company> --domain --json]"]
    PulseCLI["hnradar pulse<br/>[<story_id> --model --out]"]
    DraftCLI["hnradar draft<br/>[<user> --model --pulse-dir]"]
    RadarCLI["hnradar radar<br/>[<user> --depth --limit]"]
  end

  %% Browser Client Subsystem
  subgraph BrowserSubsystem["Client-Side In-Browser Engine (site/hn-jobs/)"]
    check_html["check.html<br/>Guided Candidate Evaluation UI"]
    hn_fit_js["hn-fit.js<br/>Pure JS Fingerprint & Matcher"]
    hn_draft_js["hn-draft.js<br/>5-Line Outreach Synthesizer"]
    hn_ai_js["hn-ai.js<br/>Chrome Prompt API (Gemini Nano)"]
    signals_json[("site/hn-jobs/signals.json<br/>Consolidated Public Signals")]
  end

  %% CI Workflow
  subgraph CIWorkflow["Continuous Integration (.github/workflows/tests.yml)"]
    ci_pytest["Python Tests: pytest (1,021 tests)"]
    ci_node["Site JS Tests: node --test (206 tests)"]
  end

  FetchHiringCLI --> IngestionSubsystem
  FingerprintCLI --> FingerprintSubsystem
  MatchCLI --> MatchingSubsystem
  ShowHNCLI --> ShowHNRanker
  PulseCLI --> PulseSubsystem
  DraftCLI --> DraftSubsystem
  RadarCLI --> MatchingSubsystem
  RadarCLI --> DraftSubsystem
  check_html --> hn_fit_js
  check_html --> hn_draft_js
  hn_draft_js --> hn_ai_js
  hn_fit_js --> signals_json

  %% Security & Sanitization
  subgraph SecurityLayer["Security & Sanitization Boundary"]
    TerminalSanitizer["_terminal_safe() (Rule 8)<br/>• Strips Cc control codes (ESC, BEL, CR)<br/>• Drops Cf format codes (Bidi overrides)<br/>• stdout JSON uses ensure_ascii=True"]
    URLSandbox["URL Sandbox Boundary (Rule 4)<br/>• Untrusted URLs only parsed, never fetched"]
    PrivacyBoundary["Privacy Boundary (Rule 5)<br/>• Public repo stats only, zero resume scraping"]
  end

  CLILayer -. Sanitized by .-> TerminalSanitizer
  ShowHNRanker -. Enforces .-> URLSandbox
  ProfileBuilder -. Enforces .-> PrivacyBoundary

  %% Development Engine & Qodo Review Quality Gate
  subgraph DevEngine["Engineering Workflow & Qodo Review Gate"]
    HumanDev["Human Engineer (Sham)<br/>+ AI Pair (Claude Sonnet)<br/>• Hand-crafted implementations & commands"]
    GooseOneOff["Goose Experiment (PR #9)<br/>• One-off trial on Ticket #5 only"]
    LocalVerify["Local Verification & Quality Gate<br/>• uv run pytest -q<br/>• verify-jobs-parse real-data skill"]
    GitHubPRs["GitHub Pull Requests<br/>(Branch pushes & reviews)"]
    QodoReview["Qodo Code Review Bot<br/>• Automated architecture diagrams<br/>• AGENTS.md Review Standards (Rules 9, 10)"]
    ReviewTriage["Human Review Triage & Fixes<br/>• fix: ... review round 1 commits<br/>• Human maintainer merge to main"]
  end

  HumanDev --> LocalVerify
  GooseOneOff -. One-time experiment .-> GitHubPRs
  LocalVerify --> GitHubPRs
  GitHubPRs --> QodoReview
  QodoReview --> ReviewTriage
  ReviewTriage -->|"Merge Approval"| GitHubPRs
```

---

## 3. Subsystem Deep-Dive Diagrams

### 3.1. Job Ingestion & Sanitization Pipeline (Data Flow)

When `hnradar fetch-hiring` executes, it performs a complete sweep across the monthly Hacker News thread.

```mermaid
sequenceDiagram
    autonumber
    actor User as User / CLI
    participant CLI as cli.fetch_hiring
    participant HN as sources/hn.py
    participant Cache as data/cache/
    participant Algolia as HN Algolia API
    participant Parse as parse.py
    participant Closed as closed.py
    participant Disk as data/jobs.json

    User->>CLI: hnradar fetch-hiring [--limit N] [--out PATH]
    CLI->>HN: find_latest_hiring_story()
    HN->>Cache: Check cached story (TTL: 1h)
    alt Cache Miss
        HN->>Algolia: GET search_by_date?tags=story,author_whoishiring
        Algolia-->>HN: JSON stories
        HN->>Cache: Atomic write cache file (Warns on failure, PR #53)
    end
    HN-->>CLI: Return story_id & title

    CLI->>HN: fetch_item(story_id)
    HN->>Cache: Check cached item (TTL: 6h)
    alt Cache Miss
        HN->>Algolia: GET items/{story_id}
        Algolia-->>HN: Full comment tree
        HN->>Cache: Atomic write cache file (Warns on failure, PR #53)
    end
    HN-->>CLI: Full item payload with children

    loop For each top-level comment
        CLI->>Parse: parse_comment(comment_id, html_text)
        Parse-->>CLI: Job(company, role, location, remote, stack, url)
        CLI->>Parse: is_candidate_profile(text)
        alt Is Candidate Pitch
            CLI->>CLI: Increment skipped_candidates count
        else Genuine Job Listing
            CLI->>Closed: closing_reply_id(comment_node)
            Closed-->>CLI: closing_id or None
            CLI->>CLI: Append to valid jobs list
        end
    end

    CLI->>Disk: Write atomic data/jobs.json
    CLI->>CLI: Apply _terminal_safe() [Rule 8]
    CLI-->>User: Render ASCII table or JSON stdout + summary
```

---

### 3.2. Developer Fingerprinting & Deterministic Match Pipeline

The `fingerprint` and `match` commands work in tandem to provide transparent, cited career recommendations.

```mermaid
graph TD
  subgraph Fingerprinting["1. Profile Fingerprint Phase"]
    UserArg["Username Argument"] --> CLI_FP["hnradar fingerprint <user>"]
    CLI_FP --> GH_Source["sources/github.py"]
    GH_Source -->|"GET /users/{user}/repos"| GH_API["GitHub REST API"]
    GH_API -->|Public Repos| FilterForks{"Is Fork?"}
    FilterForks -->|Yes| DropFork["Discard Fork"]
    FilterForks -->|No| KeepRepo["Retain Author's Repo"]
    
    KeepRepo --> AggLang["Aggregate Byte Size per Language<br/>(Keep Top 5)"]
    KeepRepo --> AggTopics["Count Topics Occurrence<br/>(Keep Top 10)"]
    KeepRepo --> TopRepos["Sort by Stars Descending<br/>(Keep Top 5 Notable)"]
    
    AggLang --> PydanticProfile["Pydantic Profile Model"]
    AggTopics --> PydanticProfile
    TopRepos --> PydanticProfile
    PydanticProfile --> SaveProfile[("data/profiles/{user}.json")]
  end

  subgraph Matching["2. Job Matching Phase"]
    CLI_Match["hnradar match <user>"] --> ReadProfile[("data/profiles/{user}.json")]
    CLI_Match --> ReadJobs[("data/jobs.json")]
    
    ReadProfile --> MatchEngine["Deterministic Match Engine"]
    ReadJobs --> MatchEngine
    
    MatchEngine --> AliasNorm["_norm() Alias Canonicalization<br/>(postgres ↔ postgresql, ts ↔ typescript)"]
    AliasNorm --> ScoreCalc["Scoring Algorithm:<br/>• Language Overlap: +20 pts<br/>• Topic Overlap: +10 pts<br/>• Remote Bonus: +5 pts (if stack overlap)<br/>• Max Score: 100 pts"]
    
    ScoreCalc --> EvGen["Evidence Synthesizer (Rule 1):<br/>• 'Your Python work matches stack'<br/>• 'Your repo fastapi-app is written in Python'<br/>• 'Your repos use topic kubernetes'"]
    
    EvGen --> HeapSort["heapq.nlargest(limit, ...)<br/>• hnradar match: limit=3 (Top 3)<br/>• hnradar draft: limit=11 (Scans top 10)"]
    HeapSort --> FinalMatches["Top 3 Scored Matches for User (match)<br/>or Ranked Candidate Stream (draft)"]
  end

  SaveProfile --> ReadProfile
```

---

### 3.3. Pulse Qualitative Sentiment Pipeline (Ollama LLM)

The `pulse` command utilizes a local LLM to structure feedback into pros, bugs, and asks with strict citation guarantees.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant CLI as hnradar pulse
    participant HN as sources/hn.py
    participant Cluster as pulse/cluster.py
    participant Schema as pulse/schema.py
    participant Ollama as sources/ollama.py (OllamaClient)
    participant Disk as data/pulse/{story_id}.json

    User->>CLI: hnradar pulse 12345 [--model qwen2.5:7b]
    CLI->>HN: fetch_item(12345)
    HN-->>CLI: Return Show HN story & comments

    CLI->>Cluster: cluster(story_id, title, comments, client)
    Cluster->>Cluster: select_comments(): Filter text, sort by length (longest first, max 60, cut to 1500 chars)
    Cluster->>Cluster: Re-sort selected comments in thread order
    Cluster->>Cluster: Enforce MIN_COMMENTS >= 3

    Cluster->>Schema: ModelReply.model_json_schema()
    Schema-->>Cluster: JSON Schema definition

    loop Up to 2 Attempts (Rule 2 & Retry Logic)
        Cluster->>Ollama: complete(system_prompt, user_prompt, schema)
        Note over Ollama: Options: temperature=0, num_predict=2048
        Ollama-->>Cluster: Raw JSON string reply
        Cluster->>Schema: ModelReply.model_validate_json(raw)
        alt Validation Error
            Schema-->>Cluster: ValidationError (loc, message)
            Cluster->>Cluster: Format clean input-free error message
        else Schema Passes
            Cluster->>Cluster: _check_ids(): Verify all cited comment_ids belong to the thread
            alt Unknown IDs Found
                Cluster->>Cluster: Reject attempt (IDs not in thread)
            else IDs Verified
                Cluster-->>CLI: Return validated PulseResult
            end
        end
    end

    CLI->>Disk: Atomically write data/pulse/{story_id}.json
    CLI-->>User: Output terminal table of Pros, Bugs, and Asks with Comment Citations
```

---

### 3.4. 5-Line Outreach Draft Generation Pipeline (`hnradar draft` — PR #51)

The `draft` command brings together developer profile matching, company domain validation, Show HN sentiment bugs, and local LLM composition into an exact 5-line cited outreach note.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant CLI as hnradar draft <user>
    participant Match as match.top_matches()
    participant ShowHN as showhn.search_show_hn()
    participant Pulse as _cited_bug() (Pulse)
    participant Writer as draft/write.py (write_draft)
    participant Ollama as sources/ollama.py (OllamaClient)

    User->>CLI: hnradar draft username [--model qwen2.5:7b]
    CLI->>Match: top_matches(profile, jobs, limit=11)
    Match-->>CLI: Top 10 scored matches

    loop For each match in Top 10
        CLI->>CLI: Extract matched repo and job URL domain
        alt No matched repo or domain missing
            CLI->>CLI: Record skip reason & continue
        end
        CLI->>CLI: Check is_platform_domain(domain) [PR #50]
        alt Domain is shared/platform host (github.io, notion.so)
            CLI->>CLI: Record platform skip reason & continue
        end
        CLI->>ShowHN: search_show_hn(company, domain=domain)
        ShowHN-->>CLI: Candidate stories
        alt No story links to domain or low confidence
            CLI->>CLI: Record skip reason & continue
        end
        CLI->>Pulse: _cited_bug(story_id, comments, pulse_dir, client)
        Pulse-->>CLI: (summary, cited_comments) or None
        alt No cited bug found in Show HN comments
            CLI->>CLI: Record skip reason & continue
        else Valid bug found!
            CLI->>Writer: write_draft(user, company, domain, repo, problem, cited, client)
            loop Up to 2 Attempts (Rule 2)
                Writer->>Ollama: complete(SYSTEM_PROMPT, facts_json, ModelDraft.schema)
                Ollama-->>Writer: JSON string
                Writer->>Writer: ModelDraft.model_validate_json(raw)
                Writer->>Writer: _check(): Exactly 5 lines, line 2 cites comments, names repo, rejects forbidden phrases
            end
            Writer-->>CLI: DraftResult (lines, evidence)
            Note over CLI: Match succeeded -- break out of loop
        end
    end

    alt Match Found & Drafted
        CLI-->>User: Print 5-line outreach note + line-by-line comment citations and repo details
        User->>User: Human reviews note and citations (Rule 4: Nothing sent automatically)
    else No Usable Match in Top 10
        CLI-->>User: Print "No cited problem found", list skipped matches, and exit 0
    end
```

---

### 3.5. Autonomous Agent Factory & Quality Gate Cycle

The project implements a fully autonomous ticket-worker loop with rigorous architectural oversight.

```mermaid
stateDiagram-v2
    [*] --> IssueScoping: Human developer authors GitHub issue with acceptance criteria
    
    state EngineeringWorkflow {
        [*] --> Implementation: Developer (Sham) pairs with Claude Sonnet
        Implementation --> TestsAndChecks: Minimal clean diff + edge-case tests
        TestsAndChecks --> LocalVerify: uv run pytest -q
        LocalVerify --> RealDataCheck: verify-jobs-parse skill check (PR #48)
        RealDataCheck --> PushBranch: git commit & git push origin feat/...
        PushBranch --> OpenPR: gh pr create with checklist
    }

    state HistoricalGooseExperiment {
        Issue5: Ticket #5 (fetch-hiring --json)
        GooseRun: Goose ticket-worker recipe (PR #9 only)
        Issue5 --> GooseRun
    }

    OpenPR --> QodoReview: GitHub webhook activates qodo-code-review[bot]
    
    state QodoReviewGate {
        [*] --> GenerateDiagrams: Synthesize Mermaid architecture delta
        GenerateDiagrams --> ClassifyFindings: Categorize into High, Medium, Low
        ClassifyFindings --> ApplyReviewStandards: Evaluate against AGENTS.md rules (Rules 9, 10)
    }

    QodoReviewGate --> DeveloperTriage: Human reviews Qodo findings
    
    state RemediationLoop {
        DeveloperTriage --> FixRequired: High / Medium findings need resolution
        FixRequired --> Round1Commit: Write tests and push review remediation commit
        Round1Commit --> QodoReviewGate: Re-review updated diff
        DeveloperTriage --> GatePassed: All findings resolved or verified safe
    }

    GatePassed --> HumanSignoff: Maintainer verifies final clean diff
    HumanSignoff --> MergedMain: Merged to main (or stacked branch for careers)
    MergedMain --> [*]
```

---


---

## 3.8. Diagram 7: Browser-Side Zero-Backend Matching & On-Device AI Flow

PR #56, #57, #65, #66, #67, and #75 introduced complete parity in the browser. A candidate can discover matches and synthesize cited outreach notes completely client-side without transmitting personal data to any external backend server.

```mermaid
sequenceDiagram
  autonumber
  actor User as Candidate Developer
  participant Browser as Browser Client (site/hn-jobs/)
  participant GitHub as GitHub Public API
  participant StaticData as Static Files (signals.json / jobs.json)
  participant Nano as Chrome On-Device Gemini Nano (window.ai)

  User->>Browser: Enters GitHub username
  Browser->>GitHub: GET api.github.com/users/{user}/repos (capped at 2000)
  GitHub-->>Browser: Public repos JSON
  Browser->>Browser: hn-fit.js computes profile (languages, topics, notable repos)
  Browser->>StaticData: Fetch jobs.json and signals.json
  StaticData-->>Browser: Public jobs and precomputed Show HN signals
  Browser->>Browser: hn-fit.js computes deterministic fit scores
  Browser-->>User: Renders ranked matches + fit reasons

  opt Generate Outreach Note
    User->>Browser: Clicks "Write note"
    alt Template-First (Default)
      Browser->>Browser: hn-draft.js synthesizes 5-line note from facts
    else Built-in Browser AI (Optional)
      Browser->>Nano: prompt(CLAIM_PROMPT with bug and comments)
      Nano-->>Browser: JSON {"text": "...", "comment_ids": [...]}
      Browser->>Browser: checkClaim() validates sentence and comment citations
    end
    Browser->>Browser: checkDraft() validates 5-line rules & citations
    Browser-->>User: Displays verified 5-line outreach note (Copy button)
  end
```

---

## 3.9. Diagram 8: End-to-End `hnradar radar` Orchestration & Depth Search Pipeline

PR #59 and #64 introduced the unified `hnradar radar USERNAME` command. Instead of terminating if the top 3 matches lack Show HN posts, the `--depth` flag scans deeper through the candidate rankings until `--limit` (default 3) valid outreach drafts are generated.

```mermaid
flowchart TD
  subgraph RadarPipeline["hnradar radar USERNAME (--depth N --limit L)"]
    Start([CLI Invocation]) --> Step1[Step 1: fingerprint<br/>Fetch GitHub profile]
    Step1 --> Step2[Step 2: match<br/>Score jobs against profile]
    Step2 --> Step3{Candidate Loop<br/>up to --depth matches}
    
    Step3 -->|Next Match| EvalStory[Step 3: showhn<br/>Search domain-restricted Show HN story]
    EvalStory --> StoryCheck{Story Found?}
    StoryCheck -->|No| SkipCompany[Record 'no_show_hn'<br/>Continue loop] --> Step3
    
    StoryCheck -->|Yes| EvalPulse[Step 4: pulse<br/>Cluster comments into pros, bugs, asks]
    EvalPulse --> SignalCheck{Bug Cited?}
    SignalCheck -->|No| SkipPulse[Record 'not_enough_signal'<br/>Continue loop] --> Step3
    
    SignalCheck -->|Yes| EvalDraft[Step 5: draft<br/>Synthesize 5-line outreach note]
    EvalDraft --> DraftCheck{Draft Valid?}
    DraftCheck -->|No| SkipDraft[Record 'no_draft'<br/>Continue loop] --> Step3
    
    DraftCheck -->|Yes| CollectDraft[Add to results list]
    CollectDraft --> LimitCheck{Limit reached?<br/>count == --limit}
    LimitCheck -->|No| Step3
    LimitCheck -->|Yes| OutputResults[Output Summary Table & Timing Metrics]
    Step3 -->|Depth Exhausted| OutputResults
  end
```

## 4. Comprehensive Catalog of Qodo PR Diagrams

The following section catalogues the architectural diagrams generated by **Qodo Code Review** across all 26 closed Pull Requests in `researchsite/hn-radar`, documenting the chronological evolution of the system.

### PR #1: feat: add hnradar fetch-hiring command
- **Status:** `Merged`
- **Architectural Contribution:** Initial foundation PR. Added fetch-hiring command and core parser. (Note: Developer's Qodo account access was blocked until November 11, 2026; once unblocked on Nov 11, /agentic_review ran cleanly without errors).

```mermaid
graph TD
  HN["HN Algolia API"] --> Fetch["fetch-hiring CLI"] --> Parser["Job Parser"] --> Jobs[("data/jobs.json")]
  Fetch --> Table["CLI Table Output"]
```

---
### PR #2: docs: AGENTS.md factory rules
- **Status:** `Merged`
- **Architectural Contribution:** Codified the initial 5 AGENTS.md factory rules governing citation, schema validation, network isolation, sandboxing, and minimal personal data.

```mermaid
graph TD
  A["Coding agents"] --> B["AGENTS.md"] --> C["Setup and checks"]
  B --> D["Development rules"] --> E["Target modules"]
```

---
### PR #6: feat: add hnradar fingerprint command (#3)
- **Status:** `Merged`
- **Architectural Contribution:** Added GitHub user fingerprinting, analyzing up to 2000 public repos (excluding forks) to extract top 5 languages, top 10 topics, and top 5 notable repos.

```mermaid
graph TD
  CLI["Fingerprint CLI"] --> Source["GitHub source"] --> API["GitHub REST API"]
  Source --> Cache[("Response cache")]
  CLI --> Builder["Profile builder"] --> Model["Pydantic Profile"] --> Output[("Profile JSON")]
```

---
### PR #7: docs: add AGENTS.md rules 6 and 7 (limits fail loudly, edge-case tests)
- **Status:** `Merged`
- **Architectural Contribution:** Introduced Rule 6 (limits fail loudly, no truncated silent outputs) and Rule 7 (every PR must ship edge-case tests for empty, limit, over-limit, and upstream errors).

```mermaid
graph TD
  F["Review findings"] --> A["AGENTS.md rules"] --> C["Future changes"]
  C --> L["Loud failures"]
  C --> T["Edge-case tests"]
```

---
### PR #8: feat: add Goose ticket-worker recipe and agent poller
- **Status:** `Merged`
- **Architectural Contribution:** Created autonomous engineering pipeline: PowerShell poller with OS named mutex single-instance guard and Goose ticket-worker recipe operating in isolated worktrees.

```mermaid
graph TD
  A["PowerShell poller"] --> B{"Ready issue?"} -->|yes| C["Goose runner"] --> D["Ticket recipe"] --> E["Git and tests"] -->|passes| F["GitHub PR"]
  B -->|none| G["Quiet exit"]
  E -->|blocked| H["Needs human"]
  C -->|run fails| H
```

---
### PR #9: feat: add --json option to fetch-hiring (#5)
- **Status:** `Merged`
- **Architectural Contribution:** Added --json option and clean terminal table default for fetch-hiring, allowing composable piping into downstream tools.

```mermaid
graph TD
  CLI["fetch-hiring CLI"] --> HN["HN source"] --> Parser["Job parser"] --> Mode{"JSON flag?"} -->|yes| Stdout["JSON stdout"]
  Mode -->|no| File["Jobs file"]
```

---
### PR #10: fix: cloud model and stricter tool rules for the ticket worker
- **Status:** `Merged`
- **Architectural Contribution:** Upgraded worker to gpt-oss:20b-cloud, added strict directives forbidding deleting existing code and requiring full file writes.

```mermaid
graph TD
  P["Issue poller"] --> G["Goose run"] --> M["Cloud model"] --> T["Shell and write tools"] --> F["Worktree files"]
  R["Worker recipe"] --> G
  R --> M
```

---
### PR #11: feat: rule 8 - clean untrusted post text before printing
- **Status:** `Merged`
- **Architectural Contribution:** Added Rule 8: untrusted text from HN/GitHub must be cleaned before printing (strips Cc control characters, Cf bidi overrides; ensure_ascii=True on stdout JSON).

```mermaid
graph TD
  A["HN posts"] --> B["Comment parser"] --> C["Job records"] --> D["Terminal cleaner"] --> E["CLI table"]
  C --> F["JSON output"]
  A --> D
```

---
### PR #21: feat: hnradar showhn - find a company's Show HN story
- **Status:** `Merged`
- **Architectural Contribution:** Introduced showhn command to discover Show HN posts via Algolia, ranking by domain match, points, and recency with atomic cache writes.

```mermaid
sequenceDiagram
    actor User
    participant CLI
    participant HNSource as HN Source
    participant Cache
    participant Algolia
    participant Ranker
    User->>CLI: showhn company and domain
    CLI->>CLI: Validate input
    CLI->>HNSource: Search Show HN
    HNSource->>Cache: Read cached response
    alt Valid cached response
        Cache-->>HNSource: Validated hits
    else Cache miss or invalid entry
        HNSource->>Algolia: Relevance search
        Algolia-->>HNSource: Hits and total count
        HNSource->>HNSource: Validate response
        HNSource->>Cache: Atomic cache write
    end
    HNSource-->>CLI: Mapped hits and total count
    CLI->>Ranker: Rank against domain
    Ranker-->>CLI: Top five and confidence
    CLI-->>User: Table or JSON
```

---
### PR #22: docs: add quality gate (definition of done) to AGENTS.md and the ticket-worker recipe
- **Status:** `Merged`
- **Architectural Contribution:** Formalized Definition of Done: High and Medium findings must be fixed with tests, Low findings reported, disagreements require code citations, latest commit covered.

```mermaid
graph TD
  Gate["Quality gate"] --> Worker["Ticket worker"] --> Findings["Review findings"] --> Fixes["Finding fixes"] --> Checks["Tests and smoke"] --> PR["Open PR"] --> Poller["Issue poller"] --> Human["Human review"]
  PR --> Findings
  Gate --> Human
```

---
### PR #24: feat: hnradar match - top 3 jobs for a user (#12)
- **Status:** `Merged`
- **Architectural Contribution:** Introduced match command: deterministic scoring (20 pts language, 10 pts topic, 5 pts remote bonus, max 100), alias normalization, and cited reason generation.

```mermaid
graph TD
  CLI["Match CLI"] --> Profile[("Saved profile")] --> Scorer["Job scorer"] --> Result["Match result"] --> Output["Table or JSON"]
  CLI --> Jobs[("Saved jobs")] --> Scorer
```

---
### PR #28: docs: pre-review checklist in AGENTS.md
- **Status:** `Merged`
- **Architectural Contribution:** Added 9-point pre-review checklist addressing recurring defect patterns (ticket line-by-line, clean input failures, ambiguity rejection, identity checking).

```mermaid
graph TD
  A["PR changes"] --> B["Pre-review checklist"] --> C{"Ready for review?"} -->|Yes| D["Request review"] --> E["Quality gate"]
  C -->|No| A
```

---
### PR #29: docs: README with setup and how to run every command
- **Status:** `Merged`
- **Architectural Contribution:** Added full repository README with setup, uv invocation patterns, and command documentation for fetch-hiring, showhn, fingerprint, and match.

```mermaid
graph TD
  HN["HN API"] --> Fetch["fetch-hiring"] --> Jobs[("jobs.json")] --> Match["match"]
  GitHub["GitHub API"] --> Fingerprint["fingerprint"] --> Profiles[("profile JSON")] --> Match
  HN --> ShowHN["showhn"]
```

---
### PR #30: feat: flag closed jobs from the poster's own replies (#25)
- **Status:** `Merged`
- **Architectural Contribution:** Added closed.py parser: analyzes author's child replies to detect closing notices with natural language clause parsing and bisect positioning.

```mermaid
graph TD
  HN["HN thread"] --> Fetch["Fetch hiring"] --> Parse["Parse comment"] --> Jobs["Job JSON"]
  Fetch --> Scan["Poster reply scan"] --> Check{"Closing notice?"} --> Jobs
```

---
### PR #33: feat: showhn URL-restricted domain query (#20)
- **Status:** `Merged`
- **Architectural Contribution:** Added secondary Algolia search with restrictSearchableAttributes=url when --domain is provided, deduplicating IDs and aggregating total counts.

```mermaid
sequenceDiagram
    actor User
    participant CLI as showhn CLI
    participant Search as HN search
    participant Cache as Response cache
    participant API as Algolia API
    participant Rank as Result ranking
    User->>CLI: company and optional domain
    CLI->>Search: search_show_hn
    Search->>Cache: look up name query
    opt cache miss
        Search->>API: name search
        API-->>Search: name hits
        Search->>Cache: save validated response
    end
    opt domain provided
        Search->>Cache: look up URL query
        opt cache miss
            Search->>API: URL-restricted search
            API-->>Search: URL hits
            Search->>Cache: save validated response
        end
        Note over Search: Deduplicate IDs and compute total
    end
    Search-->>CLI: hits and total or error
    CLI->>Rank: build_result
    Rank-->>CLI: domain-first top five
    CLI-->>User: candidates or error
```

---
### PR #34: experiment: showhn fallback and labels (Day 11, do not merge)
- **Status:** `Experiment (Closed, Not Merged)`
- **Architectural Contribution:** Day 11 Seeded-Defect Experiment A (do not merge): Intentionally tested Qodo review bot by introducing subtle fallback behavior and misleading labels when URL search fails. Closed unmerged as planned once Qodo triaged the behavior.

```mermaid
graph TD
  CLI["showhn CLI"] --> Name["Name search"] --> Domain{"Domain provided?"} -->|yes| URL["URL search"] -->|available| Merge["Deduplicate hits"] --> Rank["Rank candidates"] --> Out["Table or JSON"]
  Domain -->|no| Rank
  URL -->|unavailable| Rank
```

---
### PR #35: docs: AGENTS.md rule 9, a domain match is never company ownership
- **Status:** `Merged`
- **Architectural Contribution:** Added Rule 9: a domain match means a story links to that domain, never that the company owns it or posted it (protects against multi-tenant platforms like notion.so).

```mermaid
graph TD
  A["AGENTS.md rule 9"] --> B["Qodo re-import"]
  B --> C["Future reviews"]
  C --> D["Show HN wording"]
```

---
### PR #36: experiment: showhn domain search (Day 11 run B, do not merge)
- **Status:** `Experiment (Closed, Not Merged)`
- **Architectural Contribution:** Day 11 Seeded-Defect Experiment B (do not merge): Intentionally tested Qodo review bot detection on a second seeded variation combining name and URL queries into a coordinator. Closed unmerged as planned.

```mermaid
graph TD
  CLI["showhn CLI"] --> Search["Search coordinator"] --> Name["Name search"] --> Merge["Deduplicate hits"] --> Rank["Rank candidates"] --> Output["Table or JSON"]
  Search -->|"if domain"| URL["URL search"] --> Merge
```

---
### PR #39: docs: AGENTS.md rule 10, a failed upstream request is never returned as complete
- **Status:** `Merged`
- **Architectural Contribution:** Added Rule 10: any failed request to Algolia, GitHub, or Ollama must raise an error and exit 1; never swallow failures into partial results.

```mermaid
graph TD
  U["Upstream services"] --> S["Source adapters"] --> C["CLI commands"] --> O["Visible outcome"]
  R["Rule 10"] -. governs .-> S
  R -. governs .-> C
```

---
### PR #43: feat: careers-only full-text search with its own Pagefind index (#40)
- **Status:** `Merged into stacked branch feat/site-careers (NOT main)`
- **Architectural Contribution:** Integrated isolated Pagefind 1.6.0 static indexing over jobs.json for full-text careers search in site/careers/pagefind/. Part of the 3-tier careers branch stack (PR #42 OPEN against main, PR #43 MERGED into stack, PR #44 OPEN against stack).

```mermaid
graph TD
  Jobs[("Jobs JSON")] --> Builder["Index builder"] --> CLI["Pagefind CLI"] --> Index[("Careers index")] --> Helper["HN search"] --> Explorer["Job explorer"]
  Jobs --> Explorer
  Helper -->|"Index unavailable"| Fallback["Field fallback"] --> Explorer
```

---
### PR #46: feat: skip candidate profiles in fetch-hiring and report the count (#45)
- **Status:** `Merged`
- **Architectural Contribution:** Added is_candidate_profile() to filter out self-promotional job seekers from fetch-hiring, keeping data/jobs.json strictly hiring companies.

```mermaid
graph TD
  A["HN comments"] --> B["Limit slice"] --> C["Parse comment"] --> D{"Candidate profile?"}
  D -->|No| E["Kept jobs"] --> F["Jobs output"]
  D -->|Yes| G["Skip count"] --> H["CLI note"]
```

---
### PR #48: feat: verify-jobs-parse skill, a real-data check for parser changes
- **Status:** `Merged`
- **Architectural Contribution:** Added Claude skill and compare_jobs.py to verify parser changes against live HN threads, validating must-keep/must-exclude IDs and baseline stability.

```mermaid
graph TD
  Skill["Verification skill"] --> Preflight["Tests and hash"] --> Fetch["Fetch hiring"] --> Scratch[("Scratch jobs")] --> Compare["Compare IDs"] --> Report[("JSON report")]
  Baseline[("Baseline jobs")] --> Compare
  Fetch --> Thread[("Cached thread")]
  Thread --> Compare
```

---
### PR #49: feat: hnradar pulse STORY_ID groups Show HN comments into pros, bugs and asks (#13)
- **Status:** `Merged`
- **Architectural Contribution:** Introduced pulse command: leverages local Ollama LLM (qwen2.5:7b) to cluster comments into pros, bugs, and asks with mandatory comment ID citation.

```mermaid
graph TD
  CLI["Pulse CLI"] --> HN["Cached HN source"] --> Cluster["Comment selection"] --> Ollama["Ollama client"] --> Validate["Reply validation"] --> Output[("Pulse JSON")]
  CLI --> Output
```

---
### PR #50: feat: showhn flags platform domains as low confidence (#38)
- **Status:** `Merged`
- **Architectural Contribution:** Flags shared/platform domains (github.com, notion.so, substack.com, form hosts) as low confidence (Rule 9). Links to platform domains may belong to someone else, not the company.

```mermaid
graph TD
  CLI["showhn CLI"] --> Search["HN search"] --> Rank["Candidate ranking"] --> Check{"Platform host?"} -->|confidence flag| Result["ShowHNResult"] --> Output["Table or JSON"]
  Domains["Platform domains"] --> Check
  Rank -->|candidates| Result
```

---
### PR #51: feat: hnradar draft writes a 5-line cited outreach note (#14)
- **Status:** `Merged`
- **Architectural Contribution:** Introduced draft command: evaluates top 10 matches, requires non-platform domain, Show HN link, and cited bug from comments. Writes a 5-line outreach note via local LLM with strict validation (Rule 1 & Rule 2).

```mermaid
graph TD
  A["Profile and jobs"] --> B["Top 10 matches"] --> C{"Matched repo and domain?"} -- "Yes" --> D["Domain-safe Show HN"] --> E{"Cited bug?"} -- "Yes" --> F["Draft validation"] --> G["Note and evidence"]
  C -- "No" --> H["Skip or explain"]
  D -- "No matching story" --> H
  E -- "No" --> H
```

---
### PR #53: fix: an unwritable HN cache no longer fails a successful fetch (#52)
- **Status:** `Merged`
- **Architectural Contribution:** Resilient cache writing: an unwritable or permission-denied cache directory emits a single safe warning to stderr and returns the fetched data instead of crashing the CLI command.

```mermaid
graph TD
  A["CLI commands"] --> B["Fetch HN JSON"] --> C{"Valid response?"}
  C -- "yes" --> D["Write cache"] --> E{"Write fails?"}
  C -- "no" --> H["Raise error"]
  E -- "yes" --> F["Warn once"] --> G["Return data"]
  E -- "no" --> G
```

---


### Pull Request #42: HN Radar Careers Site Pages (#23)
* **Status:** 🟢 **MERGED into `main`** (Commit `6ab1a19`)
* **Base:** `main` | **Branch:** `feat/site-careers` | **Review Rounds:** 2 rounds
* **Architectural Contribution:** Introduces the static job portal (`site/hn-jobs/`, originally `/careers/`): interactive Job Explorer (`index.html`), hiring trends and language statistics (`insights.html`), and architecture narrative (`journey.html`).

```mermaid
flowchart TD
  JobsData[("data/jobs.json")] --> BuildScript["build_careers_pages.py"]
  BuildScript --> IndexHTML["site/hn-jobs/index.html<br/>Filterable Job Explorer"]
  BuildScript --> InsightsHTML["site/hn-jobs/insights.html<br/>Hiring Trends & Tech Stack Stats"]
  BuildScript --> JourneyHTML["site/hn-jobs/journey.html<br/>Architecture & Methodology"]
```

---

### Pull Request #44: Company Page, First Slice (#41)
* **Status:** 🟢 **MERGED into `feat/site-careers` & `main`** (Commit `28463c1`)
* **Base:** `feat/site-careers` | **Branch:** `feat/careers-company` | **Review Rounds:** 1 round
* **Architectural Contribution:** Creates company-specific detail pages (`site/hn-jobs/company.html`) integrating job requirements, Show HN product launches, and sentiment clusters (pros, bugs, asks).

```mermaid
flowchart TD
  JobsData[("data/jobs.json")] --> BuildCompany["build_company_pages.py"]
  ShowHNData[("data/showhn/*.json")] --> BuildCompany
  PulseData[("data/pulse/*.json")] --> BuildCompany
  BuildCompany --> CompanyHTML["site/hn-jobs/company.html<br/>Deep Dive with Sentiment & Show HN"]
```

### Pull Request #59: `hnradar radar` Command and "Check yours" Page (#15)
* **Status:** 🟢 **MERGED into `main`** (Commit `e286ba5`)
* **Base:** `main` | **Branch:** `feat/15-radar` | **Review Rounds:** 1 round
* **Architectural Contribution:** Introduces the end-to-end `hnradar radar USERNAME` command, executing the full pipeline (`fingerprint` -> `match` -> `showhn` -> `pulse` -> `draft`) in order. Adds `src/hnradar/steps.py` to time each step and halt on failure (Rules 6 & 10). Adds initial browser-based evaluation UI in `site/hn-jobs/check.html`.
* **Qodo Findings & Remediation:** Qodo flagged that the example test in `check.html` took the repo language from an arbitrary string instead of the example's draft; fixed in commit `8b15fdf`. Fit scores and reasons verified directly from the matcher in commit `7c54cf5`.

```mermaid
flowchart TD
  User([Developer]) --> RadarCLI["hnradar radar USERNAME"]
  RadarCLI --> StepRunner["src/hnradar/steps.py<br/>Times each step: fingerprint -> match -> showhn -> pulse -> draft"]
  StepRunner --> FailureRule{"Step Failed?<br/>(Rule 6 & Rule 10)"}
  FailureRule -->|Yes| Halt["Halt pipeline<br/>Status: failed (never half-finished)"]
  FailureRule -->|No| OutputTable["Output formatted table with ranks, scores, Show HN stories, and notes"]
  RadarCLI --> WebLanding["site/hn-jobs/check.html<br/>Interactive browser-based evaluation"]
```

---

### Pull Request #60: Data Refresh for November 2026 Thread (#54)
* **Status:** 🟢 **MERGED into `main`** (Commit `2908549`)
* **Base:** `main` | **Branch:** `fix/54-refresh-jobs` | **Review Rounds:** 1 round
* **Architectural Contribution:** Ingested the live November 2026 Hacker News hiring thread, producing 233 clean job postings with candidate self-pitch profiles filtered out.
* **Qodo Findings & Remediation:** Qodo's automated review identified subtle parser edge cases on live comments, spawning Issue #61 and PR #62.

```mermaid
flowchart LR
  HNAlgolia["HN Algolia Thread API"] --> FetchScript["uv run hnradar fetch-hiring"]
  FetchScript --> StripCandidates["Candidate Filter (PR #46)<br/>Discard self-pitch comments"]
  StripCandidates --> JobsFile[("data/jobs.json<br/>November 2026 thread: 233 jobs")]
```

---

### Pull Request #62: Parser Gaps Found on Data Refresh (#61)
* **Status:** 🟢 **MERGED into `main`** (Commit `def3d86`)
* **Base:** `main` | **Branch:** `fix/61-parser-gaps` | **Review Rounds:** 1 round
* **Architectural Contribution:** Fixed parser misclassifications discovered during PR #60 review: tightened the "not remote" negation pattern using a strict verb/preposition guard and prevented title boundaries from gluing into subsequent text.

```mermaid
flowchart TD
  PostComment["Job Comment Text"] --> HeaderParser["parse.py"]
  HeaderParser --> RemoteCheck{"Contains 'not remote' or<br/>'no remote' negation?"}
  RemoteCheck -->|Yes| SetRemoteFalse["remote = False<br/>(Verb & preposition guard)"]
  RemoteCheck -->|No| CheckRemote["Evaluate standard remote patterns"]
  HeaderParser --> TitleGuard["Title-boundary detector prevents glued titles"]
```

---

### Pull Request #64: Radar Looks Past Top Matches for Drafts (#55)
* **Status:** 🟢 **MERGED into `main`** (Commit `f0d362f`)
* **Base:** `main` | **Branch:** `feat/55-radar-depth` | **Review Rounds:** 1 round
* **Architectural Contribution:** Added `--depth` option (default: 10) to `hnradar radar`. If top-ranked companies lack Show HN posts or cited bugs, the radar continues scanning candidates down to the configured depth until `--limit` (default: 3) valid outreach drafts are constructed.
* **Qodo Findings & Remediation:** Qodo flagged that a depth-cut run reported a partial result when all drafts were written; corrected in commit `fb5b647` so status is partial only when fewer than `--limit` drafts could be found.

```mermaid
flowchart TD
  MatchResults["Top Matched Jobs"] --> DepthScan["--depth Option (Default: 10)"]
  DepthScan --> Loop{"For each candidate in depth"}
  Loop --> CheckStory["Check Show HN & Pulse"]
  CheckStory --> HasSignal{"Has valid Show HN bug?"}
  HasSignal -->|Yes| WriteDraft["Synthesize 5-line draft"]
  HasSignal -->|No| NextCandidate["Try next candidate in ranking"]
  WriteDraft --> LimitCheck{"Limit drafts reached?"}
  LimitCheck -->|No| Loop
  LimitCheck -->|Yes| Complete["Return successful radar report"]
```

---

### Pull Request #65: Site Rules & JavaScript Port of Fingerprint and Match (#56, Slice 1)
* **Status:** 🟢 **MERGED into `main`** (Commit `23d76e1`)
* **Base:** `main` | **Branch:** `feat/56-site-fit-core` | **Review Rounds:** 1 round
* **Architectural Contribution:** Established Site Rules S1 through S8 in `AGENTS.md`. Built `site/hn-jobs/hn-fit.js`: a zero-dependency JavaScript port of GitHub profile fingerprinting and deterministic matching. Generates 5,798 lines of golden test fixtures (`tests/fixtures/fit_golden.json`) validated against Python with 100% parity.

```mermaid
flowchart LR
  subgraph PythonReference["Python Reference Implementation"]
    PyFP["src/hnradar/fingerprint.py"]
    PyMatch["src/hnradar/match.py"]
    MakeGolden["site/tools/make_fit_golden.py"]
    GoldenJSON[("tests/fixtures/fit_golden.json<br/>5,798 lines of test cases")]
  end
  subgraph JSClient["Zero-Dependency Client Port"]
    JSFit["site/hn-jobs/hn-fit.js"]
    NodeTest["node --test site/tests/hn-fit.test.js"]
  end
  PyFP --> MakeGolden
  PyMatch --> MakeGolden
  MakeGolden --> GoldenJSON
  GoldenJSON --> NodeTest
  JSFit --> NodeTest
```

---

### Pull Request #66: In-Browser Candidate Matching from GitHub Username (#56, Slice 2)
* **Status:** 🟢 **MERGED into `main`** (Commit `61a6075`)
* **Base:** `main` | **Branch:** `feat/56-browser-radar` | **Review Rounds:** 1 round
* **Architectural Contribution:** Created `site/hn-jobs/hn-github.js` for pure client-side GitHub API pagination, enforcing a 2,000-repo hard limit (Rule S3), rate limit handling, timeout aborts, and rendering via `textContent` (Rule S1).

```mermaid
flowchart TD
  UserInput["User Enters GitHub Username"] --> HNGitHub["site/hn-jobs/hn-github.js"]
  HNGitHub --> CapCheck{"Repo Count >= 2000?"}
  CapCheck -->|Yes| CapError["Fail loudly: '2000 or more repos' (Rule S3)"]
  CapCheck -->|No| FetchAll["Fetch all pages via public GitHub API"]
  FetchAll --> ClientFit["hn-fit.js: Generate Profile & Compute Matches"]
  ClientFit --> DOMRender["Render results in check.html via textContent (Rule S1)"]
```

---

### Pull Request #67: Consolidated Public Signals for Browser Match (#56, Slice 3)
* **Status:** 🟢 **MERGED into `main`** (Commit `2bd84a3`)
* **Base:** `main` | **Branch:** `feat/56-signals-data` | **Review Rounds:** 1 round
* **Architectural Contribution:** Created `site/tools/build_signals_data.py` to aggregate job listings, Show HN stories, and pulse comment sentiment clusters into a single public file: `site/hn-jobs/signals.json`. Allows browser clients to instantly look up company discussions without backend servers.

```mermaid
flowchart TD
  JobsData[("data/jobs.json")] --> BuildScript["site/tools/build_signals_data.py"]
  ShowHNData[("data/showhn/*.json")] --> BuildScript
  PulseData[("data/pulse/*.json")] --> BuildScript
  BuildScript --> SignalsFile[("site/hn-jobs/signals.json<br/>One consolidated public file")]
  SignalsFile --> BrowserFetch["Browser fetch() on check.html"]
  BrowserFetch --> ClientSignals["hn-fit.js: Instant Show HN & bug lookup"]
```

---

### Pull Request #69: Sanitizer Control Escapes & Dependency Licensing (#68)
* **Status:** 🟢 **MERGED into `main`** (Commit `5890ac8`)
* **Base:** `main` | **Branch:** `fix/68-arnica-hn-js` | **Review Rounds:** 1 round
* **Architectural Contribution:** Addressed repository security audit findings (Arnica). Sanitizer writes invisible control characters as explicit hexadecimal escapes (`\x00`–`\x1F`). Added comprehensive third-party license audit table in `README.md` verified by `tests/test_readme_licences.py`.

```mermaid
flowchart LR
  RawInput["Untrusted Text"] --> Sanitizer["src/hnradar/sanitize.py"]
  Sanitizer --> Escaper["Write invisible control chars as \x00-\x1F hex escapes"]
  Escaper --> CleanOutput["Safe text output"]
  LockFile["uv.lock"] --> LicCheck["tests/test_readme_licences.py"]
  LicCheck --> ReadmeDoc["README.md third-party licenses table"]
```

---

### Pull Request #71: Continuous Integration Test Automation (#70)
* **Status:** 🟢 **MERGED into `main`** (Commit `a89918d`)
* **Base:** `main` | **Branch:** `ci/70-tests-workflow` | **Review Rounds:** 1 round
* **Architectural Contribution:** Implemented `.github/workflows/tests.yml` to run automated verification on every PR and push to `main`. Executes `uv run pytest -q` (1,021 tests) and `node --test` (206 tests) on clean Ubuntu runners.

```mermaid
flowchart TD
  GitHubPush["PR or Push to main"] --> CIWorkflow[".github/workflows/tests.yml"]
  CIWorkflow --> Job1["Job: Python Tests<br/>uv run pytest -q (1,021 tests)"]
  CIWorkflow --> Job2["Job: Site JavaScript Tests<br/>node --test (206 tests)"]
  Job1 --> Result{"Both Pass?"}
  Job2 --> Result
  Result -->|Yes| GreenCI["Green Checkmark"]
  Result -->|No| RedCI["Block Merge"]
```

---

### Pull Request #73: Mandatory Rule 7 Edge-Case Table Checklist (#72)
* **Status:** 🟢 **MERGED into `main`** (Commit `ebefa49`)
* **Base:** `main` | **Branch:** `docs/72-rule7-table` | **Review Rounds:** 1 round
* **Architectural Contribution:** Added Item 10 to the `AGENTS.md` pre-review checklist: every PR description must include an explicit Rule 7 edge-case testing table mapping potential failure modes to unit tests.

```mermaid
flowchart TD
  PRAuthor["PR Author"] --> AGENTS["AGENTS.md Checklist Item 10"]
  AGENTS --> ReqRule7["Requirement: PR description must contain Rule 7 edge-case table"]
  ReqRule7 --> QualityGate["Qodo & Human Review Gate verifies edge-case tests"]
```

---

### Pull Request #75: In-Browser 5-Line Outreach Note & Chrome Gemini Nano (#57)
* **Status:** 🟢 **MERGED into `main`** (Commit `20adf37`)
* **Base:** `main` | **Branch:** `feat/57-browser-draft` | **Review Rounds:** 2 rounds
* **Architectural Contribution:** Developed `site/hn-jobs/hn-draft.js` and `site/hn-jobs/hn-ai.js`. Offers template-first deterministic note generation as the default. If the browser supports Chrome's Prompt API (`window.ai.languageModel`), on-device **Gemini Nano** optionally rewords Line 2. The proposal is strictly guarded by `checkClaim()` (cites held comments only, no hallucinated numbers, max 2 extra words) and retries once before safe fallback.

```mermaid
flowchart TD
  CandidateSelected["Selected Company & Cited Bug"] --> NoteEngine["site/hn-jobs/hn-draft.js"]
  NoteEngine --> Choice{"Generation Mode"}
  Choice -->|Default| TemplateMode["templateDraft()<br/>Deterministic 5-line synthesis"]
  Choice -->|Optional Built-in AI| ChromeNano["Chrome Prompt API (window.ai.languageModel)<br/>hn-ai.js: Rewords Line 2 only"]
  ChromeNano --> ValidateSentence["checkClaim()<br/>• Starts with 'A Show HN that links to'<br/>• Cites held comments only<br/>• No hallucinated numbers or links<br/>• Max 2 extra words"]
  ValidateSentence -->|Valid| Combine["claimDraft(): Inject into 5-line note"]
  ValidateSentence -->|Invalid| Retry{"Attempt < 2?"}
  Retry -->|Yes| ChromeNano
  Retry -->|No| Fallback["Fallback safely to templateDraft()"]
  TemplateMode --> CheckDraft["checkDraft(): Final 5-line rules & citation check"]
  Combine --> CheckDraft
  CheckDraft --> RenderNote["Render note in check.html with citation links"]
```

---

### Pull Request #79: Sourcer and EM Role Recognition (#63)
* **Status:** 🟢 **MERGED into `main`** (Commit `97977ad`)
* **Base:** `main` | **Branch:** `fix/63-role-remote` | **Review Rounds:** 1 round
* **Architectural Contribution:** Expanded header parsing regex to recognize `sourcer` ("Talent Sourcer") and `EM` ("Engineering Manager"). Confirmed through thread analysis that acronyms like `EMS` and `Resourcer` are not roles.

```mermaid
flowchart LR
  JobHeader["Job Post Header"] --> HeaderRegex["parse.py header regex"]
  HeaderRegex --> DetectWords["Add 'sourcer' ('Talent Sourcer') &<br/>'EM' ('Engineering Manager')"]
  DetectWords --> RoleAssigned["Role correctly parsed"]
```

---

### Pull Request #80: Data Refresh with Expanded Roles
* **Status:** 🟢 **MERGED into `main`** (Commit `c7436f3`)
* **Base:** `main` | **Branch:** `data/refresh-nov29` | **Review Rounds:** 1 round
* **Architectural Contribution:** Re-ingested November 2026 hiring thread (229 jobs) using parser with PR #79 role definitions. Verified using `.claude/skills/verify-jobs-parse/` (PASS).

```mermaid
flowchart TD
  HiringThread["November 2026 Thread"] --> FetchRun["fetch-hiring with updated role words"]
  FetchRun --> VerifySkill[".claude/skills/verify-jobs-parse/"]
  VerifySkill --> PassCheck{"All must-keep IDs retained?"}
  PassCheck -->|Yes| CommitJobs[("data/jobs.json refreshed: 229 jobs")]
```

---

### Pull Request #81: Masked Client Analytics for Careers Portal (Site Rule S2)
* **Status:** 🟢 **MERGED into `main`** (Commit `ba6b69e`)
* **Base:** `main` | **Branch:** `feat/analytics-careers` | **Review Rounds:** 1 round
* **Architectural Contribution:** Integrated Microsoft Clarity analytics across `/hn-jobs/` pages. Enforces Site Rule S2: all form inputs, search fields, GitHub usernames, and generated outreach notes carry `data-clarity-mask="true"`, ensuring private candidate information is never transmitted to analytics. Verified via `tests/test_site_pages.py`.

```mermaid
flowchart TD
  UserInteraction["User interacts with /hn-jobs/"] --> ClarityScript["includes/analytics.js<br/>Microsoft Clarity"]
  ClarityScript --> MaskAttribute{"Element has data-clarity-mask='true'?"}
  MaskAttribute -->|Yes: Input, query, result, note| MaskData["Mask typed text, usernames & results"]
  MaskAttribute -->|No: Button click, scroll| TrackData["Record anonymous interaction"]
  MaskData --> ComplianceCheck["tests/test_site_pages.py (Site Rule S2)"]
```

---

### Pull Request #82: Product-Style UI Redesign (#74)
* **Status:** 🟢 **MERGED into `main`** (Commit `733b499`)
* **Base:** `main` | **Branch:** `feat/74-check-design` | **Review Rounds:** 1 round
* **Architectural Contribution:** Standardized all web portal pages (Jobs, Insights, Companies, Check yours) into a unified 960px container. Added fixed post-run action bar with resize observers, design tokens, and shared navigation.

```mermaid
flowchart TD
  PageLoad["Load any /hn-jobs/ page"] --> LayoutEngine["960px Product Layout Container"]
  LayoutEngine --> ResponsiveBar["Fixed post-run action bar with resize observer"]
  LayoutEngine --> DesignTokens["Shared --rw-* CSS custom properties"]
  LayoutEngine --> TabNav["Cohesive navigation across Jobs, Insights, Companies, Check"]
```

---

### Pull Request #83: Section Rename to `/hn-jobs/` with Redirect Shims
* **Status:** 🟢 **MERGED into `main`** (Commit `9bda878`)
* **Base:** `main` | **Branch:** `feat/rename-hn-jobs` | **Review Rounds:** 1 round
* **Architectural Contribution:** Renamed portal path from `/careers/` to `/hn-jobs/`. Created `site/redirects/careers/*.html` redirect shims utilizing `<meta http-equiv="refresh">`, canonical link tags, and JavaScript query string preservation to handle inbound links seamlessly on GitHub Pages.

```mermaid
flowchart LR
  OldPath["Visitor requests /careers/*.html"] --> RedirectShim["site/redirects/careers/*.html"]
  RedirectShim --> MetaRefresh["<meta http-equiv='refresh'>"]
  RedirectShim --> CanonicalLink["<link rel='canonical' href='/hn-jobs/*'>"]
  RedirectShim --> QueryPreserve["Preserve URL search parameters via JS"]
  QueryPreserve --> NewPath["New Canonical Path: /hn-jobs/*.html"]
```

---

### Pull Request #84: Parser Disambiguation & Sentence Role Extraction (#77, #78)
* **Status:** 🟢 **MERGED into `main`** (Commit `5e535ad`)
* **Base:** `main` | **Branch:** `fix/parser-78-77` | **Review Rounds:** 1 round
* **Architectural Contribution:** Hardened parser to reject job titles, notes, or locations appearing in the company position. Added sentence-based role extraction allowing roles written in prose ("Acme is hiring engineers") to be correctly identified.

```mermaid
flowchart TD
  JobPost["Raw Job Posting"] --> Parser["parse.py"]
  Parser --> CompanyDisambig{"Is company name a job title, note, or location?"}
  CompanyDisambig -->|Yes| MarkUnknown["Discard false company name"]
  CompanyDisambig -->|No| KeepCompany["Retain verified company name"]
  Parser --> ProseExtractor["Sentence-based role extractor ('Acme is hiring engineers')"]
```

---

### Pull Request #85: Guard Against "Unknown" Company Show HN Queries
* **Status:** 🟢 **MERGED into `main`** (Commit `13aa699`)
* **Base:** `main` | **Branch:** `fix/showhn-unknown-company` | **Review Rounds:** 1 round
* **Architectural Contribution:** Ensured Show HN lookup skips queries when the company is "Unknown" (preventing false associations with unrelated Hacker News stories) and purged stale cache entries.

```mermaid
flowchart TD
  CompanyQuery["Company Name for Show HN"] --> UnknownCheck{"Is company named 'Unknown'?"}
  UnknownCheck -->|Yes| SkipLookup["Skip Show HN search (treat as no company)"]
  UnknownCheck -->|No| AlgoliaSearch["Query Algolia HN API"]
  SkipLookup --> CleanCache["Purge orphaned data/showhn/ files"]
```

---

### Pull Request #86: Data Rebuild with Parser Fixes (#77, #78)
* **Status:** 🟢 **MERGED into `main`** (Commit `79871f4`)
* **Base:** `main` | **Branch:** `data/jobs-new-parser` | **Review Rounds:** 1 round
* **Architectural Contribution:** Rebuilt `data/jobs.json` from the November 2026 thread using the parser fixes from PR #84 and #85, yielding 228 verified jobs.

```mermaid
flowchart LR
  NovThread["November Thread Data"] --> RebuildScript["Parser with PR #84 / #85 fixes"]
  RebuildScript --> CleanJSON[("data/jobs.json: 228 verified jobs")]
```

---

### Pull Request #87: Multi-Line Company Name Extraction
* **Status:** 🟢 **MERGED into `main`** (Commit `22ab01f`)
* **Base:** `main` | **Branch:** `fix/unknown-company-name-and-page` | **Review Rounds:** 1 round
* **Architectural Contribution:** Enabled parser to discover company names mentioned within the first 3 lines following a job title, filtering out generic nouns and role descriptions.

```mermaid
flowchart TD
  TitleLine["Title Line in Post"] --> PostLines["Lines 2 through 4 following title"]
  PostLines --> CompanySearch{"Contains valid company name pattern?<br/>(Excludes generic nouns & roles)"}
  CompanySearch -->|Found within 3 lines| UseCompany["Assign company name"]
  CompanySearch -->|NotFound| NoCompany["Mark post as having no company"]
```

---

### Pull Request #88: Kaveronix Company Name Restoration
* **Status:** 🟢 **MERGED into `main`** (Commit `fadd7a2`)
* **Base:** `main` | **Branch:** `data/jobs-kaveronix` | **Review Rounds:** 1 round
* **Architectural Contribution:** Data patch updating post 50344339 from `Unknown` to `Kaveronix` based on the PR #87 multi-line company name extraction logic.

```mermaid
flowchart LR
  Post50344339["Post 50344339"] --> UpdateField["Update company from 'Unknown' to 'Kaveronix'"]
  UpdateField --> TargetData[("data/jobs.json")]
```

---

### Pull Request #89: Work Mode Classification & Hybrid Support (#76)
* **Status:** 🟢 **MERGED into `main`** (Commit `cc244c9`)
* **Base:** `main` | **Branch:** `feat/76-work-mode` | **Review Rounds:** 1 round
* **Architectural Contribution:** Introduced `work_mode` attribute (`remote`, `hybrid`, `onsite`, or `null`) alongside boolean `remote`. Job explorer filters on work mode; match reasons annotate `(the post says hybrid)` without disturbing remote bonus calculation.

```mermaid
flowchart TD
  JobPost["Job Post Text"] --> WorkModeClassifier["parse.py: detect_work_mode()"]
  WorkModeClassifier --> ModeResult{"Work Mode"}
  ModeResult -->|Remote mentions| ModeRemote["work_mode = 'remote'"]
  ModeResult -->|Hybrid mentions| ModeHybrid["work_mode = 'hybrid'"]
  ModeResult -->|Onsite mentions| ModeOnsite["work_mode = 'onsite'"]
  ModeResult -->|No mention| ModeNull["work_mode = null"]
  ModeHybrid --> MatchReason["Match reason annotates: '(the post says hybrid)'"]
```

---

### Pull Request #90: Work Mode Batch Migration for Jobs Data (#76)
* **Status:** 🟢 **MERGED into `main`** (Commit `4647e35`)
* **Base:** `main` | **Branch:** `data/jobs-work-mode` | **Review Rounds:** 1 round
* **Architectural Contribution:** Rebuilt all 228 records in `data/jobs.json` with the new `work_mode` field.

```mermaid
flowchart LR
  MigrationScript["Rebuild jobs with work_mode"] --> JobsMigration[("data/jobs.json: Rebuilt 228 records with work_mode")]
```

---

### Pull Request #91: Work Mode Match Propagation (PR #90 Finding)
* **Status:** 🟢 **MERGED into `main`** (Commit `6397c76`)
* **Base:** `main` | **Branch:** `fix/match-work-mode` | **Review Rounds:** 1 round
* **Architectural Contribution:** Fixed Qodo-flagged defect where hybrid jobs displayed as `?` in CLI match tables and were missing from `--json` output. Propagates `work_mode` through `MatchJob` in both Python and JavaScript (`hn-fit.js`).

```mermaid
flowchart TD
  JobRecord["Job Record with work_mode"] --> MatchEngine["match.py / MatchJob"]
  MatchEngine --> TransferField["Propagate work_mode into MatchJob"]
  TransferField --> TableFormat["CLI Table: displays 'hybrid' instead of '?'"]
  TransferField --> JSONOutput["CLI --json output: preserves work_mode"]
  TransferField --> JSClientParity["site/hn-jobs/hn-fit.js: identical work_mode display"]
```

---

## 5. Architectural Compliance & AGENTS.md Invariants

All components in the HN Radar architecture are bound by the 10 invariant development rules documented in `AGENTS.md`:

| Rule | Name | Architectural Mechanism | Enforcing Files |
| :--- | :--- | :--- | :--- |
| **Rule 1** | **Every claim is cited** | Insights, match reasons, and draft outreach lines must cite exact source comment IDs. | `pulse/cluster.py`, `match.py`, `draft/write.py`, `closed.py` |
| **Rule 2** | **LLM output is schema-validated** | Outputs from Ollama parse exclusively through Pydantic models with constrained JSON decoding. | `pulse/schema.py`, `draft/schema.py`, `sources/ollama.py` |
| **Rule 3** | **Network goes through sources/** | All HTTP requests are centralized in `src/hnradar/sources/` backed by atomic file-based caching. | `sources/hn.py`, `sources/github.py`, `sources/ollama.py` |
| **Rule 4** | **Untrusted URLs only in sandbox layer** | URLs taken from posts are only parsed for host validation, never fetched over the network. | `showhn.py` (`host_matches`, `url_domain`) |
| **Rule 5** | **Minimal personal data** | No scraping of LinkedIn, resumes, or private info; derived strictly from public GitHub repos. | `fingerprint.py`, `sources/github.py` |
| **Rule 6** | **Limits fail loudly** | Pagination caps (2,000 repos) and loops raise hard errors; never return silent partial results. | `sources/github.py`, `sources/hn.py`, `cli.py` (draft cap) |
| **Rule 7** | **Every change ships edge-case tests** | Mandatory tests for empty inputs, boundary limits, over-limit inputs, and upstream errors. | `tests/`, `AGENTS.md` |
| **Rule 8** | **Untrusted post text is cleaned** | Strips Unicode control chars (`Cc`) and formatting overrides (`Cf`) before terminal rendering. | `cli.py` (`_terminal_safe`) |
| **Rule 9** | **Domain match is never company ownership** | A domain match means a story links to that domain, never that the company owns or posted it. Platform domains are flagged. | `showhn.py`, `draft/write.py`, `models.py` |
| **Rule 10** | **Failed upstream request never complete** | Upstream API failures must exit 1 with an informative message; never return partial data. | `sources/hn.py`, `sources/github.py`, `cli.py` |

---



---

## 2.1. Human Decision Points & Operational Governance

HN Radar operates as a human-in-the-loop system where automation assists but never usurps developer oversight:

```mermaid
graph TD
  subgraph HumanGates["Mandatory Human Decision Gates"]
    G1["1. Ticket Scoping & Rule Formulation<br/>• Defines acceptance criteria & AGENTS.md rules"]
    G2["2. Local Command Execution<br/>• Runs test suite, smoke checks, and parser verification"]
    G3["3. Qodo Review Triage<br/>• Evaluates AI review suggestions, discards false positives, writes fixes"]
    G4["4. Outreach Review (Rule 4 Gate)<br/>• Reviews 5-line outreach note & cited comments before sending"]
    G5["5. Branch Merge Governance<br/>• Approves PRs, manages branch stacks (feat/site-careers)"]
  end

  G1 --> G2
  G2 --> G3
  G3 --> G5
  G2 -. Runs CLI .-> G4
```

- **Rule 4 Gate (Outreach Delivery):** `hnradar draft` outputs the drafted outreach note and evidence to stdout. It is strictly forbidden from transmitting emails or API messages autonomously. A human engineer must inspect the cited Hacker News comments, verify the repository attribution, and transmit the communication.
- **Review Triage Gate:** Qodo review comments are advisory; the human developer evaluates each item, writes reproducible tests, and commits fixes in explicit `review round 1` commits.

---

## 2.2. Chronological Qodo Layering Evolution

Rather than a static one-time setup, Qodo code review was layered into the repository progressively across the 14-day cycle:

1. **Phase 1 (Nov 11 - PR #1, #2, #7):** Account access activated; enabled basic automated PR reviews (`/agentic_review`).
2. **Phase 2 (Nov 12 - PR #8):** Infrastructure hardening; Qodo review identified git worktree race conditions and uncommitted change retention issues in `scripts/agent-poll.ps1`.
3. **Phase 3 (Nov 14 - PR #22):** Formalized the repository Quality Gate and Definition of Done in `docs/quality-gate.md`.
4. **Phase 4 (Nov 16-17 - PR #28, #35, #39):** Codified `AGENTS.md` rules directly into Qodo Review Standards:
   - *Rule 9:* Domain match is never company ownership (PR #35).
   - *Rule 10:* Upstream failures are never returned as complete (PR #39).
   - *Pre-review checklist:* Added 9-item pre-review verification list (PR #28).
5. **Phase 5 (Nov 18 - PR #48):** Real-data verification armor; created `.claude/skills/verify-jobs-parse/` to verify parser changes against live threads, with Qodo review hardening it against false PASS results.
6. **Phase 6 (Nov 19 - PR #49, #50, #51, #53):** Standardized the multi-round remediation workflow (`fix: ... review round 1`) for sentiment clustering, platform domain protection, 5-line outreach draft contract, and resilient cache writes.

---

## 3.6. Day 14 Production Guards & Review Remediation

The final Day 14 stabilization sprint introduced three architectural guards:

1. **Resilient Cache-Write Guard (PR #53 / Issue #52):**
   - Implemented `_warn_cache_not_written()` in `src/hnradar/sources/hn.py`.
   - When disk or cache directory is unwritable or permissions are denied, prints a single warning to `stderr` and carries on without failing.
   - Reverses previous brittle behavior where an `OSError` on cache write crashed a successful fetch.
2. **ModelDraft 5-Line Contract Guard (PR #51 / Issue #14):**
   - `_check()` strictly validates LLM output: exactly 5 non-empty lines.
   - Line 2 MUST cite Hacker News comment IDs from the thread and use the phrasing *"links to <domain>"* (Rule 9).
   - Rejects forbidden AI clichés (*"streamline"*, *"delve"*, *"thrilled"*).
   - Enforces a 2-attempt retry loop; if invalid after 2 attempts, exits cleanly with exit code 0 and logs diagnostic skip reasons.
3. **Platform Domain Leak Guard (PR #50 / Issue #38):**
   - `is_platform_domain()` checks domains against 14 multi-tenant platform hosts (`github.io`, `notion.so`, `substack.com`).
   - Flags platform hosts as low confidence and skips them in `draft` to prevent attributing third-party Show HN stories to unrelated companies.

---

## 3.7. The Careers Static Web Portal (`site/careers/`)

The repository includes a decoupled static web portal located in `site/careers/` (developed on branch `feat/site-careers`):
- **Architecture:** Zero-build pure HTML5/CSS/JavaScript consuming `data/jobs.json`.
- **Search Subsystem:** Dedicated **Pagefind 1.6.0** indexer (`site/tools/build_careers_index.py`) generating an isolated search index in `careers/pagefind/`. Does not conflict with parent website search.
- **Brand Tokens:** Uses `--rw-*` CSS variables (`--rw-text`, `--rw-orange`, `--rw-card`) supporting instant dark/light themes.
- **XSS Boundary:** All job descriptions and Hacker News comment text are rendered via `textContent` after stripping bidirectional and control characters; `innerHTML` is strictly prohibited.
- **Branch Stack Status:** PR #42, #43, and #44 are all MERGED into `main` (Merged in commit `6ab1a19`).

---

## 6. Works Now vs Planned Status Matrix (Post-PR #91)

| Subsystem / Feature | Current State | Code Location | Governing Rules / PRs |
|---|---|---|---|
| **Hiring Thread Ingestion** | 🟢 **WORKS NOW** | `src/hnradar/sources/hn.py`, `parse.py` | PR #1, #46, #53, #60, #80, #86; Rules 4, 10 |
| **Poster Reply Closed Job Filter** | 🟢 **WORKS NOW** | `src/hnradar/closed.py` | PR #30; Rule 8 |
| **Resilient Cache Write** | 🟢 **WORKS NOW** | `src/hnradar/sources/hn.py` | PR #53 (Issue #52); Rule 10 |
| **Candidate Profile Skip** | 🟢 **WORKS NOW** | `src/hnradar/parse.py` (`is_candidate_profile`) | PR #46 (Issue #45) |
| **Parser Disambiguation & Sentence Roles** | 🟢 **WORKS NOW** | `src/hnradar/parse.py` | PR #62, #79, #84, #87 (Issues #61, #63, #77, #78) |
| **Work Mode Classification (`hybrid`/`remote`/`onsite`)** | 🟢 **WORKS NOW** | `src/hnradar/parse.py`, `match.py` | PR #89, #90, #91 (Issue #76) |
| **GitHub Developer Fingerprint** | 🟢 **WORKS NOW** | `src/hnradar/fingerprint.py`, `sources/github.py` | PR #6, #9; Rules 6, 7 |
| **Deterministic Match Engine (Top 3)** | 🟢 **WORKS NOW** | `src/hnradar/match.py` (`TOP_MATCHES = 3`) | PR #24; Rule 1 |
| **Domain-Restricted Show HN Search** | 🟢 **WORKS NOW** | `src/hnradar/showhn.py` | PR #21, #33; Rule 9 |
| **Platform Domain Confidence Guard** | 🟢 **WORKS NOW** | `src/hnradar/showhn.py` (`is_platform_domain`) | PR #50 (Issue #38); Rule 9 |
| **Show HN Comment Sentiment Pulse** | 🟢 **WORKS NOW** | `src/hnradar/pulse/cluster.py` | PR #49; Rules 1, 2 |
| **Outreach Draft Generation (Top 10)** | 🟢 **WORKS NOW** | `src/hnradar/draft/write.py` | PR #51 (Issue #14); Rules 1, 4, 9 |
| **End-to-End Pipeline Orchestration (`radar`)** | 🟢 **WORKS NOW** | `src/hnradar/radar.py`, `steps.py` | PR #59, #64 (Issues #15, #55); Rules 6, 10 |
| **Continuous Integration CI Automation** | 🟢 **WORKS NOW** | `.github/workflows/tests.yml` | PR #71 (Issue #70); 1,021 Python + 206 Node tests |
| **Rule 7 Edge-Case Table Requirement** | 🟢 **WORKS NOW** | `AGENTS.md` (Checklist item 10) | PR #73 (Issue #72); Rule 7 |
| **Careers Web Portal at `/hn-jobs/`** | 🟢 **WORKS NOW** | `site/hn-jobs/` (Jobs, Insights, Companies, Check) | PR #42, #82, #83 (Issues #23, #74) |
| **Dedicated Pagefind Search Index** | 🟢 **WORKS NOW** | `careers/pagefind/`, `build_careers_index.py` | PR #43 (Issue #40) |
| **Company Details & Show HN Pulse Pages** | 🟢 **WORKS NOW** | `site/hn-jobs/company.html`, `build_pulse_data.py` | PR #44 (Issue #41) |
| **Zero-Backend In-Browser Matcher (`hn-fit.js`)** | 🟢 **WORKS NOW** | `site/hn-jobs/hn-fit.js`, `signals.json` | PR #65, #66, #67 (Issue #56); Rules S1-S8 |
| **Browser Outreach Synthesizer & Gemini Nano** | 🟢 **WORKS NOW** | `site/hn-jobs/hn-draft.js`, `hn-ai.js` | PR #75 (Issue #57); Chrome Prompt API + Template |
| **Privacy-Preserving Field Masking** | 🟢 **WORKS NOW** | `includes/analytics.js` (`data-clarity-mask="true"`) | PR #81; Site Rule S2 |
| **Pre-Flight URL Reputation Checker** | 🔵 **PLANNED** | Roadmap candidate | Issue #27 |
| **Multi-Tenant Platform Allowlist Expansion** | 🔵 **PLANNED** | Roadmap candidate | Issue #38 follow-up |
| **Autonomous Poller & Goose Worker Spike** | 🟣 **HISTORICAL SPIKE** | `scripts/agent-poll.ps1`, `ticket-worker.yaml` | PR #8, #9 (Day 4 spike on Issue #5 only) |
| **Seeded-Defect Qodo Detection Experiments** | 🟣 **HISTORICAL SPIKE** | Closed unmerged (`do not merge`) | PR #34, PR #36 (Day 11 Hackathon benchmark) |



| Subsystem / Feature | Current State | Code Location | Governing Rules / PRs |
|---|---|---|---|
| **Hiring Thread Ingestion** | **WORKS NOW** | `src/hnradar/sources/hn.py`, `parse.py` | PR #1, #46, #53; Rules 4, 10 |
| **Poster Reply Closed Job Filter** | **WORKS NOW** | `src/hnradar/closed.py` | PR #30; Rule 8 |
| **Resilient Cache Write** | **WORKS NOW** | `src/hnradar/sources/hn.py` | PR #53 (Issue #52); Rule 10 |
| **Candidate Profile Skip** | **WORKS NOW** | `src/hnradar/parse.py` (`is_candidate_profile`) | PR #46 (Issue #45) |
| **GitHub Developer Fingerprint** | **WORKS NOW** | `src/hnradar/sources/github.py`, `fingerprint.py` | PR #6; Rule 5 (no resume scraping) |
| **Job Matching Engine (Top 3)** | **WORKS NOW** | `src/hnradar/match.py` (`top_matches`) | PR #11; Deterministic scoring |
| **Show HN Dual-Search & Domain Check** | **WORKS NOW** | `src/hnradar/showhn.py` | PR #33, #50; Rules 9, 10 |
| **Platform Domain Filter** | **WORKS NOW** | `src/hnradar/showhn.py` (`is_platform_domain`) | PR #50 (Issue #38); Rule 9 |
| **Show HN Sentiment Pulse** | **WORKS NOW** | `src/hnradar/pulse/` | PR #49 (Issue #13); Rule 7 |
| **5-Line Outreach Draft (Top 10)** | **WORKS NOW** | `src/hnradar/draft/` | PR #51 (Issue #14); Rules 1, 2, 4 |
| **Parser Regression Skill** | **WORKS NOW** | `.claude/skills/verify-jobs-parse/` | PR #48; Quality Gate |
| **Careers Web Pages (Static)** | **IN PROGRESS (Branch Stack)** | `site/careers/` (on branch `feat/site-careers`) | PR #42 (OPEN against `main`) |
| **Careers Pagefind Search Index** | **IN PROGRESS (Branch Stack)** | `site/tools/build_careers_index.py` | PR #43 (MERGED into `feat/site-careers`) |
| **Company Detail Pages** | **IN PROGRESS (Branch Stack)** | `site/careers/company.html` | PR #44 (OPEN against `feat/site-careers`) |
| **Pre-Flight URL Reputation Checker** | **PLANNED (Issue #27)** | Not yet started | Issue #27 (Open); Rule 4 |
| **Autonomous Multi-Agent Fleet** | **HISTORICAL EXPERIMENT** | `scripts/agent-poll.ps1` (ran on PR #9 only) | Manual pair-programming remains current engine |

## 6. Summary

The HN Radar architecture achieves high reliability and deterministic behavior through strict decoupling:
1. **Source Adapters** isolate network I/O, rate limiting, and resilient on-disk caching (PR #53).
2. **Pure Domain Functions** (`parse.py`, `match.py`, `fingerprint.py`, `showhn.py`, `closed.py`) operate without side effects or network calls.
3. **Pydantic Validation Models** enforce boundary constraints across CLI inputs, API payloads, and LLM outputs (`ModelReply`, `ModelDraft`).
4. **Outreach Draft Generation** (`hnradar draft` / PR #51) synthesizes company matches, Show HN bugs, and developer repos into cited outreach notes without false claims of ownership (PR #50 / Rule 9).
5. **The Autonomous Factory & Qodo Quality Gate** ensure that every modification is accompanied by edge-case tests, loud limits, and architectural verification.
