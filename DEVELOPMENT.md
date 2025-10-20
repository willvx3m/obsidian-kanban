## Development Guide

This guide explains how to set up a local development environment for the Obsidian Kanban plugin, build it with esbuild, and run it inside Obsidian.

### Overview

- Source code lives under `src/`.
- The build system is `esbuild` configured in `esbuild.config.mjs`.
- Development watch builds output `main.js` and `styles.css` at the repository root.
- Obsidian loads community plugins from `<your-vault>/.obsidian/plugins/<plugin-id>`; this plugin's id is `obsidian-kanban` (see `manifest.json`).

### Prerequisites

- Node.js 20 LTS (recommended)
- npm (bundled with Node 20)
- Git
- Obsidian Desktop (for running the plugin)

Verify versions:

```bash
node -v   # v20.x
npm -v
```

### Install dependencies

```bash
git clone https://github.com/mgmeyers/obsidian-kanban.git
cd obsidian-kanban
npm install
```

### Common npm scripts

- Development watch build (writes `main.js` and `styles.css` at repo root):

```bash
npm run dev
```

- Production build (minified, no inline sourcemaps):

```bash
npm run build
```

- Type-check only:

```bash
npm run typecheck
```

- Lint and auto-fix:

```bash
npm run lint
npm run lint:fix
```

- Format with Prettier:

```bash
npm run prettier
```

Note: The `clean` script in `package.json` references `yarn`. Prefer the commands above when using npm.

### Run the plugin in Obsidian (link your dev build)

1) Choose or create a development vault in Obsidian.
2) Determine your vault path and plugin path: `<vault>/.obsidian/plugins/obsidian-kanban`.
3) Create a symlink from this repository to that plugin path.

Linux / macOS:

```bash
# Replace /path/to/vault with your actual vault path
ln -s "$(pwd)" "/path/to/vault/.obsidian/plugins/obsidian-kanban"
```

Windows (PowerShell as Administrator):

```powershell
# Replace C:\Path\To\Vault with your actual vault path
cmd /c mklink /D "C:\\Path\\To\\Vault\\.obsidian\\plugins\\obsidian-kanban" "${PWD}"
```

4) Start the dev watcher so `main.js` and `styles.css` are kept up to date:

```bash
npm run dev
```

5) In Obsidian:
- Open Settings → Community plugins → Turn off Safe mode (if enabled).
- Browse and ensure the plugin appears under Installed plugins as `Kanban`.
- Enable the plugin. If already enabled, use the command palette: “Reload app without saving” or toggle the plugin off/on after a rebuild.

### Debugging tips

- Dev builds include inline sourcemaps. Use Obsidian’s developer tools (Cmd/Ctrl+Shift+I) to inspect console output and source files.
- If the plugin doesn’t appear, confirm the symlink path is correct and `manifest.json` is present under the plugin directory.
- If changes don’t reflect, ensure `npm run dev` is running and that `main.js` at the repo root updates on save.

### Releasing (optional)

This repository includes helper scripts for tagging and release notes. If you use them, review `package.json` scripts first.

```bash
# Update versions in package files and regenerate release notes (review changes first)
npm run bump

# Create a tag and push (verify the resulting commit/tag before publishing)
npm run release
```

### Project references

- Build config: `esbuild.config.mjs`
- TypeScript config: `tsconfig.json`
- Plugin manifest: `manifest.json`
- NPM scripts: `package.json`


