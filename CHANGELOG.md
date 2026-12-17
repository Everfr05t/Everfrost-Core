# Changelog

All notable changes to Everfrost Core will be documented in this file.

Everfrost Core follows semantic versioning. Stable releases may also receive a
codename within the Everfrost theme.

# Changelog

This changelog tracks the evolution of Rimestone,
formerly known as Everfrost Core.

Rimestone uses Semantic Versioning. Major releases
receive a codename inspired by the Everfrost universe.

## [v2.0.0] - Winterborn 2026-12-17

The second major release introduces Rimestone as
the independent identity of Everfrost Core.

### Changed

- Renamed Everfrost Core to Rimestone.
- Renamed the GitHub repository.
- Updated project branding and documentation.
- Updated Composer package metadata.
- Updated PHP namespaces and autoload configuration.
- Updated test namespaces and configuration.

### Security

- Updated PHPUnit to address a security advisory.
- Updated Symfony Filesystem to address a security advisory.

### Breaking Changes

- The Composer package is now `everfrost/rimestone`
  instead of `everfrost/core`.
- The root namespace is now `Everfrost\Rimestone`
  instead of `Everfrost\Core`.

### Migration

- Replace the former Composer dependency.
- Update namespace declarations and imports.
- Regenerate Composer autoload files.
- Run the application test suite.

## [1.0.1] - Iceheart - 2026-10-13

Maintenance release preparing Everfrost Core for public Composer distribution.

### Changed

- Improved Composer package metadata.
- Added Packagist-oriented package keywords.
- Added Composer installation instructions to the README.
- Optimized Git archive exports for Composer distributions.

### Fixed

- Corrected the package license metadata to Mozilla Public License 2.0.
- Added the missing MPL-2.0 license file to the public release.

## [1.0.0] - Iceheart - 2026-10-12

First stable release of Everfrost Core.

### Added

- `Project` and `ProjectId` domain models.
- `Environment`, `EnvironmentId`, and `EnvironmentKey` domain models.
- `Infrastructure` and `InfrastructureId` domain models.
- `Capability` and `CapabilitySet` domain models.
- Capability-based infrastructure feature detection.
- PHP 8.4+ support.
- PHPUnit test suite.
- PHPStan level 10 static analysis.
- PER-CS coding standards.
- Released under the Mozilla Public License 2.0.

### Architecture

- Infrastructure behavior is modeled through capabilities rather than rigid
  infrastructure types.
- The Core remains independent from deployment, backup, monitoring, adapters,
  agents, persistence, HTTP, and provider-specific implementations.
