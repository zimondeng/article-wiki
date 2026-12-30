# 配图记录：企业级 AI 智能中台全景拆解

- 作者：老Z · 后端与AI工程（@zcswl7961）
- 原帖：https://x.com/zcswl7961/status/2137800030161666394
- 发布时间：2026-12-29 14:37（北京时间）

以下按原帖顺序转写全部 8 张图，均为 864×1152 的原图。流程图改写为文字列出的连接关系。部分流程图小字和代码注释字形变形，无法可靠辨认的地方用［］标出；方括号内的「疑似」只是根据上下文的推测。图中能辨认但拼写异常的工具名按原样保留。

---

## 图 1

![图 1](images/01.jpg)

来源：https://pbs.twimg.com/media/Harrp6pXIAAFrcd.jpg?name=orig

页眉：AGENT ARCHITECTURE REVIEW · Page 1

### 企业级 AI 智能中台全景拆解

LangGraph / Milvus / MCP / AgentScope / A2A / Ontology 生产级落地与避坑

老Z · 后端与AI工程 @zcswl7961

**核心公式：生产中台 = Python 语义编排 + Java 事务边界 + 网关守卫底座**

分层流程（自上而下）：

- 入口层 · LLM 守卫 + Ontology 三级实体链接（p. 7）
- → 编排层 · LangGraph 9 节点状态机 + grade 拒答（p. 2）
- → 协作层 · AgentScope 团队增强 / A2A 任务树降级（p. 5–6）
- → 检索层 · Milvus 向量 + ES BM25 双路召回隔离（p. 3）
- → 执行层 · MCP 8 读 + 3 预览 + Redis confirm 令牌（p. 4）
- → 事务底座 · Java 业务中台（整数分核算 + 全量审计）

**1. 为什么要写这组图**

Demo 两天跑通，进生产就翻车。真正的差距不在调包或 Prompt，而在权限隔离、显式拒答、两段式确认与局部降级这 6 道工程边界。

**2. 这 8 张图怎么看**

第 2–7 页逐层拆解核心设计、边界与踩坑，第 8 页汇总上线前自查表。建议先收藏，架构评审或面试直接对着核对。

**全篇 6 大核心模块**

- LangGraph · 9 节点状态机
- Milvus · 双路召回隔离
- MCP · 8 读 + 3 预览
- AgentScope · 团队增强
- A2A · 任务树单维降级
- Ontology · 三级实体链接

**全篇 4 条铁律：宁可拒答不胡说 · 宁可追问不乱猜 · AI 只读不写 · 确认握在人手**

> 转写注：上图原文写「这 6 道工程边界」，但句中只列出了四项；第 8 页实际内容是工程底座与全景架构，不是独立的上线前自查表。

页脚：p. 1 · @zcswl7961

---

## 图 2

![图 2](images/02.jpg)

来源：https://pbs.twimg.com/media/Harrr7UXcAAzQmL.jpg?name=orig

页眉：AGENT ARCHITECTURE REVIEW · Page 2

### 一、LangGraph：把「检索判定→生成」做成可回滚的状态机

用「节点+条件」把不可控的生成，变成每一步都可判定的可信状态机

老Z · 后端与AI工程 @zcswl7961

LangGraph 绝非仅仅把 prompt 串成链。它的真正价值在于：用「节点+条件」构建可判定的状态机，让原本不可控的大模型生成过程每一步都有法可依，将「拒答」显式设计为系统出口而非异常。

**核心公式 / 判定流：问答工作流 = 9 节点状态机**

- START → 1. load_memory → 2. retrieve（双路［字形变形，疑似「召回」］）→ 3. grade（裁判节点，其中「裁判」字形变形）
- 3. grade -- If sufficient → 4. generate（直接生成）→ 9. save_memory（［首字变形，疑似「落」］记忆）→ END
- 3. grade -- If insufficient → 5. intent_route（意图分流）
- 5. intent_route → 6. mcp_tool_call（工具调用）→ 7. combine_generate（融合生成）→ END
- 5. intent_route → 8. refuse（［中文字形变形，末两字似为「拒答」］）→ END
- 指向 3. grade 分支的标注：route_after_grade
- 指向 5. intent_route 分支的标注：route_after_intent

裁判逻辑就一行:

```python
return 'generate' if state.get('sufficient')
else 'intent_route'
```

**1. 为什么要把「拒答」做成显式节点？**

企业知识库最怕的不是答不出，而是拿着过期的材料胡说。宁可直接拒答，也不能让模型瞎编。LangGraph 让拒绝路径显式成为图的终止路径，摆脱对 Prompt 妥协的玄学控制。

