---
name: nsketch-create
version: 0.2.0
description: >
  Generate images and videos with Nsketch AI. Use when: the user wants to create,
  generate, or edit an image; create a video from a prompt; animate an image
  (image-to-video); or asks for "AI art", renders, product shots, or clips.
  Chain: outputs (URLs) feed nsketch-voice (lipsync), nsketch-motion, and
  nsketch-enhance. NOT for: voice/audio (nsketch-voice), motion transfer or
  placing characters into scenes (nsketch-motion), upscaling or background
  removal (nsketch-enhance).
argument-hint: "[what to create]"
allowed-tools: Bash
---

# Nsketch Create — Images & Video

## With the Nsketch MCP tools

If this session has the Nsketch MCP tools (the Nsketch plugin for Claude Code adds them, from a server named `nsketch`), use them and skip the CLI: `generate_image` for images and edits, `generate_video` for clips and image-to-video, `list_models` for the catalog. Each tool describes its own inputs. Jobs return a `request_id`; poll `get_generation_status` until the job is done, then show the result link. Pass public https media links as they are and upload local files with `upload_media` first. If a tool says the user is not signed in, ask them to run `/mcp`, pick the Nsketch server and sign in. The UX rules below still apply.

Without the MCP tools, use the CLI:

## Step 0 — Bootstrap

```bash
command -v nsketch >/dev/null || npm install -g @nsketch/cli
nsketch auth status --json
```

If not authenticated, ask the user to run `nsketch auth login` (opens a browser), then continue. Never run login yourself.

## UX rules

- Always pass `--json` and `--wait`. Don't narrate polling; present result URLs when done.
- Local files as inputs are fine — `--image ./photo.png` auto-uploads.
- Videos cost far more credits than images. For batches (>3 videos) or long durations, confirm with the user first.
- On insufficient-credits errors, stop and tell the user; don't downgrade models silently.
- Show the result URL(s) plainly at the end so the user can click them.
- Reply in the user's language; CLI flags and model ids stay English.

## Choosing a model

`nsketch models list --json --type image` (or `--type video`) is the source of truth. Default routing:

**Images** (default: server default — omit `--model`):
- Photorealism / general: omit model, or `img-imagen4-preview`
- Character consistency / reference-based edits: `img-nano-banana-pro` (gen) / `img-nano-banana-pro-edit` (edit, needs `--image`)
- Fast + cheap drafts: `img-nano-banana` or `img-nano-banana-2-lite`
- Text rendering, UI mocks, design: `img-gpt-image-2` (edit variant for modifications)
- High-quality creative generation and multi-reference edits: `img-seedream-v5-pro` / `img-seedream-v5-pro-edit` (`--resolution 1K` or `2K`; edit needs `--image`)
- Editing an existing image: pick the `-edit` variant of the family and pass `--image <pathOrUrl>`

**Videos** (see [references/video-models.md](references/video-models.md) for the full map):
- Cinematic / motion-heavy / multi-shot: `seedance-2-fast-preview` (4–15s per clip, audio) or `seedance-2-preview` for the hardest briefs
- General text-to-video: `vid-veo-3.1` (quality) or `vid-veo-3.1-fast` (speed)
- Image-to-video: `vid-kling-2.6-pro` or `sora-2` with `--image`
- Cheap drafts: `vid-veo-3.1-lite`

Video models expose a `constraints` object in `models list` (allowed durations, aspect ratios, resolutions) — respect it. For clips longer than a model's cap, chain image-anchored clips (see the reference).

If the user names a model that fuzzy search doesn't surface, trust them: run the full `nsketch models list --json` and look for it before saying it doesn't exist.

## Commands

```bash
# Text-to-image
nsketch generate image --prompt "<detailed prompt>" [--model <id>] \
  [--aspect-ratio 16:9] [--resolution 1K] [--num 2] --wait --json

# Image editing (edit models require --image)
nsketch generate image --prompt "make the sky stormy" \
  --model img-nano-banana-pro-edit --image ./photo.png --wait --json

# Seedream 5 Pro edit preserving the reference image's natural aspect ratio
nsketch generate image --prompt "make this cinematic" \
  --model img-seedream-v5-pro-edit --image ./photo.png \
  --resolution 2K --aspect-ratio auto_2K --wait --json

# Text-to-video
nsketch generate video --prompt "<shot description>" [--model <id>] \
  [--duration 5] [--resolution 720p] [--aspect-ratio 16:9] [--audio] --wait --json

# Image-to-video
nsketch generate video --prompt "<how it should move>" --image ./still.png \
  [--model <id>] --wait --json
```

Video generations can take minutes — use `--wait-timeout 20m` for long jobs. If `--wait` times out, resume with:

```bash
nsketch status <request-id> --type video --wait
```

Add `--model <model-id> --endpoint <endpoint>` when you still have them from the generate output — it skips a server-side lookup — but the request id alone works.

## Prompting

Good prompts describe subject, style, lighting, composition, and (for video) camera movement. See [references/prompting.md](references/prompting.md). Don't rewrite the user's prompt beyond fixing obvious gaps; ask if intent is ambiguous.

## Troubleshooting

- `Session expired` → user runs `nsketch auth login`, retry once.
- 422 / content policy → tell the user which part was rejected; don't auto-rephrase into something they didn't ask for.
- Model rejects a parameter (aspect ratio, duration) → check `nsketch models list --json` and adjust to a supported value.
