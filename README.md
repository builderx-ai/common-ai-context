# BuildX AI - Common AI Context

A centralized repository of shared AI coding contexts, rules, and conventions for BuildX AI projects.

## Overview

This repository serves as a **content/configuration source** for the `ctx` command-line tool. It provides standardized AI context rules that ensure consistent AI-assisted development practices across all BuildX AI projects.

## Purpose

- 📝 **Centralized Rules**: Single source of truth for BuildX AI coding standards
- 🔄 **Reusable Contexts**: Share common AI contexts across multiple projects
- 🎯 **Consistent Quality**: Maintain uniform code quality and development practices
- 🚀 **Easy Integration**: Use with `ctx` CLI for seamless project setup

## Structure

```
.
├── contexts/           # AI context files for different tools
│   ├── AGENTS.md      # General AI agent execution guidelines
│   ├── CLAUDE.md      # Claude-specific coding guidelines
│   └── CURSOR.md      # Cursor-specific guidelines
├── templates/          # Project templates
│   └── typescript/    # TypeScript project template
└── examples/           # Usage examples
    └── basic/         # Basic usage example
```

## Usage with ctx CLI

### Initialize a new project with BuildX AI contexts

```bash
# Initialize from this repository
ctx init --from-url https://github.com/builderx-ai/common-ai-context

# Or use a specific template
ctx init --template typescript
```

### Add contexts to existing project

```bash
# Add all BuildX AI contexts
ctx add --from-url https://github.com/builderx-ai/common-ai-context/contexts

# Add specific context
ctx add --file https://raw.githubusercontent.com/builderx-ai/common-ai-context/main/contexts/AGENTS.md
```

## Context Files

### AGENTS.md
General AI agent execution guidelines applicable to all AI coding assistants:
- Core principles (KISS, YAGNI, DRY)
- Execution rules and workflow
- TDD cycle and commit discipline
- Quality assurance standards

### CLAUDE.md
Claude-specific project guidelines (coming soon)

### CURSOR.md
Cursor-specific coding rules (coming soon)

## Contributing

When adding or modifying contexts:
1. Use semantic commit conventions (`feat:`, `fix:`, `docs:`, etc.)
2. Test with actual projects using `ctx` CLI
3. Update this README if adding new contexts
4. Keep rules focused and actionable

## License

MIT
