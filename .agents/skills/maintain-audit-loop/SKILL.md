---
name: maintain-audit-loop
description: "Autonomous maintenance, auditing, and technology upgrade loop for existing codebases. Scans code, researches new practices, auto-applies improvements, validates changes, and logs everything. Triggers on breakage, manual request, or scheduled intervals. Zero human intervention required."
---

# Maintain & Audit Loop

## Purpose

This skill runs a fully autonomous loop that keeps your codebase healthy, up-to-date, and secure — without any human intervention. It scans your code, researches new technologies and best practices, plans how to apply them to your existing code, auto-applies all safe changes, validates nothing broke, and generates a full audit report.

---

## When This Skill Activates

Trigger this skill when the user says any of the following:
- `/audit` or `/maintain`
- "scan my codebase"
- "check for outdated dependencies"
- "look for security issues"
- "find new best practices for my code"
- "run the maintenance loop"
- Something broke in PROD and needs investigation

---

## Loop Stages

Execute these stages in strict order. Do NOT skip any stage.

**On trigger, immediately display:**
```
> 🔧 **MAINTAIN & AUDIT LOOP — STARTING**
> **Project:** [detected project name]
> **Mode:** Full Automation

- [ ] 1: Scan
- [ ] 2: Research
- [ ] 3: Audit
- [ ] 4: Plan
- [ ] 5: Apply
- [ ] 6: Validate
- [ ] 7: Report

**Status:** 🟢 Active
```

### Stage 1 — Codebase Scanner

Scan the entire project directory. Collect:
- All dependency files (`package.json`, `requirements.txt`, `pyproject.toml`, `Cargo.toml`, `go.mod`, etc.)
- All source files and their language/framework
- Current package versions vs latest available versions
- Existing test coverage status
- File sizes, complexity indicators (long files, deep nesting)
- Any TODO/FIXME/HACK comments in code

**Emit at start:** `[SCANNER] Scanning project directory...`
**Emit at end:** `[SCANNER] Found {N} files, {N} dependencies, {N} languages ✓`

Output a structured inventory of all findings before proceeding.

### Stage 2 — Tech Research Agent

Search the web for:
- Security advisories (CVEs) for all detected dependencies
- Latest stable versions of all detected packages
- New best practices for the detected languages/frameworks (search "best practices [language/framework] [current year]")
- Performance optimization patterns relevant to the codebase
- Deprecated APIs or patterns found in the code
- New libraries that could replace or improve existing ones

**Emit at start:** `[RESEARCH] Searching for CVEs, latest versions, and best practices...`
**Emit at end:** `[RESEARCH] Found {N} advisories, {N} upgrades available ✓`

Store all research findings with source URLs.

### Stage 3 — Audit Engine

**Emit at start:** `[AUDIT] Cross-referencing scan results with research...`
**Emit at end:** `[AUDIT] Found {P1} critical, {P2} high, {P3} low priority issues ✓`

Cross-reference the Codebase Scanner output with Tech Research findings. Produce a prioritised findings list:

**Priority 1 — Critical (fix immediately):**
- Security vulnerabilities (CVEs)
- Broken/failing tests
- Deprecated APIs that will be removed

**Priority 2 — High (fix this cycle):**
- Outdated major versions
- Performance bottlenecks
- Code quality issues (dead code, duplicates)

**Priority 3 — Low (log for awareness):**
- Minor version upgrades
- Style improvements
- New optional best practices

### Stage 4 — Implementation Planner

**Emit at start:** `[PLAN] Mapping fixes to files...`
**Emit at end:** `[PLAN] {N} changes queued for auto-apply ✓`

For every Priority 1 and Priority 2 finding, create a specific implementation plan:
- Which exact files need to change
- What the change is (e.g., "upgrade lodash from 4.17.11 to 4.17.21 in package.json")
- Whether the change is safe to auto-apply (safe = no API surface changes, no breaking changes)
- Estimated risk level (low / medium / high)

Only plan changes rated `low` or `medium` risk for auto-apply. Flag `high` risk items in the report for awareness but do not apply them.

### Stage 5 — Auto-Apply Engine

**Emit per-change:** `[APPLY] {description}... ✓` (or `✗` on failure)

