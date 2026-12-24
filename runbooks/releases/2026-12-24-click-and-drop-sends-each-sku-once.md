# One-off release: Click and Drop sends each SKU once

Click & Drop refused Mage order FS401 because an order edit had added a second line with the same SKU. Lines sharing a SKU are now combined before the order is sent. No migrations.

Owner approval: "Fix this, both immediately so I can get it shipped & a proper code fix". Exact main source afa9f1d41c6c25480ed7b712d857178acdad45fc (archive SHA-256 bcfa19ac9f37a092bd6bf9ddba29208f39f11e84e18ed02ee4d98396d5db294c); commits since the live backend:

- afa9f1d4 fix(click-and-drop): send each SKU once per package

## Exact-source validation

Home VM validation passed from 2026-12-24T11:14:15Z to 2026-12-24T11:27:25Z (13 min) with check plan proof=true, browser=functional. Phases: install 54s, source 248s, proof-standard-a 388s, proof-recovery 413s, proof-standard-b 429s, backend-scripts 433s, local-stack 487s, proof-inventory 0s. Backend units: 5722 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261224T111332Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:96c1f3c1472f9d21348a0cc78edf00b528403019e0283a30d98fd5c03684ad85
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:19ff728d31b915289eb36b3384c14e31a538a414c90ae3fbf7cfa5b36b853896 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50 (cc3ec72a0b652fd12c979038f6caa2df9e0a8c6e). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-24T11:30:02Z; live verification pending.

## Verified completion

At 2026-12-24T11:32:57Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:96c1f3c1472f9d21348a0cc78edf00b528403019e0283a30d98fd5c03684ad85, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:5f562f0e024bb964925c45c8a42945a504a5fdf6510cb29e56c1a5bf05bf8a50; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-24T11:33:32Z three consecutive uncached checks confirmed the exact backend and storefront identities.
