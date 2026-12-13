# [Tailwind Weekly #243: Spatial CSS, balanced flex wrapping, and UI behaviors for agents 🧱](https://tailwindweekly.com/issue-243/)

### [获取失败](https://github.com/hunvreus/basecoat/blob/main/CHANGELOG.md?ref=tailwindweekly.com)

无法总结：获取内容失败，状态码 429。

### [eslint-plugin-better-tailwindcss/CHANGELOG.md（main 分支）· schoero/eslint-plugin-better-tailwindcss · GitHub](https://github.com/schoero/eslint-plugin-better-tailwindcss/blob/main/CHANGELOG.md?ref=tailwindweekly.com)

eslint-plugin-better-tailwindcss 的 CHANGELOG 记录了从 v1.1.0 到 v4.12.0 的持续演进，最新版本继续修复 Angular、RTL 和空拼接字符串等边界问题；v4.0.0 完成内部架构重写并带来 Oxlint 支持、规则与配置体系重命名、新规则及更严格的排序和换行行为，后续版本围绕 Tailwind CSS v4、多框架语法、matchers/selectors、误报修复和性能持续扩展。

- 🚀 **v4.12.0 修复**：v4.12.0 中，no-unknown-classes 忽略带 variants 的类；修复空拼接字符串前保留尾随空白；enforce-logical-properties 在 rtl 下跳过 inline classes；防止导出的 Settings 类型过深；Angular 不把 [class.*] 绑定值当类、不 lint && 左侧嵌套字符串；改用 enhanced-resolve 内置 tsconfig paths 支持。
- 🧩 **v4.0.0 重构**：v4.0.0 对内部架构进行大重写，以提升性能和可维护性并支持 Oxlint；新增 enforce-canonical-classes；enforce-consistent-class-order 增加 component/unknown class 排序选项，包括 detectComponentClasses、componentClassOrder、componentClassPosition、unknownClassOrder、unknownClassPosition；enforce-consistent-line-wrapping 增加 strictness: loose 以改善与 prettier 的互操作。
- 🛠️ **规则与配置重命名**：no-unregistered-classes 重命名为 no-unknown-classes，sort-classes 重命名为 enforce-consistent-class-order，multiline 重命名为 enforce-consistent-line-wrapping；improved 排序改名为 strict，默认更贴近 Tailwind 官方顺序；配置改为 recommended、stylistic、correctness 及 -warn/-error 和 legacy-* 系列；移除 getDefaultIgnoredUnregisteredClasses() 与正则 matcher。
- ⚠️ **Node 与模块格式**：最低 Node.js 版本调整为 v23.0.0、v22.12.0、v20.19.0，以支持 require(esm)，并移除单独的 CommonJS 构建；同时移除 /api/ 导入路径；enforce-consistent-important-position 默认改为 recommended，Tailwind v3 需手动设 legacy；enforce-consistent-variable-syntax 的选项改名为 shorthand 和 variable。
- 🌐 **Tailwind CSS v4**：v2.0.0 增加 Tailwind CSS v4 支持并保留 v3；使用 v4 时需为 CSS 配置指定 entryPoint；官方类排序略有变化，improved 排序不再按字母排序 variants，只保证相同 variants 分组；同时将 classAttributes 改名为 attributes，名称开始支持正则表达式。
- 🧪 **正确性规则**：v3.0.0 将插件从 eslint-plugin-readable-tailwind 更名为 eslint-plugin-better-tailwindcss，并新增 no-unregistered-classes、no-conflicting-classes、no-restricted-classes；后续新增 enforce-consistent-important-position、no-deprecated-classes、enforce-shorthand-classes、enforce-logical-properties 和 enforce-consistent-variant-order 等规则。
- 🔗 **匹配器扩展**：v4.3.0 支持 curried calls 和 callee paths，并把 matcher 配置从嵌套元组简化为对象数组，旧结构暂时仍支持但下个大版本移除；v4.4.0 进一步支持定位 callee 特定参数、匿名函数 matcher、tag paths、默认导出、React twc preset、基于前缀注释 lint 模板字面量；v4.11.0 允许 selectors 扩展默认 selectors。
- 🎨 **换行与排序**：enforce-consistent-line-wrapping 增加 tabWidth 和 vueConvertToBinding，并在 v4.0.0 后按更严格的 variant 分组排序；enforce-canonical-classes 增加 ignore 并修复带前缀的自引用 autofix；enforce-logical-properties 增加 ignore 并补充缺失的逻辑类；v4.5.0 对未知类排序和定位的警告文案进行更新。
- 🏢 **多框架支持**：支持范围覆盖 Angular、Vue、Svelte、Astro、HTML templating 和 solid classList：v2.1.0 实验性支持 Angular，v4.0.0 支持 Angular bound attribute classes 与 Svelte class directive，v4.1.0 增加 solid classList matcher 与实验性 CSS linting，v4.7.0 增加 vueConvertToBinding，v4.10.0 增加 HTML templating。
- ⚡ **性能与工程**：v4.2.0 增加 ESLint 10 支持并用 shared worker 处理异步调用；v4.0.0 重构和 Oxlint 支持提升性能；v4.4.0 缓存正则并提前返回；v4.8.0 增加性能基准；v4.9.1 升级 synckit 0.12 以在 worker 超时后恢复；v1.2.5 已开始缓存 Tailwind config 和 context。
- 🐛 **误报与类型修复**：v4.9.1 修复 no-concatenated-classes 在 nullish coalescing 和 logical or 回退中的误报，并支持类型断言与 satisfies；v4.9.0 导出 Settings 类型并减少 no-unnecessary-whitespace 误报；v4.0.1 禁止规则选项中的额外属性；v4.9.1 还改为输出可移植的声明导入。
- 🗓️ **早期基础能力**：早期版本奠定基础：v1.1.0 折叠不必要换行并支持 regex 作为 callees，v1.2.0 支持 lint 变量，v1.3.0 支持 ESLint 9，v1.4.0 引入 Matchers，v1.5.0 支持 Vue bound classes，v1.6.0 新增 no-duplicate-classes，v1.8.0 支持通过 settings 全局配置共享选项。

### [免费 Shadcn UI 组件、区块、图标、模板与 MCP - ReUI](https://reui.io/?ref=tailwindweekly.com)

ReUI 发布以 shadcn/ui 为基础的 agent-ready 更新，最大批次包含 66 个免费组件、7 个 Pro Blocks 和 29 个图标，并推出免费 MCP Server、Agent Skills 与可复制的 AI 提示，让编码代理直接获取真实组件、区块、图标及其 API。其意义在于把设计系统、registry 和代理工作流串起来，面向 React + Tailwind 项目减少 AI 生成 UI 的返工，从提示词更快走向生产。

