# [This Week In React #308: Next.js, Storybook, Security, RSC, INP, Hyper Elements, GTKX, RTK, Immer, Jotai | NitroUI, Expo Router, Fabric, RTL, DevTools, Zalando, Safe Areas, Metro, Agents | Effect, Vite, CSS, Node.js, tidy, Rolldown | This Week In React](https://thisweekinreact.com/newsletter/308)

### [调查与表单管理软件 - SurveyJS](https://surveyjs.io/?utm_source=this-week-in-react&utm_medium=email)

SurveyJS 面向 JavaScript 应用提供客户端问卷与表单管理组件，包含 Form Library、Survey Creator、Dashboard 和 PDF Generator，以 SurveyJS 表单 JSON 为核心贯通创建、渲染、收集、分析与 PDF 输出。其定位是可自托管、白标、可扩展的开源替代方案，强调用户保留全部数据所有权，并覆盖无障碍、离线、AI 辅助和一次性商业授权等能力。

- 🧩 **产品构成**：提供四个可组合组件：Form Library 负责渲染和收集表单，Survey Creator 负责拖拽搭建并生成 JSON schema，Dashboard 负责结果可视化，PDF Generator 负责将表单输出为 PDF。
- 📦 **表单渲染**：Form Library 是 MIT 许可的轻量 UI 组件，解析 SurveyJS 表单 JSON 并在任意 JavaScript 应用中即时渲染动态交互表单；支持基础与高级问题类型、条件逻辑和校验，可将回答发送到自有数据库。
- 🎨 **可视化搭建**：Survey Creator 是白标拖拽式表单构建器，自动生成描述结构、布局、样式和行为的 JSON schema；内置丰富 Toolbox、主题编辑器和无需代码的分支逻辑、默认值与计算功能，并可匹配应用设计。
- 📊 **结果分析**：Dashboard 读取 SurveyJS JSON schema 识别数据类型，用交互式图表和表格展示回答；其 Table View 组件支持客户端或服务端分页与过滤，用于实时查看和分析调查结果。
- 🛠️ **PDF 导出**：PDF Generator 使用表单 JSON schema 复现表单布局和内容，可将网页表单转为可编辑 PDF，并用 Form Library 收集的数据预填字段，生成可打印或预填版本。
- ♿ **无障碍合规**：Form Library（v2.1.0+）和 Survey Creator（v2.2.2+）遵循 WCAG、Section 508 和 ARIA 标准，并使用 Axe 验证；支持键盘导航、屏幕阅读器和正确的 ARIA 属性。
- ⚙️ **扩展与主题**：所有库开源，提供 React、Angular、Vue 3 和 Vanilla JS 版本；可定义独立或复合自定义问题类型并加入 Toolbox，也可集成框架组件；主题基于设计令牌，并提供 Bootstrap、Material UI、shadcn/ui 适配器。
- 🔄 **离线能力**：SurveyJS 可完全离线运行，调查、主题和回答保存在本地，用户可在离线状态创建、编辑和收集数据；恢复联网后自动同步数据和更新，形成本地优先体验。
- 🔑 **授权与数据主权**：Form Library 采用 MIT 许可；Survey Creator、PDF Generator 和 Dashboard 采用一次性开发者许可，可永久使用，含 12 个月免费维护及该期间发布版本的永久权利，不按最终用户、多实例或应用额外收费。创建表单、收集回答、管理员、提交、上传和功能均无使用上限，数据存于自有数据库。
- 🌐 **前后端边界**：SurveyJS 仅提供前端 JavaScript UI 库，不存储、访问或跟踪数据，也不提供后端、数据存储和用户管理；需连接任意自有服务器或数据库，并自行实现认证和审批流，官方提供后端集成示例与文档，便于满足 HIPAA、FERPA、GDPR 等自托管合规诉求。
- 🔮 **AI 辅助**：可通过 API 集成 AI，实现自然语言生成表单、翻译和智能内容建议；例如输入“Create a feedback form”即可得到完整结构化表单及其 JSON schema。

### [为 Bootstrap、Material UI 和 shadcn/ui 自定义 SurveyJS 主题适配器](https://surveyjs.io/themes/theme-adapters?utm_source=this-week-in-react&utm_medium=email)

SurveyJS 的 Form Library、Survey Creator、PDF Generator 和 Dashboard 现已共用基于 CSS 变量的协调式设计令牌架构，开发者只需调整一组预定义值即可统一控制外观，而不必在各库中逐条修改 CSS 规则。

- 🧩 **核心机制**：SurveyJS 的 Form Library、Survey Creator、PDF Generator 和 Dashboard 共用基于 CSS 变量的设计令牌架构，开发者通过调整一组预定义值控制整体外观，无需逐条修改各库的 CSS 规则。
- 🎨 **主题与一致性**：该令牌体系支持跨产品的一致样式、便捷主题共享和现代设计系统方法，主题可在多个 SurveyJS 产品间复用。
- 📦 **标准适配器**：针对 Bootstrap、Material UI 和 shadcn/ui 提供主题适配器；它们是 CSS 映射文件，把宿主设计系统变量连接到对应 SurveyJS 设计令牌，以最少 CSS 工作完成集成。
- ⚙️ **框架适配细节**：Bootstrap 适配器让 SurveyJS 控件呈现 Bootstrap 应用的原生风格；Material UI 适配器使其遵循 MUI 的排版、间距、颜色和组件表面；shadcn/ui 适配器对齐其设计令牌与基于工具类的样式模式。
- 🛠️ **自定义设计系统**：若应用扩展 Bootstrap、MUI 或 shadcn/ui 并加入专有组件与样式规则，或使用独立设计系统，标准适配器可能无法复现所有设计决策；可结合 SurveyJS styling skill 与 SurveyJS MCP server 为 AI 编码代理提供指导和最新技术上下文。
- 🧠 **AI 辅助流程**：流程包括安装 styling skill、连接 SurveyJS MCP server，并让 Cursor、GitHub Copilot、ChatGPT 或 Claude 等代理分析应用的设计令牌和样式规则，生成所需的 SurveyJS 令牌映射与定向覆盖，再验证 CSS。
- 🔗 **演示与源码**：GitHub 仓库汇总全部适配器演示，可查看配置并本地运行每个示例。

### [Next.js 16.5 | Next.js](https://nextjs.org/blog/next-16-5)

Next.js 16.5 已发布，主要围绕 Turbopack 构建性能、跨部署远程缓存复用、构建期包分析、默认磁盘缓存清理和按链接导航预取进行改进，并新增 CI 自动升级流程；实验性功能包括 Go Route Handlers 和带沙箱的图片优化安全模式。

- 🚀 **正式发布**：Next.js 16.5 可通过 `npx next@canary upgrade --agent=latest` 让编码代理升级，或运行 `npm install next@latest` 手动安装。
- ⚡ **构建提速**：在 Vercel dashboard 基准中，Turbopack 冷编译约快 4.2 倍，warm cache 约快 2.7 倍；冷缓存峰值内存少 38%，磁盘缓存小 14%；完整生产构建冷启动约快 2.0 倍。其他五个 Vercel 应用峰值内存降低 6%-27%，磁盘缓存最多降低 23%。
- 🔄 **跨部署缓存**：使用 `'use cache: remote'` 的函数在代码及依赖未变时可复用上一部署的缓存条目。Turbopack 会扫描函数和依赖，以函数本身、依赖代码和读取的环境值生成缓存键；若传递依赖或环境值变化则停止复用，无法完整判定依赖时回退到部署专属键，例如动态访问 `process.env[variable]` 或 `parseConfig(process.env)`。条目仍按常规过期和重新验证。
- 📊 **构建期包分析**：新增 `next build --analyze`，在正常生产构建的编译阶段直接生成 bundle 报告，无需再单独运行一次编译；报告中的 JavaScript、CSS 和 source map 与生产部署一致。此前可用 `next analyze --output` 输出到 `.next/diagnostics/analyze`。
- 🛠️ **磁盘缓存清理**：Turbopack 的垃圾回收器在 16.5 默认启用，为所有应用清理未使用的编译产物，使磁盘缓存只随应用规模增长而不随修改次数增长，保持重建速度。该功能在 16.4 以 `turbopackGc` 实验标志引入。
- 🔗 **按链接预取**：`<Link prefetch='navigation'>` 可对单个链接预取目标页面所有可缓存内容，包括原本被 `await navigation()` 延迟的内容；例如“Next unread”进入视口后会预取完整邮件线程，点击时内容已就绪。
- ⚙️ **CI 自动升级**：`next upgrade --ci` 会配置 GitHub Actions 工作流。命令询问检查策略（仅安全公告或每个稳定版）及托管代理（Codex 或 Claude Code），凭据可用 OpenAI/Anthropic API key、Vercel AI Gateway key 或 Claude 订阅；随后打开 PR 添加工作流并帮助将凭据存为仓库 secret。合并后每天检查新版本，命中策略时代理升级应用并开 PR 供审查。
- 🧩 **Go 路由**：实验性原生 Route Handler 支持从 Go 开始：可在 App Router 任意位置添加 `route.go`，Turbopack 将其编译为在该路由路径提供服务的原生可执行文件，其余应用仍用 TypeScript。需 Go 1.24+ 并在 Turbopack 项目中启用 `experimental.goRoutes`；例如 `app/api/hello/route.go` 处理 `GET /api/hello`，编辑后自动重新编译。
- 🛡️ **图片安全模式**：实验性的 `experimental.imgOptSafeMode` 为 `next/image` 提供新的优化实现，组合内存安全图像解码器、进程隔离和 Linux `seccomp` 沙箱，降低处理不可信图片的安全风险。若部署平台（如 Vercel）自带图片优化服务，生产环境可能忽略该选项。

### [Next.js 中的原生语言 | Next.js](https://nextjs.org/blog/native-languages-in-nextjs)

Next.js 16.5 开始实验性支持原生语言，首发 Go：开发者可在 App Router 中通过 `route.go` 编写后端路由，同时 Next.js 启动用 Go 重写 `next start` 服务器的第一阶段。该变化在保留 React、TypeScript 和 Node.js 核心的同时，让高吞吐代理、Webhook 接收和 CPU 密集数据管道等后端负载能在同一应用内使用编译型语言，避免拆分独立服务与部署拓扑。

