# PRISM Status

Last updated: 2026-04-27

## Summary

PRISM has a raw image payload that can be deployed through Mothership's raw image lane.

Current evidence says FM05 is proven to a usable-server level for SSH, HTTP, and basic Iris interaction on real hardware:

- raw payload write succeeded
- parked-host remote finalization worked
- console login works
- network is up
- SSH is reachable
- HTTP is reachable
- Iris page loads
- Iris chat responds in normal mode

Remaining gaps:

- setup backend is not detected by the UI
- setup-mode/backend integration is incomplete
- browser-side deeper testing is still limited
- reboot survival still needs confirmation

## What Is Proven

- A PRISM raw image payload exists.
- Mothership can serve the raw payload through its factory path.
- The raw deployment lane can write the payload to a target disk.
- Remote finalization from parked mode can repair/prepare local boot state.

## What Is Partly Proven

- PRISM booted on FM05 as a usable server with working console login, SSH, HTTP, and basic Iris chat.

This is stronger than a login-prompt proof, but it does not complete the setup-mode story.

## What Is Still Rough

- First-boot behavior is not yet polished.
- Final validation is not yet standardized.
- Setup backend/setup-mode integration is not complete.
- Browser-side deeper setup/admin testing is still limited.
- Reboot survival still needs confirmation.
- There is no full image promotion workflow yet.
- The deployment path is not yet a public, supported installer.

## PRISM Server Acceptance Checklist

- Boots on real hardware.
- Usable console login or shell.
- MOTD/status visible as intended.
- Network is up.
- SSH is reachable.
- Iris/web UI is reachable.
- Survives reboot.
- Identifiable from Mothership.

## Next-Step Plan

1. Inspect the setup backend service/API contract.
2. Determine why the UI reports setup backend not detected.
3. Fix setup-mode/backend integration without regressing console login, SSH, HTTP, or normal Iris chat.
4. Confirm reboot survival.

## Target Direction

PRISM should fit the broader Mothership model:

- base/raw images for appliance deployment
- first-boot configuration bundles
- honest hardware support tiers
- full owner control
- no telemetry
- root access retained