**2. 状态机建图核心源码级解析**

```python
# workflow.py (节选)
g = StateGraph(QAState)
g.add_node("load_memory", load_memory)
g.add_node("retrieve", retrieve)
g.add_node("grade", grade)
g.add_node("generate", generate)
g.add_node("intent_route", intent_route)
g.add_node("mcp_tool_call", mcp_tool_call)
g.add_node("combine_generate", combine_generate)
g.add_node("refuse", refuse)
g.add_node("save_memory", save_memory)
g.add_conditional_edges("grade", route_after_grade, {
    "generate": "generate", "intent_route": "intent_route"
})
```

**架构铁律**：必须显式定义拒答分支。生产中锁定 1.x 大版本，避开 0.x 混乱的 import 路径，防止环境比代码先崩。

页脚：p. 2 · @zcswl7961

---

## 图 3

![图 3](images/03.jpg)

来源：https://pbs.twimg.com/media/HarrtTfWcAAoo-9.jpg?name=orig

页眉：AGENT ARCHITECTURE REVIEW · Page 3

### 二、Milvus：向量召回怎么和 BM25 双路融合

多租户隔离 + HNSW 索引 + RRF 并行召回与重排融合实践

老Z · 后端与AI工程 @zcswl7961

Milvus 解决企业知识库单靠向量召回容易漏掉精确关键词（产品型号、订单号、SKU等）的痛点。通过「向量召回 + BM25 文本检索」双路并行召回，并用 RRF 倒数排名融合精排，实现兼顾语义与精确性的工业级召回。

**核心流程 / 双路召回与 RRF 融合机制**

- User Query → Parallel Dispatch（asyncio.gather）
- Parallel Dispatch → Milvus Store（vector_search）：HNSW、M=16、efConstruction=200、COSINE metric、tenant_id partition key
- Parallel Dispatch → ES Store（BM25 keyword search）
- 两路分发处标注：tenant_id 强制分区键隔离
- Milvus Store -- vec_hits → RRF Rank Fusion（RRF_K=60）
- ES Store -- bm_hits → RRF Rank Fusion（RRF_K=60）
- RRF 标注：不比分数，比双榜单排名
- Score(chunk) = 1 / (60 + rank_vec) + 1 / (60 + rank_bm)
- RRF Rank Fusion → Reranker（Deep rerank pool）→ Top-K Chunks for Prompt

**1. 租户隔离与 HNSW 索引参数决策**

多租户隔离绝不能靠召回后过滤，必须把 `tenant_id == {tid} and kb_id == {kb_id}` 绑定为分区键与过滤条件，从根源杜绝越权数据泄漏。HNSW 参数取 M=16、efConstruction=200，平衡召回精度与建索引成本。

**2. 双路召回与 RRF 核心源码**

```python
# retriever.py 双路召回 + RRF (节［字形变形，疑似「选」］)
_RRF_K = 60
async def hybrid_retrieve(query, tid, kb_id):
    vec_hits, bm_hits = await asyncio.gather(
        milvus_store.search(query, tid, kb_id),
        es_store.search(query, tid, kb_id)
    )
    fused = rrf_fuse(vec_hits, bm_hits, k=_RRF_K)
    # 按 chunk_id 累加分值 1 / (60 + rank)
    rr = await rerank(query, fused)
    return rr
```

**生产踩坑**：Milvus 写向量存在一致性可见窗口，必须采用异步导入链路：前端上传即返回，后台解析分块向量化写入完毕、回写 DONE 状态后方可检索，杜绝脏数据。

页脚：p. 3 · @zcswl7961

---

## 图 4

![图 4](images/04.jpg)

来源：https://pbs.twimg.com/media/Harru4KXsAAIAE6.jpg?name=orig

页眉：AGENT ARCHITECTURE REVIEW · Page 4

### 三、MCP：把工具调用关进「只读+预览」的笼子

拒绝大模型直接执行写动作，两段式令牌与原子消费安全闭环

老Z · 后端与AI工程 @zcswl7961

MCP 协议层在企业落地最危险的一句话就是「帮我下单」。真正的生产级架构根本不应该给 LLM 暴露任何写动作/扣款执行态工具。模型只负责只读查询与预览算账，最终下单与付款权限永远留在用户点确认的那一下。

**核心机制 / 两段式安全闭环：AI 预览算账 → 人工确认扣款**

