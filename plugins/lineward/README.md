# Lineward for dbt™

The offline, no-registration dbt™ analysis engine that brings dbt™ OSS the tooling it lacks, free from vendor lock-in.
This plugin gives a coding agent Lineward's static analysis of dbt™ projects targeting Snowflake: diagnostics after its
edits, the project's graph through MCP tools, and six skills that use them.

```text
/plugin marketplace add Lineward/lineward
/plugin install lineward@lineward
```

## What it runs

The plugin runs one program, the `lineward` binary found on your `PATH`, version 0.1.4 or later, in two roles:

- **A language server** for `.sql`, `.yml` and `.yaml` files. Claude Code starts it at the first edit of one of those
  files and adds its diagnostics to the agent's context with a later tool result.
- **An MCP server**, `lineward mcp --stdio`, started in the directory Claude Code runs in. It serves one dbt™ project,
  the closest at or beneath that directory: model context, blast radius, column lineage, catalog search and project
  diagnostics.

The plugin does not install the binary, and nothing in it downloads one. Download the archive of your platform from
the [releases](https://github.com/Lineward/lineward/releases), check it against `SHA256SUMS` and the release key's
signature, and put `lineward` on your `PATH`:
[install](https://lineward.dev/install),
[`docs/install.md`](https://github.com/Lineward/lineward/blob/main/docs/install.md),
[`docs/verify.md`](https://github.com/Lineward/lineward/blob/main/docs/verify.md).

The binary is closed source, under its [End User License Agreement](https://lineward.dev/legal/eula). It is fully
offline: no network call, no telemetry, no warehouse connection, and a licence key is verified offline. The
plugin's own files, this page and the skills, are under the Apache License 2.0.

## Licence key

The language server and every diagnostic it reports are free in a session with a person in it. A Pro or Team key
unlocks the MCP tools; it is optional. Give it in the plugin's `license_key` option when Claude Code asks, or later
from `/plugin`: Claude Code keeps it in its secure storage and passes it to the plugin's two servers, the MCP tools and
the language server, and to nothing else. The skills then take the MCP tools for their paid steps. To run Lineward's
paid commands from a shell or a hook as well, see
[`docs/claude-code.md`](https://github.com/Lineward/lineward/blob/main/docs/claude-code.md), which also says how each
server reads the key. Plans: <https://lineward.dev/pricing>.

Without a key, the skills keep working in a session with a person in it, on the language server's diagnostics and the
agent's own reading of the files, and say which of Lineward's checks they could not run. A session with no person in
it, a pipeline or a background agent included, is unattended use and needs a key, the language server's diagnostics
included.

## Skills

- `edit-a-model`: edit or create a model, reading its context before writing SQL, then check what the edit broke.
- `rename-a-column`: rename or remove a column, with its blast radius and every file that names it.
- `fix-project-health`: work through the project's Lineward diagnostics code by code, with the fix for each.
- `answer-lineage-questions`: answer questions about the project's models and columns from Lineward's graph, not grep.
- `set-up-a-ci-check`: a CI step or git hook that checks only what a branch changed.
- `tune-settings`: explain and tune Lineward's settings for the project.

Codex CLI loads the same folder: the MCP server and the skills, with no language server
([`docs/codex.md`](https://github.com/Lineward/lineward/blob/main/docs/codex.md)). More: <https://lineward.dev/agents>.

---

[EULA](https://lineward.dev/legal/eula) · [Terms of Service](https://lineward.dev/legal/terms) ·
[Privacy Policy](https://lineward.dev/legal/privacy)

Lineward is an independent product. It is not affiliated with, endorsed by, or officially connected to dbt Labs, Inc.
dbt™ is a trademark of dbt Labs, Inc.
