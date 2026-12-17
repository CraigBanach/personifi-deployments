# One-off release: eBay plan: keep in-stock listings the ends runner cannot end

146 planned ends could not be carried out and renewed on top of the plan creations

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 41d686264711cad81ab5d3e43557fbc3be49c765 (archive SHA-256 0b4f9d28ed727dcc9f03a9030af8b446b7f6359b30d91451d58418459e8ee46c); commits since the live backend:

- 41d68626 test: eBay plan fixture gives Medusa's own listing its identity row
- 1000abb9 docs: record the eBay ends the runner cannot carry out
- 2a80a1e0 eBay plan: keep in-stock listings the ends runner cannot end
- 1b2f71a9 Revert "eBay ends: withdraw planned ends of listings the new core holds"
- f8d51887 eBay ends: withdraw planned ends of listings the new core holds

## Exact-source validation

Home VM validation passed from 2026-12-17T08:28:14Z to 2026-12-17T08:42:35Z (14 min) with check plan proof=true, browser=functional. Phases: install 51s, source 268s, proof-standard-a 456s, backend-scripts 474s, proof-standard-b 488s, proof-recovery 524s, local-stack 541s, proof-inventory 0s. Backend units: 5727 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T082735Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:07c6da138915544242f9df0d85881d739c2f1179193cbb349886727e83c5388a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c4d0b1e0a54fb6b61eb8563568972be7299ed3362b9c1091863ebcf1ea315cd8 (d811bd45947620fa0bdab88e47d27f5b94521ee8), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T08:44:32Z; live verification pending.

## Verified completion

At 2026-12-17T08:46:47Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:07c6da138915544242f9df0d85881d739c2f1179193cbb349886727e83c5388a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T08:47:20Z three consecutive uncached checks confirmed the exact backend and storefront identities.
