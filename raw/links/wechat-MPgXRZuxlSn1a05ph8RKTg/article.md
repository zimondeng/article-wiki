# 智能体不再需要向量检索了：2026 年取代 RAG 的智能体检索栈

- 公众号：机器之魂
- 作者：Abdullah
- 原文：https://mp.weixin.qq.com/s/MPgXRZuxlSn1a05ph8RKTg
- 发布时间：2026-11-14 06:08（北京时间）
- 文末注明的英文来源：https://medium.com/@buzzgrewal/ai-agents-dont-need-vector-search-anymore-inside-the-agentic-search-stack-replacing-rag-in-2026-58efcabe4f6f
- 来源：用户发来的链接。正文由已保存的微信公众号页面 HTML 转成 Markdown，保留标题、列表、引用、代码块和参考文献。
- 配图：[配图记录](image-notes.md)。正文中的 8 张图片保存在 images/。没有视频。

## 文章正文

2025 年 5 月，Anthropic 做了一件本该引起更大震动的事：他们把向量检索从 Claude Code 里拿掉了。嵌入管线、本地向量数据库、分块启发式规则，统统消失。取而代之的是grep。用 Claude Code 创造者 Boris Cherny 的话说，结果「把所有方案都比下去了。差距还很大。」 一年之后，问题已经不再是「智能体是否需要向量数据库」，而是「当初谁会觉得需要」。Cursor 把做出这个决策的工程师挖了过去。Windsurf、Cline、Devin 和 Sourcegraph Amp 都放弃了向量，转向工具驱动的检索。Anthropic 自己的多智能体研究系统基于同一思路构建，在内部评测上比单个 Claude Opus 4 高出 90.2%。Amazon Science 在 AAAI 2026 的一篇论文中测得，智能体式关键词检索在零向量存储的前提下达到了 RAG 忠实度的 94.5%。Search-R1 用强化学习训练检索策略，相对 RAG 高出 24%。向量数据库并没有死，它只是从默认选项降级成了兜底方案。

![图片 1](images/img-01.png)

按 Anthropic 的说法，每个现代智能体的基础构件是：一个配备了检索、工具和记忆的 LLM。「智能体即检索器」的模式把前两者合并在一起——检索变成一次工具调用，由智能体自己驱动搜索。来源：Anthropic Research, Building Effective Agents。

## 1. 引言：终结代码领域向量 RAG 的那句话

2025 年 5 月，在 Latent Space 播客上，Claude Code 的创造者 Boris Cherny 说了一番话，悄然打破了 RAG 的共识[1]：

> 「Claude Code 的早期版本用过 RAG 加本地向量数据库，但我们很快发现，智能体式检索通常效果更好。它也更简单，而且在安全性、隐私、陈旧性和可靠性方面没有那些同样的问题。」

而在同一次对话的稍后：

> 「它把所有方案都比下去了。差距还很大，这令人意外。」

在 2024 年，这番承认顶多只是一条脚注。到了 2026 年，它已成为整个前沿编码行业纷纷效仿的一次架构转向的标志性案例，Anthropic 后来还把它正式命名为一种模式。

在 2025 年 9 月的工程博客《Effective context engineering for AI agents》中[2]，Anthropic 给这套方法取了个名字：即时上下文加载（just-in-time context loading）。其思路是：智能体「并不预先处理所有相关数据，而是维护轻量级的标识符（文件路径、已存储的查询、网络链接等），并在运行时借助这些引用把数据动态加载进上下文」。预构建的嵌入向量被换成了一个按需检索的智能体——就像人阅读代码库的方式，而不是搜索引擎建立索引的方式。

到 2026 年，这一模式已无处不在。Claude Code、Cursor、Windsurf（以及被 Cognition 收购后的 Devin）、Cline、Sourcegraph Amp，以及越来越多的智能体系统，都不再把目标语料索引进向量数据库。取而代之的是，它们把检索暴露为一组工具，由 LLM 决定调用什么、何时调用、调用多频繁。这个模式如今有多个名字：智能体即检索器、智能体式检索、无向量 RAG、即时上下文加载，或者干脆叫工具调用式检索。

这可不是凭感觉带起来的潮流，而是可以度量的：

- Anthropic 的官方指南现在告诉开发者：「先从智能体式检索开始，只有确有需要时才加上语义检索」[2][3]。
- Anthropic 自己的多智能体研究系统（Opus 4 担任主控，Sonnet 4 担任子智能体，全部使用智能体式检索）在内部研究评测中比单智能体的 Claude Opus 4 高出 90.2%，在复杂查询上把研究时间最多缩短 90%，代价是大约 15 倍的 token 消耗[4]。
- Amazon Science 发表了《Keyword search is all you need》（AAAI 2026，arXiv:2602.23368），表明使用工具的智能体仅凭 `rga` 和 `pdfgrep` 就达到了RAG 忠实度的 94.5%、上下文召回率的 88.0% 和答案正确率的 91.5%[5]。
- Search-R1（arXiv:2503.09516）用强化学习直接训练检索策略本身，在 7 个数据集的平均成绩上相对 RAG 高出 24%（Qwen2.5–7B）[6]。
- 2025 年 7 月，Cursor 直接从 Anthropic 挖走了 Claude Code 智能体式检索背后的负责人 Boris Cherny 和 Cat Wu[7]。
- Windsurf 发布了 SWE-grep，一款专用检索模型，上下文检索速度比通用智能体式检索快 10 倍[8]。
- Chroma 发布了 Context-1，一个 200 亿参数的智能体式检索模型，在检索任务上推理速度约快 10 倍、成本约低 25 倍[9]。

