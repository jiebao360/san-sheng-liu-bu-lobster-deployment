# ⚠️ GH_TOKEN 未配置

> **状态**: 系统环境中未找到 GitHub Token  
> **时间**: 2026-03-19 21:28

---

## 🔍 已检查的位置

| 位置 | 状态 |
|------|------|
| 环境变量 `GH_TOKEN` | ❌ 未找到 |
| `~/.zshrc` | ❌ 未配置 |
| `~/.bashrc` | ❌ 未配置 |
| `~/.openclaw/.env` | ❌ 未找到 |
| `~/.openclaw/config.json` | ❌ 无 GitHub 配置 |
| `~/.openclaw/gateway.env` | ❌ 未找到 |
| macOS 钥匙串 | ❌ 未找到 |
| `~/.netrc` | ❌ 未配置 |

---

## 🚀 配置 GH_TOKEN（3 分钟）

### 步骤 1：获取 GitHub Token

1. 访问：https://github.com/settings/tokens
2. 点击「Generate new token (classic)」
3. 填写说明：`OpenClaw Auto Publish`
4. 勾选权限：
   - ✅ `repo` (Full control of private repositories)
5. 点击「Generate token」
6. **复制 token**（只显示一次！格式：`ghp_xxxxxxxxxxxx`）

---

### 步骤 2：配置环境变量

**方式 1：临时配置（当前终端有效）**

```bash
export GH_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
export GH_USER=你的 GitHub 用户名
```

**方式 2：永久配置（推荐）**

```bash
# 添加到 ~/.zshrc
echo '' >> ~/.zshrc
echo '# GitHub Token for OpenClaw' >> ~/.zshrc
echo 'export GH_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx' >> ~/.zshrc
echo 'export GH_USER=你的 GitHub 用户名' >> ~/.zshrc

# 生效
source ~/.zshrc

# 验证
echo "GH_TOKEN: $GH_TOKEN"
echo "GH_USER: $GH_USER"
```

---

### 步骤 3：验证配置

```bash
# 检查环境变量
echo $GH_TOKEN
echo $GH_USER

# 应该输出：
# ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
# 你的用户名
```

---

## 🚀 配置后发布

```bash
cd /Users/laihehuo/.openclaw/workspace-main/skills/feishu-multi-agent/agents/notes/deployment

# 运行发布脚本
./auto-publish.sh
```

---

## 📞 需要帮助？

查看详细教程：[`docs/自动化发布流程.md`](docs/自动化发布流程.md)

---

**配置完成后重新运行发布命令！**
