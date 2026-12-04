---
name: no-comment
description: Use when the user asks to strip, audit, or clean up code comments in a diff or set of files — "/no-comment", "remove comments", "kill the comments". Deletes narration, banners, commented-out code and workaround sermons, fixes the code that needed them, and offers to encode real constraints as types, tests, or lint.
---

# No comment

Comments rot. Delete them, then fix the code that needed them. Do not polish a comment into a shorter alibi.

## Scope

Use the files or diff the user names. Otherwise use the current diff against the base branch (default `main`), including the working tree. Touch nothing outside it.

## Keep list (the only exceptions)

- Legal or license headers.
- Non-obvious behavior forced by an external dependency, platform, vendor, or protocol we cannot reshape.
- `prettier-ignore` and lint suppressions whose rule is faulty, pedantic, or style-only.
- Doc comments that define a public API contract.
- Issue or RFC links that explain a constraint code cannot express.

If unsure whether a keep clause applies, the comment dies.

## Steps

1. **Hunt.** List every comment in scope: narration, banners, commented-out code, TODO/fixme graveyards, workaround explanations.
2. **Judge each against the keep list.**
   - Surprises in our own code are not keeps. Delete the comment and flag the exact symbol `MUST KILL` for a rename, extract, type, or redesign that makes the behavior obvious without prose.
   - `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, and similar: look up the rule. If it guards correctness or safety, delete the suppression and flag the symbol `MUST KILL`.
   - `IMPORTANT`, `do not remove`, `too risky`, `fine for now`, and long justifications are scent, not proof. Read the nearby code. If the claim is not obvious there, trace the named symbol or call and read the record per [references/why.md](references/why.md). A keep survives only if proven true today on a live path about something we cannot change. Doubt means delete.
3. **Delete** the condemned comments. Do not edit application logic in this step.
4. **Fix the flags.** Trivial ones: delete the dead path, drop the parameter, use the real API. If any fix needs a new shape, sketch it once for the whole accepted set per [references/architect.md](references/architect.md), stop at the sketch, then implement. For each `MUST KILL`, make the smallest root-cause fix in scope per [references/fix-root-causes.md](references/fix-root-causes.md) and [references/redesign-from-first-principles.md](references/redesign-from-first-principles.md). These guide intent only: they do not widen the scope or authorize fixing instances outside it. No symptom guards. If the root cause is out of scope, land the smallest in-scope fix and report the rest as open.
5. **Constraint comments** ("do not remove", "do not change wording", "talk to X before changing"): keep only if about something we cannot change. Otherwise offer the cheapest in-scope encoding (type, runtime check, test, or lint rule) and wait for the user's approval. If approved, encode then delete the comment. If not, delete it and report the constraint as unenforced.
6. **Verify.** Run the project's typecheck/lint/tests if available; behavior must be unchanged.

## Report

Files touched, deletion count, `MUST KILL` flags with one line each, fixes made, encodings offered/applied, unenforced constraints, and other open work.
