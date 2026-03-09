# AGENT.md

## Purpose
This repository hosts a static GitHub Pages site for **Ezy AI易經卜卦**.
Agents working here must prioritize stability, minimal diffs, and safe production behavior.

## Repo Map
- `index.html`: Main page, analytics scripts, chatbot iframe, Ko-fi widget.
- `css/index.css`: All page styles and layout behavior.
- `README.md`: Project title.

## Stack And Runtime Constraints
- Plain HTML + CSS only.
- No build step, no package manager, no framework.
- Site is expected to run by directly opening `index.html` and on GitHub Pages.

## Integration Inventory (Treat As Production Config)
Do not modify these unless the task explicitly requires it:
- Google Analytics tag ID
- Hotjar site ID/version
- Ko-fi widget account ID
- Chatbot iframe URL and permissions

## Required Working Agreement
1. Make the smallest possible change that solves the requested task.
2. Do not introduce new dependencies, CDNs, or external scripts without explicit approval in the task.
3. Do not rename/move files unless requested.
4. Preserve backward compatibility of existing behavior and layout.
5. Keep code readable; prefer straightforward HTML/CSS over abstractions.
6. If requirements are ambiguous, choose the safest non-breaking interpretation.

## Editing Standards
- Use semantic HTML where applicable.
- Keep CSS grouped by section and avoid duplicate/conflicting rules.
- Avoid inline styles unless there is a strong reason.
- Avoid hardcoded values that reduce responsiveness.
- Keep comments short and only for non-obvious logic.

## Mandatory Validation Before Finishing
Run this checklist on every change:
1. Open `index.html` and verify no visible console errors.
2. Verify iframe loads and remains the primary content area.
3. Verify Ko-fi widget renders below iframe.
4. Verify desktop layout at common widths (>= 1280px).
5. Verify mobile layout at narrow width (~375px).
6. Verify no accidental changes to production IDs/URLs unless required.

## Change Control
- Keep diffs focused; avoid opportunistic refactors.
- If you touch both `index.html` and `css/index.css`, explain why both were needed.
- If a risky edit is necessary, document risk and rollback path in handoff notes.

## Commit Requirements (When Committing)
Follow Conventional Commits:
- `feat: ...`
- `fix: ...`
- `refactor: ...`
- `test: ...`
- `chore: ...`

Rules:
- Subject line under 72 chars.
- Imperative mood.
- One logical change per commit.

## PR / Handoff Requirements
Include:
1. What changed (concise).
2. Why it changed.
3. Validation performed (from checklist).
4. Any known limitations or follow-up items.

## Explicit Non-Goals (Unless Requested)
- Migrating to SPA/framework architecture.
- Replacing analytics/monitoring vendors.
- Multi-page refactor.
- Styling overhauls unrelated to the task.
