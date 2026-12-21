# Install the `lineward` binary

Every integration launches `lineward` from `PATH`. Nothing installs it for you: the binary never
downloads anything, and neither do the plugins.

## From a release

Each release of this repository attaches one archive per platform and a `SHA256SUMS` file, signed with the release
key; [`verify.md`](verify.md) checks the signature, the SBOMs and which workflow built each archive, offline:

| Platform | Asset |
|---|---|
| Linux x64 (glibc 2.31+, Ubuntu 20.04 and later) | `lineward-linux-x64.tar.gz` |
| Windows x64 | `lineward-win32-x64.zip` |
| macOS x64 | `lineward-darwin-x64.tar.gz` |
| macOS arm64 (Apple silicon) | `lineward-darwin-arm64.tar.gz` |

```bash
VERSION=0.1.4
curl -LO https://github.com/Lineward/lineward/releases/download/v$VERSION/lineward-linux-x64.tar.gz
curl -LO https://github.com/Lineward/lineward/releases/download/v$VERSION/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
tar -xzf lineward-linux-x64.tar.gz
install -m 0755 lineward ~/.local/bin/lineward      # any directory on PATH
lineward --version
```

On Windows, extract `lineward.exe` to a directory on `PATH`.

The plugin and these pages need `lineward` 0.1.4 or later, which `lineward --version` prints; earlier releases are no
longer supported.

## From the VS Code extension

The extension bundles the same binary at `<extension dir>/bin/lineward-<platform>-<arch>`; it can
be copied to `PATH` and renamed `lineward`.

## Licence key

Every `lineward` process — the language server, the MCP server and each command — reads the key
from the `LINEWARD_LICENSE_KEY` environment variable of the process that starts it, once, at
start-up. Set it in your shell profile, in the harness's MCP `env` block, or in CI secrets.
Never commit it. A server already running keeps the key it started with: after changing the key, restart the agent
that started the server. The VS Code extension is the exception: it passes the key entered with
`Lineward: Enter License Key`, and none when none was entered, whatever the shell exports.

When `LINEWARD_LICENSE_KEY` holds no key, a process reads `LINEWARD_PLUGIN_LICENSE_KEY`, which the Claude Code plugin
fills from its `license_key` option ([claude-code.md § Licence key](claude-code.md#licence-key)); a key in
`LINEWARD_LICENSE_KEY` wins. In either variable, an empty value, blanks, or a reference the harness did not substitute
(`${…}` as written) is no key: the free tier, never a refused key. The option reaches the plugin's two servers alone,
never a shell: a command an agent or a hook runs there reads the key the shell exports. A refusal names the variable
that held the key, or `LINEWARD_LICENSE_KEY` when none did.

## Check

```bash
lineward --help
lineward check --project path/to/dbt/project     # exit 3 without a key: expected
lineward init-agent --project path/to/dbt/project
```
