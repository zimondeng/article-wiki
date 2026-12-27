# 文章bot 维护规则

本文件是 LLM wiki 的 schema（规则层）。文章bot 在收录、查阅和维护这个仓库之前先读这里。用户阅读 wiki，文章bot 负责写入。

## 三层结构

1. **原始资料（raw sources）**：原文、推文全文、X 文章正文、视频字幕和视频转写。这是事实来源。文章bot 只读，不改写已经保存的原始材料。新材料可以追加，不能覆盖旧快照。
2. **Wiki**：给人看的摘要和整理后的合集。用简体中文。专用词、缩写和专有名词第一次出现时，紧跟一个很短的括号注释。不要编造原文或视频里没有的内容。
3. **Schema**：就是本文件 `AGENTS.md`。它规定分层、流程、存放位置、命名和链接方式。

## 文件存放位置

| 内容 | 位置 |
| --- | --- |
| 规则文件（schema） | `AGENTS.md` |
| 仓库说明 | `README.md` |
| 收藏原文 | `raw/bookmarks/<post-id>/` |
| 用户发来的链接原文 | `raw/links/<post-id>/` |
| 视频字幕或转写 | `raw/transcripts/<post-id>/` |
| 单篇文章或单条推文的摘要页 | `wiki/articles/<post-id>.md` |
| 按主题整理的合集 | `wiki/collections/<topic>.md` |
| 目录 | `wiki/index.md` |
| 操作记录 | `wiki/log.md` |
| 已处理的收藏编号 | `raw/bookmarks/processed-x-bookmark-ids.json` |

`<post-id>` 用帖子编号。`<topic>` 用小写英文短横线。

## 命名和链接

- 文件名和目录名用小写英文、数字或短横线，不用空格。
- 同一条内容的原文、转写和摘要使用同一个帖子编号。
- 摘要页链接回原始资料，使用相对路径，例如 `[原文](../../raw/links/2132497692970598434/post.md)`。
- 摘要页保留原帖链接。
- `wiki/index.md` 列出摘要页和合集页，每条带日期和一句话摘要。
- 页面之间用 Markdown 链接互相指向。

## 摘要页必须包含

- 标题或一句话主题
- 作者
- 原帖链接
- 收录日期
- 来源：用户收藏，或用户发来的链接
- 简体中文摘要
- 有视频时，视频内容的简短摘要
- 原始资料的相对链接

## 读取 X 收藏

每天早报前，用已登录的 X 账号读取用户 @Z1_m0n 的收藏。只处理上次之后新出现的收藏。收藏接口不返回收藏时间，所以用 `raw/bookmarks/processed-x-bookmark-ids.json` 里已经处理过的帖子编号判断新旧，并把这次处理过的编号写回去。第一次没有记录时，把当前能读到的收藏当作待筛选范围，不要把很早以前的旧收藏全部写进 wiki。

只把和 AI、科技、创投、文章或用户正在关注的技术内容相关的新收藏写入 wiki，并标明来自用户收藏。不相关的收藏不要写成摘要页。

FxEmbed（读取公开推文内容的接口）不能列出收藏，也不要用它搜索。

## FxEmbed 补全文

如果 X 连接拿不到完整内容，尤其是长帖或 X 文章只有标题、预览或截断正文，改用 FxEmbed：

- 全文：`GET https://api.fxtwitter.com/2/status/{帖子编号}?captions=true`，读取全文、作者、时间和文章正文（article.content.blocks）。
- 连续帖子串：`GET https://api.fxtwitter.com/2/thread/{帖子编号}`。

用户直接发来一条 X/Twitter 链接时，也先用 FxEmbed 读取。FxEmbed 读不到时，再退回已登录的 X 连接。

把取得的原文保存到 `raw/bookmarks/<post-id>/` 或 `raw/links/<post-id>/`，再写给人看的摘要页。

## 视频转文字

帖子或文章里有视频时，把视频里说的内容转成文字，并在摘要页里加一段简短的视频内容摘要。

1. 先取字幕：`GET https://api.fxtwitter.com/2/status/{帖子编号}?captions=true`。如果返回了字幕（media.videos[].captions，WebVTT），用字幕作为视频文字，保存到 `raw/transcripts/<post-id>/`。
2. 没有字幕时，下载视频，用 ffmpeg 抽出音频，再用 Whisper（把语音转成文字的工具）转写。本机没有 Whisper 时，先安装再转。
3. 转不了就在摘要里写明这条视频没能转成文字，不要编造视频内容。
4. 视频摘要用简体中文，只概括视频里实际说到的内容。

## 写入之后

每收录一条内容，更新对应摘要页和 `wiki/index.md`，并向 `wiki/log.md` 追加一条。同一条内容再次处理时更新原页，不要另起一页互相矛盾的记录。提交并推送到本仓库的 `main` 分支，只提交这份 wiki 的改动。

每日早报的时间、投递位置和原有格式不因为这份 wiki 而改变。