本文将拆解 2026 年的「智能体即检索器」模式：即时加载范式、各种架构（Claude Code、Cline、Probe、Search-R1）、支撑它们的基准测试，以及如何把这一模式嵌入到与向量、图谱和长上下文并存的真实技术栈中。

## 2. 背景：向量 RAG 为何在代码上失灵（以及后来在更多场景失灵）

要理解这次转向，先看最初的基线。SWE-bench 是真实 GitHub issue 的权威基准，于 2023 年 10 月发布时只带了一个简单的 RAG 基线：切分代码库、生成嵌入、检索 top-k、生成补丁。它的成绩是1.96%[10]。第一个智能体系统 SWE-agent 通过用工具（open_file、scroll_down、edit_lines）取代检索，把成绩提到了 12.47%。到 2026 年，SWE-bench Verified 排行榜已被成绩在80% 以上的智能体系统占据，而榜上没有任何一项依赖对目标仓库的向量检索。

为什么向量 RAG 偏偏在代码上败得这么惨？

- 语义相似 ≠ 相关。 「最相似的嵌入」是「我改这一行会坏掉的那个函数」的糟糕代理。代码有显式的结构关系、导入、类型定义、调用图，而扁平的嵌入把这些关系一并抹平。
- 标识符就是检索目标。 当你问「`processPayment` 定义在哪里？」时，你要的是精确匹配。向量检索会引入假阳性（`handlePayment`）和假阴性（真正的定义被一条长得相似的注释挤到后面）。
- 索引永远是不对的。 代码在漂移。每一次提交都会让索引的一部分失效。持续重建索引代价高昂，而且永远追不上——这正是 GraphRAG 在 LazyGraphRAG 之前面临的同一个问题。
- 索引本身就是一份负担。 专有代码的向量索引就是那份代码的一份拷贝，躺在另一套基础设施上，而且访问控制往往比源仓库更弱。
- 一次性检索很脆弱。 top-k 只有一次机会。错过一次正确文件，模型就会自信地生成错误代码。

Amazon Science 的论文把这一结论推广到了代码之外，测试了包括FinanceBench、BlockchainSolana、Llama2Paper和HistoryOfAlexnet在内的六个数据集。在 FinanceBench 上，智能体式关键词检索方法在答案正确率上比传统 RAG 高出 6 个百分点（30.40% 对 24.24%）[5]。「切块再嵌入」的失败模式原来是通用的，并非代码特有。

## 3. Anthropic 的决策：把 RAG 换成 grep 的四个理由

Cherny 和 Cat Wu 对于为什么把向量检索从 Claude Code 里拿掉，说得异常明确。从播客[1]和后续访谈中，这套推理可以归纳为四点：

## 3.1 准确度（意外之处）

团队原本预期智能体式检索会不如RAG，并准备为了运维上的简便而接受一部分质量损失。结果它反而更强。Cherny 的原话是：「它把所有方案都比下去了。差距还很大，这令人意外。」机制在于：一个迭代地驱动 grep 的 LLM，可以不断修正查询、查看相邻文件、追踪导入关系并自我纠错。单次嵌入查询做不到这些。

## 3.2 时效性

读取文件系统的智能体反映的是仓库的当前状态，不存在「索引滞后」。改一个文件，100 毫秒后问 Claude Code，它读到的就是新的字节。而向量索引在下一轮重新嵌入之前都是陈旧的。

## 3.3 安全与隐私

Cherny 的话：「做 RAG 就得先做那么一整套索引……因为这个索引总得存放在某个地方，所以会有安全问题……对一家公司来说，这简简单单就是一份沉重的责任。」企业客户尤其不希望自己的专有代码在别人的基础设施上还留有一份嵌入副本。

## 3.4 可靠性

组件更少，故障也更少。基于 grep 的检索器没有会漂移的嵌入模型，没有会宕机的向量数据库，没有会滞后的重建索引管线，没有需要调优的分块策略。ripgrep 开箱即用，find 也是，cat 也是。

Cat Wu 总结了部署方面的经验：「Claude 真的很擅长智能体式检索。用智能体式检索可以达到同样的准确度水平，而部署故事要干净得多。」

## 4. 即时上下文加载范式

![图片 2](images/img-02.png)

*Anthropic 的表述框架：提示词工程把写提示词当作一项离散任务，而上下文工程则是一个持续迭代、不断筛选什么进入上下文窗口的过程。即时上下文加载正是这种筛选中的「检索」那一半。来源：Anthropic, Effective context engineering for AI agents。

Anthropic 的《Effective context engineering for AI agents》[2] 在两种检索哲学之间划出了一条清晰界线：

