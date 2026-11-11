# OneTeam Cases: data model

Verified against OneTeam (`trackor.onevizion.com`) in October 2026. Re-check field names against a
fresh `/onevizion:sync` scheme (`.onevizion/cache/trackor.onevizion.com/scheme/fields/Cases.json`)
before relying on them.

## Trackor type
- Trackor type `Cases` (ttid 100091565).
- Look up by Case number with `TRACKOR_KEY=<number>`, or by the id in the Case URL with
  `TRACKOR_ID=<id>`. Case URLs look like
  `https://trackor.onevizion.com/form/ConfigAppForm.do?id=<TRACKOR_ID>&ttid=100091565`. Don't list `TRACKOR_ID` in `fields=` (the API returns 404 "Can't find config
  field"); it comes back anyway.

## Fields

The full list (160 fields, re-checked 2026-11-11) is in the synced scheme. These are the ones the
skills use:

| Field | Label / meaning |
|-------|---------|
| `TRACKOR_KEY` | Case ID, the number people quote. Only returned when listed in `fields`. |
| `C_TITLE` | Title. (There is no `C_SUBJECT`.) |
| `C_STATUS` | Status (e.g. New, Open) |
| `C_TYPE` | Type (e.g. DevOps Request, NOC Event) |
| `C_SEVERITY`, `C_URGENT` | Severity drop-down; Urgent checkbox (`"0"`/`"1"`) |
| `ACCOUNT`, `C_WEBSITE`, `C_ENVIRO` | Customer account, website, environment |
| `C_COMPONENT`, `C_ONEVIZION_PRODUCTS` | Component, product |
| `C_OWNER` | Tier 1 owner |
| `C_DEV_OWNER` | Tier 3 (development) owner |
| `C_OWNER_GROUP` | Owner group (e.g. DevOps, Customer Care) |
| `C_CREATED_AT`, `C_CREATED_BY`, `C_UPDATED_AT` | Created / updated |
| `C_RESOLVED_AT`, `C_CLOSED_AT`, `C_DUE_BY`, `C_AGE_DAYS` | Lifecycle dates, age in days |
| `C_FIRST_RESPONSE_VIOLATION`, `C_RESTORATION_VIOLATION`, `C_UPDATE_INTERVAL_VIOLATION` | SLA violation checkboxes |
| `C_NEW_PUBLIC_COMMENT_OV`, `C_NEW_PUBLIC_COMMENT_CUST` | When OneVizion / the customer last wrote publicly |
| `C_MONITORING_EVENT`, `C_RELATED_ISSUE`, `C_RELATED_CASE` | Linked records (returned as their key) |
| `C_DESCRIPTION_MEMO`, `C_PROBLEM` | Description, problem |
| `C_RESOLUTION` | Resolution |
| `C_AI_SUMMARY` | AI Summary (may be stale) |
| `C_ICC_LOG_WIKI` | Internal comment log (HTML, newest first). Mirrors the Case's chat; `C_ICC_LOG` is the old pre-wiki log. |
| `C_COMMENT_LOG_WIKI` | Public (customer-visible) comment log (HTML). `C_COMMENT` is the box for writing a new public comment. |

Selector fields come back as display text, e.g. `"jdoe (Jane Doe)"` for a user. `C_CREATED_BY` is a
text field and holds an email address instead. Checkboxes come back as `"0"` / `"1"`, numbers such
as `C_AGE_DAYS` as strings.

Child types `InternalCaseComments` and `CaseComments` exist, but filtering them by
`Cases.TRACKOR_ID=` returned HTTP 500. Read the wiki fields instead.

## Internal comments = the Case chat

With the onevizion plugin (v0.4.0+), use `ov_chat_read` / `ov_chat_post` instead of calling these
endpoints directly. `ov_chat_post` previews first and needs a confirm code.

- Find the chat: `GET /api/v3/chats?trackor_id=<TRACKOR_ID>`. The key is `chat_id` (not `id`).
- Post: `POST /api/v3/chats/<chat_id>/messages?text=<urlencoded>` with an empty
  `multipart/form-data` body. It posts as the token's user.
- Read back: `GET /api/v3/chats/<chat_id>/messages?per_page=2`.
- **WAF:** the text travels in the query string through the trackor WAF. Keep SQL keywords and `<`
  out of the message, or the request is blocked.
