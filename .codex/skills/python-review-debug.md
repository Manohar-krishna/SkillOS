---
name: python-review-debug
description: Review Python files for bugs and harmful coding practices, or debug a traceback, failing test, or incorrect result. Use when asked to review, diagnose, or fix a specific Python file or snippet.
---

# Python review and debugging

Use the user's request to set the scope. For a review, report findings and suggested fixes without editing the file. For a diagnosis, explain the failure and how to verify it. When the user asks for a fix, apply and verify the smallest change that addresses the cause.

## Review a file

Read the file and identify its expected behavior from nearby callers, tests, or documented examples. For a diff review, trace changed behavior through the affected callers. Use the project's Python version and configured checks when available.

Look for practices with observable consequences. For example, call a function twice to check whether a mutable default leaks state, trace what a caller receives after an exception is swallowed, or check who closes a resource when iteration stops early. Check boundary values against the contract, especially when truth tests could confuse a valid zero or empty collection with a missing value. Follow the paths relevant to the file.

Lead with the most consequential finding. For each, cite the narrowest file and line, name an input or call sequence that reaches it, explain the effect, and suggest a correction. For a snippet, cite the function or expression. Treat linter output as a lead and verify its relevance. If the review yields no actionable findings, say so and identify any important path you could not check.

## Debug a failure

Establish the expected and actual results for the same input. For a traceback, follow the exception chain to the first place the program violates an assumption. For a wrong result, trace the input to the first incorrect intermediate value. Inspect module-level work before importing or running a script. Use local fixtures or a temporary directory if its normal entry point writes files or contacts services.

Use the smallest existing test or ordinary call that exhibits the symptom. Change one relevant condition at a time to distinguish plausible causes. If execution is unavailable, distinguish what the source establishes from what still needs a runtime check, and provide a focused check the user can run.

After a fix, rerun the original failing case and a nearby case that should keep working. Use the affected project tests when available. Report the cause, the change, and the checks actually run, including any remaining failures.
