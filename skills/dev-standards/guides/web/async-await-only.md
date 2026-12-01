---
name: async-await-only
description: Use when authoring or reviewing promise-based code where the project prefers async/await or the choice of promise style affects clarity, error handling, or cancellation. Do not treat Promise methods as deprecated or universally forbidden.
---

# Asynchronous JavaScript

Choose `async` / `await` or Promise methods based on the control flow, API
contract, and project convention. Both are supported JavaScript patterns. This
guide does not impose a repository-wide ban on `.then()`, `.catch()`, or
`.finally()`.

## Choose the clearest form

- Prefer `async` / `await` for sequential steps, early returns, and local
  `try` / `catch` handling.
- Promise methods are appropriate for concise transformations, composition,
  returning a promise without additional work, or APIs already expressed as a
  promise pipeline.
- Return or await promises so callers can observe completion and failure.
- Handle rejections at the layer that owns recovery; avoid silently discarded
  rejected promises.
- Use `Promise.all` for independent operations that must all succeed;
  `Promise.allSettled` when each result should be handled independently.
- Do not serialize independent work with sequential `await`s unless ordering is
  required.

Sequential work with `async` / `await`:

```ts
const user = await fetchUser();
const orders = await fetchOrders(user.id);
```

The same data flow can be expressed as a promise pipeline when that reads better:

```ts
return fetchUser().then((user) => fetchOrders(user.id));
```

## React Effects

An Effect setup callback must return either nothing or a cleanup function, not a
Promise. Prefer framework loaders or the project's server-state library for
data loading when available. If an Effect is the right integration point, keep
its async operation inside a named local function and return cleanup when needed
to abort work or ignore stale results:

```tsx
useEffect(() => {
  const controller = new AbortController();

  const load = async () => {
    try {
      const response = await fetch(url, { signal: controller.signal });
      const result = await response.json();
      setData(result);
    } catch (error) {
      if (!controller.signal.aborted) setError(error);
    }
  };

  void load();
  return () => controller.abort();
}, [url]);
```

Use the cancellation mechanism supported by the operation. Do not add an
`AbortController`, ignore flag, or state machine when it does not protect a real
race or lifecycle. React's current `useEffect` reference documents both
`.then()` and `async` / `await` examples for fetching and emphasizes cleanup for
stale results: <https://react.dev/reference/react/useEffect#fetching-data-with-effects>.

## Event handlers and fire-and-forget work

Make an event handler async when its caller accepts the returned Promise and
that makes the control flow clearer. If the UI framework or callback contract
does not consume a returned Promise, handle errors in the handler and explicitly
mark intentional fire-and-forget work with `void` only when consistent with the
project's lint rules.

Use inline JSX inference where possible. For named event handlers, use a type
matching the installed framework declarations and actual event; do not label a
type deprecated unless the target version's declarations or official docs do.

## Verification

For unfamiliar Promise APIs or cancellation behavior, verify the installed
runtime/library version and consult its official docs. Check lint rules for
floating promises and run the relevant typecheck/tests. See
[`../modern-idiomatic-code.md`](modern-idiomatic-code.md#deprecation-and-api-currency)
for the source-verification workflow.
