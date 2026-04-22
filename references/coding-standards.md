# Coding Standards

Use this file when generating or reviewing GDScript for Godot 4.x.

## Style baseline

Follow the official GDScript style guide first. Team consistency matters more than performative rule-lawyering, but do not drift casually from Godot defaults.

## Recommended defaults

- Use tabs with width 4, matching Godot editor defaults.
- Keep file naming and class naming consistent and predictable.
- Prefer `class_name` for reusable scripts that benefit from global registration and editor discoverability.
- Prefer static typing on exported members, function parameters, return values, and shared-state variables.
- Use `@export` for designer-facing configuration rather than hardcoding tunable gameplay values.

## Naming guidance

- Scene roots and class names: PascalCase
- Variables and functions: snake_case
- Constants: UPPER_SNAKE_CASE
- Signals: snake_case, often phrased as events such as `health_changed`
- File names for scripts: snake_case

## API design guidance

- Make public script surfaces obvious: typed exports, typed methods, small responsibilities.
- Avoid wide scripts that mix input, movement, combat, UI, save logic, and audio control in one place.
- Prefer composition through nodes and scenes over deep inheritance trees.

## Review checklist

- Are exported values typed and grouped clearly enough for the Inspector?
- Are public methods and signals understandable without reading the entire file?
- Does the script rely on implicit scene structure more than explicit contracts?
- Would a teammate recognize the naming and formatting as standard Godot code?
