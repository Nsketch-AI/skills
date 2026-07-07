# Nsketch AI Skills

Agent skills for generating images, videos, voice, lipsync, motion transfer, and enhancements with [Nsketch AI](https://nsketchai.com) — for Claude Code, Cursor, and Codex.

## Install

**Prerequisite:** the Nsketch CLI, signed in.

```bash
npm install -g @nsketch/cli
nsketch auth login
```

Then install the skills (pick one):

```bash
# Cross-agent (Claude Code, Cursor, Codex)
npx skills add Nsketch-AI/skills

# Claude Code plugin marketplace
/plugin marketplace add Nsketch-AI/skills
/plugin install nsketch@nsketch

# Universal fallback
git clone https://github.com/Nsketch-AI/skills && cd skills && ./setup
```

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

Prefer the MCP server instead? Add `https://nsketchai.com/mcp` as a connector — see [nsketchai.com/mcp](https://nsketchai.com/mcp).
