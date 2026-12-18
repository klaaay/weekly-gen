# [Web Tools Weekly Issue #700 (JS Utils, Media Tools, Build Tools)](https://webtoolsweekly.com/archives/issue-700/)

### [错误](https://www.vpdae.com/redirect/klgyjjuk24xgn1s915ec0gp1zhl)

无法总结：获取内容时出错 - HTTPSConnectionPool(host='www.siteimprove.com', port=443): Max retries exceeded with url: /toolkit/aeo-checker/?utm_campaign=ww-q426-paved-nl-sponsorships&utm_medium=email&utm_source=paved&utm_term=web-tools-weekly&utm_content=nl&pvd_cid=m-30c20f6f-420-19693-1367-gtwkqwzfzvrn (Caused by SSLError(SSLEOFError(8, '[SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1010)')))

### [GitHub - lunariajs/lunaria：开源项目缺失的本地化管理工具链 · GitHub](https://github.com/lunariajs/lunaria)

Lunaria 是面向开源项目的本地化管理工具链，旨在帮助维护者并改善贡献者体验；目前处于公开测试阶段，官方提示可能出现破坏性变更。项目采用 MIT 许可，核心包为 `@lunariajs/core`，文档位于 lunaria.dev，并由社区与企业赞助支持开发。

- 🚀 **公开测试状态**：Lunaria 当前处于 public beta，官方明确提示可能发生破坏性变更，并建议遇到异常时在 GitHub 提交 issue。
- 💡 **项目定位**：定位为开源项目缺失的本地化管理工具链，强调既方便维护者，也对贡献者更友好。
- 📦 **核心包**：仓库中的核心包为 `@lunariajs/core`，其发布说明可在仓库的 Packages 区域查看。
- 🛠️ **工程结构**：仓库包含 `packages/core`、`docs`、`examples` 等目录，并使用 pnpm workspace、Turbo、Biome 和 Changesets 等工具管理代码与发布流程。
- 📊 **社区与许可**：项目以 MIT 许可开源，仓库约有 187 个 star、14 个 fork、2 个 watcher 和 186 次提交，开发由社区及企业赞助支持。

### [GitHub - bhouston/hdrify：读写HDR、EXR和UltraHDR JPG（增益图），包含色调映射和色彩空间支持 · GitHub](https://github.com/bhouston/hdrify)

HDRify 是一个纯 JavaScript 的开源图像编解码库，面向 HDR、EXR 与带增益图的 Ultra HDR JPEG，提供读写、色调映射和色彩空间转换能力，无需原生绑定即可在 Node.js、浏览器和 Web Worker 中运行，并配套 CLI、React 组件与 VS Code 扩展。

- 🚀 **核心发布**：HDRify 以 MIT 许可开源，可读写 Radiance HDR、OpenEXR、JPEG XL 以及 JPEG/R（Ultra HDR）增益图格式，并提供统一的浮点 RGBA 图像表示。
- 🧩 **统一读写模型**：所有读取器返回共享的 `HdrifyImage`（浮点 RGBA 像素），所有写入器接收该对象，因此格式转换只需一次读取加一次写入。
- ⚡ **压缩与增益图**：支持所有主要 EXR 压缩格式，以及 Adobe 与 Ultra HDR Gain Maps；同时提供缩放、翻转和色彩空间转换。
- 🎨 **内置色调映射**：内置 ACES、AgX、Khronos Neutral 和 Reinhard 四种色调映射器，并支持 `rec2020`、`srgb` 等色彩空间。
- 📦 **多形态交付**：仓库包含 `hdrify` 主库、`hdrify-cli`、`hdrify-react` 和 `hdrify-vscode-extension` 四个包，覆盖库、命令行、React 查看器及 VS Code/Cursor 插件。
- 🛠️ **使用示例**：在 Node.js 中可用 `readExr` 读取 EXR 后通过 `writeHdr` 输出 Radiance HDR；CLI 可执行 `hdrify convert input.exr output.jpg`；React 端提供 `ImageViewer` 组件。
- 🌐 **跨环境运行**：纯 JavaScript 实现且无原生绑定，支持 Node.js、浏览器和 Web Workers，并提供完整 TypeScript 类型支持。
- 📚 **文档与生态**：提供独立文档站、API 参考与入门指南；实现参考了 Three.js、Gainmap.js 和 OpenEXR 项目，作者为 Ben Houston，由 Land of Assets 赞助。

### [调查与表单管理软件 - SurveyJS](https://surveyjs.io/)

SurveyJS 是一组面向客户端调查和表单管理的开源 JavaScript UI 库，包含 Form Library、Survey Creator、Dashboard 和 PDF Generator，支持 React、Angular、Vue 3 与 Vanilla JS。它让团队在自有应用中完成动态表单渲染、拖拽式表单设计、结果可视化和 PDF 导出，并将表单与响应数据保留在自有数据库或基础设施中，从而在数据所有权、隐私合规和长期可控性上获得更大自主权。

- 🚀 **产品组成**：SurveyJS 提供四个核心 UI 组件：Form Library、Survey Creator、Dashboard 和 PDF Generator，均可在 GitHub 获取并集成到 React、Angular、Vue 3 或 Vanilla JS 应用。
- 🧩 **Form Library**：MIT 许可的轻量级组件，解析 SurveyJS 表单 JSON 并即时渲染动态交互表单，用于收集用户响应并发送到自有数据库；支持基础与高级题型、条件逻辑和校验。
- 🛠️ **Survey Creator**：白标拖拽式表单构建器，自动生成描述表单结构、布局、样式和行为的 JSON schema；提供 Toolbox 和 Theme Editor，并支持无代码配置高级逻辑、分支、默认值和计算。
- 📊 **Dashboard**：读取 SurveyJS JSON schema 识别数据类型，用交互式图表和表格展示调查结果；内含 Table View 组件，支持客户端或服务端分页与筛选。
- 📦 **PDF Generator**：根据 Survey Creator 生成的表单 JSON schema 复现表单布局和内容，可导出可编辑 PDF，也可用 Form Library 收集的响应预填 PDF 字段。
- ♿ **无障碍合规**：Form Library v2.1.0+ 与 Survey Creator v2.2.2+ 完全符合 WCAG、Section 508 和 ARIA 标准，并通过 Axe 验证；支持键盘导航、屏幕阅读器和正确的 ARIA 属性。
- ⚙️ **扩展与离线**：可定义独立或复合自定义题型并加入 Toolbox，扩展内置题型或集成 Angular、React、Vue 3 组件；离线时表单、主题和响应存于本地，恢复网络后自动同步，实现本地优先体验。
- 🔄 **前后端边界**：SurveyJS 库只负责前端，不包含后端，不存储、访问或跟踪数据；数据存储、处理和用户认证由应用后端负责。SurveyJS Studio 提供现成后端、API、用户管理和存储，可运行官方 Docker 镜像或分叉其 MIT 许可源码。
- 🔑 **许可与用量**：Survey Creator、PDF Generator 和 Dashboard 采用一次性开发者许可，可永久使用；首次购买包含 12 个月维护订阅及该期间发布版本的永久使用权，续订为 12 至 24 个月。管理员、受访者、表单数、提交量、上传量和功能均无限制。
- 🎨 **白标主题**：四个组件共享设计令牌系统和可复用主题，支持内置或自定义主题，也提供 Bootstrap、Material UI 和 shadcn/ui 主题适配器，以最少自定义 CSS 匹配现有设计系统。
- 🧠 **AI 辅助**：可通过 API 集成 AI，实现自然语言表单生成、翻译和智能内容建议；用户输入类似“Create a feedback form”的提示即可获得结构化表单及其 JSON schema。
- 🛡️ **自托管与合规**：敏感数据场景可通过自托管让调查和响应完全留在自有基础设施中，控制服务器与客户端之间的数据流；文章强调 HIPAA、FERPA、GDPR 等合规要求，以及匿名或聚合数据在小样本下仍可能识别个人。

### [GitHub - paper-design/shaders：可从 npm 安装或在 Paper 中设计的零依赖 canvas 着色器 · GitHub](https://github.com/paper-design/shaders)

Paper Shaders 是 Lost Coast Labs 开源的零依赖 HTML canvas 着色器库，可在 npm 安装或在 Paper 中可视化设计，并提供 React 与原生 JS 版本，用于网站背景纹理、形状和文字遮罩等场景。其核心是将常用着色器做成轻量、可动画、可高度定制的组件，并允许把设计结果导出为可运行于任意代码库的轻量代码。

- 🎨 **产品定位**：Paper Shaders 提供零依赖 HTML canvas 着色器，可在 npm 安装或在 Paper 中设计，用于网站背景纹理以及形状、文字遮罩，支持开启动画或保持静态并可高度定制。
- 📦 **安装与框架**：React 使用 `@paper-design/shaders-react`，原生 JS 使用 `@paper-design/shaders`，需固定依赖版本，因为 0.0.x 版本可能包含破坏性变更；Vue 等其他框架计划未来接受社区 PR。
- 🧩 **组件示例**：README 展示 `MeshGradient` 与 `DotOrbit`，可通过 `colors`、`distortion`、`swirl`、`speed`、`colorBack`、`scale` 等属性在代码中配置，也可在 Paper 中设计。
- ⚡ **设计目标**：让设计师以可视化方式使用常见着色器，并把成果直接导出为可在任意代码库运行的轻量代码；同时强调最大性能、视觉质量、易用抽象和广泛的浏览器与设备支持。
- 🛠️ **构建发布**：仓库使用 Bun 管理 monorepo，手动提升版本号后在顶层运行 `bun run build` 构建各包，运行 `bun run publish-all` 发布，`bun run publish-all-test` 可用于试运行。
- ✅ **许可使用**：项目采用 Apache 2.0，可用于商业网站、应用、游戏、视频、原型和内部工具等最终产品且无需可见署名；若作为其他着色器库、插件或工具的一部分再分发，需保留 LICENSE 与 NOTICE 文件。
- 📈 **社区数据**：仓库当前显示约 4.2k stars、199 forks、13 watchers 和 397 次提交，主题包括 React、shaders 与 WebGL。

### [LazyPromise](https://lazypromise.com/)

LazyPromise 是一个异步原语，在保持原生 Promise 熟悉语义的同时，支持自动传播取消、类型安全错误和依赖注入。它借鉴 Observable、原生 Promise 与 Effect 的设计，将单次触发 Observable 的取消传播能力与生成器语法等特性结合，旨在为 Signals 等场景提供更简单的异步方案，并避免同步重入问题。

- 🧩 **核心机制**：保留 Observable 自动传播取消的特性，但将其限制为单次触发，可视为 RxJava 中 Single 的 JavaScript 近亲；这种单次触发的 Observable 与 Signals 互补，并避免同步重入问题。
- 🔄 **Promise 兼容**：API 不仅类似原生 Promise，除文档特别说明外还遵循其全部细节；原生 Promise 是 eager 的且取消需要 AbortController 管线，LazyPromise 则在此基础上提供自动传播取消。
- 🎯 **类型安全与注入**：参照 Effect，支持类型安全错误和依赖注入，同时保持简单。
- ⚙️ **生成器语法**：支持生成器语法，与类型安全错误和依赖注入一起构成 LazyPromise 的异步编程能力。

### [GolemUI：适用于 React、Angular、Vue、Lit 的动态表单库](https://golemui.com/)

GolemUI 是一个动态表单引擎，可用一份 JSON 文档或 JSON Schema 定义表单的数据、UI、状态、条件、校验和布局，并在 React、Angular、Vue、Lit 以及无框架的 Web Components 或纯 JS 中渲染。文章通过注册与订单示例，并与 JSON Forms、RJSF、FormKit、ngx-formly 逐项对比，强调其单一文档、默认严格 CSP、命名状态、异步选项、计算值、条件校验、完整布局与组件、SSR 和开发工具链，同时指出各竞品在部分能力上需要扩展、付费或存在限制。

