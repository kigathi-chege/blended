# Production Workflow and Creative Planning

## 1. Product model

Blended is a production workflow, not a single prompt-to-render action. A project moves through inspectable stages. Each stage consumes versioned artifacts, produces versioned artifacts and declares its dependencies.

The production sequence is intentionally staged but supports parallel work and iterative feedback.

## 2. Production stages

| Stage | Purpose | Principal outputs |
|---|---|---|
| 0. Brief and story | Understand the brief, genre, audience, runtime, tone and screenplay | Project brief, story bible, screenplay, narrative beats |
| 1. Production design | Design cast, environments, props, materials and visual references | Approved character and asset revisions, set designs, asset registry |
| 2. Storyboard and previs | Break the story into scenes and shots; establish staging and visual intent using proxies where needed | Scene breakdown, storyboard panels, shot list, animatic/previs |
| 3. Scene assembly | Instantiate approved cast, sets, props, cameras and lights | Scene graph and blockout revisions |
| 4. Animation and performance | Add character acting, object motion, camera motion and effects | Reusable animation clips and scene animation revisions |
| 5. Cinematography and look development | Refine composition, camera, lighting, atmosphere, color and render look | Approved shot configurations and preview renders |
| 6. Editorial | Place shot instances on tracks, refine timing and transitions, add audio | Versioned editorial timeline and edit previews |
| 7. Final rendering and mastering | Render approved work, composite, mix, validate and package | Final media, checksums, project manifest and delivery package |

Storyboarding, asset development and rough editorial can overlap. Characters, sets and props can be developed in parallel. Scene blockout can use proxy assets while final assets are still being reviewed. The final render gate requires the relevant assets, scenes, animation, cinematography and editorial revisions to be approved or explicitly waived by an authorized user.

## 3. Director and planner responsibilities

The Director/Orchestrator is responsible for production-level reasoning, not direct execution. It:

1. interprets the user's creative intent and the existing project context;
2. decides which stage or specialist workflow should act next;
3. requests plans from constrained specialist workflows;
4. checks that proposed changes respect the story bible, approved assets and continuity;
5. submits plans to semantic validation;
6. presents visual previews and explicit trade-offs for review;
7. requests approval before crossing configured human gates;
8. schedules only operations whose dependencies and permissions are satisfied.

The Scene Planner translates screenplay beats and approved creative direction into scene, staging and shot proposals. It proposes entity references, spatial arrangements, camera intent, lighting intent and timing. It does not emit executable Python.

## 4. Specialist workflows

Initial specialist roles are workflow profiles, not necessarily separate autonomous agents:

- Story Analyst / Screenwriter
- Film Director
- Character Designer
- Production Designer
- Storyboard Artist
- Animator
- Cinematographer
- Editor
- Technical Director / Supervisor

The first implementation should use one orchestrating model runtime with stage-specific role instructions, schemas, knowledge packs and tool subsets. Delegate to separate agents only where parallelism and isolation provide measurable value.

## 5. Checkpoints and review

Each stage revision has:

- inputs and input revisions;
- a proposed plan;
- validated output specifications;
- generated preview artifacts;
- warnings and unresolved issues;
- reviewer identity and decision;
- approval timestamp and approved revision ID;
- dependency fingerprints.

A checkpoint is durable. The user can pause a stage, inspect its inputs and outputs, request a revision, approve it, or return to a prior approved revision.

Approval is revision-specific. Approval of Character Nova revision 4 does not silently approve revision 5. A downstream stage must declare the exact upstream revision it consumed.

## 6. Dependency invalidation

Changing an upstream artifact marks only dependent descendants stale. Examples:

- Changing a character's costume invalidates the affected character build and scenes/shots that consume that revision; it does not invalidate unrelated sets.
- Changing a shot's source range invalidates the affected editorial output, not the underlying 3D scene render if the rendered frames remain available.
- Changing a timeline transition invalidates the edit assembly and final master, not character or scene assets.
- Changing a Blender addon version invalidates outputs that depend on that addon/provider according to the build graph.

Stale outputs remain available as historical revisions but cannot be misrepresented as current.

## 7. Stage controls

The workflow service must expose typed operations for:

- inspect stage status and dependency readiness;
- create a stage plan;
- validate a plan;
- start a stage;
- pause at a safe checkpoint;
- resume from the last committed checkpoint;
- cancel a stage/job;
- request changes with review notes;
- approve a specific revision;
- compare revisions;
- restore an earlier revision as a new branch/revision.

A paused stage must preserve enough state to continue without reconstructing its entire history from chat messages.

## 8. Creative quality and low-capability model resilience

The product must not depend on a model being an expert Blender artist. Reliability comes from a production system around the model:

- validated project templates and genre/shot recipes;
- camera, lighting, blocking and animation presets;
- a curated operation catalogue with typed parameters;
- stage-specific input/output schemas;
- known-good examples that run on the pinned Blender version;
- explicit constraints and defaults;
- deterministic validators and lint rules;
- previews and visual critique loops;
- minimum acceptance checks before approval;
- safe fallback to simple, known-good compositions when a model cannot resolve a more ambitious request.

The system should report uncertainty and request human direction when creative intent cannot be inferred safely. It should never claim that a weak model will automatically produce professional-quality film. It should make decent, valid, reviewable results easier to obtain.
