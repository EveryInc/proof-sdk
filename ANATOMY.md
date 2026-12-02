# Anatomy

A public fork of [Proof SDK](https://github.com/EveryInc/proof-sdk): a Vite and
Milkdown browser editor plus a local Express server, as npm workspaces. Source:
[forsvn-labs/proof](https://github.com/forsvn-labs/proof).

## Stack

- Editor: TypeScript, Vite, Milkdown and ProseMirror. Yjs and Hocuspocus for collaboration; IndexedDB for local Yjs state.
- Server: Express, `ws`, and SQLite through `better-sqlite3`. Run with `tsx`.
- S3 media adapter: in the manifest only. No account is connected.

## Map

- `packages/`: SDK workspaces: `doc-core`, `doc-editor`, `doc-server`, `doc-store-sqlite`, `agent-bridge`.
- `apps/proof-example/`: example app and agent demo.
- `src/`: fork editor UI, including the review panel, and route tests in `src/tests/`.
- `server/`: HTTP routes, including the Conquistador review routes. `server/index.ts` binds `127.0.0.1`.
- `docs/conquistador-review.md`: the review panel and route spec. Update it with the code.
- `LICENSE`, `NOTICE`, `TRADEMARKS.md`: upstream license and trademark boundaries.

## How it connects

1. Conquistador starts the server on `127.0.0.1` with no cloud or S3 settings.
2. The browser editor loads the document; an agent edits it through the bridge routes.
3. Check findings arrive as comments through `POST /documents/:slug/ops` with `by: "ai:conquistador-check"`.
4. A person stamps approval in the browser; events appear in `GET /documents/:slug/events/pending`.

## Run

- Dev: `npm install`, then `npm run dev` and `npm run serve`.
- Test: `npm test`.
- Build: `npm run build`. Output goes to `dist/` with `dist/web-artifact-manifest.json`.
- Ship: Conquistador pins a commit of this fork. There is no package release.

## Sources

- Google Drive project `forsvn/proof`: source media, private planning, and review captures. Access: Hung's personal account through the personal Executor profile; resolve with `python3 drive_projects.py forsvn/proof` in the private tools repository.
- Upstream: [EveryInc/proof-sdk](https://github.com/EveryInc/proof-sdk).

## Gotchas

- This repository is public. Keep folder IDs, account details, and private file names out of it.
- The only lockfile is `package-lock.json`, and the README uses npm. A Bun install does not update it.
- Hosted-product compatibility routes stay mounted. The public SDK surface is the route list in [README.md](README.md#core-routes).
