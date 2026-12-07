# Publish checklist

Run through this before pushing the artifact anywhere public.
Verified against `OpenDesign-Linux-0.27.3-clean.deb`
(SHA-256 `3c3b6ee91788c0469659ce97b78ffa4fe12a1da1358b1758cb3a2bdd8cc3baa3`,
520,026,500 B) and `OpenDesign-Linux-0.27.3-clean.AppImage`
(SHA-256 `e408d171f878a69950905b2ceaf7bd63fd63be13074313638481ac4102ade2b5`,
524,141,344 B) on 2026-12-04.

## Artifact — `.deb` (primary)

- [x] Installs clean on a fresh **Ubuntu 24.04** (`apt install ./…deb`):
      `ii open-design-packaged-app 0.27.3`.
- [x] `/usr/bin/opendesign` → `/etc/alternatives/opendesign` (dpkg alternative is
      created — this required the **space-free `executableName`**; the upstream
      product name with a space made `update-alternatives` fail with
      "alternative name cannot contain whitespace" and broke the install).
- [x] Installed binary is `/opt/OpenDesign Linux (unofficial build)/opendesign`.
- [x] Desktop entry: `Name=OpenDesign Linux (unofficial build)`,
      `Exec="…/opendesign" %U`, `Icon=opendesign`.
- [x] `chrome-sandbox` is mode **0755 root:root** (electron-builder's default
      postinst detected unprivileged user namespaces and correctly did *not* set
      the SUID bit) → the app launches **without `--no-sandbox`**.
- [x] `ldd` on the app binary: **no missing libraries**.
- [x] Launch as a non-root user under Xvfb, from the desktop `Exec` path, **no
      `--no-sandbox`**: Electron loads fully and starts (no sandbox abort, no
      library-load crash; only the usual container dbus-noise + sidecar boot lag).
- [x] **ALSA dependency is the real thing.** The deb `Depends` pin
      `libasound2 (>= 1.2.0)`, so apt installs **`libasound2t64` (real ALSA)**, not
      the universe `liboss4-salsa-asound2` OSS shim. The shim's stub library is
      missing `snd_device_name_get_hint (ALSA_0.9)` and crashed Electron on load;
      an unversioned `libasound2` dep let apt pick it. Verified: with the
      constraint, `libasound2t64 1.2.11` is installed and the symbol resolves, and
      the launch no longer hits the `undefined symbol` error.

## AppImage — built in-lane but **not published** (self-build only)

Only the `.deb` is attached to the release (size). The `.deb`'s `--to all`/`--to
appimage` lane still works; these were checked when the AppImage was last built:

- [x] `AppRun` passes `--no-sandbox` (an AppImage unpacks to a user-owned
      `/tmp/.mount_*/` where `chrome-sandbox` can never be root:4755).
- [x] Contains `LICENSE`, `LICENSE.electron.txt`, `LICENSES.chromium.html`.
- [x] `resources/open-design/bin/` contains **only** `node`.

## Strips (license + hygiene) — both artifacts

- [x] Vela CLI + OpenCode companion stripped
      (`resources/open-design/bin/{vela,libexec/opencode}` — UNLICENSED).
- [x] Leaked `@ffmpeg-installer/ffmpeg/.env` (an `NPM_CONFIG_TOKEN`) stripped.
- [x] All `@ffmpeg-installer/ffmpeg/*~` editor backup files stripped.

## PII / secret scan (full payload)

- [x] No builder identity or host path leaked (no `/home/<user>/`, no build-host name).
- [x] No private keys (`BEGIN PRIVATE/RSA/OPENSSH`) — only library checks + docs examples.
- [x] No JWT secrets — only the standard zod test vector.
- [x] No real API keys — the one `phc_…` is a **public** PostHog key from the
      upstream `hyperframes` package; `AKIA…` hits are base64-WASM byte coincidences.
- [x] Only real emails are Chromium/FreeBSD/OpenBSD license-attribution addresses.

## Docs

- [x] `README.md` states: upstream tag + commit (`open-design-v0.27.3` / `2fadcd5`),
      unofficial, not affiliated, Apache-2.0, what was patched, what was stripped,
      the deb sandbox behaviour, and that Linux auto-update is unsupported.
- [x] `README.md` + `GITHUB-RELEASE-NOTES.md` explain that the `.deb` removes both
      the FUSE prompt and the `--no-sandbox` need, and that the AppImage now
      bundles `--no-sandbox` automatically.
- [x] `GITHUB-RELEASE-NOTES.md` lists both artifacts' size + SHA-256 and links
      `SHA256SUMS.txt`.
- [x] `compliance/THIRD-PARTY-NOTICES.md` is current for the exact artifact.
- [x] `patches/*.patch` apply cleanly to a fresh `open-design-v0.27.3` clone
      (`git apply --check`).
- [x] The documented patches, applied to a clean tag, reproduce the exact source
      that built these binaries (all 4 modified files diff-empty) — no drift.

## Licensing decisions still yours

- [ ] ffmpeg: keep (GPLv3 binary, rely on the published upstream source) or
      delete (Motion export stops working, poster extraction degrades).
- [ ] gsap: never publish it as a standalone downloadable asset.
- [ ] libvips: keep the `.so` files unmodified so they remain replaceable.
- [ ] Do not use "Open Design" as the name of *your* product, repo, or release.

## Release mechanics

- [x] Name the release/assets without the trademark: `OpenDesign-Linux-0.27.3-clean`.
- [x] Release notes link upstream (`https://github.com/nexu-io/open-design`) and
      the tag, so provenance is one click away.
- [x] Say plainly that upstream ships macOS/Windows only and does not support
      Linux, so nobody files Linux bugs upstream against your build.
- [x] Attach the `.deb` + `SHA256SUMS.txt` to the GitHub Release (do not commit
      the ~500 MB binary to the repo tree; the AppImage is intentionally not
      published to save space — self-build it from the same patched source).
- [ ] If you host a repo: the repo's own `LICENSE` is Apache-2.0 and its README
      repeats the unofficial disclaimer on the first screen.
