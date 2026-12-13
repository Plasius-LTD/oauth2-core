# Changelog

## Unreleased

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.12] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.11] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.10] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.9] - 2026-10-25

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-25).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.8] - 2026-10-21

- Restore trusted push-only self-hosted CI on the approved quarantined runner group, retain strict install/coverage/artifact gates, and document reviewed branch admission and rollback. Hosted exact-main production OIDC publication remains unchanged.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.7] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.6] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.5] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.4] - 2026-09-27

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-27).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.3] - 2026-09-20

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-20).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.2] - 2026-09-13

### Changed
- Refresh compatible npm dependencies from the registry for the weekly dependency maintenance wave.


- **Added**
  - (placeholder)

- **Changed**
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - (placeholder)

- **Fixed**
  - Added exact-commit CI dispatch and disabled package-manager cache finalization in both hosted validation jobs.
  - (placeholder)

- **Security**
  - Updated Vitest and its coverage adapter to 4.1.11, clearing the redirect-mock path traversal advisory.
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to reviewed CI.
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - Moved reviewed CI to explicit GitHub-hosted runners while retaining the same-repository pull-request guard.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - Updated the release dependency lock to resolve the current npm audit findings.
  - (placeholder)

## [0.1.1] - 2026-07-12

- **Added**
  - Added RFC 9068 access-token JOSE header validation for `at+jwt` and
    asymmetric signature algorithms.

- **Changed**
  - Strengthened JWT access-token claim primitive validation and added the
    standard `unsupported_response_type` OAuth error code.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.0] - 2026-07-02

- Added the initial OAuth 2.1/PKCE core standards primitives package.


[0.1.0]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.0
[0.1.1]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.1
[0.1.2]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.2
[0.1.3]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.3
[0.1.4]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.4
[0.1.5]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.5
[0.1.6]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.6
[0.1.7]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.7
[0.1.8]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.8
[0.1.9]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.9
[0.1.10]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.10
[0.1.11]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.11
[0.1.12]: https://github.com/Plasius-LTD/oauth2-core/releases/tag/v0.1.12
