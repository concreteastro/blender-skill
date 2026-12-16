# Photoreal materials, scans and texture baking

For GTA V assets, texture names, dictionaries and shaders follow [gta5-sollumz.md](gta5-sollumz.md) and Rockstar's
conventions; the values and bake workflow below still apply.

**Texture cap (user rule, every asset): no texture you ship is larger than 1024x1024.** Get sharpness from a densely packed atlas (pack by part shape, share mirrored halves, leave no empty space), never from a bigger file.

## Real-world scale

1 unit = 1 m. Apply scale, then check `obj.dimensions` against known sizes and keep a scale reference in the scene:
door 2.03–2.13 m, eye height 1.6–1.7 m, hand width 0.08–0.10 m, brick 0.065 × 0.215 m, car height 1.4–1.6 m.

## PBR values (Principled BSDF)

Metals, base colour as linear RGB (what Blender's RGB fields take), metallic 1. Colours from Unreal's PBR chart and
physicallybased.info (they agree within a few %); roughness is a starting point, since real roughness depends on the
finish, not the metal:

| Material | Base colour | Roughness |
|---|---|---|
| Iron | 0.56, 0.57, 0.58 | 0.5 |
| Gold | 1.0, 0.766, 0.336 | 0.3 |
| Silver | 0.97, 0.96, 0.91 | 0.2 |
| Copper | 0.955, 0.637, 0.538 | 0.35 |
| Brass | 0.91, 0.78, 0.42 | 0.3 |
| Aluminium | 0.913, 0.921, 0.925 | 0.4 |
| Titanium | 0.44, 0.40, 0.36 | 0.4 |
| Chrome | 0.55–0.65 grey (physicallybased.info 0.654, 0.685, 0.701) | 0.05 |

Dielectrics (approximate; match a reference photo), metallic 0:

| Material | Base colour | Roughness |
|---|---|---|
| Concrete | 0.51 grey | 0.5 smooth – 0.9 rough |
| Old concrete | 0.40, 0.38, 0.35 | 0.95 |
| Red brick | 0.262, 0.095, 0.061 | 0.85 |
| Oak | 0.553, 0.359, 0.192 | 0.6 |
| Tyre rubber | 0.023 grey | 0.7–0.8 |
| White plastic | 0.733 grey | 0.45 |
| Car paint base | colour of the paint, plus Coat Weight 1, Coat Roughness ~0.03 | 0.3–0.4 |
| Skin (light, one reference) | 0.847, 0.638, 0.552 | 0.4–0.6 |

Oak, plastic and car paint are rule-of-thumb values with no measured source: match a reference photo.

Glass: Transmission Weight 1, IOR 1.5–1.52 (water 1.333); for a single pane in Cycles use the Principled
`Thin Wall` input (5.x), roughness 0 clear / 0.3 frosted. Skin: Subsurface Weight 1,
Subsurface Scale ~0.005–0.01 m at real scale, radius R > G > B (1.0, 0.2, 0.1).

Rules: dielectric albedo stays within ~0.02–0.87 linear (about 30–240 in sRGB 8-bit; charcoal and fresh snow are
the extremes); metallic 0 or 1, blended only at transitions (paint over metal); dark
albedo doesn't mean low roughness; never saturated colours without a reference.

## Detail by distance

| Distance | Method |
|---|---|
| Hero close-up | geometry + normal + roughness |
| Mid | normal + roughness maps |
| Far | albedo + roughness |
| Background | decals / cards |

Cinematic: 4–8K textures, complex shaders, full geometry. Game: 1024 max for the user's assets (small props 512),
standard PBR, baked normals, strict LODs. Keep texel density consistent across an asset.

## Scans (photogrammetry)

- Import: measure two known points and fix scale, origin at a logical pivot, normals outward, duplicate before cleanup.
- Holes: grid fill or sculpt patch. Floating noise: select loose parts, delete. Decimation artifacts: remesh (~0.5 mm
  voxels) and shrinkwrap to the original. Non-manifold: `select_non_manifold()` and fix by hand.
- Albedo with baked-in lighting: rebake under flat neutral light or high-pass it; target albedo with no shadows.
- Reduce to a 1–5M tri bake source (Decimate, keep UV borders), retopo (shrinkwrap or quad remesh), UV, bake from the
  scan, hide the scan. Never ship a raw scan; LODs come from the retopo mesh.
- Names: `SM_Asset_Scan_Source` (hidden), `SM_Asset_LOD0`, `T_Asset_BC`, `T_Asset_N`.

## Baking (Cycles only)

Setup: low poly with UVs active, high poly selected, cage extrusion 0.01–0.05 m (small props low, characters high),
margin ≥16 px (32 px at 4K hero), test one region before a whole atlas.

```python
scn = bpy.context.scene; scn.render.engine = 'CYCLES'
bk = scn.render.bake
bk.use_selected_to_active = True; bk.use_cage = True; bk.cage_extrusion = 0.02
bk.max_ray_distance = 0.0; bk.margin = 16
# the low poly's material needs an Image Texture node, selected and active, holding the target image
# (Non-Color for data maps)
bpy.ops.object.bake(type='NORMAL')   # or 'AO', 'ROUGHNESS', 'EMIT', 'DIFFUSE' (pass_filter={'COLOR'} for albedo)
img.filepath_raw = "//T_Asset_N.png"; img.file_format = 'PNG'; img.save()
```

(Checked on Blender 5.2.) Bake types: `COMBINED, AO, SHADOW, POSITION, NORMAL, UV, ROUGHNESS, EMIT, ENVIRONMENT,
DIFFUSE, GLOSSY, TRANSMISSION`. Curvature isn't one: bake Emit from a shader using Geometry > Pointiness or a Bevel
node compared with the true normal. `bake.target = 'VERTEX_COLORS'` bakes into the active colour attribute instead
of an image (cheap AO for low-poly). Since 5.0 a bake writes only to the selected image node of each material.

| Artifact | Cause / fix |
|---|---|
| Visible seams | cage too tight or loose |
| Black spots | intersecting high-poly geometry |
| Inverted detail | flipped faces: recalculate outside |
| Blurry | bake resolution too low (2048+), more margin |
| Stripes | UV seams in bad places: move them to hidden edges |
| AO missing contact / noisy | longer ray distance / more samples or a light blur |

## UVs

```python
bpy.ops.object.mode_set(mode='EDIT'); bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.uv.smart_project(angle_limit=math.radians(66), island_margin=0.002)   # or mark seams + uv.unwrap()
bpy.ops.uv.average_islands_scale()          # equal texel density across islands
bpy.ops.uv.pack_islands(shape_method='CONCAVE', margin_method='FRACTION', margin=0.004, rotate=True)
bpy.ops.object.mode_set(mode='OBJECT')
```

(Checked on Blender 5.2.)

- Seams on hidden edges (under parts, inner corners, material borders); straighten islands for trim and tiling
  textures. Hard edges (sharp normals) need a UV seam too or the baked normal map shows a line.
- Margin: at least the bake margin in pixels, e.g. 16 px at 2K is `margin_method='FRACTION'`, margin ≈ 0.008.
- Texel density: `average_islands_scale` evens it within a mesh; across meshes, scale UVs by
  sqrt(mesh area / UV area) to a target (for example 10.24 px/cm = 1024 px per metre for game props).
- UDIMs: tiles of the same image (1001, 1002, ...); pack per tile with `udim_source='CLOSEST_UDIM'`. Game engines
  mostly don't take UDIMs: use one 0–1 set per texture set.

## Texture set and packing

| Map | Colour space | Notes |
|---|---|---|
| Base colour | sRGB | no AO baked in |
| Normal | Non-Color | Blender bakes OpenGL (+Y); Unity is OpenGL, Unreal wants DirectX (flip G). Blender 5.1+ Normal Map node reads either. GTA V / FiveM: DirectX (flip G). Sollumz inverts green to preview, and vanilla weapon maps only add up as height fields with green down |
| Roughness / metallic / AO / height | Non-Color | single channel |
| Emission | sRGB | mask-based |
| ORM | Non-Color | R = AO, G = roughness, B = metallic (Unreal); some Unity shaders differ |

Pack ORM in the compositor with a Combine Color node (mode RGB). Memory: ORM (3 → 1), shared atlases and trim sheets
for modular kits (document the region map), lower resolution on hidden faces, engine block compression.

Decals: a projected mesh on its own UV channel or atlas region, alpha-blended; keep overdraw low.

Checklist: normal orientation tested in the target engine; no seams in the bake; no AO in base colour; consistent
texel density; within budget; sRGB vs Non-Color right; files named consistently.
