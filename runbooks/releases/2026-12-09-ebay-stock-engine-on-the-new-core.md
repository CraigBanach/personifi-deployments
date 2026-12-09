# One-off release: eBay stock engine on the new core

GitHub Actions is billing-blocked. d2f74a29 adds the new core's eBay stock engine (quantities and prices, bulk pushes, rolling checks, raises wait for current order intake) behind the Channels stock switch, off until the owner switches it, and stops old stock-sync alerts for switched connections.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source d2f74a29474fb58b092d92eea9f6c04e52e94c5c (archive SHA-256 4d9ac062dd3969c89e9813be508734aa718ee87bc8c6627665328d98e4e7a531); commits since the live backend:

- d2f74a29 fix: old stock-sync alerts skip connections on the new stock engine
- 77eae81a feat: eBay stock engine on the new core, behind the Channels stock switch

## Exact-source validation

Home VM validation passed from 2026-12-08T23:20:30Z to 2026-12-08T23:46:15Z (26 min) with check plan proof=true, browser=functional. Phases: install 51s, source 376s, local-stack 479s, backend-scripts 281s, proof-standard-a 274s, proof-standard-b 257s, proof-recovery 302s, proof-inventory 0s. Backend units: 5297 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 637 passed exactly once (269 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261208T231950Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ca9206969cd8b24753811980a4430dced7d62ca83b33d4b82863e2858e3f2e4d
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:4c5cb4d936f8989aaeb02f12047bcc008465c2092ca6a7758c5eed222fa05154 (a454a54c3893d4e7371c64d21ce7762108f7c40d), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520 (010dafda1d57a3b29700578c48d6744e76f37860). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-09T00:05:35Z; live verification pending.

## Verified completion

At 2026-12-09T00:07:55Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ca9206969cd8b24753811980a4430dced7d62ca83b33d4b82863e2858e3f2e4d, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:0b395a15e1725bca42eb004ae74fdaa7a41ebeee2848c203cc07377ba18d1520; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-09T00:08:29Z three consecutive uncached checks confirmed the exact backend and storefront identities.
