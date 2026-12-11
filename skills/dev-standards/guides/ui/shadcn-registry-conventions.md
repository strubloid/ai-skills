---
name: shadcn-registry-conventions
description: Use when creating, editing, or reviewing shadcn/ui registry components (files under registry/ that ship through a registry.json, or anything copied into a consumer's components/ui/). Covers the registry model, neutral token-driven defaults, className passthrough via cn(), and the override-prop pattern for opinionated bits. Use ONLY for shadcn-style components, not for unrelated Tailwind or React UI work.
---

# shadcn/ui registry rules

## Mental model

A shadcn registry component is **source code that gets copied verbatim** into
the consumer's app via the shadcn CLI. It is not an npm package. The consumer
owns the file the moment it lands in `components/ui/`.

Consequence: **the registry component must not bake any specific app's look
in.** Whatever renders at runtime is whatever the consumer has in their
`globals.css` (CSS variables like `--primary`, `--destructive`, `--background`)
and `tailwind.config` (token extensions). If the consumer's tokens say
`bg-primary` is sky-blue, the component renders sky-blue. If they say it is
garish pink, it renders garish pink. That is the consumer's choice, not the
component's.

This is the whole reason two apps can drop the same component into wildly
different design systems without fighting `!important`.

## Hard rules

1. **Every component accepts `className` and passes it through `cn(...)` LAST.**
   Tailwind class ordering means later wins on conflict, so the consumer's
   classes must come after the component's defaults. Pattern:

   ```tsx
   export function Thing({ className, ...props }: React.ComponentProps<"div">) {
     return (
       <div
         className={cn(
           "rounded-md border bg-background text-foreground",
           className,
         )}
         {...props}
       />
     )
   }
   ```

2. **Forward `...props` and standard HTML attributes.** The component extends
   the underlying element's props (`React.ComponentProps<"div">`,
   `React.ComponentProps<"input">`, etc.) so `id`, `aria-*`, `data-*`,
   event handlers, and refs all flow through untouched.

3. **For opinionated styling that consumers may reasonably want to override,
   expose explicit props with neutral defaults.** Do not force them to
   fight `className` for things that have a clear semantic meaning.
   Reference pattern: a shared input component with `textColor`, `borderColor`,
   and `inputBackgroundColor` overrides. Defaults stay neutral, props are
   typed as `string` (Tailwind class names), and the prop's class is composed
   alongside — not instead of — the consumer's `className`.

4. **Preserve the original visual identity.** When refactoring an existing
   component, do not strip decorative layers (gradient backgrounds,
   overlay divs, marker halos, pill colors, status color defaults) just
   because they don't read as "pure token-driven". The user's design intent
   for the original look is authoritative. Add extension points; do not
   unilaterally rewrite the look.

5. **Comments must earn their place.** Keep registry comments consumer-agnostic
   and limited to non-obvious intent, constraints, or public contracts. Follow
   the canonical
   [`comment-why-not-what`](../maintenance/comment-why-not-what.md) guide; do
   not add comments that merely narrate the implementation.

## Soft guidance — defaults

Prefer design tokens (`bg-background`, `text-foreground`, `text-muted-foreground`,
`border-input`, `border-destructive`, `ring-primary/30`, `bg-accent`) for new
code so the component rethemes with the consumer's palette. But this is a
default, not a hard ban — if a component has an established visual identity
that uses specific colors (e.g. a map component's status palette and gradient
backdrop), keep it. Status semantics belong on props
(`variant="destructive"`), not baked-in palettes, but the *existing* look
must not be removed without the user's say-so.

For Tailwind v4 descendant styling in registry markup, prefer built-in variants
when they express the selector. For example, use
`**:data-[sticky-header=true]:sticky` instead of the equivalent
`[&_[data-sticky-header=true]]:sticky`. Reserve arbitrary variants for custom
selectors that cannot be expressed with built-in variants; see
[`tailwind-canonical-utilities`](../web/tailwind-canonical-utilities.md).

## Review checklist

When reviewing an existing component (or your own draft) against the target registry:

- [ ] Does it accept and forward `className` as the last argument to `cn(...)`?
- [ ] Are the defaults tokens (`bg-background`, `text-foreground`, etc.) — no hardcoded palette colors?
- [ ] Does it spread `...props` onto the underlying element?
- [ ] Are opinionated visual choices either (a) overridable via `className` or (b) exposed as typed props with neutral defaults?
- [ ] Does it avoid app-specific branding (no `text-[app]-...`, no logo colors, no flag indicators, no per-status color palettes)?
- [ ] Does it use `data-slot` where the consumer's tooling expects it (e.g. `data-slot="input"`)?

## What "loud consumer-app look" means and how to avoid it

If a previous app using these components ended up looking loud (many
distinct colors, status flags, badges everywhere), that look came from
**the consumer app's tokens and the per-instance classes it passed**, not
from the registry components themselves. The way to keep the next-gen
frontend clean is:

- Keep registry defaults neutral. A `Badge` should default to a muted
  surface, not a saturated status color. Status semantics are a prop
  (`variant="destructive"`), not a baked-in palette.
- When a status *does* need color, drive it from a token (`bg-destructive`,
  `text-destructive-foreground`) so swapping the token retheme's every
  consumer at once.
- Never hardcode a color that maps to a specific business meaning in
  one app (e.g. "this exact green means approved in [app]").
  If a status needs a color, parameterize it.

## Don't merge two registry helpers into one

The shadcn-ui registry publishes separate files at separate paths
(`@/lib/helpers/env.ts`, `@/lib/helpers/is-below-sm.ts`, `@/hooks/use-mobile.ts`,
etc.). Each file's path and exports are part of the consumer's import
contract. If a shadcn-regenerated file (`components/ui/sidebar.tsx`) imports
`useIsMobile` from `@/hooks/use-mobile`, the path and export are fixed.

When consolidating two helpers ("merge `useIsBelowSm` and `useIsMobile` into
a single `useMatchMedia`"), the merged file replaces both source files. The
shadcn-regenerated consumer still imports from the old path → the build
breaks. The fix is one of:

- Restore the old file as a re-export shim from the new location:

  ```ts
  // src/hooks/use-mobile.ts (shim, not the original)
  export { useIsMobile } from "@/hooks/use-match-media";
  ```

- Or, more honestly, just don't merge them. The two helpers look the same
  to you but the shadcn-regenerated file is a third consumer you didn't see.
  Leave them as two files.

The rule: when a refactor would remove a path or export that a shadcn-
regenerated file imports, **don't remove it**. Either preserve the path
with a re-export shim, or leave the helper alone.
