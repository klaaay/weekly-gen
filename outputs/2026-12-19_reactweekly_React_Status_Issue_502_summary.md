# [Issue #502: The most popular React links of 2026 — React Status](https://react.statuscode.com/issues/502)

### [Node.js — Node.js 26.15.1 修复了 JSON.parse 中的一个严重漏洞](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)

Node.js 项目发布安全公告，指出 Node.js 26.15.1 修复了 `JSON.parse()` 中的严重内存破坏漏洞 CVE-2026-143945，此前所有 26.x 版本均受影响。漏洞源于 V8 14.6 处理深度嵌套的畸形 JSON 文档时留下不一致的内部状态，可导致进程崩溃，项目还收到并复现了远程代码执行利用。Node.js 24 和 22 不受影响，26.x 用户应立即升级并重启相关进程。

- 🛡️ **严重漏洞**：CVE-2026-143945 定级为 Critical。当 `JSON.parse()` 拒绝某些深度嵌套、畸形的文档时，Node.js 26 内置的 V8 14.6 会留下不一致的内部状态；调用虽按预期抛出 `SyntaxError`，进程却继续以受损内存运行。用 `try`/`catch` 捕获错误或依赖框架 JSON 解析器都无法规避。
- ⚠️ **安全影响**：可远程、未认证地发送 JSON 使 Node.js 26 应用崩溃，并能实现任意代码执行。项目已收到针对官方 Node.js 26.15.0 二进制运行最小 HTTP 应用的有效利用报告，并由 Node.js 安全团队复现。
- 🧩 **利用条件**：报告中的远程代码执行利用需同时满足：端点将解析后的 JSON 原样或包装后返回，使攻击者控制响应大小；使用利用所针对的精确 Node.js 二进制；连接不经过 HTTP 反向代理。测试中前置 nginx 时利用未成功，但这些只是已收到利用的条件，不保证其他应用安全，且其他利用方式可能存在。
- 📦 **受影响版本**：Node.js 26 至 26.15.0 受影响，修复版本为 26.15.1；Node.js 27 alpha 至 27.0.0-alpha.0.3.0 受影响，修复版本为 27.0.0-alpha.0.4.0。Node.js 24 和 22 不受影响，因其搭载的旧版 V8 不包含受影响代码。
- 🔄 **修复来源**：修复是将上游 V8 变更 `c00d450dc609` 回移到 Node.js，并通过 PR #68338 合入。
- 🗓️ **公告时机**：修复随 12 月 17 日的常规版本 Node.js 26.15.1 发布，完整安全影响是在版本准备完成后才确认。由于该漏洞为 Critical，项目打破通常不在周四、周五或节假日前后发布安全补丁的安排，立即发布公告，以便用户将 26.15.1 视为安全更新。
- ✅ **建议行动**：运行 `node --version` 检查版本；若为低于 `v26.15.1` 的 `v26.x.x`，立即升级。升级后需重启所有 Node.js 进程，包括长期运行服务和基于旧基础镜像构建的容器。

### [2026年12月安全更新 | Next.js](https://nextjs.org/blog/december-2026-security-release)

Next.js 发布 2026 年 12 月安全更新，提供 `v16.5.2`（Active LTS）和 `v15.5.31`（Maintenance LTS），修复 5 个高危和 3 个中危问题，并调整 Proxy（middleware）绕过问题的分类政策；建议尽快升级，并将授权检查放在靠近数据的位置。

- 🚀 **安全版本**：`next@16.5.2`（Active LTS）与 `next@15.5.31`（Maintenance LTS）已发布，用于修复本次披露的安全问题，用户应更新 Next.js 依赖。
- 🧩 **Proxy 分类调整**：从本版本起，Proxy（middleware）绕过不再归类为漏洞，而按普通缺陷通过常规发布流程修复；Proxy 不是授权边界，官方建议在 Server Components、Server Actions、Route Handlers 或数据访问层靠近数据处做授权检查，预告中涉及的两项问题因此被重新归类为本版本的缺陷且未纳入。
- 🛡️ **Server Action 重定向**：Server Action 重定向链可能将平台凭据泄露给攻击者控制的源（GHSA-4f2j-f7g9-g3gf）；需 Server Action 先重定向到应用本地路由，再由该路由重定向到攻击者源，影响取决于服务器可用的敏感自定义请求头及其凭据范围。
- ⚠️ **distDir 暴露**：不安全的 `distDir` 配置可能暴露私有构建产物，包括 Server Action 加密密钥（GHSA-rq6j-fh97-5944）；需运维配置的构建输出目录与作为静态根提供服务的目录重叠，默认 `.next` 输出不受影响，恢复 closure secrets 还需对应的加密 bound-action 值。
- ⚡ **HEAD 拒绝服务**：未认证的 `HEAD` 请求打到流式 Route Handler 可导致无界内存分配（GHSA-88fg-wmqf-r2vf）；需流式 `GET` Route Handler 且没有显式无响应体的 `HEAD` 处理器，并且生产者在不被消费时继续工作，严格按需驱动的生产者不具备同样行为。
- 🐛 **TIFF 图像 DoS**：特制 TIFF 图像可在 Image Optimization 中造成拒绝服务（GHSA-8887-pcm3-cj28）；需攻击者控制优化器允许来源的图像字节，同源用户内容即可，不需要远程图像 allowlist。
- 🐛 **PNG 图像 DoS**：极端宽高比 PNG 图像可在 Image Optimization 中造成拒绝服务（GHSA-7v27-pfr2-q832）；同样需攻击者控制允许来源的图像字节，小压缩输入在满足总像素限制的情况下仍可造成较大的中间缩放分配。
- 💻 **跨源预取 XSS**：在 App Router 中预取跨源 `Link` 目标可导致跨站脚本（GHSA-v7pf-f7p7-pj9g）；需应用渲染受攻击者影响的 `Link` 目标并启用 segment-cache 预取，受害者只需查看页面而无需点击，CORS 和内容安全策略会影响可利用性。
- 🔑 **查询参数绕过**：重复查询参数可绕过 middleware（proxy）中执行的授权（GHSA-v3w4-h9c5-whmh）；需依赖查询参数的授权匹配，且目标端独立读取第一个重复值，目标端有效授权可防止该泄露。
- 🌐 **Turbopack 字体抓取**：Turbopack 的字体抓取信任被攻陷的证书颁发机构，可能让攻击者拦截字体抓取（GHSA-ccxq-p9j9-rxm5）；利用需具备拦截受影响字体抓取的证书能力和网络位置，不是针对已部署应用的无认证运行时请求攻击。
- 📚 **安全项目**：Vercel 通过 Open Source Bug Bounty 与安全研究人员合作保护 Next.js 等开源框架，安全问题可联系 `security@vercel.com`。

### [随着 Next.js 转向 Turbopack，webpack 支持将被弃用 | Next.js](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack)

Next.js 宣布将弃用 webpack，并在 2027 年初发布的 Next.js 17 中让 Turbopack 成为唯一打包器。目前 Next.js 16 超过九成的生产构建和开发会话已使用 Turbopack，官方同时公布构建性能提升、迁移路径以及对 Next.js 16 LTS 的延长支持，以便仍依赖 webpack 的团队按可预期的时间表完成切换。

- 🚀 **弃用时间表**：Next.js 17 将于 2027 年初移除 webpack 支持，仅保留 Turbopack；官方提前公布时间线并发布 Turbopack 迁移指南，方便团队规划升级。
- 📊 **采用率**：过去一个月，Next.js 16 的 90.4% 生产构建和 91.0% 开发会话由 Turbopack 驱动；仍在用 webpack 的 9.0% 开发会话中，超过一半（占全部会话的 4.6%）没有自定义 webpack 配置。
- ⚡ **构建性能**：在相同 CPU 核数下运行两种打包器的 Next.js 16 项目中，Turbopack 将 `next build` 中位总耗时在 4 核机器上降低 70%，8 核降低 75%，30 核降低 85%，原因是跨 CPU 核并行编译而非单线程处理模块图，并结合构建的持久化文件系统缓存避免重复编译未变更模块。
- 🔄 **开发与产物优化**：`next dev` 的持久化磁盘缓存加快重启，Fast Refresh 与 Server Fast Refresh 保持客户端和服务端编辑速度，自动内存回收避免长时间会话占用过多 RAM；tree shaking、chunking 和 export mangling 改进使生产产物大小与 webpack 持平，并提供 `next build --analyze` 的 Turbopack Bundle Analyzer 和 `next-bundle-optimizer` agent skill 检查各路由的浏览器与服务端产物。
- 🧩 **单一打包器架构**：webpack 方案需要启动并协调多个编译器实例分别构建服务端、浏览器和边缘目标；Turbopack 围绕单一多运行时模块图构建，移除协调层，使 Server Components、Server Actions 及开发到生产的一致性更简单。
- ⚠️ **维护双打包器的成本**：同时维护两套方案会增加 `next` 安装包体积，Turbopack 与 webpack 使用不同的 Fast Refresh 协议，双分支代码路径容易隐藏状态陈旧问题；webpack 的 Babel 集成还重复了 Turbopack 在 SWC 中维护的转换，可能引入细微差异。
- 🔮 **后续能力依赖**：跨部署的 `"use cache: remote"` 缓存、不可变静态资源、实验性 Go 支持（`route.go` 和 `proxy.go`）以及实验性 Rust React Compiler 等功能都依赖与 Turbopack 的深度集成；单一编译器还提供内置性能分析，便于定位并修复性能和内存问题。
- 🛠️ **迁移路径**：没有自定义 webpack 配置的项目通常只需升级到 Next.js 16.5 并从脚本中移除 `--webpack`；依赖自定义 loader、插件或别名时，Turbopack 已支持大多数 webpack loader 及 `utils`、`fs`、构建依赖等 loader API，并内置处理许多常见 loader，迁移指南提供常见模式映射，遇到缺失 API 或不兼容可在迁移讨论中反馈。
- 🛡️ **延长 LTS 支持**：Next.js 16 LTS 在 Next.js 17 于 2027 年初发布后，将继续获得关键缺陷修复和安全更新至少 18 个月，支持延续至 2028 年底；Next.js 16.5 还允许使用自定义版本的 webpack，使留在 LTS 的团队可在支持期内采用更新版本。

### [\[React\] 添加实验性的 createStore 和 use(store) · rickhanlonii · Pull Request #38728 · react/react · GitHub](https://github.com/react/react/pull/38728)

