# PRISM Known Issues

Last updated: 2026-04-27

## Validation

- FM05 raw deployment is now proven to a usable-server level for console login, SSH, HTTP, and basic Iris chat on real hardware.
- Setup backend/setup-mode integration is still incomplete.
- The UI currently falls back to normal mode when the setup backend is not detected.
- Browser-side deeper setup/admin testing is still limited.
- Reboot survival still needs confirmation.

## Deployment

- Raw image deployment works in rough form.
- Finalization can still be necessary after writing the image.
- The process needs clearer status reporting and promotion rules.

## Product/Factory Gap

- First-boot configuration bundles are not yet the default polished workflow.
- Manual/admin controls are not yet formalized.
- There is no public-supported installer path yet.
- PRISM image build and deployment notes should remain separated from local vault-specific implementation details.

## Publication Boundary

Do not publish:

- raw images
- local vault paths as required public instructions
- secrets or keys
- private report dumps
- per-host local configuration
