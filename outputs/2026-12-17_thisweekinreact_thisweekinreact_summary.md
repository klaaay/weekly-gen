# [This Week In React #310: Concurrent Stores, cache(), Suspense, Next.js, Security, Hotkeys, Rspack, INP | ExecuTorch, RN Web, Touchables, Legend List, Ibex, One, BakeNative, Xcode | Node.js, Temporal, Safari, Firefox, SWC, pnpm | This Week In React](https://thisweekinreact.com/newsletter/310)

### [CodeRabbit | 智能体开发的治理与管控](https://www.coderabbit.ai/?utm_source=newsletter&utm_medium=email&utm_campaign=creator_program&utm_term=twir&utm_content=ad-twir-001&ref=twir&dub_id=TROFajgAPABu7lli)

CodeRabbit 展示其 agentic change management 平台，面向编码代理大量生成 PR、团队难以验证与排序变更的场景，将能力组织为 Review、Triage、Explain、Secure、Verify 五个环节，并强调共享代码库上下文与 Slack 智能体协作。平台覆盖 GitHub 与 GitLab，宣称已有 20K 客户和 8.5M 仓库使用，提供免费试用。

- 🚀 **平台定位**：CodeRabbit 将自身定位为从想法到交付的 agentic 变更管理平台，目标是在不牺牲质量、安全和控制力的前提下处理大量 PR，核心模块为 Review、Triage、Explain、Secure 和 Verify。
- 🧩 **自动审查**：CodeRabbit Review 自动审查每个 PR，提供可操作评论、面向 AI 智能体的提示、Autofix、合并风险与安全风险判断、pre-merge checks、关联仓库识别、只读项目文档 MCP、代码指南和路径级指令；支持从使用中持续学习，并提供 Quiet、Chill、Assertive 审核风格及与编码智能体循环处理反馈。示例审查建议在创建会话前检查 `payload.expiresAt <= Date.now()`，拒绝过期刷新令牌。
- 🎯 **PR 排序**：CodeRabbit Triage 对 PR 评分、排序并路由，按业务价值优先处理高影响变更，对低风险常规 PR 快速放行，自动分配合适审查者，并用看板展示队列；示例按每人每日容量分为 Now 的 14 个 P0/P1 项和 Next 的 66 个剩余项。
- 🧭 **变更解释**：CodeRabbit Explain 用语义差异、爆炸半径上下文和架构图解释大规模 diff，帮助团队在数分钟内理解变更影响并用上下文完成批准，而非只看改了什么。
- 🛡️ **安全扫描**：CodeRabbit Secure 提供持续监控、AI Deep Scan 和依赖漏洞扫描，支持定时深度扫描与每个 PR 触发扫描，并对发现项进行验证以减少误报，再通过 PR 修复；示例发现 `axios` 的 `GHSA-4w2v-q235-vp99`，显示在 PR #482 上且修复已就绪。
- 🧪 **Agentic QA**：CodeRabbit Verify 从 PR diff 和代码库上下文生成用户旅程与预期结果，对应用运行测试，并保留录屏、截图和日志作为证据，可把缺陷与阻塞信息连同证据发送给编码智能体修复；示例场景为结算折扣，包含应用折扣、刷新后保留折扣、拒绝无效优惠券。
- 🧠 **共享上下文**：平台通过 Codegraph 构建变更影响节点的确定性映射，结合自适应系统收集历史、文档和团队工作方式，引入 PRD、issue 与内部文档等业务上下文，并用多模型与工具组合及静态验证生成审查。
- 💬 **Slack 智能体**：CodeRabbit for Slack 将代码库智能用于规划、事件响应和分诊：监控错误、部署告警与事件流，调查根因并建议修复；也可分诊支持案例、汇总客户与代码库上下文并起草回复。示例中智能体定位结账 401 与 PR #2847 的中间件回归有关，并建议回滚。
- 📊 **结果指标**：页面宣称建议采纳率 70%，每天 50 个 PR 场景下节省 30% 时间；Writer 案例称 30 天节省 100+ 审查小时且关键发现采纳率 65%+；Abnormal 称 PR 合并快 70%、审查循环少 30%；Swiggy 称合并流程快 40%；Clerk 称被标记潜在缺陷的采纳率为 70%。
- ⚠️ **数据限定**：页面中的安全严重度分布和 Verify 测试运行均标注为示例或演示数据，不是实际测量结果；相关百分比与扫描数字仅作界面展示说明。

### [\[React\] 新增实验性 createStore 与 use(store)，作者 rickhanlonii · Pull Request #38728 · react/react · GitHub](https://github.com/react/react/pull/38728)

React 仓库的 PR #38728 提议加入由 enableStore 控制的实验性 createStore 与 use(store)，把可订阅状态放到组件外，并默认通过 transition 更新、依赖条件读取和 React Compiler 完成细粒度订阅。该设计不提供 selector，也不打算取代 Redux 等外部 store，而是探索 transition 优先、可参与 Suspense 与 SSR 水合的原生状态模型；目前 PR 仍开放评审，仅面向实验通道。

- 🚀 **实验性提案**：PR #38728 由 rickhanlonii 提交，新增 unstable_createStore 和 use(store)，由 enableStore 开关控制，目前仅配置在实验通道；PR 基于 #38706，并位于 #38698 的客户端缓存实现之后，状态为开放评审。
- 🧩 **读写模型**：通过 createStore(初始值) 创建 store，调用 use(store) 返回当前值并让组件订阅；只有实际执行到的分支才会订阅，例如仪表盘始终订阅 sales，但只在显示退款区域时订阅 refunds。
- 🔄 **更新调度**：store.update(next) 调度订阅组件更新，默认作为 transition；需要同步更新 DOM 时可用 flushSync 包裹，它会纳入同一 store 的待处理写入。createStore(initial, reducer) 支持 action 更新，reducer 在 update 内同步执行，因此第二次 update 返回时已算出 11，即使界面仍显示 0。
- 🎯 **无 selector 设计**：API 有意不包含 selector；React Compiler 按组件记忆化，组件本身相当于随渲染分支变化的记忆化 selector。1024 行产品表中仅 16 行展开时，只有这 16 行会因 sales store 变化而更新；对于共享大对象或跨组件复用昂贵计算，可拆分或嵌套 store，或使用基于 WeakMap 的 weakMemo 辅助函数。
- ⚙️ **框架集成**：实现使用按 root 的待处理写入和 lane cache 保存首个读者可见的值，默认以 transition 调度读者，并覆盖 Suspense 列表重试订阅、Fizz 服务端渲染与水合协调；同时接入 DevTools、Hooks ESLint 规则、Compiler 规则和 Fast Refresh 测试。
- ⚠️ **使用限制**：一个 store 同一时间只能属于一个 root，各 root 仍独立提交；服务端渲染初始值并在水合时复用，若水合挂起，store transition 可能等待以保持同 store 两个读者同步；Fizz 只标记可能读取 store 的边界而不区分具体 store，因此边界水合前，无关 store 的更新也可能等待；Server Components 中读取 store 以及通过 Flight 传递 store 会被拒绝。
- 🌐 **外部 store 定位**：作者称它不是 flux store 的替代品或集成 API，更像组件外的 React state 或 Jotai 式 atom；为 Redux 等外部 store 同步 React 的设想是未来的 use(observer) API，而需要同步用户反馈时计划提供 createOptimisticStore。
- 📊 **基准对比**：在 react-redux-benchmarks #44 的公开对比中，use(store) 相对 tuned React-Redux 的胜出轮次为 30/31，sync 模式相对 tuned 为 31/31，相对 stock 9.3.0 为 31/31；相对 stock 的聚合耗时约为 0.32×–0.40×。
- 💬 **评审焦点**：评审中 MaxwellCohen 指出嵌套 store 读取 use(use(todosStore)[index]) 在索引越界时会抛错，期望像 JS 集合一样得到 undefined；markerikson 则关注无 selector 时无法在渲染前做相等性判断或提前退出更新，以及 selector 和订阅者成本与 React 渲染成本的取舍。

### [rickhanlonii 的 use(store) 基准测试 · Pull Request #44 · reduxjs/react-redux-benchmarks · GitHub](https://github.com/reduxjs/react-redux-benchmarks/pull/44)

react-redux-benchmarks 的 Draft PR #44 将 31 个基准场景移植到 React 实验性 `use(store)` API，并加入 `--use-store` 构建、修补版 React/React Compiler、DOM 一致性检查和按 dispatch 统计的 JS+GC 指标。作者报告：在相同渲染与 DOM 的约束下，`use(store)` 相对调优版 react-redux 9.3.0 在 30/31 个场景中每轮 JS+GC 都更低，`use-store-sync` 则在 31/31 更低；但维护者认为这更像“数据结构与访问模式”的比较，尚非 selector+订阅模型与 `use(store)` 的严格同等工作量对比，PR 仍处于草案阶段。

- 🧪 **基准范围**：PR 将全部 31 个场景移植到 react/react#38728 的实验性 `use(store)`，每个场景新增 `src/scenarios/<name>/store/`，保持相同驱动、随机种子、动作组合和渲染 DOM。端口按提案编写：不使用 selector、`React.memo` 或 `useMemo`，在渲染中通过 `use()` 条件读取，并按组件需要拆分 store；规则见 `STORE-PORTING.md`。
- 📦 **构建变体**：新增 `pnpm build --use-store`，生成 `use-store`（store 更新作为 transition）、`use-store-sync`（每个 `store.update` 包在 `flushSync` 中同步渲染）和 `9.3.0-tuned`（有 tuned 目录则使用调优 react-redux，否则使用原场景）。该构建中所有版本包括 9.3.0 都使用 PR 的 React、经过带 JSX outlining 的 React Compiler，并使用相同种子的 `Math.random`，使状态库成为唯一差异；不带该标志时构建不变。
- 🐛 **编译器修补**：仓库内置 react/react#38728 的 React 构建和 `babel-plugin-react-compiler`，并修复三个 outlining 缺陷：JSX outlining 按数组位置而非指令 id 匹配，导致分支后的 JSX 被改写为死代码；单独的组件元素未被 outlining，使 `items.map(item => <Row ... />)` 在列表变化时重渲染每一行；组件内声明函数的外层绑定被误判为模块级并提升，导致 chat 场景出现 `drive is not defined`。编译器先以未修改构建提交，再提交修复；源码补丁和夹具在 `.react-builds/compiler-fixes.patch`，细节在 `STORE-FIXES.md`。这些修复尚未进入已发布编译器。
- 📊 **核心结果**：在修补版 React Compiler、31 个场景、4 轮轮换版本顺序、每场景 30 秒的测量中，`use-store` 相对 `9.3.0-tuned` 的每次 dispatch JS+GC 在 30/31 个场景每轮都更低，唯一例外 `derived-selectors` 为平局；几何均值在同等工作量组为 0.58×、fan-out 组为 0.32×、合计 0.50×。`use-store-sync` 在 31/31 个场景每轮更低，对应为 0.48×、0.21×、0.39×；相对原版 9.3.0，`use-store` 合计为 0.38×。
- 🔍 **差异来源**：`use(store)` 并未减少组件渲染：`scripts/count-work.ts` 显示提交和组件渲染次数大致相同，`derived-selectors` 和 heavy-sidebar 场景反而渲染更多。主要节省来自机制差异：Redux 每次 dispatch 会运行每个已挂载的 `useSelector` 并比较结果，而 store 端口把状态拆成多个 store，更新只触达读取变化 store 的组件。调优 react-redux 的 CPU 中约三分之一是 store 版本不运行的库代码（react-redux 15%、Redux core/RTK/Immer 10%、reselect 6%），其余多为场景中的 selector 函数；拆 store 是设计选择，使用多个 store 的 Redux 应用未被基准覆盖。
- ✅ **公平性设计**：比较经过五名审查者对抗性评审，并提供 `9.3.0-tuned` 作为基线，在可用处给予 react-redux 相同的 memoized/shared selector、派生状态入 store、props 替代逐行订阅等优化。所有版本在每个场景相同 dispatch 数下绘制相同 DOM，`forms` 存在检查本身的计时竞争。`rtkq-separate-queries` 因手写缓存对 RTK Query、`one-component-many-slices` 因 `combineReducers` 遍历 2 万个 slice，被列为不可比且不纳入汇总；`Blocked` 因各版本工作发生时机不同被排除，`forms` 因受控 textarea 将 `store.update` 包在 `flushSync` 中。
- ⚠️ **测量限制**：指标是 30 秒窗口内 V8 CPU profile 的 JS+GC 采样除以同一窗口完成 dispatch 数，排除 `(idle)`、`(program)` 和 `(root)`，并另报 Task。未在 profiler 停止前排空待处理 transition 工作（每轮最多一次渲染）；`(program)` 时间即布局、样式、绘制不计入 JS+GC；chat 驱动无限循环，窗口可能结束在周期中；100 µs 采样可能让 react-redux 更深的调用栈略吃亏。`commitStoreReads` 每次提交都会对组件读取的所有 store 退订再订阅，即使集合未变，这一运行时成本已计入数字且未修复。
- 🧩 **Immer 补充检查**：Redux reducer 使用 `createSlice` 和 Immer，而 store 端口手写不可变更新。作者在 7 个 Redux core 与 Immer 耗时最多的场景做了额外 3 轮、每轮 15 秒的检查：将 tuned react-redux 的 reducer 改为不使用 Immer 后，react-redux 为 tuned 的 0.82×，`use-store` 仍为无 Immer 版本的 0.55×（fan-out 0.35×、同等工作量 0.77×、`entity-list-array` 平局），说明 Immer 约占场景差距的四分之一。该检查不在 PR 中。
- 💬 **维护者反馈**：markerikson 表示已复现多数数字，并认为“selector 调用比渲染便宜”的假设成立，但结果取决于 selector 数量、组件渲染成本、状态查找模式和订阅者数量，存在交叉点。他认为这不是 apples-to-apples 的“selector+订阅者 vs `use(store)`”比较，更像“数据结构与访问模式”比较，计划从代数化成本公式、确定性执行计数等方向更整体地研究状态与 UI 更新性能。
- 🛠️ **工具与噪声**：PR 增加 `scripts/store-report.ts` 生成分组表、`scripts/same-dom.ts` 在相同 dispatch 数比较 `#root` innerHTML 与表单状态、`scripts/count-work.ts` 统计提交和渲染、`summarize.ts` 输出每次 dispatch 行，并让 `run-rounds.ts` 每轮轮换版本顺序；`BENCH_COMPILER` 和 `BENCH_JSX_OUTLINING=0` 可切换编译器或关闭 outlining。A/A 噪声测试的几何均值为 0.997× 和 0.999×，最大单场景差为 5.1% 和 9.1%；所有测量在单台 macOS 机器的 Chrome 159 上完成，绝对数不具硬件普适性，应比较比率。

### [\[Fiber\] 在客户端实现 cache（作者：acdlite）· Pull Request #38698 · react/react · GitHub](https://github.com/react/react/pull/38698)

React 的 Fiber 客户端 `cache()` 实现已通过 PR #38698 合并进 `main`，面向 OSS 实验构建并受 `disableClientCache` 开关控制。它让客户端在 React 原本会批处理状态更新的场景下对 `cache()` 调用去重，并在并发中断、Suspense 重试、选择性水合等延续工作中保留结果；同时明确 `cache()` 只用于去重而非持久缓存。

- 🚀 **合并落地**：acdlite 的 `[Fiber] Implement cache on the client` 以提交 `371ba9a` 合并入 `main`，评审由 rickhanlonii 批准，实现面向 OSS 实验构建。
- 🧩 **客户端去重范围**：`cache()` 在客户端对调用去重，只要 React 在这些点会批处理状态更新即可共享结果，包括紧急更新、transition、渲染外调用以及同一 renderer 下的多个 root，也可跨其他待处理工作共享。
- 🔄 **延续复用**：延续性工作保留其继续执行的工作结果，覆盖中断、Suspense fallback、重试、选择性水合、将脱水边界切换为客户端渲染，以及揭示预渲染 Activity 内容。
- ⚙️ **lane 存储机制**：结果由 lane 存储支撑：查找依次检查当前渲染自己的 lanes、最近优先的外层 held storage，再到其他 pending lanes；命中会复制到自己的 lanes，并在没有持有者时复制到 held storage，从而在源 lane 先提交时仍可存活且不会在无关持有者间泄漏。
- 🧪 **回收验证**：测试覆盖包含挂起 lanes 的 root 卸载，验证最后一个 root 卸载后存储被释放，缓存值可被垃圾回收。
- 🌐 **渲染器边界**：渲染外 React 不知道下一个更新会到哪个 renderer，因此浏览器 renderer 串联其渲染外 fallback；不同 renderer 的批处理保证相互独立但允许共享，串联可保证预加载即使由另一 renderer 提供条目仍匹配后续渲染；该 fallback 只在浏览器注册，服务端导入客户端 renderer 不会跨无关请求共享条目。
- ⚠️ **语义限制**：`cache()` 只做去重不是存储：没有刷新 API，`cacheSignal()` 返回 `null`，抛出的错误保持缓存而抛出的 thenable 在 settle 后过期，且 hooks（包括 `use`）在缓存函数内失败，因为缓存命中会跳过函数体。

### [\[suspense\] 新增 unstable\_suspenseThrottle 根选项，作者 rickhanlonii · Pull Request #38688 · react/react · GitHub](https://github.com/react/react/pull/38688)

React 合并 PR #38688，为 Suspense 的 fallback 节流窗口增加实验性 `unstable_suspenseThrottle` 根级与服务端配置，使整个 root 或 Fizz 服务端渲染不再只能使用硬编码的 300ms；该能力由 experimental 中开启的 `enableSuspenseThrottleConfig` 控制，默认值仍保持现有行为，并补充了客户端、Fizz、测试及诊断适配。

- 🚀 **实验性选项**：`createRoot(container, {unstable_suspenseThrottle: 1000})` 和 `renderToPipeableStream(<App />, {unstable_suspenseThrottle: 1000})` 可配置整个 root 或服务端渲染的节流时长；不传或传 300 保持现状，凡不是有限且大于等于 0 的数值会在 DEV 警告并使用 300；本 PR 关闭 #31819、#30408。
- 🧩 **核心机制**：节流窗口是 fallback 显示或隐藏后 React 等待多久再揭示更多内容，窗口内解析的内容合并为一次揭示以避免闪烁；提高数值会增强批处理并降低揭示频率，例如 1000 时 fallback 出现 100ms 后解析的内容等到 1000ms；0 关闭节流和各 boundary 立即揭示，同时关闭批处理；服务端对流式 boundary 使用相同规则，从上次揭示或 shell 绘制起算，不传时 HTML 与现状逐字节相同。
- ⚙️ **实现路径**：option 接入 `createRoot`/`hydrateRoot`、Fabric、Fizz server 与 static API；客户端值存于 FiberRoot，服务端存于 ResumableState 以跨 prerender/resume 保留，`createContainer` 保持不变使自定义 renderer 不受影响；客户端用该值替换提交重试和 `pingSuspendedRoot` 重启启发式中的 300ms，DevTools 用于估算节流范围；Fizz 在完成首个 boundary 前写 throttle 指令，设置 `$RG`（外部运行时为 `data-thg`）并升级 `$RC`，未设置时运行时与指令不变。
- 🛡️ **已知限制**：hydration 前服务端内联脚本按服务端值揭示流式边界，因此 server render 与 `hydrateRoot` 需传相同值；prerender 的 `resume` 不接收该选项，沿用 `prerender` 的值；Fizz 仍会在导航后 2.3s 尝试揭示，最后 `unstable_suspenseThrottle` 毫秒内完成的 boundary 会在 2.3s 揭示，越大的值扩大该窗口，例如 1000 时 1.5s 完成的 boundary 要等到 2.3s。
- 🧪 **测试与体积**：新增 `fixtures/throttle` 覆盖客户端和两种 Fizz runtime 的预设与预期揭示时间；警告缓存与诊断消息分配仅在 feature flag 且 `__DEV__` 下进行，生产保留数值检查；体积报告显示实验性 `unstable_server-external-runtime.js` 增加 5.52%（gzip 2.88%），stable 的 `react-dom` 生产包保持相同。
- 🔄 **相关进展**：相关 PR #38692 进一步为 Suspense 添加实验性 `unstable_throttle` prop，可覆盖单个 boundary 的根或服务端设置，0 用于 lazy route 就绪即揭示，更大值用于延长 fallback 展示；已知限制包括客户端 `SuspenseList` 的 together 重试可能延迟列表外兄弟，以及 Fizz 在揭示截止时间不同时可能乱序揭示列表项。

### [发布实验性功能标志默认值，作者 rickhanlonii · Pull Request #38756 · react/react · GitHub](https://github.com/react/react/pull/38756)

React 仓库的 PR #38756 提出将实验性 feature flag 默认值拆分到独立模块，以便实验性 React 提供可替换入口和默认值入口，让宿主能够重导出默认值而不形成循环别名，同时稳定版包不包含这两个入口。该 PR 目前仍处于打开状态，并已加入堆叠 PR #38759。

- ⚙️ **拆分默认配置**：将实验性默认值移入 `ReactFeatureFlags.experimental.js`，并随实验性 React 提供可替换入口和独立的默认值入口。
- 🔗 **避免循环别名**：独立默认值入口使宿主可以重新导出默认值而不产生循环别名；稳定版包会省略这两个入口。
- 🧩 **PR 状态**：PR #38756 当前为 Open，包含 1 个提交，计划从 `research/feature-flags` 合并到 `research/flight-ledger-guard`，并被纳入堆叠 #38759。

### [前端测试——来自 Palantir 超过一百万行 TypeScript 的经验教训](https://www.meticulous.ai/blog/lessons-from-a-decade?utm_source=react_link&utm_medium=newsletter&utm_campaign=26q4_3&utm_content=link)

一位在 Palantir 主导前端工程十年的工程师总结前端测试经验，认为测试策略的关键是降低维护成本：通过选择最小且稳定的 API 切分测试边界、减少组件测试、围绕稳定 API 构建可扩展集成测试，并把手工测试转向基于开发者交互自动生成和维护的视觉快照测试，从而在覆盖大量边缘情况的同时避免测试拖慢迭代。文章仅聚焦测试，监控告警、增量发布和回滚等稳定性手段不在展开范围内。

- 🎯 **核心判断**：作者认为，在纯工程改进中，测试是少数可能让工程吞吐量翻倍的投入；但多数团队新增的前端自动化测试因编写尤其是维护成本高于价值，反而拖慢团队。
- 📊 **维护成本**：固定预算下，可长期负担的测试数量与单个测试的维护成本成反比；文章用维护成本降为零可负担约 20 倍测试说明，维护成本的小幅下降会显著放大测试总价值。
- 🧩 **最小切分**：单元测试不应机械地一个函数、类或组件写一个，而应在覆盖足够复杂逻辑的前提下，让测试边界穿过尽可能少且尽量稳定的 API，减少需 mock 的接口；路由计算与渲染可按复杂度选择合并或分开测试。
- ⚠️ **组件测试**：文章建议大多数情况下不要写 Enzyme 或组件测试，因为 UX 和 DOM 结构变化会让测试脆弱；应把复杂逻辑抽到 UI 之外的工具函数中测试。即使 BlueprintJS 这样的复杂组件库，这类测试的收益也不总明确。
- 📈 **覆盖阈值**：作者提出，如果前端代码库仅靠手工单元测试就超过 50% 覆盖率，通常意味着测试投入过度，可能正在拖慢而非加速开发。
- 🔗 **可扩展集成测试**：应寻找输入值变化构成主要复杂度的稳定 API，并把测试边界对齐到很少变化的接口，使新增测试只需添加数据。MapboxGL 将 style spec JSON 映射为渲染截图，Palantir 后端用对象、查询、预期结果三文件快照；这类测试可写一次后基本无需维护。
- 🧪 **手工测试组合**：若仍手工写测试，建议为足够复杂的逻辑写较多单元测试，为关键系统部分写较少集成测试，再用少量端到端 UI 测试冒烟关键流程；不要用大量 E2E 覆盖所有边缘情况，因为 UX 演进时维护成本极高。
- 🔄 **自动生成路径**：大型 Web 应用有数万个边缘情况，手工测试无法接近 100% 覆盖且面临 N² 重测问题。文章称 Meticulous AI 可记录开发者在 localhost、预发环境和预览 URL 的交互，按执行代码生成并维护接近 100% 覆盖的视觉快照测试，并在保持确定性的浏览器环境中运行；该方案适用于存在稳定 API 格式或交互数据流的应用，并非所有应用都能采用稳定 API 方案。

### [2026年12月安全版本发布 | Next.js](https://nextjs.org/blog/december-2026-security-release)

Next.js 发布 2026 年 12 月安全更新，`v16.5.2`（Active LTS）与 `v15.5.31`（Maintenance LTS）修复多个高危和中危问题，涵盖平台凭据泄露、构建产物与加密密钥暴露、拒绝服务、跨站脚本和 middleware 授权绕过。同时，官方调整漏洞分类，不再把 Proxy（middleware）绕过视为漏洞，而是按普通 bug 处理。

