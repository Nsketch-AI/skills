# Video Models — Intent Map

Live source of truth: `nsketch models list --type video --json`. Each video model entry may include a `constraints` object (`durations` or `minDuration`/`maxDuration`, `aspectRatios`, `resolutions`, `notes`) — **always pick parameter values from it when present**; out-of-range values are rejected with a 400. Costs vary widely — audio, resolution, and duration multiply credits.

| Intent | Model id | Notes |
|---|---|---|
| Cinematic text-to-video | `vid-veo-3.1` | Quality pick; `--audio` supported |
| Fast text-to-video | `vid-veo-3.1-fast` | Good default for iterations |
| Cheap drafts | `vid-veo-3.1-lite` | |
| Top-tier realism + native audio | `seedance-2-preview` | Seedance 2.0; see constraints below |
| Seedance quality, cheaper/faster | `seedance-2-fast-preview` | 720p only |
| Seedance budget tier | `seedance-2-mini-preview` | 480p/720p |
| Seedance with reference media | `seedance-2-omni` (+ `-fast`, `mini-`) | Reference images/videos/audio via @tags |
| Image-to-video, physical realism | `vid-kling-2.6-pro` | Pass `--image` |
| Image-to-video, trendy/social | `sora-2` | Pass `--image` |
| Multi-shot / longer scenes | `vid-kling-v3` | Also `vid-kling-v3-turbo`; 3-15s, 16:9/9:16/1:1 |
| Budget image-to-video | `wan-2.6` / `wan-2.5` | |
| Start→end frame transition | `veo3.1-transition`, `kling-o1-transition` | Use `--start-frame` and `--end-frame` |

## Seedance 2.0 constraints

- Duration: whole seconds **4-15** (no 30s clips — write a single continuous scene, not a multi-beat timeline).
- Aspect ratios: `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16`.
- Resolution: `seedance-2-preview` 720p/2160p (2160p needs Pro/Max plan); `-fast` 720p only; `-mini` 480p/720p.
- Audio is always generated natively; there is no audio toggle.
- Frame models (`seedance-2-*-preview`) take optional first/last frame images. Omni models (`seedance-2-*omni*`) instead take reference media that **must** be cited in the prompt in order: `@image1`..`@image9`, `@video1`..`@video3`, `@audio1`..`@audio3`.

Rules of thumb:
- Default duration ~5s; longer costs proportionally more. Ask before generating >8s.
- `--audio` roughly quadruples Veo cost — only enable when the user wants sound.
- Start with `--resolution 720p`; 1080p for final deliverables only.
- Clips longer than a model's cap (e.g. Seedance 2's 15s): generate one strong still first, then chain image-to-video clips anchored on it — and/or feed clip 1's final frame as clip 2's start frame — so characters stay consistent across cuts.
- Only use ids from `models list`. Legacy provider-prefixed ids (`kie-…`, `pastapi-…`, `dreamina-…`) still resolve as aliases but are deprecated.
- If `--wait` times out, resume: `nsketch status <request-id> --type video --wait` (add `--model <id> --endpoint <endpoint>` when you have them — it skips a lookup).
