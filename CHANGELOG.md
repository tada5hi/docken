# Changelog

## [3.0.2](https://github.com/tada5hi/docken/compare/v3.0.1...v3.0.2) (2026-12-03)


### Bug Fixes

* **deps-dev:** bump cross-spawn from 7.0.6 to 7.1.2 ([#126](https://github.com/tada5hi/docken/issues/126)) ([e1ebfe7](https://github.com/tada5hi/docken/commit/e1ebfe7ebe76f2d1b6da90861f3956c8bfd4d50f))
* **deps:** bump the minorandpatch group across 1 directory with 4 updates ([#124](https://github.com/tada5hi/docken/issues/124)) ([7215093](https://github.com/tada5hi/docken/commit/7215093520b893c8ac37b8c03e9fafb73cde7d38))

## [3.0.1](https://github.com/tada5hi/docken/compare/v3.0.0...v3.0.1) (2026-11-25)


### Bug Fixes

* read image descriptors with locter's built-in JSON format ([ae7d6fb](https://github.com/tada5hi/docken/commit/ae7d6fbf9dc1b85e24d5498605c4a8840142da79)), closes [#115](https://github.com/tada5hi/docken/issues/115)
* read push digests from the containerd image store ([#117](https://github.com/tada5hi/docken/issues/117)) ([d0ccda6](https://github.com/tada5hi/docken/commit/d0ccda61a5c050a13e177f0082e787439e813bd9))

## [3.0.0](https://github.com/tada5hi/docken/compare/v2.0.2...v3.0.0) (2026-11-25)


### ⚠ BREAKING CHANGES

* ScanResultItem.path always uses "/"; .git and node_modules are skipped by default.
* the published runtime requires Node >=24.0.0 (was >=22.0.0).
* detectDirectoryMeta and readMetaFile are removed; DirectoryMeta is now { type, attributes? }. Use readDirectoryMeta.
* docken and docken/client can no longer be loaded with require().

### Features

* add stream cancellation, image helpers, daemon wait and scan options ([#116](https://github.com/tada5hi/docken/issues/116)) ([175321f](https://github.com/tada5hi/docken/commit/175321ff03e6a57dcf8970200e77ead0df4f6478))
* attach build output to failed stream errors ([#113](https://github.com/tada5hi/docken/issues/113)) ([f67effa](https://github.com/tada5hi/docken/commit/f67effacd82f7b5be25967a4ce0b46c4e0c5f8de))
* require Node &gt;=24 ([7fabdac](https://github.com/tada5hi/docken/commit/7fabdac222466f799955f5a6c289ff2a98d67e55))
* ship docken as ESM-only ([0849074](https://github.com/tada5hi/docken/commit/084907410ba5d6593080caed104019af4c251bf0))


### Bug Fixes

* **deps-dev:** bump @babel/core from 7.28.5 to 7.29.7 ([#98](https://github.com/tada5hi/docken/issues/98)) ([4cb669a](https://github.com/tada5hi/docken/commit/4cb669a241dc17f1a1f6a9d5653a7f19780a9f7f))
* **deps-dev:** bump sigstore from 4.0.0 to 4.1.1 ([#97](https://github.com/tada5hi/docken/issues/97)) ([4c8dc0d](https://github.com/tada5hi/docken/commit/4c8dc0d2209770659fb08e6ddaa12835298ed625))
* **deps:** bump actions/checkout from 6 to 7 ([#100](https://github.com/tada5hi/docken/issues/100)) ([6cb9de7](https://github.com/tada5hi/docken/commit/6cb9de742c5e33784abf83a3853357682c374985))
* **deps:** bump codecov/codecov-action from 6.0.0 to 7.1.1 ([#101](https://github.com/tada5hi/docken/issues/101)) ([3168bc9](https://github.com/tada5hi/docken/commit/3168bc9d1921a8423d7636aa09cc5c714806c341))
* **deps:** bump protobufjs from 7.5.5 to 7.6.6 ([#96](https://github.com/tada5hi/docken/issues/96)) ([0b2f9cd](https://github.com/tada5hi/docken/commit/0b2f9cd33e8874dcc7bfddefeba339f519820b4e))
* **deps:** bump the majorprod group with 2 updates ([#102](https://github.com/tada5hi/docken/issues/102)) ([8b32dc5](https://github.com/tada5hi/docken/commit/8b32dc5958c598fea40509bf3a23c1093d625cf6))
* **deps:** bump the minorandpatch group across 1 directory with 11 updates ([#80](https://github.com/tada5hi/docken/issues/80)) ([286b122](https://github.com/tada5hi/docken/commit/286b122c9d4102bca74ebabec27e7671614e1b54))
* include readme image assets in package ([#110](https://github.com/tada5hi/docken/issues/110)) ([f34e7f2](https://github.com/tada5hi/docken/commit/f34e7f286b85b46f11d50eaf0a9e9722b55e9880))
* read meta files with locter again & bump dependencies ([a08e4e9](https://github.com/tada5hi/docken/commit/a08e4e999c1638f696b668e9bd4a6d58bd5eaf8a))


### Code Refactoring

* deepen stream reader, directory meta and scan modules ([#114](https://github.com/tada5hi/docken/issues/114)) ([4f58ce7](https://github.com/tada5hi/docken/commit/4f58ce754ade3edf0af17e531a5753ac59ff86a3))

## [2.0.2](https://github.com/tada5hi/docken/compare/v2.0.1...v2.0.2) (2025-12-29)


### Bug Fixes

* export library path ([691603e](https://github.com/tada5hi/docken/commit/691603ecf141cbcd5ac09f48d215c9a4dac2daa0))

## [2.0.1](https://github.com/tada5hi/docken/compare/v2.0.0...v2.0.1) (2025-11-20)


### Bug Fixes

* set dockerode types as dependency ([376d8c0](https://github.com/tada5hi/docken/commit/376d8c0b7b9779bcc55aa11fe2b55a5fe0cba588))

## [2.0.0](https://github.com/tada5hi/docken/compare/v1.1.1...v2.0.0) (2025-11-20)


### ⚠ BREAKING CHANGES

* wait-for-modem-stream options changed

### Features

* create types for modem stream wait option fns ([3f3c411](https://github.com/tada5hi/docken/commit/3f3c4112694c06d8d3aa2897c78bb3d7d328ded6))
* export dockerode lib as /client export ([31fee62](https://github.com/tada5hi/docken/commit/31fee623c713083446888469b7d7accd15bc5218))
* extend litenable options for warit for modem stream ([b030a34](https://github.com/tada5hi/docken/commit/b030a34613e51e563ed4ec4891a78318ca5386fa))
* progress helpers for modem stream ([16663f3](https://github.com/tada5hi/docken/commit/16663f318da86a738e4c8fbf6165c06aeaa7e3cb))


### Bug Fixes

* bump dependencies & replaced semantic-release with release-please ([f7f8cf4](https://github.com/tada5hi/docken/commit/f7f8cf4ba09a95bcf461b45bce8d236fc0239508))
* **deps:** bump the minorandpatch group across 1 directory with 10 updates ([#26](https://github.com/tada5hi/docken/issues/26)) ([cd27576](https://github.com/tada5hi/docken/commit/cd2757654979254b0f25eeb3199e25364c02fa31))
* **deps:** bump the minorandpatch group across 1 directory with 10 updates ([#51](https://github.com/tada5hi/docken/issues/51)) ([7a06948](https://github.com/tada5hi/docken/commit/7a069486749f6618e87bc8e64a14c03dba1dfefa))
* do not export modem utils ([ebac602](https://github.com/tada5hi/docken/commit/ebac602c9b1c6fce96370338e013cdb036d0d52e))
* introduce quantity type ([5bdb2aa](https://github.com/tada5hi/docken/commit/5bdb2aac830765419dfc6bfc0be18e54e359a926))

## [1.1.1](https://github.com/tada5hi/docken/compare/v1.1.0...v1.1.1) (2025-02-19)


### Bug Fixes

* rename Meta ts type to ScanResultItem ([08bfb25](https://github.com/tada5hi/docken/commit/08bfb25625be832b6574b1359e56294ec106b310))


### Performance Improvements

* optimize scanning directory ([e83c070](https://github.com/tada5hi/docken/commit/e83c0709f7d9dfca79cc5afd2b82c6932229f929))

## [1.1.0](https://github.com/tada5hi/docken/compare/v1.0.0...v1.1.0) (2025-02-18)


### Features

* enable inheritance of parent meta attributes ([f5c2ac9](https://github.com/tada5hi/docken/commit/f5c2ac9b8180d2c8c8d1729b8fbf86fc15180c19))

## 1.0.0 (2025-02-18)


### Bug Fixes

* **deps:** updated dependencies ([6b1f9bf](https://github.com/tada5hi/docken/commit/6b1f9bf00e0a8acac3856194ef988d8d19722edc))
* use destruction to assign new parent during iteration ([62bc40c](https://github.com/tada5hi/docken/commit/62bc40cc62bbf39055aefc6af09799521c9b4645))


### Features

* initialize project from source code ([269e5f1](https://github.com/tada5hi/docken/commit/269e5f106ea3bfb11b357a64225ddfbe6c69a57f))
* renamed project, extended tests updated README.md ([a128429](https://github.com/tada5hi/docken/commit/a12842923d7e06647fdaf9e2601dc59435b85427))