- 🚀 **安全版本发布**：Next.js 发布 `v16.5.2`（Active LTS）和 `v15.5.31`（Maintenance LTS）修复本次安全问题，建议尽快升级依赖，对应命令为 `npm install next@16.5.2` 和 `npm install next@15.5.31`。
- 🔄 **Proxy 绕过重新分类**：从该版本起，Proxy（middleware）绕过不再归类为漏洞，而视为 bug 并随常规版本修复。Proxy 不是授权边界，官方建议在 Server Components、Server Actions、Route Handlers 或数据访问层靠近数据处执行授权检查；预告中两项此类问题已重新归类为 bug，未包含在此次发布中。
- ⚠️ **Server Action 重定向链泄露凭据**：`GHSA-4f2j-f7g9-g3gf`（高危）：Server Action 重定向链可向攻击者控制的源站泄露平台凭据。需 Server Action 先重定向到应用内路由，再由该路由重定向到攻击者源；影响取决于服务器可用的敏感自定义请求头及其凭据范围。
- 📦 **不安全 distDir 暴露构建产物**：`GHSA-rq6j-fh97-5944`（高危）：不安全的 `distDir` 配置可暴露私有构建产物，包括 Server Action 加密密钥。需运维配置的构建输出目录与被服务的静态根目录重叠；默认 `.next` 输出不受影响，恢复闭包密钥还需对应的加密 bound-action 值。
- ⚡ **流式 Route Handler HEAD 未认证 DoS**：`GHSA-88fg-wmqf-r2vf`（高危）：对未提供显式无响应体 `HEAD` 处理器的流式 `GET` Route Handler 发起未认证 `HEAD` 请求，可能导致无界内存分配。需生产者不等待消费而持续工作；严格按需驱动的生产者不具备相同行为。
- 🧪 **TIFF 图片触发图像优化 DoS**：`GHSA-8887-pcm3-cj28`（高危）：特制 TIFF 图片可在 Image Optimization 中造成拒绝服务。需攻击者可控图片字节位于优化器允许的来源；同源用户内容即可满足，无需远程图片允许列表。
- 🎨 **极端宽高比 PNG 触发图像优化 DoS**：`GHSA-7v27-pfr2-q832`（高危）：宽高比极端的 PNG 图片可在 Image Optimization 中造成拒绝服务。同样需攻击者可控图片字节位于允许来源；小型压缩输入即使满足总像素限制，仍可造成大量中间缩放分配。
- 🌐 **跨源链接预取导致 XSS**：`GHSA-v7pf-f7p7-pj9g`（中危）：App Router 中预取跨源 `Link` 目标可导致跨站脚本。需应用渲染受攻击者影响的 `Link` 目标并启用 segment-cache 预取；受害者只需查看页面，无需点击，CORS 和内容安全策略会影响可利用性。
- 🔍 **重复查询参数绕过 middleware 授权**：`GHSA-v3w4-h9c5-whmh`（中危）：重复查询参数可绕过 middleware（proxy）中执行的授权。需查询参数相关的授权匹配，且目标路由独立读取第一个重复值；若目标端执行有效授权，可防止该泄露。
- 🛡️ **Turbopack 字体获取信任被攻陷 CA**：`GHSA-ccxq-p9j9-rxm5`（中危）：Turbopack 的字体获取会信任被攻陷的证书颁发机构，攻击者可拦截字体获取。利用需具备相应证书能力与网络位置来拦截受影响的字体请求，并非针对已部署应用的未认证运行时请求攻击。
- 🎯 **漏洞赏金与报告渠道**：Next.js 通过 Vercel 的 Open Source Bug Bounty 与安全研究者合作；有关安全项目或漏洞管理的疑问可发送至 `security@vercel.com`。

### [feat(javascript): 移除无 this 的 CommonJS 导出的 (0, fn)() 包装，由 kdy1 · Pull Request #17245 · web-infra-dev/rspack · GitHub](https://github.com/web-infra-dev/rspack/pull/17245)

Rspack 合并 PR #17245，优化 CommonJS 导出函数的调用代码生成：当能证明导出值是不读取 `this` 的函数时，不再生成 `(0, mod.fn)()` 包装，而是直接调用。该改动主要面向 React 等未做模块拼接的 CommonJS 包，可减少包装代码和产物体积，同时保留 HMR、externals、跨模块改写等无法证明场景的包装行为。

- 🚀 **功能合并**：PR #17245 已合并到 `web-infra-dev/rspack` 的 `main` 分支，针对从 CommonJS 模块导入的函数去掉用于把 `this` 绑为 `undefined` 的 `(0, mod.fn)()` 包装。例如 React 的 `useState(0)` 由 `(0, react.useState)(0)` 生成 `react.useState(0)`，影响依赖 CommonJS 包的前端构建产物。
- 🧩 **判定机制**：在 `CommonJsExportsParserPlugin` 和 `walk_this.rs` 中分析 `exports.foo = ...`、`module.exports.foo = ...`：当右值为箭头函数、不含 `this` 的函数表达式，或指向这类函数且无写入的顶层绑定时标记为 `this_free`；要求是普通 `=` 且为 `foo` 的唯一写入，TypeScript 导出头部的 `void 0` 写入不计入。模块还需无直接 `eval`、无 `exports`/`module`/顶层 `this` 的自引用或逃逸、无 `__proto__` 写入、无 `require.ensure` 或 DefinePlugin 合成 AST 等脱离代码写入，并仅使用不含 `this` 的 `Object.defineProperty` 描述符。
- 🔗 **重导出与绑定**：通过 `Dependency::forwards_this_free` 和 `is_this_free_export` 沿 `get_target` 传递重导出的判定；仅当转发模块是单一整体 `module.exports = require(...)`、且无其他导出写入、无子属性 `ids`、赋值结果未被使用，或单一命名 `exports.foo = require(...)`、且无整体替换时转发。顶层绑定由语义模型检查只有一个声明、无 Annex B 关联绑定且无写入引用，因此未写入的 `var`、`let` 函数绑定也可视为 `this_free`。
- ⚠️ **保留包装**：HMR、externals、顶层 `this.foo = fn` 和脱离代码等场景仍保留包装；通过 `require("./x").foo = ...` 或调用导入对象/命名空间方法来改写 `this` 等跨模块变更不被跟踪，与现有导出名混淆的假设一致。
- 📊 **构建收益**：在 React 19.3.1、五个带 hooks 组件和自动 JSX runtime 的生产构建测试中，未压缩输出里的 `(0,` 数量从 68 降到 12，原始体积减少 224 B、gzip 减少 20 B、Brotli 减少 16 B；压缩后从 73 降到 17，原始体积减少 213 B（−0.094%），gzip 减少 35 B，Brotli 减少 91 B（−0.152%）。所有 `jsx`/`jsxs`、React hook 和 API 调用的包装均已移除，仅 `react-dom/client` 的 `createRoot` 保留。
- ✅ **测试验证**：新增 `configCases/code-generation/this-free-cjs-export-call` 在 `concatenateModules` 开/关时均通过，并含运行期检查确认仍读取 `this` 的导出会收到 `undefined`；新增两个 watch 用例在 watch、原生 watcher、增量 watch 运行器通过。完整 `tests/rspack-test` 为 11023 通过、3 失败，失败均为在 `main` 也失败的 `configCases/ecmaVersion/browserslist-*`；6 个快照仅删除包装。`rspack_plugin_javascript` 与 `rspack_core` 的 `cargo test` 及 clippy 通过，工作区 12 个失败均位于未改动的 `rspack_resolver`，因本地缺少 fixture `node_modules`。
- 📝 **评审与决策**：评审初期，hai-x 指出三类无法可靠证明单次写入的情况：重导出后被覆盖、通过 `var self = this` 等别名改写、其他模块给导出打补丁；PR 一度关闭，后团队重新评估 React 等真实用量收益并决定扩展 CommonJS 分析，PR 重新开启并最终于 2026 年 12 月 16 日由 JSerFeng 合并。

### [JavaScript 现状调查 2026](https://2026.stateofjs.com/en-US/)

State of JS 2026 调查结果回顾发布，调查于 2026 年 11 月 5 日至 12 月 5 日进行，共收集 2,627 份受访数据。文章以行业观察开篇：前端社区讨论重心正转向 AI，开发者职业本身也面临重大变化，但 JavaScript 作为 Web 语言的地位和浏览器 API 的潜力仍然稳固。

- 📊 **调查概况**：State of JS 2026 调查时间为 2026 年 11 月 5 日至 12 月 5 日，受访者为 2,627 人，页面提供结果回顾、问题审阅和数据下载入口。
- 🧭 **行业焦点**：作者提到，某头部前端框架的大型活动中，多数对话和演讲实际围绕 AI 而非前端开发展开；在开发者职业面临重大变化、生态快速演进的背景下，继续争论 React 与 Vue 显得不合时宜。
- 💻 **JavaScript 定位**：文章认为，尽管越来越多项目被迁移到 Rust，JavaScript 在可预见的未来仍将是 Web 的语言；随着浏览器 API 更强大且支持更完善，JavaScript 仍有大量尚未挖掘的潜力。
- 🌐 **多语言与协作**：调查结果提供包括简体中文在内的多语言翻译，并列出合作伙伴与翻译贡献者，体现社区协作和国际化支持。

### [React Conf 日本 2027](https://reactconf.jp/)

Talks & Insights 活动将安排一整天的 React 主题演讲，汇集 React 社区领袖、库作者以及在生产环境中使用 React 的工程师，所有分享都在同一个舞台进行。

- 💬 **全天演讲**：活动提供一整天的 React 主题分享，面向关注 React 社区实践与生产经验的开发者。
- 🎯 **讲者构成**：讲者包括 React 社区领袖、库作者，以及在真实生产环境中构建 React 应用的工程师。

### [startTransition 对 INP 能做什么、不能做什么 - Web Performance Calendar](https://calendar.perfplanet.com/2026/what-starttransition-can-and-cant-do-for-inp/)

一项针对 React 19 过滤列表的基准测试比较了 `startTransition`、`useDeferredValue` 与紧急更新对 INP 的影响：在 CPU 密集型列表中，transition 将 INP 从 784 ms 降至 24 ms；但在 DOM 规模巨大的列表中，同一改动仅将 520 ms 降至 408 ms。结果表明，transition 能切分并丢弃可中断的渲染工作，却不能拆分提交、浏览器布局绘制或大卸载后的清理，因此应先通过 INP 阶段和 React 性能轨道定位瓶颈，渲染慢时使用 transition，DOM 过大时则通过虚拟化或分页缩小 DOM。

- 🧪 **测量方法**：测试使用 React 19.3.1 生产构建、无头 Chrome 158 和 DevTools Protocol，通过 `Emulation.setCPUThrottlingRate` 将 CPU 降速 4 倍，并以每键 120 ms 的间隔输入 `render 1`；每种模式取 20 次运行的中位数及 25% 至 75% 分位区间，另用 profiling 构建查看轨道但不引用其 INP 数值。
- 🧩 **两种瓶颈**：CPU 密集型列表有 3,000 行，每行渲染消耗约 0.1 ms CPU；DOM 密集型列表有 6,000 行、每行 8 个 `span`，完整列表共 54,000 个元素。列表由 `memo` 包裹，`useDeferredValue` 从读取侧实现与 transition 类似的效果，测得结果仅相差数毫秒。
- 🚀 **CPU 密集结果**：将列表更新放入 `startTransition` 后，INP 从 784 ms（776 至 792 ms）降至 24 ms（16 至 24 ms），处理阶段从 772 ms 降至 4 ms，按键中位延迟从 152 ms 降至 16 ms，长动画帧从每次运行 8 个降为 0；输入事件处理器只渲染输入框，列表随后以约 5 ms 的切片通过调度器 `MessageChannel` 任务渲染。
- 📊 **渲染丢弃**：Profiler 显示 transition 只提交了 55 ms 列表渲染，而紧急更新为 1,649 ms，但这不代表渲染便宜了约 30 倍；在 120 ms 按键间隔下，未完成的列表渲染会被新查询打断并丢弃。一次 transition 运行的轨道出现 7 个 `Interrupted Render`，主线程脚本仍耗时 918 ms，而紧急运行是 1,772 ms，Profiler 看不到被丢弃的工作。
- ⚠️ **DOM 密集结果**：同一行改动只把 DOM 密集型列表的 INP 从 520 ms（512 至 536 ms）降至 408 ms（208 至 424 ms），`useDeferredValue` 为 416 ms；输入延迟从 4 ms 升至 193 ms，处理阶段从 512 ms 降至 204 ms，最差按键仍慢，且结果常在约 200 ms 与约 410 ms 两档之间波动，取决于按键是否落在 transition 提交期间。
- 🔍 **不可拆分的工作**：轨道显示列表渲染可在 43 ms 内分片完成，但移除数千行形成一次约 147 ms 的不可中断提交；落在提交期间的按键只能排队。下一次输入还承担上一次提交的被动副作用，React 19.3.1 会经 `commitPassiveUnmountOnFiber` 和 `detachFiberAfterEffects` 遍历已删除 fiber，数万个 fiber 的清理耗时 61 ms；样式与布局总耗时在紧急更新和 transition 下约为 155 ms 与 151 ms，说明 transition 只能把布局成本移到其他帧，不能降低它。
- ✅ **限制 DOM 行数**：将同时挂载的行数限制为最多 200 行后，紧急更新的 INP 为 64 ms（64 至 72 ms），加入 transition 或 `useDeferredValue` 后为 24 ms；限制 DOM 行数解决了 transition 无法解决的 DOM 瓶颈，transition 则解决了渲染瓶颈，二者不能互相替代。
- 🧭 **选择依据**：加入 `startTransition` 前应先查看 INP 阶段：若主要耗时在处理阶段且组件代码出现在 LoAF 脚本归因中，应使用 transition 或 `useDeferredValue`；若长帧主要来自样式、布局或大提交，应缩小 DOM。React 轨道中的 `Remaining Effects` 与 `Update Blocked` 表示当前更新在等待上一次提交的副作用，而这笔成本可能落在下一次交互上。
- 📝 **适用限制**：结论来自单个合成页面、单一浏览器和单台机器，使用 CPU 限速与 DevTools Protocol 合成按键；手机降速未必均匀，Event Timing 以 8 ms 取整且不记录 16 ms 以下条目，120 ms 输入间隔会显著影响丢弃工作和最差按键，批次间绝对值可波动约三分之一，因此应重点参考模式间的差距而非绝对数字。

### [在我们自己的 Ember 应用里，构建我们想要的 React 未来](https://fin.ai/blog/building-the-react-future-inside-the-ember-app)

Intercom 旗下 Fin 的前端体验团队分享了将约 200 万行、已使用约 10 年的 Ember 应用渐进迁移到 React 的实践：在 30 多个产品团队每天持续发布的前提下，团队先定义 React 终态架构，再以嵌入 Ember 的 React 页面和受限的桥接事件逐步替换，并在后期借助编码代理与 PR 审批代理加速迁移。该案例展示了一种不中断业务交付的大规模前端迁移路径，以及为人类和代理共同维护架构边界而设计的工程方法。

- 🎯 **迁移目标**：迁移开始时，Fin 的 Ember 代码库约 200 万行，30 多个产品团队每天向生产环境发布约 45 次；团队设定两个目标，即尽量减少对日常交付的干扰，并在推进中快速验证和学习。
- 🧩 **终态先行**：团队先定义理想 React 应用并倒推迁移方式，遵循贴近惯用 React、内置完整工具链、渐进增加复杂度和提升开发体验四项原则；最终采用 `React Router`、`Lingui`、`TanStack Query`、`Tailwind`、`React Hook Form`、`Vite` 和 `Vitest` 等，并用 TanStack Query 取代自建类似 Ember Data 的数据层。
- 🛠️ **由内向外**：团队放弃大爆炸重写和先重做外壳的方案，采用改进的 strangler fig 由内向外路径，不是在 Ember 页面中零散嵌入小组件，而是把完整 React 页面作为独立路由嵌入 Ember，以便保留 React Router 与共享缓存等终态架构。
- ⚙️ **React Island**：最初用 iframe 嵌入时，弹窗和浮层无法逃出框架、React DevTools 体验差、Product Tours 也无法识别 iframe 内容，团队随后改为直接把 React 应用挂载到 Ember 页面的 React Island；它通过 Shadow DOM 隔离样式、保持功能隔离并拥有自己的 React Router，同时支持同一功能在 Ember 内岛和纯 React 应用中双挂载。
- 🔗 **Bridge 事件**：React 通过小型、显式的发布订阅通道 `Bridge` 请求 Ember 平台提供通知、付费墙、分析埋点等尚未重建的能力；每个桥接事件都被视为未来要偿还的债务，需团队审批并尽量不传递 Ember 状态，而短小而明确的清单后来也便于代理机械式清理。
- 📚 **团队推广**：落地分五阶段推进：先由平台团队交付自有页面，再手把手带首个产品团队，随后与更多团队并肩建设设计系统 Surge 和编辑器 Composer，再通过文档、教程和 React week 实现自助，最后将 React 设为所有新增工作的默认选项；与现有 Ember 页面强耦合的缺陷修复和小改动暂留 Ember。
- 🧠 **代理加速**：随着 Claude Code 等编码代理在 React 上明显优于旧 Ember 代码库，团队构建了编码团队标准的 React skill 并关联架构决策记录，Team 2x 还开发了按同一标准审查改动的 PR 审批代理；目前约 360 名工程师已提交过 React 代码，其中多数此前不会 React。
- 🔄 **完成翻转**：所谓 flip 是让部分应用完全脱离 Ember，为此团队先在 React 中重建通知、toast、命令面板、分析和可观测性等平台层，使已运行在岛中的功能无需改动即可挂载到纯 React 外壳；原本预计最后迁移的最复杂、最常用的 Inbox 反而成为首个完成 flip 的模块。
- 📊 **当前进展**：在 11 月最后一周，团队合并了 1,337 个 React PR 和 303 个 Ember PR，接近所有 PR 都由代理编写，PR 审批代理自动批准了其中 74%；代码库中 React 代码量也已超过 Ember。

### [Next.js 如何通过每次发布让你的应用更安全、更快速、更出色 | Next.js](https://nextjs.org/blog/how-nextjs-makes-your-apps-safer-faster-and-better-with-every-release)

Next.js 近期版本在持续交付新功能的同时，通过安全审计与依赖隔离、发布前金丝雀基准门禁、面向编码代理的全应用评测及升级自动化，试图让每次升级都更安全、更快、更适合代理生成应用；官方数据显示 16.2–16.5 在渲染、内存、Turbopack 缓存和冷编译上均有显著改善。

- 🚀 **版本性能**：Next.js 16.2 渲染约快 50%，16.3 开发内存最多降低 90%，16.4 将 Turbopack 磁盘缓存缩小 20–25%，16.5 在 Vercel 仪表盘上的冷编译约快 4.2 倍。
- 🛡️ **安全披露**：已发布安全公告从 2024 年的 6 个、2025 年的 14 个增至 2026 年的 51+ 个；官方称这反映漏洞赏金、独立审计、Eve 机器人、Vercel Security Review 和每月安全发布等主动审计，而非安全性下降。
- 🔧 **图像优化加固**：Next.js 16.5 引入 `experimental.imgOptSafeMode`，以运行在内存和时间受限沙箱中的内存安全 Rust 库替代宽泛图像解码器。
- 🧪 **发布安全网**：Next.js Release Safety Net 每日在隔离的 Vercel Sandbox 中对 48 个应用夹具、约 1800 万行代码运行基准，对比上一构建并作为稳定版发布门禁；Maintainer Agent 会自动二分定位引入回归的 PR，并在 Slack 通知相关人员。
- 🧩 **噪声与漂移**：每日基准在同一环境运行上一版本两次（A 与 A'）以估计实时噪声，动态调整阈值并重跑失败项；每周将最新稳定版与最新预发布版直接对比，以捕捉约 1–2% 的渐进漂移。
- 📈 **基准收益**：门禁曾拦截 6.5% 构建包增长以及开发软导航、客户端包和服务端包回归；Next.js 16.5 在相同夹具上冷构建快 15.8%，生产服务端包小 16.1%，`.next` 构建输出小 14.4%。
- 🧠 **Agent 文档与工具**：Next.js 在发布包中内置版本匹配文档；旧 `AGENTS.md` 评测中，加入简短文档索引曾将通过率从 53% 提至 100%，但该套件已饱和。新增工具包括浏览器日志转发、skills 和 `next upgrade --agent`。
- 💬 **真实反馈**：Next.js 16.4 推出实验性 `experimental.agentFeedback`，让编码代理生成经脱敏、可在浏览器审阅编辑后一键提交的报告；截至文章发布已收集 6100+ 条摩擦报告并修复 89+ 个问题。
- 🎯 **全应用评测**：新评测套件以完整应用和 `pass@1` 为标准，覆盖电商、内容站、仪表盘和 Agent 应用；用 Playwright 检查可见用户体验、Core Web Vitals 与 `instant()` 导航，任务保持私有以防污染，并在 GitHub CI 中用参考实现、第二正确解和故意破坏版三组对照校验评分器。
- 🔍 **评测驱动修复**：轨迹显示代理常停留在 `node_modules` 而未打开错误链接，16.5 内置约 300 个错误页面后近半数试验读取本地文档；内置文档转为纯 Markdown 使文档 token 减少 14–19%；Suspense 布局偏移警告与按路由诊断命令实验分别让看到警告的代理修复偏移、并将布局偏移任务通过率从 18% 提至 50%。
- 📊 **评测进展**：在 Next.js 16.5.1 上，新套件的前沿模型通过率为 8–42%，较小模型为 0–4%；跨 7 个模型的版本追踪显示通过率从 16.3.8 的 13% 升至 16.5.1 的 17%（+4 个百分点），16.6.0-canary.16 为 17%；从 16.4.6 到 16.5.1 提升 5 个百分点，同时令牌少 11%、完成快 13%、成本大致持平。
- 🔄 **升级自动化**：自 16.4 起，`next dev` 和 `next build` 在已知漏洞影响当前版本时提示升级，`agentUpgrade` 默认使用 `security` 策略并可设为 `latest`；`next upgrade --agent` 可让 Claude Code、Codex 等代理完成并验证升级，16.5 的 `next upgrade --ci` 可设置定时 GitHub Actions 自动升级并开 PR，当前支持 Codex 或 Claude Code。

### [跨包资源链接：每个元框架的隐藏职责 | ebey.dev](https://ebey.dev/blog/3n47pb7p2uc2b)

文章指出，服务端渲染让跨 bundle 资产链接成为每个 metaframework 路由约定背后的隐藏工作：CRA 和 Vite 时代主要把固定浏览器资产链接进静态 HTML，而 SSR 下没有单一 HTML 和单一资产图，每个服务端渲染位置需要不同资产。作者介绍 Parcel 的 `"use client-entry"`/`"use server-entry"` 实践，提出 `{ type: "assets" }` import attribute 作为 bundler、框架和运行时无关的跨 bundle 资产链接约定，并用 Jundle 与 React Server Components 示例验证，使 metaframework 不必为了发现资产而拥有整套路由层。

- 🧭 **问题背景**：CRA 把固定浏览器资产加上指纹后链接进静态 HTML，Vite 让 bundler 配置和插件组合更简单，但仍延续同一任务；SSR 后没有单一 HTML 文件和单一资产图，每个服务端渲染位置需要不同资产，资产链接因此变成跨 bundle 问题。
- 🏢 **路由本质**：Next.js、React Router、Solid、SvelteKit、Nuxt、Angular 的路由约定，本质上是各自的代码分割与跨 bundle 资产链接实现外溢成公共 API；常见流程是加载路由约定、配置 bundler 入口、构建、读取构建 manifest，再把浏览器资产链接到服务端 bundle，额外步骤都需要框架自行实现。
- 🧩 **Parcel 实践**：Parcel 为 RSC 引入 `"use client-entry"` 和 `"use server-entry"` 指令；当 client-entry 模块被 server-entry 模块导入时，导入方的函数导出会获得 `.bootstrapScript` 属性，包含需要加载的客户端资产 import，例如 `browser.ts` 被 `server.tsx` 导入后会编译出 `Component.bootstrapScript`。
- ⚠️ **现存耦合**：Parcel 把跨 bundle 契约转成了 Parcel 特有的 `.bootstrapScript`，路由层仍需知道这一细节；在 React Server Components 中还需要 `@parcel/rsc/server` 的 `renderHTML` 通过 `component` 选项显式传入组件，因此尚未做到 bundler 无关。
- 🎯 **API 提案**：文章提出 `{ type: "assets" }` import attribute 作为跨 bundle 资产链接和 bundler manifest 访问 API；服务端可写 `import client from "./browser.ts" with { type: "assets" }` 和样式导入，得到包含 `styles`、`preloads`、`scripts` 的资产集合，再由应用生成 `link`、`modulepreload`、`script` 标签。
- 🔄 **RSC 转换**：基于该属性可实现 bundler 无关的 `"use server-entry"` 转换：在 `route.tsx` 中导入自身资产，并用 React DOM 的 `preinit`、`preloadModule`、`preinitModule` 分别处理样式、模块预加载和脚本，使组件自带跨 bundle 资产加载能力。
- ⚙️ **Jundle 设计**：为验证该约定而引入的 Jundle 是围绕跨 bundle 资产链接设计的原生 bundler，显式声明 `clientBundle`、`serverBundle` 和 `bundles`；`{ type: "assets" }` 是真实能力，生产环境返回带指纹入口脚本、模块预加载闭包和抽取样式，开发环境返回 dev 模块和样式 URL，服务端代码无需读取 manifest 或区分运行模式。
- 🧪 **RSC 验证**：Jundle 的 React 插件提供 `"use server-entry"` 转换，使 `renderHtml` 无需 `component` 选项也能正确 hydrate；示例配置为一个 RSC 应用定义 browser、node 的 `react-server` 和 `react-client` 三个模块图，并通过 `renderHtml(<Wrapper><Component /></Wrapper>)` 渲染，说明组件不必是根节点。
- 📦 **多框架模板**：仓库提供 React、Angular、Remix、Solid、Svelte、Vue 的服务端渲染模板，表明该约定位于框架之下，可服务不同 UI 框架和路由方案。
- 💡 **结论意义**：目标不是让 metaframework 消失或强制采用 Jundle，而是建立共享的跨 bundle 资产链接约定；一旦存在，文件路由可变成薄的 bundler 插件，框架特定转换可成为普通库，metaframework 可聚焦路由、数据加载、缓存和开发者体验。

### [Next.js 'use cache' 在 Vercel 上不缓存？原因在这里 | Sentry Blog](https://blog.sentry.io/nextjs-use-cache/)

文章通过一个 Next.js 16.4 示例揭示：`'use cache'` 只表示结果可在请求前计算，请求期间生成的结果是否被保留取决于托管环境。在 Vercel 上，普通 `'use cache'` 在示例中未在运行时保存结果，导致每次请求都重新查询数据库；改用 `'use cache: remote'` 后，结果进入区域级 Runtime Cache 并由实例共享。作者还给出缓存选型、成本与验证方法。

