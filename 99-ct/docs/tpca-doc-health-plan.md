# TPCA Documentation Health — Plan & Review Framework

**Owner:** Renan Hillesheim  
**Baseline date:** 2026-05-08  
**Review cadence:** 15 min weekly, 45 min monthly

---

## Baseline Snapshot (2026-05-08)

| Metric | Value | Target by Aug 2026 |
|---|---|---|
| Total pages | 399 | n/a |
| Modified in last 30 days | 24 (6%) | 15%+ |
| Not touched in 1+ year | 263 (65%) | < 40% |
| Not touched in 2+ years | 128 (32%) | < 20% |
| Pages still at v1 (never edited) | 49 (12%) | < 5% |
| Top-level homepage children | 27 | 8–10 |
| Unique page authors | 28 | 35+ |
| Top-2 author share | 44% | < 30% |

These are your numbers. The targets are conservative — you don't need to delete 100 pages, you need to archive aggressively, curate the top of the tree, and shift doc creation away from being a 2-person activity.

---

## The Three Real Problems

### 1. Top-level navigation is incoherent
The homepage has 27 children, mixing live infra (Team Changelog, Onboarding), aspirational dead (Initiatives, Help Center, Technical Initiatives Backlog [draft]), personal (Renan/Mrinmoy Sync), and ancient (Useful Links 2022, OKRs 2023). A new joiner can't tell what's authoritative.

### 2. Index pages never get curated
RFCs parent: last edit July 2024, but RFC0049 was added May 6, 2026. Postmortem parent: Feb 2022. Backend Resources: Mrinmoy publicly asked for deadlink fixes on May 7 with no taker. Indexes that don't track their children become misleading — worse than missing.

### 3. The Slack→Wiki pipeline is broken
Renan's last 2 months of Slack-driven initiatives (Bruno workspaces, Grafana-as-code, soft-max scaling, AI reviewer rollout, `/proto/health` consolidation) produced 1 wiki page. The team asked for a "team changelog" specifically because they noticed this. The changelog is necessary but not sufficient — initiatives still need their own pages.

---

## Q2/Q3 Backlog — Prioritized

### Tier 1: Do this month (May)
| # | Action | Owner | Why now |
|---|---|---|---|
| 1 | Archive: `Internal topics board [deprecated]`, `(Archive) Traffic Light Monitoring`, `Internal Topics Archive`, `OKRs` (2023 generic), `Useful Links` (2022) — move out of homepage tree | Renan | Stops new joiners from landing on dead pages |
| 2 | Move `Renan/Mrinmoy Sync` out of homepage tree into a personal/private parent | Renan | A 1:1 doc shouldn't be top-level nav |
| 3 | Fix the Backend Resources deadlinks Mrinmoy raised May 7 | Delegate (offer to a junior — coaching opportunity) | Public ask, public follow-through |
| 4 | Add page for Bruno workspaces — short, just where it lives, who owns it, how to add to it | Renan | Backfill an existing initiative |
| 5 | Add page for Grafana-as-code — link to the repo, link to CONTRIBUTING.md, "what changed when" | Renan | Same |
| 6 | Postmortem template + standard date format. Pin to top of Postmortem parent | Pair with someone | Inconsistent date formats today (`28-12-2025`, `08-04-2025`, `2023-05-22`) |

### Tier 2: Do this quarter (June–July)
| # | Action | Owner |
|---|---|---|
| 7 | RFC index page rebuild: status (Draft/Approved/Implemented/Superseded), owner, last reviewed date | Renan + RFC owners |
| 8 | Top-level cleanup: collapse 27 children → 8–10. Suggested: Welcome, Onboarding, RFCs, Guides & How-Tos, Principles & Practices, Postmortems, Team Changelog, Initiatives. Everything else moves under one of these or archives | Renan |
| 9 | Page-ownership label on every Tier-1 nav page. Format: `Owner: @name · Reviewed: YYYY-MM` | Renan to template, team to fill in |
| 10 | Migrate the "AI Coding Agent Setup Guidelines" + "TPCA AI Guidelines" + future skills docs into a coherent sub-tree under Principles & Practices | Renan |
| 11 | Audit Guides and How-Tos: 38 children, many from 2022–2023. Mark each as Current / Reference / Archive | Delegate to 2 teammates as a paired task |

### Tier 3: Do over the year
- Encourage every initiative to have an owning page before announcing it. Make this part of how you (as staff engineer) accept work as "done."
- Drive author diversity — when someone proposes something in Slack, ask them to put it in a page first. (This was the right move on the mockery thread, just with a softer opening.)

---

## Weekly Review (15 min, every Monday)

Run this with me — paste in or share screen. I'll surface what to look at, you decide what to do.

**The five questions:**
1. **Pages touched this week** — anything you authored or edited? Did you announce it in Slack?
2. **Orphan signals** — any new top-level pages, any pages with no parent label, any pages tagged "draft/WIP/temp"?
3. **Slack→Wiki gap** — what did you ship in Slack this week that needs a page next week?
4. **Ownership debt** — any page touched this week that still has no listed owner?
5. **One archive candidate** — pick at least one stale page and either refresh it, archive it, or assign it.

**Output format:** 3 lines. *Done this week / Carry to next week / Archive candidate decided.*

---

## Monthly Review (45 min, last working day of month)

Re-run the baseline metrics from the top of this doc. Plot the trend over time:

| Month | <30d edits | 1y+ stale | v1 pages | Top-level children | Unique authors |
|---|---|---|---|---|---|
| 2026-05 (baseline) | 24 | 263 | 49 | 27 | 28 |
| 2026-06 | | | | | |
| 2026-07 | | | | | |

**The five monthly checks:**
1. **Did the staleness number drop?** If not, you're adding pages without curating.
2. **Did author diversity grow?** New names creating pages, or still the top 2?
3. **What did the team ask for repeatedly in Slack that needs a doc?** (Search for "where is", "do we have a doc on", "how do I", "who owns")
4. **One Tier-1 backlog item closed?** Move it to "Done", with a link.
5. **One coaching loop:** did anyone reach out to ask about a page you authored? If yes, the doc isn't self-serve enough.

---

## Personal coaching threads carried forward

(From earlier sessions, kept here so this doesn't drift apart from the wider feedback.)

- **Show, don't just tell.** When you screenshot evidence, say what it proves. Don't make people guess.
- **Match your own bar.** Respond to other people's proposals with the care you'd want on your AI reviewer MR.
- **Cut the sarcasm.** PHP/Symfony jab, IBM jab, the "trolll" emoji — they cost more than they earn.
- **Pair every ship with a one-line broadcast** in Slack — *and* a wiki page. The wiki page is the part you keep skipping.
- **Acknowledge what's real in junior proposals before disagreeing on the solution.** Denis found real bugs. Naming that costs you nothing.

---

## Next session

Bring the latest "Modified in last 30 days" number. We'll either celebrate or diagnose why it didn't move.
