# [Issue #814: Why ESLint isn't being rewritten in Rust — JavaScript Weekly](https://javascriptweekly.com/issues/814)

### [为什么不用 Rust 重写 ESLint？· eslint/eslint · Discussion #21626 · GitHub](https://github.com/eslint/eslint/discussions/21626)

ESLint 维护者 nzakas 在 GitHub Discussion #21626 中回应“为何不用 Rust 重写 ESLint”，明确当前没有重写计划，理由是志愿者团队带宽、贡献者知识栈、自举测试、JavaScript 插件生态和项目身份成本，而非单纯性能；后续重点是用更高效的 JavaScript 优化性能，并以 `napi-rs` 原生 Node.js 模块等方式有限探索 Rust。

- 🧭 **决策结论**：维护者明确不认为 Rust 重写是现实路径，指出社区把“Rust 快”直接等同于“ESLint 应重写”忽略了团队、生态和兼容成本。
- 🏢 **团队约束**：ESLint 团队成员均为志愿者，无全职维护者；最活跃成员约每周 10 小时，多数更少，难以承担重写之外的持续维护与协调验证。
- 🧠 **知识栈**：团队和多数贡献者长期使用 JavaScript/TypeScript，转 Rust 会疏离现有贡献者并提高学习门槛；新贡献者目前可直接用已有 JS 知识改进 ESLint。
- 🧪 **自举测试**：ESLint 用自身 lint 自身代码库，尽可能启用规则、插件和功能，能暴露性能、错误信息和崩溃问题；改用 Rust 会失去这些日常测试回路。
- 🔗 **生态兼容**：自定义规则、解析器、插件和处理器均建立在 JavaScript 上；Rust 重写若要兼容现有 npm 包，必须解决 Rust 与 JavaScript 交互，技术难度大，Rust linter 的 JS 插件也出现较晚。
- ⚡ **性能路径**：维护者认为 JavaScript 与 V8 并不天然慢，问题在反优化、垃圾回收和慢路径；例如小型数据下 `for` 与 `for-of` 差异不大，大型数据下明显。新的 AST 遍历方式在大型代码库测试中减少约 9-10% 运行时间，启用 V8 编译缓存使启动时间下降超过 90%，未来数月将推出一系列优化，AI 工具也降低了识别瓶颈和原型验证成本。
- 🎯 **项目身份**：Rust 重写意味着不同团队、全新未验证核心和生态动荡，若需兼容全部现有包则发布前工作巨大，不兼容则难称可用；这也会让项目是否还叫 ESLint 成为问题。
- ⚠️ **不另起项目**：维护者因 13 年维护经历、长期健康问题和缺乏全职资金支持，不考虑从零启动一个雄心勃勃的新项目。
- 🛠️ **Rust 试点**：维护者不关闭 Rust 之门，正通过 `napi-rs` 探索原生 Node.js 模块；新的 TypeScript parser 同时有 TypeScript 与 Rust 版本用于评估收益，若可行可能扩大使用。

### [Rust 正在吞噬 JavaScript | Lee Robinson](https://leerob.com/rust)

文章以 2021 年“Rust 正在吞噬 JavaScript”的判断为起点，梳理 Rust 凭借内存安全、无 GC 和性能优势进入 JavaScript 的压缩、转译、打包、格式化与 lint 工具链，并在 2026 年更新中指出这一趋势已基本落地：Turbopack、Rolldown、Oxc、Biome、Rspack 等项目发布稳定版本或被主流框架采用，Deno 2.0、pnpm 实验性 Rust 引擎、Tailwind CSS v4 等继续扩展边界；同时 Rust 的学习曲线、插件机制和 WASM 性能限制仍在，且 Rust 正成为 AI 编码代理偏好的语言。

- 🧩 **内存模型**：Rust 通过所有权在编译期约束内存读写，程序不再需要时立即释放内存，避免运行时内存 bug；相比 JavaScript 的垃圾回收，更适合构建高性能系统工具。
- 🏢 **产业采用**：Rust 由 Mozilla 创建，已用于 Meta、Apple、Amazon、Microsoft、Google 的系统基础设施、加密、虚拟化等场景；开源项目包括 AWS 的`Firecracker`和`Bottlerocket`、Cloudflare 的`Quiche`、Mozilla 的`Neqo`。
- 🛠️ **SWC 与 Next.js**：`SWC`创建于 2017 年，是 Rust 编写的可扩展编译、压缩和打包平台，被`Next.js`、`Parcel`、`Deno`及 Vercel、字节跳动、腾讯、Shopify 采用；`Next.js 12`用`SWC`替换 Babel 和 Terser，实现约 3 倍 Fast Refresh 和约 5 倍构建提速。
- 🧪 **esbuild 旁证**：`esbuild`创建于 2020 年 1 月，用 Go 编写，打包和压缩速度比当时工具快 10-100 倍，带动社区追求更快的 JS 工具；作者 Evan Wallace 称 Go 比 Rust 更享受，但 Rust 在基本优化下也能超过手调 Go 版本。
- 🔄 **Rome 到 Biome**：`Rome`于 2020 年创建，目标统一 lint、编译、打包、测试等前端工具链，最初用 TypeScript 后转向 Rust；项目 2023 年停止并分叉为`Biome`，`Biome v2`成为首个无需 TypeScript 编译器即可做类型感知 lint 的 JS/TS linter，并支持 GritQL 插件和 monorepo。
- 🔗 **NAPI 集成**：`napi-rs`让 Rust 构建预编译 Node.js add-on，支持交叉编译并向 NPM 发布原生二进制，无需`node-gyp`或`postinstall`脚本；Rust 模块可直接被 Node.js 调用，不必像`esbuild`那样创建子进程。
- 🌐 **WASM 路径**：Rust 可编译为 WebAssembly，在主流浏览器运行并与 JavaScript 互操作；但`Parcel`测试中 WASM 版比原生二进制慢 10-20 倍，`Yew`、`Percy`、`Seed`、`Sycamore`、`Stork`等框架定位为与 JS 协作而非替代。
- ⚠️ **现实限制**：Rust 学习曲线陡峭、抽象层次更低，进入原生代码后算法与数据结构比语言选择更重要；插件系统尚未定论，JavaScript 插件易用但可能抵消性能收益，Rust 插件快但门槛高；`swcpack`最终未发布，由`Rspack`和`Turbopack`填补。
- ⚡ **Turbopack**：`Turbopack`已稳定并成为`Next.js 16`默认打包器，生产构建快 2-5 倍，Fast Refresh 最高快 10 倍。
- 🚀 **Rolldown 与 Vite**：`Rolldown`于 2026 年 5 月达到 1.0 稳定版，用 Rust 替代 Vite 内部的`esbuild`和`Rollup`，比 Rollup 快 10-30 倍；`Vite 8`于 2026 年 3 月将其设为默认打包器。
- 🎨 **Oxc 工具链**：`Oxc`提供解析、lint、格式化、转译、压缩等能力；`Oxfmt`进入 beta 并实现 100% Prettier 兼容、速度达 30 倍，`Oxlint`已在 Shopify、Airbnb、Mercedes-Benz 生产使用。
- 📦 **Rspack**：`Rspack`于 2024 年 8 月发布 1.0，完整兼容 webpack API，生产用户包括 TikTok、Discord、Microsoft 和 Amazon。
- 🎨 **Tailwind v4**：`Tailwind CSS v4`于 2025 年 1 月发布，Oxide 引擎用 Rust 处理计算密集操作并集成`Lightning CSS`，完整构建快 5 倍、增量构建快 8 倍。
- 🏢 **Deno 与 pnpm**：`Deno 2.0`于 2024 年 10 月发布，完整兼容 Node.js 和 npm，使其 Rust 编写的格式化、lint 等工具可用于主流 Node 项目；`pnpm 11.2`于 2026 年 5 月提供实验性可选 Rust 安装引擎`pacquet`，接管冷安装耗时最大的 fetch-and-link 阶段。
- 🌐 **跨生态与 VoidZero**：Rust 工具链扩散到 Python，`uv`比 pip 快 10-100 倍，`Ruff`替代 Flake8、Black 和 isort；Vue/Vite 作者 Evan You 于 2024 年创立`VoidZero`，2025 年获 1250 万美元 A 轮，统管 Vite、Vitest、Rolldown、Oxc，2026 年 6 月被 Cloudflare 收购。
- 🧠 **AI 编码代理**：Rust 严格编译器适合 AI 生成代码；作者仅用编码代理构建 3.8 万行、零运行时依赖的 Rust 图像压缩器，`Bun`于 2026 年 5 月用编码代理将核心从 Zig 重写为 Rust，改动超 100 万行，Rust 因此近 6 个月显著增长。

### [MCP 事件如何运作（其实就是 Webhook）| Svix 博客](https://www.svix.com/blog/mcp-events/?utm_source=cooper-press&utm_medium=newsletter&utm_campaign=javascript-weekly-3)

MCP Events 是 Model Context Protocol 的事件扩展，允许 AI 客户端订阅另一系统中的新评论、合并 PR、P1 故障等事件并据此行动；规范已于 11 月 19 日作为 SEP-3415 合并，支持轮询、推送和 Webhook 三种投递方式，其中 Webhook 是 Standard Webhooks 的配置，ChatGPT 是首个主要支持客户端。

- 🧩 **三种投递模式**：服务器可按事件类型选择 `events/poll`、`events/stream` 或 `events/subscribe`；轮询由客户端按服务器建议间隔拉取游标之后的事件，推送保持请求打开并以通知送达，Webhook 向回调 URL POST。轮询和推送在单个订阅内保序，Webhook 仅尽力保序。
- 🚀 **规范定稿**：MCP Events 于 11 月 19 日以 SEP-3415 合并，扩展标识为 `io.modelcontextprotocol/events`；最终版相较 10 月草案将 `webhook-id` 改为服务器为每条消息生成且不得由 `eventId` 派生，错误码仍属临时定义。
- 📦 **事件发现与结构**：`events/list` 描述服务器提供的事件，包括名称、描述、支持的投递模式、用于过滤参数的 `inputSchema` 和载荷的 `payloadSchema`；每个事件统一包含 `eventId`、`name`、`timestamp`、`data` 和 `cursor`，客户端可用 `cursor` 在中断后续传。
- 🌐 **支持生态**：截至 12 月 2 日，支持仍处早期：ChatGPT 以草案规范提供 Webhook，OpenCode v2.4.0 支持推送并触发自动化，Hermes Agent v0.22.5 为实验性 Webhook，fast-agent、Postman CLI、MCPJam Inspector 覆盖轮询或推送；官方 TypeScript 与 Python SDK 的 PR 仍未发布，Vercel AI SDK、TanStack AI、Mastra、FastMCP 等多属实验或草案。
- 💬 **ChatGPT 接入**：ChatGPT 在 Web 端 Work chats、桌面端选择 Cloud 以及 dots 中，对配置为插件的 MCP 服务器使用 Webhook；它采用草案规范的回调验证，订阅时自带 `whsec_` 签名密钥并设置 `ttlMs`，尚不支持轮询、流式以及 `gap`、`terminated` 控制消息。
- 🔄 **与传统 Webhook 差异**：MCP Events 由客户端在运行时订阅，通过 `events/list` 发现事件和 JSON Schema，密钥由客户端生成，端点默认会过期，支持服务器定义参数过滤和 `cursor` 重放，载荷更小并常通过工具取详情；MCP Events 通常承接上游 Webhook 到代理的最后一跳。
- 📝 **Webhook 投递格式**：Webhook 投递使用 Standard Webhooks 的 `webhook-id`、`webhook-timestamp`、`webhook-signature`，并增加 `X-MCP-Subscription-Id` 供接收方选择密钥；每次请求一个事件且不超过 256 KiB，每次重试重新签名，`webhook-id` 在同一投递重试中保持不变但不得由 `eventId` 派生。
- 🔑 **订阅生命周期与密钥轮换**：订阅以 `ttlMs` 请求寿命、以 `refreshBefore` 授予到期时间，客户端需在到期前再次调用 `events/subscribe`；相同用户、URL、事件名和规范化 JSON 参数会更新既有订阅。客户端生成 `whsec_` 密钥，轮换时提交新密钥，服务器应在宽限窗口内同时用旧密钥和新密钥签名。
- ✅ **回调端点验证**：服务器必须任选握手、服务器侧允许列表、已带外确认的 URL 或 `/.well-known/mcp-webhook-receiver.json` 之一验证回调；ChatGPT 使用签名 `verification` 消息回显 challenge，但任何回显 URL 都能通过，更强的端点签名验证仍是 Standard Webhooks 草案扩展。失败会以 `CallbackEndpointError` 从 `events/subscribe` 返回。
- 🛡️ **安全约束**：投递时需解析并校验 IP、连接已校验地址且禁止重定向以防 SSRF；事件载荷进入模型上下文会带来提示注入风险，应使用仅含 ID 和摘要的轻载荷并通过工具获取完整记录，同时防止事件循环；用户失去访问权限时应停止投递并发送 signed `terminated`。
- ⚡ **接收端职责**：接收端需对原始请求体验签、拒绝超过 5 分钟的旧时间戳、按 `webhook-id` 去重并在单个订阅内按 `eventId` 去重，自行应答 `verification` 并转发 `cursor`、`gap`、`terminated`；应在约 5 秒超时前先存储或入队再返回 2xx，无法接收入站 HTTP 时可在前面部署转发代理。
- 🧠 **可靠事件日志**：MCP Events 只能重放服务器仍保留的事件；推荐 POKE 模式，将每次变更写入按客户隔离的追加式日志，再由同一日志服务 `cursor`、轮询、流式与 Webhook，避免重启或订阅失效期间丢事件。
- 🛠️ **Svix 支持**：Svix 提供 `/app/{app_id}/mcp-events/subscribe` 与 `unsubscribe` 专用路由，负责端点握手验证、Standard Webhooks 签名、重试、密钥轮换宽限期和 SSRF 防护；握手默认回显，可设 `challengeMode` 为 `challenge-response`，未请求 TTL 的订阅 7 天不刷新会过期，轮换旧密钥默认保留 5 分钟。调用方仍需校验用户授权，并把 Svix 的 HTTP 错误转换为 JSON-RPC 的 `CallbackEndpointError`、`InvalidParams` 或内部错误。
- 🔮 **后续重点**：下一步是合并官方 TypeScript 和 Python SDK，之后多数服务器与草案期客户端预计迁移到最终规范；轮询和推送已在 OpenCode、fast-agent 等客户端出现，但 ChatGPT 尚未使用，Svix 也在研究同时支持两种轮询模型。

### [推出 TanStack Oracles | TanStack Blog](https://tanstack.com/blog/introducing-tanstack-oracles)

TanStack 于 2026 年 12 月 3 日发布 TanStack Oracles 早期预览，这是一个帮助开发者声明软件应有行为、再由编码代理和独立模型验证真实实现的框架；它源于把 TanStack DB 推到 1.0 RC1 时对找 bug 和保留行为的需求，意在代理大幅降低实现成本后缓解验证瓶颈，作者已在 100 多个仓库（含许多 npm 高下载量包）中测试且每个仓库都发现 bug。

- 🚀 **早期预览**：TanStack 发布 `TanStack Oracles` 早期预览，定位为让开发者定义软件行为并测试真实实现的框架；作者称已在 100 多个仓库中测试，包括许多 npm 上下载量最高的包，并在每个仓库中都发现 bug，同时提供可粘贴到编码代理的 `SKILL.md` 提示词。
- 🧩 **核心抽象**：Oracles 结合 property-based testing、model-based testing、fuzzing 和 mutation testing，通过 `law`、`history`、`driver`、`check` 和 `model` 组合成 `oracleProperty`；`law` 用普通记录保存 statement、authority 和 limits，`driver` 在生产实现上执行动作并记录观察，`check` 与独立模型计算结果比对。
- 🔄 **双答案比对**：用一个普通 JavaScript `Map` 模型计算期望答案，与 TanStack DB 的增量 live query 对同一 history 比对；示例为只显示最高优先级前 10 个开放任务、同优先级按 ID 排序，覆盖完成、重开、改优先级等组合，失败时 Oracles 可 shrink 到更短复现。
- 🐛 **真实缺陷案例**：文章给出 Headroom 的 wrapper 未跟随 header 高度，以及 TanStack DB 订阅者测试用 `Map.set` 同时处理 insert/update 导致对不存在行接受 update 的问题；强化 checker 后，378 个既有用例中有 26 个开始失败，说明原 checker 未识别生产端应发 insert 却发 update 的错误。
- 🧪 **测试 oracle 自身**：为验证 oracle 自身，可用 constructed history 命中边界（如第 10 名同优先级竞争），用 reach check 确认执行进入目标情境，用 calibration 注入 corruption（如把 `[A, B]` 换成 `[B, A]`），并用 `oracle-gaps` CLI 对生产代码做变异、报告无人拒绝的缺口；作者不接受直接豁免 enforcement gap。
- 🛠️ **可执行设计记忆**：Oracles 把设计决策变成可执行记忆：当代理优化查询改变同优先级排序时，失败会定位具体 history 和 law，并回溯到按 ID 排序的原因；设计循环与执行循环相互改进，使下一次代理继承更强判断与检查。
- 🔮 **编译器愿景**：路线图包括把代理实现 oracle 的过程类比为编译器，探索 agent-powered optimizing compiler，将高层规格逐步降低为计划和代码，并用 Lean、TLA+ 等强化模型；希望像 LLVM 一样模块化，接入最佳模型、生成器、验证技术和代理策略，并建设共享评测基础设施。
- 🏢 **研究计划**：2027 年作者将与 Protocol Institute 推进 Future of Programming 研究，Databricks 赞助其时间和研究组，重点包括形式化方法、更强验证以及更快、更小、更省内存的实现。

### [用独立模型测试 lru-cache：可能的 bug 与契约问题 · Issue #427 · isaacs/node-lru-cache · GitHub](https://github.com/isaacs/node-lru-cache/issues/427)

在 node-lru-cache 的 issue #427 中，KyleAMathews 用基于 fast-check 的 oracle 对拍框架，为 lru-cache 11.5.3（commit `7e71a1f3babdc68dfbadde91f28eaeea919dad9b`）的 recency、size、expiry 和 pending fetch 建独立模型，8,000 条生成历史中 4,519 条出现首次比较不一致；维护者 isaacs 复现并修复了全部 8 个具体问题，每项修复均带测试且仓库从 tap 改用 ubq，4 个契约解读问题仍保留待确认。

- 🧪 **独立模型对拍**：先从 README、API 注释和测试提取规则，分别用独立数组或小模型预测 recency、size、expiry 和 pending previous values，不依赖生产 helper、slot、fetch 对象或第二实现；生成历史偏向容量 1、刚好/超出 size、0/false/空值、替换、刷新、删除和复用，并用故意错误答案与源码变体验证测试自身。
- 📊 **扫描规模与限制**：在 Node 24.19.0、macOS 26.7.1 arm64、tap 16.3.10、tsx 4.23.15、fast-check 4.10.2、Vitest 4.1.12 下扫描 8,000 条历史；未修改源码上 4,519 条首次不匹配、3,481 条通过，修复快照上 8,000 条全通过；计数只记每条历史首个不匹配，样本偏向边界，不估计应用失败率。
- 🐛 **驱逐回调缺失**：`set` 在 `max:1` 下插入 `b` 驱逐 `a`，传入 `{noDisposeOnSet:true}` 时 `disposeAfter` 未在返回前收到 `[1,'a','evict']`；144/8,000 条历史首次失败，已在 `15c1f66`（#430）修复。
- 🐛 **pop 丢失旧值**：持有 refresh 时 `pop()` 应返回旧值 `0`，实际返回 `undefined` 且 size 仍为 0；43/8,000 首次失败，已在 `8641685`（#429）修复。
- 🐛 **刷新删除不处置**：`delete` 删除正在 refresh 的条目时，`dispose` 与 `disposeAfter` 都应各收到一次 `[0,'key','delete']`，实际均未调用；该删除示例属更广的 2,032/8,000 首次失败类，已在 `4b0f678`（#431）修复。
- 🔄 **迭代重复键**：遍历中删除当前 yield 的键会再次访问仍存活键：`rkeys` 得到 `[0,1,0]` 而非 `[0,1]`，`keys` 得到 `[2,1,2]` 而非 `[2,1]`；反向/正向类分别有 102/273 条历史首次失败，已在 `039ee16`（#411）修复，同时修复迭代中对每个键调用 `get()` 的死循环。
- 🐛 **Promise 方法误调**：存储一个自身 `hasOwnProperty` 为非函数值的原生 Promise 时，`set` 抛 `TypeError: b.hasOwnProperty is not a function`；期望原样存储且不触发 fetch，1,099/8,000 首次失败，已在 `b006b39` 修复。
- 🐛 **替换未取消 fetch**：`noDisposeOnSet` 下用 `set('k',99)` 替换进行中的 fetch，应 abort 其 signal 并让调用方 reject，实际 signal 未 abort、调用方以旧 provider 值 `10` resolve；194/8,000 首次失败，已在 `c1fa941`（#428）修复。
- 🐛 **自动过期失效**：`ttlAutopurge` 在年龄等于 ttl 的定时回调触发后未续设定时器，导致推进到时钟 100 仍保留条目；受控时钟测试期望 size 0 且一次 `expire` dispose，632/8,000 首次失败，已在 `d71d3ec`（#417）修复，维护者确认修复后 size 0 且时钟 100 有一次 expire。
- 🧩 **四个契约待定**：维护者未改行为：`maxSize` 与默认 `maxEntrySize` 同时触发时超限替换会删除旧值；`noUpdateTTL:true` 改 `ttl` 保留旧 duration 和旧 start；`status.context` 为 `false` 时被省略；`forEach`/`rforEach` 在 `allowStale:true` 下当前会访问 stale 条目，与文档注释“跳过”不一致；均待 @isaacs 回答。
- ✅ **已通过的边界测试**：两个测试在原源码和修复快照上均通过，共 6 个断言：`maxEntrySize` 小于 `maxSize` 时超限替换只删除旧值、保留无关 peer 且 `calculatedSize` 可继续使用；`has` 不提升 recency，而设置相同值会提升。
- ⚠️ **证据边界**：复现使用 tap 16.3.10 而非请求的 tap 21，完整上游套件未跑；8,000 条历史只覆盖 8 个选定族且每条只记首个不匹配；浏览器、真实定时器精确 deadline、任意回调抛错/重入、大容量/GC 与完整并发 fetch 协议均不在范围内。

