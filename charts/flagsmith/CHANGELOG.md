# Changelog

## [0.86.1](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.86.0...flagsmith-0.86.1) (2026-12-23)


### Bug Fixes

* Fix duplicated annotations in YAML ([#642](https://github.com/Flagsmith/flagsmith-charts/issues/642)) ([71af08b](https://github.com/Flagsmith/flagsmith-charts/commit/71af08b6233d6cf75fa3ce9a79e2427fd501f2fe))
* Use GHCR image for e2e tests ([#666](https://github.com/Flagsmith/flagsmith-charts/issues/666)) ([de5bb36](https://github.com/Flagsmith/flagsmith-charts/commit/de5bb368fb314dafe0a38672fd726f4a43b953f8))


### Tests

* Export Flagsmith API URL for `envsubst-action` ([#673](https://github.com/Flagsmith/flagsmith-charts/issues/673)) ([a50a793](https://github.com/Flagsmith/flagsmith-charts/commit/a50a793e888f61acc06be38be63c960bf0d50c70))

## [0.86.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.85.0...flagsmith-0.86.0) (2026-12-15)


### Features

* Add `values.schema.json` ([#625](https://github.com/Flagsmith/flagsmith-charts/issues/625)) ([fa7221c](https://github.com/Flagsmith/flagsmith-charts/commit/fa7221ce0c392146b75fd620be14cd5b2b0e6314))
* Add resources to API and frontend ([#643](https://github.com/Flagsmith/flagsmith-charts/issues/643)) ([31360d7](https://github.com/Flagsmith/flagsmith-charts/commit/31360d7f35ee519591ffd28a4f14dcdb2242d403))
* **experimentation:** optional write-ahead log for the ClickHouse ingestion sink ([#631](https://github.com/Flagsmith/flagsmith-charts/issues/631)) ([04107e2](https://github.com/Flagsmith/flagsmith-charts/commit/04107e2e180e4e99daad1f5ac136e576a8661d4d))
* **experimentation:** write ingestion events straight to ClickHouse without Kafka ([#629](https://github.com/Flagsmith/flagsmith-charts/issues/629)) ([dfa55ba](https://github.com/Flagsmith/flagsmith-charts/commit/dfa55ba2d3533376a35fd86de21024c1d9b441e0))


### Bug Fixes

* Add resources to migrate-db container ([#624](https://github.com/Flagsmith/flagsmith-charts/issues/624)) ([aa58b05](https://github.com/Flagsmith/flagsmith-charts/commit/aa58b05ca856413e9cdba2dc103c9bff34c0d263))


### Dependency Updates

* bump apache/kafka docker tag to v4.4.0 ([#636](https://github.com/Flagsmith/flagsmith-charts/issues/636)) ([5639c2c](https://github.com/Flagsmith/flagsmith-charts/commit/5639c2ca9cec0bbdaaf57158db31d85878b63dab))
* bump bitnamilegacy/pgbouncer from 1.16.0 to 1.24.1 ([#638](https://github.com/Flagsmith/flagsmith-charts/issues/638)) ([9379cd2](https://github.com/Flagsmith/flagsmith-charts/commit/9379cd2396b6d4fbabc025aa0f630bf8320be70c))
* bump Flagsmith from 2.286.0 to 2.292.0 ([#633](https://github.com/Flagsmith/flagsmith-charts/issues/633)) ([6a57c55](https://github.com/Flagsmith/flagsmith-charts/commit/6a57c55e4b40f8aa909f52b3e140e890ad9ebb47))
* bump Flagsmith from 2.292.0 to 2.294.0 ([#639](https://github.com/Flagsmith/flagsmith-charts/issues/639)) ([15b79b9](https://github.com/Flagsmith/flagsmith-charts/commit/15b79b98d86017d9afd6198c1e349ba092d21a3e))
* bump Flagsmith from 2.294.0 to 2.295.2 ([#644](https://github.com/Flagsmith/flagsmith-charts/issues/644)) ([f237517](https://github.com/Flagsmith/flagsmith-charts/commit/f2375178324952d934e589f4f91fd55f67f59182))
* bump flagsmith/sse from 3.6.0 to v4.0.9 ([#641](https://github.com/Flagsmith/flagsmith-charts/issues/641)) ([b5baee5](https://github.com/Flagsmith/flagsmith-charts/commit/b5baee5d1527826da5a7b3d69314e1151aa2c6f7))
* bump flagsmith/warehouse-delivery from 0.4.0 to 0.5.0 ([#640](https://github.com/Flagsmith/flagsmith-charts/issues/640)) ([c494b87](https://github.com/Flagsmith/flagsmith-charts/commit/c494b879c556b6717c61aae9ee888882b09c5ba7))
* bump flagsmith/warehouse-delivery from 0.5.0 to 0.6.0 ([#646](https://github.com/Flagsmith/flagsmith-charts/issues/646)) ([655c947](https://github.com/Flagsmith/flagsmith-charts/commit/655c947cd553dead783db6e34ba013760fe41bd9))


### Refactoring

* Group templates by component ([#623](https://github.com/Flagsmith/flagsmith-charts/issues/623)) ([8496020](https://github.com/Flagsmith/flagsmith-charts/commit/849602024d9683352d9178ebeb8388c0062b257b))

## [0.85.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.84.0...flagsmith-0.85.0) (2026-10-16)


### Features

* **experimentation:** Give warehouse credentials a secret of their own ([#616](https://github.com/Flagsmith/flagsmith-charts/issues/616)) ([f5a7fd0](https://github.com/Flagsmith/flagsmith-charts/commit/f5a7fd0c6cbcc26fc93bd0e6799c8618f2a8a23e))


### Dependency Updates

* bump Flagsmith from 2.285.0 to 2.286.0 ([#615](https://github.com/Flagsmith/flagsmith-charts/issues/615)) ([3cd9d6e](https://github.com/Flagsmith/flagsmith-charts/commit/3cd9d6e50160927c482c2439ca4337fb76dd7352))

## [0.84.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.83.0...flagsmith-0.84.0) (2026-10-15)


### Features

* **api:** Add a startup probe so a slow start does not restart the API ([#580](https://github.com/Flagsmith/flagsmith-charts/issues/580)) ([a439845](https://github.com/Flagsmith/flagsmith-charts/commit/a4398452c2077ce239d2608d57e64b677151cd87))
* **experimentation:** Add Experimentation chart ([#606](https://github.com/Flagsmith/flagsmith-charts/issues/606)) ([4b17290](https://github.com/Flagsmith/flagsmith-charts/commit/4b1729088b41ea4ed26779a4e5612e7a33f51f35))
* **Experimentation:** Add warehouse delivery service ([#607](https://github.com/Flagsmith/flagsmith-charts/issues/607)) ([b3dcea2](https://github.com/Flagsmith/flagsmith-charts/commit/b3dcea270d41598a8d9ba2a4f6c38663ac19575d))
* **experimentation:** Deliver events with warehouse delivery instead of the ClickHouse Kafka engine ([#613](https://github.com/Flagsmith/flagsmith-charts/issues/613)) ([b9d127e](https://github.com/Flagsmith/flagsmith-charts/commit/b9d127ed1374fa31a615e7b81551734ac18a9225))


### Dependency Updates

* bump Flagsmith from 2.260.0 to 2.273.0 ([#595](https://github.com/Flagsmith/flagsmith-charts/issues/595)) ([75c95a9](https://github.com/Flagsmith/flagsmith-charts/commit/75c95a9bac2b37cb518eaefd8307310ba8b19d29))
* bump Flagsmith from 2.273.0 to 2.280.0 ([#605](https://github.com/Flagsmith/flagsmith-charts/issues/605)) ([8e897ce](https://github.com/Flagsmith/flagsmith-charts/commit/8e897ce6fd14fdc315d83b819ec97a115805cf11))
* bump Flagsmith from 2.280.0 to 2.285.0 ([#614](https://github.com/Flagsmith/flagsmith-charts/issues/614)) ([4a73fc9](https://github.com/Flagsmith/flagsmith-charts/commit/4a73fc9a486a7788d35e4946d5dfe4ff811f4e09))

## [0.83.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.82.0...flagsmith-0.83.0) (2026-07-31)


### Features

* expose container-level securityContext for api, frontend, taskProcessor, sse, and migrate jobs ([#571](https://github.com/Flagsmith/flagsmith-charts/issues/571)) ([e8d443e](https://github.com/Flagsmith/flagsmith-charts/commit/e8d443ee00241db53776ccd84e8e289bf22df8df))
* Expose extraTemplateSpec, fix api extraSpec location ([#547](https://github.com/Flagsmith/flagsmith-charts/issues/547)) ([cf7c7d2](https://github.com/Flagsmith/flagsmith-charts/commit/cf7c7d21df866f87adce75cea378c671df3576d5))


### Bug Fixes

* **pgbouncer:** PgBouncer cannot run in a namespace with restricted Pod Security enforced ([#573](https://github.com/Flagsmith/flagsmith-charts/issues/573)) ([6f03ab6](https://github.com/Flagsmith/flagsmith-charts/commit/6f03ab66b2997a9a8377778ed2961a53e6da3f82))
* **pgbouncer:** PgBouncer is unreachable when the release name does not contain "flagsmith" ([#574](https://github.com/Flagsmith/flagsmith-charts/issues/574)) ([e741078](https://github.com/Flagsmith/flagsmith-charts/commit/e74107870371232d7595fff0be7f6d5f76e91e59))


### Dependency Updates

* bump Flagsmith from 2.238.0 to 2.260.0 ([#576](https://github.com/Flagsmith/flagsmith-charts/issues/576)) ([609240e](https://github.com/Flagsmith/flagsmith-charts/commit/609240e61d7a5a27878be5341c956bb9243fb9c7))

## [0.82.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.81.0...flagsmith-0.82.0) (2026-06-04)


### Features

* **flagsmith:** Allow custom annotations on migrate jobs ([#542](https://github.com/Flagsmith/flagsmith-charts/issues/542)) ([a377ab7](https://github.com/Flagsmith/flagsmith-charts/commit/a377ab7f36f443d289fd9ebc81bcb2f8c832251d))


### Bug Fixes

* **api,task-processor:** Close shutdown drain gap and name container ports ([#533](https://github.com/Flagsmith/flagsmith-charts/issues/533)) ([44054ab](https://github.com/Flagsmith/flagsmith-charts/commit/44054ab9934c9873a69a051d37bbb5f191f9153a))


### Dependency Updates

* bump Flagsmith from 2.227.0 to 2.238.0 ([#541](https://github.com/Flagsmith/flagsmith-charts/issues/541)) ([c1993d5](https://github.com/Flagsmith/flagsmith-charts/commit/c1993d57c537e104daa4d56546bd885d4c2d1968))

## [0.81.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.80.0...flagsmith-0.81.0) (2026-04-09)


### Features

* Add API and Frontend PDB ([#518](https://github.com/Flagsmith/flagsmith-charts/issues/518)) ([2784516](https://github.com/Flagsmith/flagsmith-charts/commit/27845160aa55c93096148db002db60292c73827c))
* Add default rules for API, SSE, and frontend HTTPRoutes ([#522](https://github.com/Flagsmith/flagsmith-charts/issues/522)) ([48d3848](https://github.com/Flagsmith/flagsmith-charts/commit/48d38482bd0cab20a70b4f8e9cc5cb0a4a0c38b4))
* Add specific database URL for migrateDb job ([#449](https://github.com/Flagsmith/flagsmith-charts/issues/449)) ([d3b2aed](https://github.com/Flagsmith/flagsmith-charts/commit/d3b2aedf67f7d4167303195132bf18fce61fa4da))
* Create hpas for task processor and sse ([#343](https://github.com/Flagsmith/flagsmith-charts/issues/343)) ([6b46efe](https://github.com/Flagsmith/flagsmith-charts/commit/6b46efea78ca97a4fea58f13e018139c15a6130e))
* **pgbouncer:** Support existing secret for PgBouncer credentials ([#513](https://github.com/Flagsmith/flagsmith-charts/issues/513)) ([563b8c6](https://github.com/Flagsmith/flagsmith-charts/commit/563b8c630f062b98d458959f0c03ce150cbf3abb))
* Remove in-chart InfluxDB ([#517](https://github.com/Flagsmith/flagsmith-charts/issues/517)) ([014f925](https://github.com/Flagsmith/flagsmith-charts/commit/014f9256fb7d81ebd63da20d3b3a9e371186ab32))


### Dependency Updates

* bump Flagsmith from 2.222.0 to 2.224.0 ([#515](https://github.com/Flagsmith/flagsmith-charts/issues/515)) ([90ccbac](https://github.com/Flagsmith/flagsmith-charts/commit/90ccbacb435cd74c0c9fe91953f7ffc5bfbf670f))
* bump Flagsmith from 2.224.0 to 2.227.0 ([#521](https://github.com/Flagsmith/flagsmith-charts/issues/521)) ([8f6a3d7](https://github.com/Flagsmith/flagsmith-charts/commit/8f6a3d740a3818bff942b53c4ad638e461a66b3d))


### Other

* update docker proxy URL ([#340](https://github.com/Flagsmith/flagsmith-charts/issues/340)) ([d5ca818](https://github.com/Flagsmith/flagsmith-charts/commit/d5ca8186f294e774b6fff04168efc15906381ea1))

## [0.80.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.79.1...flagsmith-0.80.0) (2026-03-18)


### Features

* Add lifecycle hooks, `terminationGracePeriodSeconds` ([#508](https://github.com/Flagsmith/flagsmith-charts/issues/508)) ([e9f6d2b](https://github.com/Flagsmith/flagsmith-charts/commit/e9f6d2bf294fe3d119e11a55534226f677c1beb5))

## [0.79.1](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.79.0...flagsmith-0.79.1) (2026-03-17)


### Bug Fixes

* **Gateway API:** Fix HTTPRoutes default values ([#501](https://github.com/Flagsmith/flagsmith-charts/issues/501)) ([ccfdf56](https://github.com/Flagsmith/flagsmith-charts/commit/ccfdf56c4f53f68cdf6d0e64158c3ffc025bd43d))


### Dependency Updates

* bump Flagsmith from 2.221.2 to 2.222.0 ([#498](https://github.com/Flagsmith/flagsmith-charts/issues/498)) ([b523f7c](https://github.com/Flagsmith/flagsmith-charts/commit/b523f7ccc9356acb1cd65e6f01fcf7a56754d1fe))

## [0.79.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.78.0...flagsmith-0.79.0) (2026-03-12)


### Features

* add command and args overrides for API and task processor ([#500](https://github.com/Flagsmith/flagsmith-charts/issues/500)) ([3b1b4d2](https://github.com/Flagsmith/flagsmith-charts/commit/3b1b4d2a71a7d7f278aa5dd8929f2385616064fa))


### Dependency Updates

* bump Flagsmith from 2.217.0 to 2.221.2 ([#496](https://github.com/Flagsmith/flagsmith-charts/issues/496)) ([1c2fef2](https://github.com/Flagsmith/flagsmith-charts/commit/1c2fef2ff2692f15618a6ef39631aa6b37027d49))

## [0.78.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.77.3...flagsmith-0.78.0) (2026-03-05)


### Features

* add HTTPRoutes support ([#492](https://github.com/Flagsmith/flagsmith-charts/issues/492)) ([050ccb2](https://github.com/Flagsmith/flagsmith-charts/commit/050ccb2ad9d3197ac8662b4781724ad920fe5682))
* add namespaceOverride support for sub-chart deployments ([#453](https://github.com/Flagsmith/flagsmith-charts/issues/453)) ([9aee239](https://github.com/Flagsmith/flagsmith-charts/commit/9aee239b89c7279d6712ae7764b11ed3fa4d6471))
* Add Prometheus port support for API and task-processor services ([#469](https://github.com/Flagsmith/flagsmith-charts/issues/469)) ([c57eb36](https://github.com/Flagsmith/flagsmith-charts/commit/c57eb36b16e0092ddc3fccb5d98e221c7737d144))


### Bug Fixes

* Use nindent for imagePullSecrets in migrate-db job template ([#485](https://github.com/Flagsmith/flagsmith-charts/issues/485)) ([f1ac72e](https://github.com/Flagsmith/flagsmith-charts/commit/f1ac72e7ca3e902793b65f4ece12eddb64009c30))


### Dependency Updates

* bump Flagsmith from 2.196.3 to 2.210.0 ([#465](https://github.com/Flagsmith/flagsmith-charts/issues/465)) ([4cf0d58](https://github.com/Flagsmith/flagsmith-charts/commit/4cf0d584e5e2a19e33440c74c5990f461508bcea))
* bump Flagsmith from 2.210.0 to 2.211.1 ([#468](https://github.com/Flagsmith/flagsmith-charts/issues/468)) ([5a4aed4](https://github.com/Flagsmith/flagsmith-charts/commit/5a4aed42fe25cabd3d4c79e515e1b04e207a9213))
* bump Flagsmith from 2.211.1 to 2.217.0 ([#486](https://github.com/Flagsmith/flagsmith-charts/issues/486)) ([0f7a71e](https://github.com/Flagsmith/flagsmith-charts/commit/0f7a71e9c53e23f6cefb7198e5e590253505df78))

## [0.77.3](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.77.2...flagsmith-0.77.3) (2025-09-19)


### Bug Fixes

* fetch kubectl from bitnamisecure ([#429](https://github.com/Flagsmith/flagsmith-charts/issues/429)) ([e96b4ec](https://github.com/Flagsmith/flagsmith-charts/commit/e96b4ec7a8b11f76f2b9f2020e7e3527efa92496))

## [0.77.2](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.77.1...flagsmith-0.77.2) (2025-09-18)


### Bug Fixes

* use bitnamilegacy repo for kubectl ([#427](https://github.com/Flagsmith/flagsmith-charts/issues/427)) ([6712f8b](https://github.com/Flagsmith/flagsmith-charts/commit/6712f8b4edd5a9492b7ae19d78c5c2724daba523))


### Dependency Updates

* bump Flagsmith from 2.194.0 to 2.196.0 ([#423](https://github.com/Flagsmith/flagsmith-charts/issues/423)) ([9afd67a](https://github.com/Flagsmith/flagsmith-charts/commit/9afd67aee565ae0d93f3aa0766ff837463707745))
* bump Flagsmith from 2.196.0 to 2.196.3 ([#428](https://github.com/Flagsmith/flagsmith-charts/issues/428)) ([f4126fb](https://github.com/Flagsmith/flagsmith-charts/commit/f4126fbc8faaf2c882264e28658b5d78702f8f06))

## [0.77.1](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.77.0...flagsmith-0.77.1) (2025-08-27)


### Bug Fixes

* use bitnamilegacy repo for postgres and pgbouncer ([#420](https://github.com/Flagsmith/flagsmith-charts/issues/420)) ([fa84b73](https://github.com/Flagsmith/flagsmith-charts/commit/fa84b73e2744fb2178807646ba7565ca01b68a51))


### Dependency Updates

* bump Flagsmith from 2.188.1 to 2.190.0 ([#409](https://github.com/Flagsmith/flagsmith-charts/issues/409)) ([42b23f7](https://github.com/Flagsmith/flagsmith-charts/commit/42b23f7c6e5d1c2bff9a41c8d1068699dacf140d))
* bump Flagsmith from 2.190.0 to 2.191.0 ([#412](https://github.com/Flagsmith/flagsmith-charts/issues/412)) ([bccc3ef](https://github.com/Flagsmith/flagsmith-charts/commit/bccc3ef469692982e8fba17d391602ef0d300557))
* bump Flagsmith from 2.191.0 to 2.193.0 ([#418](https://github.com/Flagsmith/flagsmith-charts/issues/418)) ([e3327b8](https://github.com/Flagsmith/flagsmith-charts/commit/e3327b8275e1f15562e25cbed0e8d67c52b2df86))
* bump Flagsmith from 2.193.0 to 2.194.0 ([#419](https://github.com/Flagsmith/flagsmith-charts/issues/419)) ([a3edf17](https://github.com/Flagsmith/flagsmith-charts/commit/a3edf17aa22ddadb6bf35eea6735b73ea43a7b7e))

## [0.77.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.76.0...flagsmith-0.77.0) (2025-07-28)


### Features

* Support readiness probe overrides for API and Task processor deployments ([#405](https://github.com/Flagsmith/flagsmith-charts/issues/405)) ([8d9d921](https://github.com/Flagsmith/flagsmith-charts/commit/8d9d9219afd21cea54cc66ae66a5528e080aa53f))

## [0.76.0](https://github.com/Flagsmith/flagsmith-charts/compare/flagsmith-0.75.0...flagsmith-0.76.0) (2025-07-25)


### Features

* **initcontainers:** add api volume mounts to init containers to support SSL auth methods that require certs to be mounted ([#392](https://github.com/Flagsmith/flagsmith-charts/issues/392)) ([738425e](https://github.com/Flagsmith/flagsmith-charts/commit/738425ebffaf048d1d6c99c413ed6ab01a3a2b9f))

## [0.75.0](https://github.com/Flagsmith/flagsmith-charts/compare/v0.74.0...v0.75.0) (2025-07-24)


### Features

* `exec` liveness probes ([bd65ebb](https://github.com/Flagsmith/flagsmith-charts/commit/bd65ebbdc269e77e7ff4786f67863ae58f7c2106))
* Add global image options ([86e2007](https://github.com/Flagsmith/flagsmith-charts/commit/86e20079e10afbb937d30e51a3cfaafaf44b5754))
* Automatically generate API and SSE secrets using Jobs. Accept existing SSE secrets ([5565013](https://github.com/Flagsmith/flagsmith-charts/commit/5565013a145f7039877657cd9be6bd447eb7ebea))
* Expose Prometheus metrics. Add `serviceMonitor` option for use with Prometheus Operator ([ad31efe](https://github.com/Flagsmith/flagsmith-charts/commit/ad31efe9b1c8d75aa1bf6e9d5768b92636f27f0d))


### Bug Fixes

* Add all resources to release namespace ([295bc1d](https://github.com/Flagsmith/flagsmith-charts/commit/295bc1d08458ebeb0defe5f7348b75c216bcf1d9))
* Add task processor container port ([c306992](https://github.com/Flagsmith/flagsmith-charts/commit/c306992ab785ccf4db20cb5d81fb3e8321aff055))
* **ci:** Remove publish validation after releasing chart ([2e3e095](https://github.com/Flagsmith/flagsmith-charts/commit/2e3e095ceeaebd9cc0392007cf9725e60d4adae3))
* Fix generating SSE secret ([9000a28](https://github.com/Flagsmith/flagsmith-charts/commit/9000a28af2b9ef5ae181dba88dea68c7076b6873))


### Dependency Updates

* bump Flagsmith from 2.184.0 to 2.188.1 ([#389](https://github.com/Flagsmith/flagsmith-charts/issues/389)) ([52be9d4](https://github.com/Flagsmith/flagsmith-charts/commit/52be9d4685832956bd0dfbdf9560ed3b0b46a1bc))


### Other

* 0.73.0 ([02e513c](https://github.com/Flagsmith/flagsmith-charts/commit/02e513c027705944f4762cd21dc28a3239a4e1ce))
* 0.74.0 ([58e3662](https://github.com/Flagsmith/flagsmith-charts/commit/58e366268e84464872427ec26ae7af54d760ab1c))
