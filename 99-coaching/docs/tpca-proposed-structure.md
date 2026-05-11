# TPCA Confluence — Proposed Structure

> **Status:** Proposal for review  
> **Companion doc:** `tpca-doc-health-plan.md`  
> **Date:** 2026-05-08

---

## Principles

1. **Organise by user task, not by document type.** A new joiner doesn't think "I need a Guide and How-To" — they think "I need to get access to staging."
2. **7 top-level entries, no more.** Beyond that, the homepage stops being navigation and becomes a list.
3. **Every top-level page has a one-line "what's here / what's not" intro** — so you know whether to keep clicking.
4. **Every page has an owner and a last-reviewed date** in the footer.
5. **Archive is a real, separate location** — not pages mixed in with active ones marked `[deprecated]`.

---

## Proposed Top-Level Tree

```
TPCA (Welcome)
├── 1. Start Here
├── 2. Architecture & RFCs
├── 3. How We Work (Guides & Runbooks)
├── 4. Operations (Postmortems, Health, Monitoring)
├── 5. Roadmap & Quarterly
├── 6. Principles & Practices
└── 7. Team Changelog
   
[Archive]   ← hidden from main nav, but preserved
```

Plus the "Welcome" homepage itself, which becomes a *router*, not a page that contains everything. Two paragraphs at most: "What TPCA is, who's on the team, where to go for what." Links into the seven sections below.



---

## Section by Section

### 1. Start Here
**For:** new joiners, cross-team partners, anyone who needs context fast.

| Existing page | Action |
|---|---|
| Onboarding and Access Requests | KEEP, promote |
| Team agreements (2022) | REVIEW — refresh if still valid, archive if not |
| Useful Links (2022) | REFRESH into "External Tools & Vendors" or archive |
| Team Contributions List (Jan 2023) | ARCHIVE |
| Welcome (separate page from homepage) | DELETE — duplicate |

Add: a "Who's Who" page with team roster, on-call rotation, and which sub-team owns what (Anaconda, etc.).

---

### 2. Architecture & RFCs
**For:** anyone designing or modifying a service.

| Existing page | Action |
|---|---|
| RFCs (52 children) | KEEP folder, **rebuild the index page** with status (Draft / Approved / Implemented / Superseded), owner, last reviewed |
| TPCA Mega Diagram | KEEP, move under here |
| TPCA High-Level Architecture | KEEP, move under here |
| System Architecture (2022) | REVIEW — likely merge into High-Level Architecture |
| Architecture proposal (2024) | ARCHIVE if superseded by RFCs |
| Backend Resources → Service Inventory | MOVE here as "Service Catalog" |

The **RFC index** is the most important deliverable in this section. Right now it's a folder with 52 unsorted documents. Should be one page with a table: number, title, status, owner, last reviewed, link.

---

### 3. How We Work (Guides & Runbooks)
**For:** day-to-day engineering tasks.

Rename "Guides and How-tos" → "How We Work" to signal it includes process docs, not just procedures.

| Existing page | Action |
|---|---|
| K8s — Helm, ArgoCD, AWS migration flow | KEEP |
| Release Procedure / Release Process | CONSOLIDATE — currently TWO pages |
| (Go) Code Guidelines | KEEP |
| CI/CD configuration | KEEP, refresh if stale |
| Code Reviews / Improving the Code Review Process | CONSOLIDATE |
| Backstage Service Catalog | KEEP if still used; if not, archive |
| 19 pages from 2022–2023 (Debezium, EFS, Postman, Cassandra tunnel...) | AUDIT EACH — most likely archive |
| Bruno workspaces | DEFER (per current plan) |
| **Grafana as Code** | ADD (page draft already exists) |
| Commiting | KEEP |
| Client Correlation ID | KEEP |
| Common go packages | KEEP |

This is the section that needs the heaviest audit. Current state: 38 children, ~half from 2022–2023 with no clarity on whether they're still accurate.

---

### 4. Operations (Postmortems, Health, Monitoring)
**For:** on-call, incident response, performance work.

| Existing page | Action |
|---|---|
| Postmortem (folder) | KEEP, **add a template + standard date format**. Today's dates are inconsistent: `28-12-2025`, `08-04-2025`, `2023-05-22` |
| HealthChecks | KEEP |
| Traffic Light Monitoring Definitions | KEEP |
| TP performance observation (PRODUCTION ONLY) | KEEP |
| Investigations (folder) | KEEP if active, archive otherwise |
| (Archive) Traffic Light Monitoring Conditions and Status | MOVE TO ARCHIVE |
| Load testing results (2022) | ARCHIVE |

The postmortem template is the single highest-leverage thing here. A short Markdown checklist (date, severity, summary, timeline, root cause, action items) — copy-paste shape so people stop reinventing the structure each time.

---

### 5. Roadmap & Quarterly
**For:** planning, retros, status visibility.

