# GitHub Actions + SSH 自动部署配置说明

本项目使用 GitHub Actions 和 SSH 实现服务端自动部署。

## 📁 文件结构

```
├── .github/
│   └── workflows/
│       └── deploy.yml      # GitHub Actions 工作流配置
└── deploy/
    └── hello-demo.service  # systemd 服务文件
```

## 🔧 服务端配置（首次部署）

### 1. 创建部署目录

```bash
sudo mkdir -p /opt/hello-demo
sudo chown $USER:$USER /opt/hello-demo
```

### 2. 安装 systemd 服务

```bash
# 复制服务文件
sudo cp hello-demo.service /etc/systemd/system/

# 重新加载 systemd
sudo systemctl daemon-reload

# 启用服务（开机自启）
sudo systemctl enable hello-demo
```

### 3. 配置 sudo 免密（可选但推荐）

如果部署用户不是 root，需要配置 sudo 免密：

```bash
sudo visudo
```

添加以下行（替换 `your_user` 为实际用户名）：

```
your_user ALL=(ALL) NOPASSWD: /bin/systemctl start hello-demo, /bin/systemctl stop hello-demo, /bin/mv /tmp/hello-demo/hello-demo /opt/hello-demo/
```

## 🔐 GitHub Secrets 配置

在 GitHub 仓库中配置以下 Secrets：

**路径：** `Settings` → `Secrets and variables` → `Actions` → `New repository secret`

| Secret 名称 | 说明 | 示例 |
|------------|------|------|
| `SERVER_HOST` | 服务器 IP 地址或域名 | `192.168.1.100` 或 `example.com` |
| `SERVER_USER` | SSH 登录用户名 | `root` 或 `ubuntu` |
| `SSH_PRIVATE_KEY` | SSH 私钥内容 | 见下方说明 |
| `SERVER_PORT` | SSH 端口（可选） | `22`（默认） |

### 生成 SSH 密钥

```bash
# 在本地生成专用的部署密钥
ssh-keygen -t ed25519 -C "github-actions-deploy" -f deploy_key

# 将公钥添加到服务器
ssh-copy-id -i deploy_key.pub user@your-server

# 将私钥内容复制到 GitHub Secret
cat deploy_key
```

**注意：** 复制私钥时要包含完整的 `-----BEGIN` 和 `-----END` 行。

## 🚀 触发部署

### 自动触发
- 推送代码到 `main` 或 `master` 分支时自动触发

```bash
git add .
git commit -m "feat: update code"
git push origin main
```

### 手动触发
1. 进入 GitHub 仓库
2. 点击 `Actions` 标签
3. 选择 `Deploy to Server` 工作流
4. 点击 `Run workflow`

## 📋 常用命令

```bash
# 查看服务状态
sudo systemctl status hello-demo

# 查看服务日志
sudo journalctl -u hello-demo -f

# 手动重启服务
sudo systemctl restart hello-demo

# 手动停止服务
sudo systemctl stop hello-demo
```

## 🔍 验证部署

部署成功后，访问：

```bash
curl http://your-server:8099/hello
```

应返回：

```json
{"message":"Hello, World!","status":"success"}
```

## ⚠️ 故障排除

### 1. SSH 连接失败
- 检查 `SSH_PRIVATE_KEY` 是否正确
- 确认服务器允许 SSH 连接
- 检查防火墙设置

### 2. 服务启动失败
```bash
# 查看详细错误信息
sudo journalctl -u hello-demo -n 50
```

### 3. 权限问题
- 确认 `/opt/hello-demo` 目录权限
- 检查 sudo 配置

## 🔒 安全建议

1. 使用专用部署密钥，不要使用个人 SSH 密钥
2. 限制部署用户的 sudo 权限范围
3. 定期轮换 SSH 密钥
4. 考虑使用 VPN 或 IP 白名单限制服务器访问