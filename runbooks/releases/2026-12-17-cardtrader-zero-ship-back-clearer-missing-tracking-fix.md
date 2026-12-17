# One-off release: CardTrader Zero ship-back: clearer missing-tracking fix

Sunday is the first new-core Zero batch; the ship-back refusal now says the fix and a test proves the tracking rule

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 0eb8bb366580aacb59889dd34a81d290d68fda3f (archive SHA-256 fedbc8ad61c120cdd38b57db32a274ed8735c2056bf127cb10c4f6972f60cbff); commits since the live backend:

- 0eb8bb36 CardTrader Zero ship-back: test the tracking rule and say how to fix a missing code
- 12acd0ee test: the multichannel proof imports and requires only modules that exist
- 918296f9 docs: CardNexus removal passes the multichannel proof
- 4eecf117 docs: shadows and planner removal pass the multichannel proof
- 0ceaf71f docs: CardTrader removal passes the multichannel proof; prove every branch first
- 7a8e3452 test: the multichannel proof spec has no describe with hooks and no tests
- 496cfaed chore: home-proof.sh runs Validate's multichannel proof for any local commit
- 6603f147 docs: scope the attachment layer removal (dormant since 13 Dec)
- 94cf446f docs: Cardmarket orders and shipping removal branches are already on main
- d1410373 docs: CardTrader orders removal suite green on e6f5c7e0
- cf4fd43c docs: watchdog crash detection in the release runbook
- 51660d90 test(watchdog): crash_check test with a stubbed docker

## Exact-source validation

Home VM validation passed from 2026-12-17T06:10:15Z to 2026-12-17T06:26:39Z (16 min) with check plan proof=true, browser=full. Phases: install 50s, source 282s, backend-scripts 472s, proof-standard-a 491s, proof-standard-b 517s, proof-recovery 546s, local-stack 651s, proof-inventory 0s. Backend units: 5745 passed, 0 failed. Browser results: stateful 38, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261217T060936Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:de54f2bd4bc9f06d5f09aa6ebd395e5c5e7363c659af52568b12f82e50c49ea1
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:06ed453689a9479cd4ecaedf955f3b4570ce246f6b84333bcad203a88278a5db (c0dfdda8a63645a30a63d7c23ee20ff642362196), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T06:28:36Z; live verification pending.

## Verified completion

At 2026-12-17T06:31:20Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:de54f2bd4bc9f06d5f09aa6ebd395e5c5e7363c659af52568b12f82e50c49ea1, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T06:31:54Z three consecutive uncached checks confirmed the exact backend and storefront identities.
