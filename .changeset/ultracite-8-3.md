---
"@anuragbanerjee/oxlint-config": minor
---

Update Ultracite to 8.3.2, which needs oxlint 1.95 or later (the `oxlint` peer range is now `^1.95.0`, and `oxlint-tsgolint` is `>=7.0.2009`). The `core` rules change in every preset: `unicorn/prefer-export-from` is now an error, so a value imported only to be re-exported must use `export … from`; type-aware runs add `typescript/no-unsafe-class-instance-assignment`, which reports a plain object used where a class instance is expected; `eslint/no-negated-condition` is off; and `typescript/consistent-type-imports` allows `import("x")` type annotations.
