---
name: senior-frontend-patterns
description: Use for any frontend task — components, pages, hooks, JSX, styling. Enforces the local preferred patterns for component-scoped code, derived state, function components, semantic HTML, memoization, and data structures; distinguishes style preferences from deprecated APIs.
---

# Senior frontend rules

Write frontend code the way a senior engineer writes it. Not the way a code generator writes it. Every rule below exists because the opposite pattern shows up constantly in AI-generated code and reads as "intern wrote this."

If a rule and the existing project skills (`component-scoped-variables`, `prefer-shadcn-elements`, `shadcn-registry-conventions`, `tailwind-canonical-utilities`, `comment-why-not-what`, `agnostic-registry-components`, `modern-web-guidance`) overlap, follow the more specific guidance for that concern. Consult `modern-web-guidance` for current browser APIs and compatibility; keep this skill's React and component-structure rules in force. In particular:

- For components shipped from a shadcn-style registry (`registry/<x>/*`), `agnostic-registry-components` wins on naming, CSS tokens, and default values. The components must read as project-agnostic primitives, not as a fork of one consumer's domain.

## 1. Component-scoped code lives inside the component

If a value (constant, helper function, lookup map, formatter, type guard) is used by exactly one component, declare it inside that component. The full rule lives in the `component-scoped-variables` skill. The headline: a reader should see the variable and the JSX that consumes it on the same screen.

This is a locality heuristic, not a universal performance or file-layout rule.
Keep values at module scope when they are shared, need stable identity, are
expensive to recreate, or better fit the project's feature organization.

## 2. Co-locate by feature; use consumer count as a heuristic

Avoid creating tiny files solely to imply reuse. A subcomponent with one
consumer can live beside that consumer when this improves navigation, but
consumer count alone does not decide file boundaries. Split when the component
has a meaningful boundary, needs isolated tests, is large enough to obscure its
parent, is independently loaded, or follows the repository's established
organization.

```tsx
// BAD — fourteen single-consumer files for one screen
article/
├── index.ts
├── article.tsx
├── author-card.tsx
├── category-card.tsx
├── tags-card.tsx
├── meta-row.tsx
├── body-section.tsx
├── paragraph-row.tsx
├── expand-button.tsx
├── sidebar-section.tsx
├── comments-table.tsx
├── footer-section.tsx
└── tabs-row.tsx

// GOOD — six files, sub-components co-located with their only consumer
article/
├── index.ts
├── article.tsx
├── body-section.tsx          // also holds ParagraphRow, ExpandButton, SidebarSection, CommentsTable
├── info-cards.tsx            // also holds AuthorCard, CategoryCard, TagsCard
├── footer-section.tsx
└── form-field.tsx            // also holds FormSelect
```

A sub-component co-located with its only consumer is named by its parent: `function ParagraphRow({ ... }: Props) { ... }` at the bottom of `body-section.tsx`. The parent file is the natural home — the reader sees the type, the data, and the child definition in one scroll.

For shadcn registry files, follow `agnostic-registry-components` and the
registry's public-file conventions.

## 3. Keep single-consumer helpers close when that improves clarity

Small render-specific helpers often read best inside their component. A
module-level helper can still be appropriate when it benefits unit testing,
reuse, stable identity, or a clear module boundary. Avoid extracting helpers
only to create the appearance of reuse.

```tsx
// BAD — module-scope helper for one consumer
function isShadcnVariant(variant: StatusVariant): variant is ShadcnVariant {
    return !STATUS_INTENT_SET.has(variant);
}

export function StatusBadge({ variant }: Props) {
    const baseVariant = isShadcnVariant(variant) ? variant : "destructive";
}
```

```tsx
// GOOD — inlined, no helper, no Set, no module-scope noise
export function StatusBadge({ variant }: Props) {
    const isIntent = variant === "success" || variant === "warning" || variant === "error" || variant === "info";
    const baseVariant = isIntent ? "destructive" : variant;
}
```

Choose the placement that best supports ownership, testing, and the component's
render contract.

## 4. No premature data structures

