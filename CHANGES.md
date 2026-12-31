# Release notes

What changed for you in each release of Lineward for dbt™: the `lineward` binary, the VS Code extension, and this
repository's plugin, skills and setup pages. The newest release comes first, and each section is the text of that
release's page under [Releases](https://github.com/Lineward/lineward/releases). A section names any change to the
lineage export's format or facet versions, the issues it closes as `Lineward/lineward#<number>`, and the author of
each pull request ported to it, by their GitHub name ([`CONTRIBUTING.md`](CONTRIBUTING.md)).

## 0.1.5

Fewer false findings on projects that read samples outside production, directed joins read, and fixes in the editor.

- **Sources and models read in production only are no longer reported unused elsewhere:** when a macro or a template
  chooses between two relations by `target`, `var`, `env_var` or `flags` (a `mockable_source()` macro that reads a
  sample seed under `local`), LW011, LW013, LW022, LW023, LW029 and LW042 count both sides, so the choice no longer
  makes their findings differ between your machine and CI. A node that only some environments enable still can. Lineage
  keeps showing the active target's side.
- **Calls a macro makes without printing them count:** a `ref()` or a `source()` kept in a `{% set %}` or read by
  `run_query` alone is a dependency, as in dbt™, in the lineage graph and in the unused checks.
- **Prefixed fixture names:** `sample_<model>` in a sample folder and `expect_<model>` in an expect folder are the
  model's fixtures, as `<model>` is. The unprefixed file wins when both exist, and LW057 names the other.
- **Sample seeds read in a source's place are checked against that source:** a seed of a sample folder that a model
  reads is its sample whatever its name, and LW021 reports each column the source declares that the seed lacks. It is
  not compared with the columns of the model that reads it, and the skills that change a fixture's header tell a coding
  agent to leave such a seed the source's columns.
- **Macros that query a seed keep their models checked more often:** a `run_query` over a seed is now read from its CSV
  file when it uses `trim`, `upper`, `lower` or `coalesce(column, 'text')`, filters on an alias, sorts by a column it
  does not select, or has a `limit` after an `order by`. Such a model was reported LW043, its SQL checks skipped. The
  file is read only where it holds what `dbt seed` loads: LW043 may come back on a model whose macro queries a seed with
  a `pre-hook` or a `post-hook`, a column whose YAML `data_type` is not what its values load as, or a lower-case name
  under `quote_columns: true`.
- **Seed columns have the types dbt™ gives them:** `10%`, `$5` and `1,000` are numbers, and a column with no value is an
  `INTEGER`.
- **New setting `lineward.diagnostics.followRequiredDocs`** (`[diagnostics] followRequiredDocs` in `lineward.toml`), on
  by default: a model for which the package `dbt_meta_testing` is told `required_docs: false` gets no LW012, LW015 or
  LW024, and `lineward settings` says how many are left out.
- **`enabled: no` or `off` disables a node**, as `enabled: false` does, and `yes` or `on` enables it.
- **Directed joins are read:** `INNER DIRECTED JOIN` and the other directed forms, with `FIRST(alias)` or `LAST(alias)`
  after their condition, are no longer reported as a syntax error (LW007), and **Format Document** starts a line at
  each.
- **A large lineage graph offers the way out:** above it, a button focuses on the model you selected, and on a focused
  graph the new **Whole project** button brings the rest back with your model still selected. The page no longer speaks
  of a "Focus Mode", which nothing on it was named.
- **In the editor:** settings sent just after start-up are no longer lost in a project with a `lineward.toml`; opening
  or editing a file no longer waits behind the first pass over the project; **Write Editor
  Settings to lineward.toml** says so when the preview closed with nothing written, with a button to show it again;
  the lineage graph is fitted again when its panel changes size, unless you moved or zoomed it.

`lineward check` can report more than before: LW020 and LW021 on a file named `sample_<model>` or `expect_<model>`,
which was not read before, LW021 on a sample seed, LW057 on a fixture held twice, LW041 on a reference to a node that
`enabled: no` or `off` disables, and the SQL checks of a model that a directed join (LW007) or a query over a seed
(LW043) kept from them. It reports less elsewhere: read its first run before raising a threshold.

## 0.1.4

A calmer first run, a settings report that says what it counts, and fixes to how templates are rendered offline and to
the column mapping.