- 🧩 **核心机制**：`'use cache'` 告诉 Next.js 哪些结果可以在请求前计算；请求期间计算出的结果是否被缓存由托管方决定。Vercel 上普通 `'use cache'` 使用 `default` handler，在示例部署中该存储被关闭。
- 🔍 **排查看似命中**：响应头 `x-vercel-cache: HIT` 只表示 CDN 返回了预渲染页面壳，不代表请求时运行的缓存函数也命中。示例中 `getProduct(id)` 可预计算，而依赖 cookie 币种的 `getPrice(id, currency)` 仍在每次请求执行。
- 🧪 **实验结论**：在 Vercel 上使用普通 `'use cache'` 时，每次请求都出现 `cache.get` 未命中和 `cache.put`，页面产生 2 次数据库查询；同一实例也持续未命中，排除了冷启动因素。改用 `'use cache: remote'` 后缓存命中。
- 🔄 **远程缓存**：`'use cache: remote'` 在 Vercel 上把条目存入区域级 Runtime Cache，由同区域实例共享；一个实例写入后其他实例可读取，但每次命中会产生网络调用，示例中约 10 ms。50 次请求基准显示：20 ms 工作耗时从 21 ms 降至 13 ms，400 ms 工作耗时从 401 ms 降至 13 ms。
- 🎯 **选型建议**：请求前可计算的数据用 `'use cache'`；请求期间计算且多访客共享、键会重复、计算明显慢于读取的数据用 `'use cache: remote'`；购物车、结账库存等单访客或必须实时的数据不缓存。读取 cookie 和 header 应放在缓存函数外，并将值作为参数传入。
- 🛠️ **自托管差异**：非 Vercel 环境中，`next start` 单进程把普通 `'use cache'` 结果保存在进程内存；多进程各自保存；配置 `cacheHandlers`（如 Redis）后可由所有进程共享。
- 🔍 **验证与观测**：可在缓存函数中加日志，部署后请求两次：同参数出现两行表示未复用，没有任何日志表示结果随页面壳返回。使用 `@sentry/nextjs` 11.9.0 或更高版本并开启 tracing 后，可通过 `cache.get`、`cache.put` span 检查；在 Trace Explorer 过滤 `span.op:cache.get` 并按 `cache.hit` 分组。
- 💡 **限制与成本**：`'use cache: remote'` 并非总划算：Next.js 文档建议约 50 ms 为界，缓存键很少重复时命中率接近零；Vercel 按区域对 Runtime Cache 读写计费，且每次部署和每个区域初始为空，可能出现未命中。

### [GitHub - Pagepro/nexity：Nexity 是一个开源系统，用于在 Next.js + Sanity 上启动和发展 AI 原生网站。· GitHub](https://github.com/Pagepro/nexity)

Nexity 是 Pagepro 开源的 MIT 项目，面向 Next.js + Sanity 的 AI-native 网站，提供 base starter、theme-meridian 演示站和 .agents/ agent 层；它把设计系统、内容块、Sanity schema 与只读审查器交给 Claude Code、Codex、Cursor 等编码代理，让营销用 AI 搭建新 section，再由开发者审核上线，并附带页面构建、SEO、重定向和 CMS 管理能力。

- 🚀 **开源项目**：Nexity 以 MIT 开源，定位为在 Next.js + Sanity 上启动和增长 AI-native 网站的系统，包含 base/ 无品牌基础模板、theme-meridian/ Meridian 演示站和 .agents/ agent 层；目标用户是每次网站变更都落到开发者的团队，让营销借助 AI 新建 section，开发者审核后发布。
- 🧩 **Agent 规则**：DESIGN.md 定义 tokens、section anatomy、do's and don'ts，BRAND.md 定义受众、语气与信息，AGENTS.md 定义架构、命令、约定和清单；.agents/agents/ 中的只读 reviewer 包括对照 DESIGN.md 的 styling-fidelity-reviewer、检查 schema 的 sanity-schema-reviewer 和检查查询的 groq-parity-reviewer，create-section skill 会运行它们。
- ⚙️ **技术栈**：base/ 是 pnpm monorepo；web/ 为 Next.js 16.4（App Router、Turbopack）、React 19.3、Tailwind CSS 4.3 + shadcn/ui、TypeScript 7.0，/admin 内嵌 Sanity Studio 6.20；studio/ 为共享同一套 schema 的独立 Studio，web/ 导入这些 schema；依赖含 next-sanity 13.3、@sanity/client 8.11、Zod 4.6、Oxlint/Oxfmt、c15t 3.1、Resend 6.34；要求 Node.js 22.12+ 与 pnpm 12.15。
- 📦 **快速开始**：运行 npm create sanity@latest -- --template Pagepro/nexity/base 后执行 pnpm dev；站点在 http://localhost:3000，Studio 在 /admin；sanity init 会创建或选择 Sanity 项目与 dataset、写入 web/.env.local 和 studio/.env、创建 API token、添加 localhost CORS 并安装依赖；本地独立 Studio 在 3333 端口加载更快，生产仅服务 /admin；theme-meridian 使用 Pagepro/nexity/theme-meridian 模板后执行 pnpm seed 导入演示数据，seed 会替换同 ID 文档，应使用新 dataset。
- 🎨 **页面与编辑**：提供约二十多个 ready-made blocks，如 hero、feature grids、bento grid、split sections、stats、pricing、comparison table、testimonials、FAQ、contact form、CTA 和 listings，每个 block 共享 visibility、light/dark theme、dividers、anchor ID 选项；内容类型含 pages、blog、case studies、可复用 libraries、shared/global sections、header、footer 和 site settings，Meridian 额外有 podcast episodes 与 integrations library；Studio 支持 click-to-edit visual preview、live draft preview、发布时基于 tag 的 revalidation 且无需 rebuild，以及带样例内容的 Sections Gallery。
- 🔍 **SEO 与 AI 内容**：每页支持 title、description、share image、noindex/nofollow、canonical、hreflang，生成分享图、XML sitemap、带 IS_INDEXABLE 启动开关的 robots.txt、schema.org JSON-LD，并提供发布前 GROQ 检查以发现缺失或超范围的标题和描述；同时提供 llms.txt，任意 URL 加 .md 可输出 Markdown，Meridian 在 posts、case studies 和 episodes 上有「Copy as Markdown」按钮。
- 🌐 **重定向与基础能力**：重定向和重写由 CMS 管理，发布后约两分钟生效，支持 pattern、query-string passthrough 和 loop protection；基础能力包括 GDPR cookie consent（c15t）、按环境变量启用 Google Tag Manager、通过 Resend 发送联系表单、Sanity CDN 图片优化和 PWA manifest；sanity.blueprint.ts 可从环境变量配置 CORS origins 与 revalidation webhook。
- 🛠️ **Agent 层安装**：starter 已内置 .agents/skills、.agents/agents、.agents/tooling 和 .claude/ 符号链接；pnpm agent:doctor 检查 Node、pnpm、env 文件、agent 文件和客户端链接，pnpm agent:install 修复 .claude/ 链接并可用 --clients claude,codex,cursor；pnpm agent:update --source <checkout> 更新已安装技能和 agents，.agents/install-lock.json 记录安装内容并在检测到你改过的文件时停止覆盖；fx 是可选的 agent harness，会读取根与嵌套 AGENTS.md 及 .fx.json；也可用 degit、cp 或 symlink 手动安装，Cursor 需取新版 skills 或手动配置。
- 🧪 **技能与审查器**：构建类 skills 含 project-setup、create-section、sanity-module-catalog、pr-writeup、work-humanizer、product-mock（仅 theme-meridian），其中 pr-writeup 需同目录有 work-humanizer；维护类含 link-fix、generate-alts、sanity-optimizations；审查与审计 agents 含 content-model-architect、styling-fidelity-reviewer、sanity-schema-reviewer、groq-parity-reviewer、link-reviewer、sanity-query-auditor、sanity-image-auditor、sanity-delivery-auditor 和 alt-text-writer。
- 💬 **营销技能**：仓库独有且不随 starter 分发，面向任意站点和 CMS 默认只读：brand-kit、site-contradictions、blog-post-quality-review、internal-links、blog-post-update（需 blog-post-quality-review、source-review、work-humanizer），以及 Sanity 专用的 sanity-draft-edits，后者通过 Sanity MCP server 用现有 blocks 建页或批量修改文档并把内容保存为草稿；可通过 /plugin marketplace add Pagepro/nexity 与 /plugin install nexity-marketing-skills@nexity，或 npx skills add Pagepro/nexity 安装，marketing-setup 会引导后续配置。
- ⚠️ **已知限制**：starter 是用户自有副本，不会自动更新，升级需让编码 agent 把本仓库选定 commit 应用到项目，agent 层可单独运行 pnpm agent:update；仅支持单语言；newsletter 表单只有 UI，未接 Resend、Mailchimp、ConvertKit 等邮件服务前不会存储或发送地址；部分技能需要安装器未提供的工具：Chrome 用于 sanity-module-catalog 与 pr-writeup 截图，Python Pillow 或 ImageMagick 用于 pr-writeup，写权限 Sanity token 用于 link-fix 和 generate-alts。

### [正式发布 TanStack Hotkeys 1.0 | TanStack Blog](https://tanstack.com/blog/announcing-tanstack-hotkeys-v1)

TanStack 正式发布 TanStack Hotkeys 1.0，宣布 API 进入稳定阶段。该项目最初只是为了给快捷键定义增加类型安全，后来逐步发展成覆盖跨键盘布局匹配、输入法与输入控件避让、浮层 Escape 处理、作用域隔离、快捷键序列、用户自定义与无障碍支持的完整快捷键系统。该版本在自建的 0.1.0 跨浏览器测试中达到 159/159 的全部通过率，同时体积约为 11.2 kB gzip（React 版为 12.2 kB），并把主要精力放在现有浏览器无法替开发者处理的边界情况上。

- 🚀 **1.0 稳定发布**：TanStack Hotkeys 1.0 发布并宣布 API 稳定，提供 React、Preact、Vue、Solid、Svelte、Angular、Lit、Alpine、Ember、Octane 等框架的适配入口，并配有 Quick Start 文档。
- 🧩 **跨布局匹配机制**：核心难点是 `event.key`（字符）、`event.code`（物理键位）与已废弃的 `event.keyCode` 都各有短板：只用 `event.code` 会破坏 Dvorak、AZERTY 等重映射布局的肌肉记忆；只用 `event.key` 会破坏俄语、韩语等非拉丁布局与修饰键组合；简单回退又会在德语 `AltGr+M`、AZERTY 的 `Cmd++`/`Cmd+-` 上误触发。因此库采用混合匹配路径：先排除 IME 组合，再校验 Control/Alt/Meta，再按物理键或逻辑键判断，最后按“精确匹配 > 符号匹配 > 回退匹配、物理键优先”选出胜出绑定。
- 🎨 **类型安全与物理键位**：提供修饰键、按键与平台感知 `Mod`（macOS 为 `Cmd`，其余为 `Ctrl`）的自动补全和编译期检查；用 `[KeyW]` 这种方括号写法声明物理键位（如 WASD 移动），用 `{ default, mac }` 这样的对象声明按平台变化的绑定。
- ⚡ **统一快捷键序列**：不再单独提供快捷键序列 hook 或管理器：一个快捷键既可以是单个组合键，也可以是组合键数组，并且数组可统一用于 `useHotkey`、`useHotkeys`、`defineAppHotkeys`、格式化函数与录制器，例如 `['G','H']` 并支持 `timeout`。
- 🛡️ **智能输入避让与浮层处理**：默认的 `ignoreInputs: 'auto'` 让携带 `Mod`、`Escape`、F 键与媒体键的快捷键在文本框中仍然生效，而单字符键、`Enter` 与方向键不会干扰用户输入；获得焦点的按钮会保留 `Enter`/`Space`，菜单会保留方向键与首字母输入（typeahead），原生 `<dialog>`、`popover` 与 ARIA 浮层会优先处理 `Escape`，使全局快捷键不会在浮层打开时于其后触发。
- 🔄 **行为作用域（scopes）**：`target` ref 决定哪个 DOM 元素必须获得焦点，`scope` 决定应用哪一部分处于激活状态；作用域跟随组件树（包括 portal），弹窗打开时可以挂起应用其余快捷键，嵌套作用域自动优先于父作用域，并可用 `exclusive` 声明。
- 📦 **应用快捷键与自定义录制**：`defineAppHotkeys` 在一个带类型定义的位置声明快捷键及其元数据（含 `hotkey: null` 的未绑定命令），`findAppHotkeyConflicts` 可在单元测试中捕获跨平台冲突；`useAppHotkeyList()` 提供实时状态供速查表使用，`useHotkeyRegistrations()` 暴露 `.trigger()` 供命令面板调用；`useHotkeyRecorder` 配合 `useCustomHotkeys()` 完成录制、冲突校验与只保存用户覆盖值。
- ♿ **无障碍与显示辅助**：`useFormatForDisplay()` 输出平台化标签（macOS 为 `⇧ ⌘ S`，其余为 `Ctrl+Shift+S`），`useFormatForAria()` 输出合法的 `aria-keyshortcuts` 值（序列或未激活快捷键返回 `undefined`），`useHotkeyHint()` 在修饰键按住且快捷键可触发时给出提示；`HotkeysProvider` 支持 `suspendCharacterKeys`，以按 WCAG 2.1.4 为语音输入用户暂停单字符快捷键。
- 🔑 **按键状态与开发工具**：`useHeldKeys()`、`useHeldKeyCodes()`、`useKeyHold()` 追踪实时按键状态，并在浏览器丢失 `keyup`（macOS 系统快捷键、切换标签页、窗口失焦）时自动校正修饰键状态；`useKeyLockState()` 追踪 Caps Lock、Num Lock、Scroll Lock；`@tanstack/hotkeys-devtools` 及各框架面板可检查活跃作用域、序列进度、冲突与按住键，并可直接触发回调。
- 🧪 **真实布局测试体系**：测试基于 132 份真实操作系统键盘布局表（51 个 Linux `xkeyboard-config` 布局、32 个 Windows CLDR 布局、49 个 macOS 经 `UCKeyTranslate` 提取的布局），生成 106,774 次按键与 26,158 个不同 `keydown` 事件，验证可达性、AltGr、录制-匹配往返、乱序释放与零意外碰撞；CI 另含 16 种真实布局下的 248 个 Playwright 浏览器测试、2,359 个单元/属性/fuzz 测试（使用 `fast-check`），以及 Linux、macOS、Windows 上 Chromium、Firefox、WebKit 的端到端测试。
- 📊 **体积与正确性权衡**：`@tanstack/hotkeys` 1.0.0 约为 11.2 kB gzip，带 React 为 12.2 kB，明显大于 `tinykeys` 这类约 1 kB 的方案；作者明确表示这是为国际化布局、浮层、作用域、序列与辅助技术换取正确性的取舍。官方 159 项跨浏览器检查中的成绩从 0.1.0（2 月发布）的 121/159、4.0 kB gzip，经由 0.9.0 的布局匹配、0.16.0 的作用域与统一序列、0.20.0 用内置小型 store 替换 `@tanstack/store` 省下 2.4 kB gzip、0.36.0 的剩余边界修复，提升到 159/159。

### [proxy.go](https://nextjs.org/docs/app/api-reference/file-conventions/proxy-go)

Next.js App Router 正在实验性支持以 `proxy.go` 编写的 Go Proxy，可在请求路由前运行 Go 代码并复用 `net/http` API；它提供 `proxy.Next`、`proxy.Rewrite`、请求头替换和基于 `Config.Matcher` 的条件匹配，但当前不推荐用于生产。

- 🧪 **实验性入口**：启用 `experimental.goRoutes` 并完成 Go 设置后，在 `app` 同级或 `src` 下创建 `proxy.go`，使用 `package proxy` 并声明 `func Proxy(w http.ResponseWriter, r *http.Request)`；需导入 `nextjs.org/go/proxy`，项目无 `go.mod` 时先执行 `go mod init example.com/app`，`next dev` 和 `next build` 会添加 `nextjs.org/go` 依赖及指向已安装 Next.js SDK 的替换。
- 🧩 **路由与响应控制**：`proxy.Next(w, options...)` 继续路由，`proxy.Rewrite(w, destination, options...)` 将请求路由到另一 URL，二者都不调用而直接返回则把写入 `w` 的响应原样发送；重定向和 Cookie 使用标准 Go API 如 `http.Redirect`、`http.SetCookie`，继续或重写后设置的 Cookie 可在处理页面或路由的 `cookies()` 中读取，传给重定向或重写的相对目标按入站请求 URL 解析。
- 🧩 **请求头替换**：向 `proxy.Next` 或 `proxy.Rewrite` 传入 `proxy.WithRequestHeaders(headers)` 可替换下游请求头；省略或传 `nil` 保持不变，传空 `http.Header{}` 移除全部。`Connection`、`Keep-Alive`、`Upgrade`、`Transfer-Encoding` 及由 `Connection` 指定的 hop-by-hop 头会被忽略；克隆 `r.Header` 会转发 `X-Forwarded-Proto`，不需要时应删除，且 Host 位于 `r.Host`，克隆时需显式设置。
- ⚙️ **匹配配置**：`Config` 只能从 `proxy.go` 读取，同级文件中的声明会被忽略；未提供 Matcher 时每个请求都运行，`proxy.Matcher` 支持 `Source` 与 `Has`/`Missing` 条件，可匹配 header、cookie、query 参数或 host，条件值必须为字面量，不支持调用或计算值。
- 🔍 **查询条件语义**：重复 query key 的每个值都会测试：`Has` 任一值匹配即命中，`Missing` 仅当所有值都满足时才算缺失，空值永不匹配；例如 `?resource=private&resource=public` 下 `Key` 为 `resource`、`Value` 为 `private` 会运行代理，无论 handler 读取首值、末值还是全部值。header/cookie 的歧义检查不覆盖 query 参数，使用适配器时由平台评估 query 条件。
- ⚠️ **歧义条件校验**：header 和 cookie 条件在自托管及适配器下均受支持；条件 header 值有歧义时返回 400，例如 JavaScript 会合并而 Go 分开读取的重复 header 字段。自托管会验证所有路径匹配的条件，即使另一 matcher 已选中代理；适配器生成的 Go 路由即使条件导致平台跳过代理也会验证条件 header。Cookie 条件还会生成 matcher，在路由继续前将重复 cookie 名送去验证并返回 400，即使原条件本会跳过代理且目标运行 JavaScript；转发给 Go 前，重复的 `Cookie` header 字段会以 `;` 合并为一个字段，直接读取 `r.Header["Cookie"]` 只得到一个元素。
- 📦 **文件与构建限制**：同目录下被 Go 选中的其他 `.go` 文件会与 `proxy.go` 一起编译，须使用相同可导入包名（如 `package proxy`），不能是 `package main`；Go 会应用构建约束和平台文件名后缀并排除 `_test.go`，不要创建保留的 `zz_next_route_*.go`。若项目根目录已有 Go 代码，应将代理放在 `src/proxy.go`，共享代码放入其导入的 package。仅支持一个代理文件，不能与 `proxy.ts`/`proxy.js` 同用；仅支持 App Router，存在 `pages` 路由或配置 `i18n` 时构建失败，自定义 `_app`、`_document`、`_error` 允许。
- 🌐 **URL 与请求限制**：`r.URL` 与 JavaScript Proxy 收到的请求 URL 一致，但以 `.rsc` 结尾的 query 值和以 `nxtP`、`nxtI` 开头的参数保持原样，segment prefetch 使用其页面 URL；移除 RSC 后缀后路径仍以 `.rsc` 结尾的请求（含 `%2Ersc` 等百分号编码）在进入 Go Proxy 前返回 404，HTTP 请求目标（含 query）任意位置出现字面 `#` 也返回 404，百分号编码的 `%23` 仍支持；query 超过 64 KiB 或参数超过 4,096 个返回 414 URI Too Long，空参数也计入。
- ⚡ **运行与部署**：支持 gzip、zlib 包装的 deflate 和 Brotli 响应压缩；依赖 Turbopack，并作为编译后的 Go 可执行文件运行。自托管使用 `next build` 与 `next start`，或 `output: 'standalone'` 配合 `node .next/standalone/server.js`；`output: 'export'` 不支持，平台部署需要支持 Go middleware 的适配器。

### [发布 · mdx-js/mdx-analyzer · GitHub](https://github.com/mdx-js/mdx-analyzer/releases)

mdx-js/mdx-analyzer 于 12 月 15 日发布 vscode-mdx 2.0.0 及配套语言工具链更新：语言服务重写并脱离 Volar，语言服务器移除 TypeScript 与类型检查支持、转向 content mapper；同时 content mapper 正式改名为 @mdx-js/content-mapper，并调整 Node.js、VS Code 与 LSP 兼容范围。此前 8 月和 9 月的补丁还包含不完整 ESM 语法恢复与 Markdown 节点类型化改进。

- 🚀 **正式发布**：发布 `vscode-mdx@2.0.0`、`@mdx-js/language-service@0.8.0`、`@mdx-js/language-server@0.7.0` 和首个 `@mdx-js/content-mapper@0.1.0`，影响 VS Code 中的 MDX 扩展及依赖这些语言工具的使用者。
- 🧩 **语言服务重写**：`@mdx-js/language-service@0.8.0` 重写了语言服务，不再集成 Volar，改为采用更经典的语言服务方式，并移除对 Node.js 20 的支持。
- 🔄 **迁移到 content mapper**：`@mdx-js/language-server@0.7.0` 完全移除 TypeScript 支持和类型检查支持，改为使用 content mapper 提供服务。
- ⚙️ **服务器更新**：`@mdx-js/language-server@0.7.0` 改用新的语言服务，并更新到 LSP 版本 3.18。
- 🛠️ **VS Code 兼容调整**：`vscode-mdx@2.0.0` 移除对 VS Code 1.145 及以下版本的支持，集成 `@mdx-js/content-mapper`，并更新 MDX 语言服务器。
- 📦 **内容映射器**：`mdx-content-mapper` 改名为 `@mdx-js/content-mapper`；其 manifest 默认将 `.mdx` 声明为扩展名。使用 TypeScript 7.1 RC 及更高版本时，`tsconfig.json` 中的 `extensions` 字段变为可选。
- 🐛 **补丁修复**：`@mdx-js/language-service@0.7.4` 在创建虚拟代码时支持从不完整的 ESM 语法中恢复；`@mdx-js/typescript-plugin@0.1.4` 和 `@mdx-js/language-server@0.6.4` 同步更新依赖。
- 📝 **语法节点类型化**：`@mdx-js/language-service@0.7.3`、`@mdx-js/language-server@0.6.3` 和 `@mdx-js/typescript-plugin@0.1.3` 将 Markdown 语法节点按 `JSX.IntrinsicElements` 进行类型化。

### [CHANGELOG.md | React Router](https://reactrouter.com/changelog)

React Router 发布日志页汇总 v7.0.0 至 v8.5.5 的版本记录，当前 latest 为 v8.5.5（2026-12-16），并保留 main 未发布分支及 v8.5.5、7.18.8、6.30.6 等版本入口。最新批次集中于路由发现与导航一致性、fetcher 行为、可选段匹配、预加载样式复用、会话和适配器修正，同时继续调整 RSC 等不稳定能力，并给出 v8 基线与升级参考。

- 🚀 **版本索引**：当前页面列出 latest 8.5.5、main (unreleased)、8.5.5、7.18.8、6.30.6 及 v4/5.x、v3.x 等版本；发布说明覆盖 v7.0.0 及以后，v6.x 指向 v6 分支，更早版本指向 GitHub Releases。
- 🐛 **v8.5.5 修复**：v8.5.5 让 lazy route discovery manifest 响应与文档路由发现行为一致，修复依赖 `fetcher.data` 的 effect 在 transition 提交前被其他更新渲染时未运行的问题，对齐路由定义可选段与 `matchPath` 的现有上限，并改进内存 session storage 对无效会话的处理。
- 🔄 **预加载 crossOrigin**：`<Links crossOrigin>` 现在也作用于客户端导航新增的 stylesheet preload/prefetch 链接和 `<Link prefetch>`，使浏览器复用样式表；单个链接描述符的 `crossOrigin` 仍优先，`<PrefetchPageLinks>` 生成的预取链接同样适用，除非显式指定 `<PrefetchPageLinks crossOrigin>`。
- 🛡️ **重定向校验**：拒绝以三个或更多斜杠开头，或前两个斜杠后带反斜杠的 redirect/navigation 目标；协议相对目标仍须严格为 `//` 加主机，显式传入 `//example.com/path` 仍可用，而 `https:///example.com/path` 这类多余斜杠的 scheme 地址会作为外部导航被拒绝。
- 📦 **会话与适配器**：`@react-router/architect` 的 `createArcTableSessionStorage` 在设置 `ttl` 后不再返回过期会话，`getSession` 将 TTL 已过项目视为缺失；`@react-router/node` 将无效文件会话 ID 替换为新会话并拒绝非字符串 ID；Express 适配器在启用 `trust proxy` 时仅将 `http` 或 `https` 的 `X-Forwarded-Proto` 用于 `request.url`。
- 🧪 **RSC 不稳定变更**：RSC manifest 响应与文档路由发现对齐；修复 `future.unstable_routePatternMatching` 不匹配以可选段开头路径的问题；`unstable_routeRSCServerRequest` 在 GET/HEAD 忽略 `rsc-action-id`，并让 `/route.data` 只匹配 `route.data` 路由；生产构建中传给服务端 ErrorBoundary 的 Error 被替换为不含堆栈的通用 `Error("Unexpected Server Error")`，但 `onError` 仍接收原始错误。
- 🔧 **响应 API**：v8.5.4 为 RSC Data 和 RSC Framework 模式新增不稳定 `unstable_responseHeaders()` 与 `unstable_responseStatus()`，可在 RSC server function、loader、action、resource route 和 middleware 调用 `next()` 前设置响应头与状态，支持不重定向地设置 cookie 或返回 4xx；不适用于中间件返回或抛出的全新 Response，也不能设置 `Content-Type`、`Location` 等由 React Router 管理的头。
- ⚡ **性能优化**：v8.4.0 将内部 data router contexts 细分为 4 类以减少无关路由组件重渲染，并在 Data Mode 的 `future.unstable_routePatternMatching` 下引入 `@remix-run/route-pattern`；合成 Chromium 基准显示 100 条路由约 19–38%、1000 条路由约 71–88% 的导航和 fetcher 完成时间改善，不含网络与 React 渲染，且使用前需调用 `unstable_preloadRoutePattern()`，可通过 `unstable_validateParams` 做参数正则校验。
- 🏢 **v8 基线**：v8.0.0 将最低版本提升至 Node 22.22.0、React 19.2.7 和 Vite 7，发布为 ESM-only，移除 `react-router-dom`、`future.v8_*` flags、`meta` 的 `data` 字段和旧预渲染流程；v8 采用年度 major 节奏，计划在 Node 22 约 2027 年 5 月 EOL 时发布 v9。

