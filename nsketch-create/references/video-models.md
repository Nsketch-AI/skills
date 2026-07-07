# Video Models — Intent Map

Live source of truth: `nsketch models list --type video --json`. Costs vary widely — audio, resolution, and duration multiply credits.

| Intent | Model id | Notes |
|---|---|---|
| Cinematic text-to-video | `vid-veo-3.1` | Quality pick; `--audio` supported |
| Fast text-to-video | `vid-veo-3.1-fast` | Good default for iterations |
| Cheap drafts | `vid-veo-3.1-lite` | |
| Image-to-video, physical realism | `vid-kling-2.6-pro` | Pass `--image` |
| Image-to-video, trendy/social | `kie-sora-2` | Pass `--image` |
| Multi-shot / longer scenes | `vid-kling-v3` | Also `vid-kling-v3-turbo` |
| Budget image-to-video | `kie-wan-2.6` / `kie-wan-2.5` | |
| Start→end frame transition | `veo3.1-transition`, `kling-o1-transition` | Use `--start-frame` and `--end-frame` |

Rules of thumb:
- Default duration ~5s; longer costs proportionally more. Ask before generating >8s.
- `--audio` roughly quadruples Veo cost — only enable when the user wants sound.
- Start with `--resolution 720p`; 1080p for final deliverables only.
- If `--wait` times out, resume: `nsketch status <request-id> --type video --model <id> --endpoint <endpoint> --wait`.
