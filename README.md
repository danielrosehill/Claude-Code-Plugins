![Daniel's Claude plugin library](banner.png)

![Claude Code](https://img.shields.io/badge/Claude_Code-Project-8A2BE2?style=for-the-badge&logo=anthropic)

**Write-up:** [Claude Code plugins for non-coding work: homelab, data, media and admin](https://blog.danielrosehill.com/posts/claude-code-plugins-non-coding-workflows-xlkdop/)

**Last Updated:** October 2026

[![Claude Code Projects Index](https://img.shields.io/badge/Claude_Code-Projects_Index-orange?style=for-the-badge)](https://claude.danielrosehill.com/)
[![Claude Code Projects Index](https://img.shields.io/badge/Claude_Code-Repos_Index-blue?style=for-the-badge)](https://github.com/danielrosehill/Claude-Code-Projects-Index)
[![GitHub Master Index](https://img.shields.io/badge/GitHub-Master_Index-green?style=for-the-badge&logo=github)](https://github.com/danielrosehill/Start-Here)

🌐 **Browse the full Claude Code Projects Index at [claude.danielrosehill.com](https://claude.danielrosehill.com/)** — searchable catalog of all plugins, skills, and Claude Code projects.

A comprehensive marketplace of Claude Code plugins for developers, system administrators, content creators, and productivity enthusiasts. These plugins extend Claude Code with specialized slash commands and agents for various workflows.

🧭 **New here? Start with [`marketplace-guide`](https://github.com/danielrosehill/Claude-Marketplace-Guide-Plugin).** Install it and ask Claude *"what's in the marketplace?"* or *"is there a plugin for X?"*. It browses all plugins by theme (Israel & Hebrew, homelab, Linux desktop, Claude Code tooling, shopping, writing…), recommends plugins for a task and shows what's new. It reads the live manifest, so it is always current.

```bash
/plugin install marketplace-guide@danielrosehill
```

📋 **[Browse plugins by category](docs/categories/README.md)** — every plugin with its description, source repository and install command

## Available Plugins

**219 plugins across 19 categories.** Browse a category below, then install any plugin with:

```bash
/plugin install <plugin-name>@danielrosehill
```

| Category | Plugins | Contents |
| --- | ---: | --- |
| **[Linux Sysadmin](docs/categories/linux-sysadmin.md)** | 27 | `backup-planner`, `batch-optical-archivist`, `conda-manager`, `copyq-scripting`, `debugging`, `device-sync`, `docker-manager`, … (20 more) |
| **[AI & Context](docs/categories/ai-context.md)** | 25 | `ai-engineering`, `ai-model-research`, `ai-studio-builder`, `batch-inference`, `chatgpt-agent-builder`, `chatgpt-importer`, `context-mgmt`, … (18 more) |
| **[Media Editing](docs/categories/media-editing.md)** | 22 | `ai-video-producer`, `audio-production`, `audio-voice-id`, `avp-music-video`, `gimp`, `google-photos`, `hardware-id-annotation`, … (15 more) |
| **[Documentation & Writing](docs/categories/documentation-writing.md)** | 21 | `ai-attribution`, `comparison-artifacts`, `content-writing`, `decision-flowcharts`, `dev-project-docs`, `document-to-markdown`, `docx-redline`, … (14 more) |
| **[Personal Productivity](docs/categories/personal-productivity.md)** | 20 | `agent-exchange`, `brainstorm`, `budgeting`, `business-idea-eval`, `decision-evaluation-framework`, `declutter-genie`, `diary-planner`, … (13 more) |
| **[Research & Learning](docs/categories/research-learning.md)** | 18 | `air-quality-toolkit`, `geopol-sim`, `israel-gis`, `israel-osint`, `jewish-texts-reference`, `jewish-utilities`, `knowledge-documentation`, … (11 more) |
| **[Repo Scaffolding & Retrofitting](docs/categories/repo-scaffolding-retrofitting.md)** | 13 | `agent-ready-website`, `agentic-dev-workflows`, `dev-tools`, `favorite-plugins-installers`, `flow-control`, `kaizen`, `license-populator`, … (6 more) |
| **[Privacy & Security](docs/categories/privacy-security.md)** | 11 | `dehashed`, `digital-evidence`, `gpg-ops`, `hardware-auth-keys`, `network-forensics`, `obfuscation-tools`, `plugin-vault`, `pseudospam-filter`, … (3 more) |
| **[Regional](docs/categories/regional.md)** | 10 | `ikea-israel`, `israel-agent-skills`, `israel-foi`, `israel-open-data`, `israel-opening-hours`, `israel-post`, `maccabi-online-skills`, … (3 more) |
| **[Data & Datasets](docs/categories/data-datasets.md)** | 8 | `data-annotation`, `data-transformations`, `data-utils`, `data-visualisation-and-publishing`, `hf-publisher-tools`, `synthetic-data`, … (2 more) |
| **[Network & Smart Home](docs/categories/network-smart-home.md)** | 8 | `adb-ops`, `cf-domain-reg-ops`, `home-assistant-mgmt`, `home-audio`, `mqtt-observability`, `network-playbook`, `tasker-adb`, `zigbee-home-maintenance` |
| **[Hardware & Maker](docs/categories/hardware-maker.md)** | 7 | `bios-tuning`, `hardware-spec-assembly`, `imagemeter`, `label-printer`, `macro-deck`, `nfc-ops`, `obd-diagnostics` |
| **[Marketing & Shopping](docs/categories/marketing-shopping.md)** | 7 | `aliexpress-shopper`, `amazon`, `bh-photo`, `freight-vol-calculator`, `pr-media-work`, `procurement-tools`, `shopping` |
| **[QA & Agent Sessions](docs/categories/qa-agent-sessions.md)** | 6 | `agent-browsers`, `agent-deconfliction`, `ai-eval`, `multisession`, `passive-aggressive-pa`, `rudder` |
| **[Git & GitHub](docs/categories/git-github.md)** | 4 | `gist-writer`, `github-explorer`, `github-ops`, `start-here` |
| **[Data Discovery](docs/categories/data-discovery.md)** | 3 | `browser-data-capture`, `local-web-capture`, `site-skill-builder` |
| **[Health](docs/categories/health.md)** | 3 | `family-systems-context`, `guava-health`, `spd-helper` |
| **[Publishing & CMS](docs/categories/publishing-cms.md)** | 3 | `buttondown-mgmt`, `kdp-publishing`, `long-form-content` |
| **[Staging](docs/categories/staging.md)** | 3 | `career`, `resource-list-builder`, `smart-home` |

Full descriptions and per-plugin install commands live on each category page — see the [category index](docs/categories/README.md).

## Installation

### Add This Marketplace

First, add this marketplace to your Claude Code installation:

```bash
/plugin marketplace add https://github.com/danielrosehill/Claude-Code-Plugins
```

### Install Individual Plugins

After adding the marketplace, install any plugin:

```bash
/plugin install {plugin-name}@danielrosehill
```

**Examples:**
```bash
/plugin install ai-engineering@danielrosehill
/plugin install repo-mgmt@danielrosehill
/plugin install content-writing@danielrosehill
```

### Install Multiple Plugins

You can install multiple plugins by repeating the installation command for each one you need.

## Popular Plugin Combinations

### Full Stack Developer Setup
```bash
/plugin install repo-mgmt@danielrosehill
/plugin install dev-tools@danielrosehill
/plugin install technical-docs@danielrosehill
/plugin install debugging@danielrosehill
```

### AI/ML Developer Setup
```bash
/plugin install ai-engineering@danielrosehill
/plugin install repo-mgmt@danielrosehill
/plugin install ai-model-research@danielrosehill
```

### System Administrator Setup
```bash
/plugin install desktop-manager@danielrosehill
/plugin install ubuntu-admin@danielrosehill
/plugin install ubuntu-security@danielrosehill
/plugin install linux-debugging@danielrosehill
```

### Content Creator Setup
```bash
/plugin install content-writing@danielrosehill
/plugin install technical-docs@danielrosehill
/plugin install audio-production@danielrosehill
/plugin install video-editing@danielrosehill
/plugin install remote-video-editing@danielrosehill
/plugin install image-production@danielrosehill
```

### Personal Productivity Setup
```bash
/plugin install filesystem-organiser@danielrosehill
/plugin install personal-planning@danielrosehill
/plugin install schedule-manager@danielrosehill
/plugin install budgeting@danielrosehill
```

## Plugin Structure

Each plugin follows the standard Claude Code plugin structure:

```
CC-Plugin-{name}/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── commands/                 # Slash commands
│   └── {category}/
│       └── command.md
├── agents/                   # Custom agents (if applicable)
├── skills/                   # Agent skills (if applicable)
└── README.md
```

## Usage

After installing a plugin, you can:

1. **View available commands**: Run `/help` to see all installed commands
2. **Use slash commands**: Type `/` followed by the command name
3. **Explore plugin features**: Check the plugin's repository README for detailed documentation

## Contributing

Each plugin lives in its own repository — this repo is the marketplace manifest only.

1. For a change to a **plugin**, open an issue or pull request on that plugin's own repository (linked from its category page)
2. For a problem with the **catalogue** itself — a wrong description, a broken link, a miscategorised plugin — open an issue here
3. Submit a pull request with a clear description of your improvements

## License

All plugins are licensed under the MIT License. See individual plugin repositories for details.

## Author

**Daniel Rosehill**
- Website: [danielrosehill.com](https://danielrosehill.com)
- Email: public@danielrosehill.com
- GitHub: [@danielrosehill](https://github.com/danielrosehill)
 