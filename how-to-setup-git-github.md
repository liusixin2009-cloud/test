# 如何连接 Git 与 GitHub

本文记录从零连接本地目录与 GitHub 仓库的完整步骤，包含实际执行过的**连接测试**和**踩坑修复**（SHA-256 仓库问题）。

当前环境检测结果：

| 项目 | 状态 |
|---|---|
| Git | 已安装 `2.56.1` |
| SSH | 已安装 `OpenSSH 9.5p2` |
| GitHub CLI (`gh`) | 已安装 `2.106.1`（`C:\Program Files\GitHub CLI\gh.exe`） |
| 用户名/邮箱 | 初始未配置（下文会配置） |

---

## 一、检查工具是否已安装

```powershell
# Git 版本
git --version

# SSH 版本
ssh -V

# GitHub CLI 是否安装 + 版本
Get-Command gh -ErrorAction SilentlyContinue | Select-Object Source
gh --version

# gh 是否已登录
gh auth status
```

实测结果：

```text
git version 2.56.1.windows.2
OpenSSH_for_Windows_9.5p2
gh version 2.106.1 (2026-12-04)   →   C:\Program Files\GitHub CLI\gh.exe
gh auth status  →  Not logged into any GitHub hosts
```

---

## 二、连接到 GitHub（两种方式）

### 方式一：GitHub CLI 登录（推荐）

```powershell
gh auth login
```

交互选项建议：

1. **What account?** → `GitHub.com`
2. **Protocol?** → `HTTPS`
3. **Authenticate Git with your GitHub credentials?** → `Yes`
4. **How to authenticate?** → `Login with a web browser`（给一个 8 位验证码，浏览器里粘贴）

让 Git 复用这套凭据：

```powershell
gh auth setup-git
gh auth status
```

### 方式二：SSH 密钥

```powershell
# 生成密钥（默认存到 ~/.ssh/id_ed25519）
ssh-keygen -t ed25519 -C "你的邮箱@example.com"

# 复制公钥
Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard
```

打开 GitHub → **Settings → SSH and GPG keys → New SSH key**，粘贴公钥。

---

## 三、测试 SSH 连接（实测通过）

```powershell
# 测试认证（GitHub 不提供 shell，退出码 1 是正常的）
ssh -T -o BatchMode=yes -o StrictHostKeyChecking=accept-new git@github.com
```

实测输出：

```text
Hi liusixin-2026! You've successfully authenticated, but GitHub does not provide shell access.
```

说明：只要出现 `successfully authenticated` 就代表**认证成功**，退出码 `1` 属正常现象。

---

## 四、测试能否访问目标仓库（SSH / HTTPS 都测）

```powershell
# SSH 形式
git ls-remote git@github.com:liusixin-2026/test.git

# HTTPS 形式
git ls-remote https://github.com/liusixin-2026/test.git
```

实测结果：两种方式都返回同一提交，可正常读取

```text
b27cfe18ffbf35bfb669d1aabcaf33f44f27799906f91fff4def2b5d12606e8f  HEAD
b27cfe18...  refs/heads/main
```

> 注意：`https://github.com/用户/仓库` 是 HTTPS 地址；SSH 对应写法是 `git@github.com:用户/仓库.git`。

---

## 五、通用准备：配置提交身份

```powershell
# 全局（推荐）——换成你自己的名字/邮箱
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
```

如果不想暴露真实邮箱，可用 GitHub 的 noreply 邮箱：

```powershell
git config user.name "liusixin-2026"
git config user.email "liusixin-2026@users.noreply.github.com"
```

> 只对当前仓库生效（不加 `--global`）。

---

## 六、把本地目录连到远程仓库

### 6.1 新建本地仓库并首次推送

```powershell
git init                 # 见下方“坑”注意 SHA 格式
git add .
git commit -m "init"
git branch -M main
git remote add origin git@github.com:liusixin-2026/test.git
git push -u origin main
```

### 6.2 拉取已有远程仓库到本地（本次采用）

```powershell
git remote add origin git@github.com:liusixin-2026/test.git
git fetch origin
# 新建 main 并跟踪 origin/main，工作区获得远程文件
git checkout -B main --track origin/main
```

### 6.3 提交并推送新文件

```powershell
git add how-to-setup-git-github.md
git commit -m "Add git/GitHub setup guide"
git push origin main
```

实测输出：

```text
[main f09e22f] Add git/GitHub setup guide
 1 file changed, 94 insertions(+)
b27cfe1..f09e22f  main -> main
```

---

## 七、常见坑与修复（重点）

### 坑 1：`mismatched algorithms: client sha1; server sha256`

**原因：** 远程仓库是用 **SHA-256** 对象格式创建的，而本地 `git init` 默认是 **SHA-1**，两者不兼容，`git fetch`/`clone` 会失败。

**判断方法：** 看提交哈希长度——`40` 位是 SHA-1，`64` 位是 SHA-256。

```powershell
$h = (git ls-remote git@github.com:liusixin-2026/test.git HEAD).Split()[0]
$h.Length   # 64 表示 SHA-256
```

**修复：** 让本地仓库也用 SHA-256 初始化（本地**无提交**时可安全重建）：

```powershell
Remove-Item -Recurse -Force .git
git init --object-format=sha256
git remote add origin git@github.com:liusixin-2026/test.git
git fetch origin
```

> 如果本地已有提交，不能直接删 `.git`。应先 `git bundle` 或先把提交推到别处备份，否则会丢失历史。

### 坑 2：`ssh -T` 退出码是 1

GitHub 不提供 shell 访问，`ssh -T git@github.com` 返回 `1` 是**正常**的，以提示语 `successfully authenticated` 为准。

### 坑 3：换行符提示 `LF will be replaced by CRLF`

Windows 上 Git 自动转换换行符，只是 warning，不影响提交。需要统一时可设置：

```powershell
git config --global core.autocrlf true
```

---

## 八、本次实测总结

| 步骤 | 命令 | 结果 |
|---|---|---|
| 检测工具 | `gh --version` | ✅ 2.106.1 |
| SSH 认证 | `ssh -T git@github.com` | ✅ `Hi liusixin-2026!` |
| 访问仓库 | `git ls-remote`（SSH/HTTPS） | ✅ 可读取 |
| 修复 SHA 格式 | `git init --object-format=sha256` | ✅ 解决算法不匹配 |
| 拉取远程 | `git checkout -B main --track origin/main` | ✅ 与 `origin/main` 同步 |
| 提交并推送 | `git commit` + `git push origin main` | ✅ `b27cfe1..f09e22f` |
