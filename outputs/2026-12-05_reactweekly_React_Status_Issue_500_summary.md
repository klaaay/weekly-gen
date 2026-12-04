# [Issue #500: Next.js 16.5 and Storybook 11 — React Status](https://react.statuscode.com/issues/500)

### [Next.js 16.5 | Next.js](https://nextjs.org/blog/next-16-5)

Next.js 16.5 发布，重点提升 Turbopack 生产构建速度与资源效率，支持 `'use cache: remote'` 跨部署复用缓存，并改进 bundle 分析、请求性能诊断和按链接预取；同时引入 Go Route Handlers 与图片优化安全模式等实验能力。

- 🚀 **正式发布**：Next.js 16.5 已发布，可通过 `npx next@canary upgrade --agent=latest` 让编码代理升级，或运行 `npm install next@latest` 手动安装。
- ⚡ **Turbopack 构建**：在 30 核、60 GB 机器上编译 Vercel dashboard，16.5 冷启动编译约 4.2× 更快（183s→44s），峰值内存降低 38%（24.1 GB→15.0 GB），磁盘缓存缩小 14%（2.96 GB→2.56 GB）；完整生产构建冷缓存约 2× 更快（325s→159s），热缓存编译约 2.7× 更快（12.0s→4.4s），其他五个 Vercel 应用峰值内存降低 6%-27%、磁盘缓存最多缩小 23%。
- 🔄 **跨部署缓存**：标记 `'use cache: remote'` 的函数在代码、依赖和环境值未变化时可复用上一部署的缓存条目；Turbopack 会扫描函数及其依赖生成缓存键，无法确定依赖时回退到部署级键，例如动态访问 `process.env[variable]` 或 `parseConfig(process.env)`；条目仍会过期和重新验证。
- 📦 **构建时 Bundle 报告**：`next build --analyze` 可在正常生产构建的编译阶段直接生成 bundle 报告，避免第二次编译，并保证报告中的 JavaScript、CSS 和 source map 与生产部署一致；原有 `npx next analyze --output` 会将报告写入 `.next/diagnostics/analyze`。
- ⚙️ **磁盘缓存清理**：Turbopack 的垃圾回收器在 16.5 中默认启用；缓存随应用规模增长，而不是随改动次数增长，从而在长时间开发会话和反复重建中保持更新速度。
- 🔍 **Request Insights**：在 `next.config.ts` 中启用 `experimental.requestInsights` 后，`next dev` 会在内存中保留最近 500 个请求，DevTools 可查看编译、模块加载、数据获取和渲染耗时；示例中单次 metadata 获取占 3.65 秒请求中的 3.53 秒，编码代理可结合 `next-performance` 和 `next-bundle-optimizer` 分析慢请求。
- 🔗 **按链接预取**：`<Link prefetch="navigation">` 会预取目标页面所有可缓存内容，包括原本被 `await navigation()` 延迟的内容；适用于用户很可能点击的单个链接，例如“Next unread”，进入视口后即预取完整线程。
- 🏢 **CI 自动升级**：`next upgrade --ci` 会创建 GitHub Actions 工作流，可选择只检查安全公告或每个稳定版本，并配置 Codex 或 Claude Code 等托管代理及凭据；工作流每天检查新版本，匹配策略时代理升级应用并打开 PR 供审查。
- 🧪 **Go Route Handlers**：实验性原生 Route Handler 支持从 Go 开始；启用 `experimental.goRoutes` 并安装 Go 1.24+ 后，可在 App Router 中放置 `route.go`，由 Turbopack 编译为在该路由路径提供服务的原生可执行文件，TypeScript 路由仍可共存，修改处理器会自动重新编译。
- 🛡️ **图片优化安全模式**：实验性 `experimental.imgOptSafeMode` 使用内存安全的图片解码器、进程隔离和 Linux seccomp 沙箱，降低处理不可信图片的风险；若部署平台已提供自有图片优化服务（如 Vercel），生产环境可能忽略该选项。

### [Next.js 中的原生语言 | Next.js](https://nextjs.org/blog/native-languages-in-nextjs)

Next.js 16.5 实验性引入原生语言支持，先从 Go 开始：新增 App Router 约定 `route.go`，并启动用 Go 重写 `next start` 服务器的第一阶段。React、TypeScript 和 Node.js 仍是核心，但需要更高性能或更低成本的后端负载可在同一 Next.js 应用内用 Go 编写，避免拆分服务、独立构建部署和跨语言工具链；这延续了 Turbopack、TypeScript 7 类型检查和 React Compiler 等将工具链迁向原生代码的方向。

