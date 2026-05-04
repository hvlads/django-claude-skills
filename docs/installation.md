# Installation Guide

## Prerequisites

- **Claude Code**: Install from [claude.ai/code](https://claude.ai/code)
- **Python**: 3.11 or higher
- **Django**: 3.2 or higher
- **PostgreSQL**: 13 or higher (for Silk Optimizer)

## General Installation

### 1. Clone the Repository

```bash
git clone https://github.com/hvlads/django-claude-skills.git
cd django-claude-skills
```

### 2. Install a Skill

Skills are installed by copying them to Claude Code's skills directory:

```bash
# Linux/macOS
cp -r skills/{skill-name} ~/.claude/skills/

# Windows
xcopy /E /I skills\{skill-name} %USERPROFILE%\.claude\skills\{skill-name}
```

**Example:**
```bash
cp -r skills/silk-optimizer ~/.claude/skills/
```

### 3. Configure the Skill (if needed)

Some skills require configuration. Check for `config.example.json`:

```bash
# Copy example config
cp ~/.claude/skills/{skill-name}/config.example.json ~/.claude/skills/{skill-name}/config.json

# Edit with your settings
vim ~/.claude/skills/{skill-name}/config.json
```

### 4. Verify Installation

Start Claude Code in your Django project directory:

```bash
cd /path/to/your/django/project
claude
```

Type `/` to see available skills. Your installed skill should appear in the list.

## Skill-Specific Setup

### Silk Optimizer

**Additional Requirements:**

1. **Install Django Silk:**
   ```bash
   pip install django-silk
   ```

2. **Configure Silk in Django:**
   ```python
   # settings.py
   MIDDLEWARE = [
       # ... other middleware
       'silk.middleware.SilkyMiddleware',
   ]

   INSTALLED_APPS = [
       # ... other apps
       'silk',
   ]
   ```

3. **Run migrations:**
   ```bash
   python manage.py migrate silk
   ```

4. **Configure PostgreSQL MCP:**
   
   Add to your Claude Code MCP settings (`~/.config/claude/config.json`):
   ```json
   {
     "mcpServers": {
       "postgres-atlima": {
         "command": "npx",
         "args": ["-y", "@anthropic-ai/mcp-server-postgres", "postgresql://user:pass@localhost:5432/dbname"]
       }
     }
   }
   ```

5. **Configure skill:**
   ```bash
   cp ~/.claude/skills/silk-optimizer/config.example.json ~/.claude/skills/silk-optimizer/config.json
   ```
   
   Edit `config.json`:
   ```json
   {
     "baseUrl": "http://localhost:8000",
     "silkDashboard": "http://localhost:8000/silk"
   }
   ```

## Troubleshooting

### Skill Not Appearing

1. **Check directory structure:**
   ```bash
   ls ~/.claude/skills/{skill-name}/
   # Should show: SKILL.md and other files
   ```

2. **Restart Claude Code:**
   - Exit Claude Code completely
   - Start again in your project directory

3. **Check SKILL.md frontmatter:**
   - Must have `---` at start and end
   - Must have `name` and `description` fields

### Permission Errors

If you get permission errors when copying:

```bash
# Fix permissions
chmod -R 755 ~/.claude/skills/{skill-name}
```

### MCP Connection Errors (Silk Optimizer)

If PostgreSQL MCP connection fails:

1. **Test database connection:**
   ```bash
   psql postgresql://user:pass@localhost:5432/dbname
   ```

2. **Check MCP config path:**
   - macOS/Linux: `~/.config/claude/config.json`
   - Windows: `%APPDATA%\claude\config.json`

3. **Verify npx is installed:**
   ```bash
   npx --version
   ```

## Uninstallation

To remove a skill:

```bash
rm -rf ~/.claude/skills/{skill-name}
```

Restart Claude Code to apply changes.

## Next Steps

- Read skill-specific documentation in `skills/{skill-name}/README.md`
- Try the skill in your Django project
- Report issues on [GitHub Issues](https://github.com/hvlads/django-claude-skills/issues)