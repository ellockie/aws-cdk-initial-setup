# Changelog

All notable changes to this project are documented here.
This project follows [Semantic Versioning](https://semver.org).

## [Unreleased]

### Changed
- The project is now shown as "AWS CDK Initial Setup" in the launcher.
- `.project_config.yml` follows config standard v4 (`run_command` says what runs).

## [0.1.2] - 2026-12-21

### Security
- Upgrade `jest` to 30.x, `ts-jest` and `@types/jest`, and override `glob` and `minimatch` to patched versions, clearing the remaining moderate Dependabot alerts (`npm audit` reports 0 vulnerabilities).

## [0.1.1] - 2026-12-21

### Security
- Upgrade `aws-cdk-lib` to 2.279.x, `aws-cdk` to 2.1151.x and `constructs` to 10.8.x, fixing the open Dependabot alerts in CDK and its bundled dependencies.
- Patch vulnerable transitive dependencies (`cross-spawn`, `brace-expansion`, `fast-uri`, `handlebars`, `js-yaml`, `browserslist`, `diff`, `@babel/core`).
