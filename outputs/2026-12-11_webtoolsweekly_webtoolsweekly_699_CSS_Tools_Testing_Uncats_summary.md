# [Web Tools Weekly Issue #699 (CSS Tools, Testing, Uncats)](https://webtoolsweekly.com/archives/issue-699/)

### [NoxKey — 面向开发者及其代理的纯本地密钥管理器](https://noxkey.ai/?utm_source=louis-lazaris&utm_medium=newsletter&utm_campaign=mac-launch)

NoxKey 推出面向开发者及其编码代理的 macOS 本地密钥管理器，以 macOS Keychain 为存储，并通过签名应用包缺少网络客户端 entitlement 实现离线隔离；它提供浏览器 localhost 填充、Touch ID Git 签名和内置 MCP 服务器，让代理经一次性授权引用在本地 shell 使用密钥，同时记录本地审计日志。该应用免费下载且无需账号，但无自动同步或云恢复，跨 Mac 迁移需自行准备恢复码或使用加密分享文件。

- 🚀 **发布与定价**：NoxKey for macOS 已在 Mac App Store 免费提供，要求 macOS 14+，下载和使用无需账号；可选邮箱登记可在未来引入付费定价后继续免费使用 macOS 版。
- 🧩 **本地保管库**：可保存 API keys、登录密码、tokens、恢复码、SSH 密钥、私钥和自定义 secrets，按组织/项目分组，并可在菜单栏 Quick Access（`⌘⇧1`）中搜索、筛选、复制或编辑；条目支持 Easy、Standard、Strict、Off-limits 安全级别。
- 🛡️ **离线隔离**：签名应用包没有网络客户端 entitlement，macOS 因而阻止其对外网络访问；页面列出 Not Tracked、Not Collected、No User Count、No App Telemetry、No Vault Data、Zero Secrets Received、Stays on Your Mac，官网注册在浏览器完成。
- 🌐 **浏览器与开发工作流**：Chrome 扩展支持在 localhost 按 `⌘⇧A` 按需填充测试登录，且 localhost 不弹自动保存；浏览器自动填充覆盖 Safari、Firefox、Chrome，支持按项目生成邮箱别名、保存 MFA 恢复码，并用 Touch ID 批准 `git commit -S` 签名。
- 🔑 **MCP 代理交接**：内置 MCP 服务器允许编码代理请求密钥，经 Touch ID 一次性批准后由 NoxKey 将密钥加载到本地 shell，避免密钥值进入聊天；请求、批准和操作写入本地审计日志。
- ⚠️ **代理可见性与引用限制**：代理可发现被允许的凭据名称和元数据；批准后 MCP 返回供本地 shell 使用的一次性引用，shell 一旦加载即可使用该值，打印或跟踪 shell 可能暴露；拒绝请求不会交出值，未使用引用 60 秒后过期，可重新申请。
- 🔄 **迁移与恢复限制**：NoxKey 不提供自动同步或云恢复，凭据存于本机 Keychain；换 Mac 前需确保能登录各账号并从其他设备取得恢复码，若用加密分享文件转移支持的 secrets，须在新 Mac 上于过期前导入。
- 📊 **本地审计日志**：本地审计日志记录谁在何时请求凭据及结果，便于开发者核查代理访问。

### [Alloy CSS | 一份样式表，搞定服务器渲染的 HTML](https://alloyhtml.com/)

Alloy CSS 以单一 MIT 许可样式表为服务端渲染的 HTML 提供可在 JavaScript 关闭时工作的对话框、菜单、抽屉、标签页和 toast，并配套暗色主题、AI 类名检查工具和 83 页模板，意在降低 Rails、Django、Laravel、htmx 以及 React、Vue 或纯 HTML 项目的构建与维护成本。

- 🚀 **开源样式表**：Alloy CSS 免费开源并采用 MIT 许可，核心是服务端渲染 HTML 的一个样式表；无需构建步骤，适配 Rails、Django、Laravel、htmx，也可用于 React、Vue 或单个 HTML 文件，CDN 地址为 `https://cdn.jsdelivr.net/npm/@alloyhtml/css@1/dist/alloy.min.css`。
- 🧩 **无脚本交互**：对话框使用 `<dialog>` 与命名按钮，菜单使用 popover，因此 dialogs、menus、drawers、tabs 和 toasts 在 JavaScript 关闭时仍可工作；示例发票卡片中的菜单、标记已付款的开关、toast 和对话框均为真实组件。
- 🎨 **暗色主题**：附带两个暗色主题，只需在主样式表后引入 `themes/dark.min.css` 并设置 media 为 `(prefers-color-scheme: dark)`，即可让所有部分跟随访问者设备；品牌颜色和字体也通过一个小文件覆盖。
- 🧠 **AI 辅助**：提供 `llms.txt` 和完整 class list，AI 可按同一套类名生成页面；`npx @alloyhtml/css check app/` 能检查未定义类，示例报出 `app/invoice.html:12 .mt-4`、`:18 .btn` 和 `.btn-primary` 共 3 个未定义类，并提示改用 kit class 或通过 `--css` 传入自定义样式表；在 Claude Code 中可用 `npx @alloyhtml/css skill` 让技能覆盖整个项目。
- 🧪 **兼容验证**：已在 JavaScript 关闭的 Chromium、Firefox 和 WebKit 中，按手机与桌面宽度测试；支持 Chrome 和 Edge 135、Firefox 144、Safari 26.2 及更新版本。
- 📦 **模板产品**：Alloy Templates 提供 9 类应用的 83 个页面，覆盖电商、后台、博客、在线学习、新闻、医疗预约、活动票务、招聘和公司简介，均使用同一 CSS，纯 HTML 一次性售价 $29；官网同时展示 9 个产品、83 个唯一页面和一套设计系统。
- 📚 **示例文档**：提供一个 HTML 文件、一个样式表、无脚本的 `example.html`，可直接使用并查看源码；文档为每个 class 提供实时示例，并提供新版本与模板的邮件订阅。

### [GitHub - shadcn-ui/lint：一款面向智能体的 Tailwind 设计系统 linter。编写智能体可验证的设计系统规则。· GitHub](https://github.com/shadcn-ui/lint)

shadcn-ui 开源 `@shadcn/lint`，定位为面向 Tailwind 设计系统的 agent-first linter：团队用规则声明组件允许和禁止的样式，编码代理在提交前运行 lint 即可验证，并从错误信息中获得基于组件、变体和主题的修复建议。它兼容 Tailwind v4，不要求使用 shadcn/ui，支持 React、Vue、Svelte 与 ESLint、Oxlint，目标是在不改组件 API 的情况下把设计系统约束变成代理可执行的检查。

- 🚀 **开源发布**：`@shadcn/lint` 以 MIT 许可证公开，定位为 agent-first linter；适用于 Tailwind v4 项目，`shadcn/ui` 非必需，提供 ESLint 和 Oxlint 插件，覆盖 React、Vue、Svelte。
- 🧩 **核心机制**：规则通过 `settings.shadcn` 和规则选项声明允许的类与组件契约；错误会说明哪个类不允许，并建议改用 size、margin、gap 或主题 token，还可用 `contracts` 按组件名（如 `^Button$`、`^CardTitle$`）定制 allow/deny。
- 🎯 **内置规则**：内置 `no-restyle`、`no-raw-colors`、`no-arbitrary-values`、`no-inline-styles`、`no-unknown-classes`、`require-static-classes`，分别拦截 className 重设样式、原始颜色、任意值、内联样式、Tailwind 无法生成的类（如 `rounded-huge`）和动态拼接类（如 `bg-${color}`）。
- 💬 **代理反馈**：支持自定义错误消息和占位符（如 `{{component}}`、`{{sizes}}`、`{{file}}`），可把组件可用的 size/variant、主题文件路径和设计系统说明直接写进 lint 错误，让代理知道怎么修。
- 🧪 **测评结果**：作者用编码代理跑了 150+ 任务；Sonnet 5、Haiku 4.5、Opus 5、GPT 5.6 Terra 均为 8/8 完成且错误从 69/66/42/117 降到 0，GPT 5.6 Sol 为 6/8 且 98 降到 0；Claude 对照运行中，带 lint 反馈的修复成本比仅给规则低 10% 到 48%。
- ⚙️ **安装要求**：需要 Node.js 20.19+，Bun 1.3+，ESLint 9.30+ 或 Oxlint 1.80+；React 用 `@typescript-eslint/parser`，Vue 用 `vue-eslint-parser`，Svelte 用 `svelte-eslint-parser`，也可用 Bun 1.3+ 的 `bun lint` 或 `bun --bun lint`，并建议把 lint 命令写入 `AGENTS.md` 让代理改完即跑。
- 🌐 **框架支持**：同一套规则、选项、contracts 和消息可跑在 React、Vue、Svelte；支持 `className`/`class`、表达式、`clsx` 形状、`cn`/`cva`/`tv` 等辅助调用、跨文件 `className`/`props.class` 透传和组件变体识别。
- ⚠️ **Oxlint 限制**：Oxlint 对 `.vue` 和 `.svelte` 只读取 `<script>` 块，不读取 template/markup，并会警告一次；Vue/Svelte 的 `<style>` 块是普通 CSS，需用 CSS linter；动态元素只应用 token 规则，不应用 `no-restyle`。
- 🔧 **配置项**：`settings.shadcn` 可配置 `ui` 前缀、`componentImports`/`ignoreImports`、`mergeFunctions`、`variantFunctions`、`themeImports` 和 `note`；shadcn/ui 项目通过 `components.json` 自动发现组件和主题，自定义项目才需手动配置；`themeImports` 仅作为 setting 使用，不从规则选项接收；`note` 会追加到所有规则消息，识别设置不作用于 `no-inline-styles`；内置类函数包括 `cn`、`cx`、`clsx`、`cva`、`tv`、`twMerge`、`twJoin`、`classNames`，内置变体函数为 `cva`/`tv`，自定义列表在默认基础上追加。
- 🏢 **Monorepo**：Monorepo 可将共享 UI 包前缀设为 `@workspace/ui/components`，通过 overrides 在 `packages/ui/src/components/**` 关闭 `no-restyle`，应用侧继续使用共享组件；若各应用 `components.json` 已指向共享包，可省略 `settings.shadcn.ui`，各应用保留自己的主题配置。
- 🔄 **TypeScript 对比**：README 用 Button 示例说明 TypeScript 只能报 `padding` 不在 `Pick<React.CSSProperties, "margin" | "width">`，而 `@shadcn/lint` 会提示 `<Button>` 自己管理间距，应改用 `size`（sm、lg）或 margin/gap，并指出只在设计明确要求时改 `components/ui/button.tsx`。

### [Ambient CSS — 一个基于物理的 CSS 光照系统](https://ambientcss.com/)

总结失败：模型未返回符合格式的摘要。

### [GitHub - Jakubantalik/transitions.dev：UI 动效智能体，包含 43+ 个精心打造的过渡效果库，一个适配你工作流的技能。· GitHub](https://github.com/Jakubantalik/transitions.dev)

transitions.dev 是 Jakubantalik 开源的可复用 CSS 过渡集合（仓库简介称 43+ 个手工调校的过渡），它把这些动效同时打包成可复制粘贴的 CSS 片段、npm CLI、可安装的 AI Agent Skill 以及实时调参的 Refine 工具，让开发者或编码代理能把统一的动效令牌直接套进任意项目，而无需引入演示用标记或尺寸。