- 🚀 **实验性原生支持**：Next.js 16.5 开始实验性支持原生语言，首个语言为 Go；目标是让特定后端路由按需使用编译型语言，同时保留现有 Next.js 应用架构，不新增独立服务或部署拓扑。
- 🧩 **route.go 约定**：启用 `experimental.goRoutes` 后，可在 `app/` 任意位置添加 `route.go`，使用 Go 标准库 `net/http`；顶层声明 `GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`HEAD`、`OPTIONS` 函数，未匹配方法返回 405，`HEAD` 回退到 `GET`，`OPTIONS` 自动生成 `Allow` 头。
- ⚙️ **路由与流式**：通过 `r.PathValue` 读取动态段，catch-all 可用 `ParamValues` helper；用 `http.Flusher` 流式响应，用 `r.Context().Done()` 检测客户端断开；同级 `.go` 文件、模块导入和 `go:embed` 可用；`const MaxDuration = 30` 由 Turbopack 静态解析，不执行应用代码。
- ⚡ **编译与缓存**：`next dev` 使用 PATH 中 Go 1.24 或更新版本逐路由编译，Turbopack 跟踪 `route.go`、同级文件、本地包、模块元数据和嵌入资源，只重编修改路由并复用缓存；`next build` 将所有 `route.go` 目录编译成一个共享 Go 可执行文件，`next start` 运行单个进程，生产环境无需 Go，未使用 Go 路由的应用也无需安装 Go。
- 📊 **性能基准**：在 200 请求的生产负载基准中，累计活跃 CPU 时间从 `route.ts` 的 23.412s 降至 `route.go` 的 4.546s，减少 81%，超过 5 倍改善。
- 🔄 **next start 重写**：使用 `--experimental-new-server` 可试用 Go 版 `next start`；它持有公共端口和路由表，将匹配的 Go 请求直接交给 Go、不经 Node.js，其余 React 渲染及 TS/JS 路由转发给 Node.js。早期 benchmark 中 `route.go` 端点吞吐从 5,956 提升到 25,818 req/s，p99 延迟降低 59%，每请求 CPU 降低 37%。
- ⚠️ **第一阶段边界**：目前优先保证与现有 `next start` 行为一致；由 Node.js 处理的 `route.ts`、动态页面和 `public/` 资源仍会经过额外代理跳转。目标是完全用 Go 重写 `next start`，接管路由、静态资源、ISR 和缓存。
- 🌐 **自托管与适配器**：`route.go` 和 Go 版 `next start` 支持 `next start` 与 `output: 'standalone'`，standalone 构建会保留编译后 Go 可执行文件权限，生产环境无需 Go 工具链；基于 16.2 稳定的 Adapter API 设计原生运行时支持，让托管商可原生运行 `route.go`，但确切契约尚未决定，将在 `route.go` 转稳定前确定。
- 🛠️ **启用与限制**：在 `next.config.ts` 设置 `experimental.goRoutes: true`，并在 PATH 安装 Go 1.24+；当前仅支持 Turbopack，不支持 Webpack；Go 路由始终动态执行，不支持 ISR、`generateStaticParams` 或 `output: 'export'`；React 渲染、Server Actions 和 TS/JS 路由仍在 Node.js；构建以 CGO 禁用方式面向构建主机的 OS 和架构。
- 🔮 **后续计划**：计划将原生支持扩展至 Rust 等更多语言，继续用 Go 重写 `next start`，并最终确定 Adapters API 的原生运行时契约。

### [即将发布的 Next.js 十二月安全版本 | Next.js](https://nextjs.org/blog/upcoming-nextjs-security-release-december-2026)

Next.js 计划于 2026 年 12 月 15 日（周二）进行例行安全版本发布，提前公布是为了让团队有充足时间规划升级。本次将修复 Next.js 中 8 个高危、1 个中危和 1 个低危漏洞，并同时修复 Vercel 的 Next.js 集成中的 1 个中危漏洞。由于预计 12 月 2 日发布 Next.js 16.5.0，安全补丁将落在 16.5.x 版本线上；因此官方此次提供两周预告，而不是通常的一周。

- 🗓️ **发布时间**：安全版本定于 2026 年 12 月 15 日周二发布，提前预告方便团队安排升级和测试。
- ⚠️ **漏洞数量与等级**：本次涉及 Next.js 的 8 个高危、1 个中危和 1 个低危漏洞，另有 Vercel 的 Next.js 集成中的 1 个中危漏洞。
- 🔄 **补丁版本线**：Next.js 16.5.0 预计于 2026 年 12 月 2 日周三发布，因此安全补丁将位于 16.5.x 版本线，符合既有发布流程。
- 📝 **公告内容**：完整安全公告将与版本同步发布，包含影响范围、受影响版本和升级说明；官方建议补丁可用后尽快升级。
- 🛡️ **安全项目**：Next.js 等开源框架的安全工作通过 Vercel Open Source Bug Bounty 与安全研究者合作推进，相关问题可联系 security@vercel.com。

### [在AI时代成功求职 | Master.dev](https://master.dev/courses/getting-a-job-v4/?utm_source=email&utm_medium=reactstatus&utm_content=gettingajobcooper)

Vets Who Code 的 Jerome Hardaway 发布《Job Hunting in the Age of AI》v4，课程时长 3 小时 1 分钟，围绕 AI 时代软件工程师求职，提出用 JobHunt 工具包基于真实岗位数据对简历、LinkedIn、GitHub 和作品集进行评分与改进，并覆盖 ATS、AI 面试、求职漏斗分析和 offer 谈判。它把求职视为数据驱动的工程项目，强调可验证的技能证据、可量化影响和持续迭代，而非海投或堆砌关键词。

- 🚀 **课程发布**：课程于 2026 年 11 月 20 日发布，时长 3 小时 1 分钟，评分 4.8，归入 Beginner 学习路径；面向软件工程师，也适用于更广泛求职者，提供从简历到谈判的系统方法。
- 🛠️ **工具包**：JobHunt 工具包（`ai-era-job-kit`）可安装并运行评分命令，对简历、LinkedIn、GitHub 和作品集给出机器可读性与人类可读性分数，帮助定位改进项。
- 🔄 **岗位演变**：课程认为 AI 不会让软件工程职业消失，而是催生 AI engineer、AI agent engineer、ML engineer、design engineer 等角色，并讲解传统开发者如何转向这些方向。
- 📝 **简历与ATS**：建议按 ATS 规则及 O*NET、Bureau of Labor Statistics 数据评估技能，把综合简历裁成岗位定制版本，量化影响，妥善呈现保密工作，并将职位描述中的要求逐项映射到可信证据；只写能经得起追问的技能，避免不支持的关键词、隐藏文本和夸大表述。
- 📦 **作品集与GitHub**：个人作品集应作为单一事实来源；GitHub 要像面向用户的成品，只置顶文档完善、可运行的项目，README 包含安装、测试、评估和关键决策说明，最好有真实用户、可量化结果和持续改进。
- 🔗 **LinkedIn定位**：LinkedIn 主要作为职业信号、作品集和社交网络，而非投递主渠道；建议通过 Dice 或公司官网定向申请，并让 headline、技能、经历、项目和作品集与目标岗位一致，补充认证和管理者推荐。
- 🧠 **AI面试**：AI 面试官可能按招聘方评分表分析转录文本，关注停顿、填充词、简历证据和答案质量；因残疾歧视顾虑，通常不评估面部表情、性格或情绪。应练习简洁、基于证据的 STAR-L 回答，用模拟转录和 AI 学习指南准备，确保简历每行都能被追问。
- 📊 **求职漏斗**：AI 适合做定向职位研究、面试准备、模拟面试和作品集推广，不宜用于海量投递；同时追踪申请、面试阶段、响应时间、简历版本和结果，做求职漏斗分析，定位卡点并安排后续准备。
- 💬 **录用谈判**：收到 offer 后先要求 48 小时决策时间，并坚持拿到书面 offer；谈判和比较时重点看 base salary、signing bonus、equity 与风险。
- 🎯 **初级建议**：初级开发者可在 AI enablement、文档、培训和改进研发流程中寻找机会；入门要求已超出写代码，还需理解系统设计、SDLC、沟通以及如何与 AI 有效协作，并把职业成长视为长期持续学习。

### [NitroUI 将 React 搬上 UI 线程](https://www.callstack.com/blog/nitroui-puts-react-on-the-ui-thread)

Callstack 与 Margelo 于 2026 年 12 月 1 日发布开源框架 NitroUI，用 React 和 TypeScript 构建原生 iOS/Android 应用。它并非 React Native，而是让 JavaScript 运行在 UI 线程并同步渲染 UIKit 与 Android 视图，试图在保留 React 开发体验的同时消除跨层异步开销；框架基于 Nitro Modules 从零构建，现有库可经少量修改迁移，并已出现首批应用尝试。

- 🚀 **正式发布**：NitroUI 是面向原生 iOS/Android 的开源框架，使用 React 与 TypeScript，一套代码同时运行在 iOS 和 Android，底层对应 Swift 与 Kotlin；这是 Margelo 于 9 月加入 Callstack 后双方以同一团队打造的首个框架。
- 🧭 **架构定位**：NitroUI 不是 React Native，拥有自己的渲染器、运行时和原生层；由于把 React 放到 UI 线程会改变渲染器及其下方原生层，团队选择从零构建，而非向现有框架提交改动，React Native 及其相关工作仍会继续。
- 🧩 **UI 线程渲染**：组件、hooks 和状态沿用 React 写法，NitroUI 将其映射为平台视图；React 在 UI 线程完成渲染和提交，视图在同一帧更新，没有需要等待的异步渲染过程，原生代码可调用 JavaScript 并在同一帧使用结果。
- 🛠️ **Nitro 基础**：NitroUI 构建在自 2024 年开发的 Nitro Modules 之上，该生态每周下载量超过 400 万；现有 Nitro Modules 在升级到 Nitro V1 后只需少量修改即可工作，依赖的 Nitro 库可随之迁移。
- ⚙️ **Static Hermes**：发布构建使用 Static Hermes 将 React、其 reconciler 和 NitroUI 渲染器编译为原生代码，并通过 FFI 调用布局引擎 SH Unit；应用代码以 Hermes 字节码加载，从而支持 fast-refresh 和 OTA 更新，也是启动较快的重要原因。
- ⚡ **同步收益**：同步渲染使回收列表单元在同一帧完成填充和绘制，长列表滚动不出现空白行，受控文本输入始终同步；保存文件后改动立即到达设备，无需原生重建，保留 TypeScript 的快速反馈优势。
- 🔄 **迁移路径**：可按流程逐步迁移，组件、hooks、状态、服务和现有原生代码可保留，只改与 React Native 宿主绑定的部分；可从现有原生应用中的一个屏幕开始，完整 brownfield 支持仍在推进，签名、能力和发布流水线继续留在 Xcode 与 Gradle，CLI 跟踪原生版本并在升级需要时指向迁移指南。
- 📦 **生态与限制**：存储、SQLite、网络和导航目前可用，原生组件仍在扩充，并提供技能与文档帮助开发者或代理在数分钟内迁移模块；Web 支持已规划但无日期，包体积和内存数据尚未公布，团队可先测量自有应用。
- 🧪 **首批采用**：T3 Code 团队正在内部测试 NitroUI 作为潜在替代方案；Catalin Miron 用它构建含上拉详情、带视差的遮罩分页、共享元素过渡和 Metal 着色器效果的电影浏览器；Kiryl Ziusko 用 JavaScript 编写插值器并由原生代码同步调用，实现 Android 原生返回手势；Hur Ali 在未改动其余 Swift 代码的情况下用 NitroUI 重建了 Mastodon iOS 应用的 Hashtags 屏幕。
- 💻 **快速上手**：可通过 `bunx create-nitro-ui@latest MyApp` 创建项目，进入目录后运行 `bun run start`；文档位于 `nitro-ui.com`，代码仓库为 `github.com/margelo/nitro-ui`。

### [拉取请求 · react/react · GitHub](https://github.com/react/react/pulls?q=is%3Apr+author%3Agaearon+created%3A%3E%3D2026-12-01)

2026 年 12 月 2 日至 4 日，React 仓库中由 gaearon 创建的一批 PR 集中处理并发渲染与 Suspense/Activity 的边界问题，涉及隐藏树更新丢失、SuspenseList 行显示、图片 reveal、上下文传播以及 Flight 序列化错误；筛选结果为 18 个 PR，其中 12 个开放、6 个关闭，已合并的 #38514 和 #38513 分别修复嵌套 fallback 卡住和 Activity 无已提交 transition 的 reveal，其余多数仍处于开放状态，并非正式发布说明。

- 🗓️ **筛选结果**：筛选条件为 is:pr author:gaearon created:>=2026-12-01，共 18 个结果，其中 12 个开放、6 个关闭，创建日期集中在 2026 年 12 月 2 日至 4 日。
- ✅ **已合并修复**：#38514 已合并，修复嵌套 fallback 挂起时外层 boundary 卡在 fallback 的问题。
- ✅ **Activity 修复**：#38513 已合并，修复 Activity 在没有已提交 transition 的情况下被 reveal 的问题。
- 🐛 **隐藏树更新**：多个开放 PR 针对隐藏树更新被跳过、丢失或回滚：#38529 组件 bail out 后更新丢失或回滚，#38531 lane entangled 时更新被跳过，#38533 即将隐藏的树更新被当作 base update，#38550 lane 再次更新时更新被跳过，#38517 reveal 时 boundary suspend 导致更新丢失。
- 🧩 **SuspenseList**：#38535 修复 SuspenseList 在 bail out 后再次渲染当前行，#38552 修复等待图片的行永不显示。
- 🐛 **图片与显示**：#38553 修复 reveal 未等待重新渲染的图片，#38551 修复隐藏 boundary 等待图片时出现无限渲染。
- 🧩 **上下文与子节点**：#38547 修复延迟渲染的内容漏掉 context change，#38541 修复删除一个子节点后树被隐藏导致 children 丢失。
- 🛠️ **Flight 错误栈**：#38507 是开放 PR，针对无法序列化的值在错误处理中触发栈溢出提出修复，涉及 Flight。

### [发布 shadcn@4.24.0 · shadcn-ui/ui · GitHub](https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.24.0)

12 月 3 日，shadcn 发布 shadcn@4.24.0，自上一版本以来合入 24 个提交；该版本新增 `ui-sdk` 作为 `init`、`add` 和 presets 的基础选项，并将 `@shadcn/registry` 更新至 `0.3.0`。

- 🚀 **正式发布**：shadcn@4.24.0 发布，包含 24 个提交，面向 shadcn CLI 及相关工作流用户。
- 🧩 **新增基础选项**：在 `init`、`add` 和 presets 中新增 `ui-sdk` 作为基础选项。
- 📦 **依赖更新**：更新依赖 `@shadcn/registry@0.3.0`。

### [Storybook 11](https://storybook.js.org/blog/storybook-11/)

Storybook 11 正式发布，将重点转向 agent experience，使编码代理能够读取组件、文档与故事上下文，编写并测试故事，再把变更集中交给人工评审；同时通过无头 CLI、类型安全和 docgen 等能力，把 Storybook 扩展为人与 agent 共享的 UI 工作台。

- 🚀 **正式发布**：Storybook 11 面向编码代理强化工作流，升级命令为 `npx storybook@latest upgrade`，新项目可用 `npm create storybook@latest` 安装；多数破坏性变更和可选升级由 automigrations 处理，并提示必须手工修改的部分。
- 🧩 **官方 skills**：提供 `component-docs`、`write-stories`、`test-stories`、`ui-review` 等 skill：先读取组件类型、API 和故事示例，再为表单等 UI 捕获状态与交互行为，随后在真实浏览器运行组件测试和可访问性检查，最后汇总变更供人工评审；新项目自动安装，升级项目会提示安装，也可从 skills.sh 及 Claude Code、Codex 插件获取；与 MCP server 不同，使用这些 skills 无需先自行启动 Storybook，MCP server 仍受支持。
- 🛠️ **无头 CLI**：新增 `storybook tools` 命令，例如 `npx storybook tools docs list` 和 `npx storybook tools docs show --id your-component-id`；CLI 仅在需要浏览器时连接 Storybook dev server，许多操作近乎即时，可组合出自定义 skills、脚本和 UI 工具，并便于基于 git worktree 的并行 agent 工作流。
- 🛡️ **类型安全故事**：CSF 4 采用 factory function 模式，提升类型安全并减少样板代码，首次允许 addon 扩展类型 schema，例如在 meta 中配置 a11y 参数时获得完整类型且无需类型断言；升级可运行 `npx storybook automigrate csf-factories`，支持逐文件或全项目迁移，旧版 CSF 仍受支持。
- 📚 **Agent-ready docgen**：docgen 已支持 React、Vue、Angular、Web Components 和 Svelte，社区框架 Astro 也已加入；Storybook 保持开源和开放格式（MDX、CSF），组件文档与故事不被锁定在专有工具中。
- ⚡ **包与上下文提速**：Storybook 11 的包体积缩小 29%，上下文交付相比 v10 最高快 19 倍，为 agent 读取组件信息提供更低成本、更快反馈。
- 🔍 **UI 评审页**：新增 UI review page，可一次查看 agent 改动涉及的所有 UI 状态；变更会分组和摘要，点击任意故事仍可进入完整 Storybook 视图并使用工具栏和 addon 面板。
- 📊 **基准结果**：基于 650 次运行、Opus 5 和不同设计系统场景的基准显示，使用 Storybook skills 时组件复用错误约 4%，无 skills 的对照组约 8%，错误率约减半。
- 🔮 **后续路线**：下一步包括优化 Context 的故事与文档结构以平衡 agent 速度、token 成本和输出质量；增强 Validation，让 agent 无头探索组件并获取 DOM、CSS、可访问性树和图像快照；React Native 是 Storybook 2026 年最热框架，周 npm 下载自年初增长 350%，11.x 将把官方 tools 和 skills 带到 React Native，并扩展功能与可访问性测试，配合 Chromatic 的 React Native 视觉测试。
- 🌐 **社区生态**：社区项目包括 Storybook Astro，支持 `.astro` 组件、Astro islands 和完整 skills 工作流；WebStorm Storybook Connect 可浏览搜索故事、跳转源码、同步选择，并用集成 skills 找出缺少故事的组件；Swatchbook 可将 DTCG 格式 token 文件转为交互式 Storybook 文档。

### [Component Story Format (CSF) | Storybook 文档](https://storybook.js.org/docs/writing-stories/csf)

Storybook 的 Component Story Format（CSF）用于标准化、类型安全地定义组件元数据和 story 行为，最新版本 CSF 4 通过 definePreview、preview.meta 和 meta.story 将预览配置与 story 文件纳入统一类型上下文，meta 不再需要默认导出，同时保留注解继承、覆盖和非 story 导出控制等机制。

- 🧩 **文件结构**：CSF 包含两类文件：preview 文件通常位于 .storybook 目录，命名为 preview.js|jsx 或 preview.ts|tsx，承载 decorators、parameters、addons 等全局配置；story 文件通常以 .stories.js|jsx、.stories.ts|tsx 或 .stories.svelte 结尾，定义组件 meta 和具体 stories。
- 🚀 **CSF 4 入口**：CSF 4 的 preview 配置通过从 @storybook/your-framework 引入的 definePreview 创建，preview 文件必须默认导出一个 preview 对象，并在该文件和消费它的 story 文件中提供类型安全。
- ⚙️ **meta 与 story**：CSF 4 使用 preview.meta 创建 meta，且不需要导出 meta；每个 story 使用 meta.story 创建并自动继承类型安全。CSF 3 及更早版本要求默认导出 meta。
- 🔄 **注解覆盖**：常见注解包括 args、parameters、decorators、play 和 tags，可在 preview、meta、story 层级定义；story 级注解会覆盖或合并 meta 级注解，meta 级再覆盖或合并 preview 级注解。
- 🎨 **命名规则**：story 的导出标识符会转换为类似 Lodash startCase 的显示名，例如 someName 变为 Some Name，someName1234 变为 Some Name 1 2 3 4；建议导出名以大写字母开头，也可用 name 属性自定义显示名并保留稳定的 Story ID。
- 🛠️ **自定义 render**：默认情况下 Storybook 用 meta 中的 component 决定渲染组件，并把 args 作为 props 或 attributes 传入；render 函数可覆盖该行为，args 是 render 的第一个参数，可在 meta 级应用于所有 story，也可在单个 story 上单独指定。
- 🔍 **非 story 导出**：meta 可配置 includeStories 和 excludeStories，值为字符串数组或正则表达式；例如 includeStories: ['SimpleStory', 'ComplexStory'] 与 excludeStories: /.*Data$/ 可过滤非 story 导出，遵循大写导出名时推荐 includeStories: /^[A-Z]/。
- ✅ **兼容性**：Storybook 将继续支持 CSF 1、CSF 2 和 CSF 3，均未弃用；CSF 4 可与旧格式共存，但不能在同一文件中混用，迁移可参考升级指南。
- 🧪 **类型与文档**：preview.type 可为 story 的 args 指定自定义类型，meta.type 可针对单个 story 指定；MDX 文档中的 doc blocks 无需改动即可支持 CSF 4。

### [Storybook 11 迁移指南 | Storybook docs](https://storybook.js.org/docs/releases/migration-guide)

Storybook 11 面向 React、Vue、Angular、Web Components 和 Svelte 提供 agent-ready 能力，并发布从 10.x 升级的迁移指南。升级前需满足更高运行时和工具链版本，升级命令会处理大部分配置，但旧版本项目、被移除能力和部分手动配置仍需按指南迁移。

- 🚀 **升级路径**：Storybook 11 只支持从 10.x 升级；更旧版本必须先升级到 Storybook 10，再按本指南升级，否则不会包含早期版本的 automigrations，旧配置会保持原样并导致项目不可用。升级命令为 `npx storybook@next upgrade`。
- ⚙️ **最低版本**：升级前需满足 Node.js 22.12、TypeScript 5.9 或 6.x、Vite 6.3、Webpack 5.101、Vitest 4.0、React 18、Preact 10.9.0、Next.js 15、Angular 21、SvelteKit 3；Storybook UI 要求 Chrome 147、Edge 150、Firefox 152、Safari 26.5。
- 📦 **TypeScript 依赖**：`typescript` 成为 React、Vue 3、Svelte、Web Components renderer/framework 的必需 peer dependency，JavaScript 项目也会安装；服务端 docgen 用 TypeScript 读取 JSDoc 和类型。TypeScript 7.0 缺少 Storybook 使用的编译器 API，因此需 TypeScript 5.9 或 6.x，可用 `npx storybook@next automigrate typescript-dependency` 添加 `typescript@^6`。
- ⚠️ **移除支持**：不再支持 Create React App preset、Yarn Plug'n'Play 和 `@storybook/test-runner`；CRA 改用 `@storybook/react-vite`，Yarn PnP 设 `nodeLinker: node-modules`，test runner 迁移到 `addon-vitest`（Webpack 项目先转 Vite）。导入 `storybook/internal/babel` 的社区 addon/builder 需等待适配，受阻时建议继续使用 10.x。
- 🧩 **自动迁移**：升级会查找仓库中的 Storybook 项目、检查阻塞要求、更新依赖并运行 automigrations，例如 `addon-svelte-csf-to-core`、`argtypes-default-value`、`component-subtitle`、`docgen-server`、`globaltypes-default-value`、`typescript-dependency`、`vitest-setup-file`。无法安全修改文件时会停止并给出手动说明，受影响文件列在 `automigrations-summary.md`。
- 🧠 **服务端 docgen**：服务端 docgen 默认开启，用 TypeScript 编译器 API 在服务端读取组件 props，生成 manifests、Controls、story snippets 和 code panels；覆盖 React、Vue、Svelte、Angular、Web Components 的多个 Vite/Next 框架，并取代 React 的 `typescript.reactDocgen` 和 Vue 的 `framework.options.docgen`。React 不再读取 `propTypes`，Web Components 的事件、slot、part argTypes 增加后缀，Svelte 的 snippet 和 callback props 移入 slots/events；builder docgen 已弃用，可用 `features.docgenServer: false` 临时保留。
- 🔄 **默认行为**：`storybook dev` 不再自动打开浏览器，只打印本地 URL，需加 `--open`；安装 `@storybook/addon-docs` 后 Code panel 默认开启，可用 `parameters.docs.codePanel: false` 隐藏；change detection 和 agentic review 始终开启；独立 MDX 文档页改为单个 sidebar entry。
- 🛠️ **配置迁移**：需移除 `--preview-url` 和 `--force-build-preview`；跨非 localhost 源嵌入或组合 `storybook dev` 时改用构建版 Storybook，或设置 `security.insecureRemoteIframeEmbed` 和 `security.insecureIframeMessaging`；`storybook ai setup` 改为 `storybook skills setup`；删除 `framework.options.legacyRootApi` 和 `features.legacyDecoratorFileOrder`；viewport 默认值改用 `initialGlobals.viewport.value`，`sidebar.filters` 改用 `hideFromSidebar` 或 `setFilter`。
- 💻 **故事与测试迁移**：从 story context 读取 `argTypes` 会报错，应改读 `args`；`kind`、`story` 改用 `title`、`name`；`Story.story` 上的 annotations 移到 story 本身；Flow 语法需转为 TypeScript/JavaScript；Vitest setup 中的 `setProjectAnnotations` 调用移到 `.storybook/preview`；`mockChannel` 改用 `storybook/internal/channels` 的 `new Channel({})`；`ExternalDocs` 改为 Storybook 渲染的 MDX。
- 🌐 **Next 与 Angular**：Next.js Webpack 项目中 story/component 导入 `path`、`url` 等 Node 内置模块会使 `storybook build` 报 `Module not found`，需移除导入或在 `webpackFinal` 加浏览器 polyfill；Angular 的 `@storybook/angular-vite` 不再自动转换 `BrowserAnimationsModule` 和 `NoopAnimationsModule`，需在 `applicationConfig` decorator 的 `providers` 中添加 `provideAnimations()` 或 `provideNoopAnimations()`。
- 🎨 **Svelte 与 Web Components**：Svelte CSF 仅支持 `defineMeta`（Svelte CSF 3）或 `preview.meta`（Svelte CSF 4），使用 `<Meta>`、`<Template>`、`let:args` 或 `<Story>` 的 `id`、`autodocs`、`source` 需手动迁移；SvelteKit 3 用 `$app/state` 替代 `$app/stores`，`parameters.sveltekit_experimental` 删除，mock 改在 `beforeEach` 配置。Web Components 需给事件、slot、CSS part 的 argTypes key 加类别后缀，例如 `my-change-event`；无 `render` 的 story 不再自动记录事件，需为事件传 `fn()`；使用 `@wc-toolkit/storybook-helpers` 的项目应移除该依赖。
- 🔮 **可选迁移**：可选迁移包括用 `npx storybook automigrate csf-factories` 将 CSF 3 升到 CSF 4（Storybook 11 推荐格式），将已弃用的 `@storybook/nextjs` Webpack 框架迁到 `@storybook/nextjs-vite`（需自行把 `webpackFinal` 移到 `viteFinal`，并给直接导入的 `.md` 加 `?raw`），以及用 `framework.options.customElementsManifest` 替代 `setCustomElementsManifest()` 和 `setCustomElements()`。
- 🧭 **新项目与排障**：新项目可用 `npm create storybook@next` 自动识别 renderer、builder 或 meta-framework 并配置；升级后出错可运行 `doctor`、改用 `build` 查看更清晰错误、查完整迁移说明和 GitHub issues，或二分 Storybook 预发布版本定位问题。

### [为什么我们加倍投入单一代码库：Zalando 基于 React Native 的移动应用](https://engineering.zalando.com/posts/2026/11/doubling-down-on-one-codebase.html)

Zalando 正把 Android、iOS 以及后续 Web 收敛到 React Native 与自研 Rendering Engine 的单代码库：每个平台约 100 个屏幕中超过 90% 已迁移，iOS 和 Android 共享代码，并通过 OTA 每 1-2 周发布 JavaScript 更新，迁移按屏幕以功能开关和 A/B 测试推进。文章解释了在 AI 编码代理降低多端重复实现成本后仍加倍投入的原因，包括 OTA 时效、既有框架能力、跨端一致性和代理上下文复用，同时披露核心加适配器架构、PDP 性能优化、迁移期双栈桥接成本与外部依赖风险。

- 🚀 **迁移进展**：约每平台 100 个屏幕中超过 90% 运行在 React Native 和 Rendering Engine 上，iOS 与 Android 共享一代码库，Web 仍独立；迁移屏 crash-free session 超过 99.95%；新 PDP 的 p90 Meaningful Render Time 经优化后 iOS 提升约 10%，Android 提升约 36%。
- ⚡ **OTA战略价值**：React Native 将客户交互主要放在 JavaScript 层，可绕过 App/Play Store 发布替换；当前 OTA 每 1-2 周覆盖最新 App 版本设备，目标缩短到几天；相比原生每两周发布后还需 1-1.5 周触达 80% 活跃用户，OTA 后台下载并在下次启动生效，多数设备几天内可用。
- 🧩 **既有框架与一致性**：Rendering Engine 已支撑约 90% 的 Zalando Web 页面，App 复用其后端驱动页面组合、数据查询和错误处理能力；同一 renderer 和 trait 逻辑处理尺寸颜色选择、实验和错误，平台差异需有意设计；tracking 内建到 renderer 后，同一事件在 iOS、Android 及未来 Web 上定义一致，丰富上下文由服务端补充。
- 🧠 **AI代理因素**：AI 让写代码更便宜，但每多一个代码库仍要分别实现、审查、测试和同步；规范驱动开发下，一份规范对应一个代码库只需一次实现审查，对应三个代码库则有三套实现、测试和漂移风险；三套架构还需分别维护技能、MCP server 和文档，增加 token 与审查成本。
- 🛠️ **核心加适配器**：重构方向是 Rendering Engine core 只保留平台无关逻辑，负责按 entity 选择 renderer、带数据渲染并构建屏幕；trait 声明状态和动作，core 以不可变状态更新并只重渲染受影响 renderer，按屏幕进出暂停、恢复或释放订阅；平台相关能力移入 adapter，Web 有服务端流式与纯浏览器 adapter，移动端 React Native adapter 处理原生桥、深链和 App 生命周期，tracking、实验和可观测性成为插件。
- 🎨 **ZDS与跨端复用**：移动端使用 Zalando Design System 的跨平台组件库，内置可访问性和主题，并复用与 Web、原生库相同的 design tokens；组件随 App 的 JavaScript 发布，修复可通过 OTA 到达客户；内部电商 showcase 已用一套代码运行在 Next.js、Vite、Expo 和 Node 服务器上，并作为跨平台契约测试提前发现破坏性变更。
- 📦 **OTA工程实现**：Zalando 自建并自托管 OTA：CI/CD 打包 JavaScript，发布元数据写入 DynamoDB，资产放 S3 并由 CDN 分发，设备按操作系统、发布渠道和原生 App 版本调用检查更新 API；为控制流量成本，用基于 bsdiff 的自研工具生成 bundle 差分补丁，提供 Kotlin、Swift、React Native 和 Node.js 绑定，设备只下载 delta；响应签名校验后应用，灰度按渠道和原生版本递增，加载失败回退上一可用 bundle。
- 📊 **PDP性能优化**：PDP 以 Meaningful Render Time、每屏内存和滚动 FPS 对比原生版本；发现 OpenTelemetry span 每次同步跨原生桥，单页约 100 个 span，移除重复同步桥调用后 Android 每屏开销约 6ms 降至 0.5ms，iOS 约 3ms 降至 0.04ms；tracking 和查询未压缩且 tracking payload 有时最大；颜色切换曾触发整页导航而原生为原地更新；OOM 上升后为 Rendering Engine 增加 GC，在屏幕离开导航栈时释放状态和缓存。
- ⚙️ **框架级优化**：trait store 的订阅查找改为常数时间后，PDP 暂停和恢复订阅约快 35 倍，商品列表 trait store 操作约 9ms 降至 0.05ms；renderer 仅在输入变化时重解析 children，子 renderer 并入父数据请求，导航事件处理不再随监听屏幕增多而变慢；仅加载当前 locale 翻译使 Android JavaScript 启动时间降低 30-40%。
- ⚠️ **迁移代价与外部依赖**：为不暂停功能开发，迁移期长期采用 brownfield 嵌入，App 暂存两套 HTTP 栈和两套导航系统，React Native 与原生桥接需同时维护 TypeScript、Swift、Kotlin 契约，边缘案例常在两端连接后才暴露；快速上线时在 Web 基础上叠加 App 支持导致路径缠绕和跨平台回归；外部依赖不可控，如 React Native 0.84 后 Hermes 在 iOS 多约 100MB 内存，需等待后续 React Native 版本修复。
- 🔮 **下一步**：后续完成 standalone React Native app shell 以移除 brownfield 胶水，推进 Web、Android、iOS 单代码库和适配平板、横屏手机、折叠屏的响应式布局，推出内置 tracking，并把 OTA 从每 1-2 周缩短到每几天；App 启动、导航、构建发布和贴近设备能力仍由原生工程师负责。

### [安全区域的问题 | React Navigation](https://reactnavigation.org/blog/2026/11/28/problem-of-safe-areas/)

React Navigation 核心团队梳理了安全区域处理从 iOS 状态栏、iPhone X 刘海到 Android display cutout 的演进，指出 react-native-safe-area-context 的 SafeAreaProvider 与 useSafeAreaInsets 在 iPadOS 窗口模式和 iPhone Duo 等新形态下不够用，转而基于 iOS 的 UIView.LayoutRegion 与 Android 的 WindowInsets 设计 LayoutRegionView、WindowInsetsView 和 OverlayInsetsProvider，并计划与 React Native Screens 合作统一 SafeAreaView。

- 🗓️ **历史演进**：从 2015 年仅需处理 iOS 状态栏，到 React Native 0.20 的 StatusBar translucent、0.23 的 StatusBar.currentHeight、0.48 的 contentInsetAdjustmentBehavior、0.50 的 SafeAreaView（仅 iOS 11+），再到 2017 iPhone X 与 2018 Android 刘海/挖孔/display cutouts，安全区域问题持续扩张。
- 🧩 **现有方案与不足**：react-native-safe-area-context 于 2019 年发布，统一 Android/iOS，提供相对于 SafeAreaProvider 的 insets 和 useSafeAreaInsets hook，React Navigation 5 起采用；但 SafeAreaProvider 通常只在根部渲染，屏幕做 transform 动画时仍可能出现跳变或错误 insets。
- 📱 **iPadOS 窗口模式**：2025 年 iPadOS 加入窗口模式，窗口控件（traffic light 按钮）和可自由缩放使安全区不会自动避让；新增 cornerAdaptation 处理圆角与窗口控件。开发 React Navigation 8 时，主要受影响的是 header 左侧和左侧 drawer 的可滚动内容。
- ⚙️ **临时组件机制**：为 iPad 场景试验 UNSTABLE_CornerInset，要求动态响应侧栏/永久 drawer 的显示隐藏，并在 push 等动画期间保持稳定；实现上渲染同 bounds 但附着窗口的隐藏视图，采用 UIKit 为该视图报告的 insets，并监听屏幕 transitionEnd 与窗口 resize 重新计算。该实现可用但不理想，且后来与 safeArea 能力重叠。
- 🌐 **iPhone Duo 挑战**：2026 年 Apple 宣布 iPhone Duo，状态栏位于屏幕右侧且 UI 控件可放入状态栏区域；为避免被状态栏遮挡，团队先看 UIView.ReservedRegion，因过于底层转向 UIView.LayoutRegion，并决定完整支持 bar、margins、safeArea、readableContent，而不只 bar。
- 🛠️ **iOS 组件**：LayoutRegionView 基于 iOS 的 UIView.LayoutRegion，支持 cornerAdaptation 及 bar、margins、safeArea、readableContent 区域；示例使用 `region` 为 `safeArea`、`cornerAdaptation` 为 `horizontal`，`edges` 的 `top`/`start` 为 `additive`。
- 📦 **Android 组件**：WindowInsetsView 基于 Android 的 WindowInsets，支持 systemBars、statusBars、navigationBars、captionBar、displayCutout、ime、systemGestures、mandatorySystemGestures、tappableElement insets；示例指定 `types` 为 `systemBars`/`displayCutout`，`edges` 的 `top`/`bottom` 为 `additive`。
- 🎯 **自动化要求**：两个组件都接受 `edges` 控制哪些边应用 padding，以及 `additive`（叠加 style padding）或 `maximum`（取 inset 与 padding 最大值）策略，并通过 `onInsetsChange` 暴露实际 inset 值；团队还要求 insets 自动反映视图位置、在 transform 动画中稳定、在 scroll view 内工作、包含半透明 header/tab bar 区域且允许提供自定义 insets。
- 🔗 **OverlayInsetsProvider**：为统一 iOS additionalSafeAreaInsets 与 Android 无对应 header/tab bar inset 的问题，新增 `custom` inset 类型和 OverlayInsetsProvider；它接收如 `top` 为 `headerHeight`、`bottom` 为 `tabBarHeight` 的 insets，为 overlay 提供 inset。与 SafeAreaProvider 不同，inset 仍取决于组件自身所在位置，而非 Provider 被遮挡的位置。
- 🔄 **API 影响**：useHeaderHeight 与 useBottomTabBarHeight 耦合 header/tab bar，且不适用于高度未知的 native header，其他屏幕边仍需单独处理安全区；新组件同时适用于 native/custom UI 与状态栏/刘海，并让 `ScrollView` 的 `contentInsetAdjustmentBehavior` 设为 `automatic` 时可配合自定义 header/tab bar 和 JS-only navigators。Android `FlatList` 无法包裹内容，可能用 ListHeaderComponent/ListFooterComponent；理想 API 是 React Native 支持 CSS `env()`，可结合 `calc()`/`max()`。
- 🔮 **未来计划**：React Native Screens 团队也在为 iOS/Android 开发 SafeAreaView，但不覆盖全部场景；团队计划把 LayoutRegionView/WindowInsetsView 方案移植到 React Native Screens，形成统一安全区域处理，SafeAreaView 可作为二者的上层抽象。

### [React Navigation](https://reactnavigation.org/)

React Navigation 官网介绍了这一面向 React Native 与 Web 应用的路由和导航库的核心能力：内置导航器可开箱即用，组件按 iOS 和 Android 平台呈现原生观感与手势动画，同时支持在 JavaScript 层深度定制和逐层扩展；页面还提供 7.x、8.x 及更早版本文档，并链接到「React Navigation 8.0 - July Progress Report」，但所给正文未展开该报告的版本细节。

- 🧩 **核心定位**：React Navigation 为 React Native 和 Web 应用提供路由与导航，文档覆盖 8.x、7.x 以及 6.x 至 1.x 多个版本。
- 🚀 **开箱即用**：内置导航器让开发者快速起步，组件针对 iOS 和 Android 构建，提供平台特定的外观、流畅动画和手势。
- 🎨 **完全可定制**：只要会用 JavaScript 编写应用，就可以定制 React Navigation 的任意部分。
- 🛠️ **分层可扩展**：平台在每一层都可扩展，开发者可以编写自己的导航器，甚至替换面向用户的 API。
- 🏢 **社区支持**：项目依赖社区支持，致谢 Software Mansion、Callstack、Expo 以及贡献者和赞助者，并鼓励通过赞助支持项目。
- 📝 **8.0 进展**：首页链接到「React Navigation 8.0 - July Progress Report」，但当前正文未包含该报告的具体发布内容或变更说明。

### [React 热爱 Web Components（大多数情况下）](https://marmelab.com/blog/2026/12/03/react-loves-web-components-mostly.html)

React 19 全面支持自定义元素后，Custom Elements Everywhere 评分达到 100%，作者通过九个实验在 Chrome 和 Firefox 中验证 Web Components 在 React 19 应用中的互操作。结论是 props、重渲染、表单、打包和移动等场景基本可用，可作为跨框架设计系统方案；但自定义事件命名、元素注册顺序和 SSR 仍是主要风险，需要按场景谨慎采用。

- 🚀 **全面支持**：React 19 补齐自定义元素支持，测试套件评分从长期垫底升至 100%。作者用带生命周期日志的元素和视频播放器做九项实验，结论是可作为跨框架共享组件方案，但并非无条件可用。
- ⚙️ **Props 规则**：React 19 的规则是元素上存在同名 property 就赋 property，否则写 attribute；对象可完整传为 property，但要求元素先定义。title、id、hidden、lang、dir、slot、inert、translate 等原生 property 会保留原生语义，组件命名应避开；非原始 props 按引用比较，内联对象字面量每次父渲染都会重跑 setter，需要 memoize 或交给 React Compiler。
- 📦 **打包复用**：用 Vite library mode、声明文件和 package.json 的 `./react` 类型入口打包；`./react` 只含 JSX 类型，运行时无 React 依赖，同一构建可同时用于 React 19 应用和普通 script module 页面。TypeScript 5.9 与 7 对连字符 JSX attribute 不做多余属性检查，`video-titl` 这类拼写错误可通过，建议对易错处使用由真实 property 支撑的 camelCase props。
- 🔄 **重渲染稳定**：父组件每秒重渲染 20 次、持续 15 秒，播放器播放状态没有重置，页面保持 60fps，日志记录到未变化 props 的写入次数为零。输入标题和拖动音量每次变更只产生一次写入，也不重置；media-chrome 播放器经受同样压力，Chrome 帧率仅降至 54 到 55fps。
- 🧩 **表单控件**：自定义元素声明 `static formAssociated = true`，并通过 `ElementInternals.setFormValue()` 提交值，就能进入 `FormData`，在 React 19 form action 中正常使用。React 执行 action 后重置表单时，元素的 `formResetCallback` 会与原生输入一起运行，Chrome 和 Firefox 行为一致。
- 🔗 **移动不中断**：用 `appendChild` 手动移动同一个 DOM 节点可保持视频播放，React 也会继续更新移动后元素的 props，但需同步完成移动并避免在 `disconnectedCallback` 中拆解。React 根容器之外的节点会失去 React 根上的 onClick 事件；`moveBefore()` 配合 `connectedMoveCallback` 可跳过断连再连接。
- 🧪 **嵌套模式**：React 嵌在 Web Component 内是独立 root，context 不跨根，数据应走 attributes 和 events；shadow 内事件需 `composed: true`，向上冒泡还需 `bubbles: true`。不要在 `disconnectedCallback` 中同步调用 `root.unmount()`，应在 `queueMicrotask` 中检查 `isConnected`，并复用已有 root，避免快速重连创建第二个 root；React 自己卸载宿主时内部状态仍会重建。
- 📊 **生产性能**：开发构建会误判 Web Components 更快；生产构建中纯 React 挂载更快，Firefox 每 1000 个为 37ms 对 45ms，Chrome 每 1000 张卡 Web Components 挂载多约 20ms、Firefox 多 8ms。React 对未变化 props 不写入 custom element，所以只在多数 props 不变时占优；React Compiler 把无变化重渲染的 React 成本降低 2 到 3 倍，可追平 Web Components，但挂载多几毫秒。
- 💬 **事件名称**：React 19 把 `on` 后的内容原样作为事件名，大小写敏感：`onPlayStateChange` 监听 `PlayStateChange`，而元素派发 `play-state-change`，会静默不触发；`onplay-state-change` 才有效。建议按平台命名如 `playstatechange`；SSR 或无法控制事件名时，用 ref 加 `addEventListener` 的 `useCustomEvent` hook，`@lit/react` 的 `createComponent` 也做映射。
- 🔧 **受控写入**：React 只与上次渲染 diff，不与 DOM 当前值比较；用户把播放器自身音量拖到 0.9 后父组件再渲染，`volume` 仍记为 0.5，React 不写入，受控 prop 失效。只有 prop 值变化时才重写并覆盖内部值。应把 props 当初始值或一次性命令，通过 `volume-change` 等自定义事件回传状态，再在 React 中更新。
- 🐛 **注册顺序**：若 `customElements.define()` 晚于 React 首次渲染，React 把未知标签当普通 HTMLElement，property 不存在则写 attribute，对象变成 `[object Object]`；浏览器升级元素后已写 attribute 不修复，除非 prop 值变化。应在 React 渲染前导入并注册元素，组件在 `connectedCallback` 读取已有 attributes 兜底；这样能恢复字符串和数字，不能恢复对象。
- ⚠️ **列表排序**：稳定 key 下 React 重排 keyed list 会移动 DOM 节点，custom element 经历 `disconnectedCallback` 再 `connectedCallback`，但实例和内部计数保留；若在 `disconnectedCallback` 中停止视频、关连接或清状态，简单排序就会破坏组件。index key 更糟：React 原地重写 label attribute 而不移动节点，内部状态与卡片错配，删除中间项会销毁最后一个元素。应使用稳定 key，并让 teardown 不依赖 `disconnectedCallback`。
- 🛡️ **SSR 难点**：在 Vite 的 `renderToString` 测试中，类 `extends HTMLElement` 会在 Node 导入时抛 `ReferenceError`，守卫 `define()` 不够；服务端只把原始 props 变 attributes，对象丢弃且无警告；hydration 不赋 property、不挂 `on*` 事件，ref 在 hydration 时可用。稳定对象和稳定 handler 可能永远不生效，需客户端导入元素、服务端元素读取 attributes、对象在 hydration 后传或在客户端渲染。声明式 Shadow DOM 在 React 19.3 可经受 hydration，19.2 下一次重渲染会销毁，需稳定 `dangerouslySetInnerHTML` 的 `__html` 对象；dev 仍会报无害 mismatch。
- ✅ **适用边界**：适合跨框架共享组件如设计系统、播放器/编辑器/图表/地图等稳定自包含 widget、需要跨容器移动的 widget、迁移期两栈边界；服务端渲染页面、需要 React context、事件 API 丰富的组件仍用纯 React。设计系统团队一次性承担 wrapper 成本，事件按平台命名并提供 `useCustomEvent`，打包时让 React 入口在导入时也注册元素。

### [GitHub - jchiatt/react-chaos：为你的 React 应用提供混沌工程。· GitHub](https://github.com/jchiatt/react-chaos)

react-chaos 是面向 React 应用的混沌工程库，2.0 让指定组件在渲染时按种子确定性地抛错以验证错误边界；它默认关闭，改用显式启用、可重放种子和 ChaosError，便于开发、预览与测试环境复现故障并检查边界划分。

- 🚀 **2.0 发布**：react-chaos 2.0 重构 API，定位为 React 应用的混沌工程工具，让选中的组件在渲染时抛错，以便在用户之前检查错误边界；影响需要测试错误边界的前端、QA 和 UX 测试用户。
- 📦 **安装兼容**：安装命令为 `npm install --save-dev react-chaos`；支持 React 18 或 19，发布 ESM、CommonJS 和 TypeScript 类型。
- 🧩 **三种接入**：通过顶层 `ChaosProvider` 打开开关；用 `withChaos(Component, options)` 包装组件，用 `<Chaos>` 包裹任意子树，或在组件内调用 `useChaos(options)`；三者接受同一组选项。
- ⚙️ **选项语义**：`id` 是决策稳定名称，`<Chaos>` 和 `useChaos` 必填，`withChaos` 回退组件名；`probability` 为 0 到 1 且优先于 `level`，`level` 为 1 到 10 并按 `level / 10` 读取；`message` 指定抛错消息，`enabled` 覆盖 provider；未设概率时用 provider 的 `probability` 或 0.5。若在生产构建运行 chaos，应给每个组件显式 `id`，因为压缩器会重命名组件名并可能导致变化或冲突；无名且无 `id` 的组件共享 `anonymous`，开发构建在定义 `process.env.NODE_ENV` 时由 `withChaos` 警告；`withChaos(C, { enabled: false })` 直接返回 `C`。
- 🧪 **种子重放**：`shouldFail({ seed, id, probability })` 是纯函数；同一 seed、id 和 probability 在每次渲染、刷新和机器上重放相同失败，新 seed 重新掷，重渲染不重掷，React 重试与首次渲染一致。无 seed 时每次页面加载随机；SSR 应传 seed。同一组件的所有实例共享一个决策；逐实例变化需给每个实例独立 id，库不使用 `useId`，因为树中位置变化会破坏跨构建重放。概率超出 0 到 1 或为 `NaN` 时，`shouldFail` 和组件都会抛 `RangeError`。旧 0.1 每次渲染重掷，level 5 实际约 24% 触发（StrictMode 约 56%），2.0 固定种子后符合设定概率。
- 🔑 **运行时开关**：`<ChaosProvider seed probability enabled>` 设置开关、种子和默认概率，嵌套 provider 继承未设置项；默认关闭，除非 provider 或组件自身 `enabled` 为 true。`readChaosSeedFromLocation()` 依次读取 URL 的 `?chaos=<seed>`、`localStorage.chaos`，否则 `undefined`；空值仍是种子，`?chaos=` 会以空字符串打开。库自身从不读取 URL，只应在预览或预发布等可接受链接开启 chaos 的环境调用。
- ⚠️ **ChaosError**：抛出的错误是 `ChaosError`，继承 `Error` 并携带 `seed`、`id` 和 `probability`，错误边界和上报可据此与真实 bug 区分，并用错误中的 seed 重放。
- 🛡️ **边界策略**：库不内置错误边界，建议用 `react-error-boundary`，其 `resetKeys` 可在 seed 等变化时恢复；边界应按功能划分，顶层一个太少会因单个小部件故障空白整页，每个组件一个又太多导致半坏 UI 变全坏 UX，原文以结账表单中卡片输入崩溃而 Pay 按钮仍在说明同一功能应共生死。验证时选页面列出失败时应保留的部分，用 `<Chaos id=…>` 包裹并开启 seed，尝试 seed 直到每部分至少失败一次，对照清单调整边界，保留意外 seed，`?chaos=<seed>` 可精确重放。
- 🔄 **迁移 2.0**：2.0 仅提供命名导出，选项改为对象；默认在所有环境关闭，需在 `ChaosProvider` 或选项设置 `enabled`，`runInProduction: true` 改为 `enabled: true` 且不再每次包装告警；每次渲染重掷改为按 seed 和 id 的单一决策；level 10 从旧版约 95% 改为精确 100%，每级为 `level / 10`；抛 `ChaosError`；默认概率为 0.5 或 provider 概率。旧 0.1 的 npm 包因 #10 无法安装，预计需要迁移的应用很少。
- 🔮 **路线图**：后续计划包括网络、语言和时间 chaos，以及面向 Playwright 的实验等，相关想法跟踪在 #67。

### [发布 v2.0.0 · jchiatt/react-chaos · GitHub](https://github.com/jchiatt/react-chaos/releases/tag/v2.0.0)

react-chaos 发布 v2.0.0，将 2019 年概念验证重写为可种子化、可回放的故障注入库：默认关闭，启用后在 React 18/19 中按 seed 和 id 确定性失败，并配套 Provider、HOC、Hook 与错误信息，包含 CJS/ESM 类型导出和 Next.js App Router 支持，同时带来命名导出、withChaos 参数、level 语义和 React peer 依赖等破坏性变更。

- 🚀 **正式发布**：发布 v2.0.0，重写 2019 年概念验证并可用 `npm install react-chaos` 安装；面向 React 18 和 19 用户，React 16/17 不再支持。
- 🧩 **核心机制**：`shouldFail({ seed, id, probability })` 对 seed 和 id 做哈希，保证同一 seed 每次都让相同组件失败；通过 `?chaos=<seed>` 分享链接并配合 `readChaosSeedFromLocation()` 可回放相同失败。
- 🔧 **React API**：提供 `withChaos`、`<Chaos>`、`useChaos` 和 `ChaosProvider`，一个 Provider 可为整棵组件树开启 chaos 并设置 seed 与 probability。
- 🛡️ **默认关闭**：在开发和生产环境默认关闭，直到 `ChaosProvider` 或选项设置 `enabled`；未启用时保持静默且不触碰全局对象。
- 🐛 **错误信息**：`ChaosError` 携带 `seed`、`id` 和 `probability`，错误边界可据此展示或回放具体失败。
- 📦 **打包与框架支持**：以 `exports` map 提供带类型的 CommonJS 和 ESM，两格式共享同一实现，ESM 应用中的 provider 可作用于 CJS 库组件；为 Next.js App Router 设置 `'use client'`，并标记 `sideEffects: false`。
- ⚠️ **破坏性变更**：2.0 仅命名导出，如 `import { withChaos } from 'react-chaos'`；`withChaos(C, level, message, runInProduction)` 变为 `withChaos(C, { level, message, enabled })`；`level` 按 `level / 10` 计算，默认 probability 为 0.5；替换 2019 API，peer dependency 为 React `^18 || ^19`。
- 🔮 **后续路线**：路线图包括 Playwright replay、Storybook disaster gallery、hydration 和 Suspense 故障、DevTools 面板等尚未发布内容。

### [GTKX 2.0 发布了 | GTKX](https://gtkx.dev/blog/gtkx-2-0)

GTKX 2.0 已发布，将 React/TypeScript 声明式组件用于 Linux 上的 GTK 与 Adwaita 原生桌面应用：Node.js 拥有进程并在其中运行 GLib 主循环，应用可作为普通 Node 程序使用 npm 包，开发与测试工具基于 Vite 和 Vitest。1.6 中通过可选旗标预览的行为在 2.0 成为唯一行为，1.x 弃用 API 被移除；2.0 还带来默认 Adwaita 绑定与按需裁剪构建、更贴近 GJS 的 GObject API、原生 Storybook、标签页导航、键盘事件测试、双架构打包和单命令升级，要求 Node.js 26.7+、React 19.3+，包仅提供 ESM。

- 🚀 **正式发布**：GTKX 2.0 于 2026 年 11 月 30 日发布，面向 Linux 上的 GTK 与 Adwaita，而非跨平台子集；可用 `npm create gtkx@latest` 或 `pnpm create gtkx@latest` 新建应用。
- 🎯 **2.0 行为收敛**：GTKX 1.6 通过可选旗标预览的 2.0 行为现已成为唯一行为，1.x 中弃用的 API 被移除；beta 于 9 月 2 日开始，正式版包含 beta 发现的问题修复。
- 🧩 **默认绑定与裁剪**：GTK 和 Adwaita 始终绑定，`gtkx.config.ts` 的 `libraries` 只需列出应用额外使用的命名空间；生成的类用自己的定义注册，生产构建只保留应用实际用到的绑定。JSX 元素来自 `@gtkx/jsx/gtk`、`@gtkx/jsx/adw` 等按命名空间划分的子路径，资源通过 `?resource`、`?icon`、`?font` 或 `?url` 后缀从所在位置导入。
- 🔄 **贴近 GJS**：更多 GObject API 采用 GJS 的形态：用 `new GLib.Variant(signature, value)` 构造变体并用 `deepUnpack()` 读取，应用通过 `application.runAsync(argv)` 运行，record 构造函数调用记录的原生 `new` 构造函数，`bindPropertyFull` 接受 GJS 风格转换，使用未知属性构造对象会抛出 `TypeError`，使 GJS 示例迁移到 GTKX 的改动更少。
- 🧪 **原生 Storybook**：`gtkx storybook` 打开原生 Storybook 浏览器，可浏览项目 stories、编辑 arguments、记录 actions 并实时查看编辑结果；同一批 stories 可在 Vitest 中作为测试夹具运行。
- 🔗 **标签页文档**：`@gtkx/navigation` 的 `createTabViewNavigator` 可把任意数量文档作为标签页打开到 `AdwTabView` 中，并提供标签栏和标签总览。
- ✅ **键盘测试**：`userEvent` 按键盘方式发送按键：每个键发送给当时获得焦点的控件，没有控件处理的键会到达窗口绑定，因此 `{Tab}` 可移动焦点。
- 📦 **双架构打包**：`gtkx deploy --arch x64,arm64` 一次运行即可为两种架构构建包，`deploy.architectures` 可设置默认架构。
- ⚡ **单命令升级**：`gtkx upgrade` 将项目或工作区中的所有 GTKX 包迁移到同一版本并安装；从 2.0 起，更新到下一个版本只需一条命令。
- ⚙️ **运行要求**：GTKX 2.0 要求 Node.js 26.7 或更高、React 19.3 或更高，`@gtkx/testing` 要求 Vitest 5；所有包仅提供 ESM，应用需设置 `"type": "module"`。
- ⚠️ **升级与支持**：迁移前应阅读 Upgrading to 2.0，其中列出被移除的 API、行为变化、将所有 GTKX 包迁到 2.0 的命令，以及发布日如何运行该命令以避免包管理器的 release-age 门槛选中旧 CLI；1.x 的安全更新随此版本结束，1.6 可用而 2.0 失败的问题应通过 issue tracker 报告。

### [Hyper Elements：为智能体打造的内容引擎](https://www.hyperelements.dev/)

Hyper Elements v0.5 以 MIT 许可开源，定位为面向 agent 的内容引擎：agent 编写 React/JSX，Hyper Elements 将其渲染为邮件、网页、PDF 和图片，并在 Classic Outlook、Gmail、Apple Mail 等客户端中检查，再通过 validate() 给出错误、lint 和垃圾邮件评分及修复建议，让 agent 循环到内容和各客户端表现都合格。

- 🚀 **开源发布**：Hyper Elements v0.5 以 MIT 许可开源，npm 包为 `@hyper-elements/react`；面向 Claude Code、Codex、Cursor、Copilot 等 agent，核心流程是 agent 写 React，库负责多渠道内容生成、客户端检查和修复反馈。
- 📦 **多形态输出**：同一份设计可输出邮件、网页、PDF 和图片；示例 `render(<Email><TarnShipped/></Email>)` 生成 `tarn-shipped.html` 和 `.txt` 纯文本版本。渲染具有确定性，`render(<Launch />)` 两次结果一致，无时钟和随机数，便于缓存和预渲染。
- 🔄 **Agent 闭环**：流程分为 Create、Check、Validate、Fix：agent 写 JSX，系统展示各客户端效果，`validate()` 返回错误、lint 警告和垃圾邮件评分，并对每个问题给出修复方向，循环直到全部通过。
- 🧩 **校验与修复建议**：示例中 `style/unknown` 会指出 `Email` 根节点不接受 `padding`，应放到 `Column` 或 `Section`；lint 会提示链接文案、预览文本、退订链接等；垃圾评分会列出无退订链接、CTA 含糊等原因，并给出 diff 式修复。
- 🌐 **客户端兼容检查**：可检查 Classic Outlook、Gmail、Apple Mail 及 Apple Mail 深色模式等客户端，提示如 Outlook 丢弃按钮 padding、Classic Outlook 的圆角变方角；`renderInEmailClients(html, { dark: true })` 可在本地生成 `outlook.html`、`gmail.html` 等预览文件，无需测试发送、账号或上传。该能力也可作为 JS 库或 CLI 用于现有 HTML 邮件，不要求 React。
- 🛡️ **安全约束**：所有值都会被转义，例如文本中的 `<img onerror=…>` 会变成实体；`Button` 的 `href` 为 `javascript:…` 会报 `prop/invalid`；实现不使用 eval，可在严格 CSP 下运行。
- 🎨 **类型、响应式与个性化**：样式属性有类型检查，如 `fontSize`、`fontWeight` 100 到 900、`fontFamily`；支持 `mobile` 样式、hover、`Row` 在窄屏堆叠和 680px 预览；`MergeTag` 可把 `{{first_name}}` 写入 HTML 与纯文本，并支持 provider 的 mergeTag 语法。
- 📈 **Agent 基准与集成**：基准称其比 React Email 快 2.6×、写入 token 少 3.4×；可运行在 Next.js、Node.js、Server Components 和 React 18/19，发送侧可接 Resend、AWS SES、Postmark、SendGrid、Nodemailer。
- 🔧 **自定义元素与 skill**：`defineElement` 可定义带类型 props 的自定义块，如 `acme.ProductCard` 缺少必填 `photo` 会报 `prop/required`；通过 `npx skills add hyper-elements/hyper-elements` 给 agent 安装 skill，或在 `CLAUDE.md`/`AGENTS.md` 中要求读取 `node_modules/@hyper-elements/react/GUIDE.md`。

### [React Blender 面板](https://reactblenderpanels.com/)

React 的 Blender 风格面板库 `react-blender-panels` 提供受控的 `Panels` 组件：给定一个用于填充的 div 后，可将它划分为可拖拽调整尺寸、拆分和合并的面板；面板数据以 0–1 的矩形比例描述，并支持扩展自定义字段贯穿手势，外观通过自定义 CSS 和 CSS 变量控制。

- 🚀 **安装与定位**：通过 `npm install react-blender-panels` 安装，面向 React 提供 Blender 风格分栏；把面板组件放入指定 div 即可获得可交互的面板布局。
- 🧩 **受控数据模型**：`Panel` 用 `id` 和 `x`、`y`、`w`、`h` 表示面板，坐标与尺寸是相对外层 div 的 0–1 比例；可扩展接口添加如 `kind` 的自定义字段，并在每次手势操作中保留。
- 🔄 **组件 API**：`Panels` 使用 `value` 和 `onChange` 受控管理面板数组，并通过渲染函数接收每个面板，返回对应内容组件，便于按业务字段映射不同面板内容。
- 🎨 **拖拽手势**：拖拽共享边缘可调整尺寸，所有接触该线的面板一起移动；向内侧拖拽角点可拆分，按释放位置形成横向或纵向分缝；把角点拖过相邻面板可合并并占据其空间。
- ⚙️ **样式与反馈**：面板外观由用户 CSS 决定，并通过 CSS 变量控制间距、手柄尺寸、预览和光标；`--rbp-gap` 默认 6px 且只作用于面板之间，`--rbp-edge-size` 为 8px，`--rbp-corner-size` 为 12px，预览淡入默认 240ms，非法手势可显示 `not-allowed`。

### [v1.23.0 | React Aria](https://react-aria.adobe.com/releases/v1-23-0)

React Aria Components 发布 v1.23.0（2026-12-02），新增 ProgressList 与 Wizard 两个多步骤流程组件，并扩展 Slider 可编辑输入、GridList/Table/Tree 手柄拖拽、集合项焦点事件和 TreeItem 描述插槽等能力；同时集中修复集合、表单、日期时间、交互、焦点恢复和数字格式化等多项问题，配套 react-aria 3.54.0、react-stately 3.52.0 等包更新。

- 🚀 **新增组件**：新增 ProgressList 用于非交互式展示流程当前位置和已完成步骤；新增 Wizard 用于交互式多步骤流程，让用户在已到达的步骤间导航，并提供 Back、Next 等操作。
- 🧩 **可编辑滑块**：Slider 通过插槽 NumberField 支持可编辑数值，适合更精确的输入场景，例如 Opacity；同时修复受控滑块在同一步进内拖动时重复触发 onChange 的问题。
- 🔧 **手柄拖拽**：GridList、Table 和 Tree 支持在 drag and drop 中设置 pointerDragSource: 'handle'，将指针拖拽限制在拖拽手柄上，条目其余区域可保留给其他交互。
- 🎯 **集合焦点事件**：GridListItem、Table 的 Row 和 TreeItem 新增 onFocus、onBlur、onFocusChange 属性，便于集合项获得或失去焦点时执行逻辑。
- 📝 **树描述支持**：TreeItem 支持 Text 的 slot='description' 描述插槽；带 hasChildItems 的 TreeItem 可在子行渲染前展开，并修复聚焦空 Tree 后加载条目时的焦点跟踪。
- 🧭 **焦点恢复**：FocusScope 的 restoreFocus 可接受 ref 或 callback 自定义焦点返回位置；Modal、ModalOverlay、Popover 和 Sheet 新增 restoreFocus 属性，可定制或禁用焦点恢复。
- ♿ **无障碍改进**：ComboBox 改进 VoiceOver 公告，将 live region 限制到 section 变化；修复输入框与 popover 位于不同 shadow root 时的键盘导航，并允许多选菜单打开时用 Cmd/Ctrl+A 选择输入文本。
- 🐛 **日期时间修复**：DateField、DatePicker、DateRangePicker 修复 onKeyDown 和 onKeyUp 事件传播，并在段间移动时阻止 ArrowLeft、ArrowRight 的默认行为；useDateSegment 修复无 day period 的 12 小时 locale 崩溃。
- 🧪 **数字格式化**：NumberFormatter 移除 signDisplay polyfill，以支持全部原生 Intl.NumberFormat 选项；NumberParser 保留 separator-only 输入的 numbering system，并修复 Sindhi 与 Arabic-digit locale 的原生小数和分组分隔符。
- ⚡ **交互稳定性**：useHover 修复混合触控/鼠标设备触摸后卡住；usePress 修复原生按钮和输入上按 Space 或 Enter 产生重复 click，并调整 macOS 上 Enter 默认行为（Control+Enter 除外）以避免 Select 选择后重新打开。
- 🔍 **集合键盘**：useSelectableCollection 修复 Home、End、PageUp、PageDown 和范围选择快捷键；重复字母 type-ahead 可在匹配选项中循环，Table 行也可循环并在末尾回绕。
- 🛠️ **工程修复**：@types/react 声明为可选 peer dependency 以改善 pnpm workspace 的 TypeScript 解析；修复 optimizeLocales.turbopack() 返回类型以支持规则展开到 Next.js NextConfig，并处理 useDescription 额外渲染、runAfterTransition 内存泄漏、window.screen 缺失导入错误和 LiveAnnouncer 在 Trusted Types 下的清除问题。
- 📦 **发布包**：本次发布包括 react-aria-components@1.23.0、react-aria@3.54.0、react-stately@3.52.0、@internationalized/number@3.6.10、@react-types/shared@3.37.1 和 @react-aria/optimize-locales-plugin@2.1.1。

### [Redux Toolkit v2.16.0 发布 · reduxjs/redux-toolkit · GitHub](https://github.com/reduxjs/redux-toolkit/releases/tag/v2.16.0)

Redux Toolkit 发布 v2.16.0，重点升级 Immer 以提升 createSlice reducer 与 RTK Query 缓存更新性能，并为缓存写入、乐观更新、缓存删除、刷新预取和监听器中间件补充更安全的 API 与修复，同时解决 2.15.0 的内存和 retainFor 回归，延续面向 Redux Toolkit 3.0 的路线图。

- 🚀 **正式发布**：Redux Toolkit v2.16.0 发布，影响 createSlice reducer 和 RTK Query 缓存更新，延续 Redux Toolkit 3.0 路线图。
- ⚡ **Immer 升级**：Immer 升级至 11.2.14，冻结、复制冻结数组、迭代和 Proxy 陷阱减少多余工作，多数 Redux 应用无需改代码即可提速；基准中 10k 数组切换单项提速 91x、RTKQ 风格动作序列 4.8x；可选 enableArrayMethods 插件未默认开启，开启后 10k 数组删除单项提速 143x、连续删除 209x。
- 🧩 **缓存写入选项**：upsertQueryEntries 新增可选第二参数，三个布尔选项默认 false：ignoreEarlierFetches 忽略 upsert 前已运行 fetch 的结果，keepRequestState 保留现有 status、requestId、error 和时间戳，keepUnusedDataTimer 不重启现有条目的 keepUnusedDataFor 计时器；类型导出为 UpsertEntriesOptions。
- 🛡️ **安全撤销**：updateQueryData 返回的 undo 现在接受 { ifUnchanged: true }，仅当缓存数据仍是本次更新写入的值时才应用反向补丁；数据被替换或条目被移除时不做操作；普通 undo() 保持无条件行为，建议失败时配合 invalidateTags 使用。
- 🛠️ **删除缓存项**：新增 api.util.removeQueryData(endpointName, arg, options?)，同步执行并返回是否删除；onlyIfUnused: true 时跳过仍有订阅者的条目并返回 false；删除会中止运行中请求、清理计时器和轮询并解析 cacheEntryRemoved，已挂载 useQuery 等回到 isLoading 并重新获取，懒查询重置为未初始化，initiate() 订阅被丢弃。
- 🔄 **刷新与预取**：refetchOnFocus 和 refetchOnReconnect 可在 createApi、hook 和 initiate() 订阅层接受秒数，仅在数据至少该时长或没有数据时刷新，0 等同 true；api.util.prefetch 和 usePrefetch 回调现在返回 Promise，请求完成、加入已有请求或无需请求时解析，永不 reject，并支持 infinite query 端点。
- 🎯 **失效修复**：invalidationBehavior: 'immediately' 下会跟踪查询运行期间收到的 tag 失效；请求结束时若其新提供的 tag 在请求开始后被失效，有订阅者则重新获取，无订阅者则移除；一次请求期间多次失效只触发一次重新获取，默认 delayed 行为不变。
- 🧠 **监听器中间件**：take 和 condition 第二参数除 timeout 数字外还接受 { timeout?, checkCurrent? }，checkCurrent: true 时先用触发 action 和当前 state 调用谓词，匹配则立即解析；autoJoin: true 的 forked task 错误现在报告到 onError 并带 raisedBy: 'fork'，已结算任务保持自身 ok 或 rejected 结果。
- 📈 **内存回归修复**：2.15.0 的 initiate() 结果曾持有完整 settled store state，2000 个并发 fetch 时 GC 后保留内存从 356 MB 降至 23 MB，abort 改为调用时查找运行中请求；retainFor 改为最后一次订阅者离开或请求结算时设置一次 deadline，修复后续每次取消订阅重复延长和 retainFor fetch 中取消订阅误删条目的问题。
- 🐛 **其他修复**：retry 退避结束后移除 abort 监听器；导出 WritableNonArrayDraft 修复 declaration: true 下 TS4023/TS4058；copyWithStructuralSharing 仅在新旧对象存在同名 key 时复用旧值；upsertQueryData 对多页 infinite query 跳过缓存页重新获取循环；autoBatchEnhancer 独立跟踪每次订阅；infinite query 调用点传入的 initialPageParam 会存入缓存条目并在后续 refetch 或 fetchNextPage 复用。
- 📚 **文档更新**：新增 Request Behavior 页面，说明何时启动请求、加入运行中请求或使用缓存、多个强制刷新选项的优先级、重新获取触发条件以及 retry 选项如何组合，并附 TanStack Query 对比表；Cache Behavior 聚焦数据保留时长和提前移除，Automated Re-fetching 用两条规则替代大型 tag 匹配矩阵。

### [react-chartjs-2 发布 v6.0.0 · reactchartjs/react-chartjs-2 · GitHub](https://github.com/reactchartjs/react-chartjs-2/releases/tag/v6.0.0)

react-chartjs-2 发布最新 v6.0.0，核心变化是改为仅提供 ESM 构建并移除 CommonJS 构建；在严格 ES 模块解析下继续支持 React 16 和 17，同时要求较旧 Node.js 用户使用 ESM 代码，Jest 用户需转换该包或启用 ES 模块支持。

- ⚠️ **破坏性变更**：react-chartjs-2 变为 ESM only；打包工具和 Node.js 20.19+ 或 22.12+ 可照常加载，较旧 Node.js 需要 ESM 代码，Jest 需转换该包或启用 ES 模块支持运行。
- 🛠️ **构建调整**：v6.0.0 移除 CommonJS 构建（#1366，提交 0a1b705），只保留 ESM 产物。
- 🐛 **兼容修复**：在严格 ES 模块解析下支持 React 16 和 17（#1378，提交 094fa63）。

### [react-colorful 发布 v5.9.0（OKLab 与 OKLCH 取色器）· omgovich/react-colorful · GitHub](https://github.com/omgovich/react-colorful/releases/tag/v5.9.0)

react-colorful 发布 v5.9.0，新增 OKLab 与 OKLCH 系列颜色选择器，并为 OKLCH 组件提供 sRGB 或 Display P3 的 gamut 属性，同时修复 HexColorInput 在中间编辑时光标跳到末尾的问题。

- 🚀 **新增 OKLab 选择器**：v5.9.0 新增 `OklabColorPicker`、`OklabaColorPicker`、`OklabStringColorPicker` 和 `OklabaStringColorPicker`，通过 PR #255 提供 OKLab 颜色选择能力。
- 🎨 **新增 OKLCH 选择器**：新增 `OklchColorPicker`、`OklchaColorPicker`、`OklchStringColorPicker` 和 `OklchaStringColorPicker`，并支持 `gamut` 属性选择 sRGB 或 Display P3 色域（PR #252）。
- 🐛 **修复输入光标**：修复在 `HexColorInput` 中间编辑时文本光标跳到末尾的问题，问题编号 #198，由 @blueDaydreaming725 贡献（PR #247）。

### [隆重推出 Expo Simulators：为智能体打造的云端模拟器](https://expo.dev/blog/introducing-expo-simulators-cloud-simulators-built-for-agents?utm_source=jsweekly&utm_medium=email&utm_campaign=agentic-development&utm_term=blog&utm_content=simulators-blog)

总结失败：模型未返回符合格式的摘要。

### [使用 Foxit eSign API 进行嵌入式签名](https://developer-api.foxit.com/developer-blogs/api-guides-tutorials/embedded-signing-esign-api/?utm_source=draftdev&utm_medium=newsletter&utm_campaign=reactstatus_20261204)

Foxit eSign 的嵌入式签署教程展示了如何在其独立 API 门户中完成从 OAuth 2.0 鉴权、创建 folder（等同 envelope）、用 Text Tags 定义签名字段，到在同一响应中获取 embeddedSessionURL 并放入 iFrame 的完整流程；同时覆盖白标、签署后重定向、Webhook 验签与常见故障，核心价值是无需单独字段放置 API 或客户端 SDK，但必须正确启用 processTextTags、维护短时会话 URL 并区分 eSign 与 PDF Services 凭据。

- 🧩 **鉴权与门户**：Foxit eSign API 使用独立基础主机 `https://na1.foxitesign.foxit.com`、API Key/Secret 和 OAuth 2.0 client credentials 流程；向 `/api/oauth2/access_token` 传 `grant_type=client_credentials` 与 `scope=read-write` 获取 Bearer token，凭据须仅保存在服务端，且不能与 `developer-api.foxit.com` 的 PDF Services `client_id`/`client_secret` 混用。
- 📦 **创建 folder**：`POST /api/folders/createfolder` 创建 Foxit 所称的 folder；可用 `fileUrls` 与 `fileNames` 传公开 PDF，或用 `inputType: base64`、`base64FileString` 内联上传；`sendNow: false` 保留草稿，`parties` 定义签署人姓名、邮箱、`FILL_FIELDS_AND_SIGN` 权限和 `sequence`，基于模板则用 `POST /api/templates/createFolder`。
- 🎯 **Text Tags**：签名字段在 PDF 内以 `${fieldtype:party_number:required:field_name:width}` 定义，示例包括 `${s:1: }`、`${i:1:______}`、`${d:1:n::____}`、`${t:1:y:Full_Name:__________}`；上传时必须设 `processTextTags: true`，否则标签不转成交互字段、必填数为零且可未签完成；AcroForm 用 `processAcroFields`，标签转字段后不会从页面移除，需用与背景同色的字体隐藏。
- ⚡ **同一响应返回会话**：在 `createfolder` 中设 `createEmbeddedSigningSession: true` 并提供 `embeddedSignersEmailIds`，响应直接返回 `embeddedSigningSessions` 数组，含 `emailIdOfSigner`、`embeddedToken` 和 `embeddedSessionURL`，无需第二次 recipient view 调用；URL 形如 `/embedded/embeddedsign?eetid={URL-ENCODED-EMBEDDED-TOKEN}`，多方可设 `createEmbeddedSigningSessionForAllParties: true`。
- 💻 **iFrame 沙箱**：将 `embeddedSessionURL` 直接设为 iFrame 的 `src` 即可渲染签署 UI，不需要额外 JavaScript SDK；`sandbox` 至少需 `allow-scripts allow-same-origin allow-forms allow-popups allow-top-navigation`，缺项会导致无明显报错的异常，应测试完整签署流程。
- ⚠️ **短时 URL 与重置**：embeddedSessionURL 短时有效，不应缓存，应在请求时生成并立即交给客户端；用户回到未完成流程时，调用 `POST /api/embedded/regenerateEmbeddedSigningSession` 并传 folder ID 和签署人邮箱获取新 URL，响应返回新的 `emailIdOfSigner`、`embeddedToken` 和 `embeddedSessionURL`，且不重置签署状态。
- 🎨 **白标与回跳**：可在 eSign Portal 配置签署 UI 和通知邮件 Logo、应用颜色、发件人名称；`createfolder` 支持 `signSuccessUrl`、`signDeclineUrl`、`signLaterUrl`、`signErrorUrl`，成功回跳会附加 `folderId` 与 `event=signing_success`，拒绝时为 `signing_declined`；受 ESIGN/eIDAS 约束的流程可用 `signerInstructionId`、`confirmationInstructionId` 及 `accept`/`decline` Text Tag。
- 🛡️ **Webhook 验签**：Webhook 覆盖 `folder_sent`、`folder_viewed`、`folder_signed`、`folder_cancelled`、`folder_completed`、`folder_executed`、`folder_deleted`；每次 POST 的 `signature` 查询参数是原始请求体的 base64 HMAC-SHA-256 摘要，须用 webhook secret 重算并做常量时间比较；验签和解析成功后返回 200，非 2xx 会触发重试，因此处理需幂等，folder ID 位于 `data.folder.folderId`。
- 🔄 **完成后的下游动作**：`folder_completed` 和 `folder_executed` 都表示全部必需方已签署，并可能对同一 folder 都到达，处理器应幂等；完成后应通过 documents 端点取回已签文件并存入文档系统，顺序协议可在处理器中发起下一次 `createfolder`；`GET /api/folders/viewActivityHistory?folderId={FOLDER_ID}` 可查完整签署日志，但 DRAFT folder 会返回 `logs of a non-shared folder can not be viewed`。
- 🐛 **常见故障**：复制 Text Tag 时可能被智能引号替换导致静默解析失败，应使用纯 ASCII 并保持字段类型小写；正文级 `parties` 会覆盖 PDF 标签中的收件人；若 iFrame 行为异常先查 `sandbox` 五项权限；eSign 与 PDF Services 的凭据和 OAuth 流程不同，混用会在 `/api/oauth2/access_token` 鉴权失败；未验签 Webhook 会带来安全风险。

