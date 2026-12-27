# Blended Canonical Contracts v1 — Proposal

This document defines the shared contracts used by the authoring formats, validator, compiler, Blender adapter, editorial adapter, CLI, MCP server, UI and Calculator runtime.

## 1. Contract authority and schema strategy

- Use JSON Schema 2020-12 as the canonical machine-readable schema language.
- YAML is an authoring syntax for human-friendly project documents. YAML is parsed into the same typed data model and validated by the same schemas and semantic validators.
- JSON is used for machine-facing interchange, normalized IR, job records, build manifests, lockfiles and the editorial timeline.
- Generate Python and TypeScript types from the canonical schemas. Do not hand-maintain parallel definitions.
- Semantic validation handles cross-file references, graph cycles, timeline overlaps, stage dependencies, asset capabilities and Blender-version constraints that are awkward to express in JSON Schema.
- Every serialized contract carries a schema identifier and version. A version change that alters meaning requires a migration or a new major contract version.

Suggested identifiers include `blended.project/v1`, `blended.asset/v1`, `blended.scene/v1`, `blended.animation/v1`, `blended.timeline/v1`, `blended.ir/v1`, `blended.job/v1` and `blended.review/v1`.

## 2. Project and identity contract

A project is a versioned graph, not a collection of unrelated prompts. The physical file layout may evolve, but logical entity IDs and relationships are stable.

- Every project has an immutable project ID and a human-readable name.
- Every character, set, prop, material, asset, scene, shot, clip, track, animation and stage has a stable ID.
- IDs are references; display names are editable labels and must never be used as the only foreign key.
- An entity revision is immutable once approved or used by a published build. Changes create a new revision with a parent revision reference.
- A project may contain both declarative Blended assets and native Blender documents.
- File paths are resolved by the project asset manager. AI-authored documents refer to asset IDs, not arbitrary host paths.

Proposed logical layout:

~~~text
project/
  project.yaml
  story/                 screenplay, story bible, narrative breakdown
  characters/            character specifications and variants
  sets/                  environments and locations
  assets/                imported/generated asset records and source media
  materials/             reusable material specifications
  scenes/                scene graphs and staging
  animations/            reusable motion clips and animation specs
  editorial/             shots, tracks, clips and transitions
  render/                named render profiles and output targets
  native/                imported or authored .blend project documents
  blended.lock.json      resolved toolchain and dependency lock
  out/                   generated builds, previews, renders and deliveries
~~~

The initial migration may retain the current example's flatter filenames. The logical contract must not depend on a particular directory nesting scheme.

## 3. Canonical coordinate and transform contract

All authored transforms use an explicit coordinate space and a single project convention:

- Right-handed coordinate system.
- Z-up.
- +X is project-right; +Y is project-forward; +Z is up.
- Linear distances are meters.
- Authored Euler angles are degrees, with explicit XYZ order.
- Canonical quaternion serialization is `[w, x, y, z]` and represents orientation, not an unwrapped spin.
- Every transform states `space: WORLD` or `space: LOCAL`; omission is invalid for operations where the distinction changes meaning.
- Camera aim may be authored as a target point or an explicit quaternion. A target point requires a declared up vector or the project default.
- Color values are sRGB hex at the authoring boundary and converted to Blender scene-linear values by the adapter.
- Adapters perform all unit and axis conversions. No consumer silently assumes Blender's internal representation is the authoring convention.

A full 360-degree or multi-turn rotation must use an explicit axis-angle/spin representation or an unwrapped rotation channel. Quaternion interpolation alone must not erase intentional revolutions.

## 4. Time and frame contract

- Project frame rate is rational: `fps_num` and `fps_den`, never a floating-point FPS as the sole source of truth.
- Blended time is integer frame ticks in the relevant timebase.
- All Blended ranges are zero-based and end-exclusive: `[start, end)`.
- Scene animation time is scene-local. Tick 0 is the first scene tick. The Blender adapter maps scene-local tick 0 to the chosen Blender native frame origin (normally frame 1) and records that mapping in build provenance.
- Shot source ranges are scene-local tick ranges.
- Timeline positions are project-global tick positions.
- Frame-rate conversion between projects, audio samples and external timebases must be explicit and deterministic. Never round a rational timebase implicitly.

This convention differs from Blender UI conventions in some places. The adapter is responsible for the conversion; authored specs must not imitate Blender's inclusive frame range by accident.

## 5. Animation contract

An animation track identifies a target entity, property channel, coordinate space, value type and ordered keyframes.

Supported v1 interpolation modes:

- `STEP`: hold the preceding key value until the next key.
- `LINEAR`: linear interpolation in the channel's value domain.
- `BEZIER`: cubic Bezier interpolation with explicit, serialized handle types and handle coordinates. No reliance on application defaults.

