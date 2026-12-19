# One-off release: To-do: one more Cardmarket try now the worker records why

90 refused cards waited on a reason the worker now records

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source f202833c70dc3fa81fe8892acbd85cf8b5b81e71 (archive SHA-256 02e83b2f7af9d8144c2a24d90d3d3b12c29aad39eb4093c65c1dee4834bc1437); commits since the live backend:

- f202833c Cardmarket unconfirmed: stop saying the worker can't report why
- c5c4f395 To-do: one more Cardmarket try now the worker records why it refuses

## Exact-source validation

Home VM validation passed from 2026-12-19T18:46:16Z to 2026-12-19T19:00:48Z (15 min) with check plan proof=true, browser=functional. Phases: install 51s, source 274s, proof-standard-a 454s, backend-scripts 472s, proof-standard-b 491s, proof-recovery 523s, local-stack 546s, proof-inventory 0s. Backend units: 5782 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T184534Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:ec07308886f0eb58c0c8fac856aa82e3287030a4844bba7fc6014c996d322842
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f0f362e76e98481720ddd12e38c5acbe054267bad89171fdd1195d7a3fcf051b (b696beebf603102f44564914edbaed221a465c73), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T19:02:44Z; live verification pending.

## Verified completion

At 2026-12-19T19:05:14Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:ec07308886f0eb58c0c8fac856aa82e3287030a4844bba7fc6014c996d322842, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T19:05:32Z three consecutive uncached checks confirmed the exact backend and storefront identities.