- 推理前检索。 传统的 RAG 路线：提前把一切嵌入并存成向量，在查询时做检索，再把 top-k 塞进提示词。模型可能需要的一切，都必须事先被预测并索引进索引。
- 即时加载。 智能体「维护轻量级的标识符（文件路径、已存储的查询、网络链接等），并在运行时借助这些引用把数据动态加载进上下文」。没有任何东西被预先加载；智能体在需要的时候取自己需要的东西。

Anthropic 在文中把 Claude Code 列为典型例证：「CLAUDE.md 文件被粗暴地预先塞进上下文，而 glob、grep 这类原语则让它能够按需浏览环境、即时检索文件。」

更深一层的洞见在于这件事如何改变了上下文窗口的形状。在推理前 RAG 中，你把 token 花在你猜测可能相关的块上；在即时加载中，你只把 token 花在智能体认定相关的块上，其余一律跳过。Anthropic 表述的原则是：「找出能够最大化期望结果概率的、最小的高信号 token 集合。」

这也正是为什么这一模式不只是扛住了关于 token 成本的质疑，反而把质疑反转了过来。朴素的智能体循环比向量 RAG 更费 token；但即时加载叠加子智能体的上下文隔离（后文详述），可以因为完全避开低信号块而比 RAG 更省 token。Anthropic 内部一个被频繁引用的数字是：Claude Code 的工具懒加载——即在工具定义真正被需要之前不加载它们——把上下文占用减少了约 95%[11]。

## 5. 「智能体即检索器」架构详解

这个模式究竟长什么样？在 Claude Code（以及更广义的 Claude Agent SDK）里，检索被暴露为一组小巧、刻意朴素无聊的工具[3][12]：

- Glob，文件路径模式匹配。token 成本近乎为零。
- Grep，由 `ripgrep` 支撑的正则内容搜索（自 2026 年 4 月的 v2.1.117 起，在 macOS/Linux 原生构建中改为由内置的 `ugrep` + `bfs` 经由 Bash 调用[13]）。
- Read，把文件的全部或部分内容读入上下文。
- Bash，兜底 shell，用于长尾需求（`tail`、`head`、`jq`、`git log`、带谓词的 `find`）。
- Explore 子智能体，一个被派发的只读智能体（默认用 Haiku 4.5），拥有自己的上下文窗口，用于并行探索代码库。

一项针对 Claude Code TypeScript 源码的逆向研究（arXiv:2604.14228）勾勒出了更完整的系统：54 个内置工具（19 个无条件启用，35 个按功能开关），且代码库中只有 1.6% 是 AI 决策逻辑；剩下的 98.4% 是运维基础设施、上下文管理、权限控制、工具分发和压缩[14]。决策层很小，检索与上下文管理层则极其庞大。

## 5.1 五层压缩管线

由于即时加载最终仍会填满上下文窗口，接近 200K token 上限时，Claude Code 会运行一条五层压缩管线[14]：

1. 预算削减，先丢弃相关性最低的内容。
2. 裁剪（Snip），移除冗余的工具调用输出。
3. 微压缩（Microcompact），对单条过长消息做摘要。
4. 上下文折叠，把较早的对话轮次压缩成更简短的回顾。
5. 自动压缩（Auto-compact），当其他手段都塞不下时，做最后一轮摘要。

这是即时加载不可或缺的另一半：既然你已经只加载了需要的东西，那么同样需要体面地忘掉不再需要的东西。Anthropic 把压缩（compaction）描述为长程上下文工程的第一根杠杆：「把一段接近上下文窗口上限的对话加以总结，并用这份总结重新开启一个新的上下文窗口」[2]。

## 5.2 控制循环

```
plan -> glob/grep -> read candidates -> refine query
      -> repeat (or spawn subagent) -> compact -> answer
```

这与智能体式 RAG（Self-RAG、CRAG、A-RAG）是同一种形状，只有一个关键差别：智能体与字节之间没有任何预建索引。那个「检索器」，就是智能体这一次选择调用的某个 shell 工具。

## 6. 证据：「你需要的只是关键词搜索」（Amazon，AAAI 2026）

关于「智能体即检索器」与向量 RAG 对比，目前最严谨的公开基准是 Subramanian 等人的《Keyword search is all you need: Achieving RAG-Level Performance Without Vector Databases Using Agentic Tool Use》[5]，发表于 AAAI 2026。同一个 LLM（Claude 3 Sonnet，200K 上下文，temperature 0.001），同样六个数据集，同样评测框架。唯一的差别是检索器：一边是 Amazon Bedrock Knowledge Base 搭配 Titan Text Embeddings V2，另一边是一个调用 pdfmetadata、rga 和 pdfgrep 的 ReAct 智能体。

![图片 3](images/img-03.png)

*Amazon Science 论文中的对比：向量 RAG 流水线（上）与智能体式关键词检索（下）。在 ReAct 循环里只用三个 Linux 命令行工具：pdfmetadata.sh、rga和pdfgrep。没有嵌入模型，没有向量存储。来源：Subramanian et al., AAAI 2026, Fig. 1。

