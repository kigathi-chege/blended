# Implementation Roadmap After Architecture Review

## Guiding rule

Build specification, knowledge and execution foundations before broadening the tool surface. Prove each layer independently, then prove one complete short-film workflow. Do not build a large generic MCP catalogue before the underlying operations work.

## Milestone 0 — Architecture and contract ratification

Deliver accepted architecture decisions and non-goals; JSON Schema 2020-12 contracts for project, asset, scene, animation, timeline, IR, job, stage and review; consistent terminology and IDs; corrected Rocket Launch fixture; Blender compatibility decision from a test matrix; and a reviewed third-party MCP source/license register.

Exit: older design documents align with accepted contracts or are explicitly superseded. The fixture passes schema and semantic validation.

## Milestone 1 — Knowledge and compiler foundation

Deliver the versioned source registry and local knowledge-pack format; exact-version Blender Manual/API/source indexing; stage-aware retrieval and tested recipe format; parser, schema and semantic validators; deterministic normalized IR and operation registry; CLI inspect/validate/plan; lockfile parser and dependency fingerprint engine.

Exit: fixture produces stable IR, and a low-capability model can use task schemas, retrieved recipes and validator feedback to create a valid plan without writing code.

## Milestone 2 — Blender runtime and native .blend support

Deliver an isolated headless worker and capability handshake; typed operations for primitives, collections, materials, cameras and lights; .blend inspector and semantic inventory; managed-copy, append, link and supported Library Override flows; typed edit patches and save-as-new-revision; reopen-and-validate tests; manifests and dependency invalidation.

Exit: import an existing .blend, inspect it, apply a supported typed edit, save and reopen a new revision, and verify both the intended change and preservation of unrelated native content.

## Milestone 3 — First complete short-film vertical slice

Deliver project/story breakdown, proxy assets and sets, scene blockout, camera staging, simple object animation, explicit shot source ranges and timeline placement, cut/dissolve assembly, preview/final render profiles, resumable jobs and verified outputs.

Exit: Rocket Launch creates a coherent short MP4 from project specification with inspectable artifacts and checkpoints at every major stage.

## Milestone 4 — Production Director and staged creative workflow

Deliver Director/Orchestrator and Scene Planner; stage graph, approvals, review notes, pause/resume and revision branching; character/asset production; preview review and dependent-output invalidation; reusable camera, lighting, blocking and animation recipes.

Exit: a user can direct the production through character, scene, animation, cinematography and editorial stages, pause/revise/approve each and resume without losing state.

## Milestone 5 — Blended MCP and Calculator Studio runtime

Deliver the Blended-owned MCP contract/server; MCP Control policies, grants, confirmations, audit and schema fingerprints; dedicated Calculator Blended Studio runtime; project memory, stage-aware context and knowledge retrieval; specialist workflow profiles and tool-subset loading; project-scoped worker capabilities.

Exit: Calculator operates the tested local pipeline without bypassing schemas or execution policy.

## Milestone 6 — Production-grade expansion

Add robust character modeling/rigging, action library and retargeting, environment/asset generation, audio/dialogue/music, advanced editorial/compositing, optional shot-board UI, and remote render workers only after local security and provenance are mature.

## First vertical slice scope

Use simple geometry, few scenes and limited movement. The goal is proving the production architecture, not claiming feature-film quality before the workflow is reliable.