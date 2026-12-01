# Development Standards Skills

This repository is a source collection for agent skills. The installable
first-party skill is [`skills/dev-standards`](skills/dev-standards/SKILL.md).
It routes development work to the project's categorized standards and includes
the upstream Google Modern Web Guidance workflow and guide corpus.

For version-sensitive or deprecation-related decisions, the skill directs the
agent to inspect the target project's installed versions and declarations, then
verify against the dependency's official docs, migration guides, and release
notes. For web-platform work, it searches the live Modern Web Guidance catalog
and checks Baseline/browser support; the vendored guide corpus is an offline
snapshot, not the source of current API status. See
[`source-verification.md`](skills/dev-standards/guides/source-verification.md)
for the evidence hierarchy and current documentation sources. New-application
work is routed through
[`application-architecture.md`](skills/dev-standards/guides/application-architecture.md),
and security-sensitive work through
[`security.md`](skills/dev-standards/guides/security.md).

## Add the skill to an agent

From a local checkout, run the standard Skills CLI:

```sh
npx skills add ./skills --skill dev-standards --agent opencode
```

For Claude Code, use `--agent claude-code`; omit `--agent` to let the CLI prompt
for the supported agent. To install from a hosted copy of this repository, use
its repository URL in place of `./skills`.

The skill bundle contains the official Modern Web Guidance snapshot under
`skills/dev-standards/guides/modern-web-guidance/`. Its upstream source and
revision are recorded in `skills/dev-standards/UPSTREAM.md`.
