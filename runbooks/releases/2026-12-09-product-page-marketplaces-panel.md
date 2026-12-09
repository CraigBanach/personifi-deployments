# One-off release: Product page Marketplaces panel

GitHub Actions is billing-blocked. ae6d4f35 adds a read-only Marketplaces panel to the product page (what each marketplace shows, changes being sent, failures) and clears stale comparison marks when a stock engine switches to the new core.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source ae6d4f35ac0c1cd9b0b72d2167e2e861d2b0a978 (archive SHA-256 f4621c7d46a035e70a63bd7d0a494c48213336b225988cd6688d6980ff07f639); commits since the live backend:

- ae6d4f35 feat: product page shows where it is listed and what each marketplace shows
- 26ced48d fix: clear open comparison differences when a stock engine switches to the new core

## Exact-source validation

Home VM validation passed from 2026-12-09T00:09:09Z to 2026-12-09T00:34:56Z (26 min) with check plan proof=true, browser=functional. Phases: install 59s, source 371s, local-stack 486s, backend-scripts 284s, proof-standard-a 274s, proof-standard-b 258s, proof-recovery 298s, proof-inventory 0s. Backend units: 5301 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261209T000827Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:71bda119b76dad834c386f5117fb762368b1943dd0db1272c0b5a5cd84d37560
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ca9206969cd8b24753811980a4430dced7d62ca83b33d4b82863e2858e3f2e4d (d2f74a29474fb58b092d92eea9f6c04e52e94c5c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T00:39:35Z; live verification pending.

## Verified completion

At 2026-12-09T00:42:02Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:71bda119b76dad834c386f5117fb762368b1943dd0db1272c0b5a5cd84d37560, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T00:42:31Z three consecutive uncached checks confirmed the exact backend and storefront identities.
