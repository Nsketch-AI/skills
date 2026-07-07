# Image Models — Intent Map

Live source of truth: `nsketch models list --type image --json`. This table maps intent → model; it is not the database.

| Intent | Model id | Notes |
|---|---|---|
| General / photorealism | *(omit `--model`)* or `img-imagen4-preview` | Server default |
| Character consistency, references | `img-nano-banana-pro` | Best for people/characters |
| Edit with references | `img-nano-banana-pro-edit` | Requires `--image` |
| Latest general-purpose | `img-nano-banana-2` / `img-nano-banana-2-edit` | |
| Fast + cheap drafts | `img-nano-banana` / `img-nano-banana-2-lite` | Iterate here, upgrade for finals |
| Text rendering, UI, design | `img-gpt-image-2` / `img-gpt-image-2-edit` | Slower, strong layout/text |
| Stylized / artistic | `img-seedream-v4.5` / `-edit` | Also `img-seedream-v5-lite` |
| Instruction-based editing | `img-flux-kontext-pro` | Requires `--image` |
| Aggressive restyling | `img-grok-imagine` / `-edit` | Up to 10 reference images |
| Multi-reference composition | `img-wan-v2.7` / `-edit` | Up to 4 references |

Rules of thumb:
- `-edit` variants **require** `--image` (source/reference). Non-edit variants ignore it.
- Iterate with a cheap model, then regenerate the final with the quality model.
- Supported aspect ratios vary; if a ratio is rejected, retry with `1:1`, `16:9`, or `9:16`.
