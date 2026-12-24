# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.0] - 2026-12-24

### Added

- **Form handling and schema validation are now part of the setup.** Two new
  prompts (and flags `--form=<react-hook-form|formik|none>`,
  `--validation=<zod|yup|none>`) install your form stack into the generated
  project. React Hook Form additionally gets `@hookform/resolvers` when a
  validation library is chosen, so the two are wired together out of the box;
  Formik reads Yup schemas natively. Picking Formik with Zod prints a note that
  an adapter is needed. `--yes` defaults to React Hook Form + Zod, and the
  choice is recorded in the setup commit message.

## [0.3.3] - 2026-12-24

### Added

- **Scaffolded projects now get a setup commit.** After setup completes, the
  generated project is committed (`setup the project with the
  create-next-heroui-kit`) so it begins from a clean, tracked baseline rather
  than leaving everything the kit added uncommitted on top of
  `create-next-app`'s own initial commit. The message summarizes the chosen
  config. The commit runs with `--no-verify` so the freshly-installed pre-commit
  hook can't block it, and is best-effort — if no git identity is configured it
  is skipped with a warning instead of failing the scaffold.

## [0.3.2] - 2026-12-24

### Fixed

- **yarn scaffolds no longer abort mid-install.** Yarn Classic treats an
  `engines` mismatch on any dependency — direct or transitive — as a hard error
  and aborts, where npm, pnpm, and bun only warn. One transitive package
  declaring a Node floor above the running version was enough to kill the whole
  scaffold (observed: `hookified` wanting Node ≥22.18 on Node 22.14, inside
  `create-next-app`'s own install). Yarn Classic runs now set
  `YARN_IGNORE_ENGINES` for the whole scaffold — an env var rather than a CLI
  flag, so it also covers the install `create-next-app` runs itself. Yarn Berry,
  which has neither the setting nor the behaviour, is left alone.
- **`lint-staged` is pinned to `^16`.** Its latest major (17) requires
  Node ≥22.22.1 — above this kit's declared floor (Node ≥22.0.0). npm, pnpm and
  bun only warn on that mismatch and install it anyway, leaving the pre-commit
  hook on an unsupported Node; Yarn Classic aborts. `^16` needs only
  Node ≥20.17, matching the supported range for every package manager.

## [0.3.1] - 2026-12-24

### Fixed

- **pnpm projects: end-user `pnpm install` no longer fails.** Scaffolded pnpm
  apps now ship a `pnpm-workspace.yaml` with an explicit decision for the
  dependency build scripts Next.js pulls in (`sharp`, `unrs-resolver`),
  resolving pnpm 11's `ERR_PNPM_IGNORED_BUILDS`. `create-next-app`'s own install
  leaves that file behind with placeholder values meant to be hand-edited, so
  the kit overwrites it — appending would risk a duplicated mapping key, which
  is invalid YAML.

## [0.3.0] - 2026-12-24

### Changed

- **BREAKING: minimum Node.js is now 22** (was 20). Next.js 16 itself needs only
  Node 20.9+, but the rest of the generated toolchain is stricter — pnpm 11's
  binary needs `node:sqlite` (Node ≥22.13) and lint-staged's listr2 requires
  Node ≥22.13. `engines`, the runtime check, and the docs were updated to match.

### Fixed

- **pnpm 11:** the scaffold no longer aborts during install with
  `ERR_PNPM_IGNORED_BUILDS` (pnpm 11 defaults `strictDepBuilds=true`). The
  override reaches every child pnpm process, including the install
  `create-next-app` runs itself.
- Two README inaccuracies: the intro advertised `framer-motion`, which this kit
  does not install, and the package description omitted Tailwind CSS, Redux
  Toolkit and Husky.

### Added

- Continuous integration on every push/PR: unit tests on Node 22/24 plus an
  end-to-end scaffold-and-build across npm, pnpm, yarn, and bun.

## [0.2.0] - 2026-12-24

### Fixed

- **Argument parsing:** boolean flags no longer consume the project name. Orders
  like `create-next-heroui-kit --pnpm my-app` and `--no-husky my-app` now keep
  `my-app` as the project name.
- **Project name validation** now runs on every path (including `--yes` and a
  name passed directly as an argument), rejecting invalid names and path
  traversal before any file system or process operation.
- **Import alias:** the alias prefix used by the generated `providers` module is
  derived from the chosen import alias via a shared, testable helper instead of
  being hardcoded to `@`, so picking `~/*` no longer emits a broken `@/store`
  import.

### Added

- Unit test suite (`node --test`) covering argument parsing, name validation,
  and the import-alias helper.
- The publish workflow now runs `npm test` before publishing.

## [0.1.0] - 2026-12-24

### Added

- Initial release: scaffold a Next.js app (App Router, Tailwind CSS v4,
  Turbopack) with HeroUI pre-integrated — `@heroui/styles` wired into
  `globals.css`, a `next-themes` provider composed into the layout, optional
  state management (Redux Toolkit or Zustand), and Husky + lint-staged +
  Prettier setup.

[Unreleased]: https://github.com/NikunjSonigara/create-next-heroui-kit/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/NikunjSonigara/create-next-heroui-kit/compare/v0.3.3...v0.4.0
[0.3.3]: https://github.com/NikunjSonigara/create-next-heroui-kit/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/NikunjSonigara/create-next-heroui-kit/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/NikunjSonigara/create-next-heroui-kit/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/NikunjSonigara/create-next-heroui-kit/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/NikunjSonigara/create-next-heroui-kit/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/NikunjSonigara/create-next-heroui-kit/releases/tag/v0.1.0
