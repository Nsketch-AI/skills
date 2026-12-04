---
name: nsketch-enhance
version: 0.1.0
description: >
  Image enhancement with Nsketch AI. Use when: the user wants to upscale an
  image, increase resolution ("make it 4K", "enhance"), sharpen/restore a
  photo, or remove an image background. Chain: run after nsketch-create /
  nsketch-motion outputs to polish final deliverables. NOT for: generating new
  images (nsketch-create), video work (nsketch-create, nsketch-motion).
argument-hint: "[image to enhance]"
allowed-tools: Bash
---

# Nsketch Enhance — Upscale & Background Removal

## With the Nsketch MCP tools

If this session has the Nsketch MCP tools (the Nsketch plugin for Claude Code adds them, from a server named `nsketch`), use them and skip the CLI: `upscale_image` to enhance or upscale, `remove_background` to cut out the subject. Each tool describes its own inputs. Jobs return a `request_id`; poll `get_generation_status` until the job is done, then show the result link. Pass public https media links as they are and upload local files with `upload_media` first. If a tool says the user is not signed in, ask them to run `/mcp`, pick the Nsketch server and sign in. The UX rules below still apply.

Without the MCP tools, use the CLI:

## Step 0 — Bootstrap

```bash
command -v nsketch >/dev/null || npm install -g @nsketch/cli
nsketch auth status --json
```

If not authenticated, ask the user to run `nsketch auth login`, then continue.

## UX rules

- Always `--json`. Local paths auto-upload.
- Pick the mode from intent, not habit:
  - `crystal` — faithful upscale, keeps the image exactly as-is (photos, deliverables)
  - `magic` — creative enhance, can add detail; supports `--prompt` to steer it
  - `4k` — fast 4K enhancer for quick polish
- `magic` can visibly change content — mention that when suggesting it.
- Present the result URL plainly at the end.
- Reply in the user's language; CLI flags and model ids stay English.

## Commands

```bash
# Faithful upscale
nsketch generate upscale --image ./photo.jpg --mode crystal [--scale 2] --json

# Creative enhance
nsketch generate upscale --image ./render.png --mode magic [--prompt "sharper fabric texture"] --json

# Quick 4K pass
nsketch generate upscale --image ./frame.png --mode 4k --json

# Background removal
nsketch generate remove-bg --image ./product.jpg --json
```

## Troubleshooting

- `Session expired` → user runs `nsketch auth login`, retry once.
- Upscale output looks artificial → switch `magic` → `crystal`.
- Very large inputs may exceed the 75MB upload cap — downscale first.
