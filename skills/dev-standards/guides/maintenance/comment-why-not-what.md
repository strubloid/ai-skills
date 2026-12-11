---
name: comment-why-not-what
description: Use when writing, reviewing, or rewriting source-code comments or API documentation, including inline comments, JSX comments, JSDoc/TSDoc, TODOs, and file headers. Keep comments concise and human-sounding while making important intent, rationale, constraints, and call-site choices clear.
---

# Comments that preserve intent

Use comments to carry context the code cannot express on its own: why this
implementation or call exists, why it is needed here, and what constraint or
failure it protects against. Keep that context short, concrete, and close to the
code it explains.

This is the canonical comment standard for `dev-standards`. Apply it whenever
writing or reviewing comments, including when another guide asks for comments.
Project or language-specific documentation requirements still apply; use this
guide for the content and judgment of the comment.

## The decision

First make the code and names as clear as practical. Then add a comment when a
future maintainer would otherwise have to guess at an important reason, contract,
constraint, or consequence. Do not comment merely to prove that the code was
read.

The useful test is: **would this explain why the code is here, why it is called
here, or what could break if someone changed it?** If not, the comment probably
doesn't earn its space.

Comments are not a quota. A short, useful comment is better than leaving a real
design decision implicit; no comment is better than narration or filler.

When the user or project convention explicitly asks for comments, honor that
preference. Add concise context at meaningful decision points or phases rather
than commenting every line; explain why first, and add a brief description of the
sequence only when the steps are not self-evident.

## What a good comment adds

Add a comment when it preserves information that is difficult to recover from
the implementation, names, tests, or nearby documentation. Common cases:

| Explain | Example |
|---|---|
| **Why this choice exists** | Why a less obvious algorithm or implementation was chosen over a plausible alternative. |
| **Why this call happens here** | Why a call is made at this point in the lifecycle, why these arguments are passed, or why calls must stay in this order. |
| **A constraint or invariant** | A requirement imposed by a protocol, data shape, platform, product rule, or downstream consumer. |
| **A non-obvious consequence** | A side effect, failure mode, race, compatibility boundary, or security property a maintainer could accidentally break. |
| **A workaround** | The specific upstream or platform behavior being worked around and, when useful, the condition that lets the workaround be removed. |
| **Intent not visible in code** | A behavior that exists to prevent a user-visible problem, such as reserving space to avoid layout shift. |

Comments at a call site are especially valuable when the callee name alone does
not explain **why it is called here** or **why it receives this value**. Document
the caller's decision, not a paraphrase of the function's implementation.

```ts
// Refresh before opening the editor so it doesn't overwrite a newer server value.
await refreshRecord(recordId);
openEditor();
```

For a non-obvious required order, explain the dependency rather than narrating
the steps:

```ts
// Save the parent first; the child request needs its generated ID.
const parent = await saveParent(draft);
await saveChild(parent.id, childDraft);
```

If the reason is lengthy or important beyond this code location, put the full
explanation in maintained documentation and leave a concise pointer here.

## What to leave out

- A restatement of a line, name, branch, or type: `// Increment the retry count`
  above `retryCount++`.
- A comment that says a guard does what the guard plainly does.
- A label for an obvious block (`// Validation`, `// The menu`). Use structure
  and names instead.
- General explanations of a language, framework, or library that the reader can
  get from ordinary usage.
- Speculation, vague warnings, or stale history with no current consequence.
- Repeated comments that explain the same reason at several levels.
- A comment used to excuse unclear naming, dead code, or unnecessary complexity.

When code itself can be made clearer with a better name or a small structural
change, prefer that over a comment. Don't refactor unrelated code just to avoid
writing a useful comment.

## Write it so it helps

- Lead with the reason or constraint. Say what is protected, what would go wrong,
  or why the call belongs here.
- Prefer one short sentence, usually one line. Use a second line only when it
  adds a distinct detail needed to understand the first.
- Be specific and factual. Include the relevant condition, affected behavior, or
  consequence; avoid vague phrases like "for clarity" or "important".
- Use direct, natural language that fits the codebase. Contractions are fine but
  not required. Avoid forced jokes, slogans, or artificially casual fragments.