- 🚀 **实验性落地**：Next.js 16.5 引入 `experimental.goRoutes`，允许在 `app/` 下新增 `route.go` 并以 Go 编写后端路由；同时开始分阶段用 Go 重写 `next start`。React、TypeScript 与 Node.js 仍是框架核心，原生语言用于适合编译型运行时的后端工作负载。
- 📈 **动因变化**：文章称编码代理降低了多语言维护成本：Vercel 上由编码代理驱动的部署从 2026 年初的 3% 增至 11 月的 60%，部署量从首个 10 亿用十年到后续 15 亿仅用十个月；因此团队可按路由选择合适语言，而不必因第二语言新建服务和部署拓扑。
- 🧩 **选择 Go**：Go 被选为首发语言，因为编译速度快以保持 `next dev` 迭代，`net/http` 标准库稳定且无需额外 Web 框架，静态链接二进制适合 `next start` 和 `output: 'standalone'`，内置交叉编译便于未来覆盖不同部署架构，网络栈与低内存占用也适合路由和生产服务器。
- 🔧 **路由约定**：`route.go` 遵循与 `route.ts` 相同的文件系统和 HTTP 方法约定：声明顶层 `GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`HEAD`、`OPTIONS` 函数，签名为 `(w http.ResponseWriter, r *http.Request)`；`HEAD` 回退到 `GET`，`OPTIONS` 自动生成 `Allow` 头，未匹配方法返回 `405`。动态段可用 `r.PathValue("id")` 或 `ParamValues(r, "slug")`，流式响应可用 `http.Flusher`，客户端断连可通过 `r.Context().Done()` 检测；同目录 `.go` 文件、本地与 `internal` 模块导入、`go:embed` 均可用，`const MaxDuration = 30` 会被 Turbopack 静态解析而不执行应用代码。
- ⚙️ **构建机制**：在 `next dev` 中，Turbopack 跟踪 `route.go`、同目录文件、本地包、模块元数据和嵌入资源，只重新编译改动路由；在 `next build` 中，每个 `route.go` 目录被编译进一个共享 Go 可执行文件，生产环境以单个编译进程运行所有 Go 路由，运行时不需要安装 Go 编译器。
- ⚡ **性能收益**：官方对生产负载的 200 次请求基准显示，累计活跃 CPU 时间从 `route.ts` 的 23.412s 降至 `route.go` 的 4.546s，减少 81%，超过 5 倍改善。
- 🔄 **服务器重写**：Next.js 正用 Go 重写 `next start`，首阶段重点是直接调用 `route.go`：Go 服务器拥有公共端口、接收路由表，将匹配的 Go 请求直接交给 Go，不经过 Node.js，同时把 React 渲染和 TypeScript/JavaScript 路由转发给 Node.js。通过 `next start --experimental-new-server` 可试用；早期基准中吞吐从 5,956 提升到 25,818 req/s（4.3 倍），p99 延迟降低 59%，每请求 CPU 降低 37%。目前由 Node.js 服务的 `route.ts`、动态页面和 `public/` 资源仍会多一次代理跳转。
- 📦 **自托管与适配**：`route.go` 和 Go 版 `next start` 可用于 `next start` 与 `output: 'standalone'`；独立构建会复制编译后的 Go 可执行文件并保留权限，生产环境无需 Go 工具链。继 16.2 稳定 Adapter API 后，Next.js 正把原生运行时支持设计进适配器契约，但原生运行时的确切 Adapter API 尚未决定，将在 `route.go` 稳定前定稿。
- 🛠️ **启用方式**：在 `next.config.ts` 中设置 `experimental.goRoutes: true`，在 `PATH` 中安装 Go 1.24 或更高版本，然后添加 `app/api/hello/route.go` 即可试用。
- ⚠️ **当前限制**：实验阶段要求使用 Turbopack，不支持 Webpack；Go 路由始终动态执行，不支持 ISR、`generateStaticParams` 或 `output: 'export'`；React 渲染、Server Actions 和 TypeScript/JavaScript 路由仍运行在 Node.js；构建时针对构建主机的操作系统和架构以禁用 CGO 的方式编译。
- 🔮 **后续计划**：Next.js 计划深化框架内原生集成，并从 Go 扩展到 Rust 等更多原生语言；同时继续用 Go 重写 `next start`，目标是接管路由、静态资源服务、ISR 和缓存，使未使用 Go 路由的自托管应用也能降低服务器开销，并最终确定 Adapters API 的原生运行时契约。

### [Storybook 11](https://storybook.js.org/blog/storybook-11/)

总结失败：模型未返回符合格式的摘要。

### [你需要重新找到产品市场契合（抱歉）](https://newsletter.posthog.com/p/you-need-to-find-product-market-fit?utm_source=twir&utm_campaign=dec2)

PostHog 把内部自我颠覆实验 PostHog Code 中最有价值的 self-driving 拆出并并入 PostHog Web，留下的产品容器则演化为 PostHog Desktop。Desktop 已进入 open beta，围绕多人空间、生成式 UI artifact 和共享业务上下文构建，目标是让产品能够自我构建；文章明确它尚未获得 product-market fit，并借这段经历总结成熟公司在已有 PMF 后再次寻找 PMF 的组织、验证和数据策略。

- 🚀 **开放测试**：PostHog Desktop 已进入 open beta，无需 waitlist；它围绕多人空间、生成式 UI artifact 和共享业务上下文构建，目标是让产品能够自我构建。文章明确它尚未获得 product-market fit，属于进行中的自我颠覆实验。
- 🔄 **自我颠覆路径**：最初是 PostHog Code，一个 agentic coding tool 和 product editor；其中最有价值的 self-driving 被拆出并进入 PostHog Web，留下的容器变成 Desktop。Desktop 与 Web 几乎不共享界面代码，但共享数据，包括同样提供给客户的 MCP。
- 🎯 **写下死法**：自我颠覆要写好进攻，也要理解防守对象：用三四条一句话列出谁或什么会让产品变得不必要。例：Vercel 在生产中运行自家 agent，把缺口做成 AI Gateway、Chat SDK、Agent Stack；AI 模型强到人人能发布软件也会带来颠覆。
- 🏢 **资助攻击者**：把“死亡页”交给 3-5 人小团队，给空白画布，避免现有用户路径干扰，并让团队向创始人而非被颠覆部门汇报；公司同时扮演 incumbent 和种子投资人。
- 📊 **种子轮标准**：用种子轮而非业务单元标准评估：预 PMF 项目通常毛利更低、留存更差、pivot 更多，不应与现有 PMF 产品直接比指标。提前写明评判标准、分配资源和 runway，防止过早关停。
- 🔍 **用户自建信号**：一家大客户把 PostHog MCP 接到 Claude 及其他工具上，搭出 PostHog 2.0 的工作原型。用户开始自行拼装下一代产品，是需求已被证明的信号；通过 MCP、Slack app、Desktop 或 CLI 进入都可以，不必打开 Web app。
- 🧪 **先构建后验证**：现有用户适合改进现有产品，不适合预先验证全新品类；他们的反馈放大机制会倾向否定陌生新事物。PostHog Code 先以 closed beta 发布，用真实用户验证，随后把核心想法整合进 PostHog Web。
- 📈 **失望度调查**：原型出来后先在内部 dogfood，并尽早反复问 Sean Ellis 式问题：如果这个东西消失，你会有多失望。最近一次发布前内部得分为 23%，行业 PMF 基准约 40%；团队会比 churn 更早说出真相。
- 🧠 **使用数据优先**：让使用数据压过所有人的直觉，包括自己：Replay Vision agent 观察 PostHog Desktop 用户的 session recordings，并每天在 Slack 发摘要，经常推翻团队直觉。老用户会带着现有工作流假设评判新版本，新用户没有地图，能显示新东西真正邀请人做什么；两类信号都重要，但不要简单平均。
- 🔑 **不可复制资产**：把新事物建立在攻击者无法复制的资产上，通常是数据、分发或两者兼有。Desktop 共享的是数据而非界面；GitHub Copilot 则建立在全球最大代码库和触达数百万开发者的分发能力上。
- ⚡ **未准备好就发布**：回到 PMF 跑步机会具体地难受：新东西几乎在公司熟悉的每项比较中落后，会反复改名，发布两周就砍掉曾自豪的功能，内部人也说不懂。若这些都没发生，可能并没有真正自我颠覆；但已有收入、真实用户、多年数据和 agent 参与构建，比第一次更有优势。

### [即将发布的 Next.js 12 月安全版本 | Next.js](https://nextjs.org/blog/upcoming-nextjs-security-release-december-2026)

Next.js 计划于 2026 年 12 月 15 日进行预定的安全版本发布，并提前两周通知以便团队安排升级；该版本将修复 Next.js 中多个高危、中危和低危漏洞，同时包含 Vercel 的 Next.js 集成中的一项中危漏洞修复。

- 🗓️ **发布时间**：安全版本定于 2026 年 12 月 15 日（周二）发布，完整安全公告将与版本同时发布，包含影响、受影响版本和升级说明。
- 🛡️ **漏洞范围**：此次发布将处理 Next.js 的八个高危、一个中危和一个低危漏洞，另包含 Vercel 的 Next.js 集成中的一个中危漏洞。
- 🔄 **版本基线**：Next.js 16.5.0 预计于 2026 年 12 月 2 日（周三）发布，因此安全补丁将落在 16.5.x 版本线。
- ⚠️ **提前通知**：由于部分团队可能需要额外时间测试次版本升级，官方提供两周预警，而非常规的一周；建议在补丁发布后升级到已修复版本。
- 🐛 **漏洞赏金**：Vercel Open Source Bug Bounty 用于与安全研究人员协作保护 Next.js 等开源框架，相关问题可发送至 security@vercel.com。

### [\[Flight\] 按值构建 tee 的模型行，而非解析它们 · 作者 acdlite · Pull Request #38313 · react/react · GitHub](https://github.com/react/react/pull/38313)

React Flight tee 在 `enableFlightTee` 后不再把模型行当作 JSON 解析，而是由服务器在生成字节的同一次遍历中按值构建 reader 值并交给 tee，从而避免解析开销，并保持与浏览器端解码语义一致；该改动已合并，但带来未读行成本、初始化顺序差异和更浅的栈溢出深度等限制。

- 🚀 **合并落地**：PR #38313 已合并到 `main`；改动位于 `enableFlightTee` 实验开关之后，tee 从接收并解析 JSON 模型行改为接收服务器构建好的值，模型行不再解析。
- 🧩 **按值构建**：`resolveModel` 原本已对一行每个节点遍历一次；启用 tee 后，它同时根据 `renderModel` 的返回值推导 reader 值：原始值直接传递，对象或数组基于这次遍历的单次属性读取复制，和解析一样忽略对象中的 `undefined` 与自有 `__proto__` 键，并且即使是数组子类或跨 realm 对象也产出普通对象或数组。线上字节值与 reader 值在子节点需要不同值之前保持同一份复制，因此字节来自同一次读取。
- 🔗 **引用与元素**：`$` 字符串由客户端自己的解码器针对 reader 的父级副本解码，引用、chunk 状态和 lazy wrapper 的行为与解析行一致；同一行引用和循环引用走客户端既有的 blocked row 处理；元素由客户端元素代码创建。
- ⚙️ **生命周期钩子**：服务器在每行前后调用 tee 的 `beginRow`/`endRow`，因为 outlining 会在行内运行另一行而可嵌套；每个元素前后调用 `beginElement`/`completeElement`。非模型行、值为字符串等原始值的行、共享 stream 行的 stream entry 和 DEV debug 行仍走解析器；客户端解码失败（例如 manifest 缺失 server reference）会像解析失败一样使所在行报错。
- 🛡️ **隔离与污染**：SSR 与字节流都不与服务器共享对象；它们看到的内容均由遍历读取一次并经 `renderModel` 检查，污染检查也在此处。因此 getter 只读一次，字节不携带的 symbol 键、不可枚举属性或正则匹配的 `input` 不会进入 SSR；该性质在生产与 DEV 都成立，且无需逐个检查对象描述符。
- 📈 **性能收益**：step 0 原型（不是本提交）中，SSR Flight 客户端自身耗时下降 84%，`parseModel` 下降 96%；在同一基准应用（Next.js 三个路由、16 次 VM 启动）上，包含本提交的代码栈在单连接和负载下每个路由的每秒请求数比 `main` 高 8–23%，TTFB 低 9–33%，所有单元格 p < 0.01。
- ⚠️ **时序差异**：模型行在发出时构建，而浏览器在首次读取时初始化；没人读取的行现在也会消耗 SSR 工作，行初始化顺序可能不同。已知差异是：父行渲染时被 outlined 的 Map 或 Set 中的循环引用回到父行，SSR 解析为 null，而浏览器能解析。
- ⚠️ **栈深限制**：构建 reader 值为遍历每一层增加栈帧，因此深层嵌套模型在启用 tee 时会在更浅的深度发生栈溢出。
- 💬 **水合边界**：讨论中指出 tee 与 hydration 数据的行顺序可能不同，从而暴露 reader 既有 bug 并造成 hydration error；作者不在本 PR 处理，留给 Gaearon 的栈从根因修复。没有 tee 时两侧以相同顺序命中同一 bug，所以仍能匹配。

### [React Miami 演讲嘉宾申请](https://docs.google.com/forms/d/e/1FAIpQLSe_aB6HVCocGrUA-m6caBbCLS8jkkhC0MFobCEH2znR2wACig/viewform)

React Miami 2027 已开放演讲申请，会议将于 2027 年 4 月 29-30 日线下举行，演讲时长 22 分钟，CFP 截止 2026 年 12 月 22 日，录用通知最晚 2027 年 1 月 11 日发出。征稿面向 React 生态的广泛主题，鼓励首次演讲者、多投稿和体现个人视角，禁止公司或产品推销及招聘导向内容；入选者差旅住宿由主办方承担，并可能首次加入西班牙语演讲，演讲录制将在会后约一个月发布。

- 🗓️ **征稿时间**：React Miami 2027 的 CFP 将于 2026 年 12 月 22 日截止，所有演讲者将在 2027 年 1 月 11 日前通过邮件收到录用或拒绝通知。
- 💻 **会议与时长**：会议为线下两天，2027 年 4 月 29-30 日举行；每场会议演讲时长 22 分钟。
- 📝 **征稿范围**：面向 React 生态广泛主题，欢迎开发者分享教学、问题解决故事、鲜为人知的技术、自助或团队方法，以及独特的 React 构建经验；可提交多个想法。
- ⚠️ **内容限制**：演讲不应成为公司或产品广告或推销，也不应以招聘开发者为中心；不确定是否符合时仍建议提交。
- ✅ **演讲者支持**：入选演讲者的差旅和住宿由 React Miami 承担；不要求社交媒体粉丝量，并为首次演讲者保留讲者名额。
- 🧠 **AI 使用**：可以用 AI 头脑风暴、打磨和强化想法，但投稿应体现自己的声音和视角，突出个人特点有助于入选。
- 🌐 **语言与视频**：今年考虑首次增加西班牙语演讲，申请者可选择是否愿意用西班牙语演讲；约 2 分钟的视频摘要非必需但强烈鼓励。
- 📦 **录制与行为准则**：演讲将被录制，约在会议结束一个月后提供；演讲者需遵守与参会者和工作人员相同的 Code of Conduct。

### [I Built a React Tool to Trace Where a 464 ms Click Spent Its Time](https://hackernoon.com/i-built-a-react-tool-to-trace-where-a-464-ms-click-spent-its-time)

react-inp-blame 是一个将浏览器 Interaction to Next Paint (INP) 与 React 提交对齐的调试工具，帮助定位慢点击中具体组件或事件处理器的耗时。它通过关联 Event Timing、Long Animation Frames API 和 React DevTools hook 数据，生成包含组件渲染数量和阶段的报告，并已在 1.0 版本提供稳定的 API 和报告结构，但准确度尚未达到作者设定的标准。

- 🚀 **发布与版本**：react-inp-blame 0.1.0 于 2026 年 9 月 17 日发布到 npm，1.0.0 于 10 月 10 日发布，无运行时依赖，MIT 许可证，面向需要调试 React 应用 INP 的开发者。
- 🧩 **核心机制**：工具利用 Event Timing 获取交互 ID 和时序，Long Animation Frames API 记录脚本及强制样式布局时间，并通过 React DevTools 使用的开发者工具钩子监听提交后遍历 fiber 树统计渲染组件数。它保留最近八次输入，用事件时间戳关联提交与交互；绘制后发生的渲染作为后续报告独立计时。
- 🛡️ **兼容与降级**：该库依赖非稳定 React API，会检查 react-dom 版本是否在 17 到 19 之间以及 fiber 树结构，不符合时关闭组件名部分并警告一次，但仍继续报告。CI 覆盖 react-dom 17.0.2 至 19.3.0、Next.js 14.2.35 至 16.3.5 及 Vite 6.4/7.3/8.3 等。
- ⚡ **性能开销与包大小**：每次报告自带 overheadMs，自测 24 次报告耗时 0.1 至 3.2 ms，首次按键异常 12 ms；实验场景 0.5 至 5.6 ms。生产环境需显式开启并设置 sampleRate。auto 包 gzip 35.8 KB，徽章面板 7.1 KB，web-vitals 路径 0.9 KB，OTel 路径 1.6 KB。
- 🔍 **典型场景诊断**：演示中慢渲染报告 251 个组件重建耗时 2552 ms；布局抖动报告 881 ms 强制样式布局；重样式风暴 773 ms 浏览器更新屏幕且无脚本；处理器阻塞报告 onClick 耗时 120 ms 且无渲染；级联效果 INP 仅 16 ms 但绘制后 100 ms 发生 401 组件渲染，INP 不计入。
- 🧪 **准确度与限制**：作者在 hyperdx 和 kaneo 上评估 0.25.0，62 个判定中 8 对 35 错 19 误导，未达到自设的至少 38 对最多 6 错标准。1.0.0 承诺 API 和报告字段在 1.x 保持稳定，不承诺准确度。生产 React 构建使用组件计数而非渲染耗时，组件名应视为线索。
- 🛠️ **集成方式**：提供 Vite 插件 inpBlame 和 Next.js 包装器 withInpBlame，均默认只在开发环境运行。Next.js 15.3 至 16.2 需在 instrumentation-client.ts 中增加额外导出。与 web-vitals 5.1+ 集成可仅用构建步骤保留组件名，或通过 attributeINP 发送完整报告到 Sentry/GA4。
- 🔮 **实验性 OTel 集成**：react-inp-blame/otel 仍为实验性，将归因信息作为 react_inp_blame.* 属性添加到 OpenTelemetry web vitals 管道发送的 INP 事件中，不导入任何 OTel 或供应商 SDK，属性名可能在次版本中变化。

### [note inc. 如何借助 Modern Web Guidance 将现代 Web 指南遵循率从 61% 提升至 94% | Blog | Chrome for Developers](https://developer.chrome.com/blog/mwg-with-internal-component)

Google 的 Modern Web Guidance 已进入稳定阶段，它把 Web 平台最佳实践与浏览器兼容数据作为技能注入编码代理，帮助其生成更符合标准的 HTML、CSS 和客户端 JavaScript。note inc. 在其 Next.js/React 生产代码克隆上对两款商业前沿编码代理做了 180 轮、6 个 UI 场景和 19 项浏览器检查的对比，显式启用指南后主模型的标准遵循率从 60.8% 升至 94.0%，并显示它最适合补充现有 note-ui 组件库覆盖不到的交互与性能场景。

- 🚀 **正式稳定**：Modern Web Guidance 现已稳定，面向使用编码代理的 Web 开发者提供经专家审核的 Web 开发最佳实践，用于提升生成代码的标准遵循度。
- 🏢 **落地背景**：note inc. 是日本大型创作者与媒体平台，月活超过 9000 万，Web 应用使用 Next.js 和 React，并维护内部 React 组件库 note-ui；其前端团队已将 AI 编码助手纳入开发流程。
- 🧪 **评估设计**：note 在生产 Next.js 代码库克隆上覆盖 6 个真实 UI 场景，比较无指南、仓库内隐式可用、显式提示三种条件，共执行 180 次运行，涉及两款商业前沿编码代理；通过 Chromium 和 WebKit 自动测试检查渲染后的 DOM、布局与计算 CSS，对照 19 项标准。
- 🎯 **场景与标准**：六个场景包括删除确认对话框、滚动收缩头部、富用户提示、FAQ 手风琴、会员注册表单和文章页渲染；标准涵盖 Esc、背景点击关闭、头部从 120px 缩至 64px、悬停与键盘焦点提示、单开 FAQ、输入时不报错而失焦校验，以及 LCP 图片优先级和离屏图片懒加载。
- 📊 **遵循率结果**：Agent A 主模型从 60.8% 提升到隐式指南 76.5%、显式指南 94.0%，净提升 33.2 个百分点；Agent B 从 75.8% 提升到 86.2%、90.0%，净提升 14.2 个百分点，两项均 p < 0.001。
- 🧩 **原生机制**：指南让代理用原生声明式能力替代自定义 JS：滚动收缩头部采用 `animation-timeline: scroll()` 在合成器线程运行动画；工具提示使用 `Popover API` 的顶层定位；FAQ 使用 `<details name="faq">` 获得页内查找自动展开；LCP 主图使用 `fetchpriority="high"`；表单使用 `autocomplete` 与语义 HTML。
- ⚡ **性能与采用**：这些改造消除了主线程滚动监听、工具提示的坐标计算和额外包体，并让 FAQ 可被 `Ctrl+F` 找到；在 431 个引入指南后的 PR 中，`fetchpriority` 采用率提升 28%，自动填充采用率提升 69%。
- 🎨 **设计系统冲突**：显式且无条件要求遵循 Web 指南时，代理会优先选择原生 `<dialog>` 或 `<input>`，即使已有 note-ui 组件；note 因此不把指南当作全有或全无的开关，而是在仓库说明中定义明确优先级。
- 🛠️ **规则层级**：`AGENTS.md` 要求先优先 `note-ui` 组件及既有约定，如 `useDialogState` 和 react-hook-form；组件未覆盖或无法满足时再查阅 `modern-web-guidance`，冲突时只通过组件支持的 props 和 attributes 应用指南。
- ✅ **工程启示**：组件库适合维护品牌一致性，现代浏览器原生能力更适合补足滚动、弹出层、加载优先级和表单可访问性；团队应在仓库文件中写明优先级，并在真实 Chromium/WebKit 运行时验证生成结果。

### [前端测试——来自 Palantir 超过一百万行 TypeScript 的经验教训](https://www.meticulous.ai/blog/lessons-from-a-decade?utm_source=react_link&utm_medium=newsletter&utm_campaign=26q4_3&utm_content=link)

Meticulous.ai 创始人基于在 Palantir 十年管理大型 TypeScript 前端的经验，总结出前端测试的三条关键教训：测试是少数可能让工程速度翻倍的投入，而维护成本决定测试策略成败；应通过最小切割、稳定 API 边界和少量高价值测试控制成本；最终应转向记录真实交互、自动维护视觉快照测试，以接近 100% 覆盖并摆脱手写测试的维护负担。

- ⚡ **测试杠杆**：文章认为纯工程改进大多只能带来增量提速，前端测试是唯一可能让工程速度翻倍的投入，因为团队大量时间耗在影响面搜索、手工验证、线上问题定位和上下文切换上。
- 🛠️ **维护成本**：固定预算下，长期可负担的测试数量与单个测试的维护成本成反比；降低单测维护成本可指数级提升测试总价值，策略要么极快判断并更新快照，要么避免更新测试。
- 🎯 **最小切割**：单元测试和集成测试应选择最小 API 切割：尽量少 mock、优先切在稳定且贴近领域的 API 上，同时让边界内代码足够复杂，避免机械地按单个函数、类或组件写测试。
- 🧩 **组件测试**：文章不建议写 Enzyme 或组件测试，因为 UX 和 DOM 结构变化会让测试脆弱且维护昂贵；更可靠的做法是把复杂逻辑抽到工具函数中单独测试。即使 BlueprintJS 这类复杂组件库，Enzyme 测试的回报也不总是明确。
- 📈 **覆盖率边界**：前端手写单元测试超过 50% 覆盖率往往属于过度投资，会拖慢团队；不应追求 100% 覆盖，而要判断每个测试带来的价值是否高于其成本。
- 🔗 **稳定 API 集成测试**：应寻找应用中稳定 API 与高频变化值承载复杂度的位置；例如 `MapboxGL` 用 `style spec` JSON 映射渲染截图，新增测试只需放入 JSON 文件，快照可更新且测试很少因公开 API 变化而失效。
- 🏢 **内部服务案例**：Palantir 一个后端服务用三元组文件测试：数据库对象、查询和期望结果快照；查询格式稳定时，测试写一次后无需更新，覆盖随文件增加而增长。
- ✅ **测试组合**：手写测试建议为足够复杂的逻辑写单元测试，写少量集成测试覆盖关键模块协作，再保留少量端到端冒烟测试；端到端测试不应覆盖所有边缘情况，否则 UX 演进时维护成本极高。
- 🔄 **自动化路径**：大型 Web 应用有数万个边缘情况，手写和维护测试无法接近 100% 覆盖；开发者在 `localhost`、staging 和 preview URL 上的真实交互流可被记录，用于自动生成回归测试并解决 N² 重测问题。
- 🚀 **Meticulous**：文章称 Meticulous.ai 记录每次交互并理解每段执行代码，维护覆盖近 100% 代码的视觉快照测试套件，覆盖 UI、用户流程、逻辑、分支和 feature flags，并可从浏览器调度层起保持确定性以减少 flaky；它还支持采样生产流程。

### [Hyper Elements：智能体的内容引擎](https://www.hyperelements.dev/)

Hyper Elements 发布 v0.5，以 MIT 协议开源，定位为面向 agent 的内容引擎：agent 编写 React/JSX，工具将其渲染为邮件、网页、PDF 和图片，并在真实客户端中检查，通过 `validate()` 等给出错误、lint 和垃圾评分，再反馈修改建议形成闭环。它面向 Claude Code、Codex、Cursor、Copilot 等 agent，宣称相较 React Email 在 agent 基准中快 2.6 倍、少写 3.4 倍 token，并强调类型安全、本地客户端预览、安全转义和确定性输出。

- 🚀 **正式发布**：Hyper Elements v0.5 以 MIT 协议开源，定位为 agent 的内容引擎；安装包为 `@hyper-elements/react`，用 React/JSX 描述内容。
- 📦 **多产物渲染**：同一份设计可渲染为 Email、Page、PDF 或 Image；示例 `render(<Email><TarnShipped/></Email>)` 输出 `tarn-shipped.html` 和 `.txt`。
- ⚡ **Agent 基准**：官方称相较 React Email，agent 基准快 2.6 倍、写入 token 少 3.4 倍；明确支持 Claude Code、Codex、Cursor、Copilot 等 agent。
- 🔄 **Agent 闭环**：工作流为 Create、Check、Validate、Fix：agent 写 JSX 后检查各客户端，运行 `validate()` 获取错误、lint 和垃圾评分，再按每条 finding 的修改建议修复并循环直到通过。
- 🧩 **校验反馈**：`validate()` 能指出如 root 元素不能设置 padding、应放到 `Column` 或 `Section`；同时给出 a11y、preview text、unsubscribe 等 lint 警告和垃圾评分，例如 3.4/10，并解释 +1.6 缺少退订链接、+0.9 CTA 含糊。
- 🌐 **本地客户端检查**：`renderInEmailClients(html, { dark: true })` 可本地生成 Outlook、Gmail、Apple Mail 及暗色版本文件，无需测试发送、账号或上传；也能用 JS 库或 CLI 检查既有 HTML 邮件，并标记如 Classic Outlook 丢弃按钮 padding、`borderRadius` 变直角等兼容问题。
- 🎨 **响应式与个性化**：样式支持类型安全，如 `fontSize`、`fontWeight` 和 `mobile` 覆盖；`Row` 在窄屏堆叠，`MergeTag` 可将 `first_name` 转为 `{{first_name}}` 并适配服务商语法，同时生成纯文本版本。
- 🛡️ **安全与确定性**：所有值都会转义，禁止 `javascript:` 链接，不使用 eval，可在严格 CSP 下运行；`render(<Launch />)` 两次结果一致，无时钟和随机性，便于缓存与预渲染。
- 🧪 **自定义元素**：`defineElement` 可定义具名、带类型的自定义块，例如要求 `name` 和 `photo`；缺参时报 `prop/required`，团队和 agent 可像内置元素一样复用与校验。
- 🔗 **集成方式**：提供 `npx skills add hyper-elements/hyper-elements` 安装 agent skill，也可在 `CLAUDE.md` 或 `AGENTS.md` 添加规则；运行于 Next.js、Node.js、Server Components 和 React 18/19，可配合 Resend、AWS SES、Postmark、SendGrid、Nodemailer 发送。

### [在本地测试 Outlook 和 Gmail 中的 HTML 邮件 · Hyper Elements](https://www.hyperelements.dev/docs/email-client-emulator)

Hyper Elements 发布免费 JavaScript/TypeScript 库 `@hyper-elements/email-clients` 和 `@hyper-elements/cli`，用于在本地检查已有 HTML 邮件并预览 Outlook、Gmail、Apple Mail 等客户端的渲染效果。它无需 React、账号、API key 或测试发送，邮件不会上传，可在本机、CI 或编码代理中毫秒级运行，帮助团队在发送前发现客户端兼容性问题。

- 🚀 **正式发布**：发布 `@hyper-elements/email-clients` 库和 `@hyper-elements/cli`，可检查 Hyper Elements 邮件或 MJML、React Email、邮件构建器、手写 HTML 等完整邮件，无需 React 环境、账号、API key 或测试发送，邮件也不会上传。
- 🧩 **核心机制**：`renderInEmailClients()` 接收邮件或完整 HTML 字符串，返回每个客户端自包含 HTML 预览，并给出客户端删除、重写内容及诊断；CLI 提供 `check`、`preview`、`--findings --json` 等命令。
- 🎯 **客户端覆盖**：支持 classic Outlook 97%、Outlook.com 和新 Outlook 99%、Outlook for Mac 98%、Gmail Web 99%、Gmail App 98%、Apple Mail 98%、Yahoo Mail 99%、AOL Mail 99%，更多客户端仍在开发中。
- 🧪 **准确性方法**：通过在真实客户端中测试数千封邮件，测量其删除、重写和布局行为并逆向工程模型，平均准确率 98%；每次发布还会用未参与建模的邮件对真实客户端回归测试，classic Outlook 按 Word 的布局规则模拟。
- ⚙️ **配置与暗色**：支持 `emailClients`、`dark`、`widths`、`computers`、`fonts` 设为 `inline` 等选项；Apple Mail、Outlook for Mac、Yahoo Mail 和 AOL Mail 可生成暗色预览，classic Outlook 的暗色模式尚未测量。
- 🛠️ **本地与自动化**：可在 Mac、Linux、CI 和代理循环中毫秒级运行，同一邮件结果确定；CLI 配合 `playwright-core` 可打开预览并收集 findings，无浏览器时仍写出预览文件并返回 `no-browser`，`check --json` 可只做不绘制的兼容性检查。
- 📈 **对比截图服务**：相比截图服务，该模拟器免费、无需账号和 API key、在本机运行、毫秒级返回，并提供每个客户端预览及改动说明；截图服务通常需付费账号、上传邮件并按测试等待分钟级结果。
- ⚠️ **限制**：预览不是最终发送的邮件，发送用 HTML 仍由 `render()` 返回；模拟器平均准确率为 98% 而非 100%，支持客户端有限，Outlook App、Samsung Email 等由检查覆盖但未全部模拟。

### [GTKX 2.0 已发布 | GTKX](https://gtkx.dev/blog/gtkx-2-0)

GTKX 2.0 于 2026 年 11 月 30 日发布，把 1.6 中通过 opt-in flag 预览的行为转为默认，并移除 1.x 弃用的 API；它让开发者用 TypeScript 和 React 组件编写 Linux 上的 GTK/Adwaita 原生应用，由 Node.js 持有进程并运行 GLib 主循环，开发和测试基于 Vite 与 Vitest。此次更新还带来默认 Adwaita、精简构建、更贴近 GJS 的 GObject API、原生 Storybook、标签页导航、键盘测试、双架构部署和一键升级，属于需要按迁移指南处理的破坏性版本。

- 🚀 **正式发布**：GTKX 2.0 于 2026 年 11 月 30 日发布，beta 从 9 月 2 日开始；1.6 中通过 opt-in flag 预览的 2.0 行为现已成为唯一行为，1.x 期间弃用的 API 已移除。新建应用可使用 `npm create gtkx@latest` 或 `pnpm create gtkx@latest`。
- 🎯 **平台定位**：GTKX 只面向 Linux 上的 GTK 与 Adwaita，并暴露该平台的完整能力，而不是提供跨平台子集。
- 🧩 **核心机制**：开发者用 TypeScript 编写 React 组件，GTKX 将其渲染为真实的 GTK 和 Adwaita 控件；Node.js 持有进程并在其中运行 GLib 主循环，因此应用是普通 Node 程序，可使用 npm 包，开发与测试工具基于 Vite 和 Vitest。
- 📦 **精简构建**：GTK 和 Adwaita 始终绑定，`gtkx.config.ts` 的 `libraries` 只列应用额外使用的命名空间；生成的类注册自身定义，生产构建只保留应用实际触达的绑定。JSX 元素来自 `@gtkx/jsx/gtk`、`@gtkx/jsx/adw` 等按命名空间拆分的子路径，资源通过 `?resource`、`?icon`、`?font` 或 `?url` 后缀从所在位置导入。
- 🔄 **GJS 兼容**：更多 GObject API 采用 GJS 的形状：Variant 用 `new GLib.Variant(signature, value)` 构建并用 `deepUnpack()` 读取，应用用 `application.runAsync(argv)` 运行，记录构造器调用记录的原生 `new` 构造器，`bindPropertyFull` 接受 GJS 风格转换，用未知属性构造对象会抛出 `TypeError`；GJS 示例转换到 GTKX 所需改动更少。
- 🎨 **Storybook**：`gtkx storybook` 打开原生 Storybook 浏览器，可浏览项目故事、编辑参数、录制动作并实时查看修改；同一批故事也可在 Vitest 中作为测试夹具运行。
- 🧩 **标签页文档**：`@gtkx/navigation` 的 `createTabViewNavigator` 可在 `AdwTabView` 中以标签页打开任意数量文档，并提供标签栏和标签总览。
- 🧪 **按键测试**：`userEvent` 按键盘方式发送按键：每个键到达当时聚焦的控件，未被任何控件处理的键到达窗口绑定，因此 `{Tab}` 可移动焦点。
- ⚡ **双架构部署**：`gtkx deploy --arch x64,arm64` 可在一次运行中为两种架构构建软件包，`deploy.architectures` 用于设置默认架构。
- 🔧 **一键升级**：`gtkx upgrade` 将项目或工作区中的所有 GTKX 包迁移到同一发布版本并安装；从 2.0 起，更新到下一个版本只需一条命令。
- ⚠️ **要求与迁移**：GTKX 2.0 要求 Node.js 26.7+ 和 React 19.3+，`@gtkx/testing` 要求 Vitest 5；包为 ESM-only，应用需设置 `"type": "module"`。升级应用前应阅读 Upgrading to 2.0，其中列出移除的 API、行为变更和升级命令；1.x 的安全更新随此版本结束。

### [Redux Toolkit 发布 v2.16.0 · reduxjs/redux-toolkit · GitHub](https://github.com/reduxjs/redux-toolkit/releases/tag/v2.16.0)

Redux Toolkit v2.16.0 是一次功能版本发布，延续面向 Redux Toolkit 3.0 的路线图：将 Immer 升级到 11.2.14，为 reducer 和 RTK Query 缓存更新带来显著性能提升，同时新增 RTK Query 缓存写入、移除、预取和刷新控制能力，改进 listener middleware 的错误与条件检查，并修复 2.15.0 的内存和 `retainFor` 回归。

- 🚀 **版本发布**：`v2.16.0` 为功能版本，继续 3.0 路线图，包含 Immer 升级、RTK Query API 扩展、listener middleware 增强和 2.15.0 回归修复；大部分性能收益无需改代码。
- ⚡ **Immer 性能**：Immer 升级至 `11.2.14`，所有 `createSlice` reducer 和 RTK Query 缓存更新都会经过 Immer；基准中 10k 数组切换一项从 1.04ms 降至 11.4µs，约 91x，10 次链式切换约 89x，添加一项约 33x，RTKQ 风格 action 序列约 4.8x；finalize 改为只冻结修改副本和新值，冻结数组复制改用 spread，恢复 loose iteration，并减少 proxy trap 开销；可选 `enableArrayMethods` 插件未默认开启，开启后 10k 数组删除一项约 143x、10 次链式删除约 209x。
- 🧩 **upsert 选项**：`upsertQueryEntries` 增加可选第二参数，三个布尔选项默认均为 `false` 以保持现有行为：`ignoreEarlierFetches` 忽略 upsert 时已在运行的 fetch 结果，`keepRequestState` 保留现有条目的 status、requestId、error 和时间戳，`keepUnusedDataTimer` 不重启现有条目的 `keepUnusedDataFor` 计时器；用于 websocket 等外部写入与在途请求并发的场景，选项类型导出为 `UpsertEntriesOptions`。
- 🛡️ **受保护 undo**：`updateQueryData` 返回的 `undo` 现在接受 `{ ifUnchanged: true }`，仅当缓存数据仍是该更新写入的值时才应用 inverse patches，避免覆盖更新的数据或已删除条目；普通 `undo()` 保持无条件行为，多个重叠乐观更新时建议在错误路径同时触发 invalidation。
- 📦 **removeQueryData**：新增 `api.util.removeQueryData(endpointName, arg, options?)`，同步执行并在移除条目时返回 `true`；`onlyIfUnused: true` 会跳过仍有订阅者的条目并返回 `false`，支持 `serializeQueryArgs` 和 infinite queries；移除会中止运行中请求、清理定时器和轮询、解析 `cacheEntryRemoved`，挂载中的 `useQuery` 等回到 `isLoading` 并重新获取，lazy hooks 重置为未初始化且不重新获取，`initiate()` 创建的订阅被丢弃。
- 🔄 **刷新上限**：`refetchOnFocus` 和 `refetchOnReconnect` 现在可在 `createApi`、hook 和 `initiate()` 订阅层级接受秒数；数字表示数据至少这么旧或没有数据时才在 focus/reconnect 时重新获取，`0` 等同 `true`，多个订阅者使用不同值时只要任一条件满足即触发。
- 🔗 **prefetch Promise**：`api.util.prefetch` 和 `usePrefetch` 回调现在返回 Promise，请求完成时 resolve，已有请求则加入，无需获取时立即 resolve，且永不 reject；同时支持 infinite query 端点，无缓存时获取第一页，有缓存时按普通 infinite query refetch 处理。
- ⚙️ **立即失效修复**：在 `invalidationBehavior: 'immediately'` 下跟踪查询运行期间到达的 invalidations；请求结束时若其新提供的 tag 在请求开始后被 invalidated，有订阅者则 refetch，无订阅者则移除，多次 invalidation 合并为一次 refetch，也覆盖 infinite queries；默认 `'delayed'` 行为不变，官方建议关注 mutation 后陈旧数据的应用尝试该模式。
- 🧠 **listener 增强**：listener middleware 的 `take` 和 `condition` 第二参数支持 `{ timeout?, checkCurrent? }`；`checkCurrent: true` 会先用触发 action 和当前 state 调用 predicate，匹配则 `condition` 立即 resolve `true`，`take` 立即 resolve `[triggeringAction, currentState, currentState]`；`autoJoin: true` 的 fork 任务（含嵌套 fork）抛错现在会以 `raisedBy: 'fork'` 报告给 `onError`，不改变任务结果或使父 listener 失败，cancellation 不报告；已 settle 的 `ForkedTask.result` 会保留 `{ status: 'ok', value }` 或 `{ status: 'rejected', error }`，仅在 listener 被取消或任务仍运行时完成才 reject。
- 🐛 **内存回归修复**：修复 2.15.0 中 `initiate()` 结果通过闭包保留 settled store state 导致的二次方内存增长，`abort` 改为调用时查找运行中请求；2000 个并发 fetch 的基准中，GC 后保留内存从 356 MB 降至 23 MB；`retainFor` 改为在最后订阅者离开或请求 settle 时只设置一次截止时间，后续 unsubscribe 使用正常 `keepUnusedDataFor` 计时，并修复 `retainFor` fetch 期间 unsubscribe 会移除条目并中止请求的问题。
- 🛠️ **其他修复**：默认 `retry` backoff 在每个延迟结束后移除 abort listener；包根导出 `WritableNonArrayDraft`，`WritableDraft` 对非数组对象解析到它，修复 `declaration: true` 下导出推断 slice 或 actions 的 TS4023/TS4058 错误；`copyWithStructuralSharing` 仅在旧对象存在对应 key 时复用旧值，修复 `useLazyQuery` 新 arg 仍显示旧缓存数据和陈旧 `queryFn` 结果；`upsertQueryData` 不再把 infinite query 的 `{ pages, pageParams }` 嵌套为额外页；`autoBatchEnhancer` 分别跟踪每个订阅并让通知期间的变更在下一批生效；调用点传入的 `initialPageParam` 会存入缓存条目并在 `refetch()`、`fetchNextPage()`、轮询和 invalidation 后复用。
- 📚 **文档更新**：新增 Request Behavior 页面，说明调用何时发起请求、加入运行中请求或使用缓存，多个强制 refetch 选项的优先级，触发 refetch 的条件以及 `retry` 组合方式，并提供从 TanStack Query 迁移的对比表；Cache Behavior 聚焦数据保留时长、`retainFor` 和条目提前移除方式；Automated Re-fetching 用两条规则替代大型 tag 匹配矩阵；修正 `useQueryState` 结果类型签名。

### [发布 v11.2.14 · immerjs/immer · GitHub](https://github.com/immerjs/immer/releases/tag/v11.2.14)

Immer 发布 v11.2.14 bugfix 版本，围绕大型冻结数组更新和新数据存储做多项性能优化，修复 `useStrictIteration` 在 finalize 阶段被忽略的问题，并让 `current()` 对未触碰部分采用结构共享。开启 auto-freeze 时，官方基准显示多个场景有数倍到上百倍提速；关闭 auto-freeze 时多数场景快 1.1-1.5 倍。

- 🚀 **版本发布**：Immer v11.2.14 是 bugfix 版本，重点提升大型冻结数组更新与新数据存储性能，修复 finalize 阶段忽略 `useStrictIteration` 的问题，并调整 `current()` 的共享行为。
- ⚡ **冻结策略**：`produce` 不再对整个结果做深度冻结，而是在 finalize 时冻结每个被修改 draft 的副本，并且只遍历真正新增的值；冻结 10k 数组切换单项从约 1.04ms 降至 11.4µs。
- 🧩 **Proxy 优化**：`get` trap 先返回原始值再执行 `isDraftable` 检查；`set` trap 对自有属性跳过原型链遍历，并直接写自有数据属性，即使原型链存在同名 setter 也不调用；数组 draft 直接调用对象 trap，不再走 `arguments` 改写。经代理数组执行 `find()` 后赋值等更新快 10-45%。
- 📦 **冻结数组拷贝**：`shallowCopy` 对 frozen array 改用 spread 语法而非 `slice()`，因为 V8 下 spread 拷贝冻结数组更快。
- 🔄 **数组方法插件**：`enableArrayMethods` 在 `splice`、`shift`、`unshift`、`sort`、`reverse` 后延迟到需要时再构建 base item 的 `Set`，避免每次 O(n)；10k 数组移除单项约快 30-40 倍，基准表中该场景为 143 倍，10 次链式移除为 209 倍。
- 🔍 **新数据遍历**：finalize 遍历新赋值对象时提前跳过原始值，使用索引循环替代 `forEach` 闭包，并用 `Object.keys` 替代 `Reflect.ownKeys`；存储新获取的 1k 项 API 响应约快 2 倍。
- 📊 **综合基准**：开启 auto-freeze 时，v11.2.14 相比 v11.2.13:10k 数组 10 次链式切换快 89 倍、添加一项快 33 倍、经 `find` 更新快 2.7 倍、100 项更新快 8.9 倍、RTKQ 风格动作序列快 4.8 倍。关闭 auto-freeze 时多数场景快 1.1-1.5 倍，运行间测量波动约 20%。
- 🐛 **useStrictIteration 修复**：修复 11.0 起 finalize 遍历始终使用 strict iteration 的问题；该设置由 10.2 的 `setUseStrictIteration()` 引入，之前只影响 `current()`。默认 loose 模式恢复更快的 `Object.keys` 遍历；若 draft 放在新对象的 symbol 或非枚举键下，需要 `setUseStrictIteration(true)` 以确保被 finalize。
- 🔗 **current 结构共享**：`current()` 不再深拷贝 draft 树中未冻结且未触碰的部分，而是直接返回原状态对应部分，符合已有文档描述；在关闭 auto-freeze 的大状态上，可避免单次调用耗时达到数十毫秒。修改返回值可能同时修改原状态中未冻结的对象，应视为只读或先复制计划修改的部分。

### [发布 Release 2026-11-28 19:23 · TanStack/router · GitHub](https://github.com/TanStack/router/releases/tag/release-2026-11-28-1923)

TanStack Router 发布 release-2026-11-28-1923，包含 5 个提交，核心变更是让 Start 的 Vite 插件在 Vitest 测试运行中执行，并同步更新 React Start、Solid Start、Vue Start、router-cli、router-generator、router-plugin 等相关包版本。

- 🚀 **正式发布**：TanStack Router 发布 release-2026-11-28-1923，基于 main 分支的 5 个提交，发布说明中列出的核心功能变更为 start: run Start's Vite plugin in Vitest test runs（#8965，@schiller-manuel）。
- 🧪 **Vitest 集成**：Start 的 Vite 插件现在会在 Vitest 测试运行中启动，使使用 Start Vite 插件的测试流程在 Vitest 下获得一致的插件行为；对应 PR #8965。
- 📦 **相关包版本**：本次发布包含 @tanstack/react-start@1.170.0、@tanstack/react-start-rsc@0.1.69、@tanstack/router-cli@1.168.1、@tanstack/router-generator@1.169.0、@tanstack/router-plugin@1.170.0、@tanstack/router-vite-plugin@1.167.50、@tanstack/solid-start@1.170.0、@tanstack/start-plugin-core@1.173.0、@tanstack/vue-start@1.170.0。

### [发布 v3.1.0 · pmndrs/jotai · GitHub](https://github.com/pmndrs/jotai/releases/tag/v3.1.0)

Jotai 发布 v3.1.0，重点提升内部状态一致性并适配 React Activity，同时清理 v3 中剩余的废弃工具；变更覆盖异步依赖保留、store 变更检测、未协调 atom 以及隐藏状态下值展示等内部与 React 层修复，降低状态不同步和依赖误清理风险。

- 🚀 **发布 v3.1.0**：Jotai 发布 v3.1.0，改进内部状态一致性与 React Activity 支持，并移除剩余废弃工具。
- 🧩 **依赖保留**：修复内部依赖清理逻辑：被取代的 promise 完成时不 prune dependencies（#3391）。
- ⚙️ **store epoch**：通过 store epoch 检测 `store.set` 是否发生变化，以提升内部变更判断的一致性（#3399）。
- 🧪 **unreconciled atoms**：新增 internals 层面的 unreconciled atoms 支持（#3396）。
- 🔄 **React Activity**：修复 React Activity 中隐藏时设置的值无法展示的问题（#3403）。
- 📦 **移除废弃工具**：移除 v3 中剩余的废弃工具（#3379）。

### [重写开源库：Awesome Reveal | Dennis Morello](https://morello.dev/blog/rewriting-awesome-reveal)

2026 年 10 月，作者从零重写过去 12 个月 npm 下载量达 2,384,058 次（最后一周 67,685 次）的 react-awesome-reveal，并将其演进为零依赖的 Awesome Reveal 1.0：核心仅封装 Intersection Observer 与 Web Animations API，React、Vue、Astro 通过薄适配包接入，服务端渲染由纯 CSS 兜底。此次重写移除 Emotion 和十个效果组件，发布 react-awesome-reveal v5 及 @awesome-reveal/react，在压缩体积的同时要求 v4 用户迁移，并为后续 Svelte、Solid、Angular 适配铺路。

- 🚀 **重写发布**：2026 年 10 月 10 日启动重写，Awesome Reveal 1.0 将原 React 专用 v4 拆为无依赖 core、@awesome-reveal/react、Vue 和 Astro 适配包；仓库采用 pnpm workspace，react-awesome-reveal v5 仅重导出 @awesome-reveal/react，旧导入路径继续可用。
- 🧩 **核心机制**：core 零依赖，封装 Intersection Observer API 与 Web Animations API，对外 API 收缩为 reveal 和 cascade；其可行性来自两项 API 分别自 2021 年 9 月和 2023 年 3 月进入 Baseline Widely available。React 的 useReveal 与 Vue 的 Reveal 基于 createReveal 重建（#278、#279），框架包只适配各自生命周期。
- ⚡ **体积预算**：测试会打包一个只导入 reveal 和 cascade 的样例，gzip 后达到 1,580 字节即失败；每个包都设有类似的体积上限。
- 🛠️ **移除旧实现**：删除 Fade 到 JackInTheBox 的十个效果组件，改用原生 keyframe 数组按需动画；移除 Emotion、v4 的 reverse 退出动画，并将 React 最低版本提高到 18，以减小包体并改善 SSR、React 19 与 React Server Components 兼容性。
- 🛡️ **SSR 兜底**：reveal.css 在无 JS（@media (scripting: none)）或打印时重新显示元素；对未接管的服务端标记先以纯 CSS 保持隐藏 5 秒，超时后即使脚本从未运行也会显示。该方案不需要内联样式，严格 CSP 无需 'unsafe-inline'，且仅在 screen 媒体生效，prefers-reduced-motion 时不保持隐藏；等待元素获得焦点会提前显示，水合前也有效。
- 🐛 **框架适配**：React 修复延迟挂载子元素的 ref 遗漏，以及 Suspense/Activity 每次重新显示时重复播放已完成入场；Astro 不再静默忽略被 HTML 解析器移出 <awesome-reveal> 的标签（如 <p> 内的 <div>），而是在浏览器报错。另将 data-reveal 更名为 data-awesome-reveal，避免 Foundation 6 对任意 [data-reveal] 启动 Reveal 模态框。
- 🔄 **迁移策略**：react-awesome-reveal v5 仅通过 `export *` 从 @awesome-reveal/react 重导出，旧导入路径保留，但使用 v4 API 的代码仍需按迁移指南修改；它是该包最后一个主版本，只获得 @awesome-reveal/react 1.x 更新，不会获得 2.0。
- 🧠 **Agent Skills**：每个 Awesome Reveal 包都附带 skills 目录，文档提示 AI agent 读取已安装包内的 skill，以便按当前版本给出用法；作者认为公开库现在都应随包发布 agent skills。
- 🌐 **后续适配**：下一步适配 Svelte、Solid 和 Angular；作者复盘称应从第一次提交就采用模块化结构，而不是先做 React-only v5，并强调要成为自己库的第一个用户。

### [Button Sounds — 为你的 UI 打造触感音效](https://buttons.joshwcomeau.com/)

总结失败：模型未返回符合格式的摘要。

### [发布 eslint-plugin-mobx@1.0.0 · mobxjs/mobx · GitHub](https://github.com/mobxjs/mobx/releases/tag/eslint-plugin-mobx%401.0.0)

eslint-plugin-mobx 发布 1.0.0，主要变化是全面转向 ESLint 9.10+ 和 10 的 flat config，并移除旧配置与若干规则；仍使用 ESLint 8 或更旧版本、或使用 eslintrc 的项目需继续留在 0.2.x。

- 🚀 **支持范围**：仅支持 ESLint 9.10+ 和 10，peer dependency 改为 `^9.10.0 || ^10.0.0`；不再依赖 `@types/eslint`，因为 ESLint 自带类型。
- 🧩 **配置变更**：`configs.recommended` 现在是 flat config；移除 eslintrc 配置和 `flatConfigs`，需将 `pluginMobx.flatConfigs.recommended` 替换为 `pluginMobx.configs.recommended`。
- ⚠️ **规则移除**：移除 `missing-observer` 规则，需自行用 `observer` 包裹组件，或使用 `mobx-react-plugin` 在构建时统一包裹。
- 🔄 **替代规则**：移除已废弃的 `no-anonymous-observer`，改用 `react/display-name` 并设置 `componentWrapperFunctions: ["observer"]`。
- 🧭 **升级建议**：使用 ESLint 8 或更旧版本、或仍使用 eslintrc 的项目应继续使用 `eslint-plugin-mobx` 0.2.x。

### [发布 · bvaughn/react-resizable-panels · GitHub](https://github.com/bvaughn/react-resizable-panels/releases)

react-resizable-panels 在 11 月 13 日至 28 日连续发布 4.22.1 至 4.27.0，重点增强 `Workspace` 的键盘可访问性与标签管理、拖拽和布局动画状态、吸附点、布局保存与 SSR 稳定性，并修复表单控件、popover、双击重置和像素尺寸保持等交互问题，提升复杂可调整布局的可靠性和可访问性。

- ♿ **键盘移动标签页**：4.27.0 为 `Workspace` 增加标签页键盘移动模式：聚焦标签后按 `Ctrl+M` 开始移动，方向键及 `Home`、`End` 选择目标位置并由 drop indicator 显示，`Enter` 确认，`Escape` 或焦点移开取消；每步由视觉隐藏的 `aria-live` 区域播报，并可用 `getKeyboardMoveAnnouncement` prop 和导出的 `KeyboardMoveAnnouncementArgs` 类型替换默认文本，例如用于翻译；`TabRenderProps` 新增 `onBlur`，`aria-keyshortcuts` 包含 `Control+M`，自定义标签元素应展开这些 props。
- 🎨 **拖拽状态与动画**：4.26.0 让 `Group` 和 `Grid` 在分隔条或轨道边界被拖动时添加 `data-resizing` 属性，并持续到初始布局应用完成，便于用 CSS transition 动画化释放吸附、键盘或命令式 API 等布局变化；新增 `useIsResizing` hook 在拖动时返回 `true`；面板尺寸改为分数 `flex-grow` 值（约 `0.4` 而非 `40`）以支持增删面板动画，新加面板初始为 `flex-grow: 0`（原为 `1`），可能影响断言 `style.flexGrow` 的测试，布局和保存布局仍为百分比，仅内联样式变化。
- 🎯 **吸附点**：4.25.0 增加 snap points：面板、轨道和 tabset 可调整到的大小，拖动分隔条吸附到最近点，方向键移动到下一个点；`Panel` 和 `Grid` 轨道新增 `snapSizes`，`Group` 和 `Grid` 新增 `snapBehavior`（“on-drag”为默认，“on-release”在释放时吸附）；`Workspace` 新增 tabset 字段 `snapWidths`、`snapHeights` 和 `snapBehavior` prop。
- 🛠️ **布局恢复修复**：4.25.1 修复 `useDefaultLayout` 在存储值无效（如非法 JSON 或 `null`）时渲染抛错，改为忽略该值；修复 `Panel` 或 `Grid` 轨道的 `expand()` 在因键盘、拖动或 `setLayout` 等方式折叠后恢复 `minSize` 或过期尺寸而非最近尺寸，且 props 变化不再遗忘尺寸。
- 🐛 **SSR 布局偏移修复**：4.24.3 修复 `defaultLayout` 尺寸为 0 的面板（如保存的折叠面板）在 `Group` 挂载前渲染为展开，导致服务端渲染时布局偏移的问题。
- 🐛 **双击重置保存修复**：4.24.2 修复 `Separator` 或 `Gridline` 的双击重置未被报告为用户交互，导致 `onlySaveAfterUserInteractions` 不保存该操作的问题。
- 🐛 **Popover 拖拽修复**：4.24.1 修复位于打开 popover（如 `<div popover>`）后面的 `Separator` 仍可拖动，包括在 `Group` 内部渲染的 popover。
- 🔄 **Workspace 标签交互**：4.24.0 在支持 `moveBefore` 的浏览器中，移动标签不再重载 iframe、暂停媒体或使聚焦元素失焦；点击已选中的展开可折叠或浮动 tabset 标签，或按 `Enter`、`Space`，现在折叠 tabset（报告“collapse”）类似 IDE 工具窗口，除非 workspace 为 `disabled`，此前无操作；点击部分被覆盖的浮动 tabset 已选标签仅置前；`disabled` workspace 中点击折叠 tabset 的标签或标题空白不再展开，点击标签仅选择；拖到 workspace 边缘且该边缘有折叠 tabset 的标签会加入该 tabset 而非其他 tabset 旁，这些目标有 `index`，因此 `disableDrop={({ target }) => "edge" in target}` 不会拒绝它们。
- 🧩 **Workspace API 扩展**：4.23.0 为 `Workspace` 新增 `onBeforeModelChange` 以阻止用户更改（如关闭未保存标签）、`resizeSplit` 按 id 设置 split 子项尺寸、`dragSourceInfo` 传递拖入标签来源；`addTab` 新增 `target` 和 `size` 选项，`ParentTabset.addTab` 新增 `region` 和 `size`；`classNames` 和 `styles` 可为 tabset、tab、split 及其状态的函数；新增 `lazyTabContent` 延迟到首次显示才挂载内容；`hiddenTabBehavior` 现在适用于不可见标签，折叠 tabset 的选中标签和被最大化 tabset 覆盖的 tabset 标签也会“unmount”或“activity”。
- ⚙️ **表单控件不触发标签拖拽**：4.22.1 让 `Workspace` 标签内的表单控件（`input`、`select`、`textarea`、表单控件标签、可编辑内容及 `role="checkbox"` 等表单控件角色）按下时不再选择或拖动标签，类似按钮，便于标签内显示重命名输入框；其他元素可用 `data-tab-ignore` 属性退出该行为。
- 🐛 **像素尺寸保持修复**：4.22.1 修复 `groupResizeBehavior: "preserve-pixel-size"` 面板和 `Grid` 轨道在组调整尺寸后约束或 `groupResizeBehavior` 改变时错误调整（如折叠面板展开）；修复其用键盘或 `collapse()` 折叠时若组在折叠期间调整尺寸，展开到错误尺寸而非折叠前像素尺寸的问题。

### [Sashay：适用于网页的滑动窗格](https://vcarl.com/sashay/)

Sashay 提供以可拖拽边缘为核心的多窗格布局：每个窗格仍是普通视图，新增控制只有边缘，支持吸附、惯性抛出、底部栏、深层导航折叠和 URL 保存，定位在完全自定义 UI 与固定响应式布局之间。

- 🚀 **发布与安装**：发布 `@vcarl/sashay` 1.3.1，可通过 `npm i @vcarl/sashay` 安装；React 绑定位于 `@vcarl/sashay/react`，要求 React ≥19，核心为 0 运行时依赖，ESM only，MIT 许可。
- 🧩 **窗格布局**：用 `<Sashay>` 包裹多个 `<Pane>`，每个窗格是普通视图，唯一新增控件是窗格间的边缘；拖拽边缘即可调整宽度，无空间时窗格会滑到相邻窗格下方。
- ⚙️ **吸附与抛出**：边缘吸附到分母不超过 6 的简单分数，网格随容器变宽而变细；快速抛出可按松手速度越过一到两个吸附点，速度取最后 90 ms，慢速拖拽仍精确落点。
- 🛠️ **底部栏**：任意窗格可在底部添加栏，用于筛选、设置或目录；栏会展开覆盖在窗格上，在手机上行为一致。
- 🧭 **导航栈折叠**：可无限下钻；不再适合显示的窗格折叠为细窄 spine，每个保留标签页，千层深度下拖拽成本保持平坦。
- 🔗 **URL 布局**：打开的窗格、宽度和展开的底部栏编码为短代码放入 URL，分享链接后对方看到相同布局。
- ♿ **无障碍与性能**：每个边缘支持键盘操作并暴露 `aria-valuenow`；在 1000 个窗格下拖拽帧耗时低于 2 ms。

### [Agent 技能 | Stately](https://stately.ai/docs/skills)

Stately 发布了一套面向编码智能体的 Agent skills，覆盖 Claude Code、Codex、Cursor、OpenCode 等工具，让智能体能够识别代码中隐式的状态机、审查可能引入状态缺陷的改动、对流程做模型检查，并编写和迁移 XState 状态机；安装既可通过 `npx skills add` 只装技能文件，也可作为 Claude Code/Codex 插件连同 Stately MCP 服务器一起接入。

- 🚀 **skills 发布**：Stately 推出可通过 `npx skills add statelyai/skills` 一键安装的技能包，适用于 Claude Code、Codex、Cursor、OpenCode 等编码智能体；只装单个技能时用 `--skill stately` 指定名称。
- 🧩 **五个技能**：包含 `stately`（查找隐式状态机、审查状态缺陷、模型检查流程、把开关标志显式化）、`xstate-v5`（编写、审查、迁移 v5 状态机）、`xstate-v6`（依据已安装包文档编写、审查、测试和迁移 v6）、`state-management`（建模与重构应用状态）、`readme`（保持 README 与代码同步）。
- ⚙️ **插件与命令行**：在 Claude Code 中依次执行 `/plugin marketplace add statelyai/skills` 和 `/plugin install stately@stately`，插件内含 `stately`、`xstate-v5`、`xstate-v6` 并连接 Stately MCP；Codex 下对应 `codex plugin marketplace add statelyai/skills` 与 `codex plugin add stately@stately`。
- 🔗 **MCP 连接**：`npx skills add` 只安装技能文件；其他智能体需手动添加 MCP 服务器 `https://mcp.stately.ai/mcp`。要在 Stately 中保存和打开模型需登录 MCP：Claude Code 运行 `/mcp` 登录 stately，Codex 运行 `codex mcp login stately`。
- 💡 **调用方式**：在请求中提到 Stately 即可触发，例如 Use Stately to find all of the implicit state machines in my app；也可在 Claude Code 用 `/stately:stately`、在 Codex 用 `$stately` 显式调用。
- ✅ **无额外依赖**：查找、审查和模型检查这三类操作不需要 XState、不需要 Stately 账号，也不需要 MCP 连接，安装技能文件后即可离线使用。
- 🏢 **自托管**：查找、审查和检查本身无需服务器；自托管部署把 MCP 端点暴露在 `/api/mcp`，其工具列表以及面向仅支持 stdio 客户端的桥接方式见 Conversion API and MCP 文档。