- User Prompt（帮我下单）→ LLM -- Tool Call → MCP Tool List（仅 11 个安全工具）
- 8个读工具：
  - `searchProducts`
  - `getPrdcrDetail`（原文如此）
  - `listOrders`
  - `getAccountBalanc`（原文如此）
  - `getPriceBreakdown`
  - `getOrderDetalall`（末尾字符难以区分 l/I，原文如此记录）
  - `getBundleSuggestions`
  - `getUserProfileHint`
- 3个预览工具：
  - `previewCreateOrder`
  - `previewCancelOrder`
  - `previewCompleteOrder`
- 禁止标记：create, cancel, pay, confirm（0个执行态工具）
- MCP Tool List -- Output → 生成预览卡片（金额快照 + 一次性 Token）→ 用户手动点击（前端 HTTP API）→ Confirm TokenStore（Redis Lua 原子消费）-- Consume & DEL Token → DB 订单［字形变形，疑似「落库」］/ 扣款执行
- 旁注：架构铁律：协议层绝无执行态工具

**1. 为什么坚决剔除执行态工具？**

只要给模型暴露了 create / pay / cancel 接口，大模型就可能被 Prompt 注入诱导、误判导致真金白银流失。AI 只能查、能算、能预览生成快照，碰钱碰单的最后一米，必须由用户通过独立通道原子消费。

**2. 一次性令牌 Lua 原子消费核心源码**

```java
// ConfirmTokenStore.java (节选)
private static final String CONSUME_LUA =
    "local v = redis.call('GET', KEYS[1]) " +
    "if not v then return nil end " +
    "redis.call('DEL', KEYS[1]) " +
    "return v";
// Redis 保证 Token 仅能消费一次
// 金额全链路按「分」整数存储，禁用浮点数
```

**架构铁律**：工具列表仅允许 preview* 前缀工具，绝无 create/pay/confirm。金额一律按分存储，防 0.1+0.2 浮点精度坑。

> 转写注：页尾写「仅允许 preview* 前缀工具」，但上方工具列表还包含 8 个不以 preview 开头的读工具。

页脚：p. 4 · @zcswl7961

---

## 图 5

![图 5](images/05.jpg)

来源：https://pbs.twimg.com/media/HarrwWBXwAA0QvM.jpg?name=orig

页眉：AGENT ARCHITECTURE REVIEW · Page 5

### 四、AgentScope：协作是增强，不是主链路

多角色协作只接复杂模糊任务，故障必须无感降级回落稳定性快路径

老Z · 后端与AI工程 @zcswl7961

AgentScope 绝不能被滥用为「万物皆团队」。简单问答走多角色协作只会导致响应慢、开销高、高故障率。本中台架构中，多 Agent 协作仅用于复杂选品与合规审计等特定场景，一旦发生异常，立刻无感降级回落至确定性主路径。

**协作团队架构 / 导购协作团队与双通道降级**

- User Request → Intent Route
- Normal/Simple Query → 确定性快速路径（Direct Fast Path）→ Rapid Output
- Complex/Fuzzy Request → AgentScope TeamPipeline → Supervisor Agent（主管［字形变形，疑似「拆解」］/分发）
- Supervisor Agent 分发到三个 Agent：
  - Product Agent：实时在售选品
  - Compare Agent：价格/参数对比
  - Compliance Agent：合规话术审查（「话术」两字字形略有变形），is_read_only=True
- 三个 Agent → Team Consensus → Final Output
- Exception/Timeout → Fallback：自动降级回落确定性快速路径（No crash, user transparent）→ Team Consensus
- 指向 Team Consensus 的标注：reset_members=True 状态清零
- 旁注：协作是插件，快路径是底座

**1. 协作机制的两项硬核设计**

1. 成员重置（reset_members=True）：每次任务强制清零成员状态，防止历史对话串扰上下文；
2. 延迟加载（Lazy Import）：仅在进入团队路径时动态加载 AgentScope，避免主服务启动被拖慢。

**2. 团队构建与降级回落源码**

```python
# shop/team.py 团队［字形变形，疑似「构建与失败降级」］ (节选)
supervisor = Agent(name=SUPERVISOR, system_prompt="［字形变形，疑似「导购主管」］...")
members = [
    TeamMember(agent=product_agent, description="［字形变形，疑似「选品」］"),
    TeamMember(agent=compare_agent, description="［字形变形］"),
    TeamMember(agent=compliance_agent, description="［字形变形，疑似「合规」］")
]
pipeline = TeamPipeline(leader=supervisor, members=members,
                        reset_members=True)

try:
    res = await pipeline.run(question, ctx)
except Exception as exc:
    log.warning("［字形变形，疑似「团队构建失败，回落快路径」］：%s", exc)
    res = await fast_path(question, ctx)
```

