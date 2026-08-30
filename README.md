# skills

A personal collection of AI agent skills, both executable and structured prompt templates, designed for reusable, high-quality task execution.

## What is a skill?

A **skill** is a self-contained prompt package (`SKILL.md`) that teaches an agent how to perform a specific type of work with a consistent output format. Skills are loaded at runtime and executed as specialized workflows.

## Available skills

### preread-analysis

Turns any single URL into a multi-angle, heavily-cited analytical brief — summary, simplification, critique, alternatives, and learning path — all in one formatted document.

**Input:** A URL
**Output:** Markdown document with 9 labeled sections (Context, Summary, Simplify, Remove Fluff, Alternatives, Challenge, Practical Examples, Actionable Steps, Skills Needed)

[View skill →](preread-analysis/SKILL.md)

## Usage

Load a skill by referencing its `SKILL.md` file path. The agent reads the instructions and executes the workflow.

```text
skills/preread-analysis/SKILL.md
```

## Adding new skills

1. Create a new directory under `skills/`
2. Add a `SKILL.md` with the prompt template and output contract
3. Add a `README.md` with a short description
4. Add a `LICENSE` file
5. Update this README with the new skill entry

## License

MIT — see each skill folder for its own license file.
