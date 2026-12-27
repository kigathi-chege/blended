# Build Lock, Dependency Graph and Provenance

## Two distinct records

- blended.lock.json resolves and pins the build environment and dependencies.
- Build manifests record what one particular build consumed and produced.

The lockfile is not a log. A manifest is not a substitute for a lockfile.

## Lockfile contents

The lockfile records its schema version and project ID, Blended compiler/IR/operation-provider versions and digests, exact Blender release/build/platform, Python ABI/runtime, addon and extension IDs/versions/source/license/content hashes, asset IDs/revisions/provenance/content hashes, external generation provider/model identifiers, fonts, textures, HDRIs, audio/video and other media hashes, OCIO configuration/hash, renderer and output settings, random seeds, and relevant hardware/driver metadata.

Secrets and API keys are never stored in the lockfile. Provider/model identity may be recorded; credentials remain in the secret manager.

## Dependency graph

Every output is a node in a directed acyclic graph. Edges identify the exact input artifact revisions and fingerprints consumed to produce a downstream artifact.

Example:

Project spec -> character asset -> rig/materials -> scene assembly -> animation/lighting -> shot render -> timeline edit -> final master.

Changes invalidate only affected descendants. A transition edit must not rebuild character assets. A character revision invalidates only scenes and renders that consume that revision.

## Fingerprints

Use SHA-256 over canonicalized semantic inputs and explicit dependency fingerprints. Canonicalization requires stable ordering, normalized JSON and numbers, and no volatile timestamps in semantic inputs.

A node fingerprint includes its normalized spec/IR, exact upstream fingerprints, compiler and operation-provider versions, relevant Blender/addon/toolchain versions, render settings/seeds, and external asset content hashes. Timestamps, output paths and log lines must not change semantic fingerprints.

## Build manifests

A manifest records artifact ID/revision, build fingerprint, exact input revisions/hashes, lockfile reference, output paths relative to the project store and output hashes, execution environment, worker identity, start/end times, validation results, warnings, cache decisions, invalidation reasons, job ID and provenance chain.

Outputs are written to temporary paths, validated, then atomically published. File existence alone is not evidence of a successful build or render.

## Reproducibility levels

1. Specification reproducibility: identical authored revisions normalize to identical IR.
2. Build reproducibility: pinned inputs and execution profile produce equivalent Blender data structures and build outputs.
3. Render reproducibility: output pixels are identical or acceptably equivalent within a declared hardware/backend profile.

Do not promise bit-identical renders across arbitrary GPUs, drivers, versions or providers. State the supported target profile and record execution metadata.

## Cache and recovery

Cache keys are dependency fingerprints, not filenames or timestamps. Verify completed work units against manifests before reuse. Render work is chunked at safe boundaries. Workers write temporary files, validate image/video metadata and atomically publish outputs. Persist job state and use worker leases/heartbeats for recovery. Never silently reuse stale or incompatible cache entries.