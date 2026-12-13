# Hard surface and vehicle modelling

Mechanical props, sci-fi, industrial, weapons, robots, vehicles. For a GTA V vehicle, `fivem-vehicle-workflow` wins on
object names, bones, LOD split, lights, glass and collision; use this file for form and surface work only.

## Principles

1. **Primary forms first.** Silhouette reads at distance; check it at 45° steps. For vehicles: lock length / width /
   height, wheelbase, track, wheel size and stance, cabin height vs hood, overhangs, ground clearance before any panel.
2. **Centreline symmetry.** Mirror modifier early; break symmetry only for damage or wear.
3. **Manufacturing logic.** Panel breaks follow real construction seams (stamped / assembled panels, hatches, material
   changes). Every form suggests a purpose.
4. **Detail tiers.** Primary > secondary > tertiary > micro. Uniform bevel width per tier.
5. **Separate systems.** Moving or differently shaded parts (wheels, doors, glass, lights, interior, slides, magazines)
   are their own objects, with the pivot where they rotate (hinge, wheel centre, grip contact).

Order: reference → scale blockout → primary volumes → panel breaks → boolean cuts → bevel pass → weighted normals →
greebles (instanced) → UVs → materials → LODs → collision.

## Booleans

- Cutters in their own collection (`COL_Booleans`, hidden in renders), named `SM_Cutter_<Feature>`, manifold, scale
  applied, extending past the target on every axis.
- Solver: **Manifold** (4.5+) for clean closed cutters and targets: robust and fast. **Exact** when any input is
  non-manifold, or for coplanar and overlapping faces; it is slower. **Float** (was Fast) only for quick throwaway cuts.
  A Manifold boolean on a non-manifold input fails, so check first with `select_non_manifold()`.
- Keep booleans live until export prep; duplicate the mesh before the first one.
- Many panel cuts: union the cutters into one object, then one Difference (shallower stack, fewer artifacts).
- Stack order: Mirror → Boolean → Bevel → Weighted Normal. A bevel before the boolean gets destroyed.
- Don't boolean curved surfaces without supporting topology.

| Artifact | Fix |
|---|---|
| Z-fighting faces | merge by distance; delete the duplicate faces |
| Missing faces | more cutter overlap; check normals |
| Ngons at the cut | loop cuts to quads where it shades badly |
| Shading breaks | weighted normals; mark sharp |

## Bevels and normals

| Tier | Width | Segments |
|---|---|---|
| Primary edges | 0.005–0.02 m | 2–3 |
| Panel lines | 0.001–0.003 m | 1–2 |
| Micro | 0.0005–0.001 m | 1 |

- Bevel by weight, never the whole complex mesh uniformly. Sharp edges: weight 1.0 or Mark Sharp.
- Smooth by Angle 30–45°, then Weighted Normal (Keep Sharp) last in the stack. Never skip weighted normals on hard
  surface. Weighted Normal `mode`: `FACE_AREA` for flat panels with bevels (big faces win, so flats stay flat); `CORNER_ANGLE`
  or `FACE_AREA_WITH_ANGLE` on curved surfaces, where face area gives blotchy highlights on uneven triangles.
- Bevel `harden_normals` does the same job per bevel. Use one or the other per object, not both fighting.

```python
m = obj.modifiers.new("Cut", 'BOOLEAN'); m.operation = 'DIFFERENCE'; m.solver = 'MANIFOLD'  # 'EXACT' if non-manifold
m.operand_type = 'COLLECTION'; m.collection = bpy.data.collections["COL_Booleans"]
b = obj.modifiers.new("Bevel", 'BEVEL'); b.limit_method = 'WEIGHT'; b.width = 0.003; b.segments = 2; b.harden_normals = True
w = obj.modifiers.new("WN", 'WEIGHTED_NORMAL'); w.keep_sharp = True
tris = sum(len(p.vertices) - 2 for p in obj.evaluated_get(bpy.context.evaluated_depsgraph_get()).data.polygons)
```

(Checked on Blender 5.2.)

## Panel lines and greebles

- Panel lines, best first: inset + slight inward extrude; knife cut on flat panels; thin boolean cutter; normal map for
  distant panels. Put them at structural boundaries, hatches, material changes, seams.
- Greebles are instanced (collection instance or geometry nodes scatter), never unique unless hero. Keep them in
  `COL_Greebles` so they toggle; random Z rotation only, aligned to the face normal; drop them from LOD1 down. They must
  not dominate the polycount.

| Real feature | Model it as |
|---|---|
| Sheet-metal bend | bevel + slight inset |
| Weld seam | thin raised strip or normal map |
| Bolt pattern | instanced hex-inset cylinder |
| Vent grille | boolean cut + array |
| Cable run | curve with bevel object, or geometry nodes |
| Rubber gasket | separate mesh in an inset channel |

## LODs and collision (generic engines)

| LOD | Keep |
|---|---|
| 0 | everything; interior if visible |
| 1 | drop bolts, seals, greebles, micro bevels; simplify glass frames |
| 2 | body + wheels + glass + lights |
| 3 | hull + wheel discs |

Bake panel detail from LOD0 into normal maps for lower LODs. Decimate (`ratio`) or delete systems, and check each LOD's
silhouette in a render. Collision: simple convex hulls per major volume, wheels as separate cylinders / capsules.
