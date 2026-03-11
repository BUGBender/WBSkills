---
name: list-installed-skills
description: 列出系统已安装的所有Claude Code技能，并以清晰的Markdown表格展示。当用户询问"我的系统安装的skill有哪些"、"Claude有哪些技能"、"查看已安装技能"、"列出可用skill"或类似问题时触发此技能。此技能会读取已安装插件的信息，展示技能名称、描述、来源、版本和使用示例。
compatibility:
  tools:
    - Bash
    - Read
---

# 列出已安装技能

此技能帮助用户快速查看他们系统上安装的所有Claude Code技能。它会从Claude的插件配置中读取信息，并以易读的Markdown表格形式展示。

## 何时使用此技能

当用户想要了解他们系统上安装了哪些Claude Code技能时，使用此技能。常见的触发情况包括：
- "我的系统安装的skill有哪些？"
- "Claude有哪些技能？"
- "查看已安装技能"
- "列出可用skill"
- "我能用Claude做什么？"
- "skill列表"

## 技能工作流程

1. **读取已安装插件信息**：从`~/.claude/plugins/installed_plugins.json`文件读取已安装插件的详细信息
2. **解析技能数据**：提取每个技能的名称、版本、安装路径、安装时间等信息
3. **获取技能描述**：如果可能，从技能目录中读取SKILL.md文件获取技能描述
4. **生成Markdown表格**：将信息组织成格式良好的Markdown表格
5. **提供使用示例**：为每个技能提供简单的使用示例或命令

## 具体步骤

### 1. 定位配置文件
首先，确定用户的主目录路径。在Windows系统上，通常是`C:\Users\<用户名>\.claude\plugins\installed_plugins.json`，在Unix系统上是`~/.claude/plugins/installed_plugins.json`。

### 2. 读取插件信息
使用Read工具读取`installed_plugins.json`文件。该文件包含JSON格式的已安装插件信息。

### 3. 解析插件数据
文件结构如下：
```json
{
  "version": 2,
  "plugins": {
    "plugin-name@marketplace": [
      {
        "scope": "user",
        "installPath": "...",
        "version": "...",
        "installedAt": "...",
        "lastUpdated": "..."
      }
    ]
  }
}
```

对于每个插件，提取：
- **技能名称**：从插件ID中提取（如`plugin-name@marketplace`中的`plugin-name`）
- **来源**：市场名称（`@`后面的部分）
- **版本**：插件的版本号
- **安装时间**：`installedAt`字段
- **安装路径**：`installPath`字段

### 4. 获取技能描述
对于每个技能，尝试从安装路径读取SKILL.md文件。SKILL.md通常包含YAML frontmatter，其中有技能的描述信息。如果无法读取描述，使用默认描述或从技能名称推断。

### 5. 生成使用示例
为每个技能生成简单的使用示例。例如：
- 对于`skill-creator`："/skill-creator help" 或 "创建一个新skill"
- 对于`superpowers`：使用Superpowers插件中的特定技能

### 6. 创建Markdown表格
生成如下格式的Markdown表格：

| 技能名称 | 描述 | 来源 | 版本 | 安装时间 | 使用示例 |
|----------|------|------|------|----------|----------|
| skill-creator | 创建和优化Claude Code技能的技能 | claude-plugins-official | 205b6e0b3036 | 2026-03-11 | `/skill-creator help` 或 "创建一个新skill" |
| superpowers | 提供增强功能的插件集合 | claude-plugins-official | 4.3.1 | 2026-03-04 | 使用superpowers中的具体技能 |

### 7. 额外信息
- 如果没有任何已安装技能，显示提示信息
- 提供如何安装新技能的建议
- 如果有技能来自不同来源，可以按来源分组

## 示例输出

当用户询问"我的系统安装的skill有哪些？"时，输出应该像这样：

# 已安装技能列表

以下是您系统上安装的所有Claude Code技能：

| 技能名称 | 描述 | 来源 | 版本 | 安装时间 | 使用示例 |
|----------|------|------|------|----------|----------|
| skill-creator | 创建和优化Claude Code技能的技能。帮助用户创建新技能、运行测试、优化技能描述。 | claude-plugins-official | 205b6e0b3036 | 2026-03-11T09:45:03.031Z | `/skill-creator help` 或 "我想创建一个新skill" |
| superpowers | 提供各种增强功能的插件集合，包含多个实用技能。 | claude-plugins-official | 4.3.1 | 2026-03-04T12:17:01.674Z | 使用superpowers插件中的具体技能 |

**总计：2个已安装技能**

## 提示：
- 使用 `/skill-creator` 创建新技能
- 使用 `claude plugin list` 查看所有已安装插件
- 使用 `claude plugin marketplace browse` 浏览可用技能市场

## 注意事项

1. **文件路径**：注意不同操作系统的文件路径差异
2. **权限**：确保有权限读取配置文件
3. **错误处理**：如果配置文件不存在或格式错误，提供友好的错误信息
4. **缓存**：某些信息可能被缓存，确保读取的是最新数据

## 为什么这个技能有用

用户经常忘记他们安装了哪些技能，或者想要快速查看可用功能。此技能提供了一个清晰、格式化的视图，帮助用户了解他们的Claude Code能力，并发现可能忘记的功能。