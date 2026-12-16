# [Issue #815: Vite finally beats webpack in the State of JS — JavaScript Weekly](https://javascriptweekly.com/issues/815)

### [State of JavaScript 2026](https://2026.stateofjs.com/en-US/)

State of JS 2026 调查于 2026 年 11 月 5 日至 12 月 5 日举行，共收集 2,627 份回复；页面以编者按回顾年度生态，指出前端会议议题正被 AI 占据、开发者职业面临重大变化，但 JavaScript 作为 Web 语言的地位和浏览器 API 的潜力仍然稳固，同时提供调查归档、数据下载及多语言翻译信息。

- 📊 **调查概况**：State of JS 2026 调查期为 2026 年 11 月 5 日至 12 月 5 日，共 2,627 名受访者；页面提供 Survey Archive、Review Questions 和 Get Data 下载入口。
- 💡 **行业观察**：编者 Sacha Greif 提到，某头部前端框架大会的多数讨论实际围绕 AI 而非前端开发；在开发者职业可能发生重大变化的背景下，React 与 Vue 之争显得不合时宜。
- 🧩 **语言判断**：文章认为 JavaScript 不会消失：即使更多项目迁移到 Rust，它仍将在可预见未来作为 Web 语言存在，而更强大、支持更完善的浏览器 API 意味着语言仍有大量未开发潜力。
- 🌐 **多语言**：调查结果提供多语言翻译，包括简体中文，以及西班牙语、法语、日语、韩语、俄语、土耳其语、乌克兰语、葡萄牙语、阿拉伯语等语言版本。
- ⚠️ **内容边界**：当前正文未给出框架使用率、工具排名等具体调查结果，主要呈现调查元数据、编者按、合作伙伴信息和翻译贡献者名单。

### [Vite | 下一代前端工具链](https://vite.dev/)

Vite 官网首页集中说明其作为 Web 前端构建工具的定位：以原生 ESM 按需服务、快速依赖预打包和即时 HMR 改善开发体验，以由 Rolldown 驱动的优化构建处理生产输出，并通过插件系统、类型化 API、一等 SSR 支持和持续生态测试服务框架与工具生态；页面标注版本 v8.4.2，社区规模达到 80k+ GitHub Stars 与 80m+ 每周 NPM 下载，且保持 MIT 开源。

- 🚀 **工具定位**：Vite 被定位为快速前端构建工具，支持通过 npm、Yarn、pnpm、Bun 和 Deno 命令创建项目，页面标注版本为 v8.4.2。
- ⚡ **开发体验**：即时服务器启动通过原生 ESM 按需服务源文件并进行快速依赖预打包；HMR 在保存时即时反映变化，且不受应用规模影响。
- 🧩 **开箱能力**：内置支持 TypeScript、JSX、CSS、Workers 和 WebAssembly 等能力，更多功能可通过插件接入。
- 📦 **优化构建**：生产构建提供高级 tree-shaking、内置压缩和细粒度 chunk 控制，由 Rolldown 驱动。
- 🔗 **插件系统**：Vite 插件扩展 Rollup 的插件接口，并增加若干 Vite 特有选项。
- 🧠 **类型与 SSR**：提供完全类型化的 API 和一等 SSR 支持，便于自定义 SSR 或构建 SSR 框架。
- 🔄 **生态集成**：CI 持续针对下游项目测试 Vite 变更，以提高稳定性；社区数据为 80k+ GitHub Stars 和 80m+ 每周 NPM 下载量。
- ✅ **开源许可**：Vite 采用 MIT 许可，免费开源，由贡献者和赞助公司支持。

### [webpack](https://webpack.js.org/)

webpack 文档展示了其原生支持 HTML 与 CSS 的一体化打包方式：无需 loader 或插件，直接把 HTML 页面作为入口，即可解析并打包页面引用的 HTML、CSS 和 JavaScript，重写资源 URL，并通过开发模式与生产模式分别满足调试和部署需求。相关指南还介绍了 Native HTML、Native CSS 的能力及现有项目的迁移方式。

- 📦 **安装与初始化**：通过 `npm install --save-dev webpack webpack-cli` 安装 webpack 与 CLI，然后在 `webpack.config.js` 中配置构建。
- 🧩 **HTML 作为入口**：将 `entry` 指向 `./src/index.html`，webpack 会解析页面并打包其引用的 CSS、JavaScript 等资源，同时重写输出页面中的 URL，不需要 loader 或 plugin。
- ⚙️ **模块输出配置**：当页面使用 `<script type="module">` 时，可在 `output` 中设置 `module: true`，以输出匹配的 ES 模块，并生成如 `index.mjs` 的脚本引用。
- 🛠️ **构建输出**：运行 `npx webpack` 后，`dist/` 中会包含页面及其指向的资源；例如输出 HTML 中的样式引用变为 `styles.css`，脚本引用变为 `index.mjs`。
- 🧪 **开发模式**：`npx webpack --mode development` 保持页面和样式表不压缩，并将 bundle 映射回源文件，便于在浏览器 devtools 中调试。
- 🚀 **生产模式**：`npx webpack --mode production` 会压缩页面、样式表和脚本，并移除未使用的代码，适合作为部署构建。
- 📚 **指南与迁移**：`Guides` 提供快速入门，`Concepts` 解释核心概念；`Native HTML` 和 `Native CSS` 指南说明内置支持的能力，以及如何将现有配置迁移到该方式。

### [State of JavaScript 2026：构建工具](https://2026.stateofjs.com/en-US/libraries/build-tools/)

构建工具生态出现标志性变化：Vite 十多年来首次取代 Webpack 成为使用最广的构建工具，Rolldown 在满意度上居首，基于 Rolldown 的 tsdown 被视为 tsup 的现代替代方案；同时该领域仍较碎片化，配置和认知负担依旧是主要痛点。

- 🚀 **使用格局变化**：调查显示，Webpack 十多年来首次不再是使用最多的构建工具，其位置由 Vite 接替，反映低配置构建工具已进入主流采用阶段。
- 🧩 **Rolldown 与 tsdown**：Rolldown 在满意度指标上排名第一；tsdown 被列为 tsup 的更现代替代方案，并由 Rolldown 驱动。
- 📦 **工具选择碎片化**：受访者平均尝试过 5 种不同构建工具，中位数同样为 5，显示构建工具选择仍高度分散。
- 📈 **满意度小幅回升**：Build Tools Happiness 较此前上升 0.50，平均分为 3.7；调查同时提出，碎片化但竞争充分的生态是否反而提升了开发者满意度。
- ⚠️ **首要痛点仍是配置**：配置是提及最多的痛点，共 57 条相关回答；其次是认知过载 35 条和构建时间 26 条，说明低配置工具并未完全消除配置问题。
- 🔍 **其他痛点分布**：其他高频问题包括构建工具 24 条、打包器 23 条、教育 16 条、Vite 13 条、插件问题 11 条、webpack 9 条，以及 Node.js、多环境管理、ESM 与 CJS、碎片化等。

### [State of JavaScript 2026: AI](https://2026.stateofjs.com/en-US/ai-usage/)

调查显示，AI 编程工具使用高度集中于 Claude Code，AI 生成代码比例的中位数一年内从 25% 升至 75%，开发者对 LLM 的学习依赖中位数为 50%。尽管生产力收益被广泛认可，开发者对 AI 给 JavaScript/TypeScript 生态和心理状态的影响仍存分歧，心理影响略偏负面，技能退化、失去乐趣和代码库质量成为主要担忧。

- 🚀 **工具格局**：Claude Code 以 1,371 名使用者居首，Claude 为 975、ChatGPT 为 835、GitHub Copilot 为 746、Google Gemini 为 460；Claude Code 用户量超过 OpenAI Codex 426 人的三倍，Codex 排名第六。
- 🧩 **长尾工具**：OpenCode 420、Cursor 343、DeepSeek 194、Antigravity 182；152 人选择不使用 AI 工具，Grok 125、JetBrains AI 100、CodeRabbit 99，显示工具选择仍有明显长尾。
- 📈 **代码生成占比**：受访者用 AI 生成代码比例的中位数从一年前同一问题的 25% 升至 75%；75% 档有 438 人、87.5% 档有 590 人、100% 档有 330 人，仅 150 人报告 0% AI 生成。
- 📚 **学习依赖**：依赖 AI/LLM 获取新技能和跟进生态的中位数为 50%；0% 依赖者有 277 人，50% 档有 413 人，100% 依赖者有 113 人，人类内容与 LLM 教学目前仍可共存。
- 🧭 **生态评价**：对 AI 影响 JavaScript/TypeScript 生态的评价中位数为 50%，正负意见分化；799 人选择积极、尽量积极或 100% 积极，590 人选择消极、尽量消极或 100% 消极，394 人保持中立。
- ⚠️ **心理影响**：AI 对开发者心理状态的总体影响略偏负面，中位数为 38%；999 人给出消极、尽量消极或 100% 消极评价，而积极、尽量积极或 100% 积极者为 491 人。
- 💬 **开放反馈**：607 条自由回答中，开发者影响 195 条、技术影响 131 条、反 AI 情绪 124 条、支持 AI 情绪 114 条、职业影响 114 条、行业影响 85 条、伦理影响 34 条、环境影响 26 条；担忧集中在技能退化、失去乐趣、心理健康和代码库质量，正面观点强调生产力及适合边界明确的任务。

### [Zed — 你最后的下一个编辑器](https://zed.dev/)

Zed 的 `sum_tree` 库为 B+ 树内部节点引入按 generation 计数失效的 `SummaryCache`，避免 `Cursor::seek` 每次下降都重新计算子树摘要；在百万元素基准上随机 seek 从 41.2µs 降至 3.4µs，并完成模块抽取、测试与内存评估，为 rope 等复用同一机制铺路。

- 🧩 **核心机制**：`SumTree` 是叶子存元素、内部节点存子树摘要的 B+ 树；新增 `SummaryCache` 以 `generation` 计数为键惰性计算摘要，每个 generation 最多重算一次。`push`、`remove`、rebalance 等结构编辑递增计数而非立即重算，`Cursor::seek` 通过缓存读取，未编辑区域的重复 seek 直接命中缓存，编辑后首次 seek 才承担重算成本，且树脊每层最多一次。
- ⚡ **性能结果**：在一百万元素树上用 Criterion 随机 seek，耗时从 41.2µs 降到 3.4µs，约 12 倍；`push` 后的 seek 为 5.1µs，表明失效只沿树脊每层触发一次重算。基准配置与原始数据位于 `benches/seek.rs`。
- 🧪 **测试覆盖**：`cargo test -p sum_tree` 的 47 项测试全部通过，新增两项分别覆盖 `push` 和重新平衡时的缓存失效。
- 🛠️ **模块抽取**：按评审要求将 `SummaryCache` 移到 `summary_cache.rs`，并在 `lib.rs` 重新导出，使 rope 无需访问 `sum_tree` 内部即可复用同一机制；行为不变，测试保持通过。
- 📊 **内存开销**：64 位目标下每个内部节点增加 16 字节：`usize` 类型的 generation 加 `Option<S>`，摘要类型的 niche 可放入 padding；叶子不携带缓存。10M 节点树约 160MB，但按分支因子内部节点只占约 1/32，因此实际更接近每 1000 万项约 5MB；该估算的基准链接在评审中被追问。

### [State of JavaScript 2026：元框架](https://2026.stateofjs.com/en-US/libraries/meta-frameworks/)

本期元框架调查聚焦应用渲染与服务框架：Next.js 仍在使用率上领先，但满意度跌至末位；Astro、Analog 和 TanStack Start 的满意度比例均超过 90%，其中 TanStack Start 成为未使用开发者最感兴趣的项目。整体使用深度仍偏浅，幸福感仅小幅回升，认知过载、Next.js 相关问题及客户端 - 服务器通信是主要痛点。

- 📊 **满意度格局**：在 Gatsby 退出榜单后，Next.js 使用率仍居首，但满意度排名垫底；Astro、Analog 和热门新项目 TanStack Start 的满意度比例均超过 90%，TanStack Start 还是未使用该框架的开发者中兴趣最高的项目。
- 🌐 **其他元框架**：其他元框架获得 VitePress 6、Eleventy 6、void 5、React Router 5，另有 31 个其他答案；报告认为它们短期内难以挑战成熟选项的主导地位。
- 📦 **使用数量**：受访者使用元框架的数量中位数为 1，平均约 1.8；648 人未使用，666 人使用 1 个，579 人使用 2 个，说明不少人仍未采用元框架。
- 📈 **幸福感变化**：元框架幸福感指标上升 0.58，平均分为 3.4（1 至 5 分制，样本 2366）；原文称其长期处于中等水平，尚需观察此次小幅回升能否形成趋势。
- ⚠️ **主要痛点**：认知过载最多（93 条），其次是 Next.js 相关（50 条）和客户端 - 服务器通信（41 条），另有臃肿（25 条）、锁定（20 条）、部署（20 条）、SSR（19 条）等；评论中不少人具体抱怨 Next.js 的供应商锁定。
- 📚 **推荐资源**：推荐资源包括 Brian Holt 的 Build a Fullstack Next.js App, v4，以及 Adam Rackis 的 TanStack Start & TanStack Query，内容涉及全栈 Next.js、TanStack 路由与查询、SSR 和类型安全路由，均为合作伙伴赞助内容。

### [Astro](https://astro.build/)

Astro 7.5 现已发布。Astro 是一个面向内容驱动型网站的 JavaScript Web 框架，强调服务器优先渲染和默认零 JavaScript 输出；官方还展示了基于真实数据的 Core Web Vitals 通过率对比，并介绍 Astro Islands、多框架集成、内置内容管理、路由、中间件和部署适配器，以及面向 AI 的 MCP 服务器和主题生态，引导用户通过 npm create astro@latest 上手。

- 🚀 **版本发布**：Astro 7.5 已可立即使用，定位为面向内容驱动型网站的 Web 框架，可用于营销站点、博客和电商网站等场景，可通过 npm create astro@latest 创建项目。
- ⚙️ **服务器优先与零 JS**：框架在服务器端渲染组件，只向浏览器发送轻量 HTML，不发送不必要的 JavaScript；默认只输出页面所需的 JavaScript，并自动移除其余部分。
- ⚡ **性能实证**：官方引用 HTTP Archive 和 Chrome UX Report 的真实性能数据：Core Web Vitals 通过率 Astro 为 71%，WordPress：48%，Gatsby：45%，Next.js：35%，Nuxt：28%；并称 Astro Islands 有助于提升转化率、Core Web Vitals 和 SEO。
- 🔄 **多框架集成**：支持 React、Vue、Preact、Svelte、Solid、Angular、Qwik 等主流 UI 框架，可引入已有组件，并复用该框架的客户端构建优化，官方强调零锁定。
- 📦 **内置能力**：Content Collections 为 Markdown 与 MDX 提供 TypeScript 类型安全和 frontmatter 校验；内置浏览器原生 View Transitions API；提供图片组件与工具以输出现代格式、减少布局偏移。
- 🛠️ **路由与后端**：基于文件的路由图（如 pages/blog/[slug].astro、api/json.ts）可快速了解站点结构；Middleware 可为请求封装鉴权、日志、数据获取等逻辑；Actions 返回类型安全的后端函数供前端直接调用；适配器一行配置支持 Netlify、Vercel、AWS、Node.js、Cloudflare、SST、Deno。
- 🧭 **开发体验与 AI**：集成官方 MCP server 和上下文文件（context files）供 AI 工具使用；内置环境变量管理 API 与可扩展的 Dev Toolbar；支持自动预取与可选策略；组件采用接近 HTML 的简单模板语法。
- 🌐 **生态与合作**：提供电商、博客、文档、作品集、落地页等主题，以及 Astro Partner Agencies 提供专业支持；项目为免费开源软件，由 Netlify、Cloudflare、Mux、ImageKit 等赞助商支持。

### [TanStack Start | 全栈 React 与 Solid 框架](https://tanstack.com/start/latest)

TanStack Start 是面向 React 与 Solid 的全栈框架，以 TanStack Router 为核心，提供类型安全路由、服务端渲染、流式输出和 server functions，并给出与 Next.js 的对比及迁移路径，同时支持 Vite、Rsbuild 与多种部署目标。

- 🚀 **框架定位**：TanStack Start 是面向 React 和 Solid 的全栈框架，提供类型安全路由、SSR、流式渲染与 server functions，由 TanStack Router 驱动，并提供与 Next.js 的对比和迁移文档。
- 🧩 **渲染模式与执行顺序**：支持 `ssr: true` 完整 SSR、`ssr: 'data-only'` 仅数据、`ssr: false` 仅客户端三种模式。服务端依次执行 `beforeLoad`、`loader`、`component` 并流式输出 HTML，浏览器再 hydrate HTML 并接管客户端导航；完整 SSR 下数据与标记可直接 hydrate。
- 🔗 **路由器为核心**：框架不替换应用模型，路由、参数、search schema、loaders、links、pending 状态与 boundaries 仍属于 TanStack Router；Start 在同一棵路由树之外增加服务端层，涵盖 SSR、流式、server functions、路由与中间件。
- 🛡️ **显式服务端边界**：服务端工作在使用处可见：`createServerFn` 用于应用内的类型安全调用，服务端路由用于外部调用方，可组合 middleware 处理认证、上下文、日志与策略。示例中 `createServerFn({ method: 'GET' }).validator(projectSchema).handler(...)` 依次经过校验后的请求、仅服务端执行的 handler 和类型化结果。
- 🌐 **可移植应用模型**：支持 Vite 与 Rsbuild，面向多种托管平台和运行时，包括 Railway、Netlify、Cloudflare、Lovable、Vercel 和 Node.js，例如输出 Node 服务后执行 `railway up`。部署配置会变化，但 `createFileRoute()`、`createServerFn()`、`middleware()` 和路由 loaders 这套编写界面保持不变。
- 📊 **社区数据**：页面列出的数据为总下载量 290.9M、周下载量 18,323,025、GitHub 星标 15,453。
- 🏢 **合作伙伴计划**：设有 Gold、Silver、Bronze 合作伙伴以及 OSS 赞助商层级，并提供赞助入口与往期伙伴页面。

### [State of JavaScript 2026：结论](https://2026.stateofjs.com/en-US/conclusion/)

State of JS 调查发起人 Sacha Greif 在十周年之际回顾该系列调查十年来的演进，并思考在 AI 辅助编程日益普及的背景下，沿用同一格式和问题是否仍有意义。他承认改变可能打断多年趋势数据的连续性，但仍希望在 2027 年以更适合未来十年 Web 开发的形式继续调查，同时感谢数万名开发者的参与。

- 🗓️ **十年里程碑**：State of JS 调查已走过十年，累计数万名开发者参与填写，记录了 React 崛起、Svelte 与 Solid 登场、CSS 新特性爆发以及 AI 辅助编程兴起。调查方还提供邮箱通知，方便参与者收到下次调查的消息。
- 🧠 **AI 改变提问前提**：作者认为，典型的 2026 年 Web 应用在代码和框架层面与 2016 年差别不大，但写代码的方式已经大不相同，开发者越来越依赖 AI 辅助，甚至让 AI 选择使用哪些库；因此继续询问开发者使用哪些库是否有意义，值得反思。
- 🎯 **改版决定**：作者一直谨慎对待改动，因为看似微小的调整也可能切断多年积累的趋势数据连续性，迫使调查从零开始；但十周年被视为迈出这一步的合适时机。
- 🔮 **2027 形式未定**：目前尚不确定 2027 年 State of JS 调查会以什么形式出现，甚至不确定它是否还会存在；如果继续，作者希望它能采用更适合下一个十年 Web 开发的形式。

### [Meticulous AI - 无需编写测试的自动化前端测试](https://www.meticulous.ai/?utm_source=javascript+weekly&utm_medium=newsletter&utm_campaign=26q4_2&utm_content=primary)

Meticulous 是一款面向复杂代码库的自动化端到端测试与回归验证工具，核心主张是以零开发者维护成本，通过录制开发、预发和预览环境中的真实会话，让 AI 持续生成并演化视觉端到端测试，并在合并前预览代码改动对现有流程和新功能的影响。其卖点包括基于 Chromium 的确定性调度以消除 flaky、集群并行执行，以及可与现有测试套件互补或替换。

- 🎯 **产品定位**：面向需要以 AI 编码速度交付代码的团队，提供自动化、穷尽式、确定性的验证，强调无需开发者投入测试编写和维护成本，并针对大型复杂代码库设计。
- 🔄 **会话采集**：可通过可选的脚本标签在本地开发、预发和预览环境录制开发者及其 AI 代理与应用的交互，以增强覆盖率；也可以完全依赖代理生成的会话。
- 🧠 **自演化测试**：AI 引擎跟踪代码中实际执行的分支，持续演化视觉端到端测试套件，覆盖代码行、用户流程和边界情况；新功能或边界情况出现时自动新增测试，过时测试自动移除。
- 🔍 **合并前影响预览**：每次拉取请求都会收到评论，按边界情况拆分展示代码改动对现有工作流和新功能行为的汇总影响；AI 代理可看到类似视图，并在代码提交人工审查前迭代修改。
- ⚡ **确定性执行**：从 Chromium 层面构建确定性调度引擎，旨在从底层消除测试 flaky，并提供快速执行能力；页面称其已在复杂应用中经过实战验证。
- 🚀 **规模化速度**：测试在计算集群中高度并行化，可测试数千个界面，并在 120 秒内返回结果。
- 📦 **框架集成**：支持 NextJS、React、Vue、Angular、Nuxt 和 SvelteKit，可通过脚本标签或 `@alwaysmeticulous/recorder-loader` 的 `tryLoadAndStartRecorder` 在非生产环境接入；既可补充现有测试，也可完全替换现有测试。
- 🏢 **采用情况**：页面称已有超过 100 家组织使用，并引用 Dropbox、Notion 和 Engine 的工程负责人或工程师评价，涉及减少合并后调试、零维护、无 flaky 以及作为开发流程防护栏等反馈。

### [当代 Web 架构指南 - Infrequently Noted](https://infrequently.org/2026/12/contemporary-web-architecture-guidance/)

2026 年 12 月 8 日（12 月 9 日更新）的《Contemporary Web Architecture Guidance》第一部分面向新建项目，提出以系统掌握和用户目标为基础的架构治理清单，主张默认采用 MPA 与渐进增强。文章认为性能、安全、可靠性和可访问性不是可附加功能，而是构建方式的体现，并强调用证据、性能预算、实验室测试和真实用户指标替代框架中心决策，以降低客户端 JavaScript 复杂度和长期成本。

