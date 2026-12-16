# SHP Plugin Registry

Central index of plugins distributed via the **SHP Plugin Manager**.

The `manifest.json` at the root of this repo is fetched by the manager on each Refresh. Each entry describes one plugin: where to find its releases, what the asset is called, and where to install it.

## Available plugins

See `manifest.json` for the canonical list. Current entries:

| ID | Slug | Display name | Category |
|---|---|---|---|
| `shp.vocalstrip`         | `vocalstrip`         | SHP Vocal Strip              | channel-strip |
| `shp.guitarstrip`        | `guitarstrip`        | SHP Guitar Strip             | channel-strip |
| `shp.guitarroar`         | `guitarroar`         | SHP Guitar Roar              | amp-simulator |
| `shp.bassstrip`          | `bassstrip`          | SHP Bass Strip               | channel-strip |
| `shp.multibandsaturator` | `multibandsaturator` | SHP Multiband Tube Saturator | saturation |
| `shp.doubletracking`     | `doubletracking`     | SHP Double Tracking          | stereo-imaging |
| `shp.drumbus`            | `drumbus`            | SHP Drum Bus                 | bus-processor |
| `shp.master`            | `master`             | SHP Master Bus               | master-bus |
| `shp.atmos`             | `atmos`              | SHP Atmos                    | reverb |
| `shp.deharsh`           | `deharsh`            | SHP Deharsh                  | dynamic-resonance-suppressor |

