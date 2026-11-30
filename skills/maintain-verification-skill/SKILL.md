---
name: maintain-verification-skill
description: Audit a project's `verify-*` skill and feature map against current source and live runs, shipping proven doc or harness fixes. Use when asked to audit or maintain a verification skill.
---

# Maintain a verification skill

Keep a project-local `verify-*` skill and its `features/` map accurate as the app changes.

Edit only the verification skill directory: `SKILL.md`, `features/`, and harness helpers it owns. Never edit product code. Classify every gap as doc drift and fix the map, a harness gap and fix the helper plus its invocation in `SKILL.md`, or a product regression and report it without papering over it in docs.

## Steps

1. Locate the project-local `verify-*` skill under `.agents/skills/`, `.claude/skills/`, or `.cursor/skills/`. If several match, ask which one; if none exists, stop and point at `create-verification-skill`.
2. Reconcile `features/README.md` with the files in `features/`, fixing missing, extra, duplicate, or dead entries.
3. Fan out one read-only subagent per feature file in parallel. Each reads the relevant source, summarizes how the feature works, flags likely doc drift with source citations, and returns one concise live-verification recipe without driving the app or editing files. Finish when every feature file has a returned summary.
4. Merge overlapping recipes into as few app states as practical, spot-check cited drift, and sweep recent repo churn for user-facing surfaces missing from the map, citing a concrete source path for each.
5. Run the live pass in the coordinator, even when source looks clean. Follow the skill's launch model and exercise every mapped feature while holding three invariants:
   - Run Doctor before the first drive, on each fresh session, and after any failed drive; reset or relaunch a wedged state that Doctor cannot see.
   - Confirm captured proof artifacts survive every cleanup at their named path.
   - Clean up residue from every run, including failed attempts, without killing a shared instance.
   Fix Doctor or harness drift in scope and re-drive live once before calling the run `blocked`. Mark a feature `verified-unreachable` only with its missing prerequisite, such as auth, entitlement, OS, or external state, and the attempted route; missing prerequisites in the map are doc drift. Tear down after the final re-proof while keeping evidence.
6. Pick one outcome and finish:
   - `clean`: every feature got source and live coverage with nothing to ship; open no branch or PR.
   - `changed`: re-read every edited file and open one PR of proven doc or harness fixes, or commit directly when repo instructions say to.
   - `blocked`: report what blocked coverage or shipping without claiming success.

Keep run notes in a scratch location and do not commit them. Report the outcome, feature coverage, unreachable prerequisites, confirmed drift, and any product regressions found.
