# Staff Coaching Workspace — Setup

This folder lets Claude Code pick up the staff-engineering coaching thread we started in claude.ai.

## One-time setup

```bash
# 1. Create the folder
mkdir -p ~/staff-coaching/docs && cd ~/staff-coaching

# 2. Move the markdown files into docs/
#    (download CLAUDE.md to root, the rest into docs/)

# 3. Connect MCPs (scoped to this folder only)
claude mcp add --transport sse atlassian https://mcp.atlassian.com/v1/sse --scope local
claude mcp add --transport http slack https://mcp.slack.com/mcp --scope local

# 4. Verify
claude mcp list
```

You'll be prompted to OAuth into Atlassian and Slack the first time.

## File layout

```
~/staff-coaching/
├── CLAUDE.md                          ← read on every session start
├── README.md                          ← this file
└── docs/
    ├── tpca-doc-health-plan.md        ← baseline metrics + review framework
    ├── tpca-proposed-structure.md     ← 27→7 reorg with migration map
    ├── tpca-technical-doc-gaps.md     ← what's technically missing
    ├── tier1-doc-delegation-sketch.md ← who writes what
    ├── grafana-as-code-page-draft.md  ← Confluence draft, has TODOs
    └── staff-engineer-audit.html      ← visual summary
```

## Starting a session

```bash
cd ~/staff-coaching
claude
```

Then either:

- **Catch up:** `What's the active plan and what should I focus on this week?`
- **Specific work:** `Help me execute Phase 1 — let's archive the dead pages.`
- **New analysis:** `Pull the last week of #team-threat-protection and check for the patterns in CLAUDE.md.`

## Maintenance

- After each session, update `CLAUDE.md` "Active plan" section if direction changed
- Add new docs into `docs/` as they're generated
- Don't commit to a public repo — this contains sensitive team detail

## When SSE retires (mid-2026)

The Atlassian SSE endpoint is being retired after June 30, 2026. Switch to the API-token method when that approaches — see https://docs.claude.com/en/docs/claude-code/mcp for the current recommended approach.