### [本月 React | TMiR 2026-11：一个时代的终结](https://share.transistor.fm/s/ccb00547)

提供的正文是播客节目页控件集合，包含预告、额外内容、完整转录、章节、订阅平台、分享与嵌入入口，并链接至网站，但未给出可整理的技术文章正文，因此无法形成具体技术变更摘要。

- 💬 **播客页面**：页面提供 Trailer、Bonus、Full Transcript 和 Chapters 等入口，并包含 View the website 链接。
- 🔗 **订阅与分享**：列出 Apple Podcasts、Spotify、Pocket Casts、Overcast、YouTube 等订阅平台，并提供 Share、Embed、Start at 等操作。
- ⚠️ **内容缺失**：原文未包含文章正文或技术说明，仅有播放器与订阅控件，无法提炼版本、功能机制或影响范围。

### [NitroUI | 使用 React 和 TypeScript 构建原生应用](https://nitro-ui.com/?utm_source=margelo_newsletter&utm_medium=email&utm_campaign=nitro_ui&utm_content=sponsor_ad)

NitroUI 推出以 React 和 TypeScript 构建原生应用的方案，核心是让 React 在主线程同步更新原生视图，并通过 Nitro 从 TypeScript spec 生成 Swift/Kotlin 类型化绑定；同时内置面向编码代理的 agent skills，目标是在保留 React 组件、hooks 和 state 开发体验的同时减少对原生语言细节的依赖。

