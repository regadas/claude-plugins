# regadas-claude-plugins

A [Claude Code](https://code.claude.com/) plugin marketplace.

## Plugins

### `marimo`

Wraps [marimo-team/skills](https://github.com/marimo-team/skills) as a Claude Code plugin. Skills appear under the `marimo:` namespace (e.g. `/marimo:marimo-notebook`, `/marimo:jupyter-to-marimo`).

Pinned to a specific upstream commit; upgrades are explicit and land via PR to this repo.

## Install

```
/plugin marketplace add regadas/claude-plugins
/plugin install marimo@regadas-claude-plugins
```

Then reload plugins (or restart Claude Code):

```
/reload-plugins
```

## Upgrading the `marimo` plugin

Upstream moves forward independently. To pull in new upstream commits:

1. Pick a new commit SHA from [marimo-team/skills](https://github.com/marimo-team/skills/commits/main).
2. Update `.claude-plugin/marketplace.json`:
   - Bump `plugins[marimo].source.sha` to the new SHA.
   - Bump `plugins[marimo].version` (required — same-version updates are skipped).
3. `claude plugin validate .`
4. Commit + push. Users receive the update on `/plugin marketplace update`.

## Local development

```
claude plugin validate .
claude --plugin-dir ./plugins/<name>   # iterate on a first-party plugin
```

## License

MIT for the marketplace shell. Bundled plugins retain their upstream licenses (the `marimo` plugin is Apache-2.0 per marimo-team/skills).
