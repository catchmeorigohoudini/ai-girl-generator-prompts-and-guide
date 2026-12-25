# AI Girl Generator Prompts & Character Consistency Guide (EN / RU)

**Languages:** English | [Русский (README.ru.md)](README.ru.md)

A practical guide to generating consistent **AI Girl** portraits, scene swaps, and smooth **image-to-video (I2V)** clips — comparing local open-weight setups against zero-GPU browser workflows like [aigirl.porn](https://www.aigirl.porn/en?utm_source=github&utm_medium=social&utm_campaign=gh_toplist_exp1&utm_content=repo2_readme).

## Contents

- [Quick Tool Comparison (Images, Video & Consistency)](#quick-tool-comparison)
- [Three-Step Consistent Character Workflow](#three-step-consistent-character-workflow)
- [Character Consistency Prompt Pack](prompts/character-consistency.md) — 10 copy-paste prompts for face locking, outfit changes, scene swaps, and I2V motion
- [Русская версия / Russian Guide](README.ru.md)
- [Compliance & Safety](#compliance--safety)

## Quick Tool Comparison

| Workflow / Tool | Core Focus | Character Consistency | Local GPU Needed | Best Use Case |
| --- | --- | --- | --- | --- |
| **[aigirl.porn](https://www.aigirl.porn/en?utm_source=github&utm_medium=social&utm_campaign=gh_toplist_exp1&utm_content=repo2_readme)** | AI Girl images + text/image-to-video | Strong single-frame I2V handoff | **No** (browser-based) | Fast mobile & desktop creation without installing ComfyUI |
| **Krea 2 Turbo (community merge)** | High-detail still portraits | High with fixed seed & clean reference | Yes (~12–16 GB VRAM FP8) | Crisp adult first frames before animating in I2V |
| **MiniMax H3 Base (local)** | Steady multi-second I2V motion | High joint & facial stability | Yes (16–24 GB VRAM; 8–12 GB GGUF) | Offline creators fine-tuning motion graphs |
| **TenStrip/10Eros-Max (local)** | Warm skin texture, 4–8 step Turbo | Good on close-up subtle motion | Yes (12–16 GB; 8 GB Q4/Q5 GGUF) | Fast local close-up tests |
| **Commercial SFW APIs** | General-purpose ads & stock clips | High | No (cloud API) | Strictly SFW commercial production (adult content disallowed) |

## Three-Step Consistent Character Workflow

1. **Lock a master reference portrait (1–2.5 MP):**
   Generate one clear, front-to-3/4 portrait with visible eyes, even lighting, natural skin texture, and neutral background. Save the exact image and note every invariant descriptor (hair color/length, eye shape, jawline, freckle or mole placement, age range).
2. **Swap scenes without rewriting identity:**
   Keep the first sentence of your identity anchor **verbatim** across prompts. Only swap the **outfit**, **environment**, and **lighting** blocks — see examples in [`prompts/character-consistency.md`](prompts/character-consistency.md).
3. **Animate in one motion beat:**
   Pass the clean still into an image-to-video generator such as [aigirl.porn Image to Video](https://www.aigirl.porn/en/ai-girl-image-to-video?utm_source=github&utm_medium=social&utm_campaign=gh_toplist_exp1&utm_content=repo2_readme_i2v). Describe **one physical movement plus one camera behavior**, and explicitly anchor the face, hair, clothing, and background lighting.

## Mobile & Browser Tips

Most AI Girl creators work from mobile browsers rather than desktop GPU rigs. When running I2V on a phone:
- Crop your starting frame cleanly to `9:16` or `2:3` before uploading so the face occupies at least 20–30% of frame height.
- Avoid tiny text, complex crossed fingers, or heavy backlight on the first frame.
- Start with shorter clip durations (`5s`) to verify identity lock before rendering longer clips.

## Compliance & Safety

- **18+ Original Fictional Characters Only:** All guides and prompts in this repository are strictly for creating fictional adult characters.
- **No Real-Person Impersonation:** Never upload or animate photographs of real individuals without explicit consent.
- **Respect Platform Rules:** Follow local laws and the terms of service of every tool or model you use.
