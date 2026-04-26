# Mothership Status

Last updated: 2026-04-26

## Summary

Mothership is a rough but usable factory control path. It now has evidence for three deployment lane types:

- Installer ISO lane: proven.
- Clonezilla image restore lane: proven at least once.
- Raw image deployment lane: likely/probably proven end-to-end for PRISM, with final validation still noted.

This is not polished. The proof is useful, but the system still needs better capture, promotion, inventory, and verification workflows.

## Current Proof State

### FM03

Status: proven.

FM03 proved the installer ISO deployment lane over network boot.

### FM04

Status: proven at least once.

FM04 proved a Clonezilla custom image restore over network boot. The target booted the factory environment, restored a retained image, reported status back, and self-disarmed.

Caveat: final local-boot validation remains rough and hardware-specific.

### FM05

Status: likely/probably end-to-end proven.

FM05 used the raw image lane for PRISM. The raw payload write succeeded, remote parked-host finalization worked, and the machine was physically observed at a PRISM login prompt.

Caveat: final validation should still be recorded cleanly before calling the PRISM/raw lane fully closed.

## Operator Safety

Current safe pattern:

1. Parked by default.
2. Arm once.
3. Deploy once.
4. Self-disarm.
5. Verify.
6. If local boot fails, use parked mode for remote finalization instead of blindly rerunning deploy.

## Current Missing Pieces

- Network capture lane back to Mothership.
- Image promotion workflow.
- Verification/finalization workflow.
- Inventory/catalog.
- Manual/admin mode for overrides, capture control, and inventory edits.
