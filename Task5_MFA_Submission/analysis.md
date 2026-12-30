# Task 5: Multi-Factor Sign-In Policy and Rollout

## Dataset summary
The supplied sign-ins file contains **10,362 sign-in records**. Counts by method, app and country are in `sign_in_counts.csv`.

## Country and travel check
The log contains 651 `Other` country events from 40 accounts with no matching trip in `travel.csv`. These are listed in `unmatched_foreign_signins.csv` and should be blocked under rule 4 and investigated. The Nepal events for GCL172 (16–20 Nov) and Singapore events for GCL166 (23–27 Nov) match the travel list and are not treated as unexplained travel.

## Exceptions
- `svc-scanner` has an old-mail-protocol exception ending 20 November 2026. The end date is the last allowed day; after that it is expired.
- `GCL088` has an old-phone exception ending 31 October 2026; it is expired for the period in the sign-in data.
- Service accounts `svc-backup`, `svc-sms`, and `svc-scanner` must be checked against their listed source addresses and modern protocol requirement.
- `emergency-admin` is always allowed by the draft but must alert every time; its ownership, monitoring and break-glass controls need a named security-lead decision.

## Normal staff wrongly blocked?
The 20-row manual sample contains a deliberately selected attack burst, foreign-country rows and routine activity. A full false-positive count requires replaying all 10,362 rows with the complete time-window state; this certificate-level submission does not claim a four-week replay. The rollout therefore includes a pilot and explicit stop rules before enforcement.

## Files
- `policy_chart_and_assumptions.md` — decision chart and assumptions
- `sign_in_counts.csv` — counts by method, app and country
- `unmatched_foreign_signins.csv` — 40 unexplained accounts
- `night_of_24_november.md` — attack analysis
- `second_step_plan.csv` — second step by group
- `20_manual_decisions.csv` — sample policy decisions
- `staff_guide.pdf` — one-page staff guide
- `rollout_plan.md` and `help_desk_script.md` — rollout and recovery
