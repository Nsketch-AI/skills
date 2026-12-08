---
name: nsketch-create
description: >
  Generate images and videos with Nsketch AI. Use when the user wants to create,
  generate or edit an image, create a video from a prompt, animate an image
  (image-to-video), or asks for AI art, renders, product shots or clips.
  Outputs (links) feed nsketch-voice (lipsync), nsketch-motion and
  nsketch-enhance. Not for voice or audio (nsketch-voice), motion transfer or
  placing characters into scenes (nsketch-motion), upscaling or background
  removal (nsketch-enhance).
---

# Nsketch Create: images and video

## Before you start

These skills use the Nsketch MCP tools that this plugin adds (server `nsketch`). If a tool says the user is not signed in, ask them to run `/mcp`, pick the Nsketch server and sign in with their Nsketch account, then try again. `get_credits` shows their balance.

Media inputs: pass public https links as they are. For a file the user attached or has on disk, use `upload_media` (or `prepare_media_upload` when only a direct upload works) and use the returned link. Never invent a link.

Jobs return a `request_id`. Poll `get_generation_status` until the job is done, without narrating each poll, then show the result link plainly.

## Tools

- `generate_image`: text-to-image, and edits when you pass reference images.
- `generate_video`: text-to-video, and image-to-video when you pass a start image.
- `list_models`: the live catalog. It is the source of truth for model ids, prices and each video model's `constraints` (durations, aspect ratios, resolutions).
- `list_templates` and `use_template`: ready-made Nsketch templates. When the user names a template, use it instead of building the result yourself.

## Choosing a model

Leave the model out to get the server default unless the user names one or the brief clearly needs something else. Otherwise read `list_models` and pick by intent: text in the image or UI mocks, character consistency across edits, fast cheap drafts, cinematic or multi-shot video, long clips with audio. Pick video durations, aspect ratios and resolutions from the model's `constraints`; other values are rejected.

If the user names a model you don't see, look through the full `list_models` result before saying it doesn't exist.

## Rules

- Videos cost far more credits than images. For batches of more than 3 videos, or long durations, confirm with the user first.
- On an insufficient-credits error, stop and tell the user. Don't switch to a cheaper model on your own.
- Don't rewrite a detailed prompt; fix only missing essentials, and ask if the intent is unclear. See [references/prompting.md](references/prompting.md).
- On a content-policy rejection, tell the user what was rejected; don't rephrase it into something they didn't ask for.
- Reply in the user's language; model ids stay as they are.