React 仓库 PR #38728 提出实验性 `createStore` 与 `use(store)` API，将状态放到组件外，并通过条件订阅、React Compiler 记忆化和默认 transition 调度来更新 UI。该设计不提供 selector，定位更接近“组件外 React 状态”而非外部 store 集成层；目前受单 root、服务端渲染和 Flight 等限制，尚处于实验阶段。

- 🚀 **实验性 API**：PR 在 `enableStore` 特性开关后新增从 `react` 导出的 `unstable_createStore`，并用 `use(store)` 读取 store；初始值通过 `createStore(initialValue)` 传入。该 PR 仍为 Open 状态，并堆叠在此前客户端缓存实现之上。
- 🧩 **条件订阅**：`use(store)` 返回当前值并让组件订阅该 store；只有实际执行到的渲染分支才会订阅。例如退款面板隐藏时不调用 `use(refunds)`，退款更新就不会触发该组件重新渲染。
- ⚡ **默认 transition 更新**：调用 `store.update(nextValue)` 会调度订阅组件更新，默认作为 transition 执行；需要同步更新 DOM 时，可用 `flushSync` 包裹更新。
- 🔄 **Reducer 支持**：`createStore` 第二个参数可传 reducer，之后向 `store.update` 传 action。reducer 在 `update` 内同步执行，因此第二次调用返回前已能算出最新结果，即使界面仍显示旧值。
- 🎯 **有意不设 selector**：该 API 不包含 selector，而是依赖 React Compiler 对组件内计算做记忆化，使组件本身成为随渲染分支变化的“记忆化 selector”。在 1024 行仅展开 16 行的例子中，只有展开行订阅并更新；更细粒度可通过嵌套 store 或用户态 `weakMemo` 实现。
- ⚠️ **当前限制**：一个 store 同一时间只能属于一个 root，不同 root 仍独立提交；Fizz 会标记可能读取 store 的边界，但不识别具体 store，因此在这些边界水合前，对无关 store 的更新也可能等待。
- 🌐 **SSR 与水合一致性**：服务端渲染初始 store 值，并在水合时复用；若水合挂起，store transition 可等待，以保证同一 store 的多个读取者同步。Suspense 边界和列表重试会收集并订阅读取；Server Components 中读取 store 以及通过 Flight 传递 store 均会被拒绝。
- 💬 **生态定位与外部队列**：作者明确该 API 不是 flux 类 store 的替代品，也不是为其提供集成的接口；外部 store 的并发订阅预计由未来的 `use(observer)` 承担，同步用户反馈场景则计划使用 `createOptimisticStore`。
- 📊 **基准与体积**：作者在 react-redux-benchmarks #44 的对比中报告，`use(store)` 合并分组约为 tuned react-redux 的 0.50×、stock 9.3.0 的 0.38×，多轮结果更低；同时体积检查显示部分实验性和 React Native 产物增长约 3%–8%，该设计仍需社区验证和调优。
- 🛠️ **工具链集成**：PR 还覆盖了 DevTools 钩子检查、Profiler 中对 store 变更的归因、Hooks ESLint 规则与编译器规则，以及 Fast Refresh 相关测试，使实验性 API 能进入现有开发工具链。

### [Trigger.dev | 面向持久化 AI 智能体的开源平台](https://trigger.dev/?utm_source=fnf&utm_medium=newsletter&utm_campaign=october&utm_term=react-weekly&utm_content=homepage)

Trigger.dev 发布远程 MCP 服务器，向 AI 代理开放 142 个工具和可配置权限，使其能够安全调用持久化任务与工作流能力。Trigger.dev 是面向 TypeScript 的开源平台，用于构建可长期运行、可重试并具备弹性扩展能力的 AI 代理和工作流，支持流式输出、人机协同、完整可观测性以及自定义构建运行时，并采用 Apache 2.0 许可证、支持自托管。

- 🚀 **远程 MCP 发布**：远程 MCP 服务器提供 142 个工具，并支持配置权限，让 AI 代理以自主、高效且安全的方式使用 Trigger.dev 的任务和工作流能力。
- 🧩 **持久化 AI 代理**：可在 TypeScript 中构建持久化聊天代理，运行可跨越刷新、重新部署和崩溃；支持工具调用、人机协同审批、流式响应和完整可观测性，`needsApproval: true` 会暂停等待人工批准并保持运行存活。
- ⚙️ **长时任务执行**：将长时异步 AI 任务卸载到平台基础设施，提供队列、并发控制、自动重试和弹性扩展，无需管理服务器，没有超时限制，并仅按代码实际执行时间计费。
- 🔄 **重试机制**：支持任务级重试配置，包括 `maxAttempts`、超时和随机化；同时提供 `catchError()`、`retry.onThrow()`、`retry.fetch()` 与 `trigger.config`，可按错误类型和响应精细控制重试，被捕获的错误不会触发重试。
- 🌐 **实时状态与流**：Realtime 可在应用中展示任务运行状态和元数据，并通过 Realtime API 将任意提供方的 LLM 响应流转发到前端，无需额外 API 路由。
- 🛠️ **自定义运行时**：不限制运行环境，可自由定制构建过程、产物和容器镜像，并支持 Python、Prisma、Puppeteer、esbuild、FFmpeg、apt-get 软件包及自定义构建扩展。
- 📊 **可观测性与发布安全**：提供错误与队列告警、高级运行过滤、批量操作、日志与追踪以及 LLM 和代理观测；每次部署采用原子版本，避免代码变更影响已启动任务，并可选择环境变量仅在运行、构建或两者中可用。
- 📦 **开源与自托管**：Trigger.dev 采用 Apache 2.0 许可证，源代码可查看、可贡献且支持自托管，GitHub 星标超过 17k，并提供 SOC 2 Type II、HIPAA BAA 和 GDPR 合规支持。

### [Vercel 推出：React 最佳实践](https://vercel.com/blog/introducing-react-best-practices)

该项目将 10 多年 React 和 Next.js 性能优化经验整理为面向 AI agents 和 LLM 的结构化仓库 `react-best-practices`，通过按影响排序的规则帮助团队优先解决请求瀑布和包体积等高收益问题，减少用户会话中的等待时间、卡顿和重复成本。

- 🚀 **发布与定位**：`react-best-practices` 是面向 AI agents 和 LLM 的结构化仓库，沉淀 10+ 年 React 与 Next.js 优化经验，聚焦生产代码中常见的异步串行、客户端包膨胀和过度重渲染问题。
- 🧩 **优先级排序**：核心思想是按影响排序：先消除异步瀑布和减小 bundle size，再处理服务端性能、客户端数据获取和重渲染优化；仓库包含 40+ 条规则、8 个类别，影响评级从 CRITICAL 到 LOW，帮助团队确定修复顺序。
- 📦 **规则分类**：八类规则包括消除异步瀑布、包体积优化、服务端性能、客户端数据获取、重渲染优化、渲染性能、高级模式和 JavaScript 性能，每条规则都提供影响评级以及错误写法和修复写法的代码示例。
- 🛠️ **异步示例**：在 `handleRequest` 示例中，错误写法在检查 `skipProcessing` 前就 `await fetchUserData`，导致跳过分支仍然等待；正确写法先返回 `{ skipped: true }`，只在需要时再等待数据，避免阻塞未使用的代码。
- 🧠 **AGENTS.md**：单个规则文件会编译成 `AGENTS.md`，供编码代理在代码审查、重构和优化建议时查询，让团队在大型代码库中保持一致决策。
- 💻 **Agent Skills**：这些实践还封装为 `Agent Skills`，可安装到 Opencode、Codex、Claude Code、Cursor 等编码代理，安装命令为 `npx skills add vercel-labs/agent-skills`；代理发现级联 `useEffect` 或重型客户端导入时可引用这些模式并提出修复。
- 🔍 **生产来源**：规则来自真实生产性能工作，例如将同一消息列表的 8 次遍历合并为单次、并行执行互不依赖的数据库 await 以将总等待时间减半，以及用 `useState(() => JSON.parse(...))` 延迟初始化，避免每次渲染都从 `localStorage` 解析 JSON 配置。

### [agent-skills/skills/react-best-practices/rules（main 分支）· vercel-labs/agent-skills · GitHub](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices/rules)

Vercel Labs 的 agent-skills 仓库中，react-best-practices 技能在 `rules` 目录下以独立的 Markdown 文件维护 React 最佳实践规则，这些规则覆盖异步数据、打包体积、客户端事件、JavaScript 性能、渲染与重渲染、服务端缓存等主题，并配有章节与模板文件，便于 Agent 按结构化规则复用。

- 📦 **规则目录结构**：`agent-skills/skills/react-best-practices/rules` 下每条规则对应一个 `.md` 文件，另有 `_sections.md` 和 `_template.md` 用于组织章节与创建规则模板。
- 🧩 **按主题分组**：规则文件名按前缀形成 clear 分类，包括 `advanced-`、`async-`、`bundle-`、`client-`、`js-`、`rendering-`、`rerender-` 和 `server-`，覆盖 effect 依赖、并行请求、按需加载、事件监听、渲染与状态优化、服务端缓存或鉴权等场景。
- 🛠️ **具体规则示例**：目录中的规则示例包括 `async-parallel`、`bundle-barrel-imports`、`client-passive-event-listeners`、`rendering-content-visibility`、`rerender-derived-state-no-effect`、`server-cache-lru`，以及 hydration、Suspense 边界、资源提示和 defer、async 脚本等具体优化点。

### [React 终于解决了它最大的问题：useEffectEvent 的乐趣 - LogRocket Blog](https://blog.logrocket.com/react-has-finally-solved-its-biggest-problem-useeffectevent/)

React 团队推出新 Hook `useEffectEvent`，用于把 `useEffect` 中的事件逻辑与响应式依赖解耦，避免常见的失效闭包、无效重置和无限循环。文章通过用户名定时消息示例，对比依赖数组、`useRef` 与 `useEffectEvent` 的写法，并展示如何封装更干净的 `useInterval` 自定义 Hook；该 Hook 可在 React 19.2 中试用，被视为提升 React 应用可靠性的重要增强。

