# Blender Film Pipeline

**Story in, movie out.** A local-first filmmaking toolkit: describe a story,
cast characters, block scenes, and walk away — the pipeline builds, renders,
edits and delivers a finished clip, resumable at every stage.

The thesis: **the spec is the source of truth, Blender is a build artifact.**
Everything the movie needs lives in plain, diffable text files. Blender
(`.blend`), renders and video are outputs you can always regenerate.

## The three surfaces

| Surface | Who it's for | What it is |
| --- | --- | --- |
| **Spec files** | agents, power users, git | YAML/JSON project description — the thing you learn to write |
| **Simple UI** | non-techies | a thin "shot board" web panel over the same spec (phase 2) |
| **MCP tools** | Calculator chat, any MCP client | curated `blender__*` buttons over the same spec |

All three drive the same compiler. Nothing is a one-off script.

## Architecture (one line each)

```
story.fountain + characters.yaml + scenes/*.yaml + shots.json + render.yaml
        │  spec compiler (deterministic: same spec → same bpy script)
        ▼
   bpy Python ──► Blender (live socket for interactive, `blender -b` headless for builds/renders)
        │
        ▼
   MCP server ──► MCP Control policy (add/remove tools, safety, grants, audit)
        │
        ▼
   Calculator app ──► chat widget / approvals / audit
```

## Docs

- [docs/architecture.md](docs/architecture.md) — layers, components, and what we borrow from which existing project
- [docs/spec-format.md](docs/spec-format.md) — the project spec schema (the core of everything)
- [docs/pipeline.md](docs/pipeline.md) — the stage-by-stage movie pipeline, resumability, async render jobs
- [docs/blender-runtime.md](docs/blender-runtime.md) — addon socket protocol, MCP tool catalog, headless mode, testing
- [docs/integrations.md](docs/integrations.md) — MCP Control, Calculator app, character generation, edit/assembly
- [docs/roadmap.md](docs/roadmap.md) — phased build plan and testing strategy
- [docs/research-sources.md](docs/research-sources.md) — every repo surveyed and what to take from it

## Example

[examples/rocket-launch/](examples/rocket-launch/) — a minimal project:
one scene, one character profile, one shot, one render config.
