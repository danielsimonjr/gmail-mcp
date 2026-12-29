# Scripts

Build and verification scripts. Both are wired to `package.json` scripts; run them through `bun run`.

| Script | Command | Purpose |
|---|---|---|
| `bundle.mjs` | `bun run bundle` | Build `plugin/bundle/index.mjs`, the committed plugin artifact (esbuild). |
| `check-bundle-content.mjs` | `bun run check:bundle-content` | Fail when the committed bundle differs from a fresh build. |