跨全部数据集的三个核心指标：

- 忠实度（Faithfulness）：智能体 0.81 对 RAG 0.86 → 达成率 94.52%
- 上下文召回率（Context Recall）：智能体 0.68 对 RAG 0.77 → 达成率 88.05%
- 答案正确率（Answer Correctness）：智能体 0.59 对 RAG 0.65 → 达成率 91.48%

而其中的离群值讲出了更深的故事。FinanceBench是冗长、表格密集的财务披露文件，结果顺序被逆转：关键词检索智能体的答案正确率 30.40%，高于 RAG 的 24.24%。BlockchainSolana是有精确术语匹配要求的技术文档，达成率高达99.97%。

![图片 4](images/img-04.png)

*LLM Survey 论文数据集上的蜘蛛图：智能体式关键词检索（橙色）对向量 RAG（蓝色）。两种检索策略勾勒出的形状几乎一致，而视野里根本没有向量数据库。来源：Subramanian et al., 2026, Fig. 2。

论文的落脚点：「向量数据库对于高质量的检索表现并非必需。使用简单关键词搜索工具的智能体式方案，对许多应用而言是一个可行的替代。」

## 7. Search-R1：当检索策略是被训练出来的，而非被提示出来的

Amazon 的论文表明，一个被提示出来的智能体只凭关键词工具就能追平 RAG。Search-R1（Jin 等，arXiv:2503.09516）[6] 又往前走了一步：用强化学习直接训练检索策略本身，于是这个智能体不只是追平 RAG，而是超越了 RAG。

![图片 5](images/img-05.png)

*Search-R1 基于 PPO 与 GRPO 的训练循环：模型在推理中途发出token，检索到的文档会被插入但在策略损失中被屏蔽，基于结果的奖励则塑造「何时检索、检索什么」。一旦检索成为一次工具调用，它就成了一个可学习的策略。来源：Jin et al., arXiv:2503.09516, Fig. 1。

具体做法是：给一个 R1 风格的推理模型加上在推理中途发出 查询 调用的能力。模型通过基于结果的强化学习（使用 veRL + RAGEN）学会何时检索、检索什么，以及何时已经检索够了。检索过程中的 token 屏蔽保证了训练稳定。

在七个问答数据集（NQ、TriviaQA、PopQA、HotpotQA、2WikiMultiHopQA、Musique、Bamboogle）上，以 Qwen2.5–7B-Base 为底座的结果：

- Search-R1 平均 EM：0.431
- RAG 基线平均 EM：0.304
- SFT 平均：0.207 · 不带检索的 R1：0.276 · 拒绝采样：0.348
- 各数据集上 Search-R1 的成绩：NQ 0.480、TriviaQA 0.638、PopQA 0.457、HotpotQA 0.433、2WikiMultiHopQA 0.382、Musique 0.196、Bamboogle 0.432

这相当于在 Qwen2.5–7B 上相对 RAG 平均提升 24%，在 3B 模型上是 20%。此后 CoSearch 和 Agentic-RAG-R1 又把这些数字推得更远（CoSearch 以 7B 智能体达到平均 F1 0.568，相对 Search-R1 提升 6.6%）[15]。

架构层面的启示比基准成绩更大。一旦检索成为一次工具调用，它就是一个可学习的策略。你可以用同一套造就了推理模型的强化学习机制，把智能体微调成更好的检索器。而这件事对一个冻结的嵌入模型却做不到。

## 8. 光谱：2026 年「智能体即检索器」的五种形态

到 2026 年，这一模式已经分化出至少五种不同的架构形态，每一种都有一个代表性产品。

## 8.1 纯智能体式（Claude Code、Devin）

没有持久化索引。只有 Glob、Grep、Read、Bash 和 Explore 子智能体。Devin（Cognition）遵循同样的模式。这套打法的赌注是：在一个每次提交都在变化的代码库上，让 LLM 在循环里驱动 ripgrep，胜过任何冻结的嵌入模型。

## 8.2 词法 + 语义混合（Cursor、Sourcegraph Amp）

Cursor 的文档把两种模式并列描述[16]：用于精确符号匹配的Instant Grep，以及用于概念性查询的语义检索，由智能体根据查询形态自行选择。Cursor 引用的内部研究显示：语义检索与 grep 结合带来 12.5% 的准确率提升。Sourcegraph 的Amp（Cody 的智能体化演进版，2025–2026 年）在其长期积累的代码图谱之上叠加了类似的智能体[17]。混合方案是企业级工具最常收敛到的路径。

## 8.3 结构化 / AST 感知（Cline、Probe、ast-grep）

纯 grep 是词法的，纯嵌入是语义的。还有第三条路：结构化检索。ast-grep和Probe这类工具用 tree-sitter 解析代码，让智能体搜索语法模式而不是字符串。

Cline 的开源方案[18] 是最干净的生产级例证：一个三层检索栈。

- 第一层： 基于 ripgrep 的内容搜索，带输出量上限。
- 第二层： 通过 `fzf` 实现的模糊文件/目录搜索，配自定义打分。
- 第三层： tree-sitter AST 抽取，用于多语言定义查找。

