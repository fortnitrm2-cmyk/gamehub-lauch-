# Porting status

## Repository baseline

- Target repository: `fortnitrm2-cmyk/gamehub-lauch-`
- Default branch: `main`
- Initial repository contents observed: `README.md` only.
- Upstream references:
  - `geode-sdk/android-launcher`
  - `geode-sdk/geode`

## Findings

The Android Launcher README describes launching a vanilla Geometry Dash copy with the Geode loader added. The core Geode README describes a Geometry Dash mod loader and SDK. Therefore, neither repository is a generic Android app-injection framework.

The official GameSir downloads page provides the GameHub app download, but this initial research did not identify a public GameHub plugin/extension SDK. This is not proof that no private or undocumented interface exists; confirm with GameSir before depending on one.

## Work items

- [ ] Import eligible Android Launcher source files while preserving headers and notices.
- [ ] Inventory and classify Geometry Dash-specific code.
- [ ] Identify Geode core components that are genuinely reusable outside Geometry Dash.
- [ ] Define a GameHub-compatible extension contract only after supported integration is confirmed.
- [ ] Add Android build and CI checks.
- [ ] Create website/catalog MVP and validate its manifest schema.
- [ ] Add compatibility, provenance, and version checks to catalog entries.

## Non-goals

- Do not silently repackage or modify a proprietary GameHub APK.
- Do not claim that a companion app can embed or alter GameHub's UI without an official integration point.
- Do not copy third-party dependencies without checking their individual licenses.