- 🚀 **批次发布**：本次更新新增 66 个免费组件、7 个 Pro Blocks 和 29 个图标；ReUI 累计提供 1,265 个免费 shadcn/ui 组件、687 个 Pro Blocks（7 组、79 类）和 667 个图标（4 种风格、2,668 个变体）。
- 🧩 **Agent-ready 机制**：免费 ReUI MCP Server 向 Claude、Codex、Cursor、GitHub Copilot 等编码代理提供真实 shadcn/ui 组件、blocks 和 icons 及其 API；Agent Skills 与“Copy AI prompt”把用法说明、registry 配置和安装命令打包为 LLM 友好载荷。
- 📦 **CLI 安装与源码归属**：组件通过 shadcn CLI 安装，Pro 项使用 `@reui/` 前缀，例如 `pnpm dlx shadcn@latest add @reui/auth-1`；CLI 将源码复制进项目，可自由修改，无运行时依赖或版本锁定，支持 Next.js、Vite、Remix、Astro、TanStack Start。
- 📊 **Data Grid 与 Pro Blocks**：Pro Blocks 覆盖 Application、Data Grid、Charts、Solutions、AI & Agents、eCommerce、Marketing；Data Grid Advanced 新增 13 个至 30 个，并加入销售区域收入地图、团队工作协议热力图和 Gantt 的 Working Days 示例。
- 🎨 **图标与多页模板**：提供 667 个手工图标，4 种风格共 2,668 个变体；模板覆盖 Next.js、Vite、TanStack Start、Astro 和 Laravel with Inertia，包含 Dashboard、SaaS、AI Chat 等多页面应用。
- 🛡️ **主题与可访问性**：交互组件基于 Radix UI，内置 WAI-ARIA 角色、键盘导航、焦点管理和屏幕阅读器公告；组件读取 shadcn 主题令牌，支持暗色模式与运行时主题预览。
- 🔑 **免费授权与商业定价**：1,265 个 shadcn 组件和 27 个 ReUI 自定义 primitive 采用 MIT License 永久免费；Pro Blocks、图标和付费模板需授权，All-Access 一次性 249 美元起，含终身更新。
- ✅ **生态认可**：shadcn/ui 创建者 shadcn 公开表示 ReUI 属于可信 registry 之一，并称其是同类中最好的之一；页面称已有 7,500+ 开发者和团队使用。

### [Intent UI](https://intentui.com/?ref=tailwindweekly.com)

Intent UI 首页以 New component: Progress list 为更新提示，展示一套基于 React Aria Components 和 Tailwind CSS 构建的可访问 React 组件库，主打复制粘贴后即可定制并拥有代码；站点同时提供 blocks、模板、基于 Lexical 的开源编辑器和多种 starter kits，并以 MIT 许可开源，面向希望加速 React 与全栈项目搭建的开发者。

- 🚀 **新增组件**：页面顶部标注 New component: Progress list，并将 Progress list 列入 Statuses 状态类组件。
- 🧩 **组件基础**：组件基于 React Aria Components 构建，强调可访问性，使用 Tailwind CSS 进行样式定制，定位为可复制、可修改、可自有的 React UI 组件。
- 🎨 **组件覆盖**：组件按 Collections、Colors、Controls、Date And Time、Drag And Drop、Forms、Layouts、Media、Navigation、Overlays、Pickers、Statuses、Surfaces、Visualizations 等分类组织，包含 Dialog、Select、Calendar、Table、Chart 等常用界面元素。
- 📦 **配套资源**：提供 1000+ 资源，覆盖 components、blocks、patterns、templates 和 starter kits，用于加速现代 Web 应用搭建。
- 🛠️ **开源编辑器**：Intent UI Editor 是完整的开源富文本编辑器，由 Lexical 驱动，支持单命令安装并按需定制。
- 🧪 **起始套件**：Starter kits 包含 Laravel PHP、Laravel Rust、Laravel Go、Next.js、TanStack Start、TanStack Router 和 Vite，覆盖全栈与前端项目起点。
- ✅ **开源许可**：项目源码托管在 GitHub，采用 MIT 许可证，可自由使用、贡献或集成到自有项目中，站点托管于 Vercel。
- 🗓️ **版本入口**：页面标识 4.x，并提供 Setup、View components、View blocks、Themes 等安装与浏览入口。

### [React Bits — 免费动画 React 组件](https://reactbits.dev/?ref=tailwindweekly.com)

面向创意开发者的 React 组件资源提供动画组件与背景，安装后以源码形式归使用者所有，并支持逐项调节参数；页面自身背景即为可调示例。库涵盖文本动画、动画、组件、背景和微交互，安装时可选择 JavaScript 或 TypeScript、纯 CSS 或 Tailwind，并可通过复制源码或 CLI 安装组件。

- 🎨 **创意组件库**：面向创意开发者提供动画组件和背景，涵盖 Text Animations、Animations、Components、Backgrounds 与 Micro Interactions 等类别。
- 🛠️ **源码归属**：组件以源码形式安装，使用者拥有源码并可调节每个数值；当前页面背景就是可调参数的示例。
- 📦 **安装选择**：可选择 JavaScript 或 TypeScript，并使用纯 CSS 或 Tailwind。
- ⚡ **获取方式**：既可复制源码，也可通过 CLI 安装组件，页面提供 Installation guide。

### [Magic UI](https://magicui.design/?ref=tailwindweekly.com)

Dither 发布面向 Design Engineers 的 UI 库，提供 150+ 免费、开源的动画组件和效果，基于 React、TypeScript、Tailwind CSS 与 Motion 构建，定位为 shadcn/ui 的配套方案，并提供组件与模板浏览入口及项目展示。

- 🚀 **正式发布**：Dither 是面向 Design Engineers 的 UI 库，提供 150+ 免费、开源的动画组件和效果，定位为 shadcn/ui 的配套方案。
- 🧩 **技术栈**：组件和效果使用 React、TypeScript、Tailwind CSS 与 Motion 构建，延续 React 与 Tailwind 的技术组合。
- 🎨 **组件与模板**：页面提供 Browse Components 和 Browse Templates 入口，用于浏览动画组件、效果及模板。
- 🏢 **展示案例**：展示区列出 anara.com、aomni.com、cognosys.ai、infisical.com、langfuse.com、llm.report、million.dev、Overlay UI 等公司或项目，并标注部分 YC 批次、融资或加速器信息；该区域文案为 Companies choose Magic UI。

