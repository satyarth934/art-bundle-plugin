# ART Bundle Plugin

**A complete OpenCode plugin for media optimization using the Automated Recommendation Tool (ART)**

---

## What's Included

This plugin provides everything you need to design and execute media optimization experiments:

- 🎯 **Media-Optimization Skill** — End-to-end pipeline for media composition design
- 🤖 **5 Specialized Agents** — Handles liquid handling, ART optimization, and more
- 📋 **Pre-built Templates** — CSV templates, Python scripts, and configuration files
- 🔗 **MCP Integration** — Direct connection to ART-MCP server for execution
- 📚 **Complete Documentation** — Setup guides, reference docs, and examples

---

## Quick Start

### 1. Prerequisites

- ✅ OpenCode installed and configured
- ✅ Network access to art-mcp server

### 2. Install the Plugin

Run the installer from your project repository. It installs only into the project's local `.opencode/` directory; global installation to `~/.opencode/` is not supported.

Run the installer, then sign in to ART MCP:

```bash
curl -fsSL https://raw.githubusercontent.com/satyarth934/art-bundle-plugin/main/install.sh | bash
opencode mcp auth art-mcp
```

The installer dynamically resolves the latest stable release (skipping pre-release candidates) and downloads the release archive directly.

#### Installing Specific Versions or Release Candidates

To install a specific version, release candidate (RC), or branch/commit, pass `ART_BUNDLE_PLUGIN_VERSION`:

```bash
# Install a specific release or release candidate (RC)
curl -fsSL https://raw.githubusercontent.com/satyarth934/art-bundle-plugin/main/install.sh | ART_BUNDLE_PLUGIN_VERSION=v1.1.0-rc.1 bash

# Or pass the version via CLI argument:
curl -fsSL https://raw.githubusercontent.com/satyarth934/art-bundle-plugin/main/install.sh | bash -s -- --version v1.1.0-rc.1
```

The installer creates `.opencode/` when needed, merges the ART-MCP configuration, and copies the skills, agents, plugin, and remote container path guard.

The script will:
- Find your local `.opencode/` directory
- Copy skills, agents, and plugins to your project
- Configure MCP server connection locally
- Verify connectivity

For local development, you can install directly from an uncommitted checkout
without downloading GitHub release archives:

```bash
ART_BUNDLE_PLUGIN_DIR="/path/to/art-bundle-plugin" ./install.sh
```

The environment variable changes only where the plugin files are read from;
installation still targets the current project's local `.opencode/` directory.
Normal users should omit it and use the GitHub-based installation flow.

### 3. Verify Installation

In OpenCode, you should see:
- `media-optimization` skill available
- All 5 agents loaded (art-specialist, liquid-handler-specialist, etc.)
- MCP server connection active

### 4. Start Your First Experiment

```
User: I want to optimize my media composition for higher titers
OpenCode: I'll use the media-optimization skill to guide you through...
```

The skill will prompt you for:
- Project name/slug (to organize your work)
- Experimental parameters and constraints

---

## System Requirements

| Component | Requirement |
|-----------|------------|
| **OpenCode** | v1.0+ |
| **Node.js** | v14+ (optional, for automatic config merging) |
| **curl** | For installer downloading and MCP connectivity test |
| **tar** | For extracting release archives |
| **Bash** | 4.0+ |
| **Network** | Access to `https://art-mcp-1005318772721.us-west1.run.app/mcp` |

---

## Installation Details

### What Gets Installed

Files are installed to your **local project directory** (`.opencode/`), not globally:

```
.opencode/                           ← Local to your project
├── skills/
│   └── media-optimization/          ← Your new skill
│       ├── SKILL.md                 ← Orchestration guide
│       ├── templates/               ← 14 template files
│       └── media-optimization-reference.md
│
└── agents/
    ├── art-specialist.md            ← New agents
    ├── liquid-handler-specialist.md
    ├── vantage-handler.md
    ├── literature-reviewer.md
    └── subtask-generalist.md
```

**IMPORTANT**: Installation is always PROJECT-LEVEL only. There is NO global installation mode.

### Configuration

MCP server configuration is automatically added to your **local project** `opencode.jsonc`:

```json
{
  "mcp": {
    "art-mcp": {
      "type": "remote",
      "url": "https://art-mcp-1005318772721.us-west1.run.app/mcp",
      "enabled": true
    }
  }
}
```

OpenCode manages OAuth. If upgrading an existing ART MCP entry, remove its old `Authorization` header, then run `opencode mcp auth art-mcp`.