### [隆重推出 TanStack Oracles | TanStack Blog](https://tanstack.com/blog/introducing-tanstack-oracles)

TanStack 公布 TanStack Oracles 早期预览，将软件应保持的行为写成可执行的 law，并通过 histories、driver、model 和 check 对真实实现进行属性测试、模型测试、模糊测试与变异测试，帮助编码代理发现 bug、用独立模型比较实现并持续强化检查。它源于把 TanStack DB 推进到 1.0 RC1 时对更好验证手段的需求，作者已在 100 多个仓库中发现 bug，试图把验证从人工逐行审查转为可执行的行为约束，以缓解代理生成代码带来的验证瓶颈。

- 🚀 **早期预览**：TanStack Oracles 是早期预览框架，开发者定义软件应如何行为，并用它测试真实实现；面向编码代理发现 bug、与独立模型比较实现、随理解加深改进检查，并提供 oracles-explore 的 SKILL.md 让代理在仓库中探索并选取一个行为验证。
- 📈 **验证瓶颈**：编码代理让实现成本大幅下降，但生成的代码量超过人工逐行审查能力，验证正成为瓶颈；Oracles 试图把人类对软件行为的判断转化为代理可执行、工具可强制执行的检查。
- 🧩 **核心机制**：law 是独立于实现的行为陈述；history 是动作序列，driver 在生产实现上执行并记录观察，check 将观察与 model 计算出的答案比较；oracleProperty 连接 law、histories、model、driver 和 check，结合属性测试、模型测试、模糊测试与变异测试，失败时用 shrink 缩短复现。
- 🐛 **Headroom 实例**：滚动 header 库 Headroom 的规则是 wrapper 必须跟踪 header 高度，即使内容变化；Oracles 生成 header 内容和尺寸变化序列，发现 header 变高后 wrapper 仍保留旧高度并遮住下方内容，修复是让保留空间与 header 实际高度同步。
- 📊 **增量查询对照**：TanStack DB 任务列表示例只显示优先级最高的十个未完成任务，同优先级按 ID 排序；生产实现用增量 live query，模型用普通 JavaScript Map 每次重新过滤、排序并取前十，同一 history 每批变更后比较两者；若完成 C 后生产仍包含 C，即使后续结果正确也会立即暴露不一致。
- ⚠️ **检查器自身错误**：一个 TanStack DB oracle 的测试订阅者用 Map.set 同时处理 insert 和 update，使针对不存在行的 update 被静默创建；生产在乐观 mutation 与同步交互中本应发送 insert 却发送 update，强化 checker 后未新增 history，已有 378 个案例中有 26 个失败，修复生产后恢复通过。
- 🧪 **测试 oracle**：constructed histories 可覆盖第十个名额竞争等边界；calibration 通过注入 corruption 如把期望的 [A, B] 替换为 [B, A] 来检验 checker 能否拒绝错误；oracle-gaps CLI 对生产代码副本做小变异并报告没有 law 拒绝的变更，enforcement gaps 不允许豁免，代理必须解释存活变异。
- 🧠 **可执行记忆**：设计决策与 law 绑定后，代理优化查询若改变同优先级任务的排序，oracle 会失败并指出具体 history 和违反的 law，同时回到按 ID 排序的原因；设计循环与执行循环让每个漏掉的 bug 用于改进模型、生成器或 checker，使下一个代理继承更强的项目判断。
- 🔮 **未来方向**：作者希望把 Oracles 发展为 agent-powered optimizing compiler，用 Lean、TLA+ 等强化模型，采用类似 LLVM 的模块化架构接入最佳模型、生成器、验证技术和代理策略，并建设共享评测基础设施；2027 年将与 Protocol Institute 合作推进 Future of Programming 研究，Databricks 赞助相关时间与研究组。

