# Custom 3D Animation Maker

A general VideoExpress workflow for custom 3D animated videos built from uploaded character references and a user-supplied theme. It is especially suited to South Asian characters, Indian and wider South Asian mythology, folklore, festivals, fantasy and family storytelling, while remaining open to characters and worlds from anywhere.

Each request produces one detailed Markdown production packet: series and character locks, voice settings, a full scene plan, then a complete scene-by-scene image prompt immediately followed by its paired image-to-multishot VideoExpress prompt for manual production.

## Defaults

- Format: 9:16 vertical unless specified otherwise
- Style: custom 3D animation
- Cast: uploaded character references when provided
- Themes: South Asian mythology, folklore, culture, fantasy and global stories
- Voices: specified by the user and locked across the episode
- Delivery: sequential image prompt → paired VideoExpress multishot prompt

## Files

| File | Purpose |
|---|---|
| SYSTEM_PROMPT.md | Full custom 3D animation workflow |
| CHARACTER_REGISTRY.md | Persistent character and reference-image records |
| VOICE_REGISTRY.md | Persistent voice assignments |
| SERIES_REGISTRY.md | Recurring series, worlds and style locks |
| templates/episode-output.md | Required Markdown output format |

Adapted from [Slow English Learning Videos](https://github.com/ai-playbooks/slow_english_learning_videos).
