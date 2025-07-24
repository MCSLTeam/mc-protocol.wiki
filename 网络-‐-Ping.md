## Pinger类
Pinger类是给**内部**使用的Pinger模板。
```python
from mc_protocol.utils.version.version import MinecraftVersion
from mc_protocol.mc_protocol.network.ping.pinger import Pinger
blank_pinger = Pinger(MinecraftVersion("1.21.4"))
```
这样只能创建一个没有任何功能的Pinger模板，需要真正地获取服务器信息，需要依靠以下两种Pinger：
- ModernPinger
- OldPinger  

其中,**ModernPinger**针对1.7以上的版本, **OldPinger**针对1.7以下的、有完整网络协议版本。（没有多人游戏的不行  

***

## ModernPinger类
**!!** 使用Pinger必须要严格遵守以下方式，否则会产生报错。
```python
from mc_protocol.mc_protocol.network.ping import ModernPinger
pinger = ModernPinger() #实例
pinger.setHost("example.com")
pinger.setPort(25565)
pinger.ping()
```
ModernPinger可以**动态修改**主机名和端口，而ping()则是向服务器发一个包,随后储存一个字典`serverInformation`。
### 方法
| 方法名 | 作用 | 参数类型 |
|:-------|:-------:|:-------:|
| setHost  |  设置主机名  | str |
| setPort  |  设置端口    | int |
| setTimeout| 设置超时限制| float |
| ping     |  给服务器发包 | 无 |
| getMotd  |  获取Motd    | 无 |
| getServerName| 获取服务端名字和版本 | 无 |
| getServerProtocol| 获取服务器核心版本协议号| 无 |
| getMaxPlayers| 获取服务器人数上限 | 无 |
| getOnlinePlayerNum| 获取服务器在线人数| 无 |