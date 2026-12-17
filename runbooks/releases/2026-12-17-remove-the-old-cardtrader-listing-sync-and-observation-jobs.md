# One-off release: Remove the old CardTrader listing sync and observation jobs

Both are dead on the new engine; the observation spent CardTrader request quota every 10 minutes on events nothing reads

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source 82ebf982583830aa021decc89eabe77afdf8b1cb (archive SHA-256 940f8fd59de850b13811510e7b3f4b4462df42f9b9526c130116b5f5f954a95b); commits since the live backend:

- 82ebf982 phase 6: stop the CardTrader listing observation job
- d6c50f39 phase 6: remove the old CardTrader listing sync
- e4963690 docs: rebased shadows branch passes the multichannel proof
- dbf39e45 docs: attachment branch passes the proof; old CardTrader listing sync gets a removal branch
- dc97bbdb docs: attachment-settlement job row points at its removal branch
- 766a5b44 docs: attachment section no longer says nothing is removed
- 720a7722 home-proof: prove several commits in turn, from any worktree
- 96c91b2a docs: rebased shadows branch passes tsc and the full unit suite
- ee5ca4da docs: removal inventory adds the attachment branch and the rebased heads
- 9eead96e test: 30 s timeout for the image and gzip unit suites

## Exact-source validation

Home VM validation passed from 2026-12-17T07:20:27Z to 2026-12-17T07:34:56Z (14 min) with check plan proof=true, browser=functional. Phases: install 48s, source 279s, proof-standard-a 451s, backend-scripts 462s, proof-standard-b 485s, proof-recovery 516s, local-stack 540s, proof-inventory 0s. Backend units: 5743 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 608 passed exactly once (241 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261217T071949Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:1eb07fb9fab8bfc93a81fc2043af59267fedab22ed21f38ffc30ba88dcf4a64a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:de54f2bd4bc9f06d5f09aa6ebd395e5c5e7363c659af52568b12f82e50c49ea1 (0eb8bb366580aacb59889dd34a81d290d68fda3f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea (e50670afc710a4ceba15312a613452b9bff16984). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-17T07:36:43Z; live verification pending.

## Verified completion

At 2026-12-17T07:40:15Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1eb07fb9fab8bfc93a81fc2043af59267fedab22ed21f38ffc30ba88dcf4a64a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:28492e1b1b1e6847f97d308339281aa141b7c3cd6e2102f63be6b49bbd8b6bea; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-17T07:40:32Z three consecutive uncached checks confirmed the exact backend and storefront identities.
