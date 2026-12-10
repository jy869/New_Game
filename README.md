# New Roblox Game Project

## Purpose and status

This repository is for a completely new Roblox game project, separate from AFTERHOURS. The game concept has not been selected, and gameplay development has not started. Do not infer a genre, mechanics, monetisation, or design from the current starter files.

## Current project structure

```text
New_Game/
├── .github/
│   └── copilot-instructions.md
├── src/
│   ├── ReplicatedStorage/
│   ├── ServerScriptService/
│   │   └── RojoTest.server.lua
│   ├── ServerStorage/
│   └── StarterPlayer/
│       └── StarterPlayerScripts/
├── .gitignore
├── default.project.json
├── newGame(1).rbxl
├── newGame(1).rbxl.lock   (temporary Studio lock file; ignored by Git)
├── README.md
└── rokit.toml
```

The source folders are currently empty apart from `RojoTest.server.lua`, a small server-side print test. It is not a gameplay system. The `.rbxl` place is tracked separately from the Rojo source mapping; the project does not define the place file as a Rojo source or build output.

## Tools and integrations

- **VS Code** is the editor for this repository's documentation and source files.
- **Rojo** maps the paths declared in `default.project.json` into Roblox Studio. The current mapping covers `ReplicatedStorage`, `ServerScriptService`, `ServerStorage`, and `StarterPlayerScripts`.
- **Rokit** manages project tools. `rokit.toml` pins Rojo to version `7.7.1`; that version was available in this workspace when checked.
- **Roblox Studio** is used to work with and test the Roblox place. Save changes to the place from Studio when needed; saving the place and saving repository files are separate actions.
- **Roblox Studio MCP** provides an assistant connection for inspecting and interacting with Studio. Studio connectivity was confirmed, but MCP access does not itself synchronize Rojo files.
- **Git and GitHub** provide local version history and remote repository hosting. The configured `origin` is `https://github.com/jy869/New_Game.git` and the current branch is `main`. Authentication and push permissions have not been tested.

The Rojo command-line tool is available in this workspace, and the project sourcemap was checked successfully. The Rojo Studio plugin's installation and connection have not been confirmed. Do not assume that VS Code and Studio are currently synchronizing.

## Basic development workflow

1. Make source and documentation changes in VS Code. Make place-specific changes in Roblox Studio only when requested.
2. Keep code in the appropriate mapped source folder. The current project mapping does not include `Workspace`, `StarterGui`, or other services not listed in `default.project.json`.
3. Review the intended source-to-Studio mapping before syncing. The existing `.rbxl` is not automatically included in that mapping.
4. Test relevant behavior in Studio and review Output before considering a change complete.
5. Check `git status` and review the diff before committing. Save the place from Studio separately if it has changed.
6. Commit and push only after reviewing the changes and confirming the correct files and remote.

## Starting Rojo and connecting Studio

From a terminal opened at the repository root, start the Rojo server with:

```powershell
rojo serve default.project.json
```

Rojo reports that its default address is `127.0.0.1` and its default port is `34872` when the project does not specify another port. Leave the server process running. In Roblox Studio, use the Rojo Studio plugin to connect to the local server, typically at `localhost:34872`.

The plugin has not been verified as installed or connected in this project. If it is unavailable, stop and get approval before installing any plugin or other tool. Starting `rojo serve` and connecting the plugin has not been tested as part of this documentation update.

## Saving and pushing changes to GitHub

Save edited files in VS Code, and save any place changes separately in Roblox Studio. Then, from the repository root, review and commit the intended changes:

```powershell
git status
git diff
git add <files-to-include>
git commit -m "Describe the change"
git push origin main
```

Replace `<files-to-include>` with the specific files you intend to commit. Do not include temporary files or unrelated work. Pushing requires valid GitHub authentication and permission to update the remote; those have not been verified. No changes are committed or pushed automatically.
