# DocMap

> A Claude Code skill that generates and maintains recursive directory-level documentation for software projects.

[中文文档](README_CN.md)

## What is DocMap?

DocMap is a skill for [Claude Code](https://claude.ai/code) that creates lightweight `.docmap.md` files in every directory of your project. These files serve as architectural navigation notes, helping both humans and AI agents quickly understand project structure.

## Features

- **Recursive Documentation** — Automatically generates `.docmap.md` for every meaningful directory
- **Smart Merge** — Preserves your handwritten notes when updating existing docs
- **Language Support** — Generate docs in English or Chinese
- **Mode-based** — Explicit on/off control (no auto-triggering)
- **Git-aware** — Respects `.gitignore` patterns and skips dependency folders
- **Concise Output** — Follows strict length guidelines (50-500 words per file)

## Installation

```bash
# Clone or download this repository
git clone https://github.com/Yoker531/docmap.git

# Create symlink to Claude Code skills directory
ln -sf /path/to/docmap ~/.claude/skills/docmap
```

## Usage

### Activate DocMap

```
Use DocMap on this project
```

or in Chinese:

```
用 DocMap 文档化这个项目
```

### Choose Language

```
# English (default)
Use English DocMap

# Chinese
用中文写 DocMap
```

### Deactivate DocMap

```
Exit DocMap
```

or

```
退出 DocMap
```

## Example Output

For a typical `src/auth/` directory, DocMap generates:

```markdown
# Authentication Module

## Purpose

Handles user authentication, session management, and JWT token lifecycle.

## Key Files

- `login.ts` → login flow and credential validation
- `jwt.ts` → token generation, verification, refresh
- `session.ts` → session storage and cleanup

## Structure

- `/providers` → external auth provider integrations (Google, GitHub)
- `/middleware` → Express middleware for route protection

## Notes

JWT validation is shared across backend services via the `verifyToken` export.
Session store uses Redis in production, in-memory for tests.
```

## Test Results

We ran DocMap against three test scenarios:

### Test 1: Small Project (Todo App)

| Metric | With DocMap | Without |
|--------|-------------|---------|
| Files generated | 3 `.docmap.md` | 3 `.docmap.md` |
| Avg. word count | ~80 words | ~150 words |
| Time | 45.2s | 54.0s |

**Result:** DocMap produced concise, structured output 16% faster.

### Test 2: Medium Project (API Service)

| Metric | With DocMap | Without |
|--------|-------------|---------|
| Files generated | 6 `.docmap.md` | 6 `docmap.md` |
| Avg. word count | ~100 words | ~200 words |
| Time | 54.0s | 143.6s |

**Result:** DocMap was 62% faster and used consistent `.docmap.md` naming.

### Test 3: Update Scenario

| Scenario | User Notes Preserved | New Files Listed |
|----------|---------------------|------------------|
| With DocMap | ✅ Yes | ✅ Yes |
| Without | ✅ Yes | ✅ Yes |

**Result:** Both approaches preserved user notes, but DocMap maintained consistent formatting.

## Key Benefits

1. **Consistent Format** — Every `.docmap.md` follows the same template
2. **AI-Optimized** — Helps AI agents understand project structure quickly
3. **Human-Readable** — Clean, scannable documentation for developers
4. **Non-Destructive** — Smart merge preserves your custom notes
5. **Efficient** — Faster than unguided documentation generation

## How It Works

1. **Scan** — Reads project structure and `.gitignore`
2. **Analyze** — Examines files in each directory
3. **Generate** — Creates `.docmap.md` with Purpose, Key Files, Structure, Notes
4. **Recurse** — Moves to child directories
5. **Merge** — When updating, preserves user-written content

## File Structure

```
docmap/
├── docmap.md      # The skill file (install this to ~/.claude/skills/)
├── README.md      # This file
├── README_CN.md   # Chinese documentation
└── examples/      # Example outputs
```

## Contributing

Contributions welcome! Please feel free to submit a Pull Request.

## License

MIT License

---

**Made with ❤️ for the Claude Code community**
