# 思源语音 Full（完整版）

| 功能和用法 | 操作动图（点开看大图） |
| :--- | :---: |
| **录音和导入**<br>点顶栏的声波图标录音或导入音频。完整版自带离线转写和发言人识别模型，逐字稿里的专业词可以存进词库。录到一半可以暂停，接着录还是同一条。本次修复了部分 iPhone 录音时提示「录音片段写入失败」后停录的问题。 | [![在笔记里开始录音、暂停并保存](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/record.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/record.gif) |
| **离线转写**<br>点「语音转文字」，整条录音就在本机转成逐字稿。听着不对，可以选一段波形，点「重转选中片段」，也可以单独重转一句。 | [![指定一小段录音重新转写](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/recognize.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/recognize.gif) |
| **专业词库**<br>打开「逐字稿与校对 → 管理全局词库」。比如「采样定理」是词汇，「采样定位 → 采样定理」是一条规则。搜对的、错的写法，都能找到这条规则。 | [![添加一条采样定理的纠错规则，再按关键词查找](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/lex-terms.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/lex-terms.gif) |
| **快速校对**<br>点「批注与编辑」，选中错词，再点「校对与词库」。把“混蝶”改成“混叠”，可以点「只改这一处」。想连着改几句，就点「预览整条录音」，勾选要改的语段。 | [![从词库选择混叠，逐句核对后勾选替换范围](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/lex-proof.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/lex-proof.gif) |
| **词库导入和备份**<br>一行一个词的 TXT 可以直接导入。想连纠错规则一起带走，导出 JSON。两份词库对同一个错词给出的改法不同，你可以逐条选，没勾选的保留原写法。 | [![导入两条有冲突的规则，只替换其中一条](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/lex-import.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/lex-import.gif) |
| **边听边记**<br>勾选「同步正文笔记与音频」，在正文里接着写。Mac 按 Option + Shift + 空格暂停，再按一次继续。Windows 和 Linux 把 Option 换成 Alt。 | [![光标留在正文，用快捷键暂停和继续](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/sync-pause.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/sync-pause.gif) |
| **悬浮播放器**<br>录音滑出屏幕后，右下角的小窗还能控制播放。点左右箭头前后跳 5 秒，点倍速数字调快慢。小窗可以收起，点录音名就能回到语音块。 | [![在右下角调倍速、回退五秒](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/sync-speed.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/sync-speed.gif) |
| **原音双链**<br>在正文里放好光标，点「插入双链」。以后点这条链接，就能从刚才听到的地方回放。也可以框选一段波形，复制这段音频的链接。 | [![从正文里的原音链接回到对应的录音位置](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/link.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/link.gif) |
| **逐句复听**<br>选一句话或一段波形，设置播放次数和每遍之间的停顿。留两秒写笔记，下一遍会自己接上。 | [![选定一句，设置重复次数和间隔](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/repeat.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/repeat.gif) |
| **区分发言人**<br>先让插件分出不同的声音，再给发言人改名。两人接话的地方分得不准，点时间轴上的交接处就能修正。 | [![在接话的位置改发言人](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/speaker-switch.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/speaker-switch.gif) |
| **按人看逐字稿**<br>只想看某个人说了什么，可以暂时隐藏其他人的转写。要看完整对话，再勾回来就好。原音和文字都会保留。 | [![隐藏部分发言人的转写，再切回完整对话](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/speaker-hide.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/speaker-hide.gif) |
| **标记和批注**<br>听到想记的地方，点「＋ 标记」写几句备注。给某句话加批注，过后搜字幕或批注里的字，就能回到对应的时间。 | [![给录音加时间标记和备注](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/mark.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/mark.gif) |
| **分类和查找**<br>导入时就能选分类，以前的录音也能补上。按文件名或分类查找，点结果打开当时存放录音的笔记。 | [![在导入记录里查找录音，跳回原笔记](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/import-find.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/import-find.gif) |
| **会议录音**<br>在电脑上选好麦克风和系统声音，先点「试录 5 秒」听听两边的音量。正式录音前，记得征得大家同意。 | [![选择录音来源，试录后回听](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/setup.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/setup.gif) |
| **播放偏好**<br>可以跳过较长的静音，也能把轻声说的几句调得更清楚。设置只影响回放，保留原录音。 | [![打开播放偏好，调节静音和音量选项](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/listen-prefs.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/listen-prefs.gif) |
| **字幕校时和导出**<br>字幕整体早了几秒，对准第一句即可。越往后偏得越远，再勾选「同时校准后半段」。整理好的逐字稿可导出 TXT、Markdown、SRT 或 VTT。 | [![选择逐字稿和字幕的导出格式](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/export.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/export.gif) |
| **剪辑和另存**<br>在波形上拖选片段，或勾选几句，点「另存为新录音」就能留下这一段。还打算回听完整内容的话，留着原录音更方便。 | [![选中一段音频，查看裁剪范围](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/trim.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/trim.gif) |
| **录音备份**<br>在「录音库与备份」检查原音和引用，再做完整备份。恢复后会生成新的语音块。备份里也有隐藏的转写，ZIP 没有加密，请妥善保管。 | [![在录音库中备份录音和笔记](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/backup.gif)](https://raw.githubusercontent.com/jiangeeeeee/siyuan-voice-notes/v0.9.7/docs/demos/backup.gif) |

## 更新日志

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

## 安装和版本选择

另外安装过 Paraformer 或 Windows 双模型扩展的朋友，更新前请把工作空间里的 data/plugins/siyuan-voice-notes/offline 备份到插件目录外。集市更新可能替换这个目录，更新后按安装说明补回另装的模型和运行库即可。只用自带模型可以直接更新。

在思源 3.8.9 或更高版本里，打开「设置 → 集市 → 插件」，搜索「思源语音 Full」。Full 带本地转写和发言人识别模型。手头已经有字幕，只想回听、校对、做笔记，也可以装体积小些的 [Lite](https://github.com/jiangeeeeee/siyuan-voice-notes-lite)。

思源 3.9.0 的「安装本地包」最多接收 128 MiB。完整版带语音模型，超过了[这个上限](https://github.com/siyuan-note/siyuan/blob/v3.9.0/kernel/bazaar/local.go#L23-L27)。请直接在集市里安装或更新。手动安装时，先退出思源，再按下面的说明解压。 同一个工作空间只启用其中一版，免得出现两个录音入口。

[下载 0.9.7 安装包](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/download/v0.9.7/package.zip)　·　[安装与版本切换](https://github.com/jiangeeeeee/siyuan-voice-notes/blob/v0.9.7/INSTALL.md)　·　[使用手册](https://github.com/jiangeeeeee/siyuan-voice-notes/blob/v0.9.7/docs/user/%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.md)　·　[反馈问题](https://github.com/jiangeeeeee/siyuan-voice-notes/issues)

## 词库在哪里

点语音块的「更多操作 → 逐字稿与校对」。常用的人名、专业词放在「管理全局词库」里。只在这段录音里用一次的改法，放进「本条录音附加词库」。要按规则检查已有文字，点「按纠错词库预览替换」。

加进词库的词，校对时可以直接选。纠错规则要等你确认才替换。专业词库、正文同步和精确原音双链的可用范围，可以在插件设置里查看。

## 录音和文件

- 录音中断后，先在原设备点「声波图标 → 偏好与恢复 → 恢复未保存录音」，把已经写入草稿的原音另存一份。
- 手机里找不到音频，可以点「浏览所有文件」。系统声音采集取决于设备和系统权限，正式录制前请先试音。
- 录音文件很大，也可以只建外置索引。重启后需重新选择原文件，换电脑时记得带上原音。
- 主包已含 SenseVoiceSmall 和发言人模型。Paraformer 需要另装，Windows x64 的双模型复核沿用 0.9.3 的扩展包。已装好且能正常使用的扩展无需重复下载。
