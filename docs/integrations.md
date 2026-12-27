# Integrations

## MCP Control (the governance layer)

`mcp.nipate.africa` production can't reach `localhost:9876`, so we run
**MCP Control in desktop mode** — same engine, loopback only — as the
policy/gateway in front of our MCP server. This is already a supported
Calculator pattern (`mcpcontrol` template, `none-local` apps).

```
Calculator engine ──► /api/apps/mcp (calc_app_ bearer, approvals, audit)
                   ──► app: blender → http://127.0.0.1:7790/mcp/blender (bearer)
                   ──► MCP Control gateway (policy, grants, fingerprints, audit)
                   ──► our blender-mcp server (stdio or loopback HTTP)
                   ──► Blender addon socket :9876  /  headless blender -b
```

`blender.policy.yaml` is the add/remove switchboard:

- Deny-by-default: only listed tools exist. Want a new tool? Add one line.
- `safety` comes from *our* policy, not upstream annotations.
- `confirm: true` on `blender_execute`, `character_build`, anything
  destructive; `dry_run` on writes where meaningful.
- Contract fingerprints: if our server's tool schema changes, the tool
  disables itself until a human re-reviews — no silent breakage.
- `mcp-init` scaffolds the starter policy from the running server.
- Every call audited with caller + stage; Calculator adds its own audit on
  top. Two layers, both ours.

Calculator registration (no code): app `{kind: "mcp-server", authMode:
"bearer", mcpUrl: "http://127.0.0.1:7790/mcp/blender",
localOnly: true}` via `CALCULATOR_ALLOW_PRIVATE_APP_URLS=127.0.0.1`, or the
`mcpcontrol` template. Tools appear as `blender__scene_build` etc.

Alternative considered: expose the addon socket through a tunnel to the
*hosted* gateway. Rejected — Blender is a desktop app; loopback is correct,
and the hosted gateway spawning a stdio bridge to a remote Blender adds a
network hop and a credential for zero benefit.

## Calculator (the chat surface)

What you get for free once registered as an app:

- Tools in every engine (Codex/OpenCode/Claude Code/Devin) as `blender__*`
- Approval prompts: write tools ask once per session, destructive always —
  our `blender_execute` will always confirm, which is what we want
- Untrusted-result wrapping: render logs and screenshots can't inject
  instructions into the agent
- Per-session `calc_app_` bearer; revoking the app kills access next call
- Audit log of every tool call

The chat UX for non-techies is then literally: *"make a 30-second launch
video with a female pilot character"* → agent edits spec → submits render →
reports the job → attaches `final.mp4` when done. Long renders fit because
jobs are async and `job_status` is cheap to poll.

## Character generation

Profiles in `characters.yaml` resolve through pluggable backends:

| Backend | What | Cost/license | Phase |
| --- | --- | --- | --- |
| `mpfb2` | MPFB 2 — parametric humans inside Blender: sliders (age/build/ethnicity), auto-rig via Rigify, procedural skin/eyes, CC0 asset packs | free, GPL addon (runtime use, don't copy code) | 1 |
| `mesh` | primitives + modifiers from spec | free | 1 |
| `asset` | existing .glb/.blend/.obj reference | free | 1 |
| `generated` | image→3D: Tripo, Meshy, CSM, Rodin/Hyper3D, Hunyuan3D (addon already has Rodin + Hunyuan3D + Sketchfab) | per-service keys | 2 |
| `avatar` | Charakuru/CharacterGen pattern: one image → Tripo mesh → Blender bones/weights/expressions → VRM | pipeline to build | 3 |

Rigging for non-humanoid/generated meshes: AccuRIG / Mixomo-style auto-rig
services, or Blender's own Rigify where the mesh is humanoid. Keep the
backend interface tiny (`resolve(profile) → {blend_object or glb_path, rig}`).

**"Generate characters easily"** = the agent writes a profile (name,
description, slider guesses), `character_build` resolves it, previz shows
the result, human approves or tweaks sliders. The profile *is* the character
design document — editable, diffable, reusable across scenes.

## Edit & assembly

- **OTIO**: Blender 5.3's VSE imports/exports OpenTimelineIO natively.
  `shots.json` → OTIO timeline → `edit.otio` → ffmpeg (or VSE render) →
  `final.mp4`. OTIO is the interchange format if we ever swap editors.
- **ffmpeg composite** for the simple path: concat shot clips, burn titles
  from screenplay scene headings, mix audio later.
- Audio (TTS voices per character, ambience, music) is a later phase —
  claude-movie-studio's approach (one TTS voice per character, timed to
  lines) is the reference.

## What we are NOT building

- A Blender fork or a new DCC — Blender stays the engine.
- A hosted service — everything is local-first; the spec is portable, the
  renders are files.
- An AI that improvises geometry — agents write *spec*, the compiler writes
  bpy. Deterministic beats clever here.