### [Kokonut UI：面向 React 的开源 AI 组件](https://kokonutui.com/?ref=tailwindweekly.com)

Kokonut UI 提供面向 AI 聊天及应用周边界面的开源 React 组件目录，支持通过 CLI、MCP server 或提示 AI agent 安装，并覆盖 Claude Code、Codex、ChatGPT、Cursor、Grok Build、Gemini 等入口；同时提供一次性付费的 Kokonut UI Pro，含 150+ 组件、20+ 分类和 6 个模板，旨在让 AI 产品界面的选型、安装与复用更直接。

- 🚀 **开源组件目录**：开源部分提供面向 AI 聊天及应用周边界面的 React 组件，可按 AI、Backgrounds、Cards、Navigation、Inputs、Media、Feedback、Texts、Buttons 等分类浏览，页面所列组件为可实时交互的示例。
- 🧩 **安装方式**：可通过 CLI、MCP server 或让 agent 按提示词安装，页面列出 Claude Code、Codex、ChatGPT、Cursor、Grok Build、Gemini；示例安装命令为 `npx shadcn@latest add @kokonutui/ai-composer`。
- 📦 **Kokonut UI Pro**：Pro 是与免费目录同一技术栈、同样安装方式的付费目录，含 150+ 组件、20+ 分类和 6 个模板；一次性 $119 终身访问，原价 $159，PRO25 优惠 25%、减 $40，包含用户拥有的组件与区块源码、当前及未来模板、未来版本，无订阅；相关收入用于维持免费开源。
- ⚙️ **Pro 组件示例**：Heroes 的 Agent Flow Hero 以实时节点图展示一次运行，脉冲沿边移动、步骤勾选结果；Kanban Board 支持拖拽卡片或用 Space 加方向键移动；Slash Command Menu 输入 `/` 选择命令并由提示栏补齐参数；Onboarding Checklist 的圆环随步骤勾选填充并打开下一步。
- 🎨 **单独模板**：Marlow 面向产品设计师和设计工程师，包含案例研究与交互实验室；Fleet 面向 AI agent 产品发布，展示多个 agent 在浏览器中拆分同一请求、各自处理标签页并返回待批准计划；Agenta 面向初创公司，采用未来感且细节丰富的现代设计；三者各 $59 单独购买或包含在 Pro 中。

### [Aceternity UI — React 与 Tailwind CSS 组件库](https://ui.aceternity.com/?ref=tailwindweekly.com)

面向 AI 搜索场景的品牌可见性工具 Cited 发布了一版落地页，提供明暗两套主题，并以实时仪表盘作为首屏主视觉，围绕“让品牌被 ChatGPT、Claude 和 Google 点名提及”这一价值主张，组织功能、工作原理、数据、评价、定价与 FAQ 等完整转化链路；页面同时开放在线预览与代码获取入口，可直接作为同类 AI 产品的官网模板复用。

- 🌐 **产品定位**：Cited 主打让品牌出现在 ChatGPT、Claude 与 Google 的生成式回答中，落地页整体文案与模块都围绕这一卖点展开。
- 🎨 **明暗双主题**：页面提供 light 与 dark 两种外观，覆盖从导航栏到页脚的完整区块，适配不同品牌风格与阅读偏好。
- 📊 **仪表盘首屏**：hero 区嵌入 live dashboard，用可交互的实时数据面板呈现 AI 可见性，替代传统静态截图式配图。
- 🧩 **完整页面结构**：自上而下包含导航栏、带仪表盘的首屏、AI answers arc、功能特性、工作原理、可见性阶梯与统计、用户评价、定价、FAQ，以及行动号召与页脚。
- 📈 **可见性阶梯与数据**：用阶梯式可视化配合统计数字，展示品牌在 AI 回答中从不被提及到被点名的进阶路径，作为说服力的核心区块。
- 💻 **预览与取码**：提供 Live Preview 在线预览与 Get the code 获取代码两个入口，便于先看效果再直接复用实现。

### [免费动画 React 组件与 UI 库 | useLayouts](https://uselayouts.com/?ref=tailwindweekly.com)

useLayouts 上线了一套可直接复制粘贴的免费动画 React 组件库，共 69 个交互组件，基于 React、Motion 与 Tailwind CSS 构建；开发者预览后复制单个文件即可使用，无需从零实现交互，也不必被抽象层绑定。库按布局、导航、交互与 UI 四大类组织，组件在 React、Next.js、TypeScript、Tailwind CSS、Motion、Shadcn、Radix、Lucide 等技术栈中均可使用，主打“可编辑源码归你所有”与有目的性的动效。

- 🚀 **组件库发布**：useLayouts 提供 69 个交互式 React 组件，全部免费，开发者可先预览单个组件再复制对应文件，直接用于产品界面，官方称已被 100+ 开发者使用。
- 🧩 **四大分类**：组件分为 12+ 布局（Grid、Bento、Hero、Sections）、14+ 导航（Navbar、Tabs、Menu、Sidebar）、18+ 交互（Hover、Drag、Press、Reveal）和 20+ UI（Cards、Forms、Gallery、Pricing），覆盖从页面骨架到细节交互。
- 📦 **单文件复制模式**：每个组件以单个文件交付，复制后即可在项目中改样式与令牌；不引入锁定的抽象层，也不需要在库的约束下二次开发。
- 🎨 **动效设计原则**：官方强调动画服务于反馈、聚焦与流程引导，而非纯装饰；组件目标是让界面“经过设计”而非模板化，示例包括 3D Book、Polaroid Stack、Analog Stick、AccordionOS、Confidential Folder 等。
- 🛠️ **技术栈兼容**：组件基于 React、Motion、Tailwind CSS 实现，可配合 Next.js、TypeScript 使用，并与 Shadcn、Radix、Lucide 生态共存，降低接入现有项目的成本。
- 💬 **社区初步反馈**：shadcnblocks 创始人 Rob Austin、shadcn-form 创始人 Harman、htmlrev 作者 Lucian Devluc 等公开评价正面；Harman 称其为“2026 年第一个值得关注的发现”，也有开发者表示会重点使用多步表单组件。另有反馈提到项目保持开源。

### [简介 - coss ui](https://coss.com/ui/docs?ref=tailwindweekly.com)

coss ui 推出一个基于 Base UI 和 Tailwind CSS 的 React UI 组件库，采用类似 shadcn/ui 的复制源码模式，强调可访问、可组合、可定制，并以 primitives、particles、atoms 分层提供从底层原语到 API 集成组件的方案；它先在 Cal.com 逐步采用并公开构建，同时面向人类与 AI 优化代码可读性，采用 COSS 开源可持续模式，并提供从 shadcn/ui 或 Radix UI 迁移的指南。

