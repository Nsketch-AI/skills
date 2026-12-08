---
name: nsketch-motion
description: >
  Motion transfer and reshoot with Nsketch AI. Use when the user wants a
  character or person in an image to perform the motion from a reference video
  (dances, actions, trends), or to place a person or character into a different
  photo or scene (reshoot). Use nsketch-create first to make the character image
  if it doesn't exist. Not for plain text- or image-to-video (nsketch-create) or
  lipsync (nsketch-voice).
---

# Nsketch Motion: motion transfer and reshoot

## Before you start

These skills use the Nsketch MCP tools that this plugin adds (server `nsketch`). If a tool says the user is not signed in, ask them to run `/mcp`, pick the Nsketch server and sign in with their Nsketch account, then try again. `get_credits` shows their balance.

Media inputs: pass public https links as they are. For a file the user attached or has on disk, use `upload_media` (or `prepare_media_upload` when only a direct upload works) and use the returned link. Never invent a link.

Jobs return a `request_id`. Poll `get_generation_status` until the job is done, without narrating each poll, then show the result link plainly.

## Tools

- `motion_transfer`: a character image plus a reference video gives the character doing that motion.
- `reshoot`: places a character from a reference image into a source photo.

## Rules

- Motion transfer takes several minutes. Keep polling quietly and say once that it is running.
- Cost grows with the reference video's length and the pro mode. Confirm before videos longer than about 15 seconds, or pro mode.
- Best inputs: a character image with one clear subject framed like the person in the video, and a reference video with one person whose movement is visible.
- Reply in the user's language.

## Troubleshooting

- A face or subject detection error usually means the character image lacks a clear subject; ask for a cleaner one.
- If the result ignores the character's look, offer pro mode, with its cost.
