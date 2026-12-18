# simple-hammer-editor: rules for coding agents

simple-hammer-editor is a map editor for Lambda Wars: it opens, edits and writes Hammer `.vmf` maps, generates
maps or parts of them, compiles them and launches the game on the result. These rules are for Claude and other
coding agents working in this repo. Branches and pull requests are explained in full in `CONTRIBUTING.md`, and
commands, the source layout and the test scripts in `docs/development.md`. Follow the style of the code you are
editing.

## Git

- `main` holds released versions, each tagged `v<version>`, and is the default branch on GitHub. `dev` collects
  finished work. Both are protected: nobody pushes to them directly, every change goes in through a pull request.
- Start each change on a new branch made from `dev`:
  - `feature/<short-name>` for a new feature or change
  - `fix/<short-name>` for a bug fix
- Push the branch and open a pull request into **`dev`**. GitHub suggests `main` as the base: change it. Every
  review thread must be resolved before it can merge.
- Releases are done by the maintainer: merging `dev` into `main`, the version in `package.json` and the tag.
  Agents don't do any of these.
- Don't switch the branch of a checkout someone else is working in. For work next to it, make a worktree outside
  the repo folder; a worktree inside it gets picked up by the typecheck and the tests.
- `git worktree remove` deletes the worktree's git-ignored files too (maps, autosaves, screenshots). Copy out what
  matters first.

## Before you push

- Run `npm run check` (typecheck and tests).
- For a change to the UI or a tool, also run the browser checks in `scripts/*-test.mjs` that cover it, against a
  dev server.
- Add one line to `CHANGELOG.md` under `## Unreleased`, grouped under `### Added`, `### Fixed` or `### Changed`.
  Write it for someone who uses the editor, with no file or function names. Don't edit sections of versions that
  are already released.

## Code and files

- Never hand-edit generated source files (`src/lw/unitCatalog.ts`, `src/lw/gameAbilities.ts`). Regenerate them with
  the scripts listed in `docs/development.md`.
- Maps stay plain VMF that Hammer can open and the compilers accept. vbsp hangs, without an error, on a key value
  over 1024 characters, so keep editor data in map keys short.
- The editor only writes to its own folders (`maps/`, `.autosave/`, `.compile/`, `content/materials/she/blend/`)
  and, on Compile & test, to the active game install. The game's `mapsrc/` is read, never written.
- The dev server runs the compilers and writes files. Keep it on `localhost`: don't add `--host` or loosen its
  request checks.
- The repo doesn't ship the game's textures, models or other assets. Don't commit files copied from the game,
  apart from the ones listed under License in `README.md`.
- `maps/` and `docs/screenshots/` are allow-lists in `.gitignore`. To commit an example map or a screenshot a doc
  links, add a `!` line for it there.

## In the game

- Only one Lambda Wars can run at a time. Close it before Compile & test launches it again.

## Scope

- Change only the code the task needs. Don't reformat or tidy the code around it.
