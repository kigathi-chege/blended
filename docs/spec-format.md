# Spec format

The project spec is the product. Design goals, in order:

1. **A human or an agent can write it by hand** — no Blender knowledge needed.
2. **Add/remove/change is local** — one file per scene, stable ids, no positional coupling.
3. **Deterministic** — the compiler emits the same bpy script for the same spec.
4. **Forgiving** — validation reports errors with file + line, suggests fixes.

Format: **YAML for authored files, JSON only where a tool already speaks it
(`shots.json` mirrors OTIO-friendly EDL shapes).** All coordinates in meters,
times in frames (project fps), colors as `#rrggbb` sRGB (compiler converts to
scene-linear — the Scene Scripter project proved this convention works).

## `project.yaml`

```yaml
id: rocket-launch          # slug; names out/ artifacts and the MCP app slug
name: "Rocket Launch"
fps: 24
resolution: [1920, 1080]
frame_range: [1, 240]      # default timeline
units: meters
renderer:
  engine: BLENDER_EEVEE_NEXT   # or CYCLES for finals
  samples: 64
  denoise: true
world:
  background: "#0b1026"
  hdri: null                  # optional .exr/.hdr path or polyhaven id
post:
  format: FFMPEG_VIDEO
  codec: FFMPEG_VIDEO_H264
```

## `story.fountain` (optional)

Plain-text screenplay. The compiler does **not** parse it into geometry —
it's the narrative source humans/agents edit; `scenes/` is the produced form.
A lint step (`project_validate`) checks scene headings match `scenes/*.yaml`
ids so the screenplay and the build never silently drift.

```fountain
INT. MISSION CONTROL - NIGHT

The countdown hits zero.

EXT. LAUNCH PAD - NIGHT

The rocket lifts off.
```

## `characters.yaml` — profiles

A character is a **profile**, resolved at build time by a backend:

```yaml
characters:
  - id: nova
    name: "Nova"
    description: "Pilot, late 20s, flight suit"
    backend: mpfb2                 # parametric human (see integrations.md)
    params:
      gender: female
      age: 0.28                    # 0..1 slider positions
      muscle: 0.45
      weight: 0.5
      height: 0.55
      ethnicity: "mixed"
      outfit: flight-suit
    rig: rigify
    voice: null                    # tts voice id, phase-later

  - id: rocket
    name: "Rocket"
    description: "Launch vehicle"
    backend: mesh                  # plain mesh spec, no rig needed
    mesh:
      primitive: cylinder
      params: { radius: 1.2, depth: 24 }
    material: hull-white
```

Backends (phase order): `mpfb2` (parametric human) → `mesh` (primitives +
modifiers) → `asset` (existing .glb/.blend reference) → `generated`
(image→3D service, async job). A profile can also carry `variants:` (outfits,
expressions) selected per scene.

## `sets.yaml` — environments registry

Continuity lives here: one entry per location, referenced by scenes.

```yaml
sets:
  - id: launch-pad
    name: "Launch Pad"
    description: "Concrete apron, floodlights, service tower"
    build: scenes/_sets/launch-pad.yaml   # or backend: polyhaven/hdri/mesh
    props:
      - { mesh: floodlight-tower, at: [-30, -20, 0], rot_z: 15 }
```

## `scenes/<id>.yaml`

One file = one scene = one `.blend` + one render range. Sections are
fixed-order and self-describing:

```yaml
id: 02-chase                  # referenced by shots.json
name: "The Chase"
set: launch-pad               # inherits set props/environment
frame_range: [48, 120]        # within project range

cast:
  - { character: nova, at: [0, 0, 0], rot_z: 90 }
  - { character: rocket, at: [8, 0, 0] }

objects:
  - id: spotlight-1
    mesh: { primitive: spot_prop, params: {...} }
    material: steel
    modifiers: [{ type: bevel, width: 0.05 }]
    at: [-12, 6, 4]

cameras:
  - id: cam-wide
    type: PERSP
    at: [-20, -15, 6]
    target: [0, 0, 2]          # compiler solves rotation (look-at)
    lens: 35
  - id: cam-chase              # animated camera
    type: PERSP
    keyframes:
      - { frame: 48,  at: [-20, -15, 6], target: [0, 0, 2] }
      - { frame: 120, at: [-8, -6, 3],  target: [4, 0, 1] }

lights:
  - { type: SUN,  energy: 3.0, rot: [-45, 0, 30], color: "#fff4e0" }
  - { type: SPOT, energy: 800, at: [-12, 6, 4], target: [0, 0, 0], angle: 0.6 }

animation:
  - { object: rocket, channel: location, keys: [[1, [8,0,0]], [120, [8,0,60]]] }
  - { object: nova, action: walk-cycle }   # named action library, phase-later
```

### Why this shape

- **`id` + file-per-scene** → add/remove is literally `mv`/`rm` + one EDL line.
- **`cast`/`set` references** → change a character once in `characters.yaml`,
  every scene picks it up on recompile.
- **Cameras as data with `target`** → the compiler does the look-at math;
  nobody hand-tunes rotation euler soup.
- **`keyframes` inline** → simple moves stay in one place; complex character
  acting later moves to named `actions/` clips referenced by id.

## `shots.json` — the edit decision list

```json
{
  "shots": [
    { "id": "shot-01", "scene": "01-launch", "camera": "cam-wide",
      "frames": [1, 48],   "transition_in": "cut" },
    { "id": "shot-02", "scene": "02-chase",  "camera": "cam-chase",
      "frames": [48, 120], "transition_in": "dissolve", "duration": 12 }
  ]
}
```

This is deliberately *not* YAML — it's the interchange shape that maps 1:1
onto OTIO/OpenTimelineIO and ffmpeg concat later. `shots.json` +
`project.yaml` fully determine the edit; scene files only determine footage.

## `render.yaml`

```yaml
outputs:
  - id: previz
    kind: sequence           # frames/ or clips/
    engine: BLENDER_WORKBENCH  # cheap previz
    resolution: [1280, 720]
  - id: final
    kind: movie
    engine: CYCLES
    resolution: [1920, 1080]
    samples: 256
    denoise: true
    clip: true               # renders only frames referenced by shots.json
```

Multiple outputs = previz for iteration, final for delivery. `clip: true`
means "render exactly the shot ranges" — the difference between rendering 240
frames and rendering the ~100 the edit actually uses.

## Validation rules (`project_validate`)

- every `set:`/`character:`/`camera:`/`material:` reference resolves
- every scene `id` is unique and matches its filename
- every `shots.json` entry points at a real scene + camera
- frame ranges inside `project.yaml` bounds; overlaps across shots = warning
- materials referenced but undefined = error with nearest-match suggestion
