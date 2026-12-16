---
name: verify-tailwind-utilities
description: Use whenever writing, editing, or reviewing Tailwind utility classes, variants, or Tailwind diagnostics. Verify utilities against the installed Tailwind version and official docs; prefer supported canonical classes without mislabeling suggestions as deprecations.
---

# Verify Tailwind utilities

Use this skill for Tailwind class changes and diagnostics. Choose classes based
on the project's installed Tailwind version and the intended CSS behavior, not
memory or a class list from a different version.

## Required checks

1. Read the Tailwind version from the project manifest and confirm the installed
   version when dependencies are available.
2. Verify an uncertain utility or variant in the official Tailwind docs for the
   project's major version. Check the generated declaration or compiler/linter
   diagnostics when useful.
3. If the editor or linter suggests a canonical class, verify that it has the
   same CSS behavior and is supported by the installed version before using it.
   Prefer the canonical form for new or edited classes when behavior is
   equivalent.
4. Distinguish a canonical/style suggestion from a deprecation. A message such
   as “class X can be written as Y” does not mean X is deprecated. Use
   “deprecated” only when the installed package or official Tailwind docs mark
   the utility or API as deprecated.
5. Replace the specific class being edited. Do not perform a broad class-name
   sweep unless the user asks for one.
6. Run targeted lint and the project's relevant build/type checks to confirm the
   class is recognized and the change compiles.

For Tailwind v4 canonical spacing classes, selectors, and `cn()` conflicts,
also follow the focused
[`../web/tailwind-canonical-utilities.md`](../web/tailwind-canonical-utilities.md)
guide.
