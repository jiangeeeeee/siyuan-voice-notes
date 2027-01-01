# 思源语音 Full（完整版）更新日志

### 0.9.7 · 2027 年 1 月 2 日

- 修复部分 iPhone 录音刚开始就提示「录音片段写入失败」、随后停录的问题。现在会先读出每段音频的内容，再按顺序写入本机草稿。
- 写入临时中断时，插件会用原来的片段序号重试，避免回放时把同一句听两遍。旧版留下的录音草稿仍可读取。
- 有些 M4A 录音能播放，分析音频时却读不出来。遇到这种情况，插件会在内存里重新整理音频片段，再交给解码器读取，保留原文件。
- 如果设备空间不足，插件会提醒你先腾出空间。回到原设备，点「声波图标 → 偏好与恢复 → 恢复未保存录音」。缺少片段时，可以用「另存原音」保留已经写入的部分。

### 0.9.6 · 2026 年 12 月 26 日

- 专业词库把「词汇」和「纠错规则」分开列了。窗口顶上会写明「全局」或「本条录音」。同一个错词有两种改法时，优先用本条录音的规则。
- 快速校对会先显示改完的整句话。同一个词出现几次，可以只改选中的那一次，也能先预览整条录音，逐段勾选。比如把“混蝶现象”改成“混叠现象”，现在只会补上需要改的“混叠”。
- 导入词库遇到冲突，可以逐条决定保留哪种写法。翻页后，前面勾过的项还在。导出 TXT 只带词汇，JSON 会连规则一起保存。
- 修正逐字稿、批量替换或删除带批注的语段后，可以撤销。撤销改稿会还原文字和原有批注，已保存到全局词库的规则仍然保留。
- 词库没读出来，仍能校对当前录音。逐字稿已保存、词库写入失败时，可以单独重试词库，之前改好的内容不会再替换一遍。
- 修复第一次手动添加转写后，接着写的语段可能丢失的问题。保存前会检查起止时间，填错了可以留在原窗口修改。

### 以前的版本

| 版本 | 主要更新 |
| --- | --- |
| [0.9.5](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.9.5) | 开启正文同步后，在笔记里按快捷键就能暂停和继续。小窗可调速、前后跳 5 秒，点录音名就回到语音块。 |
| [0.9.4](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.9.4) | 导入时可新建分类，旧录音也能补分类。搜索文件名便能跳回原笔记。改进手机选文件、识别音轨和读取录音时长的方式。 |
| [0.9.3](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.9.3) | 点音轨直接切换发言人，按人隐藏转写。新增会前试音、分轨回放、复读、录音库、笔记模板和完整备份。Mac 桌面端改用纯音频采集。 |
| [0.9.2](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.9.2) | 录音和回放波形换成圆角柱条，静音处只留基线。可边转写边校对，保存声纹供下一次会议使用。 |
| [0.9.1](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.9.1) | 可直接删除波形选段或带时间的语句，用 Ctrl+Z 或 ⌘Z 逐次撤销。 |
| [0.9.0](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.9.0) | 支持录制系统声音和麦克风，回听前先画整条波形。加入选段重转和自动区分发言人的快捷入口。 |
| [0.8.6](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.8.6) | 修复 GitHub 和思源集市里的动图显示。 |
| [0.8.5](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.8.5) | 新增声波图标，常用标记放到外面，其余操作分组收进菜单。 |
| [0.8.4](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.8.4) | 支持按比例缩放和多段裁剪，已有引用随剪辑后的时间定位。 |
| [0.8.3](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.8.3) | Full 和 Lite 分开发布。模型目录可排除在思源云同步之外。 |
| [0.8.2](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/tag/v0.8.2) | 改进发言人区分，支持在音轨上右键更正或删除一段发言人标注。 |
