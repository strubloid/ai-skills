# Verify current practices and API status

Use this workflow before choosing a version-sensitive API, framework pattern,
platform feature, tool command, or dependency. Its purpose is to ground code
changes in current, project-compatible evidence rather than model memory.

## Evidence hierarchy

Use the strongest source that answers the question:

1. **The target project** — lockfiles, installed package versions, runtime and
   compiler versions, `.d.ts` declarations, generated API docs, linter/compiler
   diagnostics, configuration, and existing architecture. This establishes what
   this project can use and what it actually flags.
2. **The official source for the exact dependency/runtime version** — product
   documentation, API reference, migration/upgrade guide, release notes, and
   deprecation notices. Prefer version selectors or versioned URLs over `latest`
   when the project is pinned to an older major.
3. **Standards and compatibility sources** — the relevant standards body/spec
   (for example WHATWG, W3C, ECMA-262, IETF RFCs), plus browser compatibility
   sources such as MDN and Web Platform Baseline data for web features.
4. **Maintained expert guidance and secondary material** — useful for discovering
   options and pitfalls, but verify material claims against the sources above.

AI documentation tools such as Context7 or a vendor's documentation MCP can
retrieve targeted, version-aware material efficiently. Treat them as retrieval
tools, not as the authority: confirm the source repository/maintainer and exact
version, then follow the linked official documentation. A community answer, code
snippet, search-result summary, benchmark, or generated answer is not proof by
itself.

## Workflow

1. Identify the exact stack and versions from project files and the lockfile.
   Do not infer them from a familiar folder structure or from current `latest`
   documentation.
2. State the question being verified: API availability, deprecation status,
   behavior, browser support, migration path, security property, or convention.
3. Search the official docs and release/migration notes for that version. For a
   typed package, inspect its installed declarations and the editor's
   deprecation metadata; a passing typecheck alone does not prove an API is not
   deprecated.
4. For browser features, check the project's stated support policy. If there is
   no policy, ask or use the project's existing build targets; do not silently
   assume support for the newest browser feature. Check Baseline/MDN data and
   the guide's fallback or progressive-enhancement requirements.
5. Compare documentation against the installed toolchain. When sources disagree,
   explain the version boundary and choose the supported option for this project.
   Never suppress a deprecation warning or type error just to preserve a
   preferred pattern.
6. Apply only what the task needs, then run relevant typecheck, lint, tests, or
   runtime checks. Static analysis does not prove behavioral correctness.
7. For non-obvious recommendations, report the source URL and applicable
   version/status. If the source could not be reached, say that verification was
   unavailable and do not present a remembered claim as verified fact.

## Use precise status language

Do not use “deprecated,” “obsolete,” or “old way” as synonyms for “I prefer
another style.” Classify what the evidence says:

- **Deprecated** — the maintainer/spec explicitly marks the API deprecated;
  record the affected version and recommended replacement, if any.
- **Removed** — the target runtime/library version no longer supports it.
- **Discouraged / not recommended** — current official guidance advises against
  it, but it remains supported. Explain the actual drawback.
- **Compatibility-limited / experimental** — specify the project's support gap
  or volatility and use the documented fallback where required.
- **Project preference** — a local convention, not a universal technical rule.
- **Context-dependent** — there is no generally superior choice; explain the
  trade-off and choose what best fits the project's requirements.

An API being old does not make it deprecated; an API being new does not make it
the best choice. Prefer stable, supported, interoperable solutions that meet the
task's constraints. Avoid blanket rules such as “always use the newest API,”
“never use callbacks,” or “rewrite every legacy-looking pattern.”

## Reliable places to check

Use the source owned by the relevant project; these are starting points, not an
exhaustive list:

- **Web-platform implementation patterns for coding agents:** [Google Chrome
  Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance),
  its [guide catalog](https://developer.chrome.com/docs/modern-web-guidance/guides.md.txt),
  and [upstream repository](https://github.com/GoogleChrome/modern-web-guidance).
  Search and retrieve the focused guide before writing browser-facing HTML, CSS,
  or client-side JavaScript. For broad web modernization, its `legacy-scan` is a
  useful high-confidence aid; verify findings in context because it covers only
  the deterministic subset of its guide catalog.
- **Cross-browser web support:** [Web Platform Baseline](https://web.dev/baseline),
  [MDN compatibility data](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility),
  and the [WebDX web-features project](https://github.com/web-platform-dx/web-features).
  Baseline summarizes interoperability; it does not replace accessibility,
  device, assistive-technology, security, or product testing.
- **React:** [react.dev](https://react.dev/), the [React team's release blog](https://react.dev/blog),
  [app/framework guidance](https://react.dev/learn/creating-a-react-app),
  [React Compiler docs](https://react.dev/learn/react-compiler), the current
  [`forwardRef` API status](https://react.dev/reference/react/forwardRef), and
  the exact installed `react` / `@types/react` declarations.
- **TypeScript:** [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/),
  [release notes](https://www.typescriptlang.org/docs/handbook/release-notes/overview.html),
  including [TypeScript 6.0 migration/deprecations](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html),
  and the project's compiler version/configuration. Do not apply a major-version
  migration recommendation to a project that has not adopted that version.
- **Node.js:** [versioned Node.js documentation](https://nodejs.org/docs/latest/api/)
  and its [deprecation index](https://nodejs.org/api/deprecations.html); select
  the documentation matching the runtime the project supports.
- **Other libraries/frameworks:** their official documentation, changelog,
  migration guide, and the installed package declarations. For web framework
  and package docs, an available docs MCP (for example Context7) can help locate
  the right version faster; validate against the official source.
- **Frontend testing:** current [Vitest guides](https://vitest.dev/guide/),
  [Vitest Browser Mode](https://vitest.dev/guide/browser/), and the Testing
  Library docs. Confirm the installed Vitest and companion-package major
  versions; related integrations can have different compatibility ranges.
- **Security:** the project's threat model and official security advisories,
  vendor security guidance, and relevant [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/).

## Source freshness and snapshots

This repository contains a pinned Modern Web Guidance snapshot in
`modern-web-guidance/`. It is a useful offline fallback, not a guarantee that a
volatile API or compatibility fact is still current. Check its revision in
[`../UPSTREAM.md`](../UPSTREAM.md), prefer the live upstream search for active
web work, and refresh the vendored snapshot intentionally when bringing in
upstream changes. Never change files inside the vendored guide corpus to apply
local preferences.

For the current live-retrieval workflow, use
[`modern-web-guidance/SKILL.md`](modern-web-guidance/SKILL.md). If its CLI
instructions and the official current docs disagree, follow the live official
instructions and update this local workflow rather than repeating stale flags.
The current official CLI examples use `npx modern-web-guidance@latest search "<focused query>"`
and `npx modern-web-guidance@latest retrieve "<guide-id>"`; verify flags in the
live docs before adding version pins or other options.

## Research checked

The source map and workflow were checked on 2026-12-01 against the linked live
documentation. Re-check those references during relevant work; this date records
when the map was reviewed, not a promise that any linked API remains unchanged.
