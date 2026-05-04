# AGENTS.md

## Cursor Cloud specific instructions

This is an empty starter repository ("Projects – Experiments and Development"). There is no application code, no dependencies, no services, and no tests.

### Environment

- **Node.js 20 LTS** is available via the NodeSource repo (`node`, `npm`).
- **Python 3.12** and **Git 2.43** are pre-installed.
- The user's profile indicates MERN stack development (MongoDB, Express, React, Node.js) targeting Hostinger VPS on Ubuntu 22.04.

### When code is added

Once application code and `package.json` are added, future agents should:

1. Run `npm install` (or whichever package manager matches the lockfile) as the update script.
2. Start the dev server with the appropriate script (e.g., `npm run dev`).
3. Check for lint/test scripts in `package.json` and run them.

### Current state

- No `package.json`, no lockfile, no source code, no tests, no lint config.
- The update script is intentionally a no-op (`echo "No dependencies to install"`).
