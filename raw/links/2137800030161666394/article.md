# 企业级 AI 智能中台全景拆解

- 标题：企业级 AI 智能中台全景拆解（取自图 1）
- 作者：老Z · 后端与AI工程（@zcswl7961）
- 原帖：https://x.com/zcswl7961/status/2137800030161666394
- 发布时间：2026-12-29 14:37（北京时间）
- 来源：FxEmbed，正文取自 text / raw_text.text
- 接口快照：[fxembed.json](fxembed.json)
- 帖子串：[thread.json](thread.json)。接口返回 1 条帖子。

## 帖子正文

LangGraph / Milvus / MCP / AgentScope / A2A / Ontology，六个栈怎么拼成一套能上生产的企业级 AI 中台？

一句大白话：Python 扛对话和检索编排，Java 扛事务和单据边界，网关统一鉴权和 SSE 透传。

整套拆成了 8张图，从状态机拒答、双路召回、只读+预览笼子，到单维降级与三级实体对齐，一图一栈。

先存图，搭架构前照着抄作业。

## 配图

![图 1](images/01.jpg)

![图 2](images/02.jpg)

![图 3](images/03.jpg)

![图 4](images/04.jpg)

![图 5](images/05.jpg)

![图 6](images/06.jpg)

![图 7](images/07.jpg)

![图 8](images/08.jpg)

配图文字转写见 [image-notes.md](image-notes.md)。