- 🚀 **框架发布**：NitroUI 支持用 React 和 TypeScript 构建原生应用，可通过 `bunx create-nitro-ui@latest MyApp` 创建项目并开始开发。
- ⚡ **主线程同步渲染**：React 在主线程同步更新原生视图，流程为 Tap → React renders → Commit → UIKit updates → Idle；不等待异步 render pass，执行方式接近平台原生代码。
- 🔗 **Nitro 原生桥接**：Swift 和 Kotlin 模块通过 Nitro 生成的 typed bindings 调用，绑定由 TypeScript spec 生成。
- 🧠 **面向编码代理**：从界面到原生模块 spec 都使用 TypeScript；新应用内置指向 SDK 文档的 agent skills，使小型、快速模型也能正确使用。
- 🧩 **React 开发模型**：组件、hooks 和 state 按现有 React 方式工作，开发者可沿用已有心智模型。
- 💻 **单组件原生界面**：示例从 `nitro-ui-renderer` 引入 `View`、`Text`、`TextInput`，用 `onTextChanged` 和 `change.text` 实现真实原生文本框及输入实时预览，无需接触 Swift 或 Kotlin。

### [Expo Router 58：更加原生](https://expo.dev/blog/expo-router-sdk-58-even-more-native)

总结失败：模型未返回符合格式的摘要。

### [DeployPulse | 面向 React Native 的托管式 OTA 更新](https://deploypulse.io/)

DeployPulse 提供面向 React Native 的托管 OTA 更新服务，支持 expo-updates 与 CodePush 两种协议，并可通过更换 SDK 包和 serverUrl 从 CodePush 迁移；平台以全球边缘分发、无需应用商店审核、按错误率自动回滚、分阶段发布、代码签名和按 MAU 计费为核心，目标是让既有 CodePush 或 Expo Updates 用户继续以原有工作流安全发布热更新。

- 🚀 **托管 OTA**：为 React Native 提供托管式 OTA 更新，修复和功能可直接推送到设备，跳过应用商店审核，并在版本开始失败时自动回滚。
- 🧩 **双协议支持**：同时支持 expo-updates 和 CodePush 协议：可将 expo-updates 指向 DeployPulse，或使用维护的 CodePush SDK 分支 @deploypulseio/react-native-code-push；多数服务只实现其中一种，DeployPulse 可在同一账户下同时运行两种协议。
- 🔄 **CodePush 迁移**：从 CodePush 迁移只需替换为同 API 的 SDK 分支、把 serverUrl 从 appcenter.ms 改为 apps.deploypulse.io，属于配置变更而非原生改造，下一次应用构建即可上线，并可保留自有签名密钥。
- ⚡ **CLI 发布**：通过 npm i -g @deploypulseio/dpctl 安装 CLI，使用 dpctl release-react MyApp ios -d Production -t 1.0.* 发布；示例中 2.4 MB bundle 上传后部署到 3,847 台设备并在数秒内上线，流程为安装 CLI、连接项目、推送更新三步。
- 🛡️ **自动回滚**：可设置错误率阈值，平台跨整个安装基数监控版本表现，而非逐台设备判断；当某版本超过阈值时，将所有用户回滚到上一个正常版本。
- 🎯 **发布控制**：支持按 semver 定位特定应用版本、按百分比分阶段放量，并管理 Production 和 Staging 等环境；仪表盘可一键回滚、暂停进行中的发布，或将 Staging 中验证过的版本提升到 Production。
- 📊 **监控协作**：实时跟踪下载量、活跃安装量和错误率，并按国家拆分；支持基于角色的权限邀请团队成员，协作管理发布。
- 🧪 **CI 集成**：可从现有 CI 流水线用一条命令发布，支持 GitHub Actions、GitLab CI、Jenkins、Bitrise 和 CircleCI；示例使用 deploypulseio/setup-dpctl@v1 与 DEPLOYPULSE_ACCESS_KEY 密钥。
- 🔑 **代码签名**：启用代码签名并上传自有密钥后，每次发布都会在发布时签名，设备在应用前会拒绝被篡改的更新；示例使用 RS256。
- ✅ **兼容范围**：兼容裸 React Native 的 iOS/Android 项目、Expo prebuild/CNG（通过 config plugin，无需手改原生代码）和 EAS Build 的开发/发布二进制；Expo Go 不适用，EAS Update 是被 DeployPulse 替代而非并行运行，每个应用只能有一个 OTA runtime。
- 📦 **按 MAU 计费**：按月度活跃用户而非席位计费，带宽包含在各档，应用、部署和发布数量不限；Free 为 10,000 MAU、100 GB 带宽、3 个月 bundle 保留且无信用卡要求，付费从 Starter $20/月（50,000 MAU、1 TB）到 Pro $500/月（1,500,000 MAU、25 TB），企业版可定制，付费 bundle 保留 1 至 3 年；付费档带宽超出按 $0.01/GB，Free 为硬上限。

### [RFC：框架无关的 C++ Fabric 宿主契约，作者 birkskyum · 拉取请求 #1041 · react-native-community/discussions-and-proposals · GitHub](https://github.com/react-native-community/discussions-and-proposals/pull/1041)

React Native 社区的 discussions-and-proposals 仓库出现 RFC #1041，提出框架无关的 C++ Fabric Host Contract，目标是让非 React 渲染器通过 JSI 直接驱动 Fabric 而不经过 React Fiber，并在 RFC 1018 及 react/react-native#59032 的 for frameworks 可见性基础上补齐实例句柄、事件转发、UIManager 状态重定基、跨平台事件钩子和空 surface 生命周期等契约；该 PR 目前仍为 Open，需至少 1 个 approving review 才能合并。

- 🧩 **核心提案**：RFC 1041 提议补齐框架无关的 C++ Fabric Host Contract，让非 React 渲染器可通过 JSI 直接驱动 Fabric，而无需 React Fiber，并延续 RFC 1018 与 react/react-native#59032 的 for frameworks 可见性工作。
- 🛠️ **宿主接口**：要求提供不依赖 JSI 的 opaque InstanceHandle 工厂与 EventTarget 转发；配套实现 PR react/react-native#60393 增加 InstanceHandle::createOpaque 和 EventTarget::getOpaqueHostNodeId。
- 🔄 **状态与事件**：规定 UIManager newest-clone 状态重定基语义，并结合 react/react-native#59984 的 Yoga 同级节点重排修复；还要求跨平台对齐 RawEvent、EventListener、UIManagerMountHook，并在 RCTHost 与 ReactHost 上定义空 surface 生命周期。
- 📦 **参考实现**：solid-native 的 fabric-host 包提供参考实现，覆盖 0.87.0 和 0.88.1，且保持零 React、零 Solid；仓库还维护 native/react-native-boundary.json 原生边界清单。
- ⚠️ **待审状态**：该 PR 当前为 Open，含 4 个提交，已请求 rubennorte 评审并等待回复；合并至少需要 1 个 approving review，尚未合并。

### [RFC：重构 I18nManager（运行时 forceRTL，不再左右互换），作者 zoontek · 拉取请求 #1042 · react-native-community/discussions-and-proposals · GitHub](https://github.com/react-native-community/discussions-and-proposals/pull/1042)

React Native 社区提出 RFC #1042，计划重构 `I18nManager`：让 `forceRTL` 在运行时生效，取消 RTL 下 `left`/`right` 样式的自动交换，并改为通过应用配置在两个平台上启用 RTL 支持，以简化行为并与 Web 对齐。该 RFC 目前仍为 Open，相关实现与配套改动已拆分为多个 PR。

- 🧩 **核心提案**：重构 `I18nManager` 以简化 RTL 行为：`forceRTL` 运行时生效，`left`/`right` 不再自动互换，RTL 支持由应用配置提供。
- ⚡ **运行时 forceRTL**：RFC 明确 `I18nManager.forceRTL()` 在运行时应用，对应实现 PR 为 react/react-native#60460。
- 🔄 **取消左右交换**：RTL 下 `left`/`right` 样式不再被自动交换，与 Web 行为一致；配套 PR #60459 移除交换，另有 #60458 推动改用 `start`/`end` 样式。
- ⚙️ **配置启用 RTL**：RTL 支持改为通过应用配置在两个平台启用，而不是依赖 `I18nManager` 对左右样式的交换逻辑。
- 🔗 **实现与状态**：主实现 PR 为 react/react-native#59404，并提及 `I18nUtil.forceRTL` 方法签名变更；RFC #1042 目前为 Open，尚未合并。

### [RFC：在 React Native DevTools 中运行未经修改的 Chrome DevTools 扩展 · V3RON · Pull Request #1039 · react-native-community/discussions-and-proposals · GitHub](https://github.com/react-native-community/discussions-and-proposals/pull/1039)

该 RFC 提议让 React Native DevTools 直接加载未修改的 Chrome DevTools 扩展，目标是沿用 Chrome 的 API 形状，避免为 RN 单独维护扩展版本；方案接续从未实现的 RFC0978，目前 PR 仍为 Open，尚未合并，并附有可工作的原型和部分设备验证。

