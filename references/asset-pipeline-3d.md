# 3D Asset Pipeline

Use this file when the task touches Blender MCP, imported scenes, `.blend`, glTF, materials, collisions, or rendering setup.

## Import stance

- Prefer a reproducible Blender-to-Godot pipeline rather than ad hoc asset drops.
- Bias toward glTF-based 3D import workflows for predictable interchange.
- Treat `.blend` import as a convenience path that still depends on Blender being installed and configured correctly on the machine.

## Practical rules

- Decide early whether source-of-truth assets live as `.blend`, exported glTF, or both.
- Keep authored geometry and animation clean in Blender before import; avoid fixing every structural problem on the Godot side.
- After import, validate mesh hierarchy, animation clips, materials, collision setup, and scale before deeper gameplay work.
- Prefer finishing gameplay lighting and engine-side scene assembly in Godot, even if some lights come from DCC content.

## Godot-specific notes

- Godot imports Blender scenes through its glTF-based pipeline.
- `.blend` import requires Blender to be installed locally and the Blender import setting enabled.
- Imported 3D scenes have advanced import settings; use them deliberately instead of leaving performance-sensitive defaults unchecked.

## Performance habits for 3D demos

- Start with small test scenes and measure rendering cost early.
- Watch light counts, shadow usage, material complexity, and scene duplication.
- Reduce asset and scene complexity before adding systemic gameplay layers.

## MCP coordination

- Use Blender MCP for source asset creation, cleanup, pivots, collision helpers, naming, and export-ready structure.
- Use Godot MCP for import validation, scene assembly, gameplay node setup, collision verification, and engine-side polish.
- Reconfirm import assumptions after any asset-side changes because reimport can change scene structure.
