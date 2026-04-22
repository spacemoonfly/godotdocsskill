# MCP Workflow

This file explains how to apply the skill before using Godot MCP or Blender MCP.

## Rule

Do not call Godot MCP or Blender MCP immediately after receiving a feature request. First map the request to official Godot guidance.

## Before Godot MCP

Check:

1. Which scene owns the feature?
2. Whether communication should happen through signals, exports, groups, or an Autoload.
3. Whether the change belongs in a reusable sub-scene or a level-specific scene.
4. Which gameplay parameters should be exported for tuning.

Then use Godot MCP for:

- scene tree edits
- node setup
- script attachment
- project setting changes
- import or collision verification

## Before Blender MCP

Check:

1. Whether the asset should stay as a Blender source asset, exported glTF, or both.
2. Whether naming, pivots, transforms, and hierarchy are stable enough for import.
3. Whether the asset is intended as a reusable prop, character, environment chunk, or placeholder mesh.

Then use Blender MCP for:

- mesh cleanup
- hierarchy and naming cleanup
- export preparation
- low-risk material and collision-helper authoring

## Professional guidance output

When asked for a 3D game implementation plan, produce:

- project structure recommendation
- scene split recommendation
- script responsibility split
- asset pipeline recommendation
- MCP execution order
- top 3 technical risks
