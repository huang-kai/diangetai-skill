# BotBuddy 中的点歌台

本技能在 [cfg/pkg.yaml](../cfg/pkg.yaml) 注册普通 CLI 动作 `play`。支持普通话意图的 BotBuddy 还会读取 [cfg/slots.yaml](../cfg/slots.yaml)。明确的单项请求可直接提交 `intent__diangetai__play`，复合请求仍由普通 Agent 规划，两个入口使用相同的预检与播放命令。

## 调用与配置

BotBuddy 2.0 将整句录音交给 Omni 理解。点歌台不接管麦克风，不复制宿主的模型配置或凭据。独立 CLI 指定歌手或歌曲不依赖语音模型。

宿主通过 `context` 读取真实保存的 `play_seconds`、`music_effects` 与姿态说明，使用稳定的配置、数据与运行目录。配置和登录运行独立 `configure`，不在语音业务中启动交互向导。

播放工具参数是 `artist`、`song` 两个字符串，至少一个非空；未提供的字段用空字符串。当前宿主适配将它们传给：

```bash
python3 main.py --config /path/config.yaml --data-dir /path/data --runtime-dir /path/runtime \
  play --artist 周杰伦 --song 晴天
```

`check-play` 去掉首尾空白后检查至少有一个目标，并检查配置和恢复状态，不搜索、不取流。两项都空时应在提交前追问。若仍提交，预检拒绝整批任务。正式 `play` 复用预检。指定歌名时先按标题查找，若还指定了歌手，候选演唱者必须匹配。没有匹配时说明原因，不自动换版本。

## 调度与结束

扬声器、动作、表情、灯光的资源声明和硬超时归 Buddy 侧适配管理。多个点歌任务必须串行；“播放完再关灯”由宿主安排依赖，不能把播放已提交当成完成。点歌自行调用原厂 `PlayMediaFile`，按自有 trace 等待真实 PLAYING/END 和联动清理。独立进程提交播放前先确认状态订阅匹配。

宿主在取消或强杀后使用同一运行目录调用 `status`，必要时调用 `recover`。只有 `resources_released: true` 才能确认本技能没有已知未结束操作；进程消失、恢复命令已发出、ERROR 反馈或退出码正常都不能替代它。已请求停止的标记跨进程保留，新恢复进程不重发未知结果的 Stop。联动恢复记录仍存在时，`recover` 保留记录并要求现场核对，不自动动作。

Q1 已部署的 `TtsStatusType` 使用精确名称 `TTS_STATUE_TYPE_END=3`、`TTS_STATUS_TYPE_STOP=4`；`ERROR=5`、`NOT_INQUE=7` 不确认资源释放。适配读取这些原厂符号，也兼容通用 `END/STOP/STOPPED`，不按任意名称后缀猜测终态；缺少符号时只保守接受已确认的 END=3。

## 续听与当前限制

- 音乐不会从原厂 IDLE 主动唤醒会话；续听依赖宿主在播放和清理完成后安排播报及收音。
- 不保证播放中再次唤醒会取消歌曲并启动新任务；跨轮“再来一首”的点歌上下文仍需宿主处理，缺失时询问。
- 不用直接 Pulse/TCP 或 `PlayAudioFile` 替代原厂媒体生命周期后宣称具有相同续听行为。
- 联动仅在保存配置开启或操作者明确要求本次开启时使用。T1 保持双足/四足形态，四足趴卧只在缓冲成功后准备起身；Q1 不进行形态切换，不从被动/躺姿自动起身。Q1 使用原厂预设 A/B/C 分段轮换，随媒体 END 停止续发，默认姿态任务和 1002 静止均确认后才完成；完整实机验收边界见 [Q1 预设联动](q1-motion.md)。
- QQ `result=104003` 等错误只说明当前未取得可播放资源，不能据此直接判断 VIP、账号或版权原因；不绕过权限，不输出签名音源地址或登录态。

实际命令与恢复边界见 [README](../README.md)，实现见 [main.py](../main.py) 与 [src/robot/native_media.py](../src/robot/native_media.py)。
