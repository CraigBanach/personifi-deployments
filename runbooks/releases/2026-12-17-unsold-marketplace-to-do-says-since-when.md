# One-off release: Unsold marketplace To-do says since when

CardNexus has had no order since it was connected on 2 Nov; the To-do said only no order in 30 days.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source b62b7b77c493b7d6eda861e81668e1f2278b3e9b (archive SHA-256 9266570f6606cfca023fa11ead30028af1317e5f5eb5f8f486ab6ebdf9536f27); commits since the live backend:

- b62b7b77 fix(todo): unsold marketplace item says since when, not just 30 days
- 26201a3d docs: removal branches rebased on 8878d48d; CardNexus gate needs a decision

## Exact-source validation

Home VM validation passed from 2026-12-17T02:04:43Z to 2026-12-17T02:20:01Z (15 min) with check plan proof=true, browser=functional. Phases: install 60s, source 289s, proof-standard-a 482s, backend-scripts 496s, proof-standard-b 508s, proof-recovery 535s, local-stack 567s, proof-inventory 0s. Backend units: 5739 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T020403Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:5f9c05f74251881a883c5d66c5e086af24a104176d1c3a6f3a5fe7e0c7bc639f
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:23055fe3041916e49815146cb21319adb2516e605ca1191a3d05bf1360b5f3b1 (8878d48d60e129d91ea960dca4d7c9b42d996a86), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T02:21:56Z; live verification pending.

## Verified completion

At 2026-12-17T02:23:30Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5f9c05f74251881a883c5d66c5e086af24a104176d1c3a6f3a5fe7e0c7bc639f, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T02:23:43Z three consecutive uncached checks confirmed the exact backend and storefront identities.