- 🚀 **产品定位**：GolemUI 定位为动态表单引擎，支持用 JSON 或 JSON Schema 定义表单，并以 React、Angular、Vue、Lit 及纯 JS 或 Web Components 渲染。
- 📦 **双文档格式**：原生 JSON 文档可描述 `states`、`include`、`readonly.locked`、`disabled.locked`、`label.locked` 等动态绑定；也可直接使用 JSON Schema，示例覆盖 `$ref`、`oneOf`、`if/then`、`enum`、`format` 和 `minItems`。
- 🧩 **单一文档**：数据、UI、布局、条件和校验集中在同一份文档中；对比中 GolemUI 在“一份文档同时描述数据与 UI”和“原生 JSON 或 JSON Schema 任选”两项均为 `Yes`，而 JSON Forms、RJSF 仅支持 JSON Schema，FormKit 仅支持自有格式。
- 🛡️ **严格 CSP**：默认满足严格 CSP 且无需配置；对比测试称 JSON Forms 在 `script-src 'self'` 下因 Ajv 使用 `eval` 完全不渲染，RJSF 校验抛错，ngx-formly 的字符串表达式使用 `eval`，FormKit 免费核心通过。
- 🔄 **命名状态**：通过 `states` 集中声明 `isTeam`、`locked` 等命名状态，再以 `readonly.locked`、`disabled.locked`、`label.locked`、`hint.locked` 复用；对比中 ngx-formly 以 `formState` 实现，其余库需要逐字段重复或手写逻辑。
- 🌐 **异步选项**：下拉框可通过 `on.load` 和 `on.change` 加载国家、城市等 API 选项，并用 `include.when` 控制依赖字段显示；对比称 ngx-formly 的 `props.options` 可直接接受 Observable，其他库通常需自定义组件或手动请求。
- 💡 **计算文本**：显示区域可用 `{{$form.firstName || 'You'}}` 等插值生成摘要文本；对比中 FormKit 用 `$:` 与 `$get()`，ngx-formly 用 `expressionProperties`，JSON Forms 和 RJSF 需要手写派生逻辑。
- ✅ **条件校验**：校验信息可内联在字段的 `validator` 中，`Seats` 仅在 `plan` 为 Team 时显示并校验必填且 `minimum: 2`，错误消息可自定义；对比称 JSON Forms 的必填星号不随 `if/then` 变化，FormKit 无 `required_if` 规则。
- 🎯 **校验时机**：对比矩阵显示 GolemUI 支持选择错误显示时机；RJSF 6 的 `liveValidate` 支持 `false`、`onChange`、`onBlur`，FormKit 的 `validationVisibility` 支持 `dirty`、`blur`、`submit`，ngx-formly 则直接使用 `modelOptions.updateOn`。
- 🎨 **布局能力**：支持网格布局与列宽配置，示例用 `size: 5` 和 `size: 7` 划分首尾名字段；对比矩阵显示 GolemUI 同时支持不同宽度列、响应式换行、标签页和折叠面板，而竞品多为部分支持或需自定义模板。
- 🧩 **组件与主题**：内置 calendar、list、currency、password、numberInput、radiogroup、tags、markdown、dateInput、textarea 等组件，支持主题化、headless 模式及 MUI、Ant Design、Chakra UI、HTML5 或自有组件集成。
- 📦 **文件与数组**：支持文件上传、可增删行的 repeater 和日期时间范围选择；对比中 RJSF 用 `format: data-url` 内置文件组件，FormKit Pro 的 repeater 和 date picker 付费且需密钥，ngx-formly 需自定义 `FieldArrayType` 或 `ControlValueAccessor`。
- 🌐 **跨框架与无框架**：同一文档和同一套控件可在 React、Angular、Vue、Lit 四个框架渲染，也可通过 custom element 以无框架方式挂载；对比中 RJSF 仅 React，ngx-formly 仅 Angular，FormKit 不能脱离 Vue 运行。
- 🧭 **服务端渲染**：为四个框架提供 SSR 文档，并给出 Next、Nuxt、Analog、Astro 的 starter；对比中其他库多依赖宿主框架的 SSR 能力，未提供独立服务器入口。
- 🛠️ **开发工具链**：提供 TypeScript 的 `gui.*` 工厂以获得自动补全和类型检查并输出纯数据；MCP server 可校验定义、类型检查 `gui.*` 代码并从 JSON Schema 或 OpenAPI 操作生成表单；agent skill 与 CLI 可用一条命令安装并在 CI 运行相同检查。

### [Persona：VanillaJS 智能体 UI 库](https://www.persona-chat.dev/)

Runtype 推出 Persona，一款面向 Web 的纯 JavaScript agentic 前端 UI 库，主打轻量、可扩展与 WebMCP 原生，可接入任意 SSE 后端，并以浮窗、停靠或全屏形态嵌入现有应用；其 V5 预览提供新的默认配置。Persona 通过标准化的页面工具调用、Shadow DOM 样式隔离、可插拔 SSE 解析和三层主题令牌，让开发者无需重写后端或应用即可为页面加入可操作应用的对话式助手。

- 🚀 **产品定位**：Persona 是 Runtype 打造的纯 JS agentic 前端 UI 库，支持 npm 安装 `@runtypelabs/persona`，可运行在任意技术栈和任意 SSE 后端上；当前页面还提供 V5 预览的新默认配置。
- 🧩 **三种布局**：支持 floating、docked、fullscreen 三种形态，通过 `launcher` 配置切换而无需改动 agent 或应用。floating 为默认角落启动器，无需布局配置；docked 将 `target` 指向要包裹的列并设置 `mountMode: "docked"`、`dock.side` 和 `dock.width`；fullscreen 设置 `enabled: false` 和 `fullHeight: true`，可选 artifact 分栏。
- 🔗 **WebMCP 工具调用**：页面通过 `document.modelContext.registerTool` 注册搜索、购物车、预订、表单等工具，Persona 通过 WebMCP 发现这些工具，在调用前请求用户批准，并把结果流式写回对话；工具逻辑仍保留在页面代码中，无需后端集成。
- 🛡️ **样式隔离**：使用 Shadow DOM 渲染和带前缀的 CSS，使 widget 与宿主页面样式相互隔离，避免样式泄漏；可作为即插即用组件嵌入任意页面。
- 🌐 **SSE 流式传输**：内置 SSE 流式传输和可插拔解析器，可通过 `customFetch` 与 `parseSSEEvent` 适配任意请求和事件结构；Runtype 是快捷路径而非必需依赖。
- 🎨 **主题体系**：提供 palette、semantic、component 三层令牌树，支持深色模式和实时主题编辑器，可在不 fork widget 的情况下匹配品牌样式。
- 📦 **集成示例**：提供可直接克隆和改写的示例，覆盖裸 script tag、AI SDK + WebMCP、OpenAI Agents、LangGraph.js、AI SDK + Responses、eve（beta）、Hono、Express、SvelteKit 和 Runtype proxy 等后端形态。
- ⚙️ **CLI 快速接入**：运行 `npx @runtypelabs/cli@latest persona init` 可创建 agent、生成 client token 并输出可粘贴的安装片段；默认挂载到 `body`，传入 `--target-selector "#chat"` 可指定容器；需要服务端流控制时可使用 `@runtypelabs/persona-proxy`。

### [GitHub - veniameen/gotipe：用于 Markdown 文件的块编辑器。为实现最小差异，源快照在周围语法允许的范围内保留未更改块的格式。MIT 核心及适用于 React、Vue、Svelte 和 Solid 的无头适配器。商业版 React UI 和主题。· GitHub](https://github.com/veniameen/gotipe)

GoTipe 是一个面向以 Markdown 存储文档的应用的块编辑器项目，核心特点是通过 source snapshot 复用未改动块的原始字节，在周边语法允许时尽量减少 Markdown Diff；项目提供 MIT 许可的无头核心及 React、Vue、Svelte、Solid 适配器，以及商业许可的 React 成品 UI 和主题，并以自研 TypeScript 与 Rust/WASM 引擎支撑事务、历史、CRDT 协作和离线合并。

- 🧩 **最小化 Markdown Diff**：GoTipe 用 source snapshot 记录未改动块的原始字节，在周边 Markdown 语法允许时尽量复用，从而把编辑造成的 Diff 限制在改动处；例如把缩进代码块移到列表旁可能需要补代码围栏。PageEditor 自动管理快照，无头集成则将其与文档一并保存并在保存时使用。
- 📦 **分层与许可**：无头核心及 React、Vue、Svelte、Solid 适配器采用 MIT 许可，界面由开发者自行构建和样式化；成品 React UI（PageEditor、BlockEditor）与 @gotipe/theme 主题使用商业许可，许可文件随包提供。
- ⚙️ **核心引擎**：GoTipe 自研 TypeScript 与 Rust/WASM 引擎、Markdown 编解码器、事务、历史和 CRDT，不依赖 Tiptap 或 ProseMirror，同一文档与事务契约同时服务无头适配器和成品 UI；engine: 'js' 无需 WASM 且适合严格 CSP，engine: 'wasm' 启用 Rust 与协作，engine: 'auto' 尝试 WASM 并在模块不可用时回退 JS，但模式和文档错误不会被切换引擎掩盖。
- 🔄 **协作能力**：CRDT 可让两个 React 编辑器在无服务器条件下同步，并支持在 Rust 中合并离线编辑；无头 WASM 对等端可在显式保存状态到 Node 文件后以新 peer ID 重开并合并。保存由应用代码负责，无需浏览器或云账户。
- 🛠️ **快速集成**：React 与 shadcn/ui 项目可通过 npx shadcn@latest add https://gotipe.com/r/markdown-file.json 添加 MIT 组件，并用 onSave(fileId, text) 接收编辑后的文本；也可安装 @gotipe/block-editor 获取自带工具栏和斜杠菜单的成品编辑器。PageEditor 支持 notion（默认）、docs、modern、minimal 视图，文件可由 host.saveAsset 和 host.resolveAsset 管理，未配置 host 时小文件以 data URL 内嵌，getJSON() 返回完整富文档结构。
- 🧠 **AI 代理支持**：GoTipe skill 可帮助编码代理完成编辑器安装与集成调试，支持用 gh skill install 安装到 Codex、GitHub Copilot 或 Cursor，也可用 npx skills@1.10.0 add（Node.js 22.20 或更新版本）或 Claude Code 插件；代理指南还提供可运行的 Markdown 校验、适配器选择、Tiptap 迁移与离线恢复入口。
- 🏢 **自托管后端**：GoTipe Cloud 是供自行部署的后端源码，包含 API、WebSocket、PostgreSQL、后台导出与 AI 适配器；项目不提供托管版 GoTipe Cloud，保存、权限和页面结构由应用自行负责。
- 💻 **示例与导出**：项目提供 Next.js App Router 与 Vite + React 起步模板，以及 React/Vue/Svelte/Solid 集成、浏览器和 Node.js 的 Markdown 转 PDF/DOCX、@gotipe/core/server 将保存的 JSON 渲染为 HTML 和纯文本等示例；PDF/DOCX 导出器按需加载，独立于主编辑器 WASM。

### [TitleArt — 让文字像1997年那样](https://titleart.dvy.io/)

本次请求中未提供可整理的文章正文，收到的内容仅为一段「Loading TitleArt…」加载占位文本，因此无法提取事件、主题或技术细节。

- ⚠️ **内容缺失**：输入仅包含「Loading TitleArt…」这一加载状态文本，不含标题、正文或版本信息，无法据此生成有依据的摘要。
- 🔄 **需要重发**：请补充完整的文章正文后重新提交，将按要求输出包含 overview 与 points 的简体中文技术周刊摘要。

### [GitHub - humanwhocodes/ico-to-png：一个将 ICO 图像转换为 PNG 的工具 · GitHub](https://github.com/humanwhocodes/ico-to-png/)

`@humanwhocodes/ico-to-png` 是一个零依赖的 JavaScript 工具包，用于解析 ICO 文件、提取其中嵌入的多分辨率图像，并在需要时将 BMP 图像转换为 PNG。它通过 `Uint8Array` 处理二进制数据，支持透明通道和多种 BMP 位深，适合处理 `favicon.ico` 等图标资源。

