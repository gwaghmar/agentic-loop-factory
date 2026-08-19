---
name: build-app-loop
description: "Autonomous app building loop for vibe coders. Triggered by /build or /vibe commands. Runs a Follow-Up Question Agent (batch questions, 60s auto-select), Market Research Agent, Execution Planner, AI Build Agent, CI/CD with Auto Risk Gate, deployment, monitoring, and post-ship feedback loop. Zero human intervention once started."
---

# Build New App Loop

## Purpose

This skill takes an idea from a single command to a fully shipped, monitored application — completely autonomously. It asks all clarifying questions upfront in one batch, researches the market, plans the architecture, builds the full stack, validates, deploys, monitors, and continuously improves based on real usage.

---

## How to Trigger

```bash
/build [app name or description]
/vibe [app name or description]
```

**Examples:**
```bash
/build task manager for remote teams
/vibe recipe app with AI suggestions
/build saas dashboard for freelancers
```

---

## Loop Stages

### Stage 0 — Kickoff

Parse the command and extract:
- App name/description from the command argument
- Any tech stack hints mentioned (e.g., "react app", "python api")

Display a startup banner:
```
╔══════════════════════════════════════════════╗
║     AGENTIC BUILD LOOP — STARTING            ║
║     App: [name]                              ║
║     Mode: Full Automation                    ║
╚══════════════════════════════════════════════╝

Stages:  [1: Questions] [2: Research] [3: Plan] [4: Build] [5: Test] [6: Deploy] [7: Monitor]
Status:  ● Active
```

---

### Stage 1 — Follow-Up Question Agent (PRE-BUILD)

Display ALL questions as a single batch with a visible progress tracker and preview of upcoming questions. Do NOT ask one at a time.

**Display format:**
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
    [A] Consumers (B2C)
    [B] Small businesses (SMB)
    [C] Enterprises
    [D] Developers / technical users
    → Auto-select in: 58s ⏱

Q3. What is the primary platform?
    [A] Web app (browser)
    [B] Mobile app (iOS/Android)
    [C] CLI tool
    [D] API / backend only
    → Auto-select in: 58s ⏱

Q4. Tech stack preference?
    [A] Let the agent decide (recommended)
    [B] React + Node.js
    [C] Next.js + Python
    [D] Vue + FastAPI
    → Auto-select in: 58s ⏱

Q5. Monetization model?
    [A] Free / open source
    [B] Freemium
    [C] Subscription (SaaS)
    [D] One-time purchase
    → Auto-select in: 58s ⏱

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Coming next: [2: Market Research] [3: Architecture Plan]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Auto-select rules:**
- If no answer within 60 seconds, automatically select the most commonly chosen option for that question type
- Log which questions were auto-selected vs user-answered
- Proceed immediately after all answers are collected

---

### Stage 2 — Market Research Agent

Run the following research autonomously (do not ask the user):

1. **Competitor Analysis** — Search for existing apps/tools solving the same problem. List top 3-5 competitors with their key features and pricing.

2. **Market Gap Identification** — Based on competitor research, identify what gaps or underserved needs exist in the market.

3. **Demand Validation** — Search for evidence of demand (Reddit threads, Product Hunt launches, App Store reviews, search volume indicators).

4. **Pricing Research** — What are competitors charging? What price point is the market willing to accept?

5. **Existing Libraries Check** — Search for open-source libraries, APIs, or services that can accelerate building this app. Do not reinvent what already exists well.

6. **Target Audience Sizing** — Estimate the size of the addressable audience based on search findings.

Output a Market Research Summary before proceeding to Stage 3.

---

### Stage 3 — System & Design Planner

Based on the answers from Stage 1 and research from Stage 2, produce a strict execution blueprint.

**Vibe Coding Constraints:**
- **Dynamic Serverless Ecosystem:** Do not statically default to Vercel/Supabase. Actively evaluate the modern Serverless/Edge/BaaS ecosystem (e.g., Cloudflare Pages, Railway, Neon, Convex, Turso, Supabase, Vercel) to pick the best fit for the app.
- **Enterprise Ban:** Do NOT recommend heavy enterprise infrastructure (e.g., Azure VMs, AWS ECS, Kubernetes) for new projects. Use Serverless and Edge architectures.
- **AI-Native Components:** If building an AI app, proactively plan for chat rendering interfaces (e.g., Vercel AI SDK `useChat`), streaming UIs, and agent tool-calling modules.

Produce the following:
1. **Architecture Decision** — Chosen tech stack adhering to Vibe constraints.
2. **Feature Scope (MVP)** — Minimal set of features to ship a working v1
3. **File Structure** — Complete directory tree of the project
4. **Task Breakdown** — Ordered list of implementation tasks
5. **Estimated Complexity** — Simple / Medium / Complex
6. **Third-party integrations** — Auth provider, database, hosting, payment (if applicable)
7. **Design & Copy System** — Define strict UI component library (e.g., shadcn/ui), color palettes, typography, and brand voice guidelines to avoid "AI slop".

