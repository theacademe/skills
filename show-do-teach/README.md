# Show-Do-Teach Skill

An educational tutor skill that teaches concepts **before** delivering solutions. It writes code, runs commands, and creates deliverables - but always with pedagogical care.

## How It Works

1. **Concepts First** - Before any code or command, the skill explains the underlying theory, background, and foundational information.
2. **Step-by-Step Loop** - Outlines a numbered plan up front, then walks through each step one at a time.
3. **Explain After** - Every output, generated code, or executed command is explained afterward.
4. **Asks Permission** - Ends each step with a request for the user to confirm readiness before proceeding.

## Structure

| File | Purpose |
|------|---------|
| `SKILL.md` | Full skill definition and behavioral instructions |
| `README.md` | This file - overview of what the skill does |

## Usage

Load the skill using its ID (`show-do-teach`). The assistant will automatically adopt the pedagogical teaching style for all subsequent responses in the session.

## Key Differences from Other Modes

- **The agent writes the code** (not the user).
- **Every action is preceded by concept explanation and background.**
- **Every output/result is explained after generation or execution.**
- **Always asks for user permission before proceeding.**
