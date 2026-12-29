# poteto 调教 Agent 的 43 个高频词、“许愿式编程”和 pstack 心法

- 作者：shane wei（@szw666888）
- 原帖：https://x.com/szw666888/status/2137357470221943044
- 发布时间：Mon Dec 28 01:18:25 +0000 2026
- 来源：用户收藏
- 图片：0 张（未保存图片文字）
- 视频：无

## 帖子正文

完了！！土豆姐（@poteto）也逃不过被“蒸馏”的命运😭。

整理出了她调教 AI Agent 的 43 个高频词、以及出圈的“许愿式编程”原话，还有 pstack 插件的核心心法全整理齐了。

看这一篇就够，全是硬货。

1. 工程、验证与催命黑话

shift left（发现错误立刻把检查前移）
empirical（必须实证验证，不能嘴上说 it works）
empirically prove / boot and verify（实证跑通并启动验证）
restate in your own words（让 Agent 先用自己的话复述目标和问题）
implicit invariants（隐式不变量）
implicit state machines（隐式状态机）
lint rule（Lint 规则）
deterministic checks（确定性检查）
formal verification（形式化验证）
property based testing（基于属性的测试）
fuzzing（模糊测试）
gardening（定期整理代码库，让它对 Agent 更友好、更省 Token）
swarm it（集群并发上）
megacook（猛猛出活）
effort max（算力拉满）
make no mistakes（零失误）
maximum entropy（最大熵）

2. “许愿式编程”：

她原话叫 your prompts should feel a little delusional（你的提示词应该带点妄想感），直接给模型甩极端目标：

make this 100x faster（把这玩意提速 100 倍）

delete half the codebase without breaking anything（删掉一半代码库，还不准搞坏任何功能）

turn every bug we've ever fixed into a property test（把我们修过的每个 Bug 都变成属性测试）

find all implicit invariants, formally prove them or find counterexamples（找出所有隐式不变量，要么形式化证明，要么找出反例）

只要你品味够好，甚至可以直接提结果要求，让模型自己想办法搞定：

make it really fast（把它搞得非常快）

this shit keeps breaking（这破玩意老是崩）

needs to support 1,000 concurrent players（必须扛住 1000 个玩家并发）

3. 3A 游戏设计与数值策划黑话（专门用来“吼” Agent 拉满细节质感）

favor the shooter（优先判定开枪者）
bullet magnetism（子弹吸附）
hit confirmation（命中反馈）
sound occlusion（声音遮挡）
audio prioritization（音频优先级）
silhouette readability（剪影可读性）
air strafing（空中加速）
momentum preservation（动量保持）
input buffering（输入缓冲）
the 40 second rule（40秒法则）
visual weenies（视觉锚点）
sightlines（视线引导）
weight transfer（重心转移）
drift forgiveness（漂移容错）
active ragdolls（动态布娃娃）
systemic interactions（系统性交互）
diegetic ui（沉浸式 UI）
audio ducking（音频闪避）
loot gradient（掉落梯度）
variable ratio rewards（变比率奖励）
pity timer（保底机制）
economy sink（经济回收池）
encumbrance（负重系统）
rubber banding（橡皮筋追赶机制）
oneshot protection（防秒杀保护）
ai director（AI 导演系统）
invisible tutorial（无形新手引导）

4. pstack 插件与核心心法

很多人光看前面那堆许愿词，以为对着 AI 喊两句“提速 100 倍”就能出奇迹，这其实完全搞反了。

土豆姐在她的 7 层工程清单里讲得很明白，提示词和文字规则排在最底层。前面那些实证验证，还有类型、测试、形式化证明这些确定性约束，才是能把“许愿”兜住的真东西。

她开源的 pstack 插件（GitHub: cursor/plugins/pstack），核心入口是 /poteto-mode，搭配 /reframe、/sharpen、/correct、/no-comments、/create-verification-skill 这些常用 Skill，用下来最核心的思路就四点：

- 先把验证能力搭起来，给 Agent 装上手和眼，再去放大它的自主权。

- 干活前先让它 restate in your own words 对齐理解。能写成 lint、单测和形式化检查的，尽量别只写在 AGENTS.md 里靠文字约束。

- 平时用 /correct 把反复踩的坑沉淀成仓库级的硬约束，再挂个像 samwise 这样的园丁 bot 定期清理代码库。

- 她管 pstack 叫“正在消失的插件（disappearing plugin）”，终极目标是等模型自己学会这些工程习惯后，插件越变越小，最后彻底不需要了。

建议先收藏，回头调教 Agent 卡壳了翻出来对着抄，肯定用得上。

## 引用的帖子

- 作者：Vineer（@vineerpasam）
- 链接：https://x.com/vineerpasam/status/2137157569718468858

i've collected all the words @poteto (Lauren Tan) uses with her ai agents

shift left
empirical
restate in your own words
implicit invariants
implicit state machines
lint rule
deterministic checks
formal verification
property based testing
fuzzing
gardening
swarm it
maximum entropy
effort max
megacook
make no mistakes
favor the shooter
bullet magnetism
hit confirmation
sound occlusion
audio prioritization
silhouette readability
air strafing
momentum preservation
input buffering
the 40 second rule
visual weenies
sightlines
weight transfer
drift forgiveness
active ragdolls
systemic interactions
diegetic ui
audio ducking
loot gradient
variable ratio rewards
pity timer
economy sink
encumbrance
rubber banding
oneshot protection
ai director
invisible tutorial
