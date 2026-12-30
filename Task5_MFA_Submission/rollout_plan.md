# Four-week rollout plan

## Week 1 — IT and Finance pilot
- Enrol IT and Finance first, using security keys. Confirm each person has a working primary key and sealed spare held under access control.
- Test VPN, Finance System, Admin Portal, password reset and lost-key recovery.
- Entry: inventory and owners confirmed; support staff trained; backup access tested.
- Stop: any privileged user cannot complete sign-in, recovery bypass is requested, or a security key can be enrolled without strong identity checks.

## Week 2 — Head office and call centre
- Enrol head-office and call-centre users in small groups; passkeys for smartphone users, security keys for people without phones.
- Keep help desk cover during shift changes and early/late working hours.
- Stop if more than 5% of pilot users cannot sign in after guided setup, or unresolved tickets exceed the staffed help-desk capacity.

## Week 3 — Depot and counter staff
- Visit depots and train each shift, including night and early-morning shifts. Provide security keys for no-phone and shared-computer users.
- Run a staffed 06:00 sign-in test at each depot before enforcement.
- Stop if any depot has no working second-step option, shared workstation sign-out fails, or a critical roster/booking workflow is unavailable.

## Week 4 — Wider enforcement and review
- Enforce MFA for all human accounts only after each wave passes its checks. Monitor sign-in failures, lockouts and help-desk volume daily.
- Keep an emergency access procedure, but alert on every use and review it immediately.

## Stop and rollback rules
Pause the next wave if there is a confirmed false block of a critical worker, a factor-enrolment/recovery weakness, service outage, or help desk demand above capacity for two consecutive shifts. Roll back by disabling enforcement for the affected wave only, not by removing MFA for privileged accounts; use supervised temporary access approved by the security lead, time-limited and logged. Fix the cause, retest, then resume.

## Monday 06:00 readiness
Do not enforce on a depot until the night shift has enrolled and tested a usable key/passkey. A worker who has not enrolled or whose factor is lost may be unable to sign in. Detect this within ten minutes using the live sign-in failure dashboard and a staffed help-desk queue; contact the depot supervisor and use the approved supervised recovery route. Never create a permanent exception.
