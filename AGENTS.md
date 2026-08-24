# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
`AitJoker` is a **VS Code / Open VSX color theme extension** (a static extension, no runtime code).
The product is the theme file `themes/aitjoker-color-theme.json`, declared by the manifest `package.json`
(`contributes.themes`). There is no application server, no build step in `package.json`, and no test suite.

### Toolchain (already installed in the environment)
- Node.js + npm are preinstalled. `node` on `PATH` is `/exec-daemon/node`; `npm` comes from nvm — this mismatch is harmless for this repo.
- `@vscode/vsce` (packaging/validation) and `ovsx` (Open VSX publishing) are installed globally to `~/.npm-global`.
  npm's global prefix is set to `~/.npm-global` (`~/.npmrc`) and `~/.npm-global/bin` is added to `PATH` via `~/.bashrc`.
  In a non-login shell where `PATH` isn't picked up, invoke them by full path, e.g. `~/.npm-global/bin/vsce`.

### Validate / lint
- No ESLint or test framework exists. "Linting" here means JSON validity + manifest validation.
- `vsce package` validates the extension manifest (`package.json`) and will fail on manifest errors, so it doubles as the lint/build check.
- To just check JSON parses: `node -e "JSON.parse(require('fs').readFileSync('themes/aitjoker-color-theme.json','utf8'))"`.

### Build
- `vsce package` produces `aitjoker-<version>.vsix` in the repo root. The `.vsix` is gitignored (`*.vsix`) — it is a build artifact, do not commit it.

### Run / preview the theme
- There is **no editor CLI (`code`/`cursor`) installed** in this VM, so the theme cannot be "run" via an editor here.
- To see it in a real editor, install the generated `.vsix` in VS Code/Cursor (Extensions → Install from VSIX) and select the **AitJoker** theme.
- For a quick visual check inside the VM, render a preview from the theme JSON in headless Chrome (preinstalled at `/usr/local/bin/google-chrome`).
  Caveat: `google-chrome --headless=new ... --screenshot=...` writes the PNG but often does not exit cleanly; wrap it in `timeout` and treat exit code 124 as success if the PNG was written.

### Publish (optional, do not run without an explicit request)
- Open VSX: `ovsx publish aitjoker-<version>.vsix -p <OVSX_TOKEN>` (token is a secret; never hardcode it).