### [你应该使用哪个 JavaScript 表格库？Tables Bakeoff](https://tables.datahub.io/)

DataHub 用同一份数据、同一套格式化和主题，分别用 8 个 JavaScript 表格库和原生 `<table>` 实现，在 1,000 到 500,000 行规模下测量渲染、滚动和排序，并比较 13 项功能及编辑、粘贴能力，最后按普通页面表格、大网格、可编辑网格和自建方案给出选型建议。

- 🎯 **对比方法**：九种实现共用数据、页面和格式化器；渲染时间取同一台笔记本五次页面加载的中位数，适合判断数量级；体积是库为页面新增的 gzip 后 JS/CSS，React、后续加载的 chunk 和 WASM 单列且不计入。功能只统计免费可用的 13 项：内置、带选项或免费插件；付费层另算，需要自己实现的不计入。
- 📦 **普通页面表格**：报告、文章、文档等几千行以内可直接用原生 `<table>`，约 1 kB、39 行代码，1,000 行约 55 ms，可打印、复制并用 Ctrl-F 查找每一行；需要点击排序可用 Observable Inputs，需要搜索框可用 DataTables。
- 🚀 **大网格首选**：数万到 500,000 行、内置排序筛选且不绑定框架时选 AG Grid Community（MIT，vanilla）：500,000 行约 233 ms、60 fps，约 40 行代码、333 kB；备选 RevoGrid 在 500,000 行约 62 ms，并带角落链接。
- 🧩 **可编辑网格**：需要编辑单元格和粘贴区域、接近电子表格体验时选 Tabulator（MIT，vanilla）：编辑和粘贴测试均通过，免费、无需框架、112 kB，但要给父容器设置高度；备选 RevoGrid 无需配置即通过编辑测试。
- 🛠️ **自建表格**：要保留 React 与自己的标记和 CSS 时选 TanStack Table 加虚拟化器：在 React 上约 24 kB，但需自己写约 150 行；DataHub 自己也采用这一方案。
- 🧪 **两项实验**：两个 spike 都基于 TanStack：一个在表格上方加每列摘要统计（迷你直方图、最小值/最大值/均值）并支持表内筛选；另一个用 DuckDB-WASM 在 Web Worker 中对 500,000 行 Parquet 执行 SQL，浏览器仍会下载整个文件，查询不占主线程，只把结果行送入表格。
- ⚠️ **结果边界**：九种实现的在线画廊嵌入各库自己的演示页，只替换共享数据、格式化和主题；Perspective 没有逐单元格格式化器，所以日期和空值显示不同。渲染数字来自单台笔记本单日测试，适合判断数量级而非精确排名。

