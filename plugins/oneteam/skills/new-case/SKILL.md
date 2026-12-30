---
name: new-case
description: Create one new OneTeam Case that has no Monitoring Event behind it — check that no Case exists for it yet, file it under the right customer, set the Tier 3 Owner and post the findings. Use when someone asks to open, make, create or log a Case for a problem, request or alert, e.g. "make a case for this", "open a case and log the findings", or a PagerDuty page that came straight from Datadog. If OneTeam has a Monitoring Event for it, use event-case instead. Shows the whole plan and asks before writing.
argument-hint: [what the Case is about] [website or customer]
allowed-tools: mcp__plugin_onevizion_onevizion__ov_status mcp__plugin_onevizion_onevizion__ov_trackors_read mcp__plugin_onevizion_onevizion__ov_chat_read
---

# Create a new OneTeam Case

This skill ends with one Case in OneTeam (`trackor.onevizion.com`), filed under the right customer,
with an owner and the findings in it.

Read [the Cases reference](../../reference/cases.md) first, mainly "Creating a Case". It says what
OneTeam does by itself when a Case is created and updated.

**The one mistake to avoid:** never create a Case without its customer account. OneTeam accepts it,
but refuses every later update, and doesn't subscribe the customer's account manager.

## 1. Check the connection

- Call `ov_status`. If `instance.host` is not `trackor.onevizion.com`, or no token is available, stop
  and tell the person to run `/onevizion:connect` with `https://trackor.onevizion.com`. Never ask for
  the API token in the chat.
- This needs `ov_trackors_create` (onevizion plugin v0.6.0 or later). If the tool is missing, ask the
  person to run `claude plugin marketplace update onevizion`, then
  `claude plugin update onevizion@onevizion`, and restart. Don't call the API another way.

## 2. Work out the customer and website (read only)

With a website, read it. It gives the customer:

```
trackor_type: "Website"
filters:      {"TRACKOR_KEY": "\"acme.onevizion.com\""}
fields:       TRACKOR_KEY, VQS_WEB_DEPL_TYPE, Accounts.TRACKOR_KEY
```

The double quotes inside the value ask for an exact match. Without them, part of a name matches too.

With only a customer name, look it up in `Accounts` without the quotes, and let the person pick if
there are several. Many customer names are part of a longer one. For something that is OneVizion's own,
with no customer affected, suggest the OneVizion account. If neither is known, ask.

Then read the account (`trackor_type: "Accounts"`, the exact key in double quotes, fields
`TRACKOR_KEY, ACCNT_ACCOUNT_MANAGER, ACCNT_DEFAULT_PROJECT_TASK`).

## 3. Look for an existing Case or Monitoring Event (read only)

Search with `ov_trackors_read`. Dates are US Eastern; start about two weeks back for Cases, and a few
hours before the problem for events. Read every page.

```
trackor_type: "Cases"
search:       equal(C_WEBSITE, "acme.onevizion.com") and not_equal(C_STATUS, "Closed") and not_equal(C_STATUS, "Resolved") and greater_or_equal(C_CREATED_AT, "2026-01-05T00:00:00")
fields:       TRACKOR_KEY, C_TITLE, C_STATUS, C_TYPE, C_CREATED_AT, C_DEV_OWNER

trackor_type: "Monitoring_Event"
search:       equal(Website.TRACKOR_KEY, "acme.onevizion.com") and greater_or_equal(MEVT_DATETIME, "2026-01-19T06:00:00")
fields:       TRACKOR_KEY, MEVT_TITLE, MEVT_DATETIME, MEVT_CASE_ID, MEVT_RESOLUTION
```

Without a website, search Cases with `equal(Accounts.TRACKOR_KEY, "<customer>")`, and skip the event
search unless this is an alert.

- **An open Case for the same problem:** offer to add the findings to it instead of creating another.
- **A Monitoring Event for the same problem:** use `/oneteam:event-case`. It creates the Case from the
  event, so the two stay linked.
- **Same website, different problem:** go on, but name these in the plan if they could be related.

## 4. Fill in the Case

| Field | Value |
|-------|-------|
| `C_TITLE` | Problem first, then where. It **locks** on creation. Leave out double quotes, because the duplicate search uses the title. |
| `C_TYPE` | An alert or outage: NOC Event. Work for DevOps: DevOps Request. For the others see the reference. |
| `C_SEVERITY` | Low, Medium, High or Critical, by the definitions in the reference. Judge the effect on users, not how loud the alarm was. |
| `C_WEBSITE` | The website, if there is one |
| `C_DESCRIPTION_MEMO` | What was seen, when (with the time zone), and the effect. Plain text. |

- Write the title and description as if the customer will read them. Causes, server names, plans and
  open guesses go in the internal findings (step 8).
