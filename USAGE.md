# Usage

Edit Markdown with comments, suggestions, and provenance in a local browser
editor, let one agent work on it over HTTP, and stamp approval on an exact text.

## Start

Needs Node.js 18+.

```bash
npm install
npm run dev     # editor on http://localhost:3000
npm run serve   # API on http://127.0.0.1:4000
```

Conquistador users run `conquistador review <file.md>`. It installs this fork from
a pinned commit, starts it on `127.0.0.1`, and opens the document.

## Features

### Collaborative editor

A Markdown editor with provenance tracking, comments, suggestions, rewrites,
and realtime collaboration. See [apps/proof-example](apps/proof-example/) for a
small example. Run `npm run demo:agent` for an agent demo.

### Agent HTTP bridge

Agents create documents with `POST /documents` and read and change them through
`/documents/:slug/...` routes: state, snapshot, edits, ops, presence, events,
and bridge comments, suggestions, and rewrites. The full flow is in
[AGENT_CONTRACT.md](AGENT_CONTRACT.md). The route list is in
[README.md](README.md#core-routes).

### Conquistador review panel

The editor shows a **Review** panel with three tabs:

- **Preview**: the document in a channel frame. Set `channel:` in the front matter to `x`, `linkedin`, `email`, `search`, or `ad`.
- **Playbooks applied**: the items in a final `## Playbooks applied` section.
- **Approval**: the approval stamp.

Documents with `ownerId: "conquistador:review"` hide Proof's **Share** and agent
buttons.

### Approval stamp

Only a person in the browser can stamp. The stamp holds the approver, the time,
and the SHA-256 of the clean Markdown. Any change to the text clears it, including
a Proof re-serialization. Agents read it with
`GET /documents/:slug/conquistador/review`. Details:
[docs/conquistador-review.md](docs/conquistador-review.md).

## Limits

- The server binds `127.0.0.1` only. There is no hosted deployment or published package.
- A stamp approves one exact text. It does not approve a send, a publication, or spend.
- For the hosted product, use [Proof](https://proofeditor.ai) by Every.
