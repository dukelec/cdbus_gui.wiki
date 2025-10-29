CDBUS GUI 是一个开源跨平台的串口调试工具，支持寄存器读写、波形plot、log 打印、IAP 升级等功能。

#### 下载:
`git clone --recursive https://github.com/dukelec/cdbus_gui`


#### 依赖:
Python 版本 >= 3.8  
`pip3 install pythoncrc json5 websockets pyserial u-msgpack-python aiohttp IntelHex`

#### 使用:

运行 `main.py`, 然后浏览器打开连接: http://localhost:8910

底层协议为 CDBUS，帧格式如下：
```
src, dst, len, [payload], crc_l, crc_h
```

每帧包含一个 3 字节的帧头、一个可变长度的用户数据和一个 2 字节的 CRC（与 Modbus CRC 相同）。  
有关 CDBUS 协议的更多信息，请参阅：
 - https://cdbus.org/

Payload 采用 CDNET 协议进行编码，详细信息请参考：
 - [CDNET 协议中文版](https://github.com/dukelec/cdnet/wiki/CDNET-%E5%8D%8F%E8%AE%AE%E4%B8%AD%E6%96%87%E7%89%88)
 - [CDNET 协议简介及示范](https://github.com/dukelec/cdnet/wiki/CDNET-%E5%8D%8F%E8%AE%AE%E7%AE%80%E4%BB%8B%E5%8F%8A%E7%A4%BA%E8%8C%83)


### Index 首页
 - "Serial"：第一个输入框可填写串口号或匹配字符串（例如 ACM0、Bridge、2E3C:5740），支持通配符。  
   第二个输入框为波特率。
 - "Available"：列出电脑上所有串口。
 - "Devices"：可快速打开对应设备的调试页面（列表会自动扩展）。
 - "Logs"：汇总所有设备的日志。  
   （按 Enter 插入空行；按住 Alt 或 Ctrl + Alt 可进行块选择。）
 - 串口支持自动重连。
 - 修改的设置会自动保存。
 - 支持 ANSI 彩色字符显示。


### Device 页面
 - 显示用于读写的寄存器。
 - 鼠标悬停在寄存器上可查看其描述、类型和默认值。
 - 寄存器按组组织，以保证读写一致性；组可以自由编辑。
 - 按 `R` 读取一组，按 `W` 写入一组。`Read All` / `Write All` 对所有组执行相应操作。
 - 支持数组和多种数据格式，可显示为十六进制（`H`）或字节数组（`B`）。
 - `R`/`W` 按钮上的小缺口表示寄存器间的空隙；写入前会先读取整组数据，以保持空隙中的数据不被修改。

#### 波形显示:
 - 支持实时显示与长时间数据记录，包括 FFT 可视化。
 - 支持多窗口显示，窗口大小可自由调整。
 - 若串口数据包丢失，会自动插入占位符，防止后续波形与前一段错误连接。
 - 鼠标滚轮配合 `Shift` 或 `Ctrl` 可分别缩放 `X` 或 `Y` 轴；默认同时缩放两轴。
 - 支持触屏缩放与独立的 `X`/`Y` 轴缩放。
 - 双击可重置视图（自动适配缩放）；按住鼠标左键或中键可平移。
 - 可独立开关各通道，便于观察。
 - 可通过 `dbg_raw_msk` 寄存器同时启动或停止多个波形。
 - 支持基于公式的波形（如下图 `u_cal` 所示）；修改或新增公式后，点击 `更新计算` 即可刷新波形。

#### 图片显示:
 - 预览来自设备发送的图像（如 JPEG 文件）。

#### IAP 升级 和 数据导入/导出:
 - IAP 支持回读校验、设备端 CRC 校验或无校验模式。
 - IAP 支持包含多段的 Intel HEX 文件。
 - 寄存器数据、日志输出和波形数据可一同导出与导入（MessagePack 格式）。

### JSON 格式
 - 寄存器列表可由 MCU 自动生成（上电时打印）。
 - 使用 JSON5 格式，支持十六进制数值和注释。
 - "fmt" 字符串中带 "[]" 的表示数组，所有数据显示在同一个文本框中。
 - "{}" 表示结构体数组，每个数组元素对应一个文本框，文本框中包含该结构体的多个成员。


"reg_r" 和 "reg_w" 是默认的寄存器分组配置；可留空并在界面上编辑（编辑后浏览器调试窗口会打印出来；"less_r" 和 "less_w" 同样如此）。
"plot" 数据的 "fmt" 对应两种数据包格式：
"x1 a1 b1 a2 b2 …" —— x 轴数据在各组间共享。"I" 表示一个 uint32_t 计数器，每次循环递增；I 后的数字表示增量，用于还原后续 x 值。
"x1 a1 b1 x2 a2 b2 …" —— 每组数据都有独立的 x 值，适用于循环周期不固定的场景。


### 更多
顺便提一下，CDNET Address 参考的是 IPv6 的概念，允许用字符串表示不同地址，定义如下。

```
/* CDNET Address string formats:
*
*            localhost      local link     unique local    multicast
*             10:00:00
* level0:                    00:NN:MM
* level1:                    80:NN:MM        a0:NN:MM       f0:MH:ML
*
* Notes:
*   NN: net_id, MM: mac_addr, MH/ML: multicast_id (H: high byte, L: low byte)
*/
```

 - 广播和组播也可以使用 "link-local" 格式；在简单场景下通常不需要使用 "multicast" 格式。
 - "Unique local" 仅用于跨网络段，例如多个子网中每个子网包含多个设备。

串口 CDNET 数据包可以直接映射为 UDP 数据包，从而允许多个软件同时访问同一串口设备。详情请参见：
https://github.com/dukelec/cdnet_tun

通过 UDP 访问串口设备时，请运行 `main_udp.py` 程序。
