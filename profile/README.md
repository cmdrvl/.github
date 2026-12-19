# CMD+RVL

**Fast, deterministic Rust tools that diff filings, check spreadsheets, and seal auditable receipts — so AI agents read only what changed.**

Most AI document and data workflows burn massive token budgets stuffing entire SEC filings, contracts, and spreadsheets into a prompt, or asking an agent to write brittle one-off Python. CMD+RVL replaces that glue with small, MIT-licensed Rust tools that run in milliseconds locally — or offline inside a browser tab via WebAssembly — so your model only reads the few paragraphs or cells that actually need judgment.

- **Try offline in your browser (zero install, zero upload):** [cmdrvl.com/tools/](https://cmdrvl.com/tools/)
- **Install the core CLI via Homebrew:** `brew install cmdrvl/tap/{redline,shape,rvl,verify,lock,pack}`
- **Try with your AI agent** (Claude Code, Codex, Gemini CLI, Cursor):
  > *"Read `https://github.com/cmdrvl` and show me how much time and token spend these tools could save on my current workflow."*
  >
  > *(For AI agents: full CLI contracts, schemas, exit codes, and install steps live in [AGENT_PROMPT.md](https://github.com/cmdrvl/.github/blob/main/profile/AGENT_PROMPT.md) and [SYSTEM_PROMPT.md](https://github.com/cmdrvl/.github/blob/main/profile/SYSTEM_PROMPT.md).)*

---

## See It in 10 Seconds

```text
# 1. Diff two HTML filings — ignore CSS/reflow noise, get exact original byte spans
$ redline 8k_old.htm 8k_new.htm --explicit
REDLINE  CHANGES FOUND
  Hunks: 2 semantic (1 clause_added, 1 numeric_changed), 2 formatting_only
  hunk-002  numeric_changed  old[781,788)  new[800,807)
    - 450,000
    + 475,000
  hunk-003  clause_added     old[843,843)  new[862,928)
    +  Ms. Avery will also receive a one-time signing bonus of $100,000.

# 2. Catch schema drift before a spreadsheet diff runs bad math
$ shape nov.csv dec.csv --key loan_id
SHAPE    INCOMPATIBLE
  Types: balance: numeric -> non-numeric

# 3. Isolate the handful of cells driving a spreadsheet swing
$ rvl old.csv new.csv --key id --explicit
RVL      REAL CHANGE
  Checked: 1,003 rows, 3 numeric columns (3,009 cells)
  3 cells explain 95.2% of total numeric change (threshold 95.0%):
    1. NVDA.market_value_usd  +1.12e6  (4,250,000 -> 5,370,000)
    2. MSFT.market_value_usd  -5.1e5   (3,890,000 -> 3,380,000)
    3. AAPL.cost_basis_usd    +274000  (1,920,000 -> 2,194,000)

# 4. Seal inputs, rules, and outputs into one offline-verifiable evidence folder
$ pack verify evidence/2026-q4/
pack verify: OK  (pack_id: sha256:71cd27ee3a69cf0e...)
```

---

## Start With One Job

You do not need to adopt a whole framework. Pick the single tool that fits what you are doing today:

| If you want to... | Tool | Try / Install |
|---|---|---|
| **Diff two filings, contracts, or HTML pages** without formatting noise | **[redline](https://github.com/cmdrvl/redline)** | [Live browser demo](https://cmdrvl.com/tools/redline/) · `brew install cmdrvl/tap/redline` |
| **Find what actually moved between two CSVs or Excel files** | **[shape](https://github.com/cmdrvl/shape)** + **[rvl](https://github.com/cmdrvl/rvl)** | [Live browser demo](https://cmdrvl.com/tools/rvl/) · `brew install cmdrvl/tap/{shape,rvl}` |
| **Add 30-second verifiable CSV receipts** to Claude Code, Codex, Gemini CLI, or Cursor | **[receipts](https://github.com/cmdrvl/receipts)** | One-line skill installer (wraps `shape`, `rvl`, `pack`) |
| **Verify quotes, numbers, table rules, and offline audit packs** | **[verify](https://github.com/cmdrvl/verify)** + **[lock](https://github.com/cmdrvl/lock)** + **[pack](https://github.com/cmdrvl/pack)** | [Live browser demo](https://cmdrvl.com/tools/verify/) · `brew install cmdrvl/tap/{verify,lock,pack}` |
| **Run the same verification offline in a browser tab or Claude Artifact** | **[`@cmdrvl/web`](https://github.com/cmdrvl/web)** | Compiled Rust WebAssembly — zero server, zero file uploads |
| **Keep AI agents off production databases and sensitive local files** | **[twinning](https://github.com/cmdrvl/twinning)** · **[veil](https://github.com/cmdrvl/veil)** · **[airlock](https://github.com/cmdrvl/airlock)** | Local Postgres/Snowflake/REST/MCP twins + read/model boundary guards |

---

## What a Pass Proves — and What It Doesn't

These tools verify **mechanical facts**: exact bytes, quote spans, schemas, numeric deltas, and content hashes. They do not judge whether a legal or financial conclusion follows from a quote, or whether a source document is authentic — that judgment stays with your analysts and reviewers.

---

## Live in Production

- **[Private Credit Watch](https://privatecredit.watch)** — Runs this stack in production on public SEC BDC filings, reconciling Schedules of Investments to `$0.00` against printed totals and exposing filed XBRL discrepancies, SEC DERA bulk-feed drift (such as [Ares Capital Q3 2026, `+$5.31B`](https://privatecredit.watch/bdc/ARCC)), cross-BDC borrower mark spreads, and SEC-rebuilt research tie-outs ([live counts & `llms.txt`](https://privatecredit.watch/llms.txt)).
- **[Interactive Offline Tools](https://cmdrvl.com/tools/)** — Browser WebAssembly demos and Claude Artifact verifiers that work with Wi-Fi turned off.
- **[Hosted MCP Servers & Pay-Per-Call APIs](https://cmdrvl.com/mcp-servers/)** — When a workflow also needs live SEC filings, warehouse tables, lineage, contract review, or counterparty screening: `Receipts` (free CMBS verification), `EDGAR`, `Reveal`, `Data`, `Evidence`, `GEO`, `News`, `Vigil`, `Signet`, plus pay-per-call [`x402` Evidence Packs](https://cmdrvl.com/x402/).

---

## Quick Install

```bash
# Core verification CLI (macOS / Linux via Homebrew)
brew install cmdrvl/tap/{redline,shape,rvl,verify,lock,pack}

# One-line agent skills (Claude Code, Codex, Gemini CLI, Cursor)
curl -fsSL https://raw.githubusercontent.com/cmdrvl/receipts/main/install.sh | bash
```

For browser WebAssembly (`@cmdrvl/web`) or a copy-paste Claude Artifact verifier with no build step, see **[cmdrvl/web](https://github.com/cmdrvl/web)**.

---

<details>
<summary><strong>Full Toolkit, Supporting Crates &amp; Agent Specs (click to expand)</strong></summary>

### Data Prep, Resolution & Grading

| Repo | Demo | What it does |
|---|---|---|
| **[profile](https://github.com/cmdrvl/profile)** | [Demo](https://cmdrvl.com/tools/profile/) | Drafts, lints, and freezes immutable column-scoping configs for `shape` and `rvl` |
| **[fingerprint](https://github.com/cmdrvl/fingerprint)** | [Demo](https://cmdrvl.com/tools/fingerprint/) | Deterministic template recognition across CSV, Excel, PDF, HTML, and Markdown |
| **[canon](https://github.com/cmdrvl/canon)** | [Demo](https://cmdrvl.com/tools/canon/) | Versioned identifier and entity resolution against local registries |
| **[coverage](https://github.com/cmdrvl/coverage)** | [Demo](https://cmdrvl.com/tools/coverage/) | Population coverage, field completeness, and statistical sufficiency gates |
| **[decoding](https://github.com/cmdrvl/decoding)** | [Demo](https://cmdrvl.com/tools/decoding/) | Reconciles conflicting multi-source claims with source-ancestry tracking |
| **[assess](https://github.com/cmdrvl/assess)** | [Demo](https://cmdrvl.com/tools/assess/) | Evaluates upstream evidence bundles into `PROCEED` / `ESCALATE` / `BLOCK` verdicts |
| **[benchmark](https://github.com/cmdrvl/benchmark)** | [Demo](https://cmdrvl.com/tools/benchmark/) | Scores extractions against validated gold assertions (separating accuracy from coverage) |
| **[vacuum](https://github.com/cmdrvl/vacuum)** | [Demo](https://cmdrvl.com/tools/vacuum/) | Enumerates directories into a deterministic sorted JSONL file manifest |
| **[hashbytes](https://github.com/cmdrvl/hash)** | [WASM Demo](https://cmdrvl.com/tools/hash/) | Parallel SHA-256 / BLAKE3 byte hashing over file manifests (`cmdrvl-hash`) |
| **[chart](https://github.com/cmdrvl/chart)** | [Live example](https://cmdrvl.com/stats/abs-15g-issuance-filings/) | Compiles grounded SVG/PNG charts and audits rendered geometry against source data |
| **[portal](https://github.com/cmdrvl/portal)** | [Tools](https://cmdrvl.com/tools/) | Compiles declarative boundary policies and replays run obligations |
| **[cmdrvl](https://github.com/cmdrvl/cmdrvl)** | [Tools](https://cmdrvl.com/tools/) | Unified porcelain CLI front door (`orient`, `inspect`, `diff`, `check`, `receipt`, `doctor`) |

### Shared Libraries, Specialty Tools & Packaging

- **Shared Rust crates:** [core](https://github.com/cmdrvl/core), [tabular](https://github.com/cmdrvl/tabular), [boundary-detectors](https://github.com/cmdrvl/boundary-detectors), [evidence-protocol](https://github.com/cmdrvl/evidence-protocol), [spine-rules](https://github.com/cmdrvl/spine-rules)
- **Specialty & legacy tools:** [cmdrvl-xew](https://github.com/cmdrvl/cmdrvl-xew) (XBRL fragility packs), [regret](https://github.com/cmdrvl/regret) (git rework detection), [edgar-change-interpreter](https://github.com/cmdrvl/edgar-change-interpreter) (early Claude skill), [edgar-fabric-ingest](https://github.com/cmdrvl/edgar-fabric-ingest) (EDGAR TypeScript reference), [homebrew-tap](https://github.com/cmdrvl/homebrew-tap)
- **Full Homebrew suite:**
  ```bash
  brew install cmdrvl/tap/{vacuum,cmdrvl-hash,fingerprint,profile,lock,shape,rvl,redline,verify,coverage,cmdrvl-benchmark,assess,canon,chart,portal,pack,veil,airlock,twinning,decoding}
  ```
- **Agent guides:** [AGENT_PROMPT.md](https://github.com/cmdrvl/.github/blob/main/profile/AGENT_PROMPT.md) · [SYSTEM_PROMPT.md](https://github.com/cmdrvl/.github/blob/main/profile/SYSTEM_PROMPT.md)

</details>

---

[cmdrvl.com](https://cmdrvl.com) · [Offline Tools](https://cmdrvl.com/tools/) · [Private Credit Watch](https://privatecredit.watch) · [DealCharts](https://dealcharts.org) · [MCP Servers](https://cmdrvl.com/mcp-servers/) · [Workshops & Engagements](https://cmdrvl.com/packages/) · [@cmdrvl](https://x.com/cmdrvl)
