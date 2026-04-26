# Target Architecture

Last updated: 2026-04-26

## Goal

Mothership should become a small, operator-safe factory system for recycled hardware and PRISM appliances.

It should not become a pile of one-off host scripts, and it should not publish live-box secrets or local-only state.

## Core Concepts

### Lanes

- Installer ISO lane
- Clonezilla image restore lane
- Raw image deployment lane
- Future capture-back lane

### Host Inventory

The system needs a simple inventory/catalog:

- host identity
- hardware profile
- target disk policy
- selected lane
- selected image or payload
- validation status

### Image Catalog

Images should move through explicit states:

- scratch
- candidate
- keeper
- promoted/published

### First-Boot Configuration

The likely default deployment model is base image plus first-boot config bundle.

Examples:

- host identity
- SSH policy
- service role
- network role
- PRISM setup profile

### Manual/Admin Mode

Manual/admin mode should allow controlled overrides:

- choose or block a lane
- start a capture
- edit inventory
- inspect parked hosts
- override finalization steps

This should remain explicit and auditable.

## Safety Model

- Parked by default.
- Arm once.
- Deploy once.
- Self-disarm.
- Verify before continuing.
- Use parked finalization instead of rerunning deploy blindly.

## Missing Work

- Capture-back lane.
- Promotion workflow.
- Inventory/catalog.
- Cleaner final validation.
- Manual/admin interface.
- Public-safe templates for reusable scripts.
