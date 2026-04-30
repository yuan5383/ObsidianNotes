
## 一、检查系统版本

首先确认当前 Ubuntu 版本，确保与你要使用的源一致：

```bash
lsb_release -a
```

输出中应包含：

```
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 20.04.6 LTS
Release:	20.04
Codename:	focal

```

---

## 二、备份原有软件源列表（强烈推荐）

在修改之前先备份，便于出现问题时恢复：

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.backup
```

---

## 三、编辑软件源列表

使用图形界面编辑器（也可用 `nano` 或 `vim`）：

```bash
sudo gedit /etc/apt/sources.list
```

> 如果是纯终端环境，可改用：

```bash
sudo nano /etc/apt/sources.list
```

---

## 四、替换为阿里云 Ubuntu Jammy 源（推荐）

**清空原有内容**，然后粘贴以下内容：

```text
deb https://mirrors.aliyun.com/ubuntu/ focal main restricted universe multiverse
deb-src https://mirrors.aliyun.com/ubuntu/ focal main restricted universe multiverse

deb https://mirrors.aliyun.com/ubuntu/ focal-security main restricted universe multiverse
deb-src https://mirrors.aliyun.com/ubuntu/ focal-security main restricted universe multiverse

deb https://mirrors.aliyun.com/ubuntu/ focal-updates main restricted universe multiverse
deb-src https://mirrors.aliyun.com/ubuntu/ focal-updates main restricted universe multiverse

# deb https://mirrors.aliyun.com/ubuntu/ focal-proposed main restricted universe multiverse
# deb-src https://mirrors.aliyun.com/ubuntu/ focal-proposed main restricted universe multiverse

deb https://mirrors.aliyun.com/ubuntu/ focal-backports main restricted universe multiverse
deb-src https://mirrors.aliyun.com/ubuntu/ focal-backports main restricted universe multiverse
```

保存并退出编辑器。

---

## 五、更新软件包索引

让系统使用新的软件源：

```bash
sudo apt update
```

如无报错，说明换源成功。

---

## 六、注意事项

1. **优先选择离你地理位置近的镜像源**（如阿里云、清华、中科大），下载速度更快；
    
2. 若换源后出现问题（如 `404`、依赖错误等），可立即恢复原始源：
    
    ```bash
    sudo cp /etc/apt/sources.list.backup /etc/apt/sources.list
    sudo apt update
    ```
 

