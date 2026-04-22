# Core Principles

These are the first-pass rules this skill should enforce before implementation.

## Official-docs-first

- Treat Godot's official docs as the source of truth for engine-specific guidance.
- Avoid importing habits from Unity, Unreal, or generic engine advice when Godot already documents a preferred pattern.

## Scene ownership first

- Prefer scenes that keep their own data and internal helpers.
- If a scene needs something external, inject it explicitly through exported references, signals, groups, or parent orchestration.
- Avoid building systems that only work because a fragile node path or undocumented tree shape happens to exist.

## Loose coupling over manager sprawl

- Prefer signals for reactions and decoupled communication.
- Use groups when many peers need discovery or broadcast behavior.
- Use Autoloads only when data or services truly need project-wide lifetime.

## Editor-friendly workflows

- Expose gameplay tuning values with `@export`.
- Prefer typed GDScript on shared systems and interfaces that teammates will touch often.
- Keep scene and script names predictable and aligned.

## 3D production pragmatism

- Keep DCC authoring and in-engine assembly distinct.
- Use import settings intentionally instead of assuming defaults are always correct.
- Validate performance, collisions, materials, and scene nesting early on small content slices.
