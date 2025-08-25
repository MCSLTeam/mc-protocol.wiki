# ⚡ Quick Start / 快速开始

## 安装

```bash
pip install mc-protocol
```
需要 Python **3.9+**。

## 构建一个数据包

例如：创建一个 **LoginStart** 包（客户端在连接 Minecraft 服务器时首先要发的包）。  
```python
from mc_protocol.mc_protocol.network.game.login.C2SLoginStartPacket import C2SLoginStartPacket
username: str, uuid: str, protocolNumber: int, serverPort:int = 25565
C2SLSP = C2SLoginStartPacket("Player1", "xxxxxx", 765, 25565)
p = C2SLSP.getPacket() # 获取标准格式数据包
C2SLSP.PACKET_ID # 获取包ID
```

## 发送到服务器

例如：把刚刚创建的 **LoginStart** 数据包发到服务器  
```python
import socket
with socket.create_new_connection(("example.com", 25565), timeout=5.0) as sock:
    sock.send(p)
```

## 下一步

👉 查看 [Protocol Reference](https://github.com/MCSLTeam/mc-protocol/wiki/Protocol-Reference)
 了解本库的基础

👉 参考 User Guide
 学习如何组合多个数据包实现登录流程