- **A project where `dbt deps` has not run gets one finding, not hundreds:** the new LW061 reports each package that
  `packages.yml` or `dependencies.yml` declares and that is not installed, on the line that declares it. Until it is
  installed, the findings the package could answer (an unknown `ref()`, `source()`, macro or `doc()`, an unused or
  untested model) are not reported, where each was an error of its own. An error on dbt™ 1.x and 2.x alike, as dbt™ 1.x
  refuses such a project and nothing a package touches can be judged until it is installed. Installing the package
  reloads the project.
- **`lineward settings`:** the total of findings now comes split by level and by code (`diagnostics_by_level` and
  `diagnostics_by_code` in JSON), with a
  sentence saying it counts every level, hints included, where `lineward check` prints warnings and errors by
  default. Its advice on undocumented columns is read from your project: it names your own directories, keeps the marts
  layer where you have one, tells which list fits and how many findings it removes.
- **Share your settings with your team:** the new command **Write Editor Settings to lineward.toml** (Command Palette,
  or the Lineward menu of the status bar) writes the settings in force in your editor into the project's
  `lineward.toml`, after a preview. An existing file keeps its comments and its values; only missing settings are
  added. `lineward settings --format toml` prints the same text in a terminal, and the `tune-settings` skill tells a
  coding agent to print it and propose its difference to you.
- **New setting `lineward.diagnostics.columnDocs.ignorePaths`** (`[diagnostics.columnDocs] ignorePaths` in
  `lineward.toml`): model files LW015 and LW024 leave out, for a team that documents everything but a few
  directories.
- **Collecting findings without a licence:** the language server now gives the findings of many documents opened in
  a short time a few at a time, and its commands that list a project's findings answer those already shown. Editing
  a document or hovering over it brings its findings back, a few documents a minute, and a licence lifts the limit.
  Nothing changes for a person working in the extension; in another editor, Lineward may ask once per session
  whether you are working in it.
- **The language server's free use, stated in the help:** `lineward --help` and each refusal of a paid command now say
  that the language server is free for a person working in an editor or in an interactive session with a coding
  agent, and that driving it from a script is unattended use, which needs a licence; they end with where a
  licence is obtained.
- **Query results in a template** (`run_query`): a column or a row you set to a variable keeps its name and its
  methods; a table, its columns, a column and a row each have a length, so `| length` renders on each as in dbt™; and
  `get(key, default)` reads by name, as agate's does. Asking a result's column for its name by position no longer
  lets Lineward claim an output column it cannot know: the model's columns stay unproven until the warehouse answers.
- **`modules.re`:** a match's `groups()`, `group(a, b)` and `span()` are tuples and print as Python prints them, a
  group that took no part has the span `(-1, -1)`, and positions count characters, where they were one too far after
  an accented letter. `findall` with several groups gives tuples, `split` keeps what its groups capture, and a
  negative `maxsplit` or `count` acts on no match.
- **`strftime`:** `%-e` writes the day without its padding space, and `%-f`, `%-z` and `%-Z` write what Python writes.
  A tuple printed into SQL escapes the no-break space, the soft hyphen and the control characters as Python does.
- **Column mapping:** a `NATURAL JOIN` whose side holds an unaliased expression Lineward could not render now says the
  join's columns are unknown (`dataset_unknown`), where it gave a mapping with the keys left out.
- **Wildcards over a table named in SQL:** `select * from raw.customers` (a table no model, source or seed declares)
  now says its columns are unknown (`incomplete_relation`) where the mapping read as complete with no column, and
  `r.*` over such a table no longer borrows the columns of the `ref()` joined to it, which also removes false LW015 and
  LW024 findings. `export-lineage --strict` now reports such a model.
