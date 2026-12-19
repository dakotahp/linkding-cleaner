# Changelog

## [0.3.5](https://github.com/dakotahp/linkding-cleaner/compare/v0.3.4...v0.3.5) (2026-12-19)


### Bug Fixes

* **deps:** bump Go toolchain to 1.26.12 ([b3a1862](https://github.com/dakotahp/linkding-cleaner/commit/b3a186217e35b0c9d6ac5b5c72c7cdfd63aa7e55))

## [0.3.4](https://github.com/dakotahp/linkding-cleaner/compare/v0.3.3...v0.3.4) (2026-11-12)


### Bug Fixes

* build with Go 1.26.11 for net/http fix (GO-2026-6859) ([9d9e86b](https://github.com/dakotahp/linkding-cleaner/commit/9d9e86be58ce2fd133743425133d2b5b33b6eb46))
* build with Go 1.26.11 for net/http fix (GO-2026-6859) ([54172b3](https://github.com/dakotahp/linkding-cleaner/commit/54172b376c31a9eeab41da2d6ecca8c10afdf702))

## [0.3.3](https://github.com/dakotahp/linkding-cleaner/compare/v0.3.2...v0.3.3) (2026-10-23)


### Bug Fixes

* build with Go 1.26.10 for crypto/x509 fix (GO-2026-6809) ([0e70f2e](https://github.com/dakotahp/linkding-cleaner/commit/0e70f2ea189fcc378cfb3d522cc563e8dbaee7df))
* use install_steps for the Homebrew cask hook ([8188522](https://github.com/dakotahp/linkding-cleaner/commit/818852254f503318d45cd88905c7e6786fb62f4b))

## [0.3.2](https://github.com/dakotahp/linkding-cleaner/compare/v0.3.1...v0.3.2) (2026-10-14)


### Bug Fixes

* build with Go 1.26.9 to pick up standard library security fixes ([ff3bec5](https://github.com/dakotahp/linkding-cleaner/commit/ff3bec5a91f3568dabcf704345ef73d7c9f9080b))
* build with Go 1.26.9 to pick up standard library security fixes ([fcb44ed](https://github.com/dakotahp/linkding-cleaner/commit/fcb44ed0261aede31658dbeafe843c736563eb01))

## [0.3.1](https://github.com/dakotahp/linkding-cleaner/compare/v0.3.0...v0.3.1) (2026-09-28)


### Bug Fixes

* build with Go 1.26.8 to pick up standard library security fixes ([3aee6e7](https://github.com/dakotahp/linkding-cleaner/commit/3aee6e7bbf430ac1c179df9ff0064e5e72fdc93f))
* publish a Homebrew cask so brew install works ([a7b3cba](https://github.com/dakotahp/linkding-cleaner/commit/a7b3cbab64632c4b2c4f2254dea316a24059515e))
* publish a Homebrew cask so brew install works ([544e639](https://github.com/dakotahp/linkding-cleaner/commit/544e6394589e82a6b9e643d9ae9627dfc49a412c))

## [0.3.0](https://github.com/dakotahp/linkding-cleaner/compare/v0.2.0...v0.3.0) (2026-09-28)


### Features

* add bubbletea progress model ([8a16ce0](https://github.com/dakotahp/linkding-cleaner/commit/8a16ce06c11ec6476819db30a6ca1ff4b1e24fee))
* add README banner ([fa47efb](https://github.com/dakotahp/linkding-cleaner/commit/fa47efbb34461f33221b2e2f2b04b46532d8f469))
* archive 410 Gone and, optionally, dead domains ([a79d56e](https://github.com/dakotahp/linkding-cleaner/commit/a79d56e9aebd6435195765407fd158b0b6a99cad))
* archive 410 Gone and, optionally, dead domains ([df1de75](https://github.com/dakotahp/linkding-cleaner/commit/df1de757fbb382ebe2e9a44c65b268846b697942))
* wire progress bar and elapsed time into run() ([9560025](https://github.com/dakotahp/linkding-cleaner/commit/9560025357411f8ce805264240c708093fc7f1f9))


### Bug Fixes

* add right margin to banner status bars ([d1f23e9](https://github.com/dakotahp/linkding-cleaner/commit/d1f23e9033509f31993e3788f2dfcaf5af2ed541))
* avoid false 404s and tighten concurrency ([ee116e5](https://github.com/dakotahp/linkding-cleaner/commit/ee116e5298a910c22f66a19c5c7b344b88b5d249))
* avoid false 404s and tighten concurrency ([5dc0690](https://github.com/dakotahp/linkding-cleaner/commit/5dc06905fa637f9c2452996acc446386a2c51edd))
* clear progress bar from terminal when checking completes ([481ea5a](https://github.com/dakotahp/linkding-cleaner/commit/481ea5aa3590b047ea0f05382ee3edc9b5704496))
* correct progress bar width calculation to prevent counter truncation ([cc6dbf1](https://github.com/dakotahp/linkding-cleaner/commit/cc6dbf14f79467698f2ca3dd01a0b35b15310aee))
* pin go directive back to 1.24.0 (golangci-lint built with Go 1.24) ([334c91d](https://github.com/dakotahp/linkding-cleaner/commit/334c91d8152f5a16417957d4307727505703bfa4))
