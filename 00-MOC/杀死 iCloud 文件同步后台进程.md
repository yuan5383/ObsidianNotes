---
date: 2026-03-02 10:07:42
status: doing
excerpt: 为啥要做？做完后有何收获感想体会？
tags:
alias:
---
```
sudo pkill -f fileproviderd
```

这是 **直接杀掉 macOS 的 iCloud 文件同步后台进程 `fileproviderd`**。这个方法其实是 **临时“重启” iCloud 同步服务**，效果类似于让它重新加载缓存。