- 📝 **RFC 状态**：该 PR 仍为 Open，只有 1 个 commit，尚无 review 或 label；提案接续从未实现的 RFC0978，延续其与 Chrome 保持相同 API 形状的原则，但替换原有设计。
- 📦 **扩展加载**：集成方通过 dev-middleware 的 `unstable_extensions.paths` 传入扩展路径，并由一个实验 flag 控制；支持 Chrome Web Store 的 `.crx`、`.zip` 和解压目录，其余配置来自 `manifest.json`。
- 🔑 **Chrome 同构**：签名包按 Chrome 的方式校验并保留 Chrome extension id；Electron shell 以类似 Chrome 的方式承载扩展，每个扩展使用独立源 `rndt-extension://<id>/`，`chrome.*` 在任何扩展脚本前由 session preload 注入，后台上下文运行在隐藏窗口。
- 🧩 **API 兼容**：所有 `chrome.*` API 均存在；在 RN 中有意义的 API 包括 panels、`inspectedWindow`、network、runtime、storage、后台上下文、content scripts、tabs、debugger 等已实现，其余以 Chrome 精确形状的惰性 stub 保留，确保特性检测不崩溃；锚点列表说明哪些 API 在 RN 中永远不可能真实实现及原因。
- ⚙️ **调试与内容脚本**：Electron shell 利用 inspector proxy 已有的多调试器支持，在前端 CDP 会话旁再开自己的 CDP 会话；content scripts 在应用内运行，由 `@react-native/metro-config` helper 按 `run_at` 注入开发 bundle，使 Redux、Relay、MobX 等在加载时查找 DevTools hook 的库能找到它。
- 🧪 **原型验证**：原型仓库 `V3RON/react-native-devtools-plugins` 中，五个安装量最高的 React 生态 DevTools 扩展未修改运行于 Expo SDK 58 / RN 0.88 应用；RFC 对每部分设计标注了设备观察、Electron 验证或仅设计状态。
- 💡 **生态影响**：目标是在 RN DevTools 中直接使用 Chrome DevTools 扩展生态而无需重写，替代 Rozenite 插件、Expo DevTools Plugins 和独立工具并存的现状，扩展作者可维护一个可在 Chrome 测试的构建。

### [给编码代理的提示词：将 React Native 的可触摸组件和滚动视图迁移到 react-native-gesture-handler 3（Touchable、ScrollView、FlatList） · GitHub](https://gist.github.com/janicduplessis/ebee359a6a625e23455529363bbbd05b)

一份面向编码代理的 GitHub Gist 提示要求把 React Native 应用中的触摸组件和滚动视图迁移到 react-native-gesture-handler 3，让按压由原生手势系统识别，从而避免在按钮或卡片上开始滚动时闪现按压反馈，同时尽量保持外观、反馈值和交互不变。

- 🚀 **迁移目标**：把 React Native 应用中的触摸组件和滚动视图迁移到 `react-native-gesture-handler` 3，使按压由原生手势系统识别；这样从按钮或卡片上开始滚动时，不会先触发按压反馈。
- 📦 **依赖与构建**：使用 `react-native-gesture-handler` 3.4.0 或更高版本；Expo 可用 `npx expo install react-native-gesture-handler`，若 SDK 解析到更老的 3.x，需显式安装 3.4+ 并加入 `expo.install.exclude`，避免 `expo install --fix` 降级；含原生代码，需要重新做原生构建。
- 🧩 **根容器**：应用根部最外层包裹 `GestureHandlerRootView` 并设置 `style={{ flex: 1 }}`；React Native `Modal` 内的内容需要单独再包一层 `GestureHandlerRootView`。
- 🔄 **替换 Touchable**：把 `react-native` 的 `Pressable`、`TouchableOpacity`、`TouchableHighlight`、`TouchableWithoutFeedback` 换成 `react-native-gesture-handler` 新的 `Touchable`；不要使用 Gesture Handler 仍导出的同名旧组件。
- 🎨 **新 Touchable 属性**：`style` 是普通样式而非 `({ pressed }) => ...`，`children` 也不是函数；按压视觉改由 `activeOpacity`、`underlayColor` 与 `activeUnderlayOpacity`、`activeScale`、`androidRipple`、`animationDuration` 等属性控制；`onPress`、`onLongPress`、`delayLongPress`、`onPressIn`、`onPressOut`、`hitSlop`、`disabled`、`testID` 可继续使用。
- ⚠️ **透明度与禁用态**：设置 `activeOpacity` 后，原生按钮接管视图透明度并忽略样式中的 `opacity`，禁用控件应改用 `defaultOpacity`；Gesture Handler 3.3/3.4 在 Android 上只在挂载时应用 `defaultOpacity`，需给组件一个随禁用状态变化的 `key` 以重新挂载。
- ♿ **可访问性**：需要显式传入 `accessible`，同时保留 `accessibilityRole` 为 `button`；React Native 的 `Pressable` 默认设置 `accessible`，而新的 `Touchable` 不会。
- 🧠 **自定义按压动画**：基于 Reanimated 的弹簧按压动画仍留在 Reanimated 中：用 `createAnimatedComponent(Touchable)` 包裹，保持原有 `onPressIn`/`onPressOut`，并传 `immediatePressOut={false}`，让滚动视图内的快速点按仍显示动画；不要用只执行固定时间曲线的 `activeScale` 替代弹簧。
- 🔄 **替换滚动组件**：把 `react-native` 的 `ScrollView` 和 `FlatList` 换成 Gesture Handler 版本；两者都要换，因为 React Native `FlatList` 中的 `Touchable` 在开始滚动时仍会触发按压；`Animated.createAnimatedComponent(ScrollView)` 及 Reanimated 的 `Animated.ScrollView`/`Animated.FlatList` 也要改用 Gesture Handler 组件。
- 🔗 **第三方与例外**：第三方滚动组件通过自身属性接入 Gesture Handler 的 `ScrollView`，如 FlashList 的 `renderScrollComponent`、keyboard-controller 的 `ScrollViewComponent`；`SectionList` 没有 Gesture Handler 版本，保持不动。
- 🛡️ **Lint 防回归**：为来自 `react-native` 的六个组件名添加 `no-restricted-imports` 规则，提示改用 `react-native-gesture-handler` 的 `Touchable`、`ScrollView`、`FlatList` 或应用共享 pressable；ESLint 和 oxlint 中设置 `no-restricted-imports` 的 override 会替换基础规则而非合并，需在每个 override 重复条目，并覆盖所有 lint 共享包的配置。
- 🧪 **测试 mock**：测试渲染这些组件时，用 React Native 的 `Pressable` mock `Touchable`，因为 3.4 的 `jestSetup.js` 没有 mock 它；在 `jest.mock` 工厂中使用顶层 `import type { PressableProps } from 'react-native'`，采用命名导入以避免新 lint 规则误报，不要使用内联 `import('...')` 类型。
- 🎨 **样式库适配**：若样式库通过 Babel 插件重新绑定 React Native 组件，例如 Unistyles，需要确认它是否也重新绑定 Gesture Handler 组件；如果没有，就把依赖主题的样式以内联方式传给这些组件，以便跟随主题变化。
- 🔧 **改动边界**：除迁移外不改变外观、按压反馈值和交互；若仓库有共享按钮或 pressable 组件，优先在共享组件中修改，而不是逐个调用点修改。
- ✅ **验证步骤**：运行项目格式、lint、类型检查和测试；在模拟器或真机上给共享 pressable 的 `onPressIn` 和 `onPress` 加临时 `console.warn`，从卡片或按钮上开始拖动滚动时不应有日志，点按时应出现日志并响应；手指静止约 150 ms 后再移动仍会短暂触发按压，与原生 iOS 按钮一致；移除日志后报告改动文件及未能迁移项。

### [为什么我们要加倍投入单一代码库：Zalando 基于 React Native 的移动应用](https://engineering.zalando.com/posts/2026/11/doubling-down-on-one-codebase.html)

Zalando 在过去一年半把 iOS 和 Android 应用迁移到 `React Native` 与自研 `Rendering Engine`，目前每平台约 100 个屏幕中 90% 以上已运行在该方案上，其中 iOS 与 Android 共享一套代码，Web 仍独立；在 AI 编程代理让多端重复实现变便宜之后，Zalando 仍决定加倍投入单代码库，下一步把 Web 纳入同一套代码，并通过 core 与 adapters 分离解决跨端耦合。

- 🚀 **迁移现状**：约每平台 100 个屏幕中 90% 以上已运行在 `React Native` 和 `Rendering Engine` 上，iOS 与 Android 共享代码而 Web 仍独立；迁移屏幕的无崩溃会话率高于 99.95%，应用当前仍以 brownfield 方式把 RN 作为嵌入式库运行，独立 RN 外壳在建设中。
- 🔄 **OTA 发布**：客户交互基本在 JavaScript 层，可不经 App/Play Store 发布替换；原生版本上线后约需 1-1.5 周覆盖 80% 活跃用户，OTA 每 1-2 周发布并在后台下载、下次启动生效，多数最新版本设备几天内可用，目标缩短到每几天。
- 🧩 **核心架构**：`Rendering Engine` 用 entities 描述页面内容、rules 将 entity 映射到 renderer、traits 保存购物车和愿望清单等共享状态；核心只保留平台无关的渲染与状态订阅，Web、React Native 以及跟踪、实验、可观测性分别下沉为 adapter 和 plugin，renderer 不应感知运行平台。
- 🎨 **跨端一致性**：同一套屏幕逻辑在 iOS 和 Android 复用，Web 接入后也将复用；计划把跟踪内建到 renderer，使每个 renderer 在两端发出相同的轻量事件，再由服务端补充丰富上下文，减少各平台事件漂移和产品分析师的手工对齐。
- 🧠 **Agent 与单代码库**：AI 编程代理降低了写代码成本，但每个额外代码库仍要实现、评审、测试和同步；一份规格落到一份代码库只需一套实现和测试，落到三份则有三套。若回到原生，还要为 iOS、Android、Web 维护三套技能、MCP 服务器和文档上下文，单架构可集中改进。
- ⚡ **PDP 性能**：迁移屏幕均以 A/B 测试对比原生版，PDP 用 Meaningful Render Time、单屏内存和滚动 FPS 衡量；经过 profiling 和优化，PDP 的 p90 Meaningful Render Time 在 iOS 提升约 10%，在 Android 提升约 36%。
- 🛠️ **性能修复与治理**：性能问题多来自共享基础设施：PDP 每次启动约创建 100 个 OpenTelemetry span，同步跨原生桥阻塞 JS 线程，修复后单屏开销 Android 从约 6ms 降至 0.5ms、iOS 从约 3ms 降至 0.04ms；跟踪和查询未压缩；trait store 查找改为常数时间使订阅暂停/恢复快约 35 倍，商品列表 trait 操作从约 9ms 降至 0.05ms，仅加载当前 locale 翻译使 Android JS 启动时间降 30%-40%。平台还自动上报帧率、内存和 JS 延迟，`Reassure` 回归测试与 AI 评审会提示变慢，按屏性能预算和 CI profiling 待推进。
- 🛡️ **OTA 机制**：OTA 基础设施自建：CI/CD 打包 JavaScript，元数据写入 DynamoDB、资源放 S3 经 CDN，设备按 OS、渠道和原生版本调用检查更新 API；响应签名校验，按百分比灰度并可随时停止，加载失败回退上一可用 bundle；屏幕需有自动化测试覆盖才经 OTA 发布；服务端用基于 `bsdiff` 的工具生成 Kotlin、Swift、React Native、Node.js 绑定补丁，设备只下载差量。
- ⚠️ **迁移代价**：不停功能开发意味着长期 brownfield：应用仍有两套 HTTP 栈和导航系统，RN 屏幕所需原生能力要跨桥，桥接契约需同时支持 TypeScript、Swift、Kotlin，愿望清单角标等边缘情况常在联调后才暴露；早期在 Web 基础上叠加 App 支持导致路径纠缠。外部依赖也有风险，`React Native 0.84` 后 `Hermes` 在 iOS 多占约 100MB 内存，需等待后续版本修复，且 RN 治理正转向 React Foundation。
- 🌐 **Web 与下一步**：Web 是 Zalando 的一等界面且已运行在 `Rendering Engine` 上，下一步是 Web、Android、iOS 一套代码并适配平板、横屏手机和折叠屏；内部电商 showcase 已在 Next.js、Vite、Expo 和自建 Node 服务器上运行同一代码库，并充当跨平台契约测试。后续目标还包括完成独立 RN 应用外壳以移除 brownfield 胶水层、推进内建跟踪和把 OTA 缩短到每几天，原生代码仍用于启动、导航、构建发布和贴近设备的能力。

### [安全区域的问题 | React Navigation](https://reactnavigation.org/blog/2026/11/28/problem-of-safe-areas/)

React Navigation 核心团队回顾 React Native 安全区处理从 iOS 状态栏、iPhone X 刘海到 Android 开孔和 iPadOS 窗口模式的演进，指出现有 `react-native-safe-area-context` 与 `SafeAreaProvider` 在动画和复杂形态下的局限，并提出基于 iOS `UIView.LayoutRegion` 与 Android `WindowInsets` 的 `LayoutRegionView`、`WindowInsetsView` 及 `OverlayInsetsProvider`，以平台原生 insets 为底层并保留自动化与动画稳定性，未来计划与 React Native Screens 统一实现。

- 🗓️ **历史演进**：2015 年只需处理 iOS 状态栏；2016 年 React Native 0.20 引入 `StatusBar` 的 `translucent`，0.23 提供 `StatusBar.currentHeight`；2017 年 iPhone X 使状态栏高度依机型变化并引入 home indicator 与刘海，0.48 加入 `contentInsetAdjustmentBehavior`，0.50 的 `SafeAreaView` 仅支持 iOS 11 及以后；2018 年 Android 出现刘海、开孔和显示 cutout。
- 🧩 **现有方案**：内置 `SafeAreaView` 与 React Navigation 的 transform 动画不兼容，insets 随 transform 变化导致跳动；`react-native-safe-area-context` 于 2019 年发布，统一 Android/iOS API，insets 相对 `SafeAreaProvider`，并通过 `useSafeAreaInsets` 暴露数值，React Navigation 5 开始使用；但 insets 依赖 provider 位置，在带动画的屏幕内渲染仍会跳动或产生过期布局。
- 📱 **iPadOS 窗口**：2025 年 iPadOS 支持窗口模式，窗口控件和圆角需要 `cornerAdaptation`；React Navigation 8 中探索 `UNSTABLE_CornerInset`，处理 header 左侧和左抽屉滚动内容被交通灯按钮覆盖的问题。
- ⚙️ **动态稳定**：`UNSTABLE_CornerInset` 需随窗口尺寸和侧栏显隐动态生效，又要在 push 动画期间保持静态；实现方式是在窗口上渲染同边界隐藏视图并读取 UIKit insets，再监听屏幕 `transitionEnd` 和窗口 resize 重新计算。
- 📱 **iPhone Duo**：2026 年 9 月宣布的 iPhone Duo 将状态栏放在右侧且允许控件置于状态栏区域；`UIView.ReservedRegion` 过于底层，因此转向 `UIView.LayoutRegion`，覆盖 `bar`、`margins`、`safeArea`、`readableContent`。
- 🛠️ **新组件**：计划提供 `LayoutRegionView`（iOS，基于 `UIView.LayoutRegion`，支持 `cornerAdaptation`）和 `WindowInsetsView`（Android，基于 `WindowInsets`，支持 `systemBars`、`statusBars`、`navigationBars`、`captionBar`、`displayCutout`、`ime`、`systemGestures`、`mandatorySystemGestures`、`tappableElement`）；两者接受 `edges` 的 `additive` 或 `maximum` 和 `onInsetsChange`。
- 🎯 **自动性与 Overlay**：新组件需自动反映视图位置、在 transform 期间保持稳定、支持滚动视图、包含半透明 header 和 tab bar 区域，并允许提供自定义 insets；组件只依赖自身位置，方案用 `OverlayInsetsProvider` 抽象 iOS `additionalSafeAreaInsets` 和 Android 自定义 inset，为 overlay 提供 insets。
- 🔄 **API 影响与限制**：`useHeaderHeight` 与 `useBottomTabBarHeight` 耦合 header/tab bar，难以适配高度未知的原生 header/tab bar；新组件可统一原生与自定义 UI 及状态栏/刘海等，并使 `contentInsetAdjustmentBehavior=automatic` 配合自定义 header/tab bar 和 JS-only navigators。Android 上 `FlatList` 无法包裹内容来提供 insets，可能用 `ListHeaderComponent` 和 `ListFooterComponent`；理想方案是 React Native 支持 CSS `env()` 变量，并可结合 `calc()`、`max()`。
- 🔮 **未来计划**：React Native Screens 团队也在开发 iOS/Android 的 `SafeAreaView`，但未覆盖全部场景；计划将本方案移植到 React Native Screens，形成统一方案，并让 `SafeAreaView` 成为 `LayoutRegionView` 和 `WindowInsetsView` 的抽象。

### [你能放心地从手机发布到生产环境吗？](https://expo.dev/blog/ship-to-production-from-your-phone)

总结失败：模型未返回符合格式的摘要。

### [如何使用编码代理在 iOS 和 Android 上验证 UI 变更 | Maestro](https://maestro.dev/blog/verify-ui-changes-with-your-coding-agent?utm_source=this-week-in-react&utm_medium=newsletter&utm_campaign=verify-ui-changes)

Maestro MCP 让编码代理在修改 UI 后，无需停留在代码层面，而是在同一会话中把 Debug 构建安装到已启动的 iOS Simulator、Android emulator 或已连接的物理 Android 设备，打开真实界面检查改动并采集前后截图；它兼容 Claude Code、Cursor、Codex 等代理，并可将验证通过的路径保存为 Flow 以便后续回归。

- 🚀 **验证闭环**：编码代理可先修改应用并构建 Debug 二进制，安装到已启动的设备后启动应用，再在同一会话中通过 Maestro MCP 打开真实界面验证改动并回报结果，避免会话停在代码层面。
- 🧩 **设备操作**：`list_devices` 选择已连接设备，`run` 将应用带到前台并打开目标页面，`inspect_screen` 读取改动后的实时视图层级，`take_screenshot` 采集前后截图；代理据此判断改动是否存在或需要再改一轮。
- 🌐 **兼容范围**：支持 Claude Code、Cursor、Codex、GitHub Copilot、Gemini、Windsurf、JetBrains AI Assistant、Grok Build，以及其他可连接 Maestro MCP 的编码代理。
- 💡 **示例验证**：示例提示为移除 Log Meal bottom sheet 中的水相关入口，用 Maestro MCP 确认并截取前后图；代理删除 Add a cup of water 控件和 More ways to log 下的 hydration 入口及其接线，构建安装后由 Maestro 确认水入口消失，Photos、Describe、Barcode 和 More ways to log 仍保留。
- 🔄 **失败重试**：若设备上仍显示错误，可在同一会话要求修复、重新安装并用 Maestro 复查；若代码已改完，也可直接要求用 Maestro 确认指定行为。
- 📦 **固化回归**：该循环定位于开发构建阶段；路径验证通过后，可把有效步骤保存为 `.maestro/` 下的 Flow，在聊天或 CLI 中用 `maestro test .maestro/your-flow.yaml` 重跑，以获得持续覆盖。

### [版本发布 · react/metro · GitHub](https://github.com/react/metro/releases)

React Native 的 Metro 打包器近期从 v0.83.8 到 v0.88.1 发布多个版本，核心变化集中在 v0.88 系列：默认从包根读取 `exports` 字段并应用 `browser` 重定向，引入 `metro:` 运行时说明符及相关破坏性解析器迁移；同时 v0.88.1 带来缓存连接参数、原子写和诊断字段，v0.86.0 将 source map 改为 index maps/VlqMap，多个版本还显著优化懒加载内存、无 Watchman 启动和 source map 处理，并修复 CVE 与生产常量折叠等问题。