For a small, fixed set, direct comparisons or an array often read clearly. Use a
`Set`, `Map`, or object when it improves lookup semantics, dynamic updates,
reuse, or measured performance. Do not choose based on an unsupported item-count
threshold or create a parallel collection and type that can drift apart.

```tsx
// BAD — Set of three values built once at module load just to do includes
const STATUS_INTENT_SET = new Set<StatusVariant>(["success", "warning", "error", "info"]);

// GOOD — array literal of literals, no Set, no module-scope constant
const STATUS_INTENTS = ["success", "warning", "error", "info"] as const;
type StatusIntent = (typeof STATUS_INTENTS)[number];

// inside the component:
const isIntent = (STATUS_INTENTS as readonly string[]).includes(variant);
```

If the set is shared across files, define the `as const` tuple in the shared module and derive the type from it. Do not hand-maintain a parallel `type` and a parallel `Set`.

## 5. Derive, do not store

If a value can be computed from props or existing state during render, compute it. Do not `useState` it and `useEffect` it into sync.

```tsx
// BAD — derived state stored in useState
const [fullName, setFullName] = useState("");
useEffect(() => setFullName(`${firstName} ${lastName}`), [firstName, lastName]);

// GOOD — derived inline
const fullName = `${firstName} ${lastName}`;
```

If the derivation is expensive, take the rest of the rule on memoization (rule 11). Never `useEffect` to set state from other state.

## 6. No `useEffect` for events

If the work is "respond to user action," put it in the handler. If it is "respond to data changing," consider whether it should be derived first (rule 5). `useEffect` is for syncing with an _outside_ system: subscriptions, timers, focus, imperative DOM, network on mount. Not for chaining state, not for "do X when prop Y changes" if you can just compute it.

For a named callback owned by a component and used by an effect (for example,
a browser event listener), declare the callback in the component body rather
than inside the effect. This keeps the component's behavior visible together and
makes the effect's setup/cleanup responsibility clear. Use `useCallback` when
the callback is an effect dependency and a stable identity avoids unnecessary
teardown/re-subscription; include its actual dependencies. Do not blanket-wrap
every component function in `useCallback`. Small helpers used only during the
effect's setup may remain inside the effect when that improves clarity.

```tsx
function OnlineStatus() {
    const [value, setValue] = useState<string | null>(null);
    const handleStorage = useCallback((event: StorageEvent) => {
        if (event.key === "status") setValue(event.newValue);
    }, []);

    useEffect(() => {
        window.addEventListener("storage", handleStorage);
        return () => {
            window.removeEventListener("storage", handleStorage);
        };
    }, [handleStorage]);

    return <span>{value ?? "Waiting for another tab"}</span>;
}
```

## 7. Prefer plain function components

Write components as plain functions with explicit prop types.

```tsx
// BAD
export const StatusBadge: React.FC<Props> = ({ variant, children }) => { ... }

// GOOD
export function StatusBadge({ variant, children }: Props) { ... }
```

`React.FC` remains a supported React type; it is not deprecated, and current
React declarations do not implicitly add `children`. This guide prefers plain
functions because they avoid an unnecessary component-type annotation and make
the props contract explicit. Treat this as a local style preference, not an API
deprecation or a reason to mechanically rewrite existing components.

## 8. Prefer named exports where they fit the project

Named exports can improve navigation and refactoring in multi-component
modules. Default exports are also supported and common in route modules or
framework conventions; follow the repository's established public API.

```tsx
// BAD
export default function MyComponent() { ... }

// GOOD
export function MyComponent() { ... }
```

## 9. Avoid unnecessary wrappers

Return the smallest semantic tree that expresses the layout and behavior. A
wrapper is appropriate when it provides layout, grouping, styling, semantics,
or an integration boundary; avoid empty wrappers added without a purpose.

```tsx
// BAD
return (
    <div>
        <span>{label}</span>
        <Badge>{count}</Badge>
    </div>
);

// GOOD — return what you need, nothing extra
return (
    <>
        <span>{label}</span>
        <Badge>{count}</Badge>
    </>
);
```

Fragments are useful when grouping is needed without adding a DOM node.

## 10. Semantic HTML before ARIA

