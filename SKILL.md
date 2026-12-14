---
name: blender
description: Blender 5.x work driven by Claude - modelling, procedural geometry (bpy, bmesh, modifiers), materials, rendering and preview renders (Cycles, EEVEE, cameras, lights, turntables, batch renders), hard surface modelling (booleans, bevels, panel lines, greebles, weighted normals), vehicle modelling, photoreal PBR materials and scan cleanup, UV unwrapping and packing, texture baking (normal, AO, curvature, vertex colours, ORM packing, atlases, decals), glTF / FBX / OBJ / USD export, the 4.x-5.2 API changes old scripts trip on, and the Sollumz / GTA V asset facts every GTA model needs. Uses the Blender MCP in the live Blender first, headless bpy scripts as the fallback. Use for any Blender task; GTA props also load fivem-prop-workflow, vehicles fivem-vehicle-workflow, MLOs fivem-mlo-workflow, peds and clothing fivem-ped-workflow.
---

# Blender

Blender 5.2 LTS (the current release, supported to July 2028); the default Windows install is
`C:\Program Files\Blender Foundation\Blender 5.2\blender.exe`. GTA work also needs the Sollumz add-on, and the MCP route
needs Blender Lab's MCP add-on.

## How to drive it

1. **Blender MCP first.** Blender Lab's MCP add-on runs a bridge inside Blender on `localhost:9876` once its server is
   started (Preferences → Add-ons → MCP, or `blender --command blender_mcp` in background mode). Send bpy code through
   the MCP tools one phase at a time and check the result (polycount, dimensions, a render) before the next phase.
2. **Headless fallback** when the MCP tools aren't loaded in the session:
   `blender --background --factory-startup --python-exit-code 1 file.blend --python script.py -- <your args>`.
   - `--python-exit-code 1`, or a script error still exits 0.
   - `--factory-startup` ignores saved prefs for reproducible runs, but it also disables add-ons: drop it when the
     script needs Sollumz, Seams to Sewing Pattern, Export Paper Model, MPFB2, or Rigify-enabled prefs.
   - Read your own args with `sys.argv[sys.argv.index("--") + 1:]`.
   - Save with `bpy.ops.wm.save_mainfile()` (or `save_as_mainfile(filepath=...)` to keep the original).
   - Clear any project `PYTHONPATH` before launching Blender.
   - Never run scripts in a .blend you didn't make without `--disable-autoexec`.
3. **Look at the result.** A render you have actually viewed is the check (Preview renders below).
   Organic / fursuit: ortho front/side/back **next to the signed turnaround**, not a cinematic beauty pass.
   Write scripts to files with Write/Edit: shell heredocs (Git Bash on Windows especially) can eat backslashes.
4. **Before you hand back**, run the `stop-check` skill (if installed): every script error, bad render and
   half-finished edit fixed, or listed as open with a reason and who decides.

Organic characters (humanoid, creature, fursona, fursuit, costume) use **Skin** / **Metaball** / **Voxel Remesh**, not
stacked primitives and boolean soup — see [references/characters.md](references/characters.md). Metaballs are stuffed
**body** only; the face is sockets + follow-me cups, or a CC0 head reshaped to the sheet.

## bpy essentials (the parts that bite)

- `bpy.data` is fast direct access; `bpy.ops` needs the right object active and selected. Prefer `bpy.data` and
  `bmesh` for anything over a few thousand faces.
- New objects must be linked to a collection (`coll.objects.link(obj)`) or they don't exist in the scene.
- `mesh.from_pydata(verts, edges, faces)` then `mesh.update()`; bmesh: `bm.to_mesh(me)` then `bm.free()`.
- Evaluated (modifiers applied) data: `obj.evaluated_get(bpy.context.evaluated_depsgraph_get()).data`.
- Z-up, metres. Apply scale before booleans, bevels and export: `bpy.ops.object.transform_apply(scale=True)`.
- Removed or renamed in 4.x / 5.x (old tutorials still use them):
  - Auto Smooth is gone (4.1): `bpy.ops.object.shade_auto_smooth(angle=radians(30))` adds Smooth by Angle.
  - Edge bevel weight is the `bevel_weight_edge` float attribute (4.0), not `edge.bevel_weight`.
  - Principled BSDF v2 (4.0): `Transmission Weight`, `Subsurface Weight` / `Subsurface Scale`, no Subsurface Color.
  - EEVEE engine id: `BLENDER_EEVEE_NEXT` in 4.2–4.5, `BLENDER_EEVEE` from 5.0. Read the enum instead of hardcoding:
    `ids = [e.identifier for e in scene.render.bl_rna.properties['engine'].enum_items]`.
  - 5.0: `image_settings.media_type` ('IMAGE' / 'VIDEO') must be set before `file_format = 'FFMPEG'`; render passes
    renamed (`Z` → `Depth`); the compositor lives in `scene.compositing_node_group`. Compositor "Combine RGB" is
    "Combine Color" (3.3).
  - 4.5: Boolean gained the **Manifold** solver; 5.0 renamed `FAST` to `FLOAT` (modifier, operator and API).
  - 5.0: `scene.node_tree` is gone: build the compositor in a `CompositorNodeTree` from
    `bpy.data.node_groups.new(...)` assigned to `scene.compositing_node_group`. The File Output node uses
    `directory`, `file_name`, `file_output_items` (no `base_path` / `file_slots`). The Color node output `RGBA` is
    `Color`. BGL and `Image.bindcode` are removed (use `gpu`). Add-on properties aren't reachable as
    `scene['cycles']`; use attribute access.
  - `Material.use_nodes` is deprecated (removal in 6.0): materials always have a node tree, so don't set it.
  - 5.1: the Normal Map node has an OpenGL / DirectX switch (OpenGL default).
  - 5.2: Geometry Nodes modifier inputs are `mod.properties.inputs.<id>.value` (and `.attribute_name`), outputs in
    `mod.properties.outputs`; the old `mod["Socket_2"] = ...` key access breaks. Loop Tools Circle / Space / Flatten
    are built in.
  - 3D Print Toolbox is an extension (4.2+); `bpy.ops.mesh.select_non_manifold()` works without it.
