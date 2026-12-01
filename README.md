# NOLGIA Skills

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![Version](https://img.shields.io/badge/version-1.13.0-green.svg)](./.claude-plugin/plugin.json)
[![Skills](https://img.shields.io/badge/skills-4-blueviolet.svg)](#skills)

Agent skills for generating images, video, and audio on [NOLGIA](https://nolgia.ai). They teach Claude Code, Cursor, Codex, and any agent that loads Markdown skills how to drive the [`nolgia` CLI](https://github.com/nolgiainc/nolgia-cli): pick a model from the live catalog, submit and follow jobs, keep characters consistent, direct multi-shot video, produce vertical UGC ads, and assemble clips into one finished video.

## Install

The repository and plugin methods below include all four skills. The `nolgia` CLI installs only the three generation skills, not `nolgia-after-effects`.

### `npx skills` (cross-agent)

```bash
npx skills add nolgiainc/nolgia-skills
```

### `gh skill install`

GitHub CLI 2.90 or newer:

```bash
gh skill install nolgiainc/nolgia-skills --all
```

### Claude Code plugin marketplace

Inside Claude Code:

```
/plugin marketplace add nolgiainc/nolgia-skills
/plugin install nolgia@nolgia
```

The plugin also connects the hosted NOLGIA MCP server (`https://mcp.nolgia.ai/mcp`). Run `/mcp` in Claude Code, pick `nolgia` and sign in to NOLGIA in the browser page it opens; there is no token to copy. Until you sign in, the skills drive the `nolgia` CLI instead.

### claude.ai and Cowork

In claude.ai or the Claude desktop app, open **Customize > Plugins**, add the marketplace `nolgiainc/nolgia-skills`, and install **nolgia**. Then open the plugin's **Connectors** tab, connect **nolgia** and sign in to NOLGIA. The skills load in chat and Cowork and call NOLGIA through the connector, so no CLI is needed there.

### The `nolgia` CLI

The CLI bundles and installs `nolgia-platform`, `nolgia-video-prompting`, and `nolgia-ugc-ads`. For `nolgia-after-effects`, use a repository or plugin method above:

```bash
nolgia skills install                 # ~/.claude/skills (Claude Code, user-wide)
nolgia skills install --target dir --dir ~/.cursor/skills
```

More options, including Cursor and Codex, in [INSTALL.md](https://github.com/nolgiainc/nolgia-skills/blob/main/INSTALL.md). To let your agent do the install, paste [INSTALL_FOR_AGENTS.md](https://github.com/nolgiainc/nolgia-skills/blob/main/INSTALL_FOR_AGENTS.md) into it.

For the NOLGIA MCP server and a `/nolgia` command in Cursor, see [nolgiainc/cursor-plugin](https://github.com/nolgiainc/cursor-plugin).

Also submitted for listing in Grok Bot and Cursor (xAI's plugin marketplace); there the plugin connects the hosted NOLGIA MCP server, so no CLI is needed.

## Skills

| Skill | Claude Code | What it covers |
|---|---|---|
| [`nolgia-platform`](./skills/nolgia-platform) | `/nolgia:nolgia-platform` | Auth, the live model catalog, image/video/audio generation, outpainting (`--expand-to`), voices, async jobs (`nolgia jobs list`), characters, projects, credits, assembling clips into a rendered video, and failure recovery. |
| [`nolgia-video-prompting`](./skills/nolgia-video-prompting) | `/nolgia:nolgia-video-prompting` | Directing craft: shot grammar, the breathing pattern, multi-shot sequencing, reference-image consistency, per-shot sound, and the keep/fix/cut iteration loop. |
| [`nolgia-ugc-ads`](./skills/nolgia-ugc-ads) | `/nolgia:nolgia-ugc-ads` | Vertical UGC ads: persona, portraits, screenshot B-roll, a lip-synced talking head from a voiceover, the interleaved timeline, and face-safe text zones. |
| [`nolgia-after-effects`](./skills/nolgia-after-effects) | `/nolgia:nolgia-after-effects` | Desktop only: open a NOLGIA Studio composition in After Effects through its `build.jsx` export, work in After Effects through NOLGIA for Adobe (the NOLGIA plugin, never outside scripting), and send the finished render back to NOLGIA. |

They chain: `nolgia-platform` owns the mechanics; `nolgia-video-prompting` and `nolgia-ugc-ads` own the craft and hand every command back to it; `nolgia-after-effects` takes finished NOLGIA work into a local After Effects.

## Quick reference

| What you want | Skill | Command shape |
|---|---|---|
| An image from a prompt | `nolgia-platform` | `nolgia gen image --prompt ... --out img.png` |
| A video clip | `nolgia-platform` | `nolgia gen video --prompt ... --aspect-ratio 9:16 --out clip.mp4` |
| A 16:9 still as a 9:16 story | `nolgia-platform` | `nolgia gen image --expand-to 9:16 --input still.png` |
| A voiceover | `nolgia-platform` | `nolgia voices list --model <tts>` then `nolgia gen audio --model <tts> --voice <id>` |
| Jobs in flight or failed | `nolgia-platform` | `nolgia jobs list --status running` |
| A multi-shot sequence | `nolgia-video-prompting` | `nolgia gen video --shot "4:WIDE..." --shot "3:CU..."` |
| A TikTok/Reels ad | `nolgia-ugc-ads` | persona, assets, `heygen-avatar-iv` talking head, composition render |
| A Studio edit finished in After Effects | `nolgia-after-effects` | Studio Export for editing > After Effects, run `build.jsx`, then `nolgia assets upload final.mp4` |

## Requirements

- The `nolgia` CLI: `brew install nolgiainc/nolgia/nolgia`, or `npm install -g @nolgia/cli`. Other routes are in the [CLI install guide](https://github.com/nolgiainc/nolgia-cli#installation).
- A NOLGIA account: sign in with `nolgia auth login`. For CI, the [CLI docs](https://github.com/nolgiainc/nolgia-cli) cover token sign-in.

## What the plugin runs and connects to

- **Skills:** Markdown instructions only. They tell the agent to run the `nolgia` CLI on your machine when it is installed.
- **MCP server:** one remote server, `nolgia`, at `https://mcp.nolgia.ai/mcp` (Streamable HTTP), run by NOLGIA. You sign in with OAuth on nolgia.ai; the plugin stores no credentials and reads no environment variables. Prompts, reference files and generation settings you send through it go to NOLGIA to make the media, and generations spend your NOLGIA credits. See [nolgia.ai/privacy](https://nolgia.ai/privacy) and [nolgia.ai/terms](https://nolgia.ai/terms).
- **No hooks, agents, executables or package installs.**

## Maintaining

The three generation skills are the same files the CLI bundles in [`crates/cli/skills`](https://github.com/nolgiainc/nolgia-cli/tree/main/crates/cli/skills); change them there and copy them here in the same release. `nolgia-after-effects` is a desktop skill and lives only here. The lint in [`.github/workflows/validate-skills.yml`](./.github/workflows/validate-skills.yml) enforces the conventions: `name` equals the folder, `version` equals the version in [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) and every other manifest, the description carries a "Use when" trigger and a "NOT for" boundary within 1,024 characters, `related_skills` resolve, and no skill reaches outside its folder.

## License

MIT, see [LICENSE](./LICENSE).