- 🚀 **新库发布**：`coss ui` 作为新的现代 UI 组件库推出，面向 React 应用开发者和 AI，并将在 `Cal.com` 中逐步采用，同时公开构建。
- 🧩 **技术底座**：组件基于 `Base UI` 的无样式、可访问原语构建，并使用 `Tailwind CSS` 提供设计系统，处理可访问性、键盘导航和焦点管理等复杂部分。
- 📦 **源码交付**：采用复制粘贴而非安装包的交付方式，用户获得源码并拥有完全控制权，可直接编辑文件实现定制，也能通过阅读源码学习组件实现。
- 🏢 **生产定位**：`coss ui` 从底层基于 `Base UI` 构建，并非从 `Radix UI` 适配或移植；它面向 `Cal.com` 和 `coss.com` 等真实生产应用，提供生产验证模式、扩展组件变体、面向现代密集 UI 的默认值和一致设计系统。
- 🧭 **分层抽象**：体系分为 `primitives`、`particles`、`atoms`：`primitives` 是无样式可访问基础组件，`particles` 是组合多个原语的预组装模式，`atoms` 是增强 API 并连接外部数据与服务的智能组件。
- 📚 **组件范围**：文档覆盖表单、导航、浮层、数据展示等大量组件，并将 `Composer` 和 `Chat UI` 标注为 New；另提供 `useMediaQuery`、`useCopyToClipboard` hooks 和 `llms.txt` 资源。
- 🔄 **迁移支持**：针对从 `shadcn/ui` 或 `Radix UI` 迁移的用户，提供全面的迁移指南以简化过渡。
- 🧠 **AI 可读**：组件代码强调清晰、可读和可预测，使语言模型能够理解、推理并修改组件，服务于人类和 AI 共同开发的基础设施。
- 🌐 **开源治理**：项目遵循 COSS 商业开源软件理念，公开构建并保持透明，通过工具、文档、基础设施和社区支持开源项目的长期可持续性，同时欢迎缺陷报告、功能和文档贡献。

### [assistant-ui · 面向 AI 智能体的前端库](https://www.assistant-ui.com/?ref=tailwindweekly.com)

assistant-ui 是面向 AI agent 的前端库，提供用于生产级聊天界面的 primitives 与 runtime，并通过适配器连接任意后端。其 runtime 负责线程、流式响应和工具调用，UI 组件可组合且可由 CLI 复制到仓库中改造，覆盖 React、Vue、React Native 与 Ink 等运行环境。

- 🚀 **项目定位**：assistant-ui 定位为 AI agent 的前端库，提供生产级聊天所需的 primitives 和 runtime，并支持通过适配器接入任意后端；页面显示 13.6k GitHub stars、3.8M 周下载量。
- 🧩 **运行时职责**：`@assistant-ui/react` 的 runtime 管理 thread、stream 和 tools；一个 provider、一个 hook 加一个组件即可组成完整客户端，模型在路由中运行，transport 将结果流式传回。
- 🔗 **后端集成**：可与 AI SDK、LangGraph、LangChain、Mastra 或 Custom 运行时配合，也可通过适配器连接任意后端。
- 💻 **接入示例**：示例使用 `useChatRuntime` 与 `AssistantChatTransport`，将 `api` 指向 `/api/chat`，再用 `AssistantRuntimeProvider` 包裹 `Thread` 组件。
- 🎨 **UI 可改造**：每个部分都是可组合的组件，CLI 会把 UI 源码复制到仓库；`ThreadPrimitive.Root`、`ThreadPrimitive.Viewport`、`ComposerPrimitive.Root` 等 primitives 可自由重组。
- ⚙️ **内置能力**：runtime 覆盖 Streaming、Reasoning、Tools、Approval、Sources、Attachments、Branching、Suggestions、Voice 和 Generative UI。
- 📦 **跨端支持**：提供 React、Vue、React Native 和 Ink 版本，Elements 在其基础上扩展。
- 🏢 **云端持久化**：Assistant UI Cloud 可选托管 thread 与持久化，使会话在刷新后保留并随时间积累上下文。

### [获取失败](https://www.shadcnblocks.com/new?ref=tailwindweekly.com)

无法总结：获取内容失败，状态码 429。

### [Rhoe UI：适用于 Tailwind CSS 的动画 React 组件](https://rhoe.syadah.my.id/?ref=tailwindweekly.com)

一个以“有目的的动效”为核心的 React 组件库展示页，提供可通过 shadcn 安装的可编辑组件，结合 Tailwind 样式与无障碍交互；所有示例均为实时 DOM，共 76 个组件和 9 个 Blocks，支持 Next.js、Vite、React Router、TanStack Start 与 Astro。

- 🚀 **正式发布**：提供 76 个组件和 9 个 Blocks，每个组件与 Block 以可编辑的 TypeScript 和 Tailwind CSS 源码交付，可通过 shadcn 安装。
- 🧩 **核心机制**：动效基于可中断的弹簧物理，交互与状态变化由真实 DOM 驱动；页面示例可输入、打开菜单、触发语义化 toast、滚动数字，不是录屏。
- ⚡ **输入动效**：字符渐显输入框与文本域中，新输入字符以 25ms 错峰上滑，文本域清除按钮随当前光标行垂直滑动。
- 💬 **通知与覆盖层**：语义化 Toast 进入三卡堆叠，悬停时平滑展开；按钮可在 primary、warning、success 色调间变形，菜单、popover 与 dialog 从触发元素位置展开。
- 📊 **数字与货币**：滚动数字沿垂直数字轮旋转，货币符号可变形；并发构建 worker 可设为 1–24，数值超出限制时产生抖动反馈。
- 🎨 **空间轮播**：Curved Carousel 使用 3D 透视和圆柱形轨道，支持拖拽、横向滚动与方向键，并显示镜像表面反射。
- 🗓️ **日历区块**：Calendar block 支持勾选议程项、切换日期，或将周条展开为完整日历。
- 🌐 **框架兼容**：可与 Next.js、Vite、React Router、TanStack Start、Astro 配合使用。
- ♿ **无障碍与文档**：组件提供键盘可访问性，并配套 AI 可读的 Markdown 文档；registry 覆盖 Actions、Overlays、Inputs、Selection、Date & Time、Navigation、Feedback、Data & Display、Layout、Text Animation、AI 与 Blocks 等分类。

### [Kino：为 shadcn/ui 打造的动画 React 组件](https://kinoui.com/?ref=tailwindweekly.com)

