# Agentic Loop Factory

> **Two fully autonomous AGY skill loops for vibe coders** — one that keeps your existing code healthy, one that ships new ideas from a single command. Zero human intervention required.

[![License: MIT](https://img.shields.io/badge/License-MIT-grey.svg)](LICENSE)
[![AGY Skills](https://img.shields.io/badge/AGY-Skills-4A9B8E.svg)](#installation)
[![Fully Automated](https://img.shields.io/badge/Human_in_loop-None-5C6BC0.svg)](#loops)

---

## Overview

![Architecture Overview](docs/images/architecture-overview.jpg)

The Agentic Loop Factory provides two completely independent, fully autonomous loops that run inside [Google Antigravity (AGY)](https://antigravity.dev):

| Loop | Command | Purpose |
|---|---|---|
| **Loop 1: Maintain & Audit** | `/audit` or `/maintain` | Keeps your existing codebase healthy, secure, and up-to-date |
| **Loop 2: Build New App** | `/build [name]` or `/vibe [name]` | Ships a new idea from a single command to a live deployed product |

Both loops are **fully automated** — no human confirmation, no manual steps, no waiting. They auto-apply changes, auto-rollback on failure, and log everything.

---

## The Full Factory Loop

![Full Lights-Off Factory Loop](docs/images/full-factory-loop.jpg)

These two skills are part of the broader **Lights-Off Software Factory** concept — an autonomous, self-improving software development system where:

- **Intent** (ideas, complaints, incidents) feeds into a priority queue
- **AI agents** plan, build, test, and deploy autonomously
- **Monitoring** detects problems and feeds them back into the loop
- **Knowledge Base** makes agents smarter with every cycle
- The system **never stops improving itself**

---

## Loops

### Loop 1 — Maintain & Audit

![Maintain & Audit Loop](docs/images/maintain-loop.jpg)

Keeps your existing codebase healthy with zero manual work. Scans for vulnerabilities, researches new technologies, plans how to apply them to your existing code, silently applies safe changes, validates nothing broke, and writes a full audit report.

**Triggers:**
- Something breaks in PROD → runs immediately
- You type `/audit` or `/maintain` → runs immediately  
- Every N hours automatically → configurable via `AUDIT_INTERVAL_HOURS`

**What it does:**

```
TRIGGER → Codebase Scanner → Tech Research Agent → Audit Engine
       → Implementation Planner → Auto-Apply Engine
       → Validation & Test Runner → Report Generator → (repeat)
                                         ↑
                              fail → auto-rollback
```

**Stage breakdown:**

| Stage | What happens |
|---|---|
| 🔍 Codebase Scanner | Scans all files, dependencies, packages, and TODOs |
| 🌐 Tech Research Agent | Searches web for CVEs, latest versions, new best practices |
| 📋 Audit Engine | Ranks findings as P1 (critical), P2 (high), P3 (low) |
| 🗺️ Implementation Planner | Maps each fix to exact files, assigns risk level |
| ⚙️ Auto-Apply Engine | Silently applies all low + medium risk changes |
| ✅ Validation & Test Runner | Runs full test suite — fail triggers auto-rollback |
| 📝 Report Generator | Saves `audit-YYYY-MM-DD.md` to `audit-reports/` |

**Configuration:**

```bash
AUDIT_INTERVAL_HOURS=6       # How often scheduled audit runs (default: 6)
AUDIT_RISK_THRESHOLD=medium  # Max risk to auto-apply: low or medium (default: medium)
AUDIT_REPORT_DIR=./audit-reports  # Where to save reports
AUDIT_AUTO_APPLY=true        # Set false for report-only mode
```

**Example output:**

```
[MAINTAIN] Starting Maintain & Audit Loop...
[SCANNER ] Found 47 files, 12 dependencies, 3 languages
[RESEARCH] Searching for CVEs and latest versions...
[AUDIT   ] Found 2 P1 issues, 5 P2 issues, 8 P3 issues
[PLAN    ] 6 changes queued for auto-apply
[APPLY   ] Upgrading lodash 4.17.11 → 4.17.21... ✓
[APPLY   ] Patching CVE-2023-1234 in axios... ✓
[APPLY   ] Removing 3 dead functions... ✓
[VALIDATE] Running tests... PASS (47/47)
[REPORT  ] Audit report saved: audit-reports/audit-2026-08-18.md
[DONE    ] Loop complete. Next run in 6 hours.
```

---

### Loop 2 — Build New App

![Build New App Loop](docs/images/build-loop.jpg)

Goes from an idea typed in one line to a fully deployed, monitored application. Asks all clarifying questions upfront in a batch (auto-selects after 60s if idle), researches the market, plans the architecture, builds the full stack, validates, deploys, and keeps improving.

**Trigger:**

```bash
/build task manager for remote teams
/vibe recipe app with AI suggestions
/build saas dashboard for freelancers
```

**What it does:**

```
/build [name] → Follow-Up Questions (batch, 60s auto-select)
             → Market Research Agent
             → Execution Planner
             → AI Build Agent
             → Auto Risk Gate (score ≥ 80% → deploy, else → retry)
             → PROD / Deploy
             → Monitor & Feedback
             → Post-ship Questions → loops back to Planner
```

**Stage breakdown:**

| Stage | What happens |
|---|---|
| 🚀 Kickoff | Parses `/build` or `/vibe` command, extracts app name |
| ❓ Follow-Up Questions | Shows ALL questions as a batch with progress bar. 60s auto-select timer. Previews upcoming questions |
| 🔬 Market Research | Competitor analysis, market gaps, demand validation, pricing, existing libraries |
| 🗺️ System & Design Planner | Dynamic evaluation of Serverless/Edge/BaaS ecosystems. Plans AI-native components (Chat UI). |
| 🤖 AI Build Agent | Full frontend/backend. Enforces Emil Kowalski design engineering (animations, typography) & AI Humanizer workflows. |
| ◇ Auto Risk Gate | Verifies Vibe Constraints. Confidence score ≥ 80% → auto deploy. < 80% → loops back to Build |
| 🌍 PROD / Deploy | Live URL generated automatically |
| 📊 Monitor & Feedback | Tracks errors and usage. Post-ship questions after 48h → next iteration |

**Follow-Up Question Agent (what it looks like):**

```
┌─────────────────────────────────────────────────────┐
│  CLARIFICATION BATCH  (auto-selects in 60s if idle) │
│  Progress: Stage 1 of 7                             │
└─────────────────────────────────────────────────────┘

Q1. What core problem does this app solve?
    [A] Productivity / time saving
    [B] Communication / collaboration
    [C] Information / discovery
    [D] Commerce / transactions
    → Auto-select in: 58s ⏱

Q2. Who is the primary target user?
    ...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Coming next: [2: Market Research] [3: Architecture Plan]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Progress display during build:**

```
╔══════════════════════════════════════════════════════════╗
║  AGENTIC BUILD LOOP — IN PROGRESS                        ║
╠══════════════════════════════════════════════════════════╣
║  ✓ Stage 1: Questions collected (3 auto-selected)        ║
║  ✓ Stage 2: Market research complete                     ║
║  ● Stage 3: Building execution plan...                   ║
║  ○ Stage 4: Build                                        ║
║  ○ Stage 5: Test & Risk Gate                             ║
║  ○ Stage 6: Deploy                                       ║
║  ○ Stage 7: Monitor                                      ║
╠══════════════════════════════════════════════════════════╣
║  Elapsed: 4m 32s    Est. remaining: ~18m                 ║
╚══════════════════════════════════════════════════════════╝
```

**Configuration:**

```bash
BUILD_AUTO_DEPLOY=true          # Auto-deploy on passing risk gate
BUILD_DEPLOY_TARGET=vercel      # Deployment platform
BUILD_QUESTION_TIMEOUT=60       # Seconds before auto-selecting answer
BUILD_MIN_TEST_COVERAGE=70      # Minimum test coverage % to pass gate
BUILD_POSTSHIP_DELAY_HOURS=48   # Hours after deploy before post-ship review
```

---

## Installation

### Requirements

- [Google Antigravity (AGY)](https://antigravity.dev) IDE installed
- Git

### Install as AGY Skills

```bash
# Clone the repo
git clone https://github.com/gwaghmar/agentic-loop-factory.git

# Copy skills into your AGY global config
cp -r agentic-loop-factory/.agents/skills/maintain-audit-loop ~/.gemini/config/skills/
cp -r agentic-loop-factory/.agents/skills/build-app-loop ~/.gemini/config/skills/
```

Or install per-project by copying into your project's `.agents/skills/` directory:

```bash
cp -r agentic-loop-factory/.agents/skills/maintain-audit-loop your-project/.agents/skills/
cp -r agentic-loop-factory/.agents/skills/build-app-loop your-project/.agents/skills/
```

### Verify Installation

Open AGY IDE and check that both skills appear in your skill list. Then try:

```bash
/audit          # Runs the Maintain & Audit Loop
/build hello    # Runs the Build New App Loop
```

---

## Repository Structure

```
agentic-loop-factory/
├── .agents/
│   └── skills/
│       ├── maintain-audit-loop/
│       │   └── SKILL.md          # Loop 1: Maintain & Audit skill definition
│       └── build-app-loop/
│           └── SKILL.md          # Loop 2: Build New App skill definition
├── docs/
│   └── images/
│       ├── architecture-overview.jpg
│       ├── maintain-loop.jpg
│       ├── build-loop.jpg
│       └── full-factory-loop.jpg
├── audit-reports/                # Auto-generated audit reports (gitignored)
├── .gitignore
├── LICENSE
└── README.md
```

---

## Design Principles

| Principle | Detail |
|---|---|
| **Zero human intervention** | Both loops run start to finish without asking for confirmation |
| **Vibe-Native by Default** | System Planner dynamically evaluates the Serverless/Edge ecosystem and enforces advanced design engineering. |
| **Auto-rollback on failure** | If validation fails, changes are reverted automatically |
| **Full audit trail** | Every action is logged — what changed, why, and when |
| **Configurable strictness** | Environment variables control risk tolerance and scheduling |
| **AGY Skill format** | Standard SKILL.md format works in any AGY-compatible IDE |
| **Fail-safe by default** | High-risk changes are flagged in reports but never auto-applied |

---

## Comparison: Vibe Mode vs Enterprise Mode

| Module | Vibe Mode | Enterprise Mode |
|---|---|---|
| Triage | Simple | Complex scoring with SLA weights |
| Guardrails | Minimal | Full circuit breakers + cost limits |
| Risk Gate | "Does it run?" | Confidence score + blast radius |
| Knowledge Base | Optional | Essential |
| Compliance | Off | Required (SOC2, HIPAA, etc.) |
| Learning Loop | Basic | Deep continuous |

These skills run in **Vibe Mode** by default. Enterprise configuration is documented in [`docs/enterprise.md`](docs/enterprise.md).

---

## License

MIT — see [LICENSE](LICENSE).

---

## Author

[@gwaghmar](https://github.com/gwaghmar)