- 🚀 **最新补丁**：`v0.88.1` 中 `metro-cache` 的 `HttpStore` 新增 `maxSockets` 和 `getParams`，可为每个请求追加查询参数；转换结束日志新增 `cpu_time_us`；修复生产构建常量折叠对函数绑定、`i++` 副作用、分支内 `var` 和影子 `undefined` 的处理；`FileStore` 改为原子写缓存条目，内联 source map 尊重 `excludeSource` 并传给 `serializer.customSerializer`，同时修复自符号链接 OOM、Bun 下文件映射缓存和发布 TS 声明依赖。
- 📊 **性能优化**：`v0.88.1` 使每个懒加载路由（`import()` 或异步路由）的开发服务器内存降低约 95%，懒加载 bundle 请求约快 2 倍；无 Watchman 时，Linux/Windows 上 dev server 准备打包快约 2.5-3 倍、macOS 约 15%，CI 构建开始打包在 Linux/Windows 快约 25-35%、macOS 约 15%，大型 bundle 的 `composeSourceMaps` 至少快 10 倍。
- 🧩 **破坏性解析变更**：`v0.88.0` 默认从包根读取 `exports` 字段后再应用 `browser` 重定向，可用 `resolver.unstable_resolveExportsFromPackageRoot` 和 `resolver.unstable_applyBrowserSpecAfterExports` 设为 `false` 退出；`transformer.asyncRequireModulePath` 和 `resolver.emptyModulePath` 默认改为 `metro:runtime/...`，模块系统通过 `metro:runtime/polyfills/require` 解析，自定义解析器必须把未处理的 `metro:` 说明符委托给 `context.resolveRequest`。
- 🔄 **运行时与 URL**：`v0.88.0` 中 `transformer.globalPrefix` 也会前缀 `__r`、`__c`、`__registerSegment`、`__accept` 和默认运行语句；异步 bundle 与 HMR 模块 URL 保留文件扩展名（如 `foo.js.bundle`），修复 `.cjs`/`.mjs` 及同名兄弟文件的懒加载；Babel transformer 不再返回 `functionMap`，`/symbolicate` 不再读 `req.rawBody`，含保留字符串 `_$$_METRO_` 的源码或 JSON 会转换失败。
- 🛡️ **安全修复**：`v0.87.2` 通过移除 `micromatch/braces` 依赖修复 CVE；`v0.87.1` 用内置解析器替换 `image-size` 依赖以修复 CVE 告警，`v0.84.5` 和 `v0.83.8` 也在旧分支应用同一修复。
- ⚙️ **解析与工具链**：`v0.87.3` 修复 `exports`/`imports` 中条件与嵌套数组回退的解析，`serializer.processModuleFilter` 应用到内联 source map，`FileStore` 将零填充缓存文件视为未命中；冷构建快约 4-7%、CPU 少约 6-8%，并弃用 `MinifierResult.map`，自定义 minifier 应返回 `decodedMap`。
- 🧪 **实验特性**：`v0.88.1` 默认在转换选项相同的图之间共享模块输出，可用 `transformer.unstable_shareTransformResults: false` 退出；新增 `unstable_hedgeCacheReadsAfterMs` 和 `HttpGetStore.maxInFlightReads`；`v0.87.3` 新增 `resolver.unstable_allowVirtualModules` 与 `metro:inline;base64,<source>` 说明符；这些实验特性不受 semver 约束且可能随时变化。
- 🔗 **运行时解析与平台**：`v0.87.2` 新增内置 `metro:runtime/*` 说明符，并在 `transformer.enableBabelRuntime` 为 `true` 时把 Metro 自带的 `@babel/runtime` 及版本传给 Babel preset；`v0.87.1` 新增 `resolver.schemeResolvers` 解析 `foo:bar` 形式说明符、`metro:babel-runtime/<path>`，并通过 `caller` 传递 `inlinePlatform`；同时修复 Windows 路径、`charset=utf-8`、`CI=false`/`CI=0` 判定和 lazy bundle 下 Fast Refresh 问题。
- 📦 **Source Map 重构**：`v0.86.0` 中 Metro 始终输出 whole-bundle source map 为 index maps，并在内部以 `VlqMap` 存储每个模块的映射，自定义 serializer/transformer 必须读写 `VlqMap` 而非 tuples；该系列使 Metro 内存占用减少 50%、source map 服务快 2 倍，同时移除废弃默认导出、YAML 和 `.es6` 配置及 `resolver.blacklistRE`。
- 🔄 **配置默认值**：`v0.87.0` 将 `allowOptionalDependencies` 默认设为 `true` 以对齐 RN 和 Expo；bundle 输出不再重命名 `require`，冷构建约快 5%；`experimentalImportSupport` 支持 `export * as Name from "module"`、rest spread 导出，并修正显式默认/具名导出优先于 `export * from` 及 `export from` 依赖在模块 prelude 中求值。
- 📝 **类型与旧分支**：`v0.87.1` 恢复发布私有下划线字段的 TypeScript 声明、修复异步函数被推断为返回 `void` 而非 `Promise<void>` 并放宽可空属性省略；`v0.84.6` 在 `0.84.x` 分支回移异步返回类型和类型整理修复。

### [发布 8.37.0 · getsentry/sentry-react-native · GitHub](https://github.com/getsentry/sentry-react-native/releases/tag/8.37.0)

sentry-react-native 发布 8.37.0，重点包括适配 React Native 0.89+ 新架构的按需 Android view managers、实验性的 MetricKit/JS hang 火焰图上报、Session Replay 触控暂停 API，以及多项 React Native 0.78+/0.88 兼容性、原生 bundle 清理、trace 同步和 SDK 依赖升级修复。

- 🚀 **版本发布**：sentry-react-native 8.37.0 于 26 Nov 发布，包含新特性、修复和依赖升级，面向使用该 SDK 的 React Native 应用。
- ⚙️ **按需创建视图管理器**：针对 React Native 0.89+ 新架构，SDK 按需创建 Android view managers，避免启动时构建其 view configs。
- 🧪 **MetricKit 挂起火焰图**：新增实验性 `metricKitHangReportingMode`；设为 `flamegraphAttachment` 时，原生 SDK 把 MetricKit hang 诊断的聚合调用树作为火焰图附件并由后端符号化，默认 `legacy` 仍报告扁平调用栈树。
- 🧠 **JS 挂起火焰图**：新增实验性 `attachJsHangFlamegraph`；在 iOS 上为 JS hang 事件附加采样 JS 栈火焰图，显示检测到挂起时约 300 ms 采样窗口内 JS 线程耗时；需要 `enableJsHangTracking` 和 Hermes，火焰图帧尚未用 source maps 符号化。
- 🎨 **回放触控暂停**：Session Replay API 新增 `pauseTouchTracking()`/`resumeTouchTracking()`；可在自定义 PIN 键盘等敏感屏幕停止记录触摸位置，截图和面包屑继续记录；独立于 `pause()`/`resume()`，新 replay 中仍保持暂停直到调用 `resumeTouchTracking()`。
- 🐛 **渲染错误致命崩溃**：React Native 0.78+ 将无 error boundary 捕获的 render errors 作为 fatal crashes 上报；React 19 直接报告给 RN `ExceptionsManager` 并跳过 `ErrorUtils`，修复前 SDK 在 Android/iOS 会丢失这些错误。
- 🛠️ **清理 turbo_module 标签**：从原生捕获事件中移除空的 `turbo_module.*` 标签，避免摄入处理错误。
- 📦 **原生包移除 Web 包**：默认从 Android/iOS bundle 移除 Web Session Replay 和 User Feedback 包，落实 5.32.0 公告；此前 `includeWebReplay`/`includeWebFeedback` 默认 `true` 致其留在原生 bundle；Web bundle 仍保留两者，选项 `true` 全平台保留、`false` 全平台移除（含 Web）。
- 🔧 **TypeScript 类型修复**：修复 React Native 0.88 且 `skipLibCheck: false` 时的 TypeScript 错误 `Cannot find module 'react-native/Libraries/Types/CodegenTypes'`。
- 🔗 **JS trace 同步**：原生 SDK 启动后同步 JS trace，使原生事件和原生 HTTP span 在首次导航前、后台运行且未启用 tracing 时也能共享应用 trace。
- 📈 **SDK 依赖升级**：Android SDK 从 v8.64.0 升级到 v8.66.0；Cocoa SDK 从 v9.35.0 升级到 v9.36.0。

### [发布 v6.4.0 · gre/react-native-view-shot · GitHub](https://github.com/gre/react-native-view-shot/releases/tag/v6.4.0)

react-native-view-shot 发布 v6.4.0 次要版本，新增 `MaskView` 组件，用于在截图/捕获结果中隐藏敏感内容：在 iOS 和 Android 上，其子元素在屏幕上正常显示，但在捕获时会被替换为纯色 `maskColor` 矩形；Web 和 Windows 不支持遮罩，并会在开发环境给出警告。

- 🚀 **发布 v6.4.0**：react-native-view-shot 发布最新版本 v6.4.0，属于 Minor Changes，包含来自 PR #764 的 `MaskView` 新增功能。
- 🧩 **MaskView 机制**：`MaskView` 在 iOS 和 Android 上会让子元素正常渲染到屏幕，但在截图或捕获结果中将其替换为纯色 `maskColor` 矩形，从而隐藏捕获内容。
- ⚠️ **平台限制**：在 Web 和 Windows 上 `MaskView` 不会执行遮罩，并且会在开发环境发出警告。

### [发布 · callstackincubator/rozenite · GitHub](https://github.com/callstackincubator/rozenite/releases)

Rozenite 从 v1.13.0 到 v2.8.0 的一系列发布显示，它正从 React Native DevTools 插件集合扩展为覆盖 React Native 与 Lynx 的调试平台：v2.0 引入统一 UI，v2.2 增加实验性独立应用，v2.3 至 v2.5 完成 Lynx 支持、Agent 能力与面板体系重构，后续版本继续补齐 Zustand 插件、Redux Dispatcher 的 actionCreators 等能力。

- 🚀 **最新版本**：v2.8.0 让 `redux-devtools-plugin` 的 Dispatcher 支持 `actionCreators`（#588）；v2.7.0 修复 UI 使用支持 React 19 的 `lucide-react` 版本，并停止把打包依赖声明为运行时依赖。
- 🧩 **Zustand 插件**：v2.7.0 新增 `zustand-plugin`（#583），为使用 Zustand 状态管理的应用提供对应调试面板。
- 🎨 **统一面板 UI**：v2.0.0 将插件面板集中到统一布局，可在 `withRozenite` 的 Metro 配置中设置 `pluginDisplay: 'tabs'` 恢复旧标签页布局；v2.5.0 进一步把 DevTools 面板 UI 与 rozenite.dev 设计统一。
- 💻 **独立应用**：v2.2.0 推出实验性 standalone Rozenite app，插件面板在独立窗口运行，JS reload 后仍保持连接和状态；v2.4.0 将 `@rozenite/lynx-dev` 合入并注入设备运行时。
- 🌐 **Lynx 支持**：v2.3.0 的 `@rozenite/lynx` 在 Lynx 应用后台线程安装设备运行时，`@rozenite/lynx-dev` 提供 rspeedy 插件，服务独立应用并把 Lynx DebugRouter 传输桥接到 inspector 协议，使现有面板、插件目录和 CLI 无需 DevTools 侧改动即可用于 Lynx；v2.5.0 在 `rozenite init` 中检测 Lynx（rspeedy）项目。
- 🧠 **Agent 能力**：v2.5.0 引入 agent grammar v3（隐式会话、schema 派生标志）、共享 list 契约与 `paginateArray`，分页默认 20、最大 100，并限制内置 agent 域负载大小；v2.1.0 增加 `rozenite skills` 命令。
- 🧪 **测试与插件生态**：v2.3.0 增加 `@rozenite/testing` 用于进程内插件协议测试；v2.1.0 实现 feature flags 插件、插件屏幕、Storybook 和兼容性表。
- 🔧 **网络与存储**：v2.5.0 将 network-activity-plugin 的 HTTP 捕获重写为 XHR-first recorder，并修复 fetch 收到的 Request body 捕获；v2.6.0 增加 react-native-keychain 存储适配器、对齐 Nitro 时间戳、支持 Expo Router 58。
- 🛡️ **安全修复**：v2.5.0 更新 Electron 以处理 CVE；v1.13.0 对 Redux DevTools 状态快照进行净化与流式传输，并支持 trace symbolication。
- 📦 **插件桥与 UI 基础**：v2.0.0 增加带投递保证的插件桥 RPC 层、共享 UI 基础和统一插件侧边栏；v2.5.0 让 `@rozenite/ui` 可 tree-shake，SQLite 与 network 面板迁移到该 UI。
- 📊 **渲染诊断**：v2.1.0 的 `getRenderData` 报告变化的 prop/state/context 键；v2.3.0 聚合 React render 报告并暴露组件错误，`getProfileTimeline` 报告 render 之外的 commit 成本；v1.13.0 增加 React `getTree`、`getComponent` agent 工具和组件标签。
- 🐛 **兼容性修复**：v2.5.0 修复 Vite 插件在 Windows 生成面板导入路径、web 构建脚本和 Metro release-bundle fixture 的 Windows 兼容问题；v2.6.0 让可调整大小的数据表填满容器，并让 CLI 基于当前 Rozenite 2.x 包生成插件。

### [Maestro CLI 2.13.0：为 CI 提供 check-syntax](https://maestro.dev/blog/maestro-cli-2-13-0)

Maestro CLI 2.13.0 于 2026 年 11 月 30 日发布，重点把 `maestro check-syntax` 变为可用的 CI 步骤，恢复无需 `--local` 的 `maestro record` 并提升渲染速度与文件体积，同时修复 iOS 26/27 上的层级读取、照片选择器、通知权限和关联域登录问题，并恢复 Xcode 27.1 下物理设备驱动构建。

- 🚀 **版本发布**：Maestro CLI 2.13.0 发布，核心包括 CI 可用的 `maestro check-syntax`、无需 `--local` 的 `maestro record`、多项 iOS 修复以及 Xcode 27.1 驱动构建恢复。
- 🧩 **批量语法检查**：`maestro check-syntax` 现在可接收任意数量 flow 文件（如 `flows/*.yaml`），逐文件报告所有问题的文件、行和列，并校验 `runFlow`、`retry`、`runScript`、`addMedia` 引用的文件是否存在。
- 📦 **JSON 与退出码**：`--format json` 将全部问题输出为单个 JSON 文档；文本模式每个文件显示前 20 条并附汇总行；退出码为 0 干净、1 有问题、2 用法或文件读取错误。
- ⚠️ **CI 破坏性变更**：干净运行改为输出汇总行而非 `OK`，问题输出到 stdout 而非 stderr，缺失文件退出 2 而非 1，仅含命令列表且无 config 段的文件现在报错，可添加 config 段或用 `-` 管道传入单个片段，引用缺失文件的 flow 也会失败。
- 🔍 **检查边界**：调用时只能传 flow 文件，传目录退出 2；workspace 的 `config.yaml` 会被当作有错误的 flow，应避免纳入 `flows/*.yaml` 这类 glob；`${...}` 中的 JavaScript 和平台支持不在检查范围内。
- ⚡ **录制恢复与提速**：`maestro record <flow> out.mp4` 不再依赖已离线的远程渲染器，渲染速度提升数倍且文件更小；`--local` 仍可传入但不再生效，输出目录不存在时会自动创建。
- 🎨 **录制输出改进**：Android 视频会持续到最后的命令完成，结束于断言的 flow 可显示最终状态；`maestro record` 遵循 `--no-ansi` 和非 TTY 环境输出纯文本日志，视频叠加层保持不变。
- 🌐 **iOS 深层界面**：超过 60 层嵌套的界面层级读取更快且更完整，打开的 `UIMenu` 条目等元素不再缺失。
- 📱 **iOS 26+ 照片选择器**：`UIImagePickerController` 和 `PHPickerViewController` 中的照片与按钮会进入层级，包括键盘弹出时和 iPad 上，因此 `tapOn` 可以操作它们。
- ✅ **通知权限弹窗**：Maestro 会等待通知权限弹窗稳定后再自动点击，避免点击两次或误点到后面的应用。
- 🔑 **关联域登录修复**：iOS 27 模拟器上，带 `clearState: true` 的 `launchApp` 后，使用 HTTPS 回调的 `ASWebAuthenticationSession` 登录可成功；`clearState` 约多耗时 10 秒，并会在 Safari 中短暂打开各关联域 URL，服务器会看到 `/__maestro_swc_refresh` 请求。
- 🛠️ **物理设备驱动构建**：`maestro driver-setup` 和从源码构建物理设备驱动在 Xcode 27.1 下恢复；驱动现在要求设备和模拟器均为 iOS 15 或更高，模拟器用户使用预构建驱动因此未受该构建错误影响。
- 💬 **云上传警告**：`maestro cloud` 会在 device-specs 框下方以黄色显示上传时 Maestro Cloud 返回的警告，如弃用设备，`run_on_cloud` MCP 工具会以 warnings 返回这些信息。
- 📈 **更新提示**：从 2.13.0 起 CLI 会提示有更新版本，包括在 CI 日志中；设置 `MAESTRO_DISABLE_UPDATE_CHECK=true` 可关闭，设置后不会发送任何请求。
- 🛡️ **依赖更新**：log4j 更新至 2.25.5，移除漏洞扫描器在 2.25.3 上报告的问题。

### [发布 · kuatsu/react-native-boost · GitHub](https://github.com/kuatsu/react-native-boost/releases)

react-native-boost 在 2026 年 9 月 14 日至 12 月 1 日间从 2.0.1 迭代到最新 2.3.0，核心变化包括适配 React Native 0.89 与 Metro 0.83+、支持 Unistyles Metro 集成和多个 Uniwind 版本，同时围绕 native-text、platform-folding、Babel/Metro 打包及 native-view 警告等问题持续修复，提升多平台和构建兼容性。

- 🚀 **2.3.0 文本优化**：发布最新版 2.3.0，`native-text` 针对包含动态子节点和元素子节点的 `Text` 进行优化。
- 🛡️ **Web 折叠修复**：2.3.0 修复 `platform-folding` 在 web 上错误回退到 native 的问题，关闭 #160。
- 🧩 **Unistyles Metro**：2.2.0 新增对 Unistyles Metro 集成（#156）的支持。
- ⚙️ **Metro 共享缓存**：2.1.3 禁用 Metro 的 shared transform results 与跨文件解析（cross-file resolution）的组合。
- 🐛 **iOS 指示器适配**：2.1.2 在 React Native 0.88+ 的 iOS 上使用无前缀的 `ActivityIndicator` host。
- 🔄 **Uniwind 兼容**：2.1.1 使插件兼容 Uniwind 1.14，2.0.4 恢复对 Uniwind 1.13.x 的兼容。
- 🚀 **RN/Metro 支持**：2.1.0 增加对 React Native 0.89 的支持，并适配 Metro 0.83 及更高版本。
- 📱 **横屏示例**：2.0.4 的示例支持横屏模式。
- 🐛 **Babel 输出修复**：2.0.3 防止共享 import 引用损坏 Babel 输出，关闭 #115。
- 🐛 **Keyed View 警告**：2.0.2 修复 `native-view` 的 keyed view 警告日志，关闭 #114。
- 🐛 **动画包装器保留**：2.0.1 修复 `animated-wrapper-removal`，当父级可能添加 animated props 时保留包装器。

### [发布 · software-mansion/react-native-enriched-html · GitHub](https://github.com/software-mansion/react-native-enriched-html/releases)

software-mansion 的 react-native-enriched-html 仓库连续发布从 0.6.1 到 1.3.0 的版本，围绕 React Native 富文本编辑与 HTML 渲染逐步补齐 EnrichedText、Web 支持、文本对齐、链接与提及、图片、快捷键及跨平台解析能力；1.0.0 将包正式稳定并更名为 react-native-enriched-html，旧包 react-native-enriched 停止更新并加入弃用警告，升级无需破坏性改动，只需安装新包并替换 import。

- 🚀 **1.0.0 稳定与更名**：1.0.0 宣布库正式稳定，`react-native-enriched` 更名为 `react-native-enriched-html`，与 `enriched-markdown`、`enriched-streamdown` 等组成 Enriched 家族；旧 npm 包将退役并加入弃用警告，不再接收更新或修复，升级仅需安装新包并更新 import，无破坏性变更。
- 🧩 **EnrichedText 与实验性 Web**：0.7.0 引入用于 HTML 渲染的 `EnrichedText` 组件并在 iOS/Android 落地，同版本加入实验性 Web 支持；同时把 `style` prop 类型从 `ViewStyle | TextStyle` 改为 `EnrichedInputStyle`，属于破坏性变更。
- 🌐 **Web 能力扩展**：0.8.0 为 Web 增加图片、mentions、`selectionColor`/`cursorColor`/`placeholderTextColor`、submit props、快捷键、undo/redo、图片粘贴和文本对齐，并加入可配置 `textShortcuts` 与 `allowFontScaling`；1.1.0 继续增加 Web 的 `onLinkPress`、`onMentionPress`、HTML sanitization、`textShortcuts`、`ellipsizeMode` 和 `numberOfLines`，`EnrichedText` 支持 selectable、`useHtmlNormalizer`、ref、onFocus 和 onBlur。
- ⚙️ **1.2.0 编辑能力**：1.2.0 为 `EnrichedText` 增加 `lineHeight` 和 `onImagePress` 事件，新增 `autoCorrect` 与 `spellCheck` props、自定义样式、文本对齐快捷键和 Web 可点击链接；Web 输入组件整块区域可聚焦，并将示例应用和库依赖升级到 RN 0.87/0.88。
- 🔧 **SPM 与构建兼容**：1.2.0 增加 SPM 兼容，并统一 CocoaPods 与 SPM 下的预期 import 结构；同时修复 iOS 动态框架链接 `UniformTypeIdentifiers`、Android 在 AGP 已注册 Kotlin 扩展时跳过显式 Kotlin 插件、Android 通过反射查找 span 构造器等构建与兼容问题。
- 🛡️ **HTML 安全与规范化**：1.1.0 在 Web 增加 HTML sanitization，1.1.1 修复 Web 图片属性 sanitization 和 normalizer 保留空 `src` 的问题；1.2.0 升级 Web 的 Tiptap 与 DOMPurify 依赖，并让自定义 `sanitizationConfig` 保留 canonical mention 属性。
- 🐛 **1.3.0 最新修复**：1.3.0 修复 HTML 实体编码/解码、清空文本组件时移除图片、mention 背景首渲染与边框圆角、滚动位置、Android 转义 HTML 属性值、链接内换行拆分、ZeroWidthSpace 一致性、Android 测量跳变、HTML 解析器改进、空列表项退出、Backspace 识别 Enter 替换、iOS 文本替换与自动更正属性重盖、Web `defaultValue`/`setValue` 保留用户空格、normalizer 将代码块换行转成 `p` 标签、丢弃 iOS 文本节点内换行等。
- ⚡ **测量与布局稳定**：1.3.0 让 iOS 组件测量对主线程更安全；1.2.0 调整 Android 初始测量，修复 iOS 内联图片尺寸已知后的重新布局；1.1.0 修复 Android `EnrichedText` 初始高度测量，这些改动针对富文本编辑器的布局稳定性和主线程风险。
- 📝 **文档与迁移**：1.1.1 发布文档；1.0.0 说明旧 `react-native-enriched` 包将退役并加入弃用警告，0.8.1 专门添加弃用警告以推动迁移；迁移步骤为安装新包并更新所有 import 到 `react-native-enriched-html`。

