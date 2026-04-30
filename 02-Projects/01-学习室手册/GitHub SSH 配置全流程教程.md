
## 1️⃣ 背景与为什么要转换

### HTTPS：

* 仓库地址类似：`https://github.com/username/repo.git`
* 每次 `git push` / `git pull` 都需要输入 **用户名 + Personal Access Token**
* 在国内可能因为网络问题导致 **连接失败或超时**

### SSH：

* 仓库地址类似：`git@github.com:username/repo.git`
* 配置一次密钥后，**无需每次输入密码**
* 数据传输加密、安全，支持自动化 CI/CD
* 推荐经常操作 GitHub 或国内用户使用

**总结**：SSH 能够避免 HTTPS 在国内的连接不稳定问题，并提供免密认证。

---

## 2️⃣ 检查本地是否已有 SSH 密钥

打开终端（Windows Git Bash / Linux / macOS）：

```bash
ls ~/.ssh
```

可能看到：

```
id_rsa
id_rsa.pub
id_ed25519
id_ed25519.pub
```

* 如果已有私钥（`id_ed25519` 或 `id_rsa`），可以复用
* 如果没有，或者想新建密钥，继续下一步

**为什么要检查**：避免重复生成密钥覆盖旧的，旧密钥可能已经绑定 GitHub。

---

## 3️⃣ 生成 SSH 密钥

推荐使用 **ed 25519** 算法（安全且高效）：

```bash
ssh-keygen -t ed25519 -C " 你的 GitHub 邮箱 "
```

提示：

* **Enter file in which to save the key**：直接回车使用默认路径 `~/.ssh/id_ed25519`
* **Enter passphrase**：可设置口令保护私钥，也可留空
* 最终生成：

* 私钥：`~/.ssh/id_ed25519`（不要泄露）
  * 公钥：`~/.ssh/id_ed25519.pub`（上传 GitHub 使用）

**为什么这样做**：生成一对公钥/私钥，用于 SSH 加密认证。私钥留在本机，公钥放到 GitHub，GitHub 用公钥验证你的身份。

---

## 4️⃣ 启动 ssh-agent 并添加私钥

### Linux / macOS：

```bash
eval "$(ssh-agent -s)" ssh-add ~/.ssh/id_ed25519 ``` ### Windows Git Bash： ```bash eval$(ssh-agent -s)
ssh-add ~/.ssh/id_ed25519
```

验证：

```bash
ssh-add -l
```

输出类似：

```
256 SHA256:xxxx pengfan_chen@foxmail.com (ED25519)
```

**为什么这样做**：
`ssh-agent` 管理你的私钥，会在后台保持私钥解锁状态，Git push/pull 时自动使用，无需每次输入密码。

---

## 5️⃣ 将公钥添加到 GitHub

1. 打开 GitHub → **Settings** → **SSH and GPG keys**
2. 点击 **New SSH key**
3. Title 随便起（如 “My Laptop”）
4. Key 粘贴公钥内容（`~/.ssh/id_ed25519.pub`）
5. 点击 **Add SSH key**

**为什么这样做**：
GitHub 使用公钥识别你是谁，匹配本机的私钥进行认证。

---

## 6️⃣ 测试 SSH 连接

```bash
ssh -T git@github.com
```

首次会提示：

```
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

输入 `yes` 保存 GitHub 公钥指纹到 `~/.ssh/known_hosts`。

成功输出：

```
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

**为什么这样做**：
验证 SSH 是否能连上 GitHub，并确认本机已经被 GitHub 信任。

---

## 7️⃣ 替换远程仓库 URL（从 HTTPS → SSH）

查看当前远程：

```bash
git remote -v
```

**作用**：列出当前本地仓库配置的远程仓库（remote）及其 URL。

输出类似：

```
origin  https://github.com/username/repo.git (fetch)
origin  https://github.com/username/repo.git (push)
```

解释：
- `origin`：远程仓库的名字（默认名字），可以理解为本地给远程仓库起的别名。
- `https://github.com/username/repo.git`：远程仓库的地址（当前使用 HTTPS）。
- `(fetch)` / `(push)`：分别表示拉取代码和推送代码时使用的 URL。

替换为 SSH：

```bash
git remote set-url origin git@github.com:username/repo.git
```

- **作用**：把远程仓库 `origin` 的 URL 从 HTTPS 改成 SSH。
- `git@github.com:username/repo.git` 是 SSH 地址格式：
    - `git@github.com`：使用 SSH 用户 `git` 连接 GitHub 服务器
    - `username/repo.git`：指定仓库路径

- 这个命令不会改变仓库内容，只是改变 **Git push/pull 时用的连接方式**。

比如我的代码库
```
origin  git@github.com:smilingly1919/Obsidian_Vault.git (fetch)
origin  git@github.com:smilingly1919/Obsidian_Vault.git (push)
```

确认：

```bash
git remote -v
```

输出应为：

```
origin  git@github.com:username/repo.git (fetch)
origin  git@github.com:username/repo.git (push)
```

**为什么这样做**：
Git push/pull 时走 SSH，而不是 HTTPS，避免国内网络被阻断或需要每次输入 token。

---

## 8️⃣ 推送代码

```bash
git push origin main
```

* 如果 SSH 配置正确，直接推送，不再要求用户名或密码

---

##  9️⃣提示：开机自动挂载私钥（可选） 

在 `~/.bashrc`（Linux/macOS）或 Git Bash profile 中加：

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

* 每次打开终端会自动启动 agent 并挂载私钥
* 避免每次都要手动执行





