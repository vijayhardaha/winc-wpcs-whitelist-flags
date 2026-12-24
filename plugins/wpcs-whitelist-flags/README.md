# WPCS Whitelist Flags

Snippets for WordPress Coding Standards (WPCS) whitelist flags in Winc. Type a prefix in a PHP file and accept the completion to insert the matching `// phpcs:ignore` comment.

## Requirements

- Winc 0.2.713 or later, with the **Plugins** module turned on under **Settings → Modules**.
- WordPressCS 3.0.0+ (the `phpcs` rules referenced by the snippets).

No external programs are started and no permissions are requested.

## Install

### From the GitHub repository

1. In Winc, open **Settings → Plugins → Installed → Add Plugin → Install from Git URL**.
2. Enter `https://github.com/vijayhardaha/winc-wpcs-whitelist-flags`.
3. Winc finds the plugin under `plugins/wpcs-whitelist-flags`; install it and enable **WPCS Whitelist Flags** under **Installed**.

Git URL installs require Winc 0.2.720 or later and check for updates on the repository's default branch.

### Clone and load as a development plugin

1. Clone the repository:

   ```sh
   git clone https://github.com/vijayhardaha/winc-wpcs-whitelist-flags.git
   ```

2. In Winc, open **Settings → Plugins → Installed → Add Plugin → Load Development Plugin**.
3. Select the cloned repository root, its `plugins/` folder, or `plugins/wpcs-whitelist-flags`.
4. Enable **WPCS Whitelist Flags** under **Installed**. Changes to the plugin folder load live while you edit.

### From a ZIP archive

Run `winc plugin pack plugins/wpcs-whitelist-flags` from the repository root, then choose **Add Plugin → Choose ZIP Archive** and select the generated ZIP.

## Usage

1. Open a PHP file in Winc.
2. Type a snippet prefix such as `wpcs_xss` and accept the completion from the list.
3. The matching ignore comment is inserted at the caret:

```php
// phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped
```

Snippets are also available through **Insert Snippet…** (`⌘J` on macOS, `Ctrl+J` on Windows and Linux).

## Snippets

| Prefix                            | Ignore rule                                                                |
| --------------------------------- | -------------------------------------------------------------------------- |
| `wpcs_ignore`                     | `// phpcs:ignore`                                                          |
| `wpcs_csrf_missing`               | `WordPress.Security.NonceVerification.Missing`                             |
| `wpcs_csrf_recommended`           | `WordPress.Security.NonceVerification.Recommended`                         |
| `wpcs_input_var`                  | `WordPress.Security.ValidatedSanitizedInput.InputNotValidated`             |
| `wpcs_sanitization`               | `WordPress.Security.ValidatedSanitizedInput.InputNotSanitized`             |
| `wpcs_unslash`                    | `WordPress.Security.ValidatedSanitizedInput.MissingUnslash`                |
| `wpcs_input_nvs`                  | `WordPress.Security.ValidatedSanitizedInput.InputNotValidatedNotSanitized` |
| `wpcs_xss`                        | `WordPress.Security.EscapeOutput.OutputNotEscaped`                         |
| `wpcs_escape`                     | `WordPress.Security.EscapeOutput.OutputNotEscaped`                         |
| `wpcs_safe_redirect`              | `WordPress.Security.SafeRedirect`                                          |
| `wpcs_db_cache`                   | `WordPress.DB.DirectDatabaseQuery.NoCaching`                               |
| `wpcs_db_call`                    | `WordPress.DB.DirectDatabaseQuery.DirectQuery`                             |
| `wpcs_db_preparedsqlplaceholders` | `WordPress.DB.PreparedSQLPlaceholders`                                     |
| `wpcs_db_slow_query`              | `WordPress.DB.SlowDBQuery`                                                 |
| `wpcs_db_unprepared_sql`          | `WordPress.DB.PreparedSQL.NotPrepared`                                     |
| `wpcs_db_interpolated_sql`        | `WordPress.DB.PreparedSQL.InterpolatedNotPrepared`                         |
| `wpcs_prefix`                     | `WordPress.NamingConventions.PrefixAllGlobals`                             |
| `wpcs_fn_name`                    | `WordPress.NamingConventions.ValidFunctionName.FunctionNameInvalid`        |
| `wpcs_method_name`                | `WordPress.NamingConventions.ValidFunctionName.MethodNameInvalid`          |
| `wpcs_var_snake`                  | `WordPress.NamingConventions.ValidVariableName.VariableNotSnakeCase`       |
| `wpcs_prop_snake`                 | `WordPress.NamingConventions.ValidVariableName.UsedPropertyNotSnakeCase`   |
| `wpcs_hook_underscore`            | `WordPress.NamingConventions.ValidHookName.UseUnderscores`                 |
| `wpcs_loose_comparison`           | `Universal.Operators.StrictComparisons.LooseComparison`                    |
| `wpcs_non_yoda`                   | `WordPress.PHP.YodaConditions.NotYoda`                                     |
| `wpcs_loose_equal`                | `Universal.Operators.StrictComparisons.LooseEqual`                         |
| `wpcs_dev_functions`              | `WordPress.PHP.DevelopmentFunctions`                                       |
| `wpcs_commented_code`             | `Squiz.PHP.CommentedOutCode.Found`                                         |
| `wpcs_unused_param`               | `Generic.CodeAnalysis.UnusedFunctionParameter.Found`                       |
| `wpcs_base64_encode`              | `WordPress.PHP.DiscouragedPHPFunctions.obfuscation_base64_encode`          |
| `wpcs_override`                   | `WordPress.WP.GlobalVariablesOverride.Prohibited`                          |
| `wpcs_spelling`                   | `WordPress.WP.CapitalPDangit.MisspelledInText`                             |
| `wpcs_textdomain`                 | `WordPress.WP.I18n.TextDomainMissing`                                      |
| `wpcs_file_name`                  | `WordPress.Files.FileName.NotHyphenatedLowercase`                          |
| `wpcs_precision_alignment`        | `Universal.WhiteSpace.PrecisionAlignment.Found`                            |

## License

[Licensed under GPLv3](LICENSE).

This Winc plugin is developed from the [VS Code version of WPCS Whitelist Flags](https://github.com/vijayhardaha/vscode-wpcs-whitelist-flags).