- 🚀 **包与安装**：项目以 npm 包 `@humanwhocodes/ico-to-png` 提供，安装命令为 `npm install @humanwhocodes/ico-to-png`，采用 Apache-2.0 许可证，所有逻辑使用纯 JavaScript 和 `Uint8Array` 实现，零依赖。
- 🧩 **提取全部图像**：`extractImages(icoData)` 从 ICO 数据中提取所有内嵌图像，返回对象数组，每项包含 `data`、`width`、`height`、`bpp` 和 `type`，其中 `type` 为 `bmp` 或 `png`，可处理包含多个分辨率图像的 ICO 文件。
- 🔄 **转换为 PNG**：`convertToPng(imageData, width, height)` 返回 PNG 格式的 `Uint8Array`；如果原图已经是 PNG 则直接返回，如果是 BMP 则转换为 PNG 并处理透明信息。
- 🎯 **批量与最大图接口**：`extractImagesAsPng(icoData)` 确保所有提取结果都是 PNG；`extractLargestImage(icoData)` 以原始格式返回最大图像；`extractLargestImageAsPng(icoData)` 则将最大图像转换为 PNG。
- ⚙️ **BMP 与透明支持**：完整支持 1 位、4 位、8 位、24 位和 32 位 BMP 图像，能够正确处理 alpha 通道和 AND mask，并可将内嵌 PNG 原样返回以提高效率。
- ⚠️ **bpp 值限制**：使用 `extractImagesAsPng()` 时，由 BMP 转换而来的 PNG 的 `bpp` 反映转换后的 PNG 数据，例如 RGBA PNG 为 `bpp = 32`，可能不再等于原始 ICO 条目头中的 `bpp`，调用方不应依赖其保留 ICO 头数值。

### [模型 API 最高可省 60% | OfoxAI](https://ofox.ai/hosted?utm_source=web_tools_weekly&utm_medium=newsletter&utm_campaign=hosted_patch_cost&utm_content=sponsored_text_2)

Ofox Hosted 推出针对 DeepSeek、Kimi 和 GLM 模型的启动优惠，允许开发者使用 `ofox/` 模型 ID，以低于厂商直连 API 的同等用量价格调用模型；该服务兼容 OpenAI SDK、收取 0% 平台费，并沿用现有 Ofox API key。其核心变化是采用全天统一费率，DeepSeek 优惠以厂商直连峰值价为比较基准。

- 🚀 **启动优惠**：Ofox Hosted 首批覆盖 DeepSeek V4 Pro、DeepSeek V4.1 Flash、Kimi K3、Kimi K3.1 Pro 和 GLM-5.3，用户通过 `ofox/` 前缀的模型 ID 调用即可享受 Hosted 价格。
- 📦 **价格与折扣**：每百万 token 的未缓存输入/输出价格为：DeepSeek V4 Pro $0.528/$1.584，对比 DeepSeek 直连峰值 $1.32/$3.96，低 60%；DeepSeek V4.1 Flash $0.12/$0.48，对比 $0.30/$1.20，低 60%；Kimi K3 $1.50/$7.50，对比 Moonshot 直连 $3.00/$15.00，低 50%；Kimi K3.1 Pro $1.40/$7.00，对比 $2.00/$10.00，低 30%；GLM-5.3 $0.56/$1.76，对比 Z.ai 直连 $1.40/$4.40，低 60%。
- ⚡ **全天统一费率**：Ofox Hosted 对所有时段使用同一价格，而 DeepSeek 的折扣幅度以 DeepSeek 直连 API 的峰值费率为比较基准。
- 🔄 **双路由切换**：同一模型可走 Ofox Standard 或 Ofox Hosted，两条路由各有独立模型 ID 和价格；例如 Kimi K3 的 Standard ID 为 `moonshotai/kimi-k3`，Hosted ID 为 `ofox/kimi-k3`。已有 Ofox 用户可保留 API key 和 base URL，只需切换模型 ID。
- 🛠️ **OpenAI 兼容接入**：Ofox 兼容 OpenAI SDK，注册并创建 API key 后，将 base URL 设为 `https://api.ofox.ai/v1`，再使用 `ofox/deepseek-v4-pro` 等 Hosted 模型 ID 即可；文档提供 Python、cURL 和 Node.js 示例，平台费为 0%。
- 📊 **费用估算示例**：费用估算器按未缓存输入和输出 token 计算，不包含缓存、工具调用或税费；以代码审查与修复负载为例，DeepSeek V4 Pro 估算为 $0.924，对比直连峰值价 $2.31 节省 $1.386，即 60%。
- 🔍 **计费说明**：节省金额按相同 token 用量对比 Ofox Hosted 与厂商直连 API 的列表价计算；实际请求按调用时 Ofox 账户显示的费率结算，估算结果需以账户实际计费为准。

### [Chartist](https://chartist.dev/)

Chartist 推出 v2，继续以纯 SVG 和 CSS 样式为核心，面向需要轻量、响应式且易于定制的图表用户。新版本提供组合图、容器级响应式、服务端 SVG 输出和开放渲染流水线，并按需打包；同时保留 1.x 代码兼容与 MIT 或 WTFPL 许可，配套工具提示、常用扩展和终端渲染等新包。

- 🚀 **v2 发布**：Chartist v2 上线，保留 1.x 代码兼容，仍以 MIT 或 WTFPL 开源；可通过 npm 安装 `chartist`，或以原生 ES module 从 CDN 加载。
- 🧩 **SVG 图表能力**：使用无依赖、无 canvas 的纯 SVG 渲染，支持折线、面积、散点、柱状（分组或堆叠）、饼图、环图、仪表盘及柱线组合图；组合图可为不同序列配置左右双 Y 轴。
- 🎨 **CSS 驱动样式**：所有元素输出可预测的 class，并可通过 `--ct-series-a` 等自定义属性、CSS 动画及 SMIL 控制颜色、线条和文本；动画会遵循 reduced motion 偏好。
- 🔄 **响应式机制**：响应条件可写成类似媒体查询的规则，也可按图表容器宽度触发；`container()` 仍属实验特性，当前需要 match-container polyfill，示例中可随宽度切换月份缩写与季度标签。
- ⚙️ **开放流水线**：图表经过 resolve、prepare、layout、compose、scene、render、mount 七个带事件的阶段；可在 `compose` 中修改、替换或装饰任意节点，插件复用同一事件，1.x 插件可通过 `fromLegacyPlugin` 运行。
- 📦 **按需体积**：只打包所导入的部分，核心 `chart` 为 5.8 kB，核心加 `lineChart` 为 14.5 kB；项目零依赖、使用 TypeScript 编写，并提供类型化函数式 API。
- 🌐 **服务端与场景渲染**：图表先构建为 scene，SVG 只是其中一种输出；`renderToString(toScene(config, size))` 可在无 DOM 环境生成 SVG 字符串，适用于 PDF、邮件和图片，同一 scene 还可由 `@chartist-js/terminal` 输出终端图表和 HTML 文本画。
- 🧪 **新增配套包**：`@chartist-js/tooltips` 提供鼠标、触摸和键盘提示，并在图表更新时保持值对应；`@chartist-js/essentials` 增加轴标题、趋势线、对数轴等层；`@chartist-js/terminal` 提供 `ct-cli` 和供 CLI 工具使用的 API。
- 📊 **对比与取舍**：官方在 2026 年 10 月 19 日测得折线图包体积为 14.5 kB，Chart.js 4.5.1 为 49.4 kB、ApexCharts 8.3.1 为 172.3 kB、Highcharts 13.1.1 为 104.7 kB；Chartist 的优势是纯 SVG、CSS 样式、SSR、无构建和宽松许可，但内置图表类型及 tooltip、zoom 等交互少于竞品，相关能力依赖插件。
- 🏢 **生态与采用**：截至 2026 年 10 月 19 日，月 npm 下载量 494k、GitHub 星标 13.4k、72.8k 个公共仓库依赖，项目自 2014 年累计 93 名贡献者；React、Angular、Vue、Node.js、R、WordPress、Blazor、Rails 等均有社区封装，且不强制使用封装。

### [Pele · 以可主题化 SVG 呈现的 Mermaid 图表](https://pele.run/)

Pele 是一个轻量级开源库，可将 Mermaid 语法渲染为 SVG，并通过 CSS 变量控制主题。它面向 Obsidian 的快速渲染与主题匹配需求而开发，支持 Mermaid 12.1.0 内置的全部图表类型，并以零直接依赖、更小体积和更快渲染作为与 Mermaid.js 的核心差异，采用 MIT 许可证。

- 🚀 **开源项目**：Pele 是轻量级开源库，可将 Mermaid 图表渲染为 SVG；项目为 Obsidian 快速渲染并匹配主题而开发，名称取自火山与火之女神 Pele，使用 MIT 许可证。
- 🧩 **渲染 API**：安装 `pele` 后，将 Mermaid 语法传给 `render()`，从返回对象中取 `svg` 并插入页面；示例为 `const { svg } = render(...)` 后写入 `innerHTML`。
- 🎨 **CSS 主题**：使用 `--pele-bg`、`--pele-fg`、`--pele-line` 等 CSS 变量设置颜色和字体，颜色变化无需重新渲染即可生效。
- ⚡ **性能对比**：原文称其零依赖、体积比 Mermaid.js 小 6 倍、最高快 500 倍；对比表列出 gzip 体积 230 kB 对 1.6 MB、渲染耗时 0.05–0.3 ms 对 6–82 ms、直接依赖 0 对 23。
- 📦 **Mermaid 兼容**：支持 Mermaid 12.1.0 内置的全部图表类型，并提供兼容性页面用于比较语法、布局和功能。
- 📱 **小屏适配**：在小屏幕上会调整布局，而不是仅缩放图表，以改善可读性。

### [GitHub - MartinDelophy/ai-video-editor：开源、本地优先的视频编辑器，创作者与AI智能体可在同一真实时间线上协同编辑 · GitHub](https://github.com/MartinDelophy/ai-video-editor)

Timeline Studio 是 MartinDelophy 开源的本地优先浏览器 AI 视频编辑器，让创作者与 AI agent 在同一真实多轨时间线上协作编辑，项目已获 1.1k Star、150 Fork。近期更新集中增强了节拍模板与转场、120 个音效、离线 4K 导出与时间线交互性能，同时完善多语言配音、本地音乐生成、字幕、修复与数字人等浏览器端 AI 能力，并通过 Agent Skill、无头命令运行器和 WebMCP 将可编辑 `.timeline` 项目作为事实来源。

