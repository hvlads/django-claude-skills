# Django Claude Skills

> A collection of Claude Code skills for Django development automation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-blue)](https://claude.ai/code)
[![Django](https://img.shields.io/badge/Django-3.2+-green)](https://www.djangoproject.com/)

## 🎯 What is this?

**Claude Code skills** are custom commands that extend Claude Code with specialized capabilities for Django development. This repository is a collection of production-ready skills that automate common tasks.

## 📦 Available Skills

### 🚀 [Silk Optimizer](skills/silk-optimizer/)

Automatically detects and fixes N+1 queries, missing indexes, and performance issues using Django Silk profiling.

**Capabilities:**
- ✅ N+1 query detection (587 queries → 23 queries)
- ✅ Missing database indexes
- ✅ Inefficient serializers optimization
- ✅ Unused field loading detection
- ✅ Automatic fix generation with diffs

**Usage:**
```bash
/silk-optimizer /api/your-endpoint
```

**Real results:** 587 queries → 23 (-96%), 7.5s → 1.1s (-85%)

[Read more →](skills/silk-optimizer/README.md)

---

## 🚀 Quick Start

### Prerequisites

- [Claude Code](https://claude.ai/code) installed
- Python 3.11+
- Django 3.2+ project

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/hvlads/django-claude-skills.git
cd django-claude-skills
```

2. **Install a skill:**
```bash
# Copy skill to Claude Code directory
cp -r skills/silk-optimizer ~/.claude/skills/
```

3. **Configure** (if needed):
```bash
cp ~/.claude/skills/silk-optimizer/config.example.json ~/.claude/skills/silk-optimizer/config.json
# Edit config.json with your settings
```

4. **Restart Claude Code** and use the skill:
```bash
cd /path/to/your/django/project
claude
# Type: /silk-optimizer /api/your-endpoint
```

## 📚 Documentation

- [Installation Guide](docs/installation.md) - Detailed setup instructions
- [Contributing Guide](docs/contributing.md) - How to add new skills

## 🤝 Contributing

Have an idea for a Django skill? Contributions are welcome!

1. Fork the repository
2. Create a new skill in `skills/{your-skill-name}/`
3. Follow the structure of existing skills
4. Submit a pull request

See [Contributing Guide](docs/contributing.md) for details.

## 🗺️ Roadmap

Future skills being considered:

- Test generator for Django models and APIs
- Migration helper for complex schema changes
- API documentation generator
- Security audit tool

Suggestions welcome in [Discussions](https://github.com/hvlads/django-claude-skills/discussions)!

## 📄 License

MIT License - see [LICENSE](LICENSE) file