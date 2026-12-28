# 配图记录

没有视频。正文有 8 张图片。下面只记录图上能看到的内容。

- [img-01.png](images/img-01.png)：示意图。上方是 In → LLM → Out。下方三个框分别是 Retrieval、Tools、Memory，连线标注为 Query/Results、Call/Response、Read/Write。
- [img-02.png](images/img-02.png)：标题「Prompt engineering vs. context engineering」。左侧「Prompt engineering for single turn queries」：上下文窗口里是 System prompt 和 User message，输出 Assistant message。右侧「Context engineering for agents」：Possible context to give model 包括 Doc、Tool、Memory file、Comprehensive instructions、Domain knowledge、Message history，经 Curation 进入上下文窗口，再输出 Assistant message 或 Tool call，Tool result 回到 Message history。
- [img-03.png](images/img-03.png)：对比图。红色路径是 RAG：User query 进入 Retrieve chunks，从 Knowledge base 取回内容，再 Generate answer。蓝色路径是 Agent：User query 进入智能体，智能体通过 Terminal 对 Source documents 执行 pdfgrep / rga / other linux cmd，并循环。Knowledge base 由 Source documents 经 Embed 建成。
- [img-04.png](images/img-04.png)：标题「LLM Survey paper」的蜘蛛图。三个轴是 Context Recall、Faithfulness、Answer Correctness，刻度 0.2、0.4、0.6、0.8、1.0。蓝线是 Agent，橙线是 RAG，两条线几乎重合。
- [img-05.png](images/img-05.png)：上半「PPO w. Search Engine」：q 进入 Policy LLM 得到 o，Search Engine 返回结果，Value LLM、Reward Model、Reference LLM 参与，经 GAE 得到 A。下半「GRPO w. Search Engine」：同一问题生成 o1 到 oG，经 Reward Model 和 Reference LLM 得到 r1 到 rG，再 Group Computation 得到 A1 到 AG，并标有 KL。图例区分 Trained Models、Frozen Model、Search Engine。
- [img-06.png](images/img-06.png)：终端截图，标题「ast-grep showcase」。命令是 `sg -p '$A && $A()' -r '$A?.()' src/tsserver`，语言 TypeScript，文件 src/tsserver/nodeServer.ts。画面用 diff 展示把 `os.homedir && os.homedir()` 改成 `os.homedir?.()`。
- [img-07.png](images/img-07.png)：标题「High-level Architecture of Advanced Research」。左侧 Claude.ai chat 发出 User request，收回 Final report。右侧 Multi-agent research system：Lead agent (orchestrator) 的工具包括 search tools、MCP tools、memory、run_subagent、complete_task；它连接 Memory、Citations subagent，以及三个 Search subagent。
- [img-08.png](images/img-08.png)：橙色背景上的白色几何图形，右侧伸出一条黑色连线连到一个圆环。图上没有文字。正文把它放在 MCP 一节开头，图注说明 MCP 把各类数据源变成智能体可调用的工具和资源。