Kino 上线一套面向 React 的动效组件库：组件自带统一设计的动效，开发者可用 Calm、Crisp、Lively 三种手感统一或局部配置；coding agent 可依据 Markdown 和 MCP 文档构建界面，应用内 agent 还能按可访问名称读取并操作每个控件。免费库以 MIT 许可证开源，Pro 版本仍在候补名单阶段。

- 🚀 **免费开源**：Kino 免费库现已可用，价格为 $0，采用 MIT 许可证，代码托管在 GitHub，可用于个人和商业项目。
- 🧩 **统一动效**：组件按 Press、Enter、Exit、Layout、Morph、Draw 六种 motion roles 运动，并提供 Calm、Crisp、Lively 三种手感；密度和形状也按同一方式统一或局部设置，免费版含三种密度、两种形状。
- 📦 **组件范围**：站点覆盖组件、图表和区块，示例包括 Switch、Segmented control、Animated number、Checkbox、Rating、Progress、Avatar、Button、Alert、Card、Calendar、Stepper、Badge、Skeleton、Toggle group、Command、Kbd 等，源码会加入项目供修改。
- 🧠 **代理文档**：每个文档页都有 Markdown 副本，含完整示例代码、部件与 props、命令新增文件；Kino 提供 MCP 服务器供 coding agent 搜索、读取和校验代码，`llms.txt` 列出全部页面，`llms-full.txt` 汇总内容。
- 🔑 **页面内操作**：应用内 agent 可按屏幕阅读器听到的名称列出每个 Kino 控件的状态和可执行动作，并通过组件自身 API 设值或打开对话框，使用户回调照常触发，无需截图或模拟点击。
- 🛡️ **权限边界**：应用可逐步批准或拒绝 agent 操作；标记为删除、支付或发送的按钮必须交由人处理，agent 不会读取密码或卡号。
- 🗓️ **Pro 候补**：Pro 将提供更多按同样方式构建的区块和组件，目前尚未开放，只能加入 waitlist，开放时会发一次邮件通知。

### [Pixel UI：像素级精准的动画 React 组件](https://pixelui.dev/?ref=tailwindweekly.com)

Pixel UI 是一个面向现代产品的免费动画 React 组件库，使用 Motion 和 Tailwind CSS 构建，支持通过 shadcn CLI 或 MCP 将组件加入项目；首页展示 22 个组件，并标注部分组件为 new 或 pro，同时出现 Recently launched 和 Recording soon 等状态。

- 🚀 **组件清单**：页面列出 22 个组件，近期条目包括 `Chat Section`、`Dot Globe`、`Agent Timeline`、`Ai Prompt Box`、`Streaming Text`，其中多项带 new 或 pro 标记。
- 🧩 **安装方式**：可通过 `npx shadcn@latest add ikislay/pixel-ui` 安装，示例目标为 `/toast`；页面同时提供 MCP 入口，说明组件可经 shadcn CLI 或 MCP 引入。
- 🎨 **动画实现**：组件为免费、带动画的 React 组件，使用 Motion 和 Tailwind CSS 构建，定位为可直接放入项目的像素级组件。
- 📚 **FAQ范围**：FAQ 列出组件定义、安装、项目要求、商用、代码修改及减少动态效果等问题，但页面正文未展开对应答案。
- ⚠️ **待确认信息**：页面未给出具体版本号，new、pro 与 Recording soon 未在正文解释；商用与减少动态效果仅以 FAQ 问题出现，答案未展示。

### [面向 SaaS 应用的 shadcn UI Kit：Figma 与 React | Joinery UI](https://joineryui.com/?ref=tailwindweekly.com)

Joinery UI 发布了一套面向 SaaS 产品内部页面的 shadcn UI kit：包含 118 个 React 组件和 77 个完整页面，覆盖仪表盘、成员管理、设置、账单、数据表以及 AI agent 相关界面。它先在 Figma 中设计，再以代码形式交付给开发者和编码 agent；采用 Tailwind CSS 4 与 Radix UI，通过 shadcn CLI 安装，并与 Figma 共用同一套设计 token。免费层提供 88 个条目，含真实代码；Pro 为一次性付费，买断全部内容与后续更新。

- 🚀 **正式发布**：Joinery UI 定位为 SaaS 产品登录后的应用内界面套件，目前包含 118 个组件和 77 个完整页面，覆盖仪表盘、账单、成员与角色、审计日志、设置、数据表，以及 agent 聊天和审批收件箱等场景。
- 🎯 **差异化定位**：多数 shadcn 套件止步于营销落地页的 hero、特性网格和定价区块，Joinery 直接从用户登录后的页面开始，把每个完整页面当作一个独立路由的 shadcn block。
- 🧩 **技术栈与安装**：基于 Tailwind CSS 4 和 Radix UI 构建，每个条目经 shadcn CLI 写入 components/joinery/<name>/ 并以一行代码导入，源码进入仓库后可自由修改；因 shadcn 新项目默认 Base UI，初始化需使用 npx shadcn@latest init --base radix，再加主题和条目 URL。
- 🎨 **设计令牌**：Figma 与代码使用同名 token 和同一套变量，涵盖表面与文字、状态色、字体层级、圆角与阴影；切换主题或改一个值，所有组件和页面同步变化，每个条目默认带明暗两种模式。
- 🧠 **面向编码 agent**：提供 shadcn MCP server 并注册 @joinery 命名空间，配置仅需在 .mcp.json 中写一段 npx shadcn@latest mcp；agent 可用自然语言搜索条目、读取 props 并按项目 token 安装文件，兼容 Claude Code、Cursor、VS Code 和 Codex，每个条目页还提供 Copy prompt 与 Open in 入口。
- 📦 **免费与 Pro**：免费层含 88 个条目，即 72 个组件和 16 个页面，无需账号即可通过公开 URL 安装真实代码；Pro 当前一次性 $149，条目达到 300 个后涨至 $249，包含全部 118 个组件与 77 个页面、完整 Figma 文件、全部未来条目和无限商业项目，支持 14 天退款。
- 🔑 **Pro 安装方式**：Pro 条目需把账户中的 registry token 存为 JOINERY_TOKEN 环境变量，在 components.json 注册 @joinery 命名空间，再执行 npx shadcn@latest add @joinery/<name>，即可获得带 token 校验的私有注册表访问。
- 🏢 **特色组件**：除基础组件外还提供其他库少见的 SaaS 与 agent 组件：agent 监控、后台运行状态胶囊、字段幽灵建议、KPI 图表、mod+K 命令菜单和用量计量条，均附带安装命令。

