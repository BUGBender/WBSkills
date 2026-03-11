# WBSkills - 自定义Claude Code技能库

一个专门用于保存和管理自定义Claude Code技能的项目。

## 项目目的

- 集中管理所有自定义开发的Claude Code技能
- 便于团队共享和协作开发技能
- 提供技能文档和使用示例
- 支持技能版本控制和迭代开发

## 项目结构

```
WBSkills/
├── README.md              # 项目说明文档
├── .gitignore             # Git忽略文件
├── LICENSE                # MIT许可证
├── skills/                # 技能存放目录
│   ├── list-installed-skills/  # 示例技能：列出已安装技能
│   │   ├── SKILL.md       # 技能定义文件
│   │   └── evals/         # 技能评估和测试
│   └── ...                # 更多技能
├── docs/                  # 文档和指南
│   ├── SETUP_GITHUB.md    # GitHub仓库设置指南
│   └── NEW_SKILL_GUIDE.md # 新技能开发指南
├── templates/             # 技能模板
│   └── skill-template/    # 技能模板目录
│       ├── SKILL.md       # 技能模板文件
│       └── evals/         # 测试模板目录
├── dist/                  # 打包输出目录
│   └── list-installed-skills.skill  # 打包的技能文件
└── scripts/               # 实用脚本（预留）
```

## 已包含技能

### 1. list-installed-skills
**功能**: 列出系统已安装的所有Claude Code技能，并以清晰的Markdown表格展示
**触发条件**: 当用户询问"我的系统安装的skill有哪些"、"Claude有哪些技能"、"查看已安装技能"、"列出可用skill"或类似问题时
**输出格式**: Markdown表格，包含技能名称、描述、来源、版本、安装时间和使用示例

## 如何使用

### 安装技能
1. 克隆本项目：
   ```bash
   git clone https://github.com/BUGBender/WBSkills.git
   cd WBSkills
   ```

2. 安装单个技能：
   ```bash
   # 使用Claude CLI安装技能（如果可用）
   claude skill install skills/list-installed-skills/
   ```

3. 或直接将技能目录复制到Claude Code的技能目录：
   - Windows: `C:\Users\<用户名>\.claude\skills\`
   - macOS/Linux: `~/.claude/skills/`

### 开发新技能
1. 在 `skills/` 目录下创建新技能目录
2. 参考 `skills/list-installed-skills/` 的目录结构
3. 编写 `SKILL.md` 文件定义技能
4. 添加测试用例到 `evals/` 目录
5. 提交到GitHub仓库

## 文档

项目包含详细文档，帮助您快速上手：

### 1. GitHub仓库设置
- **SETUP_GITHUB.md** - 详细指导如何将项目推送到GitHub仓库
- 包含三种方法：GitHub CLI、手动创建、GitHub API

### 2. 新技能开发指南
- **NEW_SKILL_GUIDE.md** - 完整的新技能开发流程
- 包含最佳实践、测试策略、评估标准

### 3. 技能模板
- **templates/skill-template/** - 可直接使用的技能模板
- 包含SKILL.md模板和测试用例模板

### 4. 示例技能
- **skills/list-installed-skills/** - 完整的工作示例
- 包含测试用例和评估结果

## 技能开发指南

### 技能文件结构
每个技能应包含：
- `SKILL.md` - 技能定义文件（必须）
- `evals/evals.json` - 测试用例文件（推荐）
- `scripts/` - 相关脚本（可选）
- `assets/` - 资源文件（可选）

### SKILL.md 格式
```markdown
---
name: 技能名称
description: 技能描述，包含触发条件和功能说明
compatibility:
  tools:
    - 所需工具列表
---

# 技能标题

详细技能说明...
```

## 贡献指南

1. Fork 本项目
2. 创建新分支：`git checkout -b feature/new-skill`
3. 开发新技能或改进现有技能
4. 添加测试用例
5. 提交更改：`git commit -m "Add: 新技能名称"`
6. 推送到分支：`git push origin feature/new-skill`
7. 创建Pull Request

## 许可证

MIT License - 详见 LICENSE 文件

## 联系方式

- 项目维护者：BUGBender
- 问题反馈：[GitHub Issues](https://github.com/BUGBender/WBSkills/issues)
- 技能建议：[Discussions](https://github.com/BUGBender/WBSkills/discussions)