# 老Z：把 AI 评测的 10 个概念压成 4 页速查手册

- 作者：老Z · 后端与AI工程（@zcswl7961）
- 原帖：https://x.com/zcswl7961/status/2138890465374335140
- 发布时间：2027-01-01 14:50:00（北京时间，UTC+8）
- 来源：用户收藏
- 抓取来源：FxEmbed，https://api.fxtwitter.com/2/status/2138890465374335140?captions=true（完整响应见 [fxembed.json](fxembed.json)）
- 图片：4 张
- 视频：无

## 帖子正文

面了一圈 AI 工程岗，发现大家做 Agent 最容易栽在同一个地方：改了一版 Prompt 觉得挺好就上线，结果老业务悄悄崩了一片——因为压根没建 Eval。

我把 @systemdesignone 最新一期《10 个必懂的 AI 评测概念》全拆透，浓缩成了这 4 页暖米纸速查手册，面试和上线直接照抄：

• p.1 全景闭环：10 大概念四层地图（附公开榜污染避坑：OpenAI 今年 2 月已停报 SWE-bench Verified）
• p.2 Rubric 与裁判：客服退款实战判分 + LLM-as-Judge 的 5 大隐藏偏见怎么解毒
• p.3 RAG 与 Agent：别再笼统写“准确率 95%”！10 个检索/生成核心指标 + Agent 轨迹录播 5 维评分
• p.4 CI 回归与护栏：怎么防最隐蔽的 Judge Drift（裁判漂移），以及在线护栏的误杀/漏放/延迟平衡
