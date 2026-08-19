# Enterprise Configuration Guide

This document covers configuring the Agentic Loop Factory skills for enterprise use.

## Additional Environment Variables for Enterprise Mode

### Maintain & Audit Loop

```bash
# Compliance
AUDIT_COMPLIANCE_MODE=soc2         # soc2 | hipaa | iso27001 | none
AUDIT_REQUIRE_CHANGE_TICKET=true   # Require a ticket ID for each change
AUDIT_CHANGE_TICKET_URL=https://your-jira.com/browse/{id}

# Cost controls
AUDIT_MAX_API_CALLS_PER_RUN=500    # Cap on external API calls per audit run
AUDIT_COST_CEILING_USD=5.00        # Stop if estimated LLM cost exceeds this

# Multi-repo
AUDIT_REPO_LIST=repo1,repo2,repo3  # Comma-separated list of repos to audit

# Notifications
AUDIT_SLACK_WEBHOOK=https://hooks.slack.com/...
AUDIT_EMAIL_REPORT_TO=team@company.com
```

### Build App Loop

```bash
# Governance
BUILD_REQUIRE_ARCH_REVIEW=true     # Flag architecture for review before build
BUILD_ALLOWED_LICENSES=MIT,Apache-2.0,BSD  # Only use deps with these licenses
BUILD_BLOCKED_PACKAGES=lodash,moment  # Never use these packages

# Security
BUILD_SAST_ENABLED=true            # Run static application security testing
BUILD_SECRET_SCAN_ENABLED=true     # Scan for accidentally committed secrets
BUILD_DEPENDENCY_SCAN_ENABLED=true # Full supply chain security check

# Deployment
BUILD_DEPLOY_ENV=staging           # Deploy to staging first, not prod
BUILD_REQUIRE_STAGING_APPROVAL=true  # Wait N minutes after staging deploy
BUILD_STAGING_SOAK_MINUTES=30      # Soak period before promoting to prod
```

## Audit Trail Schema

All changes are logged in structured JSON format at `audit-reports/audit-YYYY-MM-DD.json`:

```json
{
  "run_id": "uuid",
  "timestamp": "ISO8601",
  "trigger": "scheduled|manual|prod_error",
  "findings": [
    {
      "id": "finding-001",
      "priority": "P1",
      "type": "cve",
      "description": "CVE-2023-1234 in axios 1.3.0",
      "source_url": "https://nvd.nist.gov/...",
      "action": "applied|rolled_back|flagged",
      "files_changed": ["package.json", "package-lock.json"],
      "test_result": "pass"
    }
  ],
  "summary": {
    "applied": 6,
    "rolled_back": 1,
    "flagged": 2
  }
}
```