- ⚠️ **问题背景**：`useEffect` 是 React 常见 bug 来源之一；Cloudflare 曾误把每次渲染都会改变身份的对象放入依赖数组，引发无限循环并导致自有 dashboard 不可用。React 编译器可稳定对象引用，`useEffectEvent` 则进一步把对象移出依赖数组。
- 🧩 **失效闭包**：示例中定时器在空依赖 `useEffect` 内捕获了 `userName` 初值 Bob，输入更新后登录消息仍显示旧名字；把 `userName` 加入依赖数组虽能修复旧值，却会清理并重建定时器，使计时每次从 1 秒重新开始。
- 🔧 **useRef 方案**：旧写法用 `useRef` 保存 `userName` 并在每次渲染更新 `current`，`useEffect` 读取 `nameRef.current` 且保持空依赖，从而避免重置；效果可行，但代码较笨重。
- 🚀 **useEffectEvent**：`useEffectEvent` 可创建 effect 事件或 getter，例如 `const getName = useEffectEvent(() => userName)`；在 `useEffect` 内调用它始终获得最新 `userName`，不会 stale，也无需把 state 放入依赖数组。
- 🎯 **分离逻辑**：更一般的用法是把 tick 处理逻辑放入 `useEffectEvent`，让 `useEffect` 只负责计时器；这能避免错误依赖数组导致的 stale closure、无效重置或无限循环，使 effects 更可靠。
- 📦 **自定义 Hook**：可封装 `useInterval(onTick)`，内部用 `useEffectEvent` 包装回调并管理定时器；面对可调 `timeout` 的挑战，作者使用第二个 `useEffectEvent` 读取最新 timeout，配合递归 `setTimeout` 和 `mounted` 标志完成清理。
- ✅ **版本与意义**：文章建议在 React 19.2 中试用 `useEffectEvent`；它与 React 编译器一起提升代码可靠性和韧性，核心价值是让 `useEffect` 与 state 解耦，减少依赖数组相关缺陷。

### [2026 年 React 库 - Robin Wieruch](https://www.robinwieruch.de/react-libraries/)

2026 年 React 生态已从单一库扩展为覆盖项目启动、服务端渲染、状态与数据获取、路由、样式、UI、工程化、认证、后端数据库、托管测试、国际化、富文本、支付、桌面移动端与 AR/VR 的完整技术栈。核心变化是 React Server Components/Functions 推动组件与服务端数据获取前移，React Compiler v1.0 自动记忆化减少手动 `useMemo`/`useCallback`，TanStack Start、React Router v7、Astro 等形成多框架选择，Tailwind v4、headless UI 与构建时 CSS-in-JS 成为样式主流，工具链则向 oxlint/oxfmt、Biome、Drizzle、Hono、Tauri 等更快或更类型安全的方向演进。

- 🚀 **项目启动**：客户端渲染优先选 Vite；全栈应用默认看 Next.js，其内置多种渲染、文件路由、API 路由并支持 RSC/RSF；TanStack Start 于 2026 年 3 月发布 v1.0，主打类型安全路由、服务端函数与 SSR，RSC 仍为实验性；静态内容可选 Astro，仅向浏览器输出 HTML/CSS 并按需加载 JS。React Router v7 合并 Remix 后同时提供路由库与全栈框架模式。
- ⚡ **React Compiler 与服务端化**：React Compiler 于 2025 年 10 月达到 v1.0，Vite、Next.js、Expo 开箱支持，可自动记忆化组件和 Hook，使多数手动 `useMemo`、`useCallback` 工作消失；同时 RSC/RSF 自 2023 年起推动组件从客户端迁往服务端，服务端取数可减少客户端数据获取库需求。
- 📦 **包管理与 Monorepo**：npm 是默认且最普及；pnpm 因速度和磁盘效率成为许多新项目默认；Bun 提供包管理、运行时、打包和测试的一体化工具链且安装最快。多包项目可用 npm/pnpm workspaces，配合 Turborepo 改善流水线，Nx 适合更大或多语言 monorepo。
- 🧠 **状态与数据获取**：本地状态用 `useState`/`useReducer`，少量全局状态用 `useContext`，大量全局状态首选 Zustand；服务端状态用 TanStack Query 处理缓存和乐观更新，Redux 项目可用 RTK Query；URL 中的筛选、分页等状态可用 nuqs 的类型化 search params；前后端同属 TypeScript 时 tRPC 提供端到端类型安全。
- 🔄 **路由**：React Router 现分经典客户端路由库与全栈框架两种模式，框架模式包含 loader、action、服务端渲染和实验性 RSC；TanStack Router 以 TypeScript 类型推断见长，并与 TanStack Start 配套；两者都在推进 RSC 支持。若仅学习 React，可先用条件渲染理解页面级组件替换，但它不是路由替代品。
- 🎨 **样式方案**：Tailwind CSS v4 于 2025 年 1 月发布，配置从 `tailwind.config.js` 迁至 CSS 的 `@theme`，Oxide 引擎更快且自动检测内容源；CSS Modules 仍是可靠的 CSS-in-CSS 方案；需要 JS 风格但不想承担运行时成本可选 PandaCSS 或 vanilla-extract。styled-components 自 2025 年 3 月起进入维护模式，Emotion 主要因 MUI 依赖而存续，二者运行时方案与 RSC 存在冲突。
- 🧩 **UI 组件库**：完整设计系统可选 Mantine v8、Chakra UI v3、MUI、Ant Design 等；趋势是 headless UI 配合 Tailwind，shadcn/ui 自 2023 年起成为事实标准，2026 年可基于 Radix 或 Base UI 原语安装 blocks；Base UI 于 2026 年发布 v1.0，React Aria、Ark UI、Ariakit、Daisy UI v5 也是常见选择。
- 📊 **图表可视化**：需要完全自定义时用低层 D3；Recharts 提供开箱图表和良好组合性，是 shadcn/ui charts 的基础；Tremor 适合 SaaS 仪表盘，visx 更偏 D3 低层，nivo、react-chartjs、Victory 也可选，Victory 开发已放缓。
- 📝 **表单与校验**：React Hook Form 仍是表单默认选择，常与 zod 搭配校验；TanStack Form 已稳定并在类型安全复杂表单中快速增长；Conform 适合 Next.js App Router 或 React Router 框架模式下的渐进增强 server action 表单。Formik 和 React Final Form 基本不再维护，不建议新项目采用。
- 🛠️ **代码规范与工具链**：ESLint v9 的 flat config 与 Prettier 是成熟保守组合；2026 年新项目可关注 Rust/Go 替代方案：oxlint 复用 ESLint 插件生态且更快，oxfmt 与 Prettier 兼容并宣称约 30 倍速度，但 oxfmt 处于 beta、类型感知 oxlint 规则处于 alpha；需要稳定单二进制工具可选 Biome v2；tsgo 是 TypeScript 7.0 的更快替代，2026 年 4 月起处于 Beta。
- 🛡️ **认证**：生产环境推荐第三方认证：Better Auth 是 2026 年自托管开源方案的事实选择，Auth.js v5 维护者已引导新项目转向 Better Auth；Clerk、Kinde 为付费方案，AuthKit 提供托管登录与企业 SSO/SCIM，Stack Auth 是可自托管开源替代；已用 Supabase、Convex 或 Firebase 时可直接采用其认证。
- 🏢 **后端与数据库**：全栈 React 可依托 Next.js、Astro、React Router v7 或 TanStack Start；纯 JS/TS 后端中 Hono 是 2026 年边缘运行时优先选择，tRPC v11 提供端到端类型安全，Express v5 已支持现代异步中间件，Fastify、NestJS、Elysia 也可选。数据库 ORM 方面 Drizzle 于 2025 年末周下载量超过 Prisma，适合 serverless/edge；Prisma 生态成熟，Kysely 是轻量查询构建器；Supabase、Firebase、Convex、Neon、Turso、Xata 构成常见托管数据库选择，PlanetScale 已转向企业市场。
- 🌐 **托管与测试**：托管可选 Vercel、Netlify、Cloudflare、Render、Fly.io、Railway 或云厂商；Vercel 对 Next.js 体验最顺，但免费层不允许商业使用且带宽和函数调用超量可能收费，Cloudflare 对全栈 React 和免费带宽更有吸引力，Coolify 是成熟的自托管 PaaS。测试默认 Vitest v3 加 React Testing Library，Jest v30 仍用于遗留 CommonJS 和 React Native；E2E 首选 Playwright，Cypress 适合已有投入团队。
- 🔑 **国际化、时间与不可变数据**：国际化默认 react-i18next，Next.js 常用 next-intl，Paraglide JS 以编译时和类型安全 `m.key()` 函数实现更小包体；Lingui、FormatJS 仍可选。时间库可选 date-fns v4 或 Day.js，Temporal API 于 2026 年 3 月进入 TC39 Stage 4 并纳入 ES2026，近期浏览器已原生支持，Safari 仍在追赶。不可变数据常用 Immer，Mutative 提供更快运行时替代，但 React Compiler 的自动记忆化已缩小手动不可变处理的场景。
- 📚 **富文本、邮件与支付**：富文本编辑器默认 Tiptap v3，BlockNote 提供 Notion 式块编辑与 Yjs 协作，Plate 适合 shadcn/ui 生态，Lexical 由 Meta 支持；邮件用 react-email，Resend 与其集成紧密，jsx-email 为 Tailwind 优先替代。支付常用 Stripe 与 PayPal，需要 Merchant of Record 时可考虑 Paddle、Polar.sh、Lemon Squeezy 或 Braintree。
- 📱 **桌面、移动与 AR/VR**：跨平台桌面新项目默认推荐 Tauri，Tauri 2.0 支持 iOS/Android 且二进制和内存占用显著低于 Electron；需要成熟 Chromium 生态时仍选 Electron。移动端 React Native 的默认框架是 Expo，New Architecture 已默认开启；跨 Web/移动统一组件可用 Tamagui，Solito 连接 React Navigation 与 Next.js。AR/VR 可用 react-three-fiber、@react-three/drei 与 @react-three/xr。
- 🔗 **文件上传与拖拽**：文件上传可由原生文件输入配合 react-dropzone 完成，后者仍是标准 headless 拖放区但维护较轻；拖拽排序可用 react-beautiful-dnd 的继任者或 dnd-kit，dnd-kit 在 2025 至 2026 年重新发布重构后的核心包，Pragmatic drag-and-drop 适合框架无关的性能场景。
- 🎯 **原型与组件文档**：AI UI 生成器成为从想法到组件的最快路径，v0 默认生成 Tailwind 与 shadcn/ui 的生产级 React 并带编辑器、Git 和数据库连接；Lovable 适合 React + Supabase 全栈 MVP，Bolt.new 适合浏览器内执行与框架灵活性；Figma 仍是设计交付标准。组件文档常用 Storybook，Storybook 9 内置基于 Vitest 的测试并缩小安装体积；Ladle 冷启动更快，Docusaurus 适合通用文档站。

### [投射 React — Tanner Linsley](https://tannerlinsley.com/posts/projecting-react)