| Existing page | Action |
|---|---|
| Q1/Q2/Q3/Q4 quarterly pages | KEEP — strong cadence |
| Retrospectives (40 children) | KEEP — strong cadence |
| Things to do in 2026 | KEEP |
| 2025 - All Initiatives | KEEP, link from current quarter |
| Internal topics board | RENAME → "Active Topics" — or absorb into the quarterly page |
| Internal topics board [deprecated] | ARCHIVE |
| Technical Initiatives Backlog [draft] (2024) | ARCHIVE (superseded by quarterly pages) |
| Initiatives (2024) | ARCHIVE (duplicate) |
| Initiatives and Achievements (2024) | ARCHIVE (duplicate) |
| OKRs (no year, 2023) | ARCHIVE |
| OKRs Q1 2023 | ARCHIVE |
| ⌛ Technical Debt Inventory | KEEP — but rename to drop the hourglass and add owner+review-date |

You currently have **four** pages competing to be "the place we track initiatives." Pick one. Archive the others. The quarterly + tech debt inventory split is fine if everything else goes.

---

### 6. Principles & Practices
**For:** "how we approach things" — engineering culture, not procedures.

| Existing page | Action |
|---|---|
| TPCA AI Guidelines | KEEP |
| AI Coding Agent Setup Guidelines | KEEP |
| Code Reviews philosophy | MOVE here from Guides |
| (Future) Testing philosophy | ADD when the mockery debate resolves — that's exactly the kind of decision that belongs here |

This section is small but valuable. Don't dilute it by moving procedural how-tos in.

---

### 7. Team Changelog
**For:** "what changed this week / month."

Keep flat. Latest entry first. One line per change. Link to the relevant page if it deserves more detail.

This is the **operational fix for your Slack→Wiki gap**. Every time you ship something in Slack (Bruno, Grafana, soft-max scaling, AI reviewer prompt update), it should also become a one-liner in the changelog *the same day*. That removes the "I forgot to announce it" pattern entirely.

---

## What Goes To Archive

Move these to a single "Archive" parent (not in main nav, but searchable):

- Internal topics board [deprecated]
- (Archive) Traffic Light Monitoring Conditions and Status
- Internal Topics Archive
- Initiatives (Oct 2024)
- Initiatives and Achievements (Jan 2024)
- Technical Initiatives Backlog [draft]
- Help Center (Oct 2024, v4 — unclear purpose)
- Welcome (separate from homepage)
- OKRs (generic, no year)
- OKRs Q1 2023
- Team Contributions List
- Topics out of our scope (2023)
- Architecture proposal (2024, generic)
- Useful Links (2022) — *unless refreshed*
- Personal 1:1 sync docs that have ended up in the homepage tree — should live in personal/private space, not team navigation
- All 2022–2023 how-to pages whose content is no longer accurate (audit each — be ruthless)

**Don't delete.** Archive preserves institutional memory and Git-style searchability. But it gets the dead weight off the homepage.

---

## What I'm NOT proposing to change

- The RFC numbering convention — strong, working
- Quarterly page rhythm — strong, working
- Retrospective rhythm — strong, working
- The new Team Changelog — strong, just launched
- Principles & Practices as a category — strong, just established
- Onboarding & Access Requests — heavily used, leave alone
- Postmortem folder structure — keep it, just add a template
- Per-service pages (Avira, Webamon, CrowdStrike, etc.) under Category Feeds — these are organised correctly, leave them

---

## Migration order (suggested)

If we do this all at once it'll feel disruptive. Suggested phasing:

**Week 1 (this week):**
- Move any personal 1:1 sync docs out of the homepage tree (into private space)
- Archive the obvious dead pages (top-level OKRs, Team Contributions List, Initiatives duplicates, deprecated boards)
- Result: homepage drops from 27 → ~18 children. Already a big win.

**Week 2–3:**
- Create the 7 new top-level parent pages with intro paragraphs
- Move existing pages into the new homes (no content rewrite, just re-parent)
- Result: homepage shows the new 7 sections.

**Week 4:**
- Rebuild the RFC index page with status table
- Add the postmortem template
- Add owner + last-reviewed footer to every Tier-1 nav page

**Month 2 onwards:**
- Audit "How We Work" page-by-page
- Roll out per-page ownership labels across the rest of the space

---

## Risk: don't reorg in isolation

Three things that will sink this if done wrong:

1. **Don't restructure without team buy-in.** The team noticed the changelog gap and proposed the changelog themselves — they'll appreciate this *if asked*. Post the proposal in `#team-threat-protection` and let people push back before moving anything.
2. **Update the homepage redirects / set up moved-page banners.** Confluence handles re-parenting OK, but old bookmarks break silently.
3. **Don't promote yourself to sole IA owner.** Pair with at least one other senior teammate (Marcel, Mrinmoy?) so this doesn't become a Renan-shaped doc system.
