---
name: apply-fixes
description: Verify findings from /audit-diff against codebase context, skip false positives, and apply valid fixes.
disable-model-invocation: true
argument-hint: "[optional: specific item numbers to fix or skip, e.g. 'skip NITs and IMPORTANT #2']"
---

# Triage and Apply Review Fixes

Review the latest audit report in this conversation alongside our coding history.

## User Scope Override

$ARGUMENTS

## Workflow

1. **Triage Before Editing:** For each CRITICAL and IMPORTANT finding (unless excluded above), verify against the actual files and our task goal:
   - **VALID:** Real bug, security gap, missing wiring, or spec regression.
   - **FALSE POSITIVE / INTENTIONAL:** Misread context, intentional tradeoff, or unnecessary defensive bloat.
   - Skip all NITs unless explicitly requested in `$ARGUMENTS`.
2. **State Triage Plan Briefly:** List one line per finding (`[FIX]` vs `[SKIP - reason]`).
3. **Apply Minimal Edits:** Fix only the `[FIX]` items without refactoring unrelated code.
4. **Verify:** Run the relevant typecheck, lint, or test command for the touched files and report the result.
