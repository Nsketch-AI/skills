---
name: nsketch-enhance
description: >
  Image enhancement with Nsketch AI. Use when the user wants to upscale an image,
  raise its resolution ("make it 4K", "enhance"), sharpen or restore a photo, or
  remove an image's background. Run it after nsketch-create or nsketch-motion to
  polish final deliverables. Not for generating new images (nsketch-create) or
  video work (nsketch-create, nsketch-motion).
---

# Nsketch Enhance: upscale and background removal

## Before you start

These skills use the Nsketch MCP tools that this plugin adds (server `nsketch`). If a tool says the user is not signed in, ask them to run `/mcp`, pick the Nsketch server and sign in with their Nsketch account, then try again. `get_credits` shows their balance.

Media inputs: pass public https links as they are. For a file the user attached or has on disk, use `upload_media` (or `prepare_media_upload` when only a direct upload works) and use the returned link. Never invent a link.

Jobs return a `request_id`. Poll `get_generation_status` until the job is done, without narrating each poll, then show the result link plainly.

## Tools

- `upscale_image`: upscale or enhance an image.
- `remove_background`: cut out the subject.

## Choosing an upscale mode

- crystal: a faithful upscale that keeps the image as it is (photos, deliverables).
- magic: a creative enhance that can add detail and takes a prompt to steer it. It can visibly change content, so say so when you suggest it.
- 4k: a quick 4K polish.

If a result looks artificial, switch from magic to crystal. Inputs over 75 MB can't be uploaded; ask for a smaller file.

Reply in the user's language.
