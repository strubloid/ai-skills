---
name: modern-idiomatic-code
description: Use when writing, reviewing, or refactoring code in any language (TypeScript, JavaScript, React, HTML, CSS, Tailwind) where the goal is current, idiomatic, production-quality patterns rather than just functional code. Triggers on "modernize", "is this current", "what's the best practice", "review against standards", "old way", or code that mixes older patterns (function declarations where a local arrow would read better, manual effects where derivation would do, type casts where narrowing would work, manual memoization where the React Compiler would handle it, etc.). Complements `senior-frontend-patterns` by covering the language-level / framework-agnostic standards first; defer to more specific skills (`component-scoped-variables`, `prefer-shadcn-elements`, `shadcn-registry-conventions`, `tailwind-canonical-utilities`) when they apply.
---

# Modern code standards

Write code the way senior engineers write it in 2026. Not the way it was written in 2018. Not the way a code generator writes it. Every rule below exists because the opposite pattern shows up constantly and reads as outdated or machine-generated.

This skill is **general first, framework-specific second**. The TypeScript/JavaScript section applies to almost every codebase. The React, HTML, CSS, Tailwind, and state-management sections only apply when the project uses them.

If a rule and an existing project skill overlap, the **more specific skill wins**. In particular:

- For React components: `senior-frontend-patterns`, `component-scoped-variables`, `prefer-shadcn-elements`.
- For shadcn registry components: `shadcn-registry-conventions`, `agnostic-registry-components`.
- For Tailwind utility classes: `tailwind-canonical-utilities`.
- For source comments and API documentation—including call-site rationale—use
  `comment-why-not-what`.
- For current browser-platform patterns, Baseline support, and web API fallbacks:
  `modern-web-guidance`.

## Core principle

Evaluate whether the code follows current, idiomatic, maintainable patterns — **not** whether it merely works.

Do not perform stylistic refactoring for the sake of being different. A change has to improve at least one of:

- readability
- maintainability
- type safety
- simplicity
- consistency
- composability
- testability
- performance (when relevant)
- adherence to modern framework / language conventions

Respect the existing project's architecture, conventions, lint config, format config, and dependency versions. Project conventions take precedence over this skill's preferences unless they conflict with correctness, security, or a current best practice that has a clear reason behind it.

## Three modes

This skill works in three modes. Use the right one for the task:

1. **Preventative** — apply these standards while generating new code. Pick the modern pattern by default.
2. **Audit** — review existing code against the standards checklist. Do not change anything yet.
3. **Refactor** — apply only justified improvements. Preserve behavior. Do not rewrite working code that already follows the standards.

The headline goal: write modern, idiomatic, production-quality code without turning the skill into a rigid style guide or blindly rewriting working code.

---

## Standards audit checklist

When auditing code, consider these 20 categories that apply to the target
project. For each, classify findings as **Must Fix**, **Should Improve**, or
**Optional** (defined at the end); do not manufacture a finding for an
inapplicable category.

1. TypeScript
2. JavaScript / ECMAScript
3. React (when present)
4. HTML / accessibility
5. CSS and Tailwind (when present)
6. State management
7. Error handling
8. Async code
9. Functions and callbacks
10. Naming
11. Imports and module structure
12. Component design
13. Reusability and duplication
14. Type safety (deeper pass)
15. Testing
16. Performance
17. Security
18. Dead code and unnecessary complexity
19. Project-specific conventions
20. Deprecated, removed, or compatibility-sensitive APIs

Distinguish between **actual problems**, **modernization opportunities**, and **subjective stylistic preferences**. Do not report subjective preferences as standards violations.

---

## Modern TypeScript / JavaScript

Prefer modern language features where they improve clarity. Do not use modern syntax merely because it exists — pick the clearest construct.

Default to:

