# kentra-agentic-plugins

The **branded catalog** of kentra's agentic coding primitives, distributed as Claude Code
plugins. This repo holds no skills of its own — it is a thin
[`marketplace.json`](./.claude-plugin/marketplace.json) that lists each primitive plugin by
its own repository.

## Why a catalog (and not per-primitive marketplaces)

Kentra's primitives are **neutral, reusable, MIT** and each lives in its own repo
(`milestoned-plan-dag`, `kentra-rpir`, …). They carry only `plugin.json` + `skills/`
— no branding, no `kentra-` prefix.

This catalog is where the branding lives. It is to **distribution** what
[`kentra-sdlc`](../kentra-sdlc.md) is to **methodology**: the branded composition of neutral
primitives. Registering it once surfaces the whole suite, and adding a new primitive is a
one-line change here rather than a new marketplace registration on every machine.

## Register (once, user scope)

```
/plugin marketplace add kentra-io/kentra-agentic-plugins
/plugin install kentra-rpir@kentra-agentic-plugins   # choose "User" scope
```

### Local development

The catalog resolves primitives by their pushed GitHub state. While iterating on a primitive
before pushing, register its working tree directly instead:

```
/plugin marketplace add ./kentra-rpir
```

## Catalog status

| Plugin | Status |
| --- | --- |
| `kentra-rpir` | Live (v0.6) — plan → implement → review for one change: spec and coarse plan in one session with a background research pool; Opus milestone leads with fresh implementers in worktrees, a fresh verifier per milestone; transcript-based retros. Replaces `spec-lifecycle`. |
| `milestoned-plan-dag` | Live (v0.4) — authoring skill `plan-author` for the machine-first YAML plan format (a DAG of verifiable milestones, each a mergeable deliverable). |
| `kentra-skills` | Live — `java-hexagonal` (framework-neutral hexagonal JVM architecture), `testcontainers-java` (portable Testcontainers-Java patterns), and `subagent-workflow` (orchestrator/implementer/verifier subagent loop). |

### Companion CLIs

`milestoned-plan-dag` is the agent-facing half of a primitive whose other half is a CLI,
and `kentra-rpir` needs it:

```
brew install kentra-io/tap/milestoned-plan-dag
```
