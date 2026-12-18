# One-off release: eBay alert fix, update retry, To-do For Claude lane, no daily summary email

Owner 17 Dec: email only urgent; self-repair; For Claude lane

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source d6a59227ec3d56b35c88eb859f3db20197b03108 (archive SHA-256 ea19f8299b466c52fa405a57e5939e785b678f906a79bb82f51d09d8f0b7530e); commits since the live backend:

- d6a59227 Stop the daily operations summary email
- 7d970455 To-do: a For Claude lane beside the owner's items
- b9b121d2 eBay: retry a photo or price update its own guard stopped
- d33d77d3 eBay alerts: a live listing is never a refused creation

## Exact-source validation

Home VM validation passed from 2026-12-18T11:59:16Z to 2026-12-18T12:13:53Z (15 min) with check plan proof=true, browser=functional. Phases: install 53s, source 268s, proof-standard-a 462s, backend-scripts 471s, proof-standard-b 493s, proof-recovery 526s, local-stack 556s, proof-inventory 0s. Backend units: 5694 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261218T115828Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:d3a557b254f38ab6768a05965d4b9b14551503b43c5159bcf92501650c024171
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:364a4343e81f7df259f276ab64a268a9499feb3b7f20f5ae68b59f9553c1184e (27c1980695e07753e32e180eb51450af01a7d8d6), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56 (4bd323fa9b34398b2e4735343d8bfeb8a68e4560). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-18T12:16:01Z; live verification pending.

## Verified completion

At 2026-12-18T12:18:08Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:d3a557b254f38ab6768a05965d4b9b14551503b43c5159bcf92501650c024171, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:18f6e3e768cf3edf56c5cb045d49df958ee5e89b298c470c09ea2bb0e1be6d56; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-18T12:18:49Z three consecutive uncached checks confirmed the exact backend and storefront identities.