- 🧭 **核心判断**：文章认为性能问题常源于管理者和团队对用户需求与系统行为理解不足；修复目标是用统计方法与技术基础掌握系统复杂性，优先通过简化系统来降低管理负担，而不是不断堆叠昂贵的治理系统。
- 🧩 **默认 MPA**：新建项目应默认采用多页架构。SPA 预设长会话，但实际会话通常很短，带软导航的 SPA 盈亏平衡点约为每会话 10 次以上导航；负责人必须用针对具体产品和受众的证据证明 SPA 更优。
- 🔧 **渐进增强**：客户端代码最难理解和管理，HTML 与 CSS 又是高效的 UI 压缩格式，因此应偏向最少客户端代码和标记优先。组织可克隆或改写 UK Government Digital Service 的文本并严格执行，只有会话长度等数据支持时才考虑 SPA 工具；跨文档视图过渡、推测规则和 service workers 可在 MPA 中提供类应用体验。
- ⚡ **平台优先**：应面向现代浏览器并假设最差硬件，而非为已淘汰引擎设计。浏览器已自动更新，旧引擎除渐进增强外应提示风险并建议升级；优先使用 HTML、CSS 原生方案，把新平台能力作为渐进增强。
- 📊 **延迟模型**：文章给出近似模型 `latency = shared_costs + (per_component_cost * num_components)`，其中共享成本包括框架、CSS 重置、认证库和字体等，单组件成本约等于传输、编译和执行时间。JavaScript 与 SPA 常导致框架和 vendor 膨胀，压缩单个组件或页面的容错空间。
- 🔍 **LCP 自检**：HTML 和 CSS 能压缩常见 UI 模式，因此技术负责人应常问“imagemap 是否比 LCP 载荷更小”。若在平均屏幕尺寸和上一代图片格式下答案为是，说明方案存在严重问题；页面加载和后续交互的线缆大小目标应据此设定并执行。
- 🧪 **旅程自动化**：团队应列举关键用户旅程并在测试台自动化重复测试，以建立夜间基准或 PR 验证。微软内部使用 `webpagetest.org` 开源代码的 fork，并配合默认模拟边缘用户环境的 VM 与网络配置；第一步是就关键旅程达成一致。
- 📱 **边缘目标**：管理者和技术负责人常使用高端设备与网络，容易忽视 90% 以上用户的真实条件。团队应识别边缘设备和网络；缺少独立数据时可采用全球基线，据此设定保守目标、性能预算和测试配置，并让工程与产品负责人使用低配设备。
- 📦 **嵌入预算**：产品被嵌入为 widget、聊天响应或组件系统时会成为“初级伙伴”，可用的加载时间、内存和 CPU 远少于完整应用。应在设计阶段列明这些限制并纳入开发流程，否则代码复用可能造成发布受阻和严重性能问题。
- 🎯 **Bake offs**：采用新技术前应围绕同一工作负载做多种实现对比，把产品预期转化为速度、成本等客观指标，并用证据决定胜者。即使测试规模有限，也能提供方向性成本比较，并让团队形成“可用多种方式构建、证据优先”的共识。
- ✅ **管理清单**：官方政策应把 MPA 和渐进增强设为默认；决策以证据为基础；LCP 与 INP 目标应严于 Google 的站点级 P75，管理评审关注 P90/P95，可把“good”P75 当作 P95 目标或通过实验确定性能平台；同时建立设备网络目标、实验室自动化、RUM、关键旅程文档、定期高管评审和基于边缘用户体验的招聘晋升机制。
- 🧠 **学习文化**：高质量系统依赖开放学习、管理支持和可调整流程，而非口号。招聘应跳过流行框架考察，重点评估 Web 平台知识；能用少量 CSS 和 HTML 替代 10KB 脚本的工程师应被视为重要资产。
- ⚠️ **框架立场**：文章明确建议拒绝 React 和 Angular，认为其文化比具体技术缺陷更值得警惕，并称 2026 年用 React 构建 SPA 属于失职；对 Next.js、Nuxt、TanStack 等默认客户端 JavaScript 较重的工具，应把每 KB JavaScript 视为未来需偿还的 IOU。

### [Safari 27.3 的 WebKit 功能 | WebKit](https://webkit.org/blog/18661/webkit-features-for-safari-27-3/)

WebKit 发布 Safari 27.3 的功能更新，一次带来 87 项新功能和 435 个缺陷修复，核心包括 JavaScript `Temporal`、CSS `@function`/`if()`/`attr()`/`random-item()`/`corner-shape`、HTML `popover="hint"`/`closedby`/`interactive-widget`，以及 Safari 的垂直标签页、自适应深色模式和 Siri AI 操作。更新覆盖 iOS 27.3、iPadOS 27.3、visionOS 27.3、macOS 27.3 Golden Gate、macOS 26 Tahoe、macOS Sequoia 和 HomeView 27.3 等平台，并继续通过 Threaded Animations、Web Inspector、WebGPU、SVG、媒体及安全隐私改进提升 Web 平台能力。

- 🚀 **正式发布**：Safari 27.3 包含 87 项新功能和 435 个 bug 修复，2026 年累计修复超过 1500 个问题；可在 iOS/iPadOS/visionOS/HomeView 27.3、macOS 27.3 Golden Gate、macOS 26 Tahoe 和 macOS Sequoia 上更新，旧版 macOS 可单独更新 Safari。
- 📱 **浏览器体验**：新增垂直标签页，支持 iPhone Duo、iPad 和 Mac，默认显示图标并可调整宽度显示标题；自适应深色模式可将不支持深色模式的浅色网站适配为深色，同时保留已支持深色模式网站的原设计；Siri AI 可回答整页问题、管理标签页与窗口以及浏览历史。
- 🗓️ **Temporal 日期时间**：Safari 27.3 内置 `Temporal` API，以 `PlainDate`、`Instant`、`ZonedDateTime` 等类型区分日历日期、精确时刻和带时区时间；值不可变，月份按 1 到 12 编号，日期运算符合日历预期并正确处理夏令时，可与 `Intl` 及非公历日历配合。
- 🧩 **JavaScript 增强**：迭代器新增 `includes()`、`join()`、`chunks()`、`windows()`，以及 `Iterator.zip()`/`Iterator.zipKeyed()`；显式资源管理通过 `using` 和 `Symbol.dispose` 自动清理；模块支持 `import defer` 和 `with { type: "text" }` 文本导入；`Intl.PluralRules` 的 `select()`/`selectRange()` 支持 `BigInt`。
- 🎨 **CSS 逻辑能力**：新增 `@function` 自定义函数、声明内使用的 `if()` 条件函数，以及可在任意属性中使用的完整 `attr()`；`if()` 支持 `media()`、`supports()`、`style()` 条件与 `else` 回退，`attr()` 支持类型和逗号后的回退值。
- 🎯 **随机与生成函数**：Safari 27.3 是首个发布 `random-item()` 的浏览器，可从任意 CSS 值列表中随机选择，并通过缓存名和 `element-scoped` 控制元素间同步；`random()` 现可用于自定义属性并支持 `property-scoped`、`property-index-scoped`；同时新增 `inherit()`、`ident()` 和用于数值混合的 `calc-mix()`。
- 🎨 **corner-shape 形状**：`corner-shape` 支持 `round`、`square`、`squircle`、`bevel`、`scoop`、`notch` 六种关键字，并可用 `superellipse()` 选择连续尺度上的任意形状；形状可平滑动画，边框、轮廓、阴影、背景和裁剪内容都会跟随，`shape-outside` 新增 `path()` 和 `shape()`。
- 📝 **排版控制**：首次发布 `wrap-inside: avoid`，作为可回退的短语不换行偏好；`white-space-trim` 可去除元素开头或结尾因 HTML 格式产生的空白；新增 `hyphenate-limit-chars`、首个无前缀的 `hyphenate-limit-lines`；`text-overflow` 可接受任意字符串，`text-decoration-inset` 可调整下划线端点。
- ⚙️ **CSS 布局与查询**：`justify-self` 现作用于块级盒子，`justify-items` 可为子元素设置默认对齐；`@supports at-rule(@function)` 和 `named-feature()` 可检测新特性；容器查询支持逗号分隔条件和 `sibling-index()`/`sibling-count()`；另新增 `object-view-box`、`outline-offset: inset`、无前缀 `user-select`、`::highlight(*)` 与 `HighlightRegistry.highlightsFromPoint()`。
- 📱 **HTML 交互**：viewport 的 `interactive-widget` 支持 `resizes-content`、`resizes-visual` 和 `overlays-content` 控制软键盘出现时的布局行为；`<dialog>` 新增 `closedby="any"`、`closerequest`、`none`；`popover="hint"` 的提示浮层不会关闭 `auto` 浮层；`headingoffset`/`headingreset` 可调整标题级别至最高 9 级，并与 `:heading` 配合。
- 🌐 **流式请求体**：`fetch()` 现支持流式请求体，可传入 `ReadableStream` 作为 `body` 并设置 `duplex: "half"`，在上传过程中持续发送数据，例如边压缩大文件边上传，而不必等待完整数据准备好。
- 🔮 **空间 Web 预览**：visionOS 的 Safari 27.3 提供 Spatial CSS Portals 与 Connected Volumetric Scenes 功能预览，需在设置中启用 Spatial CSS Portals；通过 `spatial: portal` 放置和动画化 3D 模型，并用 `requestVolumetricScene()` 将门户内容展开为连接式体积场景，该能力属于有限预览及 W3C CSS 草拟提案。
- 🧩 **Web API 改进**：共享 Worker 可创建专用 Worker；IndexedDB 新增 `getAllRecords()` 并支持 `direction`；`FileSystemHandle` 可序列化和跨 `postMessage()` 传递；`QuotaExceededError` 成为独立 `DOMException` 子类并带 `quota`/`requested`；所有 `DOMException` 都有 `stack`；Digital Credentials API 可请求 OpenID4VP 凭证；导航支持 `NavigationTransition.to` 和预提交处理；移除 `DataTransferItemList.prototype.item()`。
- ⚡ **Threaded Animations**：新的 Threaded Animations 系统让更多动画可脱离主线程运行，包括 `offset`、非 1 的 `playbackRate`、超出 0–1 范围的 `cubic-bezier()`、`add`/`accumulate` 合成以及同时包含滚动驱动与时间驱动的动画；开发者无需修改代码即可获得更平滑、更省电和 120Hz ProMotion 更新能力。
- 🛠️ **Web Inspector**：可限制被检页面的网络速度；WebGPU Canvas 标签支持编辑着色器、高亮渲染管线、显示 `GPUBufferUsage.COPY_DST` 等标志名、录制对象参数与返回值，并将纹理和缓冲区等 GPU 资源计入 WebGL/WebGPU 内存估算；另支持 source map range mappings、按元素显示 Layout Invalidated 事件及在控制台记录页面启用的站点专属怪异模式。
- 🔗 **SVG 增强**：SVG 可通过 `url()` 引用外部文档中的渐变、滤镜和遮罩，`fill`/`stroke` 也可引用外部 paint server；`<textPath>` 支持 SVG 2 的内联 `path` 属性；`text-overflow` 可作为 SVG 表现属性；移除了 `dominant-baseline` 的 `use-script`、`no-change`、`reset-size` 值。
- 📦 **WebAssembly**：Safari 27.3 新增 relaxed SIMD 指令和 Memory64 支持；Memory64 在设备允许时可让模块使用超过 4GB 的内存，但相对 32 位内存存在性能成本。
- 🔧 **媒体与 WebGPU**：新增 WebCodecs `ImageDecoder`，可在脚本中解码图片及动画帧；新增 `HTMLMediaElement.removeTextTrack()` 并触发 `removetrack`；WebRTC 获得 AV1 软件回退；WebGPU 支持 subgroups 和 `GPUVertexFormat` 的 `snorm10-10-10-2`。
- 🛡️ **安全与隐私**：可发送 `Origin-Agent-Cluster` 响应头使页面不再遵循 `document.domain`；可查看网页的 2-QWAC 认证信息；Safari 27.3 新增启用 Global Privacy Control 的高级用户设置，并为 WKWebView 和 SwiftUI WebPage 提供对应设置 API；Web 扩展支持 `offscreen` API、`scripting.ExecutionWorld` 及 local/sync 存储区的 `setAccessLevel()`。
- ♿ **无障碍修复**：修复了 `display: contents` 元素的可访问名称错误包含兄弟文本、列表标记文本出现在不应包含它的名称和值中、被 `aria-labelledby`/`aria-describedby` 引用的列表/表格/树/Canvas 内容被遗漏、`::marker` 的 `content` 未暴露给辅助技术，以及多项 VoiceOver 焦点、菜单状态、点击和按键播报问题。

### [Temporal - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal)

Temporal 是 JavaScript 中用于日期时间管理的新 API，目标是完整替代 Date，提供时区内建表示、日历系统、墙钟时间转换、日期算术、格式化和序列化等能力。它采用命名空间加多个专用类的设计，而不是构造函数；目前处于 Limited availability，不属于 Baseline，部分广泛使用的浏览器尚不支持。

- 🧭 **功能定位**：Temporal 是类似 Intl 的命名空间，不能使用 new 调用，也不能作为函数调用，所有属性和方法均为静态；它通过多个类暴露 200 多个工具方法，设计目标是为 Date 的历史设计问题提供从零重构的替代方案。
- 🧩 **问题背景**：Date 同时承担时间戳和年月日时分秒等组件两种角色，组件模型只能使用 UTC 或本地时区，缺少任意时区和无时区的日历日期或墙钟时间概念，也不支持非公历日历；其 setter 可变且日期时间字符串解析不一致，容易引发副作用和时区相关缺陷。
- 📦 **API 类模型**：Temporal.Duration 表示时间差；Temporal.Instant 表示无时区无日历的纳秒精度时间点；Temporal.ZonedDateTime 表示带时区和日历的日期时间；Temporal.PlainDateTime、PlainDate、PlainTime、PlainYearMonth、PlainMonthDay 表示不带时区的日期时间组件；Temporal.Now 提供获取当前时间的方法。
- 🔧 **共享接口**：各日期时间类共享构造和 from()、with()、withCalendar()、add()、subtract()、since()、until()、round()、equals()、compare()、toJSON()、toLocaleString()、toString()、valueOf() 等接口，并通过 toInstant()、toZonedDateTime()、toPlainDateTime()、toPlainDate()、toPlainTime()、toPlainYearMonth()、toPlainMonthDay() 等方法在类之间转换。
- 🗓️ **日历模型**：日历感知对象默认使用 ISO 8601 日历；日期由 year、month、day 标识，也可用 era 与 eraYear、monthCode、dayOfYear、weekOfYear 与 yearOfWeek 辅助表示。文章强调 era/eraYear、month/monthCode 不能混用，不应假设每年 12 个月、每月固定天数或闰年只多一天，应使用 daysInYear、monthsInYear、daysInMonth、daysInWeek 等属性；当前 API 不支持年月周日期的构造或序列化，周相关属性仅供参考。
- 🌐 **时区模型**：ZonedDateTime 本质上是 instant、time zone 和 calendar system 的组合；PlainDateTime 相当于去掉时区的 ZonedDateTime，PlainDate、PlainTime 等则分别表示日历日期或墙钟时间。相关类提供 timeZoneId、offset、offsetNanoseconds、hoursInDay、getTimeZoneTransition() 和 startOfDay() 等时区信息与操作。
- 📝 **序列化格式**：所有 Temporal 类均可使用 RFC 9557 格式序列化和反序列化，完整形式为 YYYY-MM-DD T HH:mm:ss.sssssssss Z/±HH:mm [time_zone_id] [u-ca=calendar_id]；相比 Date 的日期时间字符串格式，新增微秒和纳秒、时区以及日历系统支持，不同类对字段有不同要求。
- 📊 **日期范围**：所有表示具体日历日期的 Temporal 对象都限制在 Unix 纪元前后约 ±10^8 天内，对应 -271821-04-20T00:00:00 至 +275760-09-13T00:00:00；Instant 和 ZonedDateTime 直接限制 epochNanoseconds，PlainDateTime、PlainDate、PlainYearMonth 为使跨类转换可用而采用略有扩展的边界；构造、from()、with()、add()、subtract()、round() 等产生超限实例的操作会被拒绝。
- ⚠️ **兼容性限制**：该功能当前为 Limited availability，不属于 Baseline，部分最广泛使用的浏览器无法工作；文章提供完整兼容性信息，并列出 proposal champions 和 FullCalendar 的 Temporal polyfill 作为参考。

### [Bun — 快速一体化 JavaScript 运行时](https://bun.com/)

Bun 发布 v1.4.5 安全更新，修复 HTTP/3、TLS 与 DNS 安全问题，并升级 SQLite 与加密算法支持；同时展示其以单一二进制整合运行时、包管理、测试、打包、类型检查和格式化工具链，以及内置 HTTP/WebSocket、SQL、Redis、S3 等 API 在性能和实际生产中的表现。

- 🚀 **安全版本**：Bun v1.4.5 是安全发布，修复 HTTP/3、TLS 和 DNS 安全问题；`bun:sqlite` 升级至 SQLite 3.54.1，`node:crypto` 新增基于 SHA-3、SHA-512/224、SHA-512/256 和 RIPEMD-160 的 RSA 签名支持，用户可通过 `bun upgrade` 升级。
- 🧩 **一体化工具箱**：Bun 将运行时、包管理器、测试运行器、打包器、类型检查器和格式化器整合进单一二进制；`bun install` 和 `bun test` 可直接用于现有 Node.js 项目，无需切换运行时。
- ⚡ **运行时性能**：运行时基于 JavaScriptCore，兼容 Node.js API、`node_modules` 和主流框架；官方基准中 Express HTTPS 达 48,243 req/s（Node.js 25,181、Deno 19,243），Postgres 查询 20,243 queries/s，WebSocket publish 达 4.17M msgs/s 且峰值内存 51 MB。
- 📦 **包管理器**：`bun install` 兼容 npm，支持 workspaces、catalogs、overrides、patches 和可读 lockfile；T3 栈 Next.js 应用暖缓存安装耗时 210 ms，npm 为 4.45 s、pnpm 1.92 s、yarn 1.76 s，峰值内存 12 MB。
- 🧪 **测试与构建**：`bun test` 提供 Jest 兼容的 `expect()`、mock、快照、DOM 测试和覆盖率，Zod 测试套件 0.23 s（Vitest 1.91 s）；`bun build` 支持 TS、JSX、CSS、HTML 及 HMR 开发服务器，并可用 `--compile` 生成单文件可执行程序。
- 🔍 **类型检查**：1.4.3 新增 `bun check`，通过 TypeScript 7.0.2 全部一致性测试，读取 `tsconfig.json` 并报告与 `tsc` 相同的错误；VS Code 9,795 个文件耗时 1.24 s，对比 `tsc` 5.98 s。
- 🎨 **格式化**：1.4.4 新增 `bun fmt`，兼容 Prettier 或 oxfmt 配置；在 Prettier 仓库 2,616 个文件上，`bun fmt --check` 耗时 60 ms，Prettier 为 17 s。
- 🛠️ **内置 API**：`Bun.serve()` 内置路由、参数和静态响应，WebSocket 服务器支持 pub/sub、背压和逐消息压缩；还内置 `Bun.sql`（Postgres、MySQL、SQLite）、Redis、S3、跨平台 `Bun.$` shell、`Bun.password` 的 argon2/bcrypt、HTML 导入全栈开发服务器及 `bun:ffi`。
- 🌐 **兼容与框架**：Bun 以成为 Node.js 应用的直接替代为目标，Web 标准 API 由 WebCore 提供，原生支持 TypeScript 和 JSX，并通过 `bun:ffi`、N-API 和部分 V8 C++ API 支持原生扩展；Next.js、Remix、Nuxt、Astro、SvelteKit、Hono、Elysia 等框架可用 `bun --bun run dev` 切换运行。
- 🏢 **生产采用**：Claude Code 以 Bun 单文件可执行程序分发，用户无需安装步骤；Midjourney 的图像通知经由 `Bun.serve()` WebSocket 服务器发送，Railway 的 serverless Functions 基于 Bun 运行 TypeScript 文件，冷启动可达毫秒级。

### [Bun 1.5 的破坏性变更，作者 Jarred-Sumner · 拉取请求 #50413 · oven-sh/bun · GitHub](https://github.com/oven-sh/bun/pull/50413)

Bun 仓库的开源 PR #50413 为 Bun 1.5 集中引入了一批破坏性变更，共 102 个提交，主要来自 #49571 中处于“Under consideration”状态的事项。变更覆盖面很广，涉及 bun run/bunx 默认运行环境、fetch() 错误与路径处理、顶层 await 行为、命名空间对象可写性，以及打包器、Web API、Node.js 兼容层、Bun API、Bun Shell 和 bun-types。每项变更基本独立成提交并标注来源 PR，可单独丢弃或回退。目前该 PR 仍处于打开状态，CI 通过，仅 Build #148831 因 Windows 11 aarch64 测试分片超时而变红，且未报告失败测试。

- 🚀 **Bun 1.5 破坏性变更合集**：PR #50413 由 Jarred-Sumner 提出，当前有 102 个提交，计划合入 main，并关联修复 #17052、#27194、#29401、#46052、#48646、#48846、#49257、#49630、#49880。
- ⚙️ **bun run 默认使用 Bun**：bun run 和 bunx run 运行的 Node 脚本默认改由 Bun 执行，即 --bun 成为默认行为并引入 --node。可通过 --node、[run] bun = false 或 BUN_CONFIG_RUN_BUN=0 退出。bun install 的生命周期脚本仍留在 Node.js；在改由 Bun 运行的脚本中，node --run、node --check 和 node < script 不再可用。
- 🌐 **fetch 错误与路径行为变化**：网络错误现在抛 TypeError("fetch failed")，响应体失败时为 "terminated"，系统错误放在 cause 中；err.code 仍然可用，但依赖 err.message 的代码会失效。路径中的前导斜杠会被保留，${server.url}/path 现在请求 //path，应改用 new URL("/path", server.url)。
- ⚠️ **进程退出与顶层 await**：未捕获错误在报告后结束进程；未完成的顶层 await 不再挂起，而是以退出码 13 结束。依赖顶层 await 常驻的服务器遇到未处理的 rejection 时将不再存活。
- 🧩 **解析器与打包命名空间**：严格模式早期错误只在严格代码中报告，打包时按严格代码块分别处理；ES 模块中的顶层 this 为 undefined。打包后的命名空间对象变为只读 getter，给 ns.foo 赋值会抛错，可用 deprecatedNamespaceObjectSetters: true 恢复旧行为。
- 📦 **打包器与解析器调整**：CSS 默认目标提高并新增 cssTarget；metafile 输入按可达文件顺序列出，CSS 分块按入口点顺序排列；env: "disable" 保留 NODE_ENV；解析器支持 "browser" 映射中的 node: 前缀键，并让 pkg/package.json 受 exports 约束。Bun.build() 和未配置 jsx 的 bunfig.toml 不再决定 JSX 开发/生产模式，--jsx-* 参数同样如此；明确声明的 JSX 选项优先于 tsconfig.json。--no-bundle 会把入口复制到 --outdir；9 个及以上入口默认使用共同父目录作为根目录；HTML 开发服务器按最深公共目录路由页面。
- 🛡️ **Web API 兼容修正**：FormData 修正了 Content-Disposition 在首个双引号处结束、按 Content-Type 的 MIME 类型选择解析器、按 MIME 参数解析 boundary，以及 url-encoded 和 multipart 请求体保留前导 BOM 等行为。crypto.getRandomValues 拒绝共享或可调整大小的缓冲区视图。request.credentials 保存传入值并默认 "same-origin"。new Blob([blob]) 和 new File([blob], name) 不再继承分片的 type。globalThis 上的 Web 类改为不可枚举。
- 🔧 **Node.js 与 Bun API 修复**：node:buffer 原生实现 new Buffer(x)；SocketAddress 和 BlockList 对齐 Node API。Bun.Cookie 修复重复百分号编码和 domain 清空问题；S3 保留对象键末尾斜杠并拒绝无主机名的 endpoint；空源写入 Bun.write(fd, "") 不再截断调用方文件描述符；记录 Bun.file() 流启动失败以便后续读取处理；TLS 握手被拒只报告一次；redis 重连后恢复订阅且失败的 subscribe() 不留残留。FileSystemRouter 采用 Next.js 路由优先级：静态文本优先于 [x]、[...x]、[[...x]]，逐段比较；根级 [[...x]] 匹配 /，空段不再匹配 [x]。console.log 统一 16 位字符串的引号与转义输出；inspect 和 bun:test 对空子节点 JSX 输出自闭合标签。
- 💻 **Bun Shell 行为调整**：.lines() 在末尾换行后不再产生空字符串；词法分析器或子分析器在未闭合引号中结束时拒绝脚本；export 拒绝无效裸名称、空名称和选项；每个 glob 的匹配结果在线程池中按字节排序。
- 📝 **bun-types 类型修正**：合入 30 项声明修复，每项独立提交；toHaveProperty(<number>) 和 toBeOneOf(<string>) 现在会被类型系统拒绝；Bun.readableStreamToArrayBuffer、ToBytes 和 ToArray 收窄为 Promise<T>；移除 deprecated.d.ts。
- 🗓️ **暂未纳入的变更**：#50052、#49937、#46383 因规模过大留待单独处理；#33191 因 Express 和 Fastify 变慢有待修改；#33899 会让 npm init -y 生成的 commonjs 字段破坏当前可运行的 ESM 文件；#9267 的 __esModule 会破坏 zod、stripe 等包的 import x from 写法；#32825 已在 main 上。
- ✅ **验证与审核情况**：作者称 CI 在所有平台通过，并在 Linux x64 调试构建、源码构建的 JavaScriptCore 下本地运行了相关离线测试、test/internal/source-lints 和 bun-types 测试。Claude 审查未发现高置信度问题，仍有 7 项轻微或既有问题未解决。Build #148831 仅因 Windows 11 aarch64 测试分片达到时间限制而变红，未报告失败测试，作者判断是机器较慢，需要在 Buildkite 重试。

### [获取失败](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/)

