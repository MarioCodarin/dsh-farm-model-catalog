# dsh-farm-model-catalog

Refuseless provider, model catalog and default route for DeepSeek Harness.

This configuration-only bundle owns one harness concern and can be added or removed without editing another plugin.

## Install

```sh
dsh plugin --profile <profile> add ./farm-model-catalog
```

Or link it from this checkout and list `dsh-farm-model-catalog` in `dsh.profile.bundles`.

## Generated files

- `patches/model-catalog.yml`
- `package.json` — manifest, DSH engine range and patch order
- `README.md`, `LICENSE`, `scripts/verify.mjs`, `.github/workflows/ci.yml`

Regenerate from the monorepo with `npm run harness:render`. Check drift with
`npm run harness:check`. A patch replaces a row's whole config, never a partial merge.

## Remove

Remove the package from the profile, or delete it from `profiles/farm-profiles.yaml` and run
the generator. No other plugin needs an edit.
