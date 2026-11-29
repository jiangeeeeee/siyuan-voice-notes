# 🎙️ 思源语音 Full

写会议纪要时，只记得有人说过“周五交初稿”。把录音放进思源，点「语音转文字」，第一批字幕出来后就可以搜索“初稿”，点中结果回听前后几句。转写还在继续时，也可以先把已经听清的人名改对。

## 从录音到逐字稿

在文档的声波菜单中开始录音，也可以导入已有文件。录线上会议时，可按设备支持情况选择系统声音、麦克风或两者。录音面板用圆角柱条显示最近几秒的声音起伏。打开已保存的录音，波形会自动绘制；点一下波形就能从那里播放。

Full 自带 SenseVoiceSmall INT8。转写时，插件每次读取最多 16 秒音频，用 Silero VAD 找出这一窗中有人说话的部分，将识别出的句子陆续写入逐字稿。已完成的句子可以边听边改。按住 Ctrl（Mac 用 ⌘）拖选一句，点「重转选中片段」，对应字幕会直接更新。选区外的文字会保留；需要原稿时，可在「更多」的逐字稿工具中撤销这次重转。

普通话、粤语和英语混用的录音还可以选装 Paraformer Trilingual INT8。装好三语权重后，在「识别语言」中选择 Paraformer，下次转写就使用它。两种模型都在本机运行。Windows x64 的完整包另提供 Qwen3-ASR，可用第二个模型复核疑难选段。三语模型的安装命令和 Windows 分卷说明见[安装指南](INSTALL.md)。

## 认出下一次会议中的同一个人

点「识别发言人」，插件逐段提取 ERes2Net 声纹，也就是用一组数值记录一段声音的特征，再跨段匹配。姓名和颜色随分析进度出现在音轨上。两次发言之间只有停顿时，同一人的姓名只显示一次。点姓名可统一改名；个别片段归错了人，也可以单独更正。

选一段只有该人清楚说话的录音，打开「更多 → 发言人 → 声纹保存」，试听并存到此人名下。以后识别另一场会议时，插件会优先与已保存的样本比较。可以为同一人追加样本，也可以删除录错的样本。

## 查原话、删选段、引用到正文

- **查一句话。** 输入两个字，预览会列出匹配的字幕或批注，右侧显示时间和发言人。点结果即可跳到原音并定位字幕。想缩小范围时，选择一位发言人，或在起止时间框中输入时、分、秒。
- **删掉一段录音。** 按住 Ctrl（Mac 用 ⌘）拖选波形，或勾选带时间的语段，点「删除选中语音」。播放器会拼接剩余音频，后续字幕、人物标注和时间标签会一起前移。刚删错时，在播放器内按 Ctrl+Z 或 ⌘Z 可恢复原音和标注。删除的撤销记录保存在本次插件会话内。
- **把原话留在正文里。** 使用 Pro 时，在正文放好光标，再选择音频范围并点「插入双链」。引用指向原语音块并记录起止时间，重开笔记仍可回到这段原音。若编辑器没有可用光标，引用会插在语音块下方。

## 版本与权限

| 功能 | Lite Free | Full Free |
| --- | --- | --- |
| 录音、导入音频和字幕、手工校对、人物改名、标签和导出 | 支持 | 支持 |
| 两字搜索预览、按人或时间筛选、选段删除与撤销 | 支持 | 支持 |
| 边转写边校对、选区重转、可选 Paraformer 三语模型 | — | 支持 |
| ERes2Net 分段识别、声纹保存与跨录音匹配 | — | 支持 |

两版都可用 Pro 开启原音双链、正文与音频同步、专业词库批量纠错，以及可试听接合处的多段裁剪。同一工作空间只需启用一个版本。

适用于思源 3.8.9 及以上。[下载 Full 0.9.2](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/download/v0.9.2/package.zip) · [Lite](https://github.com/jiangeeeeee/siyuan-voice-notes-lite) · [安装与版本切换](INSTALL.md)

首次同步前，在「版本与模型」里检查模型同步排除。每台设备分别安装模型，录音和笔记仍可随思源同步。

## 操作演示

以下动图录自较早版本，按钮位置以当前播放器为准。

![在波形上选一句话](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@18cf96f9963a22b0d39b5d4dbb461f2218472301/docs/demos/select-transcription.gif)

<details>
<summary>查看更多操作动图</summary>

[早期版本的同一操作](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@4d6c2ad7d9c156b324e990d0c7aa7b4c80b08d82/docs/demos/select-transcription.gif)

![放大时间轴](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@4d6c2ad7d9c156b324e990d0c7aa7b4c80b08d82/docs/demos/zoom.gif)

![录下线上会议](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.9.0/docs/demos/meeting-full.gif)

![打开录音面板](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/record.gif)

![导入音频和字幕](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/import.gif)

![打开语音块菜单](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/menu.gif)

![给一个时刻加标签](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/mark.gif)

![试听裁剪后的接合处](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/trim.gif)

![随录音记正文笔记](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/sync.gif)

![在正文引用原音](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/link.gif)

![校对一句字幕](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/edit.gif)

![给一句话加批注](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/annotate.gif)

![更正发言人姓名](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/speaker.gif)

![预览词库替换](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/vocab.gif)

![识别一段语音](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/recognize.gif)

![按声音区分发言人](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/people.gif)

![对照两份转写结果](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/dual-review.gif)

![导出逐字稿](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/export.gif)

![备份语音块数据](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/backup.gif)

</details>
