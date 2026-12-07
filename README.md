# OpenDesign for Linux — unofficial build

An **unofficial** Linux (x86-64) build of [Open Design](https://github.com/nexu-io/open-design),
produced so Linux/Ubuntu users can run the app. The upstream project publishes
release artifacts for macOS and Windows only.

- **Upstream:** `nexu-io/open-design`, tag `open-design-v0.27.3` (commit `2fadcd5`)
- **License:** Apache License 2.0 (see [`LICENSE-APACHE-2.0.txt`](compliance/LICENSE-APACHE-2.0.txt))
- **Not affiliated with, sponsored by, or endorsed by the upstream project.**

## Files

| File | Use it when |
|---|---|
| `OpenDesign-Linux-0.27.3-clean.deb` | **Recommended.** Install with your package manager. Sandboxed, launcher entry, and it just runs — no FUSE, no `--no-sandbox`. |
| `OpenDesign-Linux-0.27.3-clean.AppImage` | Portable single-file build, no install. Sandboxing is already handled (see [Running](#running)). |
| `SHA256SUMS.txt` | Checksums for both files. |

The `.deb` is the better everyday choice. The AppImage is kept for people who
prefer a no-install single file.

## ⚠️ Trademark / naming notice

Section 6 of the Apache License 2.0 does **not** grant trademark rights. This
build therefore does not present itself as the official product:

- the files are named `OpenDesign-Linux-<version>-clean.*` (one word, not
  `Open Design`), the on-disk binary is `opendesign`, and the desktop entry
  says `OpenDesign Linux (unofficial build)`;
- "Open Design" appears only to describe the origin of the work, which §6
  explicitly permits;
- nothing here should be read as a statement that the upstream maintainers
  produced, reviewed, or support this artifact.

## Installing the .deb (recommended)

```bash
sudo apt install ./OpenDesign-Linux-0.27.3-clean.deb
```

`apt` resolves the dependencies from your own repositories and runs the install
hook, which:

- installs the app under `/opt/OpenDesign Linux (unofficial build)/` and puts an
  `opendesign` command on your PATH (via `update-alternatives`);
- adds a desktop entry labelled **OpenDesign Linux (unofficial build)**;
- configures the Chromium sandbox correctly (see below).

Then launch it from your applications menu, or run `opendesign` in a terminal.

### Why the .deb needs no `--no-sandbox` and no FUSE

- **Sandbox:** the install hook is user-namespace aware. On Ubuntu 22.04+/24.04
  (unprivileged user namespaces enabled by default) it leaves `chrome-sandbox`
  non-setuid and Chromium sandboxes through user namespaces — the modern,
  correct way, no SUID helper and no `--no-sandbox` flag. Only on kernels without
  user namespaces does it fall back to a SUID `chrome-sandbox`.
- **FUSE:** the `.deb` installs a normal directory tree, so there is no
  AppImage/SquashFS mount and no `libfuse2` requirement. This is the main reason
  the `.deb` avoids the "fuse / environment problems" the AppImage can hit.

## <a name="running"></a>Running the AppImage

```bash
chmod +x OpenDesign-Linux-0.27.3-clean.AppImage
./OpenDesign-Linux-0.27.3-clean.AppImage
```

**`--no-sandbox` is already built in** for the AppImage. An AppImage unpacks to a
per-launch `/tmp/.mount_*/` directory owned by your user, so its `chrome-sandbox`
helper is never the root-owned mode-4755 file Chromium wants, and the launch would
otherwise abort with `The SUID sandbox helper binary was found, but is not
configured correctly … aborting now`. This build's `AppRun` passes `--no-sandbox`
automatically, so you do not have to type it.

If FUSE is unavailable (some containers/WSL), the AppImage can't mount. Use the
`.deb` instead, or extract and run manually:

```bash
./OpenDesign-Linux-0.27.3-clean.AppImage --appimage-extract
cd squashfs-root && ./AppRun
```

Data, logs and runtime state live in
`~/.config/Open Design/namespaces/release-stable-linux/{data,logs,runtime}/`.
That path is inherited from upstream and is shared with an official install of the
same namespace, so don't run both at once (they would fight over the sidecar IPC
sockets and the SQLite database).

**First launch is slow** (one-time plugin seeding, SQLite init, window paint can
exceed 90 s on a cold disk). If the bootstrap window times out, relaunch — the
second start is fast because the caches are warm.

Runs on glibc ≥ 2.34 (Ubuntu 22.04+, Debian 12+, Fedora 36+). It will **not** run
on Ubuntu 20.04 (glibc 2.31).

## What this build changes

Three source files are patched relative to upstream `open-design-v0.27.3`. Each
modified file carries a prominent "MODIFIED FILE" header comment as required by
Apache-2.0 §4(b).

| Patch | File | Why |
|---|---|---|
| [`0001`](patches/0001-web-next-config-cms-host-release-guard.patch) | `apps/web/next.config.ts` | The `NEXT_PUBLIC_CMS_HOST_RELEASE` guard probed a file that also ships inside the web package tarball, so it was true in the packaged (installed) context too. The fingerprint then tried to read `apps/web/...` workspace sources that do not exist there → `ENOENT` → web sidecar crashed. Guard on `CMS_HOST_RELEASE_INPUTS[0]`, a workspace-only path. |
| [`0002`](patches/0002-tools-pack-linux-production-install.patch) | `tools/pack/src/linux.ts` (+ `config/index.ts`, `index.ts`) | Makes the Linux packaging lane work and adds the `.deb` target: (a) `ONNXRUNTIME_NODE_INSTALL_CUDA=skip` for the out-of-workspace production install (its `onnxruntime-node` hook 404s on a missing CUDA asset); (b) `overrides` / `pnpm.overrides` pinning every `@open-design/*` internal package to its local tarball; (c) `packageManager: "npm@11.11.0"` so electron-builder walks npm's flat layout, not a pnpm virtual store it can't read; (d) `--to deb` support and `--to all` = AppImage + deb; (e) a space-free `executableName` (`opendesign`) so the deb's `update-alternatives` entry is valid (dpkg rejects names with spaces); (f) an explicit `Depends:` list adding Electron's runtime libs (`libasound2 (>= 1.2.0)`, `libgbm1`, `libdrm2`, `libxkbcommon0`, `libnspr4`) that electron-builder's default omits — the `>= 1.2.0` constraint is deliberate so the broken `liboss4-salsa-asound2` OSS shim (unversioned `Provides: libasound2`) can't stand in for real ALSA; (g) the AppImage `AppRun` passes `--no-sandbox`; (h) strips of the Vela payload and a leaked `.env` (below). |

Upstream's own CI keeps the Linux lane disabled behind an `ENABLE_STABLE_LINUX`
flag, so this build is an end-to-end pass of that lane.

**No other source changes were made.** `apps/packaged`, `apps/daemon`,
`apps/desktop`, `packages/*`, skills, design systems and plugins are byte-for-byte
the upstream tag.

## ⚠️ What this build removes (license compliance)

Upstream's packaged payload bundles `@powerformer/vela-cli` (the *Vela* CLI plus
its bundled OpenCode companion). Both npm packages declare
`"license": "UNLICENSED"` — see
`tools/pack/package.json` `optionalDependencies` → `@powerformer/vela-cli@0.1.9`
→ `@powerformer/vela-cli-linux-x64@0.1.9`. **`UNLICENSED` grants no redistribution
rights at all**, so that binary is stripped from this artifact:

| Removed path | Size | Package | License |
|---|---|---|---|
| `resources/open-design/bin/vela` | ~20 MB | `@powerformer/vela-cli-linux-x64` | `UNLICENSED` |
| `resources/open-design/bin/libexec/opencode/opencode` | ~174 MB | same package (`files` list) | `UNLICENSED` |

Functional consequence: the **AMR** agent runtime (`vela agent run`, Team
collaboration features) is unavailable in this build. Everything else works —
agent detection finds and launches your own installed CLIs (`opencode`, `pi`,
`claude`, `codex`, …), design skills, design systems, design templates, plugins,
artifact previews, and video/audio poster extraction all behave normally.
If you have a legitimate license for Vela, drop the binary back into
`resources/open-design/bin/vela` and the AMR runtime will pick it up.

A second, hygiene-driven removal: the upstream `@ffmpeg-installer/ffmpeg` npm
package was published with the author's `.env` (an `NPM_CONFIG_TOKEN`) and a set
of editor `~` backup files. Neither is read at runtime, so this build excludes
them — otherwise redistributing the artifact would re-expose that token:

| Removed path | Package | Reason |
|---|---|---|
| `resources/app/node_modules/@ffmpeg-installer/ffmpeg/.env` | `@ffmpeg-installer/ffmpeg` | leaked `NPM_CONFIG_TOKEN` |
| `resources/app/node_modules/@ffmpeg-installer/ffmpeg/*~` | same | editor backup clutter |

ffmpeg's GPLv3 static binary is untouched, so poster extraction and Motion export
still work.

## Third-party components

The artifact is a repackaging of upstream's payload; the bulk of the licenses
ship inside it. Summary of what is worth knowing (full inventory in
[`compliance/THIRD-PARTY-NOTICES.md`](compliance/THIRD-PARTY-NOTICES.md)):

| Component | License | Note |
|---|---|---|
| Open Design core (`@open-design/*`) | Apache-2.0 | `LICENSE` retained in the package |
| Electron + Chromium | MIT / BSD-style | `LICENSE.electron.txt`, `LICENSES.chromium.html` retained |
| Bundled Node.js runtime | MIT | used as the daemon/web runtime |
| better-sqlite3, node-pty, onnxruntime-node | MIT | native modules |
| Albert Sans, RemixIcon, Inter, Roboto Mono | SIL OFL 1.1 / OFL | fonts |
| gsap | GreenSock "no charge" standard license | **not** an OSI license; bundling as part of an unmodified app payload is contemplated by its terms, but redistributing gsap on its own is not |
| ffmpeg (`@ffmpeg-installer/linux-x64`) | **GPLv3** (build config `--enable-gpl --enable-version3`) | statically linked binary. GPL §3 source-availability applies; the exact upstream build is `johnvansickle.com/ffmpeg` `N-47683-g0e8eb07980-static`, whose source is published there. **If you need a GPL-free artifact**, delete `resources/app/node_modules/@ffmpeg-installer/linux-x64/ffmpeg`; poster extraction then degrades gracefully, but Motion artifact export stops working. |
| sharp / libvips | LGPL-3.0-or-later | dynamic `.so`, replaceable |
| posthog-js | Apache-2.0 | in-app analytics; telemetry is off unless a sink is configured |
| jszip | MIT **or** GPL-3.0-or-later | dual; MIT branch used |
| Bundled skills / templates / plugins | their own (mostly MIT) | upstream keeps them; they retain their LICENSE files inside the payload |

## Building it yourself

```bash
git clone https://github.com/nexu-io/open-design.git
cd open-design
git checkout open-design-v0.27.3
git apply /path/to/0001-web-next-config-cms-host-release-guard.patch
git apply /path/to/0002-tools-pack-linux-production-install.patch

# builds both the AppImage and the .deb (use --to deb / --to appimage for one)
pnpm exec tools-pack linux build --to all --containerized --portable \
  --namespace release-stable-linux --app-version 0.27.3 --dir /tmp/od-build
```

The packaging lane strips the Vela payload and the leaked
`@ffmpeg-installer/ffmpeg/.env` automatically, so no manual cleanup step is needed.

Runs on glibc ≥ 2.34 (Ubuntu 22.04+, Debian 12+). It will **not** run on Ubuntu
20.04 (glibc 2.31).

## Verification performed

- daemon, web and desktop sidecars each report `ready: true` over IPC.
- `GET /api/health` → `{"ok":true,"version":"0.27.3"}`.
- `.deb` installs cleanly on a clean Ubuntu 24.04: `update-alternatives`
  `opendesign` entry created, desktop entry `OpenDesign Linux (unofficial build)`,
  `chrome-sandbox` left mode 0755 because unprivileged user namespaces are
  available, and the app launches from the desktop `Exec` path **without**
  `--no-sandbox` and without a FUSE mount.
- Artifact SHAs are in `SHA256SUMS.txt`.

## Caveats

- **Upstream never tested this platform.** Bugs may be Linux-specific and are
  not upstream's responsibility under their support terms, though they are
  welcome as reports if they reproduce on macOS/Windows.
- **Auto-update is disabled on Linux** by design (`unsupported-platform`); this
  build is not updatable in place. To move to a newer upstream release, build a
  new artifact.
- **Unaudited for distribution at scale**: the native modules were compiled on
  the build host and are glibc-version-sensitive. Test on your target distro
  before distributing widely.

---

## Which file to use when publishing

| Need | File |
|---|---|
| GitHub **Release** body (the page users land on) | [`GITHUB-RELEASE-NOTES.md`](GITHUB-RELEASE-NOTES.md) |
| The bundle's own README / repo front page | this file |
| Go/no-go before uploading | [`PUBLISH-CHECKLIST.md`](PUBLISH-CHECKLIST.md) |
| License analysis for redistribution | [`compliance/THIRD-PARTY-NOTICES.md`](compliance/THIRD-PARTY-NOTICES.md) |
| Patch with Apache-2.0 §4(b) "modified file" headers | `patches/` |
| Clean, upstream-style patch to submit as a PR | [`upstream-pr/`](upstream-pr/) + [`upstream-pr/PR-PACKAGE.md`](upstream-pr/PR-PACKAGE.md) |

`patches/` and `upstream-pr/` contain the same source changes; they differ only in
comment text. `patches/` adds the "MODIFIED FILE" header and cross-references a
redistributed derivative needs; `upstream-pr/` is what you send upstream.
