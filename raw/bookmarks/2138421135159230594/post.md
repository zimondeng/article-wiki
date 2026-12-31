# Alma v0.4.3210：在看板和 Legion 中加入演化搜索工作流

- 作者：yetone（@yetone）
- 原帖：https://x.com/yetone/status/2138421135159230594
- 发布时间：2026-12-31 07:45:03（北京时间，UTC+8）
- 来源：用户收藏
- 抓取来源：FxEmbed，https://api.fxtwitter.com/2/status/2138421135159230594?captions=true（完整响应见 [fxembed.json](fxembed.json)）
- 图片：0 张
- 视频：1 段，137.8 秒。X 自动中文字幕：[zh-auto.vtt](../../transcripts/2138421135159230594/zh-auto.vtt)，原始地址：https://video.twimg.com/subtitles/amplify_video/2138420446513254400/0/D0pRQ2CNL90f22do.vtt

## 帖子正文

受 Karpathy 软件工厂（autoresearch / http://spawn.sh）启发，把这套「演化搜索」工作流直接做进了 Alma v0.4.3210 的看板和 Legion 里。

核心思路很简单：不再指望靠几轮对话一次写对，而是人定目标与边界，多个 Coding Agent（Claude Code / Codex / OpenCode 等）在独立 worktree 里并行试错，看门狗防早停；由宿主机真实校验 + 独立代码审查做裁判，更优且更简洁的保留推进，失败的自动回退并归档到 Git ref。主分支全程零污染，天亮打开 Diff 和日志一键合并或建 PR。

不用写脚本，也不用自己配验证命令——看板自动驾驶和 Legion 小队都支持直接用自然语言描述验收目标，大模型自动读仓库推导并宿主机干跑自检。

Desktop / Server / CLI / iOS / Android 已同步更新：https://alma.now