- 🗓️ **11 月 13 日更新**：视频导入会批量提取时间线缩略图；预览拖动播放头时更紧跟且保持相同帧时序，在片段较多的项目中拖动播放头的计算负载进一步降低。
- 🗓️ **11 月 10 日更新**：媒体库新增 120 个可搜索、预览并加入时间线的音效，音效与音乐共用一条曲线，拖动中部可调音量、两端可设淡入淡出；Memory Vortex Beats 可在关键节拍添加音效，拖动选区会显示对齐参考线并让整组吸附且不改变片段间距。
- 🗓️ **11 月 9 日更新**：新增两个可编辑节拍模板：3D Perspective Beats 使用 4 条开场条和 16 张可独立替换的画中画卡片，Memory Vortex Beats 用 48 个槽位的照片或视频静帧组成彩绘玻璃隧道并完整播放；桌面端 Color Wheels 增加 RGB parade 以检查调色后的 SDR 电平，离线 4K 导出按需加载活动媒体以降低写入大型 MP4 和 MOV 时的内存压力。
- 🗓️ **11 月 8 日更新**：Replace Clip 对话框可拖动任一端点调整源边界，或拖动选区在不改变时长和速度的情况下移动；属性面板跟随选中片段，画中画设置支持滚动，预览中为视觉片段显示选中轮廓并在 Visuals 与 Overlay 片段上用菱形标记关键帧，可拖动菱形重定时；新增可编辑方块模板 Spinning Cards（四花色霓虹开场、10 个可替换节拍切镜、匹配速度的配乐），以及七面板开场、霓虹胶片环绕、同心涟漪切镜、交错遮罩切镜 4 个模板；WebMCP 现可预览和追加节拍模板、检查时间线效果并设置遮罩转场，Timeline Studio Skill 已记录该工作流。
- 🗓️ **11 月 7 日更新**：在 Special Effects 后新增 Templates 工作区，三面板蒙太奇可使用自有图片、视频和可选音乐，并在加入时间线前设置速度，模板设置位于右侧检查器且内置配乐跟随 BPM；半色调和多面板预览更流畅；右键主轨或画中画片段可用另一素材的选中范围替换并保留原时间线时序，替换对话框提供缩略图卡片、超过 4 个素材时的自定义横向滚动条，以及适配所选源范围所需的播放速率；预览会提前解码下一镜头和即将出现的画中画片段。
- 🌐 **Anna 在线版**：Anna 版支持用自然语言描述剪辑、基于简述和片段元数据审阅计划，并应用受支持的片段排序和简单 1x 视频裁剪；项目与媒体自动保存到 Anna 云存储，可用同一 Anna 账号在另一浏览器继续，本地项目检查点提供额外恢复途径；用户可继续精修多轨时间线、添加 AI 配音和手动字幕并导出 MP4。桌面预览仅基于元数据规划，不分析视频帧或音频，本地 AI 功能取决于 Anna 容器能力。
- 💬 **语音与字幕**：多语言配音包括中文及中英混合的 Hojo TTS Light 80M FP16 参考音色（晴岚、若溪），在 WebGPU 上自回归生成并在 WASM 上稳定解码波形；另含英文 Kokoro 82M，以及德语、西班牙语、法语、意大利语和巴西葡萄牙语的浏览器 Piper 音色。自动字幕使用 Whisper small q8 ONNX，支持波形感知计时和保守的中文识别清理。
- 🎨 **本地生成、修复与数字人**：Stable Audio 3 Small Q4 ONNX 通过 WebGPU 运行，支持翻译自由提示词、30/60/90/120 秒时长、波形感知长轨循环、模型持久缓存及自动加入 My Assets；YOLOS tiny 主体检测与 MODNet 人像抠图用于智能裁切、字幕避让和图像/整段视频背景移除；MI-GAN 支持多个限时修复区域的水印或物体移除，NanoVSR 644K 通过 WebGPU 对图像和视频做 4 倍修复并提供同步前后对比；AI 人声分离可提取 vocals 并将伴奏 stem 放到音乐轨；JoyVASA 音频转动作与 LivePortrait 神经渲染通过 WebGPU 提供 256px 预览和 512px 质量路径。
- 🧩 **模型分发与本地推理**：大模型采用懒加载、固定 revision 并由 Service Worker 缓存，受支持的工作流无需把项目媒体上传到编辑后端；浏览器 AI 模型同时镜像在 Hugging Face 和 ModelScope，中文界面及国内会话优先 ModelScope，其他地区优先 Hugging Face，运行时会记住首个可用源并在需要时自动回退；两个提供方共享缓存标识，切换路由不会重复下载同一 revision。
- 🛠️ **Agent Skill 与无头工作流**：仓库提供面向 Codex、Claude Code、Copilot 和 Gemini CLI 的 AI Video Editing Skill，由 edit-timeline-studio 支撑检查素材、描述可逆编辑、通过浏览器兼容路径操作编辑器、校验声明式编辑计划并验证轨道、转场、字幕、叠加、可听音频和导出产物。版本化无头运行器可检查和校验项目、事务式应用受支持操作、执行 dry run、使用幂等操作 ID，并写出新的 `.timeline` 归档而不重写媒体文件，还可把 Visuals + Voiceover + Music 子集渲染为 H.264/AAC MP4；浏览器 WebMCP 提供 21 个工具，覆盖结构化检查、26 个已审查的视觉/字幕/音频/标记/构图操作、素材与画中画插入、渲染帧和音频采样、本地配音与转写、受保护撤销、保存与可取消的视频导出。
- ⚡ **编辑与导出能力**：编辑器提供连续主视觉轨与限时画中画叠加轨、字幕/贴纸/配音/分离源音频/音乐独立轨、画布内直接选择/移动/等比缩放/旋转/遮罩/滤镜/效果/动画/速度/显式关键帧，以及桌面端可关键帧化的四向调色；支持 CapCut 式吸附、对齐参考线、片段菜单、分割/复制/删除、时间线缩放、撤销重做和可移植 `.timeline` 项目。预览使用原生媒体播放，导出走独立的确定性离线渲染路径，通过 WebCodecs 合成 MP4/WebM 并保留 MediaRecorder 回退；应用是可安装 PWA。
- 🧭 **路线图与贡献方向**：当前重点是扩展版本化命令注册表、加固确定性离线导出和提升时间线编辑可靠性；下一步是扩大无头渲染一致性及已审查的浏览器 WebMCP 命令子集；后续计划加入协作审阅工作流、插件扩展面以及更多可在本地验证的 AI 模型。项目欢迎浏览器媒体、WebCodecs、WebGPU/ONNX、时间线 UX、本地化、测试和文档方向贡献。
- ⚠️ **运行要求与许可边界**：本地运行要求 Node.js 20+ 和现代 Chromium 浏览器，最重的 AI 工作流推荐 WebGPU，首次 AI 运行可能下载模型文件，之后复用浏览器缓存；Skill 当前 CLI 要求 Node.js 22.20.0 或更高，GitHub CLI 安装需 2.90.0 或更高，可加 `--pin v1.0.8` 安装已测试版本。项目原创源代码采用 MIT 许可证，但该许可不自动适用于第三方模型、权重、数据集、字体、库存媒体等随附或远程下载资产，再分发或商用前应查阅 `MODEL_LICENSES.md`。

### [phoria2](https://kevs3d.co.uk/phoria2/)

Phoria 团队推出 phoria2，这是一个面向 Web 的小型高性能 JavaScript 3D 库，可在 WebGL 2 渲染器上绘制图表、带标签的场景、仪表盘和产品展示器，其 API 易于上手，并且从设计之初就同时面向人类开发者与 coding agent。它提供 PBR 材质、实例化、标签、拾取、阴影、粒子与 glTF 模型等能力，同时无运行时依赖、采用纯 ES modules，且仅在场景发生变化时重绘；包名为 `phoria2`，可在 npm 安装，并采用 MIT 开源协议；它也是对 2013 年基于 canvas 2D 上下文的 phoria.js 的重写。

- 🚀 **正式发布**：phoria2 已发布，可通过 `npm install phoria2` 安装；它面向需要在网页中制作图表、带标签的场景、仪表盘和产品查看器的用户。
- 🧩 **核心机制**：phoria2 使用 WebGL 2 渲染器，API 可以在一两个下午内学会，设计目标是让人类开发者和 agent 都易于使用。
- 🎨 **功能覆盖**：它支持 PBR 材质、实例化、点、线、标签、拾取、阴影、粒子以及 glTF 模型。
- ⚡ **轻量高效**：它没有运行时依赖，采用纯 ES modules；视图只在有变化时才绘制。
- 💡 **配置校验与可操作的报错**：每个配置项都会经过校验；出错时会返回详细说明如何修复的错误信息，供开发者或 coding agent 直接依据修改。
- 📦 **开源与资料**：它采用 MIT 许可；GitHub 上提供代码、文档和一个 React 示例。
- 🔄 **重写背景**：phoria2 重写了 2013 年的 phoria.js，后者当时使用 canvas 2D 上下文绘制 3D 图形。

### [Master Icons — 界面的视觉图标](https://icons.master.co/)

Master Icons（Alpha）发布 955 个界面图标，每个图标提供 16、20、24 px 三种原生尺寸，sharp、soft、rounded 三种圆角，以及 0.75–2.5 的可调描边，合计九种绘图；同一几何体系以 @master/icons 及 React、Vue、Svelte、Preact、Astro 适配包发布到 npm，面向需要跨界面、跨框架保持图标一致性的设计与开发团队。

- 🚀 **Alpha 发布**：@master/icons 已在 npm 发布，包含 955 个图标、64 个分类，覆盖界面、编辑、媒体、商务等；每个图标均按原生尺寸审查。
- 🧩 **九种绘图**：每个图标有 16/20/24 px 三种尺寸与 sharp/soft/rounded 三种圆角组成的九种绘图；小尺寸母版会删减细节而非简单缩小，圆角会重绘轮廓和内部空间，不只改变线接头。
- 🎨 **可调样式**：尺寸可选 16、20、24 px，圆角对应 r 0、1.5、3，描边从 0.75 到 2.5、以 0.25 为步进；较粗描边采用校正几何，以保持小 counter 开口。
- 📦 **六种包**：同一几何提供 @master/icons 与 React、Vue、Svelte、Preact、Astro 适配包，可传 size、corner、strokeWidth，也可从 /20/soft 等固定入口只引入一个母版以减小包体。
- ♿ **无障碍与方向**：图标默认作为装饰性内容，标注后才有语义；方向性图标会在 RTL 布局中镜像，其余图标保持原有方向。
- 🛠️ **AI 辅助安装**：可通过 AI coding agent 完成安装并检查首个图标，同时提供安装指南与按原生尺寸浏览图标集合的入口。

### [GitHub - PureJsImage/PureJsImage：面向 Node.js、浏览器和 AWS Lambda 的低内存 JavaScript 图像处理。使用零依赖 TypeScript 编解码器调整照片大小并读取科学图像。· GitHub](https://github.com/PureJsImage/PureJsImage)

PureJsImage 0.26.0 以零运行时依赖的 TypeScript 编解码器，为 Node.js、现代浏览器和 AWS Lambda 提供低内存图像处理，覆盖照片缩放与转换、动画、元数据、科学影像和地理栅格，并强调像素级可验证输出。其意义在于把同一套无需原生二进制的图像管线带到浏览器与无服务器环境，同时通过流式、分块和内存预算控制避免一次性解码整幅大图。