### [发布 · nkzw-tech/fate · GitHub](https://github.com/nkzw-tech/fate/releases)

fate 项目于 12 月 11 日至 16 日连续发布 v2.4.1 至 v2.9.1，围绕持久化记录筛选与过期、请求复杂度限制、原生实时连接安全、Void 集成、服务端渲染与 hydration、字段级错误边界进行增强，并修复多项数据一致性和工具链问题。

- 🚀 **连续版本发布**：12 月 11 日至 16 日连续发布 v2.4.1、v2.5.0、v2.5.1、v2.5.2、v2.6.0、v2.6.1、v2.7.0、v2.8.0、v2.9.0 和 v2.9.1，当前最新为 v2.9.1。改动覆盖 fate 客户端、服务端、Void 集成、SSR 和开发工具，影响使用 fate 与 void-fate 的开发者。
- 🧩 **持久化控制**：v2.9.0 的 `createPersistence()` 支持带类型的 `filter` 选择落盘服务器记录，并可用 `maxAge` 按客户端类型自动丢弃废弃草稿等记录；更改 filter 会清空已保存读缓存但保留客户端状态和排队 mutation。v2.8.0 支持并发恢复持久请求，完整的 cache-only 与 stale-while-revalidate 读取不再等待磁盘。
- ⚡ **请求复杂度与分页限制**：v2.9.0 在原生 HTTP 和 Void 服务端支持跨整个批次限制请求复杂度，可用 `breadth`、`complexity`、`depth` 等可选阈值，超限会在运行 resolver 前拒绝；`maxPageSize` 可限制列表请求记录数，包括 Prisma 和 Drizzle 的嵌套列表；`after`/`before` 未指定 page size 时默认请求 20 条；`live.maxConnections` 限制同时原生实时连接数。
- 🛡️ **实时订阅安全**：v2.9.0 的原生实时客户端改为从服务器获取新的 connection secret，不再把 secret 放在 URL；升级服务器后旧客户端仍被支持，但旧连接 URL 可控制该流，全部升级后可设 `live.allowLegacyConnections` 为 `false`。v2.8.0 的 `live.authorize` 在订阅或重连时鉴权，`createVoidFatePublisher()` 支持从 webhook 和后台任务发布实时更新；v2.6.1 在记录删除或 refetch 返回 FORBIDDEN/NOT_FOUND 时取消 live view 订阅。
- 🔄 **Void 实时体验**：v2.9.0 在 Void 中用 `onLiveStatus` 为所有实时视图显示单一重连指示器，并支持自定义 `EventSource` 实现以及用 `releaseHiddenAfter` 配置隐藏标签页释放实时连接；客户端 schema 和 mutation 可直接注册在 `VoidFateClient` 上并与页面 loader 共享。
- 🧩 **关联记录与加载体验**：v2.8.0 新增 `reference()` 跨 API 加载关联记录，`queryByOwner` 定义类似 `viewer.threads` 的自定义分页列表并跨每页记录批量读取；`fate.peekView(view, ref, { partial: true })` 可在其余数据加载时预览内存中已有字段；`fate.onOperation()` 可构建应用级加载指示器，共享同一请求的两个组件只触发一次监听。
- 🎨 **SSR 与 hydration**：v2.5.0 为 `void-fate` 增加服务端渲染支持，提供 `prefetch`、`FatePage` 和 `FateHydrate`，并允许在请求和 optimistic updates 待处理时 hydration；v2.6.0 增加 `prefetchPage` 和 `usePageRequest` 页面预取，要求 Void 1.15.0 或更新版本，并复用 pending 和 completed 预取避免客户端导航重复请求。期间修复嵌套 Suspense 的 SSR HTML 在 hydration 时丢失、记录缺少 `byId` roots 时 refetch 失败以及 hydration 错误报告缺少 roots、records 和 fields 等问题。
- 🎯 **字段级错误边界**：v2.7.0 新增 `errorBoundary`，在 GraphQL 和 fate 原生 HTTP 传输中处理字段错误而不让整个请求失败，可覆盖列表单项、deferred views、live updates 和 mutation results，并允许共享请求的组件独立处理字段错误；`onFieldError` 用于上报字段错误。v2.8.0 让自定义查询和列表中的原生字段错误抛出 `FateFieldError`，向 `errorBoundary` 提供公共 error code 和 message。
- 🐛 **数据一致性修复**：v2.9.1 修复删除记录后请求晚到导致列表重现、`persist: false` 字段在值已在内存时显式保存、`locallyPersisted` 在 mutation 成功保存后下一次存储读取失败时 reject，以及持久 mutation 中的不支持字段别名阻塞后续队列；v2.9.0 修复 Drizzle 在 PostgreSQL 时间戳相差不到 1 毫秒时分页跳过记录；v2.8.0 修复 hydration 在服务器已判定记录缺失后再次获取；v2.4.1 修复已保存请求重载后丢字段以及 `void-fate` 加载第二份 fate。
- ⚙️ **升级与工具链**：v2.9.0 要求 `void-fate` 使用 Void 1.17.0 或更新版本，v2.8.0 要求 Void 1.16.0 或更新版本，且需同时升级 `void` 与框架适配器；原生 HTTP 服务器在 v2.8.0 默认每个 POST 限制 1 MiB 和 250 operations，可用 `maxBodyBytes` 与 `maxOperations` 调整。v2.9.0 还修复 `fate generate` 跳过转换应用代码的 Vite 插件、`exactOptionalPropertyTypes` 下 typed sources 类型检查失败，以及 create-fate 模板评论删除权限和分页问题。

### [Codemagic Patch | 面向 React Native 的自托管 OTA 更新](https://patch.codemagic.io/?utm_source=twir&utm_medium=newsletter)

Codemagic 推出面向 React Native 与 Capacitor 应用的 Patch OTA 更新服务，支持即时发布变更与热修复，并通过原生指纹校验、staging 轨道测试、失败率自动停发、二进制差分和观测告警等机制降低发布风险；其服务端、SDK 与 CLI 开源，前 100K MAU 免费。

- 🚀 **Patch OTA 服务**：Codemagic 推出 Patch，面向 React Native 与 Capacitor 应用提供托管 OTA 更新，可从 CLI 或 CI 发布即时变更与热修复，所有套餐包含代码签名。
- 🧩 **发布与灰度**：使用 `cmpatch release-react` 选择应用、Staging/Production 部署和 rollout 百分比，示例为 5%；部署规则可规定是否允许直接发布或必须来自 CI。
- 🛡️ **原生指纹校验**：Patch 为原生二进制生成指纹；当原生模块或 `libNative.so` 变化导致与商店构建不匹配时，发布会处于 HELD 状态，避免错误 OTA。
- 🧪 **商店构建测试**：可在运行时把设备切换到 staging track，在真实商店构建（示例 7.7.0）上加载并运行 staging 更新（示例 v39），确认后再推广。
- ⚠️ **失败率自动停发**：可为发布设置失败率阈值，当 rollout 越线时自动停止发布，示例阈值为 5%。
- ⚡ **差分与安装控制**：设备下载变更的二进制差分而非完整 bundle，即使从商店构建升级也如此；`installMode` 与 `minBackgroundDuration` 控制普通和紧急更新的应用时机，示例为 `ON_NEXT_RESUME` 和 5m。
- 📊 **观测与告警**：在线 dashboard、CLI 和 Slack 提供下载、就绪、应用、失败等指标与告警；页面示例显示 v38 有 12.4M applied、0 failed，7.7.0/7.6.0/7.5.0 分别为 6.8M/3.9M/1.7M，0 crash rollbacks。
- 💡 **AI 友好 CLI**：将 agent 指向 `skill.md` 后，可通过 CLI 使用 Patch 的完整功能。
- 💻 **开源组件**：服务端、SDK 与 CLI 均开源。
- 📦 **定价与企业版**：前 100K MAU 免费，之后每增加 100K MAU 收费 $99/月；发布次数无限，存储与带宽免费，1M MAU 示例月费 $891、年费 $9,622（9 折）；Enterprise 从 1M MAU 起，提供专用服务器、SOC 2、DPA、发票、SLA 与安全评估。

### [为 TextInput 添加 iOS conversationContext 和 onInsertInputSuggestion，由 intergalacticspacehighway 提交 · Pull Request #60742 · react/react-native · GitHub](https://github.com/react/react-native/pull/60742)

React Native 合并 PR #60742，为 iOS 端 `TextInput` 新增 `conversationContext` 与 `onInsertInputSuggestion` 两个属性，使应用可以向系统提供会话上下文并接收键盘建议，从而接入 iOS 18.4 起支持的 Smart Replies 以及 iOS 27 的照片搜索建议。该改动补齐了此前因原生文本视图封装在 `TextInput` 内部而无法设置 UIKit 会话上下文的问题，并通过与 UIKit 一致的命名和回调机制方便开发者直接参考 Apple 文档。

- 🚀 **新增 iOS 属性**：React Native 合并 PR #60742，为 `TextInput` 增加 `conversationContext` 和 `onInsertInputSuggestion`，用于接入 iOS 18.4 起的键盘 Smart Replies；两个属性随同一 PR 提供，因为邮件会话上下文缺少回调就无法使用。
- 🧩 **会话上下文**：`conversationContext` 描述会话线程的参与者与近期消息，映射到 UIKit 的 `UIConversationContext`；`kind: 'message'` 用于聊天，`kind: 'mail'` 用于邮件，字段名沿用 UIKit。示例包含 `threadIdentifier`、`selfIdentifiers`、`participantNameByIdentifier` 和 `entries`。
- 💬 **建议回调**：`onInsertInputSuggestion` 在键盘向应用发送建议时触发；邮件 Smart Reply 仅通过该回调送达，载荷为 `{kind: 'smartReply', smartReply}`。iOS 27 的照片搜索建议也走此回调，载荷为 `{kind: 'photoSearch', ...}`，可携带 who/what/where/when 等值。
- ⚙️ **原生实现**：C++ 以 JSON 存储属性，iOS 视图转换为 UIKit 对象后设置到原生文本框或文本视图，输入框聚焦时会通知键盘上下文已变化。仅当设置了 `onInsertInputSuggestion` 时原生 delegate 才接收建议；iOS 18.4 之前两个属性均无效。
- 🔍 **消息与邮件差异**：在 `kind: 'message'` 场景，UIKit 将 Smart Reply 作为普通文本编辑插入并触发 `onChange`，不会调用 `onInsertInputSuggestion`，单行和多行输入均如此；在 `kind: 'mail'` 场景，UIKit 不插入文本，只把 `UISmartReplySuggestion` 交给回调，未设置回调时点击建议无效果。
- 🧪 **验证与告警**：设备测试在 iPhone 15 Pro Max、iOS 27.3 上覆盖消息、邮件和照片搜索场景；`RCTTextInputConversationContextTests` 检查 UIKit 映射、delegate 传递、多行切换和视图复用。无效 `sentDate` 的会话条目会被跳过并记录 `RCTLogWarn`，要求传入 Unix 毫秒时间戳。
- 🔧 **后续修复**：后续 PR #60779 修复了 `RCTUITextView`/`RCTUITextField` 重新设置 delegate 适配器时的指针类型不兼容编译错误，做法是在 `InputSuggestion` category 中声明协议遵循，不改变运行时行为。
- ⚠️ **API 审查标记**：由于更新了 `ReactNativeApi.d.ts`，机器人检测到公共 JS API 变更并将其标记为 `POTENTIALLY_BREAKING`，同时 PR 被加上 `Meta Review Required` 标签；最终合并时 120/122 项检查通过。

### [为 Text ref 添加 getTextLayout()（#60414），作者 markv · Pull Request #60414 · react/react-native · GitHub](https://github.com/react/react-native/pull/60414)

React Native 合并了 PR #60414，为 `<Text>` 的 ref 新增 `getTextLayout()`，同步返回与 `onTextLayout` 事件相同结构的 `{lines}`，让依赖文本行信息的布局能在同一次提交中的 layout effect 里完成，避免首帧绘制后数帧内显示未调整结果。该能力仅适用于未嵌套在其他 `<Text>` 中的文本，并已同步出现 RN 0.90.x 文档更新。

- 🚀 **新增 API**：PR #60414 已合并到 React Native 的 `main`，Changelog 标记为 `[General][Added] - Add getTextLayout() to <Text> refs`，相关文档 PR 已在 RN 0.90.x 分支合并。
- 🎯 **解决首帧延迟**：`onTextLayout` 要等到文本绘制后的首帧才到达 JS，导致依赖文本行数的输出在最初几帧未按实际布局调整；`getTextLayout()` 会同步返回 `{lines}`，可在同一提交的 layout effect 中使用。
- 🧩 **适用范围与限制**：只有传入 ref 且未嵌套在另一个 `<Text>` 内的 `<Text>` 才会获得该方法；嵌套文本不会暴露 `getTextLayout()`，方法会在 ref 接收实例前被添加到文本实例上。
- ⚙️ **底层实现**：`ParagraphShadowNode` 保留为 `onTextLayout` 测量的行数据，并通过 header-only 接口 `TextLayoutLinesProvider` 暴露；`dom::getTextLayoutLines` 读取这些行，`NativeDOM.getTextLayout` 解析 revision 并构建 `{lines}` 对象。
- ⚠️ **API 变更提示**：该 PR 更新了 `ReactNativeApi.d.ts`，自动化检查将其标记为 `POTENTIALLY_BREAKING` 的 JavaScript 公共 API 变更，并要求提供清晰的 changelog 说明。

### [默认启用基于 SwiftUI 的过滤器，由 intergalacticspacehighway 提交 · Pull Request #60499 · react/react-native · GitHub](https://github.com/react/react-native/pull/60499)

React Native 合并 PR #60499，将 `enableSwiftUIBasedFilters` 默认开启并从 canary 提升至 stable 阶段，使 iOS 16.4 及以上版本默认使用 SwiftUI 渲染 `filter` 效果；这会影响所有设置这些滤镜的 iOS 应用，因此需关注版本差异与已知限制。

- 🚀 **默认启用**：`enableSwiftUIBasedFilters` 默认值改为 true，特性阶段由 canary 移至 stable，canary 覆盖项被移除，其余文件由 `yarn featureflags` 生成；该特性自 #56721 起已在 canary 中。
- 🧩 **SwiftUI 滤镜能力**：iOS 16.4 及以上默认通过 SwiftUI 绘制 blur、grayscale、drop-shadow、saturate、contrast 和 hue-rotate；由于依赖 `safeAreaRegions`，iOS 16.4 以下不绘制这 6 种滤镜且不给出警告，而 React Native 仍支持 iOS 15.1，因此同一应用在不同系统版本上渲染结果可能不同。
- 🔄 **顺序与焦点修复**：已合并的 #60623 修复了 SwiftUI 路径的滤镜行为：滤镜按书写顺序应用、重复滤镜会再次生效，滤镜列表变化不再重建视图，处于聚焦状态的 `TextInput` 可保持焦点。
- ⚠️ **已知限制**：`brightness` 因作为 layer 绘制、`opacity` 因设置在外层视图上，不遵循书写顺序；`invert` 和 `sepia` 在 iOS 上不会被绘制。
- 🧪 **验证与性能**：测试覆盖 RNTester Filter 的 “Filter order”、重复及超过 4 个滤镜、聚焦 `TextInput` 场景；60 个带 blur 视图的性能测试中，模拟器主线程耗时增加约 3%，iPhone 15 Pro Max 上 GPU 时间处于运行间波动范围内，PR 通过 107 项检查并获 chrfalch 批准。

### [将全局对象设为 EventTarget (#60858) · rubennorte · 拉取请求 #60858 · react/react-native · GitHub](https://github.com/react/react-native/pull/60858)

React Native 合并 PR #60858，将全局对象 `window` 设为 `EventTarget` 并作为 `ReactNativeDocument` 在事件树中的父节点，使 DOM 节点派发的事件可冒泡到 `window`，同时为 TypeScript 和 Flow 暴露通用 Window 事件 API。该改动为后续 `reportError()` 与 Window 错误事件奠定基础，并配套将 `react-devtools-core` 更新至 8.0.1，以确保 DevTools 在全局对象支持事件监听时仍能识别 React Native。

- 🧩 **全局事件树**：全局对象（`window`）成为 `EventTarget`，并作为 `ReactNativeDocument` 的父节点；在 DOM 节点上派发的事件会冒泡到 `window`，该设置无条件执行。
- ⚙️ **原型兼容**：实现先尝试 `Object.setPrototypeOf(globalThis, EventTarget.prototype)` 以使用普通原型继承；Hermes 可能抛出 `TypeError: Cannot set prototype of immutable prototype object`，此时回退为在现有全局对象上安装方法并保持 `window instanceof EventTarget`，非 `TypeError` 错误仍会重新抛出。
- 📝 **类型声明**：在 TypeScript 和 Flow 中暴露通用 Window 事件 API；初始化安装 EventTarget 方法后，文档事件路径包含 Window。
- 🔮 **后续能力**：为 `reportError()` 和 Window 错误事件打基础，但这些 API 未包含在本改动中。
- 📦 **DevTools 适配**：更新并锁定 `react-devtools-core` 至 8.0.1，该版本包含 react#38716 的 React Native 环境检测修复，避免全局对象提供 `addEventListener` 时 DevTools 误走浏览器事件路径。

### [由 rubennorte 提交的 ResizeObserver 文档 · Pull Request #5356 · react/react-native-website · GitHub](https://github.com/react/react-native-website/pull/5356)

React Native 官网仓库合并了 PR #5356，为 Canary 中的全局 `ResizeObserver` 补充 API 参考文档，并明确该文档需等待 0.89 稳定版及 `react/react-native#60431` 进入稳定版本后发布。相关文档已进入主分支，但其对应 API 的可用性仍受后续稳定版本发布进度约束。

- 📚 **新增 API 文档**：为 `ResizeObserver`、`ResizeObserverEntry` 和 `ResizeObserverSize` 新增参考页面，并将这些页面加入 API 侧边栏。
- 🧩 **澄清行为细节**：第二个提交补充说明了 `ResizeObserver` 回调的触发时机，以及初始条目和零尺寸条目的处理方式。
- ⚠️ **发布限制**：PR 说明该文档面向 Canary 中的全局 `ResizeObserver`，最初要求等 0.89 稳定版发布，随后又明确需等待 `react/react-native#60431` 进入稳定版本后才能合并，并曾添加 Wait on future Release 标签。
- ✅ **合并状态**：PR #5356 包含 2 个提交，8 项检查通过，由 rubennorte 于 2026-12-10 合并至 `react:main`。

### [由 rubennorte 为 flushSync 添加文档 · Pull Request #5368 · react/react-native-website · GitHub](https://github.com/react/react-native-website/pull/5368)

react-native-website 合并了 PR #5368，为 `react-native` 的 `flushSync` 导出补充文档。该导出目前仅处于 Canary 发布级别，语义与 `react-dom` 的 `flushSync` 相同；由于它依赖尚未稳定的版本，相关文档曾需等到 0.89 稳定版发布后才合并。

- 📝 **文档合并**：PR #5368 由 rubennorte 提交，包含 1 个提交，经 Simek 批准且有 8 项检查通过后，于 2026-12-10 合并进 react:main。
- 🧩 **功能语义**：文档说明 `react-native` 会导出 `flushSync`，当前只存在于 Canary 发布级别，并且该导出与 `react-dom` 的 `flushSync` 语义相同。
- ⚠️ **发布时机**：作者在 PR 中提醒，需等到 0.89 发布为稳定版后才能合并；该 PR 曾被标记为 Wait on future Release，随后在批准前移除。

### [弃用 Touchable 组件 · zoontek · Pull Request #60424 · react/react-native · GitHub](https://github.com/react/react-native/pull/60424)

React Native 合并了 PR #60424，正式弃用 TouchableHighlight、TouchableNativeFeedback、TouchableOpacity 和 TouchableWithoutFeedback，推动核心保持精简并引导开发者迁移到 Pressable；此次仅添加 @deprecated JSDoc 标记，不触发运行时警告。

- 🚀 **正式弃用**：PR #60424 已合并，弃用四个 Touchable* 组件，作为精简核心工作的一部分；变更日志标记为 [GENERAL] [DEPRECATED]。
- 🧩 **替代方案**：Pressable 覆盖相同使用场景，并提供更灵活的样式和反馈控制；NewAppScreen 已改用 Pressable。
- 🛡️ **无运行时警告**：此次只增加 @deprecated JSDoc 标签，不产生运行时警告，避免第三方库导致应用被警告淹没。
- 🗓️ **分阶段移除**：后续会先从文档和 TypeScript 定义中移除这些组件，但代码会像 Clipboard 一样继续保留在核心中一段时间，以安全推进移除。
- 🛠️ **迁移配套**：文档将为每个 Touchable* 组件补充使用 Pressable 或 usePressability 复现效果的示例，并考虑提供 codemod 以处理大量现有用法；测试计划中编辑器会显示删除线且无 Flow 错误。

### [Pressable · React Native](https://reactnative.dev/docs/next/pressable)

这份 React Native Next 版（未发布文档，最新版本为 0.89）文档介绍了 Pressable：它是核心组件包装器，能检测任意子元素上的按压交互阶段，并通过函数式样式、命中区域扩展与 Android 涟漪等能力替代已弃用的 Touchable 系列组件，用于自定义按压反馈和交互逻辑。

- 🎯 **替代旧组件**：文档建议用 Pressable 取代已弃用的 Touchable 组件并给出等价写法：让 style 接收 pressed 来切换 opacity，实现 TouchableOpacity；切换 backgroundColor 实现 TouchableHighlight；配合 android_ripple 实现 TouchableNativeFeedback；不提供按下样式即实现 TouchableWithoutFeedback。
- 🧩 **按压状态机**：触摸触发时先调用 onPressIn；若 500 毫秒内抬起，则依次触发 onPressOut 和 onPress；按压超过 500 毫秒触发 onLongPress（可用 delayLongPress 调整），抬起时 onPressOut 仍会触发；onPressMove 在按压位置移动时调用。
- ⚙️ **ScrollView 延迟**：Pressable 位于 ScrollView 内时，会等待 130 毫秒再调用 onPressIn，以便滚动视图接管触摸，该延迟在 ScrollView 外不生效；unstable_pressDelay 可设置按下后到 onPressIn 的等待时长，设为 0 可恢复此前的默认行为。
- ⚠️ **命中与保留区域**：hitSlop 设置 HitRect，使按压可在元素外一定距离内开始；pressRetentionOffset 设置 PressRect（默认 {bottom: 30, left: 20, right: 20, top: 20}），允许手指滑出元素后仍保持激活并计为按击；触摸区域不会超出父视图边界，两个重叠视图都被命中时，兄弟视图的 Z-index 始终优先。
- 🎨 **函数式样式**：children 和 style 都可传入函数，函数会收到表示当前是否按下的 boolean 值，据此动态设置透明度、背景色等反馈，或省略样式实现无视觉反馈效果。
- 📱 **Android 涟漪**：android_ripple 启用并配置 Android 涟漪效果，RippleConfig 支持 color（普通颜色或 PlatformColor，可引用 ?attr/colorAccent 等主题属性，并随系统深浅色切换自动更新）、borderless、radius、foreground 和 alpha（0.0 到 1.0，叠加在颜色原有透明度之上）；android_disableSound 为 true 时按下不播放 Android 系统音效，默认 false。
- 🛠️ **其他属性与实现**：还提供 disabled、onHoverIn、onHoverOut 悬停回调，以及仅用于文档或快照测试的 testOnly_pressed（默认 false）等属性；组件底层基于 React Native 的 Pressability API 状态机实现。

### [react-native-executorch 1.0.0](https://swmansion.com/changelog/react-native-executorch-1-0-0/)

react-native-executorch 于 2026 年 12 月 7 日发布 1.0.0 重大版本，原生库迁移至 ExecuTorch 1.6（`v0.11.5-libs`）并重新检查全部模型，扩展 LLM、翻译、语音与计算机视觉能力；同时移除旧版 API、WebRTC 和已弃用的 `XNNPACK_FP32` 变体，部分自定义模型需重新导出，升级前需完成迁移。

- ⚙️ **底层升级**：原生库迁移至 ExecuTorch 1.6（`v0.11.5-libs`），所有模型均在该版本上重新检查。
- 📦 **模型加载**：支持通过其他方法加载模型，并支持拆分 `.ptd` 权重。
- 🧠 **LLM 扩展**：新增 LFM 3 1.7B、VL 2B 和 Audio 2B 模型。
- 🧩 **约束生成**：支持使用 JSON Schema 约束 LLM 生成。
- 🔄 **会话重置**：支持重置聊天会话。
- 🌐 **翻译任务**：新增基于 Opus-MT、EuroLLM 和 Hy-MT2 的翻译任务。
- 💬 **语音识别**：新增 Qwen3-ASR 语音转文本能力。
- 🎯 **离线转录**：离线转录支持按 VAD 间隔切分。
- 🎨 **计算机视觉**：新增 U2NetP 前景分割。
- ⚠️ **接口移除**：移除 v0.9.x API（`react-native-executorch/legacy`）和 WebRTC，并移除已弃用的 `XNNPACK_FP32` 变体。
- 🔄 **模型重导出**：为 ExecuTorch 1.4 导出的自定义模型应重新导出以适配 1.6，MLX 模型必须重新导出。
- 🐛 **缺陷修复**：包含 v0.11.1 的 Reverb TTS、Qualcomm QNN 功能与修复；自拍分割不再重复应用 sigmoid，每次 TTS 合成使用独立 stop token，Android 清除 `LOAD_FAILED` 及不支持 ABI 的构建警告。

### [从 v0.9.x 迁移 | React Native ExecuTorch](https://docs.swmansion.com/react-native-executorch/docs/fundamentals/migrating-from-v0-9)

React Native ExecuTorch v1.0.0 基于 v0.10.0 引入的架构，将 v0.9.x 的单体原生模块替换为低层 Core API 与 TypeScript 端到端 pipeline 及声明式 React hooks；新 API 不向后兼容但实现 100% 功能对等，并扩展硬件后端、确定性内存管理、worklet 线程调度与自定义模型执行能力，同时移除 legacy 入口，旧 API 用户需先迁移。