### [TypeScript 7.1 RC 发布公告 - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)

TypeScript 7.1 发布候选版本，带来环境模块导入属性、Source Phase Imports、es2026 目标与库、新模块化 API、content mappers、实验性 WASM 支持及大量性能优化，同时收紧分布式类型参数检查；RC 已功能完整，预计两周内发布稳定版。

- 🚀 **RC 发布**：TypeScript 7.1 发布 Release Candidate，可通过 `npm install -D typescript@rc` 安装；该版本已功能完整，稳定版预计两周内发布，后续主要处理关键缺陷修复并转向 7.2。
- 🧩 **环境模块导入属性**：支持在 ambient module 声明中匹配导入属性，例如 `declare module "*" with { type: "css" }` 返回 `CSSStyleSheet`、`type: "text"` 返回 `string`、`type: "bytes"` 返回 `Uint8Array`；缺少所需属性会报错，但匹配声明不会校验磁盘文件，且这些声明不随 TypeScript 内置库发布，建议库作者不要随包发布。
- 🧩 **Source Phase Imports**：新增 `import source`，仅支持默认导入，返回模块解析后但依赖加载和代码执行前的 `AbstractModuleSource`；WebAssembly 导入得到 `WebAssembly.Module` 并可直接传给 `WebAssembly.instantiate`，也支持 `import.source()` 动态形式且保持模块身份；需使用 `--module esnext`、`nodenext` 或 `preserve` 及 `--lib`/`--target` 的 `esnext`，JavaScript 源导入仍受环境支持限制。
- 📦 **es2026 目标**：新增稳定的 `--target es2026` 和 `--lib es2026`，从 `esnext` 转正的声明包括 `Math.sumPrecise()`、`Iterator.concat()`、`JSON.rawJSON()`、`JSON.parse()` 原文重载、`Error.isError()`、`Map`/`WeakMap.prototype.getOrInsert()` 与 `getOrInsertComputed()`、`Uint8Array` 的 Base64/Hex 方法、`Uint8Array.fromHex()`、`Uint8Array.fromBase64()` 和 `Array.fromAsync()`。
- 🔄 **新库方法**：`--lib esnext` 加入提案中的 `Promise.allKeyed`、`Promise.allSettledKeyed`、`Iterator.zip`、`Iterator.zipKeyed`、`Iterator.prototype.chunks`、`Iterator.prototype.join` 和 `Iterator.prototype.includes`。
- 🛠️ **新 API 入口**：TypeScript 7.1 提供模块化 API 入口：`typescript/sync`、`typescript/async`、`typescript/fs`、`typescript/ast`、`typescript/ast/is`、`typescript/ast/factory` 及实验性 `typescript/wasm`；示例中 API 不发现或加载 `tsconfig.json`，也不支持 `--project`，需显式传入文件名和编译选项。
- 🧩 **快照与文件系统**：API 以 snapshot 表示某一时刻的项目和程序，支持 `api.createSnapshot` 与 `snapshot.update` 增量更新，并用 `ensurePrograms` 指定需更新的 Program；更新后旧快照对象仍可用，但不应混用不同快照的 program、project 或 checker 对象。Snapshot、API 和 Program 均为 Disposable，需使用 `using` 或手动 `dispose()`。`createFileSystem`、`createFileSystemWithLib`、`createFileSystemLayer` 和 `createFileSystemFromSnapshot` 支持虚拟与分层文件系统，监视通知需通过 `fileNotifications` 提供。
- 🎨 **Content Mappers**：新增 content mapper 插件点，可按扩展名把 `.vue`、`.svelte` 等文件映射为带回映区域的虚拟 TypeScript/JavaScript 内容；在 `tsconfig.json` 的 `contentMappers` 中注册包和扩展名。CLI 需 `--runExternalCode`，VS Code 需工作区信任和权限，并可用 `js/ts.contentMappers.enabled` 禁用；Astro、CSS Modules、Ember、MDX、Svelte 和 Vue 已有原型或实现。
- ⚙️ **动态导入重写开关**：新增 `--disableDynamicImportExtensionRewriting`，用于在启用 `--rewriteRelativeImportExtensions` 时不再为动态 `import()`/`require()` 的非字面量路径生成运行时扩展名重写 helper；适用于 content mapper 自定义输出扩展名与 include 过滤等无法可靠重写的场景，代价是开发者或工具需自行写入并验证正确路径。
- 🧪 **WASM 实验支持**：实验性支持 `wasip1/wasm`，新包 `@typescript/typescript-wasip1-wasm` 提供 `lib/tsc.wasm`，既可作为库通过 `instantiateWasm` 等实例化以使用 API，也可在 wasmtime、wasmer、wazero 等 WASI 运行时中作为 `tsc` CLI 或 LSP 服务器运行；该工作还使 TypeScript 7.1 可在 TypeScript Playground 和 VS Code Web 扩展中实验运行。
- ⚡ **性能优化**：RC 包含大量内存与构建速度优化，官方在 4 个类型检查线程和 `--noEmit` 下测得相对 TypeScript 7 的提速为 1.2x 至 2.2x，例如 mui-docs 从 19.1s 降至 8.77s（54.2%），vscode 从 19.4s 降至 14.9s（23.0%）；内存方面 mui-docs 降低 49.2%，vscode 降低 26.6%，其他样本降低约 26.6% 至 29.0%。
- ⚠️ **分布式类型参数检查**：对分布式条件类型中的类型参数检查更严格：分支内的 `T` 被视为原类型参数的子类型，但不再与其他约束到原参数的变量自动保持关系。例如 `Show<A, B>` 在 `A extends B ? never : Show<A, B>` 中会报 `Type 'B' does not satisfy the constraint 'A'`，相关代码可能需要移除约束或增加条件检查。
- 📚 **DOM 类型更新**：本版本更新 `lib.d.ts` 中的 DOM 类型，可能改变现有代码的类型检查结果，升级时应参考该版本相关 DOM 与 `lib.d.ts` 更新 issue。

### [GitHub - tc39/proposal-import-text：一个用于导入文本的 TC39 提案 · GitHub](https://github.com/tc39/proposal-import-text)

TC39 的 Import Text 提案已推进至 Stage 4，为 import attributes 增加 `text` 类型，使文本文件可以像 JSON 模块和原始字节一样直接用 `import` 语句导入为字符串。该提案由 Eemeli Aro 担任 champion，目标是让这一常见操作更简单、更高效，并弥补 fetch 加载文本时始终异步、相对路径基于文档 URL、取数只能在执行阶段发起等不足。

- 🚀 **进入 Stage 4**：proposal-import-text 在 2026 年 11 月的 TC39 会议上以 Stage 4 为目标进行陈述并达成 Stage 4，champion 为 Eemeli Aro，审阅者为 Jordan Harband 和 Nicolò Ribaudo，意味着提案已定稿、可供引擎实现。
- 🧩 **新增 text 导入属性**：为 `type` import attribute 增加 `'text'` 取值，写法为 `import text from "path/to/file.txt" with { type: "text" };`，模块被导入后即为字符串值。
- 💡 **设计动机**：与导入 JSON 或原始字节的理由类似，导入文本在 JavaScript 中同样常见且应当同样简单；标准化的方案应优先采用生态中已被验证的做法，减少开发者需要处理的总体复杂度。
- ⚠️ **fetch 方式的局限**：用 `fetch` 再 `response.text()` 加载文本存在三点限制：操作始终是异步的；相对路径基于文档的 base URL，而不是发起请求的模块所在位置；只有 JavaScript 开始执行时才会发起取数。
- 🔗 **与现有方案的关系**：已可通过 import attributes 导入 JSON（`type: "json"`）；Import Bytes 提案已到 Stage 2.7，若它继续推进而本提案缺席，导入文本将不得不绕道 `type: "bytes"` 再手动解码；Deno 和 Bun 等服务端实现已支持 `type: "text"`。
- ⚙️ **不提供编码参数**：提案不提供在 JavaScript 中指定编码的能力，默认按文本导入；若需要其他编码，须以 `type: "bytes"` 导入为 `Uint8Array` 后显式解码，例如 `new TextDecoder("utf-16le").decode(uint8array)`。
- 🧪 **配套规范与测试**：相关改动覆盖 HTML Standard、Fetch Standard、Content Security Policy 和 WinterTC Minimum common web API，测试提交到 tc39/test262 与 web-platform-tests/wpt。

### [为什么我们要关闭 Video.js 上的拉取请求 | Video.js | 开源视频播放器](https://videojs.org/blog/closing-external-pull-requests)

Video.js 于 2026-12-03 起关闭来自团队外部的 pull request，原因是 Video.js 10 发布两个月后收到的外部 PR 几乎都由 AI 编写，质量与意图差异很大，维护者难以判断 agent 实际被要求做什么；项目将更多依赖维护者自己的 agent 生成代码，同时继续通过 issue、GitHub Discussions 和 Discord 接收问题、想法与反馈。

- 🛠️ **政策变更**：从 2026-12-03 开始，Video.js 关闭非团队成员提交的 pull request，此时 Video.js 10 已发布两个月。
- 🧩 **问题背景**：几乎所有外部 PR 都由 AI 编写，有的由明确目标的人引导，有的疑似无人发起；有的解决已登记 issue，有的针对未知问题，且通常不符合维护者偏好，形成维护者不知 agent 提示内容的“软件工厂”式审查。
- 📦 **既有贡献**：文章感谢 @GiriAakula 完成 Google Analytics 4 扩展及文档、@Codinplus31 添加自适应方向锁定、@siam923 让 hls.js 致命错误在媒体附加期间及时暴露，以及其他已合并的 bug 修复。
- 🎯 **决策理由**：AI 写代码已很便宜，但知道代码应该做什么并不便宜；如果代码终究由 bot 编写，维护者更希望 bot 是自己的，以便输出更贴近意图，并在出错时定位 skills 的不足并改进。
- 🌐 **行业先例**：tldraw 在 1 月关闭外部 PR，OpenAI Codex 同月将代码贡献改为邀请制，Ladybird 在 6 月停止接受公开 PR；Vercel AI SDK 和 Astro 等团队自建 agent 流水线处理用户报告，促使 Video.js 尝试类似做法。
- 💬 **参与方式**：用户仍可通过带复现步骤的 issue 报告 bug，若已修复可链接 fork、patch 或 sandbox，但不会被合并；也可在 GitHub Discussions 提问或分享想法，在 Discord 交流；使用 coding agent 时应让其开 issue 并注明由 agent 撰写，详见 contributing guide 和 AGENTS.md。
- ✅ **维护承诺**：该变更也提高对维护者的要求：若不再接收外部代码，就应更及时、认真地回应 issue 和 discussions；项目会继续观察效果，并听取社区反馈。

### [@心之所向 on Bluesky](https://bsky.app/profile/sindresorhus.com/post/3mwtgzhv7uk2t)

开源维护者 Sindre Sorhus 宣布，由于 AI 相关原因，他已在其所有代码仓库中关闭外部 pull request，并称他所熟悉的开源模式就此结束；他仍会继续维护项目和处理 issue。这一调整直接影响外部贡献流程，但原文未说明具体触发事件、涉及仓库或 AI 使用细节。

- 🛠️ **关闭外部 PR**：Sindre Sorhus 已对全部个人仓库禁用外部 pull request，外部贡献者不能再通过 PR 向其仓库提交变更。
- 🧠 **归因 AI**：他将这一决定归因于 AI，但未说明具体触发事件、滥用方式或涉及的工具与仓库范围。
- 🔄 **维护继续**：他表示仍会维护项目并处理 issue，因此变更主要影响外部 PR 流程，并非完全停止项目维护。
- 🗓️ **15 年节点**：他称自己做开源已 15 年，并用“开源如我们熟知的那样，有趣的日子已经结束”评价这一变化；帖子标注时间为 2026-10-01。

### [发布 v5.0.0 · honojs/hono · GitHub](https://github.com/honojs/hono/releases/tag/v5.0.0)

Hono 发布 v5.0.0 重大版本，核心是显著减小包体积并强化 agent-first 工作流：仅发布 ESM、运行时适配器拆分为独立包、移除废弃 API，同时新增 hono/handler、Hono JSX Signals、Hono CLI 1.0、模板与技能包；升级包含破坏性变更，需先阅读迁移指南。

- 🚀 **正式发布**：Hono v5.0.0 是重大版本，包体积约减半：安装体积从 1.32 MB 降至 0.71 MB，减少 46%；文件数从 577 降至 318，减少 45%；tarball 从 251 KB 降至 172 KB，减少 32%。这源于移除 CommonJS 构建、拆分运行时适配器、从发布的 .js 文件中去掉 JSDoc，且包含破坏性变更。
- 📦 **仅 ESM**：`hono` 现在仅发布 ESM，CommonJS 构建被移除；Node.js 需 22.12 或更高版本，`require('hono')` 在该版本仍可用。TypeScript 的 `moduleResolution` 应设为 `bundler`、`node16` 或 `nodenext`。
- 🌐 **适配器拆包**：运行时适配器从 `hono` 拆出到 `@hono/*` 独立包，例如 `hono/bun` 改为 `@hono/bun`。这些包也兼容 Hono v4.13.9 或更高版本，可先迁移；`hono/cloudflare-pages` 被移除且无替代，`hono/adapter` 的 `env()` 和 `getRuntimeKey()` 保留。
- 🧩 **defineHandler**：新增 `hono/handler` 入口，提供 `defineHandler()`、`defineMiddleware()` 和 `composeHandlers()`。`defineHandler()` 在 app 外定义处理器，返回对象按 JSON 输出，字符串或 JSX 按 HTML 输出；选项接受 Standard Schema（Zod、Valibot、ArkType 等），校验 `param`、`query`、`json`、`form`、`header`、`cookie`、`body`，请求无效返回 400，返回值不符合 `response` 返回 500；`respondWith()` 可让同一处理器同时服务数据和页面。该 API 为实验性，可能变化，且与 Void 的 `defineHandler` 形状相同但校验写法不同。
- 🎨 **JSX Signals**：`hono/jsx/signal` 为 Hono JSX 增加 `signal`、`computed`、`effect`、`batch`、`untracked`；把 signal 作为子节点或属性传入时，`hono/jsx/dom` 只更新对应文本或属性而不重新渲染组件。HonoX islands 可共享组件外创建的 signal，无需 Context 和 props；服务端所有请求共享该 signal，渲染时读取初始值并忽略写入，只应在浏览器写入。Signals 在 v5 为实验性。
- 🛠️ **Agent CLI**：Agent-first 工具包括 Hono CLI 1.0：直接加载 Hono app，无需启动服务器即可检查，所有命令输出 JSON；`agent-init` 将用法写入 `AGENTS.md`。命令有 `request`、`batch`（步骤可带 `expect` 并保留 cookie）、`routes`、`snapshot`/`diff`、`browse`（执行页面 JS、填表或点击）、`init`。在 Cloudflare Workers 上 `c.env` 提供 KV、D1、R2 等真实本地绑定。
- 📦 **模板与技能**：`create-hono` 0.20 生成 Hono v5 项目，每个模板包含 `AGENTS.md`，提示 agent 使用 Hono CLI 而非启动开发服务器；`honojs/skills` 提供 `hono`、`hono-jsx`、`hono-void` 三个技能，可通过 `npx skills add honojs/skills` 安装。
- 📈 **Agent DX**：Agent DX 测试中，无 Hono CLI 时 15/15 次启动开发服务器，部分运行因服务器持续运行未结束；使用 CLI 和技能后为 0/15 次启动且全部通过。无 CLI 时 44 次运行中 24 次用 `pkill -f vite` 等命令停掉其他项目服务器，使用 CLI 后 84 次运行中为 0 次。与不用框架相比，使用 Hono 的 agent 少写 30–40% 代码、少用 15–30% token；CLI 不保证所有任务更快，但便于自检并减少对机器其他项目的影响。
- 🛡️ **更安全默认**：`c.req.json()` 返回 `unknown` 而非 `any`；无 key 的 `c.req.query()` 和 `c.req.queries()` 可能返回 `undefined`；`c.json()` 对 `undefined` 等不可 JSON 序列化值抛出 `TypeError`，与 `Response.json()` 一致；handler/middleware 抛出的非 `Error` 值现在进入 `onError`；签名 cookie 的签名包含 cookie 名，v4 签发的签名 cookie 在 v5 验证失败，应用需重新设置。
- 🔄 **路由与类型**：所有路由器的通配符匹配现在一致：段末的 `*` 是通配符且可匹配空内容，段中间的 `*`（如 `/x*y`）不是通配符，通配符后紧跟可选参数（如 `/files/*/:name?`）不再支持。`c.executionCtx.access` 在 Cloudflare Workers 上新增类型，用于 Cloudflare Access 认证请求；新增 Ant 运行时适配器 `@hono/ant`。
- ⚠️ **废弃与支持**：`app.fire()`、`app.mount()`、`req.matchedRoutes`、`req.routePath` 等废弃 API 被移除，完整替代项见迁移指南；Hono v4 仅接收安全修复至 2027 年 4 月底并从 v4 分支发布，新功能和其他修复进入 v5，建议尽快升级。

### [迁移到 v5 - Hono](https://hono.dev/docs/guides/migrating-to-v5)

Hono v5 在保持核心精简的同时，将运行时适配器等外围能力拆分为独立包，并引入一批破坏性变更；升级项目需要改用 ESM 和 Node.js 22.12+，安装对应的适配器包，并调整请求解析、路由通配符、签名 Cookie、JSX 类型以及已废弃 API 的用法。

