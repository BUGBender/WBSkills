# GitHub仓库设置指南

本文档指导如何将WBSkills项目推送到GitHub仓库。

## 方法一：安装GitHub CLI后创建（推荐）

### 1. 安装GitHub CLI

#### Windows
- 使用Winget：`winget install --id GitHub.cli`
- 或从[GitHub CLI releases](https://github.com/cli/cli/releases)下载安装包

#### macOS
- 使用Homebrew：`brew install gh`

#### Linux
- Ubuntu/Debian：`sudo apt install gh`
- Fedora：`sudo dnf install gh`
- 或从[GitHub CLI releases](https://github.com/cli/cli/releases)下载

### 2. 认证GitHub CLI
```bash
gh auth login
```
按照提示选择：
- GitHub.com
- HTTPS协议
- 是，用浏览器打开进行认证

### 3. 创建GitHub仓库
```bash
cd /d/VMShareDir/GitSkill/WBSkills
gh repo create WBSkills --public --description "Custom Claude Code skills repository" --push --source .
```

## 方法二：手动创建GitHub仓库

### 1. 在GitHub网站创建仓库
1. 访问 [https://github.com/new](https://github.com/new)
2. 填写仓库信息：
   - Repository name: `WBSkills`
   - Description: `Custom Claude Code skills repository`
   - Public/Private: 选择公开或私有
   - 不要勾选 "Initialize this repository with a README"（因为本地已有）
3. 点击 "Create repository"

### 2. 添加远程仓库并推送
```bash
cd /d/VMShareDir/GitSkill/WBSkills
# 添加远程仓库（将 BUGBender 替换为您的用户名）
git remote add origin https://github.com/BUGBender/WBSkills.git

# 推送代码到GitHub
git push -u origin master
```

## 方法三：使用GitHub API（高级）

### 1. 创建个人访问令牌
1. 访问 [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens)
2. 点击 "Generate new token"
3. 选择权限：`repo`（完全控制仓库）
4. 生成并复制令牌

### 2. 使用curl创建仓库
```bash
# 设置变量
GITHUB_USER="BUGBender"
GITHUB_TOKEN="您的个人访问令牌"

# 创建仓库
curl -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/user/repos \
  -d '{
    "name": "WBSkills",
    "description": "Custom Claude Code skills repository",
    "private": false
  }'

# 添加远程并推送
cd /d/VMShareDir/GitSkill/WBSkills
git remote add origin https://github.com/BUGBender/WBSkills.git
git push -u origin master
```

## 验证设置

推送成功后，访问以下链接查看您的仓库：
- https://github.com/BUGBender/WBSkills

## 故障排除

### 1. 认证问题
```bash
# 如果遇到认证问题
git config --global credential.helper store
# 然后再次推送，输入GitHub用户名和密码/令牌
```

### 2. 远程已存在
```bash
# 如果远程已存在，先删除再添加
git remote remove origin
git remote add origin https://github.com/BUGBender/WBSkills.git
```

### 3. 推送被拒绝
```bash
# 如果远程仓库有README等文件
git pull origin master --allow-unrelated-histories
git push -u origin master
```

## 后续维护

### 添加新技能
```bash
# 开发新技能后
git add .
git commit -m "Add: 新技能名称"
git push origin master
```

### 更新现有技能
```bash
git add .
git commit -m "Update: 技能名称 - 改进描述"
git push origin master
```

## 联系方式

如有问题，请通过以下方式联系：
- GitHub Issues: https://github.com/BUGBender/WBSkills/issues
- 邮箱: 2456362628@qq.com