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
