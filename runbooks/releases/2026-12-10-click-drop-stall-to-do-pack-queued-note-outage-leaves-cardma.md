# One-off release: Click & Drop: stall To-do, Pack queued note, outage leaves Cardmarket orders queued

The Click & Drop sync stalled unseen for weeks; an outage would strand Cardmarket orders in review

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source fd4ed54a6efcbf402fd14c991995945576a16232 (archive SHA-256 f9bbf725865a02c3d4aead20c3ad438805512b0f1fa4433b6eb29c6062a44389); commits since the live backend:

- fd4ed54a fix: Click & Drop outage leaves a Cardmarket order queued, not in review
- ecdbd1a3 docs: phase 6 inventory lists the old Cardmarket order code to remove
- 43b28f3e feat: Pack says when a packed order is not in Click & Drop yet
- 3e3e0bf4 feat: To-do flags packed orders the Click & Drop sync has not sent

## Exact-source validation

Home VM validation passed from 2026-12-09T23:39:24Z to 2026-12-10T00:05:43Z (26 min) with check plan proof=true, browser=functional. Phases: install 50s, source 396s, local-stack 502s, backend-scripts 285s, proof-standard-a 275s, proof-standard-b 262s, proof-recovery 307s, proof-inventory 0s. Backend units: 5400 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T233846Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:129cb8d6e6d35fa3392f035a06547fac3733d672e4d83a1e011cab61d8bbb7fb
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c64e95a7468f250fa12eef524b3e3d5b84b26d1eba0452eed280a19e0df3c995 (0643a7d115213727601ff088d58d11b0e98da037), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T00:10:30Z; live verification pending.

## Verified completion

At 2026-12-10T00:13:10Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:129cb8d6e6d35fa3392f035a06547fac3733d672e4d83a1e011cab61d8bbb7fb, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T00:13:48Z three consecutive uncached checks confirmed the exact backend and storefront identities.
