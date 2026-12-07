# 视频回放链路（A6700 2.00）

基于 `cpapp-b.bin`（装载基址 `0x108000`）、`lib_appFw.so`、`libmpr.so`、`libInfraAvbbc.so`。

# 触摸与控制器

回放按键和触控输入先进入 `lib_appFw.so` 的 `MoviePlay_controller`（接收 `const ds_event&`），再刷 `No182..No189_ControlPanelsitem*ForMoviePlayback` OSD：

- `master_input_eventgp_PLY_FUNC_Media_screen_screengp_MoviePlay_controller`（`open_screen` @ `0x03742550` 附近）
- `master_input_eventgp_PLY_FUNC_Other_screen_screengp_MoviePlay_controller`
- `master_input_eventgp_PLY_FUNC_DispAF_screen_screengp_MoviePlay_controller`
- `master_input_eventgp_cec_screen_screengp_MoviePlay_controller`

# AP 包装与状态机

1. `lib_appFw.so` 通过 PLT 调 `libmpr.so`：
   - `mpr::PbStart`（PLT `0x0176b750` ← `0x0351ef58` / `0x03530308`）
   - `mpr::PbStop`（PLT `0x0176be40` ← `0x03530884`）
   - `mpr::PbPause`（PLT `0x0176b800` ← `0x03517994` ← `0x0349fcec`）
   - `mpr::PbPauseRelease`（PLT `0x0176a440` ← `0x035179cc` ← `0x0349fd2c`）
2. `libmpr.so`（`mpr::MoviePlayer` / `mpr::file::Seek`）：
   - 启停：`ProcInIdlePbStart` / `ProcInPlayPbStart` / `ProcInMoviePlaying_RecvPbStopCmd` → `mpr::Codec::DecOpen`（`0x0023f358`）/ `DecStart`（`0x0023b8c8`）/ `DecClose`（`0x0023bb24`）
   - 暂停/变速：`RecvPbPauseCmd`（`0x000af190`）/ `RecvPbPauseReleaseCmd`（`0x000af594`）→ `MoviePlayer::ChangePbSpeed` → `mpr::Codec::DecChangeSpeed`（`0x0023bc48`）
   - 下发：`mpr::Codec::SendMsgToAvbbc`（`0x0023af34`）→ `osal_snd_msg` → `0x8055001f`（源队列 `0x80c70047`）
3. `libInfraAvbbc.so`：
   - 状态机 `CmdStateBase` / `CmdStatePause`（如 `CmdStatePause::RcvCmd_ChgSpeed_Play` @ `0x00125df0`）
   - 序列 `InfraMovieDecoderSeqDecOpen` / `DecStart`（`SetParameter` @ `0x000e5a7c`）/ `DecChgSpeed`（`SetParameter` @ `0x000e3b20`）/ `DecClose` → `ExecCmd_MC_*`

# IPC 回放

| 队列 ID | 侧 | 用途 |
|---|---|---|
| `0x8055001f` | AP | `libInfraAvbbc.so` 接收 `libmpr.so` 解码控制请求 |
| `0x805700f9` | AP | MC（MediaCodec），接 `ExecCmd_MC_DecStart` / `MC_Command_usePrmCtrl`，与 CP `InfraBB` 交互 |
| `0x92840747` | CP | `InfraBB` 对外 UIPC 接收队列（`0x200d` 消息族） |
| `0x92840748` | CP | `BizBB` 内部消息队列 |
| `0x905a0048` / `0x9059000e` | CP | Pin / SDF / VDF 控制队列（`PinReqConnect`、`SDF_CopyImage`、`SDF_ResizeRotate_useInPin`） |
| `0x9058003f` | CP | VDF / DISP 队列（`0x2004 / 0x812e` 等） |

# 解包

1. UIPC 入口 `0x001bbf98` → `0x001c2204(msg, sender_qid, 0, 1)`。
2. `0x0068755e(msg)` 读 `*(uint16_t*)(msg + 2)` 取子命令 ID，扫 `0x00cf5da8` 派发表（8 字节项 `{uint32_t cmd_id, uint32_t handler_fn}`，共 `0x7b` 项），解包写进全局结构体 `0x01ff2298`（由 `0x00687554` 返回）。
3. `0x001c2204` 走 `tbh` 跳转表（`0x001c2248` 管 `0x0300..0x0347`，`0x001c22e0` 管 `0x0100..0x0173`）转成 `BB_MSG_REQ_*`，经 `0x001c28e4 -> 0x001c0e64` 投给 `BizBB` 队列 `0x92840748`。

