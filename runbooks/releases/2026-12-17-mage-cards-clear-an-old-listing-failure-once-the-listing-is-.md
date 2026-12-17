# One-off release: Mage Cards: clear an old listing failure once the listing is right

Requested by the Mage Cards session

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source cc87abcfa52ffbd5bb45a7107d0cc4a57bd40fbb (archive SHA-256 67c90300e16ca3fc1af09d413755e96b8809b7864ef8c4e5ae4425c2885dac31); commits since the live backend:

- cc87abcf Mage Cards: clear an old listing failure once the listing is right

## Exact-source validation

Home VM validation passed from 2026-12-17T12:16:32Z to 2026-12-17T12:29:06Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 240s, proof-standard-a 385s, backend-scripts 412s, proof-standard-b 414s, proof-recovery 451s, local-stack 461s, proof-inventory 1s. Backend units: 5737 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T121550Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:c93c5deaeb5c4357f3780340f4674db2b9a5931d6824c8fe928747cd82e20891
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:231ebfec300f5833a34728c931499b3213be5cf5a1ba600d3d13ecffdccf3a8f (c7a62da55733f71c17dff3bd474f3e314b8f0681), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T12:31:20Z; live verification pending.

## Verified completion

At 2026-12-17T12:33:36Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c93c5deaeb5c4357f3780340f4674db2b9a5931d6824c8fe928747cd82e20891, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T12:34:09Z three consecutive uncached checks confirmed the exact backend and storefront identities.
