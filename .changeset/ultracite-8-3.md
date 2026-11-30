---
"@anuragbanerjee/oxlint-config": minor
---

Update Ultracite to 8.3.1, which needs oxlint 1.94 or later (the `oxlint` peer range is now `^1.94.0`, and `oxlint-tsgolint` is `>=7.0.2007`). The `core` rules change in every preset: `unicorn/prefer-export-from` is now an error, so a value imported only to be re-exported must use `export … from`; `eslint/no-negated-condition` is off; and `typescript/consistent-type-imports` allows `import("x")` type annotations.
