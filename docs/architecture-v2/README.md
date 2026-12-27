# Blended Architecture v2 — Design RFC

**Status:** Proposed architecture baseline for review. Design-only; no runtime implementation is implied by this document.
**Scope:** Product architecture, canonical contracts, production workflow, knowledge system, native `.blend` interoperability, build provenance, MCP ecosystem, Calculator runtime and security.

## Purpose

Blended is an AI-native, specification-driven filmmaking and production platform. It coordinates creative direction, asset creation, scene construction, animation, cinematography, editorial assembly and delivery through a staged, inspectable and resumable workflow.

Blender is the initial 3D execution backend. It is not the architectural source of truth, and Blended must also be able to inspect, reuse and edit existing native Blender projects.

## Foundational decisions

1. **AI plans; typed specifications describe; trusted adapters execute.** The production agent must not invent or execute arbitrary Python to construct scenes.
2. **The project is an explicit graph of versioned artifacts.** Assets, scenes, animations, shots, timeline clips, dependencies and approvals have stable IDs and revisions.
3. **Production is staged but not unnecessarily serial.** Characters, sets and props may be developed in parallel; each stage has durable checkpoints and review gates.
4. **Every significant stage is inspectable and revisable.** Pausing, resuming, approving and returning to an earlier revision are first-class operations.
5. **Native `.blend` files are first-class inputs and editable project assets.** Blended inspects and edits them through Blender's supported data API and typed operations, while preserving unmodelled native content.
6. **Knowledge is a runtime capability, not a prompt dump.** Versioned documentation, source code, tested recipes and examples are locally indexed and retrieved according to the active stage and Blender toolchain.
7. **Builds are dependency-aware.** A lockfile pins the toolchain and dependencies; manifests fingerprint the dependency graph and outputs.
8. **The runtime is project-scoped and deny-by-default.** The agent cannot access arbitrary host files, execute arbitrary shell commands or run arbitrary agent-authored code.
9. **The Calculator filmmaking runtime is specialized but model-independent.** It provides filmmaking expertise, persistent project context, stage-aware workflows and a governed tool catalogue.
10. **Blended owns its MCP product interface.** Existing MCP projects contribute proven patterns and, where legally and technically appropriate, reusable code; Blended does not merely wrap a generic Blender MCP server.

## System boundaries

```text
User / filmmaker
      |
      v
Calculator: Blended Studio runtime
  - Director/orchestrator
  - specialist workflows
  - project context and production memory
  - stage-specific knowledge retrieval
      |
      v
MCP Control (governance, grants, approvals, audit)
      |
      v
Blended MCP server (typed filmmaking tools)
      |
      v
Blended application services
  - project/spec validator
  - creative planner and stage manager
  - asset and native-blend manager
  - normalized IR compiler
  - dependency resolver and build graph
  - job scheduler and review service
  - knowledge library and retrieval
      |
      +-------------------+-------------------+
      |                   |                   |
      v                   v                   v
Blender adapter     Editorial adapter    Asset providers
(headless/live)     (OTIO/FFmpeg)         (approved APIs)
      |                   |                   |
      +-------------------+-------------------+
                          |
                          v
                 versioned deliverables
```

The UI, CLI and MCP clients are different clients of the same application services and contracts. No interface should implement a separate interpretation of the project format.

## Canonical documents

| Document | Normative subject |
|---|---|
| [contracts.md](contracts.md) | IDs, schemas, time, transforms, animation, timeline, IR, tools and state contracts |
| [production-workflow.md](production-workflow.md) | Director, planner, production stages, checkpoints, reviews and invalidation |
| [knowledge-library.md](knowledge-library.md) | Versioned offline knowledge, source provenance, indexing, recipes and model robustness |
| [blend-interoperability.md](blend-interoperability.md) | Import, inspect, edit, preserve and publish native `.blend` files |
| [build-provenance.md](build-provenance.md) | Lockfile, dependency graph, fingerprints, manifests and reproducibility |
| [mcp-runtime-security.md](mcp-runtime-security.md) | Dedicated Calculator runtime, Blended MCP, MCP Control and filesystem isolation |
| [mcp-ecosystem.md](mcp-ecosystem.md) | Third-party MCP research, feature harvesting, licensing and ownership |
| [implementation-roadmap.md](implementation-roadmap.md) | Ordered milestones and exit criteria |

## What this RFC does not claim

- It does not claim that Blender files can be losslessly translated into a universal Blended schema. Native Blender data that Blended does not understand remains native and is preserved.
- It does not promise pixel-identical renders on arbitrary hardware. It defines pinned inputs, recorded execution environments and reproducibility targets.
- It does not promise that any model can independently make excellent creative decisions. It reduces model dependence through structured plans, proven recipes, constrained operations, validation, visual feedback and human review.
- It does not approve vendoring any third-party MCP implementation. Each candidate requires an exact revision and license audit.
- It does not select a final Blender release yet. The supported release must be selected by a compatibility spike and pinned in the lockfile.

## Review rule

These documents are the proposed v2 architecture baseline. The older design documents remain historical design material until the v2 contracts are accepted and the old documents are reconciled. Do not implement a conflicting contract from an older document while this RFC is under review.