### [你应该用哪个 JavaScript 表格库？我们把同一个表格做了九遍](https://datahub.io/blog/javascript-table-library-bakeoff)

DataHub 为解决数据集预览从百行到 50 万行 CSV 的表格选型问题，用八款 JavaScript 表格库和原生 `<table>` 在相同英国土地登记数据上构建同一张表，覆盖 1,000、1,000×80、50,000 和 500,000 行，测量包体、代码行数、渲染、滚动、排序、文本选择、键盘排序与编辑。结论是没有单一赢家：页面小表用原生 `<table>`，大网格选 AG Grid Community，可编辑场景选 Tabulator，React 自写标记和 CSS 用 TanStack Table 加虚拟化；DataHub 自身采用 TanStack Table + `react-virtual`，封装为 PortalJS 的 `<DataTable>`。

- 🧪 **同台评测**：八款库加原生 `<table>` 使用同一测试框架和单元格格式化器，覆盖 1,000 行、1,000 行×80 列、50,000 行和 500,000 行；测量 gzip 包体、代码行数、渲染时间、滚动 FPS、50 万行排序、文本选择、键盘排序和小型编辑测试，并核对 13 项功能。每项数字是 M4 笔记本无头 Chromium 五次页面加载的中位数，应按数量级看待并自行重测；Tabulator 的 88 秒为手工计时，代理在作者指导下构建和测量，结论由作者选择。
- 🎯 **选型结论**：页面内表格（数千行以内）用原生 `<table>` 或 Observable Inputs；大网格（最多 500,000 行，内置排序和过滤）用 AG Grid Community，RevoGrid 备选；可编辑网格（改单元格、粘贴区域）用 Tabulator，RevoGrid 备选；React 中想自写标记和 CSS 用 TanStack Table 加 virtualizer。
- ⚡ **性能表现**：五款网格 Glide、RevoGrid、TanStack、Tabulator、AG Grid 在 500,000 行渲染为 17–233 ms、滚动 60 fps、按价格排序 0.1–0.42 s；Glide 无内置排序，0.1 s 来自自写代码；Perspective 为 1.9 s，DataTables 为 8.5 s，其 FAQ 也称约 50,000 行应停止。速度不足以单独选出赢家。
- 🔍 **查找与复制**：除使用 canvas 的 Glide 外，各网格都把可见单元格放入 DOM，Ctrl-F 可查找；但虚拟化网格只挂载可见部分。浏览器文本选择在原生表、Observable、Tabulator、TanStack 和 DataTables 中可用；AG Grid 需设 `enableCellTextSelection`，Perspective 和 RevoGrid 阻止文本选择。对数据站点而言，这几乎是核心需求。
- ⚠️ **失败模式**：Tabulator 文档推荐的 `height: "100%"` 在父容器没有确定高度时会渲染全部行：50,000 行耗时 88 秒，有尺寸父容器仅 36 ms，且没有任何日志；AG Grid 在同样错误下显示明显空网格。
- 🛠️ **维护状态**：Glide Data Grid 最后稳定版为 2024 年 2 月，仅支持 React 16 到 18；作者初稿曾选它处理大数据，后来撤回该选择。
- 🚀 **小表方案**：原生 `<table>` 为 39 行、1 kB，1,000 行约 55 ms，可打印、可复制，暗色模式用 CSS；但它布局每一行，50,000 行需 2.5 s。Observable 的 `Inputs.table(rows)` 可用一次调用实现点击排序，适合约 10,000 行以内。
- 🏢 **大网格方案**：AG Grid Community 用 40 行实现排序、过滤和虚拟化；快速开始版 332 kB，精简版 272 kB；Community 为 MIT，分组、透视、范围选择、剪贴板和 Excel 导出属 Enterprise。RevoGrid 是测得最快的 DOM 网格，500,000 行 62 ms，剪贴板免费，但角落有 RevoGrid 链接。
- 📝 **编辑与自建**：Tabulator 用官方 spreadsheet 示例选项通过双击价格编辑和三行粘贴测试，全部免费且 MIT；RevoGrid 无配置通过；AG Grid Community 可编辑单元格，但粘贴需 Enterprise。TanStack Table 是 headless，示例 150 行，由使用者编写每个元素；v9 是重构版，文档滞后。
- 🧭 **DataHub 采用**：DataHub 用 TanStack Table 加 `react-virtual`，封装为 PortalJS 的 `<DataTable>` 组件；因已使用 React，表格成本为 24 kB 而非 332 kB，预览文本可 Ctrl-F 并复制邮编；代价是自行实现数据集级搜索、键盘处理和虚拟化。

