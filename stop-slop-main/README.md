# Stop Slop

A skill for removing AI tells from prose.

<img width="3840" height="2160" alt="G-Yg4RVbIAAhVxW" src="https://github.com/user-attachments/assets/902afc15-1f40-4a9d-af24-8cd67afb8ebf" />

## What this is

AI writing can rely on predictable phrases, structures, and rhythms. This skill helps Claude (or any LLM) spot and revise those patterns when they weaken the prose.

## Skill Structure

```
stop-slop/
├── SKILL.md              # Core instructions
├── references/
│   ├── phrases.md        # Phrases to review
│   ├── structures.md     # Structural patterns to review
│   └── examples.md       # Before/after transformations
├── README.md
└── LICENSE
```

## Quick start

**Claude Code:** Add this folder as a skill.

**Claude Projects:** Upload `SKILL.md` and reference files to project knowledge.

**Custom instructions:** Copy core rules from `SKILL.md`.

**API calls:** Include `SKILL.md` in your system prompt. Reference files load on demand.

## What it catches

**Phrases to review** - Throat-clearing openers, emphasis crutches, business jargon, unnecessary modifiers, vague declaratives, meta-commentary. These are editing cues, not a banned-word list. See `references/phrases.md`.

**Structural patterns to review** - Binary contrasts, negative listings, dramatic fragmentation, rhetorical setups, unclear agency, and distant narration. Keep a pattern when it serves the meaning or voice. See `references/structures.md`.

**Sentence-level review** - Check for repetitive rhythm, unsupported absolutes, and unclear agency. Questions, passive voice, and punctuation are valid when they suit the context.

## Scoring

If useful, rate 1-10 on each dimension:

| Dimension | Question |
|-----------|----------|
| Directness | Statements or announcements? |
| Rhythm | Varied or metronomic? |
| Trust | Respects reader intelligence? |
| Authenticity | Sounds human? |
| Density | Does each sentence earn its place? |

Treat the score as a prompt for review, not a pass/fail threshold.

## Author

[Hardik Pandya](https://hvpandya.com)

## License

MIT. Use freely, share widely.
