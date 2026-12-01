# Micro Strata plugin

Micro Strata (`mstr`) records durable software decisions as business cases
in your repository, under `.decisions/`, then checks the projections against
actuals. This repository publishes the agent plugin: the marketplace, the
`mstr` plugin with its skills and MCP server, and prebuilt `mstr` binaries
for Linux and macOS (x86_64 and aarch64). It holds no source code.

Version: 0.1.0

## Install in Claude Code

```sh
claude plugin marketplace add vamtaknebude/micro-strata-plugin
claude plugin install mstr@micro-strata
```

The plugin adds three skills (`record-decision`, `design-metrics`,
`review-decision`), the `mstr` MCP server, and `mstr` on the Bash tool's
PATH. It runs the `mstr` on your PATH if there is one. Otherwise it unpacks
the binary for your platform from `mstr/dist/` into `~/.cache/mstr/` on
first use. It needs no GitHub login and no download beyond the marketplace
clone.

To enable it for everyone who works in a project, add this to the project's
`.claude/settings.json`:

```json
{
  "enabledPlugins": { "mstr@micro-strata": true },
  "extraKnownMarketplaces": {
    "micro-strata": {
      "source": { "source": "github", "repo": "vamtaknebude/micro-strata-plugin" }
    }
  }
}
```

## Install in Codex

Codex runs `mstr` from PATH. Unpack the archive for your platform from
`mstr/dist/` onto your PATH, then:

```sh
codex plugin marketplace add vamtaknebude/micro-strata-plugin
codex plugin add mstr@micro-strata
```
