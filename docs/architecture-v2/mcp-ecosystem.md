# MCP Ecosystem Research and Feature Harvesting

## Strategy

Study relevant Blender MCP projects, retain their strongest patterns and reuse compatible code only after an exact revision, license and security review. Blended owns its filmmaking contracts and MCP product interface; it does not merely wrap a generic Blender MCP server.

## Candidates to investigate

| Candidate | Features to evaluate | Initial disposition |
|---|---|---|
| blenderwright | Structured tool catalog, signed local bridge, validation, visual feedback, mesh-quality checks | Reference for typed tools, bridge security and visual QA |
| ahujasid/blender-mcp / MCP for Blender | Mature bridge, viewport capture, asset providers, community usage | Compatibility adapter candidate; execute-code model is not our production model |
| sandraschi/blender-mcp | Video Sequencer, HTTP transport, VRM and media workflows | Evaluate editorial and specialized capabilities |
| djeada/blender-mcp-server | Async jobs, staged guidance, recipes and compact tool profiles | Reference for resumable work and stage-aware context |
| RFingAdam/mcp-blender | Modular handlers, dispatch and capability coverage | Evaluate architecture/tests; verify current license |
| zorak1103/blender-mcp | Authenticated HTTP and typed operation patterns | Evaluate transport and operation design |
| bpype/blender_mcp | Lightweight addon/server separation and API introspection | Evaluate simplicity and maintenance |

This is a research shortlist, not a statement that every candidate is approved or production-ready. Recheck capability claims at the exact revision.

## Feature-harvesting process

For every candidate:
1. Record canonical URL, owner and exact commit/release.
2. Inspect license, SPDX metadata, notices and transitive dependency licenses.
3. Map features to Blended requirements and identify gaps.
4. Read implementation and tests; do not rely on README claims alone.
5. Evaluate Blender compatibility, security, maintenance and test quality.
6. Decide: adopt pattern, wrap library, vendor component, fork with reason, or reject.
7. Record copied files, modifications, notices and attribution.
8. Pin approved dependencies and run Blended tests.

## Feature coverage matrix

Evaluate addon lifecycle and main-thread dispatch; socket/HTTP transports; authentication/signing/replay protection; structured tool schemas; headless process management; async jobs/cancellation/recovery; screenshots/image results; scene/object/data-block inspection; Link/Append/Override; Geometry Nodes/materials/modifiers; animation/armatures; camera/light/render/compositing; VSE/OTIO; audio/media; error normalization/logging/tests; documentation/version compatibility.

## What Blended owns

Blended owns domain/project contracts, operation catalogue, stage model, normalized IR, permission/capability model, provenance, error model, knowledge retrieval and Calculator integration. Third-party code may implement a narrow adapter behind those contracts, not become the source of truth.

## Licensing rule

Licenses vary by repository and release. Record the exact revision and license for copied code. Review dependencies, attribution, distribution and copyleft obligations before vendoring or shipping. If compatibility is uncertain, adopt the pattern and implement an independent adapter.

## Required research output

Maintain a reviewed register containing candidate, exact revision, license, compatible Blender versions, evidence, test quality, security assessment, code reuse decision, notices and owner. No third-party server is a production dependency until approved.