---
title: Upgrading Dependencies
read_when:
  - upgrading or updating dependencies
---

# Upgrading Dependencies

Refuse to start when the working tree is dirty: `git status` must report nothing to commit.

## Procedure

```sh
# Update `package.json`. `--dep` leaves out `packageManager` and peer dependencies.
npx --yes npm-check-updates -u --dep "prod,dev,optional"

npm install
npm update
npx playwright install chromium
npm run typecheck
npm run lint
npm test
```

`npm update` moves the indirect dependencies of the lock file. A new Playwright version needs its own Chromium build: `npx playwright install chromium` downloads it.

Then generate a PDF from a temporary copy of a fictional example, as described in [Code Conventions](../code-conventions.md#verification).

Rules:

- Upgrade every dependency, major versions included. Set each [pinned package](#pinned-packages) back to the latest version of its allowed range before the install.
- Search the code for dependency versions written outside `package.json`, such as the `$schema` address of `biome.json`, and update them. `npm-check-updates` does not see them.
- Bump by hand the `markdownlint-cli2` version pinned in the `lint:md` script.
- Leave the Node and npm versions unchanged: `.nvmrc` and `engines`.
- Fix what breaks, in code, configuration or types. Read the migration guide of each new major version.
- When a dependency causes too much trouble, revert it to its previous version and pin it below, with the reason.
- When the reason of a pin no longer holds, remove the pin.
- npm warns about install scripts not yet approved (`npm install-scripts approve`). Leave the warning, and approve none.

## Biome

- After a Biome upgrade, run `npx biome migrate --write`. It updates `biome.json` and its `$schema` address.
- When a new Biome version checks more files, as 2.6 did with Markdown and YAML, keep the checks on. Exclude only the files that tools write, with negated globs in `files.includes`.
- Keep `"markdown": { "parser": { "frontmatter": true }, "formatter": { "enabled": false } }` in the Biome configuration. The parser reads the YAML front matter of the docs. The formatter stays off because it pads tables: `lint:md` compacts them instead, with `.markdownlint-cli2.mjs`.
- Run `npm run lint:fix` and review the result.

## Pinned packages

- `@types/node`: `26.x`. It follows the Node version of `.nvmrc`.

## Resetting `node_modules` and the lock file

As a last resort, when the install stays broken, delete `node_modules` and the lock file, then install again:

```sh
rm -rf node_modules package-lock.json
npm install
```
