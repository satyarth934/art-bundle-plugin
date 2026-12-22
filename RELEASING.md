# Releasing the ART Bundle Plugin

Use the coordinated ART checkpoint version as the plugin's Git tag and release title (for example, `v11.6.0-rc.4`). The plugin dependencies in `.opencode/package.json` do not need a release version field.

1. Update `CHANGELOG.md` and `docs/releases/<tag>.md` with user-facing changes and upgrade instructions. When finalizing the release commit, replace the planned heading suffix with the actual publication date (` - YYYY-MM-DD`) and prepare same-repository comparison links for the release and `[Unreleased]`. If the release date changes before tagging, update it.
2. Keep `opencode-mcp-config.jsonc` pointed at staging during candidate verification. Run the installer and plugin checks. In a test project, verify agent-driven upload, execution, listing, and download against staging.
3. Open a PR and merge after review. Tag the selected commit after merge; do not move a published tag.
4. After the production rollout, verify the production endpoint using an explicit test configuration. Then update `opencode-mcp-config.jsonc` to that endpoint, verify a fresh install, and include the endpoint change in the commit you tag. For an RC, mark the GitHub release as a prerelease and include explicit `--version <tag>` installation instructions. Normal installs continue to select the latest stable release.

For staging verification, install the candidate from a local checkout into a disposable test project. The installer merges the template and preserves existing MCP entries, so confirm the `art-mcp` URL in the test project's configuration points to staging. Remove any legacy `Authorization` header, then run `opencode mcp auth art-mcp`.