`<button>` not `<div onClick>`. `<a href>` not `<span onClick>`. `<nav>`, `<main>`, `<header>`, `<footer>` before `aria-*.` Semantic elements come with keyboard handling, screen reader semantics, and focus management for free. ARIA is for the gaps semantic HTML cannot cover.

If the project enforces `prefer-shadcn-elements`, defer to that skill first.

## 11. No premature memoization

Do not add `useMemo`, `useCallback`, or `React.memo` "in case." Add them when
profiling or a concrete identity contract calls for them. When the React
Compiler is enabled and supported by the installed toolchain, it can reduce the
need for manual memoization; otherwise follow measured needs and project
conventions.

The exceptions are real:

- A value passed to a `React.memo`-wrapped child that does referential equality.
- A referentially stable identity required by a hook dep array (rare).
- A genuinely expensive computation over a large dataset, measured.

If you do memoize because of a memoized child, memoize the _whole_ chain (the function with `useCallback`, the object with `useMemo`). Half-memoization is worse than no memoization.

## 12. Inline literals are fine — except when they aren't

A fresh array, object, or function literal in JSX props is only a problem when the consumer is `React.memo`-wrapped. Otherwise it is invisible noise to optimize. Do not pre-emptively write `useCallback` "to be safe." That is the same trap as rule 11.

```tsx
// Fine — child is not memoized, identity churn is invisible
<Table rows={items.map(transformItem)} />

// Bad — child is memoized, fresh array breaks it
<MemoizedTable rows={items.map(transformItem)} />
```

## 13. Choose keys that preserve the intended identity

Use stable unique IDs for lists that can be inserted, removed, sorted, or
filtered. An index key can be correct for a fixed list whose order and membership
never change; never generate keys randomly.

```tsx
// BAD
{
    items.map((item, i) => <Row key={i} item={item} />);
}

// GOOD
{
    items.map((item) => <Row key={item.id} item={item} />);
}
```

## 14. Handle loading, error, and empty explicitly

Data-backed screens should present intentional loading, error, and empty states
when those states are possible. Match the treatment to the product and data
source; do not add artificial branches for states the architecture excludes.

- **Loading** uses the project's established treatment. A matching skeleton can
  prevent layout shift; a progress indicator or concise status can be clearer.
- **Error** shows actionable, user-safe copy. Keep stack traces, raw server
  messages, and sensitive diagnostics in appropriately protected logs; do not
  assume `Error.message` is safe to expose.
- **Empty / not-found** is its own state when the resource can legitimately not exist. If the page cannot meaningfully distinguish "not found" from "failed to load", collapse them.
- Choose state shapes that prevent impossible combinations. Use a discriminated
  union when the states are mutually exclusive or carry different payloads; use
  a shared object when fields genuinely exist in every state.

    ```tsx
    type State = { status: "loading" } | { status: "error"; error: Error } | { status: "not-found" } | { status: "ready"; user: User };
    ```

Use early returns or a `switch` to make transitions clear. Derive view-only
values rather than storing duplicates.

## 15. Put logic at the boundary that owns it

Use the framework's route/data mechanism or the project's service/data layer
when it owns fetching, caching, validation, or authorization. A component may
own small presentation derivations and interaction state; a focused Effect can
be appropriate for synchronizing with an external system or data in a
client-only app. Do not extract one-off layers just to satisfy a style rule, and
never put server authorization in the UI.

## 16. Strict TypeScript

Prefer strict TypeScript, narrow unknown values, and avoid assertions that hide
real errors. Use `@ts-expect-error` with a reason only for a known intentional
type-system gap; do not suppress errors to make a check pass. Choose enums or
literal unions according to project conventions and emitted/runtime needs.

```tsx
// BAD
const status: any = getStatus();

// GOOD
const status = getStatus();
if (status.kind === "error") { ... }  // narrows when the branch shapes differ
```

## 17. Keep state updates explicit and immutable

Do not mutate props or objects/arrays currently held in React state. Return a
new state value or use the immutable-update mechanism already adopted by the
project. Mutation of a local temporary is fine; refs and external mutable
systems are also intentionally imperative and do not themselves trigger a
render. Calling a callback such as `onChange(items)` is not mutation by itself.

