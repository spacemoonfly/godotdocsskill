# Scene Architecture

This file is the default reference for gameplay architecture, scene composition, and node communication.

## Recommended mental model

- A scene should represent a coherent unit with a clear root responsibility.
- Child nodes should generally serve the scene's purpose, not become hidden integration points for unrelated systems.
- Reusable sub-scenes should be able to exist without undocumented knowledge of their parent environment.

## Preferred dependency patterns

Use these in rough order of preference when designing Godot gameplay systems:

1. Internal ownership inside the scene.
2. Signals for event-style reactions.
3. Exported references for explicit wiring in the editor.
4. Parent-level orchestration or dependency injection.
5. Groups for discovery or fan-out behavior.
6. Autoloads only when lifetime truly needs to span the whole game.

## Red flags

- Code that assumes fixed absolute node paths across unrelated scenes.
- Reusable scenes that only function when inserted into one special tree shape.
- Large global manager nodes accumulating unrelated responsibilities.
- Child nodes that reach upward with repeated `get_parent()` or broad tree walking to find business logic.

## Practical 3D demo structure

For a small 3D demo, a healthy structure often looks like:

- one main game or level scene
- self-contained actor scenes such as player, enemy, projectile, pickup
- environment chunks or rooms as separate scenes
- UI as separate scenes, not baked into gameplay actors
- a very small number of Autoloads for truly global state such as bootstrap, save data, or settings

## Review checklist

Before approving an implementation, check:

- Does each scene have a clear root purpose?
- Can key sub-scenes be instanced elsewhere without hidden assumptions?
- Are signals and exports doing the communication work that globals would otherwise take over?
- Is scene lifetime ownership obvious?