If you need to manually configure, see `opencode-mcp-config.jsonc`.

---

## User Isolation & Multi-User Support

This plugin supports multiple scientists working simultaneously:

### How It Works

1. Sign in through OpenCode; ART MCP determines the owner from that connection.
2. Choose a project slug such as `flaviolin_opt_cycle1`.
3. Use paths relative to that project, such as `data/input.csv` or `analyze.py`. Directory prefixes are optional.
4. The file tools scope uploads, lists and downloads to the signed-in user's projects, even when users choose the same project name.

### Key Benefits

- ✅ Multiple users can work on the same project names without interference
- ✅ Authenticated ownership for file tool requests
- ✅ Team collaboration while maintaining isolation
- ✅ Easy to manage multiple experiments per scientist

---

## Documentation

### For New Users

Start here:
1. **[PLUGIN_SETUP.md](PLUGIN_SETUP.md)** — Post-installation guide with troubleshooting
2. **[README.md](README.md)** — This file

### For Developers

Understanding the system:
1. **[docs/USER_ISOLATION_PATTERN.md](docs/USER_ISOLATION_PATTERN.md)** — How user/project isolation works
2. **HYBRID_MIGRATION.md** — Future v2 roadmap

### Reference Materials

In the media-optimization skill:
- `SKILL.md` — Complete orchestration workflow and phase descriptions
- `media-optimization-reference.md` — Technical formulas and API documentation
- `templates/liquid-handler-reference.md` — Liquid handling calculations guide

---

## Common Workflows

### Workflow 1: Run Complete Optimization Cycle

```
1. Provide: email + project slug
2. Provide: standard recipe CSV
3. Provide: historical training data (optional)
4. Skill dispatches to liquid-handler-specialist
   → Calculate stock concentrations and bounds
5. Skill dispatches to art-specialist
   → Run ART optimization
6. Skill generates robotic instructions
7. You validate and approve outputs
```

### Workflow 2: Skip to ART Recommendations Only

```
1. Provide: email + project slug
2. Provide: bounds and training data
3. Skip phases 1-3 (bounds calculation)
4. Go directly to phase 4 (ART optimization)
5. Get recommendations without robotic instructions
```

### Workflow 3: Generate Robotic Instructions from Existing Data

```
1. Provide: email + project slug
2. Provide: bounds + stock files from previous cycle
3. Skip phases 1-4
4. Go directly to phase 5 (target concentrations)
5. Generate and validate robotic instructions
```

---

## Troubleshooting

### Installation Issues

**Problem**: `install.sh` cannot find OpenCode directory
- **Solution**: Create `~/.opencode` manually and re-run install.sh

**Problem**: Node.js not found
- **Solution**: Install Node.js or manually add MCP config to opencode.json (see PLUGIN_SETUP.md)

**Problem**: MCP connectivity test fails
- **Solution**: Check network access to art-mcp server URL or see PLUGIN_SETUP.md

### Usage Issues

**Problem**: Agents say "media_compiler not found"
- **Solution**: Ensure art-core service is running and accessible

**Problem**: Scripts fail with permission errors
- **Solution**: Check the project slug and the project-relative file path returned by the MCP tools.

**Problem**: "File not found" when loading data
- **Solution**: Ensure files are in your project directory, not in other users' directories

See [PLUGIN_SETUP.md](PLUGIN_SETUP.md) for more troubleshooting steps.

---

## Support & Questions

For issues or questions:
1. Check [PLUGIN_SETUP.md](PLUGIN_SETUP.md) troubleshooting section
2. Review [docs/USER_ISOLATION_PATTERN.md](docs/USER_ISOLATION_PATTERN.md) for user/project context
3. Consult skill documentation in `.opencode/skills/media-optimization/`

---

## What's Next?

### Getting Started
```bash
# Follow Quick Start above, then:
opencode
# Select media-optimization skill
# Follow the prompted workflow
```

### Learning More
- Read PLUGIN_SETUP.md for detailed post-installation guide
- Explore media-optimization skill documentation
- Review template examples in `.opencode/skills/media-optimization/templates/`

### Future Enhancements (v2)

See **HYBRID_MIGRATION.md** for planned improvements:
- Automated releases and updates
- Enhanced distribution packaging
- GitHub Actions integration

---

## License

This plugin is distributed under the BSD 3-Clause License. See [LICENSE](LICENSE) file for details.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | July 2026 | Initial MVP release |

---

**Ready to optimize your media?** Run `./install.sh` to get started! 🚀