- 🚀 **正式发布**：v1.0.0 基于 v0.10.0 引入的架构，将 v0.9.x 的单体原生模块替换为低层 Core API 与 TypeScript 端到端 pipeline 及声明式 React hooks；新 API 不向后兼容，但提供 100% 功能对等并新增模型与功能。
- ⚠️ **旧入口移除**：`react-native-executorch/legacy` 从 v0.10.0 起用于继续使用 v0.9.x API，v1.0.0 已移除该入口；使用旧 API 的应用需先更新导入并迁移调用。可选用 v0.11.1 作为中间步骤，保留 legacy 并逐任务迁移，模型支持在 v0.11.1 与 v1.0.0 间变化不大。
- 📦 **依赖变化**：v1.0 将资源获取和线程内建到核心运行时：移除 `@software-mansion/react-native-executorch-bare-resource-fetcher` 和 `@software-mansion/react-native-executorch-expo-resource-fetcher`，下载管理由 `react-native-blob-util` 驱动；不再手动调用 `initExecutorch(...)`，运行时和 fetcher 按需初始化；新增 `react-native-worklets` 作为核心 peer dependency，允许同步原生操作在 JavaScript 线程外运行。
- ⚡ **硬件加速**：v0.9 主要依赖 CPU 上的 XNNPACK 且 delegate 支持有限；v1.0 集成 Core ML（iOS 的 Apple Neural Engine 与 GPU）、MLX（Apple Metal compute shaders，面向 Apple silicon 高性能 LLM）、Vulkan（Android 移动 GPU 加速）和优化后的 XNNPACK，使模型利用设备芯片，获得更快推理、减少热节流和更低电池消耗。
- 🧩 **模块化管线**：v0.9 的每个任务是紧耦合的不透明原生 C++ 模块，如 `ClassificationModule`、`OCRModule`、`LLMRunner`，预处理、推理和后处理埋在原生代码中；v1.0 的 pipeline 完全由 TypeScript 模块化构建块组成，原生层只提供 `cv`、`math`、`nlp`、`speech` 等快速算子原语，任务编排基于 Core API，可通过 IDE 的 Go to Definition 检查，并可替换、调整或重排步骤，如 normalization、自定义非极大值抑制、多模型串联，而无需修改 C++。
- 🔄 **内存管理**：v0.9 的内存分配隐式绑定原生模块句柄，模型构造中途失败或组件重挂后引用残留可能导致原生内存静默泄漏；v1.0 对原生张量和模型采用显式生命周期契约，资源提供 `.dispose()`，`createResourceScope()` 可确保预处理和推理期间分配的中间张量在执行抛错时也自动回收。
- ✅ **Worklet 多线程**：v0.9 的 worklet 执行只限于少数临时方法，如视觉模块的 `generateFromFrame`，模型加载和推理绑定在模块实现上；v1.0 中每个原生 JSI 函数和核心原语默认带有“worklet”指令，任何操作从 `loadModel()` 到推理和图像处理都可用 `wrapAsync()` 派发到后台线程，或在 UI worklet 和相机帧处理器中同步执行。
- 🧠 **任意模型执行**：v0.9 中运行自定义 `.pte` 文件的 `ExecutorchModule` 只暴露单一且僵化的 `forward` 方法，无法执行任意导出方法、检查方法签名或像原生张量那样操作输入输出；v1.0 的 `Model` 原语暴露完整原生 ExecuTorch runtime，可检查导出方法和 delegate backends，按名称执行任意方法，提供预分配输出缓冲区，并在 TypeScript 中组合任意多步模型工作流。
- 🎯 **按需二进制**：v0.9 将所有硬件后端和第三方二进制静态打包进应用，导致体积膨胀；v1.0 将原生库和硬件后端改为安装时按需下载，并可通过 `package.json` 中的 `react-native-executorch` block 选择性过滤，该优化惠及所有使用新 API 的应用。

### [发布 v1.0.0 · software-mansion/react-native-executorch · GitHub](https://github.com/software-mansion/react-native-executorch/releases/tag/v1.0.0)

Software Mansion 发布 React Native ExecuTorch v1.0.0，将原生库和模型校验迁移至 ExecuTorch 1.6，并扩展 LLM、翻译、语音与计算机视觉任务支持。该版本同时移除旧版 API、WebRTC 和已弃用的 XNNPACK_FP32 变体，自定义模型需按新版本重新导出，是带有迁移要求的 1.0 里程碑。

- 🚀 **正式发布**：React Native ExecuTorch v1.0.0 发布，原生库升级到 ExecuTorch 1.6（v0.11.5-libs），所有模型均已在 1.6 上重新校验。
- ⚙️ **模型加载**：新增通过其他方法加载模型的能力，并支持拆分 .ptd 权重文件。
- 🧠 **LLM 模型**：新增 LFM 3 支持，包括 1.7B、VL 2B 和 Audio 2B 模型。
- 🔑 **LLM 功能**：支持用 JSON Schema 约束生成内容，并支持重置聊天会话。
- 🌐 **翻译任务**：新增翻译任务，支持 Opus-MT、EuroLLM 和 Hy-MT2。
- 💬 **语音能力**：新增 Qwen3-ASR 语音转文本，并支持按 VAD 间隔切分离线转写。
- 🎨 **视觉任务**：新增 U2NetP 前景分割。
- ⚠️ **破坏性变更**：移除 v0.9.x API（react-native-executorch/legacy）、WebRTC 和已弃用的 XNNPACK_FP32 变体；为 ExecuTorch 1.4 导出的自定义模型应重新导出以适配 1.6，MLX 模型必须重新导出。
- 🐛 **修复**：包含 v0.11.1 的 Reverb TTS 与 Qualcomm QNN 功能及修复；修复自拍分割重复应用 sigmoid、每次 TTS 合成应拥有独立停止 token，以及 Android 清除 LOAD_FAILED 和不支持 ABI 的构建警告。

### [软件工厂真的可行吗？ - Jina Yoon](https://newsletter.posthog.com/p/software-factories?utm_source=twir&utm_campaign=dec16)

软件工厂通过版本控制、CI/CD 与监控等工具编排循环，让编码代理自动完成取票、构建测试、提交 PR、部署和按反馈迭代，从而缓解人类代码评审瓶颈。但 HumanLayer CEO Dex Horthy 的《Why Software Factories Fail》系列引发争议：他认为问题在模型本身，强化学习只奖励一次性代码正确性，不惩罚可维护性侵蚀，且现有基准难以衡量设计质量，因此全自动的「熄灯」软件工厂尚难大规模成立。文章指出当前流水线把「决定做什么」与「构建」割裂，代理缺少真实产品上下文，并介绍 PostHog 将生产信号、日志、用户反馈等交给代理以支持更好架构决策的探索。

- ⚙️ **工厂流水线**：人类决定构建内容并写入工单，代理拉取工单、编写并测试满足需求的 PR，再交给 CI 与评审；通过后经 CD 部署到生产，被拒则退回代理继续迭代，上线后用户行为、反馈和信号又决定下一轮构建内容。软件工厂并非严格定义，而是按代理产出代码的比例以及人类是否仔细阅读代码构成的光谱。
- 📊 **落地现状**：Ramp、Cursor 和 Uber 处于光谱中段，已公开使用自主后台代理但未明确称为软件工厂；PostHog 更进一步，代理编写约 70% 的 PR，但人类仍至少略读其中 80%。右上角的「熄灯」或「暗黑」软件工厂要求代理写全部代码、人类不读代码，需要高度 AI 采用、代理输出经同行评审或浏览器点击验证等机制验证到可合并程度，以及默认会失败的沙箱、权限和确定性检查；仅 StrongDM 等少数公司公开实践，许多开发者持怀疑态度。
- ⚠️ **规模化争议**：Dex Horthy 认为无论多少 harness 工程都无法让熄灯软件工厂可行，因为问题在模型：RL 训练中代理只被奖励一次性代码正确性，测试通过即获胜，却不会因侵蚀代码库可维护性受罚。根本原因是缺少能检测质量和可维护性的基准，新基准 SlopCodeBench 的论文指出每个软件工程设计决策都是对未来未知需求的妥协，设计好坏取决于后续要构建什么，这种标准对每个代码库都独一无二且无法预先得知。他的建议是继续阅读代码，或在规划阶段前置投入人力。
- 🔍 **缺失的上下文**：多数软件工厂强制把「决定构建什么」和「构建」干净分离：人类先完成全部规划和决策，把需求塞进工单，再交给对问题毫无先前上下文的代理。现实中的优秀产品工程并非如此，工程师需要理解技术约束和问题本身，与用户交流、衡量产品市场契合度并验证产品想法；编码代理同样需要相关产品信息，才能做出更好的架构选择。
- 💡 **生产信号驱动**：文章认为应把生产环境信号交给代理，包括产品当前使用方式、理想客户画像、用户抱怨和公司动态；生产数据对代码可维护性尤其重要，因为大多数软件变更响应实际使用情况。PostHog 中 63% 的改动行位于已存在的文件，fix 是最大提交类型，占 40%；处理线上事故或用户反馈时，工程师也更依赖日志和 traces，而非二手描述。PostHog 正以此推进「自动驾驶产品」，让代理获得与人类工程师相同的上下文，若实现这一点，熄灯工厂或许并非不可想象。

### [\[提案\] 将 display: grid-lanes 置于实验性功能开关之后，作者 ide · Pull Request #2135 · react/yoga · GitHub](https://github.com/react/yoga/pull/2135)

Yoga 合并了 PR #2135，将 CSS Grid Lanes（css-grid-3 编辑草案，早期称 masonry）以 `display: grid-lanes` 和 `YGExperimentalFeatureGridLanes` 实验特性引入，用于一个轴按 grid 轨道、另一个轴流式堆叠的布局场景。实现复用现有 grid 布局能力并新增堆叠轴放置，文档、C++ 生成测试和指令成本评估同步更新；相关 `calc()` 轨道与 `min-content` 轨道则在开放 PR #2145、#2147 中继续推进。这为 React Native 的 Yoga 探索 CSS 新布局能力打基础，但草案和实现仍有明显限制。

- 🚀 **合并实验特性**：PR #2135 已合并进 `react:main`，由 `YGDisplayGridLanes` 提供 `display: grid-lanes`，仅在开启 `YGExperimentalFeatureGridLanes` 时启用；评审意见认为草案阶段应保持实验，并可在 React Native 中通过实验开关启用。
- 🧩 **布局机制**：`GridLanesLayout.cpp` 复用 grid 的线放置、隐式轨道、`repeat(auto-fill)`、轨道尺寸、内容分布和 item 布局，并增加堆叠轴放置；自动放置 item 对其可能占用的每条轨道贡献尺寸，显式线放置 item 只对自身轨道贡献，按草案断开放置与尺寸计算的循环，测量复杂度为 O(items × tracks)；`AbsoluteLayout.cpp` 改用 `isGridContainer()`。对应标准在 Safari 26.4 和 Chrome 158（需 `--enable-blink-features=CSSGridLanesLayout`）出现。
- 🔄 **重构与回退**：首个提交把 `GridLayout.cpp` 中的 item 布局和绝对定位后代布局拆为 `layoutGridItemInArea`、`layoutGridAbsoluteDescendants`，无行为变化；未启用实验特性时节点按 flexbox 布局，但列容器不会像 `display: flex` 那样把 `align-items: baseline` 转为 `flex-start`。
- ⚠️ **已知限制**：只在位置相等时 tie-break，`fit-tolerance` 默认 `1em` 且 Yoga 无字体大小；堆叠轴对齐留待下一个 PR；忽略命名区域，`repeat(auto-fit)` 不折叠空轨道，堆叠轴百分比按 `auto`；内容定尺寸容器可超出可用空间，大负 margin 可导致后续 item 重叠；`YGNodeLayoutGetHadOverflow` 始终为 false；无 dense packing 和 baseline alignment。
- 🧪 **测试验证**：`yarn gentest -f grid/YGGridLanesTest` 在 Chrome 的 `--enable-blink-features=CSSGridLanesLayout` 下生成 C++ 测试，草案期间仅生成 C++；fixture 设 `fit-tolerance: 0` 和 `align-items: normal`。首个提交后现有测试全过，关闭实验特性时新测试除两个 flexbox 也能给出的布局外均失败；未运行 Safari，`Style`、`Node`、`LayoutResults` 大小及 flex/grid 分配不变。
- ⚡ **性能影响**：没有 capture 使用 grid lanes；按 Callgrind 方法（GCC 15.2 x86-64、Clang 21.1.8 arm64）与 main 相比，flex capture 的指令数在 GCC 下增加 0.06%–0.16%、Clang 下增加 0.10%–0.16%，grid capture 增加 0.27%–0.68%。
- 📦 **calc() 轨道**：开放 PR #2145 新增 `YGGridTrackTypeCalc`，并为列、行及 auto 轨道提供 `...Calc` 与 `...MinMaxCalc` setter，如 `YGNodeStyleSetGridTemplateColumnCalc(node, index, points, percent)`；现有 setter 无签名变化，但会把 calc 轨道视为 `auto`；轨道尺寸在容器对应轴尺寸不确定时按 `auto` 处理，确定后重算；Java/JS 绑定暂无 setter，生成测试仅 C++，`GridTrackSize` 保持 16 字节、`Node` 保持 688 字节。
- 🔍 **min-content 轨道**：开放 PR #2147 新增 `YGGridTrackTypeMinContent` 与 `YGUnitMinContent`，可单独或用于 `minmax()` 两侧；轨道尺寸按 css-grid-1 §11.5 处理单轨道、跨轨道及跨 flex 轨道的最小/最大内容贡献，并修复 `minmax(max-content, 1fr)` 列在 80px 两列网格中容纳 110px 文本时宽度由 40px 变为 110px；inline 轴 min-content contribution 复用 #2146 的 min-content walk，block 轴仍测量；Java/JS 绑定无 setter，生成测试仅 C++，对象大小不变但 auto 列 grid 每次布局多一次分配。

### [NitroUI - Uniwind](https://docs.uniwind.dev/nitro-ui)

Uniwind 为 NitroUI 推出 alpha 阶段的 `className` 与样式支持，使无 `react-native` 依赖、以原生视图渲染 React 的 NitroUI 应用可以复用 Uniwind 的主题、hooks、作用域样式和构建时样式编译。该支持要求 NitroUI 0.6.x，且每个 NitroUI minor 版本都需要匹配的 Uniwind 版本。

- 🧪 **Alpha 支持**：NitroUI 支持处于 alpha 阶段，要求 NitroUI 0.6.x（`nitro-ui-core` 和 `nitro-ui-renderer` ^0.6.0）；每个 NitroUI minor 版本都需要匹配的 Uniwind 版本。
- 🧩 **打包插件**：在 `app.json` 的 `bundler.plugins` 注册 `uniwind/nitro-ui`，插件共享 `withUniwindConfig` 的选项：必填 `cssEntryFile`、`extraThemes`、`dtsFile`、`polyfills`（如 `rem` 设为 14），路径相对应用根目录；样式在构建时编译为 NitroUI 的属性名。
- 🔧 **安装与入口**：执行 `bun add uniwind tailwindcss`，在 CSS 入口导入 `tailwindcss` 和 `uniwind`，并在根组件导入一次；组件仍从 `nitro-ui-renderer` 导入，插件将其替换为接受 `className` 的版本；首次构建生成类型文件，默认位于 CSS 入口旁的 `uniwind-types.d.ts`，会为 NitroUI 组件属性补充 `className` 并类型化主题名，若 `dtsFile` 在 `src` 外需加入 `tsconfig.json` 的 `include`。
- 📦 **组件覆盖**：`View`、`Text`、`TextInput`、`ScrollView`、`ScrollViewContent`、`Image`、`MaskedView`、`NativeMaskedView` 和 `List` 接受 `className`；显式 `layout` 与 `style` 会合并并覆盖 `className` 样式；其他组件使用 `withUniwind`，若组件接受 NitroUI 的 `layout` 和 `style`，`className` 会同时填充两者。
- 🎨 **主题与 Hooks**：支持 `light`、`dark`、自定义主题、`Uniwind.setTheme` 和 `system` 主题；提供 `useUniwind`、`useCSSVariable`、`useResolveClassNames`，以及 `ScopedTheme`、`ScopedVariables`；`useResolveClassNames` 返回 NitroUI 属性名但尚未类型化。
- 🧭 **布局与交互**：断点和方向取应用首个根视图的窗口尺寸；`pt-safe` 等安全区工具类使用最近屏幕的 insets，每个导航屏幕按自身安全区留白，且不要调用 `Uniwind.updateInsets`；含 `active:` 的 `className` 会附加手势识别器，可能接管同一视图上其他手势的触摸；`ios:` 和 `android:` 变体在构建时解析。
- ⚡ **编译视图**：插件将带静态 `className` 的 `View`、`Text` 和 `Image` 编译为普通 NitroUI 视图，渲染速度与 NitroUI 原生视图一致；主题、变量、窗口尺寸和安全区变化会更新视图而不重渲染组件；其他情况保持普通组件，可在文件添加 `// @uniwind-no-compile` 关闭编译。
- ⚠️ **变体限制**：不支持 `focus:` 和 `disabled:` 变体，因为 NitroUI 下 Uniwind 只跟踪按下状态，且 NitroUI 的 `TextInput` 不报告焦点变化；`display: none` 不会隐藏视图，NitroUI 没有 `display` 属性，Uniwind 会记录警告并保持视图可见。
- ⚠️ **样式容错**：NitroUI 缺少对应属性的样式键（如 `zIndex`、`display`、`fontVariant`）会被忽略，开发模式下每个样式键记录一次警告并给出首次使用它的类名；会导致 NitroUI 抛错的值（如无法解析的 `calc()` 或 `inherit` 颜色）会被修正或丢弃，并在开发模式记录一次警告。
- 🌐 **RTL 与图形**：不支持 RTL，布局始终从左到右，`ps-4` 等逻辑工具类按从左到右解析，`LayoutDirection` 只影响 `rtl:` 和 `ltr:` 变体而不翻转布局；Android API 31 以下丢弃盒阴影和投影；仅 `View` 绘制渐变，仅 `Image` 绘制 `drop-shadow()`，其他 `filter` 函数被丢弃。
- 🔮 **系统与设备值**：原生 UI 跟随系统配色方案，状态栏、键盘和标签栏暂不跟随主题配色；字体缩放和像素比固定为 1，hairline 宽度固定为 1，平台颜色解析为回退值。
- 🛠️ **缺少插件**：若 `uniwind/nitro-ui` 未加入 `bundler.plugins`，构建会在导入 CSS 入口时失败，错误以 `Bundling CSS is no longer supported` 开头并指出 CSS 文件；未导入 CSS 入口的应用仍可构建，但启动时抛出 `Uniwind: add 'uniwind/nitro-ui' to bundler.plugins in your app.json, NitroUI apps need the Uniwind bundler plugin`。
- 🔄 **迁移工具**：`uniwind-react-native-to-nitro-ui-migration` skill 可帮助 AI 编码代理将 React Native 应用的 Uniwind 样式迁移到 NitroUI，通过 `npx skills add uni-stack/uniwind` 与其他 Uniwind skills 一起安装；该 skill 仅覆盖类名、`withUniwind`、主题和 Uniwind 配置，应用其余部分使用 NitroUI 的 `nitro-ui-migrate-react-native`；若仍使用 Nativewind，需先迁移到 Uniwind。

### [React Native Skia 与 WebGPU 2026 现状 · wcandillon.dev](https://wcandillon.dev/survey/2026)

William Candillon 发起《State of React Native Skia & WebGPU 2026》调查，面向在 React Native 或 Web 上使用 Skia 与 WebGPU 的开发者，收集使用场景、成熟度、技术难点和故障排查经验，并借助 coding agent 从代码库起草事实性答案。调查答案保持私密，仅聚合结果会公开发布。

- 🗓️ **调查范围**：调查面向在 React Native 或 Web 上使用 Skia（React Native Skia、CanvasKit）或 WebGPU（该 API 或其上构建的库）的开发者，预计填写约 5 分钟。
- 🧩 **填写内容**：收集使用平台与技术、构建类型（UI 与动画、图表与数据可视化、图像或视频编辑、游戏与 3D、端侧 ML、创意与生成艺术等）以及项目阶段（试验、开发中、生产环境）。
- 📊 **难点评估**：要求按 1 到 5 分评估跨平台、设备或浏览器差异、性能、调试与工具、生产环境崩溃与错误、着色器编译和文档方面的摩擦程度。
- 🔍 **故障案例**：询问图形在用户设备上出问题（如崩溃、黑屏、特定 GPU 着色器失败、卡顿）时如何发现和修复，并征集最近一次实例。
- 🛠️ **智能体辅助**：可将给定提示粘贴到 Claude Code、Cursor 或其他 coding agent，由其读取项目代码库并起草库、版本和构建内容等事实答案，再返回复核链接；agent 不回答关于个人体验的问题，发送前需展示草稿。
- 🔑 **隐私与结果**：回答保持私密，仅发布聚合结果；邮箱为可选项，用于优先获取结果，且不会共享。调查还询问角色、公司或项目以及哪些做法有效。

### [DeviceRouter：云端 iOS 模拟器与 Android 模拟器](https://router.agent-device.dev/)

DeviceRouter 正以早期访问形式提供面向 AI agent 的移动云设备路由服务：用一个 API、一个 API key 和一份预付费余额，聚合五家云提供商的 iOS 模拟器与 Android 仿真器以及用户自有的 Simlock 设备池，并由 Callstack 运营。其核心变化是按设备需求在符合条件的提供商中选择最低标价且有可用槽位的资源，从而跨提供商扩展并发容量并统一查看用量与支出；服务目前仅面向企业用途，需通过候补名单等待人工审批。

- 🚀 **早期访问**：DeviceRouter 尚未全面开放；当前注册进入候补名单，由团队人工审批，且仅限企业用途。已获权限的用户可登录并按 quickstart 接入。
- 🧩 **统一接口**：面向 AI agent 提供单一 API：一个 API key 和一份预付费余额可覆盖多家提供商，agent 通过 `agent-device` CLI 驱动设备，服务由 Callstack 运营。
- 🔄 **路由机制**：请求可按设备类型或能力发起；系统在符合条件的提供商中选择每分钟标价最低且有空闲槽位的一家。某家满载或故障时，后续请求会转向其他可用提供商，也可由调用方指定提供商。
- 📊 **统一视图**：跨提供商的每次会话、分钟数和美元支出集中在一个团队仪表盘中查看，便于统一掌握整体使用情况。
- 📦 **设备目录**：目录快照包含 29 个设备配置、8 个 OS 版本，其中手机 18 个、平板 10 个、电视 1 个；设备类型和系统版本可筛选，登录后可查看实时可用性与连接耗时。
- ⚙️ **计费方式**：每个会话按提供商标价每分钟计费，无加价，从预付费余额扣除；各提供商按秒或按已开始的分钟计费，充值时的银行卡处理费在结账时单列。
- 🔑 **自有设备池**：用户可在仪表盘连接自己的 pool server，会话费用为每分钟 0 美元；路由不会自动选择该池，必须通过 `--vendor` 明确指定。
- 🔧 **Linux CI 支持**：可先在 Mac 上构建 iOS 模拟器版本，再由 Linux runner 通过 `agent-device` 驱动托管模拟器；在 CI secrets 中保存 `AGENT_DEVICE_CLOUD_API_KEY`，并在清理步骤运行 `agent-device disconnect`。
- ⚠️ **设备限制**：当前所有设备都是模拟器或仿真器，不提供物理设备；需要真实摄像头、蓝牙硬件或电池消耗测试时，应选择物理设备农场。

### [使用 Maven 代理扩展 React Native 二进制文件下载 · React Native](https://reactnative.dev/blog/2026/12/10/scaling-react-native-binary-downloads)

React Native 团队与 Sonatype 合作并在 React Foundation 支持下推出 repo.reactnative.dev 缓存代理，将预编译的 React Native 和 Hermes 二进制下载从 Maven Central 分流到自有基础设施。该代理通过自动重定向实现无感迁移，已承载大量请求与带宽；背景是 AI coding agents 推动 npm 下载和 CI 构建量快速增长，而原生调试符号与多架构包带来显著分发压力。

- 🚀 **代理上线**：推出 repo.reactnative.dev 缓存代理，用于分发 React Native 和 Hermes 的预编译二进制，并与 Sonatype 合作、获得 React Foundation 支持。
- 📈 **下载激增**：`react-native` 在 npm 的日均下载量从 2025 年 11 月的 63 万次增至 2026 年 11 月的 305 万次；文章认为增长很大程度来自 AI coding agents，其并行工作和新建云沙箱、CI runner 会增加依赖安装与构建次数。
- 🧩 **预编译分发**：预编译二进制可避免从源码编译 React Native，缩短本地和 CI 构建时间；Android 自 0.71 起采用 Maven Central 分发模型，iOS 从 0.80 的预编译依赖发展到 0.81 的预编译 React Native，并在 0.84 默认启用。
- 📦 **包体积压力**：原生调试符号和多架构二进制使开发包远大于发布包。React Native 核心 Android ARM64 发布库约 7 MB，而 React Native 0.86.3 的完整 Android 调试包约 279 MB；React Native 和 Hermes 更频繁发布也增加了需托管和分发的构件数量。
- 🔄 **无感迁移**：Maven Central 会自动把相关二进制请求重定向到 repo.reactnative.dev；现有本地和 CI 构建无需更新依赖 URL、无需新增安装步骤，也无需修改 React Native 本身。
- 📊 **实际负载**：该仓库已服务超过 240 TB 数据，每周处理超过 1200 万次请求；繁忙日单日可处理超过 200 万次请求并交付超过 40 TB 数据。

### [Expo Observe 的错误与崩溃报告功能现已正式可用](https://expo.dev/blog/observe-error-and-crash-reporting-ga)

总结失败：模型未返回符合格式的摘要。

### [图中说明：引导用户穿越权限丛林的正道 · Brains \& Beards](https://brainsandbeards.com/blog/2026-picture-in-picture/)

