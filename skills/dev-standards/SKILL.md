---
name: dev-standards
description: Use for implementation, code review, refactoring, testing, and modernization work in projects that use this standards collection. Routes work through focused topic guides to the relevant detailed standards and official Modern Web Guidance without loading every rule for every task.
---

# Development Standards

This is the entry point for the standards in this collection. It combines the
project's durable engineering preferences with specialist skills and Google's
official Modern Web Guidance corpus. Use it to find the right guidance; do not
turn it into a checklist that rewrites every file.

## Working flow

### Mandatory guardrail for shadcn UI work

Before any UI or frontend change in a shadcn project, load and follow
[`guides/ui/prefer-shadcn-elements.md`](guides/ui/prefer-shadcn-elements.md).
Never edit generated primitive files directly under `src/components/ui/`.
Implement page-specific styling and behavior through app-level composition,
wrappers, or project-local components instead. Add a primitive variant only when
the user explicitly asks to change that shared primitive.

### Mandatory Tailwind utility verification

Whenever writing, editing, or reviewing Tailwind utility classes or related
diagnostics, load and follow
[`guides/verify-tailwind-utilities/SKILL.md`](guides/verify-tailwind-utilities/SKILL.md)
and [`guides/web/tailwind-canonical-utilities.md`](guides/web/tailwind-canonical-utilities.md).
Check classes against the installed Tailwind version and official docs. Treat a
canonical-class suggestion as a style recommendation, not a deprecation; use the
canonical equivalent in the edited code when it is supported and behaviorally
equivalent. Do not run a broad class-name sweep unless requested.

### Typed API response boundaries

Give every `apiClient.request<T>` call an endpoint-appropriate response type.
Use the project’s typed collection envelope for list endpoints, a payload type
for entity responses, and `void` when the response body is intentionally unused.
Do not use `request<unknown>` and then assert a shape downstream when the
endpoint contract is known. Reserve `unknown` for genuinely dynamic or
untrusted values that are validated and narrowed before use; never replace it
with `any` or an unchecked cast.

1. **Understand the task and target project.** Read the relevant code, callers,
   configuration, and nearby examples. Identify the framework, runtime, browser
   support policy, and installed UI or test libraries before choosing a pattern.
   For volatile APIs, deprecation status, security-sensitive behavior, or claims
   about what is current, follow
   [`guides/source-verification.md`](guides/source-verification.md) before
   implementation; do not rely on model memory or an undated snapshot.
2. **Choose the smallest set of standards.** Start with the matching topic
   overview in [`guides/`](guides/), then read only the linked detailed guide or
   guides that match the task. The original individual skill content is kept as
   detailed guides under this entry point, grouped by concern. Do not load all
   of them for a focused change.
   Whenever a task reads, writes, reviews, or runs Bruno collection files
   (`.bru`), always read and follow
   [`guides/workflow/bruno.md`](guides/workflow/bruno.md), including when the
   Bruno request is part of a broader feature or API task.
3. **Treat stack-specific standards as conditional.** Apply a guide only when
   the target project uses that stack or the task matches its scope.
4. **For browser-platform work, use the official web guidance first.** For
   browser-facing HTML, CSS, or client-side JavaScript, consult the
   `modern-web-guidance` skill before choosing APIs or patterns. Search and
   retrieve the relevant guide, check the target project's browser policy and
   Baseline support, then apply its framework-compatible guidance and fallbacks.
   The upstream workflow and full guide corpus are kept together in
   `guides/modern-web-guidance/`. Consult its `SKILL.md`, verifying current
   commands and claims against the live official docs as described in
   `source-verification.md`; its `guides/` folder is an offline snapshot. If the
   CLI or network is unavailable, use the matching bundled guide by ID, label it
   as a snapshot, and verify volatile details against installed declarations or
   official documentation when possible.
5. **Respect the target project's conventions.** The existing architecture,
   installed dependencies, lint rules, and user requirements take precedence
   over a generic preference unless they conflict with correctness, security,
   accessibility, or an explicit project requirement.
   For any new or changed API, type, or option, check the installed version and
   confirm it is not marked deprecated in declarations, compiler/linter output,
   or official docs. Resolve diagnostics with the semantically correct
   replacement; do not silence them or rely on remembered or stale guidance.
   For patterns, verify whether current official guidance recommends or
   discourages them instead of calling a style preference a deprecation. See
   `source-verification.md` and `modern-idiomatic-code`.
   Before adding or changing a version-sensitive API, component, prop, type, or
   option, also load and follow
   [`../verify-supported-apis/SKILL.md`](../verify-supported-apis/SKILL.md).
