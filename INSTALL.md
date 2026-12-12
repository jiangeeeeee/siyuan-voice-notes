# Full 安装与版本切换

需要思源 3.8.9 或更新版本。先备份工作空间，再安装或更新插件。

## 从集市安装

在思源的插件集市中选择“思源语音 Full”。也可以从本页的版本下载链接手动安装。

## 手动安装

1. 到 [Releases](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/latest) 下载 `package.zip`。
2. 结束当前录音并退出思源，将包内容解压到工作空间 `data/plugins/siyuan-voice-notes`，让 `plugin.json` 直接位于此目录。
3. 启动思源并启用插件。不要删除 `data/assets`、正文文档或 `data/storage/petal` 中的数据。

## Lite 与 Full 之间切换

两版使用不同的插件目录，但语音数据格式兼容。请只启用一个版本，以免重复显示录音入口。

1. 结束并保存当前录音，停用原版本，启用目标版本。
2. 旧语音块可能先显示原始 JSON。点击该块左侧的块图标，在菜单中选择“用 Full 打开此语音块（保留录音与内容）”。
3. 插件先保存语音数据备份，再切换该块的渲染标识。块 ID、音频路径、逐字稿、人物、标记及批注都保留，已有原音链接仍指向原块。

切换只影响你选择的块，不会扫描或批量改写全部笔记。两版各自保存播放偏好和全局词库设置；单条录音的词库随语音数据保留。跨设备同时编辑同一个块时，请先完成同步再切换。

## 开会前试音

打开一篇笔记，点声波图标里的「会议录音」，选择录制来源后点「试录 5 秒」。试录只在当前窗口回放。正式录音前请先征得参会人同意。

| 环境 | 录音前检查 |
| --- | --- |
| Mac 桌面主窗口 | 在 macOS 14.2 或以上，进入「系统设置 → 隐私与安全性 → 录屏与系统录音」，允许 SiYuan 进行「仅系统录音」。需要说话时再单独打开麦克风权限。 |
| Windows 桌面 | 选择正在使用的输出设备，播放一段声音，看看系统音量条是否有起伏。 |
| 本机 Chrome 或 Edge | 选择正在开会的标签页，勾选同时共享标签页音频。 |
| 移动端 | 录音和播放能力取决于系统与设备。系统声音采集建议使用桌面端。 |

## Full 的模型与双模型扩展

| 需要的功能 | 安装方法 |
| --- | --- |
| 本地转写和发言人识别 | 只需安装 `package.zip`，已包含 SenseVoiceSmall、Silero VAD 和发言人模型。 |
| Windows x64 双模型复核 | 先安装主包，再下载 [windows-x64-models.zip](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/download/v0.9.3/windows-x64-models.zip)。退出思源，将压缩包中的 `offline` 目录合并到 `data/plugins/siyuan-voice-notes/offline`，保留主包已有文件。 |
| 普通话、粤语和英语三语识别 | 选装 Paraformer。准备 Python 3.12，在 Full 插件目录执行 `python3.12 offline/paraformer_pack.pyc offline`。Windows 可用 `py -3.12 offline/paraformer_pack.pyc offline`。需要联网下载模型，已有同版本模型时可加 `--model-dir "模型目录"`。 |

Windows 扩展只包含第二模型和运行库，不能单独安装。合并后应能找到 `offline/runtime/python.exe` 和 `offline/qwen-model/model.safetensors`。若更新插件时扩展目录被替换，请重新合并。重启思源，在「逐字稿与校对」选择「双模型复核」。

### 不同步模型

插件启用时会把 `/plugins/siyuan-voice-notes/offline/**` 加入思源云同步排除列表。可以在「版本与模型」点「检查并修复模型同步排除」。各台设备需要分别安装模型。录音和正文仍可按工作空间原有设置同步，第三方网盘需自行排除模型目录。