智能体通过一个「先规划后执行」的循环编排这三层，并给当前打开的文件更高权重。Cline 的论文报告称，该系统在保持结构化代码感知的同时，每轮的检索 token 占用率维持在约 17.5%，远低于纯智能体式基线。

Probe 沿用同样的思路，并把它做成一个单一二进制文件：「一次 Probe 调用就能捕获其他工具需要 10 轮以上智能体循环才能完成的事情，更深、更干净，噪音也少得多。」[19] 它返回的是完整的函数、类或结构体，而不是会从函数中间断开的文本块。关键在于，它论证了嵌入的存在意义，是解决一个 LLM 驱动的智能体本来就能处理的词汇错配问题：智能体会把用户意图翻译成精确的布尔查询（AND、OR、+required、-excluded、"exact phrases"、ext:rs、lang:python），而 Probe 在几毫秒内返回完整的 AST 块。没有嵌入模型，没有索引，无需配置。

![图片 6](images/img-06.png)

ast-grep 匹配的是语法模式而非字符串：tree-sitter 把文件解析成 AST，智能体按结构进行搜索和改写。像「找出所有fetch().then(...)并改写成await」这一类查询，是 grep 无法可靠表达的。来源：ast-grep.github.io。

## 8.4 专用检索模型（Windsurf SWE-grep、Chroma Context-1）

训练一个专门做检索智能体的小模型。Windsurf 2026 年初的 Wave 13 版本发布了SWE-grep和SWE-grep-mini，用于在 Cascade 内部快速收集上下文[8]。它们每轮跨 4 轮并行发起 8 次工具调用，检索速度比通用智能体式检索快 10 倍。Chroma 的Context-1是 2026 年 3 月发布的 200 亿参数智能体式检索模型[9]，在相同的多跳任务上，推理速度约快 10 倍、成本约低 25 倍。

## 8.5 强化学习训练的检索策略（Search-R1、CoSearch、Agentic-RAG-R1）

即第 7 节。智能体通过强化学习学会何时检索、检索什么，比提示式智能体基线高出两位数百分比。这是「智能体即检索器」长期胜出最干净的理论依据：它是一个可学习的系统，而不是固定流水线。

这五种形态共享同一个架构前提：检索归智能体所有。它们的区别只在于智能体所调用的工具背后是什么，以及这些工具是如何被造出来的。

## 9. 多智能体乘数效应：Anthropic 自己的证据

最清晰的非编码领域验证来自 Anthropic 自己的工程团队。在他们的文章《How we built our multi-agent research system》中[4]，他们描述了 claude.ai 中 Research 功能所采用的编排者—执行者（orchestrator-worker）架构：

![图片 7](images/img-07.png)

*Anthropic 的多智能体研究系统：一个主控智能体（Claude Opus 4）拆解查询，并行派生 3–5 个子智能体（Claude Sonnet 4）。每个子智能体运行自己的智能体检索循环，每轮调用 3 个以上工具；只有经过凝练的结论才会返回给主控。整个系统在 Anthropic 内部研究评测上比单智能体 Opus 4 高出 90.2%。来源：Anthropic Engineering。

- 一个首席研究员（Lead Researcher）（Claude Opus 4）分析查询、制定计划，并派生 3–5 个子智能体。
- 每个子智能体（Claude Sonnet 4）并行运行自己的智能体检索循环，每轮调用 3 个以上工具。
- 子智能体只返回凝练后的结论；它们完整的工具调用轨迹被隔离在外。
- 主控负责综合，并可选择性地再派生一轮。
- 主控把自己的计划持久化到 Memory，使上下文得以越过 200K token 上限。

核心结果：多智能体系统在 Anthropic 内部研究评测上比单智能体的 Claude Opus 4 高出 90.2%。并行工具调用在复杂查询上「最多把研究时间缩短 90%」。代价是：比标准对话多消耗约 15 倍 token。Anthropic 明确指出，在以浏览为主的评测中，仅 token 用量一项就能解释约80% 的成绩差异——当任务价值足以覆盖这部分开销时，为一个问题投入更多智能体检索 token，几乎可以线性地换来更好的答案。

同一篇文章里的一个重要提醒：多智能体适用于广度优先的任务（研究、「在众多来源中找出全部 X」），而对像编码这样各步骤紧密依赖的任务则效果较差，因为后者以串行依赖为主。

## 10. 工具设计原则：这一切为何奏效

「智能体即检索器」的成败取决于工具设计。Anthropic 的上下文工程文章[2] 直白地列出了这些原则：

- 工具应当「自包含、对错误稳健，并且就其预期用途而言极其清晰。」
- 输入参数必须「有描述性、无歧义，并能发挥模型固有的强项。」
- 避免功能重叠的臃肿工具集。每个工具应当只有一个清晰的目的。
- 试金石：「如果一位人类工程师都无法明确说出在某种情形下该用哪个工具，那就不能指望 AI 智能体做得更好。」

