---
name: progressive-collaborative-visual-testing
description: >
  Use when automated tests pass but the application is broken for
  users, or when an agent cannot reliably verify visual rendering,
  stuck states, or runtime behavior through code alone. Progressive
  collaborative testing for desktop webview apps (NeutralinoJS, Tauri,
  Electron), game engines (Unity, Unreal, Godot), and any visual
  application where automated testing tools produce false positives.
  Build incrementally, validate visually at each step, and combine
  automated tests with human confirmation using binary yes/no questions
  and structured grilling.
author: "theacademe"
version: "1.0.0"
license: "MIT"
metadata:
  tags: [testing, visualization, quality-assurance, automation, hybrid-validation]
---

# Progressive Collaborative Visual Testing

Build and test visual applications incrementally with human validation
at each step. Prevent false positives by combining automated tests with
structured grilling and binary yes/no questions.

Although proven on desktop webview apps, this skill applies to any
visual application where an agent cannot reliably verify rendering,
stuck states, or runtime behavior through code alone: game engines,
mobile web views, AR/VR, embedded displays, and similar environments.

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

- A human available to provide visual confirmation
- The application can be launched and observed
- Basic automated tests exist (HTTP, DOM structure) or can be written

## Workflow

### 1. Define the target state

Before writing any code, know the final feature set. You cannot build
incrementally if you do not know the destination.

With the user, define:

- What does the final application look like?
- What are the core features that must work?
- What is the minimum viable version of each feature?

This becomes your step plan. The 6-step template below adapts to this
target state.

### 2. Pre-flight grilling

Before writing code, ask the user 2-3 questions to validate the testing
approach:

❓ **Is this a visual/graphical application where rendering differs
from standard browser testing?**

➡️ If yes, use progressive collaborative testing. If no, standard
automated testing may suffice.

❓ **Are there known rendering differences between the test runner's
browser and the target environment?**

➡️ If yes, plan for human visual validation at each step.

❓ **What does 'working' look like visually?** Get the user to describe
the expected state.

➡️ Document the visual criteria for each step.

### 3. Plan progressive steps

Map the final feature set to a sequence of minimal increments. Each
increment must be independently testable with a single binary yes/no
question.

Template:

| Step | Build | Validate with user |
| | --- | --- |
| 1 | Minimal app/window opens | "Do you see a window?" |
| 2 | Core UI renders | "Do you see [expected content]?" |
| 3 | Interactivity works | "Do you see [result]?" |
| 4 | Framework/engine loads | "Do you see [UI]?" |
| 5 | External data loads | "Do you see [data]?" |
| 6 | Features increment | "Does [feature] work?" |

Adapt this template to the target state. A game engine might replace
"Framework/engine loads" with "Physics/collision enabled." A mobile app
might replace "External data loads" with "Local storage persists."

### 4. Execute incrementally

For each step:

1. Implement the minimal change
2. Launch the app
3. Ask ONE binary yes/no question
4. If yes, proceed to next step
5. If no, diagnose before continuing

Do not skip steps. Do not implement multiple features before validating
the current one.

### 5. Diagnose failures with grilling

When the user reports "no" or the app fails:

❓ **Did this step work before?** (Distinguishes regression from
initial failure)

❓ **Does it work in your actual browser/environment?** (Distinguishes
test runner quirk from real bug)

❓ **Are there console errors?** (Check DevTools in the app window)

❓ **Is the server/API responding?** (HTTP 200 check)

Based on answers:

- Test runner/environment quirk → adjust tests, proceed
- Real bug → fix code, re-validate
- Missing prerequisite → return to earlier step

### 6. Automated tests (what they're good at)

Write automated tests for:

