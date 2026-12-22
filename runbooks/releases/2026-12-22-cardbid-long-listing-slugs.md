# One-off release: CardBid long listing slugs

Every CardBid sync report was refused (400 listings[100].id is invalid): a 62-character slug passed the 60 limit, so listing results were lost. Limit is now 200.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source a6dba2e6f690453485f28ce4d5b85e45013ed37c (archive SHA-256 18446f48921ca0386dca3199bac980c7d91430ca596c488f2b27cb3970d60d7f); commits since the live backend:

- a6dba2e6 fix(cardbid): accept listing slugs over 60 characters
- 6d4a01da feat(channels): list multi-card sets on Cardmarket set products; no set product on CardTrader/CardNexus

## Exact-source validation

Home VM validation passed from 2026-12-22T22:22:11Z to 2026-12-22T22:35:15Z (13 min) with check plan proof=true, browser=functional. Phases: install 51s, source 254s, proof-standard-a 391s, proof-recovery 413s, backend-scripts 422s, proof-standard-b 429s, local-stack 478s, proof-inventory 0s. Backend units: 5687 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261222T222128Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:95f40a14b9454db838fb1357c324ac675873a98498f8fafae4324ba9374f3ee1
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:72924ae8934256eb1054a4c5ddc3a7cf1d4fc24bb2cb03a4fd7998d1ed983254 (b1d823e0eba83fd8300208276978f014c3f0ddf1), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-22T22:37:40Z; live verification pending.

## Verified completion

At 2026-12-22T22:42:31Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:95f40a14b9454db838fb1357c324ac675873a98498f8fafae4324ba9374f3ee1, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-22T22:43:01Z three consecutive uncached checks confirmed the exact backend and storefront identities.
