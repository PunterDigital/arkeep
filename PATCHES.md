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
(their fix for our issue #502, which replaced our `durability.go` patch).

| Change | Why | Files | Upstream |
|---|---|---|---|
| A folder restore into the original location of the restored paths (or a folder above it) is refused: 400 from the server (include paths, or the snapshot's sources in either stored form: imported snapshots' path array or a policy's object form), and the agent checks again after `/hostfs` translation. The error points to "Original location" (Windows targets: a folder outside it; restic's `/C/...` include paths are matched against `C:\...` targets) | restic recreates the full path below the target, so such a restore nested a copy (`…/volumes/X/var/lib/docker/volumes/X/_data`), left the originals unchanged and reported success (DR trial, card #4569) | `server/internal/api/restore_target.go` (new), `server/internal/api/snapshots.go`, `agent/internal/executor/executor.go`, tests | [arkeep-io/arkeep#504](https://github.com/arkeep-io/arkeep/pull/504) (issue #501), merged into `develop` Nov 26 after the review fixes; not in v0.13.0, so the row goes with the first release that has it |
| `cross-spawn` 7.0.6 → 7.1.2 in `gui/pnpm-lock.yaml` (transitive: `vite-plugin-pwa` › `workbox-build` › `glob` › `foreground-child`, whose range `^7.0.6` already allows it) | GHSA-ghv9-86vm-4v8m (critical, published Dec 1): command injection on Windows when spawning batch files. Build-time only (the PWA build on Linux CI), nothing in the shipped GUI, but `pnpm audit --audit-level high` failed the required npm Vulnerability Check on every branch. Lockfile only | `gui/pnpm-lock.yaml` | Not sent (fork-only). Upstream `main` already has 7.1.2 (8dd570a, a full dependency update after v0.13.0), so the row goes with the next upstream release |
