# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/)
and this project adheres to [Semantic Versioning](https://semver.org/).

## 4.0.4

### Changed

- Test on Node.js 26 as well as 22 and 24, and use it to build and publish.

## 4.0.3

### Changed

- Set Node up with the shared setup action in every workflow; CI runs on pushes and PRs to master and `ver/**` only. Rename the workflows as they show on the Actions tab (CI, Cut version, Publish) with readable run titles; one version cut at a time, with a required version input; the version tag is pushed only together with its branch (`git push --atomic`); publishing installs `npm@^11` instead of `npm@latest`; every job has a timeout.
- Pin workflow runners to `ubuntu-24.04`.
- Harden the deploy workflows.
- Update GitHub Actions to Node.js 24 runtimes.

## [4.0.1] / 2026-05-31

### Changed

- Migrate package and dependencies from `@meltwater` to `@pureskillgg` scope.
- Update GitHub Actions workflows and lock file.

## [4.0.0] / 2022-04-03

### Changed

- Update to awilix v7.

## [3.0.0] / 2022-02-15

### Changed

- (**Breaking**) Update to AWS SDK version 3.
  If you are passing in an SQS Client it must now
  come from @aws-sdk/client-sqs.
- Update to mlabs-logger v9.
- Update to awilix v6.

## [2.1.0] / 2021-06-03

### Added

- Register `execId` in container.
- `reqId` to message attributes.

### Changed

- Default value for `attributeNames` is now `['All']`.
- Default value for `messageAttributeNames` is now `['All']`.
- Read `reqId` from message attributes first.

### Fixed

- `reqId` not added to message body.

## [2.0.0] / 2021-01-03

### Added

- Publish as both ES and CommonJS module.

### Changed

- (**Breaking**) Use Conditional Exports to provide ES or CommonJS module.
  Cannot import or require internal paths.
- (**Breaking**) Drop support for Node.js versions before 12.13.0.

## [1.5.1] / 2020-11-17

### Changed

- Update all dependencies and test on Node Fermium.
- License to MIT.

## [1.5.0] / 2020-06-17

### Changed

- Update all dependencies.

## [1.4.0] / 2020-04-14

### Added

- Register new function for message processor:
  `startUpdatingVisibilityTimeout`.

## [1.3.1] / 2020-04-13

### Fixed

- Default QueueUrl missing when `clientOptions` passed.

## [1.3.0] / 2020-04-13

### Added

- Register `receiptHandle` in scoped container.
- Pass message object as third argument to processor.

### Fixed

- Docs incorrectly stated the message object is
  passed as second argument to processor,
  but in actuality the scoped Awilix container is passed.

## [1.2.0] / 2020-04-13

### Added

- Pass `QueueUrl` as default param to SQS client.

### Changed

- Update all dependencies.

## [1.1.0] / 2020-03-19

### Changed

- Update all dependencies.

## 1.0.0 / 2019-05-21

- Initial release.

[Unreleased]: https://github.com/meltwater/mlabs-aws/compare/v4.0.1...HEAD
[4.0.1]: https://github.com/meltwater/mlabs-aws/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/meltwater/mlabs-aws/compare/v3.0.0...v4.0.0
[3.0.0]: https://github.com/meltwater/mlabs-aws/compare/v2.1.0...v3.0.0
[2.1.0]: https://github.com/meltwater/mlabs-aws/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/meltwater/mlabs-aws/compare/v1.5.1...v2.0.0
[1.5.1]: https://github.com/meltwater/mlabs-aws/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/meltwater/mlabs-aws/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/meltwater/mlabs-aws/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/meltwater/mlabs-aws/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/meltwater/mlabs-aws/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/meltwater/mlabs-aws/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/meltwater/mlabs-aws/compare/v1.0.0...v1.1.0
