# Rimestone

The foundation beneath everything.

Rimestone is the foundational domain library of the Everfrost ecosystem.

> Current stable release: **v2.0.0 — Winterborn**

It provides the fundamental domain models, value objects, invariants and
contracts used by Everfrost components.

## Scope

Rimestone currently models:

- Projects
- Environments
- Infrastructures
- Capabilities

## Non-goals

Rimestone does not implement:

- deployment
- backups
- monitoring
- infrastructure adapters
- infrastructure agents
- persistence
- HTTP APIs
- authentication
- billing
- client-specific business logic

Infrastructure-specific operations belong to adapters and agents.

Application orchestration belongs to IvoryHall.

## Releases

Rimestone follows semantic versioning.

| Version | Codename | Product |
|---------|----------|---------|
| 2.x | Winterborn | Rimestone |
| 1.x | Iceheart | Everfrost Core |

See [CHANGELOG.md](CHANGELOG.md) for release history.

## Migration

Migrating from Everfrost Core?

See the [migration guide](docs/migration/v1-to-v2.md).

## License

Rimestone is licensed under the Mozilla Public License 2.0.

See [LICENSE](LICENSE) for details.

## Requirements

- PHP 8.4+
- Composer 2

## Development

Install dependencies:

```bash
composer install
```

Run tests:

```bash
composer test
```

Run static analysis:

```bash
composer analyse
```

Check coding standards:

```bash
composer lint
```

Run all checks:

```bash
composer check
```

Automatically fix coding-style issues:

```bash
composer fix
```

## Installation

Install Rimestone with Composer:

```bash
composer require everfrost/rimestone
```
