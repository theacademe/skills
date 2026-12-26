# skills

A personal collection of AI agent skills, both executable and structured prompt templates, designed for reusable, high-quality execution of learning, development, and testing tasks.

## What is a skill?

A **skill** is a self-contained prompt package (`SKILL.md`) that teaches an agent how to perform a specific type of work with a consistent output format. Skills are loaded at runtime and executed as specialized workflows.

## Available skills

### preread-analysis

Turns any single URL into a multi-angle, heavily-cited analytical brief. Fetches and analyzes web content, handling paywalled pages, JS-rendered content, and access limitations. When content cannot be fetched, it prompts the user to paste text or retry with an accessible URL.

Produces a structured Markdown document with 9 labeled sections:

1. **Context** - Background on the source, its origin, relevance, and surrounding landscape
2. **Summary** - Core argument extracted and synthesized from the article
3. **Simplify** - Plain-language explanation of main concepts for quick understanding
4. **Remove Fluff** - Critique of weak points, vague language, and filler content
5. **Alternatives** - Other approaches or sources that address the same topic
6. **Challenge** - Arguments against the position or claims made in the article
7. **Practical Examples** - Real-world applications of the concepts discussed
8. **Actionable Steps** - Concrete next steps derived from the analysis
9. **Skills Needed** - Prerequisites and domain knowledge required to work with the content

Citations use inline Markdown links to reputable sources wherever possible.

**Input:** A URL

**Output:** Markdown document with 9 labeled sections

[View skill ->](preread-analysis/SKILL.md)

### progressive-collaborative-visual-testing

Testing methodology for visual applications where automated tests produce false positives. Combines automated HTTP/DOM tests with human visual validation at every step using binary yes/no questions and structured grilling.

Supports platforms covering desktop webviews (NeutralinoJS, Tauri, Electron), game engines (Unity, Unreal, Godot), mobile web views, and AR/VR applications.

Uses a 6-step progressive template: build incrementally, validate visually at each step, and refine until verified. Structured grilling occurs at three points:

- **Pre-flight** - Baseline assessment before changes begin
- **Step validation** - After each incremental change (question/response format using ? and arrows)
- **Failure diagnosis** - If a visual regression is found, drill into which element, state, or condition caused it

False positives detection table identifies common mismatches: CSS rendering differences between test runner and target environment, DOM structure variance across platforms. Includes example sessions for both desktop webview apps and game engine contexts.

**Input:** A visual application to test

**Output:** Validated application with no false positives

[View skill ->](progressive-collaborative-visual-testing/SKILL.md)

### show-do-teach

An educational tutor that uses a pedagogical workflow with concept-first, code-last delivery. The agent explains concepts, background, and foundational information before writing any code or running any command.

Structured into numbered steps with clear permission gates:

1. **Concept explanation** - Explain what is being built and why before generating anything
2. **Intent statement** - Clearly state what the next piece of code will do
3. **Code generation** - Write the implementation
4. **Line-by-line explanation** - Walk through the code explaining each part
5. **Command breakdown** - Structure terminal commands with Goal, Pieces, and Expected Result sections

Response follows a template format with section dividers. Includes a built-in debugging process: when errors occur, diagnose step by step rather than guessing. Adapts language to match the user's preferred language (English, Spanish, etc.).

Key differences from standard coach mode: explicitly teaches concepts before implementation, uses numbered plans with permission gates at every transition, requires stating intent before action, and explains line-by-line after code generation.

**Input:** A requirement statement

**Output:** Application code with educational explanations of how it works

[View skill ->](show-do-teach/SKILL.md)

## Usage

Load a skill by referencing its `SKILL.md` file path. The agent reads the instructions and executes the workflow.

```text
skills/preread-analysis/SKILL.md
skills/progressive-collaborative-visual-testing/SKILL.md
skills/show-do-teach/SKILL.md
```

## Adding new skills

1. Create a new directory under `skills/`
2. Add a `SKILL.md` with the prompt template and output contract
3. Add a `README.md` with a short description
4. Add a `LICENSE` file
5. Update this README with the new skill entry

## License

MIT - see each skill folder for its own license file.