无法总结：获取内容失败，状态码 403。

### [帮助我们资助 ESLint 的新篇章 - ESLint - 可插拔的 JavaScript 代码检查工具](https://eslint.org/blog/2026/12/fundraising-for-eslint-roadmap/)

ESLint 发布了面向未来的现代化计划，并提出筹款目标：将每月捐助从约 8,600 美元提升至 20,000 美元，以便让更多志愿者维护者获得报酬，持续推进 ESLint 的架构升级与日常维护。项目由 OpenJS Foundation 支持，目前几乎完全依靠社区捐助运转；2025 年支出已比收入多出约 58,000 美元，长期靠消耗储备金维持。ESLint 希望通过 TypeScript 工具链、项目感知、异步核心、依赖感知缓存等改造，适应 AI 生成代码普及后的静态分析需求。

- 🌐 **项目规模**：ESLint 创建于 2013 年，目前每周从 npm 下载超过 2.24 亿次，被超过 2,700 万个 GitHub 仓库使用，隶属于 OpenJS Foundation。收入来源只有捐助和网站广告；它是社区项目，并非有付费升级计划的商业产品。
- 📈 **筹款目标**：ESLint 希望把每月捐助从约 8,600 美元提高到 20,000 美元，让部分团队成员减少其他兼职、把更多时间投入项目，并让项目收支更接近平衡。ESLint 更看重持续的月度捐赠，而非一次性捐款。
- ⚠️ **资金压力**：ESLint 已把每位贡献者的付费时长限制为每月 40 小时，2025 年支出比收入多约 58,000 美元，只能持续消耗早年储备金。随着 AI 生成的问题和 PR 加速涌入，项目维护负担进一步增加。
- 🧩 **现代化计划**：计划包括把 TypeScript 直接纳入底层工具链、环境感知（区分 CLI、precommit、CI、编辑器）、支持异步规则和解析、追踪 import、项目感知与项目级规则、依赖感知缓存、规则能力声明、插件生命周期钩子以及整体性能改进。TypeScript 工具链部分已在进行中。
- ⚡ **关键技术机制**：通过异步规则把昂贵操作延后到真正需要时执行；通过 import 追踪和项目根目录识别构建依赖图；通过项目级规则跨文件检查未使用的 import、重复的 CSS 类等问题；通过声明规则实际使用的能力，实现更优的调度并避免计算无人需要的类型、作用域或代码路径；通过依赖感知缓存，在依赖变化时让相关文件缓存失效，解决 `eslint-plugin-import` 和类型感知的 `typescript-eslint` 结果难以缓存的问题。
- 🧠 **AI 时代动因**：ESLint 认为静态分析工具在 AI 生成代码时代更加重要：需要确定性的工具验证 AI 产出的代码，而不是再问另一个 LLM 对代码正确性的非确定性意见；团队还能通过自定义规则让人类和 AI 都遵循其偏好。
- 💡 **如何支持**：如果公司依赖 ESLint，应推动公司成为赞助商；个人可通过 Open Collective 或 GitHub Sponsors 月度捐助，已有赞助者可提高金额，也可以通过公司 Slack、社交媒体、邮件通讯等方式传播。每月 1,000 至 5,000 美元的捐助对 ESLint 影响显著。

### [Astro 7.5 | Astro](https://astro.build/blog/astro-750/)

Astro 7.5 发布，核心更新包括让构建产物可跨目录和机器复用、新增基于 Rust 的 `@astrojs/image-napi` 图像服务、支持自定义 server islands 路由前缀，并推出两项实验性内容集合能力：用存储驱动避免大型集合常驻内存，以及通过元数据描述符发现集合。该版本主要利好采用 CI 构建、大型内容站点和需要扩展内容集合生态的团队。

- 🚀 **正式发布**：Astro 7.5 已发布，可使用 `@astrojs/upgrade` 自动升级，或通过 npm、pnpm、yarn 手动升级；如使用 `@astrojs/node` 或 `@astrojs/mdx`，应同步升级。
- 📦 **可移植构建输出**：构建后的 `dist/` 可移动到其他目录或机器部署而无需重建，因为运行时路径现在相对服务器入口解析；在 Node adapter standalone 模式下，将 `dist/` 与运行时依赖的 `node_modules/` 放在一起，并从该目录运行 `node dist/server/entry.mjs`。CI checkout 路径变化时也可复用缓存构建。
- 🛠️ **Rust 图像服务**：新增 `@astrojs/image-napi`，基于 `@napi-rs/image` 提供图像处理服务，在部分场景下可带来更好性能；安装后在 `image.service` 中配置 `napiImageService()`，其可用选项及相对 Sharp 的限制见 API 参考。
- 🔄 **自定义 server islands 前缀**：server islands 默认位于 `/_server-islands/`，现可通过 `serverIslands.routePrefix` 改为路由或反向代理期望的路径；值必须以 `/` 开头和结尾，若配置了 `base`，Astro 会自动前置该路径。
- ⚙️ **实验性集合存储驱动**：启用 `experimental.collectionStorageDrivers` 后，可将单个构建时内容集合放入 SQLite 或远程 libSQL/Turso 等存储驱动，按需读取而不常驻内存；官方驱动为 `@astrojs/collection-storage-sqlite`，基于 `@libsql/client`，在 `defineCollection()` 中通过 `storage` 指定，未指定的集合仍按原方式打包。启用后 `getCollection()`、`getEntry()`、`getEntries()` 还支持 `content: false`，省略 `body` 和 `rendered`，适合 `getStaticPaths()` 只取 ID 或 frontmatter。
- 🔍 **实验性集合元数据**：启用 `experimental.collectionMetadata` 后，可通过 `defineCollection()`、`defineLiveCollection()` 或 `Loader.descriptors` 为集合附加 JSON 可序列化的描述符，并用 `getCollectionsMetadata()` 列出集合的 `name`、`type`、`loader` 和 `descriptors` 而不加载条目，供运行时、集成和主题按描述符识别集合。
- 🔗 **集成与插件接入**：实验性集合元数据还新增 `astro:collections:resolved` 集成钩子，在内容集合加载器运行前接收构建时集合元数据；`astro:build:done` 现接收 `collections.metadata` 与 `collections.entries(name, { content })`；Sätteri、remark 和 rehype 插件可分别通过 `ctx.data.astro.collection`、`file.data.astro.collection` 获取集合元数据。

### [ESLint v10.17.0 发布 - ESLint - 可插拔的 JavaScript 代码检查工具](https://eslint.org/blog/2026/12/eslint-v10.17.0-released/)

ESLint 于 2026 年 12 月 11 日发布 v10.17.0 次要版本，新增规则能力并修复多个缺陷。此版本最值得关注的是 `--fix` 不再修复 suppressions file 中已抑制规则对应的违规，同时改进了配置合并、作用域分析和 Token 索引三个步骤的性能；lint 结果保持不变，用户无需改动配置，总耗时收益取决于项目。

- 🚀 **版本发布**：ESLint v10.17.0 是次要版本升级，包含新功能、性能改进和若干 bug 修复。
- ⚡ **抑制规则自动修复**：当某条规则在文件的 suppressions file 中被抑制时，`eslint --fix` 不再应用该规则的修复；此前仍会修复这些违规，可能造成大范围且意外的代码变更。
- ⚙️ **配置合并性能**：多个配置对象匹配同一文件时，合并步骤现在只处理新增配置对象中的 `rules` 和 `languageOptions` 条目，避免重复处理已累积条目的二次增长；该改进建立在 `@eslint/config-array` 于 v10.16.0 提供的更快合并实现之上。
- 🔍 **作用域分析性能**：升级 `eslint-scope` 至 9.1.3，声明、函数参数和赋值目标不再各自复制完整的 visitor keys 表，而是创建一次并复用；适用于默认解析器 `espree` 及依赖 ESLint 内置作用域分析的其他解析器。
- 📦 **Token 索引性能**：用于映射源码位置到 Token 和注释的索引现在通常存于 typed array 而非普通对象，内存占用更低且构建更快，可加速 `SourceCode` 的 `getFirstToken()`、`getTokenBefore()` 等方法。
- 🧩 **规则能力增强**：`func-name-matching` 支持 astral letters，`no-proto` 会报告解构模式中的 `__proto__`。
- 🛡️ **缓存与修复安全**：缓存有效性现在包含 `--no-inline-config` 和 `--quiet`；`eqeqeq` 避免对 `typeof` 比较进行不安全的自动修复，`constructor-super` 将 `return` 与 `super()` 分开处理，`arrow-body-style` 防止 ASI 问题。
- 🐛 **其他缺陷修复**：还包括内联注释规则为 off 时跳过验证、AST 节点类型选择器大小写不敏感、`astUtils` 支持 `AccessorProperty`、`no-shadow` 的 `ignoreOnInitialization` 处理 `new` 表达式、`one-var` 自动修复保留 TypeScript `declare`、`Config#toJSON()` 保留 `languageOptions` 中的数组等。
- 📚 **文档更新**：文档增加筹款活动横幅，并澄清 `varsIgnorePattern` 不适用于 global 注释，同时修复 formatter 示例中的消息占位符。

### [发布 pnpm 13 Alpha 0 · pnpm/pnpm · GitHub](https://github.com/pnpm/pnpm/releases/tag/v13.0.0-alpha.0)

pnpm 发布首个 v13 预发布版本 v13.0.0-alpha.0，默认启用全局虚拟存储和 v13 lockfile 格式，收紧 peer 依赖来源并移除大量废弃设置。安装方式、认证配置、全局配置和多项命令默认行为同步调整，同时修复打包、部署、离线安装、Windows 信号处理及工作区 SBOM 等问题。

- 🚀 **首个 Alpha**：pnpm v13.0.0-alpha.0 是首个 v13 预发布版本，默认启用全局虚拟存储和 v13 lockfile 格式，移除大量废弃设置，pnpm 不再以 `@pnpm/exe` 发布。
- 📦 **安装与升级**：改为安装 `pnpm` 包，它仍是无需 Node.js 的原生可执行文件；全局安装过 `@pnpm/exe` 需先 `npm uninstall -g @pnpm/exe`。v11.0.0 至 v11.19.x 无法切换到锁定此版本的项目，需升级到 v11.20.0 或更高。
- 🔧 **原生 shim**：`pnpm setup` 和 `pnpm self-update` 将 `pnpm`、`pn`、`pnpx`、`pnx` 安装为原生 shim；Windows 下是 `.exe`，使 `--filter @scope/app^...` 中的 `^` 在 PowerShell 和 cmd.exe 中原样传递。Linux 和 macOS 会用项目锁定版本替换当前进程，是否切换仍由 `pmOnFail` 和 pin 的 `onFail` 决定。
- ⚙️ **存储与锁文件**：`virtualStoreType` 默认变为 `global`，从 `<store-path>/links` 的全局虚拟存储链接依赖；可在 `pnpm-workspace.yaml` 设 `virtualStoreType: project` 保留项目内 `node_modules/.pnpm`。`pnpm-lock.yaml` 默认写 v13，安装时会读取并转换 v9，配置 `lockfile.format: v9` 会失败。
- 🧩 **Peer 依赖**：项目现在只从自身依赖获得 peer，或通过 `resolvePeersFromWorkspaceRoot` 从 workspace root 依赖获得；其他 workspace 项目不再提供 peer，可选 peer 同样适用。`projectScopedOptionalPeers` 不再被识别；`autoInstallPeers: false` 时，其他项目提供的必需 peer 报缺失；`pnpm peers check` 不再警告未声明的已解析 peer，JSON 输出也移除 `undeclared` 数组。旧 lockfile 需 `pnpm dedupe` 重新解析才应用新规则。
- ⚡ **构建缓存**：不改变包内文件的依赖构建现在也会缓存，同一机器再次安装时复用包且不运行脚本；构建影响包外时不再在每个项目执行，例如 `simple-git-hooks` 只会在机器上首个安装它的项目设置 git hook，其他项目无警告。此类包要列在 `sideEffectsCache.exclude` 中才会每个项目构建。
- 🛠️ **构建依赖**：pnpm 不再内置 `node-gyp`，安装期使用它的包应自行声明依赖；第三方 addon 可通过 `packageExtensions` 补齐缺失依赖。`autoDedupe` 和 `addMissingPeerTypes` 默认改为 `true`。
- ⚠️ **配置移除**：不再读取 `auditConfig`、`peerDependencyRules`、`enableGlobalVirtualStore`、`ignoredOptionalDependencies` 等一批废弃设置，并移除 `--node-experimental-package-map` 和 `--side-effects-cache-readonly`；设置后会收到未识别警告并指向替代项，运行版本满足 `packageManager` pin 时以 `ERR_PNPM_UNRECOGNIZED_WORKSPACE_SETTINGS` 失败。
- 🔄 **构建批准迁移**：`onlyBuiltDependencies`、`onlyBuiltDependenciesFile`、`neverBuiltDependencies` 和 `ignoredBuiltDependencies` 改为未识别设置，替代项是 `allowBuilds`；满足 pin 时 `pnpm install` 报 `ERR_PNPM_UNRECOGNIZED_WORKSPACE_SETTINGS`。`useBetaCli`、`enablePnp`、`npmPath`、`unsafePerm`、`scriptsPrependNodePath` 也不再被识别，不再为生命周期脚本设置 `TMPDIR`，`--unsafe-perm` 仍接受但无效。
- 🔍 **Overrides 与 env**：以 `$` 开头的 `overrides` 值（如 `$foo`）现在以 `ERR_PNPM_OVERRIDE_VERSION_REFERENCE` 失败，需在 catalog 定义版本并从依赖和 override 用 `catalog:` 引用。`pnpm env` 已移除并以 `ERR_PNPM_ENV_REMOVED` 失败，改用 `pnpm runtime set node <version> -g`、`pnpm runtime unset node -g` 和 `pnpm view node versions`。
- 🛡️ **认证收紧**：当 `.npmrc`、`auth.ini` 或命令行在未带 registry URL 的键中设置 `_authToken`、`_auth`、`username`、`_password`、`tokenHelper`、`cert` 或 `key` 时，pnpm 以 `ERR_PNPM_UNSCOPED_AUTH` 失败并提示应写的键，如 `//registry.npmjs.org/:_authToken`。全局 `config.yaml` 中 `_auth` 下的 token 不再决定包解析源，需在 `registries` 声明；`pnpm_config__auth` 环境变量仍按旧方式路由。
- 🏢 **全局配置**：`registry` 和 `registries` 也决定 `pnpm self-update` 与项目锁定 pnpm 版本下载的解析源。全局包命令不再读取 pnpm home 的 `pnpm-workspace.yaml`，存在时会警告；设置需迁移到全局 `config.yaml`，全局包配置放 `globalPackagesConfig`，`storeDir` 等机器设置放顶层。`globalShims` 仅从全局 `config.yaml` 和 `PNPM_CONFIG_GLOBAL_SHIMS` 读取，`storeDir` 相对路径报错。
- 🎯 **命令默认**：`failIfNoMatch` 默认开启，过滤器无匹配项目时命令以退出码 1 失败，可用 `--no-fail-if-no-match` 或 `failIfNoMatch: false` 关闭；无过滤器的递归命令未选中项目不算错误。`pnpm update` 默认跨 workspace 更新，`pnpm outdated` 默认检查全部 workspace 项目，`pnpm licenses list` 在根目录报告全 workspace，成员目录只报告当前项目；可用 `--no-recursive` 限定当前项目。
- 📦 **打包与部署**：`pnpm pack` 和 `pnpm publish` 在 tarball 将包含 `files` 未按路径列出的 `.env` 或 `.env.<name>` 时以 `ERR_PNPM_PACK_UNLISTED_DOTENV` 失败，`.env*` 通配也不会再静默；`.env.example`、`.env.sample`、`.env.template` 仍会打包。`pnpm deploy` 按 `pnpm pack` 方式写部署项目和已安装 workspace 项目的 `package.json`，应用 `publishConfig` 的 `main`、`exports`、`bin` 覆盖，并把 `workspace:`、`catalog:` 说明符转为版本。
- 💻 **类型依赖**：`pnpm add` 在 TypeScript 项目会保存可用的 `@types/*` 到 `devDependencies`；项目目录或 workspace root 含 `tsconfig.json` 即视为 TypeScript 项目。可用 `saveTypes` 或 `--save-types`、`--no-save-types` 控制。
- 🔑 **构建授权**：`pnpm approve-builds` 和 `pnpm add --allow-build` 的构建批准改用 `permissions`，已有 `allowBuilds` 决定仍有效，新决定会移动对应条目，`allowBuilds` 中存在决定时 pnpm 会警告。
- 📚 **Catalog 策略**：`pnpm-workspace.yaml` 中每个 catalog 现在设置自己的 `unused` 策略；命名 catalog 使用 `entries` 放包，并在旁边写 `unused: prune`；`catalog.unused: prune` 只清理默认 catalog。`include` 列表不再接受 `catalog.unused`、`overrides.unused`、`permissions.unused` 选择器，委派 catalog、`overrides` 或 `permissions` 时也委派其 `unused` 策略。
- 🐛 **修复**：修复 `pnpm deploy --offline` 在锁定可选 peer 指向图内其他包时误报 `ERR_PNPM_NO_OFFLINE_META`；Windows 下 `Ctrl+C` 被 Node.js 的 `SIGINT` 监听器处理后 `@pnpm/napi` 调用不再挂起。`pnpm sbom --split` 在每项目锁文件工作区从各自安装读取依赖，包括自定义 `modulesDir`，避免 `file:../lib` 元数据串项目；`pnpm dlx` 不再因 `supportedArchitectures` 平台顺序不同复用缓存；包脚本替换内置命令时接收命令后选项；`pnpm version -r` 保留共享 intent 文件直到各发布说明或 `CHANGELOG.md` 含条目。

### [全局虚拟存储 | pnpm](https://pnpm.io/global-virtual-store)

pnpm 引入全局虚拟存储（`virtualStoreType: global`），将原本分散在各项目 `node_modules/.pnpm` 中的虚拟存储改为共享目录，并通过符号链接让项目复用同一份依赖目录结构，从而减少硬链接创建开销并加速多检出场景的安装。该特性目前对项目安装默认关闭且标记为实验性，需要显式配置启用，但对全局安装包默认启用。

- 🧩 **核心机制**：默认情况下 pnpm 在每个项目的 `node_modules/.pnpm` 中创建虚拟存储，并将内容寻址存储中的文件硬链接进去。启用全局虚拟存储后，pnpm 在 `<store-path>/links/`（可通过 `pnpm store path` 查找，或使用 `virtualStoreDir`）维护单一共享虚拟存储，项目 `node_modules` 中的包链接改为指向该共享位置，项目自己的 `node_modules/.pnpm` 只保留当前锁文件和隐藏的提升依赖。
- 🔄 **默认与全局模式对比**：默认模式下每个项目都有自己的 `.pnpm` 目录和硬链接目录结构，文件内容虽通过硬链接共享 inode，但目录结构会按项目重复创建；大型 monorepo 或大量并行检出时，`pnpm install` 创建成千上万个硬链接的开销会累积。全局模式下多个项目直接符号链接到同一共享目录，真实内容及硬链接只需按依赖图创建一次。
- 🧠 **包身份与依赖图哈希**：全局虚拟存储中的包目录以其依赖图哈希命名；两个项目若使用相同的 `lodash@4.17.21` 且传递依赖树一致，会指向完全相同目录，若依赖树不同（例如 peer dependencies 不同）则创建独立条目，概念上类似 NixOS 用依赖图哈希管理包。被注入的 workspace 包或本地目录依赖会为每个检出保留独立目录，依赖它们的包也会获得检出专属目录以保证链接在对应检出内解析。
- 🎯 **适用场景**：最适合同一项目在磁盘上存在多个检出，例如使用 git worktree 进行多代理开发，此时每个 worktree 几乎无需额外内容即可获得 `node_modules`；同一机器上互不相关的项目也会因已安装过的包版本立即可用而加快安装。
- ⚠️ **CI 与共享信任限制**：CI 通常没有缓存，不存在已预热的全局存储，因此全局虚拟存储一般不适合 CI。全局虚拟存储和内容寻址存储都是共享的可写状态，只应供彼此信任的项目、用户和任务使用，并通过文件系统权限保护存储路径。
- 🛠️ **ESM 提升限制**：pnpm 使用 `NODE_PATH` 支持全局虚拟存储下的提升依赖，但 Node.js 对 ESM 导入不遵守 `NODE_PATH`。pnpm 为项目启动的进程（`pnpm run`、`pnpm exec` 和生命周期脚本）添加 `NODE_OPTIONS` 的 `--import` 标志并注册解析钩子，以恢复未声明依赖的查找（#9618）；在 pnpm 外启动 `node` 或将 `extendNodePath` 设为 `false` 时，需要另行处理这些导入。
- 🧪 **TypeScript 解析限制**：TypeScript 使用自己的模块解析器，不查询 `NODE_PATH` 或 Node.js 解析钩子。若已安装包导入了未声明的依赖，即使通过 `pnpm exec` 运行类型检查也可能报 `TS2307`（Cannot find module）；可在 `pnpm-workspace.yaml` 中用 `packageExtensions` 将缺失包加入导入包的 `dependencies`，然后重新运行 `pnpm install`。
- 📦 **当前状态与配置**：全局虚拟存储目前对项目安装默认禁用并标记为实验性，因为部分工具可能无法正确处理符号链接形式的 `node_modules`；需在 `pnpm-workspace.yaml` 中设置 `virtualStoreType: global`，`enableGlobalVirtualStore: true` 与之等价。全局安装（`pnpm add -g`）默认使用该存储，`pnx` 不使用且每个缓存条目保留自己的虚拟存储，未来版本计划对所有安装默认启用。

### [发布 v1.5.0 · rolldown/rolldown · GitHub](https://github.com/rolldown/rolldown/releases/tag/v1.5.0)

Rolldown v1.5.0 是一个小幅版本，重点提升构建速度并降低内存占用，同时稳定内联公共区块、支持 source phase imports，并显著缩小 `import defer` 输出。该版本还包含开发模式 HMR 的破坏性变更及两项弃用，面向使用 Rolldown CLI、Vite 构建和开发服务器的用户。

- ⚡ **性能提升**：相比 v1.4.0，Rolldown CLI 基准构建快 13% 至 20%，峰值内存最多降低 12%；Vite 构建最多快 15%。例如 react-dashboard 从 864 ms 降至 690 ms，three 从 412 ms 降至 358 ms。
- 🧩 **内联区块稳定**：`output.codeSplitting.experimentalInlineCommonChunks` 重命名为 `output.codeSplitting.inlineChunks` 并退出实验状态，小型公共区块会被复制到使用它的文件中以减少页面加载文件数；`inlineChunks.maxDuplicatedSize` 默认设为 50 KiB。
- 🌐 **Source phase imports**：支持通过 `import source` 获取 `.wasm` 文件编译后的 `WebAssembly.Module` 而不立即运行，适用于浏览器、Node.js 和 Cloudflare Workers；动态 `import.source()` 返回 Promise，外部模块也支持该特性。
- 📦 **缩小 import defer 输出**：`import defer` 的输出体积和运行时开销明显降低；在 Cloudflare Workers 的 Hono 应用中，相比普通导入的额外体积从 6% 降到 1% 以下。
- ⚠️ **弃用项**：`output.codeSplitting.experimentalInlineCommonChunks` 已弃用，应改用 `output.codeSplitting.inlineChunks`；`isolatedDeclarationPlugin` 已弃用并由 `rolldown-plugin-dts` 替代，启用时会记录警告，计划在后续小版本移除。
- 🔄 **开发模式破坏性变更**：开发模式改为基于拉取的 HMR 交付和按需编译，相关实现见 #11944；该变更属于 v1.5.0 的 breaking changes，可能影响依赖旧 HMR 行为的开发集成。

### [React Native 0.89 - 默认使用 Swift Package Manager，iPhone Duo 改进，structuredClone 与共享动画后端默认启用 · React Native](https://reactnative.dev/blog/2026/12/09/react-native-0.89)

React Native 0.89 于 2026 年 12 月 9 日发布，重点是将 Swift Package Manager 设为新项目默认、增强 iPhone Duo 支持、把 structuredClone 与 DOMException 作为全局对象、默认启用共享动画后端，并新增 useAppState 与 DevTools 能力；同时继续移除 iOS 和 Android 旧架构 API，升级 Metro、Hermes、React 等依赖，带来多项破坏性变更。

