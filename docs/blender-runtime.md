# Blender runtime

## Two ways in, one set of scripts

| Mode | When | Mechanism |
| --- | --- | --- |
| **Headless** | builds, renders, exports, tests — anything unattended | `blender -b -P <compiled>.py` |
| **Live** | interactive look/feel work while Blender GUI is open | addon socket `localhost:9876` |

The compiler emits the same bpy Python either way; headless just runs it
without a UI. Live mode exists for screenshots and `execute_code` escape
hatches — not for the pipeline itself (a pipeline that needs an open Blender
window isn't a pipeline).

## The addon socket (existing)

`blender_mcp_addon.py` (ahujasid/blender-mcp, MIT) runs a TCP server inside
Blender on `localhost:9876`, JSON commands in/out. Commands we rely on:

- `get_scene_info`, `get_object_info` — introspection
- `get_viewport_screenshot` — the agent's eyes (act-then-look loop)
- `execute_code` — arbitrary bpy Python (our escape hatch)
- `get_polyhaven_*`, Sketchfab, Rodin, Hunyuan3D — asset sourcing/generation

Our MCP server wraps this socket rather than replacing it. Later option: a
new minimal addon exposing only our command set — the socket protocol is
simple enough (~200 lines) that forking is cheap if the upstream one becomes
a burden. Decision deferred; see roadmap.

## Headless invocation

```sh
blender -b --factory-startup -P out/build/scene_02-chase.py
```

- `--factory-startup` for reproducibility (no user prefs leaking in).
- Scripts are self-contained: they `import spec_loader`, read the compiled
  JSON the compiler also emits (`out/build/<id>.json` — the script is a thin
  interpreter over it, so tweaking data never requires re-running the
  compiler's codegen).
- Exit code + a `out/build/<id>.result.json` report success/failure with
  traceback — the job runner reads the file, not stdout scraping.

## Testing strategy (this is where "physics" lives)

Blender is testable headless — that changes everything:

| Layer | Test | Speed |
| --- | --- | --- |
| Spec schema | unit tests: valid/invalid fixtures, every validation rule | ms |
| Compiler | golden tests: fixture spec → assert generated bpy script compiles (`ast.parse`) and is deterministic (same input → same bytes) | ms |
| bpy semantics | `blender -b -P` smoke scripts: build scene → assert object counts, locations, material slots, camera `type`, frame range | ~5–20 s per script |
| Render | one-frame render to PNG at 320×180 workbench → assert file exists, non-trivial size | ~10–30 s |
| Integration | the `examples/rocket-launch` project end-to-end in CI-on-demand | minutes |
| MCP | fake-socket fixture (same pattern as calculator's `fake-stdio-mcp.mjs`) for tool tests; live socket test marked manual | ms / manual |

The devstack toolbox has no Blender — install it in the image
(`docker/toolbox/Dockerfile`, snap won't work in a container; use the
`.tar.xz` from blender.org) or run headless tests on the desktop host.
Open question in roadmap.

## Tool surface (v1, curated)

Read tools run instantly. Everything that compiles or renders returns a job.

```
project_status()                        -> { spec_hash, scenes[], stale[], jobs[] }
project_validate()                      -> { ok, errors[{file,line,msg,suggestion}], warnings[] }
scene_build({scene})                    -> { job_id }        # compile+build one .blend
shot_render({shot|scene, output})       -> { job_id }        # previz or final frames
render_submit({output})                 -> { job_id, frames }
job_status({job_id})                    -> { state, done, total, failed[], current_frame }
job_cancel({job_id})                    -> { state }
character_list()                        -> { characters[], backend, state }
character_build({character})            -> { job_id }        # resolve profile → rigged character
viewport_capture({view})                -> image             # live addon only
export_edit()                           -> { job_id }        # OTIO + ffmpeg finalize
blender_execute({code})                 -> result            # destructive; raw bpy escape hatch
```

Design rules borrowed from MCP Control's own lessons:

- **Honest annotations** — `readOnlyHint` only where nothing mutates; the
  escape hatch is `destructiveHint: true` so it always confirms.
- **Idempotency** — every mutating tool accepts `idempotency_key`; a repeat
  returns the original job instead of double-rendering.
- **Errors are data** — tool errors return `{code, message}` in text content
  (`invalid_arguments`, `not_found`, `conflict`, `unavailable`), never
  protocol errors; Calculator's contract wants exactly this.
- **Results are text** — JSON in a text block; `structuredContent` is dropped
  by Calculator anyway.

## Job runner (`src/jobs/`)

- Queue dir `out/jobs/`, one JSON state file per job, atomic writes.
- Workers = child processes (`blender -b`), pool size configurable.
- Frame-level granularity for renders: `render.yaml` chunks map to job
  units; finished frames are files on disk, so resume = skip existing.
- `job_status` computes `done` from the filesystem, not from memory —
  survives MCP server restarts and reboots.