### [适用于任意规模时间序列工作负载的 Postgres | Tiger Data](https://www.tigerdata.com/go/trial?utm_source=clickrelay&utm_medium=paid_newsletter&utm_campaign=tiger-cloud-free-trial-1-000-credits&utm_content=tailwind-weekly)

Tiger Cloud 是面向任意规模时序负载的 Postgres 服务，强调单个服务可达到每天 3 万亿个指标、3 PB 数据和 1 千万亿个数据点，并通过计算存储分离、读写分离、多可用区高可用以及企业级合规与可观测能力，覆盖 IoT 等大规模场景。新用户可获得 1000 美元额度，30 天内有效，无需信用卡，仅限新账户。

- 🚀 **规模指标**：单个 Tiger Cloud 服务宣称可承载每天 3 万亿个指标、3 PB 数据和 1 千万亿个数据点，定位任意规模时序工作负载。
- ⚡ **弹性架构**：计算与存储分离，可独立扩展，避免为空闲容量付费；副本集最多 10 个节点，支持读写分离，并使用 SSD/S3 分层存储降低长期成本。
- 🛡️ **高可用**：提供多可用区集群、自动故障转移、时间点恢复和跨区域备份。
- 🏢 **企业级保障**：符合 SOC 2、HIPAA 和 GDPR，提供始终加密、SSO、RBAC、审计日志，以及合同化正常运行时间 SLA、区域数据隔离和 24/7 全球 Postgres 专家支持。
- 🔍 **可观测性**：查询下钻和仪表盘可展示性能与错误，并支持将指标发送到 CloudWatch、Datadog、Prometheus。
- 🛠️ **快速交付与管理**：可在几分钟内创建数据库，并通过 SQL、CLI、Terraform、Cursor 或 Claude Code 进行管理。
- 🌐 **生态集成**：可与首选云厂商及更广泛的 Postgres 生态集成。
- 💡 **试用优惠**：新账户可获得 1000 美元额度，30 天内有效，无需信用卡，仅限新账户。

### [推出空间 CSS：开发者预览版 | WebKit](https://webkit.org/blog/18621/introducing-spatial-css-a-developer-preview/?ref=tailwindweekly.com)

WebKit 在 Safari visionOS 27.3 中推出提案中的 spatial CSS API 的有限功能预览，首批通过 `<model>` 元素让网页组合和配置 3D 对象，并提供 portal、真正的 3D transform、锚点定位、环境贴图、轨道交互和 Connected Volumetric Scene 等能力；这些能力以声明式 CSS 复用媒体查询、动画和过渡，减少 JavaScript 状态管理，但当前预览仅限 visionOS，需通过功能标志开启，`<model>` 元素则已随 Safari 27 在所有平台提供。

- 🚀 **开发者预览**：Safari on visionOS 27.3 提供 spatial CSS API 的有限功能预览，重点支持通过 `<model>` 使用 3D 对象；在 Vision Pro 或 visionOS Simulator 中需前往 Settings > Apps > Safari > Advanced > Feature flags > Spatial CSS Portals 开启。
- 🧩 **共享空间**：`spatial: portal` 让可包含子元素的 `<div>`、`<figure>` 等成为 portal，并把嵌套其中的子元素置于同一空间；该预览主要面向模型元素，但规范设计目标是适用于所有内容。
- ⚙️ **3D 变换**：在 portal 内，模型的标准 `transform` 使用 `DOMMatrix` 执行真正的 3D 平移、旋转和缩放，可独立配置多个模型，并像其他 CSS 数值一样参与动画和过渡；示例用 `translateX(-50cm)` 与 `translateX(50cm)` 分开摆放积木。
- 🔗 **锚点对齐**：由于 `<model>` 是 void element，不能像普通 DOM 那样嵌套模型，预览引入 `anchor-name`、`position-anchor` 和 `position-context: anchor`，按锚点对齐和定向对象；示例中 board.usdz 内含可见板面和用于积木落位的参考空对象，锚点还可动画化。
- 🎨 **环境贴图**：`@environment-map` 以类似 `@keyframes` 的方式定义可复用环境贴图，预览支持 360º HDR，示例用 `name: "spooky"`、`format: equirectangular` 和 HDR 源定义光照，再通过 `environment-map: "spooky"` 应用；此前环境贴图只能作为 `<model>` 的 HTML 属性。
- 🔄 **轨道交互**：`portal-action: orbit` 允许用户原地旋转 portal 场景来观察 3D 内容，功能类似 `<model>` 的 `stagemode` 属性，但在 CSS 中配置更灵活；未来可能增加 `pan-x` 或 `pan-y` 等模式。
- 🌐 **体积场景**：对 portal 元素调用 `requestVolumetricScene()`，可从用户操作中把空间内容移出浏览器窗口，作为 Connected Volumetric Scene 显示在用户空间；用户可放置场景，网页与体积场景保持实时连接，以便增删或移动对象。
- ⚠️ **范围限制**：该功能预览仅限 visionOS，属于仍待完善的提案规范；WebKit 建议作者通过 visionOS Simulator 和 Xcode 体验并反馈，同时 `<model>` 元素已随 Safari 27 在所有平台正式提供。

### [使用 flex-wrap: balance 平衡 flex 项目](https://ishadeed.com/article/flex-wrap-balance/?ref=tailwindweekly.com)

提供的正文没有实际文章内容，仅说明了内容分享的三条标准：清楚简洁地讲清要点、至少包含一个图表或清晰例子、让读者学到新东西或加深记忆。全文未涉及具体产品、版本、技术机制或数据，因此无法整理出有信息量的技术周刊摘要。

- 📝 **正文性质**：全文只是对后续内容质量的自述式说明，没有事件、产品或版本信息可供提炼。
- 🎯 **表达要求**：要求把要点讲清楚且不生硬冗长，属于写作规范，并非技术内容。
- 📊 **示例要求**：声明每篇内容至少包含一个图表或清晰例子，但正文未给出任何具体示例。
- 🧠 **学习价值**：强调内容应让读者学到新知识或至少起到提醒作用，未提供可验证的知识点。

### [请稍候……](https://www.kirupa.com/html5/css_units.htm?ref=tailwindweekly.com)

你提供的“正文”只包含一条“Please wait while your request is being verified...”访问验证提示，没有任何技术文章内容，因此无法提取版本、功能、机制或影响范围等信息来形成周刊摘要。

- ⚠️ **正文缺失**：收到的文本是网站人机验证等待页的提示语，不是文章正文，没有可供摘要的段落。
- 🔍 **无法提取要点**：由于缺少产品名、版本号、API 标识和技术机制描述，无法整理出有效的技术条目。

