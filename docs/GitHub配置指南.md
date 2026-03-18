# 🔐 GitHub 配置指南

## 📊 当前状态

| 项目 | 状态 |
|:---|:---|
| GitHub CLI (gh) | ✅ 已安装 (v2.87.3) |
| GitHub 登录 | ❌ 未登录 |
| Git 用户名 | ✅ 已设置 (weixu) |
| Git 邮箱 | ✅ 已设置 (weix01627@gmail.com) |

---

## 🚀 配置方案（二选一）

### 方案A: 浏览器认证（推荐，最安全）

```bash
# 执行登录命令
gh auth login

# 按提示选择:
# ? What account do you want to log into? 选: GitHub.com
# ? What is your preferred protocol for Git operations? 选: HTTPS
# ? Authenticate Git with your GitHub credentials? 选: Yes
# ? How would you like to authenticate? 选: Login with a web browser

# 会弹出浏览器，完成授权即可
```

**优点**: 
- 最安全，不暴露 Token
- 自动管理凭证
- 支持 SSH 和 HTTPS

---

### 方案B: Personal Access Token（适合自动化）

#### 步骤1: 生成 Token
1. 访问 https://github.com/settings/tokens
2. 点击 **"Generate new token (classic)"**
3. 填写 Note: `OpenClaw-Access`
4. 过期时间: 选择 **90 days** 或 **No expiration**
5. 权限勾选:
   - ✅ `repo` (完整仓库访问)
   - ✅ `workflow` (Actions 工作流)
   - ✅ `read:org` (读取组织信息)
   - ✅ `gist` (Gist 访问)
6. 点击 **Generate token**
7. **复制生成的 Token** (只显示一次!)

#### 步骤2: 配置 Token
```bash
# 设置环境变量
export GITHUB_TOKEN="ghp_xxxxxxxxxxxxxxxxxxxx"

# 或者使用 gh CLI 登录
echo "ghp_xxxxxxxxxxxxxxxxxxxx" | gh auth login --with-token
```

#### 步骤3: 永久保存
```bash
# 添加到 ~/.zshrc
echo 'export GITHUB_TOKEN="ghp_xxxxxxxxxxxxxxxxxxxx"' >> ~/.zshrc

# 或者保存到安全文件
echo "ghp_xxxxxxxxxxxxxxxxxxxx" > ~/.openclaw/secrets/github_token
chmod 600 ~/.openclaw/secrets/github_token
```

---

## 🔧 快速配置脚本

如果你已经有了 Token，我可以立即配置：

```bash
# 方案1: 直接设置（你现在告诉我 Token）
export GITHUB_TOKEN="你的token"

# 方案2: 从文件读取（如果你已保存）
export GITHUB_TOKEN="$(cat ~/.openclaw/secrets/github_token)"

# 验证
echo $GITHUB_TOKEN | gh auth login --with-token
gh auth status
```

---

## ✅ 验证配置

配置完成后，运行：

```bash
# 检查登录状态
gh auth status

# 测试 API 调用
gh api user | jq -r '.login'

# 测试仓库克隆
gh repo clone weixu/某个仓库 -- --depth 1

# 测试推送（需要真实仓库）
cd 某个仓库
git push
```

---

## 🔒 安全建议

### Token 权限最小化
只给 Token 必要的权限：
- 如果只需要读仓库 → 只勾选 `public_repo` 或 `repo` (私有)
- 如果需要 Actions → 额外勾选 `workflow`
- 不要勾选删除权限，除非确实需要

### Token 管理
```bash
# 列出所有 Token
gh auth status

# 登出（删除凭证）
gh auth logout

# 切换账号
gh auth login --hostname github.com
```

### 凭证存储位置
- **macOS**: Keychain (钥匙串)
- **Linux**: `~/.config/gh/hosts.yml`
- **Windows**: Windows Credential Manager

---

## ❓ 常见问题

### Q: Token 泄露了怎么办？
**A**: 立即到 https://github.com/settings/tokens 删除该 Token，重新生成

### Q: 需要配置 SSH 吗？
**A**: 可选。HTTPS + Token 已经足够。如果需要频繁推送，可以配置 SSH:
```bash
ssh-keygen -t ed25519 -C "weix01627@gmail.com"
cat ~/.ssh/id_ed25519.pub
# 添加到 GitHub → Settings → SSH Keys
```

### Q: 2FA (双因素认证) 怎么弄？
**A**: 推荐开启！访问 https://github.com/settings/security
开启后，Token 方式不受影响，但密码登录需要验证码

---

## 🎯 推荐配置（一键脚本）

保存为 `~/Desktop/setup-github.sh`:

```bash
#!/bin/bash
set -e

echo "🔐 GitHub 配置脚本"
echo "=================="

# 检查 gh CLI
if ! command -v gh &> /dev/null; then
    echo "❌ GitHub CLI 未安装"
    echo "   运行: brew install gh"
    exit 1
fi

# 检查是否已登录
if gh auth status > /dev/null 2>&1; then
    echo "✅ 已登录 GitHub"
    gh auth status
    exit 0
fi

# 交互式登录
echo ""
echo "🚀 开始 GitHub 登录..."
echo "   请在浏览器中完成授权"
echo ""

gh auth login \
    --git-protocol https \
    --web \
    --scopes repo,workflow,read:org,gist

echo ""
echo "✅ GitHub 配置完成!"
echo ""
echo "📊 验证:"
gh auth status
```

运行: `bash ~/Desktop/setup-github.sh`

---

**选择你的配置方式，我来协助完成！** 🚀