- 🎨 **过渡库**：首页每张卡片演示一种交互模式，例如 card resize、number pop-in、notification badge、menu dropdown、modal、icon swap、success check、avatar group hover、error shake 等；README 表格列出 12 个示例，而 Skill 里有 18 个按过渡拆分的参考文件，仓库简介则标称 43+。
- 🛡️ **可移植片段**：每张卡片的复制按钮会生成一段自包含 CSS：在 `:root` 上定义语义化自定义属性，过渡规则以 `t-*` 类名隔离，并附带 `@media (prefers-reduced-motion: reduce)` 兜底，可直接粘到任意组件上。
- ⚙️ **npm CLI**：`npx transitions-dev add card-resize` 拉取单个过渡，`npx transitions-dev add --free` 一次取全部免费项，`npx transitions-dev list` 查看清单；免费项无需账号。Pro 过渡先用 `npx transitions-dev login` 走无密码浏览器设备流（终端不留 API key），再 `npx transitions-dev add confetti-burst` 获取 Pro 的 CSS 与 React 版本；`transitions-pro` 是旧包名，仅转发到 `transitions-dev`，不含付费源码，Pro 配方由鉴权 API 下发。
- 🧠 **Agent Skill**：`npx skills add Jakubantalik/transitions.dev` 安装技能，源码在 `skills/transitions-dev/`，包含 `SKILL.md`、18 个逐过渡参考文件（`01-card-resize.md` 至 `18-texts-reveal.md`）和独立的 `_root.css` 通用注入块，可被 Cursor、Claude Code、Codex 等工具在项目内直接调用。
- 💡 **UI 生成特效**：同一条命令还会装上 `skills/transitions-ui-generation/`，让界面看起来像正被 Agent 生成：先按元素自身结构画点状线框，再揭示真实 UI；它有两种模式 `skeleton` 与 `skeleton-texts`（附带 Agent 日志、正在写入的 motion CSS 和步骤行），并提供一份不依赖框架的运行时，可用 `demo.html` 预览。
- 🎯 **生成变体**：默认变体为 `ui`，另有 `text`（标题每个字形沿真实轮廓描点后淡入）、`small-text`（每行一条虚线）、`image`（先勾照片明暗、再取自身像素做半调与彩点、最后出图）、`auto`（全部合一），分别用 `demo-text.html` 与 `demo-editorial.html` 预览；`transform` 则在生成效果下把旧版 UI 的每个部件移动缩放到新位置、描入新增部件、溶解消失部件，见 `demo-transform.html`。
- 🔍 **既有界面分析**：对已在屏幕上的 UI，`scan` 用由自身布局生成的点带扫过界面，`analyze` 以带标签的方框追踪各部件，`generation` 是更细点阵的组件变体并让真实 UI 直接淡入；三者都可在 `demo.html` 中查看。
- 🔧 **构建同步**：Skill 由 `index.html` 生成以保证片段与展示站一致，改完源站后需执行 `npm run build`：`build/extract.mjs` 从 `index.html` 解析 `PROTO_TEMPLATES` 和 `:root { --pX-* }` 块，再用 `build/templates/` 中的模板重渲染 `skills/transitions-dev/` 下全部文件。
- 🔄 **Refine 工具**：`npx transitions-refine live` 会向运行中的应用注入时间线加 Refine 面板并启动本地 relay，无需 `npm install` 也不改源码；点 Refine 会让编码 Agent 把选中的 CSS/Motion 过渡对齐到 transitions.dev 的 motion tokens，或替换为库中过渡，建议从右侧滑入，可选用实时、可回滚的覆盖；加 `--llm` 会额外安装并接通 Cursor CLI 使 relay 持久走 LLM，`npx transitions-refine stop` 移除注入的 `<script>`；不加 `--llm` 时可在编辑器执行 `/refine live` 交给 IDE 内 Agent。源码在 `refine/`，发布为 `transitions-refine`。
- 📈 **配套页面与许可**：`prototypes.html` 提供每个过渡的交互式调参（时长、距离、缓动），`skill.html` 为技能落地页，`example.html` 以同屏对比展示通用 AI 输出与使用该 Skill 的弹窗效果并内嵌为 iframe；本地可用 `python3 -m http.server 8765` 运行。仓库现有 6.8k stars、334 forks、599 commits；过渡与技能可无限用于个人及商业项目、修改并发布，唯一限制是不得把库本身作为竞品过渡库或套件再分发，CLI、agent、Refine 等工具以 MIT 授权。

### [MicroLighter - 零依赖语法高亮器](https://davatron5000.github.io/microlighter/)

MicroLighter 是一个轻量级代码高亮库，gzip 后仅 2.09 kb，采用 TextMate grammar 并按需加载语言模块，同时用 ::highlight(token) 避免生成 span 包裹 token；它提供 npm 安装、自动运行脚本、自定义元素（复制控件和行号）以及覆盖 Web、系统、应用、脚本、配置和文档的多语言支持。

- ⚡ **体积与速度**：gzip 后仅 2.09 kb，强调加载和高亮速度。
- 🧩 **无 span 高亮**：通过 ::highlight(token) 高亮 token，不再为每个 token 生成 span。
- 📦 **基础安装**：使用 npm install microlighter 安装，导入主题如 microlighter/themes/github.css，给代码块加 language-* 类后调用 await highlightAll()。
- ⚙️ **自动运行**：导入 microlighter/microlighter.min.js 可自动高亮页面，并在派发 syntax-highlight 事件时重新高亮。
- 🛠️ **自定义元素**：导入 micro-lighter-element.min.js 后可用 <micro-lighter language="javascript" controls="copy" line-numbers> 包裹标准 <pre><code>，获得复制控件和行号。
- 🧠 **语法与按需加载**：支持 VS Code 使用的 TextMate grammar 格式；每种 grammar 独立成模块，仅在页面实际使用对应语言时加载。
- 🌐 **语言覆盖**：覆盖 Web（HTML、CSS、SCSS、JavaScript、TypeScript、TSX、Astro、Svelte、Vue、HEEx）、系统（C、C++、Rust、Go、Assembly）、应用（Java、C#、Kotlin、Swift、Objective-C、Dart、PHP、Elixir）、脚本（Python、Ruby、Bash、Perl、PowerShell、Lua、R）、数据/配置/文档（JSON、YAML、TOML、SQL、Markdown、GraphQL、Dockerfile、Git diff、INI、nginx）。
- 🧪 **Playground**：页面提供 Playground，可选择语言预览高亮效果。

### [GitHub - gavoja/twcss：一个小巧的 Tailwind 替代方案 · GitHub](https://github.com/gavoja/twcss)

TWCSS 是受 Tailwind 和 Twind 启发的极简 utility-first CSS 运行时，主打零构建、零依赖和一次导入即可使用；它通过 `tw` 属性在 DOM 中按需生成样式，支持原生 JavaScript、现代框架和 Shadow DOM，压缩后小于 11 kB，并以兼容 Tailwind 4 为目标，但在性能取舍下不支持部分特性。

- 🚀 **轻量运行时**：TWCSS 无需构建步骤和依赖，支持在 Node、Deno、Bun 中通过 `import 'twcss'` 自动初始化，也可通过 jsDelivr CDN 直接在浏览器加载；压缩并 gzip 后小于 11 kB。
- 🧩 **tw 属性机制**：元素通过 `tw="p-4 bg-indigo-800 text-slate-50 rounded-xl"` 声明工具类；带有 `tw` 且没有 `class` 的元素默认隐藏，以避免布局抖动或重绘，检测到 `tw` 变化后生成样式并写入 `class`。
- 🔄 **初始化与监测**：`twcss/compiler` 的 `init(document)` 可显式初始化 document 或 Shadow DOM，并通过 mutation observer 和 constructable stylesheets 动态生成样式；已存在或动态添加的自定义元素会自动处理，初始化后注册的自定义元素需显式调用 `init()`。
- 💻 **框架用法**：React 中 `tw` 属性支持数组语法做条件样式，例如 `tw={['p-4 bg-indigo-800 text-slate-50', isRounded && 'rounded-xl']}`；也可采用 Twind 风格，用 `init(document)` 返回的 `tw('p-4 rounded-xl')` 生成类名。
- 🛠️ **可扩展配置**：`init()` 支持通过 `classes`、`colors`、`keyframes`、`queries` 和 `preflight` 扩展或覆盖默认工具类、OKLCH 颜色、动画、媒体查询和预检样式；浏览器端可通过全局 `twExtend` 注入扩展，自定义查询不能与状态或伪元素冲突。
- ⚠️ **兼容性限制**：TWCSS 以兼容 Tailwind 4 为目标，但出于性能考虑不支持复合属性（如 `text-<size>/<number>`、`rounded-s-`）、`group-`/`peer-` 父/兄弟状态、`bg-linear-`/`bg-radial-`/`bg-conic` 渐变、`divide-`、`outline-hidden`、阴影颜色与自定义阴影、遮罩渐变、非媒体查询或无参伪元素的 hover/focus 等状态，以及多轴 `translate`/`scale` 组合等，完整列表见 `REFERENCE.md`。
- ⚡ **行为差异**：默认视口媒体查询只有 `sm`、`md`、`lg`，默认动画为 `expand`、`toast`、`fade`；`:has()` 和 `:not()` 仅分别通过 `has-`、`not-` 前缀使用；`transition` 不设置持续时间，需显式使用 `duration-*`；文本颜色原始值用 `color-[]` 而非 `text-[]`。
- ✅ **新增支持**：新增对 `scrollbar-gutter`、`scrollbar-width`、`scrollbar-color` 和 `word-spacing` 的支持。

### [Aura — 渐变生成器与制作工具](https://auragradients.vercel.app/)

Aura 是一个小型且持续增长的氛围渐变集合，基于分层渐变和 CSS blend modes 生成柔和、有大气感的背景，目标是便于放到任意界面之后使用。页面目前展示 206 个 Backgrounds，并提供分类浏览、预览、自定义和复制提示词等操作入口。

- 🎨 **产品定位**：Aura 聚焦环境感渐变背景，强调柔和、氛围化和可直接置于界面后方使用。
- 📦 **资源规模**：页面列出 206 个 Backgrounds，示例包括 Sunrise Drift、Golden Hour、Midnight Sapphire、Dusty Rose、Aurora Nova、Aurora Borealis、Aurora Beams、Midnight Horizon、Champagne Fizz、Silver Mist、Arctic Frost 和 Ember Glow。
- 🧩 **核心机制**：背景由 layered gradients 与 CSS blend modes 组合生成，通过多层渐变和混合模式形成类似光线的视觉效果；分类包括 All、Aura、Mesh、Nebula、Prism、Lattice、Grain、Glass 和 Flux。
- 🛠️ **使用入口**：每个背景提供 `Preview`、`Customize` 和 `Copy Prompt`，页面支持 `Browse gradients`，并引导用户在 GitHub 上 Star。

### [GitHub - annoyingmouse/wc-risk-matrix：此 Web 组件可创建高度可配置、无障碍的风险矩阵。 · GitHub](https://github.com/annoyingmouse/wc-risk-matrix)

