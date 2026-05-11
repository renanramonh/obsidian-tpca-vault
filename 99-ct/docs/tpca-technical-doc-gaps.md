# TPCA Technical Documentation — Gap Analysis

> **Purpose:** Identify the engineering guides that *should* exist for a Go backend team running TPCA's workload, but don't (or are too scattered to function).  
> **Method:** Crawled all 399 pages in the space, analysed titles, freshness, structure. *Not* the page bodies — page-fetch wasn't available this session, so I flag where I'm reasoning from titles vs. seeing content.  
> **Status:** Draft for Renan to polish

---

## How I prioritised

A "missing guide" is high-leverage if **all** of these are true:
1. The same question/decision recurs in Slack or RFCs (signal: people are asking it repeatedly)
2. Getting it wrong has real cost (incident, rework, slow onboarding)
3. The knowledge currently lives in heads, not pages (key-person risk)
4. Writing it down once removes future debate

The five Tier-1 gaps below all hit at least three of those. The Tier-2 list is "worth doing this year, but won't break things if delayed."

---

## Tier 1 — Highest leverage

### 1. SLO / SLI framework

**What's missing:** An explicit "what we commit to" doc per service. Latency targets, error rate budgets, availability commitments, and the rules for when a regression is acceptable vs. blocking.

**Why for this team:** TPCA wraps multiple external providers (Avira, Webamon, CrowdStrike, Hiya, Nomorobo, IWF, Malware Patrol, CyRadar, URLScan, SecLookup, Cube3 — that's ten+ I see in your space). Latency adds up. Without explicit budgets per service, every "is this fast enough?" debate becomes subjective.

**What you already have:** *Traffic Light Monitoring Definitions* (good and rare). *TP performance observation (PRODUCTION ONLY)*. Per-service performance pages.

**What's missing on top of that:** the *commitments*. The Traffic Light page tells you what colour something is; an SLO doc tells you what colour it's *supposed* to be and what to do when it isn't.

**Suggested shape:** one parent page "TPCA Service Level Objectives" + one child page per Tier-1 service with: target p50/p95/p99, error budget, alerting thresholds, downstream dependencies, owner, last reviewed.

---

### 2. Production Readiness Review (PRR) checklist

**What's missing:** A pre-launch checklist any new service runs through before going to production.

**Why for this team:** RFC velocity is high — RFCs 0044, 0046, 0047, 0048, 0049 all in the last 3 months. Each new service is implicitly relitigating: do we have alerts? a runbook? a rollback plan? capacity headroom? Without a checklist, this is tribal knowledge and uneven across services.

**What you already have:** *CI/CD configuration for new project*, *Common HELM chart for applications* — these cover the platform side. RFCs cover the design side.

**What's missing:** the operational readiness side. Connect-the-dots between "design approved" and "safe to serve traffic."

**Suggested shape:** a single page with a checklist roughly:
- [ ] SLOs defined and signed off
- [ ] Dashboards exist (link)
- [ ] Alerts route to on-call
- [ ] Runbook written and linked from alerts
- [ ] Load tested at expected peak × 2
- [ ] Capacity plan documented (HPA min/max, why)
- [ ] AuthN/AuthZ approach reviewed
- [ ] Data classification labelled
- [ ] Rollback procedure tested in staging
- [ ] On-call team identified
- [ ] Postmortem owner identified

The list itself is the value. Even cargo-culting it forces a conversation.

---

### 3. Database & cache decision criteria

**What's missing:** A short page that says "use Postgres when X, Cassandra when Y, Redis when Z, BigQuery when W."

**Why for this team:** Direct evidence: your *Avira Provider* sub-tree has a "Redis vs Cassandra for storing Avira Domains" debate page from Feb 2025. *Phone Number API Database Security* (June 2025), *Concurrency handling* on Ads Trackers Flow, multiple ingestion patterns. Every new service relitigates the same storage debate, and the answer ends up driven by who happens to be in the room.

**What you already have:** Per-service decisions, scattered across pages.

**What's missing:** the rubric. A staff-level call: when does each technology win, when does it lose, what are the operational costs we accept.

**Suggested shape:** one page, ~1500 words, opinionated. Format like a flowchart or decision tree. Include a "we considered X but rejected it because Y" appendix so future debates can be referred back instead of restarted.

**Coaching note for Renan:** this is the kind of doc where your "Go philosophy" instincts (from the mockery thread) actually shine. Be opinionated. Don't write it as a survey.

---

### 4. Go engineering handbook (consolidate the scattered)

**What's missing:** One holistic Go handbook for the team. Right now there are at least five overlapping pages:
- *(Go) Code Guidelines in TPCA team* (Dec 2025)
- *Recommended Project Layout (Hexagonal Arch.)* (Aug 2024 — likely stale)
- *Common go packages* (Feb 2026, v1 — never edited since creation)
- *Code Reviews* (Feb 2026)
- *Improving the Code Review Process* (Nov 2024)
- *Commiting*
- *Git conventions* (Apr 2024)

**Why for this team:** new joiners can't find the canonical answer because there are six. RFC0005 *DI Containers* was in 2022 — the answer is probably different now. Recent debates (mockery thread, `health.proto` consolidation) revealed lack of shared conventions.

**What's missing topics:**
- Error handling conventions (sentinel errors? wrapped? custom types?)
- Context propagation rules
- Concurrency patterns + pitfalls (goroutine leaks)
- Logging library + structured-log conventions
- Testing conventions (table-driven, subtests, fixtures, integration vs unit) — *recently debated, no resolution doc*
- Interface design — *recently debated in the mockery thread, no conclusion captured*
- Linters in use, why, what they enforce
- Generics — when to use, when not
- Build tooling

**Suggested shape:** one parent "TPCA Go Handbook" with focused child pages per topic. The existing pages get absorbed (and dated). Critically: each child page has an "Open questions" section so debates have a home other than Slack.

**Direct line to recent Slack:** the mockery thread should result in a "Testing conventions" page conclusion. The `health.proto` thread should result in a "Shared protos / contracts" page conclusion. Right now those debates evaporate.

---

### 5. Incident Response playbook + postmortem template

**What's missing:** The shape of an incident from page to retrospective. And a template for postmortems.

**Why for this team:** Already audited: 9 postmortems over 4 years for a team running production traffic feels low. Date formats are inconsistent (`28-12-2025`, `08-04-2025`, `2023-05-22`). No visible template.

**What you already have:** *Postmortem* folder (parent stale, but content present), per-incident pages, *14-04-2025 - Broken URL consumer*, *28-12-2025 - DRS delta feed timeouts...*

**What's missing:**
- A template (severity scale, timeline format, root-cause framework like 5 whys or causal trees, action item discipline)
- An IR playbook (who declares, who pages, comms channels, severity criteria, when leadership is notified)
- A standard date format (suggest `YYYY-MM-DD - title` so chronological sort works)

**Suggested shape:** two pages. *Incident Response Playbook* covers the live phase. *Postmortem Template* covers the after-action. Pin both to the top of the Postmortem folder.

---

## Tier 2 — Worth doing this year

### Observability handbook

You have *Logs collection*, *Optimizing the logs*, *Structured Logs*, *Logging fields changes* (2024), *Traces* (2023!), *Continuous Profiling with Pyroscope* (Nov 2024), *Learning Observability* (2024), *Metrics and Alerts* (2024). Eight scattered pages, mostly stale. A modern handbook unifies: what gets logged vs. metric'd vs. traced, naming conventions, dashboard standards, alert routing, runbook linkage. The Grafana-as-code page we drafted slots in here.

### API & contract style guide

Pawel just raised duplicate `health.proto` this week — that's a missing-style-guide symptom. Should cover: gRPC vs. REST decision, versioning, breaking-change policy, error format, OpenAPI/Protobuf style.

### Capacity planning + autoscaling guide

The soft-max=1 incident in early April was a missing-doc symptom. One page on HPA defaults, how to size, when to revisit, what signals indicate undersizing.

### AuthN/AuthZ architecture overview

You have RFC0044 *Standalone Auth Service* drafted, plus mentions of bearer tokens scattered across RFCs. A holistic "how auth works in TPCA today" doc unifies: token flow, service-to-service auth, how new services plug in, refresh/rotation.

### Secret management + rotation procedures

Vault is mentioned in passing in Slack ("I deleted the old docker secret on vault on staging"). No dedicated page on how secrets are managed across services, rotation cadence, incident response if a secret leaks.

### Service catalog / ownership matrix

You have *Backstage Service Catalog* and *Service Inventory* — neither maintained. ONE source of truth for: every TPCA service, owner, tier, SLO link, on-call group, runbook link.

### Deprecation / sunsetting playbook

You're decommissioning AWS clusters, deprecating bitnami images, retiring ads-trackers legacy flows. No page on "how to retire a service safely." Each retirement is bespoke and risks dangling references.

---

## Tier 3 — Lower urgency

- Local dev environment guide (consolidate scattered staging-user pages)
- Test data management
- Feature flag strategy (if you use any)
- Cost monitoring / budget alerts process
- Multi-region strategy (if applicable)
- Game days / chaos engineering (if you do any)
- Threat modelling process
- Vulnerability response (CVE → patch flow)

---

## What I'd deliberately NOT add

To avoid the doc bloat the audit just diagnosed, I'd resist creating:
- "Architecture overview" pages that duplicate the RFCs
- Tutorials for tools that have good external docs (Helm, ArgoCD, Pyroscope) — link out, don't reinvent
- Generic Go tutorials — link to *Effective Go* / *Go by Example*. Your handbook should cover *team conventions*, not language basics.
- Every meeting's notes (you have a Meeting Notes folder — keep it lean)

---

## Suggested order if you do all of this

If you tackle one a month:

| Month | Doc |
|---|---|
| 1 | **Postmortem template + IR playbook** (small, high frequency of use, sets baseline for everything else) |
| 2 | **PRR checklist** (every new service starts using it immediately) |
| 3 | **Go handbook v1** — even just the consolidation of existing pages with "Open questions" sections |
| 4 | **SLO framework + first 3 service SLO pages** |
| 5 | **Database & cache decision page** |
| 6 | **Observability handbook** (unifying existing scattered pages) |

Six months gets you the Tier 1 + the most painful Tier 2.

---

## A note on you authoring most of these

You said most existing docs were written by you. That's relevant:

- **Don't author all six of these too.** Pick 1–2 you write yourself (the ones where you have the strongest opinion, like the Go handbook). Delegate the others — but with a clear shape and review commitment from you.
- **Your highest-leverage pages are probably *opinionated synthesis* pages** (Database decision, Go handbook, Testing philosophy) rather than reference pages (PRR checklist, SLO templates). Use your staff-level taste where it matters.
- **Pair-author on at least 2 of these** with someone who'd benefit from the exposure. That's a coaching multiplier and addresses the author-concentration risk in the audit.
