# AGENTS.md

This repository is a Codex skill repository for Godot 4.x development guidance.

## Purpose

- Make Codex read and apply official Godot 4.x documentation patterns before using Godot MCP, Blender MCP, or other tools for 3D game work.
- Provide a compact, reusable skill for future Godot-based game demos.

## Repository contract

- `SKILL.md` is the trigger and workflow entrypoint.
- `references/` contains topic-specific Godot guidance that should be loaded on demand.
- `agents/openai.yaml` provides UI metadata for the installed skill.
- `README.md` explains installation and intended usage for humans.

## Editing rules

- Keep the skill short enough to load quickly.
- Prefer official Godot docs links and summaries over copied prose.
- Add reference files only when they materially reduce ambiguity or repeated explanation.
- Keep the workflow focused on Godot 4.x and 3D-demo preparation.
- If adding version-sensitive guidance, label it clearly and prefer stable-doc links.

## Validation checklist

- The skill description clearly triggers on Godot 4.x planning, implementation, review, and MCP-prep tasks.
- `SKILL.md` points to the right reference files.
- Reference files map to real official docs pages.
- The installed copy under `~/.codex/skills/godotdocsskill` matches the repo copy after updates.

## Local installation

Recommended sync command:

```bash
mkdir -p ~/.codex/skills/godotdocsskill
rsync -a --delete --exclude '.git' ./ ~/.codex/skills/godotdocsskill/
```

After installation, restart Codex so the new skill is discovered by future sessions.
