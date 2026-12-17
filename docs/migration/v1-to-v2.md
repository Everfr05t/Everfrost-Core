# Migrating from Iceheart to Winterborn

Rimestone 2.0 replaces Everfrost Core 1.x.

## Composer package

Remove the previous dependency and install Rimestone.

```bash
composer remove everfrost/core --no-update
composer require everfrost/rimestone:^2.0
```

## PHP namespaces

Replace all references to the previous root namespace.

Before:

```php
use Everfrost\Core\Domain\Project;
```

After:

```php
use Everfrost\Rimestone\Domain\Project;
```

Apply the same change to namespace declarations,
imports and fully qualified class names.

## Verification

```bash
composer dump-autoload --optimize
composer validate --strict
```

Run the application test suite and static analysis
to ensure compatibility with Rimestone 2.0.