- 🧩 **仅支持 ESM**：`hono` 仅发布 ESM，移除 CommonJS 构建；Node.js 需 22.12 及以上，该版本仍可用 `require('hono')` 加载 ESM。TypeScript 的 `moduleResolution` 应设为 `bundler`、`node16` 或 `nodenext`，`node`/`node10` 无法解析 `hono/cookie` 等子路径；编译到 CommonJS 时用 `module: nodenext`，`module: node16` 会对 `import { Hono } from 'hono'` 报 TS1479。
- 📦 **适配器独立**：`hono/<runtime>` 不再随核心包发布，需安装并改从独立包导入：`hono/aws-lambda` 对应 `@hono/aws-lambda`、`hono/bun` 对应 `@hono/bun`、`hono/cloudflare-workers` 对应 `@hono/cloudflare-workers`、`hono/deno` 对应 `@hono/deno`、`hono/lambda-edge` 对应 `@hono/lambda-edge`、`hono/netlify` 对应 `@hono/netlify`、`hono/service-worker` 对应 `@hono/service-worker`、`hono/vercel` 对应 `@hono/vercel`。`hono/cloudflare-pages` 被移除且无替代，建议在 Workers 上配合静态资源使用 `hono`；`hono/adapter` 中的 `env()` 和 `getRuntimeKey()` 仍保留在核心包。
- ⚠️ **非 Error 异常**：处理函数或中间件抛出的字符串、普通对象等非 `Error` 值，现在会被包装成 `Error` 并交给 `onError` 处理，默认返回 500；原始值可通过 `err.cause` 获取，抛出的字符串也会作为 `err.message`，且不再从 `app.fetch()` 向外传播。
- 🔧 **颜色开关变更**：`hono/utils/color` 中的 `getColorEnabledAsync()` 被移除；在 Cloudflare Workers 上改用 `getColorEnabled(c.env)` 并传入 bindings。`logger()` 中间件已自行处理，无需修改。
- 🔍 **查询参数类型**：不带键调用 `c.req.query()` 和 `c.req.queries()` 时，返回类型分别变为 `Record<string, string | undefined>` 和 `Record<string, string[] | undefined>`，因为键可能不存在；解构得到的值需要按可能为 `undefined` 处理。
- 🧠 **JSON 返回类型**：`c.req.json()` 的返回类型从 `Promise<any>` 改为 `Promise<unknown>`；调用方应显式传入类型，例如 `c.req.json<{ name: string }>()`，或配合验证器使用 `c.req.valid()`。
- 🔄 **请求体缓存**：`HonoRequest` 只保留文本或字节中的一个请求体来源，并据此构建其他形式，不再把一种缓存值转换为另一种；`c.req.json()` 每次返回同一对象。当从文本重建字节且长度变化时，例如存在 BOM，`cloneRawRequest()` 会移除 `Content-Length`，由运行时重新设置。
- 🐛 **JSON 序列化报错**：`c.json(undefined)` 过去返回空响应体，现在会像 `Response.json()` 一样抛出 `TypeError`；传入函数或 symbol 也同样报错。
- 🧭 **通配符统一**：所有路由器中，段末的 `*` 都是通配符且可匹配空内容；段中间的 `*` 如 `/x*y` 不是通配符；仅由 `*` 组成的段匹配一个非空段。示例：`/x*/y` 匹配 `/x/y` 和 `/xz/y`，不匹配 `/x/z/y`；`/x*y` 不匹配 `/xay`；`/wild/*/card` 不匹配 `/wild//card`。`TrieRouter` 和 `PatternRouter` 以前不把 `/x*/y` 匹配到 `/xz/y`；`RegExpRouter` 中 `/x*/y` 与 `/x/*` 不能同时注册并会抛出 `UnsupportedPathError`，因此 `SmartRouter` 回退到 `TrieRouter`。通配符后的可选参数如 `/files/*/:name?` 不再支持。
- 🔑 **签名 Cookie 变更**：`setSignedCookie()`、`getSignedCookie()`、`serializeSigned()` 和 `parseSigned()` 现在会把 Cookie 名称与值一起签名；为某个 Cookie 名称签发的值不能在另一个名称下通过验证。v4 签发的签名 Cookie 在 v5 中验证失败，会被视为 Cookie 缺失，应用应重新设置；可以继续使用同一 secret。
- 🎨 **JSX 信号支持**：原生元素属性现在接受 `hono/jsx/signal` 的 signal，因此 `JSX.IntrinsicElements` 中属性类型变为 `T | SignalLike<T>`。从使用 `JSX.IntrinsicElements` 类型的 props 读取属性时需先收窄，例如用 `typeof props.href === 'string' && props.href.startsWith('http')` 判断。
- ⚙️ **废弃 API 移除**：`app.mount()` 改用 `hono/mount` 的 `mount`，例如 `app.all('/itty-router/*', mount(ittyRouter.handle))`；`app.fire()` 改用 `@hono/service-worker` 的 `fire(app)`；`c.req.matchedRoutes` 和 `c.req.routePath` 改用 `hono/route` 的 `matchedRoutes()` 和 `routePath()`。
- 🗓️ **SSG 钩子调整**：`toSSG()` 的 `beforeRequestHook`、`afterResponseHook` 和 `afterGenerateHook` 选项被移除，改为通过 `plugins` 传入；`defaultPlugin()` 仅在省略 `plugins` 时自动应用，需要时须显式加入，例如 `toSSG(app, fs, { plugins: [{ beforeRequestHook }, defaultPlugin()] })`。
- 📝 **其他变更**：Bearer Auth 中间件移除 `noAuthenticationHeaderMessage`、`invalidAuthenticationHeaderMessage` 和 `invalidTokenMessage`，改用对应对象的 `.message`；Serve Static 的 `pathResolve` 选项被移除；SSG Helper 的 `SSG_DISABLED_RESPONSE` 改用 `X_HONO_DISABLE_SSG_HEADER_KEY`；`timingSafeEqual()` 仅接受字符串，Basic Auth 和 Bearer Auth 的 `hashFunction` 类型相应为 `(input: string) => string | null | Promise<string | null>`；`getQueryStrings()` 被移除，改用 `URL` API；`UnOfficalStatusCode` 改名为 `UnofficialStatusCode`；`checkOptionalParameter()` 不再从 `hono/utils/url` 导出，属于路由器内部辅助函数。

### [Next.js 16.5 | Next.js](https://nextjs.org/blog/next-16-5)

Next.js 16.5 正式发布，核心是提升 Turbopack 的构建速度与资源效率、让 `'use cache: remote'` 缓存可跨部署复用，并补齐构建期 bundle 报告、默认磁盘缓存清理、Request Insights、按链接预取和 CI 自动升级等开发体验；同时以实验特性引入 Go Route Handlers 与图像优化安全模式，面向代理式开发和高安全需求场景。

- 🚀 **正式发布**：Next.js 16.5 发布，重点改进 Turbopack 生产构建、跨部署缓存、bundle 分析与 Partial Prefetching；可使用 `npx next@canary upgrade --agent=latest` 让编码代理升级，或运行 `npm install next@latest` 手动升级。
- ⚡ **Turbopack 提速**：在 30 核 60 GB 机器上编译 Vercel dashboard，冷编译约 4.2 倍更快（183s 降至 44s），热编译约 2.7 倍更快（12.0s 降至 4.4s）；完整生产构建冷启动约 2.0 倍更快（325s 降至 159s），热启动约 1.3 倍更快（134s 降至 107s）。峰值内存冷缓存减少 38%（24.1 GB 降至 15.0 GB），热缓存减少 28%，磁盘缓存缩小 14%。
- 🔄 **跨部署缓存**：标记为 `'use cache: remote'` 的函数在代码和依赖未变时可读取上一部署的缓存；Turbopack 会扫描函数本身、依赖代码和读取的环境值来生成缓存键。缓存仍会过期和重新验证，任一传递依赖或环境值变化即停止复用；动态访问 `process.env[variable]` 或 `parseConfig(process.env)` 等无法完全确定依赖时，回退到部署专属缓存键。
- 📊 **构建期分析**：新增 `next build --analyze`，可在正常生产构建的编译阶段直接生成 bundle 报告，无需额外二次编译，并保证报告中的 JavaScript、CSS 和 source map 与生产部署一致；原有 `next analyze --output` 会将报告写入 `.next/diagnostics/analyze`。
- 🛠️ **缓存清理**：Turbopack 的垃圾回收器在 16.5 中默认启用，此前在 16.4 以实验性 `turbopackGc` 标志提供；启用后缓存只随应用规模增长，而不随修改次数增长，以保持长时间开发会话中的重建速度。
- 🔍 **请求洞察**：实验性 Request Insights 通过 `experimental.requestInsights: true` 启用，`next dev` 会在内存保留最近 500 个请求，DevTools 可查看编译、模块加载、数据获取和渲染耗时；文中示例显示一次 metadata 获取占 3.65 秒请求中的 3.53 秒。编码代理可借助 `next-performance` 技能复现请求并读取时间线，或用 `next-bundle-optimizer` 检查路由 JavaScript。
- 🔗 **按链接预取**：`<Link prefetch="navigation">` 会预取目标页面的全部可缓存内容，包括原本被 `await navigation()` 延后到点击时才加载的内容；适合“Next unread”这类用户很可能点击的单个链接，进入视口后即预取完整会话，点击时内容已就绪。
- 🔄 **CI 自动升级**：`next upgrade --ci` 会创建 GitHub Actions 工作流，可选择只检查安全公告或检查每个稳定版，并配置 Codex 或 Claude Code 等托管代理，使用 OpenAI、Anthropic、Vercel AI Gateway 密钥或 Claude 订阅；工作流每日检查新版本，命中策略后由代理升级并打开 PR 供审查。
- 🧪 **Go 路由处理器**：实验性原生 Route Handler 支持从 Go 开始：可在 App Router 中与 TypeScript 路由并列添加 `route.go`，Turbopack 将其编译为原生可执行文件并在对应路径提供服务；需 Go 1.24 及以上并启用 `experimental.goRoutes: true`，示例中 `GET /api/hello` 返回 Hello from Go!，编辑后自动重新编译。
- 🛡️ **图像安全模式**：实验性 `experimental.imgOptSafeMode` 为 `next/image` 提供新的优化实现，结合内存安全图像解码器、进程隔离和 Linux `seccomp` 沙箱，降低处理不可信图像的安全风险；若部署平台如 Vercel 已提供图像优化服务，该选项在生产环境可能被忽略。

### [Next.js 中的原生语言 | Next.js](https://nextjs.org/blog/native-languages-in-nextjs)

Next.js 16.5 开始实验性支持在同一个 Next.js 应用内用原生语言编写后端路由，首先落地 Go 的 `route.go` 约定，并启动用 Go 重写 `next start` 服务器的第一阶段；React、TypeScript 和 Node.js 仍是核心，变化在于受益于编译型语言的后端负载不再必须拆成独立服务、独立构建管线和独立部署拓扑，同时官方基准显示 Go 路由可显著降低 CPU 开销。

