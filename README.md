# oneteam-claude

Internal Claude Code plugins for **OneTeam** (`trackor.onevizion.com`), OneVizion's own instance of
the OneVizion platform. The first area is the **Case** system: reading, summarizing and commenting
on support Cases.

This repo is **internal**. It holds knowledge about how OneVizion runs OneTeam (field names,
processes, workarounds) that must never ship to customers.

## How it fits with onevizion-claude

| Repo | Scope | Audience |
|------|-------|----------|
| [Onevizion/onevizion-claude](https://github.com/Onevizion/onevizion-claude) | Generic: connects Claude to **any** OneVizion instance (token, sync, platform API tools) | May become public; customers |
| **Onevizion/oneteam-claude** (this repo) | OneTeam-specific skills and reference docs; no API code, no token handling | OneVizion staff only |

The skills here do their work through onevizion-claude's generic tools. Platform API code (for
example "read a Trackor record" or "post a chat message") belongs in onevizion-claude, because it
works on every instance. Knowledge of what the OneTeam Case fields mean belongs here.

## Install

`oneteam` needs the generic `onevizion` plugin, installed from its own marketplace
(Onevizion/onevizion-claude). Add both marketplaces, then install `oneteam`; its dependency on
`onevizion@onevizion` installs that plugin too if you don't have it yet.

```bash
claude plugin marketplace add Onevizion/onevizion-claude
claude plugin install onevizion@onevizion
claude plugin marketplace add Onevizion/oneteam-claude
claude plugin install oneteam@oneteam
```

Both repos are internal: any Onevizion GitHub org member can install, signed in to GitHub with git
credentials (`gh auth login` is enough). Each person uses their own OneTeam API token.

Then connect to OneTeam with `/onevizion:connect` (URL `https://trackor.onevizion.com`).
Follow Instructions in [Onevizion/onevizion-claude](https://github.com/Onevizion/onevizion-claude#set-up-a-project)

**Already have `onevizion@oneteam`?** Versions of this marketplace before oneteam 0.3.0 listed
their own copy of onevizion. Keep only one copy: install `onevizion@onevizion`, then
`/plugin uninstall onevizion@oneteam`. Two copies start two identical MCP servers.

## Skills

| Skill | What it does |
|-------|--------------|
| `/oneteam:case <number>` | Reads a Case and summarizes it: status, owners, problem, where it stands, key timeline, public thread, SLA flags. Read-only. Also triggers on "what's going on with case 194107". |
| `/oneteam:event-case <event>` | Groups related Monitoring Events under one Case: creates the Case from one event, links the rest, sets Event Type to Investigate, posts the analysis and solution. Shows the plan and asks before writing. |
| `/oneteam:new-case [what it is about]` | Creates one Case that has no Monitoring Event behind it: checks for an existing Case first, files it under the right customer, sets the Tier 3 Owner, posts the findings. Shows the plan and asks before writing. |

Needs onevizion plugin v0.4.0 or later (v0.5.0 for `event-case`, v0.6.0 for `new-case`), connected to `https://trackor.onevizion.com`. More Case
skills are planned in [PLAN.md](PLAN.md).
