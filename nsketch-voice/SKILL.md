---
name: nsketch-voice
version: 0.1.0
description: >
  Voice and audio with Nsketch AI. Use when: the user wants text-to-speech,
  narration, voice cloning, lipsyncing a video to audio, or a talking-photo
  (animate a still portrait to speak). Chain: audio outputs feed lipsync; use
  nsketch-create first if the video/image doesn't exist yet. NOT for: music,
  image or video generation (nsketch-create), motion transfer (nsketch-motion).
argument-hint: "[script or audio task]"
allowed-tools: Bash
---

# Nsketch Voice — TTS, Cloning, Lipsync

## With the Nsketch MCP tools

If this session has the Nsketch MCP tools (the Nsketch plugin for Claude Code adds them, from a server named `nsketch`), use them and skip the CLI: `generate_voice` for speech, `clone_voice` for a voice from a sample, `lipsync` for talking photos and dubbed video. Each tool describes its own inputs. Jobs return a `request_id`; poll `get_generation_status` until the job is done, then show the result link. Pass public https media links as they are and upload local files with `upload_media` first. If a tool says the user is not signed in, ask them to run `/mcp`, pick the Nsketch server and sign in. The UX rules below still apply.

Without the MCP tools, use the CLI:

## Step 0 — Bootstrap

```bash
command -v nsketch >/dev/null || npm install -g @nsketch/cli
nsketch auth status --json
```

If not authenticated, ask the user to run `nsketch auth login`, then continue.

## UX rules

- Always `--json`. Local media paths auto-upload.
- Voice cloning needs a clean sample (10s+ of one speaker, minimal background noise). If the sample looks poor, warn before submitting.
- Lipsync cost scales with duration — confirm before syncing clips longer than ~60s.
- Present result URLs plainly at the end.
- Reply in the user's language; CLI flags and model ids stay English.

## Commands

```bash
# Text-to-speech with a preset voice
nsketch generate voice --script "Welcome to the show." [--voice <preset>] [--model <id>] --json

# Clone a voice (returns a voice id)
nsketch generate clone-voice --audio ./sample.mp3 --name "My Voice" [--language en] --json

# Speak with a cloned voice
nsketch generate voice --script "..." --voice-id <cloned-voice-id> --json

# Lipsync a video to audio (--audio-duration in seconds is required; it sets the credit cost)
nsketch generate lipsync --video ./clip.mp4 --audio ./narration.mp3 --audio-duration 12 [--mode pro] --json

# Talking photo (animate a still portrait)
nsketch generate lipsync --image ./portrait.jpg --audio ./narration.mp3 --audio-duration 12 --json
```

Voice models: `nsketch models list --type voice --json`.

## Workflows

- **Narrated video**: generate voice → lipsync against the video → return final URL.
- **Voice-cloned narration**: clone-voice once → reuse the voice id for every subsequent script.
- **Talking avatar from scratch**: nsketch-create portrait image → generate voice → talking photo.

## Troubleshooting

- `Session expired` → user runs `nsketch auth login`, retry once.
- Clone rejected → sample too short/noisy; ask for a better sample.
- Lipsync looks off → try `--mode pro` (higher cost — confirm with user).