- 🚀 **正式发布**：React Native 0.89 包含 903 个提交和 134 名贡献者，0.86.x 转为不受支持；Expo 项目将在 SDK 59 中获得该版本。
- 📦 **SwiftPM 默认**：macOS 上社区 CLI 创建新项目默认使用 SwiftPM：init 执行 react-native spm add --deintegrate 且不运行 pod install，run-ios 和 build-ios 构建前同步 Swift 包。CocoaPods 仍受支持，可用 --skip-spm 新建；现有项目继续使用 CocoaPods 直到迁移，回退时运行 react-native spm deinit 后再执行 pod install。0.88 项目升级需在 devDependencies 加入同版本 @react-native/community-cli-plugin、运行 react-native spm update 并清理一次构建目录，否则可能报 failed to emit precompiled module。
- 🔧 **SwiftPM 改进**：使用自有 xcconfig 的配置必须 #include 生成文件，目标设置若隐藏 React Native 的值需加入 $(inherited)，spm add 和 spm update 会打印具体修复；spm add --deintegrate 保留 Podfile，而 pod install 会在使用 SwiftPM 的应用上报错；脚手架包定义 RCT_NEW_ARCH_ENABLED=1，并把 resources: 写在 publicHeadersPath: 之前；autolinking 不再因 podspec 未编译的 Swift 文件误报混合 Swift/Objective-C，也不对相同的 spm 字段重复警告；CocoaPods 侧的 spm_dependency 会嵌入 Swift 包动态框架，并支持 embed_frameworks。
- 📱 **iPhone Duo**：ScrollView 和 FlatList 在 contentInsetAdjustmentBehavior="automatic" 下正确处理横向安全区，包括 iPhone Duo rail，大多数列表可移除嵌套 SafeAreaView；但 contentContainerStyle 的内边距在安全区边缘现在作为最小内边距，属于破坏性变化。StatusBar.getVerticalBarEdgeIOS() 与 useVerticalBarEdgeIOS() 返回 leading、trailing 或 null，用于响应垂直栏布局，不是设备检测 API；设备展开为竖屏等未显示垂直栏的场景可能返回 null。
- 🧩 **结构化克隆**：structuredClone 和 DOMException 作为全局对象提供，支持 Date、Map、Set、RegExp、循环引用、ArrayBuffer、DataView、类型化数组、装箱 BigInt 和 Error 子类，但不支持 transfer；同时在不支持时 polyfill Array.prototype.toSorted 与 Array.prototype.toReversed。
- ⚡ **动画后端**：0.85 引入的 Shared Animation Backend 及其 C++ Native Animated 实现默认启用，将 Animated 与 Reanimated 共用的动画更新逻辑移入 React Native 核心。原生驱动现在可动画化尺寸、位置、flex、margin、padding、边框宽度和 gap 等布局属性，也可动画化 Text 内容，整体更新路径更快；升级后需检查动画回归，iOS 上仍引用 RCTNativeAnimatedModule 的库需迁移，且该模块已被移除。
- 💻 **useAppState**：useAppState() 返回 active、background、inactive（仅 iOS 过渡期）或 unknown，并在状态变化时触发重渲染；只做数据刷新等副作用时应使用 AppState.addEventListener，避免额外渲染。
- 🔍 **DevTools**：Performance 面板新增 Frames 轨道和可选 Screenshots 开关，可记录变化帧截图并以胶片条配合帧耗时显示；Network 面板记录 WebSocket 事件；这些能力可供通过 CDP 调试的代理使用。React DevTools 升级到 8，新增 Suspense 面板，可视化每个 <Suspense> 边界、揭示顺序及阻塞 Promise；Expo SDK 59 将切换到核心 Network 面板实现。
- 🛡️ **严格 C++ API**：0.89 为 0.88 引入的 C++ 稳定 API 增加强制执行开关，默认关闭，开启后会对包含稳定 API 之外 React Native C++ 头文件的代码给出构建标记。Android 设置 strictCxxApiEnabled=true；CocoaPods 运行 RN_STRICT_API=1 bundle exec pod install；SwiftPM 运行 RN_STRICT_API=1 npx react-native spm update；iOS 框架作者可设 RN_ALLOW_FRAMEWORKS=1 抑制框架专用 API 警告。公共接口还扩展了 react/renderer umbrella headers 和 ReactNativeVersion.h。
- ⚙️ **Metro 0.88**：Metro 升级到 0.88：无 Watchman 时 Linux/Windows 启动准备打包快约 2.5–3 倍、macOS 约 15%，CI 在 Linux/Windows 开始打包早约 25–35%；每个惰性 import() 的 dev server 内存减少约 95%，惰性包请求快约 2 倍；转换缓存不再依赖检出路径，可在 worktree、CI 和重命名目录间共享；大型包发布 source map 组合至少快 10 倍，Android release 默认启用。"exports" 解析对齐 Node，自定义解析器需把未处理的 metro: specifier 传给 context.resolveRequest。
- 📊 **性能优化**：Android 触摸事件负载改由原生构建，滚动事件通过一次 JNI 调用构建；文本布局缓存和测量优化默认启用，克隆文本节点共享测量结果；TurboModules 的 Android JNI 签名和 iOS 方法签名只查找一次，iOS 从 JS 传字符串到原生更快；display: 'none' 下的提交不再重跑整个 surface 布局；Yoga 移除逐子节点 dynamic_cast 并修复多行换行 flex 容器的二次复杂度；VirtualizedList 和 Animated 插值减少分配。
- 🌐 **运行时与 Web**：Android 支持 Text 的 lineBreak 与 wordBreak 属性，对应 CSS line-break 和 word-break，wordBreak 的 auto-phrase 在 Android 13 及以上启用短语换行；渐变 0–100% 外的色标改为插值而非截断，径向渐变长度色标按水平半径解析；VoiceOver 不再被隐藏文本更新打断，iOS 暴露 AccessibilityInfo.isShowBordersEnabled() 与 showBordersChanged，Android 支持直接进度无障碍操作；View 新增实验性 experimental_onSafeAreaInsetsChange，VirtualizedList 导出 ViewabilityConfig 和 ViewabilityConfigCallbackPair；Hermes 开发模式不再降级 generator、for...of、可选链、空值合并或可选 catch 绑定。
- ⚠️ **破坏性变更**：Android 最低工具链要求为 Gradle 插件的 Kotlin API 2.1，内置 Kotlin 2.3.21，targetSdk 37；React 19.3.0、Hermes 260318099.0.9、NDK r28c、fbjni 0.8.1、Fresco 3.9.0、AndroidX Activity 1.10.1。API 移除或变更包括 @react-native/assets-registry、TextInput 的 blurOnSubmit（改用 submitBehavior）、View 的 hasTVPreferredFocus、ScrollView 的 unstable_getScrollParent、示例 TurboModule、Android rncore.h、实验性 split-bundle API 和 TimingModule.kt；C++ 的 AccessibilityState::selected 改为 std::optional<bool>，旧 Geometry 头文件移除。
- 🔄 **旧架构清理**：iOS 与 Android 继续移除旧架构：bridgeless 始终启用，移除 Android DefaultNewArchitectureEntryPoint 的 bridgelessEnabled、fabricEnabled、turboModulesEnabled、concurrentReactEnabled 等字段及三参数 load(...)；iOS 移除 RCTBridge 初始化器和按模块访问器、RCTBridgeDelegate sourceURLForBridge:、RCTFabricSurface 的 bridge 初始化器、RCTModuleData、RCTTimingModule、RCTBridge Inspector 分类、RCTCxxBridgeDelegate、RCTProfile systrace API 等。iOS 的 RCTNativeAnimatedModule、RCTRootViewFactoryConfiguration 的 bridgelessEnabled 属性和初始化器也被移除；RCTBridgeModule.h 增加 nullability 注解，constantsToExport 为非 null，Swift 覆盖需声明为 -> [AnyHashable : Any]，+moduleName 变为可选。
- 📦 **工具与依赖**：@react-native/community-cli-plugin 不再从 react-native 自动探测，必须加入 devDependencies；社区 CLI 的平台注册配置从 react-native 包移除，使用 @react-native-community/cli 21.x 无需操作。Babel preset 读取 enableBabelRuntime 和 babelRuntimeModuleName，Metro babel transformer 传递 Metro 的 @babel/runtime。USE_FRAMEWORKS 下 React-cxxreact 头文件安装到框架内 cxxreact/，未调用 install_modules_dependencies 的 Pod 需将 React_cxxreact.framework/Headers 加入 HEADER_SEARCH_PATHS。
- 🗓️ **弃用计划**：unstable_batchedUpdates（0.86 起为 no-op）被弃用，React 会自动批处理更新；Android UIManager 的旧 View 生命周期方法、JavaTurboModule::invokeJavaMethod 的 cachedMethodID 重载被弃用；iOS RCTBridge 的 bundleURL、setRCTTurboModuleRegistry:、bridgeModuleDecorator 及剩余无用的旧架构 API 被弃用，从未发送的 invalidation 通知也被弃用；-[RCTSurfacePresenter addObserver:] 应改用 RCTMountingTransactionObserverCoordinator。

### [发布 v7.1.0 · jasmine/jasmine · GitHub](https://github.com/jasmine/jasmine/releases/tag/v7.1.0)

jasmine 仓库发布 v7.1.0，该版本被标记为 Latest，由 sgravrock 于 12 月 12 日 18:58 发布，对应提交 326a417。页面仅指向 release notes 说明具体变更，并列出 3 个发布资产，所给正文未包含更详细的功能或修复内容。

- 🚀 **版本发布**：jasmine 发布 v7.1.0 并标记为 Latest，由 sgravrock 于 12 月 12 日 18:58 发布，关联提交 `326a417`。
- 📝 **变更说明**：发布页仅提示查看 release notes，正文中没有列出该版本的具体新增功能、修复或破坏性变更。
- 📦 **发布资产**：该发布提供 3 个 Assets，但页面中的资产列表加载失败并提示重新加载，正文未给出各资产名称。
- ⚠️ **页面状态**：标签筛选与资产列表处出现加载错误提示“There was an error while loading”，需要刷新页面才能查看完整内容。

### [发布 v31.3.0 · jsdom/jsdom · GitHub](https://github.com/jsdom/jsdom/releases/tag/v31.3.0)

jsdom v31.3.0 发布，主要变化是移除部分可直接构造的 XPath 接口以匹配浏览器行为，新增 XPath 命名空间解析和 XML 字符引用支持，并带来 DOM 性能优化及多项 iframe、Cookie、遍历器与基础 URL 兼容性修复。

- ⚠️ **XPath API 调整**：移除 `window.XPathException` 以及直接构造 `XPathExpression`、`XPathResult` 的支持；表达式应通过 `document.createExpression()` 编译，结果通过 `document.evaluate()` 或 `expression.evaluate()` 获取。
- 🧩 **命名空间解析**：新增 XPath 命名空间解析器支持，包括 `document.createNSResolver()`；编译表达式时遇到未解析前缀或未知函数会抛出异常。
- 📖 **XML 字符引用**：在具有特定 XHTML 或 MathML doctype 的 XML 文档中，支持 `&ouml;` 等 HTML 命名字符引用。
- ⚡ **性能优化**：提升小文档中 `new JSDOM()` 的性能，优化含大量命名插槽的 shadow DOM 插槽分配，并提升含大量 `@scope` 规则时 `getComputedStyle()` 的性能。
- 🐛 **XPath 行为修复**：修复 XML 名称大小写敏感、无参数 `name()` 与 `local-name()`、多个谓词等 XPath 问题；例如 `//div[@class='sub'][1]` 现在会选择每个父节点下的首个匹配 `div`。
- 🛡️ **Cookie 前缀校验**：修复 Cookie 处理，确保无论大小写如何都强制执行 `__Host-` 和 `__Secure-` 前缀限制。
- 🔄 **iframe 清理**：移除 `<iframe>` 后，`iframe.contentWindow` 和 `iframe.contentDocument` 立即可返回 `null`；子窗口的 `parent`、`top`、`frameElement` 也会变为 `null`。
- 🔗 **基础 URL 与来源**：`about:blank` frame 会保留创建时继承的基础 URL，即使 URL 带查询或片段也继承父页面来源；`document.cloneNode()` 即使在浅克隆时也会保留文档基础 URL。
- 🧩 **节点规范化**：`node.normalize()` 合并文本节点时保留活动 Range 边界，并将每次合并通知 mutation observers；已规范化的子树不再产生变更记录。
- 🔍 **遍历器修复**：修复 XPath iterators 在文本节点或已分离子树发生变化后未失效的问题，并修复 `NodeIterator` 在当前节点被移除时跳过剩余 `template.content` 或已 adopted 子树的问题。
- 🧪 **其他兼容修复**：启用 `runScripts` 时，`date.toTemporalInstant()` 返回窗口 realm 的 instant；`URLSearchParams` 构造函数不再读取输入的 `Symbol.iterator` 属性两次。

### [发布 v81.0.0 · sindresorhus/eslint-plugin-unicorn · GitHub](https://github.com/sindresorhus/eslint-plugin-unicorn/releases/tag/v81.0.0)

eslint-plugin-unicorn v81.0.0 已发布，包含一项破坏性变更、多条新规则，以及性能、编辑器体验和规则行为改进；升级后部分 TypeScript 代码可能触发新的 `no-null` 报告，同时编辑器场景和多种规则误报得到改善。

- 🚀 **正式发布**：sindresorhus 发布 eslint-plugin-unicorn v81.0.0，包含破坏性变更、新规则和多组改进，面向使用该 ESLint 插件的项目。
- ⚠️ **破坏性变更**：`no-null` 现在会报告 `null` 类型，例如 TypeScript 中的 `string | null`，并建议改用 `undefined`；升级后可能看到新报告。
- 🧩 **新增规则**：新增规则包括 `no-two-element-array-literal-loop`、`no-caught-error-message-rewrite`、`prefer-map-get`、`prefer-named-character-references`、`prefer-string-coercion`、`no-adjacent-block-comments` 和 `no-magic-escape-sequences` 等。
- 🔄 **重载与编辑器**：修复加载器多次执行插件模块时的重复报告，并读取两次 lint 之间的 `package.json` 变化，使编辑器无需重启 ESLint。
- ⚡ **性能与配置**：提升性能；`custom-error-definition` 新增 `checkNamePlacement` 选项；`no-missing-local-resource` 新增 `ignore` 选项并跳过项目外路径；`no-useless-spread` 新增 `checkConditionalPushSpreads` 选项。
- 🧪 **规则增强**：`custom-error-definition` 支持静态块中的原型名称；`filename-case` 允许 `CLAUDE.md`、`Cargo.toml`、`CODEOWNERS` 和 `.github/ISSUE_TEMPLATE` 等保留文件名或目录，并保留 `__tests__` 这类前导下划线名称的尾部下划线。
- 🔍 **误报修复**：修复 `no-late-current-target-access` 和 `no-late-event-control` 在 Svelte 中的误报；`no-invalid-argument-count` 遵循 TypeScript 可调用签名并修复读取 `arguments` 的函数处理；`no-computed-property-existence-check` 忽略 `flags[key] = !flags[key]` 这类切换写法。
- 🛠️ **自动修复**：`no-useless-coercion` 自动修复冗余 `!!`；`no-useless-boolean-cast` 报告数组谓词中的 `!!`；`prefer-default-parameters` 在类型信息可用时自动修复，并支持 `undefined` 检查、三元表达式、导入、`this` 和属性等更多回退形式。
- 🎨 **更多规则改进**：`prefer-modern-dom-apis` 建议用 `prepend()` 和 `append()` 替换 `insertBefore()`；`no-unnecessary-default-arguments` 检查 JSX props；`no-manually-wrapped-comments` 处理更多情况并对不确定合并提供建议；`prefer-minimal-ternary` 支持带剩余参数的函数调用。
- 🛡️ **兼容与保守处理**：`no-useless-undefined` 保留 `undefined` 在控制台输出、参数默认值和带类型代码中的有意义用法；`no-unsafe-string-replacement` 改进回调与接收者检测；`better-dom-traversing` 跳过非 DOM 接收者；`no-unnecessary-array-flat-map` 识别数组接口并跳过类型不兼容的接收者。

### [多返回值，无需装箱 · Programming should be enjoyable](https://jnkr.tech/blog/unboxed-multiple-returns)

这篇技术文章介绍一种在特定场景下避免多返回值装箱的性能优化：采用 continuation-passing style，把回调的返回值改为调用 `step` 或 `end` 延续函数，让回调直接更新高阶函数的局部状态，并在多次迭代中复用这些闭包函数，从而消除每一步的临时对象分配。作者以 TypeScript 的 `unfold` 为例，给出适用条件、类型安全讨论和 Node.js 基准测试结果。

- 🎯 **装箱问题**：`unfold` 的每一步都通过返回 `{seed, result}` 对象传递新种子和结果，对象随后被解构并丢弃，在大型数组上产生显著 GC 压力；该优化适用于回调被反复调用、高阶函数依赖其返回值且内部使用可变状态的场景。
- 🧩 **核心机制**：`unfoldUnboxed` 将回调改为接收 `step(seed, result)` 和 `end()` 两个延续函数；它们通过闭包直接修改 `results`、`currentSeed` 和 `isDone`，循环中只执行 `fn(currentSeed, step, end)`，本质上是一次 CPS 转换。
- 🔄 **复用收益**：每次 `unfoldUnboxed` 调用只需创建两个闭包函数，并在所有迭代中复用；用固定数量的函数分配替代每步对象装箱，换来线性加速，本例还消除了 `unfold` 与回调之间重复的条件判断。
- 🛡️ **类型约束**：`fn` 签名中的泛型 `T` 强制回调只能通过调用延续函数获得返回值，防止忘记调用而返回 `undefined`；但类型系统无法阻止多次调用 `step`，作者认为线性类型可进一步保证安全，Scott 编码可推广到更复杂的代数数据类型。
- ⚠️ **适用限制**：该接口依赖 higher-rank polymorphism，即类型参数 `T` 在 `fn` 的签名内部引入，并非所有主流语言都支持；作者强调场景高度特定，JavaScript 不适合 CPU 密集任务，其他语言也可用栈分配元组或结构体避免装箱。
- 📊 **基准结果**：在 Node.js 26.15.0 上，对 1000 组随机数据各运行 10 次并统计 30 组：装箱版均值 147.9ms、中位数 144.8ms、标准差 7.58ms；非装箱版均值 111.4ms、中位数 111.5ms、标准差 3.89ms，装箱版慢 1.29 倍且波动更大。
- 💡 **技术意义**：文章展示了 CPS 可以用于运行时性能优化，也给出了 higher-rank 类型在 Church 编码之外的一种应用；作者同时指出类似技术可能已有先例，并邀请读者提供相关资源。

### [我们在 3 个月内将 Git 扩展到 4000 万个仓库中学到的经验 | Cloudflare Blog](https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/#rewriting-our-git-engine-from-zig-to-typescript)

Cloudflare Artifacts 在 90 天内规模增长约 5 倍至超过 4000 万个仓库，并正式面向所有 Cloudflare 客户（含免费层）GA。文章介绍其面向按需创建、短生命周期仓库的架构：每个仓库由独立 Durable Object 承载并使用内嵌 SQLite 存储 Git 对象，同时将 Git 引擎从 Zig/WASM 重写为流式 TypeScript 实现，并新增本地开发与 shallow fork 能力。

- 📈 **规模增长**：Artifacts 在 90 天内增长约 5 倍至超过 4000 万个仓库，每天新建超过 50 万个、峰值达 75 万个，月处理约 15 亿次操作；仓库中位大小约 120 KB，平台每天 fork 超过 6 万次。
- ⚡ **访问方式变化**：直接 API 与 Workers binding 读取（`readFile`、`readTree`、`readCommit`）自 9 月初增长超过 200 倍，达到每天 3000 多万次、p50 约 42 ms，使用账户数已超过 `git pull`；按月签发的仓库范围短期令牌达数亿个，认证成为第二繁忙操作。
- 🧩 **仓库架构**：每个仓库由独立的 Durable Object 承载，拥有单线程计算和内嵌 SQLite，可按名称从 Cloudflare 全球网络寻址；空闲时仅产生存储成本，仓库间计算与存储隔离，单线程顺序处理写入，无需独立锁服务，并可通过 namespace 固定实现欧盟或美国数据驻留。
- ⚙️ **Git 存储与流式推送**：SQLite 同时保存原始压缩 Git 对象和提交、目录树、历史记录等结构化表；Git 客户端可正常 clone/push，直接 API 可查询 SQL 表。大推送按 packfile 流式解析、校验并分批写入，进行中的行先隐藏，完成后分批标记为可见，避免复制文件数据。
- 🔄 **引擎重写**：Git 引擎 `gitty` 从 Zig 编译为约 100 KB WebAssembly，重写为面向端到端流式的 TypeScript 引擎 `gitty-js`，以适配 Durable Objects 的 128 MB 内存限制并统一语言栈；新引擎通过 Web Streams 分块处理推送和 clone，使用 `AsyncLocalStorage` 跟踪暂存 ID，并通过 feature flag 与旧引擎并行滚动，无需数据迁移。
- 🛠️ **本地开发**：现可在本地创建仓库、通过 HTTPS 导入 Git 仓库、签发仓库令牌并用 Git clone/push；本地仓库与已部署仓库隔离，但会发出与生产一致的全生命周期 Artifacts 事件，便于本地测试由 `git push` 等事件驱动的 Workflows。
- 🎯 **Shallow fork**：新增 `shallow fork` API，可将源仓库中某一个提交的目录树复制到空目标仓库，作为不含历史或分支的单个提交；默认保留原作者、提交者和提交信息，也支持自定义提交信息。
- ✅ **正式 GA 与免费层**：Artifacts 已对所有 Cloudflare 客户 GA，免费层包含每天 1000 次操作、100 MB 总存储且单仓库上限 32 MB；付费层为每月前 1 万次操作后每 1000 次 0.15 美元、前 1 GB 后每 GB-月 0.50 美元。仓库数量配额标注为即将推出：免费层最多 1000 个，付费层每月前 10 万个后每个 0.01 美元。

### [Trigger.dev | 面向持久化 AI 智能体的开源平台](https://trigger.dev/?utm_source=fnf&utm_medium=newsletter&utm_campaign=october&utm_term=js-weekly&utm_content=homepage)

Trigger.dev 推出远程 MCP 服务器，将平台能力开放给 AI agents，并提供 142 个工具与可配置权限。其核心定位是面向 TypeScript 的开源 AI agent 与工作流平台，通过长时任务、队列、重试、AI 可观测性和弹性扩缩容，让 durable agents 在刷新、重新部署和崩溃后仍可继续运行，同时支持流式输出、人工介入和自定义运行时。

- 🚀 **远程 MCP 发布**：新远程 MCP 服务器把 Trigger.dev 的完整能力带入 AI agents，提供 142 个工具和可配置权限，面向自主、高效且安全的工作流。
- 🧩 **持久化 AI agent**：Trigger.dev 支持用 TypeScript 构建 durable AI agents，任务可承受刷新、重新部署与崩溃；示例中的 `supportAgent` 将工具声明一次后在 `run()` 中复用，并通过 `needsApproval: true` 在人工审批时暂停且保持运行存活。
- ⚙️ **编排与扩展**：平台可卸载长时异步 AI 任务，支持 autonomous agent、prompt chaining、routing、parallelization、orchestrator 和 evaluator-optimizer 等模式，并提供队列、并发、定时任务、持久化 webhook、等待与批量触发。
- 🔄 **自动重试**：任务可配置 `maxAttempts`、最小/最大超时、`factor` 和 `randomize`；另提供 `catchError()`、`retry.onThrow()`、`retry.fetch()` 与 `trigger.config`。示例中捕获后的错误不会重试，抛出的错误会触发重试。
- 🎨 **实时输出**：Realtime 可展示任务状态与元数据，将任意提供方的 LLM 响应流通过 Realtime API 转发到前端，并提供 React hooks；官方称可无需 API routes 直接向客户端流式输出。
- 🛠️ **运行时自由**：不同于受限运行时，Trigger.dev 允许定制构建过程、产物和最终容器镜像，支持 Python 与 `requirements.txt` 自动安装依赖、Prisma、Puppeteer、esbuild 插件、FFmpeg、`apt-get` 系统包、`additionalPackages`、`audioWaveform` 和自定义构建扩展。
- 📊 **可观测与告警**：提供 LLM/agent observability、日志与追踪、日志搜索、标签、运行过滤、元数据、批量操作、查询、仪表盘和错误视图；新版 Alerts 可通过邮件、Slack 或 webhook 通知运行失败、队列积压和接近限额，并支持自定义指标，还可在单一时间线查看完整 agent 会话。
- 📦 **开源与合规**：Trigger.dev 采用 Apache 2.0 许可证，可查看源码、贡献和自托管，GitHub 星标超过 17k；同时列出 SOC 2 Type II、可用 HIPAA BAA 和 GDPR 合规信息。

