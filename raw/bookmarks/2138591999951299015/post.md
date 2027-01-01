# 五一同学：用 Google 的 Gemini 4 智能体指南降低 Antigravity 的 Token 开销

- 作者：五一同学（@wuyi_ai）
- 原帖：https://x.com/wuyi_ai/status/2138591999951299015
- 发布时间：2026-12-31 19:04:00（北京时间，UTC+8）
- 来源：用户收藏
- 抓取来源：FxEmbed，https://api.fxtwitter.com/2/status/2138591999951299015?captions=true（完整响应见 [fxembed.json](fxembed.json)）
- 图片：本帖自身 0 张；引用帖附 4 张指南图，已保存为 guide-1.jpg 至 guide-4.jpg
- 视频：无

## 帖子正文

这也太太太太太顶了！！！

就凭这 4 张图，这位博主竟然让 Antigravity 的 Token 开销直接减半了！

Google 的这份 Gemini 4 智能体搭建指南，建议所有用 Antigravity 的朋友都收藏一下。

→ Neon 负责规划和验收
→ Hydrogen 负责具体执行
→ Carbon 负责复杂任务

嫌英文麻烦的，直接把这 4 张图丢给 Antigravity，再附上这段提示词👇

“读完这 4 张图，全面检查我当前的工作流和模型配置。找出所有浪费 Token 的环节，能用低成本模型的别用高成本模型，能复用的上下文别重复消耗。在保证输出质量的前提下，直接修改配置、优化工作流，并实际测试优化前后的成本差异。

别给我写教程，别光给我提建议，直接动手。能省多少，拿数据说话。”

省下来的可都是真金白银啊！！！😂

## 引用帖

- 作者：rob.（@robiartec）
- 原帖：https://x.com/robiartec/status/2137252337064583393
- 发布时间：2026-12-28 02:20:40（北京时间，UTC+8）

esto me parece muy top, Google ha publicado una guía de 4 páginas para crear agentes con Gemini 4 Neon, Hydrogen y Carbon.

esto es de lo mejor que han sacado

pegue las 4 fotos mi Antigravity y en un día ya me ha recortado el gasto de tokens a la mitad. 

te lo pido porfavor haz lo mismo, no te arrepentiras

## 引用帖配图文字

### guide-1.jpg
Google Cloud · GEMINI 4 AGENTS / 01
Google on how to build agents with Gemini 4 Neon, Hydrogen and Carbon.
One agent, three seats. Neon plans and judges. Hydrogen runs the steps. Carbon takes the deep job. Every rule below comes from the official developer guides.
图示：Application users、AI developers、Platform / SecOps 进入 Google Cloud。Neon 写计划并验收，Hydrogen 并行执行范围内的步骤，Carbon 处理长周期深任务。工具包括 MCP servers、Databases、Files、Video。模型运行时列出 gemini-4-neon、gemini-4-hydrogen、gemini-4-carbon。
价格：Neon 每百万 token 输入 $3、输出 $15；Hydrogen 输入 $1.50、输出 $7.50；Carbon 输入 $4、输出 $20。
共同规则：输入加输出共享 1,048,576 token；thinking_budget 和 MINIMAL 返回 HTTP 400；前缀超过 4,096 token 的隐式缓存全球可用。Google Antigravity 里同样分工：Neon 做 Orchestrator，Hydrogen 执行，遇到阻碍再交回 Neon。
Guide based on Google Cloud docs · 1 Dec 2026

### guide-2.jpg
Gemini 4 Neon：The planner and the judge of your agent.
1. Make Neon the planner and the verifier。Google 指南把 Neon 放在多步骤工程和分析流程的规划和验收位置。它写计划并检查结果；更便宜的 worker 负责执行。
2. Hand each step to Hydrogen on the same thread。在 Interactions API 上，Neon 规划后把步骤交给 gemini-4-hydrogen，并带上 previous_interaction_id。worker 看到计划，不必重述。
3. Start on HIGH, earn XHIGH。HIGH 是默认值，也是 Google 推荐的多步骤智能体工具循环档位。XHIGH 留给最复杂的多文件工作，路由和分类降到 LOW。
4. Log state through a tool, not loose text。调用工具前声明带 previous_step、plan 和 next_step 的 update 函数，让 Neon 把笔记写在那里。后续轮次回放每个 thought_signature。
Model ID gemini-4-neon，默认 thinking HIGH，共享输入输出预算 1,048,576 tokens。Gemini API 标价每百万 token 输入 $3、输出 $15，缓存 $0.15。
示例 planner prompt：You are the planner. Read the task and the attached files, then write a numbered plan of 3 to 6 steps. For each step name the owner (worker or deep job), the files it may touch and the check that proves it done. When workers report, verify each step and answer pass or revise with the exact fix.

### guide-3.jpg
Gemini 4 Hydrogen：The fast worker that runs each step.
1. Give each worker one scoped step。Hydrogen 面向日常编码和智能体企业流程。Neon 指南建议把它用于有范围的 worker 步骤：更低延迟，一次只做一步，并带上文件和检查，而不是整项任务。
2. Tune thinking per turn。HIGH 是默认。对延迟敏感的工具轮次用 MEDIUM。高吞吐的路由、分类和抽取用 LOW。推理 token 计入 max_output_tokens。不要设置 temperature 或 thinking_budget，二者会被忽略或拒绝。
3. Return tool output as tool output。PDF、Office 文件、图片、音频和视频放进 FunctionResponse，而不是新的用户轮次。视频保持静态，直到设置 media_processing="agentic"。
4. Keep parallel calls clean。并行轮次里只有第一个 functionCall 带 thought_signature。所有调用放在同一个模型轮次，所有响应放在同一个用户轮次，并匹配 id、name 和顺序，否则 API 返回 HTTP 400。
Model ID gemini-4-hydrogen，默认 thinking HIGH。一个前台片段最多返回 65,536 输出 token。用 response_schema 约束答案，而不是采样参数。标价每百万 token 输入 $1.50、输出 $7.50。
示例 worker prompt：You are worker B. Do step 2 of the plan and nothing else. You may edit src/api/** and tests/api/**. Return JSON with step, files_changed, commands_run, result (pass or fail) and notes. If a tool call fails twice, stop and report what failed.

### guide-4.jpg
Gemini 4 Carbon：The deep worker for long-horizon jobs.
1. Route it the step that needs depth。Google 把 Carbon 描述为其面向编码、金融、法律、网络安全和科学中深度工作的前沿模型。把 Neon 标为最难的步骤交给它，并附上来源文件和验收标准。
2. Pick thinking from the table。MEDIUM 是默认，适合一般编码、工具使用和文档问答。多文件工程、架构设计和漏洞发现用 HIGH。Carbon 没有 XHIGH。
3. Plan for long output。流式时一个前台片段在 65,536 token 停止，非流式在 32,768 停止。最多 1,048,576 token 时使用 long decode：SDK 跟随 continuation_token，或设置 background=true。Long decode 需要 v1beta1。
4. Keep the loop stable across segments。在 continuation 片段之间更换模型、system_instruction 或函数声明会返回 HTTP 400。整个 decode 过程保持 thinking_level 和内置工具不变。
Model ID gemini-4-carbon，默认 thinking MEDIUM。2026 年 12 月起标价每百万 token 输入 $4、输出 $20（此前 $2 / $10 的介绍价在 11 月 30 日结束）。
示例 deep job prompt：You are the deep worker. Use the repository files and the plan to design step 4, the storage migration. Map dependencies, compare two approaches and return stages with an acceptance check for each. List every assumption that would change the plan. Do not edit files.