- 🚀 **项目当前状态**：`purejsimage` 0.26.0 已提供核心库与按需 codec 和入口导入，要求 Node.js 22 或更新版本，并在 Node.js 22、24、26 上测试；公共 API 仍为 pre-1.0，可能继续出现破坏性调整。
- 📦 **格式覆盖与边界**：普通图像管线支持 14 种格式读取和 13 种写入，包括 JPEG、PNG、WebP、AVIF、JPEG XL、GIF、BMP、TIFF、ICO、JPEG 2000、Radiance HDR、QOI、Netpbm/PFM 和 TGA；另有 106 个科学读取器和 7 个地理栅格读取器。HEIF/HEIC 为实验性、只读且需单独导入，并明确提示 HEVC/H.265 第三方专利风险。
- 🧩 **低内存管线**：支持按行、条带、瓦片或区域处理，并通过 `toSink`、`nodeSink`、`webSink` 流式写出；`maxWorkingBytes` 为单次 JPEG 缩略图或多尺寸输出预留受管缓冲，规划器会报告 `requiredBytes`、`fits` 和缓冲清单，超出预算抛出 `LIMIT_EXCEEDED`。默认 `maxInputBytes` 为 32 MiB，预算不覆盖调用方输入、sink 存储、JavaScript 对象和运行时开销。
- 🎯 **有界编码与多尺寸输出**：`encodeToSize` 面向静态 JPEG 或有损 WebP 搜索满足 `maxBytes` 的最高质量，限制包含文件头和保留的元数据，支持 `minQuality`、`maxAttempts`（1 到 100，默认 10）和 `fallbackWidth`；失败时 sink 不被触碰。`variants` 可按名称一次生成多份 JPEG、WebP、PNG 或 AVIF，匹配尺寸共享重采样行，每趟最多 8 个编码器，默认分组上限为 64 MiB 或 `maxDecodedBytes` 取较小者。
- 🎨 **编辑与合成工具链**：`purejsimage/rgba`、`geometry`、`drawing`、`text`、`filters`、`statistics`、`smart-crop` 等入口覆盖圆角、蒙版、边框、裁剪、旋转、矩形、椭圆、路径、渐变、阴影、TTF/OTF/WOFF 文本、模糊、锐化、卷积、阈值、色彩调整、直方图、调色板、Otsu 和 normalize；`fromRaw`、`toRaw`、`fromCanvas`、`fromImageData`、`toImageData` 便于像素级集成。
- 🔄 **动画与多帧**：APNG、GIF、动画 WebP 和受支持 HEIC 序列支持整段转换、逐帧处理以及 `frameRange`、`delayMs`；`maxAnimationPixels` 可限制总源像素，示例值为 100,000,000。GIF 延迟按 10 ms 取整且透明度为 1 bit，WebP 循环次数上限为 65,535，APNG、GIF 和 WebP 均以 0 表示无限循环；`encodePngAnimation` 接受完整 RGBA8 帧的可迭代对象。
- 📝 **元数据与输出**：`autoOrient` 可按 EXIF 或 XMP 方向校正；JPEG 可用 `jpegMetadataSink` 或 `writeJpegMetadata` 写入 DPI、EXIF、XMP，`readXmp` 和 `writePhotoMetadata` 可在单个 JPEG、静态 PNG 或 WebP 间复制 XMP。替换 EXIF 会丢弃旧标签，若像素仍依赖方向需同时保留 orientation。`toBuffer({ resolveWithObject: true })` 返回 `data` 以及宽高、格式、MIME、通道数和字节数；`toDataURL` 和 `toBase64` 适合小图，`toFile` 和 `toSink` 默认返回 `undefined`。
- 🔍 **JPEG XL 与增益图 HDR**：JPEG XL 静态有损编码在文档化整数子集上稳定，无损为默认，`transcodeJpegToJpegXl` 可保留合格 JPEG 原始字节以便逐字节恢复；有损动画仍为实验性。`purejsimage/hdr` 提供 Ultra HDR 和 ISO 21496-1 增益图 JPEG/AVIF 的行块渲染，支持 `displayBoost`、裁剪缩放后重编码以及 `gainMap: false` 去除增益图，JPEG 增益图输入仅限 SDR primary。
- 🧪 **科学影像与地理栅格**：`purejsimage/scientific` 返回原始数值样本、轴、通道、校准、光谱、平面和体数据，读取器可按区域或瓦片直接读取；读取器不代表可写入，也不覆盖所有仪器或容器变体。`purejsimage/geo` 使用显式读取器处理 GeoTIFF 和 COG、GeoZarr、world file、ENVI、Esri ASCII Grid、SRTM HGT 以及经典 NetCDF/CF，提供 CRS、仿射、边界、区域、概览和受支持重投影；普通 TIFF 管线不会自动应用地理参考。
- 🌐 **浏览器与可选加速**：浏览器从 `purejsimage/browser` 导入，输入使用 File、Blob、ArrayBuffer 等，不支持本地路径和 `toFile()`，应返回 Blob 或字节；`purejsimage/worker` 支持可转移缓冲、进度、取消和 `maxQueuedBytes`。可选 WASM 加速 JPEG、PNG、WebP 与 resize，默认 TypeScript 路径不会加载；Node 端 PNG 可用 `open(..., { threads })` 在 libuv 线程池并行压缩，单图最多 4 个任务。
- 📊 **体积与基准**：0.26.0 度量显示核心 API 的 minified JavaScript 为 27.9 KiB、gzip 10.5 KiB，常用 Web codecs 为 935.6 KiB、gzip 356.7 KiB。2026-12-16 基准中，24 MP 照片管线 TypeScript 路径峰值 RSS 为 125.2 MiB，比 Jimp 的 383.4 MiB 低 67.3%；12 MP JPEG 缩放到 1200 px 用时 404 ms，启用可选 WASM 后为 163 ms，浏览器和设备速度可能不同。

### [适用于任意规模时间序列工作负载的 Postgres | Tiger Data](https://www.tigerdata.com/go/trial?utm_source=clickrelay&utm_medium=paid_newsletter&utm_campaign=tiger-cloud-free-trial-1-000-credits&utm_content=web-tools-weekly)

Tiger Data 通过 Tiger Cloud 展示其面向时序工作负载的 Postgres 能力，强调单服务可承载大规模指标数据，并通过读写分离、存算分离、高可用、合规、可观测性和生态集成等服务 IoT 等场景。

- 📈 **单服务规模**：官方展示单个 Tiger Cloud 服务的实际规模可达每天 3 万亿条指标、3 PB 数据和 1 quadrillion 个数据点。
- 🧩 **读写分离与分层存储**：使用最多 10 个节点的副本集分离读写，并采用 SSD/S3 分层存储，以支持低成本、可扩展的大容量存储。
- ⚙️ **存算分离**：计算与存储解耦，可分别独立扩展，以降低成本并优化性能，同时避免为空闲容量付费。
- 🛡️ **高可用与合规**：提供多可用区集群、自动故障转移、时间点恢复和跨区域备份；符合 SOC 2、HIPAA 和 GDPR，支持常开加密、SSO、RBAC 和审计日志。
- 📊 **深度可观测性**：通过查询钻取和仪表盘查看性能与错误，并将指标发送到 CloudWatch、Datadog 和 Prometheus。
- ⚡ **快速部署与管理**：可在数分钟内开通数据库，并通过 SQL、CLI、Terraform、Cursor 或 Claude Code 进行管理。
- 🌐 **云与生态集成**：支持与首选云厂商以及更广泛的 Postgres 生态集成。
- 🏢 **企业级支持**：提供合同化 uptime SLA、区域数据隔离、企业合规认证，以及 7×24 全球 Postgres 专家支持和保证的企业响应时间。

### [x18n：经过检查与维护的 i18n 文件](https://x18n.dev/)

x18n 是一款围绕多语言（i18n）文件维护的工具，会读取项目的 locale 文件和翻译调用，报告缺失、未使用和损坏的 key，并在不破坏文件格式的前提下修改 locale 文件，面向开发者、CI 和编码代理。它支持 CLI、交互式 UI 和 VS Code，使用同一套配置与检查；它可从项目依赖中自动检测 i18n 库并定位 locale 文件，无需配置即可启动。

- 🚀 **工具定位**：x18n 读取 locale 文件与项目中的 translate 调用，报告缺失、未使用和损坏的 key，并可修改 locale 文件而不破坏其格式，服务于人工维护、CI 与编码代理。
- ⚙️ **零配置启动**：在项目根目录运行即可，无需配置：它从依赖中检测 i18n 库并自动查找 locale 文件；`x18n init` 会根据检测到的预设和 locale 文件写出 `x18n.config.ts`。
- ✅ **检查与状态**：`x18n` 显示项目状态，包括各语言覆盖率以及资源、key 和调用次数；`x18n check` 检查缺失、未使用和损坏的 key，类似 `tsc --noEmit`，遇到错误时退出码为 1；所有命令都提供 JSON 输出。
- 🔧 **键查询与重命名**：`x18n get` 查看某个 key 在所有语言中的值及代码使用位置；`x18n search` 根据应用展示的文本反查 key；`x18n rename` 在所有语言和所有调用处同步重命名，加 `--dry-run` 可先查看 diff 而不写入。
- 🌐 **浏览器 UI 与 MCP**：`x18n ui` 在浏览器中以表格浏览并编辑所有 key，入口带有 auth code 或 OTP 链接；同时在同一端口的 `/__mcp` 提供 MCP 服务与 Bearer token，供代理使用。
- 🎨 **VS Code 集成**：在编辑器中直接以翻译文本替代 key 显示，支持跳转定义、查找引用，并可跨代码和所有 locale 文件重命名。
- 🧩 **预设与插件**：为 i18n-ally 支持的每个框架提供预设，从依赖自动检测，包括 `vue-i18n`、`i18next`、`next-intl`、`ngx-translate`、Laravel、Rails、Flutter 及其他 21 个；可通过 YAML 文件或类型化 TypeScript 插件新增库、文件格式或检查。
- 🔄 **从 i18n-ally 迁移**：`x18n migrate i18n-ally` 可将原有设置和自定义框架转换为 x18n 配置。

### [GitHub - agustinusnathaniel/xtarter：xtarter 技术栈：从精选模板搭建新的 JavaScript/TypeScript 项目（create-xtarter-app），并为现有项目应用生产级一致性配置（xtarterize）。· GitHub](https://github.com/agustinusnathaniel/xtarter)

xtarter 是一套面向 JavaScript/TypeScript 项目的脚手架与一致性工具链，由 create-xtarter-app 和 xtarterize 两个 CLI 组成，分别覆盖新项目创建与现有项目配置治理；两者均需 Node.js 24 及以上，xtarterize 还要求项目具备含 `name` 字段的 package.json 且已初始化 Git 仓库，目标是将生产级 lint、类型检查、CI、代码生成和编辑器设置等配置以可审查、可回滚的方式落地。

- 🚀 **双 CLI 定位**：create-xtarter-app 用于 Day 0，从精选模板创建内置最佳实践的新项目；xtarterize 用于 Day 1+，自动检测现有技术栈并应用生产级一致性配置，两个 CLI 均已发布且要求 Node.js 24 或更高版本。
- 🧩 **检测与执行流程**：xtarterize 读取 package.json、lockfile 和配置文件构建 ProjectProfile，将任务状态判定为 new、patch、skip 或 conflict，先展示计划再应用；写入时采用 deep merge 与基于 magicast 的 AST patching，并备份原始文件。
- 🛠️ **命令集**：提供 `init`、`query`、`sync`、`diff`、`check`、`doctor`、`add`、`restore`、`undo`、`list` 命令，支持自然语言搜索任务、预览待应用变更、审计当前一致性、诊断环境、恢复单个文件以及撤销上一次运行。
- 🌐 **支持的技术栈**：框架覆盖 React、React Native、Vue、Svelte、Solid、Node.js；打包器覆盖 Vite、Next.js、Expo、TanStack Start、Webpack、Rspack；样式覆盖 Tailwind、Vanilla、CSS Modules、Styled Components、NativeWind、Vanilla Extract；包管理器支持 pnpm、npm、yarn、bun。
- 🎨 **内置模板**：提供 next-chakra（Next.js + Chakra UI v3）、next-tailwind（Next.js + Tailwind CSS v4）、vite-chakra（Vite + React + Chakra UI v3 + TanStack Router）、vite-tailwind（Vite + React + Tailwind CSS v4 + TanStack Router），均预配置 Biome、TypeScript strict 模式、Git hooks、GitHub Actions、VS Code 设置和 AI agent skills。
- 📦 **Monorepo 结构**：packages 下包含可发布的 @xtarter/config（Biome、Oxlint、Oxfmt 配置，Ultracite 加 xtarter 规则层）以及内部的 @xtarterize/core、@xtarterize/patchers（defu 深合并与 magicast AST 补丁）、@xtarterize/tasks；apps 下包含 xtarterize、create-xtarter-app、xtarter-create（vp create 集成）和文档站 @xtarter/docs。
- 🛡️ **非破坏与可回滚**：默认保留已有值，不兼容值会报告为 conflict 供人工审查；设计强调幂等、先 dry-run 再应用，每次修改前备份到 .xtarterize/backups/，并可通过 restore 与 undo 恢复。
- 📚 **任务类别与扩展**：任务覆盖 linting、TypeScript、Vite 插件、CI/CD、依赖、发布工具、质量检查、代码生成、monorepo、编辑器与 agent 设置、package scripts 和工作区配置；新任务通过 defineTask() 工厂与 Task 契约接入，CONTRIBUTING.md 说明文件放置、注册表接线、测试和质量标准。
- 🧪 **开发与验证**：使用 pnpm 工作区和 Turbo，提供 pnpm install、build、dev、test、typecheck、check 等脚本；项目以 MIT 许可发布，仓库当前约 813 次提交、5 个 star、1 个 fork。

### [获取失败](https://www.npmchart.com/)

无法总结：获取内容失败，状态码 403。

### [Ditto：克隆任何网站](https://www.ditto.site/)

ditto 是一个采用 MIT 许可证的开源确定性网站克隆工具，可将任意网站转换成分组件化的 Next.js 或 Vite 代码，官方称可在 5 分钟内完成。它不使用 LLM 猜测页面结构，而是提取设计系统、设计令牌、字体、交互、动效、断点与页面区块，产出可维护的真实项目代码，帮助 AI 应用构建者跳过空白画布，并为新客户提供贴近原站的代码起点。

