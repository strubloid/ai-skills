---
name: component-scoped-variables
description: Use when writing or reviewing React components and deciding where component-specific values, helpers, or subcomponents belong. Favors locality while respecting stable identity, performance, testability, framework, and repository boundaries.
---

# Component-specific values: prefer locality, preserve identity when needed

For values used only to render one component—such as columns, options, lookup
logic, and small render helpers—declaring them inside the component can make
ownership easier to see. This is a locality default, not a rule that every
single-consumer value belongs inside a render function or in the same file.

## Why

- **Locality**: a reader sees the variable and the JSX that uses it on the same screen. Less scrolling, less hunting.
- **Refactorability**: keeping a value near its only consumer can make the
  relationship easier to find and change.
- **Honesty about scope**: shared helpers and feature-owned values belong in
  places that reflect their actual ownership, not an arbitrary global bucket.

## Rule

Inside the component when the value is cheap to create and its identity does not
need to remain stable. Follow project conventions for the rest.

```tsx
function StatusTable({ rows }: Props) {
  const columns: Column<Row>[] = [
    { key: "name", label: "Name" },
    {
      key: "status",
      label: "Status",
      render: (r) => <Badge>{r.status}</Badge>,
    },
  ];

  return <Table columns={columns} rows={rows} />;
}
```

Module scope is also appropriate when stable identity or module-level reuse is
part of the design:

```tsx
const COLUMNS: Column<Row>[] = [
  { key: "name", label: "Name" },
  {
    key: "status",
    label: "Status",
    render: (r) => <Badge>{r.status}</Badge>,
  },
];

function StatusTable({ rows }: Props) {
  return <Table columns={COLUMNS} rows={rows} />;
}
```

## When to break the rule

- The value is shared by more than one component in the module.
- The value is `export`-ed and consumed by another file.
- The value is immutable static configuration, expensive to create, or has a
  stable identity contract with a memoized child, external library, or Hook.
- The value is shared by a feature or needs to be tested independently.
- Profiling shows recreating it on render has a meaningful cost. Do not add
  memoization or comments solely to silence a hypothetical concern.

Choose the narrowest scope that preserves clarity and required identity. React
Compiler may memoize eligible code when enabled, but it does not make every
object identity irrelevant to external libraries or explicit contracts.

## Place feature values near their owner

When data or a helper crosses files, put it in the feature or shared module
that owns its contract. Consumer count can help identify scope, but it does not
alone determine whether to extract a module. Consider cohesion, tests,
independent loading, framework conventions, reuse, and how often the contract
is expected to change.

| Concern | Typical location | Check |
|---|---|---|
| Feature-local data or helper | The feature or route module | Keep it local unless separation improves clarity or tests |
| Cross-feature utility | Existing shared utility/module area | Keep dependencies generic; shared code should not import feature code |
| External I/O or integration | Existing service/data-access boundary | Keep I/O separate from static configuration |
| Component behavior | Component or focused hook | Extract when it represents a clear reusable or independently testable behavior |
| Registry helper | Registry's documented source-of-truth location | Avoid a divergent consumer copy |

Keeping a small component beside its only consumer can be convenient. A
separate file is also appropriate when it gives the component a clear
responsibility, improves readability or testing, supports route/code splitting,
or matches project conventions. Do not extract components solely to claim
reusability, and do not force them inline solely because they currently have
one consumer.

## Extract hooks around a clear behavior

Do not make the number of call sites the only extraction threshold. A hook can
be useful with one consumer when it encapsulates a difficult external
subscription, a meaningful state machine, or a testable integration boundary.
Repeated code is not automatically the same abstraction: compare semantics and
error behavior before sharing it. For server data, follow the existing
framework/data layer rather than moving fetching into a custom hook by default.
