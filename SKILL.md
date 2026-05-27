---
name: wsl-auto-startup
description: "配置 WSL 开机自动启动（Windows 任务计划程序）+ Hermes Gateway 随 WSL 自启"
version: 2.0.0
author: Hermes Agent
license: MIT
platforms: [windows, linux]
metadata:
  hermes:
    tags: [wsl, task-scheduler, startup, gateway, windows]
    related_skills: [software-config, gateway-platform-setup]
---

# WSL + Hermes Gateway 开机自启配置

> WSL 开机自启依赖 **Windows 任务计划程序**，Hermes Gateway 自启依赖 **WSL systemd**，两者配合实现完整开机链。

## 前提

- WSL 已安装（Ubuntu-24.04 已验证）
- Hermes Agent 已安装
- Windows 管理员权限

## 完整配置流程

### 第一步：WSL 启用 systemd（Gateway 自启的前提）

在 **WSL 终端内**执行：

```bash
sudo tee /etc/wsl.conf << 'EOF'
[boot]
systemd=true
EOF
```

然后重启 WSL（Windows PowerShell 中执行）：

```powershell
wsl --shutdown
wsl
```

验证：

```bash
systemctl --user status
# 不报错即可
```

### 第二步：Windows 任务计划程序 → 开机启动 WSL

方法一（GUI 方式，推荐）：

1. `Win+R` → 输入 `taskschd.msc` → 回车
2. 左侧选 **"任务计划程序库"**
3. 右侧点 **"创建任务"**
4. **常规**标签：
   - 名称：`StartWSL`
   - 勾选 **"不管用户是否登录都要运行"**
   - 勾选 **"使用最高权限运行"**
   - "配置" 选 **Windows 10**
5. **触发器**标签 → 新建：
   - 开始任务：`启动时`
   - 勾选 **"已启用"**
6. **操作**标签 → 新建：
   - 操作：`启动程序`
   - 程序或脚本：`C:\Windows\System32\wsl.exe`
   - 参数：`-d Ubuntu-24.04`
7. **条件**标签 → **取消勾选**所有选项
8. 确定 → 输入 Windows 密码

方法二（PowerShell 命令方式）：

```powershell
# 在 Windows 管理员 PowerShell 中执行
$action = New-ScheduledTaskAction -Execute "wsl.exe" -Argument "-d Ubuntu-24.04"
$trigger = New-ScheduledTaskTrigger -AtStartup
$principal = New-ScheduledTaskPrincipal -UserId "$env:USERNAME" -LogonType S4U -RunLevel Highest
Register-ScheduledTask -TaskName "StartWSL" -Action $action -Trigger $trigger -Principal $principal -Force
```

### 第三步：WSL 内部 SSH 和 Gateway 自启

在 **WSL 终端内**执行：

```bash
# SSH 自启
sudo systemctl enable ssh

# 启用 linger（退出登录后进程不杀）
sudo loginctl enable-linger $(whoami)

# Gateway 安装为 systemd 用户服务
hermes gateway install
```

验证：

```bash
# SSH 服务
sudo systemctl is-enabled ssh
# 输出: enabled

# Gateway 服务
systemctl --user is-enabled hermes-gateway
# 输出: enabled

# Linger
loginctl show-user $(whoami) | grep Linger
# 输出: Linger=yes
```

## 开机启动完整链路

```
电脑开机
  ↓
Windows 任务计划程序（StartWSL）
  ↓
WSL (Ubuntu-24.04) 自动启动
  ↓
WSL systemd 启动
  ├── SSH 服务自动运行
  └── Hermes Gateway 自动运行
```

## 验证

```powershell
# Windows PowerShell — 模拟重启
wsl --shutdown
wsl
```

等 10-15 秒后检查：

```bash
# WSL 内执行
systemctl --user is-active hermes-gateway
# 输出: active

sudo systemctl is-active ssh
# 输出: active
```

## 验证清单

- [ ] Windows 任务计划程序中有 `StartWSL` 任务（启动时执行）
- [ ] WSL 内 `systemctl is-enabled ssh` → `enabled`
- [ ] WSL 内 `systemctl --user is-enabled hermes-gateway` → `enabled`
- [ ] `sudo loginctl enable-linger` 已执行
- [ ] 重启后 WSL 自动运行，Gateway 自动连接

## 常见问题

### WSL 任务计划执行了但连不上

WSL 2 的 IP 每次重启会变。如果用了镜像网络模式，固定用 127.0.0.1；如果没用，需要更新端口转发。

### Gateway 启动失败

```bash
journalctl --user -u hermes-gateway -n 50 --no-pager
rm -f ~/.hermes/gateway.lock ~/.hermes/gateway.pid
systemctl --user restart hermes-gateway
```
