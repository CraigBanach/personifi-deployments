# One-off release: eBay budget To-do; revenue refuses new-core orders; email names ready switches

Warn before eBay budget lapses; switch readiness in the morning email

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 45c992ca9265f5cf108d7312b6536d8126925793 (archive SHA-256 038acd8e71f9818a3d6edc9daa69d1ddb7a447bdc09f0310457b67881b67007c); commits since the live backend:

- 45c992ca feat: morning email names switches ready to turn on
- 93c24544 fix: revenue recording refuses new-core marketplace orders by name
- 6833ce84 feat: To-do asks for the next eBay listing budget before this one ends

## Exact-source validation

Home VM validation passed from 2026-12-10T08:44:31Z to 2026-12-10T09:10:38Z (26 min) with check plan proof=true, browser=functional. Phases: install 52s, source 389s, local-stack 496s, backend-scripts 288s, proof-standard-a 270s, proof-standard-b 262s, proof-recovery 304s, proof-inventory 0s. Backend units: 5340 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T084352Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f8bfabe1c4f841be56f0f1838c4d130f1e97eda00e374a86949491d16052350f
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:8e6795ba1f8d98749daafd12ed8d1c58cc823812a9da2c310d2c7106c720b79b (f2aad359164e636893b2f656ba699a3e8f874eb9), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T09:15:15Z; live verification pending.

## Verified completion

At 2026-12-10T09:18:55Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f8bfabe1c4f841be56f0f1838c4d130f1e97eda00e374a86949491d16052350f, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T09:19:34Z three consecutive uncached checks confirmed the exact backend and storefront identities.
