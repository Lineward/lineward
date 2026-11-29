# Release notes

What changed for you in each release of Lineward for dbt™: the `lineward` binary, the VS Code extension, and this
repository's plugin, skills and setup pages. The newest release comes first, and each section is the text of that
release's page under [Releases](https://github.com/Lineward/lineward/releases). A section names any change to the
lineage export's format or facet versions, the issues it closes as `Lineward/lineward#<number>`, and the author of
each pull request ported to it, by their GitHub name ([`CONTRIBUTING.md`](CONTRIBUTING.md)).

## 0.1.2

More of a project is checked without opening a file, a new diagnostic for the test fixtures, the licence's seat count,
and the plugin as Claude Code's plugin directory expects it.

- **Checked without opening a file:** every YAML file a project reads shows its diagnostics when the project loads:
  the schema files, the properties files under the seed, snapshot, test, macro and analysis paths, `packages.yml` and
  `dependencies.yml`. Before, a schema file's checks against the project (LW026, LW029, LW032, LW044, LW045) reached
  the editor's Problems panel only once that file was opened; `lineward check` and the MCP tools already reported
  them. A schema file that is not UTF-8 is reported (LW006) where it was left out without a word.
- **Test fixtures:** the sample and expect fixtures are read in the `samples/` and `expects/` folders of each
  `test-paths` directory of `dbt_project.yml`, `tests` by default, and `tests/samples/` and `tests/expects/` are still
  read last. A new diagnostic, LW057, reports a second fixture of one model and names the one that is read.
- **`DIV0` and `DIV0NULL`:** a call with more than two arguments is reported (LW009), as Snowflake refuses it.
- **Licence:** wherever Lineward names whom a licence is for, it names its seat count too, and a refusal names the
  variable that held the key.
- **Settings:** each description in the editor is a summary sentence, a short list where the setting has several
  effects, and a closing line; `lineward.tools.lineageDepth` is marked Pro, as every feature it changes is.
- **The plugin in Claude Code:** it asks for the licence key in its own optional setting, which Claude Code keeps in
  its secure storage and gives to the MCP tools and the language server. A key exported as `LINEWARD_LICENSE_KEY`
  keeps working, wins over the setting, and is what a `lineward` command run in a shell reads. The skills take the MCP
  tools for their paid steps. The plugin folder has a page of its own.
- **Where the extension comes from:** the release itself publishes it to the VS Code Marketplace and to Open VSX, and
  a published release of this repository can no longer be changed
  ([verify](https://github.com/Lineward/lineward/blob/main/docs/verify.md)). A released binary no longer holds a
  path of the machine that built it.
- **Dependencies:** `url` 2.5.9, which fixes RUSTSEC-2026-0592.
- **Lineage export:** no change to the format or to the facet versions.

## 0.1.1

The extension's page on the stores and its licence file. Nothing changes in what Lineward does.

- **The extension's page:** rewritten to follow [lineward.dev](https://lineward.dev): the free features first, what
  needs a Pro key named where it is, and links to support, the terms of service and the privacy policy.
- **The licence file:** the extension ships the French contract alone, the version that binds, with a link to its
  English translation on lineward.dev. The terms themselves are those of 0.1.0.
- **The binary, the plugin and the skills:** those of 0.1.0, under the new version.
- **Lineage export:** no change to the format or to the facet versions.

## 0.1.0

The first release of Lineward for dbt™: the offline, no-registration dbt™ analysis engine that brings dbt™ OSS the
tooling it lacks, free from vendor lock-in.

- **What it holds:** the VS Code extension; the `lineward` binary, with its language server, its MCP server and its
  command line; and the plugin for Claude Code and Codex CLI, with its skills and setup pages.
- **Without a licence key:** the skills keep working in a session with a person in it, on the language server's
  diagnostics and the agent's own reading of the files, and say which of Lineward's checks they did not run. A session
  with no person in it, a pipeline or a background agent, needs a key.
- **Platforms:** Linux x64 (glibc 2.31 and later), Windows x64, macOS x64 and macOS arm64 (Apple silicon).
- **Lineage export:** the OpenLineage format and facets that
  [`docs/openlineage.md`](https://github.com/Lineward/lineward/blob/v0.1.0/docs/openlineage.md) documents.
