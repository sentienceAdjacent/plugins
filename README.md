# sentienceAdjacent plugins

A Claude Code plugin marketplace for sentienceAdjacent's plugins and skills.

## Install

```text
/plugin marketplace add sentienceAdjacent/plugins
/plugin install onenote-com-mcp@sentienceadjacent
```

Update with `/plugin marketplace update sentienceadjacent`, and remove a plugin with `/plugin uninstall onenote-com-mcp@sentienceadjacent`.

Had `onenote@sentienceadjacent`? Uninstall it first (without `--purge`), then install `onenote-com-mcp@sentienceadjacent`. See [Moving from `onenote`](https://github.com/sentienceAdjacent/onenote-mcp#moving-from-onenote).

## Plugins

| Plugin | What it does | Source |
|---|---|---|
| `onenote-com-mcp` | Read and manage OneNote desktop notebooks on Windows through OneNote's COM API. | [sentienceAdjacent/onenote-mcp](https://github.com/sentienceAdjacent/onenote-mcp) |
| `onenote-com-mcp-guide` | The OneNote MCP guide for the Claude desktop app's chat, which can't use the plugin's own; install it in the desktop app, not in Claude Code. | [sentienceAdjacent/onenote-mcp](https://github.com/sentienceAdjacent/onenote-mcp) (`guide-plugin/`) |

## How pins are updated

Each plugin built from releases is listed in `.github/sources.json`. onenote-mcp's release workflow starts the `sync` workflow after each stable release, using a token that can only drive this repo's workflows (Actions: read and write: start, cancel, re-run, enable and disable them, and delete run logs), never change its files. If that fails, run it by hand with `gh workflow run sync -R sentienceAdjacent/plugins`. Its daily run is only a backstop: it can start hours late, and GitHub pauses scheduled workflows in a public repo after 60 days without activity (re-enable it from the Actions tab). For each plugin it finds the newest stable release by semver (never a draft or a prerelease, so a release candidate never reaches every user), downloads the release zip and its `.sha256`, checks one against the other, and commits the new `url` and `sha256` to `.claude-plugin/marketplace.json`. A plugin fetched from Git (a `git-subdir` row with a `path`) is pinned to the release's tag (`ref`) and its commit (`sha`) instead, after checking that the tag's `path` holds a `plugin.json` with the plugin's name. A pin only moves forward, and an all-zero `sha256` means the plugin hasn't been released yet. The workflow commits with only this repo's own `GITHUB_TOKEN`; no other repo can change files here.

## Licences

The catalog and scripts in this repo are under the [MIT licence](LICENSE). Each plugin keeps its own licence, given in its own repo: installing a plugin from here doesn't change its terms.

## Validator pin

`ci.yml` and `sync.yml` install a pinned Claude Code version to run `claude plugin validate`, and onenote-mcp pins the same version in its `ci.yml` and `release.yml`. The `ci` workflow runs `scripts/check-validator-pin.sh`, which fails when any of the four differ, reading onenote-mcp's pins from its `main` branch. When onenote-mcp bumps its pin, bump both here to match, or run `gh workflow run ci -R sentienceAdjacent/plugins` to check.