6. **Make the requested change, not a standards sweep.** Preserve behavior and
   existing names. Keep unrelated improvements separate. For broad modernization,
   inspect and verify findings before changing code.
7. **Verify and report.** Run checks appropriate to the change, review the final
   diff, and distinguish required fixes from optional improvements.

## Guide map

- [`web-and-frontend.md`](guides/web-and-frontend.md) — browser platform,
  accessibility, React, async UI, Tailwind, and component primitives.
- [`tailwind-canonical-utilities.md`](guides/web/tailwind-canonical-utilities.md)
  — canonical Tailwind v4 utilities and selector variants; preserve arbitrary
  values when no equivalent canonical utility exists.
- [`application-architecture.md`](guides/application-architecture.md) — new app
  foundations, rendering/data flow, state ownership, security, accessibility,
  performance, and end-to-end verification.
- [`language-and-architecture.md`](guides/language-and-architecture.md) —
  TypeScript/JavaScript, mapping, module boundaries, and class decisions.
- [`ui-and-design-systems.md`](guides/ui-and-design-systems.md) — shadcn
  composition, registry components, data-heavy layouts, and filtering patterns.
- [`testing-and-maintenance.md`](guides/testing-and-maintenance.md) — behavior
  tests, safe in-place edits, and comments that explain intent.
- [`repository-workflow.md`](guides/repository-workflow.md) — environment-file
  privacy, Git safety, and commit-message conventions.
- [`workflow/bruno.md`](guides/workflow/bruno.md) — generic Bruno collection
  authoring, execution, API discovery, and credential handling; required for
  every task involving Bruno files.
- [`security.md`](guides/security.md) — trust boundaries, authorization,
  injection, secrets, and dependency security.
- [`source-verification.md`](guides/source-verification.md) — how to verify
  current practices, version-specific APIs, deprecations, and compatibility.
- [`../verify-supported-apis/SKILL.md`](../verify-supported-apis/SKILL.md) — a
  mandatory pre-implementation gate for checking APIs against installed
  declarations and official versioned migration guidance.
- [`guides/verify-tailwind-utilities/SKILL.md`](guides/verify-tailwind-utilities/SKILL.md)
  — verify Tailwind utilities against the installed version and distinguish
  canonical-class suggestions from actual deprecations.

## Scope and precedence

- Apply `protect-env-files` on every request that could expose environment or
  credential files. Never read or print their contents.
- For edits to existing files, use `modify-in-place` unless the user explicitly
  requests a broader rewrite or reorganization.
- Keep Git read-only unless the user explicitly requests the specific Git
  mutation in the current turn.
- For an existing file, use the smallest in-place change that satisfies the
  request. Reorganization is appropriate when the user asks for it, as they did
  for this standards collection.
- Use Modern Web Guidance for current browser-platform knowledge; use local
  specialist skills for this collection's additional preferences. If they
  overlap, retain both by applying the browser guidance to the platform behavior
  and the local skill to project structure and workflow.
- Do not assume every consumer is React, Tailwind, shadcn, Zustand, or TypeScript.
  Confirm the target stack before activating stack-specific guidance.
- Distinguish an API actually marked deprecated/removed from a local preference,
  an older pattern that is merely discouraged, or an approach with compatibility
  trade-offs. Use precise language and cite the source/version for claims.
- For version-sensitive recommendations, use the source-verification workflow
  before editing and include the relevant source in the final explanation when
  the decision is non-obvious or materially affects compatibility.

## Keeping the upstream corpus current

The bundled Modern Web Guidance files are an upstream snapshot; source and
revision are recorded in [`UPSTREAM.md`](UPSTREAM.md). Keep them unmodified.
When refreshing the snapshot, update that metadata and review the change. Keep
user-specific standards in the categorized guides in this directory. Re-add or
update this skill with the standard Skills CLI in each agent that uses it.
