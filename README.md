# SuperClaude v3

A framework that extends Claude Code with 16 specialized commands, smart personas, and MCP server integration.

[![MIT License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PyPI version](https://img.shields.io/pypi/v/SuperClaude.svg)](https://pypi.org/project/SuperClaude/)
[![GitHub stars](https://img.shields.io/github/stars/NomenAK/SuperClaude?style=social)](https://github.com/NomenAK/SuperClaude)
[![GitHub issues](https://img.shields.io/github/issues/NomenAK/SuperClaude)](https://github.com/NomenAK/SuperClaude/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/NomenAK/SuperClaude/blob/master/CONTRIBUTING.md)

---

⚠️ **Fresh Out of Beta!**

This is an initial release - bugs may occur as we continue improving. Perfect for experimentation and development workflows! 😊

---

## What Makes SuperClaude v3 Special?

Built from the ground up with a focus on simplicity, reliability, and performance.

- **16 Specialized Commands**: Essential commands for the most common development tasks like `/sc:implement`, `/sc:build`, `/sc:design`, `/sc:analyze`, `/sc:troubleshoot`, `/sc:test`, and `/sc:improve`.
- **Smart Personas**: Domain specialists that jump in when relevant, such as 🏗️ `architect` for systems design, 🎨 `frontend` for UI/UX focus, and 🛡️ `security` for vulnerability analysis.
- **MCP Server Integration**: External tools that connect when useful, including `Context7` for official docs, `Sequential` for multi-step thinking, and `Magic` for UI components.

---

## What's Working Well

- Installation suite (rewritten from ground up)
- Core framework with 9 documentation files
- 16 slash commands for development tasks
- MCP server integration (Context7, Sequential, Magic, Playwright)
- Unified CLI installer for easy setup

---

## Known Issues

- Initial release - bugs are expected
- Some features may not work perfectly yet
- Documentation is still being improved
- Hooks system was removed (coming back in v4)

---

## Installation Guide

Two-step process: Install the package, then run the installer.

### 1. Install the Package

**Option A: From PyPI (Recommended)**
```bash
uv add SuperClaude
```

**Option B: From Source**
```bash
git clone https://github.com/NomenAK/SuperClaude.git
cd SuperClaude
uv sync
```

> ⚠️ **Note**: Make sure the `.venv` is activated before running any commands like `SuperClaude`.
```bash
source .venv/bin/activate # ✅ Activate the virtual environment
```

### 2. Run the Installer
```bash
# Quick setup (recommended)
SuperClaude install

# Interactive selection
SuperClaude install --interactive

# Developer setup
SuperClaude install --profile developer
```
That's it! 🎉 The installer handles everything: framework files, MCP servers, and Claude Code configuration.

---

### Upgrading from v2? Important!

- **Clean up first**: Uninstall v2 and delete `SuperClaude/`, `~/.claude/shared/`, and `~/.claude/commands/`.
- **Key Change**: `/build` is now `/sc:implement` for feature implementation.
- **Migration**: Replace v2 `/build myFeature` with v3 `/sc:implement myFeature`.

---

## Next Steps: Documentation & Guides

After installation, check out these comprehensive guides to get the most out of SuperClaude v3:

- [**User Guide**](https://github.com/NomenAK/SuperClaude/blob/master/Docs/superclaude-user-guide.md): Complete overview & getting started
- [**Commands Guide**](https://github.com/NomenAK/SuperClaude/blob/master/Docs/commands-guide.md): All 16 slash commands explained
- [**Personas Guide**](https://github.com/NomenAK/SuperClaude/blob/master/Docs/personas-guide.md): Understanding the persona system
- [**Installation Guide**](https://github.com/NomenAK/SuperClaude/blob/master/Docs/installation-guide.md): Detailed installation instructions
- [**Flags Guide**](https://github.com/NomenAK/SuperClaude/blob/master/Docs/flags-guide.md): Command flags and options
- [**Contributing**](https://github.com/NomenAK/SuperClaude/blob/master/CONTRIBUTING.md): How to contribute to the project

---

## 16 Essential Commands

### Development
- `/sc:implement`: Build features
- `/sc:build`: Compile/package
- `/sc:design`: UI/UX design

### Analysis
- `/sc:analyze`: Code analysis
- `/sc:troubleshoot`: Debug issues
- `/sc:explain`: Code explanation

### Quality
- `/sc:improve`: Code enhancement
- `/sc:test`: Testing suites
- `/sc:cleanup`: Code cleanup

### Utilities
- `/sc:document`: Documentation
- `/sc:git`: Git operations
- `/sc:estimate`: Time estimates
- `/sc:task`: Task management

---

## Smart Personas

- 🏗️ **architect**: Systems design and architecture planning
- 🎨 **frontend**: UI/UX and accessibility focused development
- ⚙️ **backend**: APIs and infrastructure development
- 🔍 **analyzer**: Debugging and problem-solving specialist
- 🛡️ **security**: Security concerns and vulnerability assessment
- ✍️ **scribe**: Documentation and technical writing

*+ 3 more specialists that jump in when relevant! They don't always pick perfectly, but usually get it right! 😊*

---

## SuperClaude Contributors

Amazing developers who make SuperClaude possible.

[![SuperClaude Contributors](https://contrib.rocks/image?repo=NomenAK/SuperClaude&max=100&columns=20)](https://github.com/NomenAK/SuperClaude/graphs/contributors)

*Loading... contributors and counting! [View all contributors →](https://github.com/NomenAK/SuperClaude/graphs/contributors)*

---

## SuperClaude_Website Contributors

Amazing developers who make the SuperClaude Website possible.

[![SuperClaude Website Contributors](https://contrib.rocks/image?repo=SuperClaude-Org/SuperClaude_Website&max=100&columns=20)](https://github.com/SuperClaude-Org/SuperClaude_Website/graphs/contributors)

- **[NomenAK](https://github.com/NomenAK)**: Project Creator & Lead Developer
- **[Mithun Gowda B](https://github.com/mithun50)**: Collaborator & Contributor
- **[Contributors](https://github.com/NomenAK/SuperClaude/graphs/contributors)**: Community Members

---

## Want to Contribute?

We welcome contributions of all kinds! From bug reports to new features, documentation improvements to code reviews.

- [**Report Issues**](https://github.com/NomenAK/SuperClaude/issues)
- [**Contribute Code**](https://github.com/NomenAK/SuperClaude/blob/master/CONTRIBUTING.md)
- [**Sponsor Development**](https://github.com/sponsors/NomenAK) ❤️

---

## Frequently Asked Questions

**Why was the hooks system removed?**
> It was getting complex and buggy. We're redesigning it properly for v4.

**Does this work with other AI assistants?**
> Currently Claude Code only, but v4 will have broader compatibility.

**Is this stable enough for daily use?**
> The basic stuff works pretty well, but definitely expect some rough edges since it's a fresh release. Probably fine for experimenting! 🧪

**How does SuperClaude ensure privacy?**
> SuperClaude runs 100% locally with no third-party servers or data collection. It's open source and MIT licensed.

**What's coming in v4?**
> We're hoping to work on hooks system redesign, more MCP integrations, better performance, additional personas, and cross-CLI support. No timeline promises though! 😅

---

##
<div align="center">
  <a href="https://superclaude-org.github.io/SuperClaude_Website/">
    <img src="https://superclaude-org.github.io/SuperClaude_Website/assets/images/logo2.png" alt="SuperClaude Logo" width="100">
  </a>
  <h3>SuperClaude v3</h3>
  <p>Advanced Development Framework for Claude Code</p>
</div>

| Documentation | Community | Resources |
|---|---|---|
| [User Guide](https://github.com/NomenAK/SuperClaude/blob/master/Docs/superclaude-user-guide.md) | [GitHub Issues](https://github.com/NomenAK/SuperClaude/issues) | [Changelog](https://github.com/NomenAK/SuperClaude/releases) |
| [Commands Guide](https://github.com/NomenAK/SuperClaude/blob/master/Docs/commands-guide.md) | [Discussions](https://github.com/NomenAK/SuperClaude/discussions) | [Roadmap](https://github.com/NomenAK/SuperClaude/projects) |
| [Installation Guide](https://github.com/NomenAK/SuperClaude/blob/master/Docs/installation-guide.md) | [Contributing](https://github.com/NomenAK/SuperClaude/blob/master/CONTRIBUTING.md) | [License](https://opensource.org/licenses/MIT) |
| [Personas Guide](https://github.com/NomenAK/SuperClaude/blob/master/Docs/personas-guide.md) | [Contributors](https://github.com/NomenAK/SuperClaude/graphs/contributors) | |
| [Flags Guide](https://github.com/NomenAK/SuperClaude/blob/master/Docs/flags-guide.md) | | |

© 2025 SuperClaude. Released under MIT License.

*Built by developers who got tired of generic responses. Hope you find it useful!* 🙂
