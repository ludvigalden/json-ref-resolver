# A patch for the published @stoplight/json-ref-resolver 3.1.6

`json-ref-resolver@3.1.6.patch` applies the fix in commit d0c8b5c ("fix: resolve remote refs independently of read order") to the files npm ships for `@stoplight/json-ref-resolver@3.1.6`: `crawler.js`, `runner.js`, their source maps and the `crawler`, `runner` and `types` typings. It was made from this branch's `yarn build` output with `pnpm patch-commit`.

The upstream repository is archived, so no 3.1.7 can be released from it. Until Stoplight publishes a fixed version, the patch can be applied downstream.

With pnpm, copy the file into the project (for example `patches/`) and add to `pnpm-workspace.yaml` (or the `pnpm` field of `package.json`):

```yaml
patchedDependencies:
  "@stoplight/json-ref-resolver@3.1.6": patches/json-ref-resolver@3.1.6.patch
```

Then run `pnpm install`. Spectral reaches the resolver through `@stoplight/spectral-ref-resolver`, which depends on `~3.1.6`, so the patch applies to Spectral's copy as well.

sha256: `490a10b93fe0a8f2d9a354d82a100fb384f9ea373da1d1f5d046d0cbe612c901`