- `pip install bpy` (Python 3.13 for 5.x) gives bpy without the app, but no add-ons.

## Preview renders

- EEVEE for quick looks, Cycles for baking and anything glass- or light-critical. EEVEE in background mode needs a
  display / OpenGL context; Cycles doesn't.
- Cycles setup: `scene.cycles.samples = 128`, `use_denoising = True`; GPU via
  `prefs = bpy.context.preferences.addons['cycles'].preferences; prefs.compute_device_type = 'OPTIX'; prefs.get_devices()`
  then enable the non-CPU devices.
- Output: `render.resolution_x/y`, `image_settings.file_format = 'PNG'`, `film_transparent = True` for cut-outs,
  `scene.render.filepath = "//out/x.png"` (`//` = the .blend's folder), `bpy.ops.render.render(write_still=True)`.
- Cameras: a camera with a Track To constraint on an empty at the target is the easy aim; one camera per view, looped
  with `scene.camera = cam`. A turntable is an empty rotated 360° over N frames with the camera parented to it.
- Animations render as image sequences, not straight to video: a crash keeps finished frames.
- CLI without a script: `blender -b f.blend -E CYCLES -o //out/frame_#### -F PNG -f 1` (frame flag last).
- GTA assets: Sollumz shader materials render pink / magenta and cutout / cloth / foliage ones black. Preview the
  pre-Sollumz model, or swap in Principled materials for the picture only (see
  [references/gta5-sollumz.md](references/gta5-sollumz.md)).

## Export to other apps and engines

```python
bpy.ops.export_scene.gltf(filepath="//out/asset.glb", export_format='GLB', use_selection=True,
                          export_apply=True, export_yup=True, export_tangents=True)
bpy.ops.export_scene.fbx(filepath="//out/asset.fbx", use_selection=True, use_mesh_modifiers=True,
                         apply_scale_options='FBX_SCALE_ALL', axis_forward='-Z', axis_up='Y',
                         mesh_smooth_type='FACE', use_tspace=True, add_leaf_bones=False)
```

- glTF: `export_apply` applies modifiers but then drops shape keys; there is no triangulate option (engines
  triangulate). The default `export_format` is unset, so always pass it.
- FBX: `FBX_SCALE_ALL` plus applied object scale gives 1 m = 1 unit in Unity / Unreal; `use_triangles=True` freezes the
  triangulation you previewed. `add_leaf_bones=False` keeps rigs clean.
- OBJ / USD / STL use the C++ operators `bpy.ops.wm.obj_export`, `wm.usd_export`, `wm.stl_export`.
- GTA V doesn't take any of these: Sollumz exports its own formats ([references/gta5-sollumz.md](references/gta5-sollumz.md)).

(Checked on Blender 5.2.)

## Which reference

| Task | Read |
|---|---|
| Hard surface, mechanical props, vehicles (generic) | [references/hard-surface.md](references/hard-surface.md) |
| Photoreal materials, PBR values, scan cleanup, baking, ORM, atlases, decals | [references/pbr-texturing.md](references/pbr-texturing.md) |
| Anything exported to GTA V with Sollumz (vehicles, props, MLOs, peds) | [references/gta5-sollumz.md](references/gta5-sollumz.md), then `fivem-prop-workflow` (props, and the build-from-code audits), `fivem-vehicle-workflow` (vehicles), `fivem-mlo-workflow` (interiors) or `fivem-ped-workflow` (peds and clothing) |
| Character, creature, fursona, fursuit, organic base mesh | [references/characters.md](references/characters.md) |

For GTA work, Rockstar's conventions override the generic references (names, LODs, texture layout).

## Credits

Condensed and changed from `blender-scripting` and `blender-render-automation`
([TerminalSkills/skills](https://github.com/TerminalSkills/skills), Apache-2.0) and `hard-surface`, `realistic-style`,
`texture-workflow` and `vehicle-artist` ([arjun988/blender-skills](https://github.com/arjun988/blender-skills), MIT).
See [THIRD_PARTY.md](THIRD_PARTY.md).
