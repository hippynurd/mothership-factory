# PRISM Known Issues

Last updated: 2026-04-26

## Validation

- FM05 is likely/probably end-to-end proven, but final validation still needs a clean record.
- Physical observation at a login prompt is useful evidence, but not a complete validation framework.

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