## 18. Co-locate by feature; keep types in sibling files

Put named type declarations in a sibling `<module>.types.ts` file rather than
inside the implementation file. Keep that types file beside its owning module,
not in a distant global type tree. For example, `auth-store.ts` and
`auth-store.types.ts` stay together in the auth store folder. Components, hooks,
tests, and styles should likewise remain co-located with the feature they
belong to. This keeps implementation files focused without scattering a
feature across unrelated directories.

## 19. Controlled vs uncontrolled — be deliberate

In a controlled component, the parent supplies the current value and receives
change requests through a callback. In an uncontrolled component, the component
or native control owns the current value and may accept an initial/default
value. Choose based on who needs to coordinate or persist the state; document
mixed modes and reset semantics in the API rather than assuming one mode fits
every primitive.

## 20. Accessibility is not a checklist at the end

Build keyboard operation, focus behavior, and accessible names into interactive
features. Provide text alternatives for meaningful images and empty alternatives
for decorative ones; label form controls. Verify text, component, and focus
contrast against the applicable WCAG 2.2 criteria rather than applying one
contrast ratio to every color. Mouse-only interactions are a defect.

## 21. Keep component APIs coherent

Prefer composition when it expresses the UI more clearly, and use props for
meaningful state, behavior, or supported variants. Avoid overlapping or
unbounded props that make combinations difficult to understand.

```tsx
// BAD — every new use case is a new prop
<Button variant="primary" size="lg" icon="check" loading />

// GOOD — composition handles the use case
<Button size="lg">
  <CheckIcon /> Confirm
</Button>
```

Keep each prop tied to a real contract; do not add speculative options.

## 22. Bake repeated configuration into the component

If a layout class or visual default is repeated at all call sites, consider
whether it belongs in the component. Keep it configurable when callers have
legitimate variations or the component is a general-purpose primitive.

A consumer of `<ItemCard />` should not have to know that the row uses a 6-column grid and the card takes one column of it. That knowledge belongs inside `ItemCard`. A second consumer — a different row, a different grid — should work without re-supplying the layout.

```tsx
// BAD — every caller restates the layout contract
<section className="grid grid-cols-6">
  <AuthorCard className="lg:col-span-1" ... />
  <CategoryCard className="lg:col-span-1" ... />
  <TagsCard className="lg:col-span-2" ... />
  <AttachmentsCard className="lg:col-span-2" ... />
</section>

// GOOD — each card knows its own footprint in the row
<section className="grid grid-cols-6">
  <AuthorCard ... />          // internally: "lg:col-span-1"
  <CategoryCard ... />        // internally: "lg:col-span-1"
  <TagsCard ... />            // internally: "lg:col-span-2"
  <AttachmentsCard ... />     // internally: "lg:col-span-2"
</section>
```

The `className` prop stays for the uncommon override. Reuse without re-supplying.

Repeated values are evidence to inspect, not proof that the caller should lose
control.

## 23. The shape of a finished component

A useful default for a focused component file is:

1. Imports.
2. _Maybe_ an exported type/interface used by other files.
3. The component function.
4. Inside the component: prop destructuring, derived values, helpers, JSX return.
5. Supporting implementation details that belong to this component or feature.
   Keep one-consumer values close when that improves clarity, but use the
   component-scoping, performance, and feature-boundary exceptions above.

If a file is hard to navigate, split along a meaningful feature or ownership
boundary. There is no universal line-count or screen-height threshold.

## 24. Polymorphic rendering: `render`, not `asChild`

If the project uses **base-ui** (`@base-ui/react/*`), the polymorphic element override is the `render` prop:

```tsx
<Button variant="outline" size="sm" render={<Link to="/back" />}>
    Back
</Button>
```

Do not reach for Radix's `asChild`:

```tsx
<Button asChild variant="outline" size="sm">
    <Link to="/back">Back</Link>
</Button>
```

`asChild` does not exist in base-ui; writing it is a porting tell from a Radix codebase, and it produces a type error that the user pays for. The rule is symmetric: in a Radix codebase, use `asChild`, not `render`.