- 🚀 **正式发布**：ditto 采用 MIT 许可证并完全开源，面向需要将现有网站快速转换为可维护前端代码的开发者与 AI 应用构建者。
- 🧩 **核心机制**：整个流程完全确定：不把页面交给 LLM 猜测，因此输出快速、稳定、一致；系统会提取设计系统、设计令牌、字体、交互、动效、断点与页面区块。
- 📊 **质量指标**：官网展示的四项指标为：确定性 100、保真度 96、组件化 92、覆盖率 88。
- ⚙️ **三种使用方式**：三者共用同一套确定性引擎：一是通过 GitHub 自托管开源版；二是使用托管 REST API；三是使用 MCP server 接入 Claude、Cursor 或自有构建循环。
- 🔧 **API 工作方式**：向 `POST https://api.ditto.site/v1/clones` 提交 URL 后返回 `202` 与 `jobId`，再轮询 `/v1/clones/$JOB/events?after=0` 获取 capture、generate、verify 的实时进度；请求可指定 `mode: single`、`framework: next`、`styling: tailwind`。
- 📦 **生成项目结构**：生成的不是单个大文件，而是完整项目，包括 `app/layout.tsx`（metadata、字体、外壳）、`page.tsx`（重建的渲染树）、`globals.css`（reset、tokens、tailwind）、`ditto.css`（keyframes、伪元素）、`content.ts`（可编辑的语义内容），以及 `components/`、`sections/`、`ditto/`、`svgs/` 和 `public/assets/cloned/`。
- 🎨 **支持的页面特性**：覆盖悬停与聚焦状态、下拉菜单、折叠面板、声明式动效、设计令牌、Web 字体、SEO 与 metadata、JSON-LD 与 sitemap、响应式布局。
- 🎯 **可选配置**：框架支持 Next.js 与 Vite，样式支持 Tailwind v4 与 CSS，路由支持单页与多页，语言为 TypeScript。
- ✅ **开源与社区信息**：项目可在 `ion-design/ditto.site` 自由使用、自托管和参与贡献，GitHub 显示约 1.2k 星；使用 API 时，需要填写 `DITTO_API_KEY`，并在 MCP 配置中将其写入请求头。

### [GitHub - Pagepro/nexity：Nexity 是一个在 Next.js + Sanity 上创建和发展 AI 原生网站的开源系统。· GitHub](https://github.com/Pagepro/nexity)

Nexity 是 Pagepro 开源的 AI 原生网站构建系统，基于 Next.js + Sanity，旨在让营销人员借助 AI 代理新增页面区块，同时由开发者审查后再上线。仓库首次集中提供 base 启动模板、Meridian 演示站点和可被 Claude Code、Codex、Cursor 等复用的代理层（规范、技能与只读审查器），并附带面向营销人员的只读技能插件，反映了网站建设向“代理可读、可审查”的工作流演进。

- 🚀 **开源项目**：Nexity 以 MIT 协议开源，面向在 Next.js + Sanity 上启动和扩展 AI 原生网站的团队；仓库包含 base 启动模板、theme-meridian 演示站点、.agents 代理层和 nexity-marketing-skills 插件，并要求 Node.js 22.12+ 与 pnpm 12.15。
- 🧩 **代理层规范**：AGENTS.md 说明架构、命令与检查清单，DESIGN.md 记录设计令牌与区块规范，BRAND.md 定义受众、语气与信息；所有技能和审查器读取同一套文件，不绑定特定厂商的编码代理。
- 🧩 **技能与只读审查**：.agents/skills 提供 Agent Skills 格式的可重复工作流（如 project-setup、create-section、link-fix、generate-alts），.agents/agents 提供只读审查器（styling-fidelity-reviewer、sanity-schema-reviewer、groq-parity-reviewer）与审计器；可用 pnpm agent:doctor 检查、pnpm agent:install 修复 .claude 链接。
- 🔄 **更新机制**：模板项目不会自动跟随仓库更新，建议让编码代理把仓库中所需提交应用到本地代码；代理层可用 pnpm agent:update --source <checkout> 更新，.agents/install-lock.json 记录已安装内容并会阻止覆盖手工修改的文件，手工复制的文件不受锁文件管理。
- ⚙️ **技术栈**：Next.js 16.4（App Router、Turbopack）、React 19.3、Sanity Studio 6.20（next-sanity 13.3、@sanity/client 8.11）、Tailwind CSS 4.3 + shadcn/ui、TypeScript 7.0、Zod 4.6、c15t 3.1、Resend 6.34；base 为 pnpm monorepo，包含 web/ 与独立 studio/ 两个包，schema 存于 studio/ 并被 web/ 引入。
- 🎨 **页面构建与编辑**：内置约两打区块（hero、feature grid、bento grid、pricing、FAQ、联系表单等），共享可见性、明暗主题、分隔线与锚点 ID；内容类型覆盖页面、博客、案例、可复用库与全局区块；Studio 运行在 /admin，支持点击编辑预览、实时草稿与发布时按标签增量刷新而无需重建；Meridian 额外提供播客、集成库、影响力计算器和 Copy as Markdown 按钮。
- 🌐 **SEO 与 AI 内容**：每页可配标题、描述、分享图、noindex/nofollow、canonical 与 hreflang，自动生成分享图和 XML sitemap，robots.txt 由单一 IS_INDEXABLE 开关控制，并带 schema.org JSON-LD 与发布前 GROQ 检查；提供 llms.txt，任意页面 URL 加 .md 可获取 Markdown 版本。
- 📦 **快速开始与演示**：用 npm create sanity@latest -- --template Pagepro/nexity/base 创建项目后执行 pnpm dev，站点在 localhost:3000、Studio 在 /admin；Meridian 示例通过模板 theme-meridian 创建并运行 pnpm seed 导入数据，seed 会覆盖相同 ID，需使用全新数据集；本地独立 Studio 在 3333 端口，生产环境仅提供 /admin。
- 💡 **营销技能**：plugins/nexity-marketing-skills 面向任意站点和 CMS，默认只读，包含 brand-kit、site-contradictions、blog-post-quality-review、internal-links、blog-post-update，以及仅限 Sanity 的 sanity-draft-edits；可通过 Claude Code 插件市场或 npx skills add Pagepro/nexity 安装，不随启动模板分发。
- ⚠️ **已知限制**：启动模板为单语言站点，不支持多语言；订阅表单仅有界面，未接入邮件服务前不会存储或发送地址；CMS 重定向与重写在发布后约两分钟生效；部分技能需额外工具，如可驱动的 Chrome、Python 的 Pillow 或 ImageMagick、具备写权限的 Sanity token；product-mock 仅在 theme-meridian 可用。

### [订阅 | The Code](https://codenewsletter.ai/subscribe?utm_source=clickrelay&utm_medium=paid_newsletter&utm_campaign=the-code-subscriber-growth&utm_content=web-tools-weekly)

提供的正文只有订阅推广和页脚信息，没有可整理的技术新闻主体，因此无法得知具体事件、产品或版本变化；以下只归纳这段文本实际包含的宣传信息和适用限制。

- 📝 **订阅定位**：内容以「Learn how to code faster with AI in 5 mins a day」为标题，把订阅表述为每天用约5分钟学习AI辅助编程的简报。
- 🏢 **目标受众**：宣传称已有350k+ CTO、工程师和技术负责人订阅，面向关注AI软件开发的技术人群。
- 📦 **订阅内容**：承诺提供高信噪比的AI软件开发新闻、热门资源、工具等内容。
- 🎯 **注册权益**：注册后可获得200+免费工程资源，页面多次出现免费订阅与Sign up入口。
- ⚠️ **信息缺失**：原文只包含订阅文案和Privacy Policy、Terms of Use链接，没有报道具体技术新闻，因此无法提炼事件、版本、机制或限制。

### [Nudeps](https://nudeps.dev/)

Nudeps 是一种面向浏览器端依赖的管理方案：继续用 `npm install` 安装依赖，通过 import map 直接在浏览器按包名导入，无需打包器、构建步骤或 CDN。它把依赖复制到站点自有域名下的版本化目录，并借助 npm 生命周期脚本自动同步，目标是在保留 npm 工作流的同时提供本地托管、细粒度缓存和资产稳定 URL。

- 🚀 **核心定位**：Nudeps 让客户端依赖继续通过 `npm install` 管理，代码中以包名导入；既不要求对用户代码或依赖做打包或转译，也兼容已经在做转译的项目。
- 🛠️ **安装与生命周期**：在项目中运行 `npx nudeps install`，会把 Nudeps 加入 `devDependencies`，并在 `package.json` 写入 `dependencies` 和 `prepare` 两个脚本：前者在每次 `npm install` 或 `npm uninstall` 后重跑，后者让全新克隆也能就绪。
- 📦 **依赖导入**：HTML 中只需在任何模块脚本之前加入一个经典 `<script src="/importmap.js"></script>`；安装如 `vue` 时，Nudeps 会将其及依赖复制到 `client_modules/` 的版本化目录并更新 import map，浏览器即可使用 `import { createApp } from "vue";`。
- 🌐 **本地优先**：依赖由站点自己的域名提供，不发起外部请求，不依赖 CDN，也不额外引入外部故障点。
- ⚡ **细粒度缓存**：版本化目录名带来接近 CDN 级别的缓存效果；更新单个模块时，其他模块仍可保持缓存。
- 🔄 **自动更新**：npm 生命周期钩子会在依赖变化时保持文件同步，无需启动或监视 watcher。
- 🎨 **非 JS 资产**：对 CSS、图片、字体等无法（目前）通过 import map 处理的包内资产，提供稳定且不带版本号的 URL。
- 🧩 **边界场景**：覆盖动态 `import()`、`import.meta.resolve()`、CJS 包、本地包、git 依赖、npm aliases 和 npm workspaces 等边界场景。

### [GitHub - bruits/satteri：面向 JavaScript 生态系统的高性能 Markdown 和 MDX 处理 · GitHub](https://github.com/bruits/satteri)

来自 Bruits 的 Sätteri 是一个面向 JavaScript 生态的高性能 Markdown 与 MDX 处理项目：解析与编译在 Rust 中完成，插件仍在 JavaScript 中运行。项目以 Rust + TypeScript monorepo 的形式同时发布 Rust crate 和 npm 包，覆盖 CommonMark、GFM、Markdown 与 MDX，并通过 NAPI 绑定把 Rust 管线暴露给 JS 使用者。

- 🚀 **核心定位**：Sätteri 将 Markdown 与 MDX 的解析和编译放在 Rust 中执行，插件继续在 JavaScript 侧运行；项目提供文档、API 参考、在线 playground 与 Discord 社区，采用 MIT 许可，当前约 1.3k star、45 个 fork。
- 🧩 **Rust 管线**：Rust crate 按职责拆分：satteri 提供 parse、convert、compile 高层 API，satteri-parser 是构建 MDAST arena 的解析器，satteri-ast 提供 MDAST 与 HAST 节点、编解码与树操作，satteri-arena 提供 arena 分配器与二进制缓冲，satteri-plugin-api 提供 Rust Plugin trait、类型化 visitor 与 runner。
- 🔗 **JS 互操作**：satteri-napi-binding 通过 NAPI 把 Rust 管线暴露给 JavaScript，npm 包 satteri 提供 TypeScript 层、插件 API 与顶层函数，让 JS 用户可直接调用原生实现。
- 🧪 **MDX 编译**：satteri-mdxjs-rs 是 mdxjs-rs 的 fork，改造为使用 Sätteri 的解析器与 OXC 完成 MDX 到 JavaScript 的编译，并配合 Rust 侧插件机制工作。
- 📦 **生态集成**：vite-plugin-satteri 提供 Vite 插件以导入 .md 与 .mdx 文件，satteri-expressive-code 作为 HAST 插件使用 Expressive Code 渲染代码块。
- 📖 **技术传承**：项目建立在 unifiedjs（remark、rehype）生态、CommonMark pull parser pulldown-cmark 以及 Titus Wormer 的 mdxjs-rs 之上，Rust 与 JavaScript 互操作设计参考了 oxc 与 Lightning CSS 的 JavaScript Visitor API。