### [npm Registry 下载趋势](https://jonchurch.com/npm-global-trend/)

npm Registry Download Trend 页面用于展示 npm registry 上所有包的总下载量趋势，提供 6M、1Y、3Y、5Y 时间范围切换，并显示总下载量与平均每月下载量两个指标；数据来自 npm downloads API，源码链接指向 GitHub，但页面正文未给出具体下载数值。

- 🗓️ **时间范围**：提供 6M、1Y、3Y、5Y 四档时间范围，用于查看不同周期内的 npm registry 总下载趋势。
- 📊 **统计指标**：页面展示总下载量和平均每月下载量，当前内容仅显示加载状态，未包含实际数值。
- 🔗 **数据来源**：数据来自 npm downloads API，并提供 GitHub 源码链接。

### [宣布 ArkType 3.0 · ArkType](https://arktype.io/docs/blog/3.0)

ArkType 3.0 于 2026 年 12 月 3 日正式发布，核心变化是通过 `@ark/aot` 在构建期把每个 Type 预编译为独立校验器，定义和推断类型不变，并宣称在性能、启动和包体积上同时领先；同时提供从 Zod 迁移的 agent skill、Standard Schema/JSON Schema 集成、增量迁移和构建期集合论优化，但引入构建步骤，并对运行时动态定义、独立校验器的组合/内省能力和 locale 设限。

