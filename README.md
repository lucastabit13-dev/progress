# Progress

Progress is a server-free Agent Skills skill with a Codex plugin wrapper. The portable skill source is `plugins/progress/skills/progress/SKILL.md`; host-specific setup only determines where that folder is discovered.

## Use Progress in T3 Code

T3 Code shows skills provided by the selected agent. To use Progress with the Codex agent, set up Codex in T3 Code and install this repository's Codex plugin through the Codex CLI:

```sh
codex plugin marketplace add lucastabit13-dev/progress
codex plugin add progress@progress
```

In T3 Code, select the Codex agent. Run **Restart agent session** from the command palette so it discovers the newly installed plugin skill. In the message box, type `$`, choose **progress**, add your task, and send. For example:

```text
$progress Make a checklist for preparing my presentation and keep it updated as we work.
```

The skill can also be invoked from T3 Code's `/` menu as `/skill:progress`. After upgrading the plugin, restart the agent session again to load the updated skill. T3 Code uses the skill locations of the selected agent; for its Claude agent, use the Claude Code project setup below. See [T3 Code's skills guide](https://t3.codes/docs/tools).

## Other supported installs

### Claude Code and other Agent Skills hosts

The folder containing `SKILL.md` is the Agent Skills unit. Hosts discover it from their own skill locations, so a source file in this repository is not automatically visible to every agent. Claude Code supports project skills under `.claude/skills/<name>/SKILL.md`. Run this from the project where you want the skill to be available:

```sh
npx skills add https://github.com/lucastabit13-dev/progress --skill progress -a claude-code
```

To install manually, copy the repository's `plugins/progress/skills/progress` folder into the destination project's `.claude/skills/` directory. Then start a fresh Claude Code session. To use a host that supports the Agent Skills format, copy the same folder into that host's documented project skill location. The open [Agent Skills specification](https://agentskills.io/specification) defines the shared `SKILL.md` format; discovery and invocation still vary by host.

### Orca

Orca's Skills page scans skill folders used by supported agents, including Claude Code and Codex. Copy Progress into the corresponding folder for the agent you use, then select that agent in the workspace. For installation and discovery details, see [Orca's skills documentation](https://orca.dev/docs/cli/skills).

### OpenCode

Open this repository in OpenCode and type `@progress` to select the skill. The checked-in `opencode.json` points to the existing plugin skill folder. OpenCode also documents project compatibility locations such as `.claude/skills` and `.agents/skills`; see [OpenCode's skill discovery guide](https://opencode.ai/docs/skills/).

### ChatGPT or Codex plugin

With the `codex` CLI available in your terminal, register the GitHub marketplace and install Progress:

```sh
codex plugin marketplace add lucastabit13-dev/progress
codex plugin add progress@progress
```

Restart the ChatGPT desktop app and open a fresh chat. In ChatGPT, open the Plugins Directory, find **Progress**, and make sure it is enabled. In a new chat, select it from the composer or type `@Progress` where plugin mentions are available. In Codex, invoke the installed skill through its skill interface.

### Install through npm

The package is named `@lucastabit13/progress`. Install it with npm directly from GitHub. This route requires Node.js 20 or newer and a Codex CLI with plugin support on PATH.

```sh
npm install -g github:lucastabit13-dev/progress
progress install
```

The explicit install command registers the marketplace inside the npm package, then installs the plugin. Restart the desktop app and open a fresh chat to use it. On Windows the installer uses `codex.exe`; set `CODEX_BIN` to the full Codex executable path if it is not on PATH.

To update, run the same two commands again. Keep the npm package installed while using its local marketplace. Run `progress path` to print the marketplace root for manual registration. npm installation alone does not activate the plugin.

To remove the plugin, run `codex plugin remove progress@progress`, then `codex plugin marketplace remove progress` and `npm uninstall -g @lucastabit13/progress`.


The marketplace identifier is `progress`.

### Install from a local clone

```sh
git clone https://github.com/lucastabit13-dev/progress.git
cd progress
codex plugin marketplace add .
codex plugin add progress@progress
```

Use the actual clone URL and folder name. You can also install through the desktop Plugins Directory after adding the marketplace.

### Update or remove

After a new version is pushed to GitHub:

```sh
codex plugin marketplace upgrade progress
codex plugin add progress@progress
```

Start a new chat to load the refreshed skill. To uninstall it:

```sh
codex plugin remove progress@progress
```

## Example

**Prepare a presentation**

`█░░░░░░░░░` 10% · 1/3 steps complete · ETA ~90 min

- [x] Draft the outline (ETA ~10 min)
- [ ] Build the slides (ETA ~60 min)
- [ ] Rehearse (ETA ~30 min)

The bar weights each step by its estimated duration. The checklist follows the planned execution order and shows an ETA on each item. The overall ETA estimates time remaining for the task. The checklist appears in a user-visible assistant response. Tool logs and command output do not count as a progress update. The skill uses no HTTPS server, API key, or account connection.

For a task you do outside the chat, report completed steps, such as "The outline is done." For work your agent performs, it checks off steps as it verifies completion. You can ask it to add, remove, or reorder steps.

## What this version does not do

- It does not edit an earlier message; each progress update appears in a new assistant message.
- It does not provide clickable checkboxes or a persistent cross-chat task database.
- It cannot observe external apps or detect completion without your update or another available integration.

## Repository layout

```text
.agents/plugins/marketplace.json       GitHub and local marketplace catalog
plugins/progress/plugin.json  Plugin identity and display metadata
plugins/progress/skills/progress/SKILL.md
scripts/validate.mjs                    Dependency-free package check
.github/workflows/validate.yml          GitHub Actions check
```

## Develop

Edit the skill or manifest, then run:

```sh
node scripts/validate.mjs
```

The validator needs Node.js 20 or newer and installs no packages. For a local installation whose marketplace points to this project directory, run the sync helper after changing package files:

```sh
node scripts/sync-installed-plugin.mjs
```

The helper reinstalls the plugin from `progress`, mirrors the project package into the installed version directory, and checks the installed version against `plugin.json`. This keeps the project files as the source of truth. For a GitHub marketplace install, run the marketplace update commands above instead. Bump the version in `plugin.json` for a release.

## Publish this project on GitHub

Create an empty GitHub repository, copy this folder's contents to its root (including the hidden `.agents` and `.github` directories), commit, and push. The repository is then installable with the GitHub commands above. No hosted application or deployment service is needed. This is GitHub distribution, separate from submitting to OpenAI's public Plugins Directory.

The source is licensed under [MIT](LICENSE). See [OpenAI's plugin packaging guide](https://developers.openai.com/plugins/build/plugins) for the current marketplace format and installation flow.