### [GitHub - pionxzh/wakaru：🔪📦 面向现代前端的 JavaScript 反编译器 · GitHub](https://github.com/pionxzh/wakaru)

Wakaru 是一个面向现代前端的 JavaScript 反编译器（Apache-2.0，Rust 实现，仓库约 1.1k star）。它通过重写 JavaScript AST，把生产环境 bundle 拆分为可读模块，并从压缩和转译后的代码中恢复现代语法；它支持 webpack、esbuild/Bun、Browserify、Metro 等打包输出，以及 Babel、TypeScript、SWC 的转译结果，可用于安全与供应链审查、调试第三方 SDK 以及源码恢复。

- 🚀 **项目定位与获取方式**：Wakaru 是开源 JavaScript 反编译器，采用 Apache-2.0 许可。可直接用 `npx wakaru input.js -o output.js` 运行；常规使用可执行 `npm install -g wakaru@latest` 安装，GitHub Releases 也提供独立二进制，但 Linux 版本需 glibc 2.17 或更新，不支持 Alpine 等基于 musl 的系统。
- 🧩 **核心机制**：它重写 JavaScript AST 来恢复 Babel、TypeScript、SWC 转译时丢失的现代语法，移除已识别的运行时 helper，并把受支持的 bundle 拆分为模块，同时展开紧凑表达式、简化控制流。
- 🔄 **支持的输入**：支持拆分 webpack、esbuild/Bun、Browserify 和 Metro 的输出，支持处理 Babel、TypeScript、SWC 的转译代码以及压缩代码；具体格式限制见官方 supported inputs 文档。
- 🎨 **恢复效果示例**：官方示例中，`_asyncToGenerator` 和 `_interopRequireDefault` 等 helper 被还原为 `async`/`await`，CommonJS 导入导出变为 ESM `import`/`export`，空值检查变为 `??` 与 `?.`；`e`、`t` 等短标识符因输入未保留原名而保持原样。
- ⚡ **CLI 用法**：`npx wakaru bundle.js --unpack -o out/` 用于拆包并反编译，`npx wakaru dist/ --unpack -o out/` 可扫描 bundle 输出目录；CLI 还提供 rewrite levels、source maps 等选项。
- 🧪 **测试与指标**：项目以编译器方式测试行为和恢复效果：在 Test262 语义往返测试中通过 62,439 项；在 2,997 个转译器×压缩器组合的测试形态中，模式恢复率为 95.4%。
- 🎯 **典型用途**：用于安全与供应链审查，将站点或依赖发布的受支持 bundle 拆成模块进行检查；也可用于调试第三方 SDK、追踪堆栈调用，以及仅剩构建产物时恢复可读模块或从 source map 提取原始文件。
- 🔗 **与其他工具配合**：对于受支持的混淆模式，可先用 webcrack 等去混淆工具预处理再交给 Wakaru，重度控制流或基于 VM 的混淆需要专门方案；humanify 可辅助 AI 推断标识符名称，但推断名仅供阅读，source map 才是原名来源。
- 💻 **Agent 集成**：Wakaru skill 可让编码 agent 拆包并聚焦与问题相关的文件，减少无关代码上下文；安装命令为 `npx skills add pionxzh/wakaru`。
- 🔮 **开发中功能**：Package inventory 仍在开发，目标是从生产 bundle 中识别所含 npm 包及版本，目前尚未包含在正式发行版中，项目方正在征集使用场景以确定范围与优先级。
- ⚠️ **合规提示**：Apache-2.0 许可；未经目标事先同意使用 Wakaru 攻击目标属于违法行为，最终用户需自行遵守适用法律。

### [联系Web Tools Weekly](https://webtoolsweekly.com/contact?opt=classifieds)

Web Tools Weekly 的联系页面说明了广告咨询与预订的流程：广告主可先查看 Advertising Plans 页面了解选项并发送消息询问当前档期，再通过页面表单讨论方案或预订广告位；表单仅用于广告咨询，提交表单并不构成正式预订，一般咨询或提交工具则可通过其他渠道联系。

- 🌐 **广告咨询入口**：想咨询广告物的广告主可查看 Advertising Plans 页面，也可发送消息询问当前可用档期，或填写表单讨论某个方案或预订广告位。
- 💬 **其他联系渠道**：与广告无关的 newsletter 一般咨询或工具提交，应通过 X 私信、Bluesky 聊天，或在订阅后回复 newsletter 邮件联系。
- 📝 **表单字段**：表单要求填写 Name、Email Address、URL to Advertise、Ad Plan Desired 以及 Comments / Instructions，其中带星号的为必填项。
- 🎯 **可选广告计划**：Ad Plan Desired 提供 Top Ad + Top Text Link、Paid Product Review、Middle Image Ad、Text Link Combo、Classified Listing 和 Ad Swap 六种选项。
- ⚠️ **预订限制**：表单提交并不构成预订，只能用于广告咨询或询问广告相关问题。

### [AI 图标与标志生成器 | IconFlowLabs](https://www.iconflowlabs.com/en)

IconFlowLabs 提供 AI 图标与 Logo 生成服务，面向需要批量产出统一视觉资产的产品、设计和开发团队。用户可一次定义项目上下文与视觉方向，批量生成图标家族或品牌 Logo 概念，先预览样本，再对单个结果选择性重生成，并导出 SVG、PNG、WebP、AVIF 等格式；注册赠送 2 个积分且无需信用卡。

- 🎯 **产品定位**：面向需要图标家族和品牌 Logo 的产品、设计与开发团队，强调生成系统而非孤立图标，覆盖从批量生成、审核到导出的单一工作流。
- 🧩 **批量生成与导入**：通过文本描述、粘贴列表、手动添加或上传 TXT、CSV、JSON 准备图标清单，在共享设置下一次生成多个相关资产；生成前可审核名称、描述和概念，并用 3 个样本图标验证方向后再生成完整批次。
- 🎨 **样式控制**：支持统一设置调色板、描边、构图、角度、纹理和变体；可选 Text only、Icon only、Icon + text 输出形式，以及 Realistic、Illustrative、Geometric、3D Rendered 等风格；可调整颜色、构图、描边、质量和图标项描述。
- 🔄 **选择性重生成**：可只重新生成不满意或需调整的图标，无需重启整套图标家族；每次成功重生成按同一资产单价消耗积分，生成开始时预留积分，失败则释放。
- 🚀 **Logo 生成**：可根据品牌方向生成多个差异化 Logo 概念，并围绕选定方向继续细化简报与开发概念；页面示例包括 Roam Travel、Pagefox、Aster Finance、Verdant Energy 等。
- 🔑 **积分与试用**：注册赠送 2 个积分且无需信用卡；标准质量生成每个资产消耗 1 积分，高质量每个消耗 4 积分，重生成同样计费；积分用完后可购买一次性积分包。
- 📦 **组织化导出**：支持导出组织好的 SVG、PNG、WebP、AVIF 资产及 ZIP 包，也可选择 PNG + SVG；面向 Figma、React、Flutter、Web 和移动端工作流，简化从视觉审核到生产文件的交接。
- 📚 **示例与使用场景**：生成图库覆盖 Travel Planner、Recipe Planner、Hockey Matchday、Makerspace Equipment、Financial Dashboard、Pixel Kitchen、Healthcare Application、Premium E-commerce、Modern SaaS Application、Learning Application 等图标家族，以及 3D 旅行、插画食谱和等距工作坊设备等批次；KitchenWhizz 的内部用例涵盖食谱、产品和过敏状态图标。

### [内置分析功能的 JavaScript 数据网格 | Lattice Grid](https://www.latticegrid.dev/?utm_source=webtoolsweekly&utm_medium=newsletter&utm_campaign=lg_launch_2026q3&utm_content=text_ad_w35)

Lattice Grid 将高性能数据网格、仪表盘、甘特图、看板、日历、排程和表单整合在同一份实时数据之上，并通过数据路由引擎让单一实时数据流驱动多个联动视图；同时提供多框架接入和按域名授权，本地开发可免费使用。

- 🚀 **统一产品**：网格、仪表盘、Gantt、Kanban、日历、排程和表单共享同一份实时数据，并由一个许可覆盖全部组件。
- 🧩 **内置分析**：在浏览器中基于实时行数据派生网格、比较分组并自动选择检验后报告 p-value、差值区间和结论，还可解释总数构成和按成本与变化进行聚类，结果会随筛选重新计算。
- 🔄 **数据路由**：订单、货运和事件进入单一实时流后，由 Data Router 按记录类型分区，每个网格和图表只获取自己的数据切片，无需为每个面板单独建立连接。
- 💻 **多栈接入**：提供 JavaScript、React、Vue、Svelte、Angular、Web Component 和 htmx 示例与入口，也支持 Python 的 `lattice_grid_dash`；htmx 可从服务端渲染的普通表格起步。
- 🎨 **业务视图**：Gantt 展示依赖、关键路径和资源负载；Kanban 移动卡片会修改对应行；日历支持拖拽改期；排程器标记人员与机器过度分配；表单包含记录编辑器和应用外壳。
- 📦 **商业授权**：一份许可覆盖全部组件，价格为每域名 1,000 美元，不限开发者人数，并包含一年支持；localhost 免费。
- 🔑 **授权场景**：本地开发无需密钥且无时间限制；staging、预览或 CI 可免费使用但带小水印；个人、教学或开源项目可使用非商业密钥，单域名六个月且可续期；生产或内部工具需按域名购买许可。

### [StaticBox 预发布检查](https://staticbox.co/staging?ref=web_tools_weekly)

StaticBox 的 Staging Checks 面向暂存环境提供自动化页面检查：每次在全新浏览器中运行并返回截图，可发现资源加载失败、控制台错误和横向溢出，并通过 MCP 接入编辑器、通过 API 密钥接入 CI，在部署后验证发布内容。

- 🧪 **暂存检查**：检查暂存页面是否有失败资源、图片损坏、控制台错误及横向溢出；每次运行均使用全新浏览器并返回截图。
- 🔑 **预览验证**：可直接检查 Preview URL，并通过 DNS 或文本文件验证所有权，无需邮箱或信用卡。
- 💻 **编辑器接入**：支持 VS Code、Cursor、Codex 和 Claude Code；Claude Code 使用 `claude mcp add --transport http staticbox-staging https://staticbox.co/staging/mcp`，再在 `/mcp` 中选择 `staticbox-staging` 并完成认证。其他 MCP 客户端可添加同一 URL。
- 🛠️ **示例调用**：不带 URL 调用 `staging_check_page` 可获取 sample page 的标题、状态和截图；示例 `Staging example` 返回 HTTP 200，无失败资源、图片损坏、控制台错误或横向溢出。
- 🔄 **部署后检查**：部署后检查暂存页面是否显示预期发布文本；创建密钥并保存为 CI 平台的 secret `STATICBOX_API_KEY`。
- 📦 **CI 集成**：提供 GitHub Actions、GitLab CI、Netlify、Buildkite、CircleCI 和 Bitbucket 的流水线设置入口。
- 🌐 **域名验证**：调用 `staging_domain_setup` 传入暂存源，将返回的 TXT 记录发布到 DNS，或将返回值部署为返回 URL 上的纯文本文件；随后用最终 HTTPS 页面 URL 调用 `staging_check_page`，文件方式需设置 `verification` 为 `file`。
- ⚠️ **运行限制**：检查使用公网 IPv4 地址并从同一 HTTPS 源加载资源；应使用退出登录后仍可打开的页面。
- 🛡️ **停止与撤销**：移除已发布的验证记录可停止该主机名的检查；可在 StaticBox 账户的 `Connect agent` 下撤销连接。
- 💡 **定价**：前七天免费，之后每个浏览器每月 5 美元。

### [所有板块 · Freeboard](https://freeboard.live/boards?utm_source=webtoolsweekly&utm_medium=paid_newsletter&utm_campaign=front3_microtest_202612)

总结失败：模型未返回符合格式的摘要。

### [注册 — Rocket Sloth](https://rocketsloth.ai/signup?src=dev)

