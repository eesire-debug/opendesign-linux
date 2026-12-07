## OpenDesign for Linux — unofficial build (v0.27.3)

A working Linux (x86-64) build of [Open Design](https://github.com/nexu-io/open-design),
built because upstream publishes macOS and Windows artifacts only.

**Unofficial.** Produced by Linux users, not by the upstream maintainers, and not
reviewed or endorsed by them. Upstream does not support Linux, so please do not
file Linux bugs against their tracker unless the bug also reproduces on
macOS/Windows.

> **glibc ≥ 2.34.** Works on Ubuntu 22.04+, Debian 12+, Fedora 36+. Does **not**
> run on Ubuntu 20.04 (glibc 2.31).

**This release adds a `.deb`.** Install the `.deb` and the two things people hit
before — *"it wants FUSE"* and *"I have to pass `--no-sandbox` every time"* —
go away: a normal package install has no SquashFS/FUSE mount, and it sets up the
Chromium sandbox correctly so no flag is needed. The AppImage is still here for
portable use and now handles `--no-sandbox` for you automatically.

---

### Download

| File | Size | SHA-256 |
|---|---|---|
| `OpenDesign-Linux-0.27.3-clean.deb` | 496 MB (520,026,500 B) | `3c3b6ee91788c0469659ce97b78ffa4fe12a1da1358b1758cb3a2bdd8cc3baa3` |
| `OpenDesign-Linux-0.27.3-clean.AppImage` | 500 MB (524,141,344 B) | `e408d171f878a69950905b2ceaf7bd63fd63be13074313638481ac4102ade2b5` |

> The size / SHA-256 fields above are finalized in `SHA256SUMS.txt` shipped with
> this release. Run `sha256sum -c SHA256SUMS.txt` to verify.

### Install the `.deb` (recommended)

```bash
sudo apt install ./OpenDesign-Linux-0.27.3-clean.deb
```

`apt` pulls the dependencies from your own repositories and runs an install hook
that:

- installs the app under `/opt/OpenDesign Linux (unofficial build)/` and adds an
  `opendesign` command to your PATH;
- adds a desktop entry labelled **OpenDesign Linux (unofficial build)**;
- leaves `chrome-sandbox` non-setuid and lets Chromium sandbox through **user
  namespaces** (enabled by default on Ubuntu 22.04+/24.04). No `--no-sandbox`,
  no SUID helper. It only falls back to a SUID `chrome-sandbox` on kernels that
  lack unprivileged user namespaces.

Launch from your applications menu, or run `opendesign`.

### Or run the AppImage

```bash
chmod +x OpenDesign-Linux-0.27.3-clean.AppImage
./OpenDesign-Linux-0.27.3-clean.AppImage
```

**`--no-sandbox` is already built in.** An AppImage unpacks to a per-launch
`/tmp/.mount_*/` dir owned by you, so its `chrome-sandbox` is never the root-owned
mode-4755 file Chromium wants and the launch would abort with
`The SUID sandbox helper binary was found, but is not configured correctly …`.
This build's `AppRun` passes `--no-sandbox` automatically, so you don't type it.

If FUSE is unavailable (some containers/WSL), prefer the `.deb`, or extract once:

```bash
./OpenDesign-Linux-0.27.3-clean.AppImage --appimage-extract
cd squashfs-root && ./AppRun
```

---

### What works

- Desktop app (Electron), the Next.js web UI, and the `od` daemon all start and
  report healthy (`{"ok":true,"version":"0.27.3"}`).
- Agent detection finds and launches **your own** installed CLIs — `opencode`,
  `pi`, `claude`, `codex`, `aider`, `amp`, `kimi`, `kiro`, `qwen`, `hermes`,
  `cursor-agent`, `copilot`, `devin`, `trae-cli`, and the rest of the bench.
- 478 bundled plugins register; skills, design systems, design templates, prompt
  templates, and artifact previews behave normally.
- Projects, SQLite persistence, sandboxed preview, video/audio poster extraction.

### What does not work in this build

**The AMR agent runtime and Vela-backed Team collaboration are disabled.** Upstream
bundles the Vela CLI (`@powerformer/vela-cli`, plus its OpenCode companion) into
the payload, and both npm packages declare `"license": "UNLICENSED"` — which
grants no redistribution rights at all. So they are stripped:

```
resources/open-design/bin/vela                      (20 MB, stripped)
resources/open-design/bin/libexec/opencode/opencode (174 MB, stripped)
```

If you hold a legitimate Vela license, drop the binary back at
`resources/open-design/bin/vela` and AMR picks it up.

**Auto-update is disabled on Linux** by design (`unsupported-platform`). To move
to a newer upstream release, grab the new build from this repo.

**A leaked credential and working-dir clutter are stripped.** The upstream
`@ffmpeg-installer/ffmpeg` npm package was published with the author's `.env`
(containing an `NPM_CONFIG_TOKEN`) plus editor `~` backup files. Neither is read
at runtime, so this build excludes them from every artifact:

```
resources/app/node_modules/@ffmpeg-installer/ffmpeg/.env   (npm token, stripped)
resources/app/node_modules/@ffmpeg-installer/ffmpeg/*~     (backup files, stripped)
```

ffmpeg itself (the GPLv3 static binary) is untouched, so poster extraction and
Motion export still work.

---

### What this build changes vs upstream

Built from tag **`open-design-v0.27.3`** (commit `2fadcd5`). Three source files
are patched — minimal, upstreamable, each carrying a `MODIFIED FILE` header as
Apache-2.0 §4(b) requires.

**1. `apps/web/next.config.ts`** — the `NEXT_PUBLIC_CMS_HOST_RELEASE` guard probed
a file that the web package's `files` list ships, so in the packaged (installed)
context the guard was `true` while the files the fingerprint then reads
(`apps/web/**`) do not exist → `ENOENT` → the web sidecar died on start. Now
guards on `CMS_HOST_RELEASE_INPUTS[0]`, a workspace-only path.

**2. `tools/pack/src/linux.ts`** (+ `config/index.ts`, `index.ts`) — makes the
Linux lane work and adds the `.deb`:

- production install: `onnxruntime-node`'s hook 404s on a missing CUDA asset →
  inject `ONNXRUNTIME_NODE_INSTALL_CUDA=skip`;
- pin every internal `@open-design/*` to its local tarball via `overrides` /
  `pnpm.overrides` (neither npm nor pnpm dedupes a transitive internal range onto
  a root `file:` dependency, and the registry copies are private);
- `packageManager: "npm@11.11.0"` so electron-builder walks npm's flat layout,
  not a pnpm virtual store it can't read (which silently dropped hoisted deps);
- **`--to deb`** target and `--to all` = AppImage + deb;
- **space-free `executableName` (`opendesign`)** so the deb's `update-alternatives`
  entry is valid — dpkg rejects alternative names containing spaces, which broke
  installing a package built with the upstream product name verbatim;
- **explicit `Depends:`** adding Electron's runtime libraries that electron-builder's
  built-in list omits — `libasound2 (>= 1.2.0)`, `libgbm1`, `libdrm2`,
  `libxkbcommon0`, `libnspr4` — so a bare Ubuntu loads cleanly. The `>= 1.2.0`
  version constraint is deliberate: without it, apt happily satisfies `libasound2`
  with the universe `liboss4-salsa-asound2` OSS shim, whose stub library is missing
  `snd_device_name_get_hint (ALSA_0.9)` and crashes Electron at load. The
  constraint forces the real ALSA (`libasound2t64` on 24.04, `libasound2` on
  22.04) via its versioned `Provides:`;
- the AppImage `AppRun` passes `--no-sandbox`;
- automatic stripping of the Vela payload and the leaked `.env` (above).

Everything else — `apps/daemon`, `apps/desktop`, `apps/packaged`, `packages/*`,
skills, design systems, plugins, templates — is byte-for-byte upstream.

Patch files and full rationale: `patches/` and `README.md` in the release bundle.

---

### Verification

- `.deb` installs cleanly on a clean **Ubuntu 24.04**: dependencies resolve from
  the repos, the `opendesign` `update-alternatives` entry is created, the desktop
  entry reads `OpenDesign Linux (unofficial build)`, and because unprivileged user
  namespaces are available `chrome-sandbox` is left at mode 0755 — the app then
  launches from the desktop `Exec` path **without** `--no-sandbox` and without any
  FUSE mount.
- daemon / web / desktop sidecars each report `ready: true`; `GET /api/health` →
  `{"ok":true,"version":"0.27.3"}`.
- 478 bundled plugins register; `/api/agents` detects host CLIs normally.
- Native modules export the Node 24 ABI (`node_register_module_v137`).

---

### First launch is slow

One-time plugin seeding (478 plugins), SQLite init, and the first window paint can
exceed the launcher's 90-second bootstrap window on a cold disk. If it times out,
relaunch — the second start is fast. This is the most common "it didn't start"
report and is not a crash.

Logs: `~/.config/Open Design/namespaces/release-stable-linux/logs/`

---

### Licensing

- **Core Open Design:** Apache-2.0. Full text ships in the artifact at `LICENSE`.
- **Electron / Chromium:** `LICENSE.electron.txt`, `LICENSES.chromium.html`.
- **Not affiliated with, sponsored by, or endorsed by the upstream project.**
  Apache-2.0 §6 grants no trademark rights; "Open Design" appears here only to
  describe the origin of the work. The binary is `opendesign`, the desktop entry is
  `OpenDesign Linux (unofficial build)`, and the files are named
  `OpenDesign-Linux-…`, never `Open Design`.
- **Known third-party terms worth reading** (details in
  `compliance/THIRD-PARTY-NOTICES.md`): ffmpeg is a **GPLv3** static binary
  (`N-47683-g0e8eb07980-static`, source at johnvansickle.com/ffmpeg); `gsap` is
  under GreenSock's standard no-charge license (**not** OSI); libvips is **LGPL-3.0**
  and kept unmodified/replaceable; `jszip` is dual MIT/GPL (MIT elected); bundled
  skills and templates keep their own licenses.

If you need a GPL-free build, delete
`resources/app/node_modules/@ffmpeg-installer/linux-x64/ffmpeg`; poster extraction
degrades gracefully without it, Motion artifact export stops working.

---

### Building it yourself

```bash
git clone https://github.com/nexu-io/open-design.git
cd open-design && git checkout open-design-v0.27.3
git apply 0001-web-next-config-cms-host-release-guard.patch
git apply 0002-tools-pack-linux-production-install.patch

# builds both AppImage and .deb (or use --to deb / --to appimage for one)
pnpm exec tools-pack linux build --to all --containerized --portable \
  --namespace release-stable-linux --app-version 0.27.3 --dir /tmp/od-build
```

The lane strips the Vela payload and the leaked `@ffmpeg-installer/ffmpeg/.env`
automatically.

---

**Upstream:** https://github.com/nexu-io/open-design · tag `open-design-v0.27.3`
**Issue tracker for this build:** please open issues in this repository, not upstream.
