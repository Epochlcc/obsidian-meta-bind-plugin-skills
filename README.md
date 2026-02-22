# Obsidian Meta Bind Plugin Skill

Agent Skills for use with Obsidian.

These skills follow the [Agent Skills specification](https://agentskills.io/specification) so they can be used by any skills-compatible agent, including Claude Code and Codex CLI.

## Installation

### Manually

#### Claude Code

Add the contents of this repo to a `/.claude` folder in the root of your Obsidian vault (or whichever folder you're using with Claude Code). See more in the [official Claude Skills documentation](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).

#### Codex CLI

Copy the skill into your Codex skills path (typically `~/.codex/skills`). See the [Agent Skills specification](https://agentskills.io/specification) for the standard skill format.

## About This Skill

This skill provides comprehensive documentation for the **Obsidian Meta Bind Plugin** — an Obsidian plugin that makes notes interactive with inline input fields, metadata displays (view fields), and buttons.

### What is Meta Bind?

Meta Bind allows you to create input and view fields inside your notes. Those fields can be bound to frontmatter properties, keeping them in sync. This allows you to edit and view frontmatter properties inside your notes.

For example, create a toggle bound to a frontmatter property named `done`:
```markdown
`INPUT[toggle:done]`
```

When you click the toggle, the `done` property switches between `true` and `false`.

### Key Features

| Feature | Syntax | Description |
|---------|--------|-------------|
| Toggle | `INPUT[toggle:property]` | Checkbox (true/false) |
| Number | `INPUT[number:property]` | Numeric input |
| Slider | `INPUT[slider:property]` | Range slider |
| Select | `INPUT[inlineSelect:property]` | Dropdown |
| View Value | `VIEW[{property}]` | Display frontmatter value |
| View Math | `VIEW[{a} * {b}][math]` | Compute expressions |
| Button | `BUTTON[id]` | Interactive button |

### Use Cases

- Dynamic note templates
- Task tracking systems
- Interactive checklists
- Project management dashboards
- Reading progress trackers

### Documentation

For complete Meta Bind documentation, visit: [Meta Bind Docs](https://mprojectscode.github.io/obsidian-meta-bind-plugin-docs)

## License

This skill documentation is licensed under **GPL-3.0** to match the original plugin license.

See [LICENSE](LICENSE) for details.

## Credits

This skill documentation is independently maintained and is not affiliated with the official Meta Bind plugin.

Special thanks to the original plugin author and contributors:

- **mProjectsCode** — Original plugin author https://github.com/mProjectsCode/obsidian-meta-bind-plugin

  
