---
name: wp-phpcs-security
description: "Use when adding or tuning a bug-finding PHP_CodeSniffer check in a WordPress plugin or theme: a security-only WPCS ruleset (escaping, nonces, prepared SQL, i18n, PHP compatibility) plus VariableAnalysis for unused and undefined variables, a composer script, CI wiring, and running it locally when CI can't."
compatibility: "Targets WordPress 6.9+ (PHP 7.2.24+). Requires Composer, PHP_CodeSniffer 3.x, WPCS 3.1+, PHPCompatibilityWP 2.1+; VariableAnalysis 2.11+ (bundled with VIPCS 3)."
---

# WP PHPCS security check

A small PHPCS ruleset that only turns on rules that find bugs. Formatting rules are left out on purpose: they find nothing, touch every file, and bury the real hits. This is the check to add to a repo that has no PHPCS, or to run beside a formatting standard (10up-Default, HM, WordPress-Core) a repo already uses.

## When to use

- A plugin or theme has no PHPCS, or only formatting rules, and you want security checks in CI.
- Adding VariableAnalysis (unused / undefined variables) to an existing PHPCS check.
- PHPCS reports "standard not installed" or "file does not exist" in a cloud or root environment.
- CI can't run (billing, outage) and the same check has to run locally before a merge.

Not for: reviewing code by hand for security (use `wp-secure-code`), or PHPStan setup (use `wp-phpstan`).

## Inputs required

- `wp-project-triage` output (plugin, theme, or both; Composer present?).
- The project's text domain and `Requires PHP` (plugin header or theme `style.css`).
- First-party PHP paths (e.g. `plugin.php`, `includes/`, `src/`, `blocks/`, `patterns/`, `functions.php`, `inc/`).
- Whether adding Composer dev dependencies and a CI step is allowed.

## Procedure

### 0) Check what's already there

- Look for `phpcs.xml`, `phpcs.xml.dist`, `.phpcs.xml.dist`, a `composer` script that runs `phpcs`, and a CI step.
- If a ruleset exists, add to it; don't replace a standard the repo already relies on.

### 1) Add dev dependencies

```json
"require-dev": {
    "dealerdirect/phpcodesniffer-composer-installer": "^1.0",
    "wp-coding-standards/wpcs": "^3.1",
    "phpcompatibility/phpcompatibility-wp": "^2.1",
    "automattic/vipwpcs": "^3.0"
},
"scripts": {
    "security": "phpcs"
},
"config": {
    "allow-plugins": { "dealerdirect/phpcodesniffer-composer-installer": true }
}
```

`automattic/vipwpcs` already requires `sirbrillig/phpcs-variable-analysis`. Without VIPCS, require `sirbrillig/phpcs-variable-analysis` directly.

### 2) Add the ruleset

Copy `references/ruleset-template.xml` to `phpcs.xml.dist` and fill in:

- `<file>` entries: first-party PHP only. Exclude `vendor/`, `node_modules/`, build output.
- the text domain in `WordPress.WP.I18n`.
- `testVersion` from `Requires PHP` (e.g. `8.3-`).

See `references/variable-analysis.md` for the VariableAnalysis settings and why.

### 3) First run and triage

- `composer install && composer security`
- Fix real hits in code. For a hit that's correct as written, add a line-level `// phpcs:ignore Sniff.Code -- reason` with the reason. Never blanket-ignore a file or a whole sniff to get green.
- For VariableAnalysis, expect mostly false positives on a first run; tune with the narrow settings in the reference, not ignores.

### 4) Wire into CI

Add a step after `composer install` that runs `composer security`. PHPCS exits non-zero on warnings as well as errors, so new hits fail the build. See `references/ci-and-local.md`.

## Verification

- `composer security` exits 0 on the branch.
- A planted bug fails it: e.g. `echo $_GET['x'];` (EscapeOutput + ValidatedSanitizedInput) and an unused `$tmp = 1;` inside a function (VariableAnalysis).
- `vendor/bin/phpcs -i` lists WordPress, PHPCompatibilityWP, WordPressVIPMinimum and VariableAnalysis.

## Failure modes / debugging

- "The installed coding standards are MySource, PEAR..." (no WordPress): Composer plugins didn't run (common as root or with `--no-plugins`). Set paths by hand; see `references/ci-and-local.md`.
- `ERROR: The file "x.php" does not exist`: `<file>` paths are relative to where phpcs runs; run from the repo root, or the standard was passed with `--standard` from another directory.
- Hundreds of `UnusedVariable` on hook callbacks: `allowUnusedFunctionParameters` isn't set.
- `UndefinedVariable` for `$attributes`, `$content`, `$block` in block `render.php`, or `$args` / `$assoc_args` in WP-CLI eval files: WordPress supplies them. Exclude that one code for those paths (reference has the snippet).
- `RemoteRequestTimeout` misses a timeout: the VIP sniff only reads literal numbers, not constants or filtered values.
- A `phpcs:ignore` above a multi-line `wp_remote_get()` call doesn't silence `RemoteRequestTimeout`: the hit is on the `'timeout' =>` line, so put the ignore directly above that array element.
- `composer security` aborts as root with "no plugin should be loaded if running as super user": set `COMPOSER_ALLOW_SUPERUSER=1` for `install` and the script, or set `installed_paths` by hand.
- Themes or plugins that deploy from git: add `composer.json` and `phpcs.xml.dist` to `.gitattributes` `export-ignore` and `vendor/` to `.gitignore`, so dev files don't ship.

## Escalation

- Ask before adding Composer dev dependencies or a CI step to a repo that has neither.
- Ask before turning on formatting standards (WordPress-Core, 10up-Default, HM): they reformat every file and are a separate decision.
- A security hit you can't confirm is a false positive stays open for a human to decide.

## Credits

VariableAnalysis is by Sam Graham and Payton Swick ([sirbrillig/phpcs-variable-analysis](https://github.com/sirbrillig/phpcs-variable-analysis)). Thanks to [Happy Prime](https://happyprime.co), whose tooling recommendations pointed us to it. The security rules come from [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards), [PHPCompatibilityWP](https://github.com/PHPCompatibility/PHPCompatibilityWP) and [VIP Coding Standards](https://github.com/Automattic/VIP-Coding-Standards).