这也正是 Claude Code 的工具面如此之小的原因。Glob 只做一件事。Grep 只做一件事。Read 只做一件事。Bash 兜住其余一切，并配有明确的权限闸门。模型永远不必在 find_file_by_name、search_file_by_path 和 locate_file 之间做选择。每一种问题形态，都只有一个对应的工具。

## 11. MCP：标准化层

![图片 8](images/img-08.png)

*模型上下文协议（Model Context Protocol）的核心思路：把每一个数据源——文件系统、数据库、可观测性系统、工单系统、SaaS 应用——都变成一组统一的、可供智能体调用的工具和资源。智能体成了检索器；MCP 让「检索什么」这件事在不同宿主之间变得可互操作。来源：Anthropic, Introducing the Model Context Protocol。

如果「智能体即检索器」是一种模式，那么模型上下文协议（MCP）就是把它从 Claude Code 的一种独特实现变成生态默认选项的协议[20]。

MCP 由 Anthropic 于 2024 年 11 月推出，并在 2025–2026 年间被各类 IDE 与 AI 应用广泛采用。它是一个 JSON-RPC 2.0 协议，允许任何由 LLM 驱动的宿主（Claude Code、Cursor、VS Code、Claude Desktop）连接到任意「MCP 服务器」——一个向宿主暴露工具、资源和提示词的程序。

```
MCP Host (AI app)         MCP Servers
┌──────────────────┐      ┌─────────────────────┐
│  MCP Client 1    │◄────►│ Filesystem (local)  │
│  MCP Client 2    │◄────►│ Database (local)    │
│  MCP Client 3    │◄────►│ Sentry (remote)     │
│  MCP Client 4    │◄────►│ Postgres (remote)   │
└──────────────────┘      └─────────────────────┘
     (Claude Code,           (each server exposes
      Cursor, etc.)           tools + resources)
```

官方的MCP 文件系统服务器是「智能体即检索器」在生产中最干净的例证。它在一份显式的目录白名单之下，暴露出 read_file、write_file、list_directory、search_files、get_file_info 这样一组经过取舍的工具。决定调用哪一个的是智能体，而不是协议本身。

这意味着：任何懂 MCP 的宿主，都会变成一个面向任何具有文件系统形态之物的「智能体即检索器」系统。Sentry 暴露事件，Postgres 暴露表，文件系统服务器暴露代码仓库。智能体对它们一视同仁：发现、搜索、读取、修正。

一旦检索成为一次工具调用，每个数据源都自动成为候选检索器，而无需有人为它去建向量索引。

## 12. 反方观点：什么时候「智能体即检索器」是错误工具

这个模式并非免费午餐。以下这些批评值得认真对待：

## 12.1 token 成本

Anthropic 自己的数据就很坦率：他们的多智能体研究系统比标准对话多消耗 15 倍 token[4]。Milvus 团队发表了一篇尖锐的评论，标题是《Why I'm Against Claude Code's Grep-Only Retrieval》，论证说迭代式 grep 循环的每次查询成本远高于预先计算好的查表[21]。行业估算：每个任务比聊天式交互多消耗 5–30 倍 token，复杂智能体循环每次查询 0.02–0.10 美元，而原生 RAG 只需几分之一美分。提示词缓存和工具懒加载能弥补相当一部分差距，但并非全部。

## 12.2 延迟

每次查询 5–10 次工具调用要花上几秒，而不是几毫秒。对交互式编码来说这没问题；对面向用户的亚秒级聊天则不行。SWE-grep 和 Context-1 的存在，正是为了把这股延迟压下去。

## 12.3 超大规模语料

在一个一千万文件的单体仓库上跑 grep 并不是免费的。ripgrep 和并行遍历会有所帮助，Explore 子智能体模式让你得以扇出，但到了 PB 级规模，预计算的索引仍然更胜一筹。混合方案是：在一个已建索引的大语料中，由智能体自行选出一小块切片，在其中使用智能体式检索。

## 12.4 真正需要语义的问题

「这个代码库对重试策略是怎么说的？」对 grep 来说比对手嵌入更难，答案可能分散在多个从未出现「retry」这个词的文件里（想想 backoff、requeue、circuit_breaker）。智能体即检索器的应对方式是发出多个查询再做综合。Probe 和 AST 感知的工具则通过理解结构来回答这类问题。混合方案（Cursor）则保留一层轻量的语义层来处理同义词。

## 12.5 紧密依赖的任务

Anthropic 自己的提醒：多智能体研究有助于广度优先的问题，却损害像编码这样深度串行的任务[4]。工作的形状很重要。

## 12.6 确定性与缓存

向量查表是确定性的，而且缓存起来很便宜；智能体循环则不然。随着评测脚手架的追赶，生产团队正在向RAGAS、BenchmarkQED和SWE-bench Verified收敛，但评测、回归测试和 SLA 管控，对静态检索器来说都要容易得多。

## 13. 各架构对比

向量 RAG、智能体式 RAG、智能体即检索器、混合式（Cursor 式）与结构化（Cline/Probe）——逐项对比：

