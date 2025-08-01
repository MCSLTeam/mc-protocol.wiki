_!_ 本节技术含量较高，建议在阅读之前熟练掌握以下语法：
- struct库
- 位运算符
- 字节相关知识  
***
### VarIntProcessor类
注意：该类大多数方法是**静态方法**，**无需给该类实例化。**  
#### 方法
##### packVarInt
```python
from mc_protocol.mc_protocol.network.packet.varint_processor import VarIntProcessor
VarIntProcessor.packVarInt(114514)
```
如果你试着print出来，会输出以下内容：  
`b'\xd2\xfe\x06'`
可以将其decode，如果你用ansi的话，114514会返回汉字**隐**  

##### readVarInt
```python
VarIntProcessor.readVarInt(b'\xd2\xfe\x06')
```
打印出来，返回(114514,3),114514是读取的整数值，3是offset的值，即一共多少字节。  
如果有更高级的要求，可以修改offset(默认0)  
```python
VarIntProcessor.readVarInt(b'\xd2\xfe\x06', offset=0)
```
由于本项目为Minecraft编写，所以不建议修改。

##### ~packModernServerPingHandshake~
该方法于[b3b9a8b](https://github.com/c2yz-awa/mc_protocol/commit/b3b9a8baaf56d3d46114cceab71e76608d4ecc59)合并了`ModernPinger`。

##### readVarintFromBuffer
```python
buffer = BytesIO(b'\xd2\xfe\x06')
VarIntProcessor.readVarIntFromBuffer(buffer)
```

##### readPacket
```python
import socket
with socket.create_new_connection(("example.com",25565)) as sock:
    VarIntProcessor.readPacket(sock)
```
该方法需要给予一个Socket对象，随后返回完整的数据包。  
众所周知，MC的标准数据包遵循以下格式：  
VarInt【包长度】 + VarInt【包ID】 + 【包内容】  
该方法会先获取包长度，随后获取后面的内容，每次4096个字节，直到长度与包长度相等。

##### unpackPacket
```python
VarIntProcessor.unpackPacket(b'\x00\x01\x02") # 返回(int, int, bytes)
```
返回一个数组。第一个是包长度，第二个是包ID，第三个是包内容。可以搭配readPacket用。
