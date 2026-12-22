## [2.1.1](https://github.com/credova/elements/compare/v2.1.0...v2.1.1) (2026-12-22)


### Bug Fixes

* **security:** update dependencies and clear high scan findings [sc-91778] ([#58](https://github.com/credova/elements/issues/58)) ([8ffd31a](https://github.com/credova/elements/commit/8ffd31ab49f1b2edde696e99cc22bdfde233a39e))

# [2.1.0](https://github.com/credova/elements/compare/v2.0.1...v2.1.0) (2026-12-18)


### Bug Fixes

* **security:** bump Next.js to 16.5.2 [sc-91738] ([#59](https://github.com/credova/elements/issues/59)) ([f966734](https://github.com/credova/elements/commit/f966734dbfee3e6bd8d913c83050d20d955a6e3e))


### Features

* ship only SDK code in the packages and export types as types [sc-90330] ([#54](https://github.com/credova/elements/issues/54)) ([2cea6b5](https://github.com/credova/elements/commit/2cea6b5c28f307a78462e2e4c31e0d83023e566e))

## [2.0.1](https://github.com/credova/elements/compare/v2.0.0...v2.0.1) (2026-10-21)


### Bug Fixes

* **deps:** patch Next.js October 2026 security release [sc-90206] ([#32](https://github.com/credova/elements/issues/32)) ([4a128dc](https://github.com/credova/elements/commit/4a128dce8b3da7faa543f855d81908935150ab29))

# [2.0.0](https://github.com/credova/elements/compare/v1.16.1...v2.0.0) (2026-09-28)


### Features

* add update CVC to a saved card ([#30](https://github.com/credova/elements/issues/30)) ([5a6f3b3](https://github.com/credova/elements/commit/5a6f3b3947e734b2637470e6479f2f5d182d13e6))


### BREAKING CHANGES

* PublicSquareInitOptions now accepts only apiUrl and appInfo.

## [1.16.1](https://github.com/credova/elements/compare/v1.16.0...v1.16.1) (2026-08-26)


### Bug Fixes

* default card create environment to TEST when apiKey is a test key ([#29](https://github.com/credova/elements/issues/29)) ([bbb88ea](https://github.com/credova/elements/commit/bbb88ea3df910679af43736a25bf4a2b8207b19c))

# [1.16.0](https://github.com/credova/elements/compare/v1.15.3...v1.16.0) (2026-08-25)


### Features

* add test card for production test mode ([#28](https://github.com/credova/elements/issues/28)) ([d941199](https://github.com/credova/elements/commit/d9411993013a451955c8ec0d3f797e5a03190fa3))

## [1.15.3](https://github.com/credova/elements/compare/v1.15.2...v1.15.3) (2026-08-14)


### Bug Fixes

* **ci:** use fxt-semantic-release app for release token ([#25](https://github.com/credova/elements/issues/25)) ([bf1825e](https://github.com/credova/elements/commit/bf1825e6460bde5c3009c12d56d78b7a152e60a4)), closes [#8](https://github.com/credova/elements/issues/8)

## [1.15.2](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.15.1...v1.15.2) (2026-07-20)


### Bug Fixes

* require billing address and phone number on Apple Pay ([#307](https://github.com/publicsquare-financial/publicsquare-elements/issues/307)) ([528ecc7](https://github.com/publicsquare-financial/publicsquare-elements/commit/528ecc7a864f4c104e5fbc154bbbc61f1f8abd65))

## [1.15.1](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.15.0...v1.15.1) (2026-07-15)


### Bug Fixes

* require phone number for google pay ([#306](https://github.com/publicsquare-financial/publicsquare-elements/issues/306)) ([97f477f](https://github.com/publicsquare-financial/publicsquare-elements/commit/97f477fb087686cb8e4e1e2ee5990cf0c64c3060))

# [1.15.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.14.1...v1.15.0) (2026-07-14)


### Features

* use billing address and shipping address out of google pay sheet ([#305](https://github.com/publicsquare-financial/publicsquare-elements/issues/305)) ([10f8314](https://github.com/publicsquare-financial/publicsquare-elements/commit/10f831477b9e36ae562deb1a770d17c00c52c56e))

## [1.14.1](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.14.0...v1.14.1) (2026-07-09)


### Bug Fixes

* trigger release of Google Pay widget config fixes ([#304](https://github.com/publicsquare-financial/publicsquare-elements/issues/304)) ([881b7e8](https://github.com/publicsquare-financial/publicsquare-elements/commit/881b7e89755a12b96111bc657b6aaaa2d428a11f))

# [1.14.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.13.2...v1.14.0) (2026-07-08)


### Features

* Include API key in GooglePay configuration request headers ([#302](https://github.com/publicsquare-financial/publicsquare-elements/issues/302)) ([6688728](https://github.com/publicsquare-financial/publicsquare-elements/commit/6688728b3b582c443a3ef0b1ca04f4ede6f15a73))

## [1.13.2](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.13.1...v1.13.2) (2026-07-07)

## [1.13.1](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.13.0...v1.13.1) (2026-06-22)


### Bug Fixes

* add environment, challenge_preference and exemption_request_reason in 3DS ([c53e937](https://github.com/publicsquare-financial/publicsquare-elements/commit/c53e93713dd896923980e1e55d1b905310d86444))

# [1.13.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.12.0...v1.13.0) (2026-06-18)


### Features

* clean up API endpoints for payment operations ([#297](https://github.com/publicsquare-financial/publicsquare-elements/issues/297)) ([29aef2d](https://github.com/publicsquare-financial/publicsquare-elements/commit/29aef2d944ba1175e19e8b6830ca2f9ef49cd317))

# [1.12.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.11.0...v1.12.0) (2026-06-16)


### Features

* add ThreeDSChallenge element ([fa40e68](https://github.com/publicsquare-financial/publicsquare-elements/commit/fa40e6808272910caac9207a6fcba7ff420cb1a3))

# [1.11.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.10.0...v1.11.0) (2026-04-28)


### Bug Fixes

* revert basis-theory versions ([bad61e7](https://github.com/publicsquare-financial/publicsquare-elements/commit/bad61e794409c52e10ac8b8e85ca09534b33e0fc))


### Features

* revert BT migration ([a920503](https://github.com/publicsquare-financial/publicsquare-elements/commit/a920503ca004976b1824f1afe672cb852cfff353))


### Reverts

* Revert bt elements migration ([#289](https://github.com/publicsquare-financial/publicsquare-elements/issues/289)) ([305f440](https://github.com/publicsquare-financial/publicsquare-elements/commit/305f440235a86f914b0a79ba63df495ba59f84aa))

## [1.9.11](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.10...v1.9.11) (2026-04-14)


### Bug Fixes

* Update dependencies to address security vulnerabilities ([#268](https://github.com/publicsquare-financial/publicsquare-elements/issues/268)) ([684242b](https://github.com/publicsquare-financial/publicsquare-elements/commit/684242bc18b09b0cc4e85293a19b7940da08dc2a))

## [1.9.10](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.9...v1.9.10) (2026-03-20)


### Bug Fixes

* remove trivy ([#250](https://github.com/publicsquare-financial/publicsquare-elements/issues/250)) ([7f6ae26](https://github.com/publicsquare-financial/publicsquare-elements/commit/7f6ae269449758e97ef49078d33ec44d3420b9fe))

## [1.9.9](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.8...v1.9.9) (2026-03-18)


### Bug Fixes

* Update configuration for Test Tenant environment ([#245](https://github.com/publicsquare-financial/publicsquare-elements/issues/245)) ([7c48ab1](https://github.com/publicsquare-financial/publicsquare-elements/commit/7c48ab1b06425ebf577616a14e8d688786d2d339))

## [1.9.8](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.7...v1.9.8) (2026-03-13)


### Bug Fixes

* **deps:** bump dependencies to address vulnerabilities ([1a61eda](https://github.com/publicsquare-financial/publicsquare-elements/commit/1a61eda02e034b83192019530efd0e9ffa1149ea))

## [1.9.7](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.6...v1.9.7) (2026-03-12)


### Bug Fixes

* bump dependencies ([0d56fd8](https://github.com/publicsquare-financial/publicsquare-elements/commit/0d56fd8ffb8f7962996021c220a5b80e7044c177))
* **deps:** bump dependencies to address vulnerabilities ([70f9682](https://github.com/publicsquare-financial/publicsquare-elements/commit/70f9682f78004bf62d9fc96c3b2bb8dc92b6593a))

## [1.9.6](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.5...v1.9.6) (2026-01-05)


### Bug Fixes

* bump dependencies ([#208](https://github.com/publicsquare-financial/publicsquare-elements/issues/208)) ([498e14d](https://github.com/publicsquare-financial/publicsquare-elements/commit/498e14d21d3eb3edf7dbc1182087a7255f58443c))

## [1.9.5](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.4...v1.9.5) (2025-12-17)


### Bug Fixes

* bump dependencies and fix next vulnerability ([5455b60](https://github.com/publicsquare-financial/publicsquare-elements/commit/5455b60ad0f6a6b906ec6078fa661d138029408c))

## [1.9.4](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.3...v1.9.4) (2025-09-25)


### Bug Fixes

* update Google Pay data payload ([7ea25bf](https://github.com/publicsquare-financial/publicsquare-elements/commit/7ea25bf1ce07f8073185c4d3c3fb98dfe264f2e8))

## [1.9.3](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.2...v1.9.3) (2025-09-12)


### Bug Fixes

* save bank account id to bank verification flow ([01210a2](https://github.com/publicsquare-financial/publicsquare-elements/commit/01210a2508f137c03196ee01d4b89ece93f5f2fa))

## [1.9.2](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.1...v1.9.2) (2025-09-05)


### Bug Fixes

* add Google Pay configuration fields ([e8bc858](https://github.com/publicsquare-financial/publicsquare-elements/commit/e8bc8587ab7fb785b99fba3f3750168badcb11b8))

## [1.9.1](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.9.0...v1.9.1) (2025-09-03)


### Bug Fixes

* add onClick handler to GooglePay button ([ef1b07b](https://github.com/publicsquare-financial/publicsquare-elements/commit/ef1b07bb020ebb7ff4152a3f40838b7e315eb9b4))

# [1.9.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.8.0...v1.9.0) (2025-08-29)


### Features

* add Google Pay element ([797078a](https://github.com/publicsquare-financial/publicsquare-elements/commit/797078a03b96405824be5bd44bae7776a0b494bb))

# [1.8.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.7.1...v1.8.0) (2025-07-26)


### Features

* add JS Apple Pay button ([ec01eb0](https://github.com/publicsquare-financial/publicsquare-elements/commit/ec01eb06543ea8c4fc9c98c5acc19fcc21edc401))

## [1.7.1](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.7.0...v1.7.1) (2025-07-22)


### Bug Fixes

* export Apple Pay types in React SDK ([b7677a4](https://github.com/publicsquare-financial/publicsquare-elements/commit/b7677a4a6e9e3f697d0f69c12ef283c41b21f8ea))

# [1.7.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.6.1...v1.7.0) (2025-07-22)


### Features

* add apple pay client to js sdk ([914a5cb](https://github.com/publicsquare-financial/publicsquare-elements/commit/914a5cb25cadea6ea5e85fe02587b2cb7b7e12a3))

## [1.6.1](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.6.0...v1.6.1) (2025-07-21)


### Bug Fixes

* bump elements dependency ([e175526](https://github.com/publicsquare-financial/publicsquare-elements/commit/e175526a80d76181e321974c631818ab511c97e9))

# [1.6.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.5.0...v1.6.0) (2025-07-21)


### Features

* add bank account validation and Apple Pay button elements ([cc503f3](https://github.com/publicsquare-financial/publicsquare-elements/commit/cc503f3e7df9f5147bf1394c0f2cebe7874e72db))

# [1.5.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.4.0...v1.5.0) (2025-07-21)


### Features

* add bank verification and Apple Pay button elements ([34c0867](https://github.com/publicsquare-financial/publicsquare-elements/commit/34c08674f080e271ccae6103132c15bea933772d))

# [1.4.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.3.0...v1.4.0) (2025-02-10)


### Features

* add bank account elements ([4a35512](https://github.com/publicsquare-financial/publicsquare-elements/commit/4a355121a632e5737df4ccde9f003a6f148ed330))

# [1.3.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.2.1...v1.3.0) (2025-01-27)


### Features

* dont push beta version to default js.publicsquare.com ([#67](https://github.com/publicsquare-financial/publicsquare-elements/issues/67)) ([6f994a8](https://github.com/publicsquare-financial/publicsquare-elements/commit/6f994a822a9509cc24affb457bd7c22a9dc50bb8))

## [1.2.1](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.2.0...v1.2.1) (2024-09-14)


### Bug Fixes

* bump dependencies and js elements reference ([2ace4f7](https://github.com/publicsquare-financial/publicsquare-elements/commit/2ace4f7e3478453fc321d4c31402a61b992c2bd1))

# [1.2.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.1.2...v1.2.0) (2024-09-14)


### Features

* rename elements ([a946cea](https://github.com/publicsquare-financial/publicsquare-elements/commit/a946cea7b38c7e6a7ffd9a4c1991882f08bdbf0f))

## [1.1.2](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.1.1...v1.1.2) (2024-08-08)


### Bug Fixes

* type export error, bump versions ([#26](https://github.com/publicsquare-financial/publicsquare-elements/issues/26)) ([c730497](https://github.com/publicsquare-financial/publicsquare-elements/commit/c730497540f2c98da556984ae9f1b78a3449dc86))

## [1.1.1](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.1.0...v1.1.1) (2024-08-08)


### Bug Fixes

* js-sdk for <script /> tags ([#25](https://github.com/publicsquare-financial/publicsquare-elements/issues/25)) ([6fca433](https://github.com/publicsquare-financial/publicsquare-elements/commit/6fca433a32b5ce81825481f6cb30c1bc1a6961c5))

# [1.1.0](https://github.com/publicsquare-financial/publicsquare-elements/compare/v1.0.0...v1.1.0) (2024-06-30)


### Features

* update readme ([be55540](https://github.com/publicsquare-financial/publicsquare-elements/commit/be55540a556c7417114487918b25315e15679268))

# 1.0.0 (2024-06-28)


### Features

* initial release ([a0ec752](https://github.com/publicsquare-financial/publicsquare-elements/commit/a0ec752f52c90cfd59afb0d1e64a2d5c75247845))
