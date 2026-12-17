## [1.1.4](https://github.com/WYRE-AI/node-immybot/compare/v1.1.3...v1.1.4) (2026-12-17)


### Bug Fixes

* **deps:** bump vite to a patched version (CVE-2026-140097) ([#81](https://github.com/WYRE-AI/node-immybot/issues/81)) ([626ecf8](https://github.com/WYRE-AI/node-immybot/commit/626ecf8332bc33fbf4864fc52ff5e58776d632bd))


## [1.1.3](https://github.com/WYRE-AI/node-immybot/compare/v1.1.2...v1.1.3) (2026-10-13)


### Bug Fixes

* **dependabot:** ungroup msw/vitest majors from auto-merged dev-dependencies ([#62](https://github.com/WYRE-AI/node-immybot/issues/62)) ([aa16910](https://github.com/WYRE-AI/node-immybot/commit/aa16910a80d087bc43079f74e630524c751e7ee8))


## [1.1.2](https://github.com/WYRE-AI/node-immybot/compare/v1.1.1...v1.1.2) (2026-10-05)


### Bug Fixes

* **release:** disable http.followRedirects on authenticated git commands ([#55](https://github.com/WYRE-AI/node-immybot/issues/55)) ([a209411](https://github.com/WYRE-AI/node-immybot/commit/a2094118d427ea2069924b5da239baa0a220841a))


## [1.1.1](https://github.com/WYRE-AI/node-immybot/compare/v1.1.0...v1.1.1) (2026-09-15)


### Bug Fixes

* **deps:** resolve js-yaml CVE-2026-84375 ([#53](https://github.com/WYRE-AI/node-immybot/issues/53)) ([6683312](https://github.com/WYRE-AI/node-immybot/commit/66833126b87570e99af0e8a5953c1f965e92e50f))


# [1.1.0](https://github.com/WYRE-AI/node-immybot/compare/v1.0.6...v1.1.0) (2026-09-04)


### Features

* **release:** use extracted CHANGELOG notes instead of --generate-notes ([#49](https://github.com/WYRE-AI/node-immybot/issues/49)) ([4b2b5a3](https://github.com/WYRE-AI/node-immybot/commit/4b2b5a3bbb07f33592df0c8134d6e34f5286f912)), closes [node-datto-rmm#77](https://github.com/node-datto-rmm/issues/77)


## [1.0.6](https://github.com/WYRE-AI/node-immybot/compare/v1.0.5...v1.0.6) (2026-09-04)


### Bug Fixes

* **release:** restore persist-credentials:false, re-auth only for release ops ([#47](https://github.com/WYRE-AI/node-immybot/issues/47)) ([59f772d](https://github.com/WYRE-AI/node-immybot/commit/59f772d44f000f485039881afaf149538655a80a))
* **security:** resolve dependabot alerts via npm audit fix ([#44](https://github.com/WYRE-AI/node-immybot/issues/44)) ([f80f848](https://github.com/WYRE-AI/node-immybot/commit/f80f848ccb7de8dbc6228c944b08dce770bfb535))


## [1.0.5](https://github.com/WYRE-AI/node-immybot/compare/v1.0.4...v1.0.5) (2026-08-25)


### Bug Fixes

* migrate to WYRE-AI org (npm scope, ghcr namespace, registry) ([#42](https://github.com/WYRE-AI/node-immybot/issues/42)) ([4cdf9e6](https://github.com/WYRE-AI/node-immybot/commit/4cdf9e64eced789672d90fabc3688217fc028060))

## [1.0.4](https://github.com/WYRE-AI/node-immybot/compare/v1.0.3...v1.0.4) (2026-08-25)


### Bug Fixes

* **deps:** ignore ip-address/undici in dependabot -- nested unreachable copies in npm's bundled tree ([#41](https://github.com/WYRE-AI/node-immybot/issues/41)) ([57f4536](https://github.com/WYRE-AI/node-immybot/commit/57f4536cbce86a06ee6720f21b52fc8b87584adf)), closes [WYRE-AI/node-ninjaone#74](https://github.com/WYRE-AI/node-ninjaone/issues/74)

## [1.0.3](https://github.com/wyre-technology/node-immybot/compare/v1.0.2...v1.0.3) (2026-07-22)


### Bug Fixes

* **deps:** re-pin typescript to ^6.0.3, TS7 native compiler breaks rollup-plugin-dts ([#29](https://github.com/wyre-technology/node-immybot/issues/29)) ([fcd2a64](https://github.com/wyre-technology/node-immybot/commit/fcd2a64e6fe3e0be121c1b0678d0bfd5d7187cd5)), closes [wyre-technology/blackpoint-mcp#44](https://github.com/wyre-technology/blackpoint-mcp/issues/44)

## [1.0.2](https://github.com/wyre-technology/node-immybot/compare/v1.0.1...v1.0.2) (2026-07-06)


### Bug Fixes

* **ci:** silence TS6 baseUrl deprecation so tsup DTS build passes ([#24](https://github.com/wyre-technology/node-immybot/issues/24)) ([59d6af6](https://github.com/wyre-technology/node-immybot/commit/59d6af686a30cd4767323638ea41bdbd7223b8b6)), closes [#7](https://github.com/wyre-technology/node-immybot/issues/7)

## [1.0.1](https://github.com/wyre-technology/node-immybot/compare/v1.0.0...v1.0.1) (2026-06-08)


### Bug Fixes

* **security:** bump vitest + @vitest/coverage-v8 1.x -> 3.2.6 ([#16](https://github.com/wyre-technology/node-immybot/issues/16)) ([5f8b8e4](https://github.com/wyre-technology/node-immybot/commit/5f8b8e4b41a51e60c3b2ea8d07a676d2662feba1))

# 1.0.0 (2026-05-26)


### Features

* initial scaffold for @wyre-technology/node-immybot ([125737f](https://github.com/wyre-technology/node-immybot/commit/125737fe954127fd65bd5c9b952492265a126103))

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial release of ImmyBot API client library
- OAuth 2.0 authentication with Microsoft Entra ID
- Full TypeScript support with comprehensive type definitions
- Zero runtime dependencies (uses native fetch)
- Rate limiting with token bucket algorithm
- Comprehensive error handling with structured error types
- Support for all major ImmyBot API resources:
  - Computers (devices/endpoints)
  - Software (applications and packages) 
  - Deployments (desired state configuration)
  - Scripts (PowerShell execution)
  - Tenants (client organizations)
  - Maintenance Sessions (state reconciliation)
  - Tasks (background operations)
- Dual module support (ESM + CommonJS)
- MSW-based testing infrastructure
- Complete API documentation and examples

### Security

- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).
- OAuth 2.0 client credentials flow for secure authentication
- Token caching with automatic refresh
- Rate limiting to prevent API abuse
- Input validation and sanitization
