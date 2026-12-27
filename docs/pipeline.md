# Pipeline: story → movie

Modeled on the two strongest references found: `claude-movie-studio` (8-stage
film pipeline with registries) and `Blender-Pre-vis-Pipeline` (screenplay →
scene JSON → camera pass). Ours differs in one way: **every stage boundary is
a file in the spec**, so any stage can be re-run alone and the whole thing
resumes after a crash, a sleep, or a model swap.

## Stages

| # | Stage | Input | Output | Tool / job |
| --- | --- | --- | --- | --- |
| 1 | **Story** | idea / notes | `story.fountain` + `characters.yaml` + `sets.yaml` registries | agent-assisted drafting; human approves |
| 2 | **Scenes** | screenplay + registries | `scenes/*.yaml` | agent or human authors scene files |
| 3 | **Validate** | whole spec | lint report | `project_validate` (instant, read-only) |
| 4 | **Build** | `scenes/*.yaml` | `out/scenes/<id>.blend` | `scene_build` — headless `blender -b`, async job |
| 5 | **Previz** | scenes + `shots.json` | `out/previz/*.png` or `.mp4` | `shot_render` workbench, async job |
| 6 | **Review** | previz | human notes → spec edits | the UI / chat — *the only mandatory human gate* |
| 7 | **Final render** | approved spec | `out/final/frames/` | render queue, async jobs, resumable per frame |
| 8 | **Edit** | shots + clips | `out/edit.otio` → `out/final.mp4` | OTIO export + ffmpeg composite |

Stages 4–8 are pure compute: they can run unattended. Stage 6 is where a
person looks at previz and says "camera too tight, Nova enters frame late" —
those notes become spec edits, and only stages 4+ rerun.

## Resumability contract

- Every stage writes a **manifest** (`out/<stage>.manifest.json`): inputs'
  hashes → outputs' paths + hashes. `project_status` diffs spec vs manifest
  and reports exactly what's stale. Re-running a stage skips fresh outputs.
- Render jobs are **per-scene, per-frame-range** — a killed render loses at
  most the in-flight chunk; finished frames are never re-rendered.
- Nothing in `out/` is hand-edited; delete it and the pipeline rebuilds.

## Async job model (the "leave it" part)

```
client ──► render_submit {scene, output: final}      → { job_id, total_frames }
client ──► job_status  {job_id}                     → { state, done, failed[], eta }
client ──► job_cancel  {job_id}                     → stops queue, keeps finished frames
```

- Jobs live in `out/jobs/<id>/` — state is files, survives restarts.
- The MCP layer never blocks: submit returns immediately; polling is cheap.
- Headless Blender workers: N parallel `blender -b` processes, one per scene
  (or frame-chunk for the final render). Concurrency = CPU cores − 1.
- A job that dies mid-frame marks that frame `failed` and continues; the
  manifest records it so a retry only redoes failures.

## The review loop (where the GUI earns its keep)

Previz exists so iteration is cheap: workbench renders in seconds, not
hours. The shot board (phase 2) shows the previz strip next to the spec
diff — click a shot, tweak `at:`/`lens:`/`frames:` in a form, recompile,
re-previz just that shot. Chat does the same through tools:
"make shot-02's camera start wider" → agent edits `02-chase.yaml` →
`scene_build` → `shot_render` → attaches the new previz frame.

## Definition of done (v1)

- `examples/rocket-launch` equivalent runs end-to-end: `project_validate` →
  `render_submit` → `finalize` → `out/final.mp4`, with zero manual Blender
  interaction.
- Kill Blender mid-render; rerun `render_submit`; it resumes, not restarts.
- Add `03-landing.yaml` + one shot line; pipeline renders only the new work.