- `const` for everything; `let` only when reassignment is required.
- Arrow functions for local callbacks / inline handlers (see the **Functions** section below for when to keep declarations).
- `async` / `await` for sequential asynchronous control flow when it makes the
  code easier to follow. Promise chaining remains valid and can be clearer for
  direct value transformations, composition, and APIs that return promises.
  Always handle rejection according to the caller's contract.
- Optional chaining (`?.`) instead of nested `&&` chains.
- Nullish coalescing (`??`) instead of `||` for "missing or null/undefined".
- Destructuring when it improves readability — not because destructuring is "modern."
- Use array methods to express transformations and searches; use a loop when
  early exit, sequential async work, mutation of a local accumulator, or clearer
  control flow makes it the better fit.
- Discriminated unions when states are mutually exclusive or carry different
  data; use a shared flat object when its fields genuinely exist across states.
  Avoid impossible combinations and duplicated derived state.
- Type narrowing (`if ("kind" in x)`, `if (x.kind === "loading")`) instead of unsafe casts.
- `unknown` instead of `any` when the value is genuinely unknown. Narrow before use.
- Type inference when explicit annotations are redundant. Annotate at module boundaries (function signatures, exported types, props).

Avoid:

- Runtime `enum` objects when a literal union or constant object meets the need;
  keep enums when their runtime behavior or public contract is intentional.
- TypeScript namespaces for new application modules; use ES modules by default,
  while retaining namespace augmentation or declaration patterns when the
  library/tooling contract requires them.
- Unnecessary IIFEs when a named function or direct expression is clearer.
- `arguments` object (rest parameters).
- `var`.
- Accidental coercive equality; prefer `===` / `!==`, with the intentional
  `value == null` check as a concise way to match both `null` and `undefined`
  when the project lint policy permits it.
- Legacy module formats.
- Type assertions (`as`) used to silence a real mismatch. Prefer narrowing or
  runtime validation; use an assertion only when its invariant is established
  and the type system cannot express it directly.

---

## Functions

**Context decides form.** Apply judgement, not a mechanical rule.

### Prefer `const` arrow for local handlers

Inside a component or function body, local callbacks, handlers, and helpers should generally be arrow `const`s. They are closer to the call site, have no hoisting surprises, and read as "this is a local behavior."

```ts
// OK — local handler inside a component
export function OrdersPage() {
  const toggleSelected = (id: number) => {
    setSelectedIds((prev) => {
      const next = new Set(prev);
      if (next.has(id)) next.delete(id);
      else next.add(id);
      return next;
    });
  };

  const clearSelection = () => setSelectedIds(new Set());

  // ...
}
```

Not:

```ts
export function OrdersPage() {
  function toggleSelected(id: number) {
    setSelectedIds((prev) => { ... });
  }
  function clearSelection() {
    setSelectedIds(new Set());
  }
  // ...
}
```

### Keep declarations for top-level / exported / hoisted functions

Function declarations are still appropriate for:

- **Exported components** (better stack traces, hoisting).
- **Exported library / public APIs** — readers can find them by name regardless of position.
- **Recursive functions** — easier to read the recursion than an arrow.
- **Cases where hoisting is genuinely useful** — e.g., procedural scripts where flow reads top-down with helpers hoisted.
- **Project conventions that require it**.

```ts
// GOOD — top-level exported component, keep declaration
export function OrdersPage() { /* ... */ }

// GOOD — exported utility
export function formatMoney(amount: string | null, currency: string | null): string { /* ... */ }
```

The skill must understand context rather than apply a mechanical replacement.

### Other function rules

- **Single responsibility.** A function does one thing, named after what it returns or what it does for side effects (`getUser`, `formatMoney`, not `doStuff`).
- **Pure by default.** Side effects at the edges; logic in the middle is testable.
- **Accept arguments instead of closing over module state when possible.** Makes the function testable without mocking globals.
- **Keep the signature honest.** Return type matches what the function returns. If it can return `null`, the signature says so.
- **Avoid a one-use factory when it adds no useful boundary.** If it only wraps
  a literal with no lazy initialization, configuration, setup, or test seam,
  the direct value may be clearer. Keep the factory when its name or lifecycle
  represents meaningful initialization; a second instance is not required.

