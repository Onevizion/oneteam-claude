# OneTeam Monitoring Events: data model and Case rules

Verified against OneTeam (`trackor.onevizion.com`) in December 2026: field list from the synced
scheme, behaviour from the rules and the `MONITORING` DB package. Re-check with a fresh
`/onevizion:sync` (`scheme/fields/Monitoring_Event.json`, `components/rules/`,
`components/db_packages/MONITORING/`) before relying on it. IDs in examples are made up.

## Trackor type
- Trackor type `Monitoring_Event` (ttid 100094147).
- `TRACKOR_KEY` is the Monitoring Event ID, 7 digits with leading zeros (`"0123456"`). The `id` in a
  form link is the `TRACKOR_ID`.
- One alarm gives one event. It is updated when the alarm clears, not created again. An alarm that
  goes off, clears and goes off again can give two events with the same alarm key.

## Fields

| Field | Label / meaning |
|-------|---------|
| `MEVT_TITLE`, `MEVT_MESSAGE` | Title; message log with the alarm text, one block per state change |
| `MEVT_ALARM_KEY` | `<region>/<alarm kind>/<name>`, e.g. `us-east-1/alb-unhealthy/acme`. Empty for events that don't come from CloudWatch. The best field for grouping. |
| `MEVT_SEVERITY` | CRITICAL, High, Medium, Low |
| `MEVT_DATETIME` | First Event. **US Eastern**, though the alarm text inside the message uses UTC. |
| `MEVT_LAST_EVENT_DATETIME`, `MEVT_CLEARED_EVENT_DATETIME` | Last update; when it cleared (empty = still open) |
| `MEVT_EVENT_TYPE` | False Alarm, Excused, Scheduled, Unscheduled, Investigate, Investigated/Resolved. No rule fires on it (Automations are not in the sync, so they are unchecked). Events for sites with monitoring turned off (mostly dev and test) are created as Scheduled. |
| `MEVT_RESOLUTION` | No Action, Case Needed, Cleared Manually, Cleared On Its Own |
| `MEVT_CASE_ID` | The linked Case (selector; the value is the Case ID, `TRACKOR_KEY` of `Cases`) |
| `MEVT_ACCOUNT_NAME`, `MEVT_SERVICE`, `MEVT_EVENT_SOURCE` | Customer, service (e.g. Website), source (e.g. AWS CloudWatch) |

## What happens when you set a field

- **`MEVT_RESOLUTION` = Case Needed, no Case ID yet** (rule 100096282): creates a **new Case**, puts it
  in `MEVT_CASE_ID` and locks both fields. Doing this on several events makes one Case for each.
- **`MEVT_CASE_ID` set, Resolution empty** (rule 100097542): relates the event to that Case, sets
  Resolution to Case Needed and locks both fields. No new Case. The rule hides its own errors, so
  check that Resolution really became Case Needed.
- **`MEVT_CASE_ID` set, Resolution already filled:** that rule does nothing. The Case ID is stored, but
  the relation is not made.
- Changing Resolution on an event that was sent to PagerDuty (`MEVT_PAGERDUTY_CALLBACKID` filled) can send
  PagerDuty a resolve. This is an Automation, not a rule.

The new Case is built from the event it was created from (`MONITORING.CreateEventCase`):
- Title `[<service>] <event title>`, description from the event message, `C_WEBSITE` from the event's
  website, and case contact and project task from the event's **customer account**. So the choice of
  event decides which customer the Case is filed under.
- Type NOC Event, severity Critical for a CRITICAL event and Medium otherwise, Tier 1 owner set
  automatically, Tier 3 empty, `C_MONITORING_EVENT` (Primary Monitoring Event) pointing back.
- The DevOps subscribers are added and "on created" notifications go out.

**Tier 3 Owner (`C_DEV_OWNER`)** takes a login such as `jdoe`. Until it is set, posts to the chat of a
Critical NOC Event Case are refused ("Please assign Tier 3 Owner"), so always set it first. Setting it
on a New, Critical Case moves the Case to Open and **sends an SMS** to the event's responsible people
saying who is working on it.

## Finding events

The plain filters take no date range. Use `search` on `ov_trackors_read` (onevizion v0.5.0+):

```
greater_or_equal(MEVT_DATETIME, "2026-01-04T14:55:00") and less_or_equal(MEVT_DATETIME, "2026-01-04T15:30:00")
```
