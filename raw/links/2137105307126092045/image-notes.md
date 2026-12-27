# 配图记录

没有视频。长文有封面和 10 张插图。下面只记录图上能看到的内容。

- [cover.jpg](images/cover.jpg)：封面。文字为「通向 Agent Swarm」「我们为什么这样设计 LayerFS」「Agent 协作，需要更少的沟通、更多的 Context 和更好的 VCS」。
- [swarm-questions.jpg](images/swarm-questions.jpg)：标题「成千上万个 Agent，来自不同的机器，做同一个任务」。机器 1 到机器 N 围着中间的问题「同一个项目怎么一起改？」。四周问题是：「接口变了，谁通知我？」「又要装一遍依赖？」「这一行是谁改的？」「能从第 36 步接着试吗？」
- [six-requirements.jpg](images/six-requirements.jpg)：标题「Agent Swarm 需要什么样的文件管理系统」。六格：1 工具调用是基本单位，每一次写入都是一个 Commit，图中有 edit api.rs、exec cargo fmt、write test.rs；2 既能分开做，也能一起改，multi-branch + single-branch multi-agent；3 去中心化，始终在线，不同机器，同一份历史，不用等 push；4 递归，可分叉，任何一步都能分出新的尝试；5 保留一切，热启动，源码、依赖、构建产物让新 Agent 直接开工，不用重装依赖；6 文件系统就是 Context 层，想知道什么问它，和你有关它提醒你。
- [sync-gap.jpg](images/sync-gap.jpg)：标题「两次同步之间，B 看不见 A 的改动」。Agent A 在自己的 worktree 里把 api.rs 改成 `fn parse(s: &[u8])`，注明改完了但还没有推上去。GitHub 上仍是 `fn parse(s: &str)`。Agent B 在另一个 worktree 里的 api.rs 已经过期，client.rs 仍写 `parse("hello")`。底部：「人一天同步几次，够用。Agent 几秒就改一次，跟不上。」
- [pr-conflicts.jpg](images/pr-conflicts.jpg)：标题「任务拆得越细，合起来越难」。左边 6 个 PR 两两相连，说明每两个 PR 都可能冲突。右边曲线：6 个 PR 有 15 对，12 个有 66 对，24 个有 276 对。底部：「这是可能冲突的对数。改的文件不重叠，就不会真的冲突。」
- [commit-granularity.jpg](images/commit-granularity.jpg)：标题「提交得够细，别人的改动才插得进来」。上半：按里程碑提交，一百步是一整块，中间插不进去，做完之前谁也看不见谁，最后是 100 步对 100 步合并一次。下半：按每次写入提交，同一个分支上一步步交错，顺序为 A1、B1、A2、C1、B2、A3、C2、B3。底部：「每一步都接在最新的状态后面，要合并的只有这一步。」
- [same-branch.jpg](images/same-branch.jpg)：标题「同一个分支上：能合的自动合，撞上的当场发现」。依次为：改 api.rs 第 3 行，提交成功；写 test.rs 新文件，提交成功，和别人不重叠，自动合并；改 api.rs 也是第 3 行，当场拒绝，两个版本都留给 B；看过再改第 3 行，提交成功，这一步只有几行。底部：「冲突没有消失，但发现得早，范围只有几行。」
- [fork-metadata.jpg](images/fork-metadata.jpg)：标题「从任何一步分叉，只多一行元数据」。历史线上分出多条支线，每处分叉标「+1 行」。另有一条虚线回到更早的一步再分叉，旁注「走错了？回到更早的一步，再分一次」。底部两格：「复制的文件 0 个」「嵌套到第 100 层 成本不变」。
- [blame-benchmark.jpg](images/blame-benchmark.jpg)：标题「四个 Agent，同时改同一个文件」，副标题「同一个分支，一共 100 次改动」。左图 blame 找对了多少处：Git 共用目录 git add -A 为 24；Git 共用目录只提交自己的文件为 25；Git 各自副本 push / pull 为 100；LayerFS 直接改文件为 100；LayerFS 挂载工作区为 100。右图每秒完成多少次改动：62、69、9、51、146。底部：「没有停顿的压力测试，一台 Mac，3 轮取中位数。」
- [line-blame.jpg](images/line-blame.jpg)：标题「同样四次编辑，这一行是谁改的？」。git blame 四行都是 lead。中间 api.rs 四行是 `use std::io::Read;`、`const MAX: usize = 64;`、`fn parse(s: &[u8]) {}`、`fn close() { flush() }`。layerfs file blame 依次为 agent_b（read from any source）、agent_c（raise the limit）、agent_a（parse bytes）、agent_b（flush on close）。左边说明「只知道谁提交了」，右边说明「知道是谁，在哪一步改的」。底部：「Agent 名字用 layerfs commit get 查到。blame 本身给出 Commit 和说明。」
- [context-layer.jpg](images/context-layer.jpg)：标题「更少的沟通，更多的 Context」。上半「靠沟通：每个 Agent 都要听所有人说」，假设 1,000 个 Agent，每个只发一条 100 token 的汇报，每个 Agent 读一遍 10 万 token。下半「靠 Context：只知道和自己有关的」。Context Awareness Layer 标「下一步，尚未实现」，上面有查询 query（谁改了 parse？）和通知 notify（接口刚刚变了），其余的不打扰。底层共享历史标「今天已有」，每一步记录谁、什么时候、改了什么。
