# Blender Film Pipeline

**Story in, movie out.** A local-first filmmaking toolkit: describe a story, cast characters, block scenes, animate, edit and deliver a finished film through a staged, inspectable and resumable workflow.

The thesis: **the production specification is the source of truth; trusted adapters execute it.** Blender is the initial 3D engine. New Blender builds are reproducible outputs, while existing .blend files are also first-class native project assets that can be inspected, reused and edited without losing unsupported native content.

## The three surfaces

| Surface | Who it's for | What it is |
| --- | --- | --- |
| **Spec files** | agents, power users, git | YAML/JSON project description and reviewable production decisions |
| **Simple UI** | non-techies | a thin shot board and production review surface over the same application services |
| **MCP tools** | Calculator chat, any MCP client | curated, typed filmmaking operations over the same contracts |

All three use the same project services and contracts. No client implements a separate interpretation of a project.

## Architecture (one line each)

\`\`\`text
story + project/asset/scene/animation/timeline specifications
        │
        ▼
schema + semantic validation
        │
        ▼
normalized Blended IR + dependency graph
        │
        ▼
trusted operation providers
        │
        ├── Blender (headless and interactive)
        ├── OTIO / FFmpeg editorial adapters
        └── approved asset-generation providers
        │
        ▼
versioned, inspectable production artifacts
\`\`\`

The AI Director and Scene Planner propose creative plans and typed changes. They do not generate arbitrary Python or receive unrestricted host filesystem access. Builds, reviews, approvals, dependencies and outputs are persisted so production can pause, resume and revise safely.

## Architecture v2 proposal

The initial design documents remain useful history, but the v2 RFC is the proposed review baseline for the next implementation phase. It consolidates the production workflow, canonical contracts, knowledge library, native .blend interoperability, build provenance, MCP ecosystem strategy, dedicated Calculator runtime and security model.

Start here: [docs/architecture-v2/README.md](docs/architecture-v2/README.md).

The v2 documents are proposals for review, not claims that these capabilities are already implemented. Existing design documents should be reconciled after the contracts are accepted.

## Existing documentation

- [docs/architecture.md](docs/architecture.md) — initial architecture exploration
- [docs/spec-format.md](docs/spec-format.md) — initial project specification exploration
- [docs/pipeline.md](docs/pipeline.md) — initial pipeline and resumability design
- [docs/blender-runtime.md](docs/blender-runtime.md) — initial Blender runtime and MCP exploration
- [docs/integrations.md](docs/integrations.md) — initial integrations and asset-generation research
- [docs/roadmap.md](docs/roadmap.md) — initial phased build plan
- [docs/research-sources.md](docs/research-sources.md) — initial ecosystem research

## Example

[examples/rocket-launch/](examples/rocket-launch/) — a small reference project with two scenes, character and asset registries, scene specifications, shots, a timeline and render profiles. The fixture will be reconciled against the accepted v2 schemas before implementation.
