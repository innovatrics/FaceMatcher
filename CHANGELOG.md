# Changelog

Every release is a Git tag `v<release>` and a GitHub release of this repository. The numbering is described in the README, section [Versioning](README.md#versioning).

## 1.0.0 - 2026-12-14

| Component      | Version           |
| -------------- | ----------------- |
| Platform       | `v5_4.43.0.10149` |
| FaceMatcher UI | `2.1.1`           |

- FaceMatcher UI replaces SmartFace Station as the web UI, on the same port. The names changed without aliases; see the README, [Upgrading from v0.0.1](README.md#upgrading-from-v001).
- The files are prepared for a site that turns the Keycloak login on; as shipped the login is off.
- The APIs can trust a Keycloak whose certificate comes from a private authority.
- `DEPENDENCIES_BIND_ADDRESS` binds the published ports of the dependencies to one address.
- SeaweedFS Admin UI added to the dependencies.
- The product names are written as one word: FaceMatcher, SmartCorridor.

## 0.0.1 - 2026-09-29

The last state of the package with SmartFace Station, kept as a release of its own. No further releases are planned on this line.

| Component          | Version           |
| ------------------ | ----------------- |
| Platform           | `v5_4.43.0.10149` |
| SmartFace Station  | `v5_1.33.0`       |

- The video processing platform with SmartFace Station as the web UI.
- The palm services run; Station keeps its palm screens off.
- PostgreSQL 18.
