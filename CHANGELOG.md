# Changelog

All notable changes to this modified version are documented here.

## [Unreleased] - 2026-12-20

This is the first documentation and distribution update prepared for the modified version maintained
by Luiz Fernandes, based on the repository state of `v2026.5.2`.

### Features added or changed compared with the original project

- Projector bodies: default body, no body, and active-object duplication.
- Emitter offset and rotation.
- Saved projector models with persistence across sessions.
- Saved-model library: save, apply, refresh, import, and export.
- Projector presets and duplication with visual-state preservation.
- Projection cones: preview, configurable length, physical scale, and cone copying.
- Exported edge outlines for projection cones.
- Projected-screen information, including scene scale and units.
- Linear, grid, and radial projector arrays.
- Editable controller for linked arrays and local-rotation synchronization.
- Independent array projectors and color preservation for radial arrays and copied cones.
- Collapsed **About Projector** panel for modified-version information.

- Added clear attribution for the original Projectors project, Jonas Schell, and contributors.
- Added Luiz Fernandes as maintainer of this modified version and credited the modifications.
- Added a collapsed **About Projector** section in the Blender Projector panel with maintainer,
  original project, license, and repository information.
- Added `CREDITS.md` and ensured the existing full `LICENSE` is preserved for distribution.
- Made the release builder fail if `LICENSE` or `CREDITS.md` would be omitted from the package.
- Corrected the modified repository URL in the installation instructions and aligned the documented
  latest release with the manifest and existing `v2026.5.2` tag.
- Documented that release publication is triggered by pushing a `v*` tag, not by pushing directly to
  `main`.

## v2026.5.2 - 2026-05-02

Existing release tag. See the Git history for the complete feature and bug-fix history.
