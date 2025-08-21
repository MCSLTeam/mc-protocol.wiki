
## MinecraftVersion类
MinecraftVersion是本项目处理游戏版本的方式。  

### 使用
#### 初始化
初始化一个MinecraftVersion对象可以这样做：
```python
from mc_protocol.utils.version.version import MinecraftVersion
v1 = MinecraftVersion("1.16.5")
```
注：以下代码将不再重复from `...` import `...`的代码。
#### 方法
##### getMinorVersion
```python
v1.getMinorVersion() # 返回 16 (整数)
```

##### getPatchVersion
```python
v1.getPatchVersion() # 返回 5 (整数)
```
注意，如果版本是类似于**1.21、1.15**这样的版本号，将返回**0**

##### getVersionType
```python
v1.getVersionType()
```
getVersion函数于[b00ecb7](https://github.com/c2yz-awa/mc_protocol/commit/b00ecb71fba664c7d9173a12dee9b05b624e038d)修改为getVersionType
返回"Beta"(如果是b1.7.2这样的), "Snapshot"(20w14a这样), "Release"(正常版本号)  
不建议调用，可以直接使用`v1.type`获取

##### isBeta isSnapshot
```python
v1.isBeta()
v1.isSnapshot()
```
不常用，不多说了(bushi

##### toPythonNamed
```python
v1.toPythonNamed() # 返回 1_16_5
```
凑数的，把.替换_,快照的不变

##### getReleaseProtocolVersion
```python
v1.getReleaseProtocolVersion()
```
从`mc_release_protocol_versions`字典里获取协议号

## isNewer方法
isNewer是`version`**模块**里的全局方法，传入两个`MinecraftVersion`或者`str` ver1, ver2  
如果ver1比ver2新，返回**True**

***
## ManifestVersion类

`ManifestVersion`类是处理**Mojang官方**的`version_manifest.json`的类，初始化时需要**传入该文件**.  
```python
from utils.version.manifest_version import getManifestJson, ManifestVersion
getManifestJson("./") # 从mojang下载文件
mani = ManifestVersion("./") # 初始化ManifestVersion类
```
如果下载失败或者IO写入失败，会报错：  
`URLError(f"Error downloading {filename} from mojang offical. Please check your Internet.")`  

### 方法

| 名称| 传参类型         | 描述       |
|------|------------------|----------------|
| getLatestVersion   | -            | 返回最新的MC版本，优先Snapshot           |
| isLatest   | str        | 该版本是否是最新         |
| getVersionType   | str       | 获取版本类型         |
| getVersionUrl   | str        | 获取版本Json的下载链接       |
| getVersionTime   | str         | 获取版本时间         |
| getVersionReleaseTime   | str      | 获取版本的Release事件         |
--------------------------------------------
***
## Color类
注意：**Color类**绝大多数方法都是**静态**方法，不需要实例化Color类。
### 方法
##### textToANSICoded
```python
from mc_protocol.utils.color import Color
Color.textToANSICoded("§cNatue")
```
以上代码返回的是`\033[91mNatue`  
该方法自动替换给定字符串的所有MC颜色代码。  
_**!**_ ANSI控制代码可以在：
- Jetbrains应用的终端
- PowerShell Core 7及以上
- Windows Terminal (终端)
- 新版的Mac、Linux终端（zsh、bash）  
正常显示，或者自行使用**colorama**库在其他不可ANSI的命令行上使用（比如cmd）。

##### ANSICodedToMinecraftColored
与上文的`textToANSICoded`注意事项相同，不过多阐述。

##### getMinecraftColorCode
```python
Color.getMinecraftColorCode("red") # 返回§c
```
可以看下面表格（qwq

| 代码 | 英文名称         | 中文名称       |
|------|------------------|----------------|
| §0   | black            | 黑色           |
| §1   | dark_blue        | 深蓝色         |
| §2   | dark_green       | 深绿色         |
| §3   | dark_aqua        | 深水绿色       |
| §4   | dark_red         | 深红色         |
| §5   | dark_purple      | 深紫色         |
| §6   | gold             | 金色           |
| §7   | gray             | 灰色           |
| §8   | dark_gray        | 深灰色         |
| §9   | blue             | 蓝色           |
| §a   | green            | 绿色           |
| §b   | aqua             | 水绿色         |
| §c   | red              | 红色           |
| §d   | purple           | 紫色           |
| §e   | yellow           | 黄色           |
| §f   | white            | 白色           |
| §r   | reset            | 重置           |
| §l   | bold             | 粗体           |
| §n   | underline        | 下划线         |
| §o   | italic           | 斜体           |
| §m   | strikethrough    | 删除线         |  
--------------------------------------------
也可以通过`Color类`的注释来查阅。

***
## PlayerUtils
_!_ 本类中大多数方法为**静态方法**，不需要实例化本类。

### 方法
#### getOfflinePlayerUUID
```python
from mc_protocol.utils.player_utils import PlayerUtils
PlayerUtils.getOfflinePlayerUUID("wumienb")
```
该方法会以**uuid3**返回一个**有连字符-的字符串**

#### getOnlinePlayerUUIDFromMojangRest
```python
PlayerUtils.getOnlinePlayerUUID("wumienb")
```
从[MOJANG REST](https://api.mojang.com/users/profiles/minecraft/)获取**正版玩家**的UUID。  
返回`None`可能因为以下原因:  
1. 网络原因导致返回码不是200
2. 不知道原因，有异常

#### getPlayerAvatarFromMinotar
```python
PlayerUtils.getPlayerAvatarFromMinotar(id="wumienb",size=64, savePath=".\a.png")
```
从[Minotar](https://minotar.net)获取玩家的头像（皮肤的头部正面部分）其中，`id`可以是**UUID**，也可以是**玩家名字**.   
size默认为64, savePath必须是一个**合法的路径+文件名**，保存格式只能为**png**。

#### getPlayerSkinFromMinotar
```python
PlayerUtils.getPlayerSkinFromMinotar(id="wumienb", savePath=".\a.png")
```
与上面的`getPlayerAvatarFromMinotar`大同小异。  

#### getOnlinePlayerProfileByJwt
```python
PlayerUtils.getOnlinePlayerProfileByJwt("eyJra.............")
```
通过Jwt（MC的AccessToken）来获取玩家信息。
会返回以下格式的字典：
```python
{'id': '096d5f34c30**********a19b2d2a159', 'name': '*****', 'skins': [{'id': '412c4c30-0a9e-4c6c-a9fe-**********cd', 'state': 'ACTIVE', 'url': 'http://textures.minecraft.net/texture/2f0be92cd**********f93f379c3fb880d**********7de52f0e**********7', 'textureKey': '2f0be92cda6d50a9f0ef93f379c**********e4923e877de52f0ef**********', 'variant': 'SLIM'}], 'capes': [{'id': '*******-076e-****-834a-************', 'state': 'INACTIVE', 'url': 'http://textures.minecraft.net/texture/28de4a81688ad18b48de4a81688ad18b49e735a2356123ccb574034c06f5d336', 'alias': 'Pan'}], 'profileActions': {}}
```
其中：  
| 键 | 用途         |
|------|------------------|
|id| 玩家的UUID|
|name| 玩家的名字|
|skins内的url| 皮肤下载地址|
|capes内的url| 披风下载地址|