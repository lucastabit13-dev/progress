# Progress

Use this brief at the start of each session in this repository. Keep it current when the project structure, behavior, or development commands change.

Progress is a server-free ChatGPT and Codex plugin. Its `progress` skill turns a task into a visible Markdown checklist with a 10-cell bar weighted by estimated task durations, an exact checklist count, and an overall ETA. It displays items in the planned execution order with an ETA beside each item, posts an updated checklist in a normal assistant message after each completed or blocked step, and includes the latest checklist in the final answer. It uses observed results or user reports to mark steps complete.

## Where to work

- `plugins/progress/skills/progress/SKILL.md` defines checklist behavior. `plugins/progress/plugin.json` holds plugin metadata and its version.
- `.agents/plugins/marketplace.json` registers the `progress` marketplace. `opencode.json` lets OpenCode use the same skill from the checkout.
- `package.json` defines the `@lucastabit13/progress` npm package. `bin/cli.cjs` implements `progress install`, which registers the package's local marketplace and installs `progress@progress` after npm installation. The CLI accepts `CODEX_BIN` and defaults to `codex.exe` on Windows.
- `README.md` documents installation, updates, and development. Edit this repository as the source of truth for installed copies.

## Verify changes

- Use Node.js 20 or newer. Run `node scripts/validate.mjs` for the package checks used by CI and `npm test` for the installer tests. Use `npm.cmd` from Windows PowerShell if needed.
- For packaging changes, run `npm pack --dry-run` and check that the marketplace file and plugin files are included.
- To refresh an installation sourced from this clone, run `node scripts/sync-installed-plugin.mjs`. It accepts `CODEX_CLI_PATH` and verifies the installed files against the repo. Open a fresh chat to load the updated skill.
