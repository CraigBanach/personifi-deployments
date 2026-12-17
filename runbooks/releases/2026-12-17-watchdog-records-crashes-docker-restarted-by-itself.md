# One-off release: Watchdog records crashes Docker restarted by itself

On 16 Dec the web ran out of memory twice and only a peer session noticed; crashes now reach To-do. Also clears the last backend tsc error.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source c0dfdda8a63645a30a63d7c23ee20ff642362196 (archive SHA-256 4932347da38a1de630813538f0bff15ffe42e87bb46d0f90f782ffbb4d12f4bd); commits since the live backend:

- c0dfdda8 feat(watchdog): record crashes Docker restarted by itself
- ae742043 chore(home-check): tsc baseline is now 0 errors
- fe349201 fix(types): clear the long-standing backend tsc error
- 71a3a256 docs: full suite green on rebased shadows head 90935369

## Exact-source validation

Home VM validation passed from 2026-12-17T02:24:55Z to 2026-12-17T02:47:05Z (22 min) with check plan proof=true, browser=full. Phases: install 57s, source 623s, backend-scripts 478s, proof-standard-a 491s, proof-standard-b 517s, proof-recovery 539s, local-stack 649s, proof-inventory 0s. Backend units: 5740 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261217T022410Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:06ed453689a9479cd4ecaedf955f3b4570ce246f6b84333bcad203a88278a5db
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:5f9c05f74251881a883c5d66c5e086af24a104176d1c3a6f3a5fe7e0c7bc639f (b62b7b77c493b7d6eda861e81668e1f2278b3e9b), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T02:49:18Z; live verification pending.

## Verified completion

At 2026-12-17T02:52:19Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:06ed453689a9479cd4ecaedf955f3b4570ce246f6b84333bcad203a88278a5db, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T02:52:36Z three consecutive uncached checks confirmed the exact backend and storefront identities.
