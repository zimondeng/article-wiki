# Memvid：把 Agent 记忆做成一个文件

- 作者：苏茶（@Suercha007）
- 原帖：https://x.com/Suercha007/status/2136739887546261758
- 发布时间：Sat Dec 26 08:24:22 +0000 2026
- 来源：用户收藏

## 帖子正文

AI Agent 的记忆，为什么一定要整一套向量数据库呢？

Memvid这个项目挺猛，17.5k stars了，它把数据、embedding、全文索引、向量索引、时间线和元数据，全部塞进一个 `.mv2` 文件里，很有意思。

这么做有以下好处:
· 无服务端、无数据库、无 sidecar，拷一个文件就能带走记忆
· 追加写入不可变 Smart Frame，能回放、回滚、分支，给 Agent 一条“可穿越的记忆时间线”
· 文本、PDF、图片、音频、视频都能进，本地离线也能检索
· Rust 核心，Apache-2.0，提供 Python / Node.js / Rust SDK 和 CLI
· 官方 benchmark 称 LoCoMo 上比同类高 35%，P50 检索 0.025ms

它不是把 RAG 再包一层，而是把“记忆”做成一种可携带的文件格式。Agent 换机器、换模型、换云，记忆还是那一个文件。

GitHub：https://github.com/memvid/memvid