- 最适用场景。 向量 RAG：文本上的稳定 FAQ。智能体式 RAG：多跳问答。智能体即检索器：代码、持续演进的语料、需要精确匹配的查询。混合式：查询类型混杂的大型代码库。结构化：精确的、结构感知的代码查询。
- 有预建索引吗？ 向量：有（向量）。智能体式 RAG：有。智能体即检索器：没有。混合式：有一个小的。结构化：没有（按需解析 AST）。
- 时效性。 向量：重新嵌入前都是陈旧的。智能体式 RAG：同样。智能体即检索器：实时。混合式：介于两者之间。结构化：实时。
- 安全面。 向量：索引存放在某处。智能体式 RAG：同样。智能体即检索器：只有文件系统 ACL。混合式：面更小。结构化：只有文件系统 ACL。
- 单次查询成本。 向量：约 0.001 美元。智能体式 RAG：0.02–0.10 美元。智能体即检索器：0.01–0.05 美元。混合式：居中。结构化：低（一次结构化调用替代多次 grep 调用）。
- 延迟。 向量：约 100ms。智能体式 RAG：2–10 秒。智能体即检索器：1–10 秒。混合式：1–5 秒。结构化：100ms–1 秒。
- 代码场景准确率（SWE-bench 类）。 向量：1.96% 基线。智能体式 RAG：约 12–30%。智能体即检索器：50–80%+。混合式：相当或更高。结构化：高（返回完整单元）。
- 对漂移的鲁棒性。 向量：差。智能体式 RAG：差。智能体即检索器：优秀。混合式：良好。结构化：优秀。
- 同义语义处理。 向量：好。智能体式 RAG：好。智能体即检索器：弱（可由迭代部分弥补）。混合式：好。结构化：弱，除非智能体进行推理。
- 规模上限。 向量：数十亿篇文档。智能体式 RAG：同样。智能体即检索器：数百万文件可从容应对。混合式：两者兼得。结构化：数十万文件。
- 可训练吗？ 向量：只能训练嵌入模型。智能体式 RAG：训练智能体（Self-RAG、A-RAG）。智能体即检索器：可以（Search-R1、CoSearch）。混合式：可以。结构化：是查询 DSL，不是学出来的。

## 14. 该选哪个（2026 年的决策框架）

2026 年，生产团队实际在上线什么：

- 私有仓库上的代码 → 智能体即检索器（纯方案或混合方案）。Claude Code、Devin、Cursor 都已收敛到这里。
- 大型企业单体仓库、跨服务查询 → 混合式（Cursor、Sourcegraph Amp）或结构化（Probe）。
- 持续演进的语料（日志、看板、CRM、工单系统） → 通过 MCP 服务器接入的智能体即检索器。新鲜度优先于峰值召回率。
- 稳定的事实性知识库（产品文档、FAQ、术语表） → 带重排序器的向量 RAG。别过度设计。
- 冗长且版式复杂的 PDF（财务披露、学术论文、合同） → ColPali / ColQwen2（视觉检索）或配合 `pdfgrep` 的智能体即检索器，两者都可行。
- 全局性的「跨语料主题」问题 → LazyGraphRAG。当没有任何单条查询能浮出答案时，智能体即检索器会力不从心。
- 多跳推理 + 动态检索 → Search-R1 式的强化学习检索策略，或智能体式 RAG 框架。
- 对延迟敏感的聊天 → 专用检索模型（SWE-grep、Context-1），或带向量兜底的混合方案。
- 广度优先的研究 → 多智能体 + 智能体式检索。90.2% 的提升，15 倍 token。算一笔账：当任务价值大于 token 成本时，多智能体胜出。
- 紧密串行的任务（端到端实现单个功能） → 单智能体 + 强上下文工程。别为多智能体付开销。
- 严格的数据驻留 / 合规环境 → 智能体即检索器在架构上更容易过审：没有外部索引，没有嵌入向量离开宿主。

## 15. 前路：这一模式将走向何方

2026 年余下时间直至 2027 年，值得关注的动向：

- 强化学习训练的检索成为标配。 Search-R1 将显得像第一代。预期 2026 年每一个前沿推理模型都会自带原生的、经过强化学习训练的检索/工具调用能力。
- 专用检索模型大量涌现。 SWE-grep、Context-1，以及未来 12 个月内的若干款。一个 1–3B 参数的「检索 LLM」品类正在形成。
- MCP 无处不在。 到 2026 年底，「用 MCP 暴露你的数据」将成为比「构建一个向量索引」更常见的架构决策。
- 结构化检索与智能体式检索合流。 Probe 式的 AST 工具成为一等 MCP 服务器；智能体直接调用它们，而不再自己串联 grep + read。
- 混合式成为默认。 「纯智能体式」对「纯向量式」的辩论输给了「小向量层 + 一大堆工具」，也就是 Cursor 的路线。混合式的表达力严格更强。
- 用智能体即检索器来检索智能体自己的记忆。 Letta、MemGPT 和 Mem0 已经把记忆当作检索目标。有了 MCP，智能体的历史又变成了一台 MCP 服务器。
- 更好的缓存。 提示词缓存已经弥合了 token 成本差距中的很大一块。预期跨智能体轮次的 KV 缓存复用会进一步压低成本。
- 评测迎头赶上。 RAGAS、BenchmarkQED、GraphRAG-Bench、SWE-bench Verified。2026 年将是团队不再争论哪种检索风格「更好」、转而在自己的数据上做度量的那一年。