- 🧪 **实验支持**：Next.js 16.5 推出实验性原生语言支持，首个落点是 Go 的 `route.go` 约定和 Go 版 `next start` 服务器；React、TypeScript、Node.js 仍是核心，原生语言用于受益于编译型语言的后端负载。
- 🧭 **选型理由**：Go 编译速度快以保持 `next dev` 迭代，`net/http` 是稳定且无需额外 Web 框架的标准库，静态链接二进制契合 `next start` 和 `output: 'standalone'`，内置交叉编译为未来多架构部署留出路径，网络栈和低内存占用适合应用路由与生产服务器。
- 🧩 **路由约定**：启用 `experimental.goRoutes` 后，可在 `app/` 任意位置添加 `route.go`，使用 Go 标准库 `net/http`；顶层声明 `GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`HEAD`、`OPTIONS`，函数签名为 `(w http.ResponseWriter, r *http.Request)`；`HEAD` 回退到 `GET`，`OPTIONS` 自动生成 `Allow`，未匹配方法返回 405。
- ⚙️ **动态路由与流式**：用 `r.PathValue("id")` 或生成的 `ParamValues(r, "slug")` 读取动态段，catch-all 段使用 helper；用 `http.Flusher` 流式响应，用 `r.Context().Done()` 检测客户端断开；每个路由目录按普通 Go 包编译，支持同目录 `.go` 文件、本地和 `internal` 模块导入、`go:embed`。
- ⚡ **构建与开发**：`next dev` 使用本地 Go 工具链（Go 1.24 或更新版本在 PATH 中）逐路由编译，Turbopack 跟踪 `route.go`、同目录文件、本地包、模块元数据和嵌入资源，变更时只重编译修改的路由并复用缓存；`next build` 将所有 `route.go` 目录编译成单个共享 Go 可执行文件，`next start` 运行时不需要 Go；不使用 Go 路由的应用不需要安装 Go；`route.go` 中可声明 `const MaxDuration = 30`，由 Turbopack 静态解析而不执行应用代码。
- 📈 **CPU 基准**：在生产工作负载的 200 请求基准中，累计活跃 CPU 时间从 `route.ts` 的 23.412s 降到 `route.go` 的 4.546s，减少 81%，达到 5 倍以上降幅。
- 🔄 **Go 版 next start**：第一阶段重点是直接调用 `route.go`：Go 服务器持有公开端口、接收应用路由表，将匹配的 Go 请求直接发给 Go 而不经过 Node.js，同时把 React 渲染和 TypeScript/JavaScript 路由转发给 Node.js；可用 `next start --experimental-new-server` 试用。
- 📊 **服务器基准**：早期基准中，从 Go 版 `next start` 直接调用 Go 而非经 Node.js 转发，使吞吐从 5,956 req/s 提升到 25,818 req/s（4.3 倍），p99 延迟降低 59%，每请求 CPU 降低 37%；Node.js 仍处理的请求当前会多一次代理跳转，团队先保证与现有 `next start` 行为一致。
- 🏢 **自托管与 Adapters**：`route.go` 和 Go 版 `next start` 支持 `next start` 与 `output: 'standalone'`；standalone 构建会复制编译后的 Go 可执行文件并保留权限，生产环境无需安装 Go 工具链；基于 16.2 稳定的 Adapter API 设计原生运行时支持，具体契约尚未确定，将在 `route.go` 稳定前最终确定。
- ⚠️ **当前限制**：实验阶段要求 `next dev` 和 `next build` 在 PATH 中有 Go 1.24 或更新版本，且需要 Turbopack（不支持 Webpack）；Go 路由始终动态执行，不支持 ISR、`generateStaticParams`、`output: 'export'`；React 渲染、Server Actions 和 TypeScript/JavaScript 路由继续运行在 Node.js 上；构建时禁用 CGO，按构建主机的 OS 和架构编译。
- 🔮 **后续计划**：计划加深框架内的原生集成，从 Go 扩展到 Rust 等更多原生语言，继续用 Go 重写 `next start`，逐步接管路由、静态资源服务、ISR 和缓存，使自托管应用即使不使用 Go 路由也能降低服务器开销，并最终确定 Adapters API 的原生运行时契约。

### [Node.js — 2026 年 12 月 9 日星期三安全版本发布](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)

Node.js 项目计划在 2026 年 12 月 9 日或之后不久为 26.x、24.x 和 22.x 发布安全版本，修复安全漏洞，三个版本线的最高严重级别均为 HIGH；同时提醒 EOL 版本总会受影响，应使用受支持的新版本，并提供了商业支持、漏洞报告和订阅渠道。

- 🚀 **安全版本**：将发布 26.x、24.x 和 22.x 的新版本，时间定于 2026 年 12 月 9 日或之后不久，用于修复安全漏洞。
- 🛡️ **严重级别**：26.x、24.x 和 22.x 三个发布线修复的最高严重级别问题均为 HIGH。
- ⚠️ **EOL 提醒**：安全版本发布时 End-of-Life 版本始终会受影响，应按照 Release Schedule 使用最新的受支持版本。
- 🏢 **商业支持**：超过 Maintenance LTS 阶段的版本可通过 OpenJS Ecosystem Sustainability Program 合作伙伴获得商业支持。
- 🔗 **报告与订阅**：安全政策和漏洞报告流程见 Node.js 安全页面及 SECURITY.md，可订阅 nodejs-sec 邮件列表获取安全漏洞和安全版本更新。

### [获取失败](https://www.vlt.io/blog/vlt-1-9)

无法总结：获取内容失败，状态码 429。

### [Storybook 11](https://storybook.js.org/blog/storybook-11/)

Storybook 11 于 2026 年 12 月发布，核心转向 agent experience，把 Storybook 从面向人类开发者的 UI 工作坊扩展为人类与 coding agent 共享的 UI 工作坊。它通过官方 skills 和无头 CLI 让 agent 读取组件文档、编写 stories、在真实浏览器中测试并汇总 UI 变更供人工审查，同时以 CSF 4 提升 stories 的类型安全，扩展多框架 docgen，并带来 29% 包体缩减和最高 19 倍上下文交付提速。

- 🚀 **正式发布**：Storybook 11 发布，定位为人类与 agent 共享的 UI 工作坊，重点提升 agent experience；新增官方 skills、无头 CLI、CSF 4 类型安全 stories、agent-ready docgen 和 UI review 页面。
- 🧩 **Agent 工作流**：通过 skills 串联工作流：`component-docs` 读取组件、类型、API 和 stories；`write-stories` 写入状态、变体和 play 函数交互；`test-stories` 在真实浏览器运行组件测试与无障碍检查；`ui-review` 汇总变更供人工审查。
- 📊 **效果基准**：基于 650 次运行、Opus 5 在多个场景中的测试，使用 Storybook skills 复用设计系统组件的错误率约 4%，无 skills 对照组约 8%，错误减半，可减少返工。
- 🛠️ **无头 CLI**：新增 `storybook tools` 命令，例如 `npx storybook tools docs list` 和 `docs show --id`；仅在需要浏览器时连接 dev server，多数操作近乎即时，可组合成自定义 skills、脚本和 UI 工具。
- 🛡️ **CSF 4**：采用工厂函数模式，`preview.meta` 与 `meta.story` 提升类型安全并减少样板代码；addons 可扩展类型 schema，例如 a11y 参数可获得类型；运行 `npx storybook automigrate csf-factories` 升级，旧版 CSF 仍受支持。
- 📚 **Docgen 覆盖**：Agent-ready docgen 支持 React、Vue、Angular、Web Components、Svelte；社区已为 Astro 增加支持；基于 MDX 和 CSF 开放格式，组件文档和 stories 不被专有工具锁定。
- ⚡ **包体与上下文**：包体积比上版缩小 29%，上下文交付速度相比 v10 最高提升 19 倍。
- 🔍 **UI 审查页**：一次查看 agent 改动涉及的所有 UI 状态；变更分组并摘要，点击 story 可用完整工具栏和 addon 面板打开；测试已跑完后，人工可聚焦视觉影响。
- 🔄 **安装与并行**：新项目自动安装 skills，升级项目会提示安装；也可从 skills.sh、Claude Code 和 Codex 插件获取；skills 无需先手动启动 Storybook，可与 git worktree 并行的多个 agent 协作；MCP server 仍受支持。
- 🌐 **社区生态**：Storybook Astro 支持 `.astro` 组件、Astro islands 和完整 skills 工作流；WebStorm Storybook Connect 支持浏览和搜索 stories、跳转源码、同步选中项，并用 skills 找出缺 stories 的组件；Swatchbook 将 DTCG token 文件变成可交互文档，支持预览、解析值、CSS 变量名、别名链和主题或品牌切换。
- 🗓️ **升级方式**：现有项目运行 `npx storybook@latest upgrade`，新项目运行 `npm create storybook@latest`；automigrations 处理多数破坏性变更和可选升级，并提示必须手动修改的内容。
- 🔮 **后续计划**：继续研究如何为 agent 调优上下文，包括信息取舍、token 成本和输出质量；让 agent 以无头方式探索组件并抓取 DOM、CSS、无障碍树和图像快照；11.x 将把官方工具和 skills 带到 React Native，并计划扩展功能与无障碍测试支持。

### [Motion（原 Framer Motion）：JavaScript 与 React 动画库](https://motion.dev/)

Motion（前身为 Framer Motion）是面向 React、Vue 和 JavaScript 的免费开源动画库，强调小体积 API 与表达力，覆盖布局、手势、滚动、弹簧、退出、3D 和硬件加速动画；同时通过 Motion+ 提供 Motion UI 组件、示例教程、可视化编辑、AI Kit 与性能诊断工具，并获 Framer、Cursor、Figma 等团队采用和赞助。

- 🚀 **安装与定位**：Motion 前身是 Framer Motion，免费开源，支持 React、Vue 和 JavaScript；安装入口为 `npm install motion && npx motion-ai`，强调 Learn once, build anything。
- 🧩 **布局动画**：通过 `layoutId` 对尺寸、位置和顺序变化做快速 transform 动画，可跨组件衔接；`AnimatePresence` 让组件保留到退出动画结束后再移除。
- 🎨 **手势动画**：提供 press、hover、drag 等手势，按压支持键盘，hover 忽略触摸，drag 支持惯性抛出；`whileHover`、`whileTap`、`whileDrag` 可直接声明状态动画。
- 🔄 **滚动联动**：`useScroll` 可把任意值绑定到滚动进度，优先使用浏览器 `ScrollTimeline`，在条件允许时获得平滑的硬件加速滚动效果。
- ⚡ **弹簧物理**：`useSpring` 以 stiffness、damping、mass 参数模拟带速度的物理弹簧，目标中途移动时仍保持流体感。
- 📦 **体积与性能**：mini `animate` 函数起步约 3.2kb，`LazyMotion` 支持按需加载功能；多数动画运行在浏览器动画引擎上，JavaScript 繁忙时仍保持流畅。
- 🧪 **3D 动画**：可用与 DOM 相同的 springs 和 timelines 驱动 Three.js 的 mesh、材质和 shader uniforms。
- 🏢 **Motion+**：Motion+ 提供可访问的 Motion UI 组件，可通过 CSS、AI 或 shadcn 适配现有设计，并包含完整示例库、教程、可视化编辑和 AI Kit。
- 🛠️ **性能诊断**：Performance Doctor 通过代码分析和本地运行时审计发现并修复慢动画；示例中展示布局抖动、将动画 width 改为 `scaleX` 等修复建议。
- 🎯 **可视化编辑**：Motion Studio 可在真实网站中通过可视化时间线调整 timing、easing 和 springs，并把改动一键发送给本地编码 agent 实现。
- 🔗 **生态合作**：Framer、Cursor 和 Figma 使用 Motion 并资助其开发；Framer 站点大量使用 Motion，Cursor 提供一键在 AI 中打开示例，Figma 关注代码导出稳定性。
- 🗓️ **版本动态**：更新日志列出 2026 年 12 月 8 日的 `15.0.2` 和 `6.1.0`，以及 12 月 4 日的 `15.0.1` 和 `6.0.0`。

### [发布 v1.4.0 · rolldown/rolldown · GitHub](https://github.com/rolldown/rolldown/releases/tag/v1.4.0)

Rolldown 发布 v1.4.0 小版本（2026-12-02），新增实验性 `import defer` 延迟模块求值，并调整多项默认行为：移除 `experimental.nativeMagicString`、对不同版本的内置插件报错、让重复 `require()` 同一打包后的 ES 模块返回同一对象。此次更新还带来持久化扫描缓存、输出 `immutable` 暴露、若干缺陷修复和性能优化，升级前需重点检查破坏性变更。

- 🧪 **实验性 import defer**：通过 `experimental.importDefer` 启用 `import defer` 与 `import.defer()`：模块照常打包，但首次访问其命名空间时才求值；关闭选项时会编译为普通导入并告警，遇到暂无法延迟的模式也会告警并说明原因。开发模式和 Vite 暂不支持。
- ⚠️ **移除 nativeMagicString**：`experimental.nativeMagicString` 已移除，Native MagicString 始终启用，且 `meta.magicString` 现在也可在 `renderChunk` 钩子中使用；配置中需删除该选项以避免无效选项警告。
- 🛡️ **内置插件版本校验**：来自不同 Rolldown 版本的内置插件现在会抛出 `BUILTIN_PLUGIN_VERSION_MISMATCH`，同版本副本创建的插件可正常工作；由 `rolldown` 1.3.4 或更早版本创建且不带版本信息的插件仍会被忽略。
- 🔄 **require 返回同一对象**：对同一打包后的 ES 模块重复调用 `require()` 现在返回同一对象，匹配 Node.js、Rollup 和 webpack 行为；此前每次调用都会创建新对象。
- ⚡ **持久化扫描缓存**：新增实验性持久化扫描缓存，并包含多项性能优化，如并行写输出文件、每个目录只创建一次、减少 JS 插件钩子单次调用开销，以及让已获取的懒加载路由不参与全量构建。
- 📦 **输出 immutable 暴露**：在 chunks 和 assets 上暴露 `immutable`，并修复 `generateBundle` 修改内容后 `immutable` 丢失的问题。
- 🔧 **工具链接口增强**：类型中暴露 `TransformExtraOptions`；Vite 的 dynamic import vars 插件支持 import attributes，import glob 插件新增 `with` 选项，并修复模板字面量形式的 `import` 与 `query` 选项读取等问题。
- 🐛 **缺陷修复**：修复 `import defer` 模块求值顺序、代码分割中的未决顶层 await、HMR 阶段缺少快照、CommonJS 与动态导入绑定、`__proto__` 处理、watch 的 `closeBundle` 调用时机等多类问题。
- 📚 **文档与限制**：文档明确不支持 ES5 输出，并补充无副作用模块行为、CJS 模块中的 `define`、MagicString 属性与方法 JSDoc；`experimental.importDefer` 仍属实验功能。

### [发布 @sveltejs/kit@3.5.0 · sveltejs/kit · GitHub](https://github.com/sveltejs/kit/releases/tag/@sveltejs/kit@3.5.0)

SvelteKit 3.5.0 于 12 月 4 日发布，重点增加对 TypeScript 7.1+ 与 `tsrs` 的类型生成和 `tsconfig.json` 校验支持，同时修复页面预加载遗漏静态 chunk/CSS、Firefox 中 await 远程函数触发的 `window.fetch` 误报，并升级 `devalue` 至 6.0.4。

- 🚀 **版本发布**：`@sveltejs/kit@3.5.0` 发布，包含 1 项 minor 和 3 项 patch 变更。
- 🧩 **TypeScript 支持**：新增对 TypeScript 7.1+ 和 `tsrs` 的支持，用于生成类型并校验 `tsconfig.json`。
- 🐛 **预加载修复**：当另一处导入先动态到达某模块时，页面预加载现在仍会包含其静态导入的 chunk 与 CSS。
- 🛡️ **Firefox 误报修复**：在 `load` 中 await 远程函数时，Firefox 不再产生误报的 `window.fetch` 警告。
- 📦 **依赖升级**：将 `devalue` 升级至 6.0.4，属于维护性变更。

### [Preact 11.3.0 版本发布 · preactjs/preact · GitHub](https://github.com/preactjs/preact/releases/tag/11.3.0)

Preact 11.3.0 已作为 Latest 版本发布，主要增强 `preact/debug` 对非法嵌套 HTML 的警告，修复 `style` 值切换、`useId` 在重复 `render()` 与 Suspense 边界中的一致性、Suspense 卸载竞态、vnode 循环引用泄漏、DOM cursor 有效性和 cleanup 时序，同时补齐类型并减小包体。

- 🚀 **正式发布**：Preact 11.3.0 作为 Latest 版本发布，更新覆盖核心、hooks、compat、debug 和类型，面向现有 Preact 用户升级。
- 🧩 **HTML 嵌套警告**：在 `preact/debug` 中根据 HTML 解析器对 SVG 和 MathML 命名空间的规则，对深层非法 HTML 嵌套结构发出警告，涉及 #5358、#5426。
- ⚡ **样式修复**：修复 `style` 值在 `0` 和空字符串之间切换时未正确应用的问题，涉及 #5365。
- 🔑 **useId 一致性**：`useId` 计数器在同一容器的重复 `render()` 调用间保持，且每个 Suspense 边界拥有独立计数器，避免乱序解析导致 id 不匹配，涉及 #5370、#5402、#5423。
- 🔄 **Suspense 清理**：跳过在 Suspense 边界解析前已卸载的挂起组件，并在排队的重渲染前运行已卸载组件的 cleanup，涉及 #5375、#5416。
- 🛡️ **内存与 DOM 安全**：防止旧 vnode 通过循环引用泄漏，并在重排子节点卸载其指向节点时保持 DOM cursor 有效，涉及 #5406、#5422、#5424。
- 📦 **类型补全**：compat 声明 `isElement` 并收窄 `isValidElement`，`ToggleEvent` 增加 `source`，补充 toggle、dialog、command 捕获事件、DOM 事件与属性，修复 `use()`、`useDeferredValue()`、`useImperativeHandle()`、`findDOMNode()`、`Children.map/forEach` 等类型，并支持 `<input type>` 接收多种输入类型的 signal，涉及 #5363、#5368、#5387、#5391、#5417、#5418、#5419、#5425。
- 📈 **性能优化**：通过一系列改动减小 core、hooks 和 compat 的包体与运行开销，涉及 #5376 至 #5383 及 #5412 至 #5414。

### [面向两台计算机的 WebGPU](https://wcandillon.dev/articles/webgpu-for-two-computers)

文章从 Dan Abramov 的“React for Two Computers”与“closures over the network”出发，把 CPU 与 GPU 视作两台通过网络总线相连的计算机，设想 JavaScript 最初诞生在 GPU 上的平行宇宙，并据此讨论如何用单一 TypeScript 程序消除 CPU/GPU 与多个 compute pass 之间的边界。作者在开发 Redraw 时受此启发，实现 Rétine 概念验证编译器，以 "use gpu" 指令标注执行位置、用 JSX 表达延迟调用，将闭包序列化为数据并在 GPU 端重建，同时按 tile 过滤绘制对象以降低逐像素开销。

- 🧠 **核心类比**：文章将 CPU 与 GPU 的边界类比为 Dan Abramov 提出的“closures over the network”，认为分布式 GPU 编程与客户端/服务器分布式编程面临相似问题：函数需要跨边界传递，并且只能保留物理定律决定的边界。
- 🎨 **平行设想**：文章设想 2003 年 Khronos Group 将 JavaScript 定为默认着色语言 `JSSL`，JavaScript 最初诞生在 GPU 上；示例中普通 JavaScript 函数可直接通过 `ComputePipeline` 调度到 GPU。该设想中的首个示例在现实里可借助 `TypeGPU` 与 `tsover` 近乎逐字运行，但后续传递函数列表则暴露 WGSL 无函数值的限制。
- 🧩 **闭包跨总线**：在现实 WGSL 中函数不是值，因此 `circle({ center, radius })` 这种 CPU 绑定 props、GPU 绑定 `pos` 的函数必须序列化为数据：一个 `$closure` 标签加捕获值，例如 `{ $closure: 1, c, r }`，再在 GPU 端自动重建为对应函数调用。
- ⚙️ **两个语法工具**：`"use gpu"` 回答函数在哪里运行，JSX 回答调用何时发生；`<Drawings drawings={tiled} />` 是 Dan 所说的 potential function call，即把调用写成数据交给下一 pass 执行，CPU 到第一个 pass 也使用同样机制。
- 🔄 **跨 pass 分段**：通过 defunctionalization，每个阶段固定一部分参数并把剩余调用交给下一阶段；`Tile` 固定该 tile 可见的 `drawings`，把像素参数留给 `Drawings`，从而把 CPU、GPU pass 1、GPU pass 2 串成多阶段程序。
- 🎯 **tile 过滤**：在 16×16 像素 tile 的第一 pass 中，用 `touches(shape, tile)` 以 `shape((tile + 0.5) * TILE) < TILE * 0.71` 判断形状是否可能覆盖该 tile，只保留相关 `drawings`；第二 pass 每像素只评估所属 tile 保留的形状，避免全量逐像素计算。
- 🛠️ **Rétine 实现**：作者写了概念验证编译器 `Rétine`，把单个 TypeScript 程序编译为 CPU 端 JavaScript 和每个 compute pass 的 WGSL 模块；依赖 `tsover` 的运算符重载，使 TypeScript 中可写 `Vec2` 运算和 `vec2`、`color` 等 GPU 风格代码。
- ⚠️ **定位与限制**：`Rétine` 被明确定位为 proof of concept，用于探索 GPU 编程中可消除的边界；文章重点在验证“指令 + JSX + 闭包序列化”这套抽象能否支撑跨 CPU、GPU 和多 pass 的单一程序，而非宣称成熟产品化。

### [面向两台计算机的 React — overreacted](https://overreacted.io/react-for-two-computers/)

Dan Abramov 于 2025 年 4 月 9 日发布《React for Two Computers》配套笔记，以“两台计算机”的思想实验解释 React Server Components：把程序拆成彼此隔离的 Early 与 Late 运行时，用标签表示潜在调用、用引用跨网络加载代码，并把组件执行拆成先“思考”后“执行”的两个阶段。文章还演示了 Early/Late Components 的序列化、引用加载与组合方式，并在结尾讨论 directives、数据获取、流式执行、状态和缓存等后续方向。

- 🧩 **双运行时模型**：Early 与 Late 是两个隔离的运行时，不共享状态或全局变量；Early 只能把剩余代码和所需数据作为残差信息传给 Late。这对应客户端/服务端拆分，但不必与既有 server/client 概念一一对应。
- ⚙️ **标签即潜在调用**：标签不是立即执行的函数调用，而是由 `{type, props}` 表示的蓝图或调用数据，可被解释器延后、拆分或异地物化；函数调用关注按序执行，标签关注结构。
- 🧠 **组件与原始操作**：Components 用大写名，接受并嵌入标签而不内省参数，可任意顺序执行；Primitives 用小写名，会内省参数如 `alert`、`concat`、`prompt`，必须 inside-out 求值并最后由 `perform` 一次性执行。
- 🔄 **跨时间闭包**：把一个函数拆成两段执行可返回剩余代码与闭包数据；将数据 `JSON.stringify` 后嵌入代码发送到另一台机器，第二台机器看到的是预计算值，形成 closure over the network。
- 🌐 **import tag 与 import rpc**：`import tag` 只引用 Late 世界代码而不把其加载进当前世界，适合无回传的潜在调用；`import rpc` 用于跨网络调用并有返回和错误，但需要双向通信。文中为思想实验发明的语法，后文暗示可用 `'use client'`/`'use server'` 等 directive 替代。
- 🧪 **Early/Late Components 执行**：Early Components 由 `interpret` 先溶解，输出只含 Primitive 字符串和类似 `'/src/Clock.js#Clock'` 的 Late 引用，可 `JSON.stringify` 传输；Late 端 `JSON.parse` 时用 `loadReference` 加载引用，再 `interpret` Late Components，最后 `perform` 生成 DOM。
- 🏢 **组合与包装**：Late 组件不能直接调用 Early 函数；可行方式是用 `import tag` 引入 Late 的 `Donut` 组件，让 Late 组件包裹 Early 已计算好的 children，从而用 Late 的 `prompt` 和样式包裹 Early 的 `Clock` 内容，避免额外网络调用。
- 📈 **后续优化方向**：结尾列出 Poison Pills 防止错误世界导入、把标记放在 export 旁的 directives、Early 世界异步数据获取、以带洞的线格式流式执行、Late 组件状态化、Server 端同时跑 Early/Late 做初始 HTML、以及 Cache world 和静态生成等方向。
- 🚀 **工具支持**：文末提到 Parcel 最近已支持 React Server Components，可作为不想使用框架时体验真实实现的入口。

### [Rétine 游乐场](https://wcandillon.github.io/retine/examples/pond)

总结失败：模型未返回符合格式的摘要。

### [你和你的智能体都该了解的 DevTools 追踪小痛点 - Web Performance Calendar](https://calendar.perfplanet.com/2026/devtools-papercuts/)

Chrome DevTools 和 Chrome DevTools Protocol 在采集 trace 或提供调试能力时，会引入可观的自身开销，使 `setTimeout`、DOM 插入、`AbortError`、`console.log`、首次点击以及网络请求等看起来比真实情况慢数倍到近百倍，从而误导人类和 AI agent 去优化并不存在的性能问题。作者基于同一台 M4 Pro MacBook 和 Chrome 158 复现并量化了这些「papercuts」，给出关闭相关开关、调整 CDP 调用顺序或改用外部网络整形等规避方法，并把清单整理成可供 agent 使用的 skill。

- 🐛 **setTimeout 虚高**：在 DevTools 捕获的 trace 中，`setTimeout` 等调用因栈回溯收集显得贵 6-26 倍；测量时应关闭 DevTools，或在 CDP 中关闭异步调试栈并省略 `disabled-by-default-devtools.timeline.stack`。
- ⚙️ **失效追踪开销**：开启 Invalidation tracking 会让 `appendChild`/`removeChild`/`insertBefore` 贵 11-21 倍，而该设置没有「(slow)」提示；除非需要分析样式失效原因，否则应关闭，CDP 中省略 `disabled-by-default-devtools.timeline.invalidationTracking`。
- ⚠️ **Runtime.enable 放大 AbortError**：`Runtime.enable` 让 V8 额外收集错误栈，100 层递归下 `abort()` 中位数从 1.91 µs 升到 13.55 µs（约 7.1 倍）；设置 `Runtime.setMaxCallStackSizeToCapture({size: 0})` 可回到 1.80 µs。
- 💻 **console.log 虚高 13 倍**：启用 `Runtime.enable` 后，V8 会包装 console 参数并发送 `Runtime.consoleAPICalled` 事件，即使无人消费，记录带对象的短消息中位数从 1.41 µs 变为 18.55 µs；热循环中建议改用 User Timing 标记。
- 🔍 **DOM 快照副作用**：`DOM.getDocument({depth: -1})` 会让 Blink 追踪这些节点并为新插入的子节点构建 protocol object，同级插入中位数从 0.16 µs 升到 0.78 µs（约 4.9 倍）；应在采集完目标数据之后再抓快照，或另开一个全新 target 测量。
- ⚡ **首次点击虚高 89 倍**：原始 CDP trace 中，`Tracing.start` 后立刻点击会触发 V8 CPU profiler 初始化，在含 1 万个已编译函数的页面上点击到处理延迟为 26.83 ms，而带 Performance 面板预热仅 0.30 ms；可先执行 `(async function(){ await 1; })()` 并等待响应再开始计时。
- 🌐 **限速吞掉 H2 优先级**：`Network.emulateNetworkConditions` 把下载预算大致均分给待处理请求，高优先级关键请求仅 1.00× 加速；而按 urgency 调度的 HTTP/2 服务器可达 3.84×（963 ms → 251 ms）。测试优先级时应关闭 CDP 限速，改用依据 Chrome `Priority` 头调度的 TLS/HTTP/2 服务器，并支持 `PRIORITY_UPDATE` 帧。
- 📊 **模拟延迟掩盖后端优化**：CDP 把 latency 当作请求发出到收到响应头的最短时间：服务端 55 ms 延迟在无限速时耗时 57.2 ms、限速 100 ms 时为 105.4 ms，去掉 55 ms 服务端工作只省 0.2 ms；需要固定 RTT 时应使用 Chrome 之外的网络整形工具。
- 🔧 **请求拦截的固定开销**：`Fetch.enable` 会暂停每个匹配请求直到客户端放行，30 个请求从 14.8 ms 增至 21.0 ms（约 1.42 倍），若 handler 等 5 ms 再继续则达 208.0 ms（约 14.05 倍）；仅需观察流量时用 `Network` 事件，必须拦截时只匹配要修改的请求。
- 🧠 **模型已知的坑**：调试器可能把优化后的 Wasm 换成可单步版本（约 2 倍慢），DevTools 取 trace 前会停用调试器但 CDP 不会；Coverage 精确收集会让 V8 丢弃优化代码，循环可慢 10 倍；CPU 限速不影响 Worker；Playwright 的 `page.route()` 会禁用 HTTP 缓存，其 Chromium 启动参数禁用了往返缓存。
- 📦 **可复现资料**：作者把清单整理成 `kurtextrem/devtools-papercuts` skill 供人和 agent 使用；所有数字来自同一台 M4 Pro MacBook 与 Chrome 158，仓库内含可复现脚本，并欢迎社区补充更多条目。

### [问卷调查与表单管理软件 - SurveyJS](https://surveyjs.io/?utm_source=jsweekly&utm_medium=email)

SurveyJS 提供一套面向客户端调查与表单管理的开源 JavaScript UI 组件，覆盖表单渲染、拖拽创建、数据看板和 PDF 生成，并通过 JSON schema 串联设计、填写、分析与导出。其核心价值是自托管与完整数据所有权：前端库可接入任意后端，支持 React、Angular、Vue 3 和 Vanilla JS，同时提供无障碍、离线、白标主题、自定义输入与校验、AI 辅助等能力。

- 🧩 **组件矩阵**：四个组件分工明确：`Form Library` 渲染动态表单并收集回答；`Survey Creator` 拖拽生成 JSON schema；`Dashboard` 读取 schema 展示结果；`PDF Generator` 将表单渲染为可编辑或预填 PDF。
- ✅ **开源前端**：所有 SurveyJS 库均开源并托管于 GitHub，支持 React、Angular、Vue 3、Vanilla JS；SurveyJS 只负责前端，不存储、访问或追踪数据，表单与回答保留在自有数据库。
- 🎨 **拖拽创建**：`Survey Creator` 是白标拖拽式表单构建器，自动生成描述结构、布局、样式和行为的 JSON schema，支持主题编辑器、条件逻辑与分支、默认值和计算，无需编写代码。
- 📊 **数据看板**：`Dashboard` 解析 SurveyJS JSON schema 识别数据类型，以交互式图表和表格展示回答；Table View 组件支持客户端或服务端分页与过滤。
- 📦 **PDF 导出**：`PDF Generator` 使用表单 JSON schema 复现布局和内容，拉取 `Form Library` 收集的数据填充 PDF 字段，导出可编辑或预填 PDF。
- ♿ **无障碍**：`Form Library` v2.1.0+ 和 `Survey Creator` v2.2.2+ 完全符合 WCAG、Section 508 和 ARIA，经 Axe® 验证，支持键盘导航、屏幕阅读器和正确的 ARIA 属性。
- 🛠️ **扩展与校验**：支持自定义独立或复合题型并加入 Toolbox，可扩展内置题型或集成 Angular、React、Vue 3 组件；除内置客户端校验外，可用 JavaScript 函数和事件处理器实现自定义客户端规则与服务端检查。
- 🔄 **离线优先**：SurveyJS 可完全离线工作，调查、主题和回答本地存储，离线时创建、编辑和收集数据，恢复联网后自动同步，形成 local-first 体验。
- 💡 **白标主题**：四个组件共享设计令牌和可复用主题，内置或自定义主题，并可应用 Bootstrap、Material UI、shadcn/ui 主题适配器，减少自定义 CSS。
- 🧠 **AI 辅助**：可通过 API 集成 AI，实现自然语言生成表单、翻译和内容建议；用户输入“创建反馈表”即可得到结构化表单及其 JSON schema。
- 🔑 **许可模式**：`Survey Creator`、`PDF Generator`、`Dashboard` 采用一次性开发者许可，可永久使用；含 12 个月免费维护及该期间发布版本的永久权利，续费用于延长维护 12–24 个月，无最终用户、实例或应用额外许可。
- 📈 **无用量上限**：不限管理员、受访者、表单数量、月提交量、文件上传或所用功能；所有表单和回答存储在自有数据库。
- 🏢 **合规自托管**：面向保险、医疗、市场研究、教育、HR、电商、金融等行业，自托管可控制数据流并满足 HIPAA、FERPA、GDPR 等隐私合规要求，避免第三方 SaaS 锁定。
- ⚠️ **前后端边界**：SurveyJS 不提供后端、数据存储或用户管理；审批流、数据存储、处理和认证需在自有服务器实现，官方提供后端集成示例和文档。

### [WebAssembly 从零开始](https://wasmgroundup.com/)

该文以 A WebAssembly Interpreter - Part 2 为入口推介一本动手型 WebAssembly 学习书，核心是通过用 JavaScript 与 Ohm 编写编译器来理解 Wasm 的低层细节：把玩具语言 Wafer 编译为 WebAssembly 1.0 模块，以编译器项目降低理解指令集、二进制模块格式和安全模型的门槛。

- 📚 **实践型教程**：全书含 15 章技术内容和 2 章附加内容，每个章节里程碑都提供完整源码与测试，代码采用 MIT 许可，可用于自己的项目。
- 🧩 **教学路径**：从手工构造字节码和模块开始，逐步编写编译器；使用面向 JavaScript 的解析工具包 Ohm 处理语法解析，重点放在 WebAssembly 而非解析器细节。
- 📦 **Wafer 编译器**：读者会实现 Wafer 语言到 WebAssembly 的编译器，示例代码包含 `extern func setPixel`、`print`、`while` 循环和 canvas 绘图，最终生成 Wasm 模块。
- 🛠️ **模块生成库**：书中展示用于生成 WebAssembly 1.0 模块的 `@wasmgroundup/emit.js` 库片段，包括 `section`、`vec`、`functype` 以及 `SECTION_ID_TYPE` 等二进制模块构造接口。
- 🎯 **覆盖范围**：内容包括 WebAssembly 是什么及独特性、在 JavaScript 中实例化模块并调用函数、二进制模块格式、数值指令/内存访问/控制流等指令集、与外部世界交互以及安全模型。
- 📖 **目标读者**：主要面向有经验的程序员；无需编译器经验，但需至少中级 JavaScript，最好熟悉多门语言；对不熟悉的重要主题提供可选 `deep dive` 内容。

### [错误](https://wasmgroundup.com/book/WebAssembly_from_the_Ground_Up.pdf)

无法总结：获取内容时出错 - ('Connection broken: IncompleteRead(966656 bytes read, 12688717 more expected)', IncompleteRead(966656 bytes read, 12688717 more expected))

### [Miro 如何在 30 个工作日内摆脱 12 年之久的 Angular.js 遗留系统](https://miro.com/articles/engineering/how-miro-got-rid-of-angular-in-thirty-working-days/)

Miro 高级工程师 Ahmed El Gabri 在 2026 年 7 月 1 日至 9 月 2 日间，用约 30 个工作日、56 个合并 PR 和一名工程师配合编码代理，把已停止安全维护的 Angular.js 1.8.2 从约 700 万行的 Web 客户端中移除，引用数从 166 降到 0，并删除运行时、类型、构建配置、React/Angular 双向桥和扫描器等残留。文章强调，成功关键不是让代理自由写代码，而是用单调下降的计数闸门、依赖排序、逐项人工审查、功能开关和对抗式验证，把迁移做成半自主工程，从而改变长期被产品路线图挤压的迁移经济学。

- 🚀 **完成移除**：Angular.js 1.8.2 自 2014 年首个提交就存在，官方于 2021 年 12 月 31 日停止支持；迁移后客户端不再加载框架 chunk 来渲染看板，最后合并发生在 2026 年 9 月 2 日，50 多名工程师参与 PR 审查。
- 🧩 **六年僵局**：React 新功能与双向桥让 React 可渲染 Angular.js 组件、Angular.js 也可渲染 React 组件，两者长期并存；在约 700 万行 TypeScript monorepo、每天约 11 次部署的环境里，专项团队、突击队、新计划和外包都输给产品路线图。
- 🛡️ **计数闸门**：首个 PR 用解析代码的扫描器替代正则统计，按 directives、components、templates、依赖注入注册和包导入分类计数并写入仓库 JSON；pre-commit 与 CI 阻止计数上升，lint 禁止新文件导入 Angular.js，使引用数只能下降。
- ⚙️ **半自主工作流**：代理按依赖顺序领取 epic 任务并开 draft PR，作者逐项审查后才交他人；自写 skill 看守 CI 和端到端测试直至全绿，行为变更必须进功能开关。删除顺序从无依赖代码到共享服务、桥、运行时、构建配置、扫描器，最后清理命名。
- 🧠 **代理强项与对抗校验**：重命名类型、重接导入、删除注册在编译器、linter 或测试可判定对错时进展很快；25 个代理并行梳理六个代码区域后，再由第二组专门证明第一组错误，在动代码前推翻了 19 个“可安全删除”判断中的 10 个。
- ⚠️ **隐藏耦合**：搜索找不到的隐式依赖包括：全视口 div 上无作用的点击监听让 Chromium 把该区域当作触摸目标，移除后会影响看板头部附近点击；wireframe 组件依赖 Angular.js digest 触发重绘；tsconfig 的 types 条目隐式加载 `@types/angular`，删包后四个无关文件构建失败。
- 🎯 **渐进发布**：对无明确 owner、测试薄弱或依赖图看不出行为的剩余功能，React 版本先以 0% 功能开关上线，逐步放量到 100% 并观察错误和客户反馈后才删 Angular.js 版本；作者在事故频道标明回滚开关。端到端测试默认关闭所有开关导致测旧路径，后来用不合并的 canary PR 强制开开关跑全套。
- 📊 **结果与成本**：迁移涉及约 1,101 个文件，新增 19,456 行、删除 27,751 行，净减 8,295 行；期间模型使用约 14,000 美元，估计 80% 到 90% 用于此迁移。完成标准不只是计数为 0，还包括运行时包、`@types/angular`、构建配置、双向桥、扫描器 CI 检查和残留命名全部消失。
- 🐛 **事故与遗留**：过程中只有一次 P3 生产问题，作者立即关闭功能开关缓解，三小时后修复上线；wireframe 迁移到 React 时几乎一比一照搬 Angular.js 架构，虽缩小了发布风险，但已建议该团队后续重写并进入 backlog。
- 🧪 **Oxlint 试验**：早期 ESLint 7 迁 Oxlint 的试点多次失败，lint 在笔记本上约 11 分钟；Claude Fable 5 在 Claude Code 中花两小时做计划，批准后约两个半小时产出首次 CI 即通过的 PR，lint 降到约 90 秒，成为作者相信代理可处理大规模迁移的关键数据点。
- 💡 **经验总结**：作者把项目称为半自主：人设定计划、审查每次变更、与代理结论争论、和代码 owner 沟通并决定上线方式；代理让一名工程师能在本职工作旁持续推进。真正起作用的是不炫技的工程约束：计数只能下降、按依赖排序、机械改动跟随 CI、产品改动跟随放量、对安全删除声明做破坏性验证。

### [CSS 正在吞噬 JavaScript – Kevin Powell | ZurichJS Conf 2026 - YouTube](https://www.youtube.com/watch?v=2JztBKcTULU)

提供的正文仅为 YouTube 页面页脚导航与版权信息，包含新闻室、版权、联系、创作者、广告、开发者、条款、隐私、政策与安全、YouTube 的运作方式、试用新功能及 © 2026 Google LLC，未包含可提炼的技术新闻、产品发布或功能更新正文。

- 📝 **页脚信息**：正文仅列出 YouTube 的导航链接与 © 2026 Google LLC 版权声明，没有可供摘要的文章主体。

### [Sentry 应用指标：最佳实践与用例 | Sentry](https://sentry.io/resources/metrics-workshop/?utm_source=javascriptweekly&utm_medium=paid-community&utm_campaign=metrics-fy27q4-metricsworkshop&utm_content=newsletter-sponsored-link-register)

Sentry 计划于 2026 年 12 月 10 日举办 Application Metrics 实践工作坊，讲解如何把应用指标与 traces、logs、errors 一起埋点和关联，以便用充足上下文筛选、聚合关键信号，从图表尖峰快速定位根因，并通过仪表盘和告警提升可观测性效率。

- 🗓️ **活动信息**：工作坊日期为 2026 年 12 月 10 日，主题标签为 Metrics、Workshop，聚焦 Sentry Application Metrics 与 traces、logs、errors 的联合使用。
- 🧩 **指标选型与属性**：讲解何时使用 counter、gauge 和 distribution，以及如何添加 attributes，从而按用户、地区、release 或 feature flag 进行过滤和分组。
- 🔍 **联合排障**：演示如何从指标尖峰跳转到其背后的具体 traces、errors 和 logs，以更快定位根因。
- 📊 **仪表盘与告警**：说明如何把关键查询固定到仪表盘，并设置 monitor 以在用户之前发现阈值突破或异常。

### [Roblox 如何让在浏览器中加载游戏成为可能 | Roblox](https://about.roblox.com/newsroom/2026/12/how-roblox-made-it-possible-to-load-games-in-browser)

Roblox 于 2026 年 12 月 1 日开始公测一项浏览器直玩技术：有 Roblox 账户的用户可点击链接，在 Chrome 桌面端或 Android 浏览器中运行 Roblox 游戏而无需下载应用，未来数月将扩展到更多浏览器。实现难点不止网络、渲染和内容分发，更在于让基于 20 年 C++ 代码、假定可阻塞等待的引擎适配浏览器和 Wasm 的 run-to-completion 模型；Roblox 最终用 Chrome 的 JSPI 将纤程调度重建在 JavaScript Promise 之上。

- 🚀 **公测发布**：Roblox 面向拥有账户的用户开放浏览器直玩公测，支持 Chrome 桌面端和 Android 浏览器，点击链接即可进入游戏，无需安装应用；更多浏览器将在未来数月支持。
- 🧩 **纤程调度**：引擎把并发从 OS 线程转为用户态 fibers：阻塞时挂起当前 fiber 并恢复另一个，`swap_context` 保存当前 CPU 寄存器到栈、切换栈指针、再加载目标寄存器，每架构仅几十行汇编。
- ⚠️ **Wasm 死锁**：浏览器 JavaScript 和 Wasm 都要求 run-to-completion，而 Roblox 引擎大量 C++ 代码假定可阻塞；首次 Wasm 构建启动时等待 HTTP 返回 config flags，浏览器却要等引擎交还控制权，形成死锁。
- 🧪 **方案取舍**：Asyncify 可让函数暂停恢复，但 Roblox 引擎规模导致代码膨胀和变慢；用 Web Workers 为每个 fiber 分配真实线程可进入游戏，却在 Android 上很快内存耗尽。
- ⚡ **JSPI 原语**：Chrome 的 JSPI 允许 Wasm 调用返回 Promise 的 JavaScript 函数并挂起，Promise resolve 后从原位置恢复；C++ 侧看起来是普通函数调用，成为实现 fiber 切换的核心原语。
- 🔄 **Promise 切换**：通过保存 `suspend` 中 Promise 的 `resolve` 来挂起 fiber，调用 `resolve` 即恢复；C++ 用全局 `__stack_pointer` 维护影子栈，新 fiber 的 trampoline 先暂停，最终用几十行 JavaScript 实现 create、swap_context、destroy。
- 📊 **性能对比**：相比线程后端，JSPI fiber 的上下文切换约 0.18 µs 对 2.6 µs，快 14 倍；创建约 20 µs 对 5 ms，快 250 倍；销毁约 1.3 µs 对 50 µs，快 35 倍；每 fiber 内存约 44 KB 对 3.1 MB，小 70 倍。
- 🐛 **内存泄漏修复**：Chromium 会保留无法再恢复的挂起 JSPI 栈，销毁 fiber 时每个泄漏 17 KB，曾导致 Android 崩溃和 macOS Tahoe 页表项耗尽内核 panic；销毁时用自毁参数最后唤醒 fiber，`swap_context` 返回后执行 `__builtin_trap()` 编译成的 Wasm `unreachable`，强制展开栈回 JavaScript 以释放内存。

### [React 喜欢 Web Components（大多数情况下）](https://marmelab.com/blog/2026/12/03/react-loves-web-components-mostly.html)

React 19 完整支持自定义元素后，Custom Elements Everywhere 评分升至 100%，但测试分数不足以回答设计系统能否以 Web Components 供 React 应用使用。作者用带生命周期日志的自定义元素、视频播放器和纯 React 对照组件做了九个 Chrome/Firefox 实验，结论是 props、重渲染、表单 action、移动播放器和打包基本可用，但自定义事件命名、元素定义顺序、列表排序断连和 SSR/hydration 仍需专门处理；因此适合跨框架共享组件和稳定 widget，服务端渲染与富事件 API 仍宜留在纯 React。

- 🚀 **React 19 支持**：React 19 完整支持自定义元素，Custom Elements Everywhere 评分从低位升至 100%；作者用九个 Chrome/Firefox 实验验证设计系统以 Web Components 供 React 应用使用的可行性。
- 🧩 **Props 规则**：React 19 优先给元素上已存在的属性赋值，否则写 HTML attribute；对象走 property 路径，不再变成 `[object Object]`，前提是元素在 React 渲染前已定义。若属性名与原生 HTML 属性冲突（如 `title`）会触发原生行为；非原始值仅按引用比较，内联对象每次渲染都会重设 setter，需 memo 或 React Compiler。
- 📦 **设计系统打包**：用 Vite library mode 产出同一构建，`package.json` 提供 `./react` 入口只放 JSX 类型声明；同一文件可在普通模块脚本页面和 React 19 应用加载，且不依赖 React。TypeScript 5.9/7 不检查带连字符 JSX attribute 的拼写，如 `video-titl` 会被接受。
- 🔄 **重渲染不重置**：父组件每秒重渲染 20 次、持续 15 秒，播放器未重置、维持 60 fps、元素零写入；React 只写变化的 props，输入和滑块每次变化恰好一次写入。`media-chrome` 也通过，Chrome 帧率仅降至 54–55 fps。
- ✅ **表单控件**：`static formAssociated = true` 加 `ElementInternals.setFormValue()` 的 `star-rating` 可在 React 19 form action 中使用，值进入 `FormData`；表单重置会触发 `formResetCallback`，两种浏览器一致。
- 🎯 **移动播放器**：用 ref 对播放器元素执行 `appendChild` 可移到别的容器而不重启，标题 props 继续更新；需在 React 移除或重挂前放回、不要在 `disconnectedCallback` 清理、容器不由 React 渲染子节点，且移动须同步完成以免媒体元素被暂停。`moveBefore()` 配合 `connectedMoveCallback` 可跳过断开/连接。
- 🧠 **嵌套 React**：Web Component 内可挂独立 React root，但 context 不跨根，数据走 attributes/events；shadow root 内事件需 `composed: true`，继续冒泡需 `bubbles: true`。不要在 `disconnectedCallback` 同步 `root.unmount()`，应 `queueMicrotask` 并检查 `isConnected`，复用已有 root。
- 📊 **生产性能**：开发构建会误导：Firefox 中 1000 个组件挂载 WC 53 ms、React 141 ms；生产构建反转，纯 React 在 Firefox 为 37 ms 对 45 ms，完整更新接近。Chrome 每 1000 卡片挂载 WC 约多 20 ms，Firefox 多 8 ms；React Compiler 在无变化重渲染时降本 2–3 倍可打平，但挂载多几 ms。
- ⚠️ **自定义事件**：React 19 会去掉 `on` 后按原样大小写监听事件名；`onPlayStateChange` 等的是 `PlayStateChange`，而元素派发 `play-state-change`，所以静默不触发。`onplay-state-change` 可用；更稳妥是按平台风格命名 `playstatechange`，但 hydration 不附加 `on*`，SSR 或复杂事件名要用 ref 加 `addEventListener` 的 `useCustomEvent` hook。
- ⚙️ **受控 prop 限制**：React 只与上次渲染 diff，不与 DOM 同步；`volume={0.5}` 在用户把内部滑块拖到 0.9 后再渲染父组件不会写回，只有 prop 值变化才覆盖。自定义元素不像原生 `<input>` 有受控值特殊处理，应把 props 当初始值或一次性命令，通过事件回传状态。
- 🛠️ **先定义元素**：元素模块晚于 React 首次渲染加载时，React 会把未知标签当普通 `HTMLElement`，属性回退为字符串，`config` 变成 `[object Object]`；后续 upgrade 不会修复未变化的 prop。应在首次渲染前 import/define，并在 `connectedCallback` 读取已有 attributes 兜底，仅能恢复字符串和数字，不含对象。
- 🔄 **排序断连**：带稳定 key 的列表排序时，React 移动 DOM 节点会让自定义元素经历 `disconnectedCallback` 再 `connectedCallback`，但不会重新构造；不要在断连时停止视频或清状态。`key={index}` 更糟：元素不移动只改 label，内部计数器与卡片错配，删除中间项会销毁最后一个元素。
- 🧪 **SSR 难点**：`class X extends HTMLElement` 在 Node 导入时直接抛 `ReferenceError: HTMLElement is not defined`，需只在客户端入口加载；`React.lazy` 在 Vite 开发 SSR 下仍可能服务端导入。`renderToString` 只把原始 props 变 attributes，对象被静默丢弃；`hydrateRoot` 不赋 property、不附加 `on*` 事件，稳定 handler 可能永远不挂。Declarative Shadow DOM 在 React 19.3 可存活，19.2 下次重渲染会销毁，相关 React issue 仍未确认。
- 💡 **适用边界**：适合跨框架共享设计系统、稳定自包含 widget、需要跨容器移动的组件和迁移边界；服务端渲染页面、依赖 React context、富事件 API 的场景仍应使用纯 React，并预期包装成本。作者建议为设计系统提供 `useCustomEvent` hook、在 React 首次渲染前注册元素、对象 props memo、用生产构建基准测试。

### [发布 v5.0.0 · juliangarnier/anime · GitHub](https://github.com/juliangarnier/anime/releases/tag/v5.0.0)

anime.js v5.0.0 发布，新增浏览器可视化 Editor、`muted` 静音机制、spring `stretch()`、`utils.parseColor()` 和引擎自定义时间更新，同时重整动画替换、时间线起止值、Promise 完成语义与 transform 优先级，并带来多处性能提升；该版本包含较多破坏性变更，涉及只读时长、时间精度、暂停/恢复、颜色返回格式和 Timeline/Engine 行为，升级需按迁移说明调整。

- 🎨 **可视化 Editor**：新增浏览器可视化编辑器，将代码中的动画显示为控件和时间线，并可将修改写回代码，入口为 animejs.com/editor。
- 🧩 **动画静音**：`animate()`、`createTimeline()`、`createTimer()` 新增 `muted` 参数，可在保留时序的同时停用值更新、回调和完成 Promise；单个动画属性也可设置 muted。
- 🧩 **Spring 拉伸**：新增 `spring().stretch(1000)` 等方法，可在保持相同弹跳和曲线的前提下让 spring 在指定时间稳定；新增 `minSettlingDuration` 读取最短稳定时长。
- 🎨 **颜色解析**：新增 `utils.parseColor()`，可把 hex、`rgb()`、`hsl()`、`oklab()`、`oklch()`、`color()` 字符串转成 `[r,g,b,a]`，如 `#ff0000` 返回 `[255,0,0,1]`；命名颜色、`transparent`、`lab()`、`lch()`、`hwb()` 等返回 `[0,0,0,1]`。
- ⚙️ **引擎外部时钟**：`engine.update()` 新增可选时间参数，可配合 `renderer.setAnimationLoop(time => engine.update(time))` 和自己循环的 `performance.now()` 时间渲染；需设置 `engine.useDefaultMainLoop = false`。
- ⚠️ **只读时长**：timer、animation、timeline 的 `duration`/`iterationDuration`、`waapi.animate()` 的 `duration` 及 spring 的 `settlingDuration` 改为只读，需用 `stretch()` 调整；0 时长现在读为 `1e-7` 而非 `1e-11`。
- ⚠️ **时间与属性限制**：`currentTime`/`iterationCurrentTime` 读取整毫秒，如 `seek(33.3)` 后为 `33`；`timeline.labels` 不再继承 `Object`；`muted` 不能再作为动画目标属性；draggable 的 `velocity` 和 engine 的 `deltaTime` 改为只读，且 `computeDeltaTime()` 被移除。
- ⚠️ **工具与类型变更**：`utils.get()` 现在返回 `rgba()` 形式颜色，如 `rgba(255,0,0,1)` 而非 `#ff0000`；`utils.forEachChildren()`、`utils.addChild()`、`utils.removeChild()` 不再接受自定义链接属性名；`RandomNumberGenerator` 类型移除，改用 `ReturnType<typeof utils.createSeededRandom>`。
- ⚙️ **暂停恢复变更**：`engine.pause()` 现在也会保持 draggable 和滚动同步动画，例如拖拽 100 px 后 `draggable.x` 维持 `0` 直到恢复；对未暂停引擎调用 `engine.resume()` 会从上一帧重启各动画，可能改变原有表现。
- 🔄 **动画替换语义**：新动画会替换同一属性中计划稍后启动的动画；对被替换动画调用 `.restart()`、`.play()`、`.seek()` 可取回属性并取消新动画。时间线子项在加入时应用 `from` 值，有 `delay` 时到延迟结束再接管属性，避免旧子项提前冻结。
- ✅ **Promise 完成语义**：`.then()` 现在以回调结果 resolve，会等待返回的 Promise 或动画，回调抛错时 reject；无回调时 resolve 为实例本身，改善链式动画编排。
- 🎯 **Transform 与缓动**：同一动画中 `x`、`rotate` 等独立 transform 属性始终优先于 `transform` 字符串；自定义 `ease` 每帧按共享的 ease、delay、duration 只执行一次；`steps()` 等字符串写法不再警告并按线性 ease 播放；`stagger([200,800], {start:100})` 现在从 300 到 900；`irregular()` 改为围绕恒定节奏随机步速，`randomness>1` 产生更多慢步骤。
- 📈 **性能提升**：相对 4.5.0，在 Chrome 中 CSS transforms 回放快 1.2–1.45 倍、关键帧 1.75 倍、交错关键帧 2 倍，1000 元素交错设置最快 5.7 倍；时间线重叠步骤回放快 3.3 倍、嵌套快 2.85 倍，添加 1000 子项从 49 ms 降至 1.2 ms。
- ⚡ **更多性能数据**：替换运行中动画回放快 1.55–1.6 倍、设置快 14–24 倍；长关键帧列表设置快 34 倍；交错关键帧设置快 3.4–5.3 倍；Three.js `InstancedMesh` 交错回放快 2.85–3.2 倍，并减少每实例内存。
- 🛠️ **Timeline 与颜色空间**：`.call()` 和 `.sync()` 支持 `{ id, callback, muted }` 形式，`.sync()` 可接收数组；新增 `oklab()`、`oklch()`、`color()` 的 srgb、srgb-linear、display-p3 动画，超出 sRGB 的颜色会裁剪到 sRGB，如需完整色域可用 `waapi.animate()`。
- 💡 **恢复与随机工具**：新增 `.revert(false)` 用于取消并恢复原值而不回到起点；`utils.random()` 支持 `{ min, max, decimals, seed, perTarget }`，`utils.createSeededRandom()` 接受选项对象，`irregular()` 新增 seed 参数以复现随机步骤。
- 🌐 **滚动与适配器**：`onScroll()` 的 velocity 和方向改为逐帧测量，同速下不随帧率变化；`sync` 数值的平滑曲线调整，如需保留 4.5 在 60 fps 的追帧时间可用公式换算。Three.js 适配器修复多副本检测、`visible` 与缩放/透明度冲突；TypeScript 类型更准确并新增 `version` 导出。
- 🐛 **大量缺陷修复**：修复 Timeline 在反向 seek、loop、alternate、负位置、`stretch()`、`call()`/`set()`、muted seek 和同步子动画中的多项问题；修复 Animation 的负 delay、`revert()`、`refresh()`、替换动画与关键帧回退；并修复 Engine 的 frameRate、pause/resume、speed、deltaTime 及 Node 空转问题，颜色解析、WAAPI、Scroll、秒时间单位、Timer、Three.js、splitText、scrambleText、Scope 和类型定义也有修复。
- 📦 **包体积**：仅含 `animate()` 的包 gzip 后为 13.3 KB（4.5 为 12.3 KB），完整包为 45.4 KB（4.5 为 40.9 KB）。

