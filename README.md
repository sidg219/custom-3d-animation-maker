# Custom 3D Animation Maker

A general VideoExpress workflow for custom 3D animated videos built from uploaded character references and a user-supplied theme.

## Default workflow

- 9:16 vertical unless specified otherwise
- Custom 3D animation with locked characters, worlds, styles and voices
- Exact 10-second scenes by default
- Every scene: Text-to-Image prompt followed immediately by a true 10-second Image-to-Video multishot prompt
- Motion must be visible: body movement, expressions, hands, cloth, props, animals, weather and motivated camera movement
- Static poses, slideshow motion, zoom-only motion, particle-only motion and rain-only motion are not acceptable
- Narration remains separate from all visual prompts
- Compile one continuous, scene-aligned narration track in VoiSpark and verify its duration before final delivery

## Files

| File | Purpose |
|---|---|
| SYSTEM_PROMPT.md | Full custom 3D animation workflow and default motion/narration rules |
| CHARACTER_REGISTRY.md | Persistent character and reference-image records |
| VOICE_REGISTRY.md | Persistent voice assignments |
| SERIES_REGISTRY.md | Recurring series, worlds and style locks |
| templates/episode-output.md | Required Markdown output format |

Adapted from [Slow English Learning Videos](https://github.com/ai-playbooks/slow_english_learning_videos).
