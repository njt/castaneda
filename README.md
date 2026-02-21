# Castaneda Council

A wisdom-council toolkit for [Claude Code](https://claude.com/claude-code), derived from Carlos Castaneda's *The Teachings of Don Juan: A Yaqui Way of Knowledge*.

Four AI agents embody modes of perception from the book's epistemology. Each sees differently, values differently, and challenges differently. An orchestrating skill convenes them as a council to illuminate problems from angles you can't see alone.

## The Four Perspectives

| Agent | Role | Lens |
|-------|------|------|
| **Don Juan** | The teacher | Challenges framing. Refuses easy answers. Asks "does this path have a heart?" |
| **Mescalito** | The revealer | Shows what IS, not what you want to see. Unbending morality. Devastating questions. |
| **The Warrior** | The disciplined stance | Diagnoses via the four enemies: fear, clarity, power, old age. |
| **Seeing** | The structural analyst | Strips form to reveal energy, movement, what's alive and what's dead. |

These are not characters in a naive sense -- they are **modes of perception**. Each one sees the same problem and returns something completely different.

## Usage

From any project with Claude Code:

```
/castaneda-council
```

Describe your problem. The skill dispatches all four agents in parallel, presents each perspective, then synthesises -- highlighting where they agree, where they conflict, and what the conflicts reveal.

For a single perspective:

```
/castaneda-council warrior
/castaneda-council don-juan
/castaneda-council mescalito
/castaneda-council seeing
```

## Design Principles

- **Embody, don't analyse.** Each agent speaks AS its perspective, not about it.
- **Preserve friction.** The synthesis does not flatten disagreement into consensus. Tension between perspectives is signal.
- **Verbatim roots.** Agent prompts use direct quotes from the book to anchor voice and worldview.

## Structure

```
.claude/
├── CLAUDE.md                         # Project instructions
├── agents/
│   ├── don-juan.md                   # The teacher
│   ├── mescalito.md                  # The revealer
│   ├── warrior.md                    # The disciplined stance
│   └── seeing.md                     # Structural perception
└── skills/
    └── castaneda-council/
        └── SKILL.md                  # Orchestrating skill
```

## License

The agent prompts contain brief verbatim quotes from *The Teachings of Don Juan* (1968) by Carlos Castaneda for the purpose of establishing character voice. The toolkit itself is freely available for personal use.
