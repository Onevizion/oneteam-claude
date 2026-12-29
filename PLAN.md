# oneteam-claude plan

## Decisions (2026-11-11)

| # | Topic | Decision |
|---|-------|----------|
| D1 | Repo | Separate internal repo, not a second plugin inside onevizion-claude. onevizion-claude is generic and may become public; internal OneTeam knowledge must never enter its history. |
| D2 | Layering | This repo is skills and reference docs only: no MCP server, no API code, no token handling. Skills call onevizion-claude's generic tools. |
| D3 | Visibility | GitHub `internal` (every Onevizion org member can read and install). `devops` team has admin. |
| D4 | Scope | Named for OneTeam, not just Cases, so other OneTeam apps (Monitoring Events, PagerDuty path) can get skills later. |
| D5 | Writes | Internal Case comments: post only after the user confirms the exact text and Case. Public (customer-facing) comments: draft only. Field changes (2026-12-27, `event-case`; 2026-12-29, `new-case`): one approval of the full plan (records, values, text) covers its steps; anything that differs is asked again. |
| D6 | Dependency | Depend on `onevizion@onevizion` from its own marketplace; never re-list onevizion here. See Distribution. |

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
- [x] `event-case` (v0.4.0) — one Case for a group of related Monitoring Events: create it from one event, link the
      rest, set Event Type to Investigate, post analysis and solution. Asks before writing. Needs onevizion v0.5.0
      (`search`, `ov_trackors_update`).
- [x] `new-case` (v0.5.0) — create one Case with no Monitoring Event behind it, under the right customer, with a
      Tier 3 Owner and the findings. Asks before writing. Needs onevizion v0.6.0 (`ov_trackors_create`).
- [ ] First real `new-case` run: check that the customer is linked and the account manager subscribed, then
      update "Not yet tried" in `reference/cases.md`.
- [ ] `case-comment` — post an internal comment to a Case (guarded; WAF-safe text, see reference).
- [ ] `my-cases` — open Cases owned by the user, as a triage list.
- [ ] `case-handoff` — history summary for handing a Case to someone else.
- [ ] `case-reply-draft` — draft a customer-facing reply. Draft only, never posted.

## Distribution

- Staff add two marketplaces, `Onevizion/onevizion-claude` (name `onevizion`) and
  `Onevizion/oneteam-claude` (name `oneteam`), then install `oneteam@oneteam`.
- D6 (2026-11-11): `oneteam` declares `"dependencies": ["onevizion@onevizion"]`, and this marketplace
  sets `allowCrossMarketplaceDependenciesOn: ["onevizion"]`. onevizion is the general-purpose plugin
  for any OneVizion system and is installed from its own marketplace. Re-listing it here (as oneteam
  0.1.0–0.2.0 did, via `git-subdir`) created a second `onevizion@oneteam` copy that clashed with
  `onevizion@onevizion`.
- [x] onevizion-claude made `internal` on 2026-11-11 (was private, `devops` only), so every org
      member can fetch the dependency. Both repos are now internal.
- [ ] Test a full install as a non-DevOps org member before announcing it.
- Later option: publish to the org's claude.ai plugin catalog for people who aren't GitHub org members.
