# 如何连接 Git 与 GitHub

当前环境检测结果：

| 项目 | 状态 |
|---|---|
| Git | 已安装 `2.56.1` |
| 用户名/邮箱 | ❌ 未配置 |
| SSH | 已安装 `OpenSSH 9.5p2` |
| GitHub CLI (`gh`) | 已安装，但**未登录** |

因为机器上已安装 `gh`，**最省事的方式是用 GitHub CLI 登录**（会自动配好凭据，还能直接创建/推送仓库）。

---

## 方式一：用 GitHub CLI（推荐）

在终端执行：

```powershell
gh auth login
```

交互选项建议这样选：

1. **What account?** → `GitHub.com`
2. **Protocol?** → `HTTPS`
3. **Authenticate Git with your GitHub credentials?** → `Yes`
4. **How to authenticate?** → `Login with a web browser`（会给出一个 8 位验证码，在浏览器里粘贴即可）

登录完成后执行一次，让 Git 也使用这套凭据：

```powershell
gh auth setup-git
```

验证：

```powershell
gh auth status
```

---

## 方式二：SSH 密钥（不走 gh）

生成密钥：

```powershell
ssh-keygen -t ed25519 -C "你的邮箱@example.com"
```

一路回车（密钥存到默认位置 `~/.ssh/id_ed25519`），然后把公钥复制到 GitHub：

```powershell
Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard
```

打开 GitHub → **Settings → SSH and GPG keys → New SSH key**，粘贴公钥。

测试连接：

```powershell
ssh -T git@github.com
```

---

## 通用准备（两种方式都建议先做）

配置提交身份（必做，否则无法提交）：

```powershell
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
```

---

## 之后把本地目录连到远程仓库

```powershell
git init
git add .
git commit -m "init"
git branch -M main

# 用 gh 一步创建并推送（推荐）
gh repo create 仓库名 --public --source=. --push

# 或手动关联已有仓库
git remote add origin https://github.com/用户名/仓库名.git
git push -u origin main
```
