# One-off release: To-do says when Brevo rejects the shop API key

Brevo disabled the key today (401); the audience check failed silently since ~10:00, newsletter sign-ups and checkout consent not reaching Brevo. Now an urgent To-do with the fix.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source b5016effd13e470a2f61afad4e250666f3c58e6d (archive SHA-256 2703f7ace54d34412a247fa23cc09023dc295db86cb36c9a44189374c1147465); commits since the live backend:

- b5016eff feat: To-do says when Brevo rejects the shop's API key

## Exact-source validation

Home VM validation passed from 2026-12-14T15:14:50Z to 2026-12-14T15:26:57Z (12 min) with check plan proof=true, browser=functional. Phases: install 49s, source 223s, proof-standard-a 391s, proof-standard-b 408s, backend-scripts 411s, proof-recovery 445s, local-stack 455s, proof-inventory 0s. Backend units: 5355 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T151410Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:2be45197e96eca96bc1e4ebc422fa4474798d74dc7e070401a222b63e0d78c1a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f7f64ad09d6647f9f5f1a9abc2eb294991a34934d7c0ebe09e82b05a1e97516d (a14b8024d287b744c223afaf9dc8c3b7e1a4d812), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T15:29:13Z; live verification pending.

## Verified completion

At 2026-12-14T15:32:15Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:2be45197e96eca96bc1e4ebc422fa4474798d74dc7e070401a222b63e0d78c1a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T15:32:31Z three consecutive uncached checks confirmed the exact backend and storefront identities.
