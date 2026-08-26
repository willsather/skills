---
name: code
description: Apply Will Sather's coding and Git preferences when creating, editing, reviewing, scaffolding, or rebasing code. Use for implementation work, refactors, project setup, code review, file naming, comments, technology choices, active rebase conflicts, and incorporating main into a feature branch.
---

# Code Style

Apply these preferences by default. Follow explicit user requirements and established repository conventions when they conflict with this skill.

## Comments

- Write comments in lowercase.
- Avoid comments when the code can communicate the intent clearly.
- Add a comment only when explaining an exception, constraint, workaround, or non-obvious reason.
- Explain why the exception exists rather than narrating what the code does.
- Preserve required directives and generated syntax exactly, including values such as `TODO`, `FIXME`, `eslint-disable`, `@ts-expect-error`, shebangs, and license notices.

```ts
// slack retries this response, so keep the operation idempotent
await handleEvent(event)
```

Do not add comments like:

```ts
// get the user
const user = await getUser(id)
```

## File Names

- Use lowercase kebab-case for file and directory names.
- Prefer short, concrete names.
- Use a simple domain or responsibility name when it remains clear, such as `utils.ts`, `slack.ts`, `auth.ts`, or `config.ts`.
- Do not encode avoidable implementation details in a name.
- Follow framework-mandated names exactly, including `page.tsx`, `layout.tsx`, `route.ts`, and configuration files.
- Avoid renaming existing files solely for style unless the task includes cleanup or the current name causes confusion.

## Default Stack

When starting a project or choosing an otherwise unspecified implementation:

1. Use TypeScript with strict type checking.
2. Use pnpm for package management and scripts.
3. Use Next.js for a web application.
4. Prefer the Next.js App Router and server-first patterns for new work.
5. Bootstrap new Next.js or Turborepo projects with `pnpm create ws-starter@latest` rather than starting from a generic framework template.

When using `ws-starter`, inspect and follow its prompts or generated structure instead of recreating setup it already provides.

Choose another tool when the user directs it, the repository already establishes another stack, or a materially simpler or better technical fit exists. State the reason briefly when making that exception.

## Implementation Approach

- Inspect and follow the existing repository before introducing a new pattern.
- Prefer simple, direct code over abstraction added for hypothetical reuse.
- Keep files focused, but do not split code merely to make files smaller.
- Reuse existing utilities and dependencies before adding new ones.
- Preserve local formatting, testing, and architectural conventions unless asked to change them.
- Make the smallest coherent change that solves the task.
- Verify changed behavior with the most focused relevant check.

## Git Workflow

- Prefer a linear history: rebase rather than create merge commits.
- Prefer amending the current local commit when refining the same logical changeset instead of stacking correction commits.
- Do not amend a pushed or shared commit, force-push, or rewrite published history without explicit user approval.
- Before rebasing, fetch the latest remote state and inspect the status, branch relationship, commits, and working tree.
- Preserve uncommitted work before rebasing; do not reset, discard, or overwrite it.
- Treat both branches as required input. Never resolve a conflict by blindly choosing `ours` or `theirs`, and never drop a commit merely because its patch conflicts or appears duplicated.
- Resolve conflicts by understanding both intentions and combining them into one coherent, working changeset.
- When the same behavior changed on both branches, retain every compatible requirement and deliberately reconcile incompatible behavior rather than silently favoring one side.
- After rebasing, compare the result with both pre-rebase branch tips or ranges, inspect the resulting diff and commit list, and verify that no intended change disappeared.
- Run focused tests or checks for the combined result before considering the rebase complete.
- If intent is unclear or preserving both changes requires a product decision, stop and ask rather than guessing.

### Commit Messages

Every commit created or amended must use exactly this subject format:

```text
feat|chore|fix|docs|ci(scope): brief lowercase description
```

- Use only `feat`, `chore`, `fix`, `docs`, or `ci` as the type.
- Include a concise scope in parentheses when one is useful. Prefer the affected app, package, or clear area, such as `dashboard`, `api`, `slack`, or `code`.
- Omit the scope entirely when no useful scope exists: `fix: handle missing token`.
- Write the description in lowercase, keep it brief and imperative, and do not end it with punctuation.
- Keep the subject on one line.
- Do not add `Co-authored-by` trailers or any other agent, assistant, model, or tool attribution to the subject or body.
- Remove agent attribution when amending an existing local commit.
- Preserve human-authored trailers only when they are intentional and required.
- Before completing a commit or amend, inspect the final message and verify that it follows this format.

Examples:

```text
feat(dashboard): improve function settings layout
fix(api): preserve token during refresh
docs(code): add rebase workflow
chore: update dependencies
ci(web): run typecheck before deploy
```

### Active Rebase Conflicts

When asked to help during an active rebase, assume the goal is to incorporate the latest base-branch changes into the feature branch while preserving the feature branch's intended outcome as one working changeset.

1. Confirm a rebase is active and inspect its current step, conflicted files, todo state, current patch, branch reflog, and relevant pre-rebase commits. Do not start another rebase.
2. Infer and state the feature branch's responsibility from the user's description, its commits, and its diff against the original base. Use that intent as the invariant to preserve.
3. Inspect what changed on the base branch, usually `main`, in every conflicted area. Treat those changes as intentional upstream evolution, not disposable noise.
4. Resolve each conflict semantically: begin from the updated base behavior, then adapt and reapply the feature work so it remains representative of its stated goal.
5. Preserve compatible changes from both sides. Update the feature implementation when upstream refactors, APIs, components, naming, or structure make its old patch stale.
6. Do not blindly use `git checkout --ours`, `git checkout --theirs`, or a strategy option. During a rebase those labels can be counterintuitive; inspect the actual stages and content instead.
7. Stage only files whose conflicts are fully resolved. Check for conflict markers and review the staged diff before continuing.
8. Continue the existing rebase. Amend the commit currently being replayed when the resolution belongs to that logical commit; do not create an unrelated fixup commit. Preserve the intended commit message unless changing it is necessary.
9. Repeat this process for later conflicts, reevaluating against the same branch intent and accumulated upstream behavior.
10. After the rebase, compare the final branch with the original feature tip and updated base, inspect the range diff or equivalent commit/diff views, and run focused checks for the affected behavior.
11. Do not push. Leave the rebased branch local for the user to inspect unless they explicitly ask to push.

In the final response:

- state whether the rebase completed or where it remains paused
- list the conflicted files and summarize what each side changed
- explain the resolution decision for each conflict
- identify which commit was amended or replayed
- report verification commands and results
- confirm that nothing was pushed
- call out any behavior that remains uncertain or needs manual review

## Conflict Order

Use this order when instructions conflict:

1. Explicit user direction for the current task.
2. Correctness, security, and platform requirements.
3. Existing repository conventions.
4. This skill's defaults.

Mention a departure only when it affects the implementation or helps the user understand a meaningful tradeoff.