- 🚀 **正式发布**：ArkType 3.0 正式 GA，定位为 TypeScript 最小、最快的校验器；动态 `type()` 仍可在运行时不经过构建步骤解析定义，预编译则作为推荐路径。
- 🧩 **预编译核心**：`@ark/aot` 是 Vite、Rollup、Rolldown、webpack、Rspack、esbuild、Bun、Farm 插件，Vitest 可通过它跑测试，驱动覆盖 Node、Bun runtime 和 Next Turbopack；插件读取 `ark.json`，`ark emit` 可在无 bundler 时接在 `tsc` 后，`arktype check` 可提前列出构建会拒绝的定义，shadow mode 可用测试对比预编译与动态模型。
- ⚡ **性能对比**：官方基准称，预编译 ArkType 在 32 个场景全部快于 Zod 4，中位 15 倍；也全部快于 Zod 4 的 `z.compile`，中位 5.3 倍。跨 2 个独立基准的 22 项结果平均每次校验 658 条 CPU 指令，比 Typia 的 2,097 低 68.6%；但在报告无效数据错误的 15 行中，ajv 有 8 行更快。数据截至 2026 年 11 月 19 日。
- 📦 **体积与启动**：官方称包体积在 valibot.dev 登录表单和 schemabenchmarks.dev 下载样本上平均 1.19 kB gzip，比 Typia 的 1.52 kB 低 21.7%；启动基准中 4 个应用上从 import 到首次校验的指令数均少于 Valibot、Zod、Zod compiled、Zod Mini、Typia、ajv 和 TypeBox，至少 17/20 组配对运行中低 23.8% 以上。无插件时动态 ArkType 为 98.1 kB gzip，较 2.2.9 的 47.8 kB 增大。
- 🛠️ **从 Zod 迁移**：添加 `npx skills add arktypeio/arktype` 后，让 agent 执行“Migrate this project from Zod to ArkType”即可逐 schema 改写，并用项目的类型检查和测试验证；删除 `zod` 前会用相同输入把测试未覆盖的 schema 与 Zod 原版对比，遇到仅接受 Zod 的依赖（如 MCP SDK v1）保留 Zod 并提示。`onUndeclaredKey: "delete"` 让对象继续像 `z.object()` 一样删除未声明键。
- 🔄 **增量迁移**：Zod schema 可直接嵌入 ArkType 定义，支持逐文件迁移并最后处理共享 schema；`fromJsonSchema` 可读取 Zod 4.2+ 写出的 JSON Schema 和普通 JSON Schema，`.extends()` 可在 CI 判断新 API schema 是否仍接受旧 schema 的所有输入，但读取 Zod 时会丢失 refinements 和 transforms。
- 🌐 **生态集成**：每个 Type 都是 Standard Schema 并写出自己的 JSON Schema；tRPC、TanStack Form、`@t3-oss/env` 可直接接收，react-hook-form 通过 `standardSchemaResolver`，AI SDK v6+ 和 MCP SDK v2+ 可作为工具的 `inputSchema`。`toJsonSchema` 输出 draft 2020-12、draft-07、OpenAPI 3.0 或 3.1，`fromJsonSchema` 可读回 Type。
- 🧪 **构建期集合论**：预编译把定义归一化为约束集合，自动找出 union 判别键并 switch，删除冗余检查（如 `number > 0` 与 `number >= 10` 相交归一为 `number >= 10`），矛盾定义（如 `id: string` 与 `id: number` 相交）抛 `ParseError` 直接失败构建，避免发布拒绝一切的校验器；ArkType 不是首个编译型校验器，Typia 也在构建期从 TypeScript 类型生成检查，区别是 ArkType 先做集合论归一化、求交和判别再生成代码。
- ⚠️ **迁移差异与限制**：迁移需处理语义差异：`exactOptionalPropertyTypes: false` 下可选键接受 `undefined`，校验同步执行、async `refine` 移到 schema 外，对象跨键 `.narrow()` 最后运行，默认消息改为 ArkType 文案。预编译的独立校验器可校验、断言并作为 Standard Schema，但不支持运行时组合/内省和 locale；运行时才知道的定义需作为 runtime island 或使用 `runtime: "arktype"` 发布完整 ArkType。
- 🎨 **codec 与 encode**：`codec` 将 morph 与其逆配对，任意 Type 的 `.encode` 会反转其嵌套 morph；例如 `number.integer` 与 `Date` 的 codec 可在事件对象中把时间戳解码为 Date、再编码回 number。`string.date.iso.parse` 等 parse 关键字也能编码回字符串，codec 同样可预编译。
- 💡 **错误模型**：`ArkErrors.issues` 是按 `code` 区分的普通对象；issue 的 `message` 不含路径，`summary` 会在前面写路径，配置过的消息按原文显示，内置英文消息不打印具体值。缺失键会使用其值类型的 message，`.label()` 可为每个内置消息命名字段，`.refine()` 的消息在 `.narrow()` 中变为 `ctx.reject({ message, relativePath })`。
- ⚙️ **运行时与语法**：`number` 现在拒绝 `Infinity`，`numberAllowsInfinity` 可全局允许；新增 `en`/`de` locale、`errors` 的 `first`/`none`、`mutatesInput`，每个都按需导入。动态 Type 首次使用时编译，无 narrows/morphs 的 Type 延迟生成 issues；官方称对 moltar 严格用例比 2.2 快约 10 倍。语法新增 `!=`、范围 union 合并、对象 `@` 元数据、`string.nonblank`、`string.url.http` 和 `ambient`。
- 🧭 **开发者体验**：文档每页在 URL 后加 `.md` 即为 Markdown，`/llms.txt` 提供索引，playground 在浏览器运行真实解析器；编辑器支持新增 JetBrains IDE、Neovim 和 Helix，Zed 扩展在等市场审核。

