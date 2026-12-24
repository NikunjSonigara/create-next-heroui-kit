# create-next-heroui-kit

[![npm version](https://img.shields.io/npm/v/create-next-heroui-kit.svg?color=cb3837&logo=npm)](https://www.npmjs.com/package/create-next-heroui-kit)
[![npm downloads](https://img.shields.io/npm/dm/create-next-heroui-kit.svg)](https://www.npmjs.com/package/create-next-heroui-kit)
[![license](https://img.shields.io/npm/l/create-next-heroui-kit.svg)](./LICENSE)

> Create a Next.js app with **HeroUI**, **Tailwind CSS v4**, **Redux Toolkit**, and **Husky** pre-integrated — zero config.

One command: a fresh Next.js project, Tailwind CSS v4 configured, HeroUI + `next-themes` installed, providers wired up, and your state, form and validation libraries plus pre-commit hooks out of the box.

## Usage

```bash
npx create-next-heroui-kit@latest
```

Or pass a name directly:

```bash
npx create-next-heroui-kit my-app
```

## What it does

1. Scaffolds a fresh Next.js app via `create-next-app@latest` (App Router, Tailwind, Turbopack).
2. Installs `@heroui/styles`, `@heroui/react`, and `next-themes`.
3. Adds `@import "@heroui/styles"` and a `dark` Tailwind v4 custom variant to `globals.css`.
4. Creates a `providers.tsx` with `next-themes` `ThemeProvider` and patches `layout` to use it (with `suppressHydrationWarning`).
5. Optionally adds state management — **Redux Toolkit** (default) or **Zustand**, with a sample store. Redux is composed into the same `<Providers>` wrapper.
6. Installs your form stack — **React Hook Form** (default) or **Formik**, with **Zod** (default) or **Yup** validation; React Hook Form also gets `@hookform/resolvers` so the two are wired together.
7. (Optional) Sets up **Husky + lint-staged + Prettier** with a pre-commit hook that runs `eslint --fix` and `prettier --write` on staged files.
8. Commits the finished setup, so your project starts from a clean, tracked baseline.

You skip the "install Next → read HeroUI docs → edit Tailwind config → wire providers" ritual.

## Options

| Flag                                    | Description                         |
| --------------------------------------- | ----------------------------------- |
| `-y, --yes`                             | Skip prompts, use sensible defaults |
| `--ts` / `--js`                         | TypeScript (default) or JavaScript  |
| `--npm` / `--pnpm` / `--yarn` / `--bun` | Pick your package manager           |
| `--no-husky`                            | Skip Husky + lint-staged setup      |
| `--state=<lib>`                         | `redux` (default), `zustand`, `none`|
| `--form=<lib>`                          | `react-hook-form` (default), `formik`, `none` |
| `--validation=<lib>`                    | `zod` (default), `yup`, `none`      |
| `-v, --version`                         | Print version                       |
| `-h, --help`                            | Show help                           |

## Examples

```bash
# Fully interactive
npx create-next-heroui-kit

# Non-interactive with defaults
npx create-next-heroui-kit my-app --yes

# Use pnpm
npx create-next-heroui-kit my-app --pnpm
```

## Requirements

- Node.js **22+** (the generated app's toolchain — pnpm 11, lint-staged — requires it)
- Network access (to fetch `create-next-app` and HeroUI packages)
- Works with **npm, pnpm, yarn, bun**. All are tested end-to-end.

## Development

```bash
git clone https://github.com/NikunjSonigara/create-next-heroui-kit.git
cd create-next-heroui-kit
npm install
npm test
node bin/index.js test-app --yes
```

## Contributing

Issues and PRs welcome at [github.com/NikunjSonigara/create-next-heroui-kit](https://github.com/NikunjSonigara/create-next-heroui-kit).

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for release history.

## License

MIT
