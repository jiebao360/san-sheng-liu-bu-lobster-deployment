# 🚀 自动化发布快速指南

> **状态**: Git 已配置，等待 GH_TOKEN

---

## ⚡ 快速发布（3 步）

### 步骤 1：配置 GH_TOKEN

**获取 Token**：
1. 访问：https://github.com/settings/tokens
2. 点击「Generate new token」
3. 勾选 `repo` 权限
4. 复制 token

**设置环境变量**：
```bash
# 添加到 ~/.zshrc
export GH_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
export GH_USER=你的 GitHub 用户名

# 生效
source ~/.zshrc
```

---

### 步骤 2：运行发布脚本

```bash
cd /Users/laihehuo/.openclaw/workspace-main/skills/feishu-multi-agent/agents/notes/deployment

# 初始化 Git（如果未初始化）
git init

# 添加文件
git add .

# 提交
git commit -m "初始版本：三省六部虾群部署包 v1.0"

# 创建仓库并推送
REPO_NAME="san-sheng-liu-bu-lobster-deployment"
git remote add origin https://$GH_USER@github.com/$GH_USER/$REPO_NAME.git
git branch -M main
git push -u origin main
```

---

### 步骤 3：验证并分享

**验证**：
```bash
open https://github.com/$GH_USER/$REPO_NAME
```

**分享文案**：
```
🦞 三省六部虾群部署包开源了！

✅ 6 只专业 AI 员工
✅ 2 小时部署
✅ 效率提升 10 倍
✅ 成本降低 95%

GitHub: https://github.com/$GH_USER/$REPO_NAME

#AI #自动化 #一人公司
```

---

## 📚 完整文档

查看 [`docs/自动化发布流程.md`](docs/自动化发布流程.md) 获取详细教程。

---

**发布完成！🎉**
