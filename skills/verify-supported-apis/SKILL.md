---
name: verify-supported-apis
description: Use before adding or changing any library/framework API, component, prop, type, option, or browser feature. Verify it against the installed version and official versioned docs; never introduce a deprecated or removed API.
---

# Verify supported APIs before implementation

Use this skill before writing code that relies on a dependency, framework,
platform API, component, prop, type, or option whose availability or status may
vary by version. The goal is to use a supported API in the target project, not
merely code that happens to compile.

## Required verification

1. **Identify the exact target version.** Check the project's manifest and
   lockfile, then confirm the installed package version when dependencies are
   present. Do not select documentation by `latest` when the project uses a
   specific version.
2. **Inspect local declarations and diagnostics.** Check the installed type
   declarations and relevant compiler/linter/editor diagnostics for
   `@deprecated` markers. A successful typecheck does not establish that an API
   is supported.
3. **Check the maintainer's official source.** Verify status and replacement in
   version-appropriate API docs, migration guides, changelogs, or release notes.
   Prefer migration guidance that specifically names the deprecated API and its
   replacement.
4. **Choose the supported replacement before coding.** Do not introduce,
   preserve, or copy a deprecated/removed API from an example, a neighboring
   file, memory, or generated answer. Do not suppress a deprecation diagnostic.
   If there is no supported replacement that preserves the required behavior,
   explain the limitation and ask before choosing a behavior-changing
   alternative.
5. **Verify the final implementation.** Re-run focused lint/type checks and
   inspect diagnostics on every newly used API, including APIs passed through
   JSX or helper components. Confirm the replacement preserves the requested
   behavior.

## Status language

- Call an API **deprecated** only when the installed declaration or official
  maintainer documentation marks it deprecated; name the affected version and
  documented replacement.
- Call it **removed** only when it is unavailable in the target version.
- Describe a supported but discouraged pattern as **not recommended**, not
  deprecated.
- If local declarations and official documentation disagree, report the
  version boundary and follow the target project's installed toolchain unless
  the official migration guide states otherwise.

## Example

If the installed declaration marks a chart component deprecated and names a
`shape` prop or per-datum `fill` value as its replacement, do not use that
component just because other project files still do. Check the installed
library's migration guide, apply the matching replacement, then typecheck and
lint the edited file.