### [重新计算我们使用 WebAssembly 的方式](https://sarah.dev/blog/recalculating-how-we-use-webassembly/)

文章于 2026 年 12 月 12 日重新评估 WebAssembly 的使用方式：AI 正在吸收大量工具链与 FFI/绑定摩擦，同时放大对快速、可移植沙箱的需求，使 WASM 从浏览器性能技巧转向跨平台运行时；Wasm 3.0 与 WASI 0.3 补齐关键规范，但其隔离能力仍取决于运行时实现，并需正视线性内存漏洞、TCB 风险和侧信道问题。

- 🧠 **重估契机**：AI 降低了团队面向 WASM 时的编写与工具链成本，并带来执行不可信代码的新需求；生产环境中的调试与可观测性仍然不可或缺。
- 🌐 **跨平台可移植性**：Google 成立了独立于 Chrome 的 WASM @ Google 团队，将 WASM 用于 Sheets 的 WasmGC 计算引擎及内部多平台框架；在低端设备上显著缩短模板物化时间，实现一次编写、编译到可移植目标并免手工调优运行。
- ⚡ **无服务器冷启动**：WASM 模块体积小，可在远低于 1 毫秒内实例化，因此可按请求创建新实例而无需长期保温容器；Fermyon（现属 Akamai）的 Spin 报告约 0.5 毫秒冷启动，而容器函数通常为数百毫秒。
- 📦 **定位与边界**：容器仍适用于完整操作系统和遗留 POSIX 工作负载；WASM 的定位是轻量、可移植的不可信计算。Solomon Hykes 曾判断 WASM 与 WASI 若在 2008 年存在就不需要 Docker。
- 🚀 **规范进展**：Wasm 3.0 已发布，包含 GC、64 位内存和异常；WASI 0.3 已落地，在 Component Model 中提供原生异步支持。生态仍在追赶，但基础已经具备。
- 🛡️ **能力隔离**：WASM 默认提供基于能力的隔离：模块没有文件系统、网络或子进程等环境权限，只能调用宿主显式提供的函数；但沙箱化并不自动等于安全。
- ⚠️ **安全限制**：线性内存并非魔法：C/C++ 缓冲区溢出仍可在其中发生，因为缺少 ASLR 和 guard pages；这通常不能单独逃逸沙箱，却可劫持模块逻辑或破坏回传宿主的数据。运行时本身也是 TCB 风险，如 Wasmtime 2023 年的 Cranelift 代码生成缺陷已修复，共享进程中的 Spectre 侧信道仍需考虑。
- 🧩 **纵深防御**：面向敌意多租户负载，应将 WASM 与操作系统或 microVM 隔离配合使用，并持续修补运行时。
- 🧪 **形式化验证**：由于规范小而明确，形式化验证可行；UCSD 的 WaVe 原型证明可在 WASI hostcall 边界实现形式化隔离且不显著损害性能，Wasmtime 的 Cranelift 编译器验证工作也在推进。
- 🎯 **适用场景**：插件系统、边缘计算、多客户端共享逻辑，以及为代理生成代码提供沙箱，都是重新评估 WASM 的典型场景；几年前放弃它的团队值得再看一次。

### [网络绰绰有余，Paul Ford（Ftrain）](https://ftrain.com/aboard-the-web-is-more-than-enough)

2026 年 10 月 21 日的 The Aboard Newsletter 以 TinyLittleOffice 的意外走红为引子，讨论 Web 浏览器作为应用开发平台的成熟：Web Crypto、WebAssembly、WebGL、Web Audio 等能力已足够支撑复杂应用，而获取这些能力的成本正快速下降。作者认为这会让个人和小团队更容易发布软件并冲击应用商店经济，但也伴随软件开发者价值被重估的混合影响。

- 🚀 **正式发布**：TinyLittleOffice（tinylittleoffice.com）上线，主打将数据存储在 URL 中的办公室套件；因访问量过大导致服务器宕机，CloudFlare 免费套餐被打满，作者绑卡后约有数十万人访问。
- 📈 **社区反响**：项目在 Hacker News 被质疑无意义，在 GitHub 收到功能与修复请求，获 The Register 报道，并短暂进入 Product Hunt 前十；团队表示会继续逐步支持和增强。
- 🧩 **核心机制**：作者构建网页版办公套件的投入约为写一篇长通讯的两倍；浏览器内已有一等安全平台 Web Crypto API、可运行原生速度代码的 Web Assembly、提供高质量 2D/3D 图形的 WebGL、可混音的 Web Audio API，以及处理 PDF 的 PDF.js。
- 🌐 **分发与本地化**：Web 被视为当前最强的分发平台：JavaScript 是完整编程语言，HTML 可表达多数文档能力，TinyLittleOffice 发布 21 种语言（含纽约常见语言 Creole 和 Yiddish）并提供大量无障碍基础设施。
- 💡 **案例**：Simon Willison 的 Web 3D 游戏 Battle Drones 托管在 GitHub，由本人编写并可直接在浏览器运行，支持多人联机和离线；作者称其多人通过音频联机（multiplayer-over-audio）机制可能是 RTS 首创，显示“vibe coded”游戏也可被认真看待。
- 🧭 **复杂度来源**：这些浏览器技术已存在多年但各自庞大，且主要为 Google 等大团队向数十亿用户交付软件而设计，个人开发者曾是次要考虑；如今个人也能做出带声音、可离线运行的 3D 游戏。
- 🛠️ **经济影响**：若能让 100 倍于当前数量的人互相开发软件，可能对科技经济造成巨大冲击，并削弱应用商店经济：用 Web 服务器花约两周、以 0 美元测试想法，比支付应用商店高额成本更有吸引力。
- ⚠️ **混合影响**：软件开发正越来越像写作，而写作长期难以直接变现；软件开发者可能首次面对持续贬值感。但对需要解决流程、整理数据库或提升工业设备价值的企业客户而言，如今几乎可以做任何事，行业最终会重新找到平衡但过程会不同。

### [在我们的 Ember 应用中构建我们想要的 React 未来](https://fin.ai/blog/building-the-react-future-inside-the-ember-app)

Intercom 的 Fin 前端团队在不中断 30 多个产品团队持续交付的前提下，将约 200 万行、已有约 10 年历史的 Ember 应用逐步迁移到 React。团队先定义理想的 React 终态，再采用在 Ember 内嵌入整页 React 路由的改良型 inside-out 方案，通过 React Island、受限的 Bridge 事件和分阶段推广让团队渐进采用；后续借助编码规范与 ADR 的 React skill、PR 审批 Agent 加速迁移，并在重建平台层后完成“the flip”。目前代码库中 React 已超过 Ember，最近一周合并 1,337 个 React PR 与 303 个 Ember PR，几乎所有 PR 由 Agent 编写，审批 Agent 自动批准了 74%。

- 🎯 **迁移目标**：Fin 的 Ember 代码库当时约 200 万行，30 多个产品团队每天向生产环境发布约 45 次。团队设定两个目标：尽量减少对日常交付的干扰，并在迁移过程中边做边学。
- 🧭 **终态优先**：团队没有先把零散 React 组件塞进 Ember，而是先定义“构建良好的 React 应用”应是什么样，再反向设计 Ember 的迁移路径，确保迁移期间写下的代码能在最终的 React-only 应用中复用，避免“the flip”时重写。
- 🧩 **技术栈选择**：设计遵循四条原则：符合 React 习惯、开箱即用、渐进复杂度和更好的开发体验。最终采用 `React Router`、`Lingui`、`TanStack Query`、`Tailwind`、`React Hook Form`、`Vite` 和 `Vitest` 等；用 `TanStack Query` 管理服务端状态，未引入 Redux 或 MobX，并将关键决策记录为一页式 ADR。
- 🔄 **迁移路径**：团队排除了完全重写和大爆炸式迁移，也否定了先搭 React 外壳再嵌入 Ember 的 outside-in 方案，最终选择改良型 inside-out：在 Ember 应用中嵌入完整的 React 页面路由，而不是分散的小组件，从而保留 React Router loaders、共享 `TanStack Query` 缓存和最终架构，减少后续改造。
- 🛠️ **React Island**：最初的 iframe 方案因弹窗和浮层无法越界、`React DevTools` 支持不佳以及 Product Tours 无法识别 iframe 内内容而失败。团队改为将 React 直接挂载到 Ember 页面中的 React Island，并用 Shadow DOM 隔离样式、保持功能隔离、让 React 拥有独立 React Router 而由 Ember 控制 URL，同时支持在 Ember Island 与 React-only 应用中双重挂载。
- 🔗 **Bridge 机制**：React 通过发布订阅式的 Bridge Events 请求 Ember 提供尚未重建设的平台能力，例如通知、付费墙和埋点；Bridge 只保留少量明确事件，避免传递 Ember 状态。每个事件都被视为需要偿还的债务并需团队审批，后来发现清理这些事件对 Agent 而言是机械化的模式匹配工作。
- 📚 **团队推广**：推广分为五阶段：先交付团队自己的首个页面，再引入第一个产品团队，随后由 FX 工程师嵌入支持更多团队并补齐 Surge 设计系统和 Composer 富文本编辑器，之后通过学习中心、教程、文档、Loom、Master.dev 和 React week 实现自助，最后把 React 设为所有净新增工作的默认选项。Bug 修复、小改动、与现有 Ember 页面紧密耦合的功能，以及尚无 React 等价物的 workflows、reports、editor 等复杂区域仍暂留 Ember。
- 🧠 **Agent 赋能**：Claude Code 推出后，团队发现它实现 React 代码明显优于处理 Ember 代码库。团队构建了编码 React 标准并引用 ADR 的 React skill，Team 2x 构建了按同一标准审查改动的 PR 审批 Agent；约 360 名工程师已提交过 React 代码，其中大多数人此前并不了解 React。
- ⚡ **完成 Flip**：在 React 能覆盖大部分需求后，团队重建了通知、toast、命令面板、分析、可观测性等平台层，使原先运行在 Island 中的功能无需改动即可挂载到 React 外壳。团队还用 Agent skill 评估 Ember 功能、规划迁移并验证结果；原本预计最后迁移且最复杂、使用最广泛的 Inbox，反而成为第一个完成 flip 的部分。
- 📊 **当前进展**：2026 年 11 月最后一周，团队合并了 1,337 个 React PR 和 303 个 Ember PR，比例超过 4:1；几乎所有 PR 都由 Agent 编写，PR 审批 Agent 自动批准了 74%。代码库中 React 代码量现已超过 Ember。

### [我们如何让 CI 提速 3 倍 — Glass News](https://glass.ramp.com/news/how-we-made-our-ci-3x-faster)

Glass 将完整 CI 构建从两个月前的 6 分钟降至 1 分 50 秒，仅改动前端的变更可在约 50 秒内完成 lint、类型检查、构建和测试。团队在“不减少检查、不隐藏失败、完整测试仍在合并队列运行”的前提下，通过审计耗时、用 Bun 统一 JavaScript 工具链、优化 jsdom 样式计算与测试分片、按 diff 选择测试、复用后端应用构建并全面并行化，使高频变更的反馈显著加快。

- ⚡ **提速结果**：包含前端和后端的完整构建从 6 分钟降至 1 分 50 秒；仅涉及前端的变更约 50 秒返回结果。由于大部分代码由 Inspect 提交，持续增长的每次变更都在支付 CI 时间成本。
- 🎯 **三项底线**：完整测试套件必须在合并队列中、针对合并结果运行后才可进入 main，按 diff 选测只影响 PR 反馈速度；禁止通过整体重试、放宽超时或跳过测试来隐藏失败；lint 规则和必需检查只能保留或增加。
- 🧭 **先审计瓶颈**：先分析最近 150 次运行，将每个 job 拆成等待、准备和运行时间，并按 p50 与 p95 优先修复最大耗时项；初始发现后端测试约 5 分钟、单个前端测试文件耗时 121 秒且互不依赖的步骤仍串行，第一轮把 6 分钟降至约 3 分钟。
- 📦 **统一到 Bun**：用 `bun fmt`、`bun lint`、`bun check`、`bun test` 取代 oxfmt、oxlint、tsc 和 Vitest。单机耗时分别从 1.75 秒降至 0.17 秒、1.25 秒降至 0.45 秒、4.8 秒降至 1.1 秒；一个前端测试 job 从约 1 分 50 秒降至中位数 42 秒。Bun 读取现有 oxlint 配置并实现 `vitest` 模块，测试保留原导入、mock 和 Testing Library；所需测试功能和 linter 仍属预发布版，因此精确锁定版本，安装和构建仍用稳定版。
- 🧩 **jsdom 样式优化**：单机约 4,600 个测试从 Vitest 的 4 分 48 秒降到 `bun test` 的 3 分 17 秒，性能分析显示约一半测试时间用于 jsdom 计算样式。补丁跳过不可能匹配的规则并按目标键索引规则；每个选择器形状都与未修补 jsdom 对比测试。该补丁将单机套件降至 2 分 37 秒，CPU 时间从 72 分钟降至 34 分钟，并使四个 CI 分片达到约 42 秒。
- 🐛 **快测试暴露问题**：少数测试只因旧 runner 较慢而通过，它们在上一个测试的请求到达前就断言状态；换用更快 runner 后失败。团队修复了确实测试行为的用例，并删除其余依赖时序的测试。
- 📊 **按耗时分片**：不再按文件数量或大小分片，而是依据 main 每次完整运行记录的各文件耗时，按最长优先分配到当前最轻分片，使用 `--shard` 和 `--timings`，Python 套件通过 pytest 插件实现。记录自动向新测量值移动一半权重，每次构建固定同一版本记录，并拆分过长测试文件，避免分片跳过或重复执行。
- 🔍 **PR 按 diff 选测**：PR 上通过 `--changed` 跟踪测试文件导入，只运行可到达自合并基点以来改动文件的测试；lockfile、配置文件、补丁、生成的 API 客户端和测试设置等输入变化会触发全量测试，仅改后端时跳过前端测试。main 与合并队列始终跑完整套件，并用故意隐藏真实破坏性变更的方式验证选测会变红。
- ⚙️ **后端复用构建**：Python 测试中，约 266 条路由及其请求响应模型、约 100 个工具 schema 在每个进程只构建一次并交给新应用实例，服务代码不变；`TRUNCATE` 从每测试 45 毫秒改为约 2 毫秒的逐表删除语句，测试中关闭 telemetry writer。后端测试 job 在分片优化前从 150 秒降至约 100 秒，当前中位数为 44 秒。
- 🔄 **全面并行**：lint、类型检查、构建和测试同时启动，数据库在依赖安装期间启动，小型检查合并到一台机器并把释放的机器用于测试分片；两个测试套件共享固定机器池，按最慢分片结束时间调配。pre-push hook 在本地数秒内运行格式、lint 和类型检查，因为 hook 不会被 agent 跳过。
- 🛠️ **防止回退**：任何 job 超过预算即失败；Inspect 每天自动审计流水线漂移并提交修复 PR。团队建议先审计再并行化、尽量统一工具、新旧工具并排验证、按时间自动更新分片记录、先拆分最慢测试文件再增加机器，并以真实前后数据逐个小 PR 推进。

### [Google Tag Manager 是否拖慢了你的网站？ - Web Performance Calendar](https://calendar.perfplanet.com/2026/is-google-tag-manager-slowing-down-your-website/)

Web Performance Calendar 2026 年的一篇文章讨论了 Google Tag Manager（GTM）是否拖慢网站。作者认为开发者与分析师都只说对了一半：GTM 虽异步下载，但执行时仍占用浏览器主线程，可能在页面加载和用户交互阶段推高 INP；真正的问题在于容器内失控的复杂度以及团队协作不足，而不是 GTM 本身。

- 🧩 **核心机制**：GTM 异步下载不会阻塞页面加载，但下载完成后仍需在主线程上依次执行变量、触发器并触发标签；这可能延长 Input delay 和 Processing duration，从而恶化 Core Web Vitals 中的 INP。
- 🔍 **评估阈值**：可先检查容器中的标签、变量和触发器数量，任一超过 60 通常意味着有优化空间；建议在 Chrome DevTools 的 Performance Timeline 中限制 CPU 后测量。容器启动在 150 ms 内较快，单次点击中 GTM 执行超过 40 ms 就占去 INP 总预算的五分之一。
- 🛠️ **清理容器**：长期演进的容器会积累无人使用的“死”标签和变量。建议至少每六个月审计一次，并维护文档，明确每项数据的用途、负责人，以及属于临时测试还是持续测量。
- ⚙️ **变量只读一次**：Custom JavaScript 变量或 Custom HTML 标签中每出现一次 `{{property}}`，就会产生一次读取；GTM 按字符串查找所有出现位置，不考虑 JavaScript 条件。可把宏在代码开头保存为变量，避免重复读取并提升可读性。
- 💡 **避免动态计算静态值**：设备类型、屏幕分辨率或 UTM 参数等在一次访问中不会变化，却可能在多个触发器中反复求值。例如 `isWebView` 函数绑定 10 个触发器就会执行 10 次；应在前端完成检测，经 `dataLayer` 传入，再在各处使用静态变量。
- 📈 **优化收益**：作者称过去一年在 PageSpeed.ONE 的优化实践中，仅优化 GTM 就可把“良好”页面浏览占比提高 4% 至 20%，大型网站平均提升 10%，且不影响被跟踪的数据样本。结论是无需删除 GTM，而应减少失控复杂度并加强开发与分析团队协作。

### [我们为什么制作 TSDoc（以及如何制作） - YouTube](https://www.youtube.com/watch?v=sHtlMHSTwl0)

提供的正文仅包含 YouTube 網站頁尾的導覽連結與版權資訊，未包含任何文章主體、產品發布、功能更新或技術說明，因此無法整理出具體的技術週刊內容。

- 📝 **頁尾導覽**：內容為新聞中心、版權、聯絡我們、創作者、刊登廣告、開發人員、條款、私隱、政策及安全、YouTube 的運作方式等網站連結，屬於頁面導覽區而非報導正文。
- 🧪 **測試入口**：頁尾列出「測試新功能」連結，但未說明任何具體實驗功能、適用對象或推出時程。
- 🔑 **版權標示**：頁尾標示「© 2026 Google LLC」，僅為版權聲明，未提供可引用的版本或技術細節。

### [我如何让 Immer 快 2 倍：性能优化实践 – Mark Erikson | ZurichJS Conf 2026 - YouTube](https://www.youtube.com/watch?v=57BCzwEHIfU)

用户提供的正文并非文章，而是 YouTube 页脚导航内容，主要包含新闻中心、版权、联系、创作者、广告、开发者、条款、隐私、政策与安全、YouTube 的运作方式及测试新功能等入口，并标注版权归 2026 Google LLC 所有；其中没有可供提炼的技术新闻或产品发布信息。

- 🧭 **页脚导航**：内容为 YouTube 网站页脚链接，包含新闻中心、联络我们、创作者、刊登广告和开发人员等入口，未包含具体报道正文。
- 🏢 **版权信息**：页脚标注版权为 2026 Google LLC。
- 🛡️ **条款与政策**：提供条款、私隐、政策及安全等法律与平台规则入口。
- 🧪 **测试入口**：包含「测试新功能」链接，但正文未说明具体测试内容或功能状态。

### [GitHub - immerjs/immer：通过修改当前状态来创建下一个不可变状态 · GitHub](https://github.com/immerjs/immer)

Immer 是一个用于创建不可变状态树的 JavaScript 库，核心理念是通过直接修改当前状态来生成下一份不可变状态，从而简化 reducer、Redux 和状态树场景中的不可变更新。仓库页面集中展示项目定位、社区数据、开源荣誉、在线贡献流程、文档与发布入口，以及许可证和社区支持信息。

- 🧩 **核心定位**：Immer 的 About 描述为 Create the next immutable state by mutating the current one，主题覆盖 immutable、reducer、redux 和 state-tree，面向需要以可变写法维护不可变状态的 JavaScript 状态管理场景。
- 📊 **项目规模**：GitHub 页面显示该项目获得 29.0k stars、146 watching、927 forks，并累计 1,647 commits；默认分支为 main。
- 🎯 **开源荣誉**：项目在 2019 年获得 React 开源奖的“Breakthrough of the year”和 JavaScript 开源奖的“Most impactful contribution”。
- 🛠️ **在线贡献**：项目提供 Gitpod 一键在线开发环境，可自动克隆 immer 仓库、安装依赖并运行 `yarn run start`，便于直接开始编码。
- 📚 **文档与发布**：包文档托管在 `https://immerjs.github.io/immer/`，发布说明位于 GitHub Releases，仓库还提供 readme、MIT license 和 Security policy。
- 🔗 **社区支持**：项目通过 Open Collective 接受支持，地址为 `https://opencollective.com/immer`。

### [新闻：免费证明](https://elm-lang.org/news/proofs-for-free)

总结失败：模型未返回符合格式的摘要。

### [为什么我们将 Kody 从 Remix 3 迁移到 TanStack Start | Kody Blog](https://kody.codes/blog/why-we-moved-kody-from-remix-3-to-tanstack-start)

Kody 将整个 Web 应用从 Remix 3 迁移到 TanStack Start、Router、Query 和 Redact，核心原因是 Remix 3 没有客户端路由，团队为此意外维护了约 4,600 行自建导航层，同时 mutation 后数据不会自动刷新；迁移由 TanStack 作者 Tanner Linsley 提议并主导，先以仅限两人的生产 opt-in 验证，于 2026 年 10 月 17 日合并，事后基准显示服务端性能和 Lighthouse 明显改善，但 Redact 在慢 CPU 下的导航开销成为明确短板。

