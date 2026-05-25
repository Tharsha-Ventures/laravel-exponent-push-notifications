# AGENTS.md

## Cursor Cloud specific instructions

This is a **PHP/Composer Laravel package** (not a standalone application). It provides an Expo push notification channel for Laravel's notification system.

### Running Tests

```bash
composer test
```

This runs `vendor/bin/phpunit` against the test suite in `tests/`. Tests use SQLite (file at `tests/temp/database.sqlite`) via Orchestra Testbench — no external database server is needed.

**Known issue:** 4 tests in `ExpoControllerTest` fail with PHPUnit 11 because `availableRepositories()` data provider is not static. This is a pre-existing codebase issue, not an environment problem. The remaining 11 tests pass.

### Linting

No local lint tooling is configured. The project uses external CI services (StyleCI with the `laravel` preset, Scrutinizer) for code quality checks. The `CONTRIBUTING.md` references PSR-2 coding standard.

### Key Directories

- `src/` — Package source code (channel, message builder, controller, service provider, repositories)
- `tests/` — PHPUnit tests using Orchestra Testbench
- `config/` — Publishable Laravel config
- `migrations/` — Publishable database migration stub