An optional named easing function time-warps normalized segment time before interpolation. The initial canonical set is `LINEAR`, `EASE_IN_CUBIC`, `EASE_OUT_CUBIC` and `EASE_IN_OUT_CUBIC`. Bezier control handles and easing are mutually exclusive in v1; a segment must choose one timing model.

Rotation rules:

- Quaternion orientation tracks use normalized `[w, x, y, z]` values and spherical interpolation.
- Euler tracks use degrees and explicit XYZ order; the adapter converts them deterministically.
- Axis-angle/spin tracks express deliberate turns, including more than 180 degrees.
- The schema states whether a value is local-space or world-space.
- No implicit Blender F-curve interpolation or easing defaults are allowed.

Animation clips have stable IDs, source time ranges, track definitions and optional retargeting requirements. Scene instances reference clips and define placement, time offset, playback rate and blend behavior through typed fields.

## 6. Scene contract

A scene is a declarative graph of instances and relationships. It references approved character, environment, prop, material, camera, light and animation entities by stable ID.

- Scene objects have stable IDs independent of Blender object names.
- Hierarchy and parenting are explicit.
- Object type and supported operation capabilities are declared.
- External assets are referenced by asset ID and pinned revision, not arbitrary file paths.
- Cameras, lights, world settings, render requirements and scene-local time ranges are explicit.
- Unsupported native Blender datablocks may be referenced as opaque native content, but cannot be silently modified by a generic scene operation.

## 7. Shot and timeline contract

A shot is a reusable editorial source definition. A timeline clip is an instance of a shot placed in an edit. The two must not be conflated.

A shot identifies:

- stable shot ID;
- source scene ID and scene revision;
- camera ID;
- source range `[in_tick, out_tick)` in scene-local time;
- optional handles and shot-level metadata.

A timeline clip identifies:

- stable clip ID and shot ID;
- explicit timeline start tick;
- explicit source range or a reference to the shot's default range;
- rational playback rate (v1 forward playback only);
- target track ID;
- enabled state and editorial metadata.

A transition is a separate entity with `from_clip`, `to_clip`, an explicit timeline range, effect type and curve. It does not hide duration changes inside a `transition_in` property. For v1, a dissolve must occupy an explicit overlap between the two clips; the transition range must be contained within that overlap. The same video track cannot contain an unexplained overlap. A cut is represented by adjacency without a transition object.

The editorial adapter exports the approved timeline to OTIO and/or the selected Blender/FFmpeg assembly path. The Blended timeline remains authoritative; OTIO is an interchange/build artifact unless a later approved workflow explicitly imports edits back.

## 8. Normalized IR contract

The compiler transforms validated authoring documents into a canonical, versioned Blended IR. The IR is the only input accepted by production execution adapters.

IR requirements:

- canonical serialization and deterministic ordering;
- explicit operation IDs, target IDs, typed parameters and schema versions;
- resolved references and declared dependencies;
- no embedded Python, shell, JavaScript, arbitrary expressions, `eval`, `exec` or unrestricted host paths;
- every operation belongs to an allowlisted, versioned operation provider;
- every operation declares capabilities, side-effect class, input schema, output schema and supported Blender versions;
- opaque native content is represented by stable references and capability descriptors, not flattened into invented generic structures.

The IR is inspectable and diffable. It may be serialized for review and testing, but workers must validate its signature/hash and schema before execution.

## 9. Job and stage state contracts

Job lifecycle:

`PENDING -> QUEUED -> RUNNING -> COMPLETED | FAILED | CANCELLING -> CANCELLED`

`PAUSED` may be entered from a resumable RUNNING job at a safe checkpoint. A worker lease identifies the active worker and expires after loss of heartbeat. Retry state, attempts, errors and completed work units are persisted.

Stage lifecycle:

`NOT_STARTED -> READY -> RUNNING -> REVIEW_REQUIRED -> APPROVED`

Alternative transitions include `PAUSED`, `NEEDS_REVISION`, `BLOCKED` and `FAILED`. `NEEDS_REVISION` creates a new stage revision; it does not rewrite an approved revision in place.

All mutating APIs are idempotent where practical and support an expected project/stage revision to prevent stale writes.

## 10. Tool contract conventions

- Every production tool except global knowledge discovery requires a project/workspace ID and relevant entity/revision IDs.
- Mutation tools require a stable idempotency key and expected revision.
- Mutation tools support a dry-run/plan response where meaningful before applying changes.
- Results are typed structured data with stable error codes. Human-readable explanations are additional, not the only machine contract.
- Long-running work returns a job ID immediately; it does not hold an MCP request open while Blender renders.
- Tool annotations are advisory. MCP Control policy and worker capability enforcement are the actual authorization boundary.

## 11. Compatibility and migration

- Project schema versions, IR versions, operation-provider versions and Blender versions are separate dimensions.
- A project can be read without being executable if its Blender or provider dependencies are missing.
- Unsupported project/schema versions fail with a migration or compatibility report; they are not silently coerced.
- Migrations are explicit, deterministic and produce a new project revision.