### [发布 · appandflow/stim · GitHub](https://github.com/appandflow/stim/releases)

总结失败：模型未返回符合格式的摘要。

### [发布 · callstackincubator/mobile-dev · GitHub](https://github.com/callstackincubator/mobile-dev/releases)

callstackincubator/mobile-dev 在 11 月连续发布 0.1.183 至 0.1.201 等多个版本，核心是完善 Mobile Dev 的移动设备开发与测试工作流：推出独立 Mac 应用并打通桌面更新，增强 Testing Studio 的物理设备与多设备 E2E 测试、React Native 性能追踪和录制，同时修复 Android/iOS 设备发现、Codex/Claude 集成与面板交互问题。该系列更新面向使用模拟器、真机和 AI 编码助手的移动开发者，体现出从设备控制、端到端测试到性能分析的一体化方向。

- 🚀 **独立 Mac 应用**：0.1.200 发布独立 Mac 应用，0.1.201 将可用更新关联到桌面构建；Mac 用户可直接使用独立桌面端，并及时获得更新入口。
- 🧪 **Testing Studio 扩展**：0.1.199 为 Testing Studio 增加物理设备支持，并修复预装应用无法录制和 device panel spawn 问题；0.1.191 引入无配置 E2E 与多设备测试，0.1.183 将 E2E 测试作为 Testing Studio 能力加入，覆盖真机、多设备和低门槛测试场景。
- 📈 **性能追踪**：0.1.199 通过 tracesfit 记录 React Native release profile，0.1.197 在 iPhone 录制中展示可见卡顿并在 FPS 图表标记 Android 显示帧；帮助定位发布构建与跨平台渲染性能问题。
- 🧩 **设备管理**：0.1.197 将设备屏幕改为标签页和分屏视图；0.1.189 在多个模拟器已启动时定向到已启动设备并移交 agent-device 模拟器会话；0.1.183 支持在没有活动 Xcode 隧道时检测已连接 iOS 设备，并在选择器显示 ADC 预约名称；0.1.199 修复 Xcode 更新后的模拟器发现。
- 🛠️ **助手集成**：0.1.191 支持在 Codex 中进行 Windows Android 开发、从 Marketplace 安装 Claude Code 插件；0.1.192 改为首次使用时下载 Testing Studio runtime；0.1.199 修复 Codex 侧栏保留实时设备；0.1.189 允许在设备面板打开时继续 steering。
- 🔄 **分析与更名**：0.1.199 在 README 和法律文档中披露产品分析；0.1.191 将产品分析发送到 Anal；0.1.197 将仓库更名为 mobile-dev，涉及隐私披露、数据分析和项目命名。
- 🐛 **流程修复**：0.1.192 在 spawn 后中止已录制的运行；0.1.191 刷新 Android 辅助功能树以支持元素选择、发现 Android SDK 工具并解释设备设置；0.1.189 批量应用源码注释且避免重复检查，并在步骤位置缺失时保留回放结果；0.1.197 修复 Baguette 冷启动和录制保存。

### [发布 v0.35.0 · software-mansion/argent · GitHub](https://github.com/software-mansion/argent/releases/tag/v0.35.0)

Argent v0.35.0 于 11 月 25 日发布，包含 115 次提交，重点扩展了面向编码代理的设备操控与诊断能力：新增网络条件限速和原生网络捕获、完善 iOS 真机与 macOS/Catalyst 支持、引入 e2e 测试套件、压缩 MCP 输出并加入 argent doctor，同时修复大量调试器、安装器、键盘和流程执行问题。

- 🚀 **版本发布**：发布 v0.35.0，包含 115 次提交；稳定版发布后会发布到 MCP Registry，并在 tag push 时先发 npm 再生成带 tarball 的 GitHub Release。
- 🌐 **网络限速**：新增 network-conditions，为 agent 提供 Android 模拟器限速：通过 shaped link 和 HTTP 代理整形设备流量，Metro 流量不整形；iOS 按 app 排序调用，并清理崩溃 tool-server 遗留的限速。
- 🔍 **原生网络捕获**：新增 network-capture-start/stop 和 await-network-request，支持捕获窗口、近似匹配与 JS 重连；iOS 原生请求按 Android 数据结构列出，可读取 headers 和 bodies；Chromium 也可标记捕获窗口。
- 💻 **macOS 支持**：支持 Mac Catalyst 应用并标记为 kind catalyst；为 react-native-macos 增加 JS 调试器和网络工具，支持 Mac 应用原生网络捕获、请求响应 body、JS 层捕获和屏幕录制；仅导出的 hardened Release 构建无法被驱动。
- 📱 **iOS 真机**：支持通过 CoreDevice 网络隧道连接物理 iPhone，并可录制有线连接的物理 iPhone；模拟器可模拟麦克风输入，旋转模拟器时向 agent 返回正向坐标。
- 🧪 **e2e 套件**：e2e list 可接收目录路径，list 和 run --recursive 会跳过相同目录及非 e2e YAML；新增读取 suite.config.yaml 规划套件顺序，并可按 suite 运行或列出目录。
- 🧩 **MCP 输出优化**：压缩 native-network-logs、debugger-log-registry 和 element tree 头部及 toMcpContent 文本；对轻微变化的元素树发送累计行 diff，对未变化自动截图用说明替代，run-sequence 截图稳定等待上限 3 秒。
- 🛠️ **CLI 与安装器**：新增 argent doctor；CLI 拒绝 number flag 的非有限值并在前台 server 启动时报告同步 node spawn 失败；安装器在缺少 npx 时用 pnpm dlx 运行 skills CLI，全局 MCP 条目固定绝对 node 和 cli.js，卸载时清理悬空链接。
- 🐛 **调试器修复**：修复 debugger 与 Metro/Expo 设备匹配，支持按名称解析 UDID 或 serial；debugger-evaluate 在 Hermes 上返回 Promise 解析值，模块加载失败不再弹红框；可捕获应用启动期 console 日志并安全关闭监听。
- ⚙️ **设备与模拟器**：list-devices 将 AVD 列为设备并告知 agent Argent Cloud；boot-device 支持只读启动 Android 模拟器和指定端口；对 Argent 找不到的模拟器改由 adb 控制，并在 gRPC 端口无响应时回退 adb。
- 📊 **性能分析**：新增 iOS 应用启动分析工具；native-profiler 使用 Perfetto v59 trace processor，使 Android 17 trace 可解析。
- 🎨 **交互与流程**：修复零面积视图子元素在滚动窗口边缘的布局、长多行值中单个空格行保留、截图 diff 文本归一化保护操作符；键盘在 iOS 模拟器上逐键等待并回读输入框，launch-app 等待应用到前台。
- 🏢 **Argent Cloud**：Argent Cloud 的输入统一走 SDK 的 sendInput，并在云模拟器上支持麦克风 mock；设备列表会向 agent 说明 Argent Cloud 能力。
- ⚡ **CI 与构建**：改用 Bun 进行安装、脚本、CI 和 release packing；单元测试从约 11 分钟降到约 2.3 分钟，并在测试前缓存 node_modules，simulator-server 从最新 radon-main- release 下载。
- 📚 **文档**：README 将 Argent 介绍为面向编码代理的 MCP server；代理指导文件重命名为 AGENTS.md，补充 e2e 测试套件文档和搜索友好的页面标题及 meta 描述。

### [发布 · callstack/agent-device · GitHub](https://github.com/callstack/agent-device/releases)

callstack/agent-device 在 v0.21.37 至 v0.21.46 的连续发布中，将跨平台设备自动化扩展到 watchOS 模拟器、LG webOS/Samsung Tizen 电视和并行 Web/远程会话，并补齐无障碍审计、快照选择器、录制回放与 MCP 工具接口；v0.21.37 的 MCP 输出/入参破坏性变更、v0.21.40 的审计与脚本安全限制、v0.21.41 的 watchOS 支持，以及 v0.21.45–v0.21.46 的安全与可靠性修复，是升级时需要重点评估的变化。

- 🚀 **版本发布**：v0.21.37 至 v0.21.46 连续发布，v0.21.46 为 Latest；发布资产包含 Android snapshot helper APK、iOS local runner、iOS runner 和 watchOS runner 等，说明项目已覆盖移动端、手表与多类设备自动化场景。
- 🌐 **电视与 Web 自动化**：v0.21.37 新增可选 provider 插件 `@agent-device/webos` 和 `@agent-device/tizen`，用于驱动 LG webOS 与 Samsung Tizen 电视上的 Web 应用，支持 `open`、`snapshot`、遥控按键、指针、文本、滚动、`screenshot` 与 `logs`；v0.21.39 增加播放/暂停/停止按钮与 TV 媒体键映射，并支持 Tizen/webOS 上的 selector 裁剪截图。
- 📱 **watchOS 模拟器**：v0.21.41 通过 XCUITest runner 支持 watchOS 模拟器，可用 watch bundle ID 以 iOS 风格 session 打开应用，并执行 `snapshot -i`、`press`、`scroll`、`swipe`、`fill`、`screenshot`、`back`、`home`；`back` 仅在导航栏实际变化时报告成功，根屏幕会返回 `back_swipe_no_change` 或 `back_swipe_unverified`，`home` 按 Digital Crown，`action-button` 仅 Apple Watch Ultra 模拟器可用，`orientation`、剪贴板写入等以 `unsupported-platform-leaf` 拒绝。
- ♿ **无障碍审计**：`agent-device audit` 只检查当前屏幕并报告建议项，不修改设备；检查 `small-target`（iOS 低于 44pt、Android 低于 48dp）、`missing-name` 和 `covered-control`，每项带可操作的固定 ref 与平台指南。v0.21.40 起 finding 会命名元素并过滤系统栏/键盘/面板噪声，v0.21.42 增加共享 accessible name、Android 无 role 可点击控件和 iOS 原生无障碍检查，v0.21.43 增加 TalkBack 滑动顺序估算。
- 🔍 **快照与选择器**：v0.21.40 支持用 `is checked` 和 `checked=` 断言 Android/iOS 快照已发布的 `checked` 值（含 iOS `mixed`），录制步骤在屏幕内 `id` 唯一时只写唯一 `id` 选择器，重放通过请求自身 capture 校验目标；Android 原始快照节点新增 `clickable`、`focusable`、`long-clickable`、`scrollable`，v0.21.45 将 iOS/Android 键盘折叠为文本快照中的一行，v0.21.46 将裸 tap target 视为可见文本。
- 🛠️ **录制与远程脚本**：v0.21.41 对远端重复投递的脚本版本从发布记录直接应答，并在响应中给出已保存目标与警告；v0.21.45 支持通过 USB 连接 iPhone 的 CoreMediaIO 屏幕采集源录制，v0.21.46 用学习到的 `uniqueID` 匹配 iOS USB 采集源；v0.21.40 起录制辅助 Swift 程序改用每用户私有缓存，可用 `AGENT_DEVICE_SWIFT_CACHE_DIR` 覆盖，不可信缓存会在 `record stop` 报 `swift_cache_untrusted`。
- 🛡️ **安全与信任边界**：v0.21.40 起 `--save-script` 拒绝其他本地用户可操控的目标，目录归属或权限不安全时报 `script_ancestor_untrusted`，组可写目录提示 `chmod g-w`，Windows 拒绝歧义卷名和未命名条目；v0.21.42 限制上传入口、认证并约束持久 snapshot helper 会话、拒绝不安全 state 目录；v0.21.45 在向非 loopback 主机通过明文 HTTP 发送凭据前警告，并让 daemon/proxy 在分发前以 checked RPC 拒绝协议漂移。
- 🧩 **MCP 破坏性变更**：v0.21.37 默认将工具结果改为文本，移除 output schema 与 `structuredContent`，需用 `agent-device mcp --structured` 恢复旧结构化结果；`press`、`click`、`fill`、`longpress`、`hover` 改为顶层 `ref`、`selector` 或 `x`+`y`，`get` 用 `ref` 或 `selector`，嵌套 `target` 对象被拒绝，`batch` 步骤同样受影响；`tenant`、`runId`、`leaseId`、`androidDeviceAllowlist` 等仅限运维输入，改由 `AGENT_DEVICE_*` 环境变量或配置提供，`tools/list` 从 268 KB 降至 216 KB，每个 input schema 不超过 5 KB。
- ⚙️ **设备设置与交互**：多个版本补齐模拟器和真机控制：v0.21.43 支持 Android 与 iOS 模拟器锁屏/解锁、Android keep-awake，v0.21.44 支持设置时区，v0.21.45 支持设置 iOS 模拟器和 Android 的 locale；iPhone Duo 模拟器可进入/退出 Split View，新增 `shake` 命令，`gesture pan --hold-ms` 可在移动前保持，`scroll refresh` 支持下拉刷新。
- ⚡ **性能与可靠性**：发布中大量优化设备探测、快照和会话恢复：v0.21.45 用单次 getprop 批量探测 Android 设备、复用已验证的 iOS Simulator 发布资产、按 lease 哈希 staged runner 文件；v0.21.40 对有 URL 的源安装统一施加下载解压 deadline，卡住时返回 typed timeout；v0.21.46 修复浏览器/debugger 所有权跨 close/reconnect 保留、tv-cdp 在退役 lease 排空前保留电视、iOS 物理设备排除 app extensions，并让 Apple runner 支持 App Store Connect API key 参数用于无人值守设备签名。

### [发布 v0.9.0 · callstackincubator/simlock · GitHub](https://github.com/callstackincubator/simlock/releases/tag/v0.9.0)

Simlock 发布 v0.9.0，核心变化是切换至 agent-device RPC protocol 3，并扩展远程农场、租约标签与 run id、worker 标签路由、seed 后台落定等能力；升级还涉及 HTTP 安全默认、warm pool 补池延迟和 Windows 支持增强，网关与所有 worker 需要协同升级。

- 🚀 **发布与升级门槛**：v0.9.0 要求每个 worker 和每台 agent 机器的 agent-device 为 0.21.40 或更高，旧版会被拒绝；变更列表另有一条文档称 agent-device 0.21.40 及更高尚未支持，升级前需核对；网关与所有 worker 需一起升级，@simlock/e2e 还需 @e2e-dev/mobile 0.12.9 或更高。
- 🛡️ **HTTP 安全默认**：纯 http:// 的 farm URL 默认需要显式放行，除非指向 127.0.0.1、[::1] 或 localhost；可通过 --allow-insecure-http、SIMLOCK_ALLOW_INSECURE_HTTP=1 或 Node 客户端 allowInsecureHttp: true 开启，建议使用 https://。
- ⚙️ **warm pool 补池延迟**：租约授予后 warm pool 会等待 60 秒再补充，由 warmPool.refillDelayMs 控制；设为 0 可恢复旧行为。
- 🌐 **远程农场访问**：connectSimlock 和 connectSimlockAdmin 可用 URL 与 token 连接农场；所有 simlock 命令可通过 --url 或 SIMLOCK_URL 加 token 针对远程农场运行，远程 daemon 调用方通过单条 WebSocket 会话路径并使用 token 身份通信。
- 🔗 **远程租约韧性**：持有的远程租约和 simlock mcp 可在网络中断后继续工作；simlock files 支持在租约目录之间移动文件，远程 simctl 或 adb 命令会提示本机路径。
- 🔑 **租约标签与 run id**：租约和请求可携带 run id，simlock release --run 会释放该 run 的租约与等待请求，agent-device 的 e2e run id 可传到 simlock 租约；agent 可用 label 命名租约，控制台 Leases 页面和搜索可显示标签，按标签租约启动的 iOS 模拟器以标签作为名称。
- 🎯 **worker 路由与标签要求**：worker 可仅服务平台上已登记的物理设备、仅服务部分 iOS 模式，网关按各 worker 提供的模式路由 iOS 租约；不服务的模式返回 ios.modes 的 MODE_UNAVAILABLE；worker 可设置 tags，租约用 requires 匹配并支持幂等键，CLI 和 MCP 均提供 requires 入口。
- 🧪 **seed 后台落定**：worker 空闲时 core 会一次一个地在后台落定 quick seed，iOS worker 也会如此；Android 的 quick seed 会被落定副本替换，复制和删除轮流进行；simlock seed 可创建并落定某一类型的 seed。
- 💻 **Windows 支持**：单元测试开始在 Windows 上运行，并维护仍失败文件清单且只缩不增；Windows daemon 安装改为登录任务运行 Simlock supervisor，同时修复 Windows 路径、Android 模拟器 qemu 子进程、数据目录 ACL 警告等兼容问题。
- 🎨 **控制台与运维增强**：控制台支持并排观看运行中的设备屏幕，并在操作员 token 之外提供代理 SSO 登录；simlock nuke --platform 可重置单个平台，macOS worker 上 doctor 会在 fseventsd 占用超过 2 GB 时告警，android.emulator.cores 可设置新模拟器 CPU 核心数。

### [这个新 Rust 框架让我的应用快了 2 倍 - YouTube](https://www.youtube.com/watch?v=s-SkdBi5b10)

提供的正文只是 YouTube 页面页脚和导航文本，包含 About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features、NFL Sunday Ticket 以及 © 2026 Google LLC，未出现可摘要的技术文章、产品发布或功能机制，因此无法形成有效的技术周刊摘要。

- 📝 **内容缺失**：原文仅包含 YouTube 的导航入口、政策与版权信息，没有版本号、技术机制、发布计划或功能示例可供整理。

### [在不中断路线图的情况下将 React Native 迁移至 Swift 和 Kotlin - YouTube](https://www.youtube.com/watch?v=ZQx89q_a9Ag)

用户提供的正文并不是一篇文章，而是 YouTube 页面底部的导航与版权信息，包含 About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features、NFL Sunday Ticket 等入口，以及 © 2026 Google LLC 的版权声明。其中没有产品发布、版本号、技术机制或其他可整理为技术周刊摘要的实质内容。

- 🔍 **内容性质**：所给文本由站点页脚链接和版权行构成，不含正文段落、标题或任何技术叙述，因此无法据此提炼事件、变化或影响范围。
- 📝 **可见条目**：条目包括 About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features 以及 NFL Sunday Ticket 订阅入口。
- ⚠️ **信息缺口**：文本仅出现 © 2026 Google LLC 的年份与主体信息，未涉及具体功能、API、版本或实验性特性，任何进一步摘要都会超出原文支持范围。

### [Patrick - CSS mixins 之美](https://patrickbrosset.com/articles/2026-11-25-the-beauty-of-css-mixins/)

文章介绍实验性的 CSS mixins：它用 `@mixin` 定义、用 `@apply` 应用，可封装任意数量声明、嵌套规则、参数、条件规则、调用方传入的内容块和私有变量。微软团队正在 Chromium 中实现该特性，目前仅在 Chromium 浏览器中通过 `Experimental Web Platform features` 标志试用；文章还以白标主题化和 Mixin Zen Garden 演示探索其组织 CSS 与定制页面的潜力。

