# Crystal Rule Lab source manifest

This manifest accompanies the GitHub-ready source archive. It identifies the complete authored project areas included for peer review, local development, and future extension.

## Included source and reference areas

| Path | Included material |
|---|---|
| `client/` | React application, pages, reusable UI components, styles, hooks, typed tRPC client, and browser-side visualization/CIF analysis interfaces. |
| `server/` | Express/tRPC server, database helpers, authentication/session integration, storage proxy, and Vitest tests. |
| `shared/` | Shared scientific types, CIF parser, coordination graphs, data contracts, report/model logic, and experimental-corpus filtering/preset helpers. |
| `drizzle/` | MySQL/TiDB schema, relations, generated migrations, and migration metadata. |
| `scripts/` | Reproducible source-extraction, catalogue preparation, ingestion, normalization, and model-training scripts. |
| `research/` | Source snapshots, model metrics, provenance notes, corpus findings, and runtime-verification records. |
| `docs/` | Deployment guide, environment-variable name template, architecture map, and data/model notes. |
| `.github/workflows/ci.yml` | GitHub Actions checks for tests, TypeScript, and production build. |
| Root configuration | `package.json`, `pnpm-lock.yaml`, Vite/TypeScript/Vitest/Drizzle configuration, `render.yaml`, license, README, contribution guide, security guidance, and ignore rules. |

## Intentionally excluded artifacts

The archive does not include generated dependencies (`node_modules/`), compiled output (`dist/`), Git history (`.git/`), development logs (`.manus-logs/`), secrets (`.env*`), private project metadata (`.project-config.json`), Python bytecode (`__pycache__/`, `*.pyc`), or provider-generated debugging/version files. These are not source code and should not be uploaded to a public GitHub repository.

## After extraction

The expected first commands are:

```bash
pnpm install --frozen-lockfile
pnpm test
pnpm check
pnpm build
pnpm dev
```

Review `README.md` first, then `docs/DEPLOYMENT.md`, `docs/ARCHITECTURE.md`, `docs/DATA_AND_MODEL_NOTES.md`, `CONTRIBUTING.md`, and `SECURITY.md`. The project is complete as source code, but external deployment still requires the environment variables and compatible services documented in `docs/DEPLOYMENT.md`.
