# One-off release: To-do names a Zero sale a weekly batch skipped

A miss on the first batch would have surfaced 5 days late

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source b696beebf603102f44564914edbaed221a465c73 (archive SHA-256 617c0685bda5781e1207677be20c9ab3418a4e4174aa611d5cf47f4555d9db35); commits since the live backend:

- b696beeb To-do: Lower stock says whether the bin was lowered too
- d4a76a8c To-do: say at once when a weekly Zero batch skips a held sale

## Exact-source validation

Home VM validation passed from 2026-12-19T18:24:44Z to 2026-12-19T18:39:25Z (15 min) with check plan proof=true, browser=functional. Phases: install 51s, source 278s, proof-standard-a 459s, backend-scripts 482s, proof-standard-b 488s, proof-recovery 527s, local-stack 551s, proof-inventory 0s. Backend units: 5781 passed, 0 failed. Browser results: stateful 39, readonly 46, zero unexpected and zero flaky. Multichannel proof: 606 passed exactly once (239 standard-a, 194 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261219T182402Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:f0f362e76e98481720ddd12e38c5acbe054267bad89171fdd1195d7a3fcf051b
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b34f39098abd8360919379843338418658cdaadd12dea58db3bd943a3a6d3718 (98e1af89c0c7f0e06fd736a63bfc80585262905c), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef (b15d05de35204bac624a874bac548d40787d2840). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-19T18:41:40Z; live verification pending.

## Verified completion

At 2026-12-19T18:44:05Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:f0f362e76e98481720ddd12e38c5acbe054267bad89171fdd1195d7a3fcf051b, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:347346c7a0f76ec32fc5d8b742030029df4c61f799279b117fe0fa24b83eadef; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-19T18:44:28Z three consecutive uncached checks confirmed the exact backend and storefront identities.
