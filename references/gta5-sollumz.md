# GTA V assets from Blender (Sollumz)

Facts every GTA V model needs, whether it is a vehicle, a prop or an MLO. Props and the build-from-code audits: then
`fivem-prop-workflow`. Vehicles: then `fivem-vehicle-workflow`
(Rockstar's vehicle conventions, CodeWalker dump tools). Interiors: then `fivem-mlo-workflow`. Rockstar's way is the
default; check a vanilla asset instead of guessing.

**Texture cap (user rule, every asset): no texture you ship is larger than 1024x1024.** Get sharpness from a densely packed atlas (pack by part shape, share mirrored halves, leave no empty space), never from a bigger file.

## Sollumz export

- A texture's in-game name comes from `image.filepath` (basename, lowercased), not the image datablock name. For a
  render-target or shared texture, create an image and set `filepath_raw = "//<name>.dds"`, then untick `embedded`.
- Sollumz flips V on import and export: Blender v = 1 - GTA v.
- New shader materials: `from bl_ext.user_default.sollumz.ydr.shader_materials import create_shader`;
  `create_shader("vehicle_dash_emissive.sps")`.
- New bones (extras, extra indicators) need the template's bone flags copied (RotX/Y/Z etc.) and a vertex group per
  part named exactly after its bone.
- Blender 4+/5 keeps vertex group *names* on the mesh, not the object. `mesh.copy()` carries them: a part split off the
  chassis keeps `chassis` as group 0 holding every weight, so rename that group to the part's bone (adding the bone's
  group leaves it empty and the part stays on chassis, where turnOffBones can't hide it). Giving an object a fresh
  mesh (`o.data = new`, or a new LOD mesh) drops the groups: add the bone's group again for every LOD mesh.
- A mesh used only by name (e.g. mod LODs kept in a custom prop) has no users and is purged on save: `use_fake_user`.
- Sollumz exports per-corner loop normals, but it triangulates the evaluated mesh with `bmesh.ops.triangulate` first,
  and custom normals on quads and ngons are re-read against the new triangles: corners come out several degrees off,
  some flipped. In game this reads as blotchy, dirty-looking paint and dented glass; Blender previews never show it.
  Before export, triangulate every LOD mesh yourself and set each corner's normal again from its (original face,
  vertex) pair; then compare the exported XML normals with Blender's corner normals.
- File memory: FiveM's 16 MiB limit is on the RSC7 resource sizes, not the size on disk. Read them from the header:
  bytes 8-11 (virtual) and 12-15 (physical) are packed page flags; size =
  `(b27 + 2*b26 + 4*b25 + 8*b24 + 16*bits17-23 + 32*bits11-16 + 64*bits7-10 + 128*bits5-6 + 256*b4) * (0x200 << (f & 0xF))`.

## Textures

- One texture dictionary per asset (`<name>.ytd`, or a shared `X_txd.ytd` for an MLO): archetypes / `txdName` name
  it, and Sollumz materials set `texture_properties.embedded = False`. Embedding nothing in the drawable keeps it small
  and lets several models share textures.
- Every Blender material that maps to its own texture set adds a set to the ytd (about 0.5 MiB at vehicle sizes):
  reuse an existing material for tiny parts.
- Reuse vanilla textures where they fit (copy the `<Item>` blocks and dds from exported vanilla ytd XML).

## Previews

- Sollumz shader materials render pink in Blender: preview the model before the Sollumz conversion, or swap in a
  Principled material (diffuse image + alpha) for the picture only.
- Magenta = a texture the drawable doesn't embed; the game takes it from the archetype's txd or a parent txd. Load the
  dds into the empty image for previews only.
- Black (not magenta) props: for a texture missing beside the xml, the CodeWalker XML import makes a GENERATED black
  image at full size, so a `size[0] == 0` test misses it. Re-point images whose `source == "GENERATED"` too
  (`img.source = "FILE"; img.filepath = dds; img.reload()`). Most furniture with a shared ytd hits this.
- Interior preview camera: stand in a room corner (then a wall middle) at least 0.6 m from every prop's footprint,
  inside the room outline (chamfers), with no tall prop in the first 2.5 m of the view line.
- Cutout / cloth / foliage shaders render black in EEVEE; foliage stays dark even after a swap (GTA tints it in game).
- Back-face culling (`material.use_backface_culling = True` on every material) shows single-sided shells the way the
  game does.

## Gen9 (GTA V Enhanced)

- Two routes. **Sollumz 2.8+** (2.9.1 current, Nov 2026) imports and exports gen8 and gen9 binaries directly (via
  the optional PyMateria, Windows only): pick the target in the export settings, then still verify as below. YMAP and
  YCD still go through CodeWalker XML. **Classic:** export CodeWalker XML from Sollumz,
  convert XML to gen8 binaries (CodeWalker, or `mapscan xml2bin` from the `fivem-mlo-workflow` skill), then
  `AlchemistCli -f <in> <out>` to gen9 (Enhanced wants ydr v159). Retry a failed file once with `--relaxed`. Gen9 files
  go in `stream_enhanced/`.
- Editing a resource that is already gen9: round trip through a temp legacy stream (`AlchemistCli --reverse -f
  --fail-on-error`), edit, then forward `-f --fail-on-error` with the manifest.
- Before shipping: reopen the converted binaries (transforms, texture refs, indices, extents) and run
  `AlchemistCli --reverse --dry-run --fail-on-error <resource>`.
- Enhanced crashed on models with more than 127 geometries (found in builds; no public doc), and community reports put
  a crash at 128 materials per drawable: assert both per model in the build.
- FiveM warns on any streamed file over 16 MiB of physical or virtual memory (yft and ytd alike).
- CodeWalker tools load gen8 only: check what shipped from the gen8 copy.

## Running Blender for GTA builds

Sollumz is an add-on, so headless builds must not use `--factory-startup`. Clear any staging `PYTHONPATH` before
launching Blender. Write build scripts as files: shell heredocs (Git Bash on Windows especially) can eat backslashes.
