# Mothership Known Issues

Last updated: 2026-04-26

## Validation Gaps

- Final local-boot validation is still rough.
- A successful disk restore or raw write does not automatically prove that the target booted the intended local OS.
- UEFI boot order can hide a successful restore.
- Some validation still depends on physical observation or ad hoc network checks.

## Missing Factory Features

- No polished network capture-back lane yet.
- No formal image promotion workflow yet.
- No durable inventory/catalog yet.
- Manual/admin mode is a concept, not a finished interface.
- Verification/finalization needs a cleaner status model.

## Operational Caveats

- Hosts must remain parked by default.
- Arm-once/deploy-once/self-disarm is the current safety pattern.
- Do not rerun deploys as a validation shortcut.
- Do not treat scratch build artifacts as keeper images.
- Do not publish live host configs, secrets, keys, raw report dumps, or private paths.

## Hardware Caveats

- Some targets have stale UEFI entries.
- A scrap laptop used during testing is not a reliable proof target.
- Proof should come from repeatable desktop/server targets.
