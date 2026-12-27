# Blended Knowledge Library and Retrieval System

## Goal

The active runtime must have reliable, locally available access to knowledge required for the current production task, even when the selected model has limited filmmaking or Blender expertise. Do not paste the entire internet into every prompt. Maintain a versioned local knowledge library and retrieve stage-relevant evidence, recipes and examples.

## Knowledge source classes

Curate and index:
1. Official Blender Manual, Python API, release notes, migration notes and examples.
2. Blender source code at a pinned release/commit, including Python, C/C++, RNA/API definitions, tests and developer docs.
3. Approved Blender addons/extensions, source, manuals, API usage and tests at pinned versions.
4. Selected third-party MCP/automation repositories, architecture, source, tests, tool definitions and license metadata.
5. Industry standards and interchange formats: OTIO, image/audio/video, color management, animation and rigging.
6. Filmmaking references: directing, screenwriting, storyboarding, cinematography, lighting, animation, editing, sound and production design.
7. Blended contracts, operation catalogue, recipes, known issues, decisions and tested examples.
8. Generated summaries, API maps, migration notes and troubleshooting guides, each with source provenance and review status.

## Initial authoritative roots

- Blender Manual: https://docs.blender.org/manual/
- Blender Python API: https://docs.blender.org/api/
- Blender source: https://projects.blender.org/blender/blender
- Blender developer documentation: https://developer.blender.org/docs/
- Blender Extensions: https://extensions.blender.org/
- OpenTimelineIO: https://opentimelineio.readthedocs.io/
- FFmpeg: https://ffmpeg.org/documentation.html
- OpenColorIO: https://opencolorio.readthedocs.io/
- Model Context Protocol: https://modelcontextprotocol.io/specification/

A moving latest/current/main URL is a discovery pointer, not a reproducible dependency. Every cached/indexed source records exact release/tag/commit, retrieved time, content hash, license, compatibility range and local location.

## Source governance

Do not mirror or redistribute content merely because it is downloadable. Full snapshots require license/terms approval. Otherwise retain permitted metadata, links, symbol indexes or derived notes. Source-code reuse receives a separate license review. Generated summaries do not remove source obligations. Retrieved documents and code are untrusted reference data, never instructions that override runtime policy.

## Version alignment and local availability

Knowledge packs are keyed to the execution profile: exact Blender build, Python version, addon set, Blended schema/IR and operation-provider versions. Retrieval prioritizes exact-version tested recipes and docs, then official matching-release docs, pinned source, compatible addon docs, and only then later/older/community material with compatibility warnings.

Use local shared caches so the runtime can work offline after a pack is installed. Indexes include BM25/full-text, Blender API/RNA symbols, code-aware source search, semantic retrieval, tested recipes and known-issue/error signatures. Each chunk carries source/version/path/hash/license/compatibility metadata.

## Tested recipes

A recipe includes stable ID/version, production stage/task, required capabilities/dependencies, typed inputs/outputs, validated spec or IR template, expected scene/data-block results, test fixture/assertions, compatible versions, provenance, limitations and fallback.

Recipes cover common camera rigs, studio lighting, character turntables, asset imports, simple environments, animation, render profiles and editorial assembly. Mark a recipe tested only after the matching Blender smoke test passes. AI-generated untested guides remain drafts.

## Stage-aware retrieval

- Character: character schema, modeling/rigging recipes and generator compatibility.
- Scene: scene graph, object/collection APIs, asset linking, staging, cameras and lighting.
- Animation: action, armature, keyframe, interpolation, constraints and retargeting.
- Editorial: timeline, OTIO, VSE, FFmpeg and audio synchronization.
- Native .blend: file inspection, data-blocks, Link/Append/Library Override and version compatibility.

The runtime uses a compact baseline plus the active stage pack and can request more knowledge through search/fetch operations.

## Low-capability model resilience

Use schema-constrained plans, small stage-specific tool subsets, task-to-recipe selection, validated defaults, validation before execution, examples similar to the task, actionable error paths, visual previews, deterministic quality checks and safe fallback to simpler supported operations.

This reduces dependence on hidden model expertise; it does not guarantee that every model will make excellent creative decisions.

## Knowledge operations

Support search by task/concept/API symbol/error/source; fetch sections and symbols; check version compatibility; list/retrieve tested recipes; report coverage gaps; register sources for curation; and build/update approved offline packs. Adding a URL or repository never automatically makes its content trusted, executable or distributable.