## 16. 结论

三年来，RAG 领域占主导地位的假设是：检索是位于 LLM上游的一个系统——分块、嵌入、top-k、提示词。「智能体即检索器」模式，以及它被正式化为即时上下文加载，把这一点倒了过来：检索是 LLM本身的一种行为，通过工具调用表达出来。由智能体决定要找什么、何时再找、何时停下，以及如何组合它找到的东西。那个「检索器」，就是最契合当下情境的那个 shell 命令、MCP 服务器、AST 查询，或者强化学习训练出来的检索策略。

证据并不是空谈。Claude Code 把它上线了，并且眼看着它超越了 RAG。Anthropic 自己的多智能体研究系统用同一模式取得了相对单个 Opus 4 高 90.2% 的提升。Cursor 的回应是去把造出它的人挖过来。Amazon 测得在零向量数据库的前提下达到 RAG 忠实度的 94.5%。Search-R1 用强化学习训练策略，相对 RAG 高出 24%。Windsurf 和 Chroma 训练了专用检索模型。这一模式如今已被复制、被基准测试、被产品化、被 MCP 标准化，也被端到端训练。

这并不意味着向量检索死了，它只意味着向量检索不再是默认选项。在 2026 年，默认做法是：给智能体配好工具，仔细设计它们，让它即时检索。在负载确实需要时才加入嵌入向量——需要语义泛化、极大规模且稳定的语料、亚秒级聊天。否则就跳过它们。

最先消化掉这一转变的团队，将会拥有更精简的技术栈、更干净的部署和迭代更快的产品。没有消化掉的团队，则会把 2026 年花在为那些本不需要向量索引的问题做维护上。

## 参考文献与延伸阅读

1. Latent Space 播客，Claude Code: Anthropic's Agent in Your Terminal（Boris Cherny 与 Cat Wu 访谈，2025 年 5 月）。
2. Anthropic，Effective context engineering for AI agents，定义了即时上下文加载与工具设计原则。
3. Anthropic / Claude，Building Agents with the Claude Agent SDK，官方「先从智能体式检索开始」的指南。
4. Anthropic，How we built our multi-agent research system，90.2% 提升、15 倍 token、并行子智能体架构。
5. Subramanian 等，Keyword Search Is All You Need: Achieving RAG-Level Performance Without Vector Databases Using Agentic Tool Use，arXiv:2602.23368（AAAI 2026）；Amazon Science 页面。
6. Jin 等，Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning，arXiv:2503.09516。
7. Tigerdata，Why Cursor Is About to Ditch Vector Search (and You Should Too)，2025 年 7 月 Cherny/Wu 加入事件的背景。
8. Windsurf，Windsurf 2.0: Agent Command Center and Devin in Windsurf；Vibecoding，Windsurf Review (2026): SWE-1.5, Codemaps, Cascade，SWE-grep 规格。
9. MarkTechPost，Chroma Releases Context-1: A 20B Agentic Search Model（2026 年 3 月）。
10. SWE-bench，SWE-bench 最初结果，RAG 基线 1.96%，SWE-agent 12.47%。
11. Morph LLM，Context Engineering: Why More Tokens Makes Agents Worse，Claude Code 工具懒加载（约减少 95% 上下文）。
12. Vadim 的博客，Claude Code Doesn't Index Your Codebase. Here's What It Does Instead。
13. AI Free API，Claude Code Tool Search Explained: Glob, Grep, Read & More (2026)，v2.1.117 转向 ugrep + bfs。
14. Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems，arXiv:2604.14228，54 个内置工具、五层压缩管线、1.6%/98.4% 代码占比。
15. CoSearch，CoSearch: Joint Training of Reasoning and Document Ranking via Reinforcement Learning for Agentic Search；Agentic-RAG-R1。
16. Cursor 文档，Semantic & Agentic Search。
17. Sourcegraph，Amp（原 Cody），构建在 Sourcegraph 代码图谱之上的智能体编码。
18. Cline，How code retrieval is implemented in Cline (three-tier: ripgrep + fzf + tree-sitter)。
19. Probe Labs，Probe: AI-friendly semantic code search engine，AST 感知的结构化检索。
20. Model Context Protocol，Architecture overview，MCP 官方规范。
21. Milvus，Why I'm Against Claude Code's Grep-Only Retrieval，反方观点。
22. Agentic Patterns，Agentic Search Over Vector Embeddings，模式目录条目。
23. MindStudio，Why Cursor, Claude Code, and Devin Use grep, Not Vectors。
24. Lushbinary，RAG Production Guide 2026，单次查询成本数据。
25. Shuttle，Launching an Army of Haiku 4.5 Agents，Haiku 4.5 成本比。

来源：https://medium.com/@buzzgrewal/ai-agents-dont-need-vector-search-anymore-inside-the-agentic-search-stack-replacing-rag-in-2026-58efcabe4f6f
