# DocMap

> 一个为软件项目生成和维护递归目录级文档的 Claude Code 技能

[English](README.md)

## 什么是 DocMap？

DocMap 是一个 [Claude Code](https://claude.ai/code) 技能，它会在项目的每个目录中创建轻量级的 `.docmap.md` 文件。这些文件作为架构导航笔记，帮助人类和 AI 代理快速理解项目结构。

## 特点

- **递归文档** — 自动为每个有意义的目录生成 `.docmap.md`
- **智能合并** — 更新现有文档时保留你手写的笔记
- **语言支持** — 支持生成中文或英文文档
- **模式控制** — 显式开关控制（不会自动触发）
- **Git 感知** — 遵循 `.gitignore` 规则，跳过依赖文件夹
- **简洁输出** — 遵循严格的长度规范（每文件 50-500 词）

## 安装

```bash
# 克隆或下载此仓库
git clone https://github.com/Yoker531/docmap.git

# 创建符号链接到 Claude Code 技能目录
ln -sf /path/to/docmap ~/.claude/skills/docmap
```

## 使用方法

### 开启 DocMap

```
Use DocMap on this project
```

或用中文：

```
用 DocMap 文档化这个项目
```

### 选择语言

```
# 英文（默认）
Use English DocMap

# 中文
用中文写 DocMap
```

### 退出 DocMap

```
Exit DocMap
```

或

```
退出 DocMap
```

## 输出示例

对于典型的 `src/auth/` 目录，DocMap 会生成：

```markdown
# 认证模块

## 用途

处理用户认证、会话管理和 JWT 令牌生命周期。

## 关键文件

- `login.ts` → 登录流程和凭证验证
- `jwt.ts` → 令牌生成、验证、刷新
- `session.ts` → 会话存储和清理

## 结构

- `/providers` → 外部认证提供者集成（Google、GitHub）
- `/middleware` → Express 路由保护中间件

## 备注

JWT 验证通过 `verifyToken` 导出在后端服务间共享。
生产环境使用 Redis 存储会话，测试环境使用内存存储。
```

## 测试结果

我们针对三个测试场景运行了 DocMap：

### 测试 1：小型项目（Todo 应用）

| 指标 | 使用 DocMap | 不使用 |
|------|-------------|--------|
| 生成文件数 | 3 个 `.docmap.md` | 3 个 `.docmap.md` |
| 平均词数 | ~80 词 | ~150 词 |
| 耗时 | 45.2 秒 | 54.0 秒 |

**结果：** DocMap 输出更简洁，速度快 16%。

### 测试 2：中型项目（API 服务）

| 指标 | 使用 DocMap | 不使用 |
|------|-------------|--------|
| 生成文件数 | 6 个 `.docmap.md` | 6 个 `docmap.md` |
| 平均词数 | ~100 词 | ~200 词 |
| 耗时 | 54.0 秒 | 143.6 秒 |

**结果：** DocMap 快 62%，且使用一致的 `.docmap.md` 命名。

### 测试 3：更新场景

| 场景 | 保留用户笔记 | 列出新文件 |
|------|-------------|-----------|
| 使用 DocMap | ✅ 是 | ✅ 是 |
| 不使用 | ✅ 是 | ✅ 是 |

**结果：** 两种方式都能保留用户笔记，但 DocMap 保持了格式一致性。

## 核心优势

1. **格式统一** — 每个 `.docmap.md` 遵循相同模板
2. **AI 优化** — 帮助 AI 代理快速理解项目结构
3. **人类可读** — 清晰、易扫描的开发者文档
4. **非破坏性** — 智能合并保留你的自定义笔记
5. **高效** — 比无引导的文档生成更快

## 工作原理

1. **扫描** — 读取项目结构和 `.gitignore`
2. **分析** — 检查每个目录中的文件
3. **生成** — 创建包含用途、关键文件、结构、备注的 `.docmap.md`
4. **递归** — 处理子目录
5. **合并** — 更新时保留用户手写内容

## 文件结构

```
docmap/
├── docmap.md      # 技能文件（安装到 ~/.claude/skills/）
├── README.md      # 英文文档
├── README_CN.md   # 本文件（中文文档）
└── examples/      # 输出示例
```

## 贡献

欢迎提交 Pull Request！

## 许可证

MIT License

---

**为 Claude Code 社区用心制作 ❤️**