- HTTP status codes (200, 404, 500)
- HTML structure (elements exist, correct nesting)
- Static file serving (JS, CSS, assets load)
- API reachability (endpoints respond)
- Console errors (capture via test runner's console API)

Do NOT rely on automated tests for:

- Visual rendering (colors, layout, fonts)
- Stuck states (infinite spinners, frozen UI)
- Runtime behavior that differs between test runner and target
- Animation completion

### 7. Human validation (what automated tests miss)

Ask the user to verify:

- "Do you see [specific visual element]?"
- "Does the spinner disappear?"
- "Does clicking X do Y?"
- "Is the layout correct?"

Always ask for visual confirmation when:

- Automated tests fail with no obvious code cause
- The app uses a renderer different from the test runner's browser
- Console warnings appear (tracking prevention, security notices)
- The app depends on external APIs or CDN resources

## Red flags: when automated tests lie

| Symptom | Likely cause | Action |
| | --- | --- |
| Tests pass, app shows "Loading..." forever | Async stuck, test timeout missed | Ask user for visual confirmation |
| Tests pass, blank screen | Framework not mounting | Ask user what they see |
| Tests pass, console warnings | CDN/tracking prevention | Verify despite warnings |
| Tests fail, user says it works | Test runner quirk | Accept as environment quirk |
| Tests fail, app also fails for user | Real bug | Fix code |

## Common false positives and detection

### False positive: mocked environments pass while real app fails

- Cause: Tests use fake/mocked dependencies
- Detection: Test against the real app environment, not mocks

### False positive: HTTP 200 but no rendered content

- Cause: Server responds but JavaScript fails silently
- Detection: Verify with user that content is visible, not just served

### False positive: DOM elements exist but UI is broken

- Cause: Elements render but CSS/framework fails to apply styles
- Detection: Ask user "Do you see [styled element]?" not just
  "Does element exist?"

### False positive: Test runner passes, user environment fails

- Cause: Test runner browser ≠ target environment
- Detection: Always ask for user environment verification on test
  runner failures

## Grilling integration

This skill uses structured grilling at three points:

1. **Pre-flight** - Validate whether progressive testing is needed
2. **Step validation** - Confirm each increment before proceeding
3. **Failure diagnosis** - Determine root cause when things break

Format questions as:

```text
❓ **Q1** - **<title>**: <body, multiple paragraphs, choices>

➡️ <recommended answer>
```

Wait for all answers before proceeding. Never answer your own questions.

## Example session (desktop webview)

**Context:** A NeutralinoJS desktop webview app where the test runner's
Chromium rendered differently than the webview.

**Pre-flight:**
❓ Is this a desktop webview app? ➡️ Yes (NeutralinoJS)
❓ Are there known test runner quirks? ➡️ Yes, Chromium ≠ webview
rendering

**Step 1 - Window:**
"Do you see a window with title 'StockPulse'?" → yes

**Step 2 - Core UI:**
"Do you see content 'App loaded successfully'?" → yes

**Step 3 - Interactivity:**
"Do you see a stock list with symbol AAPL?" → yes

**Step 4 - Framework:**
"Do you see reactive UI elements updating?" → yes

**Step 5 - Data:**
"Do you see 133 stocks loaded?" → yes (slow, but works)

**Step 6 - Features:**
"Does clicking + add to watchlist?" → yes

**Failure:**
User reports "Loading..." forever
❓ Does it work in your actual browser? ➡️ No, real bug
❓ Console errors? ➡️ Tracking prevention for CDN Vue
Fix: Use local Vue file
Re-validate: "Do you see stocks loading?" → yes

## Example session (game engine)

**Context:** Testing a Unity 2D game where the test runner cannot access
the game viewport.

**Pre-flight:**
❓ Is this a graphical application where automated tests cannot see the
rendered output? ➡️ Yes (Unity game viewport)
❓ Can the test runner interact with the game directly? ➡️ No, it runs
in a separate process

**Step 1 - Window:**
"Does the Unity editor open without errors?" → yes

**Step 2 - Core UI:**
"Does the main menu scene appear with the 'Start' button visible?" →
yes

**Step 3 - Interactivity:**
"Press WASD - does the player character move?" → yes

**Step 4 - Framework:**
"Does the scene load correctly with physics enabled?" → yes

**Step 5 - Data:**
"Does the health bar update when taking damage?" → yes

**Step 6 - Features:**
"Does collecting a coin increase the score?" → yes

**Failure:**
User reports "Player falls through floor"
❓ Did this work before? ➡️ Yes, regression
❓ Console errors? ➡️ NullReferenceException in Physics script
Fix: Corrected layer mask assignment
Re-validate: "Does the player stand on the floor?" → yes

## Output format

After each step, report:

| Step | Status | Notes |
| | --- | --- |
| 1. Window | ✅ / ❌ | User confirmed / Needs fix |
| 2. Core UI | ✅ / ❌ | ... |
| 3. Interactivity | ✅ / ❌ | ... |

When all steps complete, summarize:

- What was built
- What was validated
- Any known limitations
- Next steps