annoyingmouse/wc-risk-matrix 是一个以 likelihood 为纵轴、impact 为横轴的 Web Component 风险矩阵，1.0.1 版本支持通过 unpkg 或 npm 安装，并可通过属性或 JavaScript 属性配置维度、选择、标签和颜色。其核心包括派生分数与颜色映射、真实表格和按钮带来的无障碍交互、light DOM 可样式化、只在真实用户操作时派发的 risk-select 事件，以及表单关联能力。

- 🚀 **组件发布**：`@annoyingmouse/wc-risk-matrix` 1.0.1 以 MIT 许可发布，可通过 unpkg 加载 `wc-risk-matrix.css` 和模块脚本 `wc-risk-matrix.js`，也提供 `dist/wc-risk-matrix.min.js` 与 npm 安装；组件用于创建 likelihood 在纵轴、impact 在横轴的可配置风险矩阵。
- 🧩 **矩阵维度**：`likelihood`/`impact` 表示当前选择，`likelihood-steps`/`impact-steps` 默认 5 且互相独立，因此可形成非方阵；轴标签由 `likelihood-label`/`impact-label` 配置，默认分别为 `Likelihood` 和 `Impact`，选择值可为 1 到 steps 或 `null`。
- ⚙️ **校验差异**：属性校验刻意宽松：缺失或越界的 `likelihood`/`impact` 读回 `null`，无效的 `likelihood-steps`/`impact-steps` 回退到 5；JavaScript 属性校验严格，例如在 5 步矩阵中设置 `matrix.likelihood = 99` 或 `matrix.likelihoodSteps = 0` 会抛出 `RangeError`。
- 📊 **分数与值**：`matrix.score` 是只读派生值 `likelihood * impact`，任一方未设置即为 `null`，且没有 score 属性；`matrix.value` 在无完整选择时返回 `null`，否则返回 `{ likelihood, impact, score, colour }`，也可赋值设置双轴或赋 `null` 清除选择。
- 🎨 **颜色配置**：`colours[score - 1]` 将每个分数映射到颜色，数组需有 `likelihoodSteps * impactSteps` 项；支持 JS 数组或 JSON 属性，颜色必须为 3 位或 6 位十六进制；`colours` property 非法会抛 `TypeError`，非法属性会记录警告并使用生成的默认色；未提供颜色时按分数占最大可能分数的比例分桶到绿、黄、琥珀、红、深红五级。
- 💬 **事件机制**：用户点击单元格或用 Enter/Space 激活其真实 `<button>` 后触发 `risk-select`，`event.detail` 为 `{ likelihood, impact, score, colour }`，事件带 `{ bubbles: true, composed: true }`；仅真实用户激活触发，程序化设置 likelihood、impact、value 或对应属性不会派发。
- 💻 **Light DOM 样式**：组件使用 light DOM 而非 Shadow DOM，渲染为普通 `<table>` 等标记，稳定 CSS 类包括 `.risk-matrix`、`.risk-matrix__button--selected`、`.risk-matrix__likelihood` 等；按钮带有 `data-score`、`data-likelihood`、`data-impact`，并提供 `--risk-colour`、`--risk-border-colour` 等自定义属性以便外部样式覆盖。
- ♿ **无障碍**：矩阵是真实 `<table>`，impact 列头使用 `<th scope="col">`、likelihood 行头使用 `<th scope="row">`，每个单元格是 `<button type="button">`；按钮显示数字分数并带类似 `Likelihood 3, impact 4, risk score 12` 的 `aria-label`，选中项 `aria-pressed="true"`，其余为 false，风险不只靠颜色表达，焦点样式不被抑制。
- 🏢 **表单关联**：`<wc-risk-matrix>` 声明 `static formAssociated = true`，可作为表单关联自定义元素放入 `<form>` 并设置 name；提交值是数字 score 的字符串，例如 "12"，不是 likelihood/impact 对；若服务端需要两个分项，应客户端读取 `matrix.value` 后通过隐藏字段提交。
- 🌐 **浏览器支持**：目标浏览器为支持原生 Custom Elements v1 与 ElementInternals/form-associated custom elements 的当前常青浏览器，不包含 polyfill；仓库 `index.html` 提供非方阵、自定义颜色和外部重样式等更完整示例。

### [Website Malware Scanner – 免费 Google Safe Browsing 检查](https://cleantalk.org/website-malware-scanner)

CleanTalk 的免费网站恶意软件与安全检查器目前处于 Beta，主打无需安装或注册即可对任意公开网站做前端扫描，检查恶意代码、隐藏外链、公共黑名单与 DNS 过滤、SSL、CMS、已知漏洞、Git/SVN 暴露、JavaScript 与 iFrame 调用等，并用 100 分制安全评分汇总风险；由于其只请求公开页面和内容，无法访问后端或读取 PHP 等内部文件，完整深入扫描仍需配合 WordPress Security 插件或 Uniforce。

- 🧪 **Beta 免费扫描**：当前为 Beta；免费、无需安装或注册，输入 URL 即时扫描，单次扫描可能长达一分钟；支持 WordPress、其他 CMS 和自定义站点，并会爬取嵌套页面以发现目标页后隐藏的恶意软件。
- 🧩 **前端扫描边界**：仅通过直接请求公开页面和内容分析网站，不访问后端，不能检查服务器端逻辑，也不能读取 PHP 文件或其他内部系统文件；需要覆盖后端和关键 PHP 文件时应使用 WordPress Security 插件或 Uniforce。
- 🛡️ **检查范围**：覆盖恶意代码、病毒、木马、恶意脚本、隐藏外链、外部和内部链接、JavaScript 与 iFrame 调用、重定向、Spam SEO、恶意签名、drive-by download、页面与服务器信息、安全响应头、SSL、CMS 识别、公开 Git/SVN 仓库暴露以及已知 WordPress 插件 CVE，并按报告区块给出修复建议和影响说明。
- 🌐 **公共列表与 DNS 过滤**：对照 Google Safe Browsing、CleanTalk Block Lists 及 AdGuard、AdGuard Family、CleanBrowsing Adult/Family/Security、Cloudflare Family、Comodo Secure DNS、Google DNS、Neustar Family Protection、OpenDNS FamilyShield、Quad9、Yandex Safe Browsing 等服务，报告参考中该组为 18 项检查；DNS 过滤查询若返回 0.0.0.0 表示被该提供商屏蔽，否则返回实际 IP。
- 📊 **安全评分**：总分为 100 分，报告中每个失败区块扣除相同分数；0-39 为低安全分，40-69 为中低，70-89 为良好但存在警告，90-100 为高安全分。
- ⚠️ **已知漏洞与仓库暴露**：会检测 WordPress 插件版本关联的已知 CVE，建议核对版本并更新到修复版本，无修复版本时禁用移除或替换；同时检查 /.git/config、/.git、/.gitignore、/.svn、/.svn/entries、/.svn/wc.db 是否可公开访问，暴露可能泄露源码、部署路径、提交历史和凭据。
- 📈 **运行数据与版本**：过去 7 天完成 22,238 次扫描并检测到 11,997 个安全问题；当前扫描器版本为 2.11，扫描结果最多保存 30 天。
- 🔑 **监控与报告发布**：可启用每日安全检查，无需插件或 CMS 扩展；要将扫描报告发布到公开列表，需要付费 Security 许可证并在设置中开启报告共享，CleanTalk 保留不经解释隐藏报告的权利。

### [Wirewiki](https://www.wirewiki.com/)

该页面汇总了一组域名与IP地址诊断工具，覆盖DNS传播检查、SPF/MX/TXT记录查询、DNS解析链路追踪、区域传送检测、DNS历史记录、网站IP查询和反向DNS查询，主要用于排查域名解析、邮件记录和IP映射配置问题。

- 🔍 **DNS传播检查**：DNS propagation checker用于检查域名的DNS记录是否已完成传播。
- 🧩 **记录查询**：SPF lookup检查域名SPF记录是否正确，MX lookup查找邮件服务器，TXT lookup查找文本记录。
- 🧭 **解析链路追踪**：DNS trace从根服务器到权威名称服务器追踪DNS委派路径。
- 🛡️ **区域传送检测**：Zone transfer checker检查DNS区域传送是否启用，并可查看DNS记录。
- 🗓️ **DNS历史**：DNS history查看域名的历史DNS记录变更。
- 🌐 **网站IP查询**：Website to IP lookup用于查找网站对应的IP地址。
- 🔗 **反向DNS**：Reverse DNS lookup用于查找IP地址对应的规范域名。

### [GitHub - wieandteduard/port-menu：一款小巧的 macOS 菜单栏应用，可跨项目跟踪你的开发服务器。· GitHub](https://github.com/wieandteduard/port-menu)

Port Menu 是一款常驻 macOS 菜单栏的轻量应用，面向多项目本地开发场景，无需配置即可自动发现正在运行的开发服务器，并集中展示项目、分支、端口和运行时长，支持停止、打开或复制本地地址。项目面向 macOS 14 及以上用户提供下载，源码使用 Xcode 15+ 构建，采用 MIT 许可证。

- 🧩 **核心机制**：应用每隔几秒扫描本机正在运行的开发服务器，并关联显示 Git 仓库名、当前分支、端口和运行时长，强调无配置、无设置即可使用。
- 🎯 **菜单操作**：可直接从菜单栏停止服务器或在浏览器中打开，右键可复制 localhost URL，便于在多项目间快速切换。
- 🚀 **发布与安装**：提供 macOS DMG 下载，需 macOS 14 Sonoma 或更高；下载后拖入 Applications 并从菜单栏图标启动。GitHub Releases 提供已签名和公证的构建。
- 🛠️ **源码构建**：需克隆仓库后进入 Porter 目录并打开 `Porter.xcodeproj`，构建环境要求 Xcode 15+。
- 🧪 **测试**：使用 `xcodebuild test`，指定 `Porter.xcodeproj` 工程、`Porter` scheme 和 `platform=macOS` 目标运行测试。
- 📖 **发布流程**：维护者可按照 `docs/releasing.md` 中的流程发布签名和公证的 macOS 构建。
- ✅ **许可**：项目采用 MIT 许可证。

### [订阅 | The Code](https://codenewsletter.ai/subscribe?utm_source=clickrelay&utm_medium=paid_newsletter&utm_campaign=the-code-subscriber-growth&utm_content=web-tools-weekly)

提供的正文仅为 AI 编程周刊的订阅推广、受众说明以及隐私政策和使用条款提示，未包含可供整理的产品发布、技术机制、版本或实践内容，因此无法据此形成实质性的技术周刊摘要。

- 📝 **内容缺失**：原文只重复订阅邀请和 200+ 免费工程资源等推广信息，未提供文章正文或可核实的技术细节。

### [BugShot — 一步搞定 Bug 报告](https://bug-shot.com/)

`BugShot` 是面向 Google Chrome 的一站式 bug 报告扩展，把页面检查与样式编辑、录制回放、AI 报告、环境上下文采集、日志同步查看和问题跟踪器提交整合在浏览器内；免费且无需注册，通过 OAuth 或 API key 连接 `Jira`、`GitHub`、`Linear`、`Notion` 等，减少复现、截图和跨工具沟通成本。

