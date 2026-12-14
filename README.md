# GameHub Launch (gamehub-lauch-)

An independent Android launcher and mod-catalog project exploring a Geode-inspired workflow for GameHub.

> **Status: early planning / repository bootstrap.** This repository does not yet contain a working GameHub loader or a completed port of Geode.

## Project goals

- Preserve a polished, familiar launcher experience while developing an original GameHub-oriented interface.
- Build an Android app with a dedicated **Mods** catalog.
- Provide a companion website for browsing, documenting, and submitting compatible community extensions.
- Separate the catalog and update system from the host-integration layer.
- Reuse upstream Geode code only where its license and technical architecture permit it, with clear attribution.

## Upstream projects

This project studies two distinct upstream repositories:

- [Geode Android Launcher](https://github.com/geode-sdk/android-launcher) — Android launcher architecture and app UX.
- [Geode](https://github.com/geode-sdk/geode) — mod-loader and SDK architecture.

These projects target Geometry Dash. Their game-specific hooks, bindings, binary interfaces, and assumptions are **not** a ready-made GameHub integration.

## Planned components

| Component | Responsibility |
|---|---|
| Android launcher | App shell, navigation, settings, launch hand-off |
| Catalog client | Fetches and displays the mod index |
| Mod website | Search, mod pages, version metadata, submission workflow |
| Catalog API | Serves signed/validated metadata and release references |
| Host integration | Only supported, documented integration points for GameHub |

## Compatibility and safety boundary

A normal Android app cannot arbitrarily insert screens into another app or patch its running process. A true in-GameHub Mods tab requires a supported extension interface or an integration authorized by the GameHub maintainers. Until that is established, the project will keep the catalog usable as a separate launcher feature and will not claim that arbitrary injection works.

## Licensing

See [LICENSES/](LICENSES/) for the upstream Boost Software License 1.0 texts. When upstream source files are imported, retain their copyright headers and add a source/attribution note where appropriate. Check the license of every additional dependency independently.

## Current next steps

1. Establish the Android project baseline and CI.
2. Inventory the Android Launcher files and identify Geometry Dash-specific code.
3. Build the first standalone mod-catalog website and JSON manifest format.
4. Verify supported GameHub integration options before implementing host-specific loading.
