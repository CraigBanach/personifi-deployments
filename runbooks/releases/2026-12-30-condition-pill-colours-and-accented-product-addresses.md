# One-off release: Condition pill colours and accented product addresses

Condition pills had no colour, and the Pokemon 30th Celebration Elite Trainer Box page showed as not found.

Owner approval: "Owner, 30 Dec 2026: 'The pills need colour on freesplash.co.uk'; 'Also, look into this' (the Elite Trainer Box page shown as not found); 'Re-instate the 15 minute loop, reaching out to other sessions to keep them moving & orchestrating releases'. Also contains another session's three commits already on main (Yu-Gi-Oh! homepage tile and wording, Yu-Gi-Oh! sealed support, GBP 2.49 staying 2.49), which the owner has not separately approved here.". Exact main source 7a89a6fbca67e855637488b01e15571e95dea750 (archive SHA-256 e379c87ebcaa1742caa15f8fcfa3c01264c49e568d112b5057b7b3066b65c7cb); commits since the live backend:

- 7a89a6fb fix(shop): product pages open when the address has an accent
- 3ab18a1d fix(shop): condition pills have their colours again
- eadd666c feat(shop): show Yu-Gi-Oh! alongside Pokémon and Magic
- 0fb73bf9 feat(sealed): support Yu-Gi-Oh! sealed products
- a05fbce4 fix(prices): keep a £2.49 price at £2.49

## Exact-source validation

Home VM validation passed from 2026-12-30T14:13:29Z to 2026-12-30T14:28:12Z (15 min) with check plan proof=true, browser=full. Phases: install 54s, source 246s, proof-standard-a 404s, proof-recovery 419s, backend-scripts 419s, proof-standard-b 437s, local-stack 582s, proof-inventory 0s. Backend units: 5892 passed, 0 failed. Browser results: stateful 42, readonly 112, quick-add-repeat 20, zero unexpected and zero flaky. Multichannel proof: 573 passed exactly once (228 standard-a, 194 standard-b, 151 recovery); 2 TODOs. Evidence: /srv/freesplash-ci/admin/benchmark-20261230T141249Z.

## Images

Backend: ghcr.io/craigbanach/tcg-store-backend@sha256:dd5beaad0f5e0427fd145be598737f25bdf4b882f371385e3c34c89ad53d1d71
Storefront: ghcr.io/craigbanach/tcg-store-storefront@sha256:e9efb169adf617f5d4fe25c792ae7362d3e8ad828eb1d3fd0c90b16df31bb2c0

Rollback target: backend ghcr.io/craigbanach/tcg-store-backend@sha256:1cb122375348ad77b65c4470b099c72250a595e24923d4767af7ef6c1f085e9d (97fbbf17eff824dffec0bf0b53bc6bfa75805869), storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:317560696012826070217161de907d4e7a6087631debef97591fca1713dae5b9 (97fbbf17eff824dffec0bf0b53bc6bfa75805869). No migrations.

## Managed rollout

Published as environments/freesplash-production.env, exactly as GHA Promote Production does. The box's release agent drains the Cardmarket worker, deploys through Coolify, requires three exact-digest health checks and the checkout smoke check (rolling back on failure when there are no migrations), resumes the worker and records /var/lib/freesplash-release/last.json.

Submitted 2026-12-30T14:32:04Z; live verification pending.

## Verified completion

At 2026-12-30T14:34:58Z the box's release agent reported deployed: backend ghcr.io/craigbanach/tcg-store-backend@sha256:dd5beaad0f5e0427fd145be598737f25bdf4b882f371385e3c34c89ad53d1d71, storefront ghcr.io/craigbanach/tcg-store-storefront@sha256:e9efb169adf617f5d4fe25c792ae7362d3e8ad828eb1d3fd0c90b16df31bb2c0; basket, GB delivery, Stripe and /gb/checkout passed with Iron Moth 028/182 Paradox Rift Holofoil (Cardmarket worker resumed). At 2026-12-30T14:35:28Z three consecutive uncached checks confirmed the exact backend and storefront identities.
