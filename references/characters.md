# Organic characters, creatures, fursuits

Humanoids, anthro, creatures, wearable fursuits, fursona masters. **Not** stacked spheres, cones and boolean toys — that
is a throwaway blockout at best. Real path: **Skin** or **Metaball** volume → **Voxel Remesh** → sculpt/retopo → Rigify
or custom armature. Hard-surface booleans stay for armour plates and props on the body, not the organic shell.

Fursona-specific briefs: `fursona` skill. Character-project numbers (stilts, SA, species) stay in that repo, not here.

**MetaHuman** is Unreal's photoreal **human** pipeline (Creator / From Custom Mesh). Do not author anthro / kemono /
fursuit masters there: a muzzle, kemono skull, digitigrade hock, or stuffed onesie gets pulled back toward human
topology or treated as clothing silhouette. Acquired MetaHuman content is **UE-Only** — never dump it into a character
repo. Optional later: Unreal as a lookdev renderer of the **Blender** mesh, or a MetaHuman as the wearer in a UE
cinematic. Wearer dummy stays CC0 (Grab3D / MPFB2) or the person's own **mesh** scan.

## Built-in workflow (5.2 LTS)

| Goal | Tool chain |
|---|---|
| Creature / quadruped base | Edge graph + **Skin** (per-vert radius, Mark Root, Subsurf) |
| Stuffed / puffy volume | **Metaballs** (BALL / ELLIPSOID / CAPSULE), threshold, resolution, convert to mesh |
| Unified sculptable body | **Remesh** modifier `VOXEL`, then Smooth |
| Wearable suit over human | CC0 human dummy + **Shrinkwrap** outer + **Solidify** lining; outer must clear lining |
| Humanoid rig | **Rigify** (Meta-Rig → Generate) or armature from scratch |
| Loop cleanup | **Loop Tools** (Circle / Space / Flatten built in 5.2) |
| Fur stills | Curve hair, Geometry Nodes hair, or **particle** hair after silhouette is signed |
| Paper unfold (cosplay / foam) | Extension **Export Paper Model** — File → Export → Paper Model (Blender 5.0+) |

Order: **signed turnaround in the viewport** (Image empties, orthographic, front/side/back) → Skin or Metaball
**body** blockout → voxel remesh → **face is not a metaball**. Kemono / fursuit head: sockets first, then eyes **in**
the holes. Quality bar is a side-by-side with the sheet, not a dark beauty pass. If the 3D does not vaguely match the
2D, you skipped empties or metaballed the head — stop and load the sheet.

Sphere/cone primitives + booleans: last resort for a quick silhouette check only; do not ship that mesh as the master.
Do not stick UV-spheres on a balloon skull — that is a toy, not a fursuit.

## Mistakes that look like horror

| Don't | What happens | Do |
|---|---|---|
| Model with no Image empties | 3D never matches the signed 2D | Crop front/side/back, empties, ortho overlay |
| Metaball (or sphere soup) for the **face** | Balloon muzzle, no brow/nose/sockets | Sculpt or reshape a CC0 head to the sheet |
| UV-spheres glued on the skull | Ping-pong / googly toy | Sockets, then follow-me **cups** (or stock eyes in those holes) |
| Follow-me cups **and** a basemesh `eyes` object | Double eyes on the cheeks | **One** eye system |
| `origin_set` / scale head and eyes as separate objects, or parent-then-scale | Giant amber blobs, 4 m tall | Apply **location**, shared origin at the **neck**, same scale, **one** offset |
| Eyes too far +Y (into skull) or too far −Y | Buried or sitting on cheeks | Eyes sit **in** the socket holes, −Y is forward |
| Torus eyelids | Closed black crescents | Skip, or sculpt lids after sockets exist |
| Iris as a UV image on a primitive | Pixelated disc | Emission iris **mesh** + pupil inset |
| Negative metaball on the **front** gut | Eats dummy chest | Pinch waist from the **sides** (±X) |
| `child_type = INTERPOLATED` on a shaved muzzle | Children fill sockets / face | `SIMPLE` + density vertex group |
| Studio HDRI in camera | Furniture in the still; hides silhouette | Camera-ray mix → flat grey ~0.78; ortho vs sheet |
| Beauty / cinematic pass as the check | Looks “done”, still wrong | Ortho front/side/back next to the sheet crops |
| MetaHuman / From Custom Mesh as master | Muzzle pulled to human; UE-Only dump | Blender stays the master |

## Turnaround empties

The signed sheet is the authority. Crop panels to `sheet_front` / `sheet_side` / `sheet_back`. Load them **before**
blockout. Hide from render. Axis-aligned, orthographic only.

Front empty at −Y, side at +X, back at +Y. Display size ≈ character height; Z = size × 0.5 so feet sit on the ground.

