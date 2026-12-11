# Repository Guidelines

## Project Structure & Module Organization

This is a Godot 4.7 2D platformer. `project.godot` is the project entry point and starts `scenes/game.tscn`.

- `scenes/` contains reusable Godot scenes; level scenes live in `scenes/levels/`.
- `scripts/` holds gameplay code. Keep general actors and systems at its root, level definitions in `scripts/levels/`, UI in `scripts/ui/`, and one-off hazards in `scripts/traps/`.
- `assets/` contains game-facing art, backgrounds, generated sprites, and audio. Preserve accompanying `.import` files.
- `addons/` contains third-party/editor extensions; avoid editing it unless deliberately upgrading or fixing an add-on.
- `docs/` holds implementation notes and UI reference material.

## Build, Test, and Development Commands

Use Godot 4.7 (or the compatible 4.x editor) and open the repository directory as a project.

- `godot --editor --path .` opens the project in the editor.
- `godot --path .` runs the configured main scene (`scenes/game.tscn`).
- `godot --headless --path . --editor --quit` checks that the project imports and loads without opening the UI.

There is no automated test framework configured. Before submitting changes, run the affected level or main game and exercise movement, jumping, death/restart behavior, traps, exits, and any changed UI/audio path.

## Coding Style & Naming Conventions

Write typed GDScript compatible with Godot 4. Use tabs for indentation, `snake_case` for files, variables, functions, and signals, and `PascalCase` for `class_name` declarations (for example, `DemonioLevel01`). Use `SCREAMING_SNAKE_CASE` for constants. Give scripts a focused responsibility and place level-specific data beside its level script. Add brief comments only where gameplay or coordinate choices are non-obvious.

Follow Godot resource conventions: keep `.tscn` and its attached `.gd` script aligned by purpose, and let the editor regenerate `.uid` and `.import` metadata when assets or scripts change.

## Commit & Pull Request Guidelines

No Git history is available in this checkout, so no project-specific commit pattern can be inferred. Use concise, imperative subjects such as `Add falling-block reset logic`; keep each commit narrowly scoped.

Pull requests should describe the gameplay or asset change, list manual checks performed, link the relevant issue when one exists, and include screenshots or a short recording for visual, animation, level-layout, or UI changes. Call out input-map, scene-tree, and exported-setting changes explicitly.

## Configuration & Asset Safety

Prefer editing `project.godot` and scenes through Godot’s editor. Do not commit local `.godot/` cache contents. Keep licensed third-party assets and add-ons intact, and do not place secrets or personal paths in project files.