- 🚀 **产品定位**：`BugShot` 以 Chrome 扩展形式提供 bug 发现、捕获与报告能力，免费且无需注册，从 Chrome Web Store 安装后即可使用，面向 QA、设计及前后端开发者。
- 🧩 **检查与编辑**：点击页面元素可查看其应用的样式和属性，并在可视化编辑器中实时调整；AI Styling 支持用自然语言描述修改，由 AI 重写 CSS，并在页面上对比修改前后效果。
- 🔄 **录制回放**：支持实时录制，也可从常开的回放缓存中抓取最近 30 秒，即使发现 bug 较晚也能保留现场。
- 🧠 **AI 报告**：将捕获的数据转为结构化报告，包含复现步骤、预期行为和实际行为，减少人工整理文字说明。
- 📦 **上下文采集**：每份报告自动附带浏览器、分辨率和 DOM 上下文，避免再向报告者追问环境配置。
- 🔗 **一键建单**：可将带完整附件的问题一键提交到 `Jira`、`GitHub`、`Linear`、`Notion` 等跟踪器；通过 OAuth 或 API key 连接后，项目、标签、指派人和优先级会自动同步。
- 🔍 **日志联看**：内置日志查看器，视频可与 console、network 和操作日志同步播放，便于定位 API 或前端错误。
- 📈 **状态跟踪**：可在 `BugShot` 内实时查看已提交问题的状态，并直接更新，无需打开对应跟踪器。
- ⚙️ **使用流程**：连接跟踪器后，依次选择捕获模式、编辑样式、由 AI 生成草稿、提交报告并检查问题状态，全流程留在浏览器内完成。

### [FixtureKit — 在本地生成 TypeScript 与 Zod 测试数据](https://fixture-kit.vercel.app/)

总结失败：模型未返回符合格式的摘要。

### [GetStack - 即时检测任意网站的 CMS](https://gtstk.dev/)

总结失败：模型未返回符合格式的摘要。

### [免费 WordPress 网站检查工具 | BugShield](https://bugshield.co.uk/tools)

BugShield 提供一套包含 14 款免费工具的 WordPress 检查工具集，用户无需账号或安装插件，即可从外部查看站点健康、软件与安全风险、搜索和 AI 可见性、SSL/域名状态，并估算维护成本。其核心是以公开信号给出可操作的下一步，同时明确外部扫描的能力边界；更深入的内部清单与持续监控由使用 WordPress 插件的维护计划承担。

- 🚀 **免费工具集**：BugShield 共提供 14 款工具，覆盖站点健康与软件、安全检查、搜索与 AI 可见性、维护预算四类；无需账号、免费使用，也无需安装插件。
- 🧩 **外部非破坏扫描**：扫描器从 BugShield 服务器读取公开网站信号，不上传插件、不编辑站点、不尝试获取访问权限；成本计算器仅使用用户输入的数据。
- 🛡️ **漏洞与安全头检查**：提供 WordPress Vulnerability Scanner、WordPress Plugin Vulnerability Lookup 和 WordPress Security Header Checker，可查看公开软件线索、已知安全问题、插件版本公告缺口以及缺失的浏览器保护响应头。
- 🧪 **PHP2Shell 与 XSS2Shell**：PHP2Shell Vulnerability Checker 对照 2026 年 10 月 21 日发布的安全修复检查 PHP 版本，并给出补丁指引与未验证结果；XSS2Shell checker 用于 WordPress 登录页检查，无需安装插件。
- ⚙️ **站点与软件健康**：WordPress site health scan、Uptime Checker、WooCommerce Health Checker、PHP Compatibility Checker 和 Plugin Detector 可检查公开的软件、性能、SEO、SSL、域名健康、HTTP 状态、HTTPS 与商店页面访问、PHP 最低要求线索及公开插件线索。
- 🌐 **搜索与 AI 可见性**：Robots.txt Validator 检查抓取规则、语法和 sitemap 声明；XML Sitemap Validator 检查访问错误、结构和 URL；WordPress AI readiness checker 自动检查 discovery、Markdown access、crawler rules 和 agent protocols。
- 📊 **维护成本估算**：WordPress Maintenance Cost Calculator 根据投入小时数、费率、托管和许可证费用，计算 DIY WordPress 维护的月度与年度总成本。
- ⚠️ **检测边界**：外部扫描只能覆盖工具所针对的公开信号；隐藏插件、隐藏版本和私有服务器细节无法确认，私有文件、数据库记录、账号和服务器设置也不在检查范围内，清晰结果不代表站点完全安全。
- 🔄 **后续修复与维护计划**：发现问题时应保留结果、确认有可用备份并查看建议的下一步；可请求一次性修复，由开发者调查并在付费工作前确认价格。免费工具无需插件，BugShield 维护计划则通过 WordPress 插件进行更深入内部清单和持续监控。

### [安全响应头检查器 — stillorigin](https://stillorigin.net/tools/security-headers/)

stillorigin 提供安全响应头检查器，用户输入域名后，可以查看网站首页返回的六类安全响应头以及每个响应头的作用，并了解网站是否通过 HTTPS 响应、HTTP 访问是否跳转到 HTTPS；该工具不评分，只展示响应头实际发送的值或未发送状态，不存储被检查的网站，仅支持公网地址，并设有约每分钟 10 次的检查限制。

- 🚀 **工具定位**：输入 `example.com` 这类网站名即可检查首页安全响应头；若粘贴完整地址，只取网站名，且只检查首页。
- 🧩 **检查项**：覆盖 `Strict-Transport-Security`、`Content-Security-Policy`、`X-Frame-Options`、`X-Content-Type-Options`、`Referrer-Policy` 和 `Permissions-Policy` 六类响应头，并展示每项用途。
- 🔄 **HTTPS 状态**：结果同时显示网站是否通过 HTTPS 响应，以及明文 HTTP 访问是否被跳转到 HTTPS。
- ⚙️ **请求机制**：通过 HTTPS 请求首页一次并读取响应头，不读取页面正文、不发送 Cookie；同站的 www/非 www 或路径跳转最多跟随三次，跳转到其他站点即停止；另发一次明文 HTTP 请求检查跳转。
- 🛡️ **缺失与等效**：每个响应头显示实际发送值或 `Not sent`；若未发送 `X-Frame-Options`，会注明 `Content-Security-Policy` 的 `frame-ancestors` 是否等效，仅报告模式的 CSP 不算覆盖。
- ⚠️ **使用限制**：仅允许检查公网网站，指向私有或保留地址的域名会被拒绝；不存储所检查网站；每访客约每分钟 10 次检查。
- 🎯 **不设评分**：工具不提供评分，因为合适的安全头取决于网站本身，缺失不一定有问题，已发送的头也可能配置宽松，因此只展示发送情况供用户判断。

### [适用于任意规模时间序列工作负载的 Postgres | Tiger Data](https://www.tigerdata.com/go/trial?utm_source=clickrelay&utm_medium=paid_newsletter&utm_campaign=tiger-cloud-free-trial-1-000-credits&utm_content=web-tools-weekly)

Tiger Data 将 Tiger Cloud 定位为面向任意规模时序负载的 Postgres 服务，强调单个 Tiger Cloud 服务可以实现每天处理 3 万亿个指标、存储 3 PB 数据并处理 1 quadrillion 个数据点的真实规模；该服务通过存算分离、读写分离、高可用、企业合规、可观测性和生态集成来覆盖从开通到运维的环节，同时提供新账户 1000 美元、30 天有效的试用额度。

- 🚀 **服务定位**：Tiger Cloud 面向任意规模的时序工作负载，原文给出的单个服务真实规模为每天 3 万亿个指标、3 PB 数据和 1 quadrillion 个数据点。
- ⚙️ **存算分离**：通过最多 10 个节点的 replica sets 分离读写，并结合分层 SSD/S3 存储；计算和存储可独立扩展，以避免为空闲容量付费。
- 🛡️ **高可用**：提供 Multi-AZ 集群、自动故障转移、point-in-time recovery 和跨区域备份。
- 🏢 **企业合规**：支持 SOC 2、HIPAA 和 GDPR，并提供始终开启的加密、SSO、RBAC 和审计日志。
- 📊 **可观测性**：通过查询下钻和仪表盘展示性能与错误，并将指标发送到 CloudWatch、Datadog、Prometheus。
- ⚡ **快速开通**：可在数分钟内完成数据库开通，并通过 SQL、CLI、Terraform、Cursor 或 Claude Code 管理。
- 🔗 **生态集成**：可与首选云厂商及更广泛的 Postgres 生态集成。
- ✅ **企业支持**：提供合同化 uptime SLA、区域数据隔离、企业级合规认证，以及 24/7 全球 Postgres 专家支持和保证响应时间。
- 📦 **试用额度**：新账户可获得 1000 美元额度，有效期 30 天，无需信用卡。

### [错误](https://randofont.alesh.com/)

无法总结：获取内容时出错 - HTTPSConnectionPool(host='randofont.alesh.com', port=443): Max retries exceeded with url: / (Caused by SSLError(SSLEOFError(8, '[SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1010)')))

### [GitHub - Dancode-188/synckit：面向 React、Vue 和 Svelte 的本地优先协作 SDK。开箱即用：富文本、撤销/重做、光标和在线状态。 · GitHub](https://github.com/Dancode-188/synckit)

SyncKit 是面向 React、Vue 和 Svelte 的本地优先协作 SDK，当前 `v0.3.0` 已标记为生产可用；它把离线存储、实时同步、CRDT 协作、富文本、撤销重做、在线状态和光标共享整合为开箱即用方案，并支持自托管与 MIT 许可，目标是让应用用少量代码获得实时协作与离线能力。

- 🚀 **正式发布**：SyncKit 当前版本为 `v0.3.0`，项目标记为生产可用，提供核心 SDK 及 React、Vue、Svelte 适配器；采用 MIT 许可且可自托管，强调避免供应商锁定。
- ⚡ **包体积**：完整包为 154KB gzipped；`@synckit-js/sdk/lite` 为 46KB gzipped 的轻量版本，偏本地优先基础同步；搭配 React 约 310KB total。
- 🧩 **冲突解决**：普通文档并发写入采用 Last-Write-Wins（LWW）加向量时钟；文本编辑使用 Fugue CRDT，富文本格式合并使用 Peritext；操作先在设备本地应用并存储，再在联网时同步。
- 📦 **功能范围**：内置 Fugue 文本 CRDT、Peritext 富文本、跨标签页撤销/重做、在线状态、光标共享、PN-Counter、OR-Set、IndexedDB/OPFS/内存存储，以及基于 BroadcastChannel 的跨标签页同步。
- 🌐 **框架适配**：官方提供 React hooks、Vue 3 composables、Svelte 5 stores；包含 QuillBinding 以集成 Quill，并提供 Todo、协作编辑器、项目管理等示例应用。
- 🏢 **多语言服务端**：服务端实现覆盖 Bun + Hono 的 TypeScript、FastAPI 的 Python、Go 和 ASP.NET Core 的 C#，均标记为稳定；同步服务器可选，客户端可离线独立运行。
- 🛡️ **可靠性与限制**：Fugue/Peritext 处理文本并发，同字段并发写入由 LWW 选定一个结果；算法用 TLA+ 建模检查，覆盖范围以 `protocol/tla` 为准；测试覆盖 TypeScript、Rust、Python、Go、C#，共 2100+ 测试。
- 📊 **性能基准**：本地操作 <1ms，单字段更新约 5-20μs；跨标签页同步 <1ms，网络同步 10-50ms p95；10K 文档约 3MB 内存。这些为项目 README 基准，实际表现取决于场景。
- 🔍 **生态对比**：对比 Firebase/Supabase，SyncKit 强调无需服务端即可离线使用和自托管；对比 Yjs/Automerge，其差异化是内置富文本、撤销/重做、在线状态、光标和 React/Vue/Svelte 适配，但默认包体积高于 Yjs 核心。
- 🗓️ **后续计划**：路线图包含原生 Rust 服务端、面向 Node.js/Bun/Electron 的 SQLite 存储、多表关系同步 SQL Sync 和可视化冲突解决界面，均标记为待完成。

