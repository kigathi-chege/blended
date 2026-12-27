# Roadmap

Phases are ordered so each one is useful alone and nothing is throwaway.
The spec format is the bet; everything else plugs into it.

## Phase 0 — spike (prove the loop, ~days)

Goal: one command takes a hand-written spec to a rendered frame.

- [ ] `project.yaml` + `scenes/01-*.yaml` minimal schema (objects, camera,
      lights, materials) — no characters, no animation yet
- [ ] Compiler → bpy script (deterministic, commented, ASCII)
- [ ] Headless runner: `blender -b -P` + result.json contract
- [ ] `project_validate` + `project_status` as plain CLI first (MCP later)
- [ ] One workbench previz frame rendered from `examples/rocket-launch`

**Exit:** `bin/blender-film validate examples/rocket-launch` and
`bin/blender-film previz examples/rocket-launch` work on this desktop.

## Phase 1 — the movie minimum (the "whole movie" claim)

- [ ] `shots.json` EDL + `render.yaml` multi-output (previz/final)
- [ ] Job runner: queue, workers, per-frame resume, `job_status`
- [ ] Camera `target` look-at, keyframes, simple `animation:` channel
- [ ] `mpfb2` backend for `characters.yaml` (bundled addon, parametric)
- [ ] Scene/set registries + `cast` resolution
- [ ] OTIO edit export + ffmpeg `final.mp4`
- [ ] MCP server v1 (tools above) + MCP Control policy + Calculator app
      registration on the desktop runtime

**Exit:** "make a 20-second launch video with one character" runs from
Calculator chat end-to-end, resumable, audited.

## Phase 2 — the simple UI

- [ ] Shot board web app (loopback): scene list, character cards, shot
      strip, previz viewer, render queue, spec editor forms
- [ ] UI writes spec only — never touches .blend directly
- [ ] Optional: host it as a Calculator page (page tools) or add a panel
      to the Blender addon — decide after usage

## Phase 3 — generation & polish

- [ ] `generated` backend (image→3D: start with the Rodin/Hunyuan3D the
      addon already wraps)
- [ ] `avatar` backend (Charakuru-style image → rigged VRM)
- [ ] Named action library (`walk-cycle`, `idle`, `wave`) + `pose`/`act`
      tools
- [ ] Audio: TTS dialogue, ambience, music, -14 LUFS mix
- [ ] Hosted-gateway option if a runtime ever needs remote Blender

## Open questions

1. **Addon: keep, fork, or replace?** blender-mcp (MIT) works today;
   blenderwright is more structured but younger-looking; a minimal custom
   addon (~200 lines: socket + our command set + screenshot) is very
   feasible and would be the cleanest "ours". Decide after Phase 0 spike —
   the socket protocol is the only contract either way.
2. **Blender in devstack?** Tests need `blender -b`. Options: add Blender
   tarball to `docker/toolbox` image, or run pipeline tests on the desktop
   host only. Toolbox install is cleaner if image size is acceptable
   (~300 MB compressed).
3. **Which engine writes the spec?** Calculator chat (any engine) can
   author YAML directly — no special tooling needed. The UI later gives
   non-chat users the same power.
4. **Licensing audit** before vendoring any code — see research-sources.
5. **Multi-user?** Spec is files → git gives us versioning/branches for
   free. Real-time collab is out of scope; async review is in.

## Testing strategy (summary)

- Spec schema + compiler: fast unit/golden tests, no Blender needed.
- bpy semantics: headless smoke scripts asserting scene graph state.
- Render: tiny workbench frame, file-exists + size assertions.
- E2E: `examples/rocket-launch` full pipeline, run on demand not per-commit.
- MCP: fake-socket fixture for unit tests; live addon test manual.
- Everything deterministic: same spec → same script bytes → same frame
  (modulo renderer noise seed, which we pin).
