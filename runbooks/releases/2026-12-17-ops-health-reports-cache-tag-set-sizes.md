# One-off release: Ops health reports cache tag set sizes

Shows whether the 15-minute cache tag prune keeps the tag sets small; 16-22k members ran the web out of memory on 16 Dec.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 8878d48d60e129d91ea960dca4d7c9b42d996a86 (archive SHA-256 a32989537dfcd9bfeee15824320f5e7b8bf70efbac4335934657acb2b16aa5f8); commits since the live backend:

- 8878d48d feat(ops-health): report cache tag set sizes
- 62fb7c88 chore(home-check): HOME_CHECK_APP=storefront checks the storefront
- e452e400 docs: what heals itself when a release fails, and the cache tag prune

## Exact-source validation

Home VM validation passed from 2026-12-17T01:28:22Z to 2026-12-17T01:44:16Z (16 min) with check plan proof=true, browser=full. Phases: install 51s, source 269s, backend-scripts 459s, proof-standard-a 481s, proof-standard-b 513s, proof-recovery 536s, local-stack 634s, proof-inventory 0s. Backend units: 5738 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261217T012742Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:23055fe3041916e49815146cb21319adb2516e605ca1191a3d05bf1360b5f3b1
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:bfdc26a5ea583030f330d067d9f52343d2fa89fc76c0fad4a23c1261ac2eccd6 (9dcca7013cbca883a965c2a1d0cc43dfe1b115cc), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T01:46:07Z; live verification pending.

## Verified completion

At 2026-12-17T01:48:30Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:23055fe3041916e49815146cb21319adb2516e605ca1191a3d05bf1360b5f3b1, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T01:48:56Z three consecutive uncached checks confirmed the exact backend and storefront identities.
