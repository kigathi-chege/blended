# Native Blender File Interoperability

## Purpose

Existing Blender projects are first-class Blended inputs. Users must be able to import, inspect, understand, reuse, edit, revise and export native .blend documents through the same project-scoped specification and review workflow used for newly authored scenes.

Blended must not attempt to losslessly translate every Blender feature into its own schema. Blender's native data remains authoritative for features that Blended does not understand.

## Inspection contract

Use a pinned, compatible Blender runtime and Blender's supported data API. Do not make a custom binary parser the primary read/write path.

The inspector produces a versioned inventory of file/version metadata, scenes, view layers, collections, objects, hierarchy, transforms, constraints, meshes, materials and node graphs, images and external resources, cameras, lights, armatures, actions, drivers, NLA tracks, modifiers, Geometry Nodes, compositor nodes, VSE strips, linked libraries, overrides, packed resources, missing paths and custom properties.

Every inventory entry declares one of: understood-and-editable, understood-read-only, opaque-native-preserved, unsupported, or unavailable. Inspection failure must be explicit; content must never disappear silently from the report.

## Explicit native-file modes

- OPEN_AS_PROJECT_COPY: create a managed copy; preserve the original.
- APPEND: copy selected data-blocks into the project for independent editing.
- LINK: reference source-library data-blocks; linked content is not assumed directly editable.
- LIBRARY_OVERRIDE: create a supported local override where the Blender version and data-block type permit it.
- REFERENCE_ONLY: inspect and reference without mutation.

These modes are semantically different. The requested mode is explicit and recorded in project provenance. Capability checks are data-block- and Blender-version-specific.

## Identity and edit plans

Blender names are mutable and may be duplicated. An editable managed copy may receive stable blended_id custom properties on supported IDs. Read-only inspection must not mutate the original. Ambiguous name-based selectors fail closed.

A native edit patch includes the target document ID and expected revision/hash, target data-block ID/type, versioned operation ID, typed parameters, capability requirements, expected effects and validation assertions. The agent proposes the patch; a validator checks it; a trusted operation provider applies it.

Initial operation families: inspect/snapshot; collection and object creation/renaming; transforms; selected visibility and render settings; supported material/node templates; cameras and lights; catalogued modifiers; append/link; supported keyframes; preview render; save-as-new-revision.

Unsupported operations return a capability report and safe alternatives. They never fall back to arbitrary Python.

## Transactional edit lifecycle

1. Resolve the selected file into a managed working copy.
2. Inspect it and record a pre-edit inventory and content hash.
3. Resolve targets and operation capabilities.
4. Produce a dry-run plan and impact summary.
5. Apply only an approved typed patch in an isolated worker.
6. Save to a temporary new revision, never over the original.
7. Reopen the result in a fresh Blender process and validate it.
8. Compare pre/post inventories and flag unexpected changes.
9. Publish the new revision only after validation and required approval.

Unmodelled native content is preserved by editing the native document in Blender itself. Blended must not reconstruct a complex file solely from a lossy inventory.

## Paths and compatibility

External resources are inventoried with data-block, source path and expected type. Missing dependencies are reported. Approved resources are copied or mapped into the project asset store according to policy. Relative paths are preferred; packing is an explicit packaging action.

The worker checks file compatibility before opening, linking or appending. Required migration creates a separate revision and keeps the source unchanged. A newer-version file must not be assumed readable by an older worker.

## Initial MCP operations

- blend_inspect
- blend_get_inventory
- blend_get_capabilities
- blend_plan_edit
- blend_validate_patch
- blend_apply_patch
- blend_render_preview
- blend_compare_revisions
- blend_publish_revision

Every mutation is project-scoped, revision-checked and audited.

## Acceptance tests

- Inspect an existing .blend without modifying its bytes.
- Inventory scenes, collections, objects, materials, cameras, lights and animation.
- Create a managed copy and retain the original hash.
- Append and link a known collection using explicit modes.
- Apply a typed edit, save a new revision, reopen it and verify the change.
- Verify unrelated native content remains present after an edit.
- Reject ambiguous targets, unsupported operations and incompatible versions without modifying the source.
- Prove the worker cannot access paths outside authorized project/import roots.

## Reference entry points

- https://docs.blender.org/api/current/info_overview.html
- https://docs.blender.org/api/current/bpy.types.BlendData.html
- https://docs.blender.org/api/current/bpy.types.BlendDataLibraries.html
- https://docs.blender.org/manual/en/latest/files/linked_libraries/link_append.html
- https://docs.blender.org/manual/en/latest/files/linked_libraries/library_overrides.html

These are discovery URLs only. Production packs must pin exact release documentation and source revisions.