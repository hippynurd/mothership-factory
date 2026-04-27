# PRISM Proof Note

Last updated: 2026-04-27

## Current Proof

PRISM raw image deployment through Mothership is proven to a usable-server level on one hardware target, with setup-backend integration still incomplete.

Observed evidence:

- raw image payload write completed
- parked-host remote finalization completed
- target boots as a PRISM server on real hardware
- console login works
- network is up
- SSH is reachable
- HTTP is reachable
- Iris page loads
- Iris chat responds in normal mode

## Conservative Interpretation

This is enough to treat FM05 as a usable-server proof for SSH, HTTP, and basic Iris interaction. It is not enough to claim the full first-boot/setup flow is complete.

Keep saying:

- raw deploy/write proven on FM05
- usable-server basics proven on FM05
- setup-backend/setup-mode integration incomplete
- rough but real

Avoid saying:

- production ready
- fully automated
- polished
- generally supported
- complete setup-mode flow

## Next Proof Step

Next proof work:

- define and validate the setup backend service/API contract
- make setup mode detectable by the UI
- preserve known-working console login, SSH, HTTP, and normal Iris chat
- confirm reboot survival
