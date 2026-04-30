### 1. **更新包列表**
首先，更新你的系统包列表以确保你获取最新的软件版本：
```bash
sudo apt update
```

---

### 2. **安装 OpenSSH 服务器**
安装 `openssh-server` 包：
```bash
sudo apt install openssh-server
```

---

### 3. **验证安装**
安装完成后，检查 SSH 服务是否已成功安装并启动：
```bash
sudo systemctl status ssh
```
如果安装成功，你应该会看到类似以下的输出：
```
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enabled)
     Active: active (running) since ...
```

---

### 4. **检查 SSH 配置**
默认情况下，SSH 配置文件位于 `/etc/ssh/sshd_config`。你可以查看该文件以确认配置是否正确：
```bash
cat /etc/ssh/sshd_config
```
确保以下配置项是正确的（如果需要修改，使用 `sudo nano /etc/ssh/sshd_config` 编辑文件）：
- `PermitRootLogin`：建议设置为 `prohibit-password` 或 `without-password`，以增强安全性。
- `PasswordAuthentication`：如果你使用密码登录，确保该选项为 `yes`；如果使用密钥认证，可以设置为 `no`。

---

### 5. **重启 SSH 服务**
如果你对配置文件进行了修改，需要重启 SSH 服务：
```bash
sudo systemctl restart ssh
```

---

### 6. **检查端口和防火墙**
确保 SSH 服务正在监听端口 22：
```bash
sudo netstat -tuln | grep 22
```
你应该看到类似以下的输出：
```
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN
tcp6       0      0 :::22                   :::*                    LISTEN
```

同时，检查防火墙设置以确保端口 22 是开放的：
```bash
sudo ufw status
```
如果防火墙已启用，允许 SSH 连接：
```bash
sudo ufw allow ssh
sudo ufw reload
```