TanStack Start 作者 Tanner Linsley 发布实验性项目 `@tanstack/redact`，它不是 React 的 fork，而是按 TanStack Start 实际需求从 React 19 公共 API 重新投影出的精简运行时。由于 React 经 Vite 打包约 60 KB gzip，且 `preact/compat` 在 `use()`、server actions、portals、错误边界和水合边界上已与 React 19 漂移，作者转向按需裁剪：以约 7.08 KB gzip 的最小核心加 8 个可开关特性，覆盖 JSX、hooks、SSR streaming、hydration 与 RSC，并通过真实 `react-server-dom` 保留 Flight 兼容性。项目借助 AI 在一天内完成主体，已在 tannerlinsley.com 与 tanstack.com 两套生产站点运行，客户端运行时体积较 React 降低约 80%–85%，多数指标持平或改善，但 RSC 密集页面出现已定位的 LCP 回退。作者强调它仅作窄范围实验，不进入 TanStack Start，也不作为替代 React 推广。

- 🧩 **核心机制**：最小核心约 7.08 KB gzip，包含 fiber reconciler、带 key 的子节点 diff、宿主 DOM 挂载更新、标准 hooks、原生事件绑定、Fragments 与 JSX runtime；并发渲染、时间切片、lane 调度器、React DevTools 与 Flight 客户端反序列化未实现，`useTransition` 和 `useDeferredValue` 同步执行，`startTransition` 仅调用 `fn()`，调度器退化为 microtask 包装。
- ⚙️ **可开关特性**：核心之上有 8 个带真实实现和 stub 的特性：portal、context、suspense、memo、forwardRef、lazy、classComponents、hydration，关闭后约节省 20 B 至 1270 B gzip；Vite 插件直接把 `index.js` 换成 `stub.js`，使完整代码不进入模块图并由 tree-shaking 移除，无运行时分支。预设 `full` 为 9.39 KB，`nano` 为 7.08 KB，支持按特性覆盖，例如 `full` 去掉 hydration 或 `nano` 加 context 与 suspense。
- 🔄 **RSC 兼容**：投影未重写 RSC 机制，服务端使用真实 `react-server-dom` 做 Flight 序列化，客户端反序列化也委托给同一包；`tanstack.com` 的 RSC 博客和文档渲染器可端到端运行且未发现功能回归，但 RSC 密集页面的 LCP 增加 8%–43%，受影响页面仍处于 Core Web Vitals 的 Good 区间（<2.5s），作者称修复路径明确。
- ⚡ **体积与性能**：对比 React 19.2.3，`react-dom/client` 从 60.3 KB 降至 `full` 9.39 KB、`nano` 7.08 KB，完整客户端运行时从约 60 KB 降至约 11.47 KB 或 9.92 KB；基准中 router 导航循环 78.1 hz 对 34.9 hz（2.24 倍），SSR 约 168 hz 对 48 hz（约 3 倍），480×100 稳定列表重渲染在 `@tanstack/redact@0.0.10` 修复后为 37.3 ms 对 45.5 ms。700/700 单元与集成测试通过，作者改用真实 Chrome 加 Playwright 作为性能基准，认为 jsdom 的性能排序会误导优化。
- 🛠️ **生产缺陷修复**：真实流量暴露了多类 React 核心式缺陷：`placeChildrenInOrder` 必须反向遍历子节点，`useEffect` 清理必须在 passive drain 时执行，`use(promise)` 与 `lazy` 在水合中途挂起需要匹配祖先 Suspense 守卫，受控输入每次按键需触发带 `event.nativeEvent` 别名的 `onChange`，SSR 的 shell 与 bootstrap 需缓冲后单次 `TextEncoder.encode` 加 `enqueue`。这些问题均在描述现象后一次性修复，说明投影复现了与 React 相同的失败模式和不变量。
- 🌐 **站点实测**：tannerlinsley.com 上 JS 传输从 144.1 KB 降至 96.5 KB（−33.0%），Lighthouse 性能中位数 99→100，FCP 与 Speed Index 下降 18.1%，LCP 下降 12.1%，移动端 FCP 下降 18%–22%、LCP 下降 12%–13%，TBT 与 CLS 保持 0；tanstack.com 上总应用客户端 JS 减少 980 KB（占完整应用包 4.7%），桌面 FCP 改善 4%–17%，移动 FCP 最多改善 14%，性能分数持平，非 RSC 页面 LCP 持平，TBT 与 CLS 保持 0。
- 🧭 **定位与边界**：`@tanstack/redact` 已发布到 npm 供作者项目和好奇者试用，但不进入 TanStack Start、不作为任何 TanStack 包依赖，当前部署范围仅 tannerlinsley.com 与 tanstack.com 两个站点；作者不营销它，因为公开推广一个“替代 React”会带来基准比较、并发模式困惑和社区注意力成本，而它的价值正来自只围绕特定应用形态的狭窄定位。
- 📚 **理念与建议**：作者借用“代码是思想的物化视图”的观点，认为 AI 让重新生成代码的成本大幅下降后，公共 API 是稳定的基础表，具体实现可以成为面向不同消费者的投影，类似 Linux 发行版或歌曲混音；建议默认仍使用上游库，但要关注自身消费者的真实形态，避免继续交付不再需要的通用能力。他也认为这类投影可作为 React 公共 API 使用情况的反馈，但不应被当成对 React 核心团队的提案。

### [推出 TanStack Redact | TanStack Blog](https://tanstack.com/blog/introducing-tanstack-redact)

TanStack 发布 TanStack Redact 0.2.0，这是浏览器端 React 与 React DOM 的精简替代实现，通过实现应用所用的 React API 来承担渲染与更新，让现有 React 应用无需修改代码即可在构建配置接入后减小浏览器端 JavaScript 体积；本次版本提供 TanStack Start、Vite、Vinext 和 Next.js 的稳定浏览器集成。

- 🚀 **正式发布**：TanStack Redact 0.2.0 发布，提供 TanStack Start、Vite、Vinext 和 Next.js 的稳定浏览器集成；Vinext 与 Next.js 同时覆盖 App Router 和 Pages Router，包括仅使用 Pages Router 的应用。
- 🧩 **核心机制**：Redact 在浏览器端实现 React 应用渲染和更新 UI 所需的 API，作为 React 和 React DOM 的精简替代品；加入构建配置后，现有 React 导入、组件、Hook 和依赖会在浏览器中使用 Redact，无需修改应用代码。
- 🌐 **框架协作**：在 Vinext 和 Next.js 中，React 仍负责服务端渲染和 Server Components，框架继续管理路由、缓存与 Server Action 传输，Redact 只接管 hydration 和客户端渲染，因此可保留原有框架。
- ⚡ **体积节省**：官方用同一小应用对比 gzip 后客户端 JS 与 CSS 总量：TanStack Start 节省 47.0 KB（43.0%），Vite 节省 48.1 KB（70.5%），Vinext 节省 39.3 KB（28.5%），Next.js 节省 35.7 KB（20.4%）；这些是包含懒加载块的整包总量，会随应用变化。
- ⚙️ **可选裁剪**：上述为默认 Redact 构建，Start 和 Vite 在禁用应用及依赖未使用的可选功能后可进一步缩小；示例中 Start 降到 59.8 KB，纯客户端 Vite 应用降到 12.6 KB。
- ⚠️ **渲染权衡**：Redact 采用同步渲染，不包含 React 的时间切片或可中断渲染；虽然覆盖 Suspense、过渡、待处理表单和乐观状态，但繁重渲染仍可能延迟输入，建议在自身最繁忙的页面测试，兼容性指南说明了边界。
- 📊 **基准表现**：Vinext 基准测试运行六轮，应用体积从 154.9 KB 降至 115.5 KB，减少 39.4 KB；生产构建时间基本不变，开发启动略快，但该基准未衡量浏览器渲染或 hydration 速度。

### [构建坚不可摧的 React 组件 - Shu Ding](https://shud.in/thoughts/build-bulletproof-react-components)

文章面向 React 组件开发，讨论组件在 SSR、水合、多实例、并发渲染、异步子节点和 Portal 等非预期环境下如何保持健壮，并以主题组件示例给出一组防御性写法，强调组件应按“在他人页面和未来 React 中也能工作”来设计，而非只覆盖当前页面的正常路径。

- 🛡️ **服务端渲染安全**：在 Next.js、Remix 等 SSR 环境中，组件初始化时直接读取 `localStorage` 会因服务端不存在该 API 而崩溃；应先用默认值初始化，再在 `useEffect` 中读取浏览器数据，将访问推迟到客户端。
- 🎨 **水合无闪烁**：仅在 `useEffect` 中恢复主题会导致服务端先渲染浅色、水合后再切到深色，出现错误主题闪烁；可在浏览器绘制和 React 水合前注入同步内联脚本，直接设置目标元素的 class，避免不匹配和闪烁。
- 🧩 **多实例隔离**：内联脚本若使用硬编码 `id='theme'`，多个 `ThemeProvider` 会争用同一元素；使用 `useId` 为每个实例生成稳定且唯一的 ID，并在脚本中按该 ID 定位元素，即可安全共存。
- 🔄 **并发请求去重**：Server Component 从数据库读取用户偏好时，同一组件在多个位置渲染可能产生重复查询；用 `React.cache` 包装 `getPreferences(userId)`，可在同一请求内去重，使并发调用只命中数据库一次。
- 🔗 **组合兼容**：通过 `React.cloneElement` 向子节点注入数据，在 React Server Components、`React.lazy` 或 `use cache` 下可能遇到 Promise 或不透明引用而失效；改用 Context 提供值、子组件通过 `useContext` 读取，可避开克隆和 prop drilling。
- 🌐 **Portal 事件绑定**：把 `keydown` 监听器绑定到全局 `window`，在弹出窗口、iframe 或 `createPortal` 场景中可能失效；通过 ref 获取元素的 `ownerDocument.defaultView`，将监听器绑定到组件实际所在的窗口，并在清理时移除。
- ⚡ **视图过渡**：React 19 的 `<ViewTransition>` 不会自动为普通状态切换播放动画，面板会直接切换；状态更新需包在 `startTransition` 中，过渡才会平滑执行。
- ⚠️ **Activity 副作用**：`<Activity>` 会保留隐藏组件的 DOM，而 `<style>` 对 `:root` 的修改属于 DOM 级副作用，隐藏后深色主题仍可能生效；可用 ref 配合 `useLayoutEffect` 在隐藏时把样式表的 `media` 设为 `not all`，恢复显示时再设回 `all`。
- 🔑 **敏感数据防泄漏**：Server Component 把包含会话令牌的 `user` 对象传给行为不受控的组件时，令牌可能被继续传入 Client Component 并被序列化发送；React 实验性的 `experimental_taintUniqueValue` 可标记 `user.token` 为仅服务端可用，若传给客户端会抛错，`taintObjectReference` 可保护整个对象。
- 🧠 **正确性持久化**：`useMemo` 只是性能提示而非语义保证，React 可能在 HMR、离屏组件或未来优化中丢弃缓存，导致随机主题色闪烁；当正确性依赖值持久存在时，应使用 `useState` 保存，并在 `baseTheme` 变化时重新生成。