---

## React (when React is present)

Modern React patterns, layered on top of the language rules above. Many of these are enforced more strictly by `senior-frontend-patterns` — defer to it for the full detail; the bullets below are the modernization highlights.

Avoid these:

- **Local style preference: plain function components.** `React.FC` is supported,
  not deprecated, and current React types do not implicitly add `children`. Use
  plain functions when they express the props contract more clearly; do not
  describe this style preference as a deprecation or mechanically rewrite code.
- **Ref forwarding is version-sensitive.** React 19 lets function components
  receive `ref` as a prop, and the current React docs mark `forwardRef` as
  deprecated for a future release. For a React 19-only API, use a typed `ref`
  prop where appropriate; keep `forwardRef` when supporting React 18 or when the
  project's component/declaration contract requires it. Do not migrate a library
  without checking its supported React peer versions.
- **`useEffect` for derived state** — compute during render instead. Two renders when one would do is a bug, not a precaution.
- **`useEffect` for events** — handlers handle events. Effects handle syncing with the outside world.
- **Storing values in `useState` that can be computed** — derive inline. Use `useMemo` only when measured to be expensive.
- **`useMemo` / `useCallback` / `React.memo` as defaults** — when the project
  has React Compiler enabled and supported by its installed toolchain, it can
  reduce the need for manual memoization. Verify that configuration; otherwise
  follow measured needs and existing project conventions.
- **`export default`** for components — use named exports for better errors and to prevent swap bugs.
- **Index-as-key** — use a stable content-derived key.
- **Decorative `<div>` wrappers** — return what you need. Fragments or single roots.
- **`<div onClick>` instead of `<button>`** — semantic HTML gets keyboard handling, focus, screen reader semantics for free.
- **Giant components** — split. A finished component fits on a screen.
- **Business logic inside the component** — fetching, validation, transformation belong in hooks/services/pure utilities.

These are checks worth carrying forward:

- **Loading, error, and empty states are explicit.** A spinner is not an error state. A blank table is not "no data."
- **Controlled vs uncontrolled is deliberate.** Mixed modes need explicit intent.
- **Accessibility is part of writing the component, not a follow-up.** Every interactive element has a keyboard path and an accessible name.
- **Composition over prop-driven forks.** `<Button size="lg"><CheckIcon /> Confirm</Button>` not `<Button variant="primary" size="lg" icon="check" />`.
- **Server/client boundaries are respected.** Server-only code stays server-only. Client islands are re-marked explicitly.

---

## Type safety

Identify:

- Unnecessary `any`. Replace with `unknown` + narrow, or with the actual type.
- Unsafe type assertions (`as SomeType`) without a one-line comment explaining why.
- Duplicated types. One source of truth; derive the rest.
- Incorrect nullable handling. `value?.foo` when `value` can be `null` but `foo` cannot be `undefined` is fine; `value.x` then checking `value` is fragile.
- Overly broad types (`object`, `Record<string, any>`). Tighten.
- Types that should be inferred (trivial locals).
- Types that should be explicit (exports, props, hook return types).
- State objects that repeat the whole literal once per branch, or that model a status + payload as a union of object literals (see "Loading / error / not-found states").
- Inconsistent domain models — the same concept typed two different ways across the codebase.

Do not over-type trivial code. There is no value in annotating a literal that TypeScript already infers.

### Deprecation and API currency

