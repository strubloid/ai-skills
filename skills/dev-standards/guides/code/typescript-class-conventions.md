---
name: typescript-class-conventions
description: Use when writing, reviewing, or refactoring TypeScript classes; deciding class vs module functions/objects; or checking compiler constraints, fields, constructors, `this`, and public API shape.
---

# Choosing and writing TypeScript classes

A class is a tool, not a container. This skill says when to reach for one, what
shape it should take in a TypeScript project, and what compiler options may reject.

---

## 1. When a class is the right tool

Consider a class when it improves the API through one or more of these:

| Reason | Example |
| --- | --- |
| The type owns state and the behaviour that mutates it | A `Session` that holds a token and renews it |
| You need encapsulation — a public surface plus a private implementation | An API client whose request helpers are internal |
| The API benefits from method chaining | `builder.withHeader().withTimeout().build()` |
| The type is a domain concept with a lifecycle | A `Cart`, a `Subscription`, a `Session` |

For stateless operations, exported module functions or a plain object are often
simpler than a static-only class. This is an API/design preference, not a
deprecation or a universal restriction; follow the surrounding library and
framework conventions.

```ts
// Often simpler for stateless operations
export const authApi = {
  async login() { /* … */ },
};
```

Plain exported functions are another option for a stateless module:

```ts
// Simple module API with no instance or `this` contract.
export async function login(username: string, password: string) { /* … */ }
```

If the module has no state but you want one namespace, an **object with a
declared interface** is one option:

```ts
export interface AuthService {
  login(username: string, password: string): Promise<AuthSession>;
}

export const authService: AuthService = { /* … */ };
```

---

## 2. Check the project's TypeScript constraints