### [获取失败](https://animejs.com/editor)

无法总结：获取内容失败，状态码 403。

### [ArkType 3.0 正式发布 · ArkType](https://arktype.io/docs/blog/3.0)

总结失败：模型未返回符合格式的摘要。

### [宣布 ArkType 3.0 · ArkType](https://arktype.io/docs/blog/3.0#switching-from-zod)

ArkType 3.0 正式发布（GA），核心变化是引入预编译：构建时由 @ark/aot 插件把每个 Type 编译成独立的验证器，定义和推导出的类型保持不变，从而同时做到最快、最小和最快启动。围绕这一变化，3.0 还提供了从 Zod 一条 prompt 迁移的路径、可在构建期做类型集合运算的机制、codec/.encode、JSON Schema 与 Standard Schema 兼容，以及大量语法和工具链改进；代价是引入一个构建步骤，且仅运行时才知道的定义需要保留为 runtime island 或整包引入。

- 🚀 **3.0 正式发布**：ArkType 3.0 现已 GA，定位为 TypeScript 最小、最快、启动最快的验证器；预编译后定义和 `infer` 类型不变，用户只是不再为速度、启动和体积付出代价。
- ⚡ **基准数据**：在 22 项来自 2 个独立基准的验证测试中平均每次验证 658 条 CPU 指令，比 Typia 的 2,097 低 68.6%；压缩后 1.19 kB，比 Typia 的 1.52 kB 低 21.7%；启动基准 4 个应用上默认预编译构建从 import 到首次验证的指令数均领先其它被测库至少 23.8%。官方基准中预编译 ArkType 在 32/32 场景快于 Zod 4（中位 15×），快于 `z.compile` 32/32（中位 5.3×）；但在 15 个报错场景中 ajv 有 8 个更快。
- 🧩 **@ark/aot 预编译插件**：插件支持 Vite、Rollup、Rolldown、webpack、Rspack、esbuild、Bun、Farm，Vitest 通过它跑测试，驱动覆盖 Node、Bun runtime 和 Next Turbopack。每个 Type 变成只 import `arktype/runtime` 的验证器，调用方代码不变；Scopes、Modules、Generics、循环类型、`match` 和 `type.fn` 均可预编译。选项写在 `ark.json` 中供插件、驱动、CLI 和 ESLint 规则共用，`smallest` preset 以速度换体积，库可在 `package.json` 写 `"ark": { "aot": true }` 让使用方的构建预编译自己。
- 🧠 **构建期集合论**：定义被归一化为约束集合，因而能在构建时判断重叠、子类型与永不可同时满足。联合类型自动判别（找出区分分支的键并 switch，分支不再重复检查该键，无需手动声明 discriminator）；冗余检查被消去（`number > 0` 与 `number >= 10` 交集只剩 `number >= 10`）；矛盾定义如 `{ id: string }` 与 `{ id: number }` 交集会抛 `ParseError` 让构建失败，而不是产出拒绝一切数据的验证器。
- 🔄 **一条 prompt 从 Zod 迁移**：运行 `npx skills add arktypeio/arktype` 安装 skill，然后让 agent 执行迁移。agent 就地转换每个 schema，并用你的类型检查和测试校验；移除 `zod` 前会把测试未覆盖的 schema 与 Zod 原版在同一输入上对比；遇到只接受 Zod 的依赖（如 MCP SDK v1）会保留 Zod 并告知。加上「and precompile it」可一步同时完成预编译。
- 🛠️ **迁移的语义差异**：agent 会统一设置 `onUndeclaredKey: "delete"` 以保持 `z.object()` 删除未声明键的行为；因 Zod 的 `.optional()` 接受 `undefined`，迁移会配置 `exactOptionalPropertyTypes: false` 并写 `"key?": "T"`。`message` 原样展示且不含路径，`summary` 才在日志中写出路径；Type 作为 Standard Schema 的 `~standard.validate` 返回表单库可读的 path+message；异步 `.refine()` 移出 schema，对象上的 `.narrow()` 在所有键通过后才运行；默认消息改为 ArkType 自己的措辞，用户手写的消息不变。
- 🧪 **可渐进迁移或先不迁移**：Zod schema 可以直接嵌在 ArkType 定义里，因此能一个文件一个文件地转换，把共享 schema 留到最后。`fromJsonSchema` 可把 Zod 4.2 及以上写出的 JSON Schema 或普通 JSON Schema 读成 Type（不含 refine 和 transform），在 CI 中用 `.extends()` 判断新 schema 是否仍接受旧 schema 的全部输入，例如 `v1.extends(v2)` 为 true 而反向为 false 即表示向后兼容。
- 💡 **动态用法与 runtime island**：`type()` 仍可在运行时解析定义，适用于脚本、REPL 和运行时才确定的定义。预编译构建中可用 runtime island 让单个定义留给 arktype，或设 `runtime: "arktype"` 整包引入，保证现有写法不妨碍预编译。不用插件时动态 ArkType 压缩后为 98.1 kB，高于 2.2.9 的 47.8 kB，因此建议预编译以减小体积。
- 📦 **codec 与 .encode**：`codec` 把一个 morph 与其逆变换配对，任意 Type 的 `.encode` 会反转自身及嵌套的 morph，因此 codec 嵌在对象里也能编码。例如 `EpochMs` 在 decode 时把数字变 `Date`、encode 时变回时间戳，`Event.encode` 输出 `{ name: "launch", at: 0 }`。`string.date.iso.parse` 这类 parse 关键字编码回字符串，codec 也像普通定义一样可预编译。
- 🌐 **Standard Schema 与 JSON Schema**：每个 Type 都是 Standard Schema 并能写自己的 JSON Schema，tRPC、TanStack Form、`@t3-oss/env` 直接接收，react-hook-form 经 `standardSchemaResolver`，AI SDK v6+ 和 MCP SDK v2 作为工具的 `inputSchema`；预编译版本在构建可见处保留 JSON Schema，OpenAPI 生成器无需额外配置。`toJsonSchema` 支持 draft 2020-12、draft-07、OpenAPI 3.0 与 3.1，`fromJsonSchema` 可读回，并可用 `.and()`、`.or()`、`.equals()`、`.overlaps()` 组合比较。
- 🔧 **其它改进**：`number` 现在拒绝 `Infinity`（`numberAllowsInfinity` 可放开）；新增 `locale` 支持其它语言错误消息，内置 `en` 和 `de`；`errors` 可设 `"first"` 或 `"none"`；`mutatesInput` 就地写入而非复制，各自按需 import。动态 Type 首次使用时编译，无 narrow/morph 时惰性计算 issues，在 moltar 严格用例上比 2.2 快约 10 倍；语法新增 `!=`、区间联合合并、对象的 `"@"` 元信息键、`string.nonblank`、`string.url.http` 和用于 DSL 的 `ambient` 作用域。
- 💻 **编辑器与文档**：除 VS Code 外新增 JetBrains IDE、Neovim 和 Helix 支持，Zed 扩展在等待市场审核，均以 VS Code 扩展的 fixtures 测试。每个文档页面都可在 URL 后加 `.md` 读到 Markdown，`/llms.txt` 提供索引，playground 在浏览器中运行真实解析器；`Upgrading` 文档和 `arktype`、`@ark/aot`、`@ark/fast-check`、`arkregex`、`@ark/attest` 的 CHANGELOG 列出破坏性变更。

