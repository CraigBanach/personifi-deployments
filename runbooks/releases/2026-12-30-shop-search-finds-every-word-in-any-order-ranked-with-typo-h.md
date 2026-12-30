# One-off release: Shop search finds every word in any order, ranked, with typo help

Shop search was one exact phrase match, so 'pokemon booster box' found nothing with four in stock. Search now matches every word in any order, ignores accents and case, ranks by relevance, corrects typos when nothing matches, offers restock sign-ups and close matches, and records searches without personal data.

Owner approval: "Owner, 29-30 Dec 2026: asked 'Can finished work go live overnight without asking you?' (anything finished that passes validation, including changes customers will see), answered 'Yes'; and 'get a session to work on this' for the search and list finder brief". Exact main source e09177949197f2265b1a011444407edd85924464 (archive SHA-256 c11ddbc79431a0f415932cbc644bc28ed6eb2ecc4de89f7b125748c2f7dbd285); commits since the live backend:

- e0917794 feat(shop): search by every word, ranked, with typos and a useful empty state
- 2bc18313 feat(storefront): show card name and printing details separately on orders

## Exact-source validation

Home VM validation passed from 2026-12-30T00:41:11Z to 2026-12-30T00:55:53Z (15 min) with check plan proof=true, browser=full. Phases: install 55s, source 260s, proof-standard-a 398s, proof-recovery 422s, backend-scripts 424s, proof-standard-b 437s, local-stack 566s, proof-inventory 0s. Backend units: 5830 passed, 0 failed. Browser results: stateful 39, readonly 105, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261230T004030Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ef88f7264efa578193b684731d7a925f67f09bf0835da2401e2401a25ed1b5fc
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:e5c8395b2a7f1a57a0500923cfbf3419ca5828d972230d8c95a4892c84c92690

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:c33f25b62b2531a466830d806098bc875e8a59b2b166495b2e4e4d3cfbf520a2 (4437fb952dc0dec9c6984deabc55e00e5ecf977a), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:72e8c66451cc1c8f252ee3deb13ce7653bc319ff29ca130b81797e1dfb075dfe (2bc1831371ec15577be01be60179d247f9d3fbac). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T00:59:17Z; live verification pending.

## Verified completion

At 2026-12-30T01:01:49Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ef88f7264efa578193b684731d7a925f67f09bf0835da2401e2401a25ed1b5fc, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:e5c8395b2a7f1a57a0500923cfbf3419ca5828d972230d8c95a4892c84c92690; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T01:02:05Z three consecutive uncached checks confirmed the exact backend and storefront identities.
