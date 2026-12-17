# Changelog

## [0.10.1](https://github.com/launchdarkly/openfeature-python-server/compare/0.10.0...0.10.1) (2026-12-17)


### Documentation

* Add initialization section to README ([#88](https://github.com/launchdarkly/openfeature-python-server/issues/88)) ([610dc1d](https://github.com/launchdarkly/openfeature-python-server/commit/610dc1db4d025b73543a4046f82b586d28424347))

## [0.10.0](https://github.com/launchdarkly/openfeature-python-server/compare/0.9.1...0.10.0) (2026-11-17)


### Features

* include override-affected flag metadata ([#79](https://github.com/launchdarkly/openfeature-python-server/issues/79)) ([08c8f5d](https://github.com/launchdarkly/openfeature-python-server/commit/08c8f5d5a8f8d29f2e14f1df5719ab398ad022a1))

## [0.9.1](https://github.com/launchdarkly/openfeature-python-server/compare/0.9.0...0.9.1) (2026-11-06)


### Bug Fixes

* Keep a multi-context kind whose targetingKey is not a string ([#77](https://github.com/launchdarkly/openfeature-python-server/issues/77)) ([d4dcdb3](https://github.com/launchdarkly/openfeature-python-server/commit/d4dcdb31fee5bf35004d6ede07d6ea6c4c6b4d30))
* Log a non-string kind attribute as an error ([#76](https://github.com/launchdarkly/openfeature-python-server/issues/76)) ([3a48713](https://github.com/launchdarkly/openfeature-python-server/commit/3a487130e6ab686a76331999d37f84681e44eb09))


### Documentation

* Fix invalid Python in the README context examples ([#75](https://github.com/launchdarkly/openfeature-python-server/issues/75)) ([8dcdb7e](https://github.com/launchdarkly/openfeature-python-server/commit/8dcdb7ee8b9901ccad0722379c17b809b4fb7328))

## [0.9.0](https://github.com/launchdarkly/openfeature-python-server/compare/0.8.3...0.9.0) (2026-10-28)


### ⚠ BREAKING CHANGES

* Use None rather than zero for indefinite initialization waiting ([#64](https://github.com/launchdarkly/openfeature-python-server/issues/64))

### Bug Fixes

* Use None rather than zero for indefinite initialization waiting ([#64](https://github.com/launchdarkly/openfeature-python-server/issues/64)) ([8bff7b3](https://github.com/launchdarkly/openfeature-python-server/commit/8bff7b3f30c054efe8da87e48eb4cd8bdd72ab20))

## [0.8.3](https://github.com/launchdarkly/openfeature-python-server/compare/0.8.2...0.8.3) (2026-10-20)


### Bug Fixes

* Require launchdarkly-server-sdk 9.18.3 or newer ([#69](https://github.com/launchdarkly/openfeature-python-server/issues/69)) ([dc04422](https://github.com/launchdarkly/openfeature-python-server/commit/dc0442271a041491977af3558b5c7f99871f9cf8))

## [0.8.2](https://github.com/launchdarkly/openfeature-python-server/compare/0.8.1...0.8.2) (2026-10-02)


### Bug Fixes

* Do not emit duplicate provider status events ([#62](https://github.com/launchdarkly/openfeature-python-server/issues/62)) ([cd06fc5](https://github.com/launchdarkly/openfeature-python-server/commit/cd06fc5a8e357d97d42c69e3a7a48431688a1afc))

## [0.8.1](https://github.com/launchdarkly/openfeature-python-server/compare/0.8.0...0.8.1) (2026-09-08)


### Bug Fixes

* Convert datetime attributes to ISO-8601 strings ([#61](https://github.com/launchdarkly/openfeature-python-server/issues/61)) ([fa6eec1](https://github.com/launchdarkly/openfeature-python-server/commit/fa6eec18cb3d4c6b3f876227695b028f6263d9df))

## [0.8.0](https://github.com/launchdarkly/openfeature-python-server/compare/0.7.0...0.8.0) (2026-08-31)


### Features

* Add a start wait timeout for initialization ([#59](https://github.com/launchdarkly/openfeature-python-server/issues/59)) ([c8708fd](https://github.com/launchdarkly/openfeature-python-server/commit/c8708fd8f85bf97f3213d7360ba2565877beeda9))

## [0.7.0](https://github.com/launchdarkly/openfeature-python-server/compare/0.6.0...0.7.0) (2026-08-31)


### Features

* Populate OpenFeature flag metadata from the evaluation reason ([#53](https://github.com/launchdarkly/openfeature-python-server/issues/53)) ([11ae1a6](https://github.com/launchdarkly/openfeature-python-server/commit/11ae1a6b3491bb2d8eeeecb7b005906b86e97d40))
* Report provider name and version to LaunchDarkly ([#51](https://github.com/launchdarkly/openfeature-python-server/issues/51)) ([4290b8a](https://github.com/launchdarkly/openfeature-python-server/commit/4290b8a06c402e2ca9647ff7e39091e0132e5dc7))
* Support OpenFeature tracking ([#50](https://github.com/launchdarkly/openfeature-python-server/issues/50)) ([9395775](https://github.com/launchdarkly/openfeature-python-server/commit/93957750478503c4a49d3277b00e3188a45097a0))


### Bug Fixes

* Do not report a failed initialization as a fatal error ([#56](https://github.com/launchdarkly/openfeature-python-server/issues/56)) ([946a515](https://github.com/launchdarkly/openfeature-python-server/commit/946a515573521ddc5144d5cefac58a982aac4327))
* Do not report a permanent data source failure as fatal ([#52](https://github.com/launchdarkly/openfeature-python-server/issues/52)) ([15014c1](https://github.com/launchdarkly/openfeature-python-server/commit/15014c1094a8b06cb7c66cd9dfd3468fb2f636fc))
* Map the WRONG_TYPE error kind to TYPE_MISMATCH ([#57](https://github.com/launchdarkly/openfeature-python-server/issues/57)) ([17478dc](https://github.com/launchdarkly/openfeature-python-server/commit/17478dcd5b3567a96d66948c2b9fd3f6f88e73e5))


### Documentation

* Add an OpenFeature feature matrix to the README ([#58](https://github.com/launchdarkly/openfeature-python-server/issues/58)) ([6c31554](https://github.com/launchdarkly/openfeature-python-server/commit/6c31554a9fb2471560170525dcdc5e8225a6edb2))

## [0.6.0](https://github.com/launchdarkly/openfeature-python-server/compare/0.5.1...0.6.0) (2026-03-24)


### Features

* Drop support for python 3.9 ([#40](https://github.com/launchdarkly/openfeature-python-server/issues/40)) ([369e120](https://github.com/launchdarkly/openfeature-python-server/commit/369e1203c89c5df23bb38e44b5609b2d5ac8d623))

## [0.5.1](https://github.com/launchdarkly/openfeature-python-server/compare/0.5.0...0.5.1) (2025-11-04)


### Bug Fixes

* Remove tests package ([#37](https://github.com/launchdarkly/openfeature-python-server/issues/37)) ([612c3c4](https://github.com/launchdarkly/openfeature-python-server/commit/612c3c4e774eb6de954047cdcf3a285c9ffeea01)), closes [#36](https://github.com/launchdarkly/openfeature-python-server/issues/36)

## [0.5.0](https://github.com/launchdarkly/openfeature-python-server/compare/0.4.2...0.5.0) (2025-10-29)


### Features

* Bump openfeature-sdk to v0.8+ ([b0f2c61](https://github.com/launchdarkly/openfeature-python-server/commit/b0f2c619d01a71b9509c8d61e285f1ff661d873e))


### Bug Fixes

* Re-export underlying launchdarkly config type ([#33](https://github.com/launchdarkly/openfeature-python-server/issues/33)) ([661426e](https://github.com/launchdarkly/openfeature-python-server/commit/661426e42a13a344a1f05ff60a56c16bc952f231)), closes [#32](https://github.com/launchdarkly/openfeature-python-server/issues/32)

## [0.4.2](https://github.com/launchdarkly/openfeature-python-server/compare/0.4.1...0.4.2) (2025-07-08)


### Bug Fixes

* Fixed failing publish process ([#30](https://github.com/launchdarkly/openfeature-python-server/issues/30)) ([1c50d59](https://github.com/launchdarkly/openfeature-python-server/commit/1c50d594ff08aa962ab988759b33b162a83dd127))

## [0.4.1](https://github.com/launchdarkly/openfeature-python-server/compare/0.4.0...0.4.1) (2025-07-07)


### Bug Fixes

* Gracefully cast for numeric flag evaluations ([#27](https://github.com/launchdarkly/openfeature-python-server/issues/27)) ([7429f28](https://github.com/launchdarkly/openfeature-python-server/commit/7429f28824fadfb994960dcd698e89761aebe44e))

## [0.4.0](https://github.com/launchdarkly/openfeature-python-server/compare/0.3.0...0.4.0) (2025-06-26)


### Features

* Drop support for Python 3.8 (eol 2024-10-07) ([#25](https://github.com/launchdarkly/openfeature-python-server/issues/25)) ([026e5d0](https://github.com/launchdarkly/openfeature-python-server/commit/026e5d0e21011c9c64a4de575c96516f394ef7ab))

## [0.3.0](https://github.com/launchdarkly/openfeature-python-server/compare/0.2.2...0.3.0) (2024-10-04)


### Features

* Expose LDClient from provider ([#21](https://github.com/launchdarkly/openfeature-python-server/issues/21)) ([4d391c0](https://github.com/launchdarkly/openfeature-python-server/commit/4d391c0679c5c3264c70933df55d428c0b5d2319))

## [0.2.2](https://github.com/launchdarkly/openfeature-python-server/compare/0.2.1...0.2.2) (2024-09-20)


### Bug Fixes

* Correct project documentation link ([#19](https://github.com/launchdarkly/openfeature-python-server/issues/19)) ([bcc2573](https://github.com/launchdarkly/openfeature-python-server/commit/bcc25731069146db6931223751c8dfa74e5ac1c0))

## [0.2.1](https://github.com/launchdarkly/openfeature-python-server/compare/0.2.0...0.2.1) (2024-07-15)


### Bug Fixes

* Ignore embedded kind when processing multi-kind contexts ([#15](https://github.com/launchdarkly/openfeature-python-server/issues/15)) ([dd17a4c](https://github.com/launchdarkly/openfeature-python-server/commit/dd17a4c2cc69804eff1faa2c45b84b0048a816e8))
* Log warning if targeting key is not a string ([#16](https://github.com/launchdarkly/openfeature-python-server/issues/16)) ([7a8c835](https://github.com/launchdarkly/openfeature-python-server/commit/7a8c835f39caf25791989d521d1f44d18d9c5586))


### Documentation

* Fix usage to reflect latest refactor ([#14](https://github.com/launchdarkly/openfeature-python-server/issues/14)) ([ba4e662](https://github.com/launchdarkly/openfeature-python-server/commit/ba4e6621bbf03977e7a8dc8bbe36171609a21f61))

## [0.2.0](https://github.com/launchdarkly/openfeature-python-server/compare/0.1.2...0.2.0) (2024-06-11)


### Features

* Add support for provider events. ([#12](https://github.com/launchdarkly/openfeature-python-server/issues/12)) ([c69231a](https://github.com/launchdarkly/openfeature-python-server/commit/c69231a48a6483d789d99474e6ae3d83ffcb18d1))

## [0.1.2](https://github.com/launchdarkly/openfeature-python-server/compare/0.1.1...0.1.2) (2024-05-03)


### Bug Fixes

* Use canonical import paths for openfeature classes ([#11](https://github.com/launchdarkly/openfeature-python-server/issues/11)) ([e60ec31](https://github.com/launchdarkly/openfeature-python-server/commit/e60ec315812952933cb253b6628ef5446f62edc6))


### Documentation

* Clarify beta version warning and dependencies ([#8](https://github.com/launchdarkly/openfeature-python-server/issues/8)) ([6576453](https://github.com/launchdarkly/openfeature-python-server/commit/65764536ace64875a007def5f1881e59a533539b))
* Fix readthedocs generation ([#10](https://github.com/launchdarkly/openfeature-python-server/issues/10)) ([da5283d](https://github.com/launchdarkly/openfeature-python-server/commit/da5283d1e8e417a43d63acfd5ee1d045fd63651c))

## [0.1.1](https://github.com/launchdarkly/openfeature-python-server/compare/0.1.0...0.1.1) (2024-02-12)


### Bug Fixes

* Adjust docs and pypi badges ([#6](https://github.com/launchdarkly/openfeature-python-server/issues/6)) ([688175d](https://github.com/launchdarkly/openfeature-python-server/commit/688175d1eaa13186fe061079e01944fc3a153871))

## 0.1.0 (2024-02-06)


### Features

* Add documentation generation support ([f6d769d](https://github.com/launchdarkly/openfeature-python-server/commit/f6d769d3e45da60fbd9b7c01d3b8c903a66e975a))
* Add initial implementation of provider ([a27e98a](https://github.com/launchdarkly/openfeature-python-server/commit/a27e98a6e7483fce812e1bee9fb2a85582396d5a))
* Add support for shutdown method ([#3](https://github.com/launchdarkly/openfeature-python-server/issues/3)) ([8ed56a6](https://github.com/launchdarkly/openfeature-python-server/commit/8ed56a68db3be92c1c0ff58ddd28a9511bf98cdf))


### Documentation

* Add supporting documentation ([06a3701](https://github.com/launchdarkly/openfeature-python-server/commit/06a370193f151207c15c06a82a44ffbb68949455))
