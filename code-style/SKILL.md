---
name: code-style
description: Apply Will Sather's coding preferences when creating, editing, reviewing, or scaffolding code. Use for implementation work, refactors, project setup, code review, file naming, comments, and technology choices.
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

Choose another tool when the user directs it, the repository already establishes another stack, or a materially simpler or better technical fit exists. State the reason briefly when making that exception.

## Implementation Approach

- Inspect and follow the existing repository before introducing a new pattern.
- Prefer simple, direct code over abstraction added for hypothetical reuse.
- Keep files focused, but do not split code merely to make files smaller.
- Reuse existing utilities and dependencies before adding new ones.
- Preserve local formatting, testing, and architectural conventions unless asked to change them.
- Make the smallest coherent change that solves the task.
- Verify changed behavior with the most focused relevant check.

## Conflict Order

Use this order when instructions conflict:

1. Explicit user direction for the current task.
2. Correctness, security, and platform requirements.
3. Existing repository conventions.
4. This skill's defaults.

Mention a departure only when it affects the implementation or helps the user understand a meaningful tradeoff.
