---
name: event-case
description: Group related OneTeam Monitoring Events under one Case — create the Case from one event, put its Case ID on all the others, set their Event Type to Investigate, and post the analysis and solution to the Case. Use when many alarms had one cause (e.g. "create a case for these ALB alarms", "link these monitoring events to one case"), or when someone gives a Monitoring Event and asks for a Case. Shows every change and asks before writing.
argument-hint: <monitoring event ID or link> [what the related events have in common]
allowed-tools: mcp__plugin_onevizion_onevizion__ov_status mcp__plugin_onevizion_onevizion__ov_trackors_read mcp__plugin_onevizion_onevizion__ov_chat_read
---

# One Case for a group of Monitoring Events

One cause often sets off many alarms, and OneTeam (`trackor.onevizion.com`) records each as its own
Monitoring Event. This skill ends with one Case, every related event linked to it, and the analysis
in the Case.

Read [the Monitoring Events reference](../../reference/monitoring-events.md) first. The order of the
writes below depends on the rules it describes. [The Cases reference](../../reference/cases.md) covers
the Case fields.

**The one mistake to avoid:** never set `MEVT_RESOLUTION` to Case Needed on more than one event.
Each one would create its own Case. The other events get `MEVT_CASE_ID` only, and OneTeam fills in
their Resolution.

## 1. Check the connection

- Call `ov_status`. If `instance.host` is not `trackor.onevizion.com`, or no token is available, stop
  and tell the person to run `/onevizion:connect` with `https://trackor.onevizion.com`. Never ask for
  the API token in the chat.
- This needs `ov_trackors_update` (onevizion plugin v0.5.0 or later). If the tool is missing, ask the
  person to run `claude plugin marketplace update onevizion`, then
  `claude plugin update onevizion@onevizion`, and restart. Don't call the API another way.

## 2. Find the related events (read only)

Start from the event the person gave. An ID such as `0123456` is the `TRACKOR_KEY` filter (keep the
leading zeros). For a link, `id` is the `TRACKOR_ID` filter; `ttid` must be `100094147`.

Then read everything around it with `ov_trackors_read`, `trackor_type: "Monitoring_Event"`,
`per_page: 500`, and `search` with a time window (US Eastern) wide enough to cover the first and last
alarm. Fields:

```
TRACKOR_KEY, MEVT_TITLE, MEVT_ALARM_KEY, MEVT_SEVERITY, MEVT_DATETIME, MEVT_CLEARED_EVENT_DATETIME,
MEVT_EVENT_TYPE, MEVT_RESOLUTION, MEVT_CASE_ID, MEVT_ACCOUNT_NAME, MEVT_SERVICE
```

Read every page. Sort the events into three lists:

- **Related:** the same cause explains it. Alarm kind and time are the first test, not proof. For
  each group, know why it belongs (for example, its servers restarted in that window).
- **Left out:** in the window but with a different or unknown cause. Always name these to the person.
- **Already handled:** related, but `MEVT_CASE_ID` or `MEVT_RESOLUTION` is filled. Leave these alone.
  If one already has a Case for this same incident, offer to use that Case and skip step 5.

## 3. Pick the event that creates the Case

Use the one the person named. Otherwise suggest one. The Case takes its title, website and customer
account from this event, so say which customer that would be. Prefer a CRITICAL event for a site that
was really affected.

## 4. Show the plan and get a yes

Write the analysis before asking. Then show, in one message:

- the event that creates the Case, and the customer the Case will be filed under;
- the related events: how many, with their IDs and names, and those left out, with the reason;
- the changes: Case Needed on the first event, the Case ID on the rest, Event Type Investigate on all;
- how many events have a different Event Type now (e.g. Scheduled) that will be replaced;
- that PagerDuty may get a resolve for each event it was told about;
- who becomes Tier 3 Owner, and that this **sends an SMS** if the Case is Critical;
- the exact text for the Case (step 8).

Wait for a clear yes. One yes covers steps 5 to 8 as shown. Ask again if anything turns out different:
another event list, another owner, changed text.

The write tools are left out of `allowed-tools` on purpose, so Claude Code can still ask for permission.
Every write below is two calls to the same tool: first without `confirm_code` for a preview, then
with it. Compare the preview with what was approved. If it doesn't match, stop and ask.

## 5. Create the Case from the first event

`ov_trackors_update`, `trackor_type: "Monitoring_Event"`, the first event's `TRACKOR_ID`:

```
fields:       {"MEVT_RESOLUTION": "Case Needed", "MEVT_EVENT_TYPE": "Investigate"}
expect_after: {"MEVT_CASE_ID": "*"}
```

The preview must show Resolution and Case ID empty. Take the Case ID from the values read back, then
read that Case (`trackor_type: "Cases"`, filter `TRACKOR_KEY`) and check that `C_MONITORING_EVENT` is
this event. If the call stops or times out, read the event before trying again: the Case may exist.

## 6. Link the other events

Do **one** event first and check it. Then do the rest in batches of about 25, so a call that gets cut
off leaves little to sort out:

```
fields:       {"MEVT_CASE_ID": "<Case ID>", "MEVT_EVENT_TYPE": "Investigate"}
expect_after: {"MEVT_RESOLUTION": "Case Needed"}
```

Never put `MEVT_RESOLUTION` in `fields` here. If the run stops, tell the person which events are done
and which are not, and find out why before going on. For the remaining events, run a new preview
without the finished ones.

## 7. Set the Tier 3 Owner

Case chat posts are refused until this is set. If the Case has none, use `ov_trackors_update` on
`Cases` with `fields: {"C_DEV_OWNER": "<login>"}`. Use only the person approved in step 4.

## 8. Post the analysis and solution

Use `ov_chat_post` with the Case's `TRACKOR_ID`. This is the internal thread, not visible to the
customer. Limit 3000 characters; the text travels in the URL, so avoid `<` and SQL-like wording. If it
is longer, post Analysis and Solution as two messages. Use this shape:

```
ANALYSIS
What happened: <alarms, count, time window with time zone>
Cause: <the cause, and the evidence for it>
Impact: <what was really down and for how long; what was not affected>
Recovery: <when and how it cleared>

SOLUTION
Now: <nothing needed, or what was done>
To stop it happening again: <the fix, its ticket, and whether it is done or only planned>

Monitoring Events: <count>, <first ID> to <last ID>
```

State only what was checked, and mark guesses as guesses. Don't call a planned fix done. API posts
can't @mention anyone.

Leave the Case open unless the person asks. Resolving it also needs `C_PROBLEM` and `C_RESOLUTION`.

## 9. Check and report

Search the same time window again and count: every related event should have this Case ID, Resolution
Case Needed and Event Type Investigate. Report the Case with a link
(`https://trackor.onevizion.com/form/ConfigAppForm.do?id=<TRACKOR_ID>&ttid=100091565`), how many
events were linked, which were left out, and anything that failed.

Don't copy event or Case content into files, commits or other systems unless the person asks.
