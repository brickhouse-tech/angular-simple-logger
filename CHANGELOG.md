# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [2.1.15](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.14...v2.1.15) (2026-12-30)

## [2.1.14](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.13...v2.1.14) (2026-12-21)

## [2.1.13](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.12...v2.1.13) (2026-12-11)

## [2.1.12](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.11...v2.1.12) (2026-12-09)

## [2.1.11](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.10...v2.1.11) (2026-12-07)

## [2.1.10](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.9...v2.1.10) (2026-12-03)

## [2.1.9](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.8...v2.1.9) (2026-12-01)

## [2.1.8](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.7...v2.1.8) (2026-10-18)

## [2.1.7](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.6...v2.1.7) (2026-09-02)

### Bug Fixes

* **deps:** resolve all open Dependabot security advisories ([f9afa2a](https://github.com/brickhouse-tech/angular-simple-logger/commit/f9afa2a2d147b95f86168c004f102c195ec268b4)), references [#46](https://github.com/brickhouse-tech/angular-simple-logger/issues/46) [#41](https://github.com/brickhouse-tech/angular-simple-logger/issues/41) [#40](https://github.com/brickhouse-tech/angular-simple-logger/issues/40) [#39](https://github.com/brickhouse-tech/angular-simple-logger/issues/39) [#38](https://github.com/brickhouse-tech/angular-simple-logger/issues/38)
## [2.1.6](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.5...v2.1.6) (2026-06-29)


### Bug Fixes

* relink .github repo ([86276d2](https://github.com/brickhouse-tech/angular-simple-logger/commit/86276d275c6889b5a327e00dc8a2fff226e7ba05))

## [2.1.5](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.4...v2.1.5) (2026-06-16)

## [2.1.4](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.3...v2.1.4) (2026-06-05)


### Bug Fixes

* rename workflow test job ([4066180](https://github.com/brickhouse-tech/angular-simple-logger/commit/40661804be6e283c22ec7fe0a34a4dd844c45c68))

## [2.1.3](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.2...v2.1.3) (2026-04-04)

## [2.1.2](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.1...v2.1.2) (2026-03-26)

## [2.1.1](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.1.0...v2.1.1) (2026-03-26)

## [2.1.0](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.0.5...v2.1.0) (2026-03-15)


### Features

* accept both angular and @brickhouse-tech/angular-lts as peer deps ([8171585](https://github.com/brickhouse-tech/angular-simple-logger/commit/81715852fa5497ed89066d5377fc4a18bb54b9e3))

## [2.0.5](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.0.4...v2.0.5) (2026-03-06)

## [2.0.4](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.0.3...v2.0.4) (2026-03-06)

## [2.0.3](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.0.2...v2.0.3) (2026-03-05)

## [2.0.2](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.0.1...v2.0.2) (2026-02-28)

## [2.0.1](https://github.com/brickhouse-tech/angular-simple-logger/compare/v2.0.0...v2.0.1) (2026-02-28)

## [2.0.0](https://github.com/brickhouse-tech/angular-simple-logger/compare/v0.2.4...v2.0.0) (2026-02-18)


### ⚠ BREAKING CHANGES

* peer dependency changed from `angular` to `@brickhouse-tech/angular-lts`.

- Swap angular → @brickhouse-tech/angular-lts in peer deps and dev deps
- Update all source imports and rollup externals
- Update test helpers to require the new package
- Bump version to 2.0.0 (major: breaking peer dep change)

fix(test): map @brickhouse-tech/angular-lts to angular in jest

The @brickhouse-tech/angular-lts@1.9.0 npm package was published without
the built angular.js file (missing build step in prepublishOnly). Add a
Jest moduleNameMapper to resolve the import to the original angular
package for tests, and re-add angular as a devDependency.

This workaround can be removed once angular-lts publishes a fixed version
that includes the built files.

chore: remove angular cve reference dep

chore: upgrade eslint to 10.x

Remaining npm audit findings (4 moderate ajv) are dev-only toolchain
dependencies that never ship in the published package.

chore: sync lockfile

fix: skip integration tests until angular-lts ships built files

Integration tests (logger.spec.js, debug.spec.js) fail because
@brickhouse-tech/angular-lts@1.9.0 is missing angular.js in its

### Features

* migrate to @brickhouse-tech/angular-lts (v2.0.0) ([8e371f0](https://github.com/brickhouse-tech/angular-simple-logger/commit/8e371f028460875127d0c406691964d0305224aa)), closes [brickhouse-tech/angular.js#6](https://github.com/brickhouse-tech/angular.js/issues/6)

## [0.2.4](https://github.com/brickhouse-tech/angular-simple-logger/compare/v0.2.3...v0.2.4) (2026-02-17)

## [0.2.3](https://github.com/brickhouse-tech/angular-simple-logger/compare/v0.2.2...v0.2.3) (2026-02-16)


### Bug Fixes

* add browser-safe UMD bundle for bower/script-tag users ([3ffa3d2](https://github.com/brickhouse-tech/angular-simple-logger/commit/3ffa3d249425227a50fcffb805afe048cd322f91)), closes [#32](https://github.com/brickhouse-tech/angular-simple-logger/issues/32)

## [0.2.2](https://github.com/brickhouse-tech/angular-simple-logger/compare/v0.2.1...v0.2.2) (2026-02-15)

## 0.2.1 (2026-02-15)


### Features

* **debug levels:** visionmedia/debug wrapper for angular-simple-logger working ([ae7a9d7](https://github.com/brickhouse-tech/angular-simple-logger/commit/ae7a9d761a4b5fd182d6b0701444df6fd8470c64))
* **decorator:** nemSimpleLogger used at the config level now actually ([c8a3fbf](https://github.com/brickhouse-tech/angular-simple-logger/commit/c8a3fbfaf7bcf8143bf7f8fcceba42e9887a24dd))
* modernize from CoffeeScript/Gulp to ES6/Rollup/Jest ([e1888e5](https://github.com/brickhouse-tech/angular-simple-logger/commit/e1888e51e94e19823d18396c10defa65a2cfefb3))
* **service->provider:** to be configurable ([4d1b02f](https://github.com/brickhouse-tech/angular-simple-logger/commit/4d1b02fcba973f877da6999f9fb555b95926eb7f))
* use shared reusable workflows + add eslint ([c4b3547](https://github.com/brickhouse-tech/angular-simple-logger/commit/c4b3547addfebd1fe494522fed49425afba5f3d3))


### Bug Fixes

* add package-lock.json for GH Actions cache ([ae8b34c](https://github.com/brickhouse-tech/angular-simple-logger/commit/ae8b34ce07a33c87e98d4621aa1a301e590ea05e))
* align all workflows exactly with cfn-include ([3686883](https://github.com/brickhouse-tech/angular-simple-logger/commit/3686883496f0bdd7681b96307da6ce0646284c94))
* **commonjs:** issue [#7](https://github.com/brickhouse-tech/angular-simple-logger/issues/7) browserified ([bf075d5](https://github.com/brickhouse-tech/angular-simple-logger/commit/bf075d56116a5d3d47047fbcefa05537d5ddc38b))
* **LEVELS order:** Changed to follow typical conventions ([0891e3f](https://github.com/brickhouse-tech/angular-simple-logger/commit/0891e3f3209173843d229260065d42039af18c96))
* **logger.logfn args fixes:** specs added to ensure arguments get passed onto the logger function ([06fc827](https://github.com/brickhouse-tech/angular-simple-logger/commit/06fc8277a9d9878152ca7c2d1f80af2ec0c49a99))
* **namespace:** caching was using the wrong name for the string level / ([aca8e07](https://github.com/brickhouse-tech/angular-simple-logger/commit/aca8e079b293d31d80dba9e4176821ae91c73b36)), closes [#19](https://github.com/brickhouse-tech/angular-simple-logger/issues/19)
* **readme:** fixed typos in readme ([fe76b36](https://github.com/brickhouse-tech/angular-simple-logger/commit/fe76b369f0877d0020bbbdd5eef8002be85dfd6d))
* update git URLs to brickhouse-tech for npm OIDC provenance ([047ef6c](https://github.com/brickhouse-tech/angular-simple-logger/commit/047ef6c640afe16ae679041011566147de68c923))