If the project's `tsconfig` enables `erasableSyntaxOnly`, every file must stay
runnable after types are stripped (for example, by Node's native type stripping).
The compiler rejects:

- `enum`
- `namespace` / `module` with runtime code
- **parameter properties** — `constructor(private port: number) {}`
- `import =` / `export =`
- `<Type>value` assertions

Write the field out instead:

```ts
// ❌ compile error under erasableSyntaxOnly
class Server {
  constructor(private readonly port: number) {}
}

// ✅ explicit field, assigned in the constructor
class Server {
  private readonly port: number;

  constructor(port: number) {
    this.port = port;
  }
}
```

Follow established examples in the target project when they do not conflict
with its compiler settings.

---

## 3. Class API and file organization

- Prefer explicit, stable public APIs and a file layout that matches the
  repository. Named exports are convenient in most libraries; use the default
  export convention when the framework requires or expects one.
- One class per file is a useful default for a substantial public class, not a
  requirement for a tiny private helper or cohesive module.
- Use field initializers for values independent of constructor arguments and
  constructors for dependency injection or required initialization. Verify
  `useDefineForClassFields`, target, and inheritance behavior before changing
  legacy field initialization.
- If the repository has a class-member ordering convention, follow it. One
  readable order is:

  1. private static members
  2. public static members
  3. `static {}` blocks
  4. `#private` instance fields
  5. `protected` fields
  6. `public readonly` fields
  7. `public` mutable fields
  8. constructor
  9. static methods
  10. public methods
  11. protected methods
  12. private methods

- **No trailing commas between methods.** A class body is not an object
  literal — methods are separated by blank lines, not `,`.
- **Explicit access modifiers.** `private` and `protected` must be written out;
  `public` is the default and may be omitted.
- Prefer ES modules and literal unions for values that need no runtime enum
  object. `enum` and namespaces remain available in TypeScript; choose based on
  compiler constraints, runtime output, API compatibility, and project style.

---

## 4. Instance vs static

| Use | When |
| --- | --- |
| Instance method | Needs `this`, or belongs to an object that holds state |
| Static method | Genuinely stateless **and** must be callable without an instance |

Do not keep two flavours of the same operation on one class.

**`this` is bound at call time.** Destructuring a method loses it:

```ts
const { login } = authApi;   // ❌ `this` is undefined inside
login("a", "b");

await authApi.login("a", "b");  // ✅ method call — `this` is the instance
```

If a method must survive destructuring, bind it in the constructor or make it
an arrow-function field. Do not do it "just in case".

---

## 5. `private` vs `#private`

| Modifier | Enforced at | Use for |
| --- | --- | --- |
| `private` | compile time only | The default. Implementation detail of the class. |
| `#private` | runtime | An invariant that must hold even against JS callers, `any` casts, or reflection. |

`#private` costs you `in` checks, structural typing, and easy mocking in
tests. Reach for `private` first.

---

## 6. Async methods

- `async` methods annotate the **resolved** type: `async login(): Promise<AuthSession>`.
- Use `async` / `await` for sequential work when it reads clearly; Promise
  methods remain valid for composition and direct promise transformations. See
  `async-await-only` for error handling and project-specific conventions.
- **Do not mark a method `async` when it only hands back a promise.** `async`
  adds a wrapper and an extra microtask hop for nothing:

```ts
// ❌ pointless async wrapper
async logout(): Promise<void> {
  await endSession();
}

// ✅ return the promise
logout(): Promise<void> {
  return endSession();
}
```

- Use `Promise.all([...])` for independent operations that should run
  concurrently; preserve sequential ordering when one operation depends on
  another.

---

## 7. The public surface

The public surface is the smallest set that a consumer needs. Everything else
is `private`. A method that only exists to serve another method of the same
class does not belong on the public surface.

Expose the class **and** an instance when the module is a service:

```ts
export class AuthApi {
  /* … */
}

export const authApi = new AuthApi();
```

The class export lets a consumer type against it, construct its own instance in
a test, or inject a fake. The instance is the default.

---

## 8. JSDoc on a class

Document the **contract**, not the body:

- What it does.
- What it accepts, when the names are not obvious.
- What it returns, when the shape is not obvious from the signature.
- **When it throws.**

Never restate the signature:

```ts
// ❌ noise — the signature already says all of this
/**
 * @param username username of the user
 * @returns a Promise that resolves to an AuthSession
 */

// ✅ the contract the signature cannot express
/**
 * Authenticates the user and returns the session the rest of the app runs on.
 *
 * @throws {ApiError} `invalid_credentials` when the login is rejected,
 * `account_locked` when the account is locked, `network` when the server
 * cannot be reached.
 */
```

No routine file-header comments or decorative section dividers inside the class
body. For useful implementation comments and public API docs, follow the
canonical [`comment-why-not-what`](../maintenance/comment-why-not-what.md)
guide.

---

## 9. Anti-patterns

```ts
// ✅ A module-level object can group stateless operations without a class.
export const authApi = {
  async login() { /* … */ },
  async logout() { /* … */ },
};

// ❌ Parameter property — banned by erasableSyntaxOnly
class Server {
  constructor(private port: number) {}
}

// A static-only class can be a valid API choice, but compare it with a module
// namespace or functions before introducing one.
export class Utils {
  static format(value: string) { /* … */ }
}

// ❌ Destructured method loses `this`
const { login } = authApi;

// ❌ Unnecessary `async`
async logout(): Promise<void> {
  await endSession();
}

// ❌ JSDoc that restates the signature
/** @param id the id */
```

---

## 10. Checklist before calling it done

- [ ] The class earns its place — state, encapsulation, or a domain lifecycle.
- [ ] No parameter properties when prohibited by the project's TypeScript settings.
- [ ] Exports and file organization follow the target framework and project.
- [ ] Field initialization and constructor behavior match compiler/runtime settings.
- [ ] Public and private members have a readable, project-consistent order.
- [ ] Public surface is the smallest set that works; the rest is `private`.
- [ ] No trailing commas in the class body.
- [ ] Methods that depend on dynamic `this` are called on the instance or
      explicitly bound; use arrow fields only when the API requires it.
- [ ] Async methods return the intended promise/result type and handle rejection
      according to the caller's contract.
- [ ] JSDoc documents the contract, not the signature.
- [ ] The project's relevant lint and type-check commands pass.

---

## Sources

Checked against the live TypeScript Handbook and compiler-option documentation
on 2026-12-01. Re-check the installed TypeScript version before applying
version-specific constraints.

- TypeScript Handbook — Classes: <https://www.typescriptlang.org/docs/handbook/classes.html>
- TypeScript Handbook — Modules: <https://www.typescriptlang.org/docs/handbook/modules.html>
- TypeScript 6.0 release notes and deprecations:
  <https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html>
- `erasableSyntaxOnly` compiler option:
  <https://www.typescriptlang.org/tsconfig/erasableSyntaxOnly.html>

---

## Related

- `modern-idiomatic-code` — the general language standards.
- `async-await-only` — how promises are consumed inside a method.
- `comment-why-not-what` — the canonical standard for concise intent comments,
  call-site rationale, and API documentation.
- `modify-in-place` — how to apply these rules without churning the file.
- `behavior-first-testing` — how to test a class without mocking it into oblivion.
