# One-off release: List stock and daily summary explain when renewals fill the eBay budget

1,817 renewals due vs 912 slots left: new eBay listings only by outranking a renewal. List stock and the 07:05 summary now say so.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source a14b8024d287b744c223afaf9dc8c3b7e1a4d812 (archive SHA-256 a444cda522b41b762cd6acd6569028f8756908efb556648e2461b1aaa420a0cb); commits since the live backend:

- a14b8024 feat: daily summary says when renewals fill the eBay budget
- f3de28e1 feat: List stock says when this month's eBay renewals use up the budget

## Exact-source validation

Home VM validation passed from 2026-12-14T13:58:16Z to 2026-12-14T14:10:24Z (12 min) with check plan proof=true, browser=functional. Phases: install 47s, source 221s, proof-standard-a 395s, backend-scripts 408s, proof-standard-b 412s, proof-recovery 453s, local-stack 460s, proof-inventory 0s. Backend units: 5353 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261214T135736Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f7f64ad09d6647f9f5f1a9abc2eb294991a34934d7c0ebe09e82b05a1e97516d
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:659cfb587197733ce852e1b474e7e95a8a9851f3abef84fdd17ae6ed0907f3b6 (2c0e2d7b903f7c82bd48aecf230354ca77a4d4a3), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-14T14:12:35Z; live verification pending.

## Verified completion

At 2026-12-14T14:14:14Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f7f64ad09d6647f9f5f1a9abc2eb294991a34934d7c0ebe09e82b05a1e97516d, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-14T14:14:52Z three consecutive uncached checks confirmed the exact backend and storefront identities.