- 🧪 **实验状态**：CSS mixins 仍属实验性功能，仅在 Chromium 中实现并需在 `about://flags` 启用 `Experimental Web Platform features`；作者期待其他浏览器跟进。
- 🧩 **基本机制**：用 `@mixin` 定义具名 CSS 块，用 `@apply` 复用，名称以两个连字符开头；与自定义属性只能保存单个值、CSS 函数只能作为属性值一部分不同，mixin 可包含任意数量声明及嵌套规则。
- 🎯 **参数与类型**：mixin 可声明带类型和默认值的参数，例如 `--button(--bg <color>: royalblue, --fg <color>: white)`；调用时可覆盖默认值，传入参数多于声明参数时 `@apply` 不执行任何操作。
- 🔄 **条件规则**：mixin 内可包含 `@media`、`@supports`、`@container` 等条件规则，例如根据视口宽度在 `48rem` 前后切换背景色。
- 📦 **内容插槽**：调用方可在 `@apply --card { ... }` 中传入一整块 CSS，由 mixin 内的 `@contents` 插入；`@contents { background: white; }` 提供无内容块时的回退，但传入空块 `@apply --card {}` 不会触发回退。
- 🗓️ **命名断点**：条件 mixin 与 `@contents` 结合可定义具名响应式断点，如 `--mobile` 对应 `width < 40rem`、`--tablet` 对应 `40rem <= width < 64rem`、`--desktop` 对应 `width >= 64rem`，便于全站集中维护和复用。
- 🔑 **私有变量**：mixin 可在 `@private` 块中保存内部变量，应用 mixin 的元素无法访问；示例用私有 `--angle` 控制渐变文字方向。
- 🏢 **主题化实验**：白标网站可先在页面、页眉、侧栏等逻辑位置应用未定义的 mixin，客户再用 `@mixin` 定义这些 mixin 来注入字体、颜色、布局和动画；相比暴露 HTML 或仅暴露 CSS 变量，它保留 HTML 控制权并开放更多样式入口。
- 🎨 **Mixin Zen Garden**：演示页面使用固定 HTML，提供 Midnight、Paper、Brutalist、Newspaper、Sunset、Terminal 六种设计；经验包括未定义的 mixin 可安全无效、无需定义所有 mixin、每个逻辑区域一个 mixin 足够、按角色而非外观命名。
- ⚠️ **边界与限制**：设计中的嵌套选择器可通过 `@mixin --masthead { & h2 { ... } }` 深入 HTML 结构，重新把标记变成 API 契约；若作为真实定制机制，可验证客户样式只使用允许的选择器。
- 🌐 **后续方向**：作者想继续探索跨 shadow DOM 的 mixin，让文档级 mixin 在 shadow root 内生效，从而从页面样式化组件内部；也考虑在 mixin 中集中落实可访问性和渐进增强最佳实践。

### [请提供需要翻译的文章标题，我会按要求输出一行简体中文标题。](https://css-tricks.com/css-style-queries-as-conditional-modifiers/)

提供的正文仅为“Loader Please wait while your request is being verified...”验证等待页，未包含可整理的技术文章内容，因此无法提炼事件、核心变化、版本信息或技术机制。

- ⚠️ **内容缺失**：正文只有验证等待提示，没有可供摘要的技术文章信息。

### [将请求取消扩展到浏览器之外 — Amit Merchant — 一个关于 PHP、JavaScript 及更多的博客](https://www.amitmerchant.com/taking-request-cancellation-beyond-the-browser/)

文章讨论浏览器端 AbortController/AbortSignal 只能停止客户端等待，服务端未必停止处理；Node.js 26.1.0 为 http.IncomingMessage 增加 req.signal，Cloudflare Workers 将从 2026-11-17 起默认启用 request.signal，使客户端断开可沿请求链传播，同时提醒并非所有任务都应随连接取消。

- 🧩 **取消的缺口**：Fetch 的 AbortController.abort() 会让浏览器停止等待并抛出 AbortError，但不会自动通知服务端停止数据库查询、外部 API 调用或 AI 生成等处理。
- 🚀 **Node.js 26.1.0**：http.IncomingMessage 新增 signal 属性，底层 socket 关闭或请求被销毁时触发 AbortSignal；该信号惰性创建，未访问属性不会分配 AbortController。
- 🌐 **Workers 默认启用**：Cloudflare Workers 的 request.signal 从兼容日期 2026-11-17 起默认启用；功能于 2025 年 5 月引入，此前需通过兼容标志开启，现有 Workers 不会自动改变行为。
- 🔗 **取消传播**：可把 req.signal 或 request.signal 传给下游 fetch，并用 Promise.all 让多个依赖请求共享同一信号；客户端断开时各支持 AbortSignal 的操作可独立取消。
- ⚠️ **支持边界**：取消传播依赖底层 API 支持 AbortSignal；中止 HTTP 请求不必然终止数据库查询或远程 AI 提供方处理，这些系统需要自己的取消机制。
- 🎯 **选择性取消**：不应让所有操作都绑定 HTTP 请求生命周期；可下载报告、支付处理、后台导出和发送邮件等任务应使用后台作业或队列，拥有独立生命周期。

### [使用注册模式构建类型安全的 SDK | GrowthBook 博客](https://www.growthbook.io/blog/building-a-type-safe-sdk-with-the-register-pattern)

GrowthBook 发布 JavaScript 与 React SDK 2.1.0，引入 Register 模式，让用户在项目中一次性注册 feature flags、attributes 和 events 的 TypeScript 类型，之后 SDK 调用自动获得类型检查。这减少了逐次传泛型和导入类型的样板代码，同时保持向后兼容，并暴露出 TypeScript 推断、模块声明和项目级单例等限制。

- 🧩 **Register 机制**：SDK 暴露空 `Register` 接口，用户通过 `declare module '@growthbook/growthbook'` 声明合并注入 `features`、`attributes`、`events` 类型；SDK 用条件类型读取已注册类型，未注册时回退到 `Record<string, any>`，并把结果作为现有泛型的默认值。
- 🚀 **2.1.0 发布**：JavaScript 和 React SDK 2.1.0 提供该能力。注册后无需在每个 hook 或实例上重复泛型和导入，拼错 flag 名或把 number 当 string 会在编译期报错；显式泛型仍然优先，未注册时保持原有宽松类型。
- 🎯 **三类可选 schema**：同一个 `Register` 可声明 `features`、`attributes`、`events`，每项都可选；未声明项继续使用宽松类型。示例包括未知属性 `contry` 和无效事件 plan `free` 会编译报错。
- 🛠️ **CLI 生成类型**：`npx growthbook generate-types --output ./src/generated` 会从 GrowthBook API 拉取最新定义并生成注册类型的 TypeScript 文件，可定时运行、放入 CI/CD 或 webhook 监听器，并在变更时自动开 PR。
- ⚠️ **推断优先限制**：TypeScript 只在无法从参数推断时使用泛型默认值，构造器传入的 attributes 可能覆盖注册类型，导致 `idd` 之类拼写未被捕获；SDK 用 `NoInfer` 包装 `Options<NoInfer<AppAttributes>>` 等参数修复。
- 📦 **模块限制**：`declare module` 所在文件必须至少有一个 `import` 或 `export`，否则声明合并不生效且不会报错；这是 TypeScript 的怪癖，目前只能在文档中提示。
- 🔑 **全局单例限制**：每个项目只有一个 `Register` 接口，无法同时为多组不同 flags 的 GrowthBook 实例注册不同类型；需要多实例不同 schema 时应回退使用显式泛型。
- 🔄 **向后兼容**：不注册任何类型时行为与旧版一致，仍使用宽松类型；传入泛型时显式泛型获胜，因此现有代码和需要多实例差异化的场景不受影响。

### [Effect UI：将 Effect 带到前端 | Effect Blog](https://effect.website/blog/effect-ui)

Effect 4.2 引入 Effect UI，将 Effect 的编程模型带到 Web、终端和原生应用，并作为迈向全栈 Effect 框架的第一步。它延续 Foldkit 的工作，提供零第三方运行时依赖的 UI 库，内置路由、查询缓存、服务端渲染、DevTools、测试工具和 45+ 无头组件；核心是以 Schema 类型化的 Model/Message 和可追踪的 Command 驱动纯函数式组件。

- 🚀 **随 4.2 发布**：Effect 4.2 纳入 Effect UI，定位为 Web、终端和原生应用的 UI 库，是迈向全栈 Effect 框架的首个重要步骤；核心库、HTML 渲染器、路由、查询缓存、SSR、DevTools、测试工具和 45+ 无头组件均内置，且无第三方运行时依赖。
- 🧩 **纯函数组件模型**：组件由 `init`、`update`、`view` 组成，三者保持纯函数；`Model` 与 `Message` 用 `Schema` 类型化，`update` 处理消息并返回下一个 `Model` 与可选 `Command`，`Command` 由 Effect 运行时执行，结果再作为 `Message` 回到 `update`，并记录消息日志。
- 🎯 **组件树组合**：应用由组件树组合而成，父组件向下传 props，子组件向上发事件；组件可独立编写、测试和懒加载，单个组件失败不会影响应用其余部分。
- 💻 **多端宿主**：同一套组件逻辑可驱动 Web 的 HTML SSR 与 hydration、通过 `OpenTUI` 的终端 UI，以及通过 React Native `Fabric` 渲染器（不使用 React）的原生 iOS、Android、macOS 视图，通常只需按平台替换 view。
- 🔄 **渐进式接入**：可将任意组件导出为 Web Component，或挂载到任意 DOM 节点，从而在现有应用中逐步采用 Effect UI。
- 🔗 **数据与路由**：提供带缓存和流式查询的数据层，支持防抖与自动取消；路由的路径参数和搜索参数可由 `Schema` 类型化。
- ♿ **无头 UI 组件**：内置 45+ 无头组件，覆盖对话框、组合框、菜单、标签页、抽屉、日历、日期选择器、时间字段、可排序列表以及虚拟化列表和网格，并处理键盘导航、焦点管理和 ARIA。
- 🛠️ **测试工具**：测试组件更新时可直接提供 `Command` 的结果而不实际执行；支持针对重叠 `Command` 的属性测试和穷尽并发检查，也能在内存 `Layer` 上驱动多步骤流程，无需模块 mock 或真实定时器。
- 🔍 **调试与 Agent 工具**：页内检查器展示每条 `Message`、来源及其造成的变化，带元素选择器和时间旅行；workbench 可隔离预览组件，`MCP` 服务器让编码 Agent 读取日志并驱动运行中的应用。
- 🧭 **全栈路线**：目标是统一数据库访问、HTTP 与 RPC API、认证、后台任务、可观测性和 UI 的全栈 Effect 框架；目前共享 `HttpApi` 的服务端渲染与预渲染已经可用。
- ⚠️ **安装与实验状态**：安装 `effect@^4.2.0` 即可使用，可在 `ui.effect.website` 试用实时示例；核心 UI 库、HTML 渲染器和无头 UI kit 位于 `effect` 包，相关 API 仍为实验性，问题可在 Effect-TS/effect 提 issue，也可在 Effect Discord 分享。

### [Vite 8.4 发布！| Vite](https://vite.dev/blog/announcing-vite8-4)

Vite 8.4 于 2026 年 11 月 26 日发布，核心变化包括将开发服务器文件服务检查改为可选的更严格白名单机制、适配浏览器对动态导入失败后的重新拉取、支持 CSS url() 子路径导入，并新增重复 CLI 进程检测、Wasm 源阶段导入和面向 SSR 的高实验性打包开发模式。这些更新同时涉及安全性、模块加载语义和开发体验，部分能力仍处于实验或依赖未来浏览器、TypeScript 版本支持。

- 🚀 **正式发布**：Vite 8.4 已发布，可通过 vite.new 在线体验，或用 pnpm create vite 在本地创建项目；完整功能与修复见 Changelog。
- 🛡️ **文件服务白名单**：server.fs 文件服务检查最早在 Vite 2.7 引入，现从 block-list 转向更严格的 allow-list，需组合 server.fs.strict: 'extended' 与 server.fs.allow: [] 启用；启用后仅允许从入口及其传递引用可达的文件。'extended' 还会检查插件加载的模块，并记录通过 import 及 CSS url() 等途径引用的模块；插件若生成非 import 方式引用资源的模块，可调用 this.environment.addSafeModule。Vite 计划在下一个主版本默认采用该方式。
- 🔄 **动态导入重试**：配合 2026 年 7 月更新的 HTML 规范，浏览器可对失败的动态导入模块请求重试；Chrome 156+、Firefox 155+、Safari Technology Preview 252 已实现。Vite 8.4 改进预加载 helper，使动态导入重新执行时会重新拉取对应动态 chunk 的 CSS；若浏览器支持，首次 fetch 失败后第二次点击仍可成功 import。
- 🔗 **CSS 子路径导入**：Vite 现已支持 CSS url() 中的 subpath imports；此前因与 hash URL 冲突而不支持。解析时先尝试按子路径导入解析，失败则回退为原始 hash URL。官方建议优先使用 subpath imports 而非 resolve.alias 或 tsconfig paths，因为 Node.js 和 TypeScript 支持该机制。
- ⚠️ **重复进程检测**：Vite 会检测同一项目的重复 CLI 进程；若项目已有开发服务器运行且以相似选项再次启动，Vite 将报错退出，避免重复运行。错误会显示现有地址与 PID，例如 http://localhost:5173/ (PID 12345)，并提示可传 --bypass-lock 绕过检查。
- 📦 **Wasm 源阶段导入**：Vite 支持 Wasm 的 source phase import，可通过 import source mod from './mod.wasm' 获得 WebAssembly.Module，再用 WebAssembly.instantiate 实例化。TypeScript 7.1 目前为 beta，将支持该语法；待其稳定后，Vite 建议用该方式替代 Vite 特有的 .wasm?init。
- 🧪 **SSR 打包开发模式**：Vite 8.4 提供面向 SSR 的高实验性 bundled dev mode 支持，作为元框架 bundled dev mode 支持的基础，后续仍将继续开发。

### [tidy · Prettier 的风格，原生速度](https://tidy.lukeed.com/)

Rust 编写的代码格式化器 tidy 以单二进制提供 Prettier 风格输出，覆盖 JavaScript、TypeScript、HTML、CSS、Markdown、YAML、JSON、TOML 等，并在 M1 Max 的 12,071 文件基准中把 Prettier 的 18.5 秒缩短到 280 毫秒，强调原生速度、字节级兼容与零 Node 运行时依赖。

- 🚀 **正式发布**：tidy 是 Rust 编写的格式化器，单个二进制即可输出 Prettier 风格结果，支持 JavaScript、TypeScript、HTML、CSS、Markdown、YAML、JSON、TOML 等；不通过 shell 调用 Node，同时提供可选 Node binding，可通过 curl 脚本或 cargo 安装。
- ⚡ **性能基准**：在 M1 Max 全核、12,071 个文件（除 XML 外全语言）基准中，tidy 为 280ms，Prettier 为 18.5s，约 66 倍；JavaScript 78ms 对 8.5s，TypeScript 58ms 对 7.5s，JSON 86ms 对 3.5s，Markdown 37ms 对 6.6s。
- ✅ **兼容验证**：测试用 Prettier 对相同文件格式化并逐字节比较；对 Prettier 3.9.9 的 12,071 文件语料，3,906 个 JavaScript 文件 100% 匹配，TypeScript 为 3,308/3,309；差异除非属于已记录偏差，否则视为 bug。
- 🧩 **内嵌代码**：可格式化 HTML、Vue、Astro 中的样式和脚本，Markdown 代码块与 front matter，以及 JS 模板字符串中的 CSS、GraphQL、HTML 和 Markdown。
- ⚙️ **配置与稳定性**：按文件就近读取 `tidy.json`、`tidy.jsonc` 或 `tidy.toml`，并叠加 `.editorconfig`；默认值沿用 Prettier，共享键全局生效、语言段可覆盖。格式化结果首轮即稳定，避免 Prettier 下一轮再改导致 `tidy check` 在 CI 中失败。
- 📦 **语言覆盖**：内置 Prettier 支持的全部语言，并集成其插件覆盖的 XML、SVG、TOML、Dockerfiles、INI、`.editorconfig`、`.npmrc`，同一二进制无需安装或注册插件。
- 🛠️ **命令行**：`tidy check` 列出未格式化文件并在存在时退出码 1；`tidy up` 原地重写全部；`tidy up --changed` 只处理当前分支改动。

### [Node.js — Node.js 26.14.0 (LTS)](https://nodejs.org/en/blog/release/v26.14.0)

Node.js 26.14.0 'Lithium'（LTS）于 2026-11-30 发布，带来多个 SEMVER-MINOR API（如 `subprocess.timedOut`、`fs.mkstemp()`、`zlib.crc32c`、`test_runner` mock 辅助）、`AbortSignal` 与 HTTP/Worker 性能优化、实验性私有模块剥离标志，以及 V8、npm、HTTP/2/QUIC 依赖更新和一批 crypto/TLS、HTTP/2、FFI、SQLite、VFS 修复；该版本面向 LTS 用户，安装包覆盖 Windows、macOS、Linux、AIX、ARMv8 等平台。

- 🚀 **LTS 发布**：Node.js 26.14.0 'Lithium'（LTS）于 2026-11-30 发布，提供 Windows、macOS、Linux、AIX、ARMv8 等安装包、二进制与源码，npm 升级至 11.21.3。
- 🧩 **子进程超时**：`child_process` 新增 `subprocess.timedOut`（SEMVER-MINOR），用于判断子进程是否因超时被终止。
- 📦 **临时文件 API**：`fs` 新增 `mkstemp()`（SEMVER-MINOR），提供创建唯一临时文件的 API。
- ⚡ **AbortSignal 提速**：`lib` 对 `AbortSignal` 做了性能优化（SEMVER-MINOR），降低中止信号相关操作的开销。
- 🧪 **测试运行器增强**：`test_runner` 改用 `AsyncLocalStorage` 替代 `async_hooks`，新增 `mockReturnValue` 和 Promise 辅助方法，并增加禁止 exclusive 测试的选项。
- 🧩 **私有模块剥离**：`module` 新增实验性 `--experimental-strip-private-modules` 标志（SEMVER-MINOR），目前仍属实验能力。
- 🔄 **process 终结器**：`process` 的 finalization 注册接口现在返回取消注册函数（SEMVER-MINOR），便于清理已注册的终结器。
- 🧩 **Worker 启动快照**：`worker` 将 streams 预加载到启动快照中（SEMVER-MINOR），以降低 Worker 启动时的初始化开销。
- 📦 **zlib 扩展**：`zlib` 新增 `crc32c`（SEMVER-MINOR），并为 `ZipEntry` 增加原始内容读取方法，同时优化异步便捷调用与 zstd 空帧处理。
- 🔄 **HTTP 栈优化**：HTTP 解析器每次执行时批量处理 body spans；HTTP/2 在流取消时释放排队数据内存、保留多个 content-encoding、发送 END_STREAM 前不重置流，并在销毁前清理 session timeout。
- 📦 **依赖升级**：升级 npm 至 11.21.3，V8 至 14.6.202.34-node.40，并更新 nghttp2 1.71.0、ngtcp2 1.26.0、simdjson 5.1.1、amaro 1.3.0、perfetto 59.1 等依赖。
- 🛡️ **crypto 与 TLS**：`crypto` 复用 HMAC 上下文、缓存同步摘要、支持 BoringSSL SHA-3 与 `X509Certificate` 检查 getters；TLS 新增 `tlsSocket.socket` 访问底层流，并用 BoringSSL 配置 TLS 1.3 ciphers。
- ⚠️ **安全修复**：修复 inspector WebSocket 帧解码越界读取；`net` 在 BlockList 对端地址不可用时 fail closed；TLS 拒绝含禁用码点的 hostname；`crypto` 拒绝不可变 random fill buffer。

### [发布 v1.4.0 · rolldown/rolldown · GitHub](https://github.com/rolldown/rolldown/releases/tag/v1.4.0)

Rolldown v1.4.0 是一个包含实验性 `import defer` 支持和多项默认行为变更的 minor release；它通过 `experimental.importDefer` 启用延迟模块求值，同时移除 Native MagicString 开关、加强内置插件版本校验，并修正 `require()` 缓存语义以对齐 Node.js、Rollup 和 webpack。

- 🧪 **实验性 import defer**：新增 `experimental.importDefer`，支持 `import defer` 与 `import.defer()`；模块照常打包，但首次访问其命名空间时才执行。关闭选项时按普通 import 编译并给出警告；遇到暂不能延迟的模式也会警告，Dev mode 与 Vite 尚未支持。
- ⚠️ **nativeMagicString 移除**：移除 `experimental.nativeMagicString`，Native MagicString 默认始终启用，且 `meta.magicString` 也可在 `renderChunk` 钩子中使用；需从配置删除该选项以避免无效选项警告。
- ⚠️ **内置插件版本校验**：来自不同 Rolldown 版本的内置插件会抛出 `BUILTIN_PLUGIN_VERSION_MISMATCH`；同版本的其他副本可正常工作，1.3.4 及更早创建的插件仍因缺少版本信息被忽略。
- 🔄 **require 缓存语义**：对同一打包后的 ES module 重复调用 `require()` 现在返回同一对象，与 Node.js、Rollup、webpack 一致；1.3.4 中每次调用会创建新对象。
- 🧩 **实验性扫描缓存**：新增实验性 persistent scan cache（#11671），用于持久化扫描结果以减少重复工作。
- 📦 **output immutable 暴露**：在 chunks 和 assets 上暴露 `immutable`，并在 `generateBundle` 修改内容时仍保留该标记（#11978、#11982）。
- ⚙️ **Vite 插件增强**：`rolldown_plugin_vite_dynamic_import_vars` 支持 import attributes 并对无效 attributes 告警；`rolldown_plugin_vite_import_glob` 新增 `with` 选项，并支持模板字面量形式的 `import`/`query` 选项。
- ⚡ **性能优化**：输出文件改为并行写入且每个目录只创建一次；JS 插件钩子减少每次调用开销；模块 finalize 后立即打印，并减少 source read 路径分配等。
- 🐛 **关键修复**：code-splitting 避免 grouped module 导入未使用的无副作用入口时出现 unsettled top-level await；dev 在 HMR 无快照时改为 reload 而非 panic；watch 在构建错误后只运行一次 `closeBundle`。
