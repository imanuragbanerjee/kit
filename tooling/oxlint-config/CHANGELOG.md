# @anuragbanerjee/oxlint-config

## 0.3.0

### Minor Changes

- [#24](https://github.com/imanuragbanerjee/kit/pull/24) [`9bf5a90`](https://github.com/imanuragbanerjee/kit/commit/9bf5a90acacb8ab2d06ac89cb9a4f27e9367de8e) Thanks [@dependabot](https://github.com/apps/dependabot)! - Update Ultracite to 8.3.2, which needs oxlint 1.95 or later (the `oxlint` peer range is now `^1.95.0`, and `oxlint-tsgolint` is `>=7.0.2009`). The `core` rules change in every preset: `unicorn/prefer-export-from` is now an error, so a value imported only to be re-exported must use `export … from`; type-aware runs add `typescript/no-unsafe-class-instance-assignment`, which reports a plain object used where a class instance is expected; `eslint/no-negated-condition` is off; and `typescript/consistent-type-imports` allows `import("x")` type annotations.

## 0.2.0

### Minor Changes

- [#22](https://github.com/imanuragbanerjee/kit/pull/22) [`0b74bbf`](https://github.com/imanuragbanerjee/kit/commit/0b74bbf74aa21a4fefbef1431c103dc3cdb41afa) Thanks [@imanuragbanerjee](https://github.com/imanuragbanerjee)! - Add an opt-in `@anuragbanerjee/oxlint-config/anti-slop` preset: Ultracite's anti-slop rules, with `require-readable-spacing` and `no-shape-in-symbol-names` off. List it after a framework preset in `extends`.

## 0.1.2

### Patch Changes

- [#19](https://github.com/imanuragbanerjee/kit/pull/19) [`26c5e2c`](https://github.com/imanuragbanerjee/kit/commit/26c5e2c25059dea9c1c72558d4c1fe2bed1be6b7) Thanks [@imanuragbanerjee](https://github.com/imanuragbanerjee)! - The `next` preset turns off `eslint/require-await` for `next.config.*`, since Next's async `headers()`, `redirects()` and `rewrites()` have nothing to await.

## 0.1.1

### Patch Changes

- [#16](https://github.com/imanuragbanerjee/kit/pull/16) [`d9abfd1`](https://github.com/imanuragbanerjee/kit/commit/d9abfd1b055793b3c109c28cc95c9d2e0642efb1) Thanks [@imanuragbanerjee](https://github.com/imanuragbanerjee)! - Polish the package READMEs: add the install command to tsconfig and link each package back to the repository.

## 0.1.0

### Minor Changes

- [`8eb9419`](https://github.com/imanuragbanerjee/kit/commit/8eb9419f41f7bff0931c57a541af8f409a773218) Thanks [@imanuragbanerjee](https://github.com/imanuragbanerjee)! - Initial release: oxfmt and oxlint presets, and tsconfig bases.
