# A6700 OpenGate 拍照切回视频后的取景画面底部色带

Himpq · 2026 年 12 月 14 日 · ILCE-6700 2.00

4K 或 5.76K OpenGate 在拍照模式下保持启用时，切回视频待机会出现底部粉带和黑带。PAL 25p、50p 下可稳定复现。录制一小段视频，或从 LCD 切到 EVF 再切回来，画面会恢复，下一次从拍照切回视频时又会复发。

<img src="assets/glitch_lv.png" width="600" alt="A6700 4K 25p 视频待机时，取景画面底部出现粉带和黑带">

原因是 ZpdController 仍按原厂 16:9 窗口配置传感器接收端，覆盖了 SplitEEController 写入的 OpenGate 行数。修正三张 ZPD 表中的 7 个值（共 28 字节）后，相机沿用原厂模式切换流程即可正常取景。

## RAW 缓冲区对比

花屏时和恢复后，显示端的裁切、缩放和输出尺寸一致。两次采集的传感器寄存器值也一致，曝光和增益除外。

在同一块 RAW 缓冲区（DMM `0x43E`）中选取 16 行，每行左右各读取 64 字节。

| 采样位置 | 花屏时 | 恢复后 |
|---|---|---|
| 第 3348 行附近 | 正常图像到这里结束 | 图像继续往下 |
| 第 3400 行附近 | 还能读到数据 | 有数据 |
| 第 3480 至 3880 行之间的采样点 | 全零 | 到第 3880 行仍有数据 |

第 3348 行对应原厂 5952 × 3348 视频窗口的下边界。底部缺失的图像在 RAW 缓冲区中已经可以观察到。

## 两个控制器共用一组 SensorIF 寄存器

CP 函数 `0x00267B10` 按 `0x00D34AC0` 中的偏移表向 L0 SensorIF 写入 17 个值。两个控制器使用不同的参数表，写入的寄存器相同。

| 控制器 | 类型 | 17 个值从哪里取 | 写入 SensorIF + `0x1434` 的总行数 |
|---|---|---|---|
| SplitEEController | 0 / 2 | 图像记录 + `0x274` | 4043 |
| ZpdController | 3 | ZPD 记录 + `0x88` | 3503 |

以 25p 为例，SplitEEController 将接收总行数从 3503 改为 4043，ZpdController 仍写入 3503。总行数包含辅助行。ZPD 最后写入时，接收端提前停止接收，画面底部随之缺失。

修复前共记录了 18 次切换。两个控制器同时新建时，句柄相差 1，画面正常。沿用拍照模式的 ZPD 实例时，句柄相差 3，画面出现色带。重新开始取景后，如果 SplitEE 最后写入，画面就会恢复。单独重跑 ZPD 则会再次写入 3503。

## ZPD 参数修正

下面是 Pilot 实机测试用的 7 个值。地址为 CP 虚拟地址，表中按 32 位整数列出。前四项跟随常规窗口，后三项跟随 PAL 50p，退出对应模式时一并还原。

| 方案 | ZPD 记录 + 偏移 | CP 地址 | SensorIF 偏移 | 原厂值 | OpenGate |
|---|---|---|---|---|---|
| ogsq | `0x00D4AB5C + 0xA4` | `0x00D4AC00` | `+0x1424` | `0x00000056` | `0x00000062` |
| ogsq | `0x00D4AB5C + 0xB4` | `0x00D4AC10` | `+0x1434` | `0x00000DAF` | `0x00000FCB` |
| ogsq | `0x00D4AB5C + 0xC8` | `0x00D4AC24` | `+0x1454` | `0x00920012` | `0x009E0012` |
| ogsq | `0x00D4ADCC + 0xB4` | `0x00D4AE80` | `+0x1434` | `0x00000DE1` | `0x00000FF1` |
| ogsq50 | `0x00D4B03C + 0xA4` | `0x00D4B0E0` | `+0x1424` | `0x00000054` | `0x00000060` |
| ogsq50 | `0x00D4B03C + 0xB4` | `0x00D4B0F0` | `+0x1434` | `0x00000CED` | `0x00000F39` |
| ogsq50 | `0x00D4B03C + 0xC8` | `0x00D4B104` | `+0x1454` | `0x00900012` | `0x009C0012` |

中间那张 `0x00D4ADCC` 用的是 136 行相位检测布局，辅助行数保持 197，只改总行数，从 3356 + 197 改到 3884 + 197。

这里用的是 `ogsq` 的 5952 × 3876 和 `ogsq50` 的 5612 × 3732 窗口。上游另有一套 `ogsq32`，取 5952 × 3968，图像记录里对应的总行数是 4137。那套窗口需要单独核对。

## 实机验证

v19 在 PAL 4K 和 5.76K OpenGate 下反复切换拍照与视频，未再出现粉带、黑带或闪屏。其中一次切换的两个句柄分别为 `0x15` 和 `0x18`，相差 3。相机复用了原有的 ZPD 实例，取景画面仍然正常。

## 相关研究

- [ArcaneLantern 的 A6700 OpenGate 设计](https://github.com/ArcaneLantern/a6700-open-gate-test/blob/8ba91001ef3a333b0f13de5e3f4e716e48251ee1/PORT_NOTES.md)及 [resaviewsgit](https://github.com/resaviewsgit) 分享的初始移植。
- Pilot VideoModes 源码：[常规窗口的 4 项修正](https://github.com/Himpq/Pilot/blob/f2f72865be984966405a8b01bb5aa2058b0ddc5c/modules/video_modes/al6k_tables.h#L350-L357)、[PAL 50p 的 3 项修正](https://github.com/Himpq/Pilot/blob/f2f72865be984966405a8b01bb5aa2058b0ddc5c/modules/video_modes/al6k_tables.h#L819-L824)、[参数表的应用与还原](https://github.com/Himpq/Pilot/blob/f2f72865be984966405a8b01bb5aa2058b0ddc5c/modules/video_modes/pilot_video_modes.c#L1650-L1692)。
