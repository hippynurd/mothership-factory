# Deployment Strategies

Last updated: 2026-04-26

Mothership should support three deployment lanes because they solve different problems.

## 1. Installer ISO Lane

Use when:

- a normal OS installer is the right tool
- the target needs a clean install
- the network boot path needs baseline proof

Current status:

- Proven on one target.

Tradeoff:

- Flexible, but slower and less deterministic than image restore.

## 2. Clonezilla Image Restore Lane

Use when:

- exact or near-exact state reproduction matters
- restoring a known disk image is faster than installing
- recovery or repeatable lab machines are the goal

Current status:

- Proven at least once on one target.

Tradeoff:

- Good for reproducibility, but image geometry and final bootloader state matter.

## 3. Raw Image Deployment Lane

Use when:

- a full-disk appliance payload is the product
- streaming or writing a compressed raw disk image is simpler than running an installer
- the image is already assembled and verified

Current status:

- Likely/probably proven for PRISM on one target.

Tradeoff:

- Fast and direct, but needs careful finalization and validation.

## Long-Term Default

The long-term default should probably be:

- base image
- first-boot config bundle
- per-host identity and role
- cataloged promotion of known-good combinations

That model avoids treating every deployment as a clone while still keeping clone/raw lanes for exact-state and appliance cases.
