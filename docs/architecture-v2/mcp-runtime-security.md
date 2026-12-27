# Blended Studio Runtime, MCP and Security

## Dedicated Calculator runtime

Create a purpose-built, model-independent Calculator runtime named Blended Studio. It is a filmmaking Director and production orchestrator, not a generic chat profile with a large tool list.

It receives canonical contracts, project context, stage-aware knowledge packs, tested recipes, specialist workflow profiles, visual inspection capabilities and a governed tool catalogue. It reasons about creative intent and proposes typed plans; application services validate and execute them.

## Runtime responsibilities

- Understand production brief, screenplay, story bible, cast, visual style and approved decisions.
- Know active stage, dependencies, checkpoints, pending approvals, stale outputs and running jobs.
- Select stage-specific knowledge and specialist workflow profiles.
- Produce typed plans and patches, request semantic validation and present previews.
- Respect revision-specific approvals and human review gates.
- Remain model-provider agnostic.

Begin with one orchestrating Director and specialist workflow profiles (Story Analyst, Director, Character Designer, Production Designer, Storyboard Artist, Animator, Cinematographer, Editor and Technical Director). Add separate agents only when parallelism and isolation offer measurable benefit.

## Context assembly

Each request gets compact global policies/contracts, active project summary, relevant artifact revisions, stage instructions, selected specialist profile, relevant knowledge chunks/recipes, and only the tools needed for that stage. Conversation history is not the source of truth for project state.

## Blended MCP interface

Blended owns typed, project-scoped tools. Initial families: project inspect/validate; knowledge search/fetch/recipe; stage plan/validate/start/pause/resume/approve/revise; asset/character inspect/build; scene plan/build/inspect; native blend inspect/inventory/capabilities/plan/apply; animation plan/apply/preview; shot/timeline/transition operations; render submit/status/cancel; revision compare/publish; visual critique.

Every mutation requires an authorized project/workspace, stable entity/revision IDs, expected revision and idempotency key. Long-running work returns a job ID. Results use structured data and stable error codes. Tool annotations are advisory, not the security boundary.

## MCP Control relationship

Use Nipate MCP Control for policy, caller grants, confirmation, schema fingerprints and audit. The dedicated Calculator runtime calls Blended MCP through that governance layer. MCP Control governs access; Blended application services enforce project semantics; workers enforce filesystem and execution capabilities.

## Filesystem and execution security

The active agent has access only to explicitly granted project roots and managed import roots. Enforce path canonicalization, symlink-escape protection, project-relative asset references, file-type/size limits and separate input/output/cache roots.

- Deny arbitrary host paths, shell commands, network destinations and agent-generated Python in production workflows.
- The worker can read approved project inputs and write only designated temporary/output paths.
- Do not expose host secrets, SSH keys, browser profiles or unrelated user files.
- Run Blender in a least-privilege process/container with resource limits and a controlled environment.
- Keep the Blender bridge on loopback or a secured transport with authentication, request correlation and replay protection.
- Apply typed allowlisted operations only; no silent fallback to execute_code.
- Save edits to new revisions and validate by reopening in a fresh worker.
- Treat knowledge, project files, imported blend content and external tool results as untrusted data.

Developer diagnostics may have a separate explicit permission mode, disabled for the Director by default.

## Acceptance criteria

- A low-capability model can complete a constrained task using a tested recipe and validator feedback.
- The runtime receives only stage-relevant tools and knowledge, with retrieval on demand.
- Project state survives new chats and is not reconstructed from conversation history alone.
- An agent cannot access files outside granted roots.
- Invalid/unapproved operation requests never reach Blender.
- Every mutation is attributable to plan, project revision, caller and provider version.