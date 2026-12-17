# CHANGELOG

## 5.2.1 (2026-12-17)

### Bug Fixes

* **deps:** update dependency jsdom to ^31.3.0 3ef4bba

## 5.2.0 (2026-12-02)

### Features

* **deps:** support @fkui/logic v7 8415571

## 5.1.0 (2026-11-08)

### Features

* **deps:** update dependency jsdom to v31 5767a8b

## 5.0.2 (2026-11-06)

### Bug Fixes

* **deps:** update vitest monorepo to ^5.1.0 1451e69

## 5.0.1 (2026-10-05)

### Bug Fixes

* **deps:** update dependency jsdom to ^30.1.0 e9ccd5f

## 5.0.0 (2026-09-08)

### ⚠ BREAKING CHANGES

* **@forsakringskassan/vitest-config-jsdom, @forsakringskassan/vitest-config:** This version range will only support Vitest v5.

### Features

* **@forsakringskassan/vitest-config-jsdom, @forsakringskassan/vitest-config:** support vitest v5 only 96d9ae3

## 4.0.0 (2026-09-08)

### ⚠ BREAKING CHANGES

* **@forsakringskassan/vitest-config-jsdom, @forsakringskassan/vitest-config:** This version range will only support Vitest v4.

### Features

* **@forsakringskassan/vitest-config-jsdom, @forsakringskassan/vitest-config:** support vitest v4 only 2b5423c

## 2.8.1 (2026-09-06)

### Bug Fixes

* **deps:** fix `@vitest/coverage-v8` version for vitest v4 6e33fee

## 2.8.0 (2026-09-06)

### Features

* **deps:** support vitest v5 6a3b1e3

## 2.7.0 (2026-08-21)

### Features

* **vue:** automatically reset `@fkui/logic` element id between tests 983239c
* **vue:** automatically unmount vue wrappers d1072dc
* **vue:** treat warnings as errors during test 96b130f

## 2.6.0 (2026-07-30)

### Features

* **deps:** update dependency jsdom to v30 1983bc5

## 2.5.1 (2026-07-27)

### Bug Fixes

* **@forsakringskassan/vitest-config:** dont collect coverage from `*.d.ts` 8753e7d
* **@forsakringskassan/vitest-config:** dont collect coverage from cypress component tests 37f068b
* **@forsakringskassan/vitest-config:** dont collect coverage from generated files 1995c9a
* **@forsakringskassan/vitest-config:** dont collect coverage from test fixtures 0d25a64
* **@forsakringskassan/vitest-config:** dont run tests from build folder c794ce6
* **@forsakringskassan/vitest-config:** ignore temp folder c9a2f8d

## 2.5.0 (2026-06-24)

### Features

* add github action 3b92416

## 2.4.0 (2026-06-24)

### Features

* **@forsakringskassan/vitest-config:** write junit report for cicd d3dd0ff

## 2.3.0 (2026-06-24)

### Features

* **@forsakringskassan/vitest-config:** enable thread pooling instead of using forks f2f11f1

## 2.2.9 (2026-05-09)

### Bug Fixes

* **deps:** update dependency jsdom to ^29.1.1 a96023f

## 2.2.8 (2026-04-27)

### Bug Fixes

* **deps:** use range instead of pinned version for `@vitest/coverage-v8` 781caaf
* **deps:** use range instead of pinned version for `jsdom` 669884c

## 2.2.7 (2026-04-24)

### Bug Fixes

* **deps:** update vitest monorepo to v4.1.5 fa82a7a

## 2.2.6 (2026-04-12)

### Bug Fixes

* **deps:** update vitest monorepo to v4.1.4 17e3cd3

## 2.2.5 (2026-04-11)

### Bug Fixes

* **deps:** update vitest monorepo to v4.1.3 fe72d95

## 2.2.4 (2026-04-10)

### Bug Fixes

* **deps:** update dependency jsdom to v29.0.2 5812405

## 2.2.3 (2026-03-29)

### Bug Fixes

* **deps:** update vitest monorepo to v4.1.2 8941b9f

## 2.2.2 (2026-03-26)

### Bug Fixes

* **deps:** update vitest monorepo to v4.1.1 caa92a7

## 2.2.1 (2026-03-23)

### Bug Fixes

* **deps:** update dependency jsdom to v29.0.1 4779e01

## 2.2.0 (2026-03-19)

### Features

* **deps:** update dependency jsdom to v29 4fdcc0f

### Bug Fixes

* **deps:** update vitest monorepo to v4.1.0 5d830cb

## 2.1.0 (2026-02-23)

### Features

* **deps:** update dependency jsdom to v28 ac1b1a2

## 2.0.4 (2026-02-19)

### Bug Fixes

* **@forsakringskassan/vitest-config-jsdom, @forsakringskassan/vitest-config:** fix extraneous dependencies 0d203da

## 2.0.3 (2026-02-19)

### Bug Fixes

* **@forsakringskassan/vitest-config-jsdom, @forsakringskassan/vitest-config:** fix missing dependencies 5029cf7

## 2.0.2 (2026-02-19)

### Bug Fixes

