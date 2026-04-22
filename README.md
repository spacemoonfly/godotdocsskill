# godotdocsskill

`godotdocsskill` is a Codex skill that forces an official-docs-first workflow for Godot 4.x work, especially before invoking Godot MCP and Blender MCP on a 3D game demo.

## Why this exists

This machine already has Godot MCP and Blender MCP available. The goal of this repo is to make future Codex runs pause and align with Godot 4.x official development guidance before jumping into scene edits, scripting, asset import, or tooling decisions.

## What the skill does

- Grounds work in Godot official 4.x docs.
- Guides scene architecture and node communication choices.
- Applies GDScript naming and typing conventions.
- Prepares a Blender-to-Godot 3D asset workflow.
- Decides when Godot MCP or Blender MCP should be used.

## Repository layout

```text
godotdocsskill/
├── SKILL.md
├── AGENTS.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── official-sources.md
    ├── core-principles.md
    ├── scene-architecture.md
    ├── coding-standards.md
    ├── asset-pipeline-3d.md
    └── mcp-workflow.md
```

## Local install

Install into Codex skills:

```bash
mkdir -p ~/.codex/skills/godotdocsskill
rsync -a --delete --exclude '.git' /Users/robiny/godotdocsskill/ ~/.codex/skills/godotdocsskill/
```

Then restart Codex so new sessions can discover the skill.

## Recommended use

Ask Codex to use `godotdocsskill` before Godot implementation work, especially when:

- planning a Godot 4.x project structure
- deciding how to split scenes and scripts
- reviewing GDScript style and exported properties
- preparing a Blender-to-Godot 3D import pipeline
- choosing when to call Godot MCP or Blender MCP

## Notes

- The skill intentionally favors stable Godot docs links.
- It is designed for guidance and execution planning, not for mirroring full upstream documentation into the repo.