### [tinybrowser](https://tinybrowser.ericc.ch/)

总结失败：模型未返回符合格式的摘要。

### [GitHub - tinybrowser-dev/tinybrowser：一个可嵌入任何地方的非常小巧的浏览器。· GitHub](https://github.com/tinybrowser-dev/tinybrowser)

tinybrowser 是一个可嵌入任意环境的轻量浏览器项目，兼容 Chrome DevTools Protocol 与 W3C WebDriver（Classic 和 BiDi），可由 Playwright 和 Selenium 驱动，并能编译为 WebAssembly 在浏览器中运行 live demo；其核心是以 Rust 和 QuickJS-ng 构建无头浏览器能力，同时明确处于实验阶段，Web API 覆盖、JS 性能和隔离机制仍有明显限制。

- 🚀 **项目定位**：tinybrowser 是可嵌入任意环境的轻量浏览器，支持 Chrome DevTools Protocol 与 W3C WebDriver（Classic 和 BiDi），因此 Playwright 和 Selenium 可以直接驱动；项目同时提供 WebAssembly 版本，live demo 可在浏览器内运行。
- 🧩 **核心机制**：浏览器用 Rust 构建，JavaScript 运行在 QuickJS-ng 上；渲染为无头、一次性截图模式，项目可编译为 WebAssembly 供嵌入式场景使用。
- ⚠️ **实验限制**：项目尚未实现全部 Web API，WPT 页面展示当前覆盖率和失败测试；QuickJS-ng 没有 JIT，JS 重页面慢于 V8；没有进程外 iframe 隔离，OS 沙箱未经过实战检验。
- 📦 **安装方式**：WebAssembly SDK 可通过 `npm install @tinybrowser/wasm` 或 `bun add @tinybrowser/wasm` 安装；macOS 和 Linux 使用 `install.sh`，Windows 使用 `install.ps1`；npm 用户可运行 `npx tinybrowser --help` 或 `npx tinybrowser daemon start`，也可全局安装 `tinybrowser`。
- 🌐 **WASM SDK**：`@tinybrowser/wasm` 以 WASI Preview 2 component 形式发布，调用方需传入 component、module loader、WASI shims 和 transport；Node 入口要求 Node 22 或更高版本，Bun、浏览器和 Workers 使用各自的 loader。示例通过 `createTinyBrowser` 组合 `instantiate`、`createNodeModuleLoader`、`createNodeWasi` 和 `createNodeTransport`，创建 context 和 tab 后调用 `goto`，并可用 `waitUntil` 的 `networkidle` 模式等待网络空闲。
- ⚙️ **Daemon 与协议**：运行 `tinybrowser daemon start` 会打印包含 `profile`、`pid`、`host`、`port`、`url` 的 JSON 端点，`status` 和 `stop` 子命令管理进程；Playwright 将该 URL 传给 `chromium.connectOverCDP`，WebDriver Classic 向同一端口发送 `POST /session`，BiDi 连接 `ws://127.0.0.1:<port>/session`。
- 🛠️ **源码构建**：从源码构建需克隆仓库并初始化 `third_party/blitz`、`third_party/rquickjs`、`third_party/html5ever` 等子模块，使用 `nix develop` 或 `rustup`，release 构建依赖 pinned nightly 的 `build-std` 和 `force-unwind-tables=no`；WPT harness 还需要 `third_party/wpt`。

### [COBE](https://cobe.vercel.app/)

COBE 是约 6KB 的 WebGL 地球库，页面标注 COBE v2，提供 CDN 与 npm 包 `cobe@latest`，可在 React、Vue、Svelte 或原生 JS 中使用。其核心是通过 `createGlobe(canvas, options)` 在 canvas 内渲染可旋转、可标记、可绘制弧线的 3D 地球，并借助 CSS Anchor Positioning 把 DOM 标签锚定到 marker/arc；轻量体积和框架无关 API 降低了在网页中加入交互式地球可视化的成本。

- 🚀 **轻量地球库**：COBE 是约 6KB 的 WebGL 地球库，页面标注 COBE v2，提供 CDN 与 npm 包 `cobe@latest`；可在 React、Vue、Svelte 或原生 JS 中使用，面向需要在网页中嵌入交互式 3D 地球的场景。
- 🧩 **实例生命周期**：通过 `createGlobe(canvas, options)` 创建实例，返回带 `update(state)` 和 `destroy()` 的对象；`update()` 更新状态并触发重渲染，`destroy()` 释放 WebGL 上下文并停止渲染，应在组件卸载时调用。
- ⚙️ **渲染参数**：必填 `width`、`height`、`phi`、`theta`、`dark`、`diffuse`、`mapSamples`、`mapBrightness`；`width`/`height` 为 canvas 像素尺寸，retina 建议乘 2，`phi`/`theta` 控制水平旋转与垂直倾斜，`mapSamples` 控制地图点数量（1000–100000），`mapBrightness` 控制陆地亮度（1–20）。
- 🎨 **外观与变形**：支持 `baseColor`、`markerColor`、`glowColor`、`mapBaseBrightness`、`scale`、`offset`、`opacity`、`devicePixelRatio`、`context` 等选项；`flatten` 可在 0 到 1 间把地球展开为平面地图，`devicePixelRatio` 可适配 retina，`context` 可传入 WebGL 上下文选项。
- 🎯 **标记与弧线**：`markers` 使用 `[latitude, longitude]` 定位，支持 `size`、`color`、`id`，size 相对地球半径（0.01–0.1）；`arcs` 通过 `from`/`to` 绘制连接弧线，支持 `color`、`id`、`progress`，并可用 `arcWidth`（0.1–2）、`arcHeight`（0.1–0.5）、`markerElevation`（0–0.2）调节。
- 🔗 **CSS 锚点标签**：为带 `id` 的 marker 生成 `--cobe-{id}` 锚点和 `--cobe-visible-{id}` 可见性变量，面向相机时为 1、隐藏时为 0；结合 CSS Anchor Positioning 可将标签、tooltip 或任意 DOM 元素附着到 marker 与 arc 上。
- 🔄 **动画与交互**：可在 `requestAnimationFrame` 循环中调用 `globe.update({phi})` 实现自动旋转，示例速度 0.005，小值 0.001–0.003 更细微、0.01+ 更快；文档还列出拖拽、聚焦地点、动态 markers、动画 arcs、性能与清理等 recipes。
- 🧪 **实时 Playground**：提供实时 Playground 调节 `phi`、`theta`、`flatten`、`dark`、`diffuse`、`mapSamples`、`mapBrightness`、`scale`、`offset`、`markerSize`、`markerElevation`、`arcHeight`、`arcWidth`，并可切换主题、marker 预设、显示/动画 arcs 与自动旋转。

### [Flat - COBE](https://cobe.vercel.app/flat)

COBE v2 以“The 6KB Globe Lib”为定位，提供基于 WebGL 的轻量地球可视化库，并在页面集中展示 CDN 引入方式与多类交互演示，体现小体积、可组合的网页地球场景能力。

- 🚀 **版本定位**：COBE v2 页面以 `The 6KB Globe Lib` 为标题，强调库体积约 `6KB`，面向需要在网页中嵌入 WebGL 地球可视化的开发者。
- 🧩 **核心机制**：库基于 `WebGL` 渲染地球，页面显示 `flatten 0.00` 与 `arc progress 1.00` 等参数，并列出 `San Francisco`、`New York`、`Tokyo`、`London`、`Sydney`、`Cape Town`、`Dubai`、`Paris`、`São Paulo` 等地点及 `SF → Tokyo`、`NYC → London` 航线示例。
- 🎨 **演示类型**：演示画廊包含 `Stickers`、`Labels`、`Satellites`、`Polaroids`、`Live Badge`、`Flights`、`Interactive`、`Analytics`、`Pulse`、`Weather`、`Bars` 等 13 个示例，覆盖贴纸、标签、卫星、航班和实时徽标等场景。
- 🌐 **分发与入口**：页面标注 `▲ CDN`，并提供 `GitHub`、作者 `@shuding` 与 `Tech Details` 入口，说明可通过 CDN 使用并查看技术细节。

### [GitHub - shuding/cobe：5KB WebGL 地球库 · GitHub](https://github.com/shuding/cobe)

cobe 项目展示了一个约 6KB、零依赖的 WebGL 地球库，提供从 canvas 初始化、标记与弧线渲染到 CSS 锚点绑定、扁平地图过渡和逐帧更新的完整接口，让地球可视化可以直接复用 DOM/CSS 的动画与交互能力。

- 🚀 **库定位**：cobe 是高性能的轻量 WebGL 地球库，仓库简介标注为 5KB WebGL globe lib，README 强调零依赖和约 6KB 体积。
- 🧩 **初始化配置**：通过 `createGlobe(canvas, options)` 初始化，可配置 `devicePixelRatio`、`width`、`height`、`phi`、`theta`、`dark`、`diffuse`、`scale`、`mapSamples`、`mapBrightness`、`baseColor`、`markerColor`、`glowColor`、`offset`、`markers` 和 `arcs` 等参数。
- 🎨 **DOM 标记**：标记和弧线支持 `id`，借助 CSS Anchor Positioning 将任意 DOM 元素绑定到地球上的位置，CSS 过渡、动画、滤镜和交互均可直接生效。
- 🔗 **CSS 变量**：地球暴露 `--cobe-{id}` / `--cobe-arc-{id}` 作为定位锚点，以及 `--cobe-visible-{id}` / `--cobe-visible-arc-{id}` 可见性变量，背面为 0、可见为 1，可驱动透明度、模糊、缩放等 CSS 属性。
- 🔄 **弧线动画**：`arcs` 通过 `from` 和 `to` 经纬度连接两个位置，`progress` 支持 0 到 1 或 `[start, end]` 区间，用于绘制入场弧线或沿弧线移动的脉冲。
- 🌐 **扁平地图**：`flatten` 可在 0 的地球与 1 的平面地图之间过渡，通过 `globe.update({ flatten })` 做动画；地图按 canvas 缩放，2:1 比例最合适，扁平化时 `theta` 渐隐以保持北向上，标记、弧线和锚点随之移动。
- ⚡ **逐帧更新**：`onRender(state)` 在每帧动画回调中执行，可返回更新参数，例如修改 `state.phi` 实现地球自动旋转。
- 🛠️ **实例销毁**：提供 `globe.destroy()` 用于销毁地球实例和绑定的 DOM 元素。

### [发布 1.0.0 · Snapchat/Valdi · GitHub](https://github.com/Snapchat/Valdi/releases/tag/1.0.0)

Snapchat 的跨平台 UI 框架 Valdi 发布 1.0.0，把 Snap 生产环境使用多年的框架公开为带稳定承诺的版本。核心变化是明确稳定公共 API 与弃用策略、划分平台支持层级，并同步更新 CLI、构建工具链、测试与修复；Web 仍为 beta，Linux 和终端 UI 仍处于开发阶段。

