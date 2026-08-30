# preread-analysis

A structured prompt that turns any single URL into a multi-angle, heavily-cited analytical brief — summary, simplification, critique, alternatives, and learning path — all in one formatted document.

## How it works

1. Provide a single URL
2. The agent retrieves the content (or requests text if the page is inaccessible)
3. A Markdown brief is generated with **9 labeled sections**:
   - Context, Summary, Simplify, Remove Fluff, Alternatives, Challenge, Practical Examples, Actionable Steps, Skills Needed

## Output Format

Each section follows a strict contract defined in `SKILL.md`:

- **Citations:** Inline Markdown links to original and external sources
- **Tone:** Technical for Summary, plain English for Simplify, concise bullets for Remove Fluff
- **Length:** Bounded per section (e.g., Summary ≤100 words)

## Usage

```text
skills/preread-analysis/SKILL.md
```

The agent reads `SKILL.md` and executes the workflow end-to-end. No additional setup required.

## License

MIT — see [LICENSE](LICENSE)
