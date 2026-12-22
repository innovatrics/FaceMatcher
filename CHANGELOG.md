# Changelog

Every release is a Git tag `<release>` and a GitHub release of this repository. The numbering is described in the README, section [Versioning](README.md#versioning).

## 4.43.4 - 2026-12-22

| Component      | Version           |
| -------------- | ----------------- |
| Platform       | `v5_4.43.0.10149` |
| FaceMatcher UI | `2.2.0`           |

- FaceMatcher UI 2.2.0: the screens are arranged as in SmartFace Station again, in the new look. A camera setting with presets is one select of its presets and *Custom*, forms and drawers keep what is typed while a save runs and say when a save fails, and every screen works from 360 px wide. No setting of the package changes.
- Security updates of the system packages and libraries in the FaceMatcher UI image.

## 4.43.3 - 2026-12-21

| Component      | Version           |
| -------------- | ----------------- |
| Platform       | `v5_4.43.0.10149` |
| FaceMatcher UI | `2.1.2`           |

- FaceMatcher UI 2.1.2.
- `scripts/check-release.sh` and the release-check workflow check a release before and at its tag.

## 4.43.2 - 2026-12-15

| Component      | Version           |
| -------------- | ----------------- |
| Platform       | `v5_4.43.0.10149` |
| FaceMatcher UI | `2.1.1`           |

- FaceMatcher UI replaces SmartFace Station as the web UI, on the same port. The names changed without aliases; see the README, [Upgrading from 4.43.1](README.md#upgrading-from-4431).
- The files are prepared for a site that turns the Keycloak login on; as shipped the login is off.
- The APIs can trust a Keycloak whose certificate comes from a private authority.
- `DEPENDENCIES_BIND_ADDRESS` binds the published ports of the dependencies to one address.
- SeaweedFS Admin UI added to the dependencies.
- The product names are written as one word: FaceMatcher, SmartCorridor.

## 4.43.1 - 2026-09-29

The last state of the package with SmartFace Station, kept as a release of its own.

| Component          | Version           |
| ------------------ | ----------------- |
| Platform           | `v5_4.43.0.10149` |
| SmartFace Station  | `v5_1.33.0`       |

- The video processing platform with SmartFace Station as the web UI.
- The palm services run; Station keeps its palm screens off.
- PostgreSQL 18.
