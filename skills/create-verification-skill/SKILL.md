---
name: create-verification-skill
description: Create a project-local `verify-<app>` skill and feature map that drive a real app and prove user-facing behavior. Use when asked to create a verification skill for a repo.
---

# Create a verification skill

Generate a project-local `verify-<app>` skill and `features/` map so any future agent can launch the app, drive user-facing flows, capture proof, and clean up cold.

## 1. Inspect the repo

Answer each item from code, scripts, and docs; ask the user only what you cannot observe:

- Surface. Identify what a user touches, such as a web UI, CLI, TUI, API, desktop app, mobile app, or library. Pick the primary surface and note the rest.
- Launch. Find the repo's documented dev or build command, ports, env vars, seed data, and auth. Fix or report a broken checkout before writing the skill. Mark any temporary missing-asset scaffold clearly and delete it in cleanup.
- Drive. Prefer existing harnesses first, such as Playwright, Cypress, expect or PTY, curl, or a debug port. Otherwise pick browser or CDP for web, an isolated PTY or tmux session for CLI or TUI, or HTTP for services.
- Observe. Name the artifacts that prove behavior, such as screenshots, ARIA snapshots, terminal transcripts, responses, logs, exit codes, or database and file state.
- Isolate. Check whether two runs can coexist with separate ports and disposable data dirs. If not, make the skill refuse to double-drive a shared instance.

Finish when every item above has a repo-grounded answer.

## 2. Write the skill

Use the repo's existing project-local skills root, or `.agents/skills/` when none exists. Write `verify-<app>/SKILL.md` with YAML frontmatter (`name: verify-<app>` and a `description` naming the app, surface, and when to reach for it) and these sections grounded in real repo commands and handles:

- Launch. Give the exact command to start an isolated instance from an empty data dir, including migrations and seed data, the readiness check proving the app is usable rather than only listening, and teardown. For short-lived CLIs or TUIs, build once and run each drive in its own PTY or tmux session.
- Doctor. Give one read-only check proving the instance is worth driving, covering the running process, build or commit, owned port, and valid auth or data source.
- Drive. Give concrete commands and stable handles, such as ARIA roles and accessible names, data attributes, route paths, and CLI flags, rather than CSS selectors, coordinates, or tab order.
- Evidence. Name where proof artifacts live and enforce this proof bar: exercise the real user path rather than internal setters or test-only endpoints, capture the action and resulting state, verify side effects alongside visible output, and mock only where a production boundary isolates an external system. For a dry-run or test mode, observe what it skips instead of trusting its name.
- Cleanup. Kill only PIDs this run started, never by process name. Remove scratch instances and temporary state while leaving proof artifacts intact at their named path.
- Helpers. Make every shipped script executable and show its exact invocation in `SKILL.md`.

Finish when `SKILL.md` fills every section above with real commands and handles and leaves no placeholders.

## 3. Seed the feature map

Create `verify-<app>/features/README.md` with baseline preconditions, driving conventions, proof and skip rules, and an index of feature files. Add one file per primary user-facing feature, 3 to 5 to start. Give each feature file a one-paragraph user-facing summary and four H2 sections in order: `Sub-features`, `How to get to it (user POV)`, `Driving it with <harness>`, and `Gotchas`. Keep implementation details out; name only user entry points, preconditions, literal commands, and observable results. When seed data lacks a precondition, fail the journey and record the cause in `Gotchas`; never weaken the journey to pass.

Finish when `features/README.md` indexes every created feature file and each file follows the four-section contract.

## 4. Prove the skill

Execute the generated skill once end to end: Launch, Doctor, drive one mapped feature, capture Evidence, and run Cleanup, including after failed attempts. Confirm the proof artifacts still exist after Cleanup. Fix what fails before finishing. If you proved the skill in a stand-in environment rather than the real target, list every setup step the stand-in did that the target will not.

Finish when one full end-to-end run passes with surviving evidence, then point the user at `maintain-verification-skill` for ongoing upkeep.
