# PunterDigital patches

This is PunterDigital's build of [Arkeep](https://github.com/arkeep-io/arkeep), released as
`vX.Y.Z-pd.N` on top of upstream `vX.Y.Z`. This file lists everything that differs from
upstream (Apache-2.0, section 4(b): modified files carry this notice).

## Build and release (no change to the app)

| Change | Files |
|---|---|
| Our own release: GHCR images under `ghcr.io/punterdigital`, GitHub Releases on this repo, `-pd.N` tags | `.goreleaser.pd.yml`, `.github/workflows/release-pd.yml` (new) |
| Playwright smoke test of the built server and GUI, plus a check of the release config | `e2e/`, `.github/workflows/pd-ci.yml` (new) |
| Fork notes and these docs | `CLAUDE.md`, `PATCHES.md` (new), a note at the top of `README.md` |

Upstream's `release.yml`, `registry-metadata.yml`, `sponsors.yml` and `deps-pins.yml` are
disabled on this fork (repository setting; the files are unchanged), and so is
`agent-repository.yml` (it publishes upstream's APT/RPM repository at pkg.arkeep.io). The fork's
releases ship archives and images only, not upstream's `.deb`/`.rpm` agent packages.

## App changes

Each one gets a row here: what it does, why, the files it touches, and the
upstream PR if it was sent upstream (cards tagged `upstream` are; see `CLAUDE.md`). A row
leaves this table once an upstream release includes the change.

v0.13.0 took three of them: the test portability fix (#495), the gorilla/websocket bump for
GO-2026-6278, and upstream's own check for local destinations on a container's writable layer
(their fix for our issue #502, which replaced our `durability.go` patch). v0.13.1 took the
other two: the folder-restore guard (#4569, arkeep-io/arkeep#504, plus upstream's own
case-insensitive Windows comparison) and the `cross-spawn` 7.1.2 lockfile bump
(GHSA-ghv9-86vm-4v8m, in upstream's dependency update 8dd570a).

| Change | Why | Files | Upstream |
|---|---|---|---|
| `vue-i18n` 11.4.18 → 11.4.26 in `gui/package.json` + `gui/pnpm-lock.yaml` (with its `@intlify/*` packages) | GHSA-9qc3-h48f-7h96 (high): `sanitizeTranslatedHtml` bypass via unterminated attribute values. vue-i18n came in with upstream's GUI translations in v0.13.1; the GUI renders no translated HTML (no `v-html`), but `pnpm audit --audit-level high` failed the required npm Vulnerability Check (upstream's own `main` Security run is red on it too). Version lines only | `gui/package.json`, `gui/pnpm-lock.yaml` | Not sent (fork-only, a dependency bump upstream's next update will make); the row goes with the first upstream release that has ≥ 11.4.19 |
