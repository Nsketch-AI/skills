---
name: nsketch-motion
version: 0.1.0
description: >
  Motion transfer and reshoot with Nsketch AI. Use when: the user wants to make
  a character/image perform the motion from a reference video (dances, actions,
  trends), or place a person/character into a different photo or scene
  (reshoot). Chain: use nsketch-create to make the character image first if it
  doesn't exist. NOT for: plain text/image-to-video (nsketch-create), lipsync
  (nsketch-voice).
argument-hint: "[motion or reshoot task]"
allowed-tools: Bash
---

# Nsketch Motion — Motion Transfer & Reshoot

## With the Nsketch MCP tools

If this session has the Nsketch MCP tools (the Nsketch plugin for Claude Code adds them, from a server named `nsketch`), use them and skip the CLI: `motion_transfer` to copy a video's motion onto a character, `reshoot` to place a character in a scene. Each tool describes its own inputs. Jobs return a `request_id`; poll `get_generation_status` until the job is done, then show the result link. Pass public https media links as they are and upload local files with `upload_media` first. If a tool says the user is not signed in, ask them to run `/mcp`, pick the Nsketch server and sign in. The UX rules below still apply.

Without the MCP tools, use the CLI:

## Step 0 — Bootstrap

```bash
command -v nsketch >/dev/null || npm install -g @nsketch/cli
nsketch auth status --json
```

If not authenticated, ask the user to run `nsketch auth login`, then continue.

## UX rules

- Always `--json`. Local media paths auto-upload.
- Motion transfer takes **several minutes** — use `--wait --wait-timeout 30m`, and don't narrate the wait.
- Cost scales with reference-video duration and `--mode pro`. Confirm before submitting videos longer than ~15s or pro mode.
- Best inputs: character image with a clear, full-body (or matching-framing) subject; reference video with one person and visible motion.
- Reply in the user's language; CLI flags and model ids stay English.

## Commands

```bash
# Motion transfer: character image + reference video
nsketch generate motion-transfer --image ./character.png --video ./dance.mp4 \
  [--mode standard|pro] [--aspect-ratio 9:16] [--prompt "<style hints>"] \
  --wait --wait-timeout 30m --json

# Resume a timed-out job
nsketch status <task-id> --type generic --wait --json

# Reshoot: place a character into a source photo
nsketch generate reshoot --source ./scene.jpg --reference ./character.png \
  [--aspect-ratio 3:4] [--num 2] --wait --json

# Reshoot with an existing soul/character id
nsketch generate reshoot --source ./scene.jpg --soul <soul-id> --wait --json
```

## Workflows

- **Trend video**: nsketch-create character image → motion transfer with the trend's reference video → optionally nsketch-voice lipsync on the result.
- **Product-in-scene**: reshoot with the product/character reference into lifestyle shots, `--num 2` to give options.

## Troubleshooting

- `Session expired` → user runs `nsketch auth login`, retry once.
- Failed with a face/subject detection error → the character image likely lacks a clear subject; ask for a cleaner image.
- Result ignores the character's look → try `--mode pro` (confirm cost first).
