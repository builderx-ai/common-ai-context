# Basic Usage Example

This example demonstrates how to use BuildX AI common contexts in a simple TypeScript project.

## Setup

1. **Initialize your project with BuildX AI contexts**:

```bash
ctx init --from-url https://github.com/builderx-ai/common-ai-context
```

This will copy the common AI contexts to your project's `.context/` directory.

2. **Verify the setup**:

```bash
ctx list
```

You should see:
- `.context/AGENTS.md` - AI agent execution guidelines
- Other context files from the common repository

## What Gets Created

After running `ctx init`, your project will have:

```
your-project/
├── .context/
│   ├── AGENTS.md        # Copied from common-ai-context
│   └── PROJECT.md       # Project-specific context (optional)
├── src/
│   └── index.ts
└── package.json
```

## AI Behavior

Once the contexts are in place, AI coding assistants (Claude, Cursor, etc.) will:

- ✅ Follow TDD cycle during development
- ✅ Use semantic commit messages
- ✅ Execute autonomously with minimal confirmations
- ✅ Maintain code quality standards
- ✅ Keep documentation synchronized

## Customization

You can add project-specific contexts:

```bash
# Add a project-specific context file
echo "# Project-Specific Rules" > .context/PROJECT.md
```

The AI will respect both common and project-specific rules, with project-specific rules taking precedence.

## Example Workflow

1. **Ask AI to add a new feature**:
   ```
   "Add a user authentication module"
   ```

2. **AI will automatically**:
   - Write tests first (TDD)
   - Implement minimal working code
   - Refactor for quality
   - Update documentation
   - Create semantic commits

3. **All following BuildX AI standards** defined in `AGENTS.md`

## Next Steps

- Explore other templates in `../templates/`
- Customize contexts for your specific needs
- Share improvements back to common-ai-context repository