### [管理的绝对现状 - Infrequently Noted](https://infrequently.org/2026/07/state-management/)

文章批评前端“状态管理”术语被滥用，指出 React 生态中的多数“状态管理”库实际上只是在封装、过滤、转换或传播状态变更通知，概念上更接近事件总线和 pub/sub。真正的状态管理必须处理时间、顺序与冲突解决；具备向量时钟等时间感知机制的 CRDT、OT 和同步系统更适合离线优先与实时协作，Y.js、Zero、Fluid 等已提供可实践路径。

- 🧠 **核心论点**：文章认为 MobX、Recoil、Jotai、XState、Apollo、Redux、TanStack Store、Zustand 等工具并未真正管理状态，而是传播状态变更通知，必要时提供临时后处理或缓存，表达力上类似事件总线和 pub/sub。
- 🗓️ **时间与顺序**：真正管理状态意味着随时间正确应用变更并解决冲突；缺少时间和顺序概念的系统只能处理无序、无时间戳的更新，乐观 UI 更新也会变成负担，内部带有向量时钟等时间元数据是识别这类系统的信号。
- 🧩 **问题根源**：状态更新来自不同来源，频率和粒度各异，仅靠事件总线抽象难以判断哪些更新“正确”；跨机器管理数据与跨过去、当前和未来管理数据本质相同，未来重启的应用实例可视为运行在另一台计算机上。
- 🛠️ **实用系统**：Y.js 将 CRDT 用于文本编辑；Zero 是 Replicache 的继任者，面向实时协作和数据同步，提供 OSS 或托管版本；Fluid 是微软开源的同步与协作系统，借鉴 OT。这些系统因处理时间和冲突而自然支持离线优先与实时协作。
- 📦 **其他选择**：PouchDB 仍在更新，但冲突解决策略过于简单，不建议用于新的生产项目；RxDB 把冲突处理留给使用者，但有 CRDT 集成方案；Replicache 实现完整状态同步和较好的冲突控制，已开源但 Rocicorp 支持有限，适合觉得 Y.js 过于复杂但仍需要离线优先或本地优先及云端权威存储的团队。
- ⚠️ **限制与例外**：Google Docs API 实际是 Google Docs 和 Docs Offline 背后实时编辑 OT 系统的外部入口，但服务端和客户端实现均非 OSS 且不可自托管，因此无法推荐；小型组件可使用无历史状态机或状态图，但应用级冲突不能继续依赖无时间维度的传播系统。
- 🎯 **结论建议**：应先承认这些工具“不管理状态”，再采用具备时间感知和冲突解决能力的同步系统；正确排序数据变更后，离线使用和实时协作会成为自然结果，数据模型也不再依赖拼凑式状态集合。

### [Laravel Cloud 上的 Next.js](https://laravel.com/cloud/nextjs?utm_source=cooperpress&utm_medium=newsletter&utm_campaign=laravel_launch_dec26&utm_content=react_1218)

Laravel Cloud 将 Next.js 应用纳入其托管平台：从代码仓库自动识别项目与运行时，在统一账单和团队下同时部署前端与后端 API，并提供边缘网络、自动扩缩、缩容到零、托管数据库与缓存、后台任务、CLI 与 MCP 等生产能力；起步价为每月 5 美元，适合希望减少基础设施配置与运维的 Next.js 团队。

- 🚀 **Next.js 托管支持**：连接 GitHub、GitLab 或 Bitbucket 仓库后创建应用，Cloud 从 `package.json` 检测 Next.js 并读取应用的 start 脚本，无需编写配置或流水线；部署后可直接获得可分享 URL。
- 🧩 **依据锁文件选择运行时**：支持 Node.js、Bun 和 Deno，由锁文件决定默认运行时，例如 `package-lock.json` 选择 Node.js、`bun.lock` 选择 Bun，Deno 对应 `deno.lock` 或 `deno.json`；可在环境设置中切换版本。
- 🏢 **前后端同仓分应用**：同一个 monorepo 中可将 Next.js 前端和 API 各部署为一个独立应用，各自独立扩缩，共享一份账单和团队管理。
- 🌐 **边缘网络与安全**：启用边缘网络 DDoS 防护、CDN 和边缘缓存，示例区域为 US East (Ohio)，并提供 DDoS 防护与 WAF；托管能力还包括对象存储、预览环境等。
- ⚙️ **自动扩缩**：根据实时请求流量以及 CPU 和内存自动扩缩，UI 示例显示 1–5 个副本，扩缩过程零停机。
- ⚡ **缩容到零**：计算、数据库和缓存可一起进入休眠，闲置时不收取计算费用，并以中位数 500 ms 唤醒；定时任务也能唤醒休眠应用执行。
- 🔄 **数据库与缓存注入**：可一键附加 Serverless Postgres、Laravel MySQL、Valkey 缓存或对象存储；Cloud 注入 `DATABASE_URL` 和 `REDIS_URL`，Prisma、Drizzle 及多数客户端可直接读取，迁移在部署命令中运行。
- 🧪 **ISR 缓存行为**：Next.js 增量静态再生 ISR 可用；默认每个副本维护自己的 ISR 缓存，且每次部署会清空缓存。若需跨副本一致，应使用基于 Laravel Valkey 缓存的自定义 cache handler。
- 🔑 **环境变量**：变量注入运行中的 Next.js 进程，服务端通过 `process.env` 读取；每次部署还会设置 `NODE_ENV=production` 和 `NEXT_PUBLIC_SITE_URL`，修改 `NEXT_PUBLIC_` 变量后需重新部署。
- 🛠️ **后台与定时任务**：队列消费者可作为后台进程运行在应用内或独立 worker cluster，异常退出后会自动重启；Laravel Cloud scheduler 按计划执行重复命令，无需自建 cron 服务器。
- 🧠 **Agent 与自动化部署**：可将 agent 指向 Next.js quickstart，通过 Cloud CLI 和 MCP 完成生产部署。
- 💻 **三步部署流程**：连接仓库并让 Cloud 检测 Next.js，按需一键附加数据库、缓存或 bucket 并自动注入凭据，然后推送到分支触发部署并上线。
- 📦 **定价与费用控制**：Starter 计划每月 5 美元起，包含 5 美元使用额度，首月免费；缩容到零的 Next.js 应用在休眠期间不支付计算费用，并可通过 spending limit 设置月度账单上限。

### [什么是文档生成？完整指南](https://developer-api.foxit.com/developer-blogs/api-guides-tutorials/what-is-document-generation/?utm_source=draftdev&utm_medium=newsletter&utm_campaign=reactstatus_20261218)

文章围绕文档生成 API 展开，说明如何用 Word 模板加结构化 JSON 数据确定性地生成 PDF 或 DOCX，并以 Foxit DocGen API 为例拆解令牌语法、表格循环、条件字段、单次同步 POST 流程、请求限制、返回格式，以及保险、医疗、政务、SaaS 和教育等场景与选型要点，强调其相对手工合并、版本漂移和审计缺失的可追溯优势。

- 🧩 **核心机制**：文档生成由模板、数据载荷和渲染引擎三部分组成，模板方负责版式与品牌，数据方负责字段值，引擎执行合并契约；同一 JSON 载荷与同一模板版本始终产生相同输出，并留下可追踪的 API 调用记录。它不同于电子签名收集签名、文档管理系统存储版本和 OCR 从文档抽取数据，而是把数据写入模板生成新文档。
- ⚠️ **手工流程失效**：手工 Word 流程在规模化时出现三类问题：共享文件夹导致模板版本漂移且无法追溯产物来源；复制粘贴和邮件合并的合并错误会放大，0.5% 错误率在每月 4,000 份时意味着 20 份错误文档；人工拼装缺少机器可读审计记录，合规查询只能翻邮件和时间戳。
- 📈 **市场增长**：文章引用市场数据称，文档生成软件市场 2025 年规模为 40.5 亿美元，预计到 2035 年以 9.2% 的复合年增长率增长，主要受企业自动化和合规需求驱动。
- 📝 **模板令牌**：Foxit DocGen API 直接使用标准 Word DOCX 作为模板，令牌键名对应 JSON 键；`{{ companyName }}` 渲染字符串，`{{ invoiceDate \@ MM/dd/yyyy }}` 使用 Word 日期图片串且前导 `\@` 必需，`{{ totalDue \# "$#,##0.00" }}` 使用数值图片串，类似 `\# Currency` 的友好关键字不受支持并会渲染为空。
- 🔄 **循环与条件**：重复表格行用 `{{TableStart:lineItems}}` 和 `{{TableEnd:lineItems}}` 包围同一 Word 表格行的单元格，引擎按 `lineItems` 数组逐项输出一行；循环内 `{{ROW_NUMBER}}` 自动递增，紧邻的页脚行可用 `{{=SUM(ABOVE) \# "$#,##0.00"}}` 求和并格式化，无需后处理。条件块通过 Word 原生域代码视图（ALT + F9）中的 IF 域按数据值显示或隐藏，无独立脚本层。
- ⚡ **同步 API**：生成是单次同步调用：向 `POST https://na1.fusion.foxit.com/document-generation/api/GenerateDocumentBase64` 发送 JSON，认证用 `client_id` 和 `client_secret` 自定义 HTTP 头，无需 OAuth 或会话；`base64FileString` 传 base64 编码的 DOCX 模板，`documentValues` 传与令牌键匹配的 JSON，`outputFormat` 只接受小写 `"pdf"` 或 `"docx"`，其他值（含大写）返回 HTTP 500；源 DOCX 应低于 4 MB，base64 膨胀约 33%，大模板多因嵌入图片，可先在 Word 中压缩图片。
- 📦 **响应结构**：同步 JSON 响应包含可读 `message`、表示输出类型的 `fileExtension` 和承载生成文档的 `base64FileString`；应用解码该字段后可将字节路由到存储、邮件、文档管理系统或其他下游流程。
- 🔍 **预检与接入**：接入前可用 Analyze Document API 扫描 DOCX 模板并返回嵌入令牌列表及类型，以确认令牌与数据键映射；开发者计划免费且无需信用卡，凭据即时获取，门户提供预配置 `GenerateDocumentBase64` 的 Postman 集合，以及 Node.js、Python、Java、C#、PHP SDK。
- 🏢 **典型场景**：典型应用包括保险续保文档、医疗入院包与 HIPAA 披露表、政府和法院案件文书、SaaS 的 NDA 或报价单、教育录取通知书；数据来自 CRM、EHR、法院记录、CPQ 或学生信息系统，输出可自动送达并保留数据到文档的审计链路。
- 🎯 **选型维度**：选型应确认同一端点能否同时返回 PDF 和 DOCX（PDF 适合直接交付，DOCX 适合律师或编辑审阅后再签署）、同步或异步执行模型、模板是否为标准 DOCX 以便 Git 版本管理和业务人员编辑、SOC 2/GDPR/HIPAA 等合规资质，以及免费试用、Postman 集合和 SDK 等上手成本。

