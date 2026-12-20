# [Tailwind Weekly #244: Auto-contrast text colors, a 20% INP win from one selector, and a visual dictionary of UI 📖](https://tailwindweekly.com/issue-244/)

### [basecoat/CHANGELOG.md（main 分支）· hunvreus/basecoat · GitHub](https://github.com/hunvreus/basecoat/blob/main/CHANGELOG.md?ref=tailwindweekly.com)

Basecoat 从 1.0.0 正式版到 1.4.8（及 Unreleased）的更新日志，记录了组件库从破坏性重构走向稳定迭代的过程：移除了独立 CLI 并将 Nunjucks/Jinja 模板并入 basecoat-css 包，确立“根类 + data 属性”的组件 API 与 Vega、Nova、Maia、Lyra、Mira、Luma、Sera、Rhea 八套样式包，陆续新增 Calendar、Date Picker、Resizable、Menubar、Context Menu、Navigation Menu 等组件；随后版本集中在 JavaScript API 方法化、刷新与状态同步、键盘与屏幕阅读器可访问性、RTL 支持以及大量性能与边界修复。

- 🚀 **1.0 正式版与破坏性变更**：移除仓库中的 CLI workspace，模板改为随 basecoat-css 发布，位于 templates/nunjucks 与 templates/jinja，从 node_modules/basecoat-css/templates/* 复制；移除 .form 便捷选择器，表单改由 label、input、textarea、select 或 .field/.fieldset 组合；Combobox 改为 input-first 结构并以 aria-multiselectable="true" 取代 data-multiple；Toast、Sidebar、Theme 的文档事件命令改为元素方法；window.basecoat.init() 与 initAll() 默认只初始化未初始化组件，1.0.1 增加 force: true 用于恢复 DOM 后的重水合。
- 🎨 **八套样式包与样式加载**：提供 Vega、Nova、Maia、Lyra、Mira、Luma、Sera、Rhea 八套独立样式包，非默认样式为独立 bundle，不应叠加在默认/Vega bundle 之上；提供 basecoat-css/nova 等样式专用入口以及无样式的基础入口用于自定义主题；共享组件 CSS 负责结构与行为、样式包负责视觉；1.3.0 起文档站默认使用 Nova；1.4.2 将 Lyra 与 Sera 的 --radius 设为 0px。
- 🧩 **数据属性驱动的组件 API**：Button、Badge、Card、Avatar、Alert 改用规范根类加 data 属性，例如 class="btn" data-variant="outline"、class="card" data-size="sm"、class="alert" data-variant="destructive"；纯图标按钮统一为 data-size="icon|icon-xs|icon-sm|icon-lg"；旧类别名仅通过可选的 basecoat-css/compat 兼容样式表提供，该样式表同时保留默认边框色与 scrollbar-thin。
- ⚙️ **JavaScript 方法与刷新机制**：新增 window.basecoat.refresh(element) 作为通用刷新入口，Command、Select、Combobox、Dropdown Menu、Tabs 提供 refresh() 以同步动态子项；Sidebar 提供 open()/close()/toggle()，Toaster 提供 toaster.toast(config)，主题使用 window.basecoat.theme.*；组件提供内部 destroy 钩子清理监听与运行时状态；1.4.5 修复 DOM morph 移除标记后 basecoat.refresh() 对活跃实例恢复 data-*-initialized 与 data-basecoat-component；1.4.0 新增 basecoat.deferMutations() 延迟自动初始化与清理。
- 🚀 **1.4.0 新增组件与模板宏**：新增 Calendar 与 Date Picker，依赖 Flatpickr 及独立的 date-picker.js 辅助脚本；新增 Resizable（双面板指针与键盘调整，含全尺寸与关闭位置、方向键五档步进、首次渲染的 CSS 初始尺寸）；新增 Menubar 与 Context Menu 的键盘和指针交互；新增纯 CSS 的 Hover Card 与单层 Navigation Menu；为 Context Menu、Menubar、Navigation Menu、alert_dialog()、sheet()、drawer() 增加 Jinja 与 Nunjucks 宏，其中 Sheet/Drawer 模板改为输出 <div> 表面并继续兼容 <article>。
- ⚡ **性能优化**：1.4.6 减少 DOM 更新期间的组件检查，统一八套样式下 Input 与 Tabs 的选择器，加速 Select 与 Combobox 多值的设置与恢复，减少 Carousel 切换与移动端 Sidebar 的 Tab 遍历时的布局检查，并让 Combobox 与 Command 只检查移动活动选中项所需的条目；1.4.0 降低 Chrome 在 DOM 更新时的样式重算；1.0.0 将深色模式生成选择器收窄为 html.dark 以减少大范围重算。
- 🛡️ **可访问性与焦点管理**：Dialog、Alert Dialog、Command Dialog、Drawer 打开时锁定页面滚动；嵌套的 Popover、Dropdown Menu、Select、Combobox 打开时保持父级开启而同级组件仍互相关闭；1.4.4 撤销移动端 Sidebar 打开时对背景兄弟节点设置 inert 的做法，使侧栏外的模态 <dialog>、live region 与 toast 仍可交互和播报，并在文档中建议需要原生隔离时改用 Sheet；多处尊重 prefers-reduced-motion 并修复 RTL 方向键、工具提示偏移与 forced-colors 焦点指示。
- 📦 **1.1.0 构建与 Toast 改动**：新增单文件构建 dist/basecoat.bundle.css 与 dist/basecoat-{style}.bundle.css，内联全部 Basecoat 导入以便独立 Tailwind CLI 在无 npm 时使用；Toast 的 title、description、action.label、cancel.label 默认按文本转义（与 Sonner 对齐），需要原始 HTML 时传入 html: true；新增 <hr aria-orientation="vertical"> 垂直分隔线；默认 --font-sans 以 "Geist" 开头并保留 "Geist Sans" 回退。
- 🔄 **1.2.0 交互与组件扩充**：破坏性变更：从标准样式表移除 scrollbar-sm，改用 scrollbar scrollbar-thin，且编译源样式需要 Tailwind CSS 4.3 或更高版本；新增 Code Block 复制按钮/行号/换行/滚动边缘渐隐、Carousel 原生 scroll snapping、Input OTP 单一原生输入、Sheet 共享 Drawer 的原生对话框行为、Attachment/Bubble/Marker/Message/Trace，以及 Aspect Ratio、Collapsible、Direction、Toggle、Toggle Group 配方；Toast 支持滑动关闭、Promise 更新与可展开的三条堆叠，并提供基于 simple-datatables 的 Data Table 示例。
- 📚 **文档、示例与智能体支持**：文档引入 llms.txt、llms-full.txt 与 /.well-known/agent-skills/index.json 以供 Basecoat skill 发现，并提供可安装的 Basecoat skill 用于按组件文档构建界面；1.4.6 恢复 Kitchen Sink，包含所有组件、八套样式包及明暗模式的实时示例；文档构建迁移至 ReallySimpleDocs/Astro；补充 Calendar 与 Date Picker 所需的 Flatpickr 依赖、JavaScript API 与事件说明，并修复多个模板与示例的 HTML 可执行性问题。
- 🐛 **其他稳定性修复**：1.2.1 修复点击或 Tab 离开 Popover 时关闭并保留下一控件焦点，Select 中空格选中高亮项、Tab 关闭列表并提交高亮项；1.3.0 为 Select 与 Dropdown Menu 增加键入查找并暴露高亮项给辅助技术；1.4.2 修复弹出式 Combobox 搜索框聚焦、桌面与移动 Sidebar 独立开关状态、Date Picker 弹层宽度与多月份间距；1.4.7 修复滚动菜单用键盘打开时保持选中项可见、Resizable 在分隔符被替换后仍需调用 group.refresh() 的说明；1.4.8 修复 Sidebar 内 Dropdown Menu 分隔线未铺满宽度。

### [面向 AI 智能体的免费 shadcn UI 组件 | Cilo](https://cilo.sh/?ref=tailwindweekly.com)

Cilo 面向 AI coding agents 提供一套免费 shadcn UI 组件库，共 1,170 个组件、80 个家族，采用 MIT 许可，目标是避免 agent 从零编写界面时出现跨屏幕风格漂移。它通过托管的 Cilo MCP server 或 shadcn CLI，让 agent 按功能找到组件并以源码形式加入项目，同时沿用项目已有的配色、圆角和 shadcn 组件与图标库。

- 🚀 **免费组件库**：Cilo 收录 1,170 个组件、80 个家族，其中 67 个家族有 1,115 个 blocks，另含 Cilo 自有 16 个组件的 55 个 parts，这 16 个组件中有 13 个各自构成家族；全部免费并采用 MIT 许可证，可用于个人、客户和商业项目。
- 🧩 **MCP 工作流**：Cilo MCP 托管在 `https://mcp.cilo.sh`，无需本地运行，也不需要账户或密钥；agent 可按功能描述搜索目录，Cilo 返回对应的 shadcn add 命令，agent 执行后将组件作为源码加入项目。示例中搜索“order progress”会找到 Order Progress Stepper `b-stepper-5`。
- 🔄 **托管差异**：shadcn MCP server 在本机运行并浏览项目指定的 registry；Cilo MCP 是托管服务，了解 Cilo 目录，会告知 agent 组件依赖和使用方式，两者可同时连接。Cilo MCP 每天允许 50 次工具调用，连接和列出工具不计入。
- 🌐 **接入范围**：支持 Claude Code、Codex、Gemini CLI、Grok Build（Cursor）、OpenCode、GitHub Copilot 等 20 多个 agent，也支持任何可接入远程 MCP server 的 agent；Claude Code 可用 `claude mcp add --transport http --scope project cilo https://mcp.cilo.sh` 添加，并用 `claude mcp list` 检查连接。
- ⚙️ **技术栈**：组件是运行在 Base UI 上的 shadcn registry，使用 React 19、Tailwind CSS 4 和基于 Base UI 的 shadcn（如 `base-nova` 风格），要求 shadcn CLI 4.7 或更新版本；适用于 Next.js、Vite 等 React 应用，不会替换项目已有的 shadcn 组件，组件以可编辑源码落地。
- 🎨 **主题适配**：提供 12 套调色板和 8 种 shadcn 风格：调色板决定明暗颜色，风格决定圆角和几何形态；组件复用项目自己的 shadcn 组件与图标库，因此会跟随现有主题。
- 💬 **AI 界面组件**：包含聊天消息、流式回答、工具调用、审批和运行步骤等 block，以及聊天输入、思考动画和语音等 Cilo 组件；Cilo 自有组件包括 Beam、Chat composer、Data table、Event calendar、File upload、Meter、Number field、Payment card、Rating、Sortable、Stepper、Thinking orb、Tree、Voice glow、Voice words 和 Working arc。
- ♿ **可访问性**：组件建立在 shadcn 的 Base UI 组件之上，由后者处理焦点管理、键盘操作和屏幕阅读器支持，覆盖菜单、对话框和折叠等交互。
- ⚠️ **当前限制**：暂不支持 UI SDK，但原文称即将推出；不支持 Radix 和 React Aria 项目，也没有 Vue 或 Svelte 版本。

### [uiloft · shadcn React 组件、模板与应用](https://uiloft.dev/?ref=tailwindweekly.com)

uiloft 提供可实时预览并按需安装的组件、模板与完整应用集合，页面显示累计安装量为 111,010。其核心是以 React/shadcn 源码和零依赖 HTML/CSS/JS 双版本交付，并支持一条命令或 AI 编程代理接入，覆盖多种框架和主题，降低从选型到落地的成本。

- 🧩 **双版本交付**：每个组件提供两套版本：面向 shadcn 项目的 React 源码，以及通用 HTML、CSS 和 JavaScript。React 版需要 Tailwind CSS 4、TypeScript 和 shadcn，纯 HTML 版无依赖，可放入任何接受 HTML 的页面。
- ⚡ **一键安装**：React 版通过 `npx shadcn@latest add @uiloft/glow-button` 安装，命令会把文件加入 components 目录；纯 HTML 版可直接复制粘贴。示例 Glow Button 支持发光颜色、强度和高度等设置。
- 🧠 **AI 代理接入**：在组件页调整参数后选择 Copy prompt，把提示词粘贴到 Claude Code、Cursor、Codex 或其他代理，由代理按设置写入文件。
- 🌐 **多框架支持**：React 侧兼容 Next.js、React、Vite、Astro、React Router、Gatsby 和 Laravel；纯 HTML 侧兼容 HTML、Vue、Svelte、Angular、WordPress、Webflow、Shopify 和 Django。
- 🎨 **实时预览**：组件和完整应用均可在线预览，组件悬停可暂停并试用；所有项目使用主题颜色，浅色和深色模式无需改动。完整应用还可在更改品牌色或主题后同步变化。
- 💻 **完整应用**：完整应用集合包含财务仪表盘、商店管理后台、健身应用和学习计划工具，均可直接在线运行。
- 📦 **定价模式**：免费组件和区块无需账户；高级组件和区块包含在 Pro 与 Team 中；模板和应用为一次性购买，并提供免费模板及订阅用户折扣。
- 🛡️ **许可与退款**：所有项目允许个人和商业使用，包括客户项目且不限制项目数；禁止单独或作为 UI 套件、模板、库的一部分转售或再分发。购买模板或应用后 14 天内，如未下载或安装可退款。

### [GetUrUI：动画 React 组件和 Next.js 模板](https://geturui.com/?ref=tailwindweekly.com)

GetUrUI 是一个面向生产环境的 React UI 目录，汇集 333 个可安装设计、7 个集合，其中 107 个以 MIT 许可免费提供，并提供 33 个完整模板。组件基于 React 19、Tailwind CSS v4 和 Motion，通过 shadcn registry 将可编辑源码和依赖直接安装到项目，而不是依赖封装包；同时提供统一动效系统、无障碍支持、MCP 代理接入，以及 Free、Pro、Lifetime 和 Team 的分层方案。

- 🚀 **产品上线**：GetUrUI 提供 333 个可安装设计，覆盖组件、blocks、页面套件、AI 界面、示例、图表、插画和 33 个完整模板；其中 107 个设计采用 MIT 许可免费提供，组件构建在 React 19、Tailwind CSS v4 和 Motion 之上。
- 📦 **源码安装**：采用 shadcn registry 格式，可通过 `npx shadcn@latest add @geturui/date-picker` 安装；依赖会自动解析并写到相邻文件，源码以普通文件落入仓库，可原地修改弹簧、样式和标记，不再需要更新或对抗封装包。
- 🔧 **代理接入**：提供 GetUrUI MCP server，让编码代理可以搜索目录并通过命令安装条目；安装 date-picker 会带出 `date-picker.tsx`、`date-field.tsx`、`calendar.tsx`、`field.tsx`、`popover.tsx` 等 8 个文件。
- 🎨 **统一动效**：按压、交换和面板使用同一套 Motion 弹簧语言，例如 press 为 scale 0.96、spring 600/30，swap 为 crossfade、blur 8px，panel 为 spring 320/30、height；设备开启减少动态效果时回退为淡入和静帧。
- ♿ **无障碍支持**：组件支持键盘和屏幕阅读器，方向键、Enter、Escape 按预期工作，并提供标签、角色、live region、Dialog 焦点陷阱和手机端 sheet；文档页提供 158 条键盘与屏幕阅读器细节。
- 🧩 **日期选择器**：Date picker 支持单日、范围预设和可键入日期字段，方向键按日移动、Page Up/Down 按月切换、Esc 关闭；同一目录还包含 Forms、Data table、Menus、Dialogs 等组件示例。
- 🔄 **主题与类型**：所有条目使用 Tailwind CSS v4 tokens，支持深色和浅色主题；采用严格 TypeScript 与有文档的 props，基于 React 19 和 Motion，任何额外依赖都会列在条目页面。
- 📈 **定价方案**：Free 为 $0 永久使用；Pro Yearly 为 $79/年，增加 226 个 Pro 设计、私有 registry、MCP 和 12 个月更新；Lifetime 为 $149 一次性付款，包含全部 32 个付费模板、插画、Background Studio 导出和终身更新；Team Lifetime 为 $399，最多 10 人。价格以美元计并另加税，一次性付款不会自动续费。
- 🔑 **许可范围**：免费库采用 MIT 许可，可用于客户工作和商业产品并自由修改，但复制源码时须保留许可声明；Pro 条目有独立许可，同样允许无限个人和客户项目。

### [SportyBlocks 适用于 Tailwind CSS 的运动组件](https://sportyblocks.com/?ref=tailwindweekly.com)

由 Alchemists 作者推出的 SportyBlocks 是一套面向俱乐部、联赛和体育媒体的 Tailwind CSS 体育组件库，提供 91 个 HTML 和 React 组件，覆盖记分牌、积分榜、球员卡、赛程、球队阵容和门票等场景，并内置明暗主题。其核心卖点是一次性购买即可获得全部组件及 Figma 源文件、终身更新，同时提供含 20 个组件的免费包供试用。

- 🚀 **产品定位**：SportyBlocks 由 Alchemists 作者推出，面向俱乐部、联赛和体育媒体，提供结果、赛程、积分榜、阵容和球员资料等组件，设计上让整站保持统一产品感。
- 🧩 **核心机制**：组件同时提供 HTML 和 React 版本，使用 Tailwind CSS 4 的纯工具类，响应式且可复制后直接使用；每个组件通过 Tailwind 的 dark 变体开箱支持明暗模式。
- 📦 **组件规模**：共 91 个体育组件，按类别包括 Scoreboards 12、Standings 5、Latest Results 5、Player Cards 6、Player Stats 5、Players Matchup 5、Match Schedules 8、Match Overview 3、Featured Players 7、Team Cards 6、Team Rosters 5、Team Lineups 5、Team Tactics 5、Team Stats 3、Head-to-Head 5、Tickets 2 和 Scores Carousels 4；Scoreboards、Match Schedules、Match Overview、Head-to-Head、Tickets、Scores Carousels 标注为 New。
- 🔑 **购买模式**：一次购买即可获得全部 91 个组件及源文件，无订阅和周期性费用；终身更新包含修复、新组件及后续新增内容。
- 🎨 **设计资源**：每个组件均提供 Figma 源文件，可在设计阶段先规划页面，再进入实现。
- 📦 **免费包**：提供 20 个免费组件，几乎覆盖每个类别各一个，可下载或通过一条命令安装，在自身项目中试用后再获取完整库。
- ⚠️ **未发布范围**：电竞组件标记为 Coming Soon，包括 Scoreboards、Match Overview、Streamer Box、Team Lineups 和 Players Matchup，尚未包含在已发布库中。

### [Airflib — 打造没有AI味的产品](https://airflib.com/?ref=tailwindweekly.com)

airflib 是一个面向 AI 产品的 React 资源库，提供可直接嵌入的 flows、组件和交互，强调避免千篇一律的“AI slop”体验，并已在移动端和桌面端测试、支持安装前实时调优。内容覆盖登录注册、移动搜索、卡片浏览等完整流程，以及图表、材质、输入、滑块、AI 界面等组件，并按集合分类组织；部分流程支持切换步骤、布局和交互效果，页面还提供登录后请求或投票的社区入口。

- 🚀 **React 交互资源库**：airflib 提供可直接接入的 React flows、组件和交互，目标是让 AI 产品不像“AI slop”；资源已在移动端和桌面端测试，并可在安装前实时调优。
- 🧩 **组件与集合**：资源按组件和流程组织，集合包括图表与仪表盘、搜索与发现、登录与表单、社交互动、媒体与滑块、材质、AI 界面；具体项目含 Image blend、Ripple swap、Stories slider、Pixel image、Search button、Bot emotions and avatar、Input、Hold to confirm、Bar chart、Line chart、Liquid material、Likes counter、Code input、Word reel、Locate button、Search screen、Card stack 等。
- 🎨 **登录注册流程**：Sign in / Sign up 将登录与注册合并在一个表单中，支持第三方提供商、邮箱或手机、密码、验证码和忘记密码；每个步骤都可切换，所有请求由接入方控制。
- 🔍 **移动搜索流程**：Mobile search flow 覆盖手机端完整搜索体验：一行或两行搜索栏可随滚动折叠，打开全屏或抽屉式搜索，并处理加载、错误和离线状态；提供 One field、Two at once、Two in turn 三种布局。
- 🎯 **卡片浏览流程**：Card browse flow 用牌堆一次展示一个选项，打开卡片可查看详情，适合选项多但空间有限的场景；支持循环或淘汰，以及平面或 3D 效果。
- 📊 **图表组件**：Bar chart 和 Line chart 均提供 Compact 与 Full 两种模式，可用于仪表盘等数据展示场景。
- 💬 **社区请求与投票**：页面提示用户登录后可以请求或投票，且该功能免费，作为未找到所需内容时的补充入口。

### [订阅 | The Code](https://codenewsletter.ai/subscribe?utm_source=clickrelay&utm_medium=paid_newsletter&utm_campaign=the-code-subscriber-growth&utm_content=tailwind-weekly)

提供的正文仅为订阅推广文案，未包含具体的技术新闻、产品发布或工程实践内容；文案号召读者用每天约 5 分钟学习如何借助 AI 更快编码，并加入其社区获取 AI 软件开发资讯。

- 🎯 **受众与定位**：面向 CTO、工程师和技术负责人，宣称提供高信号 AI 软件开发新闻、热门资源和工具。
- 📚 **订阅权益**：页面提供免费订阅选项，并称注册后可获得 200+ 免费工程资源；同时列出隐私政策和使用条款。

### [关于使用 CSS 自动生成对比文字颜色 • Lea Verou](https://lea.verou.me/blog/2024/contrast-color/?ref=tailwindweekly.com)

文章围绕 CSS 自动选择可读文字颜色这一长期痛点，介绍在内置 `contrast-color()` 落地前，如何用 Relative Color Syntax（RCS）在 OKLCh 中根据背景亮度阈值计算黑/白文字，并分析阈值与 WCAG 2.1、APCA 的差异、按色域收窄的收益、WCAG 精确计算路径及渐进增强方案；其意义在于为用户自定义色、设计系统和 Web Component 提供可落地的自动对比色方案，同时揭示合规性与实际可读性之间的张力。

- 🎨 **适用场景**：当颜色不受 CSS 作者控制时，需要自动选择可读文字色，包括用户自选颜色的 GitHub 标签、设计系统（Open Props、Material Design、Tailwind）以及通过 CSS 变量暴露样式的 Web Component；避免为文字和背景分别暴露变量。
- 🧩 **核心机制**：RCS 可从现有颜色在任一受支持色彩空间对分量做任意数学运算；文章用感知均匀的 OKLCh，把背景亮度 L 与阈值比较，将新文字颜色亮度压到 0 或 1，在浅背景给黑字、深背景给白字。
- ⚙️ **计算公式**：示例为 `--l-threshold: 0.7; --l: clamp(0, (l / var(--l-threshold) - 1) * -infinity, 1); color: oklch(from var(--color) var(--l) 0 h);`；更新版利用 Baseline 2025 的 `sign()` 简化为 `--l: max(0, sign(var(--l-threshold) - l));`，默认阈值示例改为 `0.623`。
- 🎯 **阈值取舍**：在 OKLCh 参考范围穷举 C∈[0,0.4] 步长 0.025、H∈[0,360) 步长 1，并反转失败区间得到保证：若必须通过 WCAG 2.1，可用阈值最高约 62.3%；若只关心实际可读性，可取 68.7%—71.6%，如 70%。WCAG 对白字多有假阴性，APCA 更符合阅读但尚非标准或法规。
- 📊 **范围实验**：收窄颜色范围可提高合规阈值：sRGB 65%、P3 64.5%、Rec.2020 63.4%、中性色 67%、低彩度 65.6%、暖色 66.8%、粉紫色 67%；但浏览器目前不能正确做色域映射，P3 的 64.5% 只在假定色域映射保持亮度时成立。
- 🧪 **WCAG 精确路径**：若因法律或组织要求必须严格按 WCAG 2 的相对亮度计算，可在 `xyz-d65` 中用 Y 分量实现：白黑打平阈值为 `0.179129`，`--y: max(0, sign(var(--wcag-y-threshold) - y)); color: color(from var(--color) xyz-d65 calc(var(--y) * 0.9505) var(--y) calc(var(--y) * 1.089));`；保证 WCAG AA，但不保证 AAA（Y 在 0.1 到 0.3 时 7:1 不可达），且结果通常不如 OKLCh 公式。
- 🛡️ **渐进增强**：用 `@supports (color: oklch(from red l c h))` 检测 RCS，不支持时回退为白字加多层 `text-shadow` 或半透明背景/反色文字；再用 `@supports (color: contrast-color(red))` 作为 fall forward，浏览器支持内置函数后自动切换。
- 🔄 **标准与兼容**：RCS 已在 Firefox 128 落地，更新时为 Baseline 2024、覆盖 93.5% 浏览器；`contrast-color()` 曾名 `color-contrast()`，已收敛为 MVP 并加入规范但细节仍待敲定，距离跨浏览器可用仍需数年。文章还指出未来可从纯黑/白扩展到背景色的深色调文字。

### [如何用属性替换 CSS 选择器，将移动端 INP 提升 20 – Performance @ Shopify](https://performance.shopify.com/blogs/blog/how-swapping-a-css-selector-for-an-attribute-improved-mobile-inp-by-20?ref=tailwindweekly.com)

一家约9,000个元素的Shopify店铺发现，移动筛选抽屉中一个带尾部 `*` 的 `:has()` 规则与多个 body 锚定规则组合后，会让 Chromium 在每次点击时重算近全页样式。店铺改用由状态变更代码写入祖先属性的方案，在保持粗体标签标题效果的同时，将移动端 Collection 页 INP p75 改善20%、Search 页改善23%，并说明浏览器如何决定 `:has()` 变更后的重样式范围以及何时应改用邻居选择器、平台状态或显式属性。

- 🐛 **性能问题**：移动筛选抽屉点击约占集合页移动交互的五分之一，34%超过200 ms；RUM p75 显示，抽屉点击的展示延迟为123 ms，约为处理时间42 ms的三倍。实验室中一次变更重算约7,700/9,300个元素，修复后为327个，约24倍；高展示延迟、快速处理器和 LoAF 中几乎无脚本是渲染工作的信号。
- 🧩 **昂贵选择器**：问题规则 `.tab:has(.category-item.active) > .tab-header, .tab:has(.category-item.active) > .tab-header *` 只为一个粗体标签标题；末尾 `*` 使 Chromium 的共享重样式列表扩展为“所有元素”，而浏览器会从变更元素向上重新检查相关 `:has()` 锚点且不验证匹配是否真的翻转。
- 🧠 **引擎差异**：Chrome/Chromium 会重新检查变更上方的每个 `:has()` 锚点，即使其条件未提及该变更，并把锚点内部目标的规则合并为按 `:has` 伪类而非按规则键控的共享集合；Safari 按规则形状找到最外层匹配祖先并限定范围，无法限定表单时回退整个文档；Firefox 按类、id、属性、状态等维护依赖映射，并在复合选择器匹配未变化时忽略。三者都不会先确认 `:has()` 整体结果是否翻转再重样式目标。
- 🔄 **抽屉触发链**：打开抽屉会切换 `open` 属性，命中 `body:has(theme-drawer[open])` 等三个 body 锚定规则；每次选择又用 `innerHTML` 重渲染菜单，使变更向上遍历树并到达这些锚点。去掉尾部 `*` 或 body 规则后，同样点击只触及327个元素，粗体标题效果不变。
- 📈 **线上收益**：部署前7天与后7天对比（排除部署日）：Collection INP p75 从360 ms降至288 ms（-20%），Search INP p75 从344 ms降至264 ms（-23%），抽屉点击展示延迟 p75 从123 ms降至75 ms（-39%），处理时间从42 ms升至57 ms（+15 ms）。
- 🧪 **替代模式**：按顺序判断：邻居能承载时用兄弟选择器，如 `input:checked + label` 且无需 JavaScript；平台已有状态可承载时用 `:focus-within`、`:empty`、`details[open]`、`:checked`；否则由状态变更代码把状态写为祖先属性。商店采用四行 `change` 处理器写属性，规则不再是 `:has()`，不进入共享列表，B2 演示处理器处理时间为0 ms。
- ⚙️ **使用建议**：优先写样式化锚点自身的规则，并把锚点限制在同时包含条件和目标的最小元素；警惕 `body`、`html`、`main` 或页面包装器经 `:has()` 样式化内部，避免尾部 `*`，避免让 `.active`、`.selected`、`.open` 等通用状态类进入条件，并合并统计全局 `:has()` 规则。用 DevTools Performance 的 `Recalculate Style` 查看 `Elements affected`，Safari Timelines 和 Firefox Profiler 也可观察；目标不是禁用 `:has()`，小锚点作用域规则仍可用。
- 📊 **跨引擎测量**：20,000个内联样式链接的基准中（Chromium 158、WebKit 27.2、Firefox 159），`main:has(.promo) .nav-link` 在匹配已为真和真正翻转时分别耗时：Chromium 10.3/10.6 ms、WebKit 26.6/26.2 ms、Firefox 23.4/23.8 ms；若规则只样式化锚点自身则分别为0.24/0.28/0.70 ms。Chromium 还会因仅由不同规则 `.c:has(.d)` 提及的 `d` 变化重样式这20,000个链接（10.3 ms，另两引擎≈0），移除大规则后≈0；约24,000元素演示中，点击后帧耗时 Chromium 为168 ms（`:has()`）对6 ms（修复），WebKit 6/6 ms，Firefox 13/14 ms。文章指出这不是对 Chrome 的最终判决，Blink 自2022年已交付专门 `:has()` 机制并持续修复。
- 🎯 **结论**：标准只定义 `:has()` 匹配什么，不规定变更后重样式多少，该部分由各引擎决定；成本来自被触及的页面范围，而非 CSS 或 JavaScript 本身。保留 `:has()`，但不要用它询问代码已经知道的状态或邻居可表达的关系，并为其可能持续执行的重新检查做预算。

### [在没有 JavaScript 的情况下隐藏需要 JavaScript 的元素 :: dade](https://0xda.de/blog/2025/04/hiding-elements-that-require-javascript-without-javascript/?ref=tailwindweekly.com)

文章介绍一种无需 JavaScript 即可隐藏依赖 JavaScript 元素的前端渐进增强技巧：在 `<noscript>` 中放置一段 `<style>`，将统一的 `d-js-required` 类设为 `display:none`，再给需要 JavaScript 才能正常工作的元素添加该类。相比逐个覆盖具体类名，这种方式无需额外 JavaScript，也避免维护不断增长的 CSS 覆盖列表，适用于分享按钮、主题切换和移动端菜单等场景。

- 🎯 **问题场景**：作者为文章添加分享按钮：JavaScript 启用时显示可点击的 SVG 按钮，禁用时显示便于复制粘贴的链接；难点在于只对启用 JavaScript 的用户隐藏依赖 JS 的元素。
- 🧩 **核心机制**：在 `<noscript><style>` 中写入 `.d-js-required{display:none;}`，浏览器仅在 JavaScript 被禁用时应用该样式，从而隐藏所有带有 `d-js-required` 类的元素。
- ✅ **推荐用法**：给任何需要 JavaScript 的元素追加 `d-js-required` 类即可，无需编写额外 JavaScript，也无需为每个元素维护单独的 CSS 覆盖规则；原文示例包括 `.theme-toggle` 和 `.menu-trigger`。
- 🔄 **替代方案**：另一种做法是在 `<head>` 中用 JavaScript 给 `<html>` 添加 `js-enabled` 类，再编写启用和禁用两套 CSS 规则；它适合更复杂的条件样式，但实现较重。
- ⚠️ **旧方案限制**：直接在 `<noscript><style>` 中逐个列出要隐藏的类虽然明确，但随着渐进增强功能增多，覆盖列表会不断变长，类名变更时也需要同步维护。

### [Eternal Vault — 数字遗产规划与家庭紧急访问](https://eternalvault.app/?ref=tailwindweekly.com)

Eternal Vault 提供面向家庭的加密保险库，用于安全保存密码、财务文件和重要信息，并通过可信联系人、不活跃触发、分权密钥和离线恢复，让家人在需要时获得清晰指引和即时访问，降低因信息缺失导致资产无人认领的风险。

- ⚠️ **问题规模**：原文引用数据显示，每年约 700 亿美元资产因家庭无法获取关键信息而无人认领，约 1400 亿美元 BTC 因密码丢失无法访问，Rs 78,213 crore 未认领存款同比增长 26%，73% 的美国人没有遗产规划。
- 🧩 **设置与使用**：用户上传重要文件、添加可信联系人并开启自动监控，约十分钟完成设置；联系人会收到分步访问指引、验证方式、安全密钥和继续操作所需的信息。
- 🛡️ **上传前加密**：文件在离开设备前即完成银行级加密，数据仅对用户和其选择的可信联系人开放，访问时机由用户控制。
- 🔑 **密钥分配**：用户可让一名完全信任的人单独持钥打开保险库，也可拆分密钥给多人，要求多人同意后才能访问。
- 🗓️ **不活跃触发**：只有超过 Inactivity Threshold 且未签到后，系统才会通知可信联系人；若属误报，用户签到即可阻止访问。
- 📦 **离线恢复**：免费提供加密的 Offline Recovery Bundle，联系人可在自己的电脑上使用访问码和开源离线工具打开保险库，即使 Eternal Vault 停止服务也可用；计划关闭服务时承诺至少提前 90 天通知。
- ✅ **联系人验证**：可信联系人无需创建账户，添加时验证一次邮箱，之后凭收到的访问码打开保险库。
- 🎯 **免费方案**：免费计划包含 1 个保险库、1 份文件和 1 名可信联系人，提供完整加密与离线恢复，无需信用卡。

### [NameThatUI — 这个 UI 元素叫什么？](https://namethatui.com/?ref=tailwindweekly.com)

NameThat 是一个面向设计与开发的 UI 视觉词典：用户用日常语言描述界面元素，即可获得其规范名称、平台 API 符号以及可直接粘贴给编码代理的提示词。站点收录 101 个条目，其中 Web 66 个、macOS 35 个，并用并排对比和决策指南厘清相似控件的边界，目标是以共享术语减少设计沟通与 AI 生成代码时的歧义。

- 🧭 **查询方式**：支持按外观、位置和用途进行粗略描述，例如「菜单栏图标后的浅色背景」「弹窗后的深色半透明层」「输入框中消失的灰色文字」「拖动的音量圆点」「被三个点截断的文本」；未命中时会提示改用外观或位置线索，如「幻灯片下的圆点」「滚动时保留的栏」。
- 📊 **收录规模**：共 101 个条目，Web 66 个、macOS 35 个；可按 All、macOS、Web 筛选，并按 Newest、Popular 排序或使用 Surprise me 随机浏览。
- 🧩 **命名到实现**：每个条目同时给出视觉示例、真实名称、平台和对应实现标识，例如 `NSPathControl`、`<dialog>`、`role="combobox"`、`aria-current="step"`、`position: sticky`、`text-overflow: ellipsis`、`animation-timeline: view()`，并可作为给 coding agent 的 paste-ready prompt 基础。
- 🎯 **易混对比**：用并排条目区分容易混用的模式，如 Path Bar vs. Status Bar、Floating Navbar vs. Floating Toolbar、Submenu vs. Cascader vs. Drill-Down Menu、Modal Dialog vs. Drawer vs. Sheet、Popover vs. Dropdown Menu vs. Tooltip，以及横向省略号、纵向省略号、三横线和三点菜单的语义差异。
- 🛠️ **macOS 覆盖**：macOS 条目基于 AppKit/SwiftUI 词汇，涵盖 `NSWindow`、`NSSplitView`、`NSScrollView`、`NSOutlineView`、`NSSearchField`、`NSToolbar`、`NSPopover`、`NSVisualEffectView`、`NSStatusItem`、`NSDockTile`、`NSPredicateEditor` 等窗口、导航、表单与系统控件。
- 🌐 **Web 覆盖**：Web 条目覆盖语义 HTML、ARIA 与 CSS 实现，包括 `role`、`aria-expanded`、`aria-haspopup`、`<progress>`、`:focus-visible`、`::backdrop`、`mask-image`、`position: sticky`、`grid-column: span 2`、`transition-timing-function`、`text-overflow: ellipsis` 等，用于对话框、菜单、表单、布局、加载和动效。
- 🎨 **动效与交互模式**：覆盖范围不限于基础控件，还包括 Easing、Spring Animation、Text Scramble、Marquee、Parallax Scrolling、Carousel、Lightbox、Drag & Drop、Command Palette、Hover Card 和 Product Tour 等动效与交互模式。
- 📚 **决策指南**：Guides 部分解释「命名之前的决策」，包括 AppKit vs SwiftUI、Swift vs Electron，以及 60+ 元素的 Translation Table，可按 plain name 查 AppKit 与 SwiftUI 名称。

### [RenderPixels · 来自你的 AI 助手的像素级精确图像](https://renderpixels.com/?ref=tailwindweekly.com)

RenderPixels 推出面向 AI 助手的图像渲染服务，通过支持 OAuth 的远程 MCP 接入 Claude、Claude Code、ChatGPT、GrokBot 等助手，将 AI 编写的 HTML 和 Tailwind CSS 在真实浏览器中渲染为平台精确尺寸的图片，解决图像模型输出尺寸不精确、文件过重且缺少可复用链接的问题。

- 🧩 **核心机制**：用户用自然语言描述文字、颜色和氛围，AI 助手把设计写成 HTML 和 Tailwind CSS，RenderPixels 在真实浏览器中渲染并返回文件；连接一次后即可在任意聊天中请求图像，无需 API key。
- ✅ **检查与预览**：每次渲染会报告裁切文字和缺失字体或图片，便于助手修复后重试；在 Claude 中图片直接出现在聊天内并提供 Download 和 Open image，其他助手提供含下载项的预览页，分享图还可预览链接展开效果。
- 🔗 **永久链接**：每个文件都有永久 URL，可直接放入页面、meta 标签或消息；但删除账户会删除渲染及其图像，相关链接将停止加载，用户需提前下载要保留的文件。
- 📊 **尺寸与体积**：2026 年 11 月的同提示对比中，ChatGPT 内置图像生成器对 1200×630 的 Open Graph 请求返回 1731×909、2.5 MB PNG，约重 29 倍；RenderPixels 返回精确的 1200×630、85 KB PNG，不到一秒完成渲染，同一设计还可一次输出其他尺寸。
- 🎨 **品牌套件**：可把颜色、字体和 logo 保存为命名品牌套件，后续按名称复用并保持跨平台一致；Fernly 示例用一次请求从同一设计生成 Open Graph、Story、Instagram 帖子和 X header 四个尺寸，再用第二次请求生成 favicon set。
- 📦 **输出类型**：支持 Instagram 帖子 1080×1440、X header 1500×500、透明 logo 1200×480、Open Graph 图 1200×630，以及包含 favicon.ico、apple-touch-icon、PWA 和 maskable 图标的 favicon set；示例覆盖 Instagram、banner、logo、favicon 和链接预览。
- ⚠️ **能力边界**：RenderPixels 不生成照片，而是渲染 HTML 和 CSS，可绘制文本、形状和 SVG 插画，并可通过任意 https URL 放置照片；字体可使用任意 Google Fonts 字体或自有 .woff2 文件。用户拥有生成的图像，但需自行拥有所用字体、logo 和照片的权利。
- 📈 **计费**：注册后有 50 次免费渲染且无需信用卡；之后可一次性购买永不过期的积分，1 积分等于 1 次渲染，完整 favicon set 仍算 1 次，编辑或修复重渲染另计 1 次；档位为 2,000 积分/$10（$0.005/次）、6,000 积分/$25（$0.0042/次）、15,000 积分/$50（$0.0033/次）、40,000 积分/$100（$0.0025/次）。
- 🔧 **接入方式**：MCP 服务器 URL 为 https://renderpixels.com/mcp，以 Streamable HTTP 添加并走 OAuth；Claude 在 Settings > Connectors > Add custom connector 中添加，Claude Code 运行 `claude mcp add --scope user --transport http renderpixels https://renderpixels.com/mcp` 后执行 `/mcp` 认证，ChatGPT 在 Plugins > Add > Add custom MCP server 中添加并用 `@RenderPixels` 调用，GrokBot 可直接提示连接该 URL；不支持 OAuth 的助手无法连接。
- 🛠️ **免费工具**：无需账户即可使用单图免费工具，覆盖 favicon 与应用图标、Open Graph 与链接预览、YouTube/Discord/Twitch/X/Instagram 等社交横幅与帖子、logo 和品牌套件生成，并按平台要求输出精确尺寸。

### [materia-ui · 适用于 React 的《最终幻想 VII》UI 库](https://www.materia-ui.com/?ref=tailwindweekly.com)

总结失败：模型未返回符合格式的摘要。

### [DevStash – 面向开发者的书签管理应用（保存代码、链接和文档）](https://www.devstash.app/?ref=tailwindweekly.com)

DevStash 是一款面向开发者的书签与知识管理工具，可保存文章、代码片段和 Markdown 笔记，并通过全文检索、集合与标签、AI 摘要与问答、阅读视图、音频朗读和视频转录来消化已收藏内容。产品采用按成功操作扣减的 credits 计费模式，新账户赠送 100 credits，浏览、搜索和编辑不收费；同时提供 Chrome、Firefox、Edge 扩展、iOS 和 Android 原生应用及 Web 端，并可自动同步 GitHub 星标仓库。

- 🚀 **正式上线**：DevStash 定位为开发者书签管理器，支持一键保存链接、文章、代码和想法，配套 AI 可对已保存内容进行总结、解释与对话。
- 🔍 **检索与组织**：可对页面正文、代码片段和笔记做全文搜索，并按标签或集合过滤；支持集合与标签管理、读者视图、公开集合链接分享。
- 🧠 **AI 问答**：AI 基于用户自己保存的内容生成摘要与回答，并标注来源站点与保存时间，例如对保存的 Postgres 文章回答部分索引只覆盖满足 WHERE 子句的行，因此体积更小、扫描更快、维护成本更低。
- 🔄 **多端采集与同步**：提供 Chrome、Firefox、Edge 浏览器扩展，iOS App Store 与 Android Google Play 原生应用以及 Web 应用，内容跨设备同步；GitHub 星标仓库会自动同步为可搜索集合。
- 📚 **阅读与媒体**：阅读视图去除干扰，文章可转为音频收听，视频书签支持 YouTube、Vimeo、Dailymotion 的转录。
- 🛠️ **库维护**：内置失效链接检查器与重复链接查找，笔记支持 Markdown 标题、清单、代码块和即时预览，代码片段带语法高亮、可搜索、可一键复制。
- 📦 **计费模式**：新账户无需信用卡即获 100 免费 credits；浏览、搜索、编辑免费，保存书签、AI 功能、音频和视频转录消耗 credits，且只在操作成功后才扣减，每项操作价格见 credits 页面。
- 🧩 **示例技术内容**：站内展示的收藏覆盖 React Server Components 零客户端 JS 渲染、useEffect 清理规则与 AbortController、React 19 的 Compiler、Actions、use()、useOptimistic 与 codemod 迁移、10 行 useDebouncedValue 钩子、SSR/ISR/RSC 按路由选择、V8 隐藏类与内联缓存、事件循环中微任务饿死渲染，以及 TypeScript 的 typeof、instanceof、in、判别联合与 satisfies 窄化。
- 💻 **代码片段示例**：演示片段包括闭包实现约 5 行的 debounce 与 throttle，以及带指数退避的 fetchWithRetry：最多重试 3 次，失败后延迟 2 的 i 次方乘以 1000 毫秒，全部失败抛出 all retries failed。
- ⚡ **工程实践示例**：保存的 CI 优化文章指出，通过正确缓存依赖、依据耗时数据拆分测试套件、避免重建未变更的 Docker 层，可将流水线从 40 分钟缩短到 6 分钟。

### [EnvKit — 适用于 Windows、macOS 和 Linux 的免费本地开发环境栈](https://envkit.net/?ref=tailwindweekly.com)

EnvKit 1.0 正式发布并新增 Linux 支持，将 nginx 或 Apache、各版本 PHP、MySQL/MariaDB、PostgreSQL、Redis、MongoDB、Mailpit、Node 运行时以及受信任的 .test HTTPS 站点整合进一个免费、无需账号的桌面应用。1.0 版本同时带来可实时捕获 dump()、查询、邮件、任务和 HTTP 请求的调试窗口，以及供 AI 编程助手调用的本地 MCP 服务器，并提供从 Laragon、XAMPP、WampServer 和 Laravel Herd 迁移的导入能力。

- 🚀 **正式版本与跨平台**：EnvKit 1.0 发布，新增 Linux x86_64 支持，与此前支持的 Windows 10/11 和 Apple Silicon（M1 及以上）macOS 并列；提供 .exe、.dmg、AppImage、.deb 和 .rpm 安装包，安装后自动更新，Windows 包约 17 MB，当前版本为 v1.0.13。官方数据显示累计 155,408 次下载、5,735 台机器使用、本周 1,678 次，GitHub 上有 734 个星标。
- 🧩 **一体化本地栈**：nginx、Apache、Caddy 或 FrankenPHP，PHP-FPM、Laravel Reverb、MySQL/MariaDB、PostgreSQL、Redis、MongoDB、Mailpit、Node 开发服务器、队列和定时任务被统一编排为一个本地环境；默认站点、主机记录、证书、vhost、PHP 版本和端口由同一份配置生成并保持同步，避免手工编辑 hosts、复制 vhost 或处理端口占用。
- 🔑 **受信任的 .test HTTPS**：EnvKit 在本机创建证书颁发机构，为每个 *.test 主机签发证书，使 https://name.test 可离线打开且无浏览器警告；支持配置 TLD，并为 127.0.0.1 管理默认站点。PHP 版本可按站点全局默认或独立固定，Xdebug 仅在请求需要时启用，以减少对其他请求的影响。
- 🔍 **实时调试窗口**：新调试窗口可拦截 dump() 和 dd()，捕获 N+1 查询和慢查询，并实时查看邮件、视图、事件、任务及出站 HTTP 请求；作用域可按站点和 Git 分支划分，覆盖 Laravel 与 Symfony。默认不将调试内容注入响应，只有开启 passthrough 才透传，AI 助手也可通过 MCP 读取这些数据。
- 🧠 **本地 MCP 服务器**：EnvKit 自带本地 MCP 服务器，让 AI 编程助手在不离开编辑器的情况下启动和诊断服务、添加站点、创建数据库及读取已捕获邮件；兼容 Claude Code、Codex、Cursor、Windsurf、VS Code、Zed、Gemini CLI 和 PhpStorm。官方示例中，针对 shop.test 返回 502，助手调用 doctor_site 发现 PHP 已停止、启动后复查得到 HTTP 200。
- 🔄 **现有环境迁移**：Windows 首次运行时可导入 Laragon 的项目与已启用 PHP 扩展，以及 XAMPP、WampServer 的项目、扩展和数据库；在 Windows 与 macOS 上还可链接既有 Laravel Herd 站点，减少切换时重新配置的工作量。
- 🛠️ **语言运行时与配套工具**：除 PHP 外内置按项目切换版本的 Node.js、nvm 与 .nvmrc 支持、Bun、Deno、Python、Go、Rust，以及 Java（Eclipse Temurin）配合 Tomcat；还提供 Cron 任务、内置 Git 面板（stage、commit、分支）、应用内 Tinker REPL、多语言与 RTL 界面。Servers 提供带分屏、代码片段和跳板机的 SSH 客户端，Files 支持 SFTP、FTP/FTPS 和兼容 S3 的存储，Deploy 可将本地站点部署到自有 Ubuntu 服务器。
- 🛡️ **签名与遥测说明**：macOS 应用经 Apple 签名与公证，Windows 自有程序使用 Certum 代码签名证书，且自 1.0 起不再添加 Windows Defender 排除项；安装包与发布说明公开在 GitHub。应用会发送匿名使用数据，包括安装与更新事件、版本心跳、操作系统、功能使用情况和错误报告，但声明不会发送项目、代码、数据库或凭据，可在设置中关闭或设置 ENVKIT_NO_TELEMETRY=1。
- 📊 **竞品对比与差异**：官方页面以尽力而为的快照形式对比 Laragon、XAMPP、AppServ 和 Laravel Herd 等工具，列出 22 行差异；例如与 Laravel Herd 相比，EnvKit 免费且包含 PostgreSQL、Redis、MongoDB、Mailpit、Reverb、调试窗口、Tinker REPL、定时任务、Python 与内置 Git 面板，而对方标注为免费加 €99/年 Pro。页面同时声明其中 9 项为 EnvKit 缺失功能、9 项在对方处属于付费层，并提示工具会变化，应以各自文档为准。
- 📦 **免费分发与终端安装**：所有功能随安装包提供，无需注册、无需信用卡、没有付费解锁层级；macOS 可由 .dmg 安装，Linux 使用 AppImage、.deb 或 .rpm，Windows 提供 .exe。也可通过终端安装，例如 Windows PowerShell 执行 irm https://envkit.net/install.ps1 | iex，安装后由应用自行更新。
