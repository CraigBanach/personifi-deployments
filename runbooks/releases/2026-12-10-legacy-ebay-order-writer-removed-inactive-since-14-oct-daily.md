# One-off release: Legacy eBay order writer removed (inactive since 14 Oct); daily summary says what goes live next

Phase 6 prep; owner summary parity with Today

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source e24b8cc250bcad113d8d07b069e6d50957c46718 (archive SHA-256 e28a0d6de636109641d4a2b28abc0857b8765e9a8e87effcd0c59082d7f58934); commits since the live backend:

- e24b8cc2 feat: the owner's daily summary says what goes live next
- c34a8311 chore: remove the legacy eBay order writer, inactive since 14 Oct
- 78f2e49c docs: phase 6 inventory of the old eBay order code

## Exact-source validation

Home VM validation passed from 2026-12-10T03:51:35Z to 2026-12-10T04:18:49Z (27 min) with check plan proof=true, browser=functional. Phases: install 54s, source 420s, local-stack 529s, backend-scripts 294s, proof-standard-a 278s, proof-standard-b 269s, proof-recovery 314s, proof-inventory 1s. Backend units: 5321 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 630 passed exactly once (262 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261210T035052Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:6152d02f5f546f7a92999d2f43a83c1df7e96af7bdf40ce3243b64f667f679b9
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:9481fafc4883508f6a71d1cdfa6b6d380d54c21f2c9f30f87a2a6f982c88ee27 (9e6b8b64821200b580af5767e214930106035254), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-10T04:24:16Z; live verification pending.

## Verified completion

At 2026-12-10T04:27:26Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:6152d02f5f546f7a92999d2f43a83c1df7e96af7bdf40ce3243b64f667f679b9, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-10T04:28:08Z three consecutive uncached checks confirmed the exact backend and storefront identities.