- 🧩 **自建路由层**：Remix 3 缺少客户端路由，Kody 自建了 SSR 加水合 SPA 的导航层；到 10 月 12 日该层已扩展为 19 个文件约 4,600 行，主客户端路由文件 1,298 行。5 月 1 日至 10 月 12 日共有 117 次提交、114 个 PR 触及这 19 个文件，其中 38 个 PR 专门处理滚动恢复、SPA 导航、加载闪烁、head 同步、预取和 Navigation API 等客户端导航行为。
- 🐛 **数据刷新**：Remix 3 在 mutation 后不会自动刷新数据，每次都需要重新判断要重新获取哪些数据，导致空 secrets 列表、退出登录后导航仍显示已登录等问题；迁移后由 Query 接管服务端状态，使 mutation 后的数据正确性成为默认行为。
- 🧪 **验证与灰度**：Tanner Linsley 构建了完整候选应用和私有对比 harness，覆盖构建测量、Lighthouse、边缘计时、导航、会话浸泡、视频捕获、安全与登出隔离探测，并配有书面决策协议。生产切换通过 `__Host-kody_start` cookie 和稳定 person ID 仅允许 Tanner 与作者两人 opt-in，候选 worker 没有公开预览 URL 和 cron 任务。
- ⚙️ **Redact 机制**：Redact 是 `@tanstack/redact` 0.1.4，定位为 React API 的最小兼容替代，其 dist 代码不导入 `react`。Vite 插件在构建时将 `react`、JSX runtime、`react-dom`、`scheduler` 和 `use-sync-external-store` 别名到 Redact，应用源码仍从 `react` 导入并保留 `@types/react`，CI 检查客户端和服务端 bundle 包含 Redact 源码且不含 `react`、`react-dom`、`scheduler` 源码。
- 📦 **迁移规模**：迁移 PR `#3561` 于 10 月 12 日开出、10 月 17 日合并，包含 394 次提交、2,288 个文件、+193,354/-156,609 行。Start 文件路由替代手写路由，Query 接管服务端状态，server functions 替代后端 router 的 loader，删除 763 行后端 router，旧路由表变为 551 行显式类型化 URL builder；worker fleet、认证 API、OAuth/OIDC、MCP、WebSocket、包托管和 REST API worker 均保留。
- 🛡️ **上线后修复**：合并后未回滚，但出现部署偏斜：旧标签页请求已不存在的 route chunk、旧客户端调用已移除的端点、旧标签页收到新 loader 数据形状并导致 `/blog` 崩溃；修复包括 chunk 导入失败时一次性 reload（`#4021`）和保留哈希资源 7 天。Redact 下还出现 Emotion SSR 样式、浏览器扩展修改 `theme-color` 和 Safari 特性导致的 hydration mismatch，并通过组件栈增强错误定位。
- 📊 **性能结果**：事后从 git 重建的本地 `workerd` 基准显示：每次导航加载闪烁从 0.14 次降为 0，origin worker 启动 CPU 从 111 ms 降至 44.5 ms，`/` 暖 TTFB 从 37.9 ms 降至 10.3 ms，移动 Lighthouse 性能从 75 升至 98、LCP 从 5.29 s 降至 1.15 s，`/account` 冷加载客户端 JS 从 367 KB gzip 降至 273 KB；但 `/` 从 181 KB 增至 258 KB，整体构建从 697 KB 增至 996 KB，Redact 相比 React 节省约 48 KB gzip 客户端 JS。
- ⚠️ **慢 CPU 短板**：正常 CPU 下 Remix 3 与已上线 Start 的导航差异在噪声范围内，但 Redact 相比 React 每导航约慢 34 ms；4 倍 CPU 降速时，Redact 相比 React 每导航增加约 182 ms（95% CI 110–243 ms），而 Remix 3 对 Start+React 仍在噪声范围内。
- 🔍 **基准限制**：基准使用本地 `workerd` 而非 Cloudflare 边缘，没有真实网络延迟；Lighthouse 为 localhost 实验室数据，种子数据规模很小；方案 B 和 C 每次导航中位发出 5 个请求，方案 A 为 2 个，因此导航计时同时比较了数据策略。Start 缺少少量 Remix 3 路由，并新增 37 个旧重定向别名；这些数字是决策后补测，不构成决策依据。
- 🛠️ **清理与经验**：合并次日删除约 10,900 行对比 harness，并将 Redact 构建检查移入 CI；从合并到最后一个持有生产密钥的临时 worker 删除共 29 天，24 个候选和路由 worker 于 11 月 15 日删除，11 月 16 日盘点确认无残留。作者建议观察 agent 是否在重建框架功能，以定性判断为主、数字作护栏并保留测量数据，提前准备部署偏斜恢复，大改动指定单一负责人并预留清理预算。

### [fast-justify](https://fast-justify.aidenybai.com/)

当前消息未包含文章正文，因此无法整理技术周刊摘要；请补充正文后可生成涵盖事件、核心变化及其意义的摘要。

- ⚠️ **缺少正文**：未收到可供整理的文章正文，无法提取版本、技术机制、限制或示例等要点。

### [GitHub - aidenybai/fast-justify：面向网页的快速段落两端对齐 · GitHub](https://github.com/aidenybai/fast-justify)

fast-justify 是一个面向 Web 的段落两端对齐工具，借鉴 TeX 的 Knuth-Plass 算法一次性为整段选择断行，并返回每行的 wordSpacing、letterSpacing 等样式，以缓解 text-align: justify 逐行排版造成的间距不均。它提供浏览器端的 prepare/breakLines 与服务端的 renderStatic/compileStatic API，支持连字符、光学边距和字距调整，但当前只面向从左到右、以空格分词的文本。

- 🧩 **核心机制**：与浏览器逐行决策不同，fast-justify 用 Knuth-Plass 算法联合选择段内所有断行；prepare 对每个不同文本和样式调用一次测量回调，breakLines 按给定宽度返回 lines，每行包含可供 CSS 使用的 wordSpacing 和 letterSpacing，负值表示收紧，最后一行不拉伸。
- 🛠️ **基本用法**：通过 npm install fast-justify 安装。浏览器端可用 canvas measureText 测量，准备文本后按容器宽度调用 breakLines，将每行渲染为 display: block、white-space: nowrap 的 span，并设置 word-spacing、letter-spacing 和 margin-left: -startHang。测量和渲染需使用同一字体，并设置 font-variant-ligatures: none，因为浏览器在 letter-spacing 非零时会丢弃连字。
- 🔍 **兼容与渲染限制**：仅处理从左到右、单词间有空格的文本，不支持双向文本和 CJK 断行。首字下沉需浮动真实元素而非 ::first-letter，因为 Firefox 只绕排第一行；不要使用 initial-letter，Chromium 只影响所在块，Firefox 不支持。带首字下沉的段落应使用浏览器端 breakLines，而不是 renderStatic。
- 🎨 **Drop caps 支持**：首字下沉可将首字作为独立浮动元素，并通过给 breakLines 传入每行一个宽度来处理首字占位；可配合 addHyphenation 处理首词断词。示例用 8 个探针测量各行宽度，并用 ResizeObserver 加 requestAnimationFrame 在列宽或首字尺寸变化时重排；首字跨超过 7 行需增加探针。首字应设置 letter-spacing: 0。
- 🌐 **服务端静态排版**：renderStatic 在指定宽度范围内按 step 求解多组断行并生成纯 CSS 适配 HTML。测量需用 harfbuzzjs 等 shaping 库并匹配 CSS 字体和大小，同时关闭 liga、clig、calt、dlig、hlig 等连字特性；HarfBuzz 读取 TrueType/OpenType 而不支持 WOFF2，缺字形返回 glyph 0 时应抛错。可变字体需设置 wght、opsz 等 CSS 使用的轴，浏览器将 opsz 设为 px 字号。
- ⚙️ **布局选项与行字段**：breakLines 的 mode 默认 balanced、可选 strict；stretch 默认 0.6，shrink 0.25，letterSpacing 0.3，hangPunctuation 1，hangQuotes 0.3，protrusion 1，lastLineFill 0.33，lineCount 可指定行数或 `ragged`。每行提供 wordSpacing、letterSpacing、startHang、endHang、isHyphenated、residual；getLineText 返回行文本，断词时末尾带连字符。
- 📚 **连字符与精细排版**：addHyphenation 支持 fast-justify/english、fast-justify/spanish、fast-justify/galician 等 TeX 模式，并导出 hyphenate 和 createHyphenator(minWordLength, minLeft, minRight)。addOpticalMargins 按词、词尾和连字符返回 start/end 悬垂像素，需在 addHyphenation 后调用。addKerning 用传给 prepare 的测量回调计算空格两侧字距，样式变化时保留与空格同样式一侧的字距。
- 📦 **静态输出体积**：renderStatic 的 HTML 随宽度范围增长；示例中 380 字符段落从 240 到 596px 产生 37 组断行、47 kB HTML 和 4.3 kB gzip，step 为 16 时变为 19 组和 25 kB。范围外或无法适配时退回 text-align: justify，不支持 @scope 的浏览器按纯文本换行；不可断行 run 的标记需 white-space: nowrap。可用 compileStatic/getStaticSpacing 自行生成 HTML，无法适配时 band.lines 为 null。
- 🧪 **错误与开发验证**：InvalidInputError 继承 RangeError，在宽度非有限、测量值为负或选项越界时抛出。工具链需要 Node 26；pnpm test 在 Node 运行，Chromium 测试需执行 pnpm --filter fast-justify test:browser。还可在 22 个固定字体或 Fontsource 的全部 Google 字体上运行一致性测试。项目是 Justice 和 Pretext 的 fork，采用 MIT 许可。

### [tui | 用 TypeScript 编写的终端应用，可编译为原生程序](https://tui-sdk.dev/)

tui 是一个用 TypeScript 编写终端应用的框架，可通过 scriptc 编译成单文件原生可执行程序，也支持在 Node.js 和浏览器中运行。它强调约 2 ms 启动、相比 Node.js 最高 80 倍性能提升和约 2 MB 体积，并面向 agent 提供 MCP 服务器、无终端测试等能力，同时覆盖布局、图像、动画、图表、长列表、游戏、组件、Markdown、输入与 Unicode 等终端 UI 需求。

- 🚀 **安装与构建**：通过 `npm install tui` 安装，使用 `npx skills add vercel-labs/tui` 添加技能；`npx scriptc build app.ts -o app` 可将应用编译为单文件原生可执行程序。
- ⚡ **原生性能**：`scriptc` 生成约 2 MB 原生二进制，启动约 2 ms；官方称相比 Node.js 最高快 80 倍、体积小 50 倍、内存少 20 倍，同一份代码仍可在 Node.js 上运行。
- 🧩 **Agent 与 MCP**：调用 `agentServer` 一行即可让应用成为 MCP 服务器；agent 可列出屏幕内容并按名称操作，无需读取截图，并可通过 `allow` 等配置限制可访问的组件。
- 🧪 **无终端测试**：`createTestApp` 可在没有终端的情况下运行应用，屏幕以文本行返回，每个单元格包含字符和样式；测试可执行 `press`、`click`、`find`，便于 agent 编写和检查终端应用。
- 🔍 **文档与编译覆盖**：文档每页也提供 Markdown，可在地址后加 `.md` 或从 `llms.txt` 开始；`scriptc coverage` 会列出无法编译为原生代码的行及原因。
- 🎨 **终端显示能力**：支持随终端尺寸调整的行列布局、逐像素着色与 kitty/Ghostty 图片、弹簧/过渡/缓动动画、Canvas/盲文点/折线图和 sparklines，并按 Unicode 17 宽度处理宽字符、emoji 序列与组合标记。
- 📦 **长列表与游戏**：可处理百万行列表，过滤耗时每帧数毫秒；游戏能力包括精灵、瓦片地图、碰撞、相机与固定步长。
- 🎯 **组件与交互**：提供 `Listbox`、`Tabs`、`Table`、`Input`、`Dialog` 及遵循同一契约的自定义组件，支持 Markdown 排版、光标下提示组件，以及修饰键、kitty 键盘协议、整段粘贴、点击和滚轮。
- 🔄 **增量渲染**：每帧都会与上一帧比较，只发送发生变化的单元格，以减少终端输出。

### [scriptc | TypeScript 到原生编译器](https://scriptc.dev/)

scriptc 是一个 TypeScript-to-Native 编译器，可将 TypeScript 和 JavaScript 编译成原生可执行文件与 WebAssembly 模块，覆盖 macOS、Linux 和 Windows，产物无需安装 Node.js 即可运行。其流程依赖 TypeScript 类型检查与 LLVM 代码生成，并提供编译覆盖率报告、npm 包内联、交叉编译以及对标 Node.js 的测试验证。

- 🚀 **核心产品**：scriptc 把与 Node.js 上相同的 TypeScript 代码编译为机器码，输出单个可执行文件或 WebAssembly 模块，支持 macOS、Linux、Windows，运行时不需要 Node.js；示例中 `scriptc run fib.ts` 与 `scriptc build fib.ts -o fib` 均输出 832040。
- ⚙️ **三步编译流程**：Step 1 类型检查：TypeScript 编译器按 `tsconfig.json` 检查程序，scriptc 利用检查出的类型为每个值选择原生表示；Step 2 编译：LLVM 为程序及其导入的 npm 包生成机器码，不支持的内容会报告代码、位置和提示；Step 3 发布：产出单一可执行文件或 WebAssembly 模块。
- 📊 **覆盖率报告**：构建前可用 `scriptc coverage` 查看现有程序有多少能编译。报告会解释不支持的部分并给出修复建议；示例 `hello.ts` 显示分析语句 2 条、可静态编译 2 条（100%），标记为 fully static。
- 📦 **npm 包内联**：程序导入的 npm 包会被一起编译进可执行文件，运行时不再读取 `node_modules`。
- 🌐 **交叉编译**：可在同一台机器上构建 Linux、Windows 和 WebAssembly 目标，并为 iOS 和 Android 应用构建静态库。
- 🧪 **对照验证**：测试套件将每个测试程序分别在 Node.js 和编译后的可执行文件下运行，比较两者的输出与退出码；另用 AddressSanitizer 构建检查内存错误。

### [示例 | tui](https://tui-sdk.dev/docs/examples)

tui 展示了一组示例应用：每个应用都是 examples 目录中的单个 TypeScript 文件，可在浏览器中运行，也可用 Node.js 运行，并通过 scriptc 构建为原生可执行文件，覆盖图形渲染、终端交互、数据可视化和 Agent 工作流等场景。

- 🚀 **同一源码多端运行**：每个示例都是 examples 目录中的一个 TypeScript 文件，浏览器、Node.js 和 scriptc 构建的原生可执行文件共用同一份代码；例如 fireworks.ts 可通过 node examples/fireworks.ts 运行，或用 npx scriptc build examples/fireworks.ts -o fireworks 构建。
- 🎨 **图形与仿真示例**：Fireworks、koi、shooter、ink、radar、earth、maze、fluid、shader 和 image 等示例覆盖粒子、流体、逐像素光线投射、天气雷达、地球光照、迷宫、光线步进和 Mandelbrot 像素缓冲。
- 📊 **部署与可观测性可视化**：deploy globe 展示六个区域的部署弧线和延迟，rolling deploy 展示九个节点的滚动发布，dashboard、latency ridgeline、trace zoom 和 logs 则分别以实时仪表盘、盲文点山脊图、时间线缩放和可按 status:500 过滤的日志呈现运行数据。
- 🧩 **终端 UI 组件**：components.ts 将 Listbox、Tabs、Input、Table 和 Dialog 放在同一屏幕并联动；markdown.ts 流式显示标题、列表、代码块和表格；prompts.ts 展示文本、选择、确认提示及加载动画和进度条。
- 💬 **Agent 与聊天工作流**：assistant.ts 提供流式 Markdown 回答并可输入消息；driven.ts 让 Agent 通过 snapshot 和 act 操作文件选择器；agent-chat.ts 展示工具执行与流式回答；agent.ts 通过 MCP 让 Agent 读取并操作列表应用。
- ⚡ **大规模数据与即时搜索**：Command palette 在 12,480 个文件和命令上每次按键都搜索，million.ts 在百万行日志中追加并即时过滤，logs.ts 支持按 status:500 等条件过滤实时请求日志。
- 🔍 **输入、事件与无障碍细节**：events.ts 逐项展示按键及修饰键、粘贴、点击和滚轮事件及其到达字节；unicode.ts 展示宽字符、emoji 序列、旗帜、键帽和组合标记；table.ts 展示选中行和复制值到剪贴板。
- 🛠️ **更多交互与底层示例**：glide.ts 展示弹簧与过渡动画，motion.ts 包含画布小球、图表、仪表、迷你趋势线和按键持续移动，globe.ts 用盲文点绘制地球与城市间请求弧线，keys.ts 展示不使用 runApp 时的终端与单元格。

### [ClickHouse Managed Postgres | ClickHouse](https://clickhouse.com/campaigns/clickhouse-managed-postgres?utm_medium=sponsored-content&utm_source=javascriptweekly&utm_campaign=2026-12-15_SponsoredLink_Clickhouse)

ClickHouse 推出 ClickHouse Managed Postgres，把面向事务的 Postgres 与面向分析的 ClickHouse 组合为统一数据栈，主打本地 NVMe 存储、原生 CDC 复制和统一查询层。该产品已在 AWS 全面可用，在 GCP 处于 Private Preview，并提供 30 天免费试用及 300 美元额度，适合需要实时与 AI 驱动应用的团队。

- 🚀 **正式发布**：ClickHouse Managed Postgres 在 AWS 上全面可用，在 GCP 上为 Private Preview，提供 30 天免费试用，工作邮箱注册可获 300 美元试用额度。
- ⚡ **NVMe 性能**：Postgres 运行在本地 NVMe 存储上，可消除 EBS 限流与网络抖动，提供微秒级延迟和数百万 IOPS，I/O 密集型负载最高提速 10 倍，并加速 VACUUM、检查点和逻辑复制等操作。
- 🔄 **实时复制与 CDC**：通过 ClickPipes Postgres CDC connector 将数据实时复制到 ClickHouse，支持初始快照和基于 CDC 的增量更新，复制延迟低至数秒，分析速度最高提升 100 倍；后续将提供亚秒级复制延迟，以及基于持续事务复制的可靠复制槽刷新等能力。
- 🔗 **统一查询层**：在 Postgres 中安装 `pg_clickhouse` 扩展即可查询 ClickHouse，无需代理或额外查询层；查询会被透明下推，支持 join、过滤、聚合和函数，目前 22 个 TPC-H 查询中已有 14 个完全下推，提速 60 倍以上；CTE 和窗口函数等下推支持仍在扩展。
- 🛡️ **企业级可靠性**：内置高可用，最多预留两个专用备节点，读副本单独提供以保障可靠性；同时支持自动备份、基于 WAL 归档的按时间点恢复（PITR）、端到端加密和私有网络，基础设施由 Ubicloud 提供。
- 🧩 **开源优先栈**：技术栈为 Postgres 事务、ClickHouse 分析、PeerDB 负责 CDC、`pg_clickhouse` 作为统一查询层，避免供应商锁定，用户保留对数据的完全控制。
- 📈 **生产验证与迁移**：客户案例包括从 Aurora 迁移后将约 8.5 TB 热数据运行在 Postgres 上并获得低延迟，以及将多个多 TB 工作负载从 RDS 和 Aurora 迁移至 ClickHouse Postgres；ClickPipes Postgres CDC 连接器已由数百家企业用于每月迁移数百 TB 数据。

### [GitHub - anomalyco/tear：确定性模拟与基于模型的测试。验证你的代码。 · GitHub](https://github.com/anomalyco/tear)

anomalyco 的 Tear 是面向真实软件并发、状态与协议缺陷的确定性仿真和基于模型的测试工具包：它让真实应用按大量交互顺序执行并检查不变量，同时为 TypeScript、Rust、Swift 提供原生 property-based testing，并支持失败归约、精确重放和回放查看器。

- 🚀 **测试真实应用**：Tear 通过描述用户或客户端可执行的动作，在真实代码上以数千种顺序运行并逐步检查不变量；除 LLM、支付 API 等外部服务外不需要 mock。
- ⚡ **确定性并发**：Tear 可同时执行动作并选择异步任务顺序，使 check-then-act 竞态、丢失更新和重复领取在测试中暴露；它还能作为网络、时钟和调度器，以确定性方式运行客户端与服务端、浏览器与后端、Workers 与 Durable Objects，甚至控制针对真实 MySQL 服务器的语句顺序。
- 🌐 **多语言属性测试**：TypeScript、Rust 和 Swift 共用同一属性测试引擎，可生成输入并检查规则，直接运行在 Bun、Vitest、Jest、node:test、cargo test、Swift Testing 或 XCTest 中。
- 🔍 **失败归约与重放**：失败时 Tear 会将输入或步骤序列缩减到仍能失败的最小形式；每次失败附带绑定测试的重放令牌，属性测试使用 `tpbt2_…`，模型测试使用 `tpbt1_…`，可在任意机器上精确复现直至修复。
- 🎨 **回放查看器**：记录一次运行后可用 `tear view` 逐步查看动作、响应和快照；`tear view --explore` 展示已尝试和未尝试的分支路径。
- 🧠 **Agent 技能**：项目随附 `skills/tear`，教 OpenCode、Claude Code、Codex、Cursor 等编码代理编写测试、运行测试、读取失败并重放；可通过 `npx skills add anomalyco/tear --skill tear -g` 或 `npx -y @anomaly/tear skill` 获取。
- 📦 **TypeScript 安装与运行**：使用 `npm install --save-dev @anomaly/tear` 安装 CLI 及测试导入包，CLI 会自动选择本机原生二进制；npm 启动器需要 Node.js 18+，`tear test` 运行 `*.tear.ts` 模型测试需要 Bun，而属性测试使用项目自己的测试运行器。
- 🛠️ **Rust、Swift 与 Kotlin Host**：Rust 测试作为 binary 使用 `tear-host` 的 `Test` trait 和 `serve_tests`；Swift 通过 SwiftPM 依赖 `TearHost` 与属性测试用的 `TearPBT`，版本标签为 `v<version>`，示例从 `0.3.1` 起；Kotlin 需通过 `includeBuild` 引入未发布的 `hosts/kotlin`，`:tear-host` 要求 JDK 17+ 与 Gradle 8.11+ 且无第三方运行时依赖，`:tear-host-android` 提供 Android/Compose 适配。
- 📱 **移动端拨入模式**：运行在模拟器、仿真器或手机中的应用无法由 Tear 直接启动，宿主改为拨入 loopback TCP：先执行 `tear test --listen 127.0.0.1:<port>`，最多等待 30 秒；Android 使用 `adb reverse` 与 instrumented test，iOS 模拟器可直接访问 Mac 的 loopback，物理设备尚无经过测试的反向隧道命令；iOS 提供 `TearHostApp`、`connectAndServe`、`MainActorTearHostApp`，Android 提供 `TearAndroidHostRunner` 与 `ComposeClockBridge`。
- 🧪 **命令与退出码**：典型流程包括 `tear init` 脚手架、`tear test --plant-bug` 植入缺陷演示、`tear test --replay <token>` 精确复现、`--fixed --runs 200` 固定种子运行、`--record` 录制以及 `--json` 或 `--out <FILE>` 输出；退出码统一为 0 通过、1 失败或反例、2 有界或不确定、3 用法或基础设施错误。
- 📚 **文档与许可**：Tear book 覆盖分层选择、确定性系统、组件、宿主、移动应用、假服务、并发、失败与重放、查看器、三语言属性测试及 CLI 与 API 参考；仓库还包含架构、设计历史、研究、计划、确定性边界原则和贡献者指南，项目采用 MIT 许可。

### [发布 v1.66.0 · microsoft/playwright · GitHub](https://github.com/microsoft/playwright/releases/tag/v1.66.0)

Playwright v1.66.0 发布，围绕测试重试、项目级 Web Server、可见元素定位、浏览器 Profile 连接和 Chromium 录屏增强控制能力，同时引入若干可能要求更新测试与快照的破坏性变更。

- 🚀 **版本发布**：Playwright v1.66.0 已发布，主要变化包括按错误消息配置重试次数、`'deferred'` 重试策略、项目级 Web Server、仅定位可见元素、通过扩展或远程调试连接浏览器 Profile、Chromium MP4 录屏及多项新 API，并包含破坏性变更。
- 🧩 **条件重试规则**：`testConfig.retries`、`testProject.retries` 和 `test.describe.configure()` 的 `retries` 选项现在可接受规则列表，按错误消息设置重试次数；取匹配规则中最大的 `count`，并由最近一次失败尝试决定匹配。示例中默认重试 1 次，匹配 `/Target crashed|worker process exited unexpectedly/` 时提升到 3 次。
- ⚙️ **延迟重试策略**：`testConfig.retryStrategy` 新增 `'deferred'` 值，把重试排队到尚未运行的测试之后；与 `'isolated'` 不同，延迟重试可并行执行，但受配置的 worker 数量上限约束。
- 🌐 **项目级 Web Server**：新增 `testProject.webServer`，仅在选中该项目或其依赖项目时启动服务器；顶层 Web Server 仍会为整轮运行启动。项目服务器在 `globalSetup` 之后启动、`globalTeardown` 之前停止，因此在这两个钩子中不可用；示例使用 `reuseExistingServer: !process.env.CI` 并让 `production` 项目不启动本地服务器。
- 🔍 **仅定位可见元素**：`testOptions.locateOnlyVisible` 使 locator 只查找可见元素，并让 `locator.first()`、`locator.last()` 和 `locator.nth()` 在可见元素中选择；显式可见性过滤优先，默认值为 `false`。
- 🔗 **连接浏览器 Profile**：`browserType.connectOverCDP()` 现支持 `extension://` URL 通过 Playwright Extension 连接，例如 `extension://chrome`；使用 `extension://chrome/Profile 1` 可选择其他 Profile。新增 `remote-debugging://` URL 连接已启用远程调试的浏览器，例如 `remote-debugging://msedge`；两种形式都接受 URL 编码的 `userDataDir` 查询参数以使用非默认用户数据目录。
- 📦 **Chromium MP4 录屏**：`screencast.start()` 在路径以 `.mp4` 结尾时使用 Chromium 内置编码器录制 AV1 视频，无需外部 FFmpeg 进程；MP4 录制仅支持 Chromium，其他浏览器应使用 `.webm` 进行 VP9 录制，且 `quality` 选项不适用于 MP4。
- 🛠️ **浏览器与页面 API**：浏览器连接新增 `launchOptions`，向按连接启动浏览器的服务器传递启动选项（服务器会忽略不允许的选项）；新增 `allowedHosts` 设置浏览器服务器接受的 Host 头值。页面新增 `page.background()`，可在不选中、不置前的情况下打开页面；`page.getByLabel()`、`frame.getByLabel()` 和 `locator.getByLabel()` 支持表单关联自定义元素上的关联标签。
- 📊 **报告与测试信息**：HTML 报告和 Trace Viewer 新增 Blink 模式，可交替显示预期与实际图像以检查截图差异；JUnit reporter 新增 `addFileAttribute` 和 `fileRoot` 选项以在报告中包含测试文件路径；新增 `fullProject.workers` 暴露已解析百分比的 worker 上限，`fullProject.webServer` 以数组暴露项目 Web Server 设置，`testInfo.locks` 列出一个测试声明的锁（含继承锁），但不表示锁当前是否被持有。
- ⚠️ **等待函数与 aria 快照变更**：`locator.waitForFunction()` 现在会等待谓词返回的 Promise 再检查其值：异步谓词解析为 `false` 时继续等待，Promise 拒绝则调用失败。aria 快照会为具有原生 `required` 或 `aria-required="true"` 的控件加入 `[required]`，`<option>` 和 `<optgroup>` 的可访问名称在存在 `label` 属性时改用该属性；AI 模式 aria 快照会尽可能相对文档 base URI 缩短链接 URL，并在 iframe 节点加入 `/baseURI`。
- 🔑 **Cookie 默认路径变更**：通过 `url` 添加的 Cookie 现使用 RFC 6265 默认路径，不再保留末尾斜杠。例如 `https://example.com/api/login` 生成的 Cookie 路径为 `/api` 而非 `/api/`；如需特定作用域，应显式设置 `path` 和 `domain`。
- 🗓️ **浏览器版本与平台支持**：该版本使用 Chromium 160.0.8195.19、Mozilla Firefox 162.0 和 WebKit 27.2，并已针对稳定版 Google Chrome 159 与 Microsoft Edge 159 测试；`npx playwright install chrome` 现可在 Linux arm64 上安装 Google Chrome。

