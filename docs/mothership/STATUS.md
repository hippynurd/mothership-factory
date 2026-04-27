# Mothership Status

Last updated: 2026-04-27

## Summary

Mothership is a rough but usable factory control path. It now has evidence for three deployment lane types:

- Installer ISO lane: proven.
- Clonezilla image restore lane: proven at least once.
- Raw image deployment lane: PRISM raw deployment is proven to a usable-server level on one real hardware target for console login, SSH, HTTP, and basic Iris chat. Setup-backend/setup-mode integration remains incomplete.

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

Status: usable-server proof achieved, with setup integration incomplete.

FM05 used the raw image lane for PRISM. The raw payload write succeeded and the machine now runs as a usable PRISM server on real hardware.

Current FM05 proof:

- console login works
- network is up
- SSH is reachable
- HTTP is reachable
- Iris page loads
- basic Iris chat responds in normal mode

Caveat: setup backend/setup-mode integration is incomplete. The UI currently falls back to normal mode when the setup backend is not detected. Browser-side deeper testing and reboot survival still need confirmation.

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

## PRISM Server Acceptance Checklist

- Boots on real hardware.
- Usable console login or shell.
- MOTD/status visible as intended.
- Network is up.
- SSH is reachable.
- Iris/web UI is reachable.
- Survives reboot.
- Identifiable from Mothership.