文章聚焦移动应用权限被拒后的引导难题：用户离开应用进入系统设置时，应用内说明无法继续可见，容易忘记下一步操作。作者提出利用 iOS 与 Android 的画中画（Picture-in-Picture，PiP）能力，在系统设置或其他应用上方持续显示视频化操作指引，并给出 React Native 实现方式及权限恢复、添加小组件等扩展场景。

- 🎯 **问题背景**：应用频繁请求追踪、定位、相机和推送权限，用户可能随手拒绝；等到需要扫码或查找附近景点时才发现权限缺失，而应用内指引在用户离开应用后不可见，短期记忆也不可靠。
- 🧩 **画中画方案**：将操作说明保持在其他应用上方显示，让用户进入系统设置时仍能边看步骤边操作，减少因来回切换应用而迷失。
- ⚠️ **平台限制**：iOS 和 Android 的 PiP 目前仅支持视频格式，因此需先把静态指引转换为短视频，例如录制约 1 秒屏幕；在 iPhone 等小屏设备上，简单静态信息仍可能足够清晰。
- 🛠️ **React Native 实现**：可通过 `react-native-video` 或 `expo-video` 嵌入视频，并设置 `ignoreSilentSwitch="ignore"`、`playInBackground`、`playWhenInactive` 和 `enterPictureInPictureOnLeave`；按钮可先调用 `enterPictureInPicture()`，再通过 `Linking.openSettings()` 打开系统设置。
- 💡 **隐藏原视频**：若只想在 PiP 模式显示视频，可把原视频样式缩为 `width: 1, height: 1`；不要使用 `display: 'none'`，否则 iOS 不会将真正隐藏的视频显示为画中画。
- 🔮 **扩展与后续**：同一思路可用于引导用户重新开启通知、恢复相机或麦克风权限，以及指导将 Google Maps 小组件添加到主屏幕；作者团队正在开发一个用于自动化录制和展示此类帮助指引的库，尚未发布。

### [React Native 2026：为什么与 Web 共享代码依然胜出 | binaryheap](https://binaryheap.com/posts/react-native-expo-share-code-web-mobile)

文章以 Homeschool Ace 为例，说明为何仍选择 React Native 和 Expo：团队把与 UI 无关的业务规则集中到一个不依赖 DOM 或 React Native 的 TypeScript 包，由 Web 与移动端共用，后端负责权威状态，共享层输出状态、文案和规则，各端只处理展示。这样能避免 Web 与手机端对同一概念给出不同答案，并借助 EAS 构建、OTA 更新和推送通知降低成本；代价是需要维护 monorepo、保持核心包纯净，并接受 OTA 不覆盖原生代码等限制。

- 🎯 **选型立场**：作者不以性能或原生体验为唯一标准，而是优先考虑与既有 TypeScript Web 应用共享代码。相比全原生、Flutter、Kotlin Multiplatform 和 PWA，React Native 在保留原生 UI 的同时复用同一语言；PWA 则难以满足推送、后台行为和主屏幕应用体验。
- 🧩 **核心机制**：共享的是决定界面说什么和做什么的逻辑，不是组件。`core` 是 monorepo 中的纯 TypeScript 包，不含 DOM、React Native 或 UI 库依赖，接收普通值并返回普通值；后端决定权威状态，Web 和 Expo 应用各自负责呈现。
- 🔄 **状态与展示**：作业状态包括 `unscheduled`、`scheduled`、`overdue`、`submitted`、`graded` 等，`resolveStatus` 集中判断状态转换，`describeItem` 返回是否需评分、是否逾期及徽章标签与 tone；不返回颜色或 CSS，Web 用 Tailwind、移动端用 style tokens 映射。评分计算、日期处理和课程进度规则也放在共享包，避免时区等场景下两端答案不一致。
- 📦 **Expo 发布**：EAS Build 在云端生成 iOS 和 Android 二进制，可从 CI 触发；EAS Update 对仅涉及 JavaScript 和资源的改动提供 OTA 更新，已安装应用无需应用商店审核即可获取。使用 Expo 的 fingerprint runtime version 策略，只向原生层匹配的构建发送更新；涉及原生模块或 SDK 升级仍需新构建和商店发布，且更新须符合商店政策。
- 📱 **推送通知**：`expo-notifications` 处理权限请求、设备 push token、通知到达和点击行为，Expo 推送服务经 Apple 和 Google 服务投递。Go 后端不与应用共享 TypeScript，而是共享通知类型契约，应用按类型跳转页面；库采用懒加载，避免原生桥未就绪时初始化崩溃。远程推送需真机，Android 远程推送需开发构建而非 Expo Go；建议载荷保持小，打开应用后再拉取最新数据。
- 🧪 **测试分层**：纯 `core` 包的单元测试无需设备、浏览器或数据库，毫秒级运行，且一次验证同时覆盖 Web 和手机端；各应用另有组件测试。顶层端到端旅程由 Playwright 覆盖 Web、Maestro 驱动 iOS 模拟器和 Android 模拟器，作为请求 EAS 发布构建前的发布门禁，慢而少跑。
- 🧠 **AI 协作**：小型纯包和快速测试适合让编码代理修改规则：任务窄、改动集中、代理可运行同一套测试，审核范围明确。若同一规则散落在两个应用，代理需找到并同步两处，审核成本更高；作者仍会检查代理编写的测试期望值，因为代码与测试可能同时出错。
- ⚠️ **成本与限制**：共享包不能假设浏览器或手机环境，不能使用 `window`、`localStorage` 或平台导入，存储、导航和通知留在各应用；monorepo 会增加依赖版本、构建工具和 CI 复杂度。React Native 偶有需深入原生代码的场景，但 New Architecture 在 0.76 成为默认、0.82 起始终启用，Expo 也成为推荐起步方式。
- 🧭 **适用边界**：若产品是没有 Web 对应端的重图形移动应用、依赖深层平台 API，或团队擅长 Swift/Kotlin 且没有可共享的 Web 应用，作者会选择其他方案；对有 Web 与手机两端且需要规则一致的产品，仍选择 React Native。

### [提升应用品质：Google Play 全新自适应质量标准 | Android Developers' Blog](https://developer.android.com/blog/posts/google-play-adaptive-quality-standards)

Google Play 宣布自 2027 年 4 月起对应用实施新的自适应质量要求，将折叠屏 Tier 3 作为强制基线，并要求提交折叠屏截图；同时计划在 2027 年 8 月要求新应用和更新目标 API 37（Android 17），移除大屏方向与可调整大小限制的开发者豁免，以推动应用适配手机、折叠屏、平板、Googlebook 和 Android XR 等多元形态。

- 🚀 **正式要求**：Google Play 新自适应应用质量要求于 2027 年 4 月生效，应用至少达到折叠屏 Tier 3；未达标应用不能发布或更新，且商店可见性可能降低；已存在且未更新的应用仍可下载。
- 🧩 **Tier 3 基线**：Tier 3 自适应就绪要求内容填满可用显示区、不使用 letterboxing 或兼容模式；在旋转、折叠或展开、调整大小时保留滚动位置、文本输入、媒体播放等状态，并支持多窗口。
- 📈 **更高层级**：Tier 2 侧重响应式多窗格布局、避免 UI 元素被拉伸，以及外接键盘、鼠标、触控板和手写笔的基础支持；Tier 1 涉及桌面和书本姿态、相机连续性、交互式画中画和多实例。质量框架将逐步扩展到折叠屏、平板、Googlebook 和 Android XR。
- 🎯 **商店激励**：达到 Tier 2 和 Tier 1 的应用可申请 Google Play 徽章、编辑推荐和增强商品展示；文章称当前 Android 生态已有超过 5.8 亿台大屏设备。
- 📱 **截图要求**：即日起可在 Play Console 上传折叠屏截图；2027 年 4 月起，新应用和更新须额外提供 3 张折叠屏截图，加标准 2 张手机截图。要求覆盖 1:1 内屏，以及 4:3 内屏和 10:16 折叠外屏等形态；标准手机可选 16:9 横屏截图。
- 🗓️ **关键时间表**：2026 年 11 月已开放折叠屏截图上传，截图将在随后几周出现在 Play 商店；2027 年 4 月实施截图与 Tier 3 基线要求；2027 年 8 月新应用和更新须目标 API 37（Android 17）。
- ⚙️ **API 与限制**：从 2027 年 8 月起，新应用和更新必须目标 API 37（Android 17），并取消开发者针对大屏方向与可调整大小限制的豁免，确保应用适配任意屏幕。
- 🛠️ **准备工具**：建议使用 Jetpack Compose 构建自适应布局，借助 Android Studio 或 Android CLI 的 adaptive skill 与 AI agent 优化；可通过实体设备、Android Device Streaming 或 Android Emulator 测试 1:1 和 4:3 折叠屏，并在 Play Console 的 Grow > Store presence > Store listings 上传截图。

### [Maestro MCP Server | Maestro 文档](https://docs.maestro.dev/get-started/maestro-mcp?utm_source=this-week-in-react)

Maestro 实现 Model Context Protocol（MCP），并将 Maestro MCP Server 随 Maestro CLI 提供，让 Claude Code、Claude Desktop、Cursor、Codex、GitHub Copilot、Gemini、Windsurf 和 JetBrains AI Assistant 等编码代理通过 stdio 直接编写、运行和调试移动与 Web UI 测试；它同时暴露本地设备、Maestro Cloud 和实时 Viewer 能力，使代理可在自身工作流内检查界面、生成可重复的端到端测试并提交云端执行。

- 🚀 **代理集成**：Maestro 实现 MCP，Maestro MCP Server 内置于 Maestro CLI，通过 stdio 向编码代理暴露 Maestro 的编写、设备和 Cloud 能力；支持 Claude Code、Claude Desktop、Cursor、Codex CLI/Desktop、GitHub Copilot CLI、Gemini CLI、Windsurf、JetBrains AI Assistant 等编码代理。
- 📦 **安装与配置**：前提是安装 Maestro CLI 并选择支持 MCP 的编码代理；通用 stdio 配置使用命令 `maestro`、参数 `mcp`，若 `maestro` 不在 PATH 则改用完整可执行文件路径，PATH 或 JAVA_HOME 问题可显式指定。Claude Code CLI 支持 `--scope user`、`--scope project` 等作用域；Codex Desktop 与 Codex CLI 共享 `~/.codex/config.toml`；Copilot CLI 可用 `/mcp add` 或写入 `~/.copilot/mcp-config.json`；Cursor 使用 `~/.cursor/mcp.json` 或项目级 `.cursor/mcp.json`；Gemini 使用 `~/.gemini/settings.json`。
- ⚠️ **Claude Desktop 限制**：Claude Desktop 从最小 shell 启动，配置本地 Maestro MCP 时需显式设置 `JAVA_HOME` 并使用 `maestro` 二进制完整路径；其 Connectors UI 仅支持使用 OAuth 的远程 MCP server，像 Maestro 这样的本地 stdio server 必须直接编辑 `claude_desktop_config.json`，该文件位于 macOS 的 `~/Library/Application Support/Claude/claude_desktop_config.json` 或 Windows 的 `%APPDATA%\Claude\claude_desktop_config.json`。
- 🧩 **设备与屏幕工具**：`list_devices` 列出可自动化的本地 Android emulators、iOS simulators 和用于 Web 的 Chromium；`inspect_screen` 返回当前屏幕视图层次的 compact JSON，应在定位元素前调用并在 UI 变化后重新调用；`take_screenshot` 用于截图，在视觉信息有助于区分元素时使用。
- ⚙️ **流程执行**：`run` 执行 Maestro flows，参数必须且只能选择 `{ yaml }`、`{ files }` 或 `{ dir, include_tags, exclude_tags }` 之一；内联 YAML 更适合探索，特定 `.yaml` 文件可指定，目录可按标签过滤，调用时会校验语法。`cheat_sheet` 返回常见命令、flow 语法和最佳实践，代理在编写不熟悉命令前应调用。
- 🛠️ **Cloud 工具**：`list_cloud_devices` 列出 Maestro Cloud 可用的 `{ device_model, device_os }` 组合，OS 版本需原样传递，如 `iOS-17-5`、`android-34`，调用 `run_on_cloud` 前先用它查询；`run_on_cloud` 提交 flow 或 flow 文件夹，可选 `priority` 为 `low`、`normal` 或 `high`，立即返回 `upload_id`、`project_id` 和 dashboard URL；`get_cloud_run_status` 每 60 秒轮询，直到 `SUCCESS`、`ERROR`、`CANCELED` 或 `WARNING`。这三个工具需要 Maestro Cloud 认证，推荐 `maestro login`，非交互环境可设 `MAESTRO_CLOUD_API_KEY`。
- 🎨 **实时 Viewer**：Maestro MCP 内置 Maestro Viewer，将 iOS simulator、Android emulator 或物理设备嵌入编码代理或浏览器，实时显示 Maestro MCP 执行的命令并支持完整交互，便于在代理应用内迭代端到端流程；通过 `open_maestro_viewer` 返回运行中的 Viewer URL，也可让代理 open the maestro viewer。
- 🔄 **更新与重载**：Maestro MCP 捆绑在 Maestro CLI 中，升级 CLI 即升级 MCP server；升级后编码代理需重载 MCP 连接，Claude Code CLI 可在 `/mcp` 选择 `maestro` 后 `Reconnect`，Claude Desktop、Codex CLI/Desktop、Copilot CLI、Gemini CLI 等需重启，Cursor 可在 Tools & MCPs 中关闭再开启 Maestro 或重启，Cursor CLI 需重启 `cursor-agent` 且无会话内重载命令。
- 🌐 **MCP 机制**：Model Context Protocol 是连接 LLM 与外部数据源、工具和服务的开放标准，采用 client-server 架构：MCP Server 通过标准接口暴露资源和工具，MCP Client 消费这些能力，传输层可使用基于 stdio 的 JSON-RPC 2.0、HTTP with Server-Sent Events（SSE）或 WebSocket；Maestro MCP server 通过 stdio 暴露其能力。
- ✅ **使用流程**：完成安装后重启编码代理，代理可对照运行中的移动 emulator 或 simulator 检查自身工作；准备就绪后可生成可重复的端到端测试，以防后续功能回归。

### [发布 0.22.0 · react/react-native-web · GitHub](https://github.com/react/react-native-web/releases/tag/0.22.0)

react-native-web 发布 0.22.0，这是该项目加入 React Foundation 后的首个版本，仓库和文档站点均已迁移。此次版本将代码库整体重写为 TypeScript，转为 ESM-only 并要求 React 19，同时补齐与 React Native 的 API 差距、移除旧组件和接口，并带来明显的性能与包体积改进。

