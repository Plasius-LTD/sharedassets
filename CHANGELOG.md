# Changelog

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**, and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.28] - 2026-12-27

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Corrected the Node.js compatibility claim for both module formats and
    added a Vite browser example for loading SVG URLs (#59).

- **Security**
  - (placeholder)

## [1.0.27] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.26] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.25] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.24] - 2026-11-05

- **Added**
  - (placeholder)

- **Changed**
  - Documented the chrome shell logo exports, accessible usage, and canonical fallback.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.23] - 2026-10-28

- Restore approved self-hosted CI for trusted push/manual events, with per-job admission guards, credential-free checkout, bounded execution and workflow regression coverage. Keep production OIDC publication on GitHub-hosted runners.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.22] - 2026-10-25

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-25).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.21] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.20] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.19] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.18] - 2026-09-27

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-27).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.17] - 2026-09-20

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-20).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.16] - 2026-09-13

### Changed
- Refresh compatible npm dependencies from the registry for the weekly dependency maintenance wave.


- **Added**
  - (placeholder)

- **Changed**
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - (placeholder)

- **Fixed**
  - Moved reviewed CI to explicit GitHub-hosted runners with package-manager caching disabled and added exact-branch manual validation.
  - (placeholder)

- **Security**
  - Updated Vitest and its coverage adapter to 4.1.11, clearing the patched redirect-mock path traversal advisory.
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to self-hosted CI.
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - (placeholder)

## [1.0.15] - 2026-06-30

- **Added**
  - Added exported Plasius logo variants for chrome-shell branding while preserving the canonical logo asset.

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - Raised the `fast-uri` override to the patched 3.1.x line to clear the four high-severity host-confusion and SSRF advisories.
  - (placeholder)

## [1.0.14] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.13] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.11] - 2026-06-01

- **Added**
  - (placeholder)

- **Changed**
  - Removed the unused `react` peer dependency so the published package contract matches the static asset export surface.

- **Fixed**
  - Removed the deprecated direct `@types/uuid` dev dependency because `uuid` now ships its own type definitions.
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.10] - 2026-05-13

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed dependencies to the latest stable published versions.
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.9] - 2026-04-02

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.8] - 2026-03-04

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.4] - 2026-03-01

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - Enforced CommonJS runtime compatibility for dual-build output by generating and validating `dist-cjs/package.json` (`type: commonjs`) during build and package verification.
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.3] - 2026-03-01

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.2] - 2026-02-28

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.1] - 2026-02-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.0] - 2026-02-12

- **Added**
  - Standalone public package scaffold at repository root with independent CI/CD, ADRs, and legal governance assets.

- **Changed**
  - Add dual ESM + CJS build outputs with `exports` entries and CJS artifacts in `dist-cjs/`.

- **Fixed**
  - Removed monorepo-relative TypeScript configuration coupling for standalone builds.

- **Security**
  - Added baseline public package governance and CLA documentation.

---

## Release process (maintainers)

1. Update `CHANGELOG.md` under **Unreleased** with user-visible changes.
2. Bump version in `package.json` following SemVer (major/minor/patch).
3. Move entries from **Unreleased** to a new version section with the current date.
4. Tag the release in Git (`vX.Y.Z`) and push tags.
5. Publish to npm (via CI/CD or `npm publish`).

> Tip: Use Conventional Commits in PR titles/bodies to make changelog updates easier.

---

[Unreleased]: https://github.com/Plasius-LTD/sharedassets/compare/v1.0.28...HEAD

## [1.0.0] - 2026-02-11

- **Added**
  - Initial release.

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)
[1.0.0]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.0
[1.0.1]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.1
[1.0.2]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.2
[1.0.3]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.3
[1.0.4]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.4
[1.0.8]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.8
[1.0.9]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.9
[1.0.10]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.10
[1.0.11]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.11
[1.0.13]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.13
[1.0.14]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.14
[1.0.15]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.15
[1.0.16]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.16
[1.0.17]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.17
[1.0.18]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.18
[1.0.19]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.19
[1.0.20]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.20
[1.0.21]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.21
[1.0.22]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.22
[1.0.23]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.23
[1.0.24]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.24
[1.0.25]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.25
[1.0.26]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.26
[1.0.27]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.27
[1.0.28]: https://github.com/Plasius-LTD/sharedassets/releases/tag/v1.0.28
