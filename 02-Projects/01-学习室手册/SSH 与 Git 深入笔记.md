---
date: 2026-01-06 00:12:40
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias:
rating: ⭐
---
# SSH 与 Git 深入笔记（macOS / Linux）

> 目标：
> 
> - 理解 **SSH 是什么、做什么**
>     
> - 学会 **生成并配置 SSH 密钥**
>     
> - 学会 **使用 Git（尤其是 SSH 方式）进行 clone / 提交 / 推送**
>     
> - 理解每条命令背后的原因、参数含义与安全原则
>     

---

## 一、核心概念速览（先立世界观）

### 1️⃣ 什么是 SSH？

- SSH = Secure Shell
    
- 是一种 **安全的远程登录 / 通信协议**
    
- 用于：
    
    - 登录服务器
        
    - Git 仓库身份认证（GitHub / GitLab / Codeup 等）
        

👉 **SSH 解决的是：你是谁 + 是否可信**

---

### 2️⃣ 什么是 SSH 密钥？

SSH 使用 **非对称加密**：

- **私钥（private key）**：只存在你本地，相当于「身份证」，千万不能泄露。
    
- **公钥（public key）**：给服务器 / Git 平台，相当于「锁」，可以公开。
    

```text
id_ed25519        ← 私钥（绝不能泄露）
id_ed25519.pub    ← 公钥（可以公开）
```

> ⚠️ 小提示：私钥就是你的身份认证凭证，如果被别人拿到，相当于别人拿走了你的“身份证”。

---

### 3️⃣ 什么是 Git？

- Git 是 **分布式版本控制系统**
    
- Git ≠ GitHub / GitLab
    
- Git 负责：
    
    - 记录代码历史
        
    - 协作
        

👉 **Git 用 SSH 来确认你是谁**

---

## 二、SSH 基础（macOS / Linux）

### 1️⃣ Home 目录与 ~/.ssh

```bash
~        = /Users/你的用户名
~/.ssh  = SSH 默认配置与密钥目录
```

- `~` 是 shell 的路径展开，相当于 `$HOME`
    
- SSH 默认只信任 `~/.ssh` 目录里的密钥文件
    
- 这个目录权限非常重要，因为 SSH 对权限严格检查
    

### 2️⃣ 创建 ~/.ssh 目录（如果不存在）

```bash
mkdir -p ~/.ssh   # -p 表示递归创建，如果已经存在不会报错
chmod 700 ~/.ssh  # 目录权限，700 表示只有用户本人可读写执行
```

> 🔑 权限解释：
> 
> - `7` = 4(读) + 2(写) + 1(执行) → 当前用户可读写执行
>     
> - `0` = 无权限 → 其他人不能访问
>     
> 
> SSH 设计就是要求“只有用户自己可以访问私钥”，否则安全性受损。

---

## 三、生成 SSH 密钥（推荐方式）

### 1️⃣ 生成 ed25519 密钥（推荐）

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

**拆解命令**：

- `ssh-keygen` → 生成 SSH 密钥
    
- `-t ed25519` → 指定算法，ed25519 安全性高且速度快
    
- `-C "your_email@example.com"` → 给密钥加一个注释（通常用邮箱），可以替换成你的真实邮箱，也可以改成公司或其他标识
    

> 回车后可一路按默认路径（`~/.ssh/id_ed25519`）即可。

生成结果：

```text
~/.ssh/id_ed25519        ← 私钥
~/.ssh/id_ed25519.pub    ← 公钥
```

---

### 2️⃣ 设置正确权限（非常重要）

```bash
chmod 600 ~/.ssh/id_ed25519     # 私钥仅用户可读写
chmod 644 ~/.ssh/id_ed25519.pub # 公钥可读即可
```

> ⚠️ 为什么要 chmod？
> 
> - SSH 客户端会检查权限，如果私钥过于开放（比如 644 或 777），SSH 会拒绝使用，报错 `UNPROTECTED PRIVATE KEY FILE!`。
>     

---

### 3️⃣ 查看公钥内容（用于 Git 平台）

```bash
cat ~/.ssh/id_ed25519.pub
```

- 输出内容复制到 Git 平台 → SSH Keys
    
- 公钥可以公开，不影响安全
    

---

### 4️⃣ 测试 SSH 是否配置成功

```bash
ssh -T git@github.com
ssh -T git@codeup.aliyun.com
```

- 成功时会显示欢迎信息或确认身份
    
- 失败时会显示 `Permission denied (publickey)` → 检查公钥是否添加或权限是否正确
    

---

## 四、Git 基础操作（SSH 方式）

### 1️⃣ clone（克隆仓库）

**SSH 格式**

```text
git@平台域名:命名空间/仓库名.git
```

**示例**

```bash
git clone git@codeup.aliyun.com:xxxx/Obsidian.git
```

**clone 到指定目录**

```bash
git clone git@codeup.aliyun.com:xxxx/Obsidian.git ~/Desktop/Obsidian
```

- Git 会自动创建 `Obsidian` 文件夹
    
- 也可以提前创建目录再 clone
    

### 2️⃣ 查看仓库状态

```bash
git status
```

- 查看修改、未提交文件、当前分支等
    

### 3️⃣ 添加文件到暂存区

```bash
git add .          # 添加所有变更
git add file.md    # 添加指定文件
```

- `.` 表示所有当前目录及子目录文件
    
- 文件名表示单独添加某个文件
    

### 4️⃣ 提交（commit）

```bash
git commit -m "说明本次修改"
```

- `-m` 后跟提交说明（可自定义），最好描述清楚修改内容
    

### 5️⃣ 推送到远程仓库

```bash
git push
```

- 将本地提交推送到远程
    
- 需要 SSH 验证通过才能成功
    

---

## 五、SSH 与 Git 的关系总结

```text
你 ——(SSH 私钥)——> Git 平台 ——> 仓库
```

- SSH：身份认证
    
- Git：版本控制
    
- clone / push / pull：Git 命令使用 SSH 验证身份
    

---

## 六、常见错误速查

### ❌ Permission denied (publickey)

- 公钥未添加到平台
    
- 私钥权限不对
    

### ❌ zsh: no such file or directory

- 把仓库地址当命令执行了，需要配合 `git clone`
    

### ❌ 用 HTTPS 想走 SSH key

- HTTPS 不使用 SSH key，需要改为 SSH 地址
    

---

## 七、安全原则（必须记住）

- ❌ 私钥不要发给任何人
    
- ❌ 不要上传到仓库
    
- ❌ 不要 `chmod 777`
    
- ✅ 一人一把 SSH 密钥
    
- ✅ 公钥可以公开到平台
    

---

## 八、一句话总纲

> **SSH 解决“你是谁”**  
> **Git 解决“你改了什么”**

每条命令背后都是 Unix / SSH 的安全哲学。私钥是身份，公钥是锁，chmod 是保证只有你可以使用这个身份。邮箱注释只是标识，可以替换为你的邮箱、用户名或公司标识。