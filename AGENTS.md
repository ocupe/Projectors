# Repository Guidelines

## Project Structure & Module Organization

This repository is a Blender add-on. Core Python modules live at the root:

- `projector.py`: projector data model, operators, materials, bodies, cones, arrays, and saved models.
- `ui.py`: Blender panels and user-interface integration.
- `operators.py` and `helper.py`: supporting operators and shared utilities.
- `__init__.py`: add-on registration entry point.
- `tests.py`: Blender `unittest` tests.
- `blender_manifest.toml`: add-on metadata, version, license, and build exclusions.
- `scripts/build_release.py`: clean ZIP builder.
- `.github/gifs/`: README media; `.github/workflows/`: package and release automation.

## Build, Test, and Development Commands

Run commands from the repository root:

```powershell
python scripts/build_release.py
```

Builds `builds/projector-<manifest-version>.zip`. Install this ZIP in Blender; do not use GitHub’s
repository **Code → Download ZIP** archive.

Run the Blender test suite with a compatible Blender executable, for example:

```powershell
blender --background --python tests.py
```

The add-on currently requires Blender 4.2.0 or newer according to the manifest. Test changes in
Blender when possible; this repository does not define a separate coverage threshold.

## Coding Style & Naming Conventions

Use Python with four-space indentation and preserve the existing style. Use `snake_case` for
functions and variables, `PascalCase` for classes, and Blender-style uppercase identifiers for
property groups, panels, and operators. Keep UI labels clear and user-facing text in English.
Avoid unrelated refactors and preserve existing license or attribution notices.

## Testing Guidelines

Add or update `unittest` methods in `tests.py` for behavior changes. Test projector creation,
property updates, materials, bodies, cones, arrays, and saved-model behavior when relevant.
Before submitting, run `git diff --check` and the Blender test suite if Blender is available.

## Commits, Pull Requests & Releases

Use concise, imperative English commit subjects, such as `Fix projection cone scale` or
`Add saved model import`. Keep commits focused. Pull requests should describe the behavior changed,
include validation performed, and include Blender screenshots or recordings for UI changes.

Update `CHANGELOG.md` in English. Releases are created by pushing a matching tag such as
`v2026.5.3`; the tag version should match `blender_manifest.toml`. Never publish a release or push
remote changes without explicit authorization.
