# Scout Report — Quickcheck 2026-12-15

**Run:** 2026-12-15 (automated PM quickcheck)
**Method:** Greenhouse API only (36 companies)
**New matches:** 2
**Raw API matches:** 26 (24 confirmed dupes via manual ID check; dedup regex bug patched in next run)
**Dead boards:** GetYourGuide (HTTP 404 — disable recommended)

---

## New Discoveries

### 1. Anthropic — Staff+ Software Engineer, Developer Experience
**URL:** https://job-boards.greenhouse.io/anthropic/jobs/5510980008
**Location:** San Francisco, CA; New York City, NY; Seattle, WA
**Priority:** HIGH — Anthropic is a dream company; Staff+ SWE DevEx org

**Notes:** New requisition distinct from prior posting 5398218008 (same role title). Developer Experience org at Anthropic owns SDKs, tooling, and developer-facing surfaces for Claude products — including Claude Code. Patrick's platform engineering background (Argo Workflows at Workiva, 40+ teams, Kubernetes RBAC automation) maps to building internal developer tooling at scale. Full evaluation recommended before actioning.

---

### 2. True Anomaly — Senior Technical Product Manager, Platform Engineering
**URL:** https://job-boards.greenhouse.io/trueanomalyinc/jobs/5327597007
**Location:** Denver, CO; Long Beach, CA (Denver = preferred)
**Priority:** MEDIUM — Denver location is ideal; TPM not SWE

**Notes:** TPM role for the Platform Engineering org at True Anomaly (space defense, Centennial CO, prior data $205K–$325K comp). Matched via "Platform Engineer" substring in title filter — not a pure SWE role. Patrick's combination of technical depth (platform/data infrastructure) + stakeholder management could fit a Technical PM. Worth reviewing JD: if it leans deeply technical (product sense for platform roadmap) it could be a strong fit.

---

## Coverage Summary

| Company | Total Jobs | New |
|---------|-----------|-----|
| Anthropic | 718 | 1 |
| Anduril | 2,603 | 0 (all dupes) |
| True Anomaly | 202 | 1 |
| Databricks | 787 | 0 |
| Fivetran | 168 | 0 |
| Samsara | 307 | 0 |
| Scale AI | 165 | 0 |
| Rocket Lab | 563 | 0 |
| Planet Labs | 122 | 0 (prev. logged) |
| GetYourGuide | — | ERROR 404 |
| All others | — | 0 |

**Total API jobs scanned:** ~8,100

---

## Dedup Note

The quickcheck script had a regex bug: `greenhouse\.io\/[^/]+\/(\d+)` doesn't match URLs with `/jobs/` in the path (e.g., `greenhouse.io/anthropic/jobs/12345`). This caused 24 known jobs to appear as "new." All 24 were manually confirmed as existing history entries via grep. Only the 2 above were confirmed new by absence in `data/scan-history.tsv`. Fix: use `/(\d{7,})` or full URL match in next script revision.

---

## Backlog Reminder

Still unactioned (high priority):
- **Anthropic EM Multi-Agent Systems** (5505956008, found Dec 9) — estimated 5.0/5, highest-priority open item
- **Chainguard Staff Dev Platform Engineer** — 4.8/5, in backlog since August 2026
- **Temporal Sr Staff SWE Open Source Server** — 4.5/5
