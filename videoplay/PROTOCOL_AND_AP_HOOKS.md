# 回放 UIPC 包结构与 AP 切入点

# `0x200d` 包头（`+0x00 .. +0x07`）

目标队列：`0x92840747`（CP `InfraBB`）。

| 偏移 | 类型 | 值 / 含义 |
|---|---|---|
| `+0x00` | `uint16_t` | `0x200d` |
| `+0x02` | `uint16_t` | 子命令 ID |
| `+0x04` | `uint16_t` | 总长度（含 8 字节包头） |
| `+0x06` | `uint16_t` | `0x8001` |

# 子命令载荷（`+0x08 ..`）

- `0x0104`（`SET_PB_FORMAT`，长 `0x12`，`0x001bc90d`）：`+0x08..+0x10` 为 9 个 `uint8_t`，依次写入 `0x01ff2298` 的 `+0x1f4, +0x1f8, +0x1fc, +0x200, +0x204, +0x208, +0x20c, +0x220, +0x224`。
- `0x0105`（`REQUEST_PLAY_START`，长 `0x08`）：无载荷；应答 `0x1105`（长 `0x0c`，`+0x08` `int32_t result`）。
- `0x0106`（`WHISTLE_START_DECODE`，长 `0x0c`，`0x001bca85`）：`+0x08` (`uint32_t`) → `0x01ff24a8`；应答 `0x1106`（`+0x08` `int32_t result`）。
- `0x0107`（`WHISTLE_STOP_DECODE`，长 `0x0c`，`0x001bcb1d`）：`+0x08` (`uint32_t`) → `0x01ff24ac`；应答 `0x1107`（`+0x08` `int32_t result`）。
- `0x0108`（`WHISTLE_HOLDER_ON`，长 `0x0c`，`0x001bcbb5`）：`+0x08` (`uint32_t`) → `0x01ff24b0`。
- `0x0109`（`WHISTLE_HOLDER_OFF`，长 `0x0c`，`0x001bcc49`）：`+0x08` (`uint32_t`) → `0x01ff24b4`。
- `0x010a`（`WHISTLE_ONE_FRAME_START`，长 `0x0c`，复用 `0x001bca85`）：`+0x08` (`uint32_t`) → `0x01ff24a8`，触发 `ExecSeq 0x2a`（`0x001b09ed`）。
- `0x0311`（`SET_PLAYBACK_START_POS`，长 `0x0a`，`0x001bd0d1`）：`+0x08` (`uint8_t index`, `0..3`)，`+0x09` (`uint8_t value`) → `0x01ff2298 + 0x3cc + index * 4`（按 `r1<<24 | r3<<16 | r4<<8 | r0` 拼为 32 位）。

# AP 侧 Hook 点（`lib_appFw.so`）

| 符号 | PLT | `lib_appFw.so` 封装 | 说明 |
|---|---|---|---|
| `mpr::PbStart` | `0x0176b750` | `0x0351ef58` / `0x03530308` | 传入 `movie_playback_control`、`pbSpeed`、`uniqueId` |
| `mpr::PbStop` | `0x0176be40` | `0x03530884` | 构造 `pbStopInParam`（`0x2e`） |
| `mpr::PbPause` | `0x0176b800` | `0x03517994`（← `0x0349fcec`） | 构造 `pbPauseInParam`（`0x30`），错误码写 `*x1` |
| `mpr::PbPauseRelease` | `0x0176a440` | `0x035179cc`（← `0x0349fd2c`） | 构造 `pbPauseReleaseInParam`（`0x32`），错误码写 `*x1` |

改 UI 或接管输入：Hook `MoviePlay_controller` 的 `ds_event` 分发或 `open_screen` / `close_screen`；底层控制调 `0x03517994`（暂停）、`0x035179cc`（恢复）、`0x03530308` / `0x0351ef58`（启播/变速），注意节流避免高频冲刷 `libInfraAvbbc.so`。