### [ArkType 3.0 正式发布 · ArkType](https://arktype.io/docs/blog/3.0#switching-from-zod)

ArkType 3.0 正式发布，核心变化是引入 @ark/aot 预编译，把 Type 定义在构建时转成独立验证器，同时保持定义写法和 infer 类型不变；官方称其在验证速度、启动成本和包体积上取得领先，并提供从 Zod 一键迁移的 agent skill、Standard Schema/JSON Schema 互操作及 codec 等更新。代价是引入构建步骤，且仅运行时可知的定义需要作为 runtime island 或 runtime: "arktype" 保留。

- 🚀 **正式发布**：ArkType 3.0 已 GA，定位为 TypeScript 最小、最快的验证器，并把预编译作为默认构建方式；官方同时发布从 Zod 迁移的 skill，强调定义继续由 tsc 检查，推断类型不变。
- 📊 **基准表现**：官方基准称预编译 ArkType 在 32 个场景均快于 Zod 4，中位 15 倍，也均快于 Zod 4 的 z.compile，中位 5.3 倍；平均每次验证 658 CPU instructions，比 Typia 的 2,097 低 68.6%；包体积 1.19 kB gzip，比 Typia 的 1.52 kB 低 21.7%；启动基准在 4 个应用中至少 17/20 配对运行少 23.8% 以上指令，但 ajv 在 15 个报错行中有 8 个更快。
- 🧩 **AOT 预编译**：`@ark/aot` 支持 Vite、Rollup、Rolldown、webpack、Rspack、esbuild、Bun、Farm 和 Vitest，驱动覆盖 Node、Bun runtime 与 Next Turbopack；每个 Type 被编译成只 import `arktype/runtime` 的 validator，调用代码不变；Scopes、Modules、Generics、循环 Type、`match` 和 `type.fn` 都可预编译，配置统一放在 `ark.json`，`smallest` preset 以速度换体积，库可在 package.json 中 `ark` 的 `aot: true` 让消费者构建时预编译。
- 🔄 **从 Zod 迁移**：先运行 `npx skills add arktypeio/arktype`，再让 agent 执行迁移；agent 逐 schema 转换并用 typecheck 和测试验证，删除 zod 前对测试未覆盖的 schema 用相同输入与 Zod 原实现比对；依赖只接受 Zod 时（如 MCP SDK v1）保留该调用的 Zod 并告知；加 `and precompile it` 可一并预编译，`onUndeclaredKey` 设为 `delete` 保持 z.object() 删除未声明键行为。
- 🔗 **增量迁移**：迁移可以逐文件进行：未转换的 Zod schema 能直接嵌入 ArkType 定义；`fromJsonSchema` 可读取 Zod 4.2+ 写出的 JSON Schema（会丢失 refinements 和 transforms）及普通 JSON Schema，并用 `.extends()`、`.equals()`、`.overlaps()` 比较；CI 中 `.extends()` 可检查新 API schema 是否仍接受旧 schema 的全部输入。
- 🛡️ **错误与消息**：`message` 按原文显示且不含路径，`issues[].message` 对齐 Zod 的 `issue.message`，`summary` 在消息前写路径；Standard Schema 的 `validate` 返回路径和消息供表单库读取；缺失键使用值级 message，兼作 required_error，`.label()` 可为字段命名；`.refine()` 消息在 `.narrow()` 中变为 `ctx.reject({ message, relativePath })`。验证是同步的，async `.refine()` 移到 schema 外验证后运行；对象 `.narrow()` 等所有键有效后才运行，而 Zod 4 在键失败时也会跑 refine。默认消息用 ArkType 自己的，如 `must be an email address` 而非 Zod 的 `Invalid email address`。
- 🌐 **生态兼容**：每个 Type 都是 Standard Schema 并自行写出 JSON Schema；tRPC、TanStack Form、@t3-oss/env 直接接收，react-hook-form 经 standardSchemaResolver，AI SDK v6+ 与 MCP SDK v2+ 可作为工具的 inputSchema；`toJsonSchema` 支持 draft 2020-12、draft-07、OpenAPI 3.0 和 3.1，预编译后仍保留构建可见的 JSON Schema 读取，OpenAPI 生成器等无需额外配置。
- ⚙️ **构建期集合论**：预编译前 ArkType 将定义归一化为约束集合，自动为 union 找判别键并 switch，删除冗余检查，例如 `number > 0` 与 `number >= 10` 合并为 `number >= 10`；矛盾类型如 `{ id: string }` 与 `{ id: number }` 会抛 ParseError 并失败构建，而不是发布拒绝一切数据的 validator；与 Typia 的区别是先做 set theory 归约和判别再生成代码。
- 📦 **构建代价**：引入 @ark/aot 的代价是构建步骤和构建时间，仅运行时可知的定义会让 standalone build 失败，需要留作 runtime island 或使用 `runtime: "arktype"` 保留完整 Type API；独立 validator 支持 validate、assert 和 Standard Schema，但不能在运行时组合/内省且无 locales；不装插件时动态 ArkType 为 98.1 kB gzip（2.2.9 为 47.8 kB），需预编译来减小发布体积。`type()` 仍可在脚本、REPL 和运行时动态定义中使用。
- 🎨 **codec 与编码**：`codec` 将 morph 与其逆操作配对，每个 Type 的 `.encode` 会反转其嵌套的所有 morph；例如 `EpochMs` 用 `number.integer` 与 `Date` 做 decode/encode，嵌套在 `Event` 中仍可把 `at` 从 0 解码为 Date、再编码回 0；`string.date.iso.parse` 等解析关键字可编码回字符串，codecs 也能预编译。
- ⚡ **其他更新**：其他更新包括 `number` 默认拒绝 Infinity（`numberAllowsInfinity` 放开）、locale 支持 en/de、`errors` 可设 `first` 或 `none`、按需 import 的 `mutatesInput`、动态 Type 首次使用时编译且无 narrows/morphs 时延迟读取 issues、moltar strict cases 比 2.2 快约 10 倍；语法新增 `!=`、范围 union 合并、对象 `@` 描述/meta、`string.nonblank`、`string.url.http` 和 `ambient` scope；编辑器新增 JetBrains、Neovim、Helix，Zed 扩展待审核，文档页可用 `.md` 和 `/llms.txt` 供 agent 读取。
