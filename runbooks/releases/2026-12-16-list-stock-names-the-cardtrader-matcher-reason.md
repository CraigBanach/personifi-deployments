# One-off release: List stock names the CardTrader matcher reason

The CardTrader Why line shows the auto-matcher skip reason (set not found, name differs, printing differs, ...) for 171 of 197 unmatched in-stock items instead of a bare not matched.

Owner approval: "I've given perms & don't ask for perms again; just keep building & iterating without stopping & asking me (owner, 9 Dec)". Exact main source ff0e54cc6eb3c19d41a54301a282867a3fcd01cd (archive SHA-256 2564c6dce11febe75141a598b6b3e704bfd44a4799b1a7305d342a7d0f2661e2); commits since the live backend:

- ff0e54cc feat: List stock names the CardTrader matcher's reason for each unmatched in-stock item

## Exact-source validation

Home VM validation passed from 2026-12-16T02:16:28Z to 2026-12-16T02:28:46Z (12 min) with check plan proof=true, browser=functional. Phases: install 52s, source 225s, proof-standard-a 395s, backend-scripts 409s, proof-standard-b 412s, proof-recovery 451s, local-stack 459s, proof-inventory 0s. Backend units: 5434 passed, 0 failed. Browser results: stateful 38, readonly 46, zero unexpected and zero flaky. Multichannel proof: 614 passed exactly once (246 standard-a, 195 standard-b, 173 recovery); 2 TODOs.

Not run, by the change plan: cosmetic visual checks and quick-add repeats (no storefront change). Evidence: /srv/freesplash-ci/admin/benchmark-20261216T021548Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:7cfa1f61f27406e88901224534be917de56df2e505ba57d2231c1564bd872e4a
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (unchanged)

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:b853b8cab8ff53c27484839dc694ad550afd9c3c0d4424f5ca6a1060f28db0f7 (e09289a751122d6e61adfb8f3337f6631cd4503f), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94 (6d40d0ff0b79361b8fdbbf22a565e284093e4c01). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-16T02:30:47Z; live verification pending.

## Verified completion

At 2026-12-16T02:33:00Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:7cfa1f61f27406e88901224534be917de56df2e505ba57d2231c1564bd872e4a, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:bae758ef86135e3c1ee58fa9b2692298047a724663c05e6d772492d0ffe46b94; basket, GB delivery, Stripe and /gb/checkout passed with Baxcalibur 060/193 Paldea Evolved Holofoil (Cardmarket worker resumed). At 2026-12-16T02:33:35Z three consecutive uncached checks confirmed the exact backend and storefront identities.
