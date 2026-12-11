# Bruno collections

Use this guide whenever working with Bruno collection files (`.bru`), including
adding or editing a request, organizing folders, mapping application behavior to
endpoints, troubleshooting a run, or inspecting responses. This guide is part of
`dev-standards`; there is no separate Bruno skill to install.

## Start with the target project

Before changing a collection, inspect its structure and the relevant project
code or documentation. Identify:

- the collection root, environments, folders, and shared collection settings;
- which API client, screen, or workflow the request corresponds to;
- the actual base URL, authentication scheme, request shape, and response
  behavior from project code, API schemas, or existing requests;
- which environment is intended and whether running the request can modify
  persistent or shared data.

Treat existing requests and project API code as evidence, not as universal
templates. Do not assume a backend, host, route prefix, auth mechanism, payload,
or response status from another project. Keep project-specific endpoint maps,
credentials, sample records, and observed backend quirks in that project's own
collection or documentation, not in this generic guide.

## Adding or editing a request

- Keep requests discoverable: group them by the project's own feature or
  workflow conventions, and use names that describe the operation or outcome.
- Follow the installed Bruno version and the collection's existing syntax for
  request metadata, method, URL, headers, authentication, body, and scripts.
- Derive the URL, query parameters, headers, and payload from the application
  call or authoritative API documentation. Preserve intentional differences
  such as serialization, optional fields, and parameter encoding.
- Use collection or environment variables for project-specific values that
  vary between environments. Do not hard-code credentials, bearer tokens, or
  environment-specific hosts into reusable requests.
- Keep the request body visible in the request when that makes it easier to
  review and adjust. Use scripts for setup, reusable behavior, and concise
  reporting—not to obscure the payload or duplicate Bruno's built-in features.
- Reuse existing helpers and naming patterns where they are clear. Keep
  collection-wide behavior in shared settings and request-specific behavior
  close to the request.
- Add scripts only when needed. Make pre-request setup explicit and deterministic;
  report useful status and response information without logging secrets or
  unnecessarily dumping sensitive response data.
- Preserve the collection's existing order and folder metadata unless the task
  requires changing them.

## Environments and credentials

- Never read or print `.env`, `.env.*`, `.envrc`, or other credential files.
  Follow the repository's environment-file privacy rules and use safe templates
  such as `.env.example` only for placeholder names and structure.
- Never add real credentials, access tokens, personal data, or production secrets
  to a `.bru` file, committed environment, fixture, command output, or report.
- Reference credentials through the project's established secret/environment
  mechanism. If a required credential is missing, state which variable or
  environment setting is needed without asking to expose unrelated secrets.
- Inspect ignore rules before adding environment files. Keep local-only values
  out of version control and commit only safe placeholders where the project
  expects a template.
- Do not persist runtime values to an environment or collection file unless the
  user explicitly asks and the value is safe to persist. Prefer session/runtime
  variables for transient identifiers and tokens.

## Running and troubleshooting

- Read collection instructions and available scripts before running Bruno.
  Use the project's documented GUI or CLI workflow, selected environment, and
  supported CLI version; do not invent flags or assume the collection root.
- Confirm the target environment before sending requests. Treat state-changing
  calls as real operations: inspect their effects and cleanup behavior, and run
  them only when the task calls for it.
- Start with the narrowest useful request or folder. Run a wider collection only
  when the task requires it and the requests are appropriate for that target.
- When diagnosing a failure, inspect the URL after variable resolution, method,
  headers, authentication, body encoding, status, and response details. Redact
  credentials and personal or sensitive response values in any report.
- Verify that scripts consume Bruno's actual request/response APIs for the
  project's installed version. Do not infer success solely from a console log;
  check the HTTP response and the application behavior relevant to the task.
- After changing a request, review the final `.bru` diff and run a safe,
  relevant validation or request when the target environment and credentials
  permit it. Report what was verified and any unavailable checks.

## Mapping an application flow to Bruno

When a request represents an application feature, trace the call from the
screen or user action into its API client and types. Record the actual endpoint,
method, parameters, payload, authentication, and how the application uses the
response. Then add or update the request using project conventions. Keep domain
semantics and observed response values in project-owned files so the generic
workflow remains reusable across repositories.
