# New Roblox Game Project

## Purpose

This folder is the development workspace for a completely new, independent Roblox game project. It contains project documentation and the existing Roblox place file. Gameplay development has not started as part of this setup.

## Current project files

- `newGame(1).rbxl` - The existing Roblox Studio place file.
- `newGame(1).rbxl.lock` - A Studio-generated lock file indicating that the place is open or has recently been open in Roblox Studio.
- `README.md` - Project purpose, workflow, and integration overview.
- `.github/copilot-instructions.md` - Permanent development, safety, permission, and communication rules for AI-assisted work.

## Intended development workflow

1. Use VS Code to inspect and maintain project source files.
2. Use Roblox Studio for the place, objects, services, testing, and Studio-specific configuration.
3. Develop Luau source modules and scripts in a modular structure when the gameplay implementation phase begins.
4. Inspect existing code and Studio objects before changing them.
5. Make changes incrementally and verify behavior in Studio and with appropriate tests.
6. Do not assume that VS Code files automatically synchronize with the open Roblox place; integrations must be verified separately.

## Tools and integrations

- **Roblox Studio** - Used to edit and test the `.rbxl` place.
- **Roblox_Studio MCP** - Used to inspect the currently connected Studio session and read Studio objects and services.
- **VS Code** - Used for project documentation and future source-file development.
- **Luau** - The scripting language for future Roblox implementation.

The open Studio session is currently in Edit mode and is connected to `newGame(1).rbxl`. It is a local file and was not reported as persisted to Roblox cloud storage.