- 🚀 **正式发布**：react-native-web 0.22.0 是加入 React Foundation 后的首个版本，仓库迁至 https://github.com/react/react-native-web，文档迁至 https://reactnativeweb.dev。
- 🛠️ **工程重写**：整个代码库改用 TypeScript 重写；仓库工具链改为 pnpm workspaces、Vitest、Oxlint、Oxfmt 和 tsdown，分别替代 npm、Jest、ESLint、Prettier 与 Babel；同时移除 React Native 已废弃的组件和 API，并补充 PlatformColor、useAnimatedValue、useAppState 等缺失能力。
- ⚠️ **运行要求**：支持的浏览器调整为 Chrome/Edge 96+、Firefox 94+、Safari/iOS Safari 15.1+，厂商前缀仅保留仍需要的 -webkit-；必须使用 React 19，React 18 不再支持；包仅提供 ESM，不再有 CommonJS 构建，Jest 需配置 transformIgnorePatterns 以转换该包。
- 📦 **导入变化**：包新增 exports 映射，可导入 react-native-web、react-native-web/asset-registry、react-native-web/types 及 react-native-web/dist/*；react-native-web/src/*、react-native-web/dist/cjs/* 等深层导入不再可用，babel-plugin-react-native-web 的 commonjs 选项已移除。
- 🔄 **样式与布局**：数组样式值不再输出为回退声明，需用 StyleSheet.firstThatWorks 替代；Text 默认增加 flexShrink: 0、minWidth: 0 和 minHeight: 0；onLayout 不再发送 left/top，改用 x/y；onLayout、measure 和 measureLayout 不再从 x/y 中减去父级滚动偏移。
- 💬 **交互行为**：aria-disabled 和 accessibilityState.disabled 不再设置原生 disabled 属性，应使用 Pressable 或 Touchable* 的 disabled；TextInput 的 keydown 事件会冒泡且默认不再设置 autocomplete=on；ScrollView 的 refreshControl 不再包裹滚动视图；SectionList 的 scrollToLocation 定位到 itemIndex 对应项；水合期间 useColorScheme 返回 light，useWindowDimensions 返回 0 尺寸，之后更新。
- 🔧 **移除 API**：移除 Touchable mixin（使用 react-native-svg 需升级至 15.16.0+）、CheckBox、Picker、ProgressBar、StyleSheet.absoluteFillObject、InteractionManager、YellowBox、AccessibilityInfo.removeEventListener、Linking.removeEventListener、AccessibilityInfo.fetch、React Native 没有的 accessibility* 属性、TextInput 的 blurOnSubmit 与 autoCompleteType、Switch 旧颜色属性，以及 borderStartStyle/borderEndStyle。
- 🧩 **新增样式与动画 API**：新增 StyleSheet.firstThatWorks 处理 CSS 回退值，var() 会与下一个值合并，如 firstThatWorks('var(--accent)', 'red') 得到 var(--accent, red)，但内联样式和 StyleSheet.flatten 只保留首值；新增 PlatformColor、useAnimatedValue、useAnimatedValueXY、useAnimatedColor、Appearance.setColorScheme、useAppState、Image.resolveAssetSource；Image.getSize 无回调时返回 Promise；filter、background* 与 transitionProperty 支持数组；Pressable、Button 和 Touchable* 支持 type，所有元素支持 title。
- ♿ **无障碍与文本**：AccessibilityInfo 新增基于媒体查询的 isHighTextContrastEnabled 和 isReduceTransparencyEnabled 及变更事件，setAccessibilityFocus 可聚焦节点，并提供 isShowBordersEnabled、useVerticalBarEdgeIOS、StatusBar.getVerticalBarEdgeIOS 的兼容空实现；accessibilityHint、accessibilityState、accessibilityValue 映射到 aria-*，aria-description 会透传；Text 新增 onTextLayout 和 ellipsizeMode="clip"；TextInput 新增 submitBehavior、textAlign，autoComplete 接受 React Native 值并映射为 HTML token。
- 📚 **TypeScript 类型**：类型定义随包发布，需卸载 @types/react-native-web，并安装 react-native 0.88 或更高版本；在 tsconfig.json 的 compilerOptions.types 中加入 react-native-web/types，或在 .d.ts 文件中引用该类型；从 react-native 导入时，unstable_createElement、useLocaleContext、StyleSheet.firstThatWorks 等 Web 专用 API 可能被标为 undefined，从 react-native-web 导入可获得完整类型；Flow 类型不再随包发布。
- 🐛 **交互修复**：Modal 显示后立即启用焦点陷阱和 Escape 关闭，且 Escape 只关闭最上层 Modal，内容挂载获焦后焦点返回触发元素；修复 Pressable 在 iOS Firefox 多点触控报错、role="link" 时 Enter 触发 onPress、checkbox/radio/switch/tab 角色下 Space 触发 onPress、嵌套 Pressable 悬停异常；TextInput 的 multiline 默认 1 行；Animated.loop 不再阻塞 FlatList 的 onEndReached；VirtualizedList 不再阻塞另一轴滚轮；ScrollView 卸载后不再调用 onScroll；keyboardShouldPersistTaps="never" 时输入框失焦。
- 🐛 **渲染修复**：Image 已加载图片首屏即显示，支持 src 属性，onLoad 事件包含 nativeEvent.source，filter 样式不再重复应用；StyleSheet 编译样式对象保留全部键并支持 RTL，内联 style.pointerEvents 支持 box-none 和 box-only，样式表元素以 @layer 等规则开头时水合不再崩溃；Dimensions 的 change 监听器每次变更返回新对象，便于 setState 触发重渲染。
- ⚡ **性能提升**：500 行列表基准中，冷挂载从 145.9 ms 降至 122.8 ms（-16%），热挂载从 93.8 ms 降至 74.3 ms（-21%），更新 1 行从 66.2 ms 降至 47.4 ms（-28%），过滤 1000 行从 68.9 ms 降至 55.9 ms（-19%），清除过滤从 99.6 ms 降至 81.4 ms（-18%），卸载 500 行从 18.5 ms 降至 16.7 ms（-10%）；Vite 8 压缩 ESM 包体积在全部导出、基准应用以及 View+Text+StyleSheet 场景下分别减少约 15%–18%、14%–18% 和 12%–18%。

### [One 是最快的跨平台框架。| One 可将 React DOM 和 CSS 转换为适用于 iOS、macOS、Android、Linux 和 Web 的完全原生应用，具备全部原生 API、Bun 提前编译以及调优的 C++ 核心。](https://onestack.dev/)

One 是面向跨平台应用开发的框架，目标是用同一套标准 HTML、CSS 和 React 代码构建 iOS、macOS、Android、Linux 与 Web 五个平台的原生应用。它结合 Bun 提前编译、共享 C++ 布局与 CSS 引擎、真实 OS 视图和原生 API，并提供一体化二进制工具链、按路由渲染模式、Agent 辅助工具、签名 OTA 更新及 One.UI 原生控件，同时强调性能表现与从 React Native 渐进迁移的能力。

- 🧩 **核心架构**：通过 Bun AOT 将标准 HTML、CSS 和 React 编译为机器码，由共享的 C++ 布局与 CSS 引擎驱动真实 OS 视图；iOS 和 macOS 使用 UIKit/AppKit，Android 使用 Material 3，Linux 使用 GTK 4，Web 使用 DOM 与 CSS。
- 📦 **一体化工具链**：单个二进制集成编译器、打包器、路由、类型检查、测试和 MCP；提供 `one mcp`、`one check`、`one verify`，并将文档内置在二进制中，供编码代理使用而无需读取 One 源码。
- ⚙️ **渲染与执行模式**：`'use background'` 可在 worker 线程运行异步函数，`'use dom'` 可渲染 Web 内容并支持服务端驱动 UI；路由通过 `+ssg`、`+ssr`、`+spa`、`+api` 后缀选择静态、流式、客户端或接口模式，可部署到 Cloudflare Workers、Vercel、Node、Bun 或静态托管。
- 🛡️ **签名 OTA 更新**：可向已安装应用推送带签名的 JavaScript、CSS 和资源更新，并支持崩溃自动回滚；原生代码仍随应用商店构建发布。
- 🎨 **原生 UI 与系统能力**：One.UI 提供 45+ 自适应控件、Widgets 和 Live Activities，并可调用 60+ `One.*` 系统服务；需要时可直接调用带类型的 Swift、Objective-C 或 Kotlin，原文称覆盖 310 个带类型的 Apple SDK 模块及 Android 原生 SDK。
- 🔄 **React Native 渐进迁移**：现有 React Native 应用可直接运行在 One 上，并按屏幕逐步迁移为 HTML、CSS 和 One.UI；原文给出了 `View/Text` 到 `div/h2` 的迁移示例。
- 📊 **性能数据**：在物理 120 Hz iPad Pro 上，重列表冷启动 One 为 390 ms，Exact 517 ms、UIKit 563 ms、RN 1,682 ms；MotionMark 为 Safari WKWebView 的 211%，并通过 203/224 个 CSS WPT 用例，Chrome 为 200/224；Node 24 Web 生产构建 0.70 s，快于 TanStack 1.14 s、Exact 2.44 s 和 Next.js 16.5 2.77 s。
- 🌐 **Web 能力与图形扩展**：保留 Grid、Flex、Tailwind、`light-dark()`、键盘 inset 和视图过渡等 HTML/CSS 能力；还支持将 WGSL 着色器叠加到原生视图，以及基于 Skia、Three.js 和 WebGPU 的 TypeScript 游戏循环，最高可达 240 fps，并可打包为自包含 Stage bundle。

### [GitHub - gronxb/bake-native：跨平台原生 UI 框架，可在 JS 启动前渲染首帧——采用 React 或 Octane + CSS，支持 iOS、Android、macOS、Windows 和 Web。· GitHub](https://github.com/gronxb/bake-native)

BakeNative 是一个跨平台原生 UI 框架，支持用 React 或 Octane 搭配 CSS 编写界面，覆盖 iOS、Android、macOS、Windows 和 Web，核心卖点是能在 JavaScript 引擎启动前渲染首帧。它在构建期生成确定性的首屏 `frame.baked`，当运行时实时视图树与之匹配时直接复用屏幕上已渲染的视图，从而缩短冷启动时间；运行时与框架无关，React 和 Octane 适配器写入同一套 Rust 核心，Web 端使用 DOM，原生端使用各平台图形与控件。

- 🚀 **框架发布**：BakeNative 定位为跨平台原生 UI 框架，使用 React 或 Octane 加 CSS 开发，可同时面向 iOS、Android、macOS、Windows 与 Web；既可作为独立应用，也可将单个屏幕嵌入已有应用。
- ⚡ **构建期首屏**：BakeNative 能在 Hermes 启动前绘制确定性的首屏，构建产物中称为 `frame.baked`；当实时视图树与烘焙结果匹配时，复用已在屏幕上的视图。官方在真实 iPhone 12（iOS 26.6.1，Release）上以含 10 MiB、12,580 件商品目录和启动搜索索引的重负载场景测得的 6 次中位数为：新建应用冷启动 302 ms，对比 Nitro UI 776.5 ms、Expo 1,045 ms；存量应用冷启动（未预热）为 300 ms，对比 Nitro UI 817 ms、Expo 1,035 ms。
- 🧩 **核心架构**：运行时框架无关，React 与 Octane 适配器写入同一 Rust 核心；浏览器构建使用 DOM，原生宿主使用平台自身的图形与控件渲染。
- 🧭 **平台支持范围**：Web 使用浏览器 DOM 与 Vite；iOS 16+ 使用 Signal UIKit，可选用预构建运行时或源码构建；Android 10+ 使用 Signal Android Views 与 RecyclerView，可选用 Maven 运行时 AAR 或源码构建；macOS 14+ 使用 Rust GPUI（Metal）；Windows 10 和 11 x64 使用 Rust GPUI（DirectX 11）。桌面端提供预构建宿主 `@bake-native/toolchain-darwin-arm64` 和 `@bake-native/toolchain-win32-x64`，也可用 Cargo 构建自定义 Rust 模块和视图。
- 🛠️ **开发与运行流程**：需要 Node.js 22.22.2 或更高版本，工具链包含 `hermesc` 和 `bake-css-lint`。通过 `pnpm create bake-app` 创建项目，选择 React 或 Octane 及 `blank`、`tabs`、`shadcn` 起始模板，并保留全部五个平台；随后执行 `pnpm install`、`pnpm bake check`、`pnpm bake build`，产物输出到 `dist/`；可用 `pnpm bake run ios`、`android`、`mac`、`windows`、`web` 启动对应目标，`--device` 指定已连接手机。
- 🔍 **构建期校验**：原生构建遇到不支持的特性时会直接报错并给出源码位置；在工具和 CI 中可使用 `bake build --json` 获取机器可读的诊断信息。
- 🏢 **存量应用集成**：可将 BakeNative 屏幕嵌入现有应用，Apple 宿主通过 Swift Package Manager 集成，也可导出 XCFramework 或 AAR 供已有原生工程使用。
- 📚 **示例与迁移**：官方示例 Norrow 是一个含 3,000 件商品、打包图片和烘焙首屏的商店应用，并提供冷启动压力演示与真机、桌面端基准测试结果；`shadcn` 示例演示在 Web 与原生目标间共享 Tailwind 和 shadcn UI；另有 React Native 迁移文档说明迁移现有屏幕时哪些内容可以保留。项目采用 Apache-2.0 许可证。

### [GitHub - expo/ibex：无 JIT 的 TypeScript 虚拟机，Rust 与 TypeScript 直接共享数据。快速。小巧。CapSec。 · GitHub](https://github.com/expo/ibex)

Ibex 是一个默认无 JIT 的 TypeScript 虚拟机，核心目标是让 Rust 与 TypeScript 直接共享数据，并兼顾快速迭代与高性能，同时把能力安全、确定性执行和面向编码代理的调试控制内置到运行时中。它提供从解释执行到原生编译的多级路径，热路径可按需下沉到 Rust，因此适合构建计算密集且需要与 Rust 深度协作的嵌入式或代理型应用。

- 🧩 **编译阶梯**：Ibex 支持多种执行层级：解释器可直接运行 TS/JS 或编译为紧凑的 `.ibc` 字节码，启动快并支持动态更新；`--aot` 可把普通 JS/TS 或其热路径编译为同一 VM、同一 GC 下的原生机器码；Ibex TypeScript 的 `.ibx.ts` 是严格且静态验证的 TS 子集，直接编译为无 VM、无 GC 的原生代码，平均性能约为惯用 C 和 Rust 的 10%–20% 差距；最苛刻部分可继续使用 Rust。
- 🛡️ **能力安全**：Ibex 在核心中内置按模块或包授予能力的安全模型。即使第三方包如 `left-pad` 被攻陷，只要调用方未授予环境变量读取或网络请求等能力，它也无法读取敏感信息并外传；代理可以辅助生成这些授权。
- 🧠 **代理友好控制**：面向编码代理，Ibex 提供一次性结构化 JSON 输出、精确的 `.ts` 堆栈、可固定时钟与 RNG 的确定性重放、堆检查点与回滚、基于确定性 `fuel` 而非墙钟超时的执行限制，以及对内存上限的硬性控制。
- ⚡ **实验性 JIT**：Linux x86-64 上提供可选 JIT：需以 `jit` feature 构建运行时并按进程启用，编译器和 `.ibc` 文件不变，生成的机器码不在形式化验证边界内。可通过 `cargo build --release -p ibex-cli --features jit` 构建，并用 `--jit` 启用，`--jit-stats` 可输出原生代码统计。
- 📊 **基准测试口径**：真实应用基准比较 Node（V8）、Bun（JSC）以及两者中更快的引擎，分别统计执行胜负与平局，并单独报告进程时间；Ibex 加载预编译字节码，因此计时不包含生成字节码的成本，`bench/run.mjs` 支持 `--warmup 20` 进行更长运行对比。

### [GitHub - Garume/simpane：Ghostty 窗格中的 iOS 模拟器：实时触控，静止时进入空闲 · GitHub](https://github.com/Garume/simpane)

simpane 是 Garume 开源的 macOS 命令行工具，把已启动的 iOS Simulator 或 Android Emulator 嵌入 Ghostty 终端窗格，支持鼠标、触控板和键盘直接操作，面向 React Native 等开发场景；它直读模拟器帧缓冲并在画面静止时停止发送帧，空闲开销极低，约占用 20 MB 内存。

- 🎯 **产品定位**：它把已启动的 iOS 模拟器或 Android 虚拟设备显示在 Ghostty 窗格内，无需 Simulator.app 或模拟器窗口，让应用贴近编辑器和 agent；项目采用 MIT 许可，约 20 MB 内存。
- 🧩 **iOS 渲染与输入**：通过私有 SimulatorKit 的 screen changed 回调和 IOSurface 原地读取帧缓冲，用 Accelerate 缩放转换后经共享内存交给 Ghostty 的 kitty 图形协议；鼠标 SGR 像素事件转为触摸，经 Indigo HID 注入模拟器。
- ⚡ **帧流控与低开销**：仅在屏幕变化时发送画面，空闲模拟器几乎无开销；同一时间最多一帧在途，由 Ghostty 回复释放下一帧；帧会按窗格真实像素尺寸缩放，鼠标事件即时转为触摸，滚动轮步进转为连续拖动，手指停止时还会多次报告静止以避免 iOS 过度惯性滑动。
- 🔄 **Android 接入**：通过每个运行中模拟器写出的发现文件连接其 gRPC 端点，屏幕作为帧流到达并按绘制尺寸缩放，触摸和按键走单条有序输入流；自带 HTTP/2、HPACK 和 protobuf 实现，无外部依赖，其余外观、demo mode、权限和日志使用 adb。
- 📦 **安装与要求**：可用 `brew install garume/tap/simpane` 安装并用 `simpane doctor` 检查环境；要求 Apple silicon 上的 macOS 15.6+（Xcode 26；Xcode 27 需 macOS 26.6）、Xcode 26 或 27、Ghostty 1.3+，Android 需 SDK emulator 与 platform-tools，仅支持 Android Emulator，不支持实体设备。
- 💻 **命令与设备生命周期**：`simpane` 查看唯一或上次设备，`simpane view "iPhone 17"` 按名称或 UDID 打开模拟器，`simpane view android:Pixel_8_API_35` 按 AVD 名打开，`--split right|left|down|up` 新建 Ghostty 分屏，`simpane list` 列出设备，`simpane record --duration 30 --output demo.mp4` 录制 mp4、mov 或 gif；simpane 不创建设备，对未开机设备按回车启动，设备关闭后保留变暗的最后一帧并可再次按回车重启，其他地方启动的设备会自动恢复显示。
- 🎨 **查看器交互**：侧边栏提供 Home、Lock、Reload、截图、录制、缩放、Tools、Logs 和输入开关，手机支持点击、拖动、滚轮、底部上滑回主屏；快捷键包括 `⌃P` 切换设备、`⌃B`/`⌃L` Home/Lock、`esc` 返回、`⌃S`/`⌃R` 截图/录制、`⌃T` 工具、`⌃O` 日志、`⌃G` 专注模式、`⌃N` 时序和 `⌃Space` 切换键盘。
- 💬 **文本输入**：字母、数字和符号按 Mac 键盘布局作为硬件按键发送；输入法提交文本、emoji 或终端粘贴内容通过模拟器剪贴板和 `⌘V` 发送，耗时约 0.1 秒并替换模拟器剪贴板；模拟器键盘若会转换按键，可用 `⌃Space` 切换。
- 📱 **Android 差异**：Android 侧边栏额外有 Back、Lock 变为 Power、`esc` 为返回、Reload 连发两次 R、开发者菜单为 Menu 键；按键按 US 布局输入，粘贴走 Ctrl+V。设备若 `hw.keyboard=no`，按键会被忽略，simpane 改用 `adb shell input`，每批按键增加几百毫秒；工具覆盖状态栏、字体缩放、GPS、通知、权限和 `adb logcat`，不支持 Shake，旋转时画面侧放，录制不受 screenrecord 三分钟限制。
- 🔮 **iPhone Duo 实验支持**：在 Xcode 27 下可显示 iPhone Duo 两个屏幕中正在使用的一个，并把内屏横屏画面转正；侧边栏和 Tools 的 Fold 按钮可关闭、展开或半展开，也会跟随 Device Hub 的折叠操作；该支持仍属实验性，可用 `--no-duo` 关闭。
- 🛠️ **配置选项**：`--read-only` 仅显示、`--focus` 以专注模式启动、`--frame` 选择 13 种边框色、`--app` 按 bundle ID 或包名过滤日志并启用对应工具、`--max-fps` 默认上限 60、`--scroll-gain` 默认 1、`--typing keys|keys-us|keys-jis|paste` 控制输入方式、`--stats` 每 5 秒把时序写入 `~/Library/Logs/simpane/`。
- ⚠️ **私有框架风险**：iOS 侧依赖 Apple 私有的 CoreSimulator 和 SimulatorKit 框架，相关代码集中在 `Sources/SimBridge`，`simpane doctor` 会检查当前 Xcode 是否具备所需能力；Xcode 更新可能间歇性破坏兼容性。
- 🧪 **开发与测试**：`swift test` 无需模拟器即可跑单元测试；`tools/e2e.sh` 创建一次性 iPhone 模拟器并通过伪终端 `tools/fake_terminal.py` 模拟 Ghostty 运行真实触摸和按键，结束后删除；另有 Android 模拟器、启停和 iPhone Duo 的端到端脚本，以及通过 `e2e` 检查设置页结果的 `tools/e2ecom.sh`，需要 Node 22.22.3+ 或 24.8+。

### [Xcode 27.3 发布说明 | Apple 开发者文档](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_3-release-notes)

提供的正文只包含启用 JavaScript 的页面提示，以及 Markdown 版本入口，不包含可整理的技术周刊内容。

- ⚠️ **内容缺失**：当前材料未提供 Markdown 版本的实际正文，无法提取事件、版本号、技术机制或影响范围等信息；请补充正文后再整理。

### [发布 v2.9.0 · callstackincubator/voltra · GitHub](https://github.com/callstackincubator/voltra/releases/tag/v2.9.0)

Voltra 发布 v2.9.0，扩展 `voltra apply` 对 iOS/Android 运行时选项和 Android 配置界面的支持，使其更接近 Expo prebuild；同时修复 React Native CLI 项目的打包、Expo peer dependency、含大写字母的 Widget ID 构建失败及调试错误视图问题，并补充 React Native CLI 相关文档。

- 🚀 **发布 v2.9.0**：Voltra v2.9.0 发布，包含 `voltra apply` 功能扩展、React Native CLI 兼容性修复、Android 资源构建修复和文档更新。
- 🧩 **运行时选项与配置界面**：`voltra apply` 现支持 iOS 和 Android 上 `appIntent.parameters` 的 `dynamicOptions`，以及 Android Widget 的 `configurationScreen`，行为与 Expo prebuild 一致。此前 Widget 设置其中任一项会报错；关闭 `configurationScreen` 会移除生成文件及 manifest 中的 activity。`intentName` 和 `entityName` 仍仅支持 Expo prebuild。
- 🐛 **React Native CLI 打包恢复**：修复 iOS 和 Android 上使用 React Native CLI 构建的应用打包失败问题。自 2.4.0 起 Metro 会报 `Export namespace should be first transformed by @babel/plugin-transform-export-namespace-from`，现无需额外 Babel 插件；Expo 应用不受影响。
- 📦 **调整 Expo 依赖**：使用 React Native CLI 构建的应用不再将 Expo 安装为 peer dependency；Expo 项目仍需安装 Expo。
- 🐛 **修复大写 Widget ID 构建**：`voltra apply` 不再为含大写字母的 Widget ID（如 `WeatherWidget`）生成在 `mergeDebugResources` 阶段因 `'W' is not a valid file-based resource name character` 而构建失败的 Android 项目；已有项目需重新运行 `voltra apply`。带预览图的 Android Widget 的同类问题也已修复，已有项目需运行 `npx expo prebuild --clean`，因为普通 `expo prebuild` 会保留旧文件。
- 🔧 **调试错误视图修复**：使用 `voltra apply` 配置的应用中，debug 构建的 Dynamic Widget 错误视图在 iOS 17 及以上恢复点击重试按钮，与 Expo prebuild 一致；已有项目需重新运行 `voltra apply`。
- 📚 **文档更新**：Dynamic Widgets 页面补充 React Native CLI 应用的 Metro 配置，安装页面补充 Expo 和 React Native CLI 的后续步骤。

### [React Native Radio - RNR 379 - 与 Szymon Rybczak 和 Oskar Kwaśniewski 的端到端](https://infinite.red/react-native-radio/rnr-379-e2e)

React Native Radio 第379期，e2e 联合创始人 Szymon Rybczak 与 Oskar Kwaśniewski 介绍开源 AI 端到端测试框架 e2e：将确定性选择器/断言与 agentic API 混合，首次运行由 agent 探索，后续从磁盘 JSON 缓存回放以降低 token 成本，并讨论跨平台引擎、缓存自愈、E2E Explorer、MCP、并行与过滤等机制，目标是减少测试不稳定性并推动验证工程。

- 🚀 **项目定位**：e2e 是开源 AI 端到端测试框架，由前 Callstack 成员创立并获得 YC 支持，团队约 10 人，GitHub 近 14,000 stars；开发者可通过 `npx e2e init` 开始。
- 🧩 **核心机制**：框架同时提供确定性 API 与 agentic API，例如用选择器、标签和断言处理稳定流程，用 `agent.act` 让 agent 完成不确定流程；首次运行由 agent 找到路径，后续从缓存回放，避免重复支付 token 成本。
- 🔄 **缓存与自愈**：每个 agent 动作会保存为磁盘 JSON 快照，后续运行按缓存逐步回放；若出现未缓存的新弹窗或界面变化，agent 会接管处理再恢复回放。`agent.assert` 目前不缓存，但已有客户要求缓存；缓存可提交到仓库或放入 CI 缓存。
- 🌐 **跨平台引擎**：e2e 通过共享引擎规范做到平台无关，支持 iOS、Android 和 Web：移动端基于 Agent Device，Web 当前基于 Playwright，并正在用 W3C WebDriver BiDi 重写 Web 引擎；也可编写自定义引擎，因此不限于 React Native，也适用于 UI、Jetpack Compose 等。
- 🔍 **元素定位**：agent 从无障碍树和 test IDs 获取屏幕表示；当元素不可见或 `accessible` 设置导致视图被合并时，可回退到截图并由 agent 选择点击坐标，该行为可在配置中调整。
- 🎨 **探索与 bug bash**：E2E Explorer 允许配置带上下文、模型和自定义工具的多个 agent，按目标探索应用并尝试破坏流程后返回报告；`create verification skill` 可在编码 agent 创建 PR 前启动五个 bug bash 子 agent，发现问题后由主 agent 修复并生成带截图/录屏证据的 PR。
- 🔗 **MCP 与迁移**：E2E MCP 将 E2E 的工具暴露给编码 agent 以在开发中闭环验证；配套 skills 包括创建验证、E2E 和迁移到 E2E，可按类似 React Native brownfield 的方式从 Playwright、Cypress、Appium、Detox、Maestro 等逐步迁移。
- ⚙️ **配置与并行**：配置中可选择模型、测试专用 harness、登录凭据和 API keys/secrets；workers 并行分发测试文件，但一次 CLI 调用只能跑一个平台，iOS 与 Android 需分别调用；可用 shards 将测试拆到独立 CI worker，避免单个 GitHub Actions 机器过载导致不稳定。
- ⚡ **过滤提速**：Filters API 基于 TypeSafe AI 的决策模型 `Jeff`，根据 PR diff 判断哪些测试文件需要运行、哪些可跳过，并支持自定义过滤器；默认提供决策型过滤器，以减少无关测试、加速 CI。
- 🛠️ **抗 flakiness**：通过 agentic API 实现自适应/自愈测试，减少因界面变化频繁修改脚本；基础设施侧增加重试与排障能力，并在失败时输出更丰富的诊断信息，方便人或 agent 快速定位问题。
- 💻 **语言与扩展**：e2e 选择 TypeScript 而非 YAML，理由是类型系统、可复用代码和对 agent 友好；同时支持用 Rust 编写自定义引擎，并计划探索 Swift、Python 等其他 API 表面，但暂无具体日期。
- 💬 **社区行动**：官方希望开发者用 `npx e2e init` 在 React Native 或 Expo 应用中试用，可把 `e2e.com/docs` 交给编码 agent 参考并反馈结果，以帮助完善手势等更多能力。

### [Logger | Node.js 28.0.0 文档](https://nodejs.org/download/nightly/v28.0.0-nightly202612154ad989044d/docs/api/logger.html)

Node.js 引入实验性的 `node:logger` 模块，提供以 provider 为中心的结构化日志门面：库只创建 logger 并发送结构化事件，应用决定过滤、编码、缓冲和输出。该模块仅在 `node:` 方案下且启用 `--experimental-logger` 时可用，稳定级别为 1.0 Early development，实现与 `@nodejs/logger` 包共享并可互操作，为统一日志配置和 APM 观测提供新接口。

- 🚀 **实验性发布**：新增 `node:logger`，只能通过 `node:` 方案导入，并需开启 `--experimental-logger`；当前为 1.0 Early development，API 和实现仍可能变化。
- 🧩 **日志事件模型**：provider 接收包含 `timestamp`、`level`（`name` 和 `value`）、logger `name`、`message`、`bindings` 与 `attributes` 的事件；每次日志调用创建新事件，`attributes` 是浅拷贝，`bindings` 和内置级别通常浅冻结，直接值为函数时按事件调用并替换，嵌套函数不调用。
- 🔧 **Logger API**：`logger.create(provider?, options?)` 创建 logger，首个参数不满足 provider 契约时视为 `options`；支持 `name`、`bindings`、`log()`、`isEnabled()`、`child()`，以及 `trace`、`debug`、`info`、`warn`、`error`、`fatal` 方法，内置级别值依次为 10、20、30、40、50、60；`child()` 复用 provider 并覆盖同名 bindings。
- 🔑 **进程级默认 Provider**：`logger.getDefaultProvider()` 在首次调用或创建 logger 时惰性创建 `ConsoleProvider`，并由进程内 `node:logger` 和所有 `@nodejs/logger` 副本共享；`logger.setDefaultProvider()` 只影响后续新建 logger，变化时在 `process` 上同步触发 `defaultLoggerProviderChanged`，监听器可抛错阻止修改，在监听器内再次调用会抛 `ERR_INVALID_STATE`。
- ⚙️ **Provider 契约**：provider 必须实现同步 `log(event, context)`，可选实现 `isEnabled(level, context)`；只有严格返回 `false` 才禁用事件，无 `isEnabled()` 时接收全部事件。provider 方法在日志调用中同步执行，异常传播给调用方；异步处理必须同步入队或复制事件，序列化 `message` 也须同步完成或基于同步副本。
- ⚡ **禁用级别优化**：当 provider 为 `ConsoleProvider`、`EventProvider` 或仅由它们及无 `isEnabled()` 的 provider 组成的 `AggregateProvider` 时，logger 在创建及 provider 级别变化时解析方法，禁用级别共享无操作函数且不校验接收者或参数；其他 provider 每次调用都会检查 `isEnabled()`。
- 🎨 **ConsoleProvider 输出**：`ConsoleProvider` 默认将事件序列化为 JSON 并写入 stdout，可配置 `destination`、`flatten`、`level`、`maxLength`、`minLength`、`periodicFlush`、`pid`、`serializer` 和 `sync`；默认序列化器遵循 `JSON.stringify()`，额外将 `BigInt` 转为十进制字符串、保留 `Error` 的 `name`/`message`/`stack` 等字段，并将循环引用写成 `'[Circular]'`，也可改用 `util.inspect()`。
- 🛠️ **缓冲与刷新**：`ConsoleProvider` 默认在事件循环当前轮次结束或缓冲达到 32 KiB 时成批同步写入；`sync` 每条立即写入，`minLength` 和 `periodicFlush` 控制延迟批次，也可调用 `flush()` 或 `flushSync()`；进程或 worker 退出时刷新，`exit` 监听器中的记录立即写入，但被 `worker.terminate()` 停止的 worker 会丢失尚未写出的缓冲记录。
- 🔄 **多线程写入协调**：每个线程拥有自己的默认 provider 和 `ConsoleProvider` 实例；若主线程在创建工作线程前加载 `node:logger`，会建立共享锁，保证不同线程的 stdout/stderr 批次不交错并直接写入，否则 worker 通过 `process.stdout`/`process.stderr` 转发，性能更差且即使启用 `sync` 也是异步的；持锁线程终止后，其他线程约 2 秒后接管锁。
- 🧭 **事件与聚合 Provider**：`EventProvider` 继承 `EventEmitter`，优先向与级别名称完全匹配的监听器同步发事件，否则发 `'log'`，不缓冲且无监听器的事件会丢弃；`AggregateProvider` 将事件按固定列表顺序交给多个 provider，只要至少一个启用就启用事件，交付前重新检查 `isEnabled()`，异常会立即中止后续 provider。
- 🔍 **诊断通道**：每个被 provider 启用的事件都会经过 `nodejs:logger:log` TracingChannel，提供 `start`、`end` 和 `error` 子通道，供 APM 等工具无需修改应用 logger 配置即可订阅；同一消息对象在各通道复用，包含真实事件、context、error 和 result，存在订阅者时 `event.attributes` 始终是新的可变对象，而 `event.bindings` 可能为共享冻结对象，必须替换而不能直接修改。

### [格式 | Node.js 28.0.0 文档](https://nodejs.org/download/nightly/v28.0.0-nightly202612154ad989044d/docs/api/formats.html)

Node.js 提供 `node:formats/*` 模块，用于将 JSONC、YAML 等数据交换格式读取为 JavaScript 值；目前包含 `node:formats/jsonc` 与 `node:formats/yaml`，两者稳定度均为 1.0（Early development），需通过实验性开关启用，加载时会发出 `ExperimentalWarning`。

- 🧩 **模块范围**：`node:formats/*` 下每种格式有独立模块和文档章节，只能在 `node:` 方案下使用；当前列出 JSONC 和 YAML 1.2 两个模块。
- 🧪 **JSONC 启用**：`node:formats/jsonc` 用于解析允许 `//` 行注释、`/* */` 块注释和尾随逗号的 JSON；需以 `--experimental-jsonc` 启用，加载模块会发出 `ExperimentalWarning`。
- 🧩 **JSONC 解析**：`jsonc.parse(text, reviver?)` 会移除注释和尾随逗号后按 `JSON.parse()` 解析；字符串内的注释标记不处理，被移除字符替换为空格并保留块注释换行，使 `SyntaxError` 位置和 reviver 收到的源文本与原文一致；未闭合块注释抛 `SyntaxError`。
- 🌐 **YAML 解析**：`node:formats/yaml` 按 YAML 1.2 解析为 JavaScript 值，输入可为字符串或需为有效 UTF-8 的二进制视图；需以 `--experimental-yaml` 启用，加载时发出 `ExperimentalWarning`；没有文档的输入返回 `null`。
- 🧩 **YAML 模式**：`yaml.parse(input, options?)` 使用 YAML 1.2 core schema，`yes`/`no` 为字符串，映射为普通对象、序列为数组；接受 `%YAML 1.1` 指令但仍按 1.2 读取，主版本不是 1 会抛错。
- 🔍 **标签与键**：集合别名指向同一对象且结果可含循环引用；支持 core 标签 `!!str`、`!!int`、`!!float`、`!!bool`、`!!null`、`!!map`、`!!seq` 且标签必须与值匹配，其他标签使标量变为字符串；映射键转为属性名，`null`、`true`、`1` 转为对应字符串，集合键使用 JSON 文本并限 1024 个字符，重复键抛错，每次最多解析一个文档。
- ⚠️ **YAML 限制**：无效 YAML 抛带行列的 `ERR_INVALID_YAML` `SyntaxError`；拒绝超过 1000 层嵌套、字符串中的孤立代理项、无效 UTF-8 二进制输入及除制表符和换行外的 C0 控制字符，DEL、除 NEL 外的 C1 控制字符以及 U+FFFE、U+FFFF 仅允许出现在带引号标量中；`throwIfInvalid: false` 时返回 `undefined`。

### [WebKit 为 Safari 27.3 带来的功能 | WebKit](https://webkit.org/blog/18661/webkit-features-for-safari-27-3/)

总结失败：模型未返回符合格式的摘要。

### [Firefox 162 开发者发行说明（稳定版） - Mozilla | MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/162)

Firefox 162 稳定版于 2026 年 12 月 8 日发布，为 Web 与扩展开发者带来跨文档视图过渡、声明式 Web Push、流式请求体上传、CSS Typed OM 默认启用等平台能力，并更新无障碍、HTML、CSS、JavaScript、WebRTC、WebDriver 与扩展 API，同时列出默认关闭的实验特性。

- ♿ **无障碍角色**：支持 `sectionheader` 和 `sectionfooter` ARIA 角色，用于标识区块级页眉和页脚，区别于页面级地标 `banner` 与 `contentinfo`；嵌套在 `article`、`aside`、`main`、`nav` 或 `section` 内的 `header` 和 `footer` 现在使用这两个角色，而不是 `generic`。
- 🧩 **标题层级控制**：新增 `headingoffset` 和 `headingreset` 全局属性及 `HTMLElement.headingOffset`、`HTMLElement.headingReset` 属性；`headingoffset` 提高元素内标题的计算层级，`headingreset` 阻止祖先偏移继续生效，便于复用带 `h1` 标题的卡片等组件。
- ⚡ **渲染阻塞提示**：`link`、`script` 和 `style` 元素支持 `blocking="render"`，可阻止页面渲染直到样式表加载或脚本执行；`link rel="expect"` 配合 `blocking="render"` 还可等待文档中特定元素解析完成。
- 🧩 **多 import map**：一个文档现在可以包含多个 `script type="importmap"` 元素，Firefox 会在注册时将它们合并为单个 import map，无需再一次性声明全部模块映射。
- 🎨 **CSS Typed OM 默认启用**：CSS Typed Object Model API 在所有渠道默认启用，通过 `HTMLElement.attributeStyleMap` 和 `Element.computedStyleMap()` 提供类型化 JavaScript 对象，并提供 `CSS.px()`、`CSS.em()` 等数值工厂函数。
- 🎨 **:heading 伪类**：新增 `:heading` 和 `:heading()` 伪类；`:heading` 匹配所有 `h1` 至 `h6`，`:heading(2, 3)` 按逗号分隔的层级列表匹配，并使用计算后的标题层级，因此会考虑 `headingoffset` 和 `headingreset`。
- 🎨 **边框区域背景裁剪**：`background-clip` 支持 `border-area` 值，可将背景裁剪到元素边框内部区域，包括透明边框覆盖的区域。
- 🧩 **正则边界断言**：JavaScript 正则表达式支持 `\A` 和 `\z` 缓冲区边界断言；`\A` 只匹配输入字符串开头，`\z` 只匹配结尾，且不受 `m` 多行标志影响，不同于 `^` 和 `$`。
- 🌐 **流式请求体上传**：`fetch()` 和 `Request` 的请求体可传入 `ReadableStream`，并将 `duplex` 设为 `half` 以增量发送数据；流式上传需要 HTTP/2 或 HTTP/3，`Request.body` 和 `Request.duplex` 也已支持。
- 🔑 **Web Crypto 密钥格式别名**：Web Crypto API 支持 `raw-secret` 和 `raw-public` 密钥格式别名，可作为 `SubtleCrypto.importKey()`、`exportKey()`、`wrapKey()` 和 `unwrapKey()` 的格式参数。
- 🔄 **跨文档视图过渡**：通过 `@view-transition` 规则支持同源多页应用导航时的跨文档视图过渡；`types` 描述符可设置过渡类型，JavaScript 可通过 `pageswap` 和 `pagereveal` 事件定制，`CSSViewTransitionRule` 可用于检查该规则。
- 📱 **声明式 Web Push**：Push API 支持声明式 Web Push，消息可直接显示为通知而不涉及 service worker；用户点击后打开通知的 `navigate` URL，并可通过 `window.pushManager` 返回的 `PushManager` 在无需 service worker 注册的情况下管理订阅。
- 💻 **鼠标侧键事件**：桌面端鼠标按钮 4 和 5（通常为浏览器后退和前进键）现在会触发 `mousedown`、`mouseup` 和 `auxclick` 事件，`MouseEvent.button` 分别为 `3` 和 `4`；在 `mouseup` 上调用 `preventDefault()` 可阻止后退或前进导航，`auxclick` 则不行。
- 📊 **WebRTC 音频统计**：`RTCAudioSourceStats` 新增 `audioLevel`、`totalAudioEnergy` 和 `totalSamplesDuration`，报告通过 `RTCPeerConnection` 发送的本地音轨音量和时长，可从 `getStats()` 返回的 `media-source` 统计中获取。
- 📦 **MSE 支持 MP3**：Media Source Extensions 支持 MP3 音频流，可将 MP3 数据追加到 `SourceBuffer` 供 `MediaSource` 使用。
- ⚙️ **ICE 候选预收集**：`RTCPeerConnection()` 构造函数和 `setConfiguration()` 支持 `iceCandidatePoolSize` 选项，可在调用 `setLocalDescription()` 前预先收集 ICE 候选，以加快连接建立。
- ⚠️ **Gamepad 属性弃用**：`Gamepad` 接口的非标准 `hand`、`hapticActuators` 和 `pose` 属性已弃用，使用时会输出控制台警告；这些属性仅在 Firefox 中支持，预计未来版本移除。
- ✅ **WebDriver 一致性**：WebDriver BiDi 的 `session.new` 支持能力匹配，会检查 `browserName`、`browserVersion` 和 `platformName`，不匹配时返回 `session not created` 错误；Marionette 修复了此前无效的 `marionette.navigate-after-click.enabled` 和 `marionette.navigate-after-click.timeout` 首选项。
- 🔧 **扩展 API 返回 Promise**：`omnibox.setDefaultSuggestion` 现在返回 `Promise`，此前返回 `undefined`，以提升与 Chrome 的兼容性。
- 🧪 **实验性 CSS 函数**：默认关闭的实验特性包括 `ident()`、`inherit()` 和 `random-item()` CSS 函数，分别由 `layout.css.ident-function.enabled`、`layout.css.inherit-function.enabled` 和 `layout.css.random-item.enabled` 控制；`ident()` 拼接字符串、整数和标识符为 CSS 标识符，`inherit()` 返回父元素自定义属性的计算值并支持回退值，`random-item()` 从值列表中随机选择一项。
- 🧪 **文档加载 Promise**：实验特性 `document.parsed`、`document.contentLoaded` 和 `document.loaded` 分别返回 Promise，在文档解析完成、`DOMContentLoaded` 触发或文档及子资源加载完成时兑现，由 `dom.document.load_promises.enabled` 控制。
- 🛡️ **file URL Cookie 阻断**：Nightly 中新增首选项用于阻止 `file:` URL 的 Cookie，防止本地 HTML 文件设置或读取 Cookie。

### [发布 · swc-project/swc-next · GitHub](https://github.com/swc-project/swc-next/releases)

swc-next 仓库在 Releases 页面公布了从 v0.5.0 到 v0.11.0 的连续版本迭代，其中最新版本 v0.11.0 于 12 月 14 日发布。该版本的重点是压缩器（minifier）的压缩规则、常量折叠和 mangling 选项大量扩充，同时新增 `minifySync` 绑定与独立的 `@swc-next/minifier` 包，并包含两项破坏性变更：minifier 读取优化器注解并丢弃对未使用函数的写入；发布自包含 `@swc-next/*-wasm` 包并移除 core-browser。测试方面，Terser 文本一致性测试被基于 QuickJS 的 minifier 执行测试取代。整体来看，swc-next 正沿着 Rust 核心、Wasm 自包含分发、Prettier 兼容格式化器和更强压缩器的方向持续演进。

- 🚀 **v0.11.0 发布**：12 月 14 日发布 Latest 版本 v0.11.0，包含大量 minifier 新优化、codegen、bridge、AST 特性，以及 minifier 正确性与性能修复。
- 📦 **独立压缩器包**：新增 `minifySync` 绑定和 `@swc-next/minifier` 包（#1922），使 JavaScript 侧可以直接同步调用压缩器，而无须依赖完整核心包。
- ⚠️ **minifier 破坏性变更**：minifier 现在会读取优化器注解，并丢弃对未使用函数的写入（#1925）；此项被明确标注为 breaking，会影响依赖旧副作用保留行为的代码。
- ⚡ **压缩规则扩展**：压缩器新增多项压缩、折叠规则：缩短仅返回值的箭头函数、折叠 null 与 undefined 双重检查、移除 `"use strict"` 和未使用的 catch 绑定、移除跳转后的语句、内联参与比较折叠的常量，以及处理私有名称缩短、IIFE 内联和参数裁剪等。
- 🧩 **常量与内建折叠**：将常量 `Math`、字符串方法、`fromCharCode` 和 `fromCodePoint` 以及 `Number` 静态方法等内建调用折叠，将常量 `RegExp` 构造器折为字面量，压缩整型和计算属性键，并输出对象简写；同时实现 `switch`、异常、解构默认值中冗余 `undefined` 的简化。
- 🔧 **mangling 选项**：新增 `char_freq` mangle 选项，可按固定字符频率顺序排列混淆后的名称（#2049），并在 hoisted 函数、非逃逸常量记录、单次使用递归函数及懒初始化局部 helper 上扩展传播与移除能力。
- 🧪 **执行式一致性测试**：测试套件用基于 QuickJS 的 minifier 执行测试替换 Terser 文本一致性对比（#1928），并修复覆盖 SWC、Terser 与 Test262 的 `minifier_exec` 测试框架问题。
- 📦 **Wasm 包自包含**：破坏性变更：发布自包含的 `@swc-next/*-wasm` 包并移除 core-browser（#1977）；此前已在 wasm32 构建中默认关闭 `simd128`，以兼容性问题为代价换取更稳定的运行表现。
- 🔗 **插件与 AST 互操作**：`transformSync` 新增 JavaScript 插件支持（#1075）；FFI、AST 层支持由 AST 自身持有其源文本，从而实现往返传输（#1941），为跨边界零拷贝和后端插件奠定基础。
- 🐛 **正确性修复**：修复了 codegen 中 TypeScript 比较与类型参数之间的歧义、保留模块声明单语句位置上的代码块、mangling 在展开数组、动态作用域、无 span AST 上的问题，以及压缩分析的健全性与选项开关问题；markdown 保留容器边界和内联语义。
- 📈 **性能优化**：解析器移除冗余的 token 与语言检查，统一前缀分发；minifier 在没有私有标识符时跳过私有名收集，跳过未变分支的重复可达性扫描；codegen 用 SIMD 扫描短字符串尾部转义；语义分析特化 JS 遍历并避免重声明哈希查找；还新增 CodSpeed 的 Markdown 实际耗时基准。
- 🔄 **前序版本演进**：v0.10.x 引入 `transformSync` API、core-js@3 polyfill、属性名混淆与 Terser 兼容的 compress 与 mangle 选项，并将 AST 节点负载压缩到 8 字节；v0.9.1 增加 Markdown 解析、格式化与 `@swc-next/loader`；v0.7.0 进行 API 重命名：`@swc-next/codegen` 改为 `@swc-next/generator`，`printSync` 改为 `generateSync`，并新增 SWCFMT Prettier 插件；v0.6.x 引入 JS、TS 格式化与本地绑定名混淆。

### [发布 v2.0.0 · nodejs/amaro · GitHub](https://github.com/nodejs/amaro/releases/tag/v2.0.0)

Node.js 的 amaro 发布 v2.0.0，这是一次包含破坏性变更的版本：移除 TypeScript transform mode，改用 SWC Next 承担 TypeScript 类型剥离与转换，并集中修复 BOM、装饰器解析选项和诊断顺序等问题；同时通过复用 AST、共享解析器、WASM 体积优化和限制初始内存来降低解析与转换开销。

- 🚀 **v2.0.0 发布**：amaro v2.0.0 标注日期为 2026-12-11，移除 TypeScript transform mode 属于破坏性变更，会影响依赖该模式的用户。
- 🧩 **SWC Next 承接 TS 处理**：类型剥离与转换改由 SWC Next 完成，并修复尖括号类型断言错误，同时让装饰器解析选项真正生效。
- 🐛 **诊断与 BOM 修复**：修复前导 BOM 处理及第二个 BOM 后的诊断位置，按源码顺序报告错误，并保留不可恢复解析错误之前的 unsupported syntax 诊断；移除 strip 消息中冗余的 `SyntaxError` 前缀。
- ⚙️ **核心路径优化**：类型剥离与校验复用已解析 AST，Node.js helpers 共享一个 SWC parser 实例，WASM 模块执行 `wasm-opt -Oz`，初始内存设为 16 MiB 以避免多数源码触发扩容。
- 🔍 **废弃 module 声明处理**：仅扫描会被擦除的文本以发现废弃的 `module` 声明，并在不存在该声明时跳过对应解析；相关文档补充说明 type-only import-equals 声明会被拒绝，而 ambient 声明中的 `import =` 会被擦除。
- 📦 **依赖与测试更新**：新增 Node.js 26 测试，升级 SWC Next 至 0.9.1 并改用已发布的 SWC Next crates，同时更新 `serde_json`、`url` 及多项 CI 与安全相关 action。

### [版本发布 · pnpm/pnpm · GitHub](https://github.com/pnpm/pnpm/releases)

pnpm 发布 12.30、12.29、12.28、12.27、12.26 及 11.29.1、10.34.10，并推进 pnpm 13 Alpha 0 与 pnpr 0.1.0-alpha.24/.23；重点包括工具与运行时依赖安装、全局虚拟存储和 v13 锁文件、构建权限与供应链补丁、安全加固，以及 Registry 的 Maven 支持和性能优化。

- 🚀 **多版本发布**：pnpm 12.30 新增工具依赖和 `pnpm add --save-tool`，12.29 支持按直接依赖过滤安装，12.28 起全局安装 `aqua:`/`gh-release:` 工具，12.27 新增 `gh-release:` 协议，12.26 支持从发布归档安装 CLI 工具；pnpm 13 Alpha 0 和 pnpr 0.1.0-alpha.24/.23 同步推进。
- 🧩 **工具依赖机制**：npm 包可通过 `dependenciesMeta.<name>.tool: true` 或 `pnpm add --save-tool` 安装为工具，仅命令链接到 `node_modules/.bin`，项目代码不能导入且不提升其依赖；在未设置 `frozenStore` 或 `symlink: false` 时，工具及依赖进入全局虚拟存储以跨项目共享，运行时和 `crate:`、`aqua:`、`gh-release:` 工具也按此安装。
- 🛡️ **构建权限与供应链**：`pnpm permissions approve/list` 支持 `--capability=build|skills` 与 `--status`，`pnpm approve-builds` 和 `pnpm ignored-builds` 成为其别名；含 `binding.gyp` 的包获批后，若 workspace 项目 Node.js 版本不同，会向 `packageExtensions` 添加可选 `node` peer；`configDependencies` 可通过 `include` 分发 `patchedDependencies` 安全补丁，并支持 `unused` 策略和 `fixes` GHSA 列表。
- ⚠️ **安装行为收紧**：`pnpm install` 现在在项目自身或本地目录依赖的可选依赖无法解析时失败；`--frozen-lockfile` 遇到 `package.json` 中的可选依赖在锁文件缺失时以 `ERR_PNPM_OUTDATED_LOCKFILE` 失败。`pnpm install` 也不再读取项目 PATH 中的 Python 解释器，PowerShell shim 会按字面保留 `$`、反引号和双引号。
- 🔄 **pnpm 13 Alpha 0**：首个 13 预发布默认使用全局虚拟存储和 `v13` 锁文件格式；peer 依赖只由依赖它的项目提供，除非启用 `resolvePeersFromWorkspaceRoot`；不再发布 `@pnpm/exe`，`pnpm setup`/`self-update` 安装原生 `pnpm`、`pn`、`pnpx`、`pnx` shim；移除多项废弃设置与 `pnpm env`，`autoDedupe` 和 `addMissingPeerTypes` 默认开启。
- 📦 **pnpm 12.29 功能**：`pnpm install --filter` 支持 `.>eslint`、`app>:prod` 等直接依赖选择器；`crate:` 开发依赖会构建可执行文件并链接到 `.bin`，新增 `rustup@tool:*` 支持；`dependenciesMeta.<name>.optional` 可标记任意依赖组中的可选依赖；`aqua:`/`gh-release:` 支持 `.tar.zst`，并修复 `catalog:` 锁文件一致性。
- 🌐 **pnpr alpha.24**：pnpr 0.1.0-alpha.24 为 npm 上游增加 `immutableTarballs`，启用后可直接提供缓存 tarball 而不刷新过期元数据；发布请求和包文档更新的 `time` 字段被忽略，发布时间由 Registry 时钟决定，以防回填版本绕过 `minimumReleaseAge`；同时修复 Windows 运行、OSV 范围匹配和 OCI/上传校验，并优化包文档、搜索和 tarball 性能。
- 🧩 **pnpr alpha.23**：pnpr 0.1.0-alpha.23 新增 Maven 2 仓库及 `maven-metadata.xml`、SNAPSHOT、侧车校验和、批量发布和上游代理；npm 上游支持 `minimumReleaseAge` 与 `minimumReleaseAgeExclude`；浏览器会话对读取有效 30 天并持久化到数据库；容器镜像内置 Web UI；修复 JSON 栈溢出和 npm 风格 tarball 解析差异。
- ⚡ **工具与平台扩展**：12.28 支持全局安装 `aqua:`/`gh-release:` 工具，12.27 新增 `gh-release:` 协议并支持更多 `aqua:` 归档格式，Windows 上为 `.exe` 命令同时生成 `.cmd` shim；12.26 支持 jq、ripgrep、GitHub CLI 等发布归档工具，拆分 `supportedArchitectures.resolve` 与 `fetch`，并新增 `sideEffectsCache.key` 以区分不同运行时的构建缓存。
- 📈 **性能优化**：pnpm 与 pnpr 优化了发布大量版本的包的依赖解析，点名 `react`、`next`、`typescript`、`@types/node`、`tailwindcss`、`playwright`、`prisma` 等；pnpr 复用包文档、OCI/Cargo/PyPI/Maven 读取缓存，Python Simple API 页面约提速至三分之一，38 MB tarball 校验约省 20%，并并行查找构建产物和复用 SQLite 读连接。
- 🛡️ **安全修复**：11.29.1 和 10.34.10 更新 `cross-spawn`、`tar`、`glob`、`minimatch`，修复 Windows 批处理参数命令注入并限制超大 YAML 合并；12.28 修复 `RUSTSEC-2026-0650` JSON 栈溢出；12.26 起脚本默认使用绝对路径 `/bin/sh`，`pnpm view` 去除控制字符；pnpr 同时按 npm 规则拒绝或解析异常 tarball。

### [发布 v1.5.0 · rolldown/rolldown · GitHub](https://github.com/rolldown/rolldown/releases/tag/v1.5.0)

Rolldown 发布 v1.5.0 次要版本，主要提升构建速度并降低峰值内存，将 inline chunks 从实验功能转为稳定，同时新增 source phase imports 并缩小 import defer 输出；该版本还包含 dev 模式拉取式 HMR 与惰性编译的破坏性变更，并弃用 isolatedDeclarationPlugin。

- 🚀 **版本发布**：Rolldown v1.5.0 作为 minor release 发布，核心变化是更快的构建、更低的内存占用、稳定的 inline chunks 和 source phase imports，同时包含一项 dev 模式破坏性变更。
- ⚡ **构建性能**：相比 v1.4.0，Rolldown CLI 基准构建快 13%–20%，峰值内存最多降低 12%，Vite 构建最多快 15%；例如 react-dashboard CLI 从 864 ms 降至 690 ms，峰值内存从 1,399 MB 降至 1,322 MB。
- 🧩 **内联分块**：`output.codeSplitting.experimentalInlineCommonChunks` 更名为 `output.codeSplitting.inlineChunks` 并转为稳定功能，将小型公共 chunk 复制到使用它们的文件中以减少页面加载文件数；`inlineChunks.maxDuplicatedSize` 默认值为 50 KiB，`preserveEntrySignatures: 'exports-only'` 可与 `inlineChunks` 搭配，旧选项已被弃用。
- 🌐 **源阶段导入**：新增 source phase imports，`import source` 可获取 `.wasm` 文件编译后的 `WebAssembly.Module` 而不执行它，适用于浏览器、Node.js 和 Cloudflare Workers；动态形式 `import.source()` 返回 Promise，外部模块也支持源阶段导入。
- 📦 **defer 输出优化**：`import defer` 的输出显著变小，在 Cloudflare Workers 上的 Hono 应用里，相对普通 import 的额外体积从 6% 降至 1% 以下，同时减少多入口初始化 chunk 的数量和运行时成本。
- 🛠️ **开发模式变更**：dev 模式改为 pull-based HMR 交付和惰性编译，这是破坏性变更；同时改进了 HMR 更新、文件监听、已删除文件处理，以及惰性编译与文件监听之间的协调。
- ⚠️ **弃用项**：`isolatedDeclarationPlugin` 被弃用，改用 `rolldown-plugin-dts` 并会输出警告，计划在后续 minor 版本移除；`output.codeSplitting.experimentalInlineCommonChunks` 也已被 `inlineChunks` 取代。
- 🐛 **缺陷修复**：修复了 code splitting 中动态导入命名空间与执行顺序、CJS 默认导入和重导出、treeshake 对动态导入导出的保留、TLA 循环等待挂起、preserve-modules 命名空间、watch/dev 文件监听及增量构建等多项问题。

### [Astro 7.5 | Astro](https://astro.build/blog/astro-750/)

Astro 7.5 于 2026 年 12 月 10 日发布，重点提升构建产物的可移植性并扩展内容管理的可伸缩性：新增可在不同目录或机器间直接部署的构建输出、由 Rust 驱动的 @astrojs/image-napi 图像服务、server islands 路由前缀自定义，以及两项实验性内容集合能力——用存储驱动避免大型集合常驻内存，以及通过描述符发现集合的元数据。

- 📦 **可移植构建输出**：Astro 生成的服务器代码不再使用构建机器的绝对路径，改为相对服务器入口解析预渲染页面与静态资源路径，因此可将 CI 构建好的 dist/ 部署到其他目录或机器并使用缓存的构建；Node 适配器 standalone 模式下需将 dist/ 与运行时依赖的 node_modules/ 放在同一目录，然后运行 node dist/server/entry.mjs。升级时若使用 @astrojs/node 和 @astrojs/mdx 需一并升级。
- 🛠️ **新增图像服务**：@astrojs/image-napi 基于用 Rust 编写的 @napi-rs/image，在某些场景下性能更好；安装后在配置的 image.service 中传入 napiImageService() 即可启用，其选项及与 Sharp 相比的限制见 API 文档。
- 🔧 **server islands 路由前缀**：server islands 默认位于 /_server-islands/，现可通过 serverIslands.routePrefix 自定义以适配路由或反向代理，值必须以 / 开头和结尾；若配置了 base 路径，Astro 会自动前置。
- 🧩 **实验性存储驱动**：开启 experimental.collectionStorageDrivers 后，可通过 defineCollection() 的 storage 选项将构建期集合存入外部驱动，按需读取且不常驻内存，未配置 storage 的集合保持原来的打包方式；官方提供基于 @libsql/client 的 @astrojs/collection-storage-sqlite，支持本地 SQLite 文件和 Turso 等远程 libSQL 数据库。启用后 getCollection()、getEntry()、getEntries() 支持 content: false 以省略 body 与 rendered，适合 getStaticPaths() 仅需 ID 或 frontmatter 的场景。
- 🔍 **实验性集合元数据**：开启 experimental.collectionMetadata 后，可在 defineCollection()、defineLiveCollection() 或自定义 Loader.descriptors 上附加 JSON 可序列化的描述符；从 astro:content 调用 getCollectionsMetadata() 可列出集合的 name、type、loader 和 descriptors，而无需加载条目，便于库和主题识别用户自定义集合。该标志还为集成和 Markdown 插件开放元数据：新增在集合 loader 运行前触发的 astro:collections:resolved 钩子，astro:build:done 接收 collections.metadata 与 collections.entries(name, { content })，Sätteri 插件通过 ctx.data.astro.collection、remark 与 rehype 插件通过 file.data.astro.collection 获取元数据。
- 🔄 **升级方式**：可使用自动化 CLI 工具 @astrojs/upgrade，或按所用包管理器手动执行安装或升级至 astro@latest；完整修复与小型改进见官方 changelog。

### [发布 v1.66.0 · microsoft/playwright · GitHub](https://github.com/microsoft/playwright/releases/tag/v1.66.0)

Playwright 发布 v1.66.0，重点增强重试策略、项目级 Web 服务器、仅可见元素定位、浏览器配置连接与 Chromium MP4 录制，同时新增多项 API 并列出破坏性变更；内置浏览器更新为 Chromium 160.0.8195.19、Firefox 162.0 和 WebKit 27.2，并针对 Chrome 159、Edge 159 稳定版测试。

- 🚀 **正式发布**：Playwright v1.66.0 发布，带来重试规则、项目级 webServer、可见性定位、浏览器配置连接和 Chromium MP4 录制等更新；内置浏览器版本为 Chromium 160.0.8195.19、Firefox 162.0、WebKit 27.2，并针对 Chrome 159 和 Edge 159 稳定版测试。同时支持在 Linux arm64 上通过 npx playwright install chrome 安装 Chrome。
- 🔄 **重试控制**：testConfig.retries、testProject.retries 和 test.describe.configure() 的 retries 现在可接受按错误消息匹配的规则列表；取最大的匹配 count，并由最新失败尝试决定规则匹配。testConfig.retryStrategy 新增 deferred 值，将重试排到尚未运行的测试之后，可与最多 worker 上限并行执行。
- 🌐 **项目级服务器**：新增 testProject.webServer，仅在选择该项目或其依赖项目时启动；顶层 webServer 仍在整次运行中启动。项目服务器在 globalSetup 后启动、globalTeardown 前停止，且在 globalSetup 和 globalTeardown 中不可用。
- 🔍 **仅定位可见元素**：testOptions.locateOnlyVisible 让 locator 只匹配可见元素，并使 locator.first()、locator.last() 和 locator.nth() 在可见元素中选择；显式可见性过滤优先，默认值为 false。
- 🔗 **连接浏览器配置**：browserType.connectOverCDP() 支持 extension:// URL，通过 Playwright Extension 打开连接页并选择共享标签页；extension://chrome/Profile 1 可选择其他配置，remote-debugging://msedge 可连接已启用远程调试的浏览器。两种形式均支持 URL 编码的 userDataDir 查询参数。
- 📦 **MP4 录制**：screencast.start() 在路径以 .mp4 结尾时使用 Chromium 内置编码器录制 AV1 MP4 文件，无需外部 FFmpeg；该能力仅限 Chromium，.webm 用于任意浏览器的 VP9 录制，quality 选项不适用于 MP4。
- 🧩 **新增 API**：新增 launchOptions、allowedHosts 和 page.background；page.getByLabel()、frame.getByLabel() 与 locator.getByLabel() 支持表单关联自定义元素的关联标签。HTML 报告和 Trace Viewer 增加 Blink 模式，JUnit 报告支持 addFileAttribute 和 fileRoot，fullProject.workers、fullProject.webServer 与 testInfo.locks 等测试信息也可用。
- ⚠️ **破坏性变更**：locator.waitForFunction() 现在等待 predicate 返回的 promise 后再检查值，异步 predicate resolve 为 false 会继续等待，reject 会使调用失败；aria snapshots 为带 required 或 aria-required="true" 的控件加入 [required]，option 和 optgroup 的可访问名优先使用 label 属性；AI-mode aria snapshots 尽可能相对 document.baseURI 缩短链接并包含 /baseURI；通过 url 添加的 cookie 采用 RFC 6265 默认路径且不含末尾斜杠，如 https://example.com/api/login 生成 /api 而非 /api/，需要特定作用域时应显式设置 path 和 domain。