* **@forsakringskassan/vitest-config:** remove reference to missing binary script e770d13

## 2.0.1 (2026-02-18)

### Bug Fixes

* **@forsakringskassan/vitest-config-jsdom, @forsakringskassan/vitest-config:** update release related scripts e1dbac9

## 2.0.0 (2026-02-18)

### ⚠ BREAKING CHANGES

* This package requires node 22.12.0 or newer version.
This change is due to JSDOM requirements

### Features

* **@forsakringskassan/vitest-config-jsdom, @forsakringskassan/vitest-config:** monorepo (refs SB-4982) b7d2c8a
* allow override 3a0a8d3

### Bug Fixes

* **@forsakringskassan/vitest-config-jsdom, @forsakringskassan/vitest-config:** build typings with tsc f9bd036

### Code Refactoring

* node 22 9c0701f

## [1.1.0](https://github.com/Forsakringskassan/vitest-config/compare/v1.0.7...v1.1.0) (2026-01-29)

### Features

* bundle vitest ([988f6c1](https://github.com/Forsakringskassan/vitest-config/commit/988f6c149ae45556298e02cf06224295506265be))

### Bug Fixes

* **deps:** update dependency @vitest/coverage-v8 to v4.0.18 ([f4b68c8](https://github.com/Forsakringskassan/vitest-config/commit/f4b68c8f141cd7fd31ec1a76c3d3186255ed0fdd))

## [1.0.7](https://github.com/Forsakringskassan/vitest-config/compare/v1.0.6...v1.0.7) (2026-01-16)

### Bug Fixes

* **deps:** update dependency @vitest/coverage-v8 to v4.0.17 ([826f514](https://github.com/Forsakringskassan/vitest-config/commit/826f51479fa9bd0bc6f6202195bf3c68ebed1bdd))

## [1.0.6](https://github.com/Forsakringskassan/vitest-config/compare/v1.0.5...v1.0.6) (2025-12-26)

### Bug Fixes

* **deps:** update dependency @vitest/coverage-v8 to v4.0.16 ([cff7c90](https://github.com/Forsakringskassan/vitest-config/commit/cff7c90bd668b0b09139ff39b0900a2f9f832c19))

## [1.0.5](https://github.com/Forsakringskassan/vitest-config/compare/v1.0.4...v1.0.5) (2025-12-19)

### Bug Fixes

* **deps:** update dependency @vitest/coverage-v8 to v4.0.15 ([017e276](https://github.com/Forsakringskassan/vitest-config/commit/017e2762538e7bffa61b488b4b199bbbed7a9ad0))

## [1.0.4](https://github.com/Forsakringskassan/vitest-config/compare/v1.0.3...v1.0.4) (2025-12-05)

### Bug Fixes

* **deps:** update dependency @vitest/coverage-v8 to v4.0.10 ([f1c3d2a](https://github.com/Forsakringskassan/vitest-config/commit/f1c3d2aea2f210566f564207565d3411e1bfccb1))
* **deps:** update dependency @vitest/coverage-v8 to v4.0.12 ([dfe39c8](https://github.com/Forsakringskassan/vitest-config/commit/dfe39c89ef104a7422ed98b4dd3ab5f43de4c4d1))
* **deps:** update dependency @vitest/coverage-v8 to v4.0.13 ([ff97d65](https://github.com/Forsakringskassan/vitest-config/commit/ff97d65acca67c9747ad811e5a137203209bf440))
* **deps:** update dependency @vitest/coverage-v8 to v4.0.14 ([3495182](https://github.com/Forsakringskassan/vitest-config/commit/3495182b1c3926ae4d26d6ca8974ac1023d48a8b))
* **deps:** update dependency @vitest/coverage-v8 to v4.0.8 ([e7e6556](https://github.com/Forsakringskassan/vitest-config/commit/e7e6556e577887ce58aaba3c3abd3e605ab7e3ef))

## [1.0.3](https://github.com/Forsakringskassan/vitest-config/compare/v1.0.2...v1.0.3) (2025-11-14)

### Bug Fixes

* **deps:** update dependency @vitest/coverage-v8 to v4.0.7 ([6d4904a](https://github.com/Forsakringskassan/vitest-config/commit/6d4904ad88cb61648450280239b4d2e7e335999c))

## [1.0.2](https://github.com/Forsakringskassan/vitest-config/compare/v1.0.1...v1.0.2) (2025-10-24)

### Bug Fixes

* add typescript declarations ([f9dd925](https://github.com/Forsakringskassan/vitest-config/commit/f9dd9254f2c49dc625ff0300963ce5ce8e61fcc6))

## [1.0.1](https://github.com/Forsakringskassan/vitest-config/compare/v1.0.0...v1.0.1) (2025-10-24)

### Bug Fixes

* add coverage reporter ([998857a](https://github.com/Forsakringskassan/vitest-config/commit/998857ab90bed9bb78bdc91ffcc627178b00b038))

## 1.0.0 (2025-10-24)

### Features

* initial release ([1713d48](https://github.com/Forsakringskassan/vitest-config/commit/1713d48be93daad98a996c6a39a3c9208181e622))