Never introduce an API, type, option, or pattern whose installed declarations
or official documentation mark it deprecated. Before recommending unfamiliar,
version-sensitive APIs, inspect the target project's installed package/runtime
versions and declarations, then verify against current official documentation
or release notes. Do not rely on model memory or an older vendored guide alone
for API currency. In TypeScript, inspect the installed `.d.ts` declaration and
editor Quick Info for `@deprecated`; also run the project's typecheck and lint,
understanding that deprecation metadata may be shown by the editor without
failing the compiler. Consult the library's official versioned docs, migration
guides, and release notes to confirm status and replacement. If sources
disagree or the target version is unclear, state the compatibility constraint
and choose the supported API for that project. Do not suppress a deprecation
diagnostic or guess at a replacement.

Use this evidence order for current-practice claims:

1. The target project's installed declarations, compiler, runtime, and lint
   rules establish what is actually available and flagged in that project.
2. The library/platform's official documentation for that installed or
   compatible version establishes documented behavior and migration advice.
3. Official release notes/changelogs establish when behavior changed or was
   removed. For browser support, verify compatibility against the project's
   browser policy and current Baseline data as well.
4. Reputable secondary sources can help discover a question, but do not override
   the primary sources above.

Do not equate "not my preferred style" with "deprecated" or "obsolete." State
the reason precisely: formally deprecated by version/source, removed, not
recommended by current docs, local project preference, or a contextual tradeoff.
Do not choose a newly released API merely because it is newer; prefer the
supported, stable approach that fits the project's versions, compatibility
needs, and requirements.

For React event types, prefer inference for inline JSX callbacks. For named
handlers, use the event type supported by the installed React declarations and
matching the callback's contract. Verify `@deprecated` claims in the target
version; do not apply a type recommendation from another React version blindly.

For durable references, start with the target package's installed declarations
and versioned official docs; React's current event-handler docs are at
<https://react.dev/learn/responding-to-events>. TypeScript documents how
`@deprecated` is surfaced by editors at
<https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html#deprecated>.

---

## Error handling

Check whether:

