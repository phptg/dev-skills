# Code Style

Code style is maintained with [PHP CS Fixer](https://cs.symfony.com/) and [Rector](https://getrector.com/).

## Composer

- `friendsofphp/php-cs-fixer` in `tools/php-cs-fixer/composer.json`, configuration in `.php-cs-fixer.dist.php`
- `rector/rector` in `tools/rector/composer.json`, always the newest release (see Rector below), configuration in
  `rector.php`
- Both are bin namespaces of `bamarni/composer-bin-plugin`, see `bamarni-bin-plugin.md`
- The root `composer.json` has the `cs-fix` script (`php-cs-fixer fix`) and the `rector` script (`rector`)

## Rector

- Rector is always on its newest release: whenever `rector.php` or `tools/rector/composer.json` is touched, update it
  first. Set `rector/rector` in `tools/rector/composer.json` to the newest release, e.g. `^2.9.2` — it is the first
  version listed by `composer show -a rector/rector` — and run `composer bin rector update`
- Then run `vendor/bin/rector process --dry-run` and adapt `rector.php` to the new version. Rector itself tells what
  is outdated: a skipped rule that no longer exists is an error, a skipped rule that is never registered (dropped
  from the PHP set) is a warning; remove both from `withSkip()`. A configured rule that no longer exists must be
  removed from `withConfiguredRule()` as well. Apply the fixes Rector proposes with `vendor/bin/rector process`
- CI installs the newest release allowed by the constraint on every run, since the namespace has no lock file, so a
  rule dropped by a new release turns the Code Style workflow red until `rector.php` is fixed

Example `rector.php`:
```php
return RectorConfig::configure()
    ->withPaths([
        __DIR__ . '/src',
        __DIR__ . '/tests',
    ])
    ->withPhpSets(php82: true)
    ->withSkip([
        ClosureToArrowFunctionRector::class,
        ClassPropertyAssignToConstructorPromotionRector::class,
    ]);
```

## CI: code-style.yml

Runs PHP CS Fixer and Rector on a pull request and pushes the fixes back to the pull request branch.
Common workflow rules are in `ci.md`.

```yaml
name: Code Style

on:
  pull_request:
    paths:
      - 'src/**'
      - 'tests/**'
      - '.php-cs-fixer.dist.php'
      - 'rector.php'
      - 'tools/php-cs-fixer/composer.json'
      - 'tools/rector/composer.json'
      - 'composer.json'
      - '.github/workflows/code-style.yml'

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  cs:
    name: PHP CS Fixer + Rector
    runs-on: ubuntu-latest
    permissions:
      contents: write # needed to push auto-fixed commits back to the PR branch
    steps:
      - name: Checkout code
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          ref: ${{ github.head_ref }}
          repository: ${{ github.event.pull_request.head.repo.full_name }}
          persist-credentials: false

      - name: Install PHP
        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # v2
        with:
          php-version: 8.2
          tools: composer:v2
          coverage: none

      - name: Install Composer dependencies
        uses: ramsey/composer-install@65e4f84970763564f46a70b8a54b90d033b3bdda # 4.0.0

      - name: Run PHP CS Fixer
        run: composer cs-fix

      - name: Run Rector
        run: ./vendor/bin/rector

      - name: Commit changes
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          HEAD_REF: ${{ github.head_ref }}
          REPOSITORY: ${{ github.repository }}
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add '*.php'
          git diff --staged --quiet || git commit -m "Apply PHP CS Fixer and Rector changes (CI)"
          git push "https://x-access-token:${GITHUB_TOKEN}@github.com/${REPOSITORY}.git" "HEAD:${HEAD_REF}"
```