### [GitHub - expo/ibex：无需 JIT 的 TypeScript 虚拟机，Rust 与 TypeScript 可直接共享数据。快速。小巧。CapSec。· GitHub](https://github.com/expo/ibex)

Ibex 是一个默认无 JIT 的 TypeScript 虚拟机，核心特点是 Rust 与 TypeScript 可直接共享数据，定位为嵌入 Rust 项目中的轻量、高性能脚本运行时。它提供从解释执行到原生编译的多级路径，并内置按包粒度的能力安全模型，以及面向编码代理的结构化输出、确定性重放和资源限制等能力。README 还说明了 Linux x86-64 上的实验性可选 JIT、真实应用基准方法及文档入口。

- 🧩 **核心机制**：默认构建无 JIT；Ibex 解释器可直接运行 TS/JS，或编译为紧凑的 `.ibc` 字节码，启动快并支持动态更新，例如 iOS 应用的 OTA 更新。
- ⚡ **编译阶梯**：`--aot` 可将普通 JS/TS 或其热点路径编译为原生机器码，仍运行在同一 VM 和 GC 中；`.ibx.ts` 是严格且静态验证的 TypeScript 子集，直接编译为无 VM、无 GC 的原生代码，平均接近惯用 C 和 Rust 的约 10–20% 以内；最苛刻部分可使用 Rust。
- 🛡️ **能力安全**：核心内置按模块或包授予能力的安全模型。即使 `left-pad` 这类依赖被攻陷，只要未授予环境变量读取和网络请求能力，它就无法窃取并外传数据。
- 🧠 **面向代理**：提供一次性结构化 JSON 输出、精确的 `.ts` 堆栈跟踪、固定时钟与 RNG 的确定性重放、堆检查点与回滚、以确定性 `fuel` 替代墙钟超时，以及严格内存上限控制。
- 🧪 **可选 JIT**：实验性 JIT 仅限 Linux x86-64，需以 `jit` 特性构建 `ibex-cli` 并在进程中通过 `--jit` 选择启用；编译器和 `.ibc` 文件不变，生成的机器码不在形式化验证边界内，`--jit-stats` 可输出原生代码统计。
- 📊 **基准方法**：真实应用套件统计相对 Node（V8）、Bun（JSC）及两者中更快者的执行胜出和持平次数，并单独报告进程时间；Ibex 加载预编译字节码，计时不包含生成字节码的成本，`--warmup 20` 可用于更长运行对比。
- 🎯 **定位与采用**：Ibex 计划成为 Exact 的 JS VM，并已用于其他场景；设计目标是让热路径用 Rust、需要快速迭代的部分用 TypeScript 编写，项目采用 MIT 许可证。

### [jasy - 用 TypeScript 实现的开源 PDF 与 XRechnung / ZUGFeRD 电子发票](https://jasy.dev/)

jasy 发布纯 TypeScript PDF 与电子发票引擎 v1.0.0-rc.1 候选版本，布局、文本整形和 PDF 写入器均为自研，不依赖无头浏览器或 Java，可在 Node 与浏览器中以同一套代码运行。它支持生成 XRechnung、ZUGFeRD 和 Factur-X 电子发票，并按 EN 16931 与 PDF/A-3 规则校验，同时提供 Vue、React、Angular、Nuxt 绑定；这为 TypeScript 生态补上了与 Java、PHP、Python 同类方案对应的电子发票能力，面向德国 2027 年起电子发票强制要求等场景。

- 🚀 **候选版本**：`@jasy/pdf` 发布 `v1.0.0-rc.1`，定位为纯 TypeScript 的 PDF 与电子发票引擎，采用 MIT 许可，安装命令为 `pnpm add @jasy/pdf`。
- 🧩 **自研引擎**：布局、文本整形和 PDF writer 均为团队自研 TypeScript 实现，无 Chromium、无 Java，底层也不依赖 `pdf-lib`；支持真实分页，并在 Node 或浏览器中绘制 PDF。
- 📦 **电子发票**：`@jasy/e-invoice` 接收一个类型化 `Invoice` 对象，输出可读 PDF 与 EN 16931 XML，支持 ZUGFeRD、XRechnung、Factur-X，并可在 CII 或 UBL 间切换；PDF/A-3 可内嵌 XML 或仅输出 XML。德国要求 2027 年起强制使用电子发票，该能力已用于 FH SoftDev 的面包店软件 Ährwerk。
- ✅ **合规校验**：电子发票按 KoSIT 的 EN 16931 业务规则和 veraPDF 的 PDF/A-3b 配置检查；免费校验器可验证任意 ZUGFeRD 或 XRechnung PDF，即使不是 jasy 生成，且不存储文件。
- 🧠 **计算与隐私**：行净额、总额和 VAT 分项由输入数据自动计算，避免重复录入和分差；生成在本地 Node 进程或浏览器中完成，无需上传或外部服务。
- 🎨 **框架绑定**：Vue、React、Angular 和 Nuxt 均有原生风格绑定：Vue 使用组件与 `v-for` 等响应式语法，React 使用 JSX 与 hooks，Angular 提供 `provideJasy()`、`inject(JasyPdf)` 和 `pdfResource()`，Nuxt 提供零配置模块、`usePdf` 与 `definePdfHandler`。
- 🌐 **双运行时**：同一组件树在服务端或浏览器端生成字节一致的 PDF；服务端可运行于 Node、Nitro、Lambda、Workers，浏览器端完全客户端渲染，无需服务器往返且可离线使用。
- 🛡️ **可访问与稳定**：一个标志可输出带标签的 PDF/UA-1 文档并通过 veraPDF 机器检查；同一文档每次渲染得到相同字节，便于归档复现。对比 react-pdf 时称更快、默认 AES-256 加密，并附测量代码。
- 🧭 **后续路线**：路线图包括打开并修改现有 PDF、合并拆分和提取，其中表单读取与填写已上线；数字签名、`measure()` 等布局补全、发票和报告及信件模板、Peppol 等更多电子发票配置，以及自研 bidi 处理以替代 2023 年后未更新的 UAX #9 库；不承诺日期。

### [发布 v11.13.0 - 节日快乐 · highlightjs/highlight.js · GitHub](https://github.com/highlightjs/highlight.js/releases/tag/11.13.0)

highlight.js 发布 v11.13.0，由 65 位贡献者参与，重点包括覆盖 15+ 语法的 ReDoS 安全审计、新增内置 Odin 语法与 13 个第三方语法，以及大量核心语法、主题、文档和构建工具改进。该版本提升了多语言高亮覆盖率与解析安全性，并同步调整了 API、CI 运行环境和贡献流程。

- 🚀 **正式发布**：highlight.js v11.13.0 在 main 分支发布，包含 65 位贡献者的工作成果，主题为节日版本，聚合安全审计、语法扩展、主题更新和工具链调整。
- 🛡️ **ReDoS 安全审计**：对 15+ 语法进行 ReDoS 安全审计，修复 bash、C#、Ruby、Dart、F#、Perl、R、Rust、Scilab、Zephir、JavaScript、TypeScript、QML、Markdown、PowerShell、Stan、XQuery、YAML 等语法的回溯问题，相关 issue 包括 #4582、#4529、#4615、#4616，并将 YAML 键长度限制为 YAML 规定的 1024 字符。
- 🧩 **解析器与 API**：`highlightAll()` 新增可选的 root 作用域；解析器用显式栈替代 mode 的 `Object.create` 链；内联 `deepFreeze` 并移除 `deep-freeze-es6` 依赖。
- 📚 **新增语法**：新增内置 Odin 语法，并加入 13 个第三方语法：Astro、Jai、justfile、Kusto Query Language (KQL)、NLP++、Plumlang、Pug、RQL、SOML、Topaz and Lispex、Typst、Verse 和 Wang。
- 🧪 **核心语法增强**：多项语法获得修复或增强，包括 C++26 关键字与 `#embed`、CSS 类语法中的 cascade layers、View Transition、锚点定位、`@scope` 和容器单位、Python f-string 嵌套替换字段与 doctest、TypeScript 泛型函数声明、Coq 更名为 Rocq 并新增 `rocq` 别名、Tcl 8.6/9.0 命令，以及 Swift 函数和宏调用高亮。
- 🎨 **主题更新**：新增 `ice`、`paper`、`night coder` 和 Tears of the Wild 主题，加入使用 `light-dark(...)` 的自适应 GitHub 主题，并更新 Srcery 调色板。
- 📝 **文档与贡献流程**：Sphinx 文档主题从 ReadTheDocs 切换到 Shibuya，使用 sphinx-design 改版文档首页，新增 AI 辅助贡献政策并链接到文档首页，停止要求贡献者更新 `CHANGES.md`，同时澄清第三方语法托管方式。
- ⚙️ **构建与 CI**：CI 新增 Node 24.x 和 26.x，移除 18.x 和 21.x；未压缩浏览器构建仅在 Node 26 运行；补充可跳过的标记测试，并修补易受攻击的传递依赖及更新依赖。

### [发布 v8.4.0 · ecomfe/vue-echarts · GitHub](https://github.com/ecomfe/vue-echarts/releases/tag/v8.4.0)

ecomfe/vue-echarts 发布 v8.4.0，主要围绕大型响应式数据集与 `#graphic` 更新做性能和内存优化，同时改善交互状态保留与自动适配行为，并修复懒更新、主题切换、图形命令及全局选项重置中的问题。

- 🚀 **正式发布**：vue-echarts v8.4.0 已作为最新版本发布，面向使用 Vue 集成 ECharts 的开发者。
- ⚡ **数据集更新优化**：针对大型响应式数据集降低更新耗时和内存占用；智能更新会复用各系列间未变化的 option 结构，并避免对大数组的值或坐标重复进行 proxy 读取。
- 🎨 **图形更新加速**：当 `#graphic` 树结构稳定时仅处理发生变化的元素；追加元素时可保留现有动画。
- 🔄 **交互状态保留**：在切换系列类型、修改简写图形元素或显式设置 `aria.enabled` 时，更常保留图例选择及其他交互状态。
- 🛠️ **跳过初始缩放**：当图表已适配容器时，跳过不必要的初始 `autoresize`。
- 🐛 **修复懒更新**：修复同一帧前多次更新到达时，`lazyUpdate` 丢弃较早 `#graphic` 更改的问题。
- 🐛 **修复主题切换**：修复使用显式 `update-options` 时，主题变更恢复过期或已移除 `#graphic` 内容的问题。
- 🐛 **修复图形命令**：修复 graphic `$action` 命令后陈旧设置残留的问题；智能更新现在会在下一次快照时应用延迟重建，无需命令触发。
- 🐛 **修复全局选项重置**：修复 `backgroundColor` 等全局选项重置为 `null` 后仍保留旧值的问题。

### [Vue ECharts：Apache ECharts™ 的 Vue.js 组件。](https://vue-echarts.dev/)

总结失败：模型未返回符合格式的摘要。

### [发布 v5.0.3 · honojs/hono · GitHub](https://github.com/honojs/hono/releases/tag/v5.0.3)

Hono 发布 v5.0.3，集中修复两项安全问题并加固静态文件与 SSG 写文件流程：修正 TrieRouter 在带尾斜杠的正则参数路由上漏跑中间件的问题，阻止 validator() 在 Content-Type 含多个媒体类型时跳过校验，同时为 rewriteRequestPath 和符号链接输出增加路径检查，建议受影响用户升级。

- 🛡️ **TrieRouter 中间件修复**：修复受约束正则参数后可匹配 / 且路由带尾斜杠时，TrieRouter 不匹配并导致同路径中间件不运行的问题；默认路由器在这种情况下会回退到 TrieRouter。对应 GHSA-4g8q-x826-x59j。
- 🐛 **validator 校验修复**：修复 validator('json') 或 validator('form') 在 Content-Type 包含多个媒体类型（如请求头发送两次）且校验函数接受空对象时未读取请求体、跳过校验的问题；现在会返回 400。对应 GHSA-j3r2-rrfw-mq2r。
- 📦 **serveStatic 路径加固**：serveStatic() 现在还会检查 rewriteRequestPath 返回路径中的 .. 段和反斜杠；若重写结果故意包含 ..，将返回 404。
- 🔗 **toSSG 符号链接加固**：toSSG() 不再通过输出目录内指向目录外的符号链接写入页面；FileSystemModule 新增可选的 realpath，node:fs/promises 可直接使用，@hono/bun、@hono/deno 和 @hono/ant 适配器将在后续版本传入。
- ✅ **升级建议**：使用上述功能的用户被建议升级到 v5.0.3；该版本包含 5 个提交，并修复已列出的安全公告。

### [发布 v4.13.27 · honojs/hono · GitHub](https://github.com/honojs/hono/releases/tag/v4.13.27)

Hono 发布 v4.13.27，包含 5 项安全修复，涉及 TrieRouter、LinearRouter、app.mount() 与 validator() 的路由匹配和校验行为；使用相关功能的用户应升级。v4 分支将持续仅提供安全修复至 2027 年 4 月底，可通过 npm i hono@latest-4 安装。

- 🛡️ **安全版本**：v4.13.27 由 yusukebe 于 12 月 14 日发布，自 v4.13.26 起包含 87 个提交，修复 5 个 GHSA 安全问题，建议受影响用户升级。
- 🧩 **TrieRouter 尾斜杠匹配**：TrieRouter 未匹配以可匹配 `/` 的正则参数结尾并带尾斜杠的路由，导致与另一条同路径路由共存时中间件未执行；对应 GHSA-4g8q-x826-x59j。
- 🧩 **LinearRouter 最长匹配**：使用 `hono/quick` 或 LinearRouter 时，若正则参数首次匹配短于路径段（如 `json|jsonl`），路由器未尝试更长匹配，导致路由中间件未执行；对应 GHSA-wc4m-2pcm-27j4。
- 🔧 **mount 路径截短**：`app.mount()` 的挂载路径以 `/*` 结尾或为 `*` 时，会转发少一个路径段的路径，影响依赖挂载前缀内路径中间件的应用；对应 GHSA-35wx-x9pq-979x。
- 🧩 **通配符空段处理**：TrieRouter 在路径条件中带独立 `*` 时，`except()` 曾会匹配中间的空路径段；现在与其他路由器及 v5 行为一致，不再匹配空段；对应 GHSA-w7f3-43qv-6mx9。
- ✅ **validator 校验修复**：`validator('json')` 或 `validator('form')` 在 `Content-Type` 包含多个媒体类型且校验函数接受空对象时曾跳过校验；现在此类 `Content-Type` 会返回 `400`；对应 GHSA-j3r2-rrfw-mq2r。
- 🗓️ **v4 维护窗口**：Hono v4 将在 2027 年 4 月底前仅提供安全修复，受影响用户可通过 `npm i hono@latest-4` 安装，详情见 #5707。

### [Node.js — Node.js 27.0.0-alpha.0.3.0（Alpha 版）](https://nodejs.org/en/blog/release/v27.0.0-alpha.0.3.0)

2026-12-09，Node.js 发布 27.0.0-alpha.0.3.0 Alpha，由 @aduh95 发布，包含多项 SEMVER-MINOR 特性：DTLS 1.3 默认启用及 TLS 组与诊断能力、ESM 文本导入解禁、文件系统与 HTTP/HTTP2 增强、实验性 URLPatternList，以及大量安全加固和依赖升级；该版本仍属 Alpha，适合测试验证而非生产部署。

- 🚀 **Alpha 发布**：版本为 Node.js 27.0.0-alpha.0.3.0 (Alpha)，提供 Windows 64/ARM64、macOS、Linux、AIX 等平台的安装包和二进制，并附带源码、SHASUMS 与 PGP 签名。
- 🧩 **ESM 文本导入**：`esm` 取消 `--experimental-import-text` 的实验标志（#67778），文本导入无需再显式启用该标志。
- 🛡️ **TLS/DTLS 能力**：`net` 支持并默认启用 DTLS 1.3（#67837），对 PSK 仅提供 SHA-256 套件，并允许在 `ciphers` 中接受 DTLS 1.3 套件；TLS 新增 `tlsSocket.getNegotiatedGroup()`、`tls.getGroups()` 和 `--tls-groups`。
- 🛡️ **TLS 安全加固**：修复 TLS 会话恢复授权、重协商授权状态、带方括号的 IPv6 服务器身份、无证书上下文 CRL、显式空 CA 列表信任库、无 session ID context 的 PSK 恢复，以及外部会话 SNI 绑定等安全边界问题。
- 📊 **加密诊断与审计**：为加密非对称操作新增 diagnostics channel，并为 TLS 握手和上下文新增诊断通道；文档补充传统与后量子加密使用审计、TLS 后量子密钥交换说明。
- 🌐 **HTTP 与 HTTP/2**：`http` 为 `server.close()` 增加 timeout 选项并新增 `sendingHeaders` 事件；`http2` 兼容请求支持 signal，同时修复响应写入中连接被销毁、无法解析的代理 URL 凭据脱敏、超时与销毁流处理等问题。
- 📦 **文件系统**：`fs` 新增静态 `Stats.isStats()` 方法；超过 `INT32_MAX` 的 mode 改为拒绝而非中止进程，并加固单次往返的读写任务。
- 🔗 **网络能力**：`net` 将 `0.0.0.0/8` 与 `::/128` 纳入 `BlockList.PRIVATE_RANGES`，暴露 pipe 连接的对端名称，并在服务器转移到 worker 时保留 blockList；`BoundSocket` 支持中止信号。
- ⚡ **运行时与报告**：`node --run` 脚本会转发信号；`node_report` 栈包含最后一帧，并新增隐藏内部栈帧的选项；新增接受 `Environment` 的 `MakeCallback()`，并修复 dotenv 空值和缩进注释解析。
- 🧪 **实验与性能**：新增实验性 `URLPatternList`；V8 堆分析支持 `setSampleInterval`；`AsyncLocalStorage.run()` 避免额外帧复制，`CompressionStream` 分块处理不再经过线程池往返。
- 🔑 **权限与审计**：检查 heap snapshot 目标路径；权限审计模式下 DNS 查询不再被拒绝，SQLite 允许在审计模式启用扩展；`permission.has()` 共享快速路径。
- 🐛 **稳定性修复**：修复 HTTP/2 入站 DATA 内存保留和 FileHandle 存活、zlib 写入中调用 `init()`、`TextDecoder` 解码错误后重置、分离的 `MessagePort` 崩溃、超大 SQL 文本中止及 `NodeEventTarget.getMaxListeners()` 等问题。
- 🔄 **依赖更新**：升级 OpenSSL 至 4.1.1，并更新 zlib、simdjson 至 5.4.1、libffi 至 3.8.3、undici 至 8.14.1、llhttp 至 9.5.0、corepack 至 0.37.0 等依赖。

### [甘特图软件 | Frappe Gantt](https://frappe.io/gantt)

Frappe Gantt 是源自 ERPNext 组件的开源 JavaScript 甘特图库，以零依赖和完全免费开源为特点，提供任务拖拽、可配置弹窗、灵活时间线与节假日标记等能力，可通过 npm 安装使用。

- 🚀 **开源定位**：Frappe Gantt 最初作为 ERPNext 的组件，现已定位为通用甘特图解决方案，免费且完全开源。
- 🧩 **核心机制**：该库无任何依赖，支持拖动任务来修改日期、调整进度，并可打开弹窗查看或操作任务。
- 🧭 **时间线视图**：内置 Day、Hour、Year 等常用视图模式，支持通过侧边标题滚动到当天，也可添加自定义视图和操作。
- 🎨 **可配置弹窗**：默认弹窗简洁实用，可通过 API 或直接使用 HTML 定制；示例中移除了进度、调整了日期格式并添加了点击标题触发的操作。
- 🗓️ **节假日处理**：支持以不同颜色标记周末和公共假日，也可将节假日从进度计算和任务中完全忽略。
- 📦 **安装方式**：可通过 npm 安装，命令为 `npm install frappe-gantt`，代码可在 GitHub 查看。

### [用于 Web 应用的 JavaScript UI 组件 | Wijmo](https://developer.mescius.com/wijmo?utm_source=CooperPress&utm_medium=JavaScript-Weekly&utm_campaign=WJ-JSWeekly-Classified-12-26)

Wijmo 发布 2026 v2，重点加入交互式排程、Angular 22 支持和无障碍改进，并推出 MESCIUS MCP Server，让 AI 编程助手可访问文档、API 与代码示例。该版本延续其 TypeScript 构建、零依赖和框架无关的组件库定位，以 `FlexGrid`、`FlexChart`、`FlexMap`、`OLAP` 和输入控件覆盖数据网格、图表、地图、透视分析与仪表盘开发，进一步提升现代前端框架适配、可访问性和 AI 辅助开发效率。

- 🚀 **正式发布**：Wijmo 2026 v2 已发布，新增交互式排程能力，支持使用 Angular 22 构建应用，并改进无障碍体验，面向需要现代前端框架与企业级 UI 组件的开发者。
- 🔑 **AI 开发支持**：MESCIUS MCP Server 让 AI 编程助手可访问 MESCIUS 文档、API 和代码示例，以辅助查询与开发。
- 🧩 **FlexGrid**：`FlexGrid` 是 Wijmo 最受欢迎的组件之一，内置排序、分组、编辑等类 Excel 功能，其余增强能力通过可扩展模型按需提供。
- 📊 **图表与地图**：`FlexChart` 提供 80 多种图表类型，覆盖折线、雷达和金融图表；`FlexMap` 支持基于地理数据创建可定制地图，包括 Bubble、Scatter 和 Choropleth 地图。
- ⚡ **OLAP 分析**：`OLAP` PivotGrid 可在无服务器端依赖的情况下毫秒级处理和聚合数千行数据，支持智能数据解释、保存与加载视图，以及异步处理大量数据。
- 🎨 **输入控件**：输入控件针对不同数据类型优化，支持鼠标或触摸快速录入，包含自动完成、颜色选择器、日期/时间、掩码、菜单和多选等。
- ⚙️ **架构与集成**：组件库使用 TypeScript 构建且零依赖，框架无关，并对 Angular、React、Vue、Web Components、TypeScript 和 ES6 提供支持；页面提供可下载的带源码示例，标注版本 v 5.20262.60。
- 📦 **示例应用**：提供动态销售仪表盘、加密货币应用、地理人口统计仪表盘、实时交易信息、产品库存仪表盘和基于 GeoJSON 的网站会话仪表盘等示例，展示控件组合、跨框架 interops、动态更新及 PDF/Excel 导出。
- 🏢 **授权方式**：Wijmo 按开发者授权，购买后可生成分发密钥部署应用，并附带永久分发许可；商业 OEM 与 SaaS 许可按客户需求定制。

