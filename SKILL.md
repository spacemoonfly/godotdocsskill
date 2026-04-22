---
name: godotdocsskill
description: "Use when planning, reviewing, or implementing a Godot 4.x project, especially before calling Godot MCP or Blender MCP for a 3D game demo. This skill forces an official-docs-first workflow: understand Godot 4.x scene architecture, GDScript conventions, 3D import pipeline, and version-control rules before making technical decisions or using MCP tools."
---

# Godot Docs Skill

Use this skill when the task involves Godot 4.x architecture, coding standards, asset import, scene composition, or tool-selection for a 3D game demo.

## Goal

Before writing code or invoking Godot MCP / Blender MCP, align with Godot's official 4.x development guidance so implementation choices match engine conventions instead of generic game-engine habits.

## Source Priority

1. Godot official docs in the stable 4.x branch.
2. Version-specific official docs only when the project is locked to a particular 4.x release.
3. Local project files such as `project.godot`, scene trees, import settings, and repo conventions.
4. Community sources only for gaps or examples, never as the primary rule source.

Start with `references/official-sources.md` to find the right official page quickly.

## Required Workflow

1. Read `references/core-principles.md` before proposing architecture or code.
2. Read the matching reference file for the task:
   - Architecture or scene composition: `references/scene-architecture.md`
   - GDScript conventions or API surface design: `references/coding-standards.md`
   - Blender, glTF, `.blend`, materials, collisions, or import settings: `references/asset-pipeline-3d.md`
   - Godot MCP / Blender MCP execution planning: `references/mcp-workflow.md`
3. Summarize the applicable Godot rules in 3-7 bullets before implementation when the task is substantial.
4. Only then choose whether to use Godot MCP, Blender MCP, shell tools, or direct file edits.

## Non-Negotiables

- Prefer stable 4.x documentation over `latest` docs unless the project explicitly targets unreleased engine behavior.
- Keep scenes self-contained when possible; avoid hidden cross-scene dependencies.
- Favor loose coupling through signals, exported dependencies, groups, and parent-provided wiring over brittle absolute node paths.
- Use Autoloads sparingly; do not turn them into catch-all managers when an internal node or scene-local service is enough.
- Prefer typed GDScript for shared systems, public APIs, and gameplay code that benefits from editor validation.
- Use `@export` intentionally for designer-tuned values and keep Inspector surfaces readable.
- For 3D assets, prefer a clean import pipeline, usually glTF-based, and treat lighting/material finishing in Godot as a separate step from DCC authoring.
- Follow Godot's VCS guidance; keep generated cache data out of git.

## Output Expectations

When this skill is active for a substantial task, provide guidance in this order:

1. Applicable Godot 4.x rules.
2. Recommended project structure or scene/script split.
3. Tool plan:
   - what Godot MCP should do
   - what Blender MCP should do
   - what should stay as repo edits or shell work
4. Risks, especially import, scene coupling, performance, or version mismatch risks.

## 3D Demo Guidance

For a 3D game demo, bias toward:

- Small, composable scenes with clear root responsibilities.
- Gameplay parameters exposed in the Inspector.
- A reproducible Blender-to-Godot asset path.
- Avoiding premature global systems.
- Early checks for rendering and import performance, collision setup, and scene ownership boundaries.

## References

- `references/official-sources.md`
- `references/core-principles.md`
- `references/scene-architecture.md`
- `references/coding-standards.md`
- `references/asset-pipeline-3d.md`
- `references/mcp-workflow.md`