### [GitHub - pixlcore/xyops：Cronicle 的下一代：开源任务调度、可视化工作流、服务器监控、告警与事件响应。· GitHub](https://github.com/pixlcore/xyops)

xyOps 作为 Cronicle 的下一代开源自托管平台，将作业调度、可视化工作流、服务器监控、告警和事件响应整合到同一套系统中，强调零遥测、无功能门槛，并以 BSD 3-Clause 许可发布；同时提供 Cronicle 迁移、Docker 快速试用、xyCLI 命令行和 MCP 接入等路径。

- 🚀 **平台定位**：xyOps 定位为 Cronicle 的下一代产品，将作业调度、可视化工作流、服务器监控、告警和事件响应整合到一个完全开源、自托管的平台中，面向需要统一运行与运维上下文的团队。
- 🧩 **调度能力**：可在单台服务器、服务器组或整个集群上运行脚本和插件，支持 cron 表达式、固定间隔、Webhook、优先级、队列和资源限制，覆盖批量与定时任务场景。
- 🎨 **可视化编排**：工作流支持分支、并行执行、汇合、人工审批、可复用子工作流、重放和数据传递，用可视化方式表达复杂自动化流程。
- 🔍 **告警快照**：告警触发时可冻结相关服务器的指标、进程、网络连接、活动作业和告警数据，打开告警及快照即可查看事故现场证据；还可将失败和告警转为创建工单、调用 Webhook、阻止不安全启动或自动修复等动作。
- 🔄 **Cronicle 迁移**：项目由 Cronicle 作者构建，现有用户可通过界面导入 Cronicle 数据，保留兼容插件和调度概念，把多路事件转换为可视化工作流，并使用不依赖 Node.js 的轻量 xySat worker 执行作业，可启用兼容模式并选择恢复 Cronicle 品牌。
- 💻 **CLI 与 MCP**：`xyCLI` 可通过 npm 安装 `@pixlcore/xycli`，用于启动作业和工作流、跟踪输出、排查失败及检查服务器；其 MCP 服务器支持 STDIO 或 HTTP，让兼容 AI 助手按现有 API key 权限操作，`--read-only` 可禁用所有变更和执行工具。
- 🛡️ **开源隐私**：完整应用采用 BSD 3-Clause 许可，无独立商业版功能门槛，也不需要厂商云控制面；作业、日志、指标、密钥、文件、工单、快照和配置保留在用户基础设施内，且不发送产品遥测。
- 🏢 **支持模式**：社区层包含 SSO 和气隙运行等全部应用功能；Professional/Enterprise 付费支持提供私有工单、更短响应目标以及部署、升级、迁移、SSO 和气隙的实操协助，应用本身在各层级保持一致。
- 🧪 **Docker 试用**：提供 `docker run` 一次性试用方式，启动带本地 worker 的 xyOps conductor，映射 `5522` 端口并以 `admin`/`admin` 登录；容器停止后 Docker 会删除容器及其数据，适合快速体验，持久化部署需参考自托管指南。

### [GitHub - WordPress/browser-extension：浏览 WordPress 网络。· GitHub](https://github.com/WordPress/browser-extension)

WordPress 官方浏览器扩展 v1.0 正式发布，由 WordPress Foundation 发布，已上架 Chrome Web Store 与 Mac App Store（Safari）。它把原本挤在网站视口内的管理栏快捷入口迁移到浏览器工具栏，自动识别 WordPress 站点，并提供编辑、跳转后台、托管商识别与开发者工具，同时保持无遥测、纯本地运行的隐私模型。