| 子 ID | 消息名 | 解包函数 | `BB_MSG_REQ` | CP 侧动作与应答 |
|---|---|---|---|---|
| `0x0104` | `MSG_ID_INFRABB_VIDEO_SET_PB_FORMAT` | `0x001bc90d` (`0x001bc980`) | `0x01` | 写回放格式/分辨率到 `0x01ff2298+0x234..` |
| `0x0105` | `MSG_ID_INFRABB_VIDEO_REQUEST_PLAY_START` | — | `0x04` (`seq 0x02` @ `0x00682e66`) | 查 `BBState`（`PB_IDLE`），`0x001b2484` 发 `0x2004 / 0x812e` 到 `0x9058003f`，回 `0x1105`（`0x0068aaaa`） |
| `0x0106` | `MSG_ID_INFRABB_VIDEO_WHISTLE_START_DECODE` | `0x001bca85` (`0x001bca84`) | `0x10` | 写 `0x01ff24a8`，更新 Timecode（`0x0068a532 -> 0x001cec4c`），回 `0x1106`（`0x0068a9d6`） |
| `0x0107` | `MSG_ID_INFRABB_VIDEO_WHISTLE_STOP_DECODE` | `0x001bcb1d` (`0x001bcb1c`) | `0x05` | 写 `0x01ff24ac`，停解码，回 `0x1107`（`0x0068aa40`） |
| `0x0108` | `MSG_ID_INFRABB_VIDEO_WHISTLE_HOLDER_ON` | `0x001bcbb5` (`0x001bcbb4`) | `0x06` | 写 `0x01ff24b0`，开启帧保持（冻结输出帧），回传（`0x0068ab14`） |
| `0x0109` | `MSG_ID_INFRABB_VIDEO_WHISTLE_HOLDER_OFF` | `0x001bcc49` (`0x001bcc48`) | `0x07` | 写 `0x01ff24b4`，解除帧保持，回传（`0x0068ab7e`） |
| `0x010a` | `MSG_ID_INFRABB_VIDEO_WHISTLE_ONE_FRAME_START` | 复用 `0x001bca85` | `0x11` (`seq 0x2a` @ `0x001b09ed`) | 单帧解码启动，回传（`0x0068ad90`） |
| `0x0311` | `MSG_ID_INFRABB_SYS_SET_PLAYBACK_START_POS` | `0x001bd0d1` | `0x50` | 读 `[msg+8]`（slot `0..3`）与 `[msg+9]` 存 `0x01ff2298+0x3cc..0x3d8` |

# 执行与回传

`BizBB` 序列由 `ExecSeq`（`0x001a8c20`）执行：
- `BB_MSG_REQ_PB_START`（`seq 0x06` @ `0x001b104d`）：`0x001b2d54` / `0x001b3098` 启动输出管线
- `BB_MSG_REQ_PB_STOP`（`seq 0x07` @ `0x001b0c2d`）：停止输出管线
- `BB_MSG_REQ_PB_WAIT`（`seq 0x08` @ `0x00682a37`）：`0x00684b50` / `0x001b01b0` 进入暂停等待态
- `BB_MSG_REQ_PB_RESTART`（`seq 0x09` @ `0x00682b45`）：`0x00684a46` 同步参数并恢复

完成事件在 `0x001c0480..0x001c0740` 分发给 `0x0068a9d6..0x0068ad90`，最后由 `0x0068afb6` 调 `uipc_valloc_msg`（`0x00559190`）+ `uipc_snd_msg`（`0x00558ac4`）回传给请求队列。

- 播放：`PbStart` → Pin/SDF（`0x905a0048`）+ MC（`0x805700f9`）→ `0x0104` → `0x0105` → `0x0106`
- 暂停/恢复：`PbPause` / `PbPauseRelease` → `ChangePbSpeed` → `0x0108`/`PB_WAIT` 或 `0x0109`/`PB_RESTART`
- 跳转：`MoviePlayer` 算好位置 → `PbStop`+`PbStart` 或 `ChangePbSpeed` → `0x0311` + `0x0107` → `0x010a` 或 `0x0106`
- 限制：跨核异步握手链路长，seek 只能停播/定位/单帧刷新或变速，没法做高频实时进度条拖拽。

包结构详情见 [PROTOCOL_AND_AP_HOOKS.md](PROTOCOL_AND_AP_HOOKS.md)。
