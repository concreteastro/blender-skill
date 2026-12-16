# blender

Blender 5.x driven by an AI agent: modelling, procedural geometry, materials, preview renders, hard surface, photoreal PBR, UVs, baking, export, the 4.x–5.2 API changes old scripts trip on, and the Sollumz facts every GTA V model needs. It uses a Blender MCP add-on in the live Blender first and headless bpy scripts as the fallback.

It is packaged as a [Claude Code](https://claude.com/claude-code) skill: [SKILL.md](SKILL.md) is the full manual, and
it reads fine as a plain guide too.

## Install

```bash
git clone https://github.com/cuppacodes/blender-skill ~/.claude/skills/blender
```

The skill folder must be named `blender`.

## Companion skills

These skills point at each other by name; install the ones you need:

- [fivem-prop-workflow](https://github.com/cuppacodes/fivem-prop-workflow)
- [fivem-vehicle-workflow](https://github.com/cuppacodes/fivem-vehicle-workflow)
- [fivem-mlo-workflow](https://github.com/cuppacodes/fivem-mlo-workflow)
- [fivem-ped-workflow](https://github.com/cuppacodes/fivem-ped-workflow)
- [fivem-weapon-workflow](https://github.com/cuppacodes/fivem-weapon-workflow)

Rockstar's way is the default: check a vanilla asset instead of guessing. Keep game dumps out of repos (they are
Rockstar's data).

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

Parts are derived from Apache-2.0 and MIT skills: see [THIRD_PARTY.md](THIRD_PARTY.md).
