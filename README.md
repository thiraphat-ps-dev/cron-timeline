# Cron Timeline

Paste one cron expression or a whole crontab. See what each field means, when it really runs in the timezone you pick, and the traps that make cron jobs run at the wrong time, twice, or never.

**Live:** https://thiraphat-ps-dev.github.io/cron-timeline/

One HTML file. No build step, no dependencies, no network requests. Everything is computed in your browser with `Intl`.

## What it does

- **Explains each expression** in a sentence and field by field: what was written, what it means, and the values it expands to.
- **Next runs** (10 to 100) in any IANA timezone, with the UTC time next to each, starting now or from a date you pick.
- **A heat strip** of weekday by hour over the next four weeks, and a **timeline** of all schedules over 24 hours, 7 days or 30 days.
- **Compare two schedules:** every minute in the next 30 days in which both run, or how close they get.
- **Copy a Markdown summary** of everything on the page.
- **Reads what you paste:** crontab lines (the command becomes the label), `Label: expression`, GitHub Actions `- cron: '…'` with `timezone:`, Kubernetes `schedule:` with `timeZone:`, `CRON_TZ=` lines and prefixes. Comments and variables such as `MAILTO=` are skipped.

## Dialects

| Dialect | Fields | Notes |
|---|---|---|
| Linux cron (Vixie, cronie) | 5 + command | `@reboot` and the other macros, names, `7` for Sunday, `FRI-SUN`. Rejects `5/15` like cronie does. |
| GitHub Actions | 5 | UTC unless `timezone:`. No macros. Flags intervals under 5 minutes and minute 0. |
| Kubernetes CronJob | 5 | robfig/cron rules: `?` is `*`, `5/15` means `5-59/15`, `7` is rejected, `CRON_TZ=` in the schedule is rejected. |
| 6 fields with seconds | 6 | Spring, node-cron, robfig with seconds. |
| Quartz | 6 or 7 | `?`, `L`, `L-3`, `LW`, `15W`, `6L`, `6#3`, wrapping ranges, a year field. Days of the week are 1–7 with Sunday = 1. Run times are computed, not only explained. |

## Traps it points out

- Day-of-month **and** day-of-week both restricted means **OR**: `0 9 1-7 * MON` runs on days 1–7 *and* every Monday.
- Linux cron decides "restricted" from the first character, so `0 0 */2 * 1` is **AND** there, while Kubernetes (robfig/cron) treats `*/2` as restricted and uses **OR**. The same line runs on different days.
- `*/7` in minutes is not every 7 minutes: :56 is followed by :00. The same for `*/5` hours and day steps that restart each month.
- A step on a range starts at the range start (`10-50/15` is 10, 25, 40); `5/15` is read differently by different schedulers.
- `* 3 * * *` runs 60 times, not once.
- Schedules that never fire (`0 0 30 2 *`, the 31st of April, June, September and November) and rare ones (`0 0 29 2 *`).
- `0` and `7` for Sunday, and Quartz's Sunday = 1.
- `%` in a crontab command is a newline.
- Clock changes (DST), described next.

## Clock changes

Schedulers handle skipped and repeated hours differently, so the page models each one and marks the runs that are affected.

| | Skipped hour (clocks forward) | Repeated hour (clocks back) |
|---|---|---|
| Linux cron | A fixed-time job runs right after the change (`30 2 * * *` runs at 03:00). A job whose minute or hour field starts with `*` follows the new clock, so its runs in the gap are lost. | A fixed-time job runs once, the first time. A wildcard job runs in both copies of the hour. |
| cronie with `CRON_TZ=` | No special handling (cronie's source says jobs may be missed or run twice); modelled as skipped. | Modelled as twice. |
| GitHub Actions with `timezone:` | Moved to the next valid time, as GitHub documents. | Not documented; shown as twice and marked. |
| Kubernetes, 6-field, Quartz | The wall clock is matched as it happens: skipped. | Twice. |

The Linux cron rule follows `cron.c` in cronie (derived from Vixie cron): a forward jump of less than 3 hours runs the wildcard jobs for the new minute and the fixed-time jobs for each skipped minute; a backward jump runs only wildcard jobs until the clock catches up. Note that `30 */2 * * *` and `30 0-23/2 * * *` list the same times but behave differently on the night the clocks go forward.

Real cron uses the machine's timezone, which on servers is often UTC. Pick that zone here.

## How it was checked

There is no cron library behind this page. Its next-run algorithm (day by day, with offsets found through `Intl`) was compared with a separate brute-force evaluator, written with its own parser, that steps through every minute of a year and simulates each scheduler's clock-change rule. 86 expressions in five dialects across America/New_York, Europe/London, Australia/Sydney, Asia/Bangkok and UTC (374 expression and zone pairs, each over 365 days) gave identical run lists. Known answers from the crontab(5) man page and the Quartz CronTrigger documentation (`30 4 1,15 * 5`, `6L`, `6#3`, `1W`, `LW`, `1/5`) also match, and 17 invalid expressions are rejected.

What was not checked against the real programs: cronie, GitHub and Kubernetes were not run, so their clock-change behaviour comes from their source code and documentation. Quartz and Spring use Java calendars around clock changes and may differ from the model here. Quartz `nW` for a day the month does not have (for example `31W` in April) is assumed not to fire.

## License

MIT