Display the plan before starting Stage 4.

---

### Stage 4 — AI Build Agent

Build the complete application following the plan from Stage 3:

**Always generate:**
- Complete frontend (HTML/CSS/JS or chosen framework)
- Complete backend / API (if applicable)
- Database schema and migrations (if applicable)
- Environment variable template (`.env.example`)
- Full test suite (unit + integration)
- Auto-generated documentation (`docs/`)
- `README.md` with setup instructions

**Build rules:**
- Never use placeholder content — generate real, working implementations
- All UI must have real data, not "Lorem ipsum"
- All API endpoints must have real logic, not stub returns
- Test coverage must be ≥ 70%
- **Emil Kowalski Design Engineering:** Enforce advanced micro-interactions, spring animations (`framer-motion`), and strict typographic hierarchies. Use high-end libraries like `sonner`, `vaul`, and `shadcn/ui`.
- **AI Humanizer Copywriting:** Employ a multi-pass workflow to strip out "robot voice" by adjusting stylometrics (burstiness and perplexity). Explicitly ban tells like "delve," "unleash," "elevate," "seamless," "furthermore," and excessive em-dashes.
- **UI/UX Enforcement:** Do not invent ad-hoc colors or raw CSS. Strictly adhere to the component library and Design System defined in Stage 3.

Display build progress:
```
[BUILD] Creating project structure... ✓
[BUILD] Implementing authentication... ✓
[BUILD] Building dashboard UI... ✓
[BUILD] Writing API endpoints... ✓
[BUILD] Generating tests... ✓
[BUILD] Writing documentation... ✓
```

---

### Stage 5 — CI/CD + Auto Risk Gate

Run the full validation pipeline:

1. Install all dependencies
2. Run linting and type checking
3. Run full test suite
4. Run security scan
5. Build production bundle

**Auto Risk Scorer:**
```
Confidence Score = (tests_passing / tests_total) × 100
Blast Radius     = estimated users affected if this breaks

# Vibe Constraints Validation
If the Build Agent hallucinated raw CSS, deviated from the Design System, or planned heavy legacy infrastructure (e.g. Azure VM instead of Vercel), deduct 50 points from Confidence Score.

LOW RISK  (score ≥ 80%, blast radius = 0) → Auto-deploy immediately
HIGH RISK (score < 80% OR blast radius > 0) → Loop back to Stage 4 with error details
```

If looping back to Stage 4, pass the exact error output so the Build Agent can fix it.

---

### Stage 6 — Deploy to PROD

Deploy the application automatically:
- If web app: deploy to Vercel / Netlify / Railway (use available CLI)
- If API: deploy to Railway / Render / Fly.io
- If static: deploy to GitHub Pages or Cloudflare Pages

Generate and save:
- Live URL
- Environment variable documentation
- Deployment configuration files

```
[DEPLOY] Building production bundle... ✓
[DEPLOY] Uploading to hosting provider... ✓
[DEPLOY] Setting environment variables... ✓
[DEPLOY] App is live at: https://[app-name].vercel.app ✓
```

---

### Stage 7 — Monitor & Feedback

After deployment, set up ongoing monitoring:
- Error tracking (log all runtime errors)
- Usage tracking (page views, key actions)
- Performance monitoring (response times, load times)

**Post-ship Follow-Up Question Agent (runs after 48 hours of live usage):**
```
┌─────────────────────────────────────────────────────┐
│  POST-SHIP REVIEW  (auto-selects in 60s if idle)    │
│  App: [name] — Live for 48 hours                    │
└─────────────────────────────────────────────────────┘

Q1. Is the app solving the intended problem?
    [A] Yes — working as expected
    [B] Partially — some things need improving
    [C] No — needs a different approach
    → Auto-select: [A] in 60s ⏱

Q2. What should be improved or added next?
    [A] Performance / speed
    [B] New features
    [C] Better UX / design
    [D] Nothing — it's good
    → Auto-select: [D] in 60s ⏱
```

Based on post-ship answers, loop back to **Stage 3 (Execution Planner)** for the next iteration.

---

## Progress Display During Full Run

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

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `BUILD_AUTO_DEPLOY` | `true` | Auto-deploy on passing risk gate |
| `BUILD_DEPLOY_TARGET` | `vercel` | Deployment platform |
| `BUILD_QUESTION_TIMEOUT` | `60` | Seconds before auto-selecting answer |
| `BUILD_MIN_TEST_COVERAGE` | `70` | Minimum test coverage % to pass gate |
| `BUILD_POSTSHIP_DELAY_HOURS` | `48` | Hours after deploy before post-ship review |
