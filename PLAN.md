# oneteam-claude plan

## Decisions (2026-11-11)

| # | Topic | Decision |
|---|-------|----------|
| D1 | Repo | Separate internal repo, not a second plugin inside onevizion-claude. onevizion-claude is generic and may become public; internal OneTeam knowledge must never enter its history. |
| D2 | Layering | This repo is skills and reference docs only: no MCP server, no API code, no token handling. Skills call onevizion-claude's generic tools. |
| D3 | Visibility | GitHub `internal` (every Onevizion org member can read and install). `devops` team has admin. |
| D4 | Scope | Named for OneTeam, not just Cases, so other OneTeam apps (Monitoring Events, PagerDuty path) can get skills later. |
| D5 | Writes | Internal Case comments: post only after the user confirms the exact text and Case. Public (customer-facing) comments: draft only. |

## Prerequisite: generic tools in onevizion-claude

Done in onevizion-claude v0.4.0 (2026-11-11, Onevizion/onevizion-claude#1) as `ov_trackors_read`,
`ov_chat_read` and `ov_chat_post`:

- [x] Read Trackor records by type with a field list and a filter (`GET /api/v3/trackor_types/<type>/trackors`).
- [x] Read a trackor's chat messages (`GET /api/v3/chats?trackor_id=…`, `GET /api/v3/chats/<id>/messages`).
- [x] Post a chat message, guarded: dry run, show the exact text, explicit confirmation
      (`POST /api/v3/chats/<chat_id>/messages`).

## Skill backlog (plugin `oneteam`)

- [x] `case` (v0.2.0) — read a Case by number or id and summarize: title, status, type, Tier1/Tier3 owners,
      description, and the internal thread (newest first).
- [ ] `case-comment` — post an internal comment to a Case (guarded; WAF-safe text, see reference).
- [ ] `my-cases` — open Cases owned by the user, as a triage list.
- [ ] `case-handoff` — history summary for handing a Case to someone else.
- [ ] `case-reply-draft` — draft a customer-facing reply. Draft only, never posted.

## Distribution

- Staff install with `/plugin marketplace add Onevizion/oneteam-claude`.
- `oneteam` declares `"dependencies": ["onevizion"]`; the marketplace lists `onevizion` with a
  `git-subdir` source pointing at `https://github.com/Onevizion/onevizion-claude.git` `plugins/onevizion` on `main`.
  Use the full HTTPS URL: the `owner/repo` shorthand clones over SSH, which fails for anyone without
  GitHub SSH keys (found 2026-11-11).
- [ ] **Blocker for staff outside DevOps:** onevizion-claude is private with only `devops` access, so
      their install can't fetch the dependency. Before rollout, give the staff who need it read
      access to onevizion-claude (or make it internal), and test an install as a non-DevOps user.
- Later option: publish to the org's claude.ai plugin catalog for people who aren't GitHub org members.
