# Anatomy

A public fork of [Proof SDK](https://github.com/EveryInc/proof-sdk): a Vite and
Milkdown browser editor plus a local Express server, as npm workspaces. Source:
[forsvn-labs/proof](https://github.com/forsvn-labs/proof).

## Stack

- Editor: TypeScript 5, Vite 5, Milkdown 7 and ProseMirror. Yjs 13 and Hocuspocus 2 for collaboration; IndexedDB for local Yjs state.
- Server: Express 5, `ws` 8, and SQLite through `better-sqlite3` 12. Run with `tsx` 4. Node types target Node 20; no engine pin.
- Validation: `zod` 3.
- S3 media adapter: AWS SDK 3, in the manifest only. No account is connected.

## Map

- `packages/`: SDK workspaces: `doc-core`, `doc-editor`, `doc-server`, `doc-store-sqlite`, `agent-bridge`.
- `apps/proof-example/`: example app and agent demo.
- `src/`: fork editor UI, including the review panel, and route tests in `src/tests/`.
- `server/`: HTTP routes, including the Conquistador review routes. `server/index.ts` binds `127.0.0.1`.
- `docs/conquistador-review.md`: the review panel and route spec. Update it with the code.
- `LICENSE`, `NOTICE`, `TRADEMARKS.md`: upstream license and trademark boundaries.

## How it connects

```mermaid
flowchart LR
  conq["Conquistador"] -->|starts on 127.0.0.1| server["Express server<br/>server/index.ts"]
  conq -->|POST /documents/:slug/ops, events/pending| agentr["Agent and bridge routes<br/>server/agent-routes.ts, server/bridge.ts"]
  editor["Browser editor<br/>src/editor/, src/ui/"] -->|approval stamp| review["Review routes<br/>server/conquistador-review.ts"]
  editor <-->|Yjs over /ws| collab["Collaboration, Hocuspocus<br/>server/collab.ts"]
  editor --> idb[("IndexedDB<br/>local Yjs state")]
  server --> agentr & review & collab
  agentr --> engine["Document engine<br/>server/document-engine.ts"]
  engine & review & collab --> db[("SQLite<br/>server/db.ts")]
  sdk["SDK workspaces<br/>packages/"] -->|re-export| server
```

- Check findings arrive as comments with `by: "ai:conquistador-check"`.
- Only a same-origin browser request with the owner link can stamp approval.
  The stamp holds the text's SHA-256, so any edit clears it.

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