### [如何检测 Shopify Cloudsurf](https://fingerprint.com/blog/how-to-detect-shopify-cloudsurf/?utm_campaign=Classified121526&utm_source=JSWeekly&utm_medium=newsletter)

Fingerprint 在 Bot Detection 中新增对 Shopify Cloudsurf 的命名检测，并能检查其 Web Bot Auth 签名，从而区分已签名流量、未签名冒充者和分析流量，帮助电商站点在允许 Sidekick 等 Shopify 工具工作的同时管理 AI 代理访问；该能力对所有 Bot Detection 客户免费上线，Cloudsurf 也是其 490+ 个已检测机器人和 AI 代理之一。

- 🚀 **正式检测**：Fingerprint 现已检测并命名 Shopify Cloudsurf，该能力对所有 Bot Detection 客户免费上线；Cloudsurf 是 490+ 个已检测机器人和 AI 代理之一，最新扩展新增 361 个。
- 🧩 **代理角色**：Shopify Cloudsurf 是 Shopify 运行的浏览器代理，在云端打开网页，供 Sidekick 及其他 Shopify AI 工具读取并操作，代表商家和购物者；Shopify 表示仅当 Shopify 工具发送请求时才访问页面。
- ⚠️ **识别难点**：Cloudsurf 运行真实浏览器，基础机器人检查可能将其误判为普通访客；它为商家和购物者执行任务，阻断会影响 Sidekick 等工具；user agent 可被冒充，仅检查 UA 无法区分；在 490+ 代理中难以逐个追踪身份，流量易落入未知自动化。
- 🔑 **签名验证**：Cloudsurf 可使用 Web Bot Auth 对请求做密码学签名以证明来自 Shopify，但并非每个请求都签名，且只有执行检查时签名才有用。
- 🔍 **检测响应**：Bot Detection Smart Signal 会返回 Cloudsurf 名称并检查签名，例如 `bot` 为 `good`、`bot_info.category` 为 `ai_agent`、`provider` 为 `Shopify`、`name` 为 `Cloudsurf`、`identity` 为 `signed`、`confidence` 为 `high`；`bot_type` 可单独命名 Cloudsurf，`confidence` 分为 high、medium、low，未签名却声称 Cloudsurf 的流量无法证明来源。
- 🎯 **策略建议**：允许已签名 Cloudsurf 在 Sidekick 等 Shopify 工具需要的页面访问；对声称是 Cloudsurf 但未签名的流量发起质询而非直接封禁，因为 Shopify 不签所有请求；签名验证失败会显示为 spoofed；在分析中过滤 Cloudsurf 页面加载以保留真实用户转化数据。
- ⚡ **研究响应**：Fingerprint 专门研究团队持续监测新机器人和 AI 代理并快速发布检测，Bot Directory 持续更新且允许提交自有机器人；文中举例 Claude Duet 在等候名单开放约两周后被检测命名，Meta Muse 约两周内获得独立标签，ChatGPT Dots 发布当天验证，Grok Bot 停止签名后仍可识别。
- 🛠️ **接入步骤**：创建免费 Fingerprint 账号并在站点添加 Fingerprint JavaScript agent；已有 Bot Detection 无需新安装；随后在响应中查找 Shopify Cloudsurf 并设置流量策略，也可在 Fingerprint playground 查看检测结果。

### [托管的 Laravel、Rust、Rails 和 Python 服务 | Laravel Cloud](https://laravel.com/cloud?utm_source=cooperpress&utm_medium=newsletter&utm_campaign=laravel_launch_dec26&utm_content=js_1215)

Laravel Cloud 面向多语言、多框架应用，提供从代码仓库自动识别构建与运行配置、快速部署、托管资源、PR 预览环境、可观测性、安全合规和弹性伸缩的一体化平台能力。其重点是把应用基础设施的部署、安全与更新自动化，并通过 Cloud CLI 与 MCP 让编码代理直接参与部署、调试和管理，从而减少配置与运维负担。

- 🧩 **框架自动适配**：Laravel Cloud 会从仓库自动检测框架，并配置对应的构建、启动和运行时；覆盖 Laravel、Symfony、Rails、Django、Next.js、Nuxt、Go、Rust 等。
- ⚡ **快速部署**：连接代码仓库后可在 60 秒内完成部署，并支持不限数量的应用、环境和用户。
- 📦 **托管资源**：数据库、缓存、对象存储和 worker 队列不依赖语言或框架；可一键启动数据库、缓存、存储和 WebSockets，并通过 Resend 提供邮件、通过 Model Gateway 提供 AI 能力。
- 🔄 **PR 预览环境**：每个 pull request 自动创建类生产预览环境，合并后自动销毁；预览中可访问 URL 并查看部署日志。
- 🛠️ **自动运维**：基础设施自动部署、安全和更新，无需维护窗口或手动打补丁。
- 🌐 **多区域部署**：可选择美国、加拿大、欧洲和亚太的 9 个区域部署，以贴近用户。
- 📊 **可观测与告警**：仪表盘展示应用日志、用量、指标和请求状态码，无需 SSH；支持按应用配置资源、部署和账单告警，并通过邮件或 Slack 发送。
- 🔑 **安全合规**：自动配置身份与访问控制，启用 DDoS 防护与 WAF、SOC 2/HIPAA/GDPR、SSO 与强制 2FA、自动 SSL。
- ⚙️ **弹性伸缩**：应用、数据库和缓存随流量自动扩缩容，空闲时休眠并以中位 500 ms 唤醒；托管 worker 队列按需自动伸缩且空闲不收费，兼容 Laravel queues、Sidekiq、Celery、Bull 等，并可按预期流量提前预热容量。
- 📈 **计算与成本**：Flex 计算可缩容至零，Pro 保持常开，二者均有内置支出上限；示例中 Flex 每月 4 小时活跃时长起步约 $0.04/月，并可从 Flex 512 MiB 升级到 Pro 32 GiB 而无需迁移。
- 💻 **CLI 与 MCP**：Cloud CLI 与 MCP 服务器支持部署、跟踪日志、运行框架命令，也可由编码代理管理；适配 Copilot、Claude Code、Codex、Cursor、ChatGPT、Warp、Grok、OpenCode 等。

### [Cloudflare CLI (cf) 1.0 现已正式发布 · 更新日志](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/)

2026 年 12 月 8 日，Cloudflare 宣布 `cf` CLI 1.0 正式可用，并将其设为所有新建和现有 Cloudflare 项目的推荐默认 CLI。此次发布以 `cloudflare.config.ts` 类型化配置、基于 API schema 的 2,900 多个命令、Vite/Vite+ 构建链和标准化 Build Output 为核心，同时提供 Wrangler 一键迁移、新版 API 文档及面向编码代理的执行方式。

- 🚀 **正式发布**：`cf` 1.0 已 GA，推荐用于所有新建和现有 Cloudflare 项目；可通过 `npm install --global cf@latest`、`yarn global add cf@latest` 或 `pnpm add --global cf@latest` 安装，已安装 RC 版本的用户可用 `cf self-update` 原地升级。
- 🧩 **统一命令层**：`cf` 从 Cloudflare API schema 直接生成 2,900 多个命令；所有 API 命令把结构化 JSON 写到标准输出，把提示、进度和分页元数据写到标准错误，并提供 `--dry-run` 预览请求，便于交互使用、Shell 管道和编码代理调用。
- 🔍 **命令与文档发现**：可在终端用 `cf cli search "create a DNS record"` 按自然语言查找命令且无需登录，用 `cf schema dns records create` 查看 API 路径、参数和请求体字段，用 `cf docs search` 搜索实时文档，并可将 JSON 直接传给 `jq`。
- 🛠️ **类型化配置**：`cloudflare.config.ts` 可替代 `wrangler.jsonc` 或 `wrangler.toml`：编辑器和代理可做 TypeScript 校验与自动补全；通过 `with { type: "cf-worker" }` 导入入口可获得绑定类型推断；支持真实 TypeScript 逻辑，并用 `mode` 和 `isPreview` 替代重复的 `env` 块。
- ⚡ **Vite 构建链**：`cf` 默认集成 Cloudflare Vite 插件 2.0 与 Vite 8，使用 Rust 实现的 Rolldown 打包器，获得 HMR、自动类型生成和 Vite 生态兼容且不依赖 Wrangler；非 Vite 项目仍用 Wrangler 的 esbuild。`cf init my-worker` 以 Vite+ 脚手架创建项目，`cf init .` 可自动识别支持的框架。
- 📦 **构建产物复用**：`cf build` 将标准化产物写入 `.cloudflare/output/v1/`，`cf deploy`、`cf previews deploy`、`cf workers versions create` 和 `cf workers triggers deploy` 可通过 `--prebuilt` 消费，实现 CI 只构建一次并部署同一产物；上传后保留 Build Output 引用的本地 Container 镜像。
- 🔄 **Wrangler 迁移**：`cf migrate --dry-run` 可预览改动，`cf migrate` 将 Wrangler 配置转换为 `cloudflare.config.ts`，保留 Worker 名称、绑定、资源 ID、路由和触发器，检测到框架时自动完成项目设置，并列出仍需手工处理的步骤。
- 📚 **新版 API 文档**：与 `cf` 1.0 同步推出新版 Cloudflare API 文档，加载更快，并在每个 API 端点旁记录对应的 `cf` CLI 命令。
- ⚠️ **升级破坏性变更**：从 RC 升级时，部署类命令会在 `CLOUDFLARE_ACCOUNT_ID` 与 Build Output 中的 `accountId` 不一致时提前失败；`cf migrate` 改用 `--wrangler-config <PATH>` 且移除 `--bundler`、`--no-install`；`cf init workers` 被移除；`cf update` 更名为 `cf self-update` 并保留隐藏兼容别名；`cf o11y telemetry live-tail/heartbeat` 被移除，改用 `cf observability tail`；多项 API 命令按统一动词和批量约定重命名且无兼容别名。从早期 beta 升级还要求最新 Node.js LTS 或当前活跃版本、Vite 项目使用 `@cloudflare/vite-plugin` 2.0+、Wrangler 构建项目使用 Wrangler 4.163.0+。
- 🛡️ **部署行为改进**：`cf deploy` 在将活跃 Worker 流量切到 100% 前会要求确认，自动化可用 `--force`；省略 `--mode` 时自动加载 Build Output 所记录模式对应的 `.env.<MODE>` 和 `.env.<MODE>.local`；`cf previews deploy --secrets-file` 可随 Preview 部署上传密钥。

### [CSS Wrapped 2026](https://chrome.dev/css-wrapped-2026/)

总结失败：模型未返回符合格式的摘要。

### [npm 将停止使用绕过 2FA 的令牌进行直接发布 - GitHub Changelog](https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/)

npm 宣布将于 2027 年 2 月 28 日终止使用可绕过双因素认证（2FA）的细粒度访问令牌（GAT）进行直接发布，以收紧发布链路的供应链安全。届时 npm 会自动使所有具备直接发布权限的绕过 2FA GAT 过期。受影响的 CI 发布流程需要迁移到可信发布（trusted publishing），或改用分阶段发布（staged publishing）的新令牌由维护者以 2FA 逐次批准；同时，带 2FA 的直接发布方式仍然保留。

- 🛡️ **令牌自动过期**：npm 目标在 2027 年 2 月 28 日结束绕过 2FA 的 GAT 直接发布；变更生效时，npm 会自动让所有具有直接发布权限的绕过 2FA GAT 过期，使用这类令牌的发布流程将无法继续。
- 🔄 **迁移路径**：仍要从 CI 直接发布的流程应切换到 trusted publishing；也可以使用新的绕过 2FA GAT 进行 staged publishing，由维护者在每次发布时通过 2FA 批准；直接发布同时启用 2FA 的方式继续可用。
- 🌐 **路线图与反馈**：npm 在 GitHub Community 提供迁移路线图，用于说明 staged publishing 与 trusted publishing 的后续改进，并供用户反馈迁移中遇到的阻碍。

### [npm 包的可信发布 | npm Docs](https://docs.npmjs.com/trusted-publishers/)

npm 文档介绍基于 OpenID Connect（OIDC）并遵循 OpenSSF Trusted Publishers 规范的可信发布（Trusted Publishing）：包维护者可在 npmjs.com 为包配置受信任的 CI/CD 工作流，让 npm CLI 在发布时用 CI 提供的短期、工作流专属凭证换取 npm 发布令牌，从而无需长期 npm 写入令牌。该机制覆盖 GitHub Actions、GitLab CI/CD 和 CircleCI 的云托管运行器，并可与暂存发布、自动 provenance、dist-tag 管理及更严格的令牌限制配合，降低令牌泄露和滥用的风险。

- 🛡️ **无长期令牌发布**：可信发布通过 OIDC 在 npm 与 CI/CD 提供方之间建立信任关系，仅接受已授权工作流的发布请求；每次发布使用短期、经密码学签名且绑定工作流的令牌，不能提取或复用，同时保留令牌和手动发布等传统认证方式。
- ⚙️ **版本与支持范围**：需要 npm CLI 11.5.1 或更高版本、Node 22.14.0 或更高版本；当前支持 GitHub Actions（GitHub 托管运行器）、GitLab CI/CD（GitLab.com 共享运行器）和 CircleCI Cloud，自托管运行器尚不支持但计划支持。
- 🧩 **自动认证顺序**：npm CLI 会自动检测 OIDC 环境并优先用其认证，失败后再回退到传统令牌；GitHub Actions 需为工作流授予 `id-token: write`，GitLab 需将 `id_tokens` 的 `aud` 设为 `npm:registry.npmjs.org`，CircleCI 则通过 `NPM_ID_TOKEN` 传入 OIDC 令牌并由 CLI 自动换取短期发布令牌。
- 🏢 **包级配置与限制**：在 npmjs.com 的包设置 Trusted Publisher 区域按提供方填写组织或用户、仓库、工作流文件名等字段；每个包最多配置 10 个可信发布者，可用于不同 CI/CD 或工作流。已创建的连接不可编辑，只能删除后重建。
- 🔑 **允许的操作**：`npm stage publish` 始终允许；可独立选择是否允许直接 `npm publish` 和 `npm dist-tag`。GitHub 工作流文件名必须是 `.github/workflows/` 下的文件名且包含 `.yml` 或 `.yaml` 扩展名；GitLab 顶层 CI 文件路径必须包含 `.yml` 扩展名；CircleCI 需提供组织 ID、项目 ID、流水线定义 ID 和 VCS 源 URL。
- ⚠️ **首次发布验证**：新建可信发布者配置必须在 2 天内完成首次成功发布，以验证配置并绑定仓库的不可变身份；超期后配置失效且不可编辑，只能删除并重新创建后再在 2 天内完成首次发布。
- 🛡️ **安全加固建议**：配置可信发布后，建议在包设置的 Publishing access 中选择 Require two-factor authentication and disallow tokens；该设置仅影响传统令牌，不影响 OIDC 可信发布。若追求最高安全性，可只允许 `npm stage publish` 并使用暂存发布，由维护者通过 CLI 或 npmjs.com 以 2FA 审核批准后再公开。迁移时应先验证可信发布，再限制令牌并撤销不再需要的自动化令牌。
- 🔍 **自动生成 provenance**：从 GitHub Actions 或 GitLab CI/CD 通过可信发布发布时，npm 默认自动生成并发布 provenance 证明，无需 `--provenance`；前提是 OIDC 可信发布、公开仓库和公开包，私有仓库不支持，CircleCI 也不支持。可通过 `NPM_CONFIG_PROVENANCE=false`、`.npmrc` 中 `provenance=false` 或 `package.json` 的 `publishConfig.provenance` 设为 `false` 关闭。
- 🔗 **dist-tag 管理**：OIDC 可信发布可管理 dist-tag，需在可信发布者配置中启用 Allow npm dist-tag（默认关闭），且权限独立于直接发布；工作流中可直接运行 `npm dist-tag ls/add/rm`，私有包的标签读取也需要该权限。该能力要求 npm CLI 11.21.0（或更高）及 12.2.0（或更高）版本。
- 💡 **私有依赖安装**：可信发布只解决发布认证，不适用于 `npm install` 或 `npm ci`；安装私有依赖仍需单独的只读细粒度访问令牌（例如通过 `NODE_AUTH_TOKEN` 传入），发布步骤再使用 OIDC，避免使用有写权限的长期令牌。
- 🐛 **故障排查**：出现 `ENEEDAUTH`（Unable to authenticate）时，应核对工作流文件名、扩展名及所有字段的大小写是否与 npmjs.com 配置完全一致，并确认使用受支持的托管运行器、GitHub 已设置 `id-token: write`、CircleCI 的 ID 与配置匹配；npm 保存配置时不会校验。GitHub 发布还要求 `package.json` 的 `repository.url` 与仓库精确匹配，使用 `workflow_call` 或 `workflow_dispatch` 时还需注意校验的是调用方工作流名称且父子工作流都要有 `id-token: write`。
- 🧭 **OIDC 认证边界**：OIDC 支持 `npm publish`、`npm stage publish` 和 dist-tag 操作；`npm stage list/view/approve/reject` 需要交互式认证，不能用 OIDC；`install`、`view`、`access` 等仍用传统认证，`npm whoami` 也不能用来验证可信发布权限。

### [npm 包的暂存发布 | npm Docs](https://docs.npmjs.com/staged-publishing/)

npm 推出分阶段发布（Staged publishing），在包正式上线前增加维护者审核与 2FA 批准环节：可使用 `npm stage publish` 将包提交到暂存区，审核通过后再发布到公共 registry，适用于新包和已有包，也支持与 OIDC 可信发布配合使用。

- 🚀 **发布前审核**：分阶段发布在 `npm publish` 之外增加暂存和审批步骤：包先提交到暂存区，由维护者审核并显式批准后才对公众可见。
- 🧩 **核心流程**：流程分为提交、审核、批准三步。使用 `npm stage publish` 暂存；通过 `npm stage list`、`npm stage view <stage-id>`、`npm stage download <stage-id>` 或 npmjs.com 的 Staged Packages 标签审核；使用 `npm stage approve <stage-id>` 或在网页批准。
- ⚠️ **版本与环境要求**：需要 `npm` CLI 11.15.0 或更高版本、Node 22.14.0 或更高版本，并具备包的发布权限且已启用 2FA。新包暂存时会公开占位版本 `0.0.0-stage`，但暂存版本及其内容在批准前不公开。
- 🔑 **2FA 要求**：`npm stage publish` 本身不要求 2FA，但无论通过 CLI 还是 npmjs.com 批准暂存包，都会要求 2FA 验证。
- 🔄 **批量审批**：npmjs.com 支持在一次确认和一次 2FA 挑战中批量批准或拒绝多个暂存版本；该功能逐步开放，可能尚未覆盖所有账户。每批最多 100 个版本，且每个包只能选择一个版本。
- ✅ **批量执行与失败处理**：提交批量操作前需等待自动验证完成，否则 Approve 按钮不可用。运行中状态包括 Waiting、Processing、Succeeded、Failed；各版本相互独立，一个失败不会回滚其他成功项，可按提示重试或联系 npm Support。
- 🔗 **可信发布集成**：CI/CD 中的可信发布（OIDC）可用于提交暂存包，但维护者仍需审核并用 2FA 批准后才会正式发布。

### [为散光人群演进一款编程字体 — Andrew Healey](https://healeycodes.com/evolving-a-coding-font-for-astigmatism)

开发者为自己轻度垂直散光打造了编程字体 Astigmo：用近垂直模糊条纹模型模拟散光，以小型神经网络作为读者在 3 字符片段中识别中间字符，再通过梯度下降与进化循环生成并筛选字形，最终得到包含 538 个字形、支持粗体和斜体的个人字体，重点提升 `il1I`、`0Oo` 等易混淆字符的可读性；项目代码与下载地址已公开。

- 🚀 **公开下载**：Astigmo 已公开并可从 github.com/healeycodes/astigmo 下载，包含 538 个字形和粗体/斜体支持；它最初为作者个人使用，面向有垂直散光、重视编程字体可读性的用户。
- 🎯 **设计目标**：字体聚焦易混淆字符区分，如 `il1I` 与 `0Oo`；作者因侧躺使用笔记本且无法戴眼镜，希望减少垂直散光造成的眼疲劳。
- 🧩 **模糊模型**：散光模型把每个字符模拟成一条近垂直的短条纹，角度会随机变化；沿垂直方向的笔画更易保留，水平笔画（如 `H` 的横杠）更容易丢失。
- 🧠 **神经读者**：评分器是一个小型神经网络，训练数据为 465 种真实字体经随机角度和强度模糊后的 3 字母片段，像素尺寸为 12、16、24px，标签是中间字符；它学习在模糊后区分 `i`、`1`、`l` 等字符。
- 🧩 **片段评分**：评分时取 3 字符片段并模糊，只判断中间字符，邻居中四分之一为空格以覆盖首尾字符；同时惩罚不像真实字符、杂点、异常孔洞和过淡等结果。
- ⚙️ **笔画生成**：字形由笔画组成，每条笔画用 `P0-P3` 描述起点、离开方向、进入方向和终点，并由宽度控制粗细；每个笔画槽位带 0 到 1 的开关，训练中以惩罚促使收敛到 0 或 1，另有笔画经济性惩罚鼓励简洁设计。
- 🔄 **进化循环**：Claude Opus 5.5 (medium) 运行进化循环：每个子代复制现有字体并微调参数，进行 3 分钟梯度下降后评分，只有超过同类最佳才保留；项目约 10 小时产生 243 个子代，中途移除向 Menlo、Monaco、IBM Plex Mono、Iosevka、Geist Mono 和 Atkinson Hyperlegible Mono 六种参考字体靠拢的拉力以鼓励更多探索。
- 🎨 **人工调整**：神经网络难以编码个人审美，作者通过手机截图和语音笔记定期反馈，并请 Claude 手动调整 `d` 的竖笔高度、单引号倾斜和星号左下缺失部分，最后对字体做打磨平滑以减轻粗糙感。
- 📊 **评估结果**：作者设计的“闪测”主观排序因耗时长、噪声大而难以给出稳定信号；在作者的评分器上 Astigmo 超过所有真实字体，在进化未见过第二个读者模型上也排名靠前，但该测试仍基于作者自己的模糊模型，因此结果带有针对性。
- 💡 **替代推荐**：若需要更“生产可用”的散光友好字体，作者推荐 Atkinson Hyperlegible Mono，其次为 Fira Code；Astigmo 仍被视为个人项目。

### [GitHub - healeycodes/astigmo: 🔤 一款为散光演化而来的编程字体。 · GitHub](https://github.com/healeycodes/astigmo)

开发者 healeycodes 在 GitHub 上公开了项目 astigmo，一个专为散光人群演化的编程字体，README 中的定位是“A coding font evolved for Astigmatism”，并附有博客文章《Evolving a Coding Font for Astigmatism》记录字体的演化过程。该仓库目前规模很小，只包含字体资源和一张宣传图，尚属于早期项目；原文也没有给出任何正式发布版本。

- 🎯 **项目定位**：astigmo 是一个面向散光（Astigmatism）用户设计的编程字体项目。README 将其描述为“A coding font evolved for Astigmatism”，也就是说，这种字体经过演化或迭代而来，并非一次成型。
- 📦 **仓库内容**：仓库根目录下只有 fonts 目录、README.md、promo.png 和 .gitignore；仓库中的字体资源放在 fonts 目录下，promo.png 用于展示示例。
- 📈 **项目状态**：项目共有 2 次提交、3 个 star、1 个 fork 和 0 个 watcher；Releases 和 Packages 一栏为空，说明尚未发布带版本号的成果。
- ⚠️ **信息边界**：这份 README 没有说明字形设计、笔画对比度、字距或连字等具体技术方案，也没有说明演化过程是如何实现的；原始文章只指向博客文章《Evolving a Coding Font for Astigmatism》供进一步阅读。
