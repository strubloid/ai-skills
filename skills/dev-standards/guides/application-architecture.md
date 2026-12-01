# Modern application architecture

Use this guide when starting a substantial application or feature, choosing a
framework/rendering model, or connecting UI to backend data. Apply the target
framework's current official guidance; this guide is a decision process, not a
framework mandate.

## Start with the user's and product's constraints

Before selecting architecture, identify:

- The target platform(s), browser/device support, and whether the app must work
  with limited connectivity or offline.
- The user journeys that must feel fast, be discoverable, or work with assistive
  technology.
- Search indexing, initial-render, hosting, data privacy, authorization,
  latency, reliability, and team-operability requirements.
- The existing repository's runtime, framework, router, data layer, design
  system, deployment model, and conventions.

For an existing app, extend the established architecture unless there is a
measured or required reason to change it. For a new app, compare maintained
framework options against these needs using their current official docs and
support policies. If the app is React, the React team recommends starting with a
framework for most production apps; a client-only build tool can still fit a
deliberate SPA, static app, learning project, or a constraint the framework
does not serve. Do not build a custom router, data cache, server renderer, or
framework accidentally.

## Choose rendering and data flow per need

- Choose client rendering, static generation, server rendering, streaming, and
  server components according to user experience, data freshness, privacy,
  hosting, caching, and operational constraints. These are options, not a
  maturity ladder; do not adopt server rendering or server components merely
  because they are newer.
- Prefer the framework's route loaders, server functions, or established
  server-state layer when it provides the required loading, caching, invalidation,
  prefetching, and error behavior. A custom `useEffect` fetch can be appropriate
  in client-only or framework-constrained code, but must address stale responses,
  cancellation where supported, loading/error states, and cache needs.
- Fetch independent data concurrently and avoid parent-to-child request
  waterfalls. Keep server-only credentials, database access, and authorization
  in trusted server code.
- Treat all network responses, URL parameters, form submissions, browser storage,
  and inter-window messages as untrusted at runtime. TypeScript annotations do
  not validate external data; validate at the trust boundary with the project's
  schema/runtime validation approach.
- Pass the browser only the fields it needs. A server-rendered or server
  component tree does not make data private after it is serialized to a client
  component or included in HTML, scripts, or a network response.

## Keep state ownership and transitions clear

- Keep server state in the framework/data layer that owns fetching and caching;
  keep ephemeral interaction state near the UI that owns it.
- Derive filtered, formatted, selected, or summary values from existing state
  when practical instead of storing duplicate values that can drift.
- Represent mutually exclusive workflow states so impossible combinations are
  difficult to express. Use a discriminated union when each state has different
  data; use a shared state object when fields are truly common.
- Define how loading, empty, not-found, error, success, pending submission, and
  retry states appear to users. Include only states the actual contract can
  produce, but do not leave reachable failures as blank screens.

## Build accessibility and security into the boundaries

- Use semantic HTML and native controls first; add ARIA only where the semantic
  element or tested component primitive does not supply the required behavior.
  A role is a promise to implement its keyboard and state behavior.
- Provide names, keyboard operation, visible focus, logical focus movement,
  status/error feedback, and responsive zoom/reflow as part of the feature.
  Automated checks help find defects but do not replace keyboard and relevant
  assistive-technology checks.
- Keep authentication and authorization decisions on the server for each
  protected operation. Hiding a control in the client is presentation, not
  access control.
- Rely on framework escaping for ordinary text. Avoid raw HTML and dangerous
  DOM sinks; if user-authored HTML is a requirement, sanitize with a maintained
  library and follow its context-specific security guidance. Validate URLs for
  their destination context, and keep server secrets out of browser bundles,
  client props, URLs, and logs.
- Use a maintained auth framework/provider for authentication protocols unless
  the task specifically requires implementing one and the relevant standards
  and security review are in scope.

## Measure before adding performance machinery

- Establish the loading and interaction paths that matter. Use production-like
  builds and real-browser tools for layout, paint, browser APIs, and interaction
  behavior that a simulated DOM cannot represent.
- For web performance, distinguish field data from lab data. Field data shows
  what real users experience; lab traces help reproduce and diagnose. Use the
  project's Core Web Vitals targets where defined; current web.dev guidance
  defines good field thresholds at the 75th percentile for LCP, INP, and CLS.
- Prefer removing unnecessary work and request waterfalls before adding
  memoization, virtualization, caches, or custom scheduling. Add them when a
  measured bottleneck or an explicit scale requirement justifies the complexity.
- Code-split where it reduces work on a critical user path, and avoid making a
  route wait sequentially for code and data that could be loaded together.

## Verify the system, not just the component

- Unit-test pure business rules, component-test user-visible states and
  interactions, and use integration/end-to-end tests for critical routes,
  permissions, forms, and cross-system journeys.
- Use the project's real browser/provider for cases involving native browser
  behavior, focus, responsive layout, or CSS support. A jsdom test passing does
  not establish browser compatibility.
- Check empty, failure, slow, duplicate-submit, stale-response, and permission
  denied paths when they are relevant to the feature contract.
- Run the project's typecheck, lint, tests, and production build as applicable;
  inspect the resulting diff and confirm generated output is current.

## Current sources

- React's [application creation guidance](https://react.dev/learn/creating-a-react-app)
  and [build-from-scratch tradeoffs](https://react.dev/learn/build-a-react-app-from-scratch).
- React's [guidance on Effects](https://react.dev/learn/you-might-not-need-an-effect)
  and [state structure](https://react.dev/learn/choosing-the-state-structure).
- [Google Chrome Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance)
  and its [live guide catalog](https://developer.chrome.com/docs/modern-web-guidance/guides.md.txt)
  for browser-platform practices and compatibility fallbacks.
- [Web Platform Baseline](https://web.dev/baseline) and web.dev's [INP guidance](https://web.dev/articles/inp)
  for cross-browser feature status and field/lab performance understanding.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/), the [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/),
  and [OWASP security cheat sheets](https://cheatsheetseries.owasp.org/).

Always inspect the target app's actual framework and version docs. This guide
was checked against the linked sources on 2026-12-01; live docs and source
verification take precedence as they evolve.