**架构铁律**：团队崩溃、超时或无 key，一律在 100ms 内降级回落确定性快路径。所有协作工具显式绑定 Permission Decision，默认拒绝。

页脚：p. 5 · @zcswl7961

---

## 图 6

![图 6](images/06.jpg)

来源：https://pbs.twimg.com/media/HarrxoMXgAAOIf_.jpg?name=orig

页眉：AGENT ARCHITECTURE REVIEW · Page 6

### 五、A2A：跨 Agent 协作的任务树与「单维降级」

多服务协同的任务状态机、并行派发与独立异常降级机制

老Z · 后端与AI工程 @zcswl7961

A2A（Agent to Agent）解决跨服务协同中「谁负责、失败怎么回落」的核心痛点。当一个售后诉求同时涉及商品、物流、预约、知识库等多个异构 Agent 服务时，采用任务状态树、异步并发派发加「单维降级」设计，一个维度挂了不拖垮整单。

**核心机制 / A2A 任务树状态机与单维降级**

- User Complex Request（售后［中间一字变形，疑似「退换」］+物流追问+补偿查询）→ A2A Dispatcher
- A2A Dispatcher → Master Task（Task Tree nodes）
- All run via async Semaphore（asyncio.gather(..., return_exceptions=True)）
- Subtask 1 → 商品查询 Agent -- SUCCESS → Result
- Subtask 2 → 物流追［第二字变形，疑似「踪」］ Agent -- FAILED → degraded_artifact（单维降级）
- Subtask 3 → 预约服务 Agent -- SUCCESS → Result
- Subtask 4 → 知识库 SOP Agent -- SUCCESS → Result
- 旁注：return_exceptions=True，保证局部异常不崩溃
- 指向失败分支的旁注：失败维度退回 degraded_artifact

Subtask State Machine：submitted → working → input-required → completed / failed / canceled

**1. 状态树与单维降级设计意图**

异构 Agent 分布在不同微服务中，不能采用全有全无的［字形变形，疑似「强」］事务。采用任务状态机管理生命周期，失败维度产出降级［字形变形］件（degraded_artifact），让未失败维度正常交付，整体可降级、可追踪、可审计。

**2. 并行派发与异常降级核心源码**

```python
# dispatcher.py 并行派发 + ［字形变形，疑似「单维降级」］ (节选)
sem = asyncio.Semaphore(max(1, settings.A2A_MAX_SUBTASKS))
async def guarded(sub):
    async with sem:
        return await _dispatch_one(sub, ...)

results = await asyncio.gather(
    *(guarded(s) for s in subtasks),
    return_exceptions=True
)
for sub, res in zip(subtasks, results):
    if isinstance(res, Exception):
        out[sub["key"]] = degraded_artifact(sub) # ［字形变形，疑似「单维降级」］
    else:
        out[sub["key"]] = res
```

**生产踩坑**：Agent 注册发现做冷热双写（Redis 热态心跳 + MySQL 冷态持久），心跳倒序保活，任务树状态留痕全量入审计日志。

页脚：p. 6 · @zcswl7961

---

## 图 7

![图 7](images/07.jpg)

来源：https://pbs.twimg.com/media/HarrzBiWgAInSRn.jpg?name=orig

页眉：AGENT ARCHITECTURE REVIEW · Page 7

### 六、Ontology：三级实体链接，把「别名」收敛到「同一实体」

解决商品、属性五花八门叫法，基于三级降级机制与 OWL 语义对齐

老Z · 后端与AI工程 @zcswl7961

Ontology 语义层解决企业应用中「用户叫法五花八门、底层实体千差万别」的对齐难题。例如用户问「台式净饮机」，底层实物是「大通量净水器 Plus」。通过 L1 别名精确、L2 向量近邻、L3 LLM 兜底三级链接，宁可追问，绝不乱猜。

**核心机制 / 三级实体链接与语义对齐流程**

- User input term “台式净饮机” → Normalized Input → 分为 L1、L2、L3 三路绘制的分支
- L1 别名精确匹配（Exact Match）→ Hits?
  - Hits? → Unique Entity ID → Done (Confidence 1.0)
  - 另一分支：(No hits) →
- L2 向量近邻（Vector Search）→ Score >= threshold & Top1-Top2 Gap >= margin?
  - Yes → Unique Entity ID → Done
  - No → Top 3 Candidates → 触发人工/［字形变形，疑似「强制反问」］（［字形变形，疑似「多实体澄清，不默认挑」］第一个）
  - No → (Fallback) →
