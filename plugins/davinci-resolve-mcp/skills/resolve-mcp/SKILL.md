---
name: resolve-mcp
description: Orientation and index for DaVinci Resolve MCP work — grading, editing, conforming, delivery, media analysis, and .drp/.drt/.drx file work, live in a running Resolve or offline with none open. Load this for a map of the domain skills, the live-vs-offline servers, and the cross-cutting safety rules. The per-domain skills (resolve-color / resolve-edit / resolve-conform / resolve-delivery / resolve-media-analysis) carry the depth and self-trigger on their own descriptions; use this as the map, or when a task spans several domains.
---

# DaVinci Resolve MCP — Index

Orientation for any Resolve MCP task. This is the **map, not the depth** — each
domain skill below carries its own routing and triggers on its own `description`.
Open the one that matches, or use this when a task spans several domains. This
skill does not auto-load the others; it points at them.

## Two servers — compute offline, apply live

- **Live** — `davinci-resolve` (Python): drives a *running* Resolve via the
  scripting API.
- **Advanced / offline** — `davinci-resolve-advanced` (Node): authors
  `.drp`/`.drt`/`.drx` files and patches the project DB with **no Resolve open**.

Rule of thumb: compute grades, QC, and conform math offline; apply the result
live. Node never drives Resolve.

## Blackmagic's built-in server (Studio 21.1+)

Resolve Studio 21.1 and later ships its own MCP server, `ResolveMCP.exe` in
the Resolve install folder. Register it as **`resolve-studio`**, which is the
name this repo's skills and agents use. Resolve's own *File > Setup AI
Assistants* calls it `davinci-resolve`, which clashes with this repo's live
server, so one would replace the other. It runs alongside both servers above.
Use it where it is strongest, and leave edits to the guarded tools.

| Need | Use on `resolve-studio` |
|---|---|
| See a rendered frame (timeline, one clip, ungraded source, photo) | `get_image` |
| See a whole clip or timeline at once, as one labelled grid | `get_thumbnails` |
| Read what a grade's nodes actually contain, with CDL equivalents | `describe_grade` |
| Write a LUT or DCTL | `generate_lut`, `write_dctl` (files land in `LUT/MCP`) |
| Check whether a scripting call exists on *this* build | `search_scripting_api`, `get_scripting_api` |
| Learn what changed in Resolve since your training | `get_whats_new` (on Studio 21.2 its changelog stops at 21.0.4; nothing for 21.1 or 21.2, so check those elsewhere) |
| Fusion tool input IDs and DCTL syntax | `get_scripting_docs` |
| Optional AI-model packages some API calls need | `list_extras_packages` (ask before `install_extras_package`, downloads are GBs) |

Its `run_script` / `run_script_unsafe` run raw Python with no guards: no dry
run, no snapshot, no read-back, and the opt-in hooks in `.claude/hooks/` cannot
see what a script does. So:

- **Change the project through this repo's guarded tools** (`safe_*`, `timeline`,
  `media_pool`, …). Use `run_script` only for a gap no guarded tool covers,
  say so, and take a recoverable snapshot first (`grade_version_snapshot`, a
  timeline duplicate, or a project export).
- **Never use `run_script_unsafe` on source media.** It has full disk access, and
  the source-media rule ([AGENTS.md](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/AGENTS.md)) applies to it exactly as to a shell command.
- `get_image`, `get_thumbnails` and `describe_grade` never move the playhead.
  Prefer them over guarded tools that do.

## Domains

| Task | Skill | Kernel | Any-MCP-client prompt |
|---|---|---|---|
| Grading, looks, shot match, LUT/CDL/DRX | `resolve-color` | `color-grade-kernel.md` | `/color_grade_workflow` |
| Cutting, trimming, ranges, variants, changelist | `resolve-edit` | `timeline-edit-kernel.md` | `/timeline_edit_workflow` |
| Conform, relink, finishing QC, grade tracing | `resolve-conform` | `timeline-conform-interchange-kernel.md` | `/conform_workflow` |
| Render, deliverable QC, media/provenance | `resolve-delivery` | `render-deliver-kernel.md` | `/delivery_workflow` |
| Fusion comps (titles, MG, VFX) | `resolve-fusion` | `fusion-composition-kernel.md` | `/fusion_workflow` |
| Audio / Fairlight (tracks, buses, loudness) | `resolve-audio` | `audio-fairlight-kernel.md` | `/audio_workflow` |
| Media pool ingest / organize / multicam | `resolve-media-pool` | `media-pool-ingest-kernel.md` | `/media_pool_workflow` |
| Reading/analyzing source media | `resolve-media-analysis` | `media-analysis-guide.md` | `/analyze_media` |

