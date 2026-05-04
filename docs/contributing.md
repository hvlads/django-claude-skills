# Contributing Guide

Thank you for your interest in contributing to Django Claude Skills!

## How to Contribute

### Reporting Issues

- Use [GitHub Issues](https://github.com/hvlads/django-claude-skills/issues)
- Provide clear description and reproduction steps
- Include Django version, Python version, and skill name

### Suggesting New Skills

- Open a [Discussion](https://github.com/hvlads/django-claude-skills/discussions)
- Describe the problem the skill would solve
- Outline the proposed workflow
- Get feedback before implementing

### Contributing a New Skill

1. **Fork and Clone:**
   ```bash
   git clone https://github.com/hvlads/django-claude-skills.git
   cd django-claude-skills
   git checkout -b feature/my-new-skill
   ```

2. **Create Skill Directory:**
   ```bash
   mkdir -p skills/my-skill-name
   cd skills/my-skill-name
   ```

3. **Create Required Files:**
   - `SKILL.md` - Skill definition (required)
   - `README.md` - User documentation (required)
   - `config.example.json` - Configuration template (optional)

4. **Follow Skill Structure:**

   **SKILL.md Template:**
   ```markdown
   ---
   name: my-skill-name
   description: Brief one-line description (shown in skill list)
   args: <optional_argument>
   examples:
     - /my-skill-name arg1
     - /my-skill-name arg2
   ---

   # Skill Name - Full Title

   Detailed description of what the skill does.

   ## Input Options

   Describe how to invoke the skill.

   ## Workflow

   Step-by-step explanation of what happens when skill is invoked.

   ## Instructions

   Detailed instructions for Claude Code on how to execute the skill.

   ### Step 1: ...
   ### Step 2: ...
   
   ## Important Notes

   - Key constraints
   - Best practices
   - Gotchas

   ## Error Handling

   How to handle common errors.
   ```

   **README.md Template:**
   ```markdown
   # Skill Name

   Brief description.

   ## Features

   - Feature 1
   - Feature 2

   ## Prerequisites

   Required tools and configuration.

   ## Installation

   How to install this specific skill.

   ## Usage

   Examples of how to use the skill.

   ## Example Output

   What the skill produces.

   ## Configuration

   Config options if applicable.
   ```

5. **Test Your Skill:**
   ```bash
   # Install locally
   cp -r skills/my-skill-name ~/.claude/skills/
   
   # Test in Claude Code
   cd /path/to/test/django/project
   claude
   # Try: /my-skill-name
   ```

6. **Update Main README:**
   Add your skill to the "Available Skills" section in the root `README.md`.

7. **Commit and Push:**
   ```bash
   git add skills/my-skill-name
   git commit -m "feat: add my-skill-name skill"
   git push origin feature/my-skill-name
   ```

8. **Create Pull Request:**
   - Go to GitHub and create PR
   - Link to any related issues/discussions
   - Describe what the skill does and why it's useful
   - Include example usage and output

## Skill Guidelines

### Naming

- Use `kebab-case` for directory names
- Keep names short and descriptive
- Examples: `silk-optimizer`, `test-generator`, `migration-helper`

### Scope

- Skills should solve **one specific problem** well
- Don't combine unrelated functionality
- If a skill becomes too complex, consider splitting

### Documentation

- **SKILL.md** is for Claude Code (instructions for the AI)
- **README.md** is for users (how to install and use)
- Keep both up to date
- Include examples and expected output

### Testing

Before submitting:
- Test the skill on a real Django project
- Verify all steps in the workflow work
- Check error handling
- Test with different Django versions if applicable

### Dependencies

- Minimize external dependencies
- Document all requirements clearly
- Use MCP servers where appropriate (for database access, APIs, etc.)

## Code Style

### SKILL.md Style

- Use clear, imperative language ("Query the database", not "Queries the database")
- Include SQL queries, code examples, file paths
- Be specific about expected behavior
- Handle edge cases explicitly

### README.md Style

- Start with brief one-line description
- Use emoji sparingly (only in main sections)
- Include "Prerequisites" section
- Show example commands with output
- Link to related documentation

## Review Process

1. **Automated checks** (if applicable)
2. **Manual review** by maintainers
3. **Testing** on sample Django projects
4. **Feedback** and requested changes
5. **Approval and merge**

## Getting Help

- **Questions**: [GitHub Discussions](https://github.com/hvlads/django-claude-skills/discussions)
- **Bugs**: [GitHub Issues](https://github.com/hvlads/django-claude-skills/issues)
- **Pull Request help**: Comment on your PR

## Recognition

Contributors will be:
- Listed in release notes
- Mentioned in README contributors section
- Credited in skill-specific documentation

## License

By contributing, you agree that your contributions will be licensed under the MIT License.