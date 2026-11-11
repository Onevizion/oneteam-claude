# OneTeam Cases: data model

Verified against OneTeam (`trackor.onevizion.com`) in October 2026. Re-check field names against a
fresh `/onevizion:sync` scheme (`.onevizion/cache/trackor.onevizion.com/scheme/fields/Cases.json`)
before relying on them.

## Trackor type
- Trackor type `Cases` (ttid 100091565).
- Look up by Case number with `TRACKOR_KEY=<number>`, or by the id in the Case URL with
  `TRACKOR_ID=<id>`. Don't list `TRACKOR_ID` in `fields=` (the API returns 404 "Can't find config
  field"); it comes back anyway.

## Fields

| Field | Meaning |
|-------|---------|
| `C_TITLE` | Title. (There is no `C_SUBJECT`.) |
| `C_STATUS` | Status |
| `C_TYPE` | Case type |
| `C_DESCRIPTION_MEMO` | Description |
| `C_OWNER` | Tier 1 owner |
| `C_DEV_OWNER` | Tier 3 (development) owner |
| `C_RESOLUTION` | Resolution |
| `C_ICC_LOG_WIKI` | Internal comment thread (HTML, newest first). Mirrors the Case's chat. |
| `C_COMMENT_LOG_WIKI` | Public (customer-visible) comment log (HTML) |

Child types `InternalCaseComments` and `CaseComments` exist, but filtering them by
`Cases.TRACKOR_ID=` returned HTTP 500. Read the wiki fields instead.

## Internal comments = the Case chat
- Find the chat: `GET /api/v3/chats?trackor_id=<TRACKOR_ID>`. The key is `chat_id` (not `id`).
- Post: `POST /api/v3/chats/<chat_id>/messages?text=<urlencoded>` with an empty
  `multipart/form-data` body. It posts as the token's user.
- Read back: `GET /api/v3/chats/<chat_id>/messages?per_page=2`.
- **WAF:** the text travels in the query string through the trackor WAF. Keep SQL keywords and `<`
  out of the message, or the request is blocked.
