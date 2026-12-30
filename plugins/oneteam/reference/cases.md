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

## Creating a Case

From the rules on `Cases`, read in December 2026. `/oneteam:new-case` follows this.

**Required:** `C_TITLE`, `C_TYPE`, `C_SEVERITY`, `C_DESCRIPTION_MEMO`, and the customer as an `Accounts`
**parent**. The API doesn't enforce the parent, but without it every later update fails with "Unable
to set default Project Task".

**Types in use:** Event, NOC Event, Config Event, DevOps Request, Change Request, Feature Request,
Question, Onboarding/Offboarding. The full list is in the synced scheme.

**Severity**, from the field's own help text:

| Severity | When |
|----------|------|
| Critical | The application is down for all or most users, with no workaround |
| High | Major functionality is unavailable |
| Medium | A minor function doesn't work correctly; not time critical |
| Low | Cosmetic issues, how-to questions, change, feature and DevOps requests |

**What OneTeam does on creation** (rules 100091413, 100098542, 100100302):
- Sets Status New, Created By and Created At, and locks the title.
- Subscribes the creator and the customer's **account manager**. The second needs the `Accounts` parent
  in the create call itself; linking the customer later doesn't do it.
- Sets Owner Group: DevOps for a DevOps Request, otherwise Customer Care.
- For a Critical NOC Event, adds the customer's primary and secondary contacts to Subscribers (Contacts).
- Turns a title containing "source code request" into an urgent DevOps Request and subscribes more people.
- Can start a time record for a creator who has the Automatic Time Tracking role.

**What it does on the first update** (rule 100091433):
- Sets the Project Task from the account's `ACCNT_DEFAULT_PROJECT_TASK`, or else from a General Support
  task on an active maintenance project. It fails if it finds neither.
- Copies Environment and version from the Website, replacing what was typed.

**Tier 3 Owner:** a Critical NOC Event refuses updates and chat posts without one (rules 100096222 and
100096242). That is all the rules say, but a post was once refused on a Case that is Medium today, and
why is not known. So set the owner before posting on any Case.

**Not yet tried** (as of 2026-12-29): the `Accounts` parent in the create call. It is in the API spec, but
the one Case created by API so far was linked afterwards. Check the
customer and `C_SUBSCRIBERS` on the first real run, then replace this note. A `Project_Task` parent has only
been previewed. Nor has setting the owner on a Critical Case with no Monitoring Event. That moves the Case to
Open and runs the SMS step (rule 100096302), whatever its type.

**Name matching:** a plain key filter also matches part of a key, so "Acme" finds "Acme West". Put the
value in double quotes for an exact match.

## Internal comments = the Case chat

With the onevizion plugin (v0.4.0+), use `ov_chat_read` / `ov_chat_post` instead of calling these
endpoints directly. `ov_chat_post` previews first and needs a confirm code.

- Find the chat: `GET /api/v3/chats?trackor_id=<TRACKOR_ID>`. The key is `chat_id` (not `id`).
- Post: `POST /api/v3/chats/<chat_id>/messages?text=<urlencoded>` with an empty
  `multipart/form-data` body. It posts as the token's user.
- Read back: `GET /api/v3/chats/<chat_id>/messages?per_page=2`.
- **WAF:** the text travels in the query string through the trackor WAF. Keep SQL keywords and `<`
  out of the message, or the request is blocked.
