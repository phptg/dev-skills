# Composer Dependency Analyser

## Composer

- `shipmonk/composer-dependency-analyser` in `tools/composer-dependency-analyser/composer.json`, a bin namespace
  of `bamarni/composer-bin-plugin` (see `bamarni-bin-plugin.md`); configuration in `composer-dependency-analyser.php`
- The root `composer.json` has the `dependency-analyser` script (`composer-dependency-analyser`)

## CI: composer-dependency-analyser.yml

Runs Composer Dependency Analyser (`composer-dependency-analyser.php` in the repository root).
Common workflow rules are in `ci.md`.

- The matrix must include all PHP versions supported by the package, see `ci.md`

```yaml
name: Composer Dependency Analyser

on:
  push:
    branches: [ 'master' ]
    paths: &paths
      - 'src/**'
      - 'tests/**'
      - 'composer-dependency-analyser.php'
      - 'tools/composer-dependency-analyser/composer.json'
      - 'composer.json'
      - '.github/workflows/composer-dependency-analyser.yml'
  pull_request:
    paths: *paths

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  composer-dependency-analyser:
    name: PHP ${{ matrix.php }}-${{ matrix.os }}

    runs-on: ${{ matrix.os }}

    strategy:
      matrix:
        os:
          - ubuntu-latest
        php:
          - "8.2"
          - "8.3"
          - "8.4"
          - "8.5"
          - "8.6"

    steps:
      - name: Checkout
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Install PHP with extensions
        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # v2
        with:
          php-version: ${{ matrix.php }}
          coverage: none

      - name: Install Composer dependencies
        uses: ramsey/composer-install@65e4f84970763564f46a70b8a54b90d033b3bdda # 4.0.0

      - name: Check dependencies
        run: vendor/bin/composer-dependency-analyser
```
