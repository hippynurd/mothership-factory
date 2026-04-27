# Mothership Factory

Public-safe documentation for the Mothership factory work and PRISM deployment path.

This repository is intentionally not a dump of the live control host. It should contain reusable documentation, patterns, templates, and scrubbed workflow code only. Local secrets, private keys, raw report dumps, per-host bindings, and vault-specific operational state should stay off GitHub.

## Current Status

The factory system is rough but now has three deployment lane types with real proof behind them:

- Installer ISO lane: proven on one target.
- Clonezilla image restore lane: proven at least once on one target.
- Raw image deployment lane: PRISM raw deployment is proven to a usable-server level on one real hardware target for console login, SSH, HTTP, and basic Iris chat. Setup-backend/setup-mode integration remains incomplete.

The wording is deliberately conservative. This is not polished product documentation yet.

## Deployment Lanes

Mothership is not just a clone server. It has three useful deployment strategies:

1. Installer ISO lane
   - Boot and run a normal installer over the network.
   - Useful for clean OS installs and baseline network boot proof.

2. Clonezilla image restore lane
   - Restore retained Clonezilla image sets.
   - Useful for exact-state reproduction, recovery, and known machine images.

3. Raw image deployment lane
   - Stream or write compressed raw disk images.
   - Useful for appliance-style systems such as PRISM.

The likely long-term default is base images plus first-boot configuration bundles. Clonezilla and raw lanes remain important for exact-state reproduction, recovery, and appliance workflows.

## Documentation

- `docs/mothership/STATUS.md`
- `docs/mothership/KNOWN_ISSUES.md`
- `docs/mothership/PROOF-2026-04-25.md`
- `docs/mothership/DEPLOYMENT-STRATEGIES.md`
- `docs/mothership/TARGET-ARCHITECTURE.md`
- `docs/prism/STATUS.md`
- `docs/prism/KNOWN_ISSUES.md`
- `docs/prism/PROOF.md`

## Publication Boundary

Allowed here:

- public-safe docs
- generic operator patterns
- reusable templates
- scrubbed deploy/finalization logic
- non-secret PRISM and Mothership workflow notes

Not allowed here:

- private keys or authorized keys
- raw local report dumps
- personal scratch artifacts
- local-only IP/MAC bindings
- vault paths copied as operational instructions
- anything that turns this repo into a live-box backup
