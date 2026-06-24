# Minimal repro: `nub install` writes `0.0.0` instead of `link:` for versionless workspace deps

When an internal workspace package has **no `version` field** in its `package.json`, `nub install`
serializes the `workspace:` dependency edge as `version: 0.0.0` instead of pnpm's
`version: link:<relative-path>`. The resulting `pnpm-lock.yaml` is then rejected by stock pnpm under
a frozen install.

Here `packages/foo` omits `version`, and `apps/app` depends on it via `"foo": "workspace:*"`.

This contradicts the documented guarantee at <https://nubjs.com/docs/install/pnpm> that "a lockfile
Nub writes installs cleanly under pnpm" (including `--frozen-lockfile`), with `workspace:` and
`catalog:` listed as supported.

No lockfile is committed — `nub install` generates the broken one.

## Reproduce

```sh
git clone <this-repo> && cd <this-repo>
nub install                      # writes pnpm-lock.yaml
grep -A2 'foo:' pnpm-lock.yaml   # edge shows `version: 0.0.0` (expected: link:../../packages/foo)
pnpm install --frozen-lockfile   # fails: Broken lockfile: no entry for 'foo@0.0.0'
```

Adding `"version": "0.0.0"` to `packages/foo/package.json` makes nub emit the correct `link:` form,
and `pnpm install --frozen-lockfile` then passes.

Observed with nub `v0.1.14`, pnpm `v10`/`v11`, `lockfileVersion: '9.0'`.
