# Nsketch AI Skills

Agent skills for generating images, videos, voice, lipsync, motion transfer, and enhancements with [Nsketch AI](https://nsketch.ai) — for Claude Code, Cursor, and Codex.

## Install

**Claude Code.** The plugin brings the four skills and the hosted Nsketch MCP server, so there is no CLI to install:

```bash
claude plugin marketplace add Nsketch-AI/skills
claude plugin install nsketch@nsketch
```

(or `/plugin marketplace add Nsketch-AI/skills` and `/plugin install nsketch@nsketch` inside a session). Then run `/mcp`, pick the Nsketch server and sign in with your Nsketch account. The Claude plugin lives in [`claude-plugin/`](claude-plugin), with skills that use only the MCP tools; the skills at the root of this repo are for the other agents below.

**Cursor, Codex and other agents.** The skills drive the Nsketch CLI, so install it and sign in first:

```bash
npm install -g @nsketch/cli
nsketch auth login
npx skills add Nsketch-AI/skills
```

Universal fallback: `git clone https://github.com/Nsketch-AI/skills && cd skills && ./setup`

## Skills

| Skill | What it does |
|---|---|
| `nsketch-create` | Images and videos from prompts, image editing, image-to-video |
| `nsketch-voice` | Text-to-speech, voice cloning, lipsync, talking photos |
| `nsketch-motion` | Motion transfer onto characters, reshoot (place a character in a scene) |
| `nsketch-enhance` | Upscaling (magic/crystal/4K) and background removal |

## Usage

Just ask your agent:

> "Generate an image of a neon-lit ramen shop, 16:9"
> "Turn ./hero.png into a 5-second cinematic video"
> "Clone my voice from sample.mp3 and narrate this script"

Prefer the MCP server on its own? Add `https://nsketch.ai/api/mcp` as a connector. Setup for every agent: [nsketch.ai/mcp](https://nsketch.ai/mcp). Privacy: [nsketch.ai/privacy-policy](https://nsketch.ai/privacy-policy).
