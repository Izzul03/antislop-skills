# antislop-skills

Part 1 of the combined AI skills collection: **15 skills** for reducing generic "AI slop" in writing, code, copy, UI, and accessibility work. Each skill is preserved in its own folder under `skills/`.

## Included skills

### Core anti-slop toolkit (7 skills)

| Skill | What it does |
|---|---|
| `antislop` | Core rules for UI, web pages, user-facing copy, and code comments |
| `antislop-code` | Code comment hygiene that removes generic AI-style comments without changing code |
| `antislop-copywriting` | Copy and text guidance for headlines, tone, CTAs, and anti-AI writing patterns |
| `antislop-human` | Contrast, keyboard, focus, states, and accessibility guidance with a contrast checker |
| `antislop-layoutmobile` | Responsive layout guidance for grids, overflow, and tap targets across screen sizes |
| `antislop-pixel` | Reproduces a UI 1:1 from screenshots, live links, or recordings, or extracts a measured design system |
| `antislop-ui` | Color, layout, components, motion, and page performance guidance |

### Additional anti-slop skills (8 skills)

| Skill | What it does |
|---|---|
| `anti-ai-slop-writing` | Human-sounding writing with banned vocabulary, structural variety, punctuation discipline, and voice calibration |
| `humanize` | Detects 41 AI writing patterns in prose and repository documentation |
| `humanizer` | Detects 55 AI writing patterns and rewrites text in five voice profiles |
| `humanizer-blader` | Rewrites AI-sounding text to match the writer's voice without changing meaning |
| `no-ai-slop` | Edits drafts to be clearer, sharper, and more human while preserving personal voice |
| `slopbeth` | Removes AI writing tells while keeping meaning, voice, and density, with benchmarks |
| `stop-slop` | Removes predictable AI writing patterns from prose |
| `unslop` | Cuts AI tells from any writing |

Note: two writing skills share a similar name in the wider ecosystem, so one is stored as `humanizer-blader` to keep both available without a naming collision.

## Install

Install the whole collection:

```bash
npx skills add Izzul03/antislop-skills
```

Install one skill:

```bash
npx skills add Izzul03/antislop-skills --skill stop-slop
```

Every skill can also be copied directly into an agent's skills folder, for example `.agents/skills/<skill-name>/`.

## Notes

- Keep folder names unchanged when copying manually so references, scripts, and assets resolve correctly.
- Skills are self-contained, with original license files preserved inside their folders where provided.
- See [ATTRIBUTION.md](ATTRIBUTION.md) for license status by skill.
- Two additional sources were unavailable when the collection was assembled (one repository returned HTTP 404 and another had no matching skill at the time) and are therefore not included.