### [Mailflare — 开源 Google Workspace 替代方案](https://mailflare.co/?ref=tailwindweekly.com)

Custom-Domain Email 提供面向自有域名的快速、专注收件箱：用户可在无限域名上收发邮件，并整合会话、富文本、附件、别名、签名、稍后提醒、撤销发送和跟进提醒等常用能力，强调高送达率与全文搜索。

- 🌐 **自有域名收发**：支持使用自己的域名发送和接收邮件，适用于多域名邮件场景。
- ⚡ **专注收件箱**：提供快速、聚焦的收件箱体验，并支持会话式线程查看邮件往来。
- 🛠️ **写信与提醒**：包含富文本格式、附件、别名、签名、稍后提醒、撤销发送和跟进提醒等功能。
- 🛡️ **高送达率发送**：强调外发邮件具备高送达率，面向依赖自有域名发送邮件的使用需求。
- 📦 **无限域名与别名**：支持无限域名和别名，便于按不同域名或身份管理邮件。
- 🔍 **全文搜索**：提供全文搜索，帮助用户快速定位收件箱中的邮件内容。

### [UI SDK](https://ui-sdk.dev/?ref=tailwindweekly.com)

面向 agent 的 UI 行为库把 Select 等组件拆解为 `createPopup`、`createSelection`、`createTypeahead` 等可复用交互行为，提供 50+ behaviors 和由同源行为构建的跨框架组件库。Agent 可借助 `UI SDK` skill 按需组合这些行为生成界面，并直接读取页面操作控件而非依赖截图，从而减少代码、提升生成正确率和操作效率。

- 🚀 **发布行为库**：推出供 agent 构建和驱动下一代用户界面的行为库，并配套组件库帮助起步，组件可在 React、Vue、Svelte、Solid、Web Components 和 Angular 中工作。
- 🧩 **拆分组件为行为**：不直接给 agent 一个 Select 组件，而是提供组成 Select 的 `createPopup` 负责打开定位关闭、`createSelection` 负责单选多选、`createTypeahead` 负责输入定位选项，从而可组合出 Select、autocomplete、combobox 或新组件。
- 📦 **50+ behaviors**：行为覆盖键盘导航、焦点、选择、弹层、拖放和屏幕阅读器支持，包括 `createRovingFocus` 的方向键移动与单一 Tab 停靠、`createPopup` 的屏幕内定位、`createSelection` 的 Shift/Ctrl 多选、`createReorder`、`createResize`、`createViewport` 以及只渲染可见行的 `createVirtualizer`。
- 🧠 **Agent 自动组合**：用户不需要手动使用行为；agent 根据组件需要选择 behaviors 并在目标框架中组合。`UI SDK` skill 让 agent 学习全部行为及其组合方式，从而写更少代码并提高正确率。
- 🎨 **同源跨框架组件**：组件库中的每个组件都由相同 behaviors 构成，示例包括 Color Picker、Token Input、Number Input、Switch、Resizable、Slider、Command、Accordion、Rating、Segmented Control、Calendar、Tabs、OTP Input、Tree 和 Toolbar。
- ⚡ **直接驱动界面**：Agent 可以读取页面并直接操作控件，不依赖截图，因此速度超过 2 倍，成本不到一半。
- 📚 **文档与提示词**：提供 Read the Docs 和 Copy Prompt 入口，便于将行为库和 `UI SDK` skill 接入 agent 并开始构建。

### [RenderPixels · 来自你的 AI 助手的像素级精确图像](https://renderpixels.com/?ref=tailwindweekly.com)

RenderPixels 推出一项面向 AI 助手的图像生成服务：助手把设计写成 HTML 和 Tailwind CSS 代码，RenderPixels 在真实浏览器中渲染，并按各平台要求的精确尺寸返回可直接使用的文件和永久链接，支持 Claude、Claude Code、ChatGPT、GrokBot 等支持带 OAuth 的远程 MCP 的助手。

- 🚀 **正式发布**：RenderPixels 让 AI 助手直接产出 Instagram 帖子（1080 × 1440）、X 头图（1500 × 500）、透明背景 logo（1200 × 480）、Open Graph 图片（1200 × 630）和整套 favicon（favicon.ico、apple-touch-icon、PWA 与 maskable 图标）等成品文件，页面称已渲染 1,200+ 张图片。
- 🧩 **核心机制**：助手负责写设计与代码，RenderPixels 在真实浏览器中渲染 HTML 和 Tailwind CSS，因此尺寸、文字与品牌色同描述完全一致；每次渲染会报告文字被裁剪以及字体或图片缺失，助手可修正后重试。
- 🔗 **接入方式**：通过 MCP 服务器 https://renderpixels.com/mcp 以 Streamable HTTP 远程接入，用 OAuth 登录授权，没有 API key；Claude 在 Settings → Connectors 添加自定义连接器，Claude Code 用 `claude mcp add` 命令，ChatGPT 在 Plugins 添加自定义 MCP 服务器并在对话中 @RenderPixels，GrokBot 则自行创建连接器。
- 📊 **效果对比**：同一提示词下，ChatGPT 内置图像生成器返回 1731 × 909、2.5 MB 的 PNG，而不是要求的 1200 × 630；RenderPixels 输出 1200 × 630、85 KB 的 PNG，不到一秒完成，且同一设计可一次性输出其他所有尺寸。
- 🎨 **多格式输出**：在 Claude 中图片直接出现在对话里并带 Download 和 Open image，其他助手返回带下载的预览页，分享图还会展示链接展开效果；每个文件都有可放进页面、meta 标签或消息的永久 URL。
- 🏢 **品牌套件**：可把配色、字体和 logo 存成品牌套件并按名称调用，一次请求即从同一设计生成 Instagram 帖子、X 头图、Open Graph 图和 Story 四张社交图，favicon 套件由第二次请求生成。
- 📦 **定价**：注册即得 50 次免费渲染，无需信用卡、无订阅；之后按一次性积分包购买：2,000 次 $10（每次 $0.005）、6,000 次 $25（$0.0042）、15,000 次 $50（$0.0033）、40,000 次 $100（$0.0025），积分不过期，一次渲染消耗一个积分，整套 favicon 仍算一次。
- ⚠️ **能力限制**：它不生成照片，只渲染 HTML 与 CSS，可绘制文字、形状和 SVG 插画，照片需通过任意 https URL 引入；字体支持 Google Fonts 或自有 .woff2；每次修改或修复都算一次新渲染并消耗额度。
- 🛠️ **免费工具**：无需账号即可使用单个免费工具，包括 favicon 生成器、PNG/SVG 转 ICO、Open Graph 检查器与生成器、meta 标签生成器，以及 YouTube、Discord、Twitch、X、LinkedIn、Instagram 等横幅和帖子制作工具。
- 🔑 **商用与数据**：生成的图片归用户所有，但需自行拥有所用字体、logo 和照片的授权；删除账号后渲染结果和图片会被删除，相关链接随之失效，需提前下载保存。

