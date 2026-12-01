# Secure application development

Use this guide when changing authentication, authorization, user-controlled
data, network boundaries, persistence, secrets, or dependencies. Security
controls depend on the framework and deployment model: inspect those first and
verify exact APIs with official docs and current advisories.

## Identify trust boundaries before coding

Treat user input, URL/query data, uploaded files, browser storage, network
responses, third-party services, and `postMessage` payloads as untrusted until
validated for the operation that consumes them. TypeScript types describe
compile-time expectations; they do not validate runtime data. Validate at
boundaries with the project's runtime schema/parser, then keep the validated
shape through the application.

Input validation answers “is this value allowed here?” Output encoding or
sanitization answers “how can this value be used safely in this output
context?” Neither substitutes for the other.

## Rendering and injection

- Prefer framework-escaped text rendering and safe APIs such as `textContent`.
  Do not insert untrusted values into executable HTML, JavaScript, CSS, SQL,
  shell commands, or template source.
- Use raw HTML only when the feature requires rich HTML. Sanitize with a
  maintained, context-appropriate library before the unsafe sink; keep it
  updated, and do not mutate sanitized content afterward.
- URL encoding protects a URL component, not an arbitrary URL. Validate schemes
  and, where relevant, allowed origins/destinations before navigation, fetch,
  redirects, resource loading, or form submission.
- Avoid dynamic code execution (`eval`, `new Function`, string timers) and
  unsafe DOM escape hatches. A Content Security Policy is defense in depth,
  not a replacement for safe rendering.
- In React, JSX text is escaped by default. Treat `dangerouslySetInnerHTML`,
  URL-bearing props, direct DOM writes, dynamic prop spreads from untrusted
  objects, and server/client serialization as security-sensitive boundaries.

## Identity, permissions, and sessions

- Distinguish authentication (who is signed in) from authorization (what that
  identity may do). Enforce authorization on the server for every protected
  request/resource; client route guards and hidden buttons are only UX.
- Prefer maintained framework or identity-provider solutions for login, OAuth,
  OIDC, passkeys, password storage, session rotation, and recovery. Do not
  invent a cryptographic protocol or copy an outdated tutorial.
- Do not trust roles, tenant IDs, resource ownership, or permission claims
  supplied by the client without server-side verification.
- Use the framework's session/cookie and CSRF protections. Cookie attributes,
  token storage, and CSRF strategy depend on the credential transport and
  deployment; follow the framework and OWASP guidance rather than applying a
  universal `localStorage`/cookie rule.
- Keep authentication material out of URLs, logs, browser bundles, and data
  passed to client components unless intentionally public.

## Backend and integration boundaries

- Use parameterized queries or the database library's safe query API; do not
  concatenate untrusted values into SQL/NoSQL commands.
- For server-side requests whose destination depends on input, defend against
  SSRF with fixed destinations or strict destination/redirect allowlists and
  network controls. Validate path/query inputs independently.
- Treat uploaded files as hostile: enforce size/type limits on the server,
  validate content rather than trusting the filename or client MIME type, and
  store/serve them according to the threat model.
- Return only the fields the caller is authorized to receive. Apply the same
  rule at SSR/RSC and API serialization boundaries.
- Do not expose secrets in client-prefixed environment variables, public
  config, source maps, logs, error pages, or sample files. Follow
  [`protect-env-files`](workflow/protect-env-files.md) before inspecting any
  credential-like file.

## Dependencies and operational security

- Respect the lockfile and package manager. Before adding a dependency, check
  whether the platform or existing stack already provides the capability.
- For a dependency change or visible security concern, inspect maintained
  package provenance, current release/security advisories, license policy, and
  the project's audit tooling. Report specific evidence, not hypothetical
  supply-chain concerns.
- Avoid returning internal stack traces or secrets to users. Preserve useful
  server-side diagnostics while keeping logs free of passwords, tokens, and
  unnecessary personal data.
- Add regression coverage for authorization boundaries, unsafe rendering, or
  data isolation when those behaviors are changed. Test denial paths as well as
  successful access.

## Authoritative references

- [OWASP Cross-Site Scripting Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP JavaScript and TypeScript Security](https://cheatsheetseries.owasp.org/cheatsheets/JavaScript_and_TypeScript_Security_Cheat_Sheet.html)
- [OWASP React Security](https://cheatsheetseries.owasp.org/cheatsheets/React_Security_Cheat_Sheet.html)
- [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP Vulnerable Dependency Management](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerable_Dependency_Management_Cheat_Sheet.html)

These are starting points, not substitutes for the target framework's security
documentation, current release advisories, or an application-specific threat
model. Checked against current OWASP and React references on 2026-12-01.
