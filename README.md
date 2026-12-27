<h1 align="center">React Debug Machine</h1>
<h3 align="center">Record a React session (state, DOM and network) and step back through it</h3>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
</p>

Records every state change, DOM mutation, and network request in a React app, then replays it deterministically.

![Overview](docs/assets/overview.png)

**Status:** work in progress. The player replays DOM changes; recorded state is shown but not re-applied to your app. Only the `shared` package is on npm so far; the recorder, player and devtools packages are not published, so use them from this repository.

> **Privacy:** request and response headers and bodies are recorded without redaction. Do not record sessions that carry real credentials or personal data, and do not share such recordings.

## How it works

![The recorder captures state, DOM and network into a timeline that the player replays](.github/assets/record-replay.svg)

## Project structure

```
application/        pnpm workspace root — all installable code lives here
  packages/
    shared/               event schema, serialization format
    recorder/             capture agent (Fiber, DOM, network incl. XHR)
    player/                deterministic replay engine
    react-debugmachine/   wrapper package re-exporting recorder + player + shared
    devtools/              built-in debug UI (toggle + panel) on top of recorder + player
  apps/
    demo/                 minimal sample app used to dogfood the recorder
    complex-demo/          mock chat app (conversations, streaming-style replies, edits) used to dogfood devtools against a busier tree
scripts/           bootstrap.ps1/.sh, publish.ps1/.sh — see below
docs/              architecture, design, changelog
```

## Quick start (development)

```bash
git clone "git@github.com:HenriqueCosta05/React-Debug-Machine.git"
cd React-Debug-Machine
./scripts/bootstrap.ps1        # or ./scripts/bootstrap.sh
cd application
pnpm dev                       # runs apps/demo with recorder attached
```

The intended usage once the packages are published is the drop-in devtools panel:

```tsx
import { TimeMachineDevtools } from "@henriquecosta/react-debugmachine-devtools";

<div ref={setRecordedRoot}>{/* your app */}</div>
<TimeMachineDevtools root={recordedRoot} />
```

It renders a toggle in the bottom-right corner: open it, record, reproduce the bug, stop, and scrub the timeline. For a custom debug UI, `Recorder` and `Player` come from `@henriquecosta/react-debugmachine`.

See [docs/EXAMPLES.md](docs/EXAMPLES.md) for a full record → store → replay → scrub walkthrough against a realistic checkout flow.

## Prerequisites

- Node 20+
- pnpm 11.12+ (bootstrap script installs pnpm if missing)

## Scripts

- `scripts/bootstrap.ps1` / `scripts/bootstrap.sh` — install pnpm if missing, install workspace deps, build the wrapper package
- `scripts/publish.ps1` / `scripts/publish.sh` — typecheck/test/build the wrapper package (and its workspace dependencies), bump its version, publish to npm. See [application/README.md](application/README.md) for details.

## Where to look next

- Usage examples (real-world recording/replay flow): [docs/EXAMPLES.md](docs/EXAMPLES.md)
- Development and publishing workflow: [application/README.md](application/README.md)
- Architecture and design decisions: [docs/DESIGN.md](docs/DESIGN.md)
- Changelog: [docs/CHANGELOG.md](docs/CHANGELOG.md)
- Deployment: [docs/deployment/README.md](docs/deployment/README.md)
