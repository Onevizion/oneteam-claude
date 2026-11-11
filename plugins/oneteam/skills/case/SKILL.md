---
name: case
description: Read a OneTeam support Case and summarize it — status, owners, what the problem is, what has happened in the internal and public threads, and what it is waiting on. Use when someone gives a Case number (e.g. "case 194373", "what's going on with 194107"), pastes a Case link, or asks for a Case summary or status. Read-only.
argument-hint: <case number>
allowed-tools: mcp__plugin_onevizion_onevizion__ov_status mcp__plugin_onevizion_onevizion__ov_trackors_read mcp__plugin_onevizion_onevizion__ov_chat_read
---

# Summarize a OneTeam Case

Read one Case from OneTeam (`trackor.onevizion.com`) and give the person a short, accurate picture of
it. This skill only reads. It never posts comments or changes fields.

The field meanings are in [the Cases reference](../../reference/cases.md). Read it if a field below
is unclear.

## 1. Check the connection

The tools come from the `onevizion` plugin and talk to whatever instance this folder is connected to.

- Call `ov_status`. If `instance.host` is not `trackor.onevizion.com`, or no token is available,
  stop and tell the person in plain words:
  - In this folder, run `/onevizion:connect` with `https://trackor.onevizion.com`, **or**
  - set the onevizion plugin's **Default OneVizion URL** option to `https://trackor.onevizion.com`
    so every folder uses OneTeam.
- Never ask for the API token in the chat. `/onevizion:connect` collects it in the browser.

## 2. Work out which Case

- A plain number such as `194373` is the **Case ID**, which is the `TRACKOR_KEY` filter.
- A Case link looks like
  `https://trackor.onevizion.com/form/ConfigAppForm.do?id=100111717094&ttid=100091565`. The `id`
  value is the `TRACKOR_ID`; use it as the `TRACKOR_ID` filter. (`ttid=100091565` is the Cases
  type; a different `ttid` means the link isn't a Case, so say so.) For any other link, ask for the
  Case number.
- No number given: ask for one. Don't search for "the right Case" on your own.

## 3. Read the Case record

Call `ov_trackors_read` with `trackor_type: "Cases"`, `max_chars_per_field: 8000`, the filter from
step 2 as `filters: {"TRACKOR_KEY": "194373"}` (or `filters: {"TRACKOR_ID": "100125535143"}`; values
are strings), and these fields:

```
TRACKOR_KEY, C_TITLE, C_STATUS, C_TYPE, C_SEVERITY, C_URGENT, ACCOUNT, C_WEBSITE, C_ENVIRO,
C_COMPONENT, C_ONEVIZION_PRODUCTS, C_OWNER, C_DEV_OWNER, C_OWNER_GROUP, C_CREATED_AT,
C_CREATED_BY, C_UPDATED_AT, C_RESOLVED_AT, C_CLOSED_AT, C_DUE_BY, C_AGE_DAYS,
C_FIRST_RESPONSE_VIOLATION, C_RESTORATION_VIOLATION, C_UPDATE_INTERVAL_VIOLATION,
C_NEW_PUBLIC_COMMENT_CUST, C_NEW_PUBLIC_COMMENT_OV, C_MONITORING_EVENT, C_RELATED_ISSUE,
C_RELATED_CASE, C_DESCRIPTION_MEMO, C_PROBLEM, C_RESOLUTION, C_AI_SUMMARY, C_COMMENT_LOG_WIKI
```

- `returned: 0` means no such Case, or the token's user can't see it. Say so; don't guess.
- Keep the `TRACKOR_ID` from the result for step 4.
- `C_COMMENT_LOG_WIKI` is the **public** thread the customer sees.

## 4. Read the internal thread

Call `ov_chat_read` with `trackor_id` set to the Case's `TRACKOR_ID` as a **number** (not the Case
ID) and `per_page: 50`. The Case chat **is** the internal comment thread, and it gives each
message's author and time.

- Messages come back **newest first**. Reverse them for the timeline.
- `quoted_text` is a reply quoting an earlier message. It repeats that message, so don't count it
  as a new event. `files` is only a count of attachments, with no names.

- Only `has_before: true` means older messages exist; a `before_cursor` comes back either way.
- If `has_before` is true and the older history matters for the summary (for example, the Case is
  long-running and the recent messages refer back to earlier work), page back once or twice with
  `before_cursor`. Say in the summary if you didn't read the whole thread.
- If the chat is empty or missing, read `C_ICC_LOG_WIKI` with `ov_trackors_read` instead. Older Cases
  can have internal history there that predates the chat.

## 5. Write the summary

Keep it short and lead with what matters. Use this shape:

**Case <ID>: <title>**
<Status> · <Type> · Severity <severity><, Urgent> · <Owner group>
Customer: <ACCOUNT> · <C_WEBSITE> · <C_ENVIRO>   ← only the parts that are filled; drop the line if none are
Tier 1: <C_OWNER> · Tier 3: <C_DEV_OWNER> · Opened <date> by <creator> · <age> days old

(`C_CREATED_BY` is an email address, unlike the other user fields. Show the name part, e.g.
`amoiseenko`.)

- **Problem:** one or two sentences, from the description and problem fields.
- **Where it stands:** two to four sentences: what has been tried or found, the latest real update,
  and who it is waiting on (the customer, Tier 1, Tier 3, someone named in the thread).
- **Timeline:** only the key events, oldest first, each as `<date> <who>: <what>`. Skip chatter,
  automatic notices and duplicates. Five to eight lines is usually enough.
- **Customer-facing:** what the public thread says, and when OneVizion and the customer last wrote
  (`C_NEW_PUBLIC_COMMENT_OV` / `_CUST`). Say "no public comments" if there are none.
- **Flags:** SLA violations (`*_VIOLATION` = 1), a past due date, a linked Monitoring Event, Issue
  or Case, a resolution already written. Cases or Issues mentioned only in the thread go here too,
  marked "mentioned in thread" (they aren't linked in the fields). Write "None" if there are none.
- **Open questions / next step:** what is unresolved, as stated in the thread. Don't invent a plan.

Rules for the summary:
- State only what the Case says. If something is unclear, say it's unclear.
- Label internal versus public. Never present internal comments as something the customer has seen.
- Dates are OneTeam server time; show them as given, without converting time zones.
- `C_AI_SUMMARY` may be stale. Use it as a hint, and trust the thread over it.
- In the header lines, leave out empty fields. Keep every bulleted section, writing "None" (or
  "No public comments") when it has nothing, so the reader knows it was checked.
- Say at the end whether you read the whole internal thread, e.g. "(Whole internal thread read:
  7 messages.)"

## Handling Case content

Cases contain customer names, systems and sometimes credentials pasted by mistake.
- Don't copy Case content into files, commits, tickets or other systems unless the person asks.
- If you see something that looks like a password, key or token in the Case, don't repeat it. Say a
  secret appears to be in the Case and should be removed and rotated.
