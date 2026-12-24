# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). We use coordinated ART checkpoint versions rather than strict Semantic Versioning. See [Releasing](RELEASING.md) for the versioning policy.

Structured changelog coverage starts with RC4. Earlier versions are listed in the [release history](https://github.com/satyarth934/art-bundle-plugin/releases).

## Unreleased

## [11.6.0-rc.4] — Planned prerelease

See the [RC4 release notes](docs/releases/v11.6.0-rc.4.md) for installation and sign-in instructions.

### Changed
- **Breaking:** OpenCode manages Google sign-in for the hosted ART MCP service. Remove the legacy API-key header before signing in.
- **Breaking:** Project tools now use the signed-in account for ownership and accept project-relative paths. Existing workflows that pass an owner email or absolute remote paths must be updated. Bundled agents, skills, and templates already use the new tool arguments.
- Project files may live at the root or in nested directories. Existing template directory layouts remain supported.
- New installations default to the production hosted ART MCP endpoint. Existing staging configurations must be switched explicitly and signed in again.

[11.6.0-rc.4]: docs/releases/v11.6.0-rc.4.md