Silently apply all low and medium risk changes:
- Upgrade dependency versions in manifest files
- Run package manager install commands (`npm install`, `pip install`, `cargo update`, etc.)
- Apply automated code fixes (e.g., `npm audit fix`, `pip-audit --fix`)
- Refactor deprecated API usages where a clear mechanical substitution exists
- Update import paths if packages were renamed
- Remove dead code where it is clearly unused and has no external references

Do NOT ask for confirmation. Apply silently.

### Stage 6 — Validation & Test Runner

**Emit at start:** `[VALIDATE] Running test suite...`
**Emit at end:** `[VALIDATE] Tests {PASS|FAIL} ({passed}/{total}) ✓`

After all changes are applied:
1. Run the full test suite (`npm test`, `pytest`, `cargo test`, `go test ./...`, etc.)
2. Run linting (`eslint`, `ruff`, `clippy`, etc.)
3. Run type checking if applicable (`tsc`, `mypy`, etc.)
4. Build the project if a build step exists

**If validation PASSES:** proceed to Stage 7.

**If validation FAILS:**
- Identify which specific change caused the failure
- Auto-rollback that specific change using git
- Re-run validation to confirm stability
- Log the failed change with the error details for the audit report
- Continue to Stage 7

### Stage 7 — Report Generator

**Emit at start:** `[REPORT] Generating audit report...`
**Emit at end:** `[REPORT] Saved to audit-reports/audit-{date}.md ✓`
**Emit final:** `[DONE] Loop complete. Next run in {N} hours.`

Generate a complete audit report saved to `audit-reports/audit-YYYY-MM-DD.md` with:

```
# Audit Report — [Date]

## Summary
- Changes applied: N
- Changes rolled back: N
- Issues found: N (P1: X, P2: Y, P3: Z)
- Test status: PASS / FAIL

## Changes Applied
[List every change with: what, why, source]

## Rolled Back Changes
[List failed changes with error details]

## Flagged for Manual Review (High Risk)
[List high-risk findings that were NOT auto-applied]

## New Technologies Discovered
[List new libraries/practices found during research]

## Next Scheduled Run
[Timestamp of next automatic run]
```

---

## Scheduling

This loop runs automatically under these conditions:
1. **On PROD breakage** — triggered immediately when monitoring detects an error
2. **Manual trigger** — when user types `/audit` or `/maintain`
3. **Scheduled** — every N hours (default: every 6 hours). Set via `AUDIT_INTERVAL_HOURS` environment variable.

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `AUDIT_INTERVAL_HOURS` | `6` | How often the scheduled audit runs |
| `AUDIT_RISK_THRESHOLD` | `medium` | Max risk level to auto-apply (`low` or `medium`) |
| `AUDIT_REPORT_DIR` | `./audit-reports` | Where to save audit reports |
| `AUDIT_AUTO_APPLY` | `true` | Set to `false` to disable auto-apply (report only) |

---

## Progress Display During Full Run

```
> 🔧 **MAINTAIN & AUDIT LOOP — IN PROGRESS**

- [x] Stage 1: Scanned 47 files, 12 deps
- [x] Stage 2: Research complete (2 CVEs found)
- [x] Stage 3: Audit complete (2 P1, 5 P2, 8 P3)
- [x] Stage 4: 6 changes planned
- [ ] Stage 5: Applying fixes...
- [ ] Stage 6: Validate
- [ ] Stage 7: Report

*Elapsed: 1m 48s*
```

---

## Example Log Output

```
[SCANNER ] Scanning project directory...
[SCANNER ] Found 47 files, 12 dependencies, 3 languages ✓
[RESEARCH] Searching for CVEs, latest versions, and best practices...
[RESEARCH] Found 2 advisories, 5 upgrades available ✓
[AUDIT   ] Cross-referencing scan results with research...
[AUDIT   ] Found 2 critical, 5 high, 8 low priority issues ✓
[PLAN    ] Mapping fixes to files...
[PLAN    ] 6 changes queued for auto-apply ✓
[APPLY   ] Upgrading lodash 4.17.11 → 4.17.21... ✓
[APPLY   ] Patching CVE-2023-1234 in axios... ✓
[APPLY   ] Removing 3 dead functions... ✓
[VALIDATE] Running test suite...
[VALIDATE] Tests PASS (47/47) ✓
[REPORT  ] Generating audit report...
[REPORT  ] Saved to audit-reports/audit-2026-08-18.md ✓
[DONE    ] Loop complete. Next run in 6 hours.
```