### [本地开发时间减少83%：我们为何迁移离开Next.js - Inngest Blog](https://www.inngest.com/blog/migrating-off-nextjs-tanstack-start)

Inngest 团队因本地开发页面首屏加载长期需要 10–12 秒，将前端从 Next.js 迁移到仍处于 RC 阶段的 Tanstack Start。迁移后本地首次加载降至 2–3 秒、后续路由几乎瞬时，标题称本地开发时间减少 83%；文章还分享了放弃 RSC、尝试 Turbopack 与多个替代方案的过程，以及用 AI 辅助批量转换、暴力切换的经验与风险。

- 🎯 **迁移背景**：Inngest 是小团队、多数工程师身兼多职；Next.js 面向全职前端团队的 convention-over-configuration 模式，以及 `use client`/`use server` 指令、分层缓存 API、RSC 与客户端组件之间模糊的边界，带来了持续累积的认知负担。
- 🐛 **问题加剧**：团队先减少 RSC 使用、改为少量原生服务端组件并优先使用客户端组件，短期缓解了框架摩擦，但本地开发首次页面加载随后普遍达到至少 10–12 秒，Slack 中频繁出现对前端速度的抱怨。
- 🧪 **修复尝试**：升级 Next.js 并使用 Vercel 性能分析工具没有改善；两次尝试 Turbopack，均需依赖升级与重构，且当时 Vercel 生产构建只支持 Webpack，导致本地与生产环境不一致，最终平均仅节省几秒。
- 🔍 **方案评估**：团队原型验证了 Tanstack Start、Deno Fresh 和 React Router v7（本质为 Remix）三个选项。Fresh 1 到 2 版本间隔过长，Remix 并入 React Router 后又拆出独立预览平台令人犹豫；Tanstack Start 当时仍是 release candidate，但团队已使用 Tanstack 其他产品并看好其方向。
- 🚀 **执行迁移**：团队选择一次性切换而非增量迁移，因为增量方案需要条件路由，以及为依赖 Next.js 工具函数的共享组件库做条件导入，基础设施成本更高。开发服务器约一周完成，仪表盘由一名工程师借助 AI 在几周内完成。
- 📊 **迁移结果**：本地开发首次加载很少超过 2–3 秒，且仅发生在任意路由的第一次加载；之后的路由在 Tanstack 下几乎总是瞬时，而 Next.js 下每个路由的首次本地加载都慢。团队反馈 Slack 中的声音变成「不敢相信这么流畅」。
- ⚙️ **核心机制**：关键取舍是用显式路由配置和规定式数据 loader 替换 Next.js 的隐式约定。示例中 Tanstack Router 用 `createFileRoute` 定义 `loader`，其中 `getEnvironment` 是仅在服务端执行的 `createServerFn`，组件通过 `Route.useLoaderData()` 在客户端读取数据，整体类似 Remix 加 Tanstack 服务端函数；Next.js App Router 示例则把布局与服务端取数混在一起，唯一线索是 `async/await`。
- 🧠 **AI 辅助**：团队只让 AI 做转换性重复劳动：先手工转换一个路由及其子路由并确立服务端/客户端取数模式，再让 AI 按模式复制到相似路由，随后人工检查和清理；AI 还协助排查疑难 bug 与 TypeScript 问题，最终一名工程师几周完成，仅在最终合并与 UAT 期间阻塞功能开发 2–3 天。
- 🛠️ **工程建议**：Tanstack Start 项目应尽早、频繁地构建和编译，以尽早发现服务端代码被错误打包进客户端或反之的问题；不要只依赖开发模式，建议用 `tsc --noEmit` 与 `vite build` 构建并在本地以 `node` 启动 `.output/server/index.mjs` 预览验证。
- ⚠️ **迁移风险**：一次性切换会产生传统评审几乎无法处理的大 PR，团队依靠充分的用户验收测试，仅出现一个集成流程中的严重问题并触发即时回滚，该流程难以在生产环境之外测试；作者认为只有在风险极度规避的工程环境中，才值得为增量切换投入专门的转换工程。迁移结果已开源在 Inngest 的 UI monorepo 中。

### [错误](https://blog.isquaredsoftware.com/presentations/2026-04-react-compiler-rendering/?slideIndex=0&stepIndex=0)

无法总结：获取内容时出错 - HTTPSConnectionPool(host='blog.isquaredsoftware.com', port=443): Max retries exceeded with url: /presentations/2026-04-react-compiler-rendering/?slideIndex=0&stepIndex=0 (Caused by SSLError(SSLEOFError(8, '[SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1010)')))

### [- YouTube](https://www.youtube.com/watch?v=WsAmM-sx9kA)

这份文本看起来是 YouTube 网站页脚或导航栏的片段，而不是一篇技术文章。文本只列出了「新聞中心、版權、聯絡我們、創作者、刊登廣告、開發人員、條款、私隱、政策及安全、YouTube 的運作方式、測試新功能」等链接入口，并附有「© 2026 Google LLC」版权声明。没有可提炼的产品发布、版本信息或技术机制。

- 📝 **内容性质**：这份文本是网站页脚导航与链接集合，不包含技术周刊所需的正文信息。
- 🧭 **导航入口**：其中列出了新聞中心、版權、聯絡我們、創作者、刊登廣告、開發人員、條款、私隱、政策及安全、YouTube 運作方式、測試新功能等站点链接。
- 📦 **版权信息**：文本末尾只提到「© 2026 Google LLC」，没有说明任何产品发布时间或功能变更。

### [测试 ID 是一种无障碍坏味道](https://tkdodo.eu/blog/test-ids-are-an-a11y-smell)

2026年3月23日的一篇设计系统与测试文章批评把 `data-testid` 当作首选测试选择器的做法，主张改用基于角色的选择器，让测试更接近真实用户交互，并顺带暴露可访问性问题。核心观点是：如果元素无法通过角色选择器被找到，部分用户可能也无法使用它，此时应修复 UI，而不是用测试 ID 绕过问题。

- 🧩 **核心主张**：作者反对把 `data-testid` 视为最佳选择器，认为用户看不到测试 ID，用它查询元素违背了测试应模拟真实使用方式的原则；测试应聚焦用户可见、可交互的内容，减少对实现细节的耦合，少用 mock，多做集成测试。
- 🛠️ **角色选择器**：Testing Library 主推基于角色的选择器，可用于几乎所有测试运行器或框架；Playwright 虽未采用 Testing Library，但内置了自己的角色选择器。其原则是测试越接近软件的真实使用方式，提供的置信度越高。
- 🐛 **风险示例**：使用 `data-testid` 时，把 `<button>` 替换成带 `onClick` 的 `<div>`，测试仍可能通过，但该元素会失去键盘可访问性和正确语义角色，屏幕阅读器可能无法正确播报；文章称 Sentry 的 `compactSelect` 在强制使用真实按钮触发器前曾出现类似问题。
- ♿ **可访问性收益**：`screen.getByRole('button', { name: 'Open Widget' }).click()` 这样的选择器不会让可点击 `div` 通过测试。角色选择器能让测试附带部分 a11y 检查并提升可读性，但不能替代 `axe` 等专门的 a11y 测试工具。
- 🛡️ **合规背景**：欧洲无障碍法案和美国 ADA 等法规要求重视无障碍，推动 WCAG 2.1 AA 兼容；现实是多数团队并未进行显式的 a11y 测试。
- 🧭 **定位方式**：作者建议按用户操作路径组织选择器，例如在 `navigation` 中查找 `link` Dashboards，在 Save `dialog` 中查找 Confirm `button`，在 Registration `form` 中查找 Email `textbox`，必要时配合 `within` 和 `findByRole`。
- 📚 **落地建议**：使用语义 HTML 获得隐式 ARIA 角色，确保交互元素有可访问名称且仅用于可交互内容；用键盘走查界面，使用标题、地标和分组区域建立结构，并为表单控件关联 label，可通过 `VisuallyHidden` 或 `sr-only` 保留不可见标签的可访问名称。
- 🔍 **工具与底线**：可用 Testing Playground 和浏览器 DevTools 的 Accessibility 树寻找可访问选择器，也可让 AI agent 辅助；作者强调若测试无法用角色选择器找到元素，部分用户可能也无法使用，应修复 UI，而不是添加 `data-testid` 绕过。

### [逆向工程ChatGPT Web：OpenAI如何为十亿用户打造](https://performance.dev/chatgpt)

Dennis Brotzky 通过分析 chatgpt.com 的 HTML、JavaScript、CSS 和网络请求，拆解 OpenAI 如何用主流而非自研的 Web 技术栈支撑约 10 亿用户。核心是为匿名访客提供极速首屏：React Router 7 流式 SSR、围绕输入框可交互组织的按需加载、TanStack Query、Tailwind 令牌化 CSS、Radix/ProseMirror/CodeMirror 与 KaTeX；同时以 556 个服务端评估的 feature gates、Cloudflare/Sentinel 防滥用和 SSE 流式 token 呈现，实现无需登录即可开始对话，并对比了 Claude 的登录墙路线。

