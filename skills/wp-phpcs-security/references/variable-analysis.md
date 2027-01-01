# VariableAnalysis in a WordPress ruleset

[VariableAnalysis](https://github.com/sirbrillig/phpcs-variable-analysis) (Sam Graham, Payton Swick) flags variables that are set and never read, and variables read before anything sets them. The usual bug it finds is a typo in a variable name, or a value computed and then dropped. PHPStan also reports undefined variables; VariableAnalysis adds the unused ones and runs in the same PHPCS pass as the security rules.

Sniff: `VariableAnalysis.CodeAnalysis.VariableAnalysis`. Codes: `UnusedVariable`, `UndefinedVariable`, `UndefinedUnsetVariable`, `UndefinedArrayVariable`, `VariableRedeclaration`, `SelfInsideClosure`, `StaticInsideClosure`, `UndefinedInDynamicVariableReference`.

## Settings for WordPress code

| Property | Value | Why |
| --- | --- | --- |
| `allowUnusedFunctionParameters` | `true` | Hook callbacks, module setup functions and interface methods take arguments the caller fixes. Without this, most first-run hits are these. |
| `allowWordPressPassByRefFunctions` | `true` | Knows `wp_parse_str()` and friends fill variables by reference. |
| `allowUnusedParametersBeforeUsed` | default `true` | Only matters if you keep the first setting `false`. |
| `allowUnusedCaughtExceptions` | default `true` | `catch ( Exception $e ) {}` is fine. |

## Variables WordPress supplies

Skip only `UndefinedVariable`, only where WordPress injects the variable:

```xml
<rule ref="VariableAnalysis.CodeAnalysis.VariableAnalysis.UndefinedVariable">
	<exclude-pattern>*/blocks/*/render.php</exclude-pattern>
	<exclude-pattern>*/tools/*-wp.php</exclude-pattern>
</rule>
```

- Block `render.php`: `$attributes`, `$content`, `$block`.
- `wp eval-file` scripts: `$args`, `$assoc_args`.
- Theme templates loaded by `get_template_part( ..., $args )`: `$args`.

Don't use `validUndefinedVariableNames` for these: it allows the names in every file, which hides real typos elsewhere.

## What a first run looks like

On a 47-module WordPress plugin (Dec 2026), the sniff's defaults gave 22 warnings and no real bugs: 19 unused callback or setup-function parameters and 3 WordPress-supplied variables in a `render.php` and a WP-CLI script. With the two settings and the exclude above, it ran clean. Expect a first run to be mostly tuning; the value is in the hits it catches afterwards.
