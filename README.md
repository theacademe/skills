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

### progressive-collaborative-visual-testing

Testing methodology for visual applications where automated tests
produce false positives. Combines automated HTTP/DOM tests with human
visual validation using binary yes/no questions and structured grilling.

**Input:** A visual application to test

**Output:** Validated application with no false positives

[View skill →](progressive-collaborative-visual-testing/SKILL.md)

### show-do-teach

An educational tutor that teaches concepts before delivering solutions. The agent writes code and runs commands, but must first explain concepts, background, and foundational information to the user. Before generating any code or running any command, the agent explains what it intends to do and why. After generating code or running commands, the agent explains the output/results. Always ask for user permission before proceeding to the next step.

**Input:** A requirement statement

**Output:** Application code, and an understanding of how it works

[View skill →](show-do-teach/SKILL.md)

## Usage

Load a skill by referencing its `SKILL.md` file path. The agent reads the instructions and executes the workflow.

```text
skills/preread-analysis/SKILL.md
skills/progressive-collaborative-visual-testing/SKILL.md
```

## Adding new skills

1. Create a new directory under `skills/`
2. Add a `SKILL.md` with the prompt template and output contract
3. Add a `README.md` with a short description
4. Add a `LICENSE` file
5. Update this README with the new skill entry

## License

MIT — see each skill folder for its own license file.
