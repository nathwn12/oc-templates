# Contributing

Repo-process material lives here so the README can stay about using the template.

## Verify a change

```sh
npm ci
npm run check                                       # build, then node --test tests/*.test.mjs
node docs-check.mjs --strict                        # docs corruption guard
node scripts/mcp-conformance.mjs --node dist/mcp.js # protocol and skills conformance
```

`npm ci` is the lockfile branch of `.github/workflows/ci.yml`: this repo ships `package-lock.json`, so the gate uses it. `npm run check` is `npm test`, which builds first, so a fresh clone needs no separate build step. CI skips the build and test on docs-only changes but still runs the docs gate.

## Layout

```text
oc-template/
├── src/       plugin.ts, mcp.ts, identity.ts
├── tests/     protocol, plugin and identity suites
├── skills/    seed skills served over MCP
├── assets/    icon.svg
├── scripts/   MCP conformance check
├── .github/   workflows
└── package.json
```

Renaming the identity is documented under "Configure it" in the README; this file does not repeat it.

## Version cells and tags

A patch bump changes `package.json`, both root version cells in `package-lock.json`, `src/identity.ts`, and adds a dated section to `CHANGELOG.md`. The identity suite fails when those cells disagree.

Version tags use the single-package form `v<version>` and point at the commit that set the version. The older `oc-template` tag is a historical alias at the same commit as the newest release; it is not a version cell.

Conventional `fix:` commits derive a patch release and `feat:` commits a minor one while the package is pre-1.0. There is no publish workflow in `.github/workflows`; the npm channel is published by hand after the gate is green, with provenance, and the exact version is read back from the registry. A version cell without a served version is not a release.
