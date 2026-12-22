# Changelog

## [2.1.7](https://github.com/damacus/paperless-cli/compare/v2.1.6...v2.1.7) (2026-12-22)


### Bug Fixes

* **deps:** update rust crate lopdf to 0.48.0 ([#57](https://github.com/damacus/paperless-cli/issues/57)) ([77668d7](https://github.com/damacus/paperless-cli/commit/77668d77c29a67c09185a32cc7e872b092174a12))
* gate Renovate automerge on age and CI ([a8023ad](https://github.com/damacus/paperless-cli/commit/a8023ad6a06eeb3fb3bdba90efc7442a49b5e7ab))

## [2.1.6](https://github.com/damacus/paperless-cli/compare/v2.1.5...v2.1.6) (2026-11-23)


### Bug Fixes

* avoid redundant Paperless requests ([#46](https://github.com/damacus/paperless-cli/issues/46)) ([54ba2f8](https://github.com/damacus/paperless-cli/commit/54ba2f8e804a408992fb26bc248e71df906a267c))
* limit TUI inspector memory and loaders ([#51](https://github.com/damacus/paperless-cli/issues/51)) ([10d9da4](https://github.com/damacus/paperless-cli/commit/10d9da425a6215c1e74579e83c3d488072c88a38))
* render only visible TUI document rows ([#50](https://github.com/damacus/paperless-cli/issues/50)) ([c31d8ff](https://github.com/damacus/paperless-cli/commit/c31d8ffd86089397c3ff12c61cc3bb1cf548a992))
* speed up dashboard and TUI startup ([#48](https://github.com/damacus/paperless-cli/issues/48)) ([23a6fb8](https://github.com/damacus/paperless-cli/commit/23a6fb81d9b727aec21c34bf3a66c71c1dd20b08))
* strip Linux release executable symbols ([#49](https://github.com/damacus/paperless-cli/issues/49)) ([301c7a0](https://github.com/damacus/paperless-cli/commit/301c7a093a0cd13ded82644ac499720f93ba5707))


### Performance Improvements

* reduce inspector and JSON allocation ([#54](https://github.com/damacus/paperless-cli/issues/54)) ([c83c55d](https://github.com/damacus/paperless-cli/commit/c83c55d771858a272bc73733075ffb8b7a57712a))
* stream document uploads and downloads ([#53](https://github.com/damacus/paperless-cli/issues/53)) ([fce8be1](https://github.com/damacus/paperless-cli/commit/fce8be16f9b0c8c0c7cf04dcd09653d491d25841))

## [2.1.5](https://github.com/damacus/paperless-cli/compare/v2.1.4...v2.1.5) (2026-11-23)


### Bug Fixes

* **deps:** update rust crate dirs to v7 ([#38](https://github.com/damacus/paperless-cli/issues/38)) ([6f559e1](https://github.com/damacus/paperless-cli/commit/6f559e1cbb01b064e7fd07a38847decf35b78310))
* **deps:** update rust crate lopdf to 0.45.0 ([#39](https://github.com/damacus/paperless-cli/issues/39)) ([7df5409](https://github.com/damacus/paperless-cli/commit/7df540997a4bb45311c5487abada869f1a4b9339))
* **deps:** update rust crate lopdf to 0.47.0 ([#43](https://github.com/damacus/paperless-cli/issues/43)) ([1460aa4](https://github.com/damacus/paperless-cli/commit/1460aa4fe45ee28ad7c033b066ce85772ddd9376))

## [2.1.4](https://github.com/damacus/paperless-cli/compare/v2.1.3...v2.1.4) (2026-08-31)


### Bug Fixes

* fall back from /api/status/ on 403 for Paperless-ngx 3.x ([#32](https://github.com/damacus/paperless-cli/issues/32)) ([5a80da3](https://github.com/damacus/paperless-cli/commit/5a80da39bf77893526162cabf6092dfbea374e29))
* improve collection output ([#30](https://github.com/damacus/paperless-cli/issues/30)) ([703b1da](https://github.com/damacus/paperless-cli/commit/703b1dadead9908c7370ef34c5706c2cf36140dc))

## [2.1.3](https://github.com/damacus/paperless-cli/compare/v2.1.2...v2.1.3) (2026-07-16)


### Bug Fixes

* make status a compact health probe ([#27](https://github.com/damacus/paperless-cli/issues/27)) ([766c182](https://github.com/damacus/paperless-cli/commit/766c182b58af299eeaacd95c5c28d9e561f2bfda))

## [2.1.2](https://github.com/damacus/paperless-cli/compare/v2.1.1...v2.1.2) (2026-07-13)


### Bug Fixes

* **deps:** update rust crate lopdf to 0.42.0 ([#21](https://github.com/damacus/paperless-cli/issues/21)) ([48fbaa5](https://github.com/damacus/paperless-cli/commit/48fbaa5cc2998607d3587d7258823fbe46073548))
* **deps:** update rust crate lopdf to 0.44.0 ([#23](https://github.com/damacus/paperless-cli/issues/23)) ([28fcfe3](https://github.com/damacus/paperless-cli/commit/28fcfe3aaaf6a581571c1a5c7634eeeb0de23032))
* prevent temp symlink config overwrite ([#24](https://github.com/damacus/paperless-cli/issues/24)) ([2d1be96](https://github.com/damacus/paperless-cli/commit/2d1be9645eddf99e094a77bb9df273b4a8b86971))

## [2.1.1](https://github.com/damacus/paperless-cli/compare/v2.1.0...v2.1.1) (2026-06-10)


### Bug Fixes

* **deps:** update rust crate crossterm to 0.29.0 ([#7](https://github.com/damacus/paperless-cli/issues/7)) ([c3d689f](https://github.com/damacus/paperless-cli/commit/c3d689f33bfac5128b3ea19fa0f15fea15bdb8ee))
* **deps:** update rust crate lopdf to 0.40.0 ([#8](https://github.com/damacus/paperless-cli/issues/8)) ([8ab2ea0](https://github.com/damacus/paperless-cli/commit/8ab2ea060e8c1d87e0419892fca67cf8ebcd8f61))
* **deps:** update rust crate lopdf to 0.41.0 ([#19](https://github.com/damacus/paperless-cli/issues/19)) ([10ff300](https://github.com/damacus/paperless-cli/commit/10ff30057b644ee12949b8932c11bf4517ddad91))
* **deps:** update rust crate toml to v1 ([#15](https://github.com/damacus/paperless-cli/issues/15)) ([72635f8](https://github.com/damacus/paperless-cli/commit/72635f85f3cf52eccedda621b32abb8ae27e5dca))

## [2.1.0](https://github.com/damacus/paperless-cli/compare/v2.0.0...v2.1.0) (2026-04-15)


### Features

* add paperless CLI with CI and release automation ([74223e8](https://github.com/damacus/paperless-cli/commit/74223e8e1721c090b5d6e2b6b0c94ea6c8ddda3b))
* migrate paperless cli to rust ([a8fbb39](https://github.com/damacus/paperless-cli/commit/a8fbb39992d62e34c2b8a8b75e5e73441d67bedf))


### Bug Fixes

* align release workflow with crate publish ([#2](https://github.com/damacus/paperless-cli/issues/2)) ([a1ed15c](https://github.com/damacus/paperless-cli/commit/a1ed15c3e9ffb32832510f9523bba2e9edd3e0a7))

## Changelog
All notable changes to this project will be documented in this file.

This file is managed by release-please.
