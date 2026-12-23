# Contributing

MooshieUI welcomes contributions. The repository's [CONTRIBUTING.md](https://github.com/Mooshieblob1/MooshieUI/blob/main/.github/CONTRIBUTING.md) is the
authoritative guide; this page summarizes it.

## Setup

Install Node.js 22.12+ or 24+, stable Rust and your platform's Tauri v2 prerequisites.
Run `npm install`, then `npm run tauri dev` for full desktop development or
`npm run dev` for the frontend alone.

## Before opening a PR

Run `npm run check`. It builds the frontend, checks i18n parity, checks that
every full-screen overlay is portaled, and runs svelte-check. Do not add new type errors or a11y warnings in the files you change.

Rust changes need both the default desktop build and the headless server check
(`--no-default-features --features server`), plus relevant tests, formatting and
linting. A Tauri reference in shared code must be gated for the desktop feature.
Documentation-only changes need behavior and link checks, not a native build.

## The three core guidelines

- i18n: every user-facing string uses `locale.t('key')`, and every key plus its
  `{placeholder}` names exist in all files under `src/lib/locales/` (remove
  unused keys when replacing a string). CI blocks on parity gaps.
- a11y: interactive elements are keyboard- and screen-reader-accessible. CI posts
  a non-blocking a11y summary for the files you change.
- Scope: changes stay within the project charter. Open a Feature Request issue
  before implementing non-trivial features and keep PRs focused on one change.
  See [[Project Scope]].

## Security, browser mode, and PR template

- Pin third-party ComfyUI custom nodes to reviewed 40-character commit SHAs in
  `src-tauri/src/comfyui/nodes.rs` (synced with `deploy/Dockerfile`). Do not
  add unpinned runtime `HEAD` updaters; managed installs upgrade pinned packs
  on startup and skip Git LFS smudge during clone.
- Pin model downloads to revision URLs with SHA-256 hashes, and pin pip installs
  with `==`.
- Classify every new `src-tauri/src/webserver.rs` command under
  `MODERATOR_COMMANDS` or `ADMIN_COMMANDS` (host process control, paths,
  tokens, and un-allowlisted installs are admin-only).
- Fill out `.github/PULL_REQUEST_TEMPLATE.md`, including Scope and the MCP
  decision.

Full detail, including the "what CI checks and how to fix each" table, is in
[CONTRIBUTING.md](https://github.com/Mooshieblob1/MooshieUI/blob/main/.github/CONTRIBUTING.md) in the repository.
