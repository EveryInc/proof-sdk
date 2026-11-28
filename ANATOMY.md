# Anatomy

This Git root owns the files tracked in [forsvn-labs/proof](https://github.com/forsvn-labs/proof). The repository is public. Keep private planning and external folder identities in the authorized Drive lookup.

[VISION.md](VISION.md) records direction. [PROGRESS.md](PROGRESS.md) owns priorities, blockers, and the live handoff. [CHANGELOG.md](CHANGELOG.md) records verified delivery. [BRAIN.md](BRAIN.md) locates external materials.

## Tech stack

- **Editor:** TypeScript, Vite, Milkdown/ProseMirror, and browser editor integration. Hocuspocus and Yjs support collaborative editing; the browser can use IndexedDB for local Yjs state.
- **Local service:** Node-compatible TypeScript runtime, Express, `ws`, and `better-sqlite3` for the local persistence path. SDK workspaces under `packages/` separate editor, core, HTTP server and agent bridge. The FORSVN fork binds to loopback; integrations are not a hosted deployment.
- **Tooling:** npm workspace manifest and lockfile, separate TypeScript build configs, and Vite bundling. The [root manifest](package.json) defines development, build, server, route and SDK tests. HTTP scopes and writing rules are in [AGENT_CONTRACT.md](AGENT_CONTRACT.md).

### Runtime and delivery evidence

The FORSVN fork documents a loopback-only service and local review tooling. S3 support is represented by the manifest, not a verified hosted service or connected account. The tracked npm workspaces under `apps/` and `packages/` are local; the inherited upstream is not the shipping target ([PROGRESS.md](PROGRESS.md)).

### Direct dependencies

Declared specs come from the named manifests. Locked entries are checkout resolutions, not reports of installed or deployed versions. A range, optional package, or local fixture is not a production claim.

**[`apps/proof-example/package.json`](apps/proof-example/package.json)**

Lock evidence: [`package-lock.json`](package-lock.json).

| Package | Declared | Locked | Scope | Role |
| --- | --- | --- | --- | --- |
| `@proof/agent-bridge` | `file:../../packages/agent-bridge` | Local path; no registry version | Runtime | Local agent bridge workspace |

**[`package.json`](package.json)**

Lock evidence: [`package-lock.json`](package-lock.json).

| Package | Declared | Locked | Scope | Role |
| --- | --- | --- | --- | --- |
| `@aws-sdk/client-s3` | `^3.879.0` | `3.1120.0` | Runtime | S3 media adapter |
| `@fontsource/ibm-plex-sans` | `^5.2.8` | `5.3.0` | Runtime | Self-hosted IBM Plex Sans |
| `@handlewithcare/prosemirror-suggest-changes` | `^0.1.8` | `0.1.8` | Runtime | Editor suggestion rendering |
| `@hocuspocus/provider` | `^2.15.2` | `2.15.3` | Runtime | Collaborative editor transport |
| `@hocuspocus/server` | `^2.15.2` | `2.15.3` | Runtime | Collaborative editor transport |
| `@milkdown/core` | `^7.5.0` | `7.22.1` | Runtime | Markdown editor component |
| `@milkdown/kit` | `^7.5.0` | `7.22.1` | Runtime | Markdown editor component |
| `@milkdown/plugin-clipboard` | `^7.5.0` | `7.22.1` | Runtime | Markdown editor component |
| `@milkdown/plugin-collab` | `^7.18.0` | `7.22.1` | Runtime | Markdown editor component |
| `@milkdown/plugin-cursor` | `^7.5.0` | `7.22.1` | Runtime | Markdown editor component |
| `@milkdown/plugin-history` | `^7.5.0` | `7.22.1` | Runtime | Markdown editor component |
| `@milkdown/plugin-listener` | `^7.5.0` | `7.22.1` | Runtime | Markdown editor component |
| `@milkdown/plugin-prism` | `^7.18.0` | `7.22.1` | Runtime | Markdown editor component |
| `@milkdown/preset-commonmark` | `^7.5.0` | `7.22.1` | Runtime | Markdown editor component |
| `@milkdown/preset-gfm` | `^7.5.0` | `7.22.1` | Runtime | Markdown editor component |
| `@milkdown/theme-nord` | `^7.5.0` | `7.22.1` | Runtime | Markdown editor component |
| `@resvg/resvg-js` | `^2.6.2` | `2.6.2` | Runtime | SVG rasterization |
| `beautiful-mermaid` | `^1.1.3` | `1.1.3` | Runtime | Mermaid rendering |
| `better-sqlite3` | `^12.6.2` | `12.11.1` | Runtime | SQLite access |
| `express` | `^5.2.1` | `5.2.1` | Runtime | HTTP application server |
| `prismjs` | `^1.30.0` | `1.30.0` | Runtime | Code syntax highlighting |
| `remark-frontmatter` | `^5.0.0` | `5.0.0` | Runtime | Markdown frontmatter syntax |
| `remark-gfm` | `^4.0.1` | `4.0.1` | Runtime | GitHub Flavored Markdown syntax |
| `satori` | `^0.24.1` | `0.24.1` | Runtime | SVG card rendering |
| `web-haptics` | `^0.0.6` | `0.0.6` | Runtime | UI haptic feedback |
| `wink-eng-lite-web-model` | `^1.2.1` | `1.8.1` | Runtime | NLP language model data |
| `wink-nlp` | `^2.1.0` | `2.4.0` | Runtime | Text analysis |
| `ws` | `^8.19.0` | `8.21.3` | Runtime | WebSocket server transport |
| `y-indexeddb` | `^9.0.12` | `9.0.12` | Runtime | Browser collaboration persistence |
| `y-prosemirror` | `^1.2.19` | `1.3.7` | Runtime | ProseMirror collaboration binding |
| `y-websocket` | `^3.0.0` | `3.1.0` | Runtime | WebSocket collaboration provider |
| `yjs` | `^13.6.20` | `13.6.32` | Runtime | Shared collaborative document state |
| `zod` | `^3.22.0` | `3.25.76` | Runtime | Schema validation |
| `@types/better-sqlite3` | `^7.6.13` | `7.6.13` | Development | TypeScript declaration support |
| `@types/express` | `^5.0.6` | `5.0.6` | Development | TypeScript declaration support |
| `@types/node` | `^20.10.0` | `20.19.43` | Development | TypeScript declaration support |
| `@types/prismjs` | `^1.26.5` | `1.26.6` | Development | TypeScript declaration support |
| `@types/ws` | `^8.18.1` | `8.18.1` | Development | TypeScript declaration support |
| `tsx` | `^4.21.0` | `4.23.12` | Development | Run TypeScript under Node |
| `typescript` | `^5.3.0` | `5.9.3` | Development | Type checking and compilation |
| `vite` | `^5.0.0` | `5.4.21` | Development | Web build and dev server |

## Architecture and ownership

packages/ owns document core, editor, server, SQLite store, and the agent bridge. apps/proof-example/ is the example. src/ and server/ own the fork UI and HTTP routes. docs/conquistador-review.md defines the added review panel. LICENSE, NOTICE, and TRADEMARKS.md preserve upstream boundaries.

## Locations

- [AGENT_CONTRACT.md](AGENT_CONTRACT.md)
- [LICENSE](LICENSE)
- [NOTICE](NOTICE)
- [README.md](README.md)
- [TRADEMARKS.md](TRADEMARKS.md)
- [apps](apps/)
- [docs](docs/)
- [package-lock.json](package-lock.json)
- [package.json](package.json)
- [packages](packages/)
- [public](public/)
- [scripts](scripts/)
- [server](server/)
- [src](src/)
- [tsconfig.json](tsconfig.json)
- [tsconfig.server.json](tsconfig.server.json)
- [vite.config.ts](vite.config.ts)

## Working commands

- From `.`, run `bun install` before package work. Available commands: `bun run dev`, `bun run build`, `bun run test`.

Use [README.md](README.md) for setup details and project-specific validation. This record migration does not re-run application release or deployment gates.

## External materials and recall

Use BRAIN.md for original media, sendables, and verification evidence. Keep deployable assets needed by a build in Git with their source and license. Mem0 is optional recall through the correct Executor v2 account. Store a scope, project key, source pointer, and truth date; open the current source before using a recalled claim. Do not upload credentials, private identity, medical, finance, or employer-confidential source bodies.