- Never put a password, key or token in either.
- Leave out `C_STATUS`, `C_OWNER`, `C_OWNER_GROUP` and `C_CREATED_*`; OneTeam sets them. Leave out
  `C_ENVIRO` too when there is a website, because OneTeam copies it from the website.
- Ask only about what you can't work out, in one message.

## 5. Show the plan and get a yes

Write the findings before asking. Then show, in one message:

- every field with its value, and the exact description;
- the customer the Case goes under, and its account manager, who should be **subscribed when it is created**;
- the Project Task. It is the account's default unless the person names another, so say when its name
  shows billable work. If the account has no default, ask for one now, because the next update can fail;
- who becomes Tier 3 Owner. They are subscribed too;
- the exact text of the findings (step 8). Posting notifies the Case's subscribers;
- existing Cases that could be related, from step 3.

**A Critical Case reaches further.** Setting the Tier 3 Owner moves it to Open and runs the step that
sends an SMS to responsible people. With no Monitoring Event behind the Case, who gets that SMS has not
been tested. If it is also a NOC Event, OneTeam adds the customer's primary and secondary contacts to
the Case. Say this in the plan, and suggest High if Critical isn't clearly right.

Wait for a clear yes. One yes covers steps 6 to 8 as shown. Ask again if anything turns out different:
another customer, another owner, changed text, or a duplicate in the preview.

The write tools are left out of `allowed-tools` on purpose, so Claude Code can still ask for permission.
Every write below is two calls to the same tool: first without `confirm_code` for a preview, then
with it. Compare the preview with what was approved. If it doesn't match, stop and ask.

## 6. Create the Case

`ov_trackors_create`:

```
trackor_type:     "Cases"
fields:           {"C_TITLE": …, "C_TYPE": …, "C_SEVERITY": …, "C_WEBSITE": …, "C_DESCRIPTION_MEMO": …}
parents:          [{"trackor_type": "Accounts", "key": "<customer>"}]
duplicate_search: equal(C_TITLE, "<the title>") and greater_or_equal(C_CREATED_AT, "<two weeks ago>")
expect_after:     {"C_STATUS": "New", "C_OWNER_GROUP": "*"}
```

The date keeps old Cases for a recurring alarm out of the duplicate search.

Only if the person named a Project Task other than the default, add it as a second parent
(`"trackor_type": "Project_Task"`, its exact `TRACKOR_KEY`).

What the answer means:

- **`created`:** go on.
- **`created_with_differences`:** the Case **exists**. Never create it again. If the customer is
  missing, stop, give the person the link, and ask them to set the account in OneTeam; the tools here
  can't add it afterwards. For another field, tell the person what differs and ask.
- **`unknown`:** the Case may exist. Look at `new_matches`, or search for the title again after a
  minute. Never repeat the call to find out.

## 7. Set the Tier 3 Owner

`ov_trackors_update` on `Cases`, with the new `TRACKOR_ID`:

```
fields:       {"C_DEV_OWNER": "<login>"}
expect_after: {"Project_Task.TRACKOR_KEY": "*"}
```

Do this before posting, because OneTeam can refuse posts to a Case without a Tier 3 Owner. This first
update also makes OneTeam fill in the Project Task. "Unable to set default Project Task" means the
customer or its default Project Task is missing.

If the person wants no owner yet, skip this step. Say that the Project Task stays empty until someone
updates the Case. Try the post only if they still want it.

## 8. Post the findings

Use `ov_chat_post` with the Case's `TRACKOR_ID`. This is the internal thread, not visible to the
customer. Limit 3000 characters; the text travels in the URL, so avoid `<` and SQL-like wording. Use
the parts that apply:

```
ANALYSIS
What happened: <what was seen, when, with time zone>
Cause: <the cause, and the evidence for it; or "not known yet" and what was ruled out>
Impact: <what was affected and for how long; what was not>

SOLUTION
Now: <what was done, or what is planned and when>
To stop it happening again: <the fix, its ticket, and whether it is done or only planned>
```

State only what was checked, and mark guesses as guesses. Don't call a planned fix done. API posts
can't @mention anyone. With nothing to report beyond the description, skip this step.

## 9. Check and report

Read the Case again (`TRACKOR_KEY, C_STATUS, C_ENVIRO, C_OWNER, C_DEV_OWNER, C_SUBSCRIBERS,
Accounts.TRACKOR_KEY, Project_Task.TRACKOR_KEY`). Report the Case number with a link
(`https://trackor.onevizion.com/form/ConfigAppForm.do?id=<TRACKOR_ID>&ttid=100091565`), the customer,
owners, status and Project Task, whether the account manager is among the subscribers, whether the
findings were posted, and anything that failed.

Leave the Case open unless the person asks. Resolving it also needs `C_PROBLEM` and `C_RESOLUTION`,
except for Requests and Questions.

Don't copy Case content into files, commits or other systems unless the person asks.
