# Mothership Status

First proven working network image deploy exists for FM04, but the system is still rough.

What is proved:
- FM04 can boot the FM04-only PXE/iPXE lane.
- The live factory environment can mount the vault-hosted Clonezilla repo.
- Clonezilla can restore the current small guest-captured FunMint image to `sda`.
- FM04 can self-disarm back to `MODE=shell` after a successful run.
- Mothership receives report-back status during and after the run.

What is not finished:
- Final boot validation remains noisy and hardware-specific.
- A successful restore does not yet guarantee a clean upstairs-only confirmation of the restored local OS.
- The operator flow is improved, but not yet polished.

Current known-good image:
- `/vault/pve-media/factory/image-sets/funmint/FunMint-standard-small-guestcap-2026-04-25-img`