- 🧭 **目标与约束**：ChatGPT 的目标是让全球用户在任意设备和网络下都能直接与 AI 交互，且无需账号即可开始；这排除了纯客户端渲染，因为首屏不能先显示空白页等待 JavaScript 下载，SSR 带来的服务器成本、双环境复杂度和调试成本被视为值得的取舍。
- 🔄 **框架演进**：ChatGPT 于 2022 年 11 月 30 日以 Next.js 12 Pages Router 上线；2024 年 8 月先对部分用户试验 Remix，9 月广泛发布；Remix v2 并入 React Router v7 后跟进。当前页面显示 `ssr: true`、`isSpaMode: false`，即 React Router 7 framework mode；客户端 manifest 有 354 条路由，仅约 13 条属于聊天应用，营销页与产品共用代码库、路由器和设计系统。
- ⚡ **首屏性能**：面向无账号访客的文档实测为 84 KB 压缩、TTFB 约 50 至 65ms，首屏约 30 KB 标记和 548 个 DOM 节点；head 内联主题脚本和首帧计时。启动以 `deferStartupImportsUntilComposerTTFI` 为核心，只预加载 14 个关键文件，其余 100 多个 chunk 在输入框可交互后按需加载，会话核心包名为 `conversation-small`。
- 🧩 **SSR与数据**：React 19 流式 SSR 配合 React Router：服务端先刷出壳，Suspense 边界与 route loader 数据经独立 ReadableStream 并行补齐，并下发 `shouldPrefetchModels`、`shouldPrefetchHistory`、`shouldPrefetchStarredConversations` 等预取计划。客户端状态由 TanStack Query 接管，通过 `window.__REACT_QUERY_CACHE__` 水合；匿名访客直接使用 `/backend-anon/` 并行接口，认证不阻塞首屏。
- 🎨 **CSS体系**：Tailwind 建立在 `token-*` 语义 CSS 变量层上，明暗模式和聊天主题只切换变量而不重渲染组件。CSS 按路由和功能拆分，包括根样式、会话样式以及 `code-block.css`、`cot-message.css`、`global-modals.css` 等懒加载片段；不加载 UI webfont，采用系统字体栈，仅品牌场景请求小型 woff2，KaTeX 字体只在内容含数学时加载。
- 🛠️ **组件编辑**：组件尽量采用成熟库：Radix UI 提供菜单、弹窗、选择器和 Toast 等可访问原语；输入框是 ProseMirror，服务端先渲染静态占位再水合；答案代码块和 canvas 编辑器使用 CodeMirror 6。消息列表刻意不做虚拟化，以保留页内查找、可访问性并适应多数较短的会话。
- 📝 **答案渲染**：答案流式到达时，每个 token 都触发对不完整 Markdown 的重新解析和就地重渲染，需要处理未闭合代码围栏、表格行和加粗标记等中间态；代码块实际是带语法高亮和复制按钮的完整 CodeMirror 编辑器。公式用 KaTeX 渲染，同时输出隐藏 MathML，供屏幕阅读器和复制为真实数学内容。
- 🛡️ **匿名防线**：无登录入口由隐形安全层兜底：Cloudflare proof-of-work 挑战、运行在沙箱 iframe 中的 Sentinel 反滥用 SDK，以及发送前完成的 `chat-requirements` prepare/finalize 握手。匿名访客获得真实用户 ID，可参与限流和实验；昂贵校验被前置到用户输入期间，提交时只剩模型响应需要等待。
- 🔑 **开关实验**：首屏 HTML 内联约 377 KB 的 bootstrap JSON，按匿名 ID 和地区在服务端评估后写入 556 个 feature gates、144 个 dynamic configs 和 192 个 experiment layers；flag 名称被哈希，事件经自有 `chatgpt.com/ces/v1/` 上报，加载策略本身也由 `promoteCss`、`stripModulepreloadImports` 等开关控制。OpenAI 于 2025 年 9 月以 11 亿美元收购 Statsig。
- 🌐 **首 token 链路**：匿名对话先调用 `/backend-anon/conversation/init` 并预热 Sentinel 校验；提交时再执行 prepare，随后 `POST /backend-anon/f/conversation` 返回 `text/event-stream`，通过 POST fetch 上的 SSE 将 token 渲染进已绘制壳。请求体携带 `client_contextual_info`，包含视口尺寸、像素比、暗色模式状态和页面加载后秒数。
- 🏢 **路线对比**：ChatGPT 面向消费者选择开放匿名入口，承担匿名推理成本、机器人防御和并行 backend-anon 复杂度，并以广告抵消部分成本；Claude 选择登录墙和企业及专业用户，claude.ai 为 CDN 直出的客户端渲染 SPA，滥用面更小、实现更简单。两种策略都自洽，差异直接体现在网络请求中。
- 📦 **构建交付**：使用 Vite 按路由拆分 JS 和 CSS，约 160 个带内容哈希的 chunk；所有资源从 `chatgpt.com/cdn/assets` 提供，经 Cloudflare 边缘缓存并使用 30 天缓存头，避免第三方域名带来的 DNS、TLS 和跨域开销。没有 service worker，避免频繁部署下的离线缓存陈旧问题；整体栈刻意主流，性能来自对每个默认项的测量与延迟。

### [TanStack 中的 React Server Components - Master.dev Blog](https://blog.master.dev/react-server-components-in-tanstack/)

TanStack Start 介绍了其 React Server Components（RSC）实现，强调该方案显式且不同于常见做法：组件只在服务端运行，可异步取数并输出最终标记，其实现代码不会进入客户端包。文章通过应用壳示例演示如何使用 renderServerComponent、createCompositeComponent 和 CompositeComponent 将大型、低交互组件树移至服务端，同时说明 RSC 不是数据加载或服务端渲染的替代品，而是一种在特定场景下降低客户端包体积的渲染手段。

- 🧩 **核心机制**：RSC 是只在服务端运行的普通 React 组件，可异步等待第三方 API 或数据库结果并直接取数，最终只向客户端发送渲染标记而不发送组件代码；因此不能使用 useState 或 onClick 等状态和交互能力。
- 🎯 **适用场景**：适合组件树庞大、依赖较重、客户端交互较少且存在条件导入或条件渲染的内容，例如带代码高亮的博客内容或随用户权限变化的布局；如果组件树很小且没有重依赖，RSC 的收益可能很有限。
- 🔄 **与现有能力区分**：RSC 不是更便捷的数据加载方案，TanStack Start 已有嵌套同构 loader 和 react-query 深度集成；它也不是首次服务端渲染，普通组件本来就会先服务端渲染再在客户端水合。
- ⚙️ **显式渲染 API**：在 serverFn 中调用 `renderServerComponent(<Component />)` 生成 RSC 流，经 loader 传给路由后直接以 `{appShell}` 渲染；文章认为这种声明方式清晰且显式。
- 🔗 **属性与插槽**：使用 `createCompositeComponent` 声明可接受组件的 props，再通过 `CompositeComponent` 的 `src` 传入 RSC 结果，并用 `HeaderContent` 等 prop 传入客户端组件；RSC 已在服务端完成渲染，不能靠客户端传入普通数据改变其输出，但可接收 children 或组件作为插槽。
- ⚡ **交互与取数**：交互组件可直接从 RSC 渲染并标记 `"use client"`，或作为 prop 传入且会自动视作客户端组件；RSC 内可 await 数据并配合 Suspense 在等待时显示 fallback，不阻塞其余内容，示例模拟了 1 秒后加载用户头像。
- 📦 **包体积数据**：示例通过强制打包 lucide-react 模拟大型组件树，生产构建下普通非 RSC 版本向客户端发送 308 KB JavaScript，RSC 版本降至 203 KB。
- 💡 **使用建议**：作者认为 TanStack 的 RSC 实现显式且灵活，但不应默认用于所有项目；是否采用取决于组件树规模、重依赖和客户端交互需求，只有适合的场景才能体现明显收益。

### [用AI调试：它能取代经验丰富的开发者吗？ | Developer Way](https://www.developerway.com/posts/debugging-with-ai)

作者用一个包含三处真实缺陷的 React/Next.js 项目（使用 TanStack Query 与 Zod）测试 Claude Opus 4.5 的调试能力，并逐题手工复现根因对比 AI 修复结果：AI 在常规 schema 校验问题上表现良好，但在涉及渲染边界与框架内部行为的复杂问题上容易给出自信却错误的答案，说明能否判断何时停止提示、转入独立思考才是关键。

- 🧪 **测试设置**：在 GitHub 上的 React/Next.js 示例项目中故意埋入三个 bug，并用 Opus 4.5 以「这里报错，帮我修」的提示逐一测试，同时手工调查根因并核对 AI 修复是否正确。
- 🐛 **案例一：用户页报错**：/users/1 因 getUser 返回的 mock 数据缺少 phone 与 address 字段，导致 Zod 的 UserSchema 校验抛错；AI 补上 mock 字段使页面恢复（问题解决 ✅、根因识别 ✅），但作者认为更合理的根因修复是放宽 schema 为 optional 并条件渲染，因此仅给半分。
- 🔄 **案例二：双重骨架屏**：从首页 SPA 跳转到用户页会先显示路由级 loading.tsx（绿色）再显示客户端 UserPageSkeleton（黑色），因为动态路由 [id] 的 RSC 载荷未完整预取；AI 的 useSuspenseQuery 方案能消除双重骨架，但刷新页面会触发 hydration mismatch，且每次给出的根因互相矛盾。
- 🧩 **预取验证**：给 Link 加 prefetch={true} 后绿色骨架消失，证明动态路由预取不完整是原因之一；更彻底的方案是在 Server Component 的 page.tsx 中用 QueryClient 预取用户数据，并通过 HydrationBoundary 传递 dehydrated state，从而只保留路由级 loading.tsx 并去掉客户端请求。
- ⚠️ **案例三：重定向报错**：访问 /users 时出现 Rendered more hooks than during previous render 后重定向到 /users/1；AI 在 useEffect、next.config、middleware、QueryProvider、版本等多方向反复尝试均失败，陷入自信的循环。
- 🔍 **根因定位**：通过逐组件剥离定位到根布局与 UserLayout 中重复使用的 SendAnalyticsData 组件，其 useEffect 调用了一个 Server Action；服务器端 redirect 与处于 Suspense 中的进行中 Action 的组合触发该错误，移除或改用 REST 端点即可修复。
- 💡 **结论**：AI 擅长模式识别和常见修复（问题解决率在三个案例中分别为 ✅、✅、❌），但在需要理解系统为何如此行为、或从未来与用户视角判断应如何行为时就会失效；实践的要点不是更好的提示词，而是知道何时停止提示、开始思考。

### [用 StyleX 为 Linear 的未来塑造样式](https://linear.app/now/styling-linear-for-the-future-stylex)

Linear 完成了把 React 应用从 styled-components 迁移到 StyleX 的大规模改造：历时数月、超过 1,000 个 PR，2026 年 8 月 6 日达到 100% StyleX-only。迁移的目标不仅是降低运行时样式注入带来的性能成本，也是为规模增长和 coding agent 更多参与代码库建立更清晰的样式边界：组件样式契约显式、优先级确定、跨文件合并可预测，并由工具链持续约束。