## Less-common domains (no dedicated skill — go straight to the kernel/tool)

These have real coverage but low enough traffic that they route through this
index rather than their own skill:

- **Project lifecycle** — create/export/import/archive/restore projects,
  databases, settings, presets: `project_manager` compound tool →
  [docs/kernels/project-lifecycle-kernel.md](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/docs/kernels/project-lifecycle-kernel.md). Offline DB read/patch: advanced
  `project_read` / `project_db` (project CLOSED + quit/relaunch).
- **Review / annotations** — timeline markers, review reports, annotation
  copy/move/scope: `timeline_markers` → [docs/kernels/review-annotation-kernel.md](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/docs/kernels/review-annotation-kernel.md).
  Offline audit/lineage: advanced `provenance`.
- **Extension authoring** — install/remove Fuse/DCTL/Lua-Python plugins:
  `script_plugin` → [docs/kernels/extension-authoring-kernel.md](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/docs/kernels/extension-authoring-kernel.md),
  [docs/authoring/](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/docs/authoring/).
- **Pipeline (DB-as-truth)** — YAML-authored canonical project DB, staged runs
  with gates + provenance + drift: advanced `pipeline` tool →
  [resolve-advanced/README.md](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/resolve-advanced/README.md).

## Read the build before you promise a capability

**The scripting API changes per PATCH release, not per major one.** "Resolve 21"
is not a fine enough label to reason from: `GetFairlightPresets` exists on 20.2.2
and not on 19.1.3, and three surfaces reported in 21.0.4 are absent from 21.0.2.
Guidance given without knowing the build is how an agent ends up insisting a
method is there when it is not (issue #132).

So, before describing what is possible:

1. `resolve_control get_version` → note **both** `version_string` (the Resolve
   build) and `mcp.version` (this server).
2. `resolve_control check_version_support` → every recorded gate this build does
   **not** clear. With a `symbol`, it answers for one method.
3. `resolve_control api_truth "<topic>"` → each fact now carries a
   `version_context` saying whether it was measured on an older, newer, or
   identical build. **An older measurement is a prior, not a finding.**

Two failure modes worth naming, because neither announces itself:

- **`unknown` is the common answer, and it means probe — not yes.** Only
  surfaces with recorded evidence are gated; most of the API has never been
  version-bisected. Absence from the unavailable list is not a promise that a
  method exists.
- **`mcp.version` is the version this process STARTED with.** A running server
  keeps executing it, so `git pull` does not refresh the ledger until restart —
  an `api_truth` miss may mean "stale server", not "no known issues".

When a build is too old for what was asked, say so and name the floor. Do not
offer the call and let it fail.

## Cross-cutting rules (always)

- **Source media is sacred** ([AGENTS.md](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/AGENTS.md)): never modify, transcode, convert, proxy,
  relink, or derive source media unless explicitly asked. Outputs go to sidecars,
  scratch, or the analysis project root.
- **Frame-first color**: inspect Resolve-rendered frames before applying any
  grade/look/LUT/CDL/DRX, and preserve a recoverable grade version. When
  `resolve-studio` is connected, `get_thumbnails` / `get_image` is the quickest
  way to do it.
- **Guards refuse rather than fabricate** on the advanced server — read a
  "refused" message before retrying (usually wrong value space, log-encoded
  frames, missing media, or a missing optional dep; call the advanced
  `capabilities` tool).

## Deeper references

- [AGENTS.md](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/AGENTS.md) — canonical brief + the `## Domain Routing` index (all platforms).
- [docs/SKILL.md](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/docs/SKILL.md) — operating reference for both servers.
- [docs/kernels/](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/docs/kernels/) — per-action depth. [resolve-advanced/README.md](https://github.com/samuelgursky/davinci-resolve-mcp/blob/main/resolve-advanced/README.md) — offline catalog.
