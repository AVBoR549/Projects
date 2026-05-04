# AGENTS.md

## Cursor Cloud specific instructions

### Repository Overview

This is an empty starter repository ("Projects — Experiments and Development"). There is no application code, no dependencies, and no services yet. The user intends to build MERN stack projects (MongoDB, Express, React, Node.js) targeting a Hostinger VPS running Ubuntu 22.04.

### Environment

- **Node.js**: Managed via `nvm`. Run `export NVM_DIR="$HOME/.nvm" && [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"` to load nvm in a new shell before using `node`/`npm`/`npx`.
- **Node version**: LTS (v24.x as of setup). Use `nvm use --lts` if a different version is active.
- **Package manager**: `npm` is available by default; install `pnpm` or `yarn` if a future project requires them.

### Gotchas

- `nvm` is not automatically loaded in non-interactive shells. Always source it explicitly (see above) or ensure `.bashrc` is sourced.
- The repo has no `package.json`, linter config, test framework, or build system yet. These will need to be created when the first project is scaffolded.
