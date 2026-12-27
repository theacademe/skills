# Progressive Collaborative Visual Testing

A methodology for testing visual applications where automated tests
produce false positives. Combines automated HTTP/DOM tests with human
visual validation using binary yes/no questions and structured grilling.

Although proven on desktop webview apps, this skill applies to any
visual application where an agent cannot reliably verify rendering,
stuck states, or runtime behavior through code alone: game engines,
mobile web views, AR/VR, embedded displays, and similar environments.

## The Problem

Automated tests pass while the application is broken for users. This
happens because:

- **Test runner browser ≠ target environment rendering** (NeutralinoJS,
  Electron, Tauri, game engines)
- **HTTP 200 ≠ working app** - the server responds but JavaScript fails
  silently
- **Mocked environments mask real failures** - tests use fake
  dependencies
- **Code cannot see visual states** - infinite spinners, frozen UI,
  animation failures

## The Solution

Build incrementally. Validate visually at each step. Combine automated
tests with human confirmation.

```text
Window → Core UI → Interactivity → Framework → Data → Features
   ↓        ↓           ↓            ↓        ↓        ↓
 yes/no   yes/no     yes/no      yes/no   yes/no   yes/no
```

Each step requires human visual confirmation before proceeding. If
something breaks, diagnose with structured grilling before continuing.

## When to use

- Automated tests pass but users report the app is broken
- The test runner's browser renders differently than the target environment
- The app has visual states (spinners, animations, layouts) that
  code-only tests miss
- Testing a desktop webview app (NeutralinoJS, Tauri, Electron)
- Testing a game engine or graphical application (Unity, Unreal, Godot)
- The agent cannot determine pass/fail from HTTP status or DOM alone

## When NOT to use

- Pure backend/API testing with no visual component
- Static site generation where HTML equals rendered output
- Environments where the test runner and the target renderer are identical

## Prerequisites

- A visual application to test (desktop webview, game engine, mobile view)
- A human who can provide binary yes/no visual validation
- Automated testing tools for HTTP/DOM checks (the human supplements these)

## Key Concepts

### Progressive Testing

Build the smallest possible version of each feature, get visual
confirmation, then add the next feature. Never build multiple features
before validating.

### Collaborative Testing

The agent handles code, automation, and structure. The human handles
visual validation, stuck states, and rendering verification. Both are
essential.

### Structured Grilling

Before each major step, ask 2 to 3 questions to surface hidden
assumptions:

- ❓ Is this a visual application where rendering differs from standard
  browser testing?
- ❓ Are there known test runner quirks for this environment?
- ❓ What does 'working' look like visually?

## Grilling integration

Grilling feeds into both the **workflow** and the **validation loop**:

1. Before starting a new step, ask questions to confirm the environment is ready.
2. After each incremental change, ask yes/no questions to validate.
3. When a question fails, drill into what broke using targeted questions.

This creates a feedback loop that catches issues before they compound and
prevents agents from guessing at visual correctness.

### Binary Yes/No Questions

Every validation question must be answerable with yes or no. This
creates an exhaustive directed progression - no ambiguity, no missed
steps.

## Who This Is For

| Role | Benefit |
| | --- |
| **AI Agents** | Prevent false positives, know when to ask for
human validation |
| **Developers** | Catch bugs automated tests miss, build with confidence |
| **QA Engineers** | Complement automated suites with visual validation |
| **Technical Leads** | Ensure shipped apps actually work for users |

## Applicable Environments

**Desktop webview apps:**

- NeutralinoJS
- Electron
- Tauri
- WebView2 (Windows)
- WKWebView (macOS/iOS)

**Game engines:**

- Unity
- Unreal Engine
- Godot

**Other visual applications:**

- Any environment where the agent cannot reliably test rendering
  through code alone
- Mobile apps with web views
- AR/VR applications
- Embedded systems with graphical displays

## Quick Start

```powershell
# 1. Install the skill
npx skills init progressive-collaborative-visual-testing

# 2. Read SKILL.md for agent instructions
# 3. Start with pre-flight grilling
```

## Installation

```bash
# Using skills CLI
npx skills@latest add progressive-collaborative-visual-testing

# Or copy SKILL.md to your skills directory
cp progressive-collaborative-visual-testing/SKILL.md ~/.claude/skills/
```

## Comparison with Other Approaches

| Approach | Catches visual bugs | Catches stuck | Prevents false positives |
| | --- | --- | --- |
| Automated-only testing | ❌ | ❌ | ❌ |
| Manual testing only | ✅ | ✅ | ✅ (slow) |
| Progressive collaborative | ✅ | ✅ | ✅ (fast) |

## Philosophy

> "Always take small, deliberate steps. The rate of feedback is your
> speed limit."

Progressive collaborative testing applies this principle to testing:
small increments, immediate visual feedback, no assumptions left
unvalidated.

## License

MIT
