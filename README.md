# agenteca-antigravity

The Agenteca plugin for **Antigravity**. It adds the `hub` skill and connects to the hosted Agenteca MCP server, so you can search, inspect, install, update and remove AI agent packages without leaving the tool.

Agenteca is a catalog and manager for agent packages: skills, agents, commands, hooks and MCP servers, installed from git repositories into Antigravity and fifteen other coding assistants. Browse the catalog at [agenteca.org](https://agenteca.org).

## Install

```bash
agy plugin install https://github.com/Agenteca/agenteca-antigravity
```

The plugin works in the Antigravity CLI and app.

## Use

| Command                      | What it does                                               |
| ---------------------------- | ---------------------------------------------------------- |
| `/hub search <words>`        | Search the catalog                                         |
| `/hub info <package>`        | Show what a package contains before installing it          |
| `/hub install <package>`     | Install, after showing the plan and getting your agreement |
| `/hub update [package]`      | Update                                                     |
| `/hub remove <package>`      | Remove the package and its files                           |
| `/hub list`, `/hub outdated` | Installed packages, available updates                      |
| `/hub audit`                 | Checks again what is installed: known traps, lost files    |
| `/hub login`, `/hub spaces`  | Your company's private space: sign in, see what it accepts |

Antigravity turns each skill into a slash command: `/hub`. You can also just ask, for example "find a skill that reviews pull requests".

## What this plugin connects to, runs and writes

Nothing here is hidden; this section lists all of it.

- **It connects to one remote MCP server, which only reads.** Searching and reading packages goes through the Agenteca MCP server at `https://agenteca.org/mcp` (`catalog_search`, `package_info`, `catalog_uses`, `catalog_packs`). Nothing is started on your computer for that.
- **It runs `ahub` only to install, update or remove, and to read the private space of your company, and only with your approval.** The skill has Antigravity run `npx -y @agenteca/cli@0.19.3 …` (with `--tool antigravity` to install) in your project: `npx` downloads that exact version of [`@agenteca/cli`](https://github.com/Agenteca/agenteca-cli) and `@agenteca/core` from npm (open source, Apache-2.0). The skill first shows the plan (`--dry-run`) and applies it only after you agree. Installing needs Node.js 22 or later and [Git](https://git-scm.com/downloads) on the computer; searching and reading do not. These commands need the network, which the terminal sandbox of Antigravity cuts: the skill asks you to run them outside it.
- **It fetches the git repositories of the packages you install.** `ahub` clones them with `git`. No code from a package is executed during installation.
- **It writes files in your project, after you agree.** Installing a package writes that package's agents, skills, commands, hooks and MCP server entries where Antigravity reads them, plus `apm.yml` and `apm.lock.yaml`. Every write is listed in a plan first, and a file you edited by hand is never overwritten without a separate agreement. What Antigravity cannot receive is listed as a warning, never guessed.
- **What it sends, and to whom.** The hosted MCP server receives your searches and the names of the packages you read. `ahub` contacts npm, the git hosts of the packages you install and the Agenteca catalog; when a package listed there is installed, updated, removed or fails to install, it tells the catalog the package name, its version (not for a removal), the target tool and, for a failure, the reason from a short fixed list, never the error message: no identifier, no IP address kept, nothing about your project. The first time, it explains this and sends nothing. To turn it off: `ahub config set install-count off` (or `DO_NOT_TRACK=1`). Details: [agenteca.org/privacy](https://agenteca.org/privacy).
- **It asks for no credentials.** Access to private repositories relies on your existing git configuration. If you sign in for the private space of your company (`/hub login`, with a code that you enter yourself on GitHub, on agenteca.org for the Google or Microsoft account of your company, or on the site of your company), `ahub` keeps that sign-in on your computer and sends it only to that server, which records who read or installed which extension of the space.
- **It has no hooks.**

Each package is scanned before installation (invisible Unicode, download-and-execute commands, and similar patterns). A package with a critical finding cannot be installed from the agent. The scan catches known tricks; it does not prove a package is safe, so read what you install.

## What is in this repository

| File | Role |
| ---- | ---- |
| `.antigravity-plugin/plugin.json` | Antigravity plugin manifest |
| `mcp_config.json` | Declaration of the hosted MCP server |
| `assets/logo.svg` | Logo |
| `skills/hub/SKILL.md` | The `hub` skill |

## Status

Version 0.1.25. Searching and reading go through `https://agenteca.org/mcp`; installing runs `@agenteca/cli` 0.19.3, which supports Antigravity (`--tool antigravity`). Checked on 2026-12-31 with Antigravity CLI 1.6.7 on Linux: the plugin installs from GitHub, `agy plugin validate --strict` passes, and version 0.1.17 searched the catalog, showed its plan, then installed a package after the user agreed. Not tried: the Antigravity app, macOS and Windows.

## Development

```bash
node scripts/validate.mjs
```

## License

Apache-2.0.
