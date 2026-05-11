# Tier 1 Doc Delegation — Sketch

> **Caveat:** Names below are based on patterns I observed in the last 2 months of Slack — engagement style, ownership signals, recent topic interest. You know these people far better. Adjust freely.

---

## Principle: write 2, pair 1, review 3

The maths of "don't make the author concentration problem worse":

- **You author solo: 1 doc** — the most opinionated one, where your taste is the value
- **You pair-author: 1 doc** — bigger scope, partner picks up volume, you contribute judgment
- **You review only: 4 docs** — named reviewer, but hands stay off the keyboard

---

## Suggested allocation

| # | Doc | Author | Your role | Why this person |
|---|---|---|---|---|
| 1 | **Postmortem template + IR playbook** | Oleksandr Demidov | Reviewer | He proposed the Team Changelog — he's already thinking at the team-process level. Templates are structural, his strength. |
| 2 | **PRR checklist** | Denis Kulygin | Reviewer + light mentor | Coaching opportunity. The Mockery thread showed he can write structured proposals. A mechanical doc with high visibility is the right shape for him to grow on — and it's a chance to repair the dynamic from that thread. |
| 3 | **Go handbook** (consolidate scattered pages) | Pair: you + Rafal Klusek | Co-author | Rafal already owns the Mockery wiki page and was thoughtful in that debate. Testing philosophy section is the natural seed; expand from there. Pairing here is the right move because the handbook needs both architectural opinion (you) and steady page-by-page authoring (him). |
| 4 | **SLO framework** | Mrinmoy Ghosal | Reviewer | He bridges product/tech context and asked publicly for the Backend Resources deadlink fix — he cares about doc quality. SLOs need someone who can translate "what matters to users" into commitments. |
| 5 | **Database & cache decision criteria** | **You (solo)** | Author | This is the one to keep. Your taste from the Mockery thread (consumer-defined interfaces, opinionated tradeoff thinking) is exactly what this page needs. Don't dilute it by pairing. |
| 6 | **Observability handbook** | TBD pair (likely Marcel + 1) | Reviewer | Defer until you've seen how the first 5 land. Marcel is overloaded; finding him a co-author matters. |

---

## How to actually hand off (the part that matters)

Your pattern, observed in Slack: you ship, then sometimes the doc happens. Same risk applies in reverse — if you delegate without scaffolding, you'll get a partial draft, redo it yourself, and re-concentrate authorship.

For each delegation:

1. **Hand them a 1-page skeleton.** Title, sections, one-line description per section, "open questions" placeholder. 30 minutes of your time saves them 3 hours of staring at a blank page and saves you from rewriting.

2. **Set ONE review checkpoint.** "Send me the draft by [date], I'll comment in the page within 48 hours, then you publish." Not three checkpoints. Not "ping me whenever." One.

3. **Comment, don't rewrite.** When you review, leave inline comments. Resist the urge to fix it yourself. If the doc is 70% right, ship it — Confluence has versions, you can always edit later.

4. **Announce the publish in #team-threat-protection — and credit them.** "@Oleksandr just wrote up our IR playbook + postmortem template. Take a look." This is the public credit that makes future delegation easy. If you skip this step, the next person you delegate to will assume the work disappears into your output.

---

## What not to do

- **Don't delegate doc #5 (Database decision).** That's the one where your judgment is the value-add. Pairing dilutes it; delegating loses it.
- **Don't pile two delegations on one person.** Spread them out.
- **Don't add Tier 2 docs to the plan yet.** Six in a year is already ambitious.
- **Don't accept "I'm too busy" without a counter-offer.** "Would [smaller scope] work? Or would [next month] be better?" The goal is making it possible, not extracting reluctant compliance.

---

## When we pick this back up

Bring:
- Whether the leads message landed and who agreed to co-own the structure work
- Phase 1 archive count: how many pages actually got moved/archived
- Whether anyone pushed back, and what they said
- Which (if any) of the doc delegations you tried to start

I'll have specific feedback based on those data points rather than more abstract advice.