Binary releases live in [`Sombre-Harfang-Productions/shp-builds`](https://github.com/Sombre-Harfang-Productions/shp-builds). DecentSampler sample libraries are listed below under [Sample libraries (DecentSampler)](#sample-libraries-decentsampler), Claude Code skills packages under [Claude Code skills](#claude-code-skills).

## Adding a new plugin

1. Add an entry to the `plugins` array in `manifest.json` (see schema below).
2. **Register the slug in `manuals/build.js`** — add a block to the `pluginConfigs` map (keyed by slug, with `title`/`fulltitle`/`subtitle`/`code`/`sn`). Without it, the plugin's release CI fails at the PDF step with `Unknown plugin slug: <slug>` and no release is published.
3. Optionally drop an icon at `icons/<slug>.png` and update `icon_url`.
4. Commit and push. The manager picks it up on its next Refresh — no app update needed.

> **Shortcut:** for a new plugin described in a `shp-roadmap` issue, use the `/createPlugins <issue#>` skill in any Claude Code session opened at `D:\projets\vst3` — it scaffolds the source repo, sets secrets, adds this manifest entry, and tags v0.1.0 automatically.

## Manifest schema (v2)

```jsonc
{
  "schema_version": 2,
  "min_manager_version": "0.1.0",  // managers older than this should refuse to use
  "plugins": [
    {
      "id":               "shp.vocalstrip",                                                        // unique, stable forever
      "slug":             "vocalstrip",                                                            // short id for paths/filenames
      "name":             "SHP Vocal Strip",                                                       // display name in the manager
      "category":         "channel-strip",
      "github_repo":      "Sombre-Harfang-Productions/shp-builds",                                 // where releases live (all plugins share shp-builds)
      "tag_prefix":       "vocalstrip-v",                                                          // tag prefix on shp-builds — must end with "-v"
      "asset_pattern":    "shp-vocalstrip-{version}-win64.zip",                                    // zip filename pattern; {version} = tag minus "v"
      "vst3_bundle_name": "SHP Vocal Strip.vst3",                                                  // exact folder name to install
      "description":      "Vocal channel strip — clean, fry, growl",
      "icon_url":         "https://raw.githubusercontent.com/Sombre-Harfang-Productions/shp-plugin-registry/main/icons/vocalstrip.png"
    }
  ]
}
```

**Critical fields:**

- `tag_prefix` — must end with `-v` and exactly match `<slug>-v`. The manager filters all `shp-builds` releases by this prefix to find the plugin's versions.
- `asset_pattern` — used to find the right `.zip` among a Release's assets. `{version}` is substituted with the tag minus the leading `v`.
- `vst3_bundle_name` — must match the exact folder name produced by the plugin's CMake build (including spaces and casing). The manager installs/uninstalls by this name.
- `id` — must never change once published. The manager keys its install state by `id`.

## Releasing a plugin

In the plugin's private source repo, on `main`:

```bash
git tag v0.1.1
git push origin v0.1.1
```

CI on the source repo (`runs-on: windows-2022`) builds the VST3, generates the versioned PDF manual from `MANUAL_FR.md`, and cross-publishes both as a Release on `shp-builds` tagged `<slug>-v0.1.1`. The manager sees the new version on its next Refresh.

## Sample libraries (DecentSampler)

Sample libraries are **not** on GitHub: they are private to the band and too big for Releases.
They are served file by file from the VPS at `https://shp-libraries.gabtech.ca/<slug>/`
(password-protected; user `shp`, password set in the manager's Settings), and listed here
under a top-level `libraries` array (managers older than v0.2.0 ignore it):

### Available sample libraries

| ID | Slug | Display name | Folder | Description |
|---|---|---|---|---|
| `shp.lib.lytany-synth`   | `lytany-synth`   | LYTANY - Synth   | `LYTANY - Synth`   | Decent Sampler dark brutalist synth — 3 analog-sampled presets |
| `shp.lib.lytany-sampler` | `lytany-sampler` | LYTANY - Sampler | `LYTANY - Sampler` | Decent Sampler sound design library — Impact, Foley, Ambient, Mechanical & Brutalist Hybrid |
| `shp.lib.lytany-drums`   | `lytany-drums`   | LYTANY - Drums   | `LYTANY - Drums`   | Decent Sampler metal drum library — 4 real acoustic sessions (Wolf, VVulf, Veil, Terres) |

### Library schema

```jsonc
"libraries": [
  {
    "id":          "shp.lib.cello",                                                  // unique, stable forever
    "slug":        "shp-cello",                                                      // folder name on the server
    "name":        "SHP Cello",                                                      // display name in the manager
    "category":    "sample-library",
    "index_url":   "https://shp-libraries.gabtech.ca/shp-cello/index.json",          // must be https://…/<slug>/index.json
    "folder_name": "SHP Cello",                                                      // folder created in the member's libraries directory
    "description": "Solo cello — sustains, pizz, spiccato"
  }
]
```

The manager downloads `index.json` (every file's path, size and sha256), then fetches **only
missing or changed files**, resumes interrupted downloads, verifies each sha256, and removes
files dropped from the library. Default install folder: `Documents\SHP Libraries\<folder_name>`.

### Publishing a library

1. Sync the library folder to the server's upload area (rclone ≥ 1.63 over SFTP, or rsync — never `--inplace`):
   `shp-publish@shp-libraries.gabtech.ca:/srv/shp-libraries/upload/<slug>/` (SSH port 2222, key auth only).
2. Publish it: `ssh -p 2222 shp-publish@shp-libraries.gabtech.ca shp-publish-library <slug> <version> --notes "What changed"`.
   This hashes the upload, snapshots it (hard links, no extra disk) and swaps it live atomically.
   Bump the version on every change: re-using the live version with different files is refused.
3. First time only: add the entry above to `libraries` in `manifest.json` and push.

Other commands: `shp-publish-library --list`, `shp-publish-library --unpublish <slug>`.

## Agent skills (Claude Code, Gemini)

Skills packages for AI agents are listed under a top-level
`skills` array (managers older than v0.2.2 ignore it). They are released on `shp-builds` like
plugins, but the zip holds skill folders (each with a `SKILL.md`) instead of a `.vst3` bundle.
The skills use the open Agent Skills `SKILL.md` format, so one package serves several agents.
The manager copies every skill folder into `%USERPROFILE%\.claude\skills\<skill>` (or
`%CLAUDE_CONFIG_DIR%\skills`), where [Claude Code](https://claude.com/claude-code) finds it, and, from
v0.2.4, into `%USERPROFILE%\.agents\skills\<skill>`, the shared folder read by Google Antigravity and
Gemini CLI. It then copies the whole package into
`install_dir`: a common folder with the same path on every PC (`C:\SHP\AIMixingAssistant` for the
mixing assistant), holding the shared rules (`AGENTS.md`, imported by `CLAUDE.md` and `GEMINI.md`), the skills' `work\`
folder and per-PC `config\`.
Without `install_dir` (and in manager 0.2.2) the package goes to `%APPDATA%\SHP\manager\packages\<slug>`.

Copies are merges: updates overwrite the package's files and delete only those dropped from the
package; uninstall removes the skills and the files the package delivered, never work files,
config or anything the user added (lists kept in `.shp-installed-skills.txt` and
`.shp-package-files.txt` inside `install_dir`).

### Available skills packages

| ID | Slug | Display name | Source repo (private) | Description |
|---|---|---|---|---|
| `shp.aimixingassistant` | `aimixingassistant` | SHP AI Mixing Assistant | [`shp-ai-mixing-assistant`](https://github.com/Sombre-Harfang-Productions/shp-ai-mixing-assistant) | REAPER skills: metal producer agent (raw song to master), double-guitar alignment, bass/lead/MIDI timing, drummer assistant, vocal balance, virtual singer |

### Skills schema

```jsonc
"skills": [
  {
    "id":            "shp.aimixingassistant",                    // unique, stable forever
    "slug":          "aimixingassistant",                        // lowercase, digits, - and _ only
    "name":          "SHP AI Mixing Assistant",
    "category":      "claude-skills",                            // historical value, kept for every agent
    "github_repo":   "Sombre-Harfang-Productions/shp-builds",
    "tag_prefix":    "aimixingassistant-v",                      // must be <slug>-v
    "asset_pattern": "shp-aimixingassistant-{version}.zip",      // zip of <package>/skills/<skill>/SKILL.md ...
    "install_dir":   "C:\\SHP\\AIMixingAssistant",                 // optional (manager 0.2.3+): common folder for the package content
    "description":   "..."
  }
]
```

Release: tag `vX.Y.Z` on the source repo; its CI packages the skills, builds the PDF manual
(slug registered in `manuals/build.js`) and publishes `<slug>-vX.Y.Z` on `shp-builds`.

## PDF manuals

The Node-based generator under `manuals/` is invoked by every plugin's release workflow to convert each plugin's `MANUAL_FR.md` into a paginated PDF. Each release on `shp-builds` carries both the `.zip` bundle and a `SHP.<Name>.-.Manual.v<version>.pdf` file (spaces in name → dots).

**How to write a manual** (structure, one-page-per-chapter limit, styled HTML components, local preview): see [`manuals/README.md`](manuals/README.md).
