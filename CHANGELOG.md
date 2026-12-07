Commons Java Changelog

## <small>1.11.5 (2026-12-07)</small>

* fix(deps): update all non-major dependencies (#118) ([c110705](https://github.com/autonomouslogic/commons-java/commit/c110705)), closes [#118](https://github.com/autonomouslogic/commons-java/issues/118)

## <small>1.11.4 (2026-11-15)</small>

* chore: AGENTS.md ([211f8e9](https://github.com/autonomouslogic/commons-java/commit/211f8e9))
* chore: AGENTS.md ([b116916](https://github.com/autonomouslogic/commons-java/commit/b116916))
* chore(deps): update actions/setup-java action to v6 (#110) ([c0d0a0d](https://github.com/autonomouslogic/commons-java/commit/c0d0a0d)), closes [#110](https://github.com/autonomouslogic/commons-java/issues/110)
* chore(deps): update dependency java-jdk to v25 (#116) ([2627d4d](https://github.com/autonomouslogic/commons-java/commit/2627d4d)), closes [#116](https://github.com/autonomouslogic/commons-java/issues/116)
* chore(deps): update gradle to v9 (#79) ([3430404](https://github.com/autonomouslogic/commons-java/commit/3430404)), closes [#79](https://github.com/autonomouslogic/commons-java/issues/79)
* fix(deps): update all non-major dependencies (#115) ([0d55481](https://github.com/autonomouslogic/commons-java/commit/0d55481)), closes [#115](https://github.com/autonomouslogic/commons-java/issues/115)
* fix(deps): update junit-framework monorepo to v6 (#89) ([12be521](https://github.com/autonomouslogic/commons-java/commit/12be521)), closes [#89](https://github.com/autonomouslogic/commons-java/issues/89)

## [1.11.3](https://github.com/autonomouslogic/commons-java/compare/1.11.2...1.11.3) (2026-09-08)


### Bug Fixes

* VirtualThreads in-flight task leak, interrupt leak, throwable swallowing, lazy iterator instantiation ([#111](https://github.com/autonomouslogic/commons-java/issues/111)) ([7609b00](https://github.com/autonomouslogic/commons-java/commit/7609b00d95a5f0d973ee638153c48e208c39da89))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#113](https://github.com/autonomouslogic/commons-java/issues/113)) ([b487f97](https://github.com/autonomouslogic/commons-java/commit/b487f971b72628119a8c7097fb6c712c48ca32ba))

## [1.11.2](https://github.com/autonomouslogic/commons-java/compare/1.11.1...1.11.2) (2026-09-07)


### Bug Fixes

* **deps:** update all non-major dependencies ([#112](https://github.com/autonomouslogic/commons-java/issues/112)) ([0f50280](https://github.com/autonomouslogic/commons-java/commit/0f50280b5390509373a404b85d50f1e45b274e3f))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#108](https://github.com/autonomouslogic/commons-java/issues/108)) [skip release] ([47839ab](https://github.com/autonomouslogic/commons-java/commit/47839ab776f301294d009a6c6f48c25e1d4bb3e2))
* **deps:** update all non-major dependencies ([#109](https://github.com/autonomouslogic/commons-java/issues/109)) ([03e54cc](https://github.com/autonomouslogic/commons-java/commit/03e54ccf928ed0b988adb4fd6f5b9339eefc1cab))

## [1.11.1](https://github.com/autonomouslogic/commons-java/compare/1.11.0...1.11.1) (2026-06-23)


### Bug Fixes

* Fixed exception handling in VirtualThreads onVirtualThread for Runnable ([4d0d419](https://github.com/autonomouslogic/commons-java/commit/4d0d4191fb2b89c55f1d72eba3f05dd82ef80f8a))


### Documentation

* VirtualThreads documentation ([#107](https://github.com/autonomouslogic/commons-java/issues/107)) ([8b23299](https://github.com/autonomouslogic/commons-java/commit/8b232997173c207e1edee427d2bb35f44e986325))


### Miscellaneous Chores

* **deps:** update plugin io.freefair.lombok to v9 ([#88](https://github.com/autonomouslogic/commons-java/issues/88)) ([4c32b96](https://github.com/autonomouslogic/commons-java/commit/4c32b96425c0a4c753cc202ce7a936a44c6f8fc8))
* **deps:** update plugin org.danilopianini.git-sensitive-semantic-versioning-gradle-plugin to v7 ([#84](https://github.com/autonomouslogic/commons-java/issues/84)) ([08965a8](https://github.com/autonomouslogic/commons-java/commit/08965a8f1e50392210c200eb08d56d09a3d02d74))

## [1.11.0](https://github.com/autonomouslogic/commons-java/compare/1.10.0...1.11.0) (2026-06-21)


### Features

* VirtualThreads onVirtual, isVirtual, and checkIsVirtual ([#105](https://github.com/autonomouslogic/commons-java/issues/105)) ([15de090](https://github.com/autonomouslogic/commons-java/commit/15de0906a72561c57f79ace179fbff3feed7b95b))


### Documentation

* Better documentation and readme ([#106](https://github.com/autonomouslogic/commons-java/issues/106)) ([bd349c7](https://github.com/autonomouslogic/commons-java/commit/bd349c7d38c6537450c873730d13a9d1fd977bab))


### Miscellaneous Chores

* **deps:** update actions/setup-java action to v5 ([#85](https://github.com/autonomouslogic/commons-java/issues/85)) ([562f45b](https://github.com/autonomouslogic/commons-java/commit/562f45b287dec29f5cae7400c571f49e49f4450c))
* **deps:** update plugin com.diffplug.spotless to v8 ([#87](https://github.com/autonomouslogic/commons-java/issues/87)) ([99a1772](https://github.com/autonomouslogic/commons-java/commit/99a17722a340ecd18a3055a506dfb76cbddcb575))

## [1.10.0](https://github.com/autonomouslogic/commons-java/compare/1.9.19...1.10.0) (2026-06-21)


### Features

* Upgraded to Java 21 ([#104](https://github.com/autonomouslogic/commons-java/issues/104)) ([d300116](https://github.com/autonomouslogic/commons-java/commit/d3001169ed8ae7f92df93644a5d8e24bd0612ab9))
* VirtualThreads concurrent executor ([#103](https://github.com/autonomouslogic/commons-java/issues/103)) ([a693af0](https://github.com/autonomouslogic/commons-java/commit/a693af0d19240461ce1d67ed12caf3edf7bcda7e))


### Miscellaneous Chores

* **deps:** update actions/checkout action to v7 ([#102](https://github.com/autonomouslogic/commons-java/issues/102)) ([02f15a3](https://github.com/autonomouslogic/commons-java/commit/02f15a34f0bf904e859b2925316920461e5e1e47))
* **deps:** update amannn/action-semantic-pull-request action to v6 ([#83](https://github.com/autonomouslogic/commons-java/issues/83)) ([9d757e4](https://github.com/autonomouslogic/commons-java/commit/9d757e465144e2744810867349126424a1eddc58))
* **deps:** update codecov/codecov-action action to v7 ([#101](https://github.com/autonomouslogic/commons-java/issues/101)) ([f6cea36](https://github.com/autonomouslogic/commons-java/commit/f6cea36340389073b47566ccfcaa8521ab92a5c9))
* **deps:** update gradle to v8.14.5 ([#100](https://github.com/autonomouslogic/commons-java/issues/100)) ([fd5502d](https://github.com/autonomouslogic/commons-java/commit/fd5502df98afb882e5edce363418ed6977dc1fb0))
* **release:** 1.10.0 [skip ci] ([5681604](https://github.com/autonomouslogic/commons-java/commit/56816047b58b65d08953c08c3b961511e2090d96)), closes [#104](https://github.com/autonomouslogic/commons-java/issues/104) [#103](https://github.com/autonomouslogic/commons-java/issues/103) [#102](https://github.com/autonomouslogic/commons-java/issues/102) [#83](https://github.com/autonomouslogic/commons-java/issues/83) [#101](https://github.com/autonomouslogic/commons-java/issues/101) [#100](https://github.com/autonomouslogic/commons-java/issues/100)
* Revert 1.10.0 release ([0d795c2](https://github.com/autonomouslogic/commons-java/commit/0d795c27c32d84bf1b0682eb3c7a43f3094a627d))


### Continuous Integration

* Fixed release scripts ([f1a13ff](https://github.com/autonomouslogic/commons-java/commit/f1a13ffb51f3b1851fc499b11c057c47e0b40491))

## [1.9.19](https://github.com/autonomouslogic/commons-java/compare/1.9.18...1.9.19) (2026-05-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#99](https://github.com/autonomouslogic/commons-java/issues/99)) ([339f4bf](https://github.com/autonomouslogic/commons-java/commit/339f4bfc4f9e18a3a39a3306c43544cd26420685))

## [1.9.18](https://github.com/autonomouslogic/commons-java/compare/1.9.17...1.9.18) (2026-04-06)


### Bug Fixes

* **deps:** update dependency org.mockito:mockito-core to v5.23.0 ([#98](https://github.com/autonomouslogic/commons-java/issues/98)) ([0741e50](https://github.com/autonomouslogic/commons-java/commit/0741e50f330c1c878901cb720bd9f498cb18ec90))

## [1.9.17](https://github.com/autonomouslogic/commons-java/compare/1.9.16...1.9.17) (2026-03-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#96](https://github.com/autonomouslogic/commons-java/issues/96)) ([30f8114](https://github.com/autonomouslogic/commons-java/commit/30f811489a894f04f324c839025bd447370bb350))

## [1.9.16](https://github.com/autonomouslogic/commons-java/compare/1.9.15...1.9.16) (2026-02-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#95](https://github.com/autonomouslogic/commons-java/issues/95)) ([36e83ac](https://github.com/autonomouslogic/commons-java/commit/36e83ac4dc8a985163e2911c6d0f46dbd600848b))

## [1.9.15](https://github.com/autonomouslogic/commons-java/compare/1.9.14...1.9.15) (2026-01-05)


### Bug Fixes

* **deps:** update dependency org.mockito:mockito-core to v5.21.0 ([#94](https://github.com/autonomouslogic/commons-java/issues/94)) ([f2d9fab](https://github.com/autonomouslogic/commons-java/commit/f2d9fabb3eee325fc72586c2f41fcf20be7fd55f))

## [1.9.14](https://github.com/autonomouslogic/commons-java/compare/1.9.13...1.9.14) (2025-12-01)


### Bug Fixes

* **deps:** update all non-major dependencies ([#93](https://github.com/autonomouslogic/commons-java/issues/93)) ([9333afa](https://github.com/autonomouslogic/commons-java/commit/9333afa8c53fe21f918f297830c2c19cf430522c))

## [1.9.13](https://github.com/autonomouslogic/commons-java/compare/1.9.12...1.9.13) (2025-11-03)


### Bug Fixes

* **deps:** update all non-major dependencies to v5.14.1 ([#91](https://github.com/autonomouslogic/commons-java/issues/91)) ([585cfe1](https://github.com/autonomouslogic/commons-java/commit/585cfe1de3e02204827b712878d6f185fbbaf198))

## [1.9.12](https://github.com/autonomouslogic/commons-java/compare/1.9.11...1.9.12) (2025-10-06)


### Bug Fixes

* **deps:** update all non-major dependencies ([#90](https://github.com/autonomouslogic/commons-java/issues/90)) ([46dfd84](https://github.com/autonomouslogic/commons-java/commit/46dfd8434875ed0df741257ec67da5bdf6e9af5e))

## [1.9.11](https://github.com/autonomouslogic/commons-java/compare/1.9.10...1.9.11) (2025-09-01)


### Bug Fixes

* **deps:** update all non-major dependencies ([#86](https://github.com/autonomouslogic/commons-java/issues/86)) ([a99d5f7](https://github.com/autonomouslogic/commons-java/commit/a99d5f721db43829fc5d3142e4da1081732ccb98))

## [1.9.10](https://github.com/autonomouslogic/commons-java/compare/1.9.9...1.9.10) (2025-08-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#80](https://github.com/autonomouslogic/commons-java/issues/80)) ([5a8de00](https://github.com/autonomouslogic/commons-java/commit/5a8de00b4e26f6c13dc39a4b8c78730f536007a2))


### Miscellaneous Chores

* **deps:** update plugin com.diffplug.spotless to v7.1.0 ([#78](https://github.com/autonomouslogic/commons-java/issues/78)) ([97ec413](https://github.com/autonomouslogic/commons-java/commit/97ec413e9e149050ef785bc2370843fc7e196db8))

## [1.9.9](https://github.com/autonomouslogic/commons-java/compare/1.9.8...1.9.9) (2025-07-07)


### Bug Fixes

* **deps:** update all non-major dependencies ([#77](https://github.com/autonomouslogic/commons-java/issues/77)) ([7e9f5ab](https://github.com/autonomouslogic/commons-java/commit/7e9f5abb19f597a44eb11f0add5cf7ddebe640f2))

## [1.9.8](https://github.com/autonomouslogic/commons-java/compare/1.9.7...1.9.8) (2025-06-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#76](https://github.com/autonomouslogic/commons-java/issues/76)) ([61736a3](https://github.com/autonomouslogic/commons-java/commit/61736a3f7e3a32628508479eb7f2846e427a0a5f))

## [1.9.7](https://github.com/autonomouslogic/commons-java/compare/1.9.6...1.9.7) (2025-05-05)


### Bug Fixes

* **deps:** update all non-major dependencies ([#75](https://github.com/autonomouslogic/commons-java/issues/75)) ([3dca438](https://github.com/autonomouslogic/commons-java/commit/3dca438b110a888c9ddcdf8752adb4775a550318))

## [1.9.6](https://github.com/autonomouslogic/commons-java/compare/1.9.5...1.9.6) (2025-04-07)


### Bug Fixes

* **deps:** update all non-major dependencies ([#73](https://github.com/autonomouslogic/commons-java/issues/73)) ([1d6df02](https://github.com/autonomouslogic/commons-java/commit/1d6df02b10fb143119b9757593241dd7e2802e2c))

## [1.9.5](https://github.com/autonomouslogic/commons-java/compare/1.9.4...1.9.5) (2025-03-12)


### Bug Fixes

* Better exception handling in Rx3Util ([#68](https://github.com/autonomouslogic/commons-java/issues/68)) ([05e7364](https://github.com/autonomouslogic/commons-java/commit/05e73648911f8165e3377c055165e4774c5172b5))


### Miscellaneous Chores

* **deps:** update plugin org.danilopianini.git-sensitive-semantic-versioning-gradle-plugin to v4 ([#69](https://github.com/autonomouslogic/commons-java/issues/69)) ([6cb1535](https://github.com/autonomouslogic/commons-java/commit/6cb1535e4e14b2ec6faa6068ffe745ac51c30738))

## [1.9.4](https://github.com/autonomouslogic/commons-java/compare/1.9.3...1.9.4) (2025-03-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#72](https://github.com/autonomouslogic/commons-java/issues/72)) ([4098cf6](https://github.com/autonomouslogic/commons-java/commit/4098cf685ef21a7cb21fd73dcd4e165ac74b1ebb))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#70](https://github.com/autonomouslogic/commons-java/issues/70)) ([aee60cc](https://github.com/autonomouslogic/commons-java/commit/aee60ccb97050f0252ff318c957a074378311ef3))
* **deps:** update codecov/codecov-action action to v5 ([#63](https://github.com/autonomouslogic/commons-java/issues/63)) ([ec0ea46](https://github.com/autonomouslogic/commons-java/commit/ec0ea466cbd5e9398afeab40cd1cc4eb64b98c08))
* **deps:** update plugin com.diffplug.spotless to v7 [skip release] ([#66](https://github.com/autonomouslogic/commons-java/issues/66)) ([c802a45](https://github.com/autonomouslogic/commons-java/commit/c802a45b4819e3f62bbcb7c0c3a5e2bffd1d00a6))
* **deps:** update plugin io.freefair.lombok to v8.12.1 ([#71](https://github.com/autonomouslogic/commons-java/issues/71)) ([a6ed91d](https://github.com/autonomouslogic/commons-java/commit/a6ed91d5b98670aa4b1cd3edb8561e1946e95c9c))

## [1.9.3](https://github.com/autonomouslogic/commons-java/compare/1.9.2...1.9.3) (2025-01-06)


### Bug Fixes

* **deps:** update all non-major dependencies ([#65](https://github.com/autonomouslogic/commons-java/issues/65)) ([d871282](https://github.com/autonomouslogic/commons-java/commit/d871282c1843265b7954e17afabfee786f99f07e))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#64](https://github.com/autonomouslogic/commons-java/issues/64)) ([6b426df](https://github.com/autonomouslogic/commons-java/commit/6b426df9a1a50e8ad9fb8debced2ef802ca8bca8))

## [1.9.2](https://github.com/autonomouslogic/commons-java/compare/1.9.1...1.9.2) (2024-11-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#62](https://github.com/autonomouslogic/commons-java/issues/62)) ([9cc7f9c](https://github.com/autonomouslogic/commons-java/commit/9cc7f9c70555929c7fd61838a592c790671cc9f6))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#60](https://github.com/autonomouslogic/commons-java/issues/60)) ([0835c58](https://github.com/autonomouslogic/commons-java/commit/0835c584e824ef5f45ad532c0076753f762afd24))
* **deps:** update all non-major dependencies ([#61](https://github.com/autonomouslogic/commons-java/issues/61)) ([88d6b4e](https://github.com/autonomouslogic/commons-java/commit/88d6b4ed1ce02561632e0213f50eb4a6db8fd639))
* **deps:** update dependency gradle to v8.9 ([#59](https://github.com/autonomouslogic/commons-java/issues/59)) ([0c2bc23](https://github.com/autonomouslogic/commons-java/commit/0c2bc2336fbd757b053c202219f8ccdd9b1f10ee))

## [1.9.1](https://github.com/autonomouslogic/commons-java/compare/1.9.0...1.9.1) (2024-07-01)


### Bug Fixes

* **deps:** update all non-major dependencies to v5.10.3 ([#58](https://github.com/autonomouslogic/commons-java/issues/58)) ([2c69c04](https://github.com/autonomouslogic/commons-java/commit/2c69c04c26a3a48aec794b8cef81d79d65b19d63))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#57](https://github.com/autonomouslogic/commons-java/issues/57)) ([c4a789b](https://github.com/autonomouslogic/commons-java/commit/c4a789b87ced42da4bca39af84d8a2c74366e0e3))

## [1.9.0](https://github.com/autonomouslogic/commons-java/compare/1.8.5...1.9.0) (2024-05-21)


### Features

* Config reading from environment variables ([#56](https://github.com/autonomouslogic/commons-java/issues/56)) ([2e52756](https://github.com/autonomouslogic/commons-java/commit/2e52756d3fcb20b845cd2a678756eb966973cdad))


### Miscellaneous Chores

* **deps:** update plugin io.github.gradle-nexus.publish-plugin to v2 ([#54](https://github.com/autonomouslogic/commons-java/issues/54)) ([ddfbeac](https://github.com/autonomouslogic/commons-java/commit/ddfbeacd8f7488938c89293b2cc76171ee9ec3d3))

## [1.8.5](https://github.com/autonomouslogic/commons-java/compare/1.8.4...1.8.5) (2024-05-06)


### Bug Fixes

* **deps:** update all non-major dependencies ([#55](https://github.com/autonomouslogic/commons-java/issues/55)) ([8459beb](https://github.com/autonomouslogic/commons-java/commit/8459bebf2a13ab2dde74616bff1e1d04b18fae6a))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#53](https://github.com/autonomouslogic/commons-java/issues/53)) ([3e941b8](https://github.com/autonomouslogic/commons-java/commit/3e941b8ac5cb1ca164f85b68e7b1693688a51048))

## [1.8.4](https://github.com/autonomouslogic/commons-java/compare/1.8.3...1.8.4) (2024-03-05)


### Bug Fixes

* **deps:** update all non-major dependencies ([#52](https://github.com/autonomouslogic/commons-java/issues/52)) ([e38a394](https://github.com/autonomouslogic/commons-java/commit/e38a394489500d3339ba4812e3d16ce5dc0f7408))


### Miscellaneous Chores

* **deps:** update codecov/codecov-action action to v4 [skip release] ([#49](https://github.com/autonomouslogic/commons-java/issues/49)) ([f4614ae](https://github.com/autonomouslogic/commons-java/commit/f4614ae7224179ffb8c34fe974f8383ae885840c))
* **deps:** update dependency gradle to v8 [skip release] ([#25](https://github.com/autonomouslogic/commons-java/issues/25)) ([1b58d9a](https://github.com/autonomouslogic/commons-java/commit/1b58d9ad811dab3d08b9fd06f1d368b11c090a6e))

## [1.8.3](https://github.com/autonomouslogic/commons-java/compare/1.8.2...1.8.3) (2024-02-05)


### Bug Fixes

* **deps:** update all non-major dependencies ([#50](https://github.com/autonomouslogic/commons-java/issues/50)) ([8d0891f](https://github.com/autonomouslogic/commons-java/commit/8d0891f394bfa57eb331c679252a8c0ebd428e2a))


### Miscellaneous Chores

* **deps:** update dependency gradle to v7.6.4 ([#51](https://github.com/autonomouslogic/commons-java/issues/51)) ([6605e68](https://github.com/autonomouslogic/commons-java/commit/6605e684c2f4622eeb308c9a14eaf26843b8f2b8))
* **deps:** update plugin org.danilopianini.git-sensitive-semantic-versioning-gradle-plugin to v3 ([#48](https://github.com/autonomouslogic/commons-java/issues/48)) ([99d51c2](https://github.com/autonomouslogic/commons-java/commit/99d51c20d295972298aa602dcf8443bde53255de))

## [1.8.2](https://github.com/autonomouslogic/commons-java/compare/1.8.1...1.8.2) (2024-01-02)


### Bug Fixes

* **deps:** update dependency com.google.guava:guava to v33 ([#47](https://github.com/autonomouslogic/commons-java/issues/47)) ([1ee78f6](https://github.com/autonomouslogic/commons-java/commit/1ee78f64b29b82b173d9b96098201f0279d6f774))


### Miscellaneous Chores

* **deps:** update actions/setup-java action to v4 ([#44](https://github.com/autonomouslogic/commons-java/issues/44)) ([fc2e7de](https://github.com/autonomouslogic/commons-java/commit/fc2e7de8d3ec0956b1cb6b59fe4b6280c9c07f41))
* **deps:** update plugin com.diffplug.spotless to v6.23.3 ([#46](https://github.com/autonomouslogic/commons-java/issues/46)) ([02808a8](https://github.com/autonomouslogic/commons-java/commit/02808a8a8c8fe1f498ec03cdcf49f86d9f56bc1c))
* **deps:** update plugin org.danilopianini.git-sensitive-semantic-versioning-gradle-plugin to v2 ([#42](https://github.com/autonomouslogic/commons-java/issues/42)) ([3f39da9](https://github.com/autonomouslogic/commons-java/commit/3f39da949d297bbb25f05f7985eb112ffcc83b25))

## [1.8.1](https://github.com/autonomouslogic/commons-java/compare/1.8.0...1.8.1) (2023-12-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#45](https://github.com/autonomouslogic/commons-java/issues/45)) ([3c8b191](https://github.com/autonomouslogic/commons-java/commit/3c8b191470df966a25e943ce4c77d217ea68a8ae))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#43](https://github.com/autonomouslogic/commons-java/issues/43)) ([d6ddd70](https://github.com/autonomouslogic/commons-java/commit/d6ddd70c8ed16d68ef254fc854ead30967eea762))

## [1.8.0](https://github.com/autonomouslogic/commons-java/compare/1.7.5...1.8.0) (2023-10-06)


### Features

* Flowable transformer error wrapping ([#41](https://github.com/autonomouslogic/commons-java/issues/41)) ([a5d313b](https://github.com/autonomouslogic/commons-java/commit/a5d313b510e4ef2189d582589b5032361f6d3f2e))

## [1.7.5](https://github.com/autonomouslogic/commons-java/compare/1.7.4...1.7.5) (2023-10-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#39](https://github.com/autonomouslogic/commons-java/issues/39)) ([f4b85de](https://github.com/autonomouslogic/commons-java/commit/f4b85de79ba502f80d65566a179042e5aaaf63f3))


### Continuous Integration

* update actions/checkout action to v4 ([#36](https://github.com/autonomouslogic/commons-java/issues/36)) ([bafc6b7](https://github.com/autonomouslogic/commons-java/commit/bafc6b75570a06e6eaaf0928bb6c5bc1e1cbcb31))

## [1.7.4](https://github.com/autonomouslogic/commons-java/compare/1.7.3...1.7.4) (2023-09-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#35](https://github.com/autonomouslogic/commons-java/issues/35)) ([9bf2277](https://github.com/autonomouslogic/commons-java/commit/9bf2277810e24ce330d61d6a425b859f7c0ab814))

## [1.7.3](https://github.com/autonomouslogic/commons-java/compare/1.7.2...1.7.3) (2023-08-28)


### Bug Fixes

* **deps:** update dependency com.google.guava:guava to v32 ([#31](https://github.com/autonomouslogic/commons-java/issues/31)) ([20f6c12](https://github.com/autonomouslogic/commons-java/commit/20f6c1255de0bd27f929e933f90b59785b51ae5c))

## [1.7.2](https://github.com/autonomouslogic/commons-java/compare/1.7.1...1.7.2) (2023-08-07)


### Bug Fixes

* **deps:** update all non-major dependencies ([#34](https://github.com/autonomouslogic/commons-java/issues/34)) ([84efeac](https://github.com/autonomouslogic/commons-java/commit/84efeacdbad7bc9b96174f5f6b4af53b4e0e698a))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#33](https://github.com/autonomouslogic/commons-java/issues/33)) ([da69489](https://github.com/autonomouslogic/commons-java/commit/da6948971030b767f577e71495d3c8895a353ee2))

## [1.7.1](https://github.com/autonomouslogic/commons-java/compare/1.7.0...1.7.1) (2023-06-05)


### Bug Fixes

* **deps:** update all non-major dependencies ([#32](https://github.com/autonomouslogic/commons-java/issues/32)) ([b0a23c4](https://github.com/autonomouslogic/commons-java/commit/b0a23c4b77b158f887e61dc5ac6e759845c797a7))

## [1.7.0](https://github.com/autonomouslogic/commons-java/compare/1.6.3...1.7.0) (2023-05-24)


### Features

* Retry with delay ([#30](https://github.com/autonomouslogic/commons-java/issues/30)) ([07925fe](https://github.com/autonomouslogic/commons-java/commit/07925fe92b21a440d2d19a26fca6f7e21a44baeb))

## [1.6.3](https://github.com/autonomouslogic/commons-java/compare/1.6.2...1.6.3) (2023-05-01)


### Bug Fixes

* **deps:** update all non-major dependencies ([#29](https://github.com/autonomouslogic/commons-java/issues/29)) ([150bd80](https://github.com/autonomouslogic/commons-java/commit/150bd8048a55b39c64c24308361c314942fbd336))

## [1.6.2](https://github.com/autonomouslogic/commons-java/compare/1.6.1...1.6.2) (2023-04-03)


### Bug Fixes

* **deps:** update all non-major dependencies ([#28](https://github.com/autonomouslogic/commons-java/issues/28)) ([ea2f516](https://github.com/autonomouslogic/commons-java/commit/ea2f516cf977c795a00c1811bda125be14d038b6))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#26](https://github.com/autonomouslogic/commons-java/issues/26)) ([5cb44d3](https://github.com/autonomouslogic/commons-java/commit/5cb44d37beb8389bca3c5e450612fcf7e3ceac87))
* **deps:** update plugin io.freefair.lombok to v8 ([#27](https://github.com/autonomouslogic/commons-java/issues/27)) ([b0fc236](https://github.com/autonomouslogic/commons-java/commit/b0fc236628bf3f05a609a18a0423535c46d1ffa2))

## [1.6.1](https://github.com/autonomouslogic/commons-java/compare/1.6.0...1.6.1) (2023-02-06)


### Bug Fixes

* **deps:** update all non-major dependencies ([#24](https://github.com/autonomouslogic/commons-java/issues/24)) ([4a5f7e2](https://github.com/autonomouslogic/commons-java/commit/4a5f7e29e77be565e5e3fa2ffeda412948711a0d))
* **deps:** update dependency org.mockito:mockito-core to v5 ([#23](https://github.com/autonomouslogic/commons-java/issues/23)) ([bf570a0](https://github.com/autonomouslogic/commons-java/commit/bf570a0d7aa5050ede5fba1382c5c78d01309d87))


### Miscellaneous Chores

* **release:** 1.6.1 [skip ci] ([f0c8307](https://github.com/autonomouslogic/commons-java/commit/f0c8307d0cfca3af9a171c2c4cfbd5d6e94e93e1)), closes [#24](https://github.com/autonomouslogic/commons-java/issues/24)

## [1.6.0](https://github.com/autonomouslogic/commons-java/compare/1.5.0...1.6.0) (2023-01-15)


### Features

* Rx CheckOrder ([#22](https://github.com/autonomouslogic/commons-java/issues/22)) ([c7d3fdf](https://github.com/autonomouslogic/commons-java/commit/c7d3fdf2d1b9af7c833911cadf82531f9819be07))
* Rx WindowSort ([#21](https://github.com/autonomouslogic/commons-java/issues/21)) ([7c189fe](https://github.com/autonomouslogic/commons-java/commit/7c189feb38a3baf4a5a435666732041e0bcc036c))

## [1.5.0](https://github.com/autonomouslogic/commons-java/compare/1.4.0...1.5.0) (2023-01-12)


### Features

* Added ZipAll for unequal-length zips. ([#20](https://github.com/autonomouslogic/commons-java/issues/20)) ([bfb1d6b](https://github.com/autonomouslogic/commons-java/commit/bfb1d6b0ec71733cc4f32f5bc318f07a86974f89))

## [1.4.0](https://github.com/autonomouslogic/commons-java/compare/1.3.1...1.4.0) (2023-01-09)


### Features

* Ordered merge RxUtil ([#19](https://github.com/autonomouslogic/commons-java/issues/19)) ([0c12745](https://github.com/autonomouslogic/commons-java/commit/0c1274558bbe199a98ff8b185cde9e83321857b2))


### Miscellaneous Chores

* **deps:** update plugin org.danilopianini.git-sensitive-semantic-versioning-gradle-plugin to v1 ([#18](https://github.com/autonomouslogic/commons-java/issues/18)) ([499b0a9](https://github.com/autonomouslogic/commons-java/commit/499b0a9e71e54071f54c38fe12d9bc86fac9e57f))

## [1.3.1](https://github.com/autonomouslogic/commons-java/compare/1.3.0...1.3.1) (2023-01-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#17](https://github.com/autonomouslogic/commons-java/issues/17)) ([036a2b4](https://github.com/autonomouslogic/commons-java/commit/036a2b4bc77e2600cd0463f4c416adf280125af2))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#15](https://github.com/autonomouslogic/commons-java/issues/15)) ([66b5738](https://github.com/autonomouslogic/commons-java/commit/66b5738c1f250de3f624eaec0d76c44768d136cd))

## [1.3.0](https://github.com/autonomouslogic/commons-java/compare/1.2.0...1.3.0) (2022-11-16)


### Features

* Utility for wrapping errors generated by ObservableTransformer composition ([#14](https://github.com/autonomouslogic/commons-java/issues/14)) ([a7bb71a](https://github.com/autonomouslogic/commons-java/commit/a7bb71a2e51a522d3f00f5fa4c2bf7e1ce37a49b))


### Documentation

* Rx3Util in Readme. ([cdf314b](https://github.com/autonomouslogic/commons-java/commit/cdf314b06516e3f9d3dd960d519a46fd7efc83ac))


### Code Refactoring

* Code quality ([#13](https://github.com/autonomouslogic/commons-java/issues/13)) ([752670d](https://github.com/autonomouslogic/commons-java/commit/752670dcdbc52e378583392382176e1c112e0f96))

## [1.2.0](https://github.com/autonomouslogic/commons-java/compare/1.1.1...1.2.0) (2022-11-15)


### Features

* RxJava util for converting CompletionStages ([#12](https://github.com/autonomouslogic/commons-java/issues/12)) ([9d3e0dc](https://github.com/autonomouslogic/commons-java/commit/9d3e0dc813674ac31a02a4d1e5b027083d9713bc))

## [1.1.1](https://github.com/autonomouslogic/commons-java/compare/1.1.0...1.1.1) (2022-11-07)


### Bug Fixes

* **deps:** update all non-major dependencies ([#11](https://github.com/autonomouslogic/commons-java/issues/11)) ([40faae3](https://github.com/autonomouslogic/commons-java/commit/40faae3b2c00d28de86b2a01df7e8f6826bd87c9))


### Documentation

* Changed class links to javadoc.io. ([5ded9cd](https://github.com/autonomouslogic/commons-java/commit/5ded9cd469ec95fcad1f8311b933babb88b144e6))


### Miscellaneous Chores

* **deps:** update amannn/action-semantic-pull-request action to v5 ([#10](https://github.com/autonomouslogic/commons-java/issues/10)) ([4731ce3](https://github.com/autonomouslogic/commons-java/commit/4731ce397d4e67d0a95a3aca758f0bc1444cf3c1))
* removed build classes. ([d2a086f](https://github.com/autonomouslogic/commons-java/commit/d2a086f845e39a0e490031eac13b98079b3c7fe4))

## [1.1.0](https://github.com/autonomouslogic/commons-java/compare/1.0.0...1.1.0) (2022-10-03)


### Features

* Stopwatch ([#7](https://github.com/autonomouslogic/commons-java/issues/7)) ([fc3c5f9](https://github.com/autonomouslogic/commons-java/commit/fc3c5f9b6ade07043c93097168dcbf2e094ec25f))


### Continuous Integration

* Enabled automaic release. ([326963d](https://github.com/autonomouslogic/commons-java/commit/326963d7089dd44bdbe0cb9bde4f80ae2a460d4e))


### Styles

* Spotless. ([80a14c1](https://github.com/autonomouslogic/commons-java/commit/80a14c16b424781a2cca9aa3ae4487eca4898374))


### Documentation

* More docs. ([c0a14ca](https://github.com/autonomouslogic/commons-java/commit/c0a14ca4c5e45b1c33f04e5fc6d090f1bb96c5de))
* More documentation. ([22e8688](https://github.com/autonomouslogic/commons-java/commit/22e8688f90f97ea9540809e183dfd28fc83c224b))
* Readme. ([f6e5b8d](https://github.com/autonomouslogic/commons-java/commit/f6e5b8da0333535026910b138e859c3796d278e4))


### Build System

* Added javadoc task to standard build. ([a241f7a](https://github.com/autonomouslogic/commons-java/commit/a241f7a2258a9ee126333f65cb3a28b77f8281a1))
* Fixed Javadoc generation. ([0de3659](https://github.com/autonomouslogic/commons-java/commit/0de3659724e477c292edf7690a826032ab5accd7))


### Miscellaneous Chores

* Correct package on test. ([f3659eb](https://github.com/autonomouslogic/commons-java/commit/f3659eb45b7b0f49b55947d349e2e5d1b2960a9f))
* Correct package on test. ([25e385a](https://github.com/autonomouslogic/commons-java/commit/25e385afdd615bcb172c324ffa7878e9a13f7f81))
* **deps:** update all non-major dependencies ([#9](https://github.com/autonomouslogic/commons-java/issues/9)) ([655afa0](https://github.com/autonomouslogic/commons-java/commit/655afa031942bf25d0aa719d10c078db84be5511))

## 1.0.0 (2022-10-01)


### Features

* Basic caches. ([#3](https://github.com/autonomouslogic/commons-java/issues/3)) ([ae29f26](https://github.com/autonomouslogic/commons-java/commit/ae29f268a6f0975ba9061cbb40dd387fdf5d3744))
* ConcatList and basic collection utils. ([#2](https://github.com/autonomouslogic/commons-java/issues/2)) ([2a9f15c](https://github.com/autonomouslogic/commons-java/commit/2a9f15c6c35fe28504deff92776d2e2faac55503))
* Simple ResourceLoader. ([#4](https://github.com/autonomouslogic/commons-java/issues/4)) ([17193b1](https://github.com/autonomouslogic/commons-java/commit/17193b13d3d45d9510cda5396afa291d14e98c8d))


### Documentation

* Common project specs in readme. ([#5](https://github.com/autonomouslogic/commons-java/issues/5)) ([6c4776c](https://github.com/autonomouslogic/commons-java/commit/6c4776c0ba3f5b1a55d9986d02aa7f26296f2065))
* Fixed CodeClimate badge. ([b194073](https://github.com/autonomouslogic/commons-java/commit/b1940734c0f95c693c548c124cb98c63f7b06840))
* Removed LGTM from readme. ([0633e22](https://github.com/autonomouslogic/commons-java/commit/0633e226c55b67711c7a1d2cb5867bc1ea630dd6))


### Miscellaneous Chores

* Initial commit ([87c723c](https://github.com/autonomouslogic/commons-java/commit/87c723c8e66ae7cdf792cf99ad2f5c5dfe42c8b9))
* **release:** 1.0.0 [skip ci] ([01532ea](https://github.com/autonomouslogic/commons-java/commit/01532eaf8e30ff6b2022b57ea61486c342249b5c)), closes [#3](https://github.com/autonomouslogic/commons-java/issues/3) [#2](https://github.com/autonomouslogic/commons-java/issues/2) [#4](https://github.com/autonomouslogic/commons-java/issues/4) [#5](https://github.com/autonomouslogic/commons-java/issues/5) [#6](https://github.com/autonomouslogic/commons-java/issues/6)
* Updated package. ([900a1d0](https://github.com/autonomouslogic/commons-java/commit/900a1d0600db4eaf817b4a8b4f876b485355a5cd))


### Continuous Integration

* Added javadoc and sources to release jars. ([f4d2d97](https://github.com/autonomouslogic/commons-java/commit/f4d2d97449ee7176d4122641f3638378c696a13d))
* Cleared changelog. ([23db16f](https://github.com/autonomouslogic/commons-java/commit/23db16f3ce32cf56ba0f84d9f6bce9aed0d69960))
* Code coverage and test logging ([#6](https://github.com/autonomouslogic/commons-java/issues/6)) ([fdaffa4](https://github.com/autonomouslogic/commons-java/commit/fdaffa470100110b793e88fa69e542547dda6673))
* Set up automatic releases. ([ecd07a5](https://github.com/autonomouslogic/commons-java/commit/ecd07a50d1bc43d60a460f1f17e6f4f8453a8ea9))
