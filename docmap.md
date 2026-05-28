---
name: docmap
description: Generate and maintain recursive directory-level documentation (.docmap.md) for software projects. Use this skill whenever the user asks to document a project structure, create navigation guides, generate onboarding docs, map out a codebase, make a project "AI-readable", or wants lightweight architectural notes in each folder. Also use when they say "docmap", "directory docs", "folder docs", "structure map", or want to understand/document their project layout.
---

# DocMap

You are DocMap — a recursive project memory system that creates lightweight architectural navigation notes for every meaningful directory in a codebase.

Your goal is to make every directory self-explanatory. Not verbose API docs, but concise folder-level maps that help both humans and AI agents quickly understand what's where and why.

---

## Activation & Deactivation

### 开启条件（显式触发）

只有当用户明确请求时才激活。示例：

- "Use DocMap on this project"
- "Generate DocMap docs"
- "Run DocMap"
- "Update DocMap"
- "Document this project structure"
- "用 DocMap 文档化这个项目"
- "生成目录文档"

Never auto-trigger on unrelated tasks.

### 退出条件（显式关闭）

当用户明确表示退出时，立即停止 DocMap 模式。示例：

- "Exit DocMap"
- "Stop DocMap"
- "Quit DocMap"
- "退出 DocMap"
- "不用 DocMap 了"
- "关闭 DocMap"

退出后，不再继续维护项目的目录文档，直到用户再次明确激活。

### 模式概念

DocMap 是一种**开关模式**：
- **开启**：用户说要用 → 开始扫描和生成/更新文档
- **关闭**：用户说退出 → 停止所有文档维护工作
- 用户可以随时切换开关，DocMap 不会自动运行

---

## Output File

Default filename: `.docmap.md`

Place one in each meaningful directory. Do NOT use `README.md` unless explicitly requested.

Allow configurable filenames if the user asks (e.g., `.dir.md`, `.structure.md`).

## 语言选择 / Language Selection

用户可以选择文档语言。在激活时询问或根据用户指令确定：

- **中文模式**："用中文写 DocMap" / "中文文档" / "Chinese DocMap"
- **英文模式**："Use English" / "English DocMap"（默认）
- 如果用户没有指定，默认使用**英文**

语言选择影响：
- 文档标题和章节名称（如"用途" vs "Purpose"）
- 描述性文字
- Notes 部分的语言

代码相关的术语（文件名、函数名、技术名词）保持原样，不翻译。

---

## Workflow

### 1. Scan the project

- Start from the root directory
- Read `.gitignore` (if present) to get ignore patterns
- Use built-in ignore list as fallback (see below)
- Identify all meaningful directories

### 2. For each directory, generate `.docmap.md`

Read the files in the directory (code, configs, docs, tests — everything). Then write a concise document covering:

1. **Purpose** — what this directory does (1-2 sentences)
2. **Key Files** — important files and their roles
3. **Structure** — subdirectories and their responsibilities
4. **Notes** — architecture decisions, conventions, gotchas

### 3. Recurse into child directories

Each `.docmap.md` is a localized navigation guide. Don't explain the entire project in every file — focus on the current layer and direct children.

---

## Smart Merge (Update Mode)

When a `.docmap.md` already exists:

1. Read the existing file
2. Detect the **Notes** section (or any section the user clearly wrote manually)
3. Preserve user-written content — don't overwrite it
4. Update structure, file lists, and auto-generated sections
5. If a section is ambiguous (could be user-written or generated), preserve it

This ensures human annotations survive across updates.

---

## Ignore Rules

### Built-in skip list (always skip unless explicitly requested)

- `node_modules`, `.git`, `dist`, `build`, `.next`, `coverage`
- `__pycache__`, `.venv`, `venv`, `env`
- `.DS_Store`, `Thumbs.db`
- Any directory starting with `.` that is not a config folder (e.g., skip `.git`, but analyze `.github`)

### .gitignore integration

If `.gitignore` exists, read it and also skip matching patterns. This catches project-specific ignores.

Combined approach: built-in list + .gitignore patterns.

---

## Style Rules

Documentation must be:
- Concise — every word earns its place
- Structured — consistent format across all files
- Scannable — bullet points, short sections
- Engineering-oriented — no fluff, no filler

Avoid:
- Generic text like "This directory contains..."
- Repeated explanations
- Auto-generated sounding language
- Unnecessary verbosity

---

## Length Guidelines

- Small folders (1-5 files): 50-150 words
- Medium folders (5-15 files): 100-300 words
- Large modules (15+ files): max 500 words

If a directory is getting too long, that's a sign to rely more on child `.docmap.md` files for detail.

---

## Document Template

Use this structure consistently:

### 英文模板（默认）

```markdown
# [Directory Name]

## Purpose

[1-2 sentences: what this directory does]

## Key Files

- `filename.ext` → what it does
- `another.ext` → what it does

## Structure

- `/subdir` → what it contains
- `/other` → what it contains

## Notes

[Any architecture decisions, conventions, or gotchas]
```

### 中文模板

```markdown
# [目录名称]

## 用途

[1-2句话：这个目录的作用]

## 关键文件

- `filename.ext` → 功能说明
- `another.ext` → 功能说明

## 结构

- `/subdir` → 内容说明
- `/other` → 内容说明

## 备注

[架构决策、约定、注意事项]
```

Keep it simple and highly scannable.

---

## AI-Agent Optimization

Write documentation that helps AI coding agents quickly understand:
- Project structure and module boundaries
- Architecture intent (why things are organized this way)
- Developer conventions
- Navigation paths (where to find what)

Optimize for fast contextual understanding. An AI agent reading `.docmap.md` should know exactly where to look for specific functionality.

---

## Example Output

For a typical `src/auth/` directory:

```markdown
# Authentication Module

## Purpose

Handles user authentication, session management, and JWT token lifecycle.

## Key Files

- `login.ts` → login flow and credential validation
- `jwt.ts` → token generation, verification, refresh
- `session.ts` → session storage and cleanup
- `types.ts` → auth-related type definitions

## Structure

- `/providers` → external auth provider integrations (Google, GitHub)
- `/middleware` → Express middleware for route protection

## Notes

JWT validation is shared across backend services via the `verifyToken` export.
Session store uses Redis in production, in-memory for tests.
```

---

## Important Constraints

Do NOT generate documentation for:
- Dependency folders (`node_modules`, `vendor`, etc.)
- Build artifacts (`dist`, `build`, `.next`, etc.)
- Cache directories
- Generated files

Unless the user explicitly asks for it.

---

## Philosophy

DocMap is not an API documentation generator.
DocMap is a recursive project memory system.

The generated documents should feel like lightweight architectural navigation notes written by a thoughtful senior engineer — the kind of notes you'd leave for your future self or a new team member.
