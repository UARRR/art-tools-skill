# UARRR Tools for agents

Clean scanned watercolors, split comics into panels, and review the finished pages with a local agent. The [UARRR Tools](https://tools.uarrr.org/) CLI processes images on your computer. An agent may share files with its own provider. Check permissions before using unpublished artwork.

## Install the skill with an agent

Use [the skills installer](https://github.com/vercel-labs/skills) to choose a compatible agent and installation scope.

```sh
npx skills add UARRR/art-tools-skill --skill uarrr-tools
```

Open a fresh agent session. Try asking it to clean a scan, check for clipped captions and show a contact sheet. The skill will check for the CLI and offer setup if needed. The agent needs local command and file access.

## Install the CLI directly

With Node.js 22+ and npm, run the following to install or update. The archive comes from [GitHub Releases](https://github.com/UARRR/art-tools-skill/releases). npm fetches the image libraries.

```sh
npm install -g https://github.com/UARRR/art-tools-skill/releases/latest/download/uarrr-tools.tgz
uarrr --version
uarrr --help
```

Use the CLI by itself or install its bundled skill instead of using the skills installer above. Choose **one** installation method per agent.

| Agent | Install | Update after upgrading the CLI | Remove |
| --- | --- | --- | --- |
| Codex | `uarrr skill install` | `uarrr skill update` | `uarrr skill uninstall` |
| Claude Code | `uarrr skill install --agent claude-code` | `uarrr skill update --agent claude-code` | `uarrr skill uninstall --agent claude-code` |

For a local batch, run `uarrr publish ./Scans -o Finished`. Add `--padding 8` for extra space around every slide without changing the full page. Each comic gets a full page and multi-panel comics get numbered slides. Open `Finished-review/overview.jpg` to check the batch. Nothing is posted online.

To remove the CLI, first remove any bundled skill using the table above, then run `npm uninstall -g @uarrr/tools`. To manage a skill installed with another installer, use the same installer.

[Read the skill](skills/uarrr-tools/SKILL.md) · [License](LICENSE)
