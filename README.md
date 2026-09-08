# clawdao-releases

**Public release-only repository for the ClawDao auto-update channel.**

This repository exists to serve as the **second (fallback) update
mirror** for [clawdao/clawdao](https://github.com/clawdao/clawdao). The
primary mirror is the S3-compatible storage at
`https://s3.ddn.net/ddn-hub/clawdao/`. When the primary is
unreachable, Tauri 2 clients automatically fall back to
`https://clawdao.github.io/clawdao-releases/`.

## Contents

```
.
├── README.md                    ← you are here
├── .nojekyll                    ← disable Jekyll so GH Pages serves .json as application/json
├── latest-darwin-aarch64.json   ← Tauri updater manifest (per arch, root)
├── latest-darwin-x86_64.json
├── latest-linux-x86_64.json
├── latest-linux-aarch64.json
├── latest-windows-x86_64.json
├── latest-windows-aarch64.json
└── bundles/
    └── <version>/
        ├── ClawDao_<version>_aarch64.app.tar.gz      ← macOS updater payload
        ├── ClawDao_<version>_aarch64.app.tar.gz.sig  ← minisign signature
        ├── clawdao_<version>_aarch64.dmg             ← macOS manual install
        ├── clawdao_<version>_x64.dmg
        ├── ClawDao_<version>_x64_en-US.msi           ← Windows installer
        ├── ClawDao_<version>_x64-setup.exe
        ├── ClawDao_<version>_x64_en-US.msi.sig
        ├── ClawDao_<version>_aarch64_en-US.msi       ← Windows ARM installer
        ├── ClawDao_<version>_aarch64-setup.exe
        ├── clawdao_<version>_amd64.deb               ← Linux installer
        └── clawdao_<version>_amd64.AppImage
```

Bundles older than `--keep-versions` (default 2) are auto-removed by
the publish workflow to keep the repo under the GitHub Pages ~5 GB
hard size cap.

## How the manifest URLs work

Each `latest-<arch>.json` has this shape:

```json
{
  "version": "1.0.30",
  "notes": "...",
  "pub_date": "2026-09-08T...",
  "platforms": {
    "darwin-aarch64": {
      "url": "https://clawdao.github.io/clawdao-releases/bundles/1.0.30/ClawDao_1.0.30_aarch64.app.tar.gz",
      "signature": "<base64 of minisign .sig>"
    }
  }
}
```

The `url` field is rewritten by `apps/desktop/scripts/publish-clawdao-releases.mjs`
from the S3-flavored URL that `generate-manifest.mjs` originally
produces. Tauri 2 doesn't auto-rewrite the bundle URL based on which
mirror served the manifest, so each mirror's manifest hard-codes its
own bundle base.

## Publishing a new release

The publish workflow is fully automated via the clawdao project's
`.github/workflows/release.yml` job — a release tag push triggers
`yarn publish-clawdao-releases` on each platform (mac, win), which
clones this repo, copies the platform's bundles, rewrites the
manifest URLs, and pushes back. No manual intervention is required.

Manual publish (e.g. for a hotfix between releases):

```bash
cd ../clawdao
node apps/desktop/scripts/publish-clawdao-releases.mjs \
  --version 1.0.30 --platform mac
# (set CLAWDAO_GH_RELEASES_TOKEN to a fine-grained GH App
#  installation token with contents:write on this repo)
```

## Cleanup

The repo is bounded to ~1.2 GB steady state (2 latest versions ×
~570 MB per release) by removing older bundles after each publish.
The cleanup can also be run standalone:

```bash
cd ../clawdao
node apps/desktop/scripts/publish-clawdao-releases.mjs \
  --version 1.0.30 --cleanup-only
```

A GH Actions cron workflow (added in Wave 3 of the multi-mirror
rollout) runs the cleanup every 90 days as a defense in depth.

## Why a separate repo?

- The source `clawdao` repo is private. GitHub Release assets for
  private repos return 404 to unauthenticated clients (and Tauri 2
  clients are unauthenticated GETs), so the source repo's Releases
  cannot serve as a fallback mirror.
- A dedicated public release repo decouples release publishing from
  source code visibility, while keeping the update manifest URL
  stable and the GH Pages infra free.
- Independent infrastructure from the S3 ddn.net primary: a single
  provider outage cannot take both mirrors down.

## Auth model

The publish workflow uses a **fine-grained GitHub App installation
token** with `contents:write` on this repo only. The token is created
on-the-fly by GH Actions via `actions/create-github-app-token@v1` and
never committed. The token has no access to the source `clawdao` repo
or any other repo in the org.

If the GH App is ever decommissioned, fall back to a PAT (classic) with
`public_repo` scope, scoped to this repo only, and add it as the
`CLAWDAO_GH_RELEASES_TOKEN` secret in the source repo. PAT rotation
must happen at least every 90 days.

## License

Bundles and signatures in this repo are released under the same
license as the source code (see
[clawdao/clawdao](https://github.com/clawdao/clawdao)). The repo
itself contains no executable code — only static assets and JSON
manifests.