```python
bpy.ops.object.empty_add(type="IMAGE", location=(0.0, -1.2, h * 0.5))
ob = bpy.context.object
ob.data = bpy.data.images.load(path)
ob.empty_display_size = h
ob.hide_render = True
ob.show_empty_image_orthographic = True
ob.show_empty_image_perspective = False
ob.use_empty_image_only_axis_aligned = True
ob.use_empty_image_alpha = True
ob.color[3] = 0.45
```

## Fursuit / kemono head

Construction (not identity): [fursuitmak.ing 3D headbase](https://www.fursuitmak.ing/tutorials/3Dheadbase.php),
[3D eyes](https://www.fursuitmak.ing/tutorials/3deyes.php). Sculpt muzzle / cheeks / brow, boolean eye blanks, then
fit cups.

**Follow-me cups:** cylinder **walls** hide sclera; iris disc + pupil inset in the cup. Not a sphere on the face.

**CC0 canine topology** (DaemonBase / similar, e.g. `masccaninehead` + `eyes`) may be appended and reshaped to the
sheet (charcoal cap, brow, black nose, muzzle). It is not the character. License text stays in the character project's
local `refs/`, never in this skill repo.

If the base already has socket holes and an `eyes` mesh: use those. Paint iris/pupil onto them. Do **not** stick extra
cups on the cheeks.

Append scale (head + eyes as one unit):

1. `transform_apply(location=True)` on both.
2. Cursor at the **neck**. `origin_set(ORIGIN_CURSOR)` on both, **same** scale, apply scale.
3. One location offset to the helmet center.

A Subsurf on a 500-vert celshaded head is still not the sheet until you sculpt.

## Skin modifier

- Start with a **mesh edge skeleton** (no faces): extrude edges for spine, limbs, head blob, tail.
- Add **Skin** modifier; select verts, adjust **radius** (Ctrl+A in viewport, or `mesh.skin_vertices[0].radius`).
- **Mark Root** on the base vert so the modifier knows which end tapers.
- Subdivision Surface after Skin for preview smoothness; apply when the cage reads right.

```python
import bpy
obj = bpy.context.active_object
sk = obj.modifiers.new("Skin", 'SKIN')
# per-vert radius (layer 0): obj.data.skin_vertices[0].data[i].radius = (0.05, 0.05)
```

## Metaballs

Stuffed **body** only (torso, limbs, tail, hocks). Not the face.

- Object type Metaball; elements `BALL`, `ELLIPSOID`, `CAPSULE`; **threshold** controls merge tightness;
  **resolution** in Object Data before convert.
- Parent or join elements into one metaball object for one soup; scale elements for limbs / torso.
- **Convert to mesh** when the volume is final enough to remesh. `Object.to_mesh()` / convert on the **original**
  metaball is **empty** (polygonization is a depsgraph eval). Always bake the evaluated object:

```python
mb = bpy.data.metaballs.new("Creature")
mb.resolution = 0.03
mb.threshold = 0.32  # lower = more merge; 0.5+ leaves separate pom-poms
obj = bpy.data.objects.new("Creature", mb)
coll.objects.link(obj)
el = mb.elements.new(type='ELLIPSOID')
el.radius = 0.4
el.co = (0.0, 0.0, 1.0)
el.stiffness = 1.45  # high stiffness = hard balls that will not fuse
bpy.context.view_layer.update()
deps = bpy.context.evaluated_depsgraph_get()
me = bpy.data.meshes.new_from_object(obj.evaluated_get(deps))
```

Overlap balls by ~50% of radius along limbs. Different base names (`BodyMeta` vs `HeadMeta`) are separate families
and will not melt together.

Pear kemono (when that is the brief): volume in thighs / ass / hips, then a corset pinch. Not a front gut ball.
Digitigrade (only when locked): dummy feet on stilts at hock height; outer wraps the hock.

## Voxel remesh and smooth

- **Remesh** modifier: `mode = 'VOXEL'`, set `voxel_size` to target detail (smaller = heavier).
- Voxel Remesh in edit mode (older path) still exists; modifier stack is easier to tune.
- Follow with Smooth (modifier or sculpt) — remesh output is lumpy by design.

```python
rm = obj.modifiers.new("Remesh", 'REMESH')
rm.mode = 'VOXEL'
rm.voxel_size = 0.01
```

## Wearable fursuit (costume mesh, not ported game clothing)

- **Human dummy** inside: Grab3D (CC0) or **MPFB2** (GPL code, CC0 assets — output unrestricted for your meshes).
- **Lining**: dummy duplicate + Solidify outward / voxel offset; wearer clearance lives here.
- **Outer suit**: Shrinkwrap to a body blockout or sculpt; offset outward so normals do not intersect lining.
- Fit check is lining-in / outer-out sampled verts (and dummy not poking), not a beauty still.
- Do not use a paid species preset as the original character master (e.g. toolkit head presets are print refs only).

## Rigify

- Add Meta-Rig, align to mesh, **Generate Rig**; weight paint or automatic weights, then fix tail / muzzle / extra
  bones manually.
- Extra chains (tail, ears, jaw, **hock** when digitigrade): either Rigify limb templates or plain bones parented to
  spine / head / shin.

## Hair and fur (stills)

- Sign off **silhouette** before heavy grooming. **Noise bump** on a material is a preview cheat only, not fur.
- **Particle** hair: fast, good for stills. Blender 5.2: `child_percent` / `rendered_child_count` (no `child_nbr`).
- Shaved muzzle / eye sockets: `child_type = 'SIMPLE'` plus a density vertex group. `INTERPOLATED` children grow
  through the shave.
- `use_modifier_stack = True` so hair follows remesh / subsurf.
- Hero stills: **Principled Hair BSDF** (`COLOR` for dyed fursuit fiber, not melanin) + Poly Haven **CC0 HDRI** for
  *lighting* + glass cornea / wet nose.
- **Curves** / **Geometry Nodes** hair: better for groom control and export to some engines.
- Paid **Hair Tool 4** (Gumroad, 5.2): optional accelerator, not required.

## Sheet-match lighting

Studio HDRIs (furniture, windows) show up in camera. For comparison stills, mix on **Is Camera Ray**: HDRI lights the
scene, camera sees flat grey ~0.78 (paper sheet). Ortho cameras. Strength low (~0.55). Do not treat a cinematic beauty
pass as sign-off.

```python
lp = nt.nodes.new("ShaderNodeLightPath")
mix = nt.nodes.new("ShaderNodeMixShader")
# Fac = Is Camera Ray; shader 1 = HDRI Background; shader 2 = grey Background
```

## Sewing patterns

| Tool | Input | Output |
|---|---|---|
| **Seams to Sewing Pattern** (Thomas Kole, GitLab `thomaskole/blender-seams-to-sewing-pattern`) | UV seams on lining / outer | SVG, millimetre pattern |
| **Export Paper Model** (extension) | 3D panels | Paper / foam unfold |

Seam allowance (e.g. 1 cm) belongs in the pattern export settings / docs — **not** modeled as thickness in the mesh.

## Construction sources (study, not the mesh)

| Source | Use |
|---|---|
| [fursuitmak.ing 3Dheadbase](https://www.fursuitmak.ing/tutorials/3Dheadbase.php) | Sockets, muzzle, head as a helmet |
| [fursuitmak.ing 3deyes](https://www.fursuitmak.ing/tutorials/3deyes.php) | Follow-me cups |
| DaemonBase (OpenGameArt, CC0) | Canine **topology** to reshape |
| Grab3D man-base (CC0) / MPFB2 | Wearer dummy |
| Poly Haven HDRI (CC0) | Lighting only; camera-ray grey for sheet stills |
| Bake3D / grapeot sheet-to-model | Turnaround empties, model **to** the sheet |

Do not guess a kemono face from game-character or MetaHuman tutorials.

## Free add-ons and licenses

| Add-on | Use | License notes |
|---|---|---|
| Seams to Sewing Pattern | UV → sewing SVG | GPL-3.0 (Kole / Arty Redd remaster) |
| MPFB2 | Human dummy, basemesh | GPL code; CC0 assets; your mesh output unrestricted |
| CharMorph Vitruvian | Morph targets | CC0 only |
| CharMorph MB-Lab base | — | **AGPL — never** use generated MB-Lab meshes as master |

**Ban:** Mixamo (extra ToS vs ML/training), **MB-Lab** generated meshes (AGPL), ripping game assets.

## Paid wrappers (optional)

Same built-ins, packaged UI: **BSphere Tool**, **Figaro** (ZSphere-like). **KaylaFox Fursuit Blender Toolkit**
(print-ready HEAD presets — reference only, not a species master). **Auto-Rig Pro**, **Human Generator**, **RetopoFlow**,
**Quad Remesher**: speed tools, not required for the Skin/Metaball path.

## bpy quick reference

- Metaballs: `bpy.data.metaballs.new` + `elements.new(type='CAPSULE')` etc.
- Convert: `bpy.ops.object.convert(target='MESH')` — empty on unevaluated metaballs; use `new_from_object(evaluated_get)`
- Remesh: modifier `type='REMESH'`, `mode='VOXEL'`
- Skin radii: `mesh.skin_vertices[0].data[i].radius`
- Boolean solver **FAST** renamed **FLOAT** in 5.0 (`solver='FLOAT'` for quick cuts only on organic — prefer remesh;
  eye punches: `EXACT`)
- Particle hair 5.2: `child_percent`, `rendered_child_count` — there is no `child_nbr`

## Headless

`--factory-startup` disables extensions and add-ons. Drop it when the script needs Seams to Sewing Pattern, Export
Paper Model, MPFB2, or Rigify-enabled prefs.

(Checked on Blender 5.2.)
