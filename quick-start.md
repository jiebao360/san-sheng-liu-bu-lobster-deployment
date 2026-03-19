# 5 分钟快速开始

> 不想看长文档？5 分钟快速上手！

---

## ⚡ 超快速部署（5 分钟）

### 第 1 分钟：安装 OpenClaw

```bash
# 一行命令安装
npm install -g openclaw

# 检查安装
openclaw --version
```

---

### 第 2 分钟：获取飞书配置

1. 访问：https://open.feishu.cn
2. 登录飞书账号
3. 创建企业自建应用
4. 复制 App ID 和 App Secret

---

### 第 3 分钟：获取 AI 配置

1. 访问：https://modelscope.cn
2. 注册账号
3. 创建 API Key
4. 复制 API Key

---

### 第 4 分钟：填写配置

编辑 `config/openclaw.json`：

```json
{
  "feishu": {
    "appId": "cli_xxxxxxxxxxxxx",
    "appSecret": "xxxxxxxxxxxxxxxx"
  },
  "ai": {
    "provider": "modelstudio",
    "apiKey": "xxxxxxxxxxxxxxxx"
  }
}
```

---

### 第 5 分钟：启动服务

```bash
# 启动
openclaw gateway start

# 检查状态
openclaw gateway status
```

**看到✅表示成功！**

---

## ✅ 测试一下

在飞书群聊中发送：
```
帮我写个朋友圈文案，卖咖啡的
```

**收到回复表示部署成功！**

---

## 📚 深入学习

完成快速部署后，查看：
- `README.md` - 完整部署说明
- `templates/` - 任务模板
- `docs/FAQ.md` - 常见问题

---

## 🆘 遇到问题？

**快速排查**：
1. 检查网络是否正常
2. 检查配置是否正确
3. 查看日志：`openclaw gateway logs`

**获取帮助**：
- 查看 `docs/troubleshooting.md`
- 加入用户群
- 发邮件：support@openclaw.ai

---

**就这么简单！开始使用吧！🚀**