- 🚀 **正式发布**：v1.0 已上线，Chrome/Chromium 用户可从 Chrome Web Store 安装，macOS Safari 用户可从 Mac App Store 安装；GitHub Releases 另提供解压版与 ad-hoc 签名的 Safari 包用于测试开发。ROADMAP.md 是开放社区输入的草案而非固定计划，Firefox Add-ons 与 Edge Add-ons 列为 1.0 之后。
- 🧩 **站点识别**：通过 REST API 链接、generator 标签、资源路径和 body class 判断是否为 WordPress；工具栏图标有三种状态：已登录为带绿色角点的 WordPress 蓝圆盘，未登录为同款无点，非 WP 站点为灰蓝圆盘。
- ⚡ **一键编辑**：支持直接跳转编辑文章、页面、分类、标签、作者和自定义文章类型（含 case-study 这类带连字符的 CPT slug）；块主题下博客索引、归档等模板页进入站点编辑器。快捷键 Alt+Shift+E（Mac 为 Option+Shift+E），可在 chrome://extensions/shortcuts 自定义。wp-admin 编辑界面还可一键查看已发布页面或带 nonce 预览草稿。
- 🗓️ **Random Post**：仅在 WordPress 7.2 及以上、且站点会把 ?random=1 重定向的安装中出现；扩展用一次 HEAD 请求检测并按安装缓存一周，关闭该功能或旧版本的站点不会显示。它始终排在动作列表最后，可在选项页关闭。
- 🌐 **托管识别**：可识别 WP Engine、WordPress VIP、Pantheon、Kinsta、Flywheel、Cloudways、WordPress.com、Pressable 以及本地开发环境，结果按 origin 缓存 90 天。
- 🛠️ **开发者工具**：提供 iPhone 尺寸的移动预览窗口、绕过页面缓存、清除 cookies 与站点数据（保留 WP 登录态）、用面包屑提示高亮 wp-block-* 元素的 Highlight Blocks，以及检测到 Query Monitor 时的开关。
- 🛡️ **隐私与权限**：无遥测、无分析、无第三方跟踪；扩展只在本地读取当前页面，登录管理员时调用站点自身的 REST API 获取主题与插件信息，数据不离开浏览器。权限按最小化原则审计并在 SECURITY.md 逐条说明，打包的 Chrome 版本移除了冗余的 activeTab（#61）。
- ⚙️ **选项页**：浏览器级默认设置放在独立选项页（Chrome 经 chrome://extensions 进入，Safari 经设置中的扩展面板），弹窗内不放入口。可设置默认隐藏管理栏、关闭 Random Post、开启实验性的站点信息面板（展示活动主题、已装插件、站点名与 REST 命名空间，启发式检测可能重复或误报，默认关闭），以及清除全部数据。
- 📦 **My Sites 与账户**：My Sites 会记住在这台浏览器上登录过的 WordPress 站点，带站点图标列出并一键进入各自后台，可内联重命名或删除，仅本地保存。账户菜单显示头像、显示名与角色（Super Admin/Administrator/Editor 等），提供个人资料与 Gravatar 链接，并可在内联确认后经 nonce 一键退出登录。
- 💻 **技术栈**：弹窗 UI 用 React 与 @wordpress/ui，由 @wordpress/scripts 打包；后台 service worker、内容脚本、lib/*.js 和选项页为纯 JavaScript，无需构建。lib/ 有冒烟测试（cd test && npm install && npm test）；文案位于 _locales/，目前仅英文。项目源自 jakemgold/wp-detective，v0.8 迁至此处成为官方扩展，MIT 许可。

### [订阅 Superhuman AI – 获取顶级 AI 新闻与工具 | Superhuman AI](https://www.superhuman.ai/subscribe?utm_source=wp_ads&utm_medium=Web+Tools+Weekly&utm_content=v2-r1070227-p1371416-c45761&transaction_id=10217452805c7f447ec248387c78dc)

提供的正文只有 Superhuman AI 的订阅推广、隐私政策与使用条款入口，没有可整理的文章正文、产品发布或技术细节，因此无法形成实质性的技术周刊摘要。

- 📝 **正文缺失**：未包含文章标题、版本号、功能机制、限制或示例，无法提炼发布信息与技术要点。
- 📈 **订阅推广**：仅提到面向 200 万+ 读者、每日 3 分钟掌握 AI 工具、教程与新闻，并引导免费订阅以获取 1,000+ prompts、AI courses 和 cheat sheets。

### [GitHub - voidauth/voidauth：为你的自托管宇宙提供单点登录 · GitHub](https://github.com/voidauth/voidauth/)

VoidAuth 是一个面向自托管应用的开源 SSO 认证与用户管理提供方，提供 OIDC、Proxy ForwardAuth、LDAP 等接入方式，并内置 Passkeys、多因素认证、邀请注册和可定制界面；项目通过 Docker Compose 快速部署，旨在为自托管环境提供统一认证入口。

- 🚀 **项目定位**：VoidAuth 是 AGPL-3.0 许可的开源 SSO 认证与用户管理提供方，部署在自托管应用前并提供统一登录入口；仓库现有约 3.0k stars、143 forks、68 issues、5 个 PR 和 1,373 次提交。
- 🧩 **接入能力**：支持 OpenID Connect (OIDC) Provider、Proxy ForwardAuth 和 LDAP Directory Server，可作为自托管应用的身份认证前端。
- 🔑 **账户安全**：提供多因素认证、Passkeys 和 Passkey-Only 账户，支持带邮件验证的安全密码重置；用户可自助注册并接受邀请注册。
- 🎨 **可定制性**：可自定义 Logo、标题、主题色、背景图片和邮件模板，并提供用户与组管理及管理面板。
- 📦 **数据与部署**：支持 Postgres 或 SQLite 数据库并启用静态加密；推荐通过 `compose.yml` 部署 `voidauth/voidauth:latest`，配套 `postgres:18`，需配置 `APP_URL`、`STORAGE_KEY`、`DB_PASSWORD`、`DB_HOST` 等环境变量。
- ⚙️ **首次启动**：首次启动后需用 `docker compose logs voidauth` 查找初始管理员密码重置链接，应修改默认用户名或另建个人用户；管理员在 Invitations 页面创建邀请并发送链接来创建用户。
- 💬 **社区支持**：问题、建议和功能请求通过对应类型的 Issues 提交，帮助与问答使用 Discussions；文档尤其是 OIDC 应用指南鼓励社区贡献并提交 Pull Request。
- ⚠️ **安全限制**：项目尚未经过安全审计，且大量功能依赖第三方包，原文提示使用风险自负；许可证为 AGPL-3.0。

### [GitHub - rootprint/rootprint：开源、自托管的日志与追踪，支持直接在兼容 S3 的对象存储上进行全文搜索。 · GitHub](https://github.com/rootprint/rootprint)

Rootprint 是一个开源、自托管的日志与链路搜索项目，基于 Quickwit 将全文索引直接存放在 S3 兼容对象存储中，让用户无需预先知道服务或标签即可检索每条日志内容，并把日志与 trace、服务健康和团队权限管理整合到同一套三容器栈中。项目采用 Apache-2.0 许可，仍在活跃开发，尚未发布 1.0。

- 🚀 **核心能力**：Rootprint 对每条日志的每个词建立全文索引，用户可直接粘贴错误信息，跨所有服务定位包含该内容的日志行。
- 📦 **存储架构**：索引存放在 S3、GCS、R2、MinIO 或 Azure Blob 桶中，整套栈由 Rootprint、Quickwit 和 Postgres 三个容器组成，一年保留期对应一年对象存储成本。
- 🔍 **检索与导出**：支持保存视图、分享链接，并可导出为 NDJSON、CSV 或文本；搜索不依赖预先知道服务、流或标签。
- 🔗 **日志链路关联**：可从任意日志打开对应 trace，也可查看任一 span 产生的日志，将日志和链路排查放在同一处。
- 🌐 **OpenTelemetry 接入**：支持任意 collector 或 SDK 的 OTLP，也支持 NDJSON、Kafka、Kinesis 和 SQS 数据源。
- 📊 **Trace 与服务视图**：可按服务、操作、耗时和状态搜索 span，查看 volume、错误率和延迟图表，以瀑布图打开 trace，并进入服务查看操作、依赖和错误。
- 🧠 **AI 代理访问**：提供只读 `MCP server`，允许 Claude Code、Cursor 等代理搜索日志和 trace。
- 🏢 **团队与权限**：支持角色、范围化 API key，以及 Google、GitHub 或 OpenID Connect 登录，并提供索引、数据源、字段配置和活动管理。
- ⚙️ **快速启动**：下载 `docker-compose` 后启动并访问 `http://localhost:8282`，创建首个管理员账号，通过 Send data 生成 ingest key，再在 Logs 和 Traces 中查询。
- ⚠️ **项目状态**：Rootprint 仍在活跃开发，尚未达到 1.0，采用 Apache-2.0 许可。

### [GitHub - ocavue/astrobook：极简的 Storybook 替代方案 · GitHub](https://github.com/ocavue/astrobook)

Astrobook 是一个极简的 Storybook 替代品，作为支持 React、Vue、Preact、Svelte、Solid、Lit 和 Astro 的 UI 组件工作台，用统一环境开发、测试和展示组件；它以 Astro 集成形式接入现有项目，并通过兼容 Storybook Component Story Format v3 有限子集的 story 文件组织组件示例。

- 🧩 **多框架支持**：Astrobook 支持 React、Vue、Preact、Svelte、Solid、Lit 和 Astro，为多框架组件提供统一的开发、测试与展示环境。
- 🛠️ **接入与启动**：需安装 `astro`、`@astrojs/react` 和 `astrobook`，在 `astro.config.mjs` 的 `integrations` 中加入 `astrobook()`，配置 `dev/build/preview` 脚本并忽略 `dist/` 与 `.astro/`；运行 `npm run dev` 后默认在 `http://localhost:4321` 查看。
- 📚 **Story 约定**：Astrobook 扫描 `.stories.{ts,tsx,js,jsx,mts,mjs}` 文件，兼容 Storybook CSF v3 的有限子集，支持 `args` 和 `decorators`；每个 story 文件需有默认导出和一个或多个命名导出，示例中 `PrimaryButton` 使用 `args: { variant: 'primary' }`。
- 🎨 **Decorator 限制**：decorator 是包含 `component` 和 `props` 的对象，用于包裹渲染子组件；目标组件必须提供 `slot`。当前 decorator 仅支持样式变更，不能改变组件上下文或客户端行为，且 decorator 由 Astro 渲染为 HTML 发送到客户端。
- 🧭 **单 story 提升**：当模块只导出一个 story 且命名与模块名相同，该 story 会自动提升并替换父组件，避免侧边栏出现 `Button/Button` 这类冗余嵌套，UI 中直接显示为 `Button`。
- ⚙️ **配置选项**：`directory` 指定扫描目录，默认当前工作目录；`subpath` 指定 Astrobook 子路径且相对 Astro `base`，例如 `base: '/docs'` 与 `subpath: '/playground'` 对应 `/docs/playground`；`css` 注入 CSS 文件；`head` 指向仅含 `<head>` 允许元素的 Astro 组件；`title` 设置站点标题。
- 🎯 **首页定制**：`home` 用 Astro 组件替换默认首页；`homeContent` 仅在内置首页生效，可配置 `title`、`subtitle`、`version`、`repo`，字段可设为 `false` 隐藏或省略用默认，`version.label` 默认显示当前 Astrobook 版本如 `v0.12.7`；提供自定义 `home` 或 `home: false` 时 `homeContent` 被忽略。
- 📦 **示例覆盖**：仓库提供多框架混用、自定义 `head`、接入现有 Astro 项目、TailwindCSS、UnoCSS、PandaCSS、自定义首页等示例，并有在线 demo `astrobook.pages.dev`。
- 💡 **高级用法**：可用 `process.env.NODE_ENV === 'development'` 条件启用 Astrobook，避免生产构建包含它；在 iframe 中可通过 `postMessage({ type: 'astrobook:set-theme', theme }, '*')` 切换 `light` 或 `dark` 主题。

### [EnvKit — 适用于 Windows、macOS 和 Linux 的免费本地开发栈](https://envkit.net/)

EnvKit 1.0 正式发布，并在 Windows、macOS 之外新增 Linux 支持，把 nginx/Apache、各版本 PHP、MySQL/MariaDB、PostgreSQL、Redis、MongoDB、Mailpit 和 Node 等本地开发组件收进一个免费应用，为每个项目提供受浏览器信任的 https://name.test 域名；同时加入实时调试窗口、MCP 智能助手控制和迁移导入能力。

- 🚀 **正式发布**：EnvKit 1.0 发布并新增 Linux 支持；提供 Windows 10/11、macOS Apple Silicon（M1 或更新）和 Linux x86_64 版本，免费且无需账号。
- 🧩 **一体化本地栈**：安装包内含 nginx/Apache、PHP-FPM、MySQL/MariaDB、PostgreSQL、Redis、MongoDB、Mailpit、Node、Python、phpMyAdmin 等，数据库自带 phpMyAdmin、pgAdmin、mongo-express 管理入口。
- 🌐 **可信 .test HTTPS**：自动创建 *.test 主机名和本地受信 CA 证书，支持自定义 TLD 与 127.0.0.1 默认站点，https://name.test 离线打开无浏览器警告。
- 🛠️ **配置自动化**：hosts、证书、vhost、PHP 版本和端口由统一配置渲染并保持同步；示例中 envkit apply 会写 hosts、信任 CA、生成 nginx vhost、固定 PHP 8.3、启动 nginx/php-fpm/mysql，并让 https://app.test 返回 200 OK。
- 🐛 **实时调试窗口**：新增 Debug window，实时捕获 dump()/dd()、SQL 与 N+1/慢查询、邮件、视图、事件、任务和出站 HTTP，按站点及 git 分支隔离，覆盖 Laravel 和 Symfony；默认保持响应干净，可开启 passthrough。
- 🧠 **MCP 智能助手**：内置本地 MCP server，Claude Code、Codex、Cursor、Windsurf、VS Code、Zed、Gemini CLI、PhpStorm 等可调用；助手能启动/诊断服务、添加站点、创建数据库、读取邮件。示例中 doctor_site 发现 PHP 停止并启动后，shop.test 从 502 恢复 200。
- ⚙️ **多运行时支持**：每个站点可固定 PHP 版本，Composer、队列 worker、scheduler、Reverb、Xdebug 已接入；Node/Next/Vite 开发服务器随站点启动并响应 https://name.test；Bun、Deno、Go、Python 内置，其他本地端口可走 .test 反向代理。
- 🔄 **迁移与对比**：首次运行可导入 Laragon 项目、PHP 扩展和数据库，Windows/macOS 可链接 Laravel Herd 站点；页面还提供与 Herd、Laragon、AppServ、XAMPP 的功能对比，并标注 Herd 部分数据库、邮件、调试等能力在 $99/yr Pro 付费层。
- 🛡️ **安全与遥测**：macOS 应用经 Apple 签名和公证，Windows 自有程序使用 Certum 代码签名；自 1.0 起不再添加 Windows Defender 排除项。遥测仅首次运行和更新后各一次，用于统计安装量，可用 ENVKIT_NO_TELEMETRY=1 关闭，不上传项目、代码、数据库或凭据。
- 📦 **安装分发**：提供 Windows .exe、macOS .dmg、Linux AppImage/.deb/.rpm，也可用 irm https://envkit.net/install.ps1 | iex 安装，之后自动更新；免费、无账号、无付费层，页面标注当前版本 v1.0.9。

### [联系 Web Tools Weekly](https://webtoolsweekly.com/contact?opt=classifieds)

该页面是 Web Tools Weekly 的广告咨询入口，说明广告咨询表单的用途、可填写的广告方案，以及一般咨询和工具提交的替代联系渠道；内容不涉及产品发布或技术机制更新。

- 💬 **咨询渠道**：一般咨询、工具提交或订阅相关回复可通过 X 私信、Bluesky 聊天或直接回复订阅邮件联系。
- 📝 **表单用途**：广告表单仅用于广告咨询；提交表单不构成预订，可用于询问广告可用性或相关问题。
- 📊 **填写项**：广告咨询需填写姓名、邮箱、拟投放网址和期望广告方案，并可补充备注或说明。
- 📦 **广告方案**：可选方案包括 Top Ad + Top Text Link、Paid Product Review、Middle Image Ad、Text Link Combo、Classified Listing 和 Ad Swap。
- 🔗 **可用性查询**：页面提到可查看 Advertising Plans 页面并发送消息询问当前广告位可用性，也可就方案讨论或预订填写表单。

### [网站与正常运行时间监控服务 - Sentinel](https://sentinel.rootstuff.io/)

Sentinel by Rootstuff 是一个从外部监测网站与基础设施的平台，强调以全球多区域视角判断可用性。它从 15 个区域、六大洲执行检查，覆盖 uptime、SSL、DNS、域名、API、内容、cron、ping、TCP 端口等，并通过跨区域共识确认故障，再配合告警、状态页和事件历史；免费计划支持 10 个监控项，付费计划提供 14 天试用。

- 🌐 **全球监测**：Sentinel 从 15 个区域、六大洲执行检查，且每次检查都会覆盖所有区域；uptime 检查最快每 15 秒一次，用于从全球视角判断服务可用性。
- 🛡️ **跨区故障确认**：告警前会先在多个区域和大陆之间确认故障，避免单一区域异常造成误报，再通过邮件、SMS、Slack、Discord、Telegram、Microsoft Teams 和 webhook 发送通知，并可按监控项控制渠道与严重级别。
- 🧩 **监测类型**：支持 uptime、SSL 证书有效性与到期、7 种 DNS 记录、域名到期、API 自定义请求并校验 JSON 响应、cron/heartbeat、ICMP ping、TCP 端口、关键词与内容变化等监测。
- 🔍 **外部四问模型**：每次访问按四个问题排查：DNS 能否解析、TCP 能否连接、TLS 握手是否可信、TTFB 是否表明应用仍存活；Sentinel 会从每个区域持续询问这些问题，只在答案变化时唤醒用户。
- 🎨 **状态页与事件**：提供品牌化状态页，让客户和团队查看服务可用性；事件管理保留故障、恢复和解决说明的完整时间线，并可发送定时 uptime 报告，适合向客户证明服务价值。
- 🧠 **AI 助手接入**：可通过 MCP 将 Claude、ChatGPT 等客户端接入 Sentinel，用自然语言检查状态并管理监控。
- 💻 **免费检查与试用**：无需账号每天可做 25 次 URL 检查，并声明遵守 robots.txt；免费计划提供 10 个监控项且无需信用卡，付费计划有 14 天试用、可随时取消，单个监控项约 30 秒完成设置且无需安装。
- 📊 **定价档位**：Free 为 $0/月，最多 10 个监控项；Starter 为 $14/月，最多 25 个；Pro 为 $29/月，最多 100 个；Business 为 $79/月，最多 300 个，面向需要更快检查、协作、集成、高级告警和报表的团队。
- 🏢 **目标用户**：主要面向管理一个或多个站点的数字代理机构、自由开发者与设计师，以及需要向客户或用户证明 uptime 的 SaaS 团队。

### [内置分析功能的 JavaScript 数据网格 | Lattice Grid](https://www.latticegrid.dev/?utm_source=webtoolsweekly&utm_medium=newsletter&utm_campaign=lg_launch_2026q3&utm_content=text_ad_w35)

Lattice Grid 将高性能数据网格与仪表盘、Gantt、Kanban、日历、排程和表单整合在同一套实时数据之上，并通过 Data Router 让单一实时数据流驱动多个联动视图；许可为每域名 1,000 美元、开发者不限、含一年支持，localhost 免费。

- 🧩 **统一组件**：网格、仪表盘、Gantt、Kanban、日历、排程和表单共用一份许可和同一份实时数据，并由数据路由引擎连接。
- ⚡ **浏览器内分析**：网格可在浏览器中基于实时行执行派生、分组比较、数字解释和聚类；示例使用 5,000 条生成的云成本数据，过滤后所有结果会在剩余行上重新计算。
- 📊 **统计比较**：勾选两个或更多服务后，网格会选择检验方法，并报告 p 值、差异区间和结论。
- 🔄 **联动派生视图**：派生网格可按服务汇总成本并在过滤后重算；数字解释会按占比排序并跟随过滤；Segment 列为每行给出基于成本和变化的聚类，中心和规模随过滤重新求取。
- 🔗 **Data Router**：订单、发货和事件进入单一实时流，指向一个路由器并按记录类型分区，每个网格和图表只填充自己的切片，无需为每个面板单独连接。
- 🎨 **专属视图**：Gantt 支持依赖、关键路径和资源负载；Kanban 移动卡片会改行；日历按日期列拖拽改期；排程分配人员和机器并标记过度分配；表单、记录编辑器和应用外壳共用数据。
- 🌐 **框架集成**：提供 JavaScript、React、Vue、Svelte、Angular、Web Component、htmx 和 Python 示例，核心包为 `@toclocoinc/lattice-grid`，htmx 页面可从普通服务端渲染表格起步。
- 📦 **许可模式**：一份许可覆盖全部组件，每域名 1,000 美元，开发者不限，含一年支持；localhost 上免费使用，无密钥且无时间限制。
- 🛠️ **非生产与非商业**：staging、preview 或 CI 可免费使用完整网格并带小水印，不阻断功能；个人、教学或开源项目可用非商业密钥去水印，限一个域名、六个月且可续期。
- ✅ **生产发布**：发布产品或内部工具需按域名购买许可，每域名 1,000 美元，去水印、开发者不限并含一年支持。

### [Kliv — 描述你的应用，获得完整产品。](https://kliv.dev/en?utm_source=webtoolsweekly&utm_medium=newsletter)

Kliv 展示了面向非开发者的自然语言建应用能力：用户用一句话描述预约页、客户门户、在线课程、商店或会员站等需求，平台即可生成可运行应用，并支持通过聊天修改、发布到自有域名和收款；官方演示以 67 秒完成瑜伽工作室站点并测试支付，同时把支付、会员、分析、自动测试和企业级权限等能力内置到增长阶段。

- 🚀 **产品定位**：Kliv 面向无编程经验的用户，支持从自然语言描述构建预约页、客户门户、带支付的在线课程、小型商店、会员站和活动票务等应用，并可免费开始。
- 🧭 **三步流程**：用户先描述想法，Kliv 生成可运行应用；用户查看效果后在聊天中提出修改，最后发布到自有域名并接入收款。
- ⚡ **演示速度**：官方演示显示，一段请求即可生成瑜伽工作室站点并完成测试支付，示例耗时为 67 秒，强调从构想到可交互应用的短周期。
- 🧩 **内置能力**：平台内置支付与订阅、会员专区、自有域名、AI agents、分析、自动测试、团队登录（SSO、SCIM）、行级安全和销售税等功能，面向业务增长阶段按需使用。

### [Hardy Report：头条新闻，全天更新](https://hardyreport.com/?utm_source=webtoolsweekly&utm_medium=newsletter&utm_campaign=g053)

本期综合要闻涵盖以色列政府更迭、俄乌与中东冲突、美国财政与市场波动，以及多起影响重大的网络安全事件；AI相关攻击、国家级黑客活动、零日漏洞和量子计算商业化成为技术焦点，同时苹果的支付锁定方案与Anthropic CEO获评年度人物引发关注。

- 🏢 **以色列新政府**：以色列议会批准新政府，Eisenkot取代Netanyahu出任总理；Trump称Eisenkot会“非常出色”。
- ⚠️ **俄乌战事**：Putin称攻占乌克兰东部“不可避免”，乌克兰无人机袭击俄罗斯Taganrog市造成14人死亡。
- 🏢 **欧盟人事**：Von der Leyen表示不会寻求第三个欧盟委员会主席任期。
- 🏢 **韩国司法**：韩国国会因戒严相关案件弹劾首席大法官。
- 🎯 **伊朗战争权力**：美国众议院以213-208通过第四项伊朗战争权力决议，要求Trump结束伊朗战争；美军高级指挥官曾敦促对战争后果进行“更严谨的规划”。
- ⚠️ **科威特袭击审查**：参议员就伊朗袭击科威特致6名美军士兵死亡事件的审查质询陆军将军。
- 🧪 **核实验室爆炸**：俄罗斯一处核武器实验室发生爆炸，造成参与实验性军事项目的科学家死亡。
- 🌐 **美中贸易**：Trump表示美国将延长与中国的贸易休战。
- 🛡️ **失业系统遭袭**：官员称疑似AI攻击击中至少17个州的失业救济系统。
- 🛡️ **联邦网络入侵**：NBC消息称外国对手入侵Cyber Command；有议员称FBI被黑泄露10万多人数据，包括特工和法官；Raskin指控Patel掩盖。
- 🛠️ **空军软件限制**：美国空军在发现中国代码后限制某软件平台使用。
- 🐛 **微软零日补丁**：Microsoft为遭攻击利用的Web服务器零日漏洞紧急发布补丁。
- 🧠 **AI黑客活动**：CrowdStrike称中国国家关联黑客使用AI工具攻击290个组织。
- 📦 **雀巢数据泄露**：Nestlé确认黑客访问了员工、消费者和合作伙伴数据。
- 📊 **市场震荡**：美联储加息、通胀顽固和Nvidia下挫后，道指收跌近1,600点；11月通胀维持在3.7%，汽油价格下降缓和月度物价；Nvidia股价跌破Huang意外回归前水平。
- 🧠 **年度人物**：Time将Anthropic CEO Dario Amodei评为年度人物。
- 🔮 **量子营收预期**：IBM预计十年内年度量子计算营收达到300亿美元。
- 📱 **苹果支付锁定**：Apple的融资方案将在用户逾期未付款时锁定iPhone应用，首先在南非推出。
- 🎨 **音乐人去世**：《American Pie》创作歌手Don McLean去世，享年81岁。

### [如何在合并前测试 OpenCode 补丁](https://ofox.ai/blog/deepseek-glm-minimax-opencode-patch-cost/?utm_source=web_tools_weekly&utm_medium=newsletter&utm_campaign=opencode_patch_cost)

文章围绕合并 OpenCode 生成的补丁前如何可靠验收，给出 payment-ledger 修复夹具和 reviewer 脚本，强调除公共测试外必须单独检查输入是否被修改，并记录通过补丁对应的模型、token 与 Ofox 实际扣费；随后用 2026 年 12 月 1 日和 8 日的受控回放比较 DeepSeek V4.1 Flash 1017 与 GLM-5.3-Flash 在失败补丁后的重试或切换成本，提醒把验收、计费与重试决策分开处理。

- 🧪 **双重验收**：在公共测试之外运行 reviewer，要求 6/6 公共测试通过、585/585 总额正确且 585/585 输入保持不变；文中故障补丁虽通过全部 6 个公共测试并返回 585 个正确总额，却只在 1 个案例保留输入，输入变异检查才能发现该缺陷。
- 🧩 **夹具规则**：修复任务要求对每个 transaction ID 只统计第一条 settled 行并以整数美分返回；pending 行不能占用 ID，两个不同 ID 可有相同金额，函数必须保持原列表及其行不变；示例 pending A=500、settled A=500、重复 settled A=700、settled B=500 的总计为 1,000，且只应修改 `ledger.py`。
- ⚙️ **运行命令**：从套件根目录运行 `cd starter && python3 -m unittest -v`，再运行 `python3 reviewer/verify_patch.py starter/ledger.py`；reviewer 文件夹不要发送给 agent，使用一次性 checkout，并在运行生成代码前人工检查。
- 💡 **回归测试**：若总额通过但输入失败，检查补丁是否删除元素、原地排序或改写行；在自己的仓库应加入显式回归测试，在调用后把输入与副本比较，并验证用相同输入再次调用得到相同结果。
- 📊 **受控回放**：2026-12-01 在 OpenCode 2.2.5 中通过 Ofox 复跑同一 ledger 任务，选定 `deepseek/deepseek-v4.1-flash-1017`；客户端含启动耗时 42.53 秒，离线回放中未改 starter 仅过 4/6 公共测试、417/585 总额且 585/585 输入未变，编辑应用替换文件后达到 6/6、585/585 总额和 585/585 输入不变；该响应计 2,147 个未缓存输入、98 个输出加 336 个推理共 434 个计费 completion token，实际 Ofox 扣费 US$0.00116490，记录为 1 次完成响应且本客户端运行未观察到重试。
- 🔄 **失败后切换**：2026-12-08 对失败文件做无 OpenCode 会话历史的受控 API 回放，使用相同公共测试和修复说明、Ofox 非流式 `POST /v1/chat/completions`、3,000 token 输出上限且无工具；GLM-5.3-Flash 第一次 426/3000 token 以 `length` 结束无补丁可测，扣费 US$0.00156390；DeepSeek V4.1 Flash 1017 在 3000 上限下 463/433 token 一次通过 6/6 公共测试和 585/585 两项独立检查，扣费 US$0.00065850；GLM 改用 8,192 上限重试后 426/4182 token 通过同样检查，扣费 US$0.00215490；两次 GLM 合计 US$0.00371880，切换方案一次调用成本更低。
- 🔍 **计费核对**：核对时先记录模型与时间，测试后用共享 request ID 匹配 Activity，否则联合使用时间窗、模型和 token 拆分；本例 Activity 将输出与推理合并为 completion 计数，故 98+336 对应 434；若多个条目都吻合应保持未决，完整任务成本需加入同一任务的早期已结算调用并扣除已入账退款，超时则先查日志和 Activity 再重发，若发生委派则逐个核对子会话。
- ⚠️ **限制与边界**：匹配扣费只属于提供通过替换文件的那一次响应，早期排障调用和编辑时间不计入；零重试仅适用于该成功客户端运行，上游隐藏尝试未验证；请求、响应 `model` 字段与 Ofox Activity 的模型一致，但上游执行 ID 和内部修订未验证；GLM 以 `length` 结束时 3,000 个输出 token 全是推理 token 仍计费；结论覆盖固定设置下的一个合成任务，若触及输出上限应先查用量和账单再提额或切换，并在每次尝试前保存干净起点。

### [AeroLaunch：高级与免费 Astro 主题 + 可视化构建器](https://aerolaunch.app/)

AeroLaunch 上线并售卖 43 个生产级 Astro 7 模板集合，统一采用 Tailwind v4，提供单主题 39 美元起与 159 美元终身全库授权，含未来主题、终身更新和可视化构建器；同步推出可视化编辑器 Beta、React 管理后台模板 Forma，并提供定制交付与 WordPress 迁移服务。

- 🚀 **模板发布**：发布 43 个生产级 `Astro 7` + `Tailwind v4` 模板，每套含完整源码、真实页面、板块和内容结构，支持终身更新与一次性买断；多数另售纯 HTML 版本，其中 7 套另提供 `Next.js 16` + `React 19` + TypeScript 版本。
- 🎯 **定价与授权**：单主题 $39 起；$159 终身全库（页面原价显示 $2019），含 43 个现有主题、未来新主题、全部更新及视觉构建器；3 个免费主题为 Aurora、Spark、Shield；无订阅、无按站点许可，可用于个人和客户项目，但不可转售或再分发主题源码。
- 🧩 **技术栈与运行**：购买后运行 `npm install` 和 `npm run dev` 即可启动，可部署到 Cloudflare Pages、Vercel、Netlify 或任意静态托管；代码为可编辑的 Astro 组件，无专有运行时和锁定。
- 🎨 **可视化编辑**：可视化构建器 Beta 已上线，可在真实站点上点选板块、像 CMS 一样编辑内容、显示/隐藏和重排板块，并导出可运行的 Astro 项目；当前 13 个主题可编辑，其余将在未来几周陆续支持；单独解锁 $39，含在 $159 全库中。
- 💻 **管理后台模板**：Forma 是 React + TypeScript + Vite + Tailwind CSS 的多用途管理后台模板，含 41 个页面和状态示例，覆盖分析、CRM、发票、定价与账单、支持、认证和项目管理，带明暗主题；$69 一次性购买前端源码和演示数据，需自行接入服务。
- 🛠️ **定制交付**：定制交付服务 $299 启动价（含主题授权），5 个工作日内交付，应用内容、品牌色、字体和 Logo，接通联系表单和基础页内 SEO，做性能优化、提供在线预览和 2 轮修改，交付可部署包；不含新板块、自定义功能和 Logo 设计，本月剩 3 个名额。
- 🔄 **WordPress 迁移**：WordPress 迁移按 1:1 在 Astro 重建，保留设计、URL 和 Google 排名，含托管，7-21 天完成，固定档从 $899 起，先提供免费站点审计。
- ✅ **更新与售后**：所有购买含终身更新，覆盖 bug 修复、新板块、设计刷新和框架升级，可从 Lemon Squeezy 的 My Orders、Gumroad 库或原始收据邮件重新下载；数字下载在下载源码后不支持退款，但真实缺陷会快速修复。

### [DocPilot：直接从代码库生成自动化、交互式 API 文档](https://www.docpilot.dev/)

DocPilot 以 Early Access 形式推出面向开发团队的 API 文档工具，核心是通过连接 GitHub 仓库或导入 Swagger/OpenAPI 文件，让交互式 API 文档随代码库自动更新，减少手工维护，并集成 API 控制台、Mock Server 和 SDK 生成能力。

- 🚀 **早期访问**：DocPilot 目前处于 Early Access，可免费开始使用且无需信用卡，并提供 Demo，面向希望率先体验新 API 文档流程的开发者。
- 🔄 **自动同步**：连接 GitHub 仓库后，文档会随代码库自动更新，针对传统文档随 API 演进而过期、手动更新导致不一致的问题，宣称无需手工维护。
- ⚡ **快速接入**：上传 Swagger/OpenAPI 文件或连接 GitHub 仓库即可在数秒内生成美观、交互式文档，无需配置，降低传统工具数天的搭建和维护成本。
- 💻 **API 控制台**：提供带请求构建器、认证管理和实时响应可视化的交互式 API 控制台，开发者可直接在文档中测试端点。
- 🛠️ **Mock Server**：可即时生成 Mock Server，让前端基于接近真实的 API 响应进行测试，无需后端环境搭建。
- 📦 **SDK 生成**：支持按所需语言生成客户端 SDK，并为每个端点提供可直接使用的代码片段，减少额外 SDK 生成配置与维护。
- 🎯 **解决痛点**：针对传统 API 文档搭建耗时、内容过时、静态文档交互性差、与现有工具集成困难以及 SDK 生成麻烦等问题，强调现代开发者体验。

### [Kevin Geary 在 X 上：“我现在整个信息流的样子。” / X](https://x.com/thekevingeary/status/2123048853158949153)

提供的正文仅显示 Kevin Geary 在 X 上的一条帖子标题“My entire feed right now.”及会话入口，未包含帖子具体内容或任何可核验的技术更新，因此无法整理出实质性的技术周刊摘要。

- 📝 **信息不足**：原文仅包含 X 帖子标题和 Conversation 入口，没有提供帖子正文、技术主题、版本号或功能机制。

### [Louis Lazaris (@LouisLazaris) / X](https://x.com/LouisLazaris)

提供的正文只是 Louis Lazaris 的社交账号主页信息，包含个人简介、两个技术通讯的链接、关注与粉丝数据，以及 Posts、Replies、Reposts、Media 等导航项；其中没有具体技术文章、产品发布、版本更新或功能机制可供摘要。

- 🏢 **账号身份**：页面主体为 Louis Lazaris 的个人资料，自我描述为“Chairman of the Bored”，并标注为 Entrepreneur。
- 🔗 **业务背景**：简介列出其为两家技术通讯 webtoolsweekly.com 和 techproductivity.co 的创始人，并提供 bio.link/louislazaris 与 impressivewebs.com 链接。
- 📈 **社交数据**：页面显示账号于 2009 年 5 月加入，关注 719 人、粉丝 5,507 人。
- ⚠️ **正文缺失**：可见内容只有 Posts、Replies、Reposts、Media 标签和“Louis Lazaris’s posts”标题，没有实际帖子正文或技术周刊所需的事件、版本和机制信息。

### [Bluesky 上的 @louislazaris.com](https://bsky.app/profile/louislazaris.com)

该页面是 Louis Lazaris 的 Bluesky 个人资料，介绍其前端开发者与新闻简报策划者身份，并列出自有站点、简报项目和 YouTube 频道等入口。

- 🏢 **个人身份**：Louis Lazaris，前端开发者兼新闻简报策划者，个人站点为 louislazaris.com。
- 🌐 **项目入口**：列出 Web Tools Weekly、Tech Productivity、VS Code Email 三个项目或简报站点，以及个人网站和 YouTube 吉他频道 @tunejotter。
- 📱 **平台信息**：页面为 Bluesky 个人资料，含 DID did:plc:6if43vohxmohxuooa7bkkw5q；提示需启用 JavaScript 才能使用 Bluesky，并提供 bsky.social 与 atproto.com 了解入口。

### [向 Web Tools Weekly 提交工具](https://webtoolsweekly.com/submit)

这是一则面向前端与 Web 开发者的工具征集说明，邀请通过 X 或 Bluesky 提交可能对开发者有用的工具，并明确了可提交类别、提交时间以及不接受的文章教程等限制。

- 🛠️ **征集范围**：可提交库、框架、插件、脚本、Web 应用、桌面应用、移动应用、API/服务、编辑器/IDE，以及其他对 Web 开发者、程序员或设计师有用的工具。
- 🗓️ **提交方式**：每周一和周二开放 X 与 Bluesky 的私信和聊天提交，X 上联系 @LouisLazaris，Bluesky 上联系 @LouisLazaris.com。
- ⚠️ **排除内容**：不接受文章或教程；生产力相关工具已转移到 Tech Productivity 通讯，也可通过相同联系方式提交。

### [Uncracked City · 在真实城市中展开的侦探游戏](https://uncracked.city/)

《Uncracked City》把每日新案件与每周未破冷案放在真实城市中，玩家通过搜索地点、用六种语言输入或语音询问嫌疑人、比对线索与口供并提交报告来破案；游戏以免下载的浏览器版本和 App Store、Google Play 移动端提供，主打低门槛进入和多数案件尚无人破解的挑战感。

- 🎯 **每日案件**：每天开放一个新档案，流程包括搜索地点、询问嫌疑人、识破谎言并撰写报告；每周另有一个尚无人破解的冷案。
- 🌐 **多语言问询**：玩家可用游戏支持的六种语言输入或语音提出自己的问题，每名嫌疑人以各自口吻回答，其中部分会说谎。
- 🧩 **谎言核验**：把线索与嫌疑人的陈述对照，谎言被戳破后提交报告，报告最多尝试三次，不能多一次。
- 🧭 **训练与城市**：巴黎、里约热内卢、马拉喀什、东京、悉尼提供五个训练关卡且逐级加难，之后是更难的正式案件；案件会显示已破解人数，多数仍为无人破解，破案后城市会盖章进护照。
- 📱 **平台入口**：可在浏览器免费游玩，无需下载，支持手机或电脑；同时提供 App Store 和 Google Play 下载，并有带声音的 YouTube 预告。
- 🔍 **示例悬案**：万圣节案件 `The Thirteenth Step` 设在 2025 年塞勒姆，Meg Ashcombe 在楼梯脚下身亡，一只拖鞋在第十三阶，前门从里面闩上，有四名嫌疑人且其中一人说谎，目前无人破解。
- 🔑 **账号与数据**：游戏无需账号；重置时在游戏中点击头像，依次选择 `My data`、`Start over`、`Erase everything`，进度会被清除，所有装有该游戏的设备都从第 1 关重新开始；彻底删除玩家需按 `My data` 显示的编号联系官方。
- 💬 **反馈渠道**：在游戏中点击嫌疑人回复下方的 `Flag` 可把该回复直接发给官方，也可通过 hello@uncracked.city 报告问题、缺陷或异常回复。

### [Web Tools Weekly | 面向 Web 开发者的每周通讯](https://webtoolsweekly.com/)

该页面是 Web Tools Weekly 的订阅与推介页，并非一篇技术文章；它告知用户这是一份每周发送的前端开发工具与库通讯，当前有 15,968 名订阅者，并列出订阅条款、隐私说明及多位读者的正面评价。

- 📈 **订阅规模**：页面显示已有 15,968 名订阅者，定位为面向前端开发者的每周通讯。
- 🗓️ **发送频率**：每周发送一封邮件，并标注 No spam，订阅需同意条款及隐私政策。
- 🛠️ **内容定位**：读者评价提到可了解新的 Web 工具与库，并附有每期 JS 技巧，主要服务前端开发者。
- 🛡️ **数据与合规**：页面说明数据收集与使用遵循隐私政策，订阅数据由 EmailOctopus 存储和追踪，表单受 reCAPTCHA 保护并适用 Google 隐私政策与服务条款。
- 💬 **读者反馈**：多位读者称其是值得推荐、长期订阅的 webdev/newsletter 资源，能持续发现常用新工具。
