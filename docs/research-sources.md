# Research sources

Everything surveyed on 2026-12-27 and what each contributes. **Verify
licenses before copying any code** — patterns are free, code is not
automatically.

## Blender MCP servers

| Project | Take | License / notes |
| --- | --- | --- |
| `ahujasid/blender-mcp` (now "MCP for Blender", PyPI `mcp-for-blender`) | The socket protocol (:9876, JSON commands), `execute_code` escape hatch, viewport screenshots, asset integrations (Poly Haven, Sketchfab, Poly Pizza, Rodin, Hunyuan3D). Our starting addon — already on disk at `~/Downloads/blender_mcp_addon.py`. ~29k stars, most battle-tested. | MIT |
| `blenderwright` (blenderwright.holdmybeer.gg) | 279 structured/validated tools across 32 modules, mesh-quality checks, HMAC-signed socket, `uvx` install, tested on Blender 5.2 LTS. Best example of "curated tools done right". | check repo |
| `sandraschi/blender-mcp` | HTTP transport (no socket), VRM/VR import, **Video Sequencer tools**, Gaussian splats, "live bridge", fleet webapp. Closest existing thing to a movie toolkit; its `docs/COMPETITIVE_ANALYSIS.md` maps the whole ecosystem. | check repo |
| `djeada/blender-mcp-server` | Async job queue for long-running scripts — the render-job pattern we need. | check repo |
| `RFingAdam/mcp-blender` | 218 atomic tools incl. geometry nodes, mesh editing; vision refinement loop. | check repo |
| `zorak1103/blender-mcp` | HTTP MCP *inside* Blender (no separate bridge), bearer auth, shader node graphs, batch modifiers. | check repo |
| `bpype/blender_mcp` | `get_python_api_docs`, blend-file introspection — useful for agent self-help. | check repo |

## Spec → scene / script generation

| Project | Take |
| --- | --- |
| `cli-anything-blender` (PyPI) | JSON scene spec → bpy script → `blender -b` render. Closest existing shape to our compiler. |
| `blenderless` (oqton) | YAML scene configs via Hydra `_target_` pattern; reproducible scenes as data. |
| "Blender Scene Scripter" (skillbay.dev) | JSON spec → deterministic, commented, ASCII bpy script; version/diff-friendly; validation with line/col errors. Our compiler's quality bar. |
| `blender-cli` (PyPI) | `project.json` SDK: terrain ops, PBR materials, snap placement, GLB export. |

## Story → film pipelines

| Project | Take |
| --- | --- |
| `nrknithin/claude-movie-studio` | The 8-stage pipeline: plot → Fountain → registries → shots/sets JSON → builds → TTS → mix → ffmpeg → final.mp4. Our stage model; its character/set **registries** are our continuity answer. |
| `nishit47/Blender-Pre-vis-Pipeline` | Screenplay → editable scene JSON → `.blend` → camera pass (ECU/CU/MCU/LS/WA, crane/orbit, timeline cut markers). Two-phase human review gate. |
| `tin2tin/Blender_Screenwriter` + Screenplayer | Fountain inside Blender; `[[SHOT:]]` notes → auto cameras; script→sequence with multicam. |
| Fountain format (fountain.io) | Plain-text screenplay standard — our `story.fountain`. |
| OpenTimelineIO | Edit interchange; **native Blender 5.3 VSE import/export** — our `edit.otio`. |

## Characters

| Project / tool | Take |
| --- | --- |
| **MPFB 2** (extensions.blender.org) | Parametric humans inside Blender: age/build/ethnicity sliders, Rigify auto-rig, procedural skin/eyes, CC0 packs, MakeHuman asset import. The `mpfb2` backend. GPL — runtime use only. |
| `nanocle/Charakuru` | One image → Tripo mesh → Blender bones/weights/expressions → VRM 1.0, driven by agent "Skills" with per-step human review. The `avatar` backend blueprint. |
| `zjp-shadow/CharacterGen` (SIGGRAPH'24) | Single image → rigged character + UniRig auto-rigging; VRM render scripts. |
| Image→3D services | Tripo, Meshy, CSM, hunyuan2.5, Rodin/Hyper3D, Hunyuan3D (last two already wrapped by our addon). |
| Rigging services | AccuRIG, Mixamo — auto-rigging for imported/generated meshes. |

## Governance / chat

| Project | Take |
| --- | --- |
| `NIPATEAFRICA/mcp-control` (mcp.nipate.africa) | Policy-first MCP gateway: deny-by-default tool policies, safety classes, confirm/dry-run, per-caller grants, contract fingerprints, async `pendingStatus` jobs, audit, `/catalog` polling, `kind: mcp` (stdio+HTTP) and `kind: cli` servers, desktop loopback mode. Our governance layer — already Calculator-integrated. |
| Calculator `workspaces/calculator-devin-adapter` | App registry (`mcp-server`/`none-local`/`mcpcontrol` template), per-session `calc_app_` bearer, approval policy, untrusted-result wrapping, audit. Docs: `docs/app-registry.md`, `docs/app-tool-contract.md`, `docs/stdio-tools.md`. |

## Local assets already on this machine

- `~/Downloads/blender_mcp_addon.py` — the BlenderMCP addon (v1.2)
- Blender 5.3.1 via snap (`snap list` → `blender`)
- `~/.local/share/BlenderMCP/` — addon state dir
- `~/Desktop/Air/Documents/Blender/` — `90_Day_Blender_Film_Roadmap.pdf` (the learning curriculum this pipeline supports), Blender textbooks
- `~/Downloads/*.blend`, `~/stickman_walk.blend` — existing scenes to test against