- 🚀 **1.0 稳定承诺**：Valdi 1.0.0 发布，稳定公共 API 指 Valdi 核心模块导出的 TypeScript API，以及 `valdi_module` 等 Bazel 规则和宏；实验性 API 和 beta 的 Web 目标不在稳定承诺内。
- 🛡️ **弃用与平台分级**：公共 API 在 major release 移除或变更前，先在 minor release 弃用，并至少保留一个 minor release 和 90 天，安全修复例外；iOS、Android、macOS 完全支持，Web 为 beta，Linux 和终端 UI 开发中，详见 `VERSIONING.md`。
- ⚙️ **macOS 与 Android 支持**：macOS 成为完全支持目标，支持 Xcode 27，引导应用可在 Xcode 27 SDK 启动，`valdi install ios` 可找到模拟器；Android 构建按 16 KB 页对齐。
- 🧩 **CLI 1.3.0 与引导**：新项目默认使用 Valdi 和 Valdi_Widgets 的 `1.0.0` 标签；引导应用修复热重载，并固定 Bazel 8.2.1 及匹配的 protobuf、Java、Kotlin 规则；`valdi bootstrap` 需要 `--projectName` 和空目录。
- 🧪 **Linux 与终端 UI 实验进展**：Linux 有实验性 SDL3 窗口宿主和 calculator 应用，RFC 0001 和 0002 已接受；终端渲染器 RFC 0003（`valdi_tui`）已接受，但两者仍在开发，不是受支持目标。
- ⚠️ **实验性标记**：尚未承诺的部分在代码和文档中标记为 experimental，包括 `tslib` 辅助模块、Web 模块、CLI 的 `web-hotreload` 和 `agent-check` 命令，以及 `valdi_ssr`。
- 🐛 **修复与 BigInt**：修复 Hermes GC 线程释放 Kotlin 函数导致的 Android 崩溃、Xcode 27 SDK 下引导 iOS 应用启动失败、暗色模式无法到达独立宿主以及 Linux 上的 JSX 平台覆盖；原生 BigInt 值现可跨绑定工作。
- ✅ **公共 CI 测试**：公共 CI 在生产 JavaScript 引擎上运行所有测试目标，包含地址和线程 sanitizer 作业、引导全新应用的 release 测试，以及文本视图的 Android 模拟器测试。
- 🔄 **升级路径**：更新 CLI 不改变现有项目；从 beta-0.2.1 升到 1.0.0 需更新 CLI，在 `MODULE.bazel` 将 Valdi 和 Valdi_Widgets 标签设为 `1.0.0`，在 `.bazelrc` 指向 1.0.0 registry，将 `.bazelversion` 的 Bazel 从 7.2.1 移到 8.2.1，并同步新模板的规则版本和 Maven lock 文件等。
- ⚠️ **已知问题与限制**：Bazel 8 消费者需要兼容标志，引导项目生成的 `.bazelrc` 已包含；Web 上 `getModuleFileEntryAsBytes` 返回的 `.bin` 文件未包含在构建中；Linux 运行时测试在退出时于 gtest XML writer 崩溃但测试均通过；Linux 开发环境通过未验证的 HTTP 下载包；公共 CI 的 Android 模拟器测试可能因 Maven Central 限流而不稳定。
- 📝 **尚未提供**：1.0 文档仍在仓库中，文档站后续提供；Linux 和 Web 尚未达到完全支持，需等其能力匹配 Android 和 iOS。升级要求 Apple Silicon Mac 或 Linux，Intel Mac 不支持；macOS 需 Xcode 26.5 或 27。
- 💬 **社区贡献**：外部贡献包括 Linux 窗口宿主与 RFC 0001/0002、暗色模式和 JSX 修复、Xcode 27 引导应用启动修复、Android 崩溃修复，以及跨绑定原生 BigInt 支持。

### [什么是 Valdi？| Snap for Developers](https://developers.snap.com/valdi/start-about)

Valdi 是一个用于构建原生、跨平台高性能 UI 的框架和视图抽象层，通过类 React 的 `tsx` 声明式视图树、Flexbox 布局和 TypeScript 事件与业务逻辑，在性能与灵活性之间取得平衡。其编译器将 TypeScript 源码编译为 `.valdimodule` 文件，由 Valdi Runtime 读取并原生渲染，不使用 WebView。

- 🧩 **核心机制**：Valdi Compiler 将 TypeScript 源文件编译为 `.valdimodule`，Valdi Runtime 读取这些模块进行原生渲染；文档明确没有 WebView。声明式视图经过优化，事件驱动的业务逻辑由 TypeScript 承担。
- 🎨 **视图开发**：使用类 React 语法构建 `tsx` 视图树，以 Flexbox 布局，事件处理和业务逻辑用 TypeScript；示例以 `Component` 的 `onRender` 返回 `view`、`label` 结构。
- 🔗 **原生集成**：可通过 `custom-view` 标签在 Valdi 布局中嵌入原生视图，并设置 `iosClass`、`androidClass` 等参数；带 `@ExportModel` 注解的 Valdi 组件可导出为 iOS 的 `SCValdiHelloWorldView` 和 Android 的 `com.snap.hello_world.HelloWorldView`，再嵌入原生视图层级。
- ⚡ **热重载**：所有平台均支持热重载，包括在设备上，减少为调整视图而反复编译的时间。
- 🎯 **跨平台优势**：用单一代码库构建跨平台 UI；原生技术编写视图慢、手工且易错，UI 迭代慢，布局和视图膨胀优化困难。
- 🧭 **设计原则**：开发速度应显著快于传统原生代码；性能应等于或优于传统原生代码；UI 不应崩溃；iOS 与 Android 表现一致；应能构建任意 UI 或动画。
- ⚙️ **分层架构**：Feature Layer 用 TypeScript 承载业务逻辑和高层 UI API；Framework Layer 用 TypeScript/C++ 管理组件与元素生命周期；Core Layer 用 C++ 实现 Valdi Runtime，集成 JavaScript 引擎和 Yoga 布局引擎并处理 UI 更新；Integration Layer 用 C++/Obj-C/Swift/Kotlin 实现平台原生元素，例如 iOS 上 `<label>` 对应 `SCValdiLabel`。

### [2.5.0 版本发布 · paulmillr/noble-curves · GitHub](https://github.com/paulmillr/noble-curves/releases/tag/2.5.0)

noble-curves 发布 2.5.0，带来 P-256、P-384、P-521 全操作 20-25% 提速、hash-to-curve 的 allowEmptyDST 兼容选项，并调整 Poseidon、BLS、TypeScript 类型与 Ed25519ctx 等行为；升级需特别注意 Poseidon 常量生成变化和 TypeScript 5.7+ 要求。

- 🚀 **发布 2.5.0**：noble-curves 2.5.0 发布，包含 14 个提交，汇总性能优化、兼容性选项与多项行为调整。
- ⚡ **曲线运算提速**：P-256、P-384、P-521 的所有操作提速 20-25%，使用 2015/1060 中的特殊公式。
- 🧩 **空 DST 选项**：Hash-to-curve 新增 `allowEmptyDST` 选项，可接受 RFC 9380 禁止但 blst 接受的空 DST；Cardano 的 `bls12_381_G{1,2}_hashToGroup` 内建函数依赖该能力，默认仍保持严格。
- 🛡️ **安全修复**：修复 Anthropic 与 GLM Openvuln 报告的多个轻微问题，未发现高危问题。
- 🔄 **Poseidon 变更**：`grainGenConstants()` 改为使用素数模的位长生成轮常量与 MDS 矩阵；对 `BN254` 且 `BITS: 256` 等填充字段重新生成常量会改变哈希。升级前需保存 `roundConstants` 和 `mds` 并显式传给 `poseidon()` 以保留旧哈希或匹配旧验证器；默认宽度字段哈希不变。
- 🧭 **BLS 聚合规则**：`aggregatePublicKeys` 与 `aggregateSignatures` 在输入求和为零（如 `P + -P`）时返回无穷点而非抛错，符合 BLS 草案；畸形输入仍被拒绝。按消息分组进行聚合验证时先验证每个密钥，避免无效密钥在求和中消失。
- ⚙️ **TypeScript 要求**：要求 TypeScript 5.7+；输入类型为 `Uint8Array`，输出类型为 `Uint8Array<ArrayBuffer>`；内部不再使用 `TArg`/`TRet`，但相关类型仍导出。
- 🔑 **Ed25519ctx 限制**：`Ed25519ctx` 的签名与验证会拒绝空 context，符合 RFC 8032 要求。

### [Crawlee v4：理清头绪 | 适用于 JavaScript 的 Crawlee · 快速构建可靠的爬虫。](https://crawlee.dev/blog/crawlee-v4)

Crawlee v4 于 2026 年 12 月发布，是 2022 年 7 月以来首个大版本；它把重点放在公共契约重构，减少对内部实现的依赖，以传入对象和接口替代选项包并采用 Fetch、Zod、Standard Schema 等标准，同时加入远程浏览器、事务性存储、impit 默认 HTTP 客户端、统一会话身份、限速与共享并发等能力，升级需关注多项行为变化。

- 🚀 **正式发布**：Crawlee v4 发布，距离 v3 已超过四年；本次约 500 个提交、30 多名社区贡献者参与。v3 将对高危和严重漏洞提供修复至 2027 年 12 月 3 日，新功能和其余修复进入 v4。
- 📦 **安装与运行时**：新项目用 `npm install crawlee@latest`，v3 升级用 `npx @crawlee/upgrade@latest` 生成迁移提示；需要 Node.js 22.15 或更高版本，发布为原生 ESM，CommonJS 仍可 `require()`，类型检查需 TypeScript 5.9 或更高。安装体积从 v3 的 293 个包、106 MB 降至 199 个包、67 MB。
- 🌐 **远程浏览器**：`PlaywrightCrawler` 和 `PuppeteerCrawler` 可连接任意暴露 WebSocket 或 CDP 端点的远程浏览器，同时继续管理会话、重试和请求生命周期；通过 `remoteBrowser.endpoint` 指定地址，并用 `maxOpenBrowsers` 限制并发会话数。
- 🔄 **事务性存储**：v4 中每个请求在存储事务内运行，Dataset 和 key-value store 写入在 handler 成功时应用，handler 抛错则不留数据，避免重试导致重复写入。入队请求仍立即添加并按 `uniqueKey` 去重；需要立即写入可用 `withDirectStorageAccess()`，整体关闭用 `transactionalStorage: false`。
- ⚡ **impit 成为默认 HTTP 客户端**：`HttpCrawler`、`CheerioCrawler` 和 `sendRequest()` 改用 Rust 编写的 `impit`，可模拟浏览器 TLS 握手和请求头，支持 HTTP/1.1、HTTP/2 和 HTTP/3，并由会话指纹决定模拟对象。它使用 Fetch API，`context.response` 和 `sendRequest()` 返回原生 `Response`；`got-scraping` 已 EOL，可选 `@crawlee/got-scraping-client` 过渡，自定义客户端只需实现 `fetch()` 形状的方法。
- 🔑 **会话即完整身份**：v4 的会话同时携带代理、Cookie 和指纹，被封锁时三者一起退役；所有 crawler 都使用 session pool，会话错误不再有独立重试预算，而是计入 `maxRequestRetries`。多数项目仍只需向 crawler 传 `proxyConfiguration`，需要自定义新身份时可自行构建 `SessionPool` 和 `Session`。
- 🗓️ **超时语义更清晰**：v3 中导航在 request handler 时间窗内运行且两个限制相加，还要加十秒缓冲；v4 将两阶段分开计时，`requestHandlerTimeoutSecs` 只覆盖 handler，`navigationTimeoutSecs` 覆盖导航及其 hooks。路由可设置独立超时，handler 可通过 `extendTimeout()` 在获知工作量后申请更多时间。
- 🛡️ **礼貌爬取与限速**：新增 `ThrottlingRequestManager` 按域名分别限速；开启 `respectRobotsTxtFile` 后遵守 robots.txt 的 `Crawl-delay`，遇到 429 按 `Retry-After` 等待或指数退避，该重试不计入 `maxRequestRetries` 且不退役会话，只暂停当前域名。可设置 `domains: 'all'` 或指定域名，`sameDomainDelaySecs` 也继续生效。
- ⚙️ **共享并发预算**：v3 每个 crawler 各有 autoscaled pool，两个 `maxConcurrency: 20` 的 crawler 可能同时跑 40 个任务；v4 的 `ConcurrencySystem` 为共享它的多个 crawler 统一测量负载并执行一个上限。由于持有该对象，运行中可调整限制或加入自定义负载信号。
- 🧩 **crawler 隔离与重复运行**：v4 中第一个创建的 crawler 获得默认请求队列，其余 crawler 各自获得独立队列，避免 HTTP crawler 和浏览器 crawler 互相消费请求。第二次调用 `run()` 的行为统一为不清空队列、已处理请求不重爬、新加请求会爬取；browser pool 跨 run 保留并在销毁时释放，支持 `await using`，纯 JavaScript 可调用 `crawler.destroy()`。
- 📦 **存储后端拆分**：v3 的 `MemoryStorage` 被拆为默认且始终持久化的 `FileSystemStorageBackend` 与从不落盘的 `MemoryStorageBackend`。crawler 可指定自己的 `storageBackend`，该后端持有其请求队列、Dataset 和 key-value store；自定义后端契约从七个类降为四个类。
- 📚 **采用生态标准**：v4 使用 Fetch API 和原生 `Response`，用 Zod 校验自身选项并一次报告所有问题，在需要 schema 的位置接受实现 Standard Schema 的对象；`enqueueLinks()` 的 `include` 选项取代 `globs`、`regexps` 和 Crawlee 自有伪 URL 语法；crawler、pool 和并发系统实现 `Symbol.asyncDispose`，支持 `await using` 关闭资源。
- 🧩 **以接口替代选项包**：v3 的 `sessionPoolOptions`、`browserPoolOptions`、`autoscaledPoolOptions`、`statisticsOptions` 等改为传入 `sessionPool: ISessionPool`、`browserPool: IBrowserPool`、`concurrencySystem: IConcurrencySystem`、`statistics: IStatistics`、`requestManager: IRequestManager`、`logger: CrawleeLogger`、`httpClient: IHttpClient` 等结构；不传则 crawler 自建并负责销毁，传入则使用方负责销毁。`extendContext` 可向上下文添加类型化成员，公共 API 中 protected 成员约减少三分之二，下划线开头成员从 160 个降至 21 个。
- 🛠️ **小型改进**：新增 run 级存储别名，如 `Dataset.open({ alias: 'rejected' })`，下次启动时清理；`skipRequest()` 将请求标记为已处理且不算失败；`extractLinks()` 返回 `enqueueLinks()` 本会加入的 URL；`@crawlee/utils` 提供 `extractMicrodata()`；新包 `@crawlee/otel` 可追踪请求处理并将日志转发到 OpenTelemetry 后端。
- 🧭 **收编 3.x 能力**：v4 也包含此前 3.x 小版本的能力，包括按页面决定是否需要浏览器的 `AdaptivePlaywrightCrawler`、AI 浏览器自动化 `StagehandCrawler`、可插拔 HTTP 客户端、类型安全路由标签与 `userData` schema 校验、robots.txt 和 sitemap 支持、`handleCloudflareChallenge()`、`parseWithCheerio()` 的 Shadow DOM 与 iframe 展开、`FileDownload` 与错误快照、`maxCrawlDepth`、Dataset 和 KeyValueStore 异步迭代器，以及自定义 autoscaling 负载信号。
- ⚠️ **升级注意**：HTTP crawler 默认验证 TLS 证书，需 `ignoreTlsErrors: true` 恢复 v3 行为；被封锁请求与其他失败共享重试预算，依赖会话轮换的项目应提高 `maxRequestRetries`；导航 hooks 计入 `navigationTimeoutSecs`，HTTP crawler 默认 30 秒；默认 HTTP 客户端变化需对比目标站点封锁率；`npm install --omit=optional` 会跳过 `impit` 和文件系统存储的原生二进制，Dockerfile 应移除该参数；Apify 项目需同步升级 `apify` 包到 v4。

### [Valibot v1.6：更快的 TypeScript 检查与更可靠的验证 | Valibot](https://valibot.dev/blog/valibot-v1.6-release-notes/)

2026 年 12 月 4 日，Valibot 发布 v1.6，重点减少大型对象 schema 的 TypeScript 类型检查开销，并提升对象及 ISBN、信用卡、IMEI 等运行时校验速度；同时新增 trimmed 和 nonTrimmed 空白检查 action，收紧 uuid、ISBN、base64、ip/ipv6 等格式校验，并修复缓存、异步 schema、字符串转换和错误路径处理等问题。升级通常无需改动现有 schema，但更严格的 uuid 可能影响测试或种子数据中的伪 UUID。

- 🚀 **正式发布**：Valibot v1.6 已发布，可通过 `npm install valibot@1.6.0` 升级；现有 schema 定义通常无需修改。
- ⚡ **TypeScript 性能优化**：核心接口（schema、validation、transformation、issue、Standard Schema）加入 `in`/`out` 变异注解，让 TypeScript 直接获知类型使用方向，减少额外比较；Valibot 仍要求 TypeScript 5 或更高版本。
- 🧩 **简化对象 schema 类型**：`pick` 和 `omit` 等类型不再与 `object`、`looseObject`、`strictObject`、`objectWithRest` 的完整定义比较，只读取所需属性；object entries、optional keys、readonly values 和 variant schemas 也做了简化，常见 schema 的 `InferInput`/`InferOutput` 结果不变。
- ⚡ **运行时校验加速**：对象校验对每个 key 只检查一次存在性并复用结果；`isbn`、`creditCard`、`imei` 直接按字符串读取数字，不再先拆成数组并逐位解析。
- 🧩 **新增空白检查 action**：`trimmed` 拒绝首尾含空白的字符串，规则同 JavaScript `trim()`，包括制表符、换行和不换行空格；`nonTrimmed` 拒绝首尾均无空白的字符串。与 `trim` 不同，`trimmed` 不改写原值，适合密码和 API key。
- 🛡️ **格式校验更严格**：`uuid` 按 RFC 9562 校验版本和变体位，Nil UUID 和 Max UUID 仍接受；13 位 ISBN 增加 978/979 前缀校验；`base64`、`ip`、`ipv6` 的区域 ID 校验拒绝 Kelvin sign 等非常规 Unicode 字符。
- ✅ **部分值改为接受**：`hexadecimal` 接受大写 `0X`/`0H` 前缀，`octal` 接受 `0O`，`creditCard` 接受 644 至 649 前缀的 Discover 卡。
- 🐛 **其他修复**：`base64`/`jwsCompact` 修复 V8 长字符串 `RangeError`；`cache`/`cacheAsync` 转义字符串避免键冲突；`pick`/`omit` 对异步 rest 的 `objectWithRestAsync` 不再返回 `never`；`checkItems`/`checkItemsAsync` 在 `abortEarly` 下遇到首个无效项即停止；`toCamelCase` 等改善双字符罕见字母的词边界；`getDotPath`/`flatten` 保留空字符串键；弃用 `OptionalEntrySchema` 和 `OptionalEntrySchemaAsync`。
- 🔑 **升级注意 uuid**：最需注意的是更严格的 `uuid`：仅形似 UUID 的 ID（如 `11111111-1111-1111-1111-111111111111`）不再通过，测试或种子数据如仍需要应改用自定义 `regex`。

### [GitHub - Agent-Field/CodeAF：面向开放模型的开源软件工厂 · GitHub](https://github.com/Agent-Field/CodeAF)

CodeAF 是 AgentField AI 以 Apache-2.0 开源、面向开放模型的编码 harness 和“软件工厂”，用 Go 单二进制在一个窗口内管理多项目、多会话，并把自然语言工作自动拆成隔离任务，由按任务选择的模型班组和 senior-dev、sec、review 等子代理执行、检查与合并；项目处于早期预览，其 `/senior-dev` 子 harness 在 DeepSWE 上用 DeepSeek V4 Flash 取得十款 harness 中第一。

