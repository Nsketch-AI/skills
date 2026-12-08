---
name: nsketch-voice
description: >
  Voice and audio with Nsketch AI. Use when the user wants text-to-speech,
  narration, a multi-speaker dialogue, a sound effect, voice cloning or a
  designed voice, lipsyncing a video to audio, or a talking photo (a still
  portrait that speaks). Use nsketch-create first if the video or image
  doesn't exist yet. Not for image or video generation (nsketch-create) or
  motion transfer (nsketch-motion).
---

# Nsketch Voice: speech, cloning and lipsync

## Before you start

These skills use the Nsketch MCP tools that this plugin adds (server `nsketch`). If a tool says the user is not signed in, ask them to run `/mcp`, pick the Nsketch server and sign in with their Nsketch account, then try again. `get_credits` shows their balance.

Media inputs: pass public https links as they are. For a file the user attached or has on disk, use `upload_media` (or `prepare_media_upload` when only a direct upload works) and use the returned link. Never invent a link.

Jobs return a `request_id`. Poll `get_generation_status` until the job is done, without narrating each poll, then show the result link plainly.

## Tools

- `list_voices`: the ready-made voice library, with previews. Pass a voice's id to the speech tools.
- `generate_voice`: speech from a script. `generate_dialogue`: several speakers in one clip.
- `clone_voice`: a voice from a recording of the user. `design_voice`: a new voice from a description. Reuse the returned voice id for later scripts.
- `generate_sound_effect`: a sound effect from a description. `transform_audio`: change an existing recording.
- `lipsync`: sync a video, or animate a still portrait, to an audio track.

## Rules

- Cloning needs a clean sample: at least 10 seconds of one speaker with little background noise. Warn before submitting a poor one.
- Lipsync cost grows with the audio length. Confirm before syncing more than about 60 seconds.
- Only clone a voice the user says is theirs or that they have permission to use.
- Reply in the user's language.

## Workflows

- Narrated video: `generate_voice`, then `lipsync` against the video.
- Talking avatar from scratch: a portrait with nsketch-create, then `generate_voice`, then `lipsync` with the portrait.
