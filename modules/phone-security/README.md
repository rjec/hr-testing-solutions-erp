# Phone Security Standard

Applies to every shop. Rules only. No numbers, keys, logins or locations of secrets go in this repo.

## Why
One shared carrier account means one stolen credential reaches every business.
Toll fraud (calls pumped to premium international numbers) can drain a balance in under an hour.

## The rules

| # | Rule | Why |
|---|------|-----|
| 1 | One carrier account per business (JM, LTS, RJEC each separate) | A break-in stays inside one shop |
| 2 | Each business owns its own numbers and its own bill | No shared blast radius, clean books |
| 3 | The account master token is never placed in any app | Master token = full control |
| 4 | Each app gets its own restricted API key, scoped to only what it does | A leaked key can't create keys, apps or change settings |
| 5 | Webhook checks use a per-app key or signing secret, not the master token | Rotating one app never breaks the others |
| 6 | Voice and SMS countries: home country only (US/Canada), high-risk off | Blocks international toll fraud |
| 7 | Daily spend trigger on every account: alert plus automatic suspend | Caps the damage of any break-in |
| 8 | Auto-recharge off, or a low ceiling | Fraud can't keep refilling itself |
| 9 | 2-step sign-in and SSO for every console login | Stops account takeover |
| 10 | No browser extensions or third-party dialers get carrier credentials | Common leak path |
| 11 | Audit log watched for new API keys, new apps, geo-permission changes, number re-pointing | Fingerprints of a takeover |

## Incident playbook (in order)

| Step | Action |
|---|---|
| 1 | Rotate the master token (delete old secondary, request new, promote) |
| 2 | Delete any API key, app or number change you did not make |
| 3 | Set voice/SMS countries back to home country only |
| 4 | Turn off auto-recharge |
| 5 | Reply on the carrier's fraud ticket online with the audit timeline and ask for a credit |
| 6 | Re-key only the apps that broke, one business at a time |

## Data flow

Caller -> business number (that business's own carrier account) -> that business's front end -> that business's tools.

Nothing crosses between businesses.
