# Copilot Instructions

## Project context

- This is a new Roblox project and is separate from AFTERHOURS.
- The game concept has not been selected. Do not assume its genre, mechanics, monetisation, or design.
- Do not implement gameplay unless the project owner explicitly asks for it.
- Keep solutions simple and reliable. Do not add frameworks, abstractions, dependencies, or assets without a clear need and approval.

## Luau development standards

- Use Luau and follow current Roblox development conventions.
- Add `--!strict` where practical, and use appropriate type annotations, especially for module interfaces and values crossing module boundaries.
- Prefer clear names, small focused functions, and explicit data shapes. Avoid `any` unless there is a specific, justified reason.
- Follow the existing project structure and patterns. Keep modules cohesive and avoid duplicated logic or circular dependencies.
- Explain significant architectural decisions before implementing them.

## Client, server, and shared responsibilities

- Keep authoritative game state and important game logic on the server.
- Treat every client-to-server value as untrusted, even when it comes from the game's own UI.
- On the server, validate RemoteEvent and RemoteFunction arguments, types, ranges, permissions, and relevant game state before acting on them.
- Apply appropriate rate limits to requests that could be abused or cause excessive work.
- Use client scripts for presentation and input, and shared modules only for code or data that is safe and necessary for both sides.
- Never put secrets or server-only logic in client-replicated locations.

## Reliability, performance, and debugging

- Handle expected failures explicitly and provide useful, contextual debugging messages.
- Do not silently swallow errors or use broad error handling as a substitute for validating inputs and understanding failures.
- Prefer event-driven work over unnecessary polling. Disconnect event connections and clean up temporary instances, tasks, and other resources when they are no longer needed.
- Consider network cost, memory use, instance counts, and lower-end devices. Measure real bottlenecks before adding complex optimizations.
- Avoid logging sensitive data or flooding the Output window.

## Verification and completion

- Test changes in Roblox Studio before declaring them complete. Check the relevant client and server behavior and review Studio Output for errors or warnings.
- Use focused tests or checks where available, including invalid or unexpected inputs for server-facing behavior.
- Report what was tested and any remaining limitations; do not claim a test or integration succeeded unless it was verified.
- Explain significant changes and identify the files affected.

## Project permissions

- Do not modify project configuration or install tools without the project owner's approval.
- Do not introduce paid dependencies or assets without explicit approval.
- Do not modify the main Roblox place or Studio objects unless the project owner explicitly requests that work.
- Do not delete, overwrite, rename, or move existing project files without permission.
- Do not assume VS Code files automatically synchronize with Roblox Studio; verify the integration before relying on it.
- Protect credentials and private information.

## Communication

- Explain technical concepts clearly and give precise, beginner-friendly instructions.
- Ask for clarification when a requirement would require a significant design decision.
- Report completed work, outstanding tasks, and potential issues.
