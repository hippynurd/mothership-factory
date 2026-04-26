# Architect Workspace

This directory is the working area for the `architect` Ubuntu 24.04 LXC on `mothership`.

Contents:
- `host-status.md`: verified host, network, storage, and container state
- `scripts/optiplex7020-firstboot-identity.sh`: first-boot identity script for Dell OptiPlex 7020 nodes
- `scripts/optiplex7020-firstboot-identity.service`: systemd unit to run the identity script once

Notes:
- Host management IP is `192.168.0.2/24`
- Architect is CT 100 at `192.168.14.10`
- MotherShip is not a cluster member
- Live 7-node cluster: FunkMob01..07
- PXE/iVentoy plans are historical/parked
- The workspace is a shared vault-backed work area for architect

## Mothership Factory Status

Current mothership factory documentation for the first proven network image deploy lives under:
- `docs/mothership/STATUS.md`
- `docs/mothership/KNOWN_ISSUES.md`
- `docs/mothership/PROOF-2026-04-25.md`

The current state is intentionally framed honestly:
- first proven working network image deploy
- still rough
- not yet polished
- known boot-validation caveats remain