Rocket Sloth 提供面向开发者与 AI agent 的广告变现接入：免费注册且无流量门槛，注册后获得一个 script tag 和一个广告单元，但 Google 广告仍需单独审批；游戏类站点、token 展示、打款与税务设置均有明确限制。

- 🚀 **广告变现接入**：Rocket Sloth 面向开发者提供广告变现：免费注册、无流量门槛，预览广告不产生付费；注册后的下一步会给出一个 script tag 和一个 ad unit，供粘贴到站点。
- 🧭 **注册与站点信息**：申请表要求填写邮箱、指向网站主机的域名、用于打款和接收 Google 邀请的真实姓名、作为登录及 token 找回地址的联系邮箱，并可填写 Google 邮箱偏好和描述；创建账户可能耗时一分钟，期间不要刷新或重复提交。
- 🔗 **MCP 代理路径**：除手动注册外，页面提供 Connect over MCP 路径，可由 AI agent 代为提交申请。
- ⚠️ **游戏站点限制**：Web 游戏站点在添加或恢复代码前，必须先确认所有设备上的自动广告已关闭；待审核账户无法通过账户助手检查这些设置，需邮件联系支持确认并协助审核游戏首页，且切勿在玩法、frames 或游戏画面上添加标签。
- ✅ **上线前验证**：非游戏站点应把标签保留在首页供审核；若首页本身就是游戏，则保持首页无广告，并在添加代码前询问支持。站点通过审核且存在可用买家后，付费广告才可投放。
- 🔑 **令牌与 Google 审批**：token 仅显示一次且不会通过邮件发送；Google 广告还需单独的 Google 审批。若收到 Ad Manager 邀请，需登录已关联的 Google 账户接受邀请并完成 Google 身份校验。
- ⚠️ **费用与打款限制**：费用与打款规则见 pricing；目前 Rocket Sloth 尚不支持设置付款方式和税务信息，需邮件联系支持获取安全设置说明，且不要在聊天或邮件中发送银行或税务资料。

### [Stack Interview - 练习、编程、面试，尽在一个免费平台。](https://stackinterview.dev/)

StackInterview 是一个面向全栈开发者的面试准备平台，围绕 React、Node.js、Next.js、System Design、Database 等现代技术栈，提供 senior 级别的技能模拟训练。平台整合了结构化题目练习、可交互的架构挑战、215+ 道 DSA 编程题、AI 模拟面试、浏览器端开发者工具和 ATS 简历生成器；同时强调教学方式注重深入理解，通过真实生产场景题和 “Why/How” 解析取代碎片化的刷题。

- 🚀 **平台定位**：StackInterview 提供 React、Node.js、Next.js、MongoDB、SQL、System Design 等多条学习路径，针对全栈和 senior 工程岗位的面试准备，目标是让练习从零散题目转向有结构的学习路径。
- 🎯 **三步学习流程**：先选择 React、Node.js、System Design 或 Database 方向的学习路径，再完成交互式挑战，包括预测代码执行结果、定位性能瓶颈、权衡架构方案，最后通过专家解析掌握复杂工程决策背后的核心原理。
- 🔄 **随机挑战模式**：平台标为最受欢迎的功能“Surprise Challenge”可生成随机面试序列，模拟顶级科技公司不同轮次和复杂技术挑战，并提供 Random Mode 与 Elite Simulation 等入口。
- 📦 **题库与即时反馈**：题库包含 1,000+ 道精选面试题，覆盖前端、后端、数据库、系统设计、Next.js、知识库、DSA 和场景题等类别；提交答案后立即显示专家解析和详细拆解。
- 💻 **Coding Problems**：提供 215+ 道 DSA 题（数组、图、DP、树等），支持在浏览器内实际执行代码，并提供 AI 提示与解题思路、Weakness Radar 弱项分析与 FAANG 公司适配度评分。
- 🧠 **Interview AI 模拟面试**：支持语音和文本作答；AI 会实时转写并记录每条回答的沟通、技术深度和信心评分，并根据 Google、Amazon、Meta 等公司调整题目，输出进度仪表盘。覆盖 STAR 行为面、DSA 技术面和系统设计面。
- 🛠️ **DevKit 开发者工具**：提供 30+ 个免费浏览器内工具，包括 JSON 格式化、校验、diff 和压缩，JWT 解码、签名和测试，AES、RSA、EC 密钥生成，Base64、URL 编码、正则测试和 HTML 实体处理；所有计算都在本地完成，数据不会离开浏览器。
- 📚 **学习资料整理**：支持创建自定义文件夹，按主题、面试轮次或公司归类题目，设置默认文件夹以便一键保存，通过拖拽调整练习顺序，并用技术栈与分类标签快速识别内容。
- 📝 **简历生成器**：提供 ATS 友好的工程师简历模板，包含 Jake's、FAANG、Executive、Dark Dev 等风格；支持实时预览、自定义配色和 PDF 导出，无需账号，也不限制编辑次数。
- 🧩 **注重工程实践的方法**：题目源自顶级公司的真实生产问题与面试轮次，答案附带 “Why” 与 “How” 深度解析，难度从初级代码执行流程逐步过渡到 senior 级系统设计。
- 🗓️ **内容生态与社区**：平台按技术栈提供主题浏览器，包括 JavaScript、React、TypeScript、Node.js、Next.js、MongoDB、SQL、System Design，以及 HTML、CSS、Vue 3、Angular、Python；另备有 Roadmap、招聘网站、简历模板、冷启动邮件等内容，博客含 50 道 Playwright 面试题（2026）指南，并提供 early-access 社区与 Unlimited Access。

### [Feather — Mac 高性能照片编辑器](https://www.feather-editor.it/)

Feather 是一款面向 macOS（Apple Silicon）的图像处理与合成软件，提供 Pro 访问权购买，价格为 $29.99+税，Windows 版本仍在开发中。其核心围绕多张原始图像融合、本地 SAM2 分割、精细色彩与锐度控制、触控板交互和生成式补全展开，并附带开发者从零设计算法的背景介绍。

- 🚀 **发布与获取**：提供 macOS（Apple Silicon）版本下载，Pro 访问权售价 $29.99+税；Windows 版本标注为 Coming Soon。
- 🧩 **对齐与融合**：支持带 Smart Blending 的 Sub-Pixel Alignment（beta），页面称可用 8x 原始输入融合输出，用于多图堆叠。
- 🧩 **本地分割**：SAM Masks 使用在 Apple Silicon 上本地运行的 SAM2 模型即时生成多个掩膜，页面强调无需云服务或订阅。
- 🎨 **色彩控制**：Color Mixer 提供浮点精度的 8 通道 HSL 控制，可分别调节各颜色通道，用于细粒度调色。
- ⚡ **智能锐化**：Smart Sharpness 通过自适应边缘检测增强纹理，同时声称不会引入噪点伪影。
- 💻 **触控板交互**：Trackpad Centered 专为 MacBook 使用设计，界面按触控板操作速度进行人体工学优化，提供手势导航。
- 🔮 **生成式补全**：Reality Synthesis 可扩展画布或移除干扰物；生成模型根据上下文、光照和纹理无缝填补空缺。
- 🧭 **项目背景**：创始人 Luca Miglioli 称自己是 21 岁的意大利计算机科学学生，先在 20 张 A3 纸上、跨 2 张桌子从零设计系统，再用数月构建和优化算法，Feather 是该项目的成果。

### [biraj (બિરજ) 在 X 上：“还记得 W3schools 吗？” / X](https://x.com/biraj21_/status/2133170164657279013)

该内容是 X 上的一条帖子，正文只有“remember W3schools?”这一发问，并带有 Conversation 入口；帖子未提供具体事件、版本或技术背景，因此无法据此整理出更具体的技术周刊事件摘要。

- 🔍 **信息有限**：原文仅以“remember W3schools?”发问，并显示 Conversation 链接，没有给出讨论内容、发布时间或任何技术细节，无法提取更多可核实要点。

### [Quiet Holiday – 全球避开学校和公共假期](https://quiet.holiday/)

原文展示了一款行程日期评分工具的界面文本片段：用户选择日期后，工具按当地处于学校假期或公共假期的百分比为行程打分，并以热力网格、日历、地图三种视图呈现；同时给出前后更安静的周，以及未来最安静和应避开的最繁忙周。用户还可以添加目的地，让工具按实际到访家庭的来源国家调整权重，相关来源包括本地家庭、主要客源市场和邻国。

- 🗓️ **多视图与分档图例**：界面提供 Heat grid（热力网格）、Calendar（日历）、Map（地图）三种视图；图例按当地处于学校或公共假期的百分比分为 0、5、20、45、75、90+ 六档，用于划分拥挤程度。
- 🧩 **日期评分与日历加载**：用户先选择日期，工具据此为行程打分，并列出该日期两侧更安静的周；在学校日历数据尚未就绪时，页面显示“Loading school calendars…”提示。
- 🎯 **目的地加权**：添加目的地后，工具会根据实际前往该地的家庭来源调整相关国家的权重，参考本地居民、主要客源市场和邻国三类来源。
- 📊 **最安静与最繁忙周**：结果分两组呈现：未来最安静的周（Quietest weeks ahead），以及应避开的最繁忙周（Busiest weeks to avoid），方便用户对比、选择出行时段。
- 💡 **机制说明入口**：界面提供“How this works”和“Show more”，用于展开评分机制的说明；原文片段未包含具体说明内容。

### [Web Tools Weekly | 面向 Web 开发者的每周通讯](https://webtoolsweekly.com/)

正文并不是某一期技术周刊，它实际上是 Web Tools Weekly 的订阅说明页和读者评价汇编：页面说明该周刊每周发送一封邮件，现已积累 15,961 名订阅者，并声明不发送垃圾邮件；订阅数据由 EmailOctopus 存储和追踪，表单受 reCAPTCHA 保护。页面还引用多位读者的评价，强调每期提供新 Web 工具、库以及 JavaScript 技巧，帮助前端开发者跟进新工具。

- 📦 **订阅形式**：Web Tools Weekly 面向 Web 开发者，每周发送一封邮件，页面显示已有 15,961 名订阅者；页面声明 No spam，并链接隐私政策说明数据收集与使用方式。
- 🛡️ **数据处理**：使用表单订阅即表示同意接收 Web Tools Weekly 的邮件，并同意其条款与条件；同时，相关数据会按照 EmailOctopus 的隐私政策与条款进行存储和追踪。
- ✅ **表单保护**：订阅表单受 reCAPTCHA 保护，因此适用 Google 的隐私政策与服务条款。
- 💬 **读者评价**：Dan D.、Rob L.、Rachel N.、Zander M.、David M. 等读者称自己通过了推荐前的试阅考验，认为该周刊是值得订阅的 Web 开发资讯源；其中一位读者还特别提到每期的 JavaScript 技巧。
- 🧩 **内容定位**：评价显示，该周刊汇总新 Web 工具与库，面向前端开发者，帮助读者持续了解工具与库的最新动态。
- 🔍 **信息边界**：原文只包含订阅说明与评价摘录，没有出现具体某一期的工具清单、版本号或技术机制，因此无法据此提炼发布或实现层面的技术要点。

### [Louis Lazaris (@LouisLazaris) / X](https://x.com/LouisLazaris)

该资料为 Louis Lazaris 的社交账号页面信息，并非完整文章正文；可提取的重点包括账号身份与数据、工具提交暂停至 2027 年，以及关联站点和链接。

- 💡 **账号信息**：页面显示账号为 Louis Lazaris（@LouisLazaris），累计 5,843 条帖子，简介标注 Entrepreneur，并显示 Torontocisco, Canadafornia.
- ⚠️ **工具提交暂停**：页面顶部公告 TOOL SUBMISSIONS ARE SUSPENDED UNTIL 2027，表示工具提交暂停至 2027 年。
- 🔗 **关联链接**：页面列出 webtoolsweekly.com、techproductivity.co、bio.link/louislazaris 和 lazarpress.com 等站点或链接。
- 📊 **社交数据**：账号于 2009 年 5 月加入，关注 719 个账号，拥有 5,519 名关注者；页面包含 Posts、Replies、Reposts 和 Media 栏目。