- Errors are silently swallowed (`catch {}` with no log, no rethrow).
- `catch` blocks exist but do nothing useful (catch-and-ignore is worse than no catch — it removes the call site's ability to react).
- Errors lose useful context. Wrap with cause: `throw new Error("...", { cause: e })`.
- Async failures are handled appropriately. Unhandled promise rejections on `fetch` are silent bugs.
- User-facing errors are separated from technical errors. Don't show `TypeError: Cannot read property 'foo' of undefined` to the user.
- Error types are handled safely. `error instanceof Error` before reading `.message`.

Do not add excessive defensive code when the surrounding architecture already handles the failure (e.g., a top-level error boundary, a route-level error element).

---

## Async code

Choose the promise form that expresses the operation most clearly and follows
the project's conventions. `async` / `await` often reads well for sequential
steps and local `try` / `catch`; `.then()` / `.catch()` are supported APIs and
can suit promise transformations, composition, and return-through functions.
Do not claim promise methods are deprecated or ban them as a universal rule.

```ts
// Readable for a direct transformation with no local branching.
const quotation = await getMyQuotation(id);
const bundle = adapt(quotation);
```

```ts
// Also valid when returning a simple promise transformation.
const bundlePromise = getMyQuotation(id).then(adapt);
```

### Async work in an Effect

`useEffect`'s callback must not return a Promise. Use an inner async function
when awaiting is useful, and return cleanup for cancellation or stale results
when the effect can re-run before the work finishes. Follow the framework's
data-loading pattern when one exists.

```ts
useEffect(() => {
  let ignore = false;

  const load = async () => {
    try {
      const data = await fetchSomething(id);
      if (!ignore) setState({ kind: "ready", data });
    } catch (error) {
      if (!ignore) setState({ kind: "error", message: errorMessage(error) });
    }
  };

  void load();
  return () => { ignore = true; };
}, [id]);
```

The `ignore` flag is only needed when stale completion could update the wrong
state. Prefer an `AbortController` or the project's data library when it offers
the appropriate cancellation/cache behavior. Avoid unhandled fire-and-forget
promises; use `void` only when rejection is handled and the lint convention
expects it. React documents both promise-chain and `async` / `await` forms for
Effects; see [the `useEffect` reference](https://react.dev/reference/react/useEffect#fetching-data-with-effects).

### Rules

- **Handle rejected promises.** Await or return them when the caller needs the
  result; attach rejection handling when the current scope owns recovery.
- **Use `Promise.all([...])`** when independent work should run concurrently;
  choose `allSettled` when partial outcomes are part of the contract.
- **Keep helper signatures honest.** An `async` function is convenient, but a
  direct promise return can be simpler when no sequential work or local error
  handling is needed.
- **Error messages**: read `err.message` only after `err instanceof Error`. Wrap low-level errors with `cause` when crossing a domain boundary.

### `useEffect` for fetching: when it is and isn't the right tool

`useEffect` is the right tool when the call is **a side effect of mounting or of a prop/state change** — a fetch, a subscription, a `setInterval`. It is the wrong tool when the call is an **event handler** (use the click handler), a **one-shot initialization that blocks render** (lift it to a parent or use a route loader), or **derivable from existing state** (compute during render instead).

If the project already has a server-state library or framework loader, follow
that established mechanism. Manual `useState` + `useEffect` is still valid when
it fits the project and the behavior is handled correctly; do not add a
dependency just to avoid an Effect.

### Loading / error / not-found states

When the UI has distinct loading, error, not-found, and ready states, model them
so impossible combinations cannot occur. A discriminated union is often a good
fit when each state carries different data; one flat object is appropriate when
the same fields are meaningfully present in all states.

```ts
type State<T> =
  | { status: "loading" }
  | { status: "error"; error: Error }
  | { status: "not-found" }
  | { status: "ready"; data: T };
```

Use early returns or a `switch` when they make the state transitions clear.
Avoid duplicating state fields and derive view values when possible. Do not
avoid a discriminated union merely to reduce repeated type declarations: safe
narrowing is useful when the branches genuinely differ.

**Name a field after when it exists, not what it holds.** `error: null` reads correctly ("no error"); `message: null` does not ("no message"?).

A discriminated union is still the right tool when the branches have genuinely different shapes and narrowing is the point — e.g. `{ kind: "user"; user: User } | { kind: "group"; group: Group }` — where there is no single set of fields to share.

Render rules:

- **`loading`** uses the project's established loading treatment. A skeleton can
  reduce layout shift when it matches the eventual content; it is not required
  when a concise status, progress indicator, or framework fallback is clearer.
- **`error`** shows an actionable, user-safe message. Keep stack traces, raw
  server errors, and sensitive diagnostics in appropriately protected logs;
  don't assume `Error.message` is safe to display. Narrow unknown errors before
  logging or mapping them to UI copy.
- **`not-found`** is a separate state from `error` when the resource can legitimately not exist (404-style). If the page cannot meaningfully distinguish (e.g., the URL has no id and the default is also missing), collapse it into `error`.
- **`ready`** carries the data needed by that view.

Keep simple state local when that is clear; extract a hook or use a shared data
layer when behavior is reused or the surrounding architecture calls for it.

### Polymorphic rendering: `render`, not `asChild`

If the project uses **base-ui** (`@base-ui/react/*`), the polymorphic element override is the `render` prop, not Radix's `asChild`:

```tsx
// GOOD — base-ui
<Button variant="outline" size="sm" render={<Link to="/back" />}>
  Back
</Button>

// BAD — Radix pattern, base-ui does not support it
<Button asChild variant="outline" size="sm">
  <Link to="/back">Back</Link>
</Button>
```

The `render` prop is the right primitive in a base-ui codebase; reaching for `asChild` is a porting tell from a Radix codebase. If you find yourself writing `asChild`, you are in the wrong mental model — switch to `render`.

For Radix-based codebases, the equivalent rule applies in reverse: do not reach for `render`.

---

## Testing

When reviewing code, check whether behavior that matters is testable and whether existing tests cover meaningful behavior.

- Prefer tests that verify **behavior**, not implementation details.
- Do not recommend tests simply to increase coverage numbers.
- A test that asserts the right thing is worth ten tests that assert implementation.
- Co-locate tests with the unit they test (`Button.tsx` + `Button.test.tsx`).
- Pure functions and hooks are easiest to test. If something is hard to test, that's a signal about its shape.

---

## Security

For security-sensitive code, use the focused
[`security.md`](../security.md) guide and verify the installed framework/runtime
against its current official guidance. Treat types and client-side checks as
non-security boundaries; keep authorization on the server and never read or
surface protected credential files.

---

## Code quality

Identify:

- Duplicated logic across components (extract).
- Unnecessary abstractions (helper for one caller — inline).
- Dead code (unused imports, variables, branches, unreachable code).
- Overly complex conditionals (extract named booleans or split the branch).
- Deeply nested logic (early returns, guard clauses).
- Giant functions (split).
- Giant components (split).
- Unclear naming (a `data` / `result` / `temp` local is a smell — name what it is).
- Unnecessary intermediate variables (`const x = y; return x;` is `return y;`).
- Unnecessary wrappers (`forwardRef` when no ref contract is needed, `memo` when child isn't expensive).
- Comments that merely describe obvious code. For review and authoring, use the
  canonical [`comment-why-not-what`](../maintenance/comment-why-not-what.md)
  guide to preserve important intent and call-site rationale without adding
  narration.

Prefer simple code over clever code.

---

## Imports and module structure

- **Prefer the repository's established export convention.** Named exports can
  improve refactoring and navigation; default exports are supported and are
  part of several framework route-module conventions.
- **Import order** is the project's `eslint-config` / `prettier` business. Do not invent rules.
- **Barrel files** (`index.ts` re-exports) are useful public APIs. Deep or broad
  re-exports can affect module resolution or bundling in some toolchains; change
  them when profiling/build output demonstrates a problem.
- **Type-only imports** when only types are used: `import type { Foo } from "./foo";`.
- **Choose type imports for readability and module boundaries.** `import type`
  makes dependencies easy to scan; TypeScript's `import("path").Type` form is
  also supported and can be useful in declarations or where an import statement
  is not appropriate. Follow project conventions rather than labeling either
  form obsolete.

  ```ts
  // Clear when the file uses these types in several places.
  import type { Account, Request } from "@/mocks/foo";
  interface Props {
    account: Account;
    request: Request;
  }
  ```

---

## Naming

- **Variables / functions**: `camelCase`.
- **Components / types / interfaces**: `PascalCase`. No `I`-prefix on interfaces.
- **Constants**: `UPPER_SNAKE_CASE` only for true compile-time constants (regexes, magic numbers used in more than one place, env-derived lookups). Module-scope `const` for runtime values stays `camelCase`.
- **Enums / union members**: `PascalCase` for the union, `camelCase` for the members (e.g., `Status.Loading` not `STATUS_LOADING`).
- **Boolean variables**: prefix with the question's answer — `isLoading`, `hasChildren`, `canSubmit`. Never `loading`, `flag`, `temp`.
- **Event handlers**: `on` prefix for the prop (`onClick`, `onSelect`); `handle` prefix for the implementation (`handleClick`, `handleSelect`).
- **Files**: PascalCase for components (`StatusBadge.tsx`), camelCase for hooks / utilities (`useStatus.ts`, `formatMoney.ts`).
- **Avoid generic names**: `data`, `result`, `temp`, `obj`, `item`. Name what they are.

---

## State management

When a project uses a state library, defer to its conventions. The general rules:

- **Local state** is for things only the component cares about. Default to `useState` (or `useReducer` for transitions).
- **Server state** is for things that live on a server. Follow the framework or
  server-state library already used by the project; an Effect is valid when it
  suits the architecture and its loading, errors, and races are handled.
- **Global state** is rare. Default to lifting state up, then context, then a store. Reach for Redux/Jotai/Zustand only when there is a concrete problem.
- **State shape should prevent invalid combinations.** Use a discriminated union
  for mutually exclusive states with different payloads; use a shared object
  when fields are genuinely common. Derive values that can be computed instead
  of storing duplicate state.

---

## Performance

- **Measure first.** Do not pre-emptively memoize, debounce, virtualize, or split. Profile and then fix the actual hotspot.
- **`useMemo`** is for expensive calculations over large data. Most calculations are not expensive enough to justify it.
- **`useCallback`** is for stable identity passed to a `React.memo`-wrapped child. Half-memoization (the child is memoized but the prop is fresh) is the trap.
- **`React.memo`** is for leaves that re-render with the same props frequently.
- **Keys**: use stable identity when records can be inserted, deleted, or
  reordered. An index can be acceptable for a genuinely static list whose order
  never changes; random values are not stable keys.
- **Large lists**: measure rendering and interaction cost before virtualizing.
  Row count alone is not a sufficient trigger; row complexity, device class, and
  interaction requirements matter.
- **Bundle size**: dynamic `import()` for routes and large features.
- **Re-renders**: parent state changes re-render the whole subtree. Lift state down, or memoize the children that don't need the update.

---

## Project awareness

Before applying standards, inspect the project. The minimum reads:

- `package.json` — language version, framework version, library versions, lint / format scripts.
- `tsconfig.json` — `strict`, `target`, `module`, `jsx`.
- `.eslintrc*` / `eslint.config.*` — active rules.
- `tailwind.config.*` / CSS-in-Tailwind tokens.
- Existing patterns — find a similar feature and mimic it.
- Existing architecture — read before suggesting a restructure.

Project conventions take precedence over generic preferences unless they clearly conflict with correctness, security, or modern framework requirements.

Do not introduce a new library when the project already has an appropriate solution. Do not change dependency versions as part of a style refactor unless explicitly requested.

## Browser-platform currency

For browser-facing HTML, CSS, or client-side JavaScript work involving a web
platform capability, consult `modern-web-guidance` before choosing an API or
pattern. Browser features evolve faster than general language conventions and
model memory. Check the project's browser policy and Baseline target, use
progressive enhancement for features outside that target, and verify the
guide's fallbacks. Do not modernize unrelated code simply because a newer API
exists.

---

## Audit output

When reviewing code against this skill, group them as:

### Must Fix

Actual correctness, security, maintainability, type-safety, or architectural problems. Examples: silent error swallowing, unsafe HTML injection, `useEffect` for derived state, broken keys, uncontrolled-to-controlled warnings, `any` masking a real type error.

### Should Improve

Strong modernization or maintainability recommendations. Examples: function declarations where local arrows read better, plain `for` where `map` / `find` reads better, a state object that repeats its whole literal once per branch, missing empty/error states, helper functions outside the component for a single consumer.

### Optional

Subjective or context-dependent improvements. Examples: switching to `flatMap` over `reduce` + `concat`, renaming a local from `data` to `users`, alternative decomposition of a JSX block. These are not standards violations.

If the code already follows the standards, **say so explicitly**. Do not invent issues to fill a checklist.

---

## What not to do

- Do not run a mechanical find-and-replace from `function` to `const`. The Functions section above is context-dependent for a reason.
- Do not report subjective preferences as standards violations. `let` over `const` is. `function` over `const arrow` is context-dependent, not a violation.
- Do not introduce a new library when the project has one that works.
- Do not rewrite a passing test for stylistic reasons — tests are behavior, not style.
- Do not change dependency versions as part of a style pass.
- Do not delete code that is exercised, even if it looks redundant, without confirming what consumes it.
- Do not add defensive code the surrounding architecture already handles.
- Do not surface subjective taste as the user's signature. The skill is a tool for production code, not a style guide for a single team.