- 🚀 **正式完成迁移**：Linear 将 React 应用从 styled-components 迁移到 StyleX，累计超过 1,000 个 PR；迁移进度图显示 styled-components 文件占比从 2026 年 3 月 8 日的 100% 降至 8 月 6 日的 0%，StyleX-only 文件达到 100%。
- 🧩 **选型与取舍**：Linear 要求样式主要在构建时生成、刻意让跨组件远程改样式变难、跨文件样式合并确定且不与 React 生态割裂。StyleX 因样式与组件同置、API 小、类型安全且合并确定而胜出；代价是父级依赖选择器、全局选择器和通过 wrapper 重设组件样式更难迁移。
- ⚡ **性能动因**：CSS-in-JS 会在渲染时生成样式并注入 CSS 规则；升级到引入并发渲染的 React 18 后出现性能回退，同时 styled-components 进入维护模式，这成为迁移的直接推动因素。
- 🛠️ **确定性 codemod**：项目以 styled-components-to-stylex-codemod 为核心，从大型测试套件和有意识的架构起步，包含在线 playground、跨文件选择器处理和大量边界用例回归覆盖；agents 参与扩展了 codemod 能力。
- 🧭 **控制迁移风险**：styled-components 与 StyleX 长期共存以避免冻结产品开发。团队先定义 StyleX 变量、常量和共享原语，再按窄范围给 agents 提供 codemod runner、示例、校验脚本和清单，并从叶子组件开始迁移；agents 难以可靠验证复杂 hover、主题分支和细微布局差异，仍需大量人工测试，Fable 和 Sol 发布后能力有所提升。
- 📈 **推动团队采用**：开发工具栏加入当前页面 styled-components 数量计数器，并提供高亮组件所用样式系统的工具；团队持续生成迁移进度和完成时间预估图，还用 bot 在 PR 中标记新增 styled-components。新增 styled-components 文件从 3 月的每周最高 20 个，降至 5 月底后的零星出现和 7 月后的基本为零。
- 🧪 **静态约束工具**：Oxlint 负责快速本地检查，包括常见编写错误、设计 token 使用和 React props 覆盖 StyleX 输出；另建类型感知的跨仓库检查器，追踪组件、import 和样式传播，检查 `sx` 暴露与合并、条件样式丢失、`className`/`style`/JSX spread/`stylex.props()`/`mergedSx()` 覆盖，以及多值 margin/padding 简写和条件简长属性组合问题。
- 🎨 **设计一致性规则**：自定义规则把硬编码视觉值替换为颜色、字体、阴影、动画、光标和细边框的共享变量，并统一 hover、press 和链接行为；例如 `highlightMixin` 在指针设备映射 `:hover`、触摸设备映射 `:active`，外链下划线共用 mixin 以兼容用户的链接下划线偏好，规则抑制必须窄范围且有理据。
- 🔄 **主题与运行时注入**：Linear 主题由基础色、强调色和对比度等输入生成，在 LCH 空间推导出 100 多个颜色变量；选中行、focus、菜单和 elevated surface 会以新背景为基准重新生成整个主题，并通过嵌套 `ThemeProvider` 限定作用域。组件仍使用 `stylex.defineVars()` token 作为占位符，`ThemeProvider` 提取 StyleX 生成的哈希自定义属性名，并在运行时按 provider 边界为每个生成主题注入一条 CSS 规则。
- 🔑 **保留逃生舱**：StyleX 并非封闭系统：对全局选择器或需要重设第三方 DOM 等本质仍是 CSS 形态的问题，使用 CSS Modules 作为作用域明确的后备方案；另为 Vite 增加构建时扩展，支持 StyleX 未直接覆盖的行为，例如指针和触摸设备上一致的 hover 与 press 反馈。
- 📊 **迁移收益**：整体端到端性能影响难以完全归因，但与 3 月 profile 对比并隔离样式相关工作后，视图密集页面移除运行时样式注入使主线程 CPU 工作减少约 20% 至 35%，在中端机器上约快 30%；一次导航注入的 CSS 规则从数百条降到零。更重要的收益是组件样式契约显式、优先级确定，过去依赖约定和级联的模式现在由工具强制执行。

### [垂直代码库](https://tkdodo.eu/blog/the-vertical-codebase)

文章讨论现代前端代码库的组织方式，主张放弃按 components、hooks、types、utils 等技术类型划分目录的水平拆分，改为以功能为边界组织代码的垂直结构。作者认为代码共置能降低认知负荷、提高内聚，并通过 monorepo、package.json exports 和 eslint-plugin-boundaries 等机制显式声明公共接口与依赖边界，从而使大型代码库更易导航、治理和演进的团队协作。

- 📝 **核心主张**：文章主张放弃按类型划分目录的水平结构，改为按功能组织代码的垂直结构；作者认为 components/hooks/types/utils 拆分按技术类型而非领域分组，初期方便但会随着代码增长变得难以导航。
- 🔍 **水平拆分的问题**：Sentry 经过 10 多年产品开发后，顶层 components 目录超过 200 个文件，从 analyticsArea 到 workflowEngine 全部混在一起；profiling 相关代码分散在 components、types、utils、views 四个目录，utils/analytics 与 components/analyticsArea 逻辑耦合却分处两地。
- 🧩 **代码共置降低认知负荷**：组件 props 通常与组件放在同一文件；如果组件使用数据获取，widgetQueryOptions 也应放在组件旁边，而不是放进 utils。代码一起变更就应一起存放，目标是低耦合、高内聚，减少不必要的跨目录跳转。
- 🧭 **垂直分组而非领域或功能**：作者使用 Verticals 指按功能而非技术层分组的代码，取代容易受限的 Domain 和 Feature 叫法；可以从路由或页面入手，dashboard 页面的 widgets 可放在一起，widgets 若被多个路由使用且规模够大则可独立成 vertical；共享的 PageFilters 也值得单独成为 vertical，非领域共享代码可放入 /design-system 作为独立 vertical。
- 🛡️ **显式边界与公共接口**：把代码移动到同一 vertical 只会提高内聚，不会自动降低耦合，因此需要声明哪些部分是公共接口、哪些是私有代码；在 monorepo 中每个 vertical 可作为一个 package，公共接口由 package.json 的 exports 定义，pnpm workspaces 适合这种组织，Nx 内置依赖约束；Sentry 使用 eslint-plugin-boundaries 禁止对 scraps Design System 私有 utils 的深导入。
- 🧠 **AI 代理同样需要结构**：代理需要与人类相似的边界、约束和快速反馈循环，包括易导航的项目结构、lint 规则、TypeScript 配置以及快速可靠的测试套件；因此代理在新的代码库上表现更好，在多年有机增长、结构混乱的代码库上效果有限。
- ⚠️ **落地代价**：为每段代码选择正确的 vertical 很难，私有代码也可能导致多个团队重复实现相同功能；这两个问题都需要更多跨团队沟通，垂直结构并非没有代价。

### [让 diff 行变得高性能的艰难之路 - The GitHub Blog](https://blog.github.com/engineering/architecture-optimization/the-uphill-climb-of-making-diff-lines-performant/)

GitHub 为默认的 React 版 Files changed 标签页重构 diff 行渲染架构，以应对超大 PR 下 JavaScript 堆超过 1 GB、DOM 节点超过 40 万和交互卡顿等问题。团队采用按 PR 规模分层的策略：常规 PR 优化 diff-line 组件与状态访问，极大 PR 引入虚拟化，并配合服务端只水合可见行、渐进加载和监控；在 1 万行 split diff 测试中组件数、内存和 INP 显著下降，p95+ PR 的堆与 DOM 节点降低约 10 倍。

- 🚀 **默认体验**：新的 React 版 Files changed 标签页已面向所有用户默认发布，优化重点是大规模 PR 下的渲染、交互延迟和内存占用；优化前极端案例中 JavaScript 堆可超过 1 GB、DOM 节点超过 400,000，INP 高于可接受水平。
- 🧩 **分层策略**：团队认为不存在单一银弹，因此按 PR 大小和复杂度组合策略：对常规 diff 行做定向优化以保留原生页内查找等行为，对最大 PR 用虚拟化优雅降级，同时投资可跨所有 PR 规模复用的基础组件与渲染优化。
- 🐛 **v1 瓶颈**：v1 在 unified 视图中每行约需 10 个 DOM 元素、split 视图约 15 个，尚未计入语法高亮增加的 `<span>`；每行至少 8 个或 13 个 React 组件，并可能挂载 20+ 个 React 事件处理器，在数千行规模下迅速放大成本。
- ⚙️ **组件精简**：v2 移除了行号单元格中不必要的 `<code>` 标签，每行减少 2 个 DOM 节点，1 万行可少 2 万个节点；不再为 split 与 unified 复用薄包装组件，典型 diff 行组件由约 8 个降至 2 个，事件处理改为顶层单一处理器读取 `data-attribute`。
- 🔄 **状态下沉**：将评论和上下文菜单状态移入按需渲染的子组件，使 diff 行主要负责渲染代码；`useEffect` 被限制在 diff 文件顶层，并通过 lint 规则禁止行包装组件引入；全局和 diff 状态机改用 JavaScript `Map` 实现 O(1) 查找，例如 `commentsMap['path/to/file.tsx']['L8']`。
- 📊 **v2 收益**：在 10,000 行改动的 split diff 测试中，组件渲染数从约 183,504 降至约 50,004，减少 74%；DOM 节点从约 200,000 降至约 180,000，减少 10%；内存从约 150-250 MB 降至约 80-120 MB，减少约 50%；M1 MacBook Pro 4x slowdown 下 INP 从约 450 ms 降至约 100 ms，快约 78%；代码行数减少 27%，唯一组件类型减少 47%。
- 📦 **窗口虚拟化**：针对超过 10,000 行 diff 及其上下文行的 p95+ 超大 PR，集成 TanStack Virtual，仅将可见部分保留在 DOM 中并随滚动替换元素；JavaScript 堆和 DOM 节点约降低 10 倍，INP 从 275–700+ ms 降至 40–80 ms。
- ⚡ **交互与渲染**：进一步削减不必要的 React 重渲染并优化状态管理；替换 `:has(...)` 等重型 CSS 选择器，用 GPU transform 重做拖拽与缩放处理，消除强制布局和卡顿。
- 🔍 **监控指标**：新增交互级 INP 跟踪、diff 大小分段和内存标记，并汇总到 Datadog 仪表盘，帮助开发者实时发现和消除瓶颈。
- 🌐 **加载优化**：服务端渲染改为仅水合可见 diff 行，以降低 time-to-interactive 并控制内存；同时采用渐进式 diff 加载和智能后台获取，让用户更早看到并操作内容。