- Keep the comment beside the decision or code it explains. For a block, put one
  comment before the smallest block that needs the context.
- Write so the comment remains true when nearby code changes. Update or remove
  it when its reason no longer applies.

Avoid rigid rules like "all comments must be one line" or "never use formal
language." Brevity is a goal; preserving the whole reason accurately is more
important than hitting a line count.

## Choose the right form

### Inline implementation comments

Use the language's normal line comment for a local reason. Prefer a leading
comment when the reason needs a full sentence; use trailing comments only for a
brief clarification that remains easy to scan.

```ts
// Keep the unfiltered value; the audit record must reflect what the user sent.
const submittedName = form.name;
```

### Comments around JSX

Use a JSX comment only when the note belongs to an element within JSX. Keep it
attached to that element, and explain its non-obvious intent or constraint.

```tsx
{/* This trigger stays available on small screens, where the sidebar is hidden. */}
<SidebarTrigger className="lg:hidden" aria-label="Toggle sidebar" />
```

Do not add comments such as `{/* header */}` above a clearly named component.
Follow the language's syntax rules; don't put a JavaScript line comment in a
position where it would make JSX invalid.

### Block comments

Use a block comment when a short multi-line explanation is genuinely easier to
understand as a unit—for example, an algorithm's invariant or a sequence whose
ordering matters. Avoid paragraphs that belong in design or user documentation.

### API documentation (JSDoc/TSDoc or the language equivalent)

Document a public contract for its consumers, not the implementation narrative.
Include only details the signature and names do not already communicate, such as
purpose, preconditions, meaningful return semantics, errors, side effects, or
behavior callers must rely on. Follow the target language's documentation
conventions; some projects require documentation on all public exports.

```ts
/**
 * Replaces the saved settings and returns the version accepted by the server.
 * @throws {ConflictError} when the settings changed since they were loaded.
 */
export function saveSettings(settings: Settings): Promise<Settings> {
  // ...
}
```

Don't add boilerplate parameter/return descriptions that merely restate obvious
types. If a parameter has a domain-specific meaning not conveyed by its name,
document that meaning.

### TODO, FIXME, and similar markers

Use the repository's established markers and formatting. State the missing work
or known failure, and include a tracked issue or concrete removal condition when
one exists. Avoid assigning TODOs to a person or leaving an unowned vague promise.
Remove or update the marker when the issue is resolved; comments are not a
replacement for tracking substantial work.

### File comments and section headings

Use a file-level comment only for context that applies to the whole file and
cannot live in package/module documentation, a README, or API docs. Use section
comments only when they communicate meaningful grouping or rationale that
structure and names cannot. Decorative dividers and routine "this file does X"
headers add noise.

## Reviewing comments

Review for both missing context and unnecessary text:

1. Find surprising choices, call sites, ordering, guards, workarounds, and
   constraints. Is the reason or consequence available to a maintainer nearby?
2. For each comment, ask whether it explains intent, rationale, contract, or a
   non-obvious consequence—or merely describes visible behavior.
3. Check that it is accurate, close to the relevant code, concise, and still
   useful if read without the surrounding conversation.
4. Remove stale, duplicated, speculative, or misleading comments. Preserve
   useful project-specific context even when it is longer than one line.

Do not add comments to every function, branch, or phase to make code look
documented. Add the few comments that prevent real confusion or unsafe changes.

## Sources

These sources support the distinction between implementation comments and API
documentation, the focus on rationale, and the expectation that comments add
information. They are guidance, not a substitute for the target project's
language conventions.

- Google Engineering Practices — [What to look for in a code review, Comments](https://google.github.io/eng-practices/review/reviewer/looking-for.html#comments): comments are usually useful for why rather than what; API documentation has a separate purpose.
- Google TypeScript Style Guide — [Comments and documentation](https://google.github.io/styleguide/tsguide.html#comments-and-documentation): comments should add information, including rationale at function call sites; JSDoc documents the public surface.
- Google Java Style Guide — [Javadoc](https://google.github.io/styleguide/javaguide.html#s7-javadoc): public documentation should help users understand purpose and behavior, not mechanically restate signatures.

Reviewed 2026-12-11.