- L3 LLM 兜底 / 追问 →（［前缀字符不清，疑似「不接 LLM 默认入库，防幻觉」］）

**Standard alignment: W3C OWL 2 EL**

- owl:Class
- owl:ObjectProperty
- owl:NamedIndividual
- SHACL constraints

**Triples Auditing:**

- REVOKED + MANUAL
  Logic for ［看不清，形似 Aunussble,］
  entry ［看不清］
- Not direct in-place UPDATE

**1. 实体对齐的三级链接机制**

1. L1 别名精确：命中即 confidence=1.0，最长匹配优先；
2. L2 向量近邻：score 达标且 top1-top2 差距大于门槛判定 unique，否则多候选强制向用户追问；
3. L3 LLM 兜底：默认不用于直接入库，防胡乱归一实体。

**2. 三级链接编排核心源码**

```python
# linker.py 三级链接编排 (节选)
async def link_entity(text, tid, classes, level=3, budget=10):
    hits = await _l1(norm, tid, classes, budget) # L1 ［字形变形，疑似「别名」］
    if hits: return hits
    if level < 2: return []

    hits = await _l2(text, tid, classes, budget) # L2 ［后两字变形，疑似「向量近邻」］
    if hits: return hits
    if level < 3: return []

    return await _l3(text, tid, classes) # L3 LLM ［字形变形，疑似「兜底」］
```

**架构铁律**：语义层宁可慢、不可错。多候选时绝不瞎猜，强制反问澄清；三元组变更留痕 REVOKED + MANUAL，禁止直接原地覆写。

页脚：p. 7 · @zcswl7961

---

## 图 8

![图 8](images/08.jpg)

来源：https://pbs.twimg.com/media/Harr0MGWIAE7EsE.jpg?name=orig

页眉：AGENT ARCHITECTURE REVIEW · Page 8

### 七、工程底座与全景架构：六大技术栈落地的横切基石

LLM 守卫、两段式写操作、统一网关与企业级 AI 智能中台全景图

老Z · 后端与AI工程 @zcswl7961

Engineering Foundation 是将六个独立技术栈粘合成一个高可用、高安全性企业级系统的物理底座。网关统一鉴权与 SSE 透传打通前端，Python 侧扛对话与检索编排，Java 侧扛事务与单据边界，LLM 守卫阻断系统雪崩。

**中台全景架构图 / 企业级 AI 智能中台全景拆解**

[ 网关：鉴权 · 路由改写 · 限流 · SSE 透传 ]

- **Python 智能体中台**
  - LangGraph 编排（问答流程=状态机）
  - Milvus 向量召回（向量+BM25双路）
  - AgentScope 协作（多角色［后两字变形，疑似「增强」］）
  - A2A 任务协作（任务树+单维降级）
  - Ontology 语义层（实体链接与OWL对齐）
  - LLM 守卫（熔断降级/重试）
- Python 智能体中台 ↔ Java 业务中台：MCP、JWT
- **Java 业务中台**
  - 事务 / 单据边界
  - 8 读 + 3 预览工具（无执行态工具）
  - 两段式 confirm 令牌（Redis Lua 消费）
  - 金额按分 / 全程审计
- 底层：
  - Milvus+ES（向量+BM25）
  - Redis（令牌/热态）
  - MySQL/Nacos/RocketMQ（业务/治理/注册发现）

**1. 三个核心横切能力**

1. LLM 守卫：仅限流/5xx 重试，连续失败熔断降级，防大模型抽风打垮系统；
2. 两段式写操作：preview 算账出卡 → confirm 原子扣款，闭环安全；
3. 网关SSE透传：统一路由与SSE流式逐字透传，跨语言解耦。

**2. LLM 守卫与熔断核心源码**

```python
# llm_guard.py 熔断与降级 (节选)
if await _get_breaker().is_open():
    return None  # 熔断打开，直接降级拒答
try:
    resp = await client.ainvoke(msgs, **kwargs)
    await _get_breaker().record_success()
    return resp
except BaseException as exc:
    await _get_breaker().record_failure()
    raise exc
```

**收尾总结**：一句话说透这套架构：Python 侧扛对话与检索编排，Java 侧扛事务与单据边界，网关统一鉴权与 SSE 透传。宁可拒答，绝不瞎编；碰钱碰单，人点确认！

页脚：p. 8 · @zcswl7961

---