- **SBOMs:** each is now CycloneDX 1.6, and names Lineward as the manufacturer of the SBOM and of its own code
  ([verify](https://github.com/Lineward/lineward/blob/main/docs/verify.md)).

## 0.1.3

Docs blocks are read as dbt™ reads them, three new diagnostics, six settings for what was built in, and a round of false
positives removed.

- **Docs blocks:** a description's `{{ doc('name') }}` is resolved to its `{% docs %}` block, for the hover,
  completion, the lineage view, the export and the MCP tools. The hover shows the call as written, the block's file
  and line, then its text; go to definition on a `doc()` call opens the block; `scaffold` writes the call and the
  text under it as comments. Two new diagnostics: LW058 reports a `doc()` call that no block answers, and says where
  blocks were looked for; LW059 reports a block defined twice, in its Markdown file. Both are errors where dbt™ 1.x
  fails the parse, warnings in a project read as dbt™ 2.x. A Markdown file that defines no block costs one read, and
  its change reloads nothing. A third, LW060, reports a docs file dbt™ cannot read, on the construct its lexer
  refuses: a `{% docs %}` block never closed or nested, a stray `{% endif %}`, a `{{` or `{#` left open, in a code
  fence or a heading id too, as in dbt™; an error on dbt™ 1.x, a warning on 2.x. A block's `{# #}` comments and
  `{% raw %}` tags are read as dbt™ renders them, and a package's node searches its own package after the project.
- **Macros:** a macro's hover, its completion and the catalogue show the description and the arguments of its
  `macros:` entry in a properties file, then its doc comment.
- **Columns a materialization adds:** `lineward.analysis.addedColumnsMetaKeys` names the `meta` keys whose value lists
  columns added outside a model's SELECT, such as `meta: {default_columns: [type_sk]}`; those columns then count as
  the model's, so LW010 and LW014 stop reporting them.
- **LW011, unused model:** its scope is two settings, `lineward.diagnostics.unusedModels.paths`, whose default is the
  former rule (`**/staging`, `**/intermediate`, `**/stg_*.sql`, `**/int_*.sql`, `**/base_*.sql`), and
  `…unusedModels.ignorePaths`.
- **Test fixtures:** `lineward.diagnostics.fixtures.sampleFolders` and `…expectFolders` list the folders read, by
  default `<seed path>/samples` and `<seed path>/expect`, then the folders 0.1.2 read;
  `lineward.diagnostics.missingFixtures.ignorePaths`, `**/*__purge.sql` by default, names the models LW022 and LW023
  never report.
- **Sources:** LW041 also reports a `source()` whose table is disabled, as dbt™ fails there. A source table an
  installed package declares starts a blast radius or a trace, where the tools answered `model_not_found`; renaming
  one is refused, since `dbt deps` rewrites the file that declares it.
- **Settings:** a list whose every entry is invalid keeps the value below it, the default or the editor's, in place
  of an empty list that widened or dropped a check; `lineward settings` no longer reports a shipped default pattern
  that matches nothing. In a workspace of several projects every setting comes from the primary project.
- **LW022 and LW023:** when the folder they name lies under a seed path whose seeds are enabled, the message adds
  that dbt™ reads the CSV as a seed of the model's name and gives the `dbt_project.yml` entry that disables it.
- **LW043 says why a render is incomplete:** the macro that failed with its error, the name that is not defined, or
  the macro that calls the warehouse, on the model's own call, with the way down to the macro and line as related
  places in the editor, in `lineward check` (a `related` key in JSON, `relatedLocations` in SARIF) and for the MCP
  tools. LW007 no longer reports a syntax error where such a call stands for a query.
- **False positives removed:** a macro that appends to a `namespace()` list renders, where its model got LW007; a
  `source()` an installed package declares resolves, where it got LW019; a path read through a cast of the same
  column to OBJECT or VARIANT is no LW049; LW055 reports a CTE only when every reader filters it, and its advice fits
  a self join.
- **Files:** an extension matches in any case, as dbt™ matches it (`Orders.SQL`, `Data.CSV`, `schema.YML`), and a file
  whose name starts with `.`, `#` or `~` is read by no kind, as dbt™ reads none.
- **Colours:** inside a Jinja tag Lineward colours the name of each call and leaves the rest to the grammar, its own
  or another extension's; its own grammar now scopes filters, operators, numbers and Jinja inside SQL strings.
- **Hover tables:** aligned headers, spaced columns, no column that is empty on every row.
- **Security updates:** `serde_json`, which reads every JSON message and file, moves to 1.0.157, after three
  advisories (RUSTSEC-2026-0649, RUSTSEC-2026-0650, RUSTSEC-2026-0659); one of them let a crafted JSON text overflow
  the stack of the program reading it. `curve25519-dalek`, which checks a licence key's signature, moves to 5.1.0,
  after RUSTSEC-2026-0620, whose fault is in an AVX-512 code path that no released binary was built with. `serde` and
  `pin-project-lite` leave versions their authors withdrew.
- **SBOMs:** each one names Lineward's own code under the licence `LicenseRef-Lineward-EULA`, with the address of the
  licence, where the binaries' SBOMs said `Unknown` and embedded the whole text; and none holds a path of the machine
  that built the release.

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
