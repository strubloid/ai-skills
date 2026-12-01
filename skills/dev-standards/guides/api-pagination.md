---
name: api-pagination
description: Use when implementing or reviewing collection/list API requests, pageSize/limit values, cursor or offset handling, bulk reads, or when tempted to request thousands of records to avoid pagination.
---

# API collection pagination

Treat pagination as part of the API and user experience, not as a large query
parameter chosen to make a collection appear unpaginated.

## Client rules

- Never use an arbitrary large `pageSize`/`limit` (for example `1000`, `5000`,
  `10000`, or `20000`) as a substitute for pagination or to guess that the
  backend will return every item. A server maximum is not a good default for an
  interactive screen.
- Use a modest, intentional per-request size suited to the UI and payload. For
  a conventional interactive list, start around 25–50 rows and adjust only with
  evidence from the row size, latency, product needs, and API contract. There is
  no universal magic number.
- Use the backend's documented cursor/next-link or page/offset contract to
  request subsequent pages when the user navigates or when a workflow genuinely
  needs all matching records. Stop on its documented terminal signal; do not
  infer completion merely because a response is shorter than requested unless
  the API promises that behavior.
- Prefer server-side filters, summaries, and purpose-built endpoints over
  downloading unrelated records and filtering them in the browser. If a screen
  needs only a derived fact (such as whether a chat is unread), fetch that fact
  through the narrowest existing endpoint instead of downloading full records
  and their nested message history.
- Keep ordering stable across pages when the API supports it. Avoid offset
  pagination for rapidly changing collections when the service offers a cursor
  that better preserves traversal behavior.
- If the API's pagination contract is unknown, inspect its official/API schema,
  existing response metadata, backend implementation, and call sites before
  changing the request. Do not silently lower a high limit if that would omit
  records, and do not invent a cursor parameter. Ask for the backend contract
  when it cannot be established.
- Bulk export, reconciliation, and background jobs may need every result; make
  that intent explicit and traverse bounded pages, with cancellation,
  backpressure, and progress/error handling appropriate to the workflow.

## API design guidance

When designing an API, make pagination available from the outset for potentially
large collections, document the default and maximum, return an explicit
continuation token/link, and keep tokens opaque. Preserve other filters and
ordering when following the continuation. AIP-158 notes that adding pagination
later can break existing clients and that a page-size request is a maximum, not
a promise that the server returns that many items.

## Research references

- Google AIP-158, Pagination: <https://google.aip.dev/158>
- Microsoft Azure REST API Guidelines, Collections/server-driven paging:
  <https://github.com/microsoft/api-guidelines/blob/vNext/azure/Guidelines.md#collections>
- Stripe API pagination (cursor-based example and bounded limits):
  <https://docs.stripe.com/api/pagination>

These are design references, not assumptions about a project's API. The actual
service contract takes precedence; verify its parameter names, limits, and
continuation shape before implementing a client.