### [shadscan：审计 shadcn 应用的 UI 基础](https://www.shadscan.com/?ref=tailwindweekly.com)

总结失败：模型未返回符合格式的摘要。

### [Mimeo：掌控你的电子邮件营销技术栈](https://mimeohq.com/?ref=tailwindweekly.com)

Mimeo 将邮件营销自动化做成可自托管、可由人或 AI 代理共同维护的系统：流程由注册、购买或应用事件触发，邮件、序列和守卫规则既能在仪表盘编辑，也能以文件形式放在本地 manager repo 中由代理修改；发送走用户自己的 Postmark 或 Resend 账户，按一次性许可证收费，面向 opt-in 列表。

- 🚀 **自托管系统**：Mimeo 安装在用户自己的服务器上，仪表盘可管理人群、邮件、流程、序列、事件、标签与细分、购买历史和报告；同一套配置也可由代理以文件方式编辑，强调用户完全控制列表与自动化。
- 🧩 **事件驱动流程**：Flow 可由 `opted_in`、购买、应用活动等任意事件启动，并按标签或属性分支；示例中先检查 `customer` 标签，有则加 `founding-member`，无则发送 `emails/welcome.md`，并支持发送前测试。
- 🛠️ **Manager repo 与代理**：manager repo 把 `emails/`、`flows/`、`guards/`、`segments/`、`sequences/`、`templates/`、`fields.yml`、`settings.yml` 同步到 Mimeo，内含 `.claude/skills/`、`.mcp.json` MCP server 与 `CLAUDE.md`；Claude Code、Codex 及具备能力的代理可使用技能、MCP 和 API。
- 🛡️ **Guards 发送守卫**：Guards 是每次发送都检查的必须不事件规则：已退订者内置跳过并继续，`lifecycle_stage` 为 `churned` 退出流程，有 `stalled` 标签暂停等待，`customer` 跳过推销；退信、投诉、退订即时处理，发送前检查发件人、退订链接和抑制列表，大批量发送限速。
- 📦 **自有发送通道**：Mimeo 接入用户自己的 `Postmark` 或 `Resend` 账户，发送费用由服务商按量直接计费，送达率由服务商负责；Mimeo 负责发送侧校验、抑制与节奏控制。
- 🎨 **邮件内容编辑**：邮件可用 Markdown 或 HTML 编写，支持 `{{ first_name | fallback: "friend" }}` 个性化、问候语回退、If/then 区块、按钮与片段，面向每个收件人生成内容。
- 🔄 **迁移与使用边界**：可从其他平台迁移列表、标签、抑制历史和自动化；只服务 opt-in 列表，明确不支持冷邮件外呼，退订和投诉会立即抑制以保护域名声誉。
- 🔑 **许可证定价**：许可证 `$499` 一次，对应一个域名/一个列表的一次安装，首年含支持与更新，之后 `$199/yr` 自动续费；取消后 Mimeo 继续可用并保留覆盖期内发布的版本，暂存副本免费，不同业务、列表或客户需各自许可证。
- 🏢 **代部署服务**：Setup & Launch 以 `$999` 固定费用代为部署到用户服务器、连接发送账户、认证域名并导入列表；与许可证捆绑为 `$1,399`。
- 📊 **订阅者时间线与报告**：Subscriber 时间线记录 purchase、email_opened、tag_added、page_viewed、opted_in 等事件；报告展示近 30 天列表增长、新增、流失等指标。

### [Winc：用 Rust 构建的快速原生代码编辑器](https://winc.si/?ref=tailwindweekly.com)

Winc 发布 0.2.991，这是一款用 Rust 编写、基于自研渲染引擎的代码编辑器，主打轻量快速的编辑体验。页面给出的 macOS 实测数据包括 95 ms 冷启动到首帧、打开 100 MB 文件时占用 35 MB 内存、3.9 GB/4100 万行文件 154 ms 可编辑，以及 7.83 MB 的完整应用体积；同时展示多光标、查找替换、并排 diff、Git/终端、文档预览、主题和双语界面等能力，并标注 SSH/WSL 远程开发仍为实验性。

- 🚀 **正式发布**：Winc 0.2.991 提供 macOS 11 或更高版本、glibc 2.28 或更高版本的 Linux、Windows 10 1809 或更高版本下载，完整应用为 7.83 MB，一次下载后即可运行。
- ⚡ **性能数据**：macOS 实测冷启动到首帧 95 ms，打开 100 MB 文件时内存占用 35 MB，3.9 GB、4100 万行文件 154 ms 进入可编辑状态；官方说明结果会随系统负载略有变化，强调实测而非承诺。
- 🧩 **编辑核心**：支持多光标、查找替换、原生输入法和可选 Vim 模式，可在 GB 级文件中平滑滚动，并提供跟随光标的大纲；多光标、查找替换和并排 diff 在输入或滚动时即时响应。
- 🔄 **Git 与差异**：提供带词级高亮的并排 diff、按 hunk 暂存和冲突三方合并，确认后可提交并推送；提交图支持按作者、日期或路径过滤，可对任意行 blame，并查看 worktree 和 stash。
- 🛠️ **格式化与预览**：可调用 rustfmt、Prettier、Black、Ruff、gofmt 等格式化整份文件；Markdown 支持边渲染边编辑，并可预览 PDF、EPUB、DOCX 和电子表格。
- 💻 **终端与文件树**：终端支持垂直标签和任意 shell，按 Cmd+J 呼出或收起；一个窗口可放入多个文件夹，Cmd+P 打开文件，搜索遵循 .gitignore 规则，多个窗口共享进程和字形缓存以避免冷启动。
- 🌐 **实验性远程**：支持通过 ssh 打开远程文件夹并使用 Git 和终端，也可打开 WSL 中的项目；该能力在原文中明确标注为实验性。
- 🎨 **主题系统**：主打 Daylight、Rice Paper、Night Flight、Distant Hills 四款主题，另提供十二款主题，其中四款 Veil 面向背景图片；正文保持 7:1 或更高对比度，语法色共享同一明度并在色相上区分。主题代码新增 veil 字段，用于壁纸上的半透明卡片。
- 📚 **双语界面**：界面完整支持英文和简体中文，文案按 Apple Human Interface Guidelines 编写。
