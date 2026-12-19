# CMD+RVL

**Check filings, spreadsheets, and AI outputs in seconds — right in your browser or through your AI agent.**

<a href="https://cmdrvl.com/tools/">
  <img src="https://raw.githubusercontent.com/cmdrvl/.github/main/profile/assets/cmdrvl-github-hero.jpg" alt="CMD+RVL: Before (raw 5 MB filings and spreadsheets stuffed into AI chat) vs. After (offline in your browser at cmdrvl.com/tools/ with exact diff spans and verified receipts, zero install and zero uploads)." width="100%" />
</a>

### **[→ Try the Web Tools Now (No Install, Works Offline): `cmdrvl.com/tools/`](https://cmdrvl.com/tools/)** · **[Use Inside Claude Web (Paste 1 Prompt) →](https://github.com/cmdrvl/web/blob/main/examples/claude-artifact-prompt.md)**

> **On a locked-down work laptop?** You do not need admin rights, Homebrew, or a terminal. Open **[cmdrvl.com/tools/](https://cmdrvl.com/tools/)**, turn off Wi-Fi if you like, and run `redline`, `rvl`, `shape`, `verify`, `lock`, `pack`, and `hash` directly in your browser tab — nothing ever leaves your machine. Or paste **[our 1-prompt Claude Artifact verifier](https://github.com/cmdrvl/web/blob/main/examples/claude-artifact-prompt.md)** directly into Claude Web.

---

## Start With One Job

Pick what you are trying to check today. Every core tool opens straight in your browser:

| What you want to do | Run in browser (no install) | Open-source repo |
|---|---|---|
| **Compare two filings, contracts, or HTML pages** without formatting noise | **[Open Redline →](https://cmdrvl.com/tools/redline/)** | [`redline`](https://github.com/cmdrvl/redline) |
| **Find the few numbers driving a spreadsheet or CSV swing** | **[Open RVL →](https://cmdrvl.com/tools/rvl/)** · **[Shape →](https://cmdrvl.com/tools/shape/)** | [`rvl`](https://github.com/cmdrvl/rvl) · [`shape`](https://github.com/cmdrvl/shape) |
| **Check quotes, numeric scales, and table rules offline** | **[Open Verify →](https://cmdrvl.com/tools/verify/)** · **[Pack →](https://cmdrvl.com/tools/pack/)** | [`verify`](https://github.com/cmdrvl/verify) · [`lock`](https://github.com/cmdrvl/lock) · [`pack`](https://github.com/cmdrvl/pack) |
| **Embed zero-upload checks in a web page or Claude Artifact** | **[Browse all 17 web demos →](https://cmdrvl.com/tools/)** | [`@cmdrvl/web`](https://github.com/cmdrvl/web) |
| **Keep AI agents off production databases and sensitive files** | **[Explore Twinning →](https://cmdrvl.com/tools/twinning/)** · **[Veil →](https://cmdrvl.com/tools/veil/)** | [`twinning`](https://github.com/cmdrvl/twinning) · [`veil`](https://github.com/cmdrvl/veil) · [`airlock`](https://github.com/cmdrvl/airlock) |

---

## Start Free in Two Minutes

1. **In your browser (zero install, zero uploads):** Open **[cmdrvl.com/tools/](https://cmdrvl.com/tools/)** to run the compiled Rust WebAssembly tools on your own files, or paste **[our 1-prompt Claude Artifact verifier](https://github.com/cmdrvl/web/blob/main/examples/claude-artifact-prompt.md)** into Claude Web.
2. **With your AI agent (Claude Code, Codex, Gemini CLI, Cursor):** Paste this prompt — no manual setup required:
   > *"Read `https://github.com/cmdrvl` and show me how much time and token spend these tools could save on my current workflow."*

---

## What a Pass Proves — and What It Doesn't

These tools verify **mechanical facts**: exact bytes, quote spans, schemas, numeric deltas, and content hashes. They do not judge whether a legal or financial conclusion follows from a quote, or whether a source document is authentic — that judgment stays with your analysts and reviewers.

---

## Live in Production

- **[Private Credit Watch](https://privatecredit.watch)** — Runs this stack on public SEC BDC filings, reconciling Schedules of Investments to `$0.00` against printed totals and exposing filed XBRL discrepancies, SEC DERA bulk-feed drift (such as [Ares Capital Q3 2026, `+$5.31B`](https://privatecredit.watch/bdc/ARCC)), cross-BDC borrower mark spreads, and SEC-rebuilt research tie-outs ([live counts & `llms.txt`](https://privatecredit.watch/llms.txt)).
- **[Offline Web Playground](https://cmdrvl.com/tools/)** — Interactive Rust WebAssembly tools and Claude Artifact prompts that run locally in your browser tab.
- **[DealCharts](https://dealcharts.org)** — Public structured-finance records tied back to underlying SEC filings.

---

## Need More Evidence?

When you want to go beyond local checks on individual files:

- **Paid [Evidence MCP](https://cmdrvl.com/tools/evidence/) &amp; [CMD+RVL MCP Suite](https://cmdrvl.com/mcp-servers/):** Trace lineage, inspect landed SEC filings, and record verifiable receipts over our reconciled **public financial data** (`EDGAR`, `Reveal`, `Data`, `Evidence`, `Vigil`, `Signet`) — or run the exact same verification stack **with your own private data inside your environment**.
- **Pay-per-call [`x402` APIs](https://cmdrvl.com/x402/):** Pull sealed SEC evidence packs, live HTML claim grounding, and **[$1 Vigil KYC screening](https://cmdrvl.com/tools/vigil-kyc/)** per request with no contract or onboarding.

---

<details>
<summary><strong>For Developers &amp; AI Agents: CLI Install, Agent Contracts &amp; Full Repo Catalog (click to expand)</strong></summary>

### Agent Operator Guides
- Full CLI contracts, schemas, exit codes, and refusal recovery: **[`AGENT_PROMPT.md`](https://github.com/cmdrvl/.github/blob/main/profile/AGENT_PROMPT.md)**
- Short system prompt drop-in: **[`SYSTEM_PROMPT.md`](https://github.com/cmdrvl/.github/blob/main/profile/SYSTEM_PROMPT.md)**

### CLI &amp; Skill Installation (macOS / Linux)

```bash
# Core verification CLI via Homebrew
brew install cmdrvl/tap/{redline,shape,rvl,verify,lock,pack}

# Full CLI suite via Homebrew
brew install cmdrvl/tap/{vacuum,cmdrvl-hash,fingerprint,profile,lock,shape,rvl,redline,verify,coverage,cmdrvl-benchmark,assess,canon,chart,portal,pack,veil,airlock,twinning,decoding}

# One-line agent skills (Claude Code, Codex, Gemini CLI, Cursor)
curl -fsSL https://raw.githubusercontent.com/cmdrvl/receipts/main/install.sh | bash
```

### Example CLI Output (`redline`, `shape`, `rvl`, `pack`)

```text
$ redline 8k_old.htm 8k_new.htm --explicit
REDLINE  CHANGES FOUND
  Hunks: 2 semantic (1 clause_added, 1 numeric_changed), 2 formatting_only
  hunk-002  numeric_changed  old[781,788)  new[800,807)   450,000 -> 475,000
  hunk-003  clause_added     old[843,843)  new[862,928)   + Ms. Avery will also receive a one-time signing bonus of $100,000.

$ shape nov.csv dec.csv --key loan_id
SHAPE    INCOMPATIBLE
  Types: balance: numeric -> non-numeric

$ rvl old.csv new.csv --key id --explicit
RVL      REAL CHANGE
  3 cells explain 95.2% of total numeric change (threshold 95.0%)

$ pack verify evidence/2026-q4/
pack verify: OK  (pack_id: sha256:71cd27ee3a69cf0e...)
```

### Supporting Data, Boundary &amp; Pipeline Repositories

| Repo | Web Demo | What it does |
|---|---|---|
| **[receipts](https://github.com/cmdrvl/receipts)** | [Tools](https://cmdrvl.com/tools/) | One-line agent skill wrapping `shape`, `rvl`, and `pack` into verifiable CSV receipts |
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

### Shared Libraries, Specialty Tools &amp; Packaging

- **Shared Rust crates:** [core](https://github.com/cmdrvl/core), [tabular](https://github.com/cmdrvl/tabular), [boundary-detectors](https://github.com/cmdrvl/boundary-detectors), [evidence-protocol](https://github.com/cmdrvl/evidence-protocol), [spine-rules](https://github.com/cmdrvl/spine-rules)
- **Specialty &amp; legacy tools:** [cmdrvl-xew](https://github.com/cmdrvl/cmdrvl-xew) (XBRL fragility packs), [regret](https://github.com/cmdrvl/regret) (git rework detection), [edgar-change-interpreter](https://github.com/cmdrvl/edgar-change-interpreter) (early Claude skill), [edgar-fabric-ingest](https://github.com/cmdrvl/edgar-fabric-ingest) (EDGAR TypeScript reference), [homebrew-tap](https://github.com/cmdrvl/homebrew-tap)

</details>

---

[cmdrvl.com](https://cmdrvl.com) · [Web Tools (Offline)](https://cmdrvl.com/tools/) · [Private Credit Watch](https://privatecredit.watch) · [DealCharts](https://dealcharts.org) · [MCP Servers](https://cmdrvl.com/mcp-servers/) · [Workshops & Engagements](https://cmdrvl.com/packages/) · [@cmdrvl](https://x.com/cmdrvl)
