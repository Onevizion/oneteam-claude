# oneteam-claude

Internal Claude Code plugin + marketplace for OneTeam (`trackor.onevizion.com`). Design, decisions
and the skill backlog are in [PLAN.md](PLAN.md). Keep PLAN.md current when a decision changes.

## Layering rule
- **Platform API code goes in onevizion-claude** (`~/GitHub/Onevizion/onevizion-claude`), never here.
  If a skill needs an API call that onevizion-claude can't make yet, add a generic tool there.
- **OneTeam knowledge goes here:** trackor type and field names, Case workflow, internal process,
  tenant-specific gotchas. None of it may be copied into onevizion-claude, which may become public.

## Layout
- Marketplace: `.claude-plugin/marketplace.json`. Plugin: `plugins/oneteam/`.
- Skills: `plugins/oneteam/skills/<name>/SKILL.md`. Reference docs the skills load:
  `plugins/oneteam/reference/`.
- Bump `version` in `plugins/oneteam/.claude-plugin/plugin.json` with every change to the plugin.
- Check the result with `claude plugin validate .`.

## Rules
- API tokens never appear in skills, docs, tool output or commits. Auth is onevizion-claude's job.
- Never commit real Case content (customer names, descriptions, comments) as examples or fixtures.
  Use made-up examples.
- Writes to OneTeam (posting comments, changing fields) need the user's explicit confirmation of
  the exact text and target Case before the call. Customer-facing (public) comments are drafted
  only; a person posts them.