- 🚀 **开源预览**：CodeAF 由 AgentField AI 开源，采用 Apache-2.0，当前为早期预览，官方提醒会有粗糙边缘；安装脚本将对应平台发布二进制放到 `~/.codeaf/bin`，支持用 `VERSION=<tag>` 固定版本，也可 `git clone` 后 `make build` 生成 `bin/codeaf`。
- 🎯 **基准第一**：在同一 DeepSeek V4 Flash 模型上，`/senior-dev` 于 DeepSWE 的 113 个真实 GitHub issue 中解决 62 个（54.9%），在十款 coding harness 中排名第一，每个已解决 issue 成本 39.9 美分，并由官方 verifier 评分；对比中 Claude Code 解决 16 个、Codex CLI 51 个、OpenCode 30 个。
- 🧩 **单窗口多项目**：`home` 列出机器上的所有项目和会话，`enter` 在标签页打开任意项目，离开的会话继续流式运行任务，`tab` 切换，`alt+k` 跳转任意打开或关闭的会话；每个项目保留自己的审批规则、模型和支出上限，`home` 汇总需处理、未读、运行中和花费。
- ⚙️ **任务工厂**：用自然语言描述问题，一条消息中的三项工作可各自成为任务，分别在仓库副本和独立分支运行，会话保持可用且侧栏显示任务与子任务；通过检查的工作自动落到你的分支，绝不落到 `main`、`dev` 或发布分支，无法检查的工作进入 `unread` 等待接受或拒绝，只有必须询问时才进入 `needs you`。
- 🧠 **多模型班组**：每个任务默认使用 auto crew，由 `worker` 承担主要工作、`planner` 规划和设计子 harness、`checker` 在落地前检查；座位由模型目录元数据和本安装任务结果学习评分，`/crew` 查看座位、允许模型、提供商、默认每任务 5 美元限额和可选每日上限，支持 `pin`、`/crew models open`、`/task --best` 或 `--cheap`，并记录任务实际成本与估算；提供商内置 OpenRouter、DeepSeek、GLM、Kimi、MiniMax、Qwen、OpenCode Go、Codex 的 ChatGPT 计划、Ollama 和 OpenAI 兼容端点。
- 🛠️ **专用子代理**：内置 `senior-dev`、`sec` 和 `review` 专家，在 macOS/Linux 无需额外安装，作为会话旁任务运行并可查看或停止；`senior-dev` 在私有副本和分支提交改动并返回构建测试结果，`sec` 对本地代码做安全审计并输出 Markdown/JSON/SARIF，`review` 审查 GitHub PR；`sec` 和 `review` 分别来自 SEC-AF/PR-AF，只读源码而不运行测试、构建、应用或漏洞利用，也不改代码；报告覆盖不完整时需先阅读，且未发现问题不能保证不存在安全问题。
- 💻 **无头入口**：`codeaf do ... --timeout 30m --json` 为 CI、cron、脚本和基准提供无对话入口，逐字节接收 brief，规划、运行和检查后输出一个 JSON 对象和退出码，遇到本应询问处采用最佳答案并记录假设；`exec` 不规划直接跑一个 worker，`run` 执行用户编辑过的计划。
- 🗓️ **自动化**：提醒、定时任务和监视统一为 automations，可用自然语言设置，例如定时起草周报或 CI 变红通知；卡片显示运行内容、时间和单次可花费，确认后保存；codeaf 打开时运行，关闭期间错过的任务在下次打开时补跑一次，`/automations` 展示每个自动化及其历史，跨未来工作的规则可标记为 always 记忆。
- 🌐 **远程会话**：`codeaf chat --host devbox` 将界面留在本地、会话放在拥有工作的远程机器，复用本机 ssh 配置、密钥和跳板机，远程只需安装 codeaf；绘图不往返网络，回车才发起一次往返，断链会重拨五分钟，离线期间的问题会保留，桌面和笔记本可观看同一轮，手机可通过 ssh 接入同一会话并适配屏幕，文件可双向传输；无需 ssh 的 relay 配对码方案已构建，待托管 relay 上线后启用。
- 🏢 **组织部署**：组织是公司自托管的 codeaf 服务器，成员从桌面应用加入，在独立组织账户中工作并把聊天跑在组织机器上，每个聊天有独立沙箱，默认私有直到所有者共享，模型密钥和 git 访问不进入聊天；在 `deploy/org` 执行一次 `docker compose up` 可带起服务器、AgentField 控制平面、SWE-AF 和 PR-AF。
- 📦 **资源占用**：单 Go 二进制磁盘占用 53 MB，官方称最多比同类小 21 倍；每新增会话约 27 MB RAM，16 个空闲会话 507 MB，单轮峰值 122 MB，恢复 50 轮会话 145 ms；对比 Claude 为 224 MB、每会话 216 MB、16 空闲会话 3.5 GB、恢复 392 ms，最重对手实测为 1.1 GB、每会话 653 MB 和恢复 3.0 s。
- 🔄 **模型池**：Model Pool 默认关闭，可用 `model_pool = on` 或 `CODEAF_MODEL_POOL=on` 开启；开启后安装只发送去文本的模型测量数字，包括角色、模型、数值、评判模型、door、大小桶和日期，以每安装 nonce 标识，绝不含代码、提示词、路径或身份，`codeaf pool status` 可查看待发送内容；`read` 只读池不发数据，关闭可用 `model_pool = off` 或环境变量，`CODEAF_TELEMETRY=off` 会连使用计数一起限制为 read；relay 发布安装测量值的签名索引，镜像在 `model-pool` 分支的 `pool/index.json`。
- 🛡️ **遥测**：遥测默认开启，向 AgentField 发送匿名使用计数：版本、OS、模式、会话数、错误和总 token 用量，以计数或区间和随机安装 id 表示；明确不发送提示词、代码、文件名、路径、仓库名、密钥、邮箱、IP、机器名或模型名；可在 `/settings` 关闭 telemetry、设置 `CODEAF_TELEMETRY=off` 或 `DO_NOT_TRACK=1`，任一方式停止所有流，包括 Model Pool 行；`/settings` 开关立即停止发送，重新开启在下次启动生效。

### [构建 JavaScript 报表 | 面向 Web 应用的 JavaScript 报表工具 | ActiveReportsJS](https://developer.mescius.com/activereportsjs?utm_source=CooperPress&utm_medium=JavaScript-Weekly&utm_campaign=ARJS-JSWeekly-Classified-12-26)

ActiveReportsJS 是面向 Web 应用的 JavaScript 报表工具，提供跨平台独立设计器以及可嵌入的 Report Designer 和 Report Viewer，强调零服务器依赖、客户端导出打印和多框架集成。v6.2 引入 AI Assistant 与 Angular 22 支持，并增强多值参数，同时延续 REST API、OData、GraphQL 数据绑定及钻取、穿透等交互分析能力。

- 🚀 **版本更新**：ActiveReportsJS v6.2 已发布，重点更新包括 AI Assistant、Angular 22 支持和多值参数增强。
- 🧠 **AI 助手**：v6.2 的 AI Assistant 进入独立设计器和 Web Report Designer，可通过 Explore 生成表格、tablix 和图表可视化；配置 AI 后仅发送数据集字段名和类型而非底层数据，未配置时自动回退到内置即时可视化。
- 🔗 **Angular 22**：v6.2 的 Report Designer 和 Report Viewer Angular 封装支持 Angular 22，便于在最新 Angular 应用中集成报表设计与查看。
- ⚙️ **多值参数**：多值参数新增 Enable Empty Array，可提交空选择；新增 Select All Value，可在选择 (all) 时传入 `*` 等单值。
- 🧩 **零服务器依赖**：报表设计、查看、导出和打印可在客户端完成，无需服务器端安装；支持通过 NPM 包 `@grapecity/activereports`、CDN 或应用托管 JavaScript 集成，降低部署开销。
- 🛠️ **设计器与查看器**：独立设计器可安装在 Windows、Mac 或桌面 Linux，支持 JSON 报表模板、主题和本地化；可嵌入 Report Designer 和 Report Viewer，查看器内置授权与访问控制。
- 🔄 **数据绑定**：支持绑定 REST API、OData、GraphQL 端点，也可使用 JSON、CSV 文件和数据库；OData 支持结构化查询、过滤和分页，GraphQL 可指定字段和关系，便于构建实时数据报表。
- 🔍 **交互分析**：提供 drill-down、drill-through、运行时排序和动态过滤；钻取可折叠或展开报表区块，穿透可通过图表数据点和参数化链接跳转到子报表，避免主报表信息过载。
- 📊 **报表与布局**：支持表格、带状、固定、汇总、钻取和穿透等报表类型；页面与布局涵盖 Page、Continuous、Pageless 以及 Dashboard 多区段形态；设计器提供 TextBox、Chart、Table、Image、Barcode、Shape、Subreport 等控件。
- 📦 **导出打印**：查看器支持客户端导出为 PDF、HTML、XLSX 和 CSV，并可直接打印；开发者可控制可用格式，并自定义文件名、加密和内容限制等文档设置。
- 🌐 **框架集成**：官方库覆盖 Angular、React、Vue、Svelte，并支持 Vite、Next.js、Nuxt.js；可通过组件、指令、hooks 和 props 等方式嵌入报表查看器与设计器。
- 🔑 **授权分发**：采用基于部署的授权模式，区分商业与非商业部署；可通过 Mescius 账户为应用添加分发密钥，销售团队可提供 30 天试用 Distribution Key。

### [托管式 Laravel、Rust、Rails 和 Python 托管服务 | Laravel Cloud](https://laravel.com/cloud?utm_source=cooperpress&utm_medium=newsletter&utm_campaign=laravel_launch_dec26&utm_content=js_1208)

Laravel Cloud 将其全托管应用平台从 Laravel 扩展到多语言、多框架场景：可从仓库自动识别框架并配置构建、启动和运行时，同时提供托管数据库、缓存、存储和队列、PR 预览环境、Cloud CLI 与 MCP、自动安全与弹性伸缩，目标是让从个人项目到企业生产环境的上云和运维更少手工操作。

- 🧩 **框架自动识别**：Laravel Cloud 会检测仓库使用的框架并自动设置构建、启动和运行时；原文列出的支持范围包括 Laravel、Symfony、Rails、Django、Next.js、Nuxt、Go、Rust 等。
- 📦 **托管资源**：可一键启动数据库、缓存、对象存储和 WebSockets，并提供 Resend 邮件与 Model Gateway AI 服务；资源不限定语言或框架。
- 🛠️ **Cloud CLI 与 MCP**：Cloud CLI 和 MCP 让编码代理部署、调试和管理应用；页面列出 Copilot、Claude Code、Codex、Cursor、ChatGPT、Warp、Grok、OpenCode 等入口。
- ⚡ **快速部署**：连接仓库后可在 60 秒内上线，并支持不限数量的应用、环境和用户。
- ⚙️ **自动运维**：Laravel Cloud 自动部署、加固和更新基础设施，不需要维护窗口或手动打补丁。
- 🔄 **PR 预览环境**：每个 pull request 自动生成接近生产的环境，合并后自动消失，并提供预览 URL 与部署日志。
- 🌐 **多区域**：可选择美国、加拿大、欧洲和亚太的 9 个区域部署，以贴近用户。
- 📊 **监控与告警**：按应用提供资源、部署和账单告警，支持邮件或 Slack 发送；仪表盘集中显示应用日志、用量、指标和请求状态码，无需 SSH。
- 🛡️ **安全与合规**：自动配置身份、访问控制和合规能力，包括 DDoS 防护与 WAF、SOC 2/HIPAA/GDPR、SSO 与强制 2FA、自动 SSL。
- 📈 **弹性伸缩与队列**：应用、数据库和缓存随流量自动扩缩，空闲休眠，唤醒中位时间 500 ms；托管 worker 队列按需扩缩，空闲不收费，支持 Laravel queues、Sidekiq、Celery、Bull 等。
- 💡 **计费与限额**：Flex 计算可缩到零，Pro 计算常开；两者都有内置支出上限。页面示例中 Flex 每月唤醒 4 小时，起价约 $0.04/月。
- 🗓️ **预扩容与升级**：可在大促、发布或夜间批处理前按预测流量预热容量；也可从 Flex 512 MiB 升级到 Pro 32 GiB 实例而无需迁移。

### [@wooorm.com 在 Bluesky 上](https://bsky.app/profile/wooorm.com/post/3n43vggdk2c2t)

2026 年 12 月 7 日的 ESM 与 CJS 采用情况更新显示，热门 npm 包对 ESM 的支持继续上升：包含 ESM 的包占比达到 47.6%，仅提供 ESM 的包占比升至 22.0%，反映 JavaScript 生态正逐步从 CJS 向 ESM 迁移，但 CJS 仍占较大比例。

- 📦 **ESM 覆盖率提升**：热门 npm 包中包含 ESM 的比例达到 47.6%，较半年前的 38.0% 有明显增长。
- 📈 **ESM-only 增长**：仅提供 ESM 的包占比从 16.0% 上升到 22.0%，显示部分包已完全转向 ESM。
- 🔄 **迁移仍在进行**：尽管 ESM 采用率上升，包含 ESM 的包仍未过半，ESM-only 也仅占 22.0%，说明 CJS 仍在生态中占有较大比例。

### [GitHub - wooorm/npm-esm-vs-cjs：公共 npm registry 上 ESM 与 CJS 的份额数据 · GitHub](https://github.com/wooorm/npm-esm-vs-cjs)

wooorm/npm-esm-vs-cjs 汇总公开 npm registry 中 high-impact 包的模块格式占比，按 ESM、dual、faux ESM 和 CJS 分类，并用历史 CSV 展示从 2021 到 2026 的迁移趋势；最新一次抓取覆盖 16231 个包，ESM 和 dual 数量较早期明显增长，但 CJS 仍占多数。

- 📊 **数据快照**：index.csv 的 2026-06-08 记录为 total 16231、ESM 2590、dual 3574、faux 1689、CJS 8378；相较 2021-08-24 的 5617 个包和 341 个 ESM，数据集规模和 ESM 数量均显著扩大。
- 🧩 **分类口径**：分类口径为：ESM 使用 `package.json` 中的 `type: 'module'`；dual 在 export map 中同时提供 `import` 和 `require` 条件；faux ESM 使用旧打包器支持的 `module` 字段；其余归为 CJS，但排除 `@types/*`。
- 📦 **仓库用途**：仓库包含 high-impact 热门包的历史数据，用于粗略观察 ESM 迁移进展；作者明确说明数据并不完美，不适合当作精确审计结果。
- 🛠️ **抓取脚本**：`script/crawl.js` 分析 high-impact npm 包最新版本的 `package.json`，结果写入 `data/yyyy-mm-dd.json`，运行约 15 分钟；需要 `NPM_TOKEN` 环境变量或 `.env` 文件中的 token。
- ⚙️ **分析脚本**：`script/analyze.js` 读取 `data/` 并生成 `index.svg` 和 `index.csv`，运行后需把新的 `index.csv` 粘贴回 readme。
- ✅ **运行环境**：脚本兼容仍在维护的 Node.js 版本，当前要求 Node.js 22.22.2+、24.15.0+ 或 26+；仓库未发布到 npm，需克隆后执行 `npm install`。
- ⚠️ **数据限制**：下载量可能被刷高，`libraries.io` 可能把 webpack 等项目的 fork 误认作原项目；尽管过滤了 `@types/*`，CJS 类别仍可能包含非代码包。
- 🔄 **数据源变化**：2025-12-04 的抓取从 `libraries.io` 和 npm 自身转向 `ecossyste.ms`，获得更大的热门包列表，尤其包含更多被大量依赖的包；2024-05-27 的抓取修正了若干此前误分为 dual 的包。
- 🗓️ **历史口径**：2022-11-04 之前的抓取使用 2022-11-04 的热门包列表，后续日期使用当日热门包列表，因此早期与后期的统计口径不完全一致。

### [Deno 的衰落](https://kitsonkelly.com/posts/demise-of-deno)

前 Deno 早期核心贡献者、员工 #3 Kitson P. Kelly 在 2026 年 12 月 2 日的文章《The Demise of Deno》中回顾 Deno 从 TypeScript 优先、拥抱 Web 标准和开箱即用运行时，到因 Node.js 兼容压力、团队流失及 Bun 被 Anthropic 收购等变化走向终局；他认为 Deno 团队转入 Cloudflare 是更合适的归宿，并指出在 agentic coding 兴起后，仅靠 DX 已不足以赢得运行时竞争。

- 🧩 **早期路线**：Deno 最初以 TypeScript 一等公民、Web 标准和开箱即用的开发平台为愿景，并延伸出可在本地与云端运行同一代码的 `Deno Deploy`。
- 🛠️ **社区贡献**：作者在 Deno 公布后两周内提交首个 PR，后成为员工 #3，参与 TypeScript 集成与流水线，编写 `oak` 中间件框架，并负责 VSCode 扩展及内置于运行时的语言服务器。
- ⚠️ **Node 兼容争议**：内部对 Node.js 兼容存在分歧，作者反对，认为会分散资源；Ryan Dahl 曾称这是 Deno 的生存问题，后来又说 Deno 被“sucked into the gravity well of node compatibility”。
- 🔄 **团队动荡**：2026 年 3 月 18 日社交媒体出现大量离职消息，作者形容看起来像 Stage 4 融资癌症；此后 `Fresh 2` 开发停滞并显露老态，他转用可在 Deno 下运行的 `Astro`。
- 🏢 **Bun 被收购**：Bun 被 Anthropic 收购被作者视为重大信号；他认为 Bun 已成为 `Claude Code` 的运行时，不再作为 Node.js 替代品服务其他目标，而 Node.js 也已被 Deno 和 Bun 唤醒。
- 🌐 **转入 Cloudflare**：Deno 团队转入 Cloudflare；作者认为 Ryan Dahl 擅长造更好的捕鼠器但不愿长期承担后果，Cloudflare 能让团队继续解决难题并承载长期维护。
- 💻 **迁移与反思**：作者已将多数个人项目迁回更新后的 Node.js 生态，并认为它虽不完美但比近十年前好得多；Deno 内置语言服务器、`deno doc` 和 `omp` 集成曾让他的编码代理工作顺畅。
- 🧠 **Agentic 转向**：作者认为在 agentic coding 崛起后，主攻 DX 不足以取胜；需要给代理提供可用工具和能告知好坏的工具体系，代理会自行组装甚至构建工具。

### [并肩](https://michidk.github.io/sidebyside/)

总结失败：模型未返回符合格式的摘要。

### [Wax：面向 WebAssembly 的用户友好语法 | Tarides](https://tarides.com/blog/2026-11-26-wax/)

Tarides 的 Jérôme Vouillon 发布 Wax 0.3，一种面向手写 WebAssembly 的 Rust 风格语法与工具链，可编译为与 WAT/Wasm 完全相同的指令，并在 Wax、WAT 和二进制格式之间双向转换。它源于 wasm_of_ocaml 约 27,000 行手写 WAT 运行时的维护需求，通过更接近 Rust 的表达式、引用类型和类型检查降低手写 Wasm 的阅读与维护成本，同时保留对底层指令和类型的精确控制。

- 🚀 **发布 Wax 0.3**：Wax 是面向任何手写 WebAssembly 者的 Rust 风格语法，每个构造对应一条 Wasm 指令或类型；示例加法函数编译后与手写 WAT 的 7 字节二进制逐字节一致。可通过 `opam install wax`、`npm install -g @wax-wasm/wax`、预编译二进制或浏览器 playground 使用，代码以 Apache-2.0 发布。
- 🧩 **引用与 GC 语法**：Wax 支持 Wasm GC 的 struct、array、可空/非空引用和子类型：`&t` 为非空引用，`&?t` 可为空，`e is &t` 做类型测试并生成 `ref.test`，`e as &t` 做转换；`l.value` 对应 `local.get` 加 `struct.get`。循环、赋值等也直接映射到 `loop`/`br`、`i32.add`/`local.set` 等底层指令。
- 🔄 **三格式双向转换**：同一个 `wax` 二进制可在 Wax、WAT 和 Wasm 二进制之间任意方向转换，并可就地格式化 `.wax`/`.wat`；两种文本格式互转时保留注释。命令包括编译到二进制或文本、反编译二进制、WAT 转 Wax、格式化和仅类型检查。
- 🔍 **反编译等价性**：反编译器把局部变量移到首次赋值的 `let`，把以 `br $loop` 结尾的 `loop` 识别为 `while`，把递增移入续表达式，并去掉冗余类型；`string.wat` 往返后指令流和顺序不变。`--faithful` 关闭惯用改写以保证逐指令重编译，夜间模糊测试覆盖机器生成模块（含不可达代码）；默认模式用官方测试套件按行为校验。
- 🛡️ **类型诊断**：Wax 自带类型检查器，在源码精确位置报告错误，而不是等引擎加载时验证失败；解析器数百个失败点各有说明，多由语法生成并配有自动检查，类型错误会标出错误值和建议期望类型。`.wat` 文件也获得同样的类型检查与诊断。
- 🛠️ **工具与编辑器**：提供格式化器、可配置 lint、条件编译和 source map；VS Code 扩展把整套工具链编译为 WebAssembly 在编辑器内运行，桌面版和 vscode.dev 一致。Neovim/Emacs 通过 tree-sitter 获得高亮，`wax lsp` 提供即输即诊、悬停类型、跳转定义、查找引用、重命名和补全，其他 LSP 编辑器也可用；这些能力同样适用于 `.wat`。
- ⚙️ **设计取舍**：运行时不用 OCaml 写，是因为多态比较、哈希和 marshalling 必须区分 Wasm struct、array、`&i31` 与 JavaScript 值，而 OCaml 代码只看到 OCaml 值；C/Rust 面向线性内存且无法表达 GC 引用。运行时还必须精确控制类型、转换和指令，作为与 OCaml 编译器生成代码的契约，因此选择 WAT 或 Wax 这类汇编级写法，Wax 自身不替用户做选择。
- 📈 **采用进展**：wasm_of_ocaml 的 CI 已把每个运行时 `.wat` 文件交给 Wax 类型检查和 lint；下一步是在构建时用 Wax 解析这些文件。整个运行时已可转换为 Wax、通过类型检查并编译回去（含条件编译），从近 27,000 行缩减到约 21,000 行，但正式迁移运行时语法留待后续通过反编译器完成。
