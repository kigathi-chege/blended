# Architecture

## The idea: combine the best, not merge the codebases

Several projects already prove each piece works. The "single beautiful thing"
is **one spec format + one compiler + one MCP server + one policy + one UI** —
each layer borrowing a proven pattern rather than forking a whole repo.

| Layer | Borrow the pattern from | Build |
| --- | --- | --- |
| Spec → bpy script | `cli-anything-blender`, `blenderless`, "Blender Scene Scripter" (JSON/YAML spec → deterministic commented bpy script) | our own `spec/` schema + compiler — small, learnable, ours |
| Live Blender control | `ahujasid/blender-mcp` (addon socket :9876, `execute_code` escape hatch, viewport screenshots) | keep the addon; optionally fork/extend later |
| Structured tools | `blenderwright` (279 validated tools), `sandraschi/blender-mcp` (HTTP, VSE/VRM), `djeada` (async job queue) | a thin curated tool layer on top of the socket |
| Story → scenes | `claude-movie-studio` (8 stages, registries), `Blender-Pre-vis-Pipeline` (screenplay → scene JSON → cameras) | our pipeline stages, our spec |
| Screenplay | Fountain format, `tin2tin/Blender_Screenwriter` | Fountain files + tiny parser/linter |
| Characters | MPFB 2 (parametric humans), Charakuru/CharacterGen (image → VRM avatar), Rodin/Hunyuan3D (already in addon) | character profiles in spec → generator backends |
| Edit/assembly | OpenTimelineIO (native in Blender 5.3 VSE), ffmpeg | OTIO export + ffmpeg composite |
| Governance | MCP Control (`mcp.nipate.africa` desktop mode): policy files, grants, audit, fingerprints, async `pendingStatus` | one `blender.policy.yaml` |
| Chat surface | Calculator app registry (`none-local` app or `mcpcontrol` template) | register once, tools appear as `blender__*` |

**License note:** verify before vendoring code. blender-mcp is MIT; MPFB is
GPL (use it as a Blender addon at runtime, don't copy its code into ours);
others vary. Borrowing *patterns* is always safe.

## Components

### 1. Spec (`spec/` in this repo — pure data, no Blender needed)

A project is a folder of text files. See [spec-format.md](spec-format.md).

```
project/
  project.yaml        # title, fps, resolution, renderer, frame range, units
  story.fountain      # the screenplay (optional for non-narrative pieces)
  characters.yaml     # profiles: parametric specs or generated-asset refs
  sets.yaml           # environments/locations registry (continuity)
  scenes/
    01-launch.yaml    # one file per scene: objects, cameras, lights, animation
    02-chase.yaml
  shots.json          # edit decision list: which scene/camera/frames per shot
  render.yaml         # output: format, samples, denoise, post
  out/                # generated: .blend, frames, clips, edit.otio, final.mp4
```

Rules:

- **Add a scene** = drop a file in `scenes/`, add a line to `shots.json`.
- **Remove** = delete the file + the shot entry. Nothing else references it.
- **Change anything** = edit the YAML; recompile; the diff *is* the change.
- Every entity has a stable `id` so shots, characters and sets can reference
  each other by name, never by position.

### 2. Compiler (`src/compile/`)

Pure functions: spec files → one bpy Python script per build target
(`scene_<id>.py`, `edit.py`, `render_all.py`). Deterministic output — same
spec, byte-identical script — so generated code can be committed, diffed and
reviewed like hand-written code. This is also the teaching surface: the
compiler's output *is* readable Blender Python.

### 3. Blender runtime (`src/blender/` + addon)

Two execution modes, same compiled scripts:

- **Headless**: `blender -b -P scene_01.py` — builds scenes, renders frames,
  exports GLB/OTIO. This is the workhorse for "leave it until complete" and
  for tests. No GUI, runs in the devstack toolbox or on the desktop.
- **Live**: the existing BlenderMCP addon socket (`localhost:9876`, JSON
  commands) for interactive work — viewport screenshots, `execute_code`,
  scene inspection. Our MCP server wraps it.

Async everywhere it matters: renders and builds return a **job id**;
`job_status` polls. Never hold an MCP call open past ~25 s (Calculator's
broker times out at 30 s).

### 4. MCP server (`src/mcp/`)

One stdio (or loopback HTTP) MCP server exposing **curated tools**, e.g.:

| Tool | Risk | What it does |
| --- | --- | --- |
| `project_status` | read | list scenes/shots/states, what's stale vs spec |
| `project_validate` | read | spec lint: missing refs, bad ids, schema errors |
| `scene_build` | write | compile + run one scene headless, returns job id |
| `shot_list` / `shot_render` | read/write | EDL queries; render one shot (async job) |
| `render_submit` / `job_status` / `job_cancel` | write/read/write | render queue |
| `character_create` | write | spawn from profile (MPFB params or generated asset) |
| `character_list` | read | profiles + their build state |
| `viewport_capture` | read | live screenshot via addon (when Blender GUI open) |
| `blender_execute` | destructive | raw `execute_code` escape hatch — always confirms |
| `export_edit` / `finalize` | write | OTIO edit, ffmpeg composite → `final.mp4` |

Annotations are honest (`readOnlyHint`/`destructiveHint`) — MCP Control
policy and Calculator approvals key off them.

### 5. Governance: MCP Control desktop

`mcp-control` runs loopback on this machine (`gateway.yaml`, `kind: mcp`
pointing at our server — or `kind: cli` wrapping `blender -b` directly).
Its `blender.policy.yaml` is the add/remove switchboard: expose exactly the
tools we want, pin safety classes, require `confirm` on destructive ops,
keep fingerprints so an upstream schema change disables the tool until
reviewed. Grants per caller; every call audited.

Calculator sees it as a `none-local` app (`http://127.0.0.1:<port>/mcp/blender`,
bearer) or via the built-in `mcpcontrol` template — tools surface as
`blender__scene_build` etc. in chat with Calculator's own approval prompts.

### 6. UI (phase 2)

A thin local web "shot board": scene list, character cards, shot strip,
render queue, preview frames. It reads/writes the *same spec files* — the UI
is just another compiler client. Later it can become a Calculator host page
with page tools, or a Blender sidebar panel in the addon.

## Data flow: "leave it until complete"

```
plot ──► screenplay.fountain ──► registries (characters/sets) ──► scenes/*.yaml
      ──► shots.json (edit decision) ──► render jobs ──► clips
      ──► edit.otio ──► final.mp4
```

Each arrow is a file. A crash at any point resumes from the last good file.
Stage outputs live under `out/` and are never hand-edited.
