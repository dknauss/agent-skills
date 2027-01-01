# Running the check in CI and locally

## GitHub Actions step

```yaml
  security:
    name: WordPress security rules
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          coverage: none
          tools: composer
      - run: composer install --no-interaction --no-progress
      - run: composer security
```

PHPCS exits 1 for warnings and 2 for errors. Leave `ignore_warnings_on_exit` unset so VariableAnalysis warnings fail the build.

## Local run (no CI, or CI is blocked)

```bash
composer install
composer security
```

Run it from the repo root: `<file>` paths in the ruleset are relative to it.

## When standards aren't installed

`dealerdirect/phpcodesniffer-composer-installer` sets `installed_paths` as a Composer plugin. Plugins don't run as root without `COMPOSER_ALLOW_SUPERUSER=1`, or with `--no-plugins`, and PHPCS then lists only its built-in standards. Set the paths by hand:

```bash
vendor/bin/phpcs --config-set installed_paths \
vendor/wp-coding-standards/wpcs,vendor/phpcsstandards/phpcsutils,vendor/phpcsstandards/phpcsextra,\
vendor/phpcompatibility/php-compatibility,vendor/phpcompatibility/phpcompatibility-wp,\
vendor/phpcompatibility/phpcompatibility-paragonie,vendor/automattic/vipwpcs,\
vendor/sirbrillig/phpcs-variable-analysis
vendor/bin/phpcs -i
```

This writes to `vendor/squizlabs/php_codesniffer/CodeSniffer.conf`, so it lasts until `vendor/` is reinstalled.

## Reporting a local run on a PR

When CI couldn't run, say on the PR which checks ran locally, on which PHP version, against which commit (and whether it was merged with the current base), and which were skipped and why.
