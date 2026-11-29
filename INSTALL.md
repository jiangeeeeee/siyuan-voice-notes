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

## Full 的模型与双模型扩展

集市 `package.zip` 自带 SenseVoice 主转写模型、Silero VAD 和发言人模型，可执行本地转写和自动区分发言人。首次启动会加载模型，请留出内存和时间。

双模型复核还需要 Windows x64 完整包。下载本次 Release 中 `full-windows.zip.001` 和 `full-windows.zip.002`，用支持分卷合并的工具合并成 ZIP，或在命令行按顺序拼接。校验 Release 中的 SHA256SUMS 后，退出思源并解压到同一个 Full 插件目录。

macOS / Linux 可使用主转写及发言人模型，但不能运行该 Windows 第二模型组件。移动端与浏览器的内存、Worker 能力及麦克风权限各异，优先使用 Lite 读取已有结果；不承诺完整套件在这些环境中可用。

## 防止模型参与云同步

第一次安装后先启用 Full，再打开“版本与模型”，点击“检查并修复模型同步排除”。确认成功后再进行思源同步。插件会在 `data/.siyuan/syncignore` 末尾追加以下规则，并保留原有内容：

```text
/plugins/siyuan-voice-notes/offline/**
```

该目录包含模型、运行组件和模型工作脚本，全部只在当前设备使用。录音位于 `assets`，逐字稿和批注位于文档，不在此排除范围内。另一设备需单独安装 Full 资源。旧云端快照不会立即清除；外部网盘同步不受思源这条规则控制。

更新 Full 前建议保留一份旧插件目录。集市核心包不含 Windows 第二模型扩展；若更新器替换了整个目录，更新后需重新解压完整扩展包。

## 选择 Paraformer 三语转写

播放器的转写设置可选择 SenseVoice 或 Paraformer。默认使用 SenseVoice。桌面本地安装包随附的 `install-full.py --download-paraformer` 可从固定的上游版本取得三语模型和词表。已有文件时，可用 `--paraformer-dir 路径` 指向含有 `model.int8.onnx` 和 `tokens.txt` 的解压目录。安装完成后重启插件，在“版本与模型”中确认模型状态。

Paraformer 自动处理普通话、粤语和英语。插件按语音活动检测的起止时间分行，每完成一个最长 16 秒的窗口就保存转写。模型返回的标点原样保留。若出现意外假名，三语模式会在相应位置显示“〔待校对〕”，可点击该段回听并修改。

## 选装普通话、粤语和英语三语模型

退出思源，在已安装的 Full 插件目录中运行以下命令。需要 Python 3 和可访问模型托管站点的网络。脚本会下载固定版本的 Paraformer INT8 权重和词表，校验权重后在本机生成模型包。

```sh
python3 offline/paraformer_pack.py offline
```

手头已有该版本的 `model.int8.onnx` 和 `tokens.txt` 时，在命令末尾加 `--model-dir "/模型目录"`。重新打开思源，在「版本与模型」确认三语模型已就绪，再到播放器的「识别语言」中选择 Paraformer。
