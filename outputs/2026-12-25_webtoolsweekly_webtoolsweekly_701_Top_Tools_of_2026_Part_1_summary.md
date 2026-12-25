# [Web Tools Weekly Issue #701 (Top Tools of 2026 (Part 1))](https://webtoolsweekly.com/archives/issue-701/)

### [获取失败](https://aremysitesup.com/website-health-check?utm_source=webtoolsweekly&utm_medium=newsletter&utm_campaign=holiday_health_check_2026&utm_content=dec24_sponsorship)

无法总结：获取内容失败，状态码 406。

### [GitHub - audiojs/audio：高级音频操作：加载、播放、分析、编辑、处理。140+ 个插件。· GitHub](https://github.com/audiojs/audio)

audiojs/audio 项目是一个面向浏览器、Node、Deno 和 Bun 的高层音频处理库，以统一 JavaScript API 覆盖音频加载、播放、分析、编辑与处理，并提供 140+ 可插拔插件。其核心机制包括 WASM 编解码、非破坏性编辑、流式渲染和大文件分页存储，同时配套 CLI、交付规范检查、批处理、视频剪辑列表输出以及 MCP/Agent 接入，目标是在不依赖 ffmpeg 的情况下完成跨平台音频后期与自动化。

- 🧩 **非破坏性编辑**：编辑操作追加到 edit list，源分页不被改动，`read()`、`save()` 和 `for await` 时重放；支持无限撤销、`clone()` 共享分页、`run()` 重放及 `JSON.stringify` 序列化恢复（`schemaVersion: 3`）。
- 📦 **格式与体积**：编解码与处理由 JS/WASM 完成，不依赖 ffmpeg，codec 首次使用时懒加载。解码覆盖 WAV、MP3、FLAC、OGG Vorbis、Opus、AAC、AIFF、CAF、WebM、AMR、WMA、QOA，编码覆盖 WAV、MP3、FLAC、Opus、OGG、AIFF。页面版全库 159.5KB gzipped；Node 安装 16.6MB、328 个包（2.15.1 测量），`--omit=optional` 为 12.1MB、116 个包。
- ⚡ **流式与分页**：分页存储避免 2GB 内存上限；浏览器启用 `storage: 'persistent'` 或 `'auto'` 时，超过预算的冷分页换出到 OPFS，预算自动取 storage quota/4 并限制在 64MB–512MB，也可用 `budget` 覆盖；README 称 2.4GB 渲染无需整体驻留内存。
- 🎨 **编辑与处理**：编辑 API 覆盖 `trim`、`shrink`、`crop`、`remove`、`insert`、`crossfade`、`pad`、`repeat`、`reverse`、`speed`、`stretch`、`pitch`、`warp`、`intonation`、`formant` 等，并支持 `{at, duration, channel}` 范围与时间曲线；处理侧包含滤波、EQ、压缩、限幅、混响卷积、降噪、去咔嗒、去混响、人声分离和参考母带匹配。
- 📊 **分析与质检**：`stat()` 覆盖响度（integrated/momentary/short-term/dialog）、true peak、频谱/MFCC、BPM、节拍、onset、音高、和弦、调性、DNSMOS 等；`check()` 可按 ACX、Apple Podcasts、Spotify、EBU R 128、Netflix、ATSC 或自定义阈值逐条判定，`compare()` 对比编辑前后并报告超出分辨率的指标变化。
- 🧪 **插件与神经能力**：插件体系包含 140+ 注册表插件，按首次调用加载；可选 `@audio/neural-*` 提供 DeepFilterNet3、RNNoise、去混响、Vocos 与分离模型，`@audio/host` 可加载 VST3/CLAP/Audio Unit/LV2，WAM 2.0 亦支持；神经模型多为首次使用下载，部分权重需本地导出或自行托管。
- 💻 **跨平台播放与录音**：同一 API 运行于浏览器、Node、Deno、Bun；播放最多提前 2 秒渲染到 AudioWorklet，播放中编辑约 50ms 后生效，录音监听约 50ms 延迟；`audio/polyfill` 在 Node/Bun/Deno 模拟 `HTMLAudioElement`。Node 播放与录音依赖预编译原生插件，其他环境播放回退到 `ffplay`、SoX 或 `aplay`。
- 🛠️ **CLI 自动化**：CLI 采用 `audio [source] [transforms...] [sink]` 管道，支持 stdin/stdout、glob 批处理、cue 分轨、`check` 失败退出码 1、`plan` 输出可重放的 JSON 编辑计划、交互播放与 shell 补全，可用于 CI 交付检查。
- 🔗 **MCP 与 Agent 接入**：提供 `npx audio --mcp` 的 MCP 服务、`npx skills add audiojs/audio` 技能包和 `--bridge` 本地桥（默认 `http://127.0.0.1:7777`），让 Claude Code、Codex、Cursor 等 Agent 测量、查看、编辑并播放当前音频，也可接入兼容 ACP 的自定义 Agent。
- ⚠️ **边界与依赖**：API 拒绝无法表示的渲染值，如未定义语义的 ±Infinity/NaN、超过 2^53−1 的采样长度；`repeat` 的计划超过 2^24 段会被拒绝。部分能力依赖可选包和模型下载，`restore` 包尚未发布到 npm 且其权重未托管。

### [GitHub - BlueprintLabIO/markdown-ui：在纯 Markdown 中渲染交互式小组件的开放标准。· GitHub](https://github.com/BlueprintLabIO/markdown-ui)

BlueprintLabIO 开源了 markdown-ui，一个用于在普通 Markdown 中渲染交互式组件的开放标准。它通过 markdown-ui-widget 代码块和简洁 DSL 描述按钮、表单、图表、测验等组件，并配合解析器与 React、Svelte、Vue 渲染器将静态文档变成可交互界面；由于内容在不支持渲染时仍可读，项目强调跨框架、零锁定和适合 AI 生成。

- 📦 **开源标准**：项目采用 MIT 许可证，定位为纯规范，可与任意 Markdown 解析器和 UI 框架配合，当前仓库约 555 星、18 个 fork。
- 🧩 **DSL 与工作流**：在语言为 markdown-ui-widget 的围栏代码块中编写 DSL，经 @markdown-ui/mdui-lang 解析为 JSON，或使用 @markdown-ui/marked-ext 集成 Marked.js，再由框架组件渲染并监听交互事件。
- 🚀 **快速接入**：示例通过 npm install @markdown-ui/react @markdown-ui/marked-ext 安装，在 Marked 中注册 markedUiExtension 后解析 Markdown，并将 HTML 交给 MarkdownUI 组件渲染。
- 🎨 **组件覆盖**：支持 text-input、button-group、select、select-multi、slider、form、chart-line、chart-bar、chart-pie、chart-scatter、multiple-choice-question、short-answer-question 和 quiz 等组件，覆盖输入、选择、复杂表单、图表与测验。
- 🧪 **测验能力**：quiz 可配置 showScore、showProgress 和 passingScore，并混合 mcq 与 short-answer 题目；每道题可设置分值、正确答案或可接受答案列表及反馈，适合交互式评估。
- ⚙️ **语法约束**：每个代码块只能放一个组件，含空格的文本需加引号，表单字段必须缩进两个空格，图表数据使用带表头的 CSV 格式，且只能使用规范列出的组件类型。
- 🧠 **AI 友好**：README 提供可复制的 LLM 系统提示词和完整 DSL 参考，强调 LLM 可在 Markdown 中生成交互流程并收集反馈，同时人类手写和机器生成都保持可读。
- 🌐 **跨框架渲染**：解析层提供 @markdown-ui/mdui-lang 与 @markdown-ui/marked-ext，渲染层提供 @markdown-ui/react、@markdown-ui/svelte、@markdown-ui/vue，三者 API 一致并支持完整图表能力。
- 🛠️ **扩展方式**：新组件需先在 issue 中说明用例，解析器或渲染器移植欢迎提交 PR，规范变更需先在 issue 讨论；项目还提供在线演示、技术规范和 npm 包资源。

### [GitHub - fecarrico/A11Y.md：一个面向开发者和AI、默认构建无障碍软件的上下文系统，具有符合WCAG的可执行规则。· GitHub](https://github.com/fecarrico/A11Y.md)

A11Y.md 是 Felipe A. Carriço 发起的开源无障碍上下文与验证协议，目标是把 WCAG 2.2 AA、ADA 与 POUR 等要求转化为可移植、可执行的治理层，接入 Cursor、Claude、Copilot 等编码代理，使 AI 从生成首行 UI 代码起就遵守无障碍约束并可追溯审计。

- 🎯 **项目定位**：A11Y.md 被定义为无障碍验证协议和持久上下文架构，而非普通指南；它采用平台无关的规范核心，覆盖 POUR、合规配置、严重级别与治理，并配套 Web 参考及 iOS、Android、React Native、Flutter 的原生翻译层，通过 Markdown 规则迫使编码代理严格遵循 WCAG 2.2 AA 和 ADA。
- 🧠 **AI 行为契约**：19 条确定性约束要求代理充当语义翻译者并具备框架与平台意识，复用既有组件和决策记忆，记录例外与发布证据，由另一代理独立验证，对图片、视频和音频保留开发者确认环节，处理 WCAG 2.2 新增的认知负荷与冲突无障碍需求，并阻止可点击 div、背景视频上悬浮文字、以无障碍覆盖层充当修复等反模式。
- 🛡️ **分级合规配置**：提供 Shield（AAA）、Standard（AA）与 Launchpad（A）三种配置，分别区分 WCAG 成功准则的硬性要求与超出标准的 A11Y.md 规则；Launchpad 允许初创团队为快速 MVP 放宽视觉约束，但仍不得牺牲关键语义结构。
- 📚 **按需上下文加载**：内置 31 份基于 WAI-ARIA APG 的可操作参考指南，AI 根据任务按需加载所需指南，以节省 token 并保持聚焦；规范核心位于 `docs/en/A11Y.md` 与 `docs/pt-BR/A11Y.md`，`llms.txt` 作为索引。
- ⚡ **快速集成**：在 `.cursorrules`、`CLAUDE.md`、`AGENTS.md` 或 `copilot-instructions.md` 中添加一条规则，指向 `https://raw.githubusercontent.com/fecarrico/A11Y.md/main/docs/en/A11Y.md` 即可，无需复制文件；也可复制入口文件、`references` 和 `templates` 做离线或固定版本，未指定配置时 AI 会主动询问采用 Shield、Standard 或 Launchpad。
- 📝 **证据与交付**：首次交付后，应依据 `REPORT.md` 与 `EXCEPTIONS.md` 填写 `templates/ACCESSIBILITY.md` 并提交到仓库根目录，GitHub 会将其显示为 README 旁的 Accessibility 标签；该文件只声明已验证结果，项目自身标注为 CONDITIONAL。
- 🛠️ **可移植性与工具**：A11Y.md 保持为可移植 Markdown，不依赖运行时、安装或构建步骤；`tools/` 中的脚本仅面向需要 CI 门禁的团队，运行脚本不是采用该标准的前提。
- 🔍 **实际效果**：文中给出的前后对比包括：无上下文时 AI 生成可点击 div、模态框无法用 ESC 关闭或错误提示不被读屏器播报；启用上下文后强制使用原生 button、SPA 路由切换后自动管理焦点，并通过 `aria-live` 精确播报动态数据。
- 🎨 **设计版 DA11Y.md**：DA11Y.md 是设计版，Figma 代理可通过链接读取并在绘制界面时遵循相同规则和数值，从组件库既有决策出发、基于 token 计算对比度并在界面上标注问题，设计报告再交给使用 A11Y.md 的开发者落实。
- 🏢 **开源与生态**：项目采用 MIT 许可，鼓励社区改进参考指南与 AI 行为契约；文中称其于 2026 年 7 月入选 Anthropic 的 Claude for Open Source 计划，并引用预注册、对照、开放数据的效能基准研究，其中包含未达显著性的诚实零结果。

### [Toon Text generator - Stuff \& Nonsense Ltd.](https://stuffandnonsense.co.uk/toon-text/tool.html)

设计工作室 Stuff & Nonsense 推出文本样式预览工具 Scooter Looter，可在网页中实时调整文字颜色、描边、绘制顺序、阴影、字体与字距，并一键导出针对 `#text-preview` 选择器的 CSS。同时，工作室创始人发布新书《Standout Designs for the Web》。

- 🛠️ **工具核心**：Scooter Looter 提供文本预览与样式编辑面板，可先在预览区输入自己的文字，再调整各项视觉参数，适合用于制作描边字和海报式标题效果。
- 🎨 **样式参数**：支持设置文字颜色（含透明）、添加描边并调整描边颜色和描边宽度、选择绘制顺序（描边在填充上方或填充在描边上方）、添加阴影、选择字体家族以及调整字间距。
- 🎯 **字体选项**：内置多款字体，包括 Bear Days、Billie Eilish、Cafe Matcha、Catfiles、Goblin One、Lemon Days、Made Mountain、Popping Cute、Silvano Western 与 Yay Holiday。
- ⚙️ **CSS 导出**：点击 Export CSS 会生成并支持复制针对 `#text-preview` 的代码，包含 `color`、`-webkit-text-stroke-width`、`-webkit-text-stroke-color`、`paint-order: fill stroke` 和 `text-shadow: none` 等声明。
- 📚 **新书发布**：作者的新书《Standout Designs for the Web》现已发售，是本次页面中同步宣传的发布信息。

### [GitHub - MCP-UI-Org/mcp-ui：在 MCP 之上构建 UI。使用该协议和 SDK 打造下一代 UI 体验！· GitHub](https://github.com/MCP-UI-Org/mcp-ui)

mcp-ui 是面向 MCP 的交互式 UI SDK，最早探索 UI over MCP，其模式直接影响了后来标准化的 MCP Apps 规范。`@mcp-ui/*` 包已实现 MCP Apps 标准并可用于生产，提供 TypeScript、Ruby 和 Python 服务端资源创建能力及客户端渲染组件；工具通过 `_meta.ui.resourceUri` 关联 UI，宿主拉取资源后在沙箱 iframe 中渲染，并可通过适配器兼容 ChatGPT 等 Apps SDK 环境。

- 🧭 **项目定位**：mcp-ui 最早探索 UI over MCP，相关模式影响了 MCP Apps 规范；`@mcp-ui/*` 包实现该标准，`@mcp-ui/client` 被推荐用于 MCP Apps Host。
- 📦 **SDK组成**：TypeScript 提供 `@mcp-ui/server` 的 `createUIResource` 与 `@mcp-ui/client` 的 `AppRenderer`/`UIResourceRenderer`；另有 Ruby `mcp_ui_server` 和 Python `mcp-ui-server` 用于创建 UI 资源。
- 🧩 **核心机制**：工具通过 `_meta.ui.resourceUri` 关联 UI，配合 `registerAppTool` 和 `registerAppResource` 注册；宿主识别后经 `resources/read` 获取资源，并用 `AppRenderer` 渲染。
- 🔗 **资源格式**：`UIResource` 使用 `type: 'resource'`，URI 采用 `ui://` 方案，MIME 类型为 `text/html;profile=mcp-app`，内容可为 `text` 明文或 `blob` Base64。
- 🎨 **渲染组件**：`AppRenderer` 支持 `client` 自动拉取资源、`toolName`、`sandbox`、`toolInput`/`toolResult` 及 `onOpenLink`/`onMessage`；旧宿主可用 `UIResourceRenderer` 接收 `resource` 与 `onUIAction`，也提供 `<ui-resource-renderer>` Web Component。
- 💬 **交互方式**：UI 片段通过事件与宿主通信，客户端以 `onUIAction` 处理 tool、prompt、link、notify 和 intent 等动作；HTML 资源由内部 `<HTMLResourceRenderer />` 在 `<iframe>` 中渲染。
- 🔄 **平台适配**：Apps SDK Adapter 面向 ChatGPT 等环境，拦截并转换 MCP-UI `postMessage` 为 `window.openai` 等宿主 API，处理工具、提示词和状态的双向通信，现有 MCP-UI 代码无需修改。
- 🌐 **宿主支持**：MCP Apps 宿主包括 Claude、VSCode、Postman、Goose、MCPJam、LibreChat、mcp-use 和 Smithery；旧 MCP-UI 宿主期望 UI 资源直接嵌入工具响应，ChatGPT 需通过 Apps SDK 适配器接入。
- 🛡️ **安全边界**：所有内容类型中的远程代码都在沙箱 iframe 内执行，项目和用户安全是核心关注点。
- 🔮 **路线图**：计划增加在线 playground、扩展 UI Action API、支持 Web Components 与 Remote-DOM、组件库和更多语言 SDK（Ruby、Python 已可用）、更多前端框架、UI SDK、声明式内容类型，并探索生成式 UI。

### [Gradient Studio — 免费程序化CSS渐变生成器 | Amit Gajare](https://gradientsaas.blogspot.com/)

本期介绍 Gradient Studio：一款由 Amit Gajare 制作的免费程序化 CSS 渐变生成器，面向需要编辑风格背景的设计与前端场景。它通过程序化方式生成渐变并加入光效处理，支持导出 CSS、Tailwind 或 SCSS，方便将高质量背景融入现有工作流。

- 🎨 **免费渐变生成器**：Gradient Studio 是 Amit Gajare 发布的免费工具，用于程序化生成具有编辑设计质感的 CSS 渐变背景。
- 🧩 **光效处理**：工具在渐变基础上提供 light treatments 光照处理，用于制作更精致的背景效果。
- 📦 **多格式导出**：生成结果可导出为 CSS、Tailwind 或 SCSS，覆盖原生样式与常见前端工程配置。

### [修订](https://revise.js.org/)

文章通过一组可运行示例展示 `@b9g/crankeditable` 如何基于 `@b9g/crank` 与 `contenteditable` 构建可编辑文本界面：以 `Editable` 和 `EditableState` 管理状态，在 `onstatechange` 后刷新视图，并通过行级 key、`data-content`、`data-contentbefore` 及键盘事件支持撤销重做、语法高亮、表情替换、引用块和待办列表等编辑能力。其意义在于给出一套最小化但可扩展的富文本编辑实现模式，说明复杂编辑行为可以保留在纯文本值上并用渲染层映射到 DOM。

- 🧩 **核心组件**：`@b9g/crankeditable` 提供 `Editable` 与 `EditableState`，示例把 `Editable` 的 `state` 绑定到 `EditableState`，并在 `onstatechange` 中调用 `this.refresh()`；最终由 `@b9g/crank` 的 `renderer.render` 挂载到页面。
- 🔄 **基础可编辑文本**：Simple Editable 展示最小配置下的纯文本编辑与撤销/重做，支持 Ctrl/Cmd+Z；Plain Text 则把整个 `state.value` 作为单个文本节点渲染，不拆行也不使用 key，说明换行可以只存在于文本值本身。
- 🎨 **按行键控与逐字符着色**：Rainbow 示例按换行拆分 `state.value`，用 `state.keyer.keyAt(cursor)` 为每行生成 key，并让 `cursor += line.length + 1` 跟踪文本偏移；空行渲染为 `<br />`，非空行再按字符拆分并用颜色数组逐字符着色。
- 🔍 **社交与代码高亮**：Social Highlighting 用正则识别 `#hashtags`、`@mentions` 和 URL，并渲染成带颜色及 `href` 的 `<a>`；Code Editor 用正则 tokenizer 识别 `function`、`const`、`return` 等关键字并包裹为 `<span>`，两者都只负责当前行的片段高亮。
- 📦 **Twemoji 替换**：Twemoji 示例注册 `ContentAreaElement` 为自定义元素 `content-area`，使用 `@twemoji/parser` 解析 emoji，再将其替换为 `<img data-content={entity.text}>`；`data-content` 用于保留原始可编辑文本内容，图片设置 `draggable={false}` 并限制为 1.2em 大小。
- 📝 **引用块与待办列表**：Blockquote 和 Todo List 都按行匹配前缀，并通过 `data-contentbefore` 渲染 `>` 或 `- [ ]`/`- [x]` 前缀；待办项还使用 `data-content=""` 和 `contenteditable="false"` 的 checkbox，点击后通过 `state.setValue(..., "user")` 切换前缀。
- ⚙️ **前缀编辑限制与键盘处理**：Blockquote 和 Todo 示例在无修饰键且选区折叠时处理 Enter/Backspace：空引用或空待办会移除前缀，Enter 会续写 `> ` 或 `- [ ] ` 并重设选区，Backspace 在特定位置会移除前缀并合并到上一行；`getLineAt` 用于定位当前行，`preventDefault` 阻止浏览器默认编辑行为。

### [GitHub - palamim/starboard：一个始终伴随着你 Dock 的终端——不是 Quake 风格的热键浮层，而是永久固定组件 · GitHub](https://github.com/palamim/starboard)

Starboard 是一个面向 macOS 的常驻终端：它不通过快捷键呼出或隐藏，而是永久贴合在 Dock 旁，在包括全屏应用在内的所有桌面可见且不抢焦点。项目提供持久 shell、20 套主题、Dock 跟随和多显示器适配，同时需通过 Gatekeeper 与辅助功能授权完成首次安装。

- 🎯 **产品定位**：Starboard 不是 Quake 式热键终端，没有呼出/收起循环，也不主动抢占焦点；它像 Dock 一样常驻屏幕，适合在项目中执行命令后直接回到编辑器。
- 🧩 **核心机制**：面板实时跟踪 Dock 的高度和位置并贴靠其旁，在包括全屏应用在内的每个 Space 可见；使用持久化的 `zsh -l` 会话，`cd`、历史和状态可跨命令保留。
- 🎨 **主题与快捷键**：内置 20 套主题（10 深色、10 浅色，含 Gruvbox、Solarized、Monokai、One Dark/Light、Tokyo Night、Catppuccin 等）；`Cmd+E` 切换到全屏高度并再次恢复，`Cmd+T` 打开主题选择器，支持上下键选择、Enter 应用、Esc 取消。
- 📦 **安装方式**：可通过 `brew tap palamim/starboard https://github.com/palamim/starboard` 和 `brew install --cask palamim/starboard/starboard` 安装，或从 Releases 下载后解压并将 `Starboard.app` 移入 `/Applications`。
- 🛡️ **首次启动限制**：构建为 ad-hoc 签名且未公证，首次启动需在系统设置中多次选择“仍要打开”并输入密码，随后授予辅助功能权限；自动登录可在“登录项与扩展”中添加 `Starboard.app`。
- ⚠️ **更新注意事项**：覆盖更新 `/Applications/Starboard.app`（包括 `brew upgrade`）后需重新授予辅助功能权限；若系统设置仍显示已授权但 Dock 跟踪失效，可删除该条目或运行 `tccutil reset Accessibility com.starboard.app` 后重启。
- 🛠️ **源码构建**：可用 `swift build` 后运行 `.build/debug/Starboard`；`scripts/install.sh` 会打包并签名 `.app`、注册 LaunchAgent，`scripts/uninstall.sh` 可完全移除，日志位于 `~/Library/Logs/Starboard.log`。
- ⚙️ **系统要求与适配**：要求 macOS 13+；辅助功能权限用于读取 Dock 实时位置，未授权时终端固定在屏幕角落。Dock 跨显示器移动后约一秒内跟随；自动隐藏 Dock 时同步隐藏和显示，但正在输入或展开时不会消失；左右停靠的 Dock 尚不支持，会回退到固定角落。
- 🔍 **安全与信任**：Starboard 不发起网络请求、不收集数据；源码约 1,400 行、17 个 Swift 文件，辅助功能权限仅用于读取 Dock 的屏幕位置。
- 🐛 **已知问题**：粘贴文本在下次按键前可能短暂显示错误颜色；此前部分提示符字形在实时重绘时显示为 `?`，近期未再复现。

### [SLITSCANNER - 图像与文字扭曲艺术创作工具](https://www.slitscanner.app/)

SlitScanner 是一款浏览器端的趣味小工具，用于模拟 slit-scan 效果：用户可上传图片、使用设备摄像头或添加文字，在扫描过程中实时拖动、缩放或旋转素材，生成并下载 2400×1800 的 PNG 图像。项目由 Matt Soria 制作，仍处于开发中；作者公开征集反馈和作品示例，并承诺上传及生成的图片不会被存储或分享。

- 🛠️ **浏览器端工具**：用户通过上传图片、调用设备摄像头或添加文字创建素材，在画布上缩放、旋转和拖动后调整扫描设置，点击 Start Scan 生成 slit-scan 效果，无需安装独立应用。
- 🧩 **扫描参数**：Scan Direction 支持 Top to Bottom、Bottom to Top、Left to Right、Right to Left；Aspect Ratio 包含 4:3 默认、1:1、4:5、3:4、16:9 和 Custom；Scan Duration 可调范围为 1s（Fast）至 30s（Slow），并提供 Drag Smoothing、图层混合模式和画布背景色设置。
- ⚡ **实时交互**：扫描进行中可拖动、缩放或旋转图片、文字及摄像头画面；按住 Shift 可等比缩放或锁定拖动轴；按空格键可暂停扫描并调整素材，再次按空格键恢复。
- 📦 **结果输出**：扫描完成后可通过 Download Result 下载 2400×1800 PNG 文件，也可添加另一个图层后再次扫描。
- 🎨 **文字与字体**：Add Text 支持设置字体族、字重、字体样式、文字颜色和对齐方式；字体族需填写设备上已安装字体的准确名称，未找到时会回退到 system-ui，字重和样式也需匹配所选字体的可用值。
- 🛡️ **隐私承诺**：作者声明用户上传及通过该工具创建的图片不会被存储，也不会与任何人分享。
- 🐛 **开发状态与反馈**：该项目仍为进行中的趣味副项目；作者欢迎通过 matt.soria@hey.com 提交反馈、bug 报告、功能请求或作品示例，页面也展示了 Will Miller 等用户提交的示例。

### [GitHub - DietrichGebert/ponytail：让你的 AI 代理像房间里最懒的资深开发者一样思考。最好的代码就是你没写过的代码。· GitHub](https://github.com/DietrichGebert/ponytail)

Ponytail 是一个面向 AI 编程代理的提示词与技能集，让代理像“最懒的资深开发者”一样工作：先读懂改动涉及的代码和真实数据流，只写任务真正需要的代码，但不牺牲验证、错误处理、安全与可访问性。Ponytail 5 完成重构，官方基准显示代码量、时间、成本和 token 消耗均下降，同时高风险逻辑的测试覆盖率提升；项目支持 Claude Code、Codex、Cursor 等多种代理环境，并提供审查、审计、任务转 PR、用量面板和本地看板等工具。

- 🎯 **核心原则**：Ponytail 的原则不是追求最少 token，而是只写任务必需的内容；信任边界验证、数据丢失处理、安全和可访问性绝不被削减。它会在理解问题后再选择实现层级，带分支、循环、解析器、金额或安全逻辑的代码需留下小型测试，每次回复还要说明跳过了什么、未检查什么及潜在风险。
- 📊 **基准结果**：Ponytail 5 宣称代码量减少 53%、时间减少 41%、成本减少 26%、token 减少 45%；高风险逻辑带测试的比例为 98%，未使用时为 68%。基准在 Claude Code 中用 Opus 5.5 对 39 个任务各运行 5 次，包含真实 FastAPI + React 仓库；盲评中以 110 比 67 胜过上一版，六项安全任务的 30 次运行全部通过。
- 🧩 **提示词机制**：核心是单一提示词 `skills/ponytail/SKILL.md`，供读取规则文件的代理使用的精简版是 `AGENTS.md`，仓库中的其他内容主要把该提示词适配到不同代理。安装后每个会话默认启用，并提供 `lite`、`full`、`ultra`、`off` 等级别。
- 🔍 **审查与审计**：`/ponytail-review` 不再只找可删除的代码，而会阅读改动触及的代码，检查缺陷、安全、真实负载、缺失测试、慢路径和可删减项；每条发现都说明代码做什么、哪里会出错、如何修复以及不修的后果。`/ponytail-audit` 对整个仓库执行同类检查，先梳理入口、数据流和预期负载，再按优先级排序。
- 🔄 **任务转 PR**：5.4 新增 `/ponytail-task-to-pr`：接收工单、issue 或需求文本，先复述计划并等待确认，再在独立 worktree 和分支中实现代码与测试并创建 PR，可在同一项目并行处理多个任务。每轮由新审查者阅读整个 PR 并发表行内评论，代理修复、回答并解决；被拒绝的发现会带原因传给下一位审查者，直到某轮无发现，第 10 轮后询问用户，且永不自动合并。
- 🎨 **Claude Code 状态带**：5.3 起在 Claude Code 提示符上方显示状态带，展示当前任务成本、token 与代理时间、复用现有代码的频率以及上次改动后测试是否通过；按钮可切换级别、运行审查或审计、把任务复制为 Markdown，或折叠为一行。`/ponytail band` 可隐藏或恢复，要求 Claude Code 2.1.290 或更高版本，终端和桌面应用可用，但 VS Code 聊天面板、云会话和 `claude -p` 不显示。
- 📦 **本地看板**：`Board` 提供本地仪表盘，可展开项目、聊天、侧边聊天、子代理和关联基准序列查看数字与图表；本地索引保存在 `~/.config/ponytail/band/`。`/ponytail band import` 可导入过去的 Claude Code 会话；缺少子代理信息的旧记录会标注为“From the subagent log”，且不改变线程总用量。新记录使用完整会话 ID，恢复旧记录时用 8 位前缀和开始时间匹配，导入历史时仍可能存在前缀冲突。
- 🛠️ **命令与适配**：主要命令包括 `/ponytail [lite | full | ultra | off]`、`/ponytail band [on | off]`、`/ponytail band import`、`/ponytail-review`、`/ponytail-audit`、`/ponytail-debt`、`/ponytail-gain`、`/ponytail-task-to-pr` 和 `/ponytail-help`。命令需要支持技能的宿主，如 Claude Code、Codex、Devin CLI、OpenCode、Gemini、Antigravity CLI、pi、Hermes Agent、Qoder 和 Grok Build；Codex 中通过 `$ponytail:ponytail-review` 形式调用，Cursor 加 hooks 后仅支持级别切换，纯指令适配器只加载常驻规则而不提供命令。
- ✅ **安装与来源**：Claude Code 通过 `/plugin marketplace add DietrichGebert/ponytail` 和 `/plugin install ponytail@ponytail` 安装；Codex 使用 `codex plugin marketplace add` 与 `codex plugin add`，随后在 `/hooks` 信任两个生命周期钩子并新建线程。其他代理可复制 `AGENTS.md` 到项目，或让代理把 `skills/ponytail/SKILL.md` 安装为技能。官方来源仅限 GitHub 的 DietrichGebert/ponytail 和 npm 的 `@dietrichgebert/ponytail`，且不会发布 `.exe` 或 `.dll` 文件。
- 💡 **债务与配置**：Ponytail 用 `shortcut:` 注释标记有意采用的捷径和复查时机，`/ponytail-debt` 会把这些注释收集成账本，避免“以后再说”变成“永远不做”；可通过项目 `CLAUDE.md` 或 `AGENTS.md` 指定其他关键词，再运行 `/ponytail-debt <your word>`。无需配置文件，可选的 `~/.config/ponytail/config.json` 或 `PONYTAIL_DEFAULT_MODE` 环境变量可设置默认级别。

### [PolyCSS - 面向 DOM 的 CSS 3D 引擎](https://polycss.com/)

PolyCSS 让开发者用纯 CSS 在 DOM 中渲染带纹理的 3D 网格：无需 WebGL 或 <canvas>，每个多边形都是真实 DOM 元素。它支持 OBJ、glTF、GLB 和 MagicaVoxel VOX 文件，以及 UV 纹理和材质颜色，并提供原生 JS、React、Vue 入口。

- 🧩 **渲染机制**：加载 OBJ、glTF、GLB、VOX 文件后，每个多边形会变成 DOM 元素，并通过 `transform: matrix3d(...)` 定位；带 UV 纹理的三角形被打包进生成的图集精灵，使用 CSS background positioning 显示，3D 分层由浏览器合成器处理。
- 📦 **格式与绑定**：支持 OBJ、glTF、GLB、MagicaVoxel VOX 网格文件，包含 UV 纹理和材质颜色；可通过原生 JS、React 和 Vue 使用，分别提供 `@layoutit/polycss`、`@layoutit/polycss-react`、`@layoutit/polycss-vue` 包，也支持 esm.sh CDN 模块。
- 🛠️ **入口与 API**：提供 `<poly-camera>`、`<poly-scene>`、`<poly-mesh>` 等自定义元素，以及命令式 `createPolyCamera` / `createPolyScene` API；示例中还包含 `<poly-orbit-controls>` 和 `<poly-icosahedron>` 等元素。
- ⚡ **逐多边形交互**：渲染场景是标准 DOM 元素树，不使用 Shadow DOM、WebGL 上下文或整场景 canvas；每个多边形可单独寻址，因此能绑定点击处理器、应用 CSS 类，并用 CSS transitions 做动画。
- 🎨 **框架示例**：原生示例使用 `rot-x="65"`、`rot-y="45"`、`size="100"`、`color="#ff6644"` 及 `animate-speed="0.3"`；React 和 Vue 对应使用 `PolyCamera`、`PolyScene`、`PolyOrbitControls`、`PolyIcosahedron` 组件。

### [点阵](https://dotmatrix.zzzzshawn.cloud/)

Dot 推出面向应用的免费开源点阵加载动画集合，提供 55+ 个加载器，使用 React、TypeScript、Tailwind CSS 和 shadcn 构建，开发者可以单独安装、复制代码并按需定制。

- 🚀 **资源发布**：提供 55+ 个免费且开源的加载器，面向需要为应用添加点阵加载动画的开发者。
- 🧩 **技术栈**：加载器基于 React、TypeScript、Tailwind CSS 和 shadcn 构建，便于接入现有前端项目。
- 📦 **安装方式**：可通过 `npx shadcn@latest add @dotmatrix/dotm-square-3` 安装单个加载器，也可复制代码后自行修改。
- 🎨 **样式示例**：目录包含 Neon Drift、Pulse Ladder、Core Spiral、Twin Orbit、Prism Sweep 等多种点阵动画样式，覆盖旋转、脉冲、扫描、翻转等视觉形式。
- 🔧 **可定制性**：项目强调安装一个、复制代码并据为己有，适合直接调整加载器以匹配具体应用需求。

### [GitHub - danielwh2/drawably：手绘风格的 UI 控件。每次挂载都会依据带种子的随机性生成一幅全新的钢笔草图，笔触如动画涂鸦般颤动。零依赖，仅 4 KB JS 和一份样式表。· GitHub](https://github.com/danielwh2/drawably)

drawably 是一个手绘风格 UI 控件库，每次挂载都会根据种子随机生成新的钢笔草图，并让笔画像动画涂鸦一样轻微“煮动”。它覆盖原生表单控件、文本装饰和复合组件，提供零依赖运行时、React 包装器和可选的笔迹字体，同时保留真实 DOM 输入以维持键盘、表单、标签和屏幕阅读器可访问性。

- 🎨 **手绘控件**：覆盖按钮、复选框、单选按钮、开关、输入框、文本域、下拉选择、分隔线、卡片、徽章和列表等控件；真实输入保留在 DOM 中，键盘、表单、标签和屏幕阅读器照常工作，手绘 SVG 以 `aria-hidden` 叠在下方。
- 🧩 **种子与重绘**：每次 attach 返回草图句柄，`resketch()` 用新随机种子重绘，`resketch(42)` 指定种子，`destroy()` 移除 SVG 和监听器；所有控件共用 `seed`、`roughness`、`boil`、`stroke`、`fill`、`paper`、`width` 等基础选项，颜色通过 `--drawably-*` CSS 自定义属性设置。
- ⚙️ **按钮状态机**：按钮提供 `outline`（默认）、`solid` 和 `scribble` 三种变体，异步状态 `setState` 支持 `loading`、`error`、`success`、`idle`：loading 时按钮变暗并加快笔迹抖动，error 重绘为红色，success 重绘为绿色；可用 `--drawably-error` 和 `--drawably-success` 覆盖，`tone` 可选 neutral 或 danger。React 的 `state` prop 只更新状态而保持草图不变。
- 🔄 **动效与无障碍**：笔画煮动由同一草图的三帧微抖动组成，通过纯 CSS 以 1200ms 循环；`boil` 默认 0.3，设为 0 时只渲染一条静态路径；悬停或按下会重绘按钮、复选框、单选按钮、开关、下划线和圆圈，按钮悬停抬起、按下下沉；`prefers-reduced-motion` 会将所有内容冻结为单张静态草图。
- 🌐 **React 包装**：提供 `drawably/react` 入口，每个控件都有对应 React 组件，如 `DrawablyButton`、`DrawablyCheckbox`、`DrawablySelect` 等；安装方式为 `npm i drawably`，需导入 `drawably/style.css`，React 包装器增加不到 1 KB。
- 📝 **文本装饰**：提供 `drawablyUnderline`、`drawablyHighlight`、`drawablyCircle` 和 `drawablyArrow`，附着于行内元素且不改变布局，适合单词或短语；多行装饰每行生成一幅图，箭头 SVG 以文档坐标追加到 `<body>` 并随 resize 重绘，滚动容器内的锚点会随滚动漂移。
- 🧩 **复合组件**：组合组件包括 chip、tabs、tooltip、alert、steps、kbd、quote 和 pager；同一个 `seed` 可复现整个组件的所有笔画，`destroy()` 统一拆除；tabs 和 pager 支持 `setActive`/`setPage`，并读取 active 索引或 `aria-selected`/`aria-current`。
- 🔍 **下拉选择**：下拉选择会预留最宽选项的宽度，避免选择时布局跳动；在 Chromium 中选项列表通过 `appearance: base-select` 获得手绘边框和笔勾，Safari 与 Firefox 保留操作系统原生弹窗。
- 🛠️ **可定制渲染**：导出 `roughRoundedRect`、`roughLine`、`roughCircle`、`roughEllipse`、`roughArrow`、`roughCheckmark`、`scribbleFill`、`variants`、`mulberry32` 和 `randomSeed`；路径函数返回 SVG path 字符串，`variants` 生成三帧煮动路径供自行渲染和切换透明度。
- 📦 **体积与字体**：仓库简介称 4 KB JS 和一个样式表；README 正文当前标注约 9 KB gzipped JS（React 包装器增加不到 1 KB）和 3 KB 样式表；可选的 Drawably Pen 字体是独立的 31 KB TrueType，覆盖字母、数字和标点，由库自身笔代码构建，默认不由 style.css 加载，需导入 `drawably/font.css` 使用。

### [FontSelf](https://www.fontself.app/)

FontSelf 是一个面向网站运营者的在线字体自托管工具，针对网站直接从 Google 服务器加载字体可能违反 GDPR 的合规警告，帮助用户在数分钟内把字体改为自托管，同时兼顾加载性能与用户数据隐私。

- ⚠️ **合规警告**：工具提示，网站从 Google 服务器加载字体会带来 GDPR 合规风险；通过自托管字体，可以避免向第三方暴露用户访问请求，同时保持较快的加载速度。
- ⚡ **快速自托管**：提供自助式流程，用户可以在数分钟内完成字体自托管配置，无需复杂部署。
- ⚙️ **权重配置**：先选择一种字体，再配置它的不同字重变体，生成所需的字体文件。
- 📦 **下载选项**：选择字体后可以查看并挑选其子集（subsets），按需下载，减少不必要的字体体积。

### [GitHub - shadcnstore/shadcn-dashboard-landing-template：适用于 Next.js 的免费 shadcn 管理后台模板：基于 Base UI 的 shadcn/ui、Tailwind CSS v4，ShadcnStore Dashboard Kit。MIT。· GitHub](https://github.com/shadcnstore/shadcn-dashboard-landing-template)

ShadcnStore 推出免费且采用 MIT 许可的管理后台模板 Chronicle（仓库 shadcn-dashboard-landing-template），基于 Next.js 16 App Router、React 19、Tailwind CSS v4、shadcn/ui on Base UI（base-nova，不使用 Radix）及 ShadcnStore Dashboard Kit，提供 31 个页面、可实时定制的主题、固定种子的示例数据和统一数据适配层，既可直接运行演示，也可替换适配器接入自有 API。

- 🚀 **免费发布**：Chronicle 是 ShadcnStore 推出的免费 MIT 管理后台模板，允许商业使用且无需署名；仓库目前约 1.3k star、279 fork。
- 🧩 **技术栈**：采用 Next.js 16（App Router）、React 19、TypeScript、Tailwind CSS v4、shadcn/ui（`base-nova` 风格，基于 Base UI 而非 Radix）、TanStack Query、TanStack Table、Recharts、nuqs 和 zustand。
- 📦 **页面覆盖**：内置 31 个页面，包括 Overview、Analytics、Users 列表与详情、Tasks 看板与表格、Mail、Chat、Calendar、Notifications、Pricing、FAQs、Settings 多个子页、三种布局的登录/注册/忘记密码页、5 个错误页，以及位于 `/landing` 的完整 SaaS 落地页。
- 🎯 **用户管理界面**：作为招牌页面，Users 支持保存在地址栏中的视图、分面筛选和搜索，以及排序、列菜单、角色行内编辑、带撤销的批量操作、CSV 导出和记录侧边面板。
- 🎨 **主题定制**：默认采用 Slate 与 cobalt 配色及明暗模式，另有 8 套预设；自定义器可实时调整预设、圆角、字体、缩放、侧栏样式、布局（侧栏或顶部导航）和 LTR/RTL 方向，也可编辑 `app/globals.css` 的 `:root` 与 `.dark` 块。
- 🧪 **示例数据**：示例数据围绕虚构公司 Chronicle 由固定种子生成，并将演示时间锁定在 2026 年 10 月 20 日；将 `DEMO_NOW` 设为 `null` 可改用真实时间，测试会校验各项合计等于对应行之和。
- 🔄 **后端接入**：所有页面通过统一数据适配器 `lib/data.ts` 读写；将其替换为包含 `list`、`get`、`create`、`update`、`remove`、`action` 六个方法的对象即可接入自有 API，详见 `docs/connect-your-backend.md`。
- 💡 **键盘操作**：支持 `⌘K` 搜索与执行操作、`G` 加字母跳转页面、`?` 查看全部快捷键、`D` 切换暗色模式。
- 🌐 **图片与离线**：仓库不存放图片，头像、落地页截图、登录插画和付费模板预览均从 `assets.shadcnstore.com` CDN 加载，因此需要网络访问；离线或被防火墙拦截时只有图片无法显示，其余功能正常。可通过 `lib/images.ts`、`lib/avatars.ts` 或 `public/` 替换为自己的图片。
- 🏢 **免费与付费生态**：Chronicle 保持免费，付费模板是同一 Dashboard Kit 上的独立产品，首个为 Emporium，Pro 包含全部模板、付费区块和 Figma UI kit；Rapport、Runwell、Momentum 标注为即将推出。`pnpm dev` 会显示「Go further」对比页，`pnpm build` 不包含它。
- 🔧 **Vite 版本**：当前版本使用 Next.js；v2（标签 `v2.0.0`、分支 `v2`）同时提供 Vite 与 Next.js，v3 的 Vite 版本计划在后续基于相同页面推出。
- ⚙️ **运行与脚本**：需要 Node.js 20.19 或更高版本；克隆后执行 `pnpm install` 与 `pnpm dev` 即可在 `http://localhost:3000` 运行，无需环境变量、API key 或数据库。另提供 `pnpm lint`、`pnpm typecheck`、`pnpm test`、`STATIC_EXPORT=1 pnpm build`、`pnpm build:demo` 和 `pnpm images`。
- 🛠️ **品牌与贡献**：在 `config/brand.ts` 可修改名称、标识和标语，并通过 `credits.show` 关闭 ShadcnStore 署名；`kit/` 是 Dashboard Kit 的 vendored 副本，不应直接编辑，相关改动需向上游提交 issue；贡献前请运行 `pnpm lint && pnpm typecheck && pnpm test`。

### [面向编码智能体的生产环境上下文 | Baseshift](https://www.baseshift.com/coding-agents?utm_source=clickrelay&utm_medium=paid_newsletter&utm_campaign=baseshift-prod-like-data-for-coding-agents&utm_content=web-tools-weekly)

Baseshift 为使用编码代理的团队提供生产数据库的隔离、脱敏、可写克隆，并用真实生产负载做变更影响分析，让代理在不接触生产凭据的前提下验证 Postgres、MySQL 和 MongoDB 变更，提前发现破坏性查询、锁表风险、性能回退和跨仓库服务破坏。

- 🧩 **核心机制**：Baseshift 以只读角色连接现有 Postgres、MySQL 或 MongoDB，运行在用户云内，数据不离开网络；克隆基于最新脱敏快照，快照定期生成，代理可按需触发新快照。
- 🛡️ **数据保护**：PII 在克隆创建前检测并脱敏，可子集化到单个客户或最近 30 天等范围；脱敏跨表一致，同一值映射结果相同，外键和 join 保持可用。MCP server 只创建和连接克隆，代理不会获得生产凭据。
- 🔍 **变更影响分析**：面向 Postgres，变更会对照生产实际执行的查询检查破坏性变化（含 SELECT *）、长锁排队、索引删除导致的计划回退、频繁写入的写放大、新触发器或函数开销，以及被复制表的写入、求和和计数语句。
- ⚡ **克隆效率**：克隆采用 copy-on-write，共享脱敏快照存储且只保存代理改动，因此 50 个代理不必复制 50 份数据库；每个 agent、worktree 和 PR 各自独立，任务结束后丢弃，避免空闲环境成本。
- 🔄 **工作流**：流程为连接数据库、选择代理可见数据、采样生产查询的频率和耗时、在可写克隆上通过 MCP 或 CLI 测试；代理随后获得与变更相关的生产负载上下文，判断可合并还是需审批。
- 🌐 **MCP集成**：支持任意远程 MCP 客户端，包括 Claude、Claude Code、Cursor 和 Codex；在 Claude 中位于 Customize › Connectors，其他客户端添加 https://app.baseshift.com/mcp，并用 Google 或 Baseshift system user 登录一次。
- 🧪 **配套工具**：提供 brancher，一个无需注册的免费本地 Git 风格数据库分支工具；Database Zoo 则把数据集打包成可运行数据库，支持单命令启动。
- ✅ **并行与真实数据**：方案针对并行代理共享开发库导致迁移冲突、种子数据掩盖 4800 万行生产规模及 NULL、倾斜和遗留行问题，以及直接连接生产或副本带来的 PII 与写入风险；HiBob、Oasis Security 和 Gainsight 的受访者称其用于 CI/CD、演示环境和代理工作流。

### [你的网站准备好迎接智能体了吗？](https://isitagentready.com/)

该网页提供网站 AI Agent 准备度扫描工具，帮助用户评估站点对 AI agents 的适配程度。它覆盖从 robots.txt、Markdown negotiation 到 MCP、OAuth、Agent Skills 和 agentic commerce 等多种新兴标准，并按发现、内容可访问性、机器人访问控制、协议发现和商务五类给出检查结果与改进指引。

- 🎯 **扫描目标**：输入 Website URL 即可扫描网站对 AI agents 的准备度，覆盖多种新兴标准。
- 🔍 **五大类检查**：检查分为 Discoverability、Content Accessibility、Bot Access Control、Protocol Discovery 和 Commerce 五类。
- 🧩 **发现与内容检查**：Discoverability 检查 robots.txt、Sitemap、Link response headers 和 DNS for AI Discovery (DNS-AID)；Content Accessibility 检查 Markdown content negotiation 和 Search for Agents。
- 🛡️ **机器人访问控制**：Bot Access Control 检查 robots.txt 中的 AI bot rules、Content Signals 和 Web Bot Auth。
- 🔗 **协议发现**：Protocol Discovery 覆盖 MCP Server Card、Agent Skills、WebMCP、API Catalog、OAuth discovery、OAuth Protected Resource、Auth.md、ARD manifest 和 Personal Agent Protocol (Poppy)。
- 📦 **商务检查**：Commerce 覆盖 x402、MPP、UCP 和 ACP。
- ⚙️ **自定义扫描**：可选择 All Checks、Content Site 或 API / Application 站点类型，并自定义要运行的检查。
- ✅ **优先改进**：提升分数可从简单项开始：发布包含 AI bot rules 和 sitemap directives 的有效 robots.txt，并确保首页暴露有用的 discovery headers 或 metadata。
- 🛠️ **代理辅助改进**：页面提供可复制给 Cursor、Claude Code、Windsurf、Copilot 等 coding agent 的说明，用于改进站点的 agent readiness。
- 📚 **学习资源**：可查阅 Cloudflare Agents documentation，学习构建和部署能浏览、交互和交易的 AI agents。

### [GitHub - Aejkatappaja/phantom-ui：结构感知型骨架加载器。一个 Web 组件，适配所有框架。· GitHub](https://github.com/Aejkatappaja/phantom-ui)

Aejkatappaja 的 phantom-ui 是一个结构感知骨架屏 Web Component：把真实 UI 包裹进 `<phantom-ui>`，运行时按实际 DOM 尺寸自动生成 shimmer 占位，无需维护第二套骨架组件；它基于 Lit 实现，可在 React、Vue、Svelte、Angular、Solid、Qwik、HTMX 或原生 HTML 中使用。

- 🧩 **核心机制**：加载时将文本设为透明并隐藏图片等媒体，遍历 DOM 叶子节点，用 `getBoundingClientRect()` 相对宿主测量位置和大小，用 `getComputedStyle()` 读取圆角，再由绝对定位 overlay 渲染对应的 shimmer 块；容器背景和边框保留。`ResizeObserver`、`MutationObserver` 和媒体 `load` 监听会在布局变化时自动重新测量。
- 🌐 **跨框架兼容**：它是标准 Web Component，无需框架适配器，支持 React、Vue、Svelte、Angular、Solid、Qwik、HTMX 和普通 HTML。导入时会防止重复 `customElements.define()`，适配微前端、懒加载、动态导入和 HMR；`init` 可为 React、Solid、Qwik 生成 JSX 类型声明。
- 📦 **安装与分发**：npm 包为 `@aejkatappaja/phantom-ui`，支持 bun、npm、pnpm、yarn 安装，也可通过 CDN 脚本使用。单文件 standalone ES module 已内置 Lit，约 34 kB 压缩、11.5 kB gzip，无运行时依赖，也可直接 vendoring；库采用 MIT 许可，但需自行记录复制版本。
- 🛠️ **可选初始化**：可执行 `npx @aejkatappaja/phantom-ui init` 等命令，自动检测项目并处理 JSX 类型声明和 SSR 预水合 CSS；库没有 `postinstall`，不会默认修改源码。
- 🎨 **显示模式与属性**：`loading` 控制显示 shimmer 或真实内容；`animation` 支持 `shimmer`、`pulse`、`breathe`、`solid`；`mode` 支持 `skeleton` 和 `overlay`。`overlay` 用于刷新，保留内容并变暗，在其上扫过结构感知光效，刷新时不可点击但仍可读且在可访问树中，`count` 与 `count-gap` 不适用。另含 `shimmer-direction`、`duration`、`stagger`、`reveal`、`fallback-radius`、`debug`、`loading-label`、`pierce-shadow` 等属性。
- 🎯 **细粒度控制**：`data-shimmer-ignore` 保持元素及后代可见可交互；`data-shimmer-no-children` 将整个元素作为单个 shimmer 块；`data-shimmer-width` 和 `data-shimmer-height` 可覆盖测量尺寸，用于尚无尺寸的图片或容器。
- 🔄 **列表重复模式**：`count` 和 `count-gap` 可从单个模板行垂直复制多行骨架，适合数据未到达的动态列表或表格；加载结束后只显示真实模板元素。
- 🛡️ **SSR 与防闪烁**：组件依赖浏览器 API 测量 DOM，SSR 框架需客户端导入；`<phantom-ui>` 可存在于服务端 HTML，内容正常输出利于 SEO。`@aejkatappaja/phantom-ui/ssr.css` 可在 JS 加载前隐藏 loading 内容，避免闪烁，也适用于严格 CSP；`init` 会为 Next.js、Nuxt、SvelteKit、Remix、Qwik 自动加入该导入。
- ♿ **可访问性**：加载时宿主自动设置 `aria-busy`，占位内容设为 `inert` 以避免进入 Tab 顺序和可访问树，`loading-label` 提供屏幕阅读器标签；被 `data-shimmer-ignore` 标记的元素保持可交互。
- 📊 **性能与体积**：Chrome 基准中 100 个元素约 20ms、500 个约 25ms、1000 个元素（3334 个叶子节点）约 31ms，完整测量到渲染可在一帧内完成；使用打包器时 Lit 通常已在依赖树中，组件增量体积低于 2 kB。
- 💡 **主题与工具链**：外部可通过 CSS 自定义属性如 `--shimmer-color`、`--shimmer-duration`、`--shimmer-bg` 设置主题，也可传入 `var()` 实现暗黑模式等实时主题；包内 `custom-elements.json` 为 IDE 自动补全、Storybook 和框架工具提供属性、插槽与类型信息。

### [emailmd - 用 Markdown 编写的响应式邮件](https://www.emailmd.dev/)

emailmd 是一个将 Markdown 转换为响应式、跨客户端邮件 HTML 的工具，让邮件开发沿用类似 README 的写作体验，省去嵌套表格、内联样式和客户端专用 hack。它基于 MJML 输出兼容 Outlook、Gmail、Apple Mail 和 Yahoo 的邮件，并提供布局指令、主题与自动深色模式、发送前检查、纯文本版本、无图片图表及 AI/本地工作流，使邮件从编写、校验到发布更统一。

- 🚀 **Markdown 转邮件**：通过 `npm install emailmd` 使用，直接编写 Markdown 并输出可在包括 Outlook 在内的客户端渲染的邮件 HTML，无需手写嵌套表格、内联样式或客户端专用 hack。
- 🧩 **核心机制**：底层使用 MJML，输出由表格和内联样式构成；提供 17 个布局指令，覆盖图片头图、响应式列、callout、accordion、分隔线等，均以 Markdown 围栏块表达。
- 🎨 **主题与深色模式**：在 frontmatter 中设置 `brand_color`、`background_color`、`card_color` 等品牌色，emailmd 会推导深色调色板，并按客户端请求提供深色模式。
- 🔍 **发送前检查**：lint 可发现缺失 alt 文本、`http://` 不安全链接、Gmail 的 102KB 截断限制和垃圾邮件触发词等问题，并给出 warning 或 suggestion 级别提示。
- 📝 **纯文本与图表**：每次发送都从同一份 Markdown 生成纯文本部分，避免与 HTML 漂移；图表由表格单元格和文本字符绘制，不依赖图片或 SVG，在客户端阻止远程内容时仍可显示，支持横向条形图、进度条、sparkline、KPI 卡片、步骤和评分等。
- 🧠 **AI 与 MCP**：提供 emailmd MCP server，让 AI 助手可编写、lint 和渲染邮件，并为每份草稿生成实时预览链接；支持 Claude Code、Claude.ai & Desktop、ChatGPT、Cursor、VS Code，也可用 `npx emailmd mcp` 本地运行。
- 📦 **模板与集成**：内置 13 个真实邮件模板，覆盖欢迎邮件、产品公告、活动邀请、发布说明、发票、弃购、订单确认和反馈等；提供可视化 builder，以及用于 CI 的 CLI、可嵌入自有应用的 React builder 和可复用 partials。

### [Shadcn Admin Kit | 开源应用组件](https://marmelab.com/shadcn-admin-kit/)

本次请求未包含可供整理的文章正文，因此无法生成技术周刊摘要；请提供文章正文后，我会按要求输出概述与要点。

- ⚠️ **缺少正文**：消息中只有整理要求，没有文章内容，无法提炼事件、版本号、技术机制或影响范围。

### [GitHub - franciscop/brownies：🍫 更美味的 Cookie，小巧的包提供本地、会话和数据库存储。包含用于变更的 subscribe() 事件。· GitHub](https://github.com/franciscop/brownies)

Brownies 是一个面向浏览器的轻量存储封装库，用属性读写的方式统一操作 cookie、localStorage、sessionStorage 和异步 db 存储，并保留数据类型；同时提供 `subscribe()` 监听任意对象的变化，可感知原生 API 或跨标签页改动，适合需要简化多存储访问和状态同步的前端项目。

- 📦 **统一存储接口**：通过 `cookies`、`local`、`session`、`db` 分别访问 cookie、localStorage、sessionStorage 和 db 存储，支持 `obj.key` 的读取、赋值及 `delete` 删除；`db` 为异步接口，读取需 `await`，删除后默认返回 `null`。
- 🧩 **类型保留与序列化**：cookie、local 和 session 均可保存数字、布尔值、字符串、数组和对象并保留类型。cookie 值先经 `JSON.stringify()` 再经 `encodeURIComponent()` 编码以满足 RFC 6265；手动设置 cookie 时需采用同样流程。
- 🔄 **订阅变更**：`subscribe()` 可监听任意对象及自有对象的属性变化，回调接收新值；也能感知通过原生 API 或另一个标签页产生的修改。该能力不保证同步，可能跳过中间状态或最终值与初始值相同时不触发，且订阅会增加性能开销。
- 🔧 **取消订阅**：`subscribe()` 返回可传给 `unsubscribe()` 的标识，也可直接传入回调取消订阅，便于在 React 等组件的挂载和卸载周期中管理监听。
- ⚙️ **枚举与遍历**：cookie、local 和 session 对象支持 `Object.keys()`、`Object.values()`、`Object.entries()`、`for...in` 和 `for...of`，可按标准对象方式遍历并逐项删除。
- 🛠️ **Cookie 全局选项**：可通过导入 `options` 并以 `cookies[options]` 设置全局选项，默认 `expires` 为 100 天对应的秒数、`domain` 为 `false`、`path` 为 `'/'`、`secure` 根据 HTTPS 决定；不能使用 `cookies.options` 或 `cookies['options']`。
- ⚠️ **存储兼容限制**：自 2.0 起 local 和 session 使用自定义数据存储以保持类型一致，因此由 Brownies 写入的项不能再用 `localStorage.getItem(KEY)` 之类的原生方法读取，应改用 `local.KEY` 或对应 API。
- 📈 **项目信息**：项目以 MIT 许可证发布，仓库显示约 2.6k stars、61 forks，可通过 npm 安装或通过 CDN 在浏览器引入；README 还提供 JSFiddle 示例。

### [Cleverpage：专为你的AI智能体构建的客户网站打造的CMS](https://www.cleverpage.ai/en?utm_source=webtoolsweekly&utm_medium=newsletter&utm_campaign=maria-dec24)

Cleverpage 面向网页代理机构和自由网页设计师推出 AI 驱动的建站 CMS：可在聊天中或通过自有 AI 构建客户整站，客户在受限 CMS 中维护内容，平台以静态 HTML 交付并包含托管、表单、分析和发布流程。其核心变化是把建站、客户协作与免运维交付合并到同一工作流，并通过 API/MCP 接入 Claude、Cursor、Codex 等工具；账号免费，网站按上线后按日计费。

- 🎯 **产品定位**：Cleverpage 专为代理机构和自由网页设计师设计，用于构建并长期维护客户网站；建站可在 Cleverpage 聊天中完成，也可接入自有 AI，客户后续自行修改文本和图片。
- 🧩 **聊天建站机制**：描述需求后会生成首页的三种风格，选中的草稿扩展为整站；可继续在聊天中逐页修改、上传 logo 和照片、标记页面位置，并后续添加页面、新闻或产品集合以及多语言。每个 section 作为该网站独立组件构建。
- 🔗 **自有 AI 接入**：支持 API 和 MCP 两种方式：API 适用于 Claude Code、Cursor、Codex、Gemini CLI 等带终端的 AI agent，MCP 地址为 `https://app.cleverpage.ai/mcp`，适用于浏览器版 Claude 及其他支持 MCP 的 AI 程序；AI 可直接在 Cleverpage 网站中工作，变更会按设计系统检查。
- 🛡️ **客户编辑与权限**：客户 CMS 只开放组件中的文本、图片和条目编辑，颜色、字体与布局保持不变；可通过邮件邀请且无需密码，角色决定编辑、审批或团队管理权限，变更需审批并保留历史版本。MyCleverpage 移动应用支持聊天修改、审批和表单询盘通知。
- ⚙️ **发布与免运维**：网站先在受保护的预览中检查，只有上线到自有域名后才计费；交付最终 HTML 并通过 Cloudflare CDN 分发，无服务器端 CMS、插件和更新。托管、证书、站点地图、重定向、Open Graph 图片、视频转码、缺失法律页面提示和无 Cookie 分析均已包含，表单询盘进入网站收件箱。
- 🎨 **媒体生成**：可在同一处生成和处理图片、视频、语音与音乐；图片模型包括 Nano Banana、GPT Image、FLUX、Seedream、Qwen Image 和 Grok Imagine，视频模型包括 Kling、Hailuo、Seedance、Wan 和 Grok Video，并支持 Topaz 放大、背景移除及带时间线、音轨和字幕的视频编辑器。
- 📦 **定价与配额**：代理机构账号免费并含 3 个团队席位；Website 介绍价 €6.90/月，后续 €9，Mini website 介绍价 €3.45/月，后续 €4.50，均另加 VAT、按日计费，发布前免费。Website 含最多 100 页、3 个表单共 500 次提交/月、3 个集合和 2 个客户登录；Mini 含最多 3 页、1 个表单和 3 个集合。聊天、图片和视频消耗 AI credits，1 credit = 1 cent，预付且不过期，从 €10 起充值；自有 AI agent 不消耗。
- 🔧 **代码控制与导出**：每个组件都是可编辑的 HTML、CSS 和 Liquid 模板，颜色、字体和间距集中在设计系统中；可随时导出完整静态 HTML 网站，或导出包含组件、图片、字体和设计系统的完整源代码。
- 🔑 **数据与合规**：网站、媒体、表单提交和账号存储于德国 Hetzner 数据中心，已发布页面由 Cloudflare 分发；仅在主动使用 Cleverpage 内置 AI 功能时调用 Anthropic、fal.ai 等服务，并提供符合 GDPR 第 28 条的数据处理协议。

### [CSS Type Studio：使用 CSS 的高级排版](https://www.csstypestudio.com/)

CSS Type Studio 展示了 Advanced Typography with CSS 的交互式排版控制台，将全局字号单位与最大宽度、按元素设置的字体属性、字体变体、文本换行、字距调整、渲染和光学尺寸等 CSS 排版能力集中到一个实时设计界面，并提供示例文本、颜色模式及设计保存、加载和删除流程，便于用户预览、调整和复用排版方案。页面未给出具体版本或发布日期。

- 🎨 **示例与配色预览**：内置 Basic、Kitchen Sink、Winnie the Pooh、Moby Dick、UN Charter - Chapter 1、Python Code、Pumpkin Pie Recipe 等示例文本，并提供 Light、Dim、Dark、Cool、Warm 颜色模式，用于在不同内容与色彩环境中预览排版效果。
- ⚙️ **全局与元素级设置**：可设置全局的 font size unit（`rem`/`px`）和 max width，并分别针对 `H1`、`H2`、`H3`、`H4`、`P`、`ol > li`、`ul > li`、`div.byline`、`div.dateline` 调整排版属性。
- 🔧 **字体基础属性**：支持字体族搜索与字体信息查看，设置字号（`rem`）、`normal`/`italic`/`oblique` 字形、100 至 950 字重，以及文本对齐、缩进、字母间距、行高和词间距。
- 🧩 **字体变体**：Font Variant 可配置 capitals、ligatures 和 numerical forms，涵盖小型大写、全小型大写、petite caps、连字与上下文替换、序数、斜杠零、等高/旧式数字、比例/等宽数字、对角/堆叠分数等选项。
- 📝 **文本换行与转换**：`text-wrap` 简写支持 `wrap`、`nowrap`、`balance`、`pretty`、`stable`，可改善标题断行平衡或完全关闭换行；`text-transform` 支持 `none`、`capitalize`、`uppercase`、`lowercase`。
- 🔍 **字距调整与渲染**：`font-kerning` 提供 `auto`、`normal`、`none`，其中 `auto` 由浏览器决定是否启用字距信息，`normal` 应用字体字距，`none` 禁用；`text-rendering` 可选 `auto`、`optimize speed`、`optimize legibility`、`geometric precision`。
- 🔮 **光学尺寸与合成**：`font-optical-sizing` 支持 `auto`/`none`，决定浏览器是否按不同字号优化字形；weight synthesis、style synthesis 和 small caps synthesis 也分别提供 `auto`/`none` 控制。
- 📦 **间距与列表样式**：可调整上下外边距和左内边距，并为列表设置 `list-style-type`，包括 `none`、`disc`、`circle`、`square`、十进制、带前导零十进制、罗马数字和拉丁/字母序数等。
- 🔑 **设计保存与复用**：支持保存当前设计、创建新设计、加载和删除已保存设计；未登录用户需登录后才能保存和分享排版设计，界面会提示设计已删除及属性已重置。

### [warcraftcn - Warcraft UI组件](https://www.warcraftcn.com/)

Warcraftcn 是一个受 Warcraft III 启发的 React 组件库，提供 18 个组件，可用于构建任务日志、命令栏或完整界面。组件通过 shadcn CLI 按需安装，并覆盖表单控件、导航、展示和反馈等常见界面需求，站点还提供主题、卡片表面和演示动效设置。

- 🚀 **组件库发布**：Warcraftcn 提供 18 个受 Warcraft III 启发的 React 组件，可用于搭建任务日志、命令栏或整个界面。
- 📦 **安装方式**：通过 shadcn CLI 按需添加组件，示例为 `pnpm dlx shadcn@latest add https://www.warcraftcn.com/r/button.json https://www.warcraftcn.com/r/card.json`，也可浏览全部组件。
- 🧩 **组件分类**：组件分为 Controls、Navigation、Display 和 Feedback 四类，包括 Button、Checkbox、Input、Radio Group、Textarea、Accordion、Dropdown Menu、Pagination、Tabs、Avatar、Badge、Card、Cursor、Label、Skeleton、Spinner、Toast 和 Tooltip。
- 🎨 **界面设置**：站点提供 Site theme 的 System、Light、Dark 选项，Card surface 的 Stone、Paper 选项，以及 Reduce demo motion 开关，用于调整演示主题、卡片表面和动效。

### [获取失败](https://hextaui.com/)

无法总结：获取内容失败，状态码 403。

### [订阅 Superhuman AI – 获取顶级 AI 新闻与工具 | Superhuman AI](https://www.superhuman.ai/subscribe?utm_source=wp_ads&utm_medium=Web+Tools+Weekly&utm_content=v2-r1081362-p1371416-c45761&transaction_id=1027459fab61102a9dd19576d371b4)

所提供的正文仅为 Superhuman AI 邮件通讯的订阅宣传与页脚样板内容，未包含可整理的技术文章或产品更新信息；其核心信息是该通讯以每天 3 分钟为卖点提供 AI 工具、教程与新闻，并面向免费订阅用户提供提示词、课程和速查表等附加资源。

- 📚 **通讯定位**：Superhuman AI 将自身定位为每天 3 分钟即可掌握 AI 工具、教程与新闻的邮件通讯。
- 📈 **受众规模**：页面宣称已有 200 万以上读者订阅，面向希望用 AI 提升生产力与职业发展的用户。
- ⚡ **免费订阅权益**：免费注册后可获得 1,000+ prompts、AI 课程与 cheat sheets 等资源。
- 📝 **页脚信息**：正文其余部分仅为 Privacy Policy 与 Terms of Use 链接，没有更多实质内容。

### [Aether CSS — 液态玻璃与玻璃拟态生成器](https://aethercss.lovable.app/)

总结失败：模型未返回符合格式的摘要。

### [View Transitions 工具包演示](https://chrome.dev/view-transitions-toolkit/)

View Transitions Toolkit 以多个模块提供 View Transitions 子特性检测、动画分析、播放控制、可重定向过渡和导航类型注入等实用能力，并支持按入口按需导入，帮助开发者构建更可控、可中断且性能更好的页面过渡效果。

- 🧩 **模块化工具集**：Toolkit 由多个模块组成，提供 View Transitions 子特性支持检测、`document.activeViewTransition` shim、动画工具、播放控制、可重定向过渡、自动导航类型以及临时视图过渡名称等杂项工具。
- 📦 **安装与导入**：可通过 `npm i view-transitions-toolkit` 安装，并从特定入口按需导入函数，例如 `import { getAnimations } from 'view-transitions-toolkit/animations'`。
- 🔍 **特性检测与 Shim**：可获取特定 View Transitions 子特性是否受支持的信息，并为 `document.activeViewTransition` 提供 shim 支持。
- 🧪 **动画分析**：动画工具可用于提取、测量和优化动画，包括用 `getAnimations` 跟踪和检查过渡期间的动画，用 `extractGeometry` 提取并测量 View Transition 伪元素的大小与位置。
- ⚡ **transform 优化**：针对 `::view-transition-group` 动画，可用基于 `transform` 的高性能动画替代 `width` 和 `height` 变化。
- 🔄 **播放控制**：可同时暂停、恢复或 scrub 一个 View Transition 中的所有动画。
- 🔄 **可重定向过渡**：通过 `startRetargetableViewTransition` 使用累积动画启动可中断且保持动量的 View Transition，并提供四个交互式演示。
- 🧭 **自动导航类型**：根据导航来源和目的，自动注入 `from-<name>` 和 `to-<name>` 的 View Transition Types。
- 🌐 **滚动驱动演示**：演示如何将 View Transitions 与滚动动画连接，创建由用户视口驱动的流畅、渐进式场景变化。
- 📚 **文档与源码**：提供演示和文档以说明各函数用法，完整源代码可在 GitHub 获取。

### [CSS Grid Lanes 实战指南](https://gridlanes.webkit.org/)

WebKit 与 Safari 团队推出 CSS Grid Lanes，用纯 CSS 实现瀑布流和砌体布局，无需 JavaScript。开发者只需 `display: grid-lanes` 再加几行轨道定义，子项就会自动填充到网格轨道中。该特性已进入 Safari 26.4 及相关浏览器，并提供演示、WWDC26 讲解和开发者工具支持，同时可通过 `@supports` 渐进增强，兼顾旧浏览器回退。

- 🚀 **正式推出**：CSS Grid Lanes 正式发布，面向需要 masonry 或瀑布流布局的网页开发者。官方示例只用四行 CSS，不依赖库或框架，也不需要 JavaScript；可在 Safari 26.4 或支持该特性的浏览器中体验 Photos、Recipes、Newspaper 等演示。
- 🧩 **核心机制**：给容器应用 `display: grid-lanes`，再用 `grid-template-columns` 定义列会生成纵向 waterfall 布局，子项自动放入最靠近顶部的轨道，适合在底部继续懒加载；用 `grid-template-rows` 定义行会生成横向 brick 布局，子项放入最靠近行内起始边的轨道。
- ⚙️ **轨道定义**：轨道支持 `fr`、`px`/`em`/`rem`/`ch`/`lh` 等固定长度、百分比、`auto`、`min-content`、`max-content`、`fit-content()`、`minmax()`、`repeat()` 及 `auto-fill`/`auto-fit`。官方推荐用 `repeat(auto-fit, minmax(120px, 1fr))` 实现自动增减的等宽列，并用 `minmax(min(120px, 100%), 1fr)` 避免超窄空间下单列溢出。
- 🎯 **流与间距控制**：`flow-tolerance` 默认 `1em`，把空余空间差距过小的轨道视为平局，并按书写模式顺序填充，避免像素级差异造成视觉顺序混乱，实际取值需按内容尺寸试验。`gap` 支持统一或分别设置行/列间距；用 `grid-column: span 2` 跨轨道，用 `grid-column: 3` 显式放置到指定轨道。
- ✅ **源顺序保留**：Grid Lanes 只改变视觉排列，DOM 顺序保持不变，键盘导航、屏幕阅读器和页内查找仍按原始源码顺序工作。跨轨道和显式放置可能使视觉阅读顺序偏离 Tab 顺序，因此 HTML 应按用户期望的交互顺序编写。
- 🛡️ **渐进增强**：可用 `@supports not (display: grid-lanes)` 为不支持环境提供回退，例如 `ul { columns: 3; }`；再用 `@supports (display: grid-lanes)` 启用 Grid Lanes 和轨道定义，使旧浏览器仍得到合理布局。
- 🔄 **方向切换**：在 waterfall 与 brick 之间切换时，必须先取消原来的轨道定义。示例是在媒体查询中先设置 `grid-template-columns: unset`，再设置 `grid-template-rows`，避免旧列定义继续生效。
- 💻 **开发与调试**：Safari 的 Grid Inspector 可显示子项在轨道间的流动过程，用于可视化调试布局；官方站点还提供 Photos、Recipes、Newspaper、Mega Menu、Timeline、Pinboard 等可交互演示。
- 📚 **学习资源**：WWDC26 提供 10 分钟课程《Learn CSS Grid Lanes》，覆盖从入门的几行 CSS 到真实布局模式；webkit.org 另有介绍语法与特性的深度文章、浏览器支持与渐进增强指南，以及使用 Safari 开发工具调试 Grid Lanes 的教程。

### [GitHub - bitjaru/styleseed：面向 Claude Code、Codex 和 Cursor 的开源设计方法引擎。一个智能体技能，内置 22 个内部工作流，用于固定设计判断、多种语法、语义化调色板、参考编译和经证据验证的 UI。MIT。· GitHub](https://github.com/bitjaru/styleseed)

StyleSeed 是 bitjaru 开源的 MIT 设计方法引擎，面向 Claude Code、Codex 和 Cursor，通过一个注册技能承载 22 个内部工作流，用 74 条工艺规则、设计锁、上下文编译和 0–100 分质量门约束 AI 生成 UI。其核心变化是把规则从一次性提示词升级为“渲染→评分→修订”的强制执行循环，并在 120 个渲染基准单元上将 Codex 与 Claude Code 均提升 5.3 分；目标是在多屏幕、多会话中保持产品设计决策一致，而非宣称达到专家级设计输出。

- 🚀 **一键安装**：运行 `npx -y skills add bitjaru/styleseed -a codex claude-code -y --copy` 可将核心技能安装到当前项目的 Codex 与 Claude Code；仅注册 `styleseed` 入口，由其按请求选择 22 个内部工作流。Cursor 可复制 `engine/.cursorrules`，其他代理走交互式安装或 `llms.txt` 的便携路线。
- 🧩 **设计锁与上下文编译**：`/styleseed setup` 或 `$styleseed setup` 将皮肤、主色、字体、圆角与动效写入根目录 `STYLESEED.md`；`resolve` 再把当前锁、语法、适配器、品牌配方等编译成 `.styleseed/effective-rules.md` 小包和源哈希清单，同样设置会生成同样且可校验的规则包，避免每屏重复加载 220KB 手册。
- 🎯 **评分门禁**：内置 74 条工艺规则和 0–100 分评分门，要求代理在展示前把低于 80 分的界面修订到位；检查项包括未选择的默认强调色、把 emoji 当 UI 图标、图标芯片陈词、同权重卡片掩盖优先级、意外纯黑背景、超出比例尺的字号以及组件硬编码十六进制颜色。工作流必须实际调用，单独 markdown 文件不能阻止交付，80 分也不等于专家验收。
- 📊 **基准证据**：在 120 个渲染基准单元上，强制执行门禁使 Codex 和 Claude Code 均提升 5.3 分；仅提供原始规则时结果不一致，Codex 为 +1.6，Claude Code 为 −3.7。这支持 StyleSeed 采用渲染、评分、再修订循环，而不是只做提示词堆叠。
- 🎨 **调色与品牌形态**：生成式调色引擎从任意主色生成 OKLCH 色阶、语义角色、对比度证据和 CSS token；维护 8 套调色配方与 9 套品牌配方，后者会改变容器、圆角、层级、导航、控件、密度、响应式行为和动效，而非只换色。内置 Toss、Stripe、Linear、Notion、Raycast、Arc、Vercel 等 7 套皮肤，另有 58+ 来自 `awesome-design-md` 的皮肤。
- 🧭 **参考与工作室流程**：`studio` 覆盖角色化参考、三个方向、人工选择、交互与媒体计划、可运行原型和视觉证据；`reference` 可将截图、URL、Figma 或现有 UI 编译成带证据与置信度的项目语法；`dial`、`restyle`、`build`、`verify` 等流程分别处理确定性调参、命名风格切换、完整构建循环和渲染后视觉门禁。
- ⚙️ **组件与动效**：引擎提供 48 个 React 组件，包括 32 个原语和 16 个仪表盘模式；动效系统包含 Spring、Silk、Snap、Float、Pulse 五个种子及 `toggle-flip`、`tilt-3d`、`reveal-blur` 等关键词动作，全部自动尊重 `prefers-reduced-motion`。动效按表面限定，仪表盘优先响应性，营销页可选叙事型滚动效果。
- 🛡️ **范围与限制**：核心包不包含可选的 `/ss-learn` 学习扩展，该扩展仅位于 `extensions/learning/`，需人工请求捕获并经过独立证明，且被明确称为护栏而非匿名化保证；`.codex-plugin/plugin.json` 目前仅用于本地测试，公开目录发布尚未验证。公开可移植安装路径仍是 `npx skills add bitjaru/styleseed`。
- 🔄 **升级与迁移**：已有 23 技能安装可按原渠道重装后要求 StyleSeed 合并旧技能条目；更新流程会校验新统一载荷，仅把未修改的旧 `ss-*` 目录归档到技能发现路径之外，修改过的副本保留待审，升级后需重启代理会话。应使用 `$styleseed build` 或 `/styleseed build` 替代旧 `ss-build`，`ss-update` 会比较 `engineRevision`、`.styleseed/manifest.json` 与发布修订；固定评估可使用 `v5.0.0` 发布归档及其校验和。

### [BagUI – 开源的 shadcn/ui 组件与区块](https://www.bagui.pro/)

这套面向 SaaS 界面的 UI 区块组件覆盖常见页面结构与内容模块，帮助团队快速搭建美观的 SaaS 界面，并将指标、表格、活动数据等直接接入现有数据源。

- 🎨 **组件定位**：提供构建美观 SaaS 界面的基础区块，面向需要快速搭建产品界面的团队与开发者。
- 🧭 **入口与导航**：包含 Hero sections，用于呈现标题、证明点和明确行动；Navigation bars 确保菜单在不同屏幕尺寸下保持清晰。
- 📊 **数据展示**：Dashboards 提供指标、表格和活动信息，可直接接入现有数据。
- 💬 **内容与转化**：Pricing tables 支持并排比较套餐且无需编写布局；Feature grids 以卡片逐个说明产品功能；Testimonials 将客户评价放在访客做决策的位置。

### [GitHub - hsuanyi-chou/shadcn-ui-expansions: 基于 shadcn-ui 构建的更多组件。 · GitHub](https://github.com/hsuanyi-chou/shadcn-ui-expansions)

shadcn-ui-expansions 是 hsuanyi-chou 维护的 shadcn/ui 扩展组件仓库，提供多选选择器、加载按钮、无限滚动、日期时间选择器等可复制即用的组件及 Rate Limit 库，采用 MIT 许可，支持个人和商业使用。

- 📦 **项目定位**：组件构建在 shadcn/ui 之上，定位为可直接复制粘贴到项目中并按需定制的扩展组件集合，代码归使用者所有。
- 🧩 **组件清单**：包含 Autosize Textarea、Blockquote、Floating Label Input、Heading With Anchor、Infinite Scroll、Loading Button、Magic Back Button、Multiple Selector、Datetime picker、Spinner、Dual Range Slider、Progress With Value、Responsive Modal、Typewriter。
- ⚙️ **附加库**：除 UI 组件外，还提供 Rate Limit 库。
- 🌐 **技术生态**：仓库 Topics 标注 nextjs、react、shadcnui，并提供在线 Demo 站点 shadcnui-expansions.typeart.cc。
- 📊 **社区数据**：项目获得约 1.9k stars、85 forks，当前有 17 个 open issues，累计 409 次提交，采用 MIT License。
- 🛠️ **参与方式**：欢迎通过提交 issue 报告 bug，或通过 pull request 添加新功能、改进体验及修复问题。

### [Bundui：Tailwind CSS 与 shadcn/ui 组件、UI 区块、示例及更多内容](https://bundui.io/)

Bundui 面向使用 Tailwind CSS、React 和 shadcn/ui 的开发者，提供可无缝集成的预构建 UI 组件与区块集合。页面标示共有 98 个 Blocks 和 95 个 Components，覆盖营销、电商、房地产、仪表盘及常见交互场景，目标是减少自定义编码与设计工作，更快交付生产级界面。

- 🚀 **组件集合**：介绍称收录 100+ 个手工制作的 UI 组件，技术栈为 Tailwind CSS、React 和 shadcn/ui，强调美学精度与开发灵活性，并可直接集成到现有项目中。
- 🧩 **Blocks 区块**：提供 98 个预构建的 premium blocks，面向营销、电商、房地产和仪表盘项目；页面列出 Hero Sections 5 个、CTA Sections 4 个、Pricing Sections 3 个、Newsletter Sections 1 个、Testimonials 3 个、Blog Sections 2 个、Team Sections 2 个等类别。
- 🎨 **Components 组件**：提供 95 个基础与交互组件，覆盖 Accordion、Alert Dialog、Avatar、Button、Calendar、Carousel、Chart、Checkbox、Combobox、Command、Data Table、Date Picker、Dialog、Dropdown Menu、Input、Input OTP、Navigation Menu、Pagination、Radio Group、Sidebar、Slider、Tabs、Tooltip 等常见模式；其中 Input 15 个、Avatar 6 个、Pagination 6 个、Radio Group 6 个、Button 4 个、Badge 4 个、Checkbox 4 个、Combobox 4 个。
- 💬 **用户反馈**：评价称该组件系统节省了数周自定义编码和设计工作，并提到无障碍功能、响应式设计、TypeScript 支持、完善的文档、微交互与动画、深色模式以及结账组件等优势；部分用户还表示其表单组件能较好处理复杂数据录入，数据可视化组件兼顾美观与实用性。
- 🧭 **适用场景**：内容显示其适用于营销页、电商结账、房地产、金融仪表盘、医疗健康平台和教育科技产品等场景，用户角色涵盖 CTO、前端与首席开发者、产品负责人、UX 架构师、创业者及非技术创始人。

### [联系Web Tools Weekly](https://webtoolsweekly.com/contact?opt=classifieds)

该页面是 Web Tools Weekly 的广告咨询与联系页面，集中说明广告合作方式、可选的广告位类型、咨询表单字段及一般性联系渠道，并明确表单提交仅用于广告咨询，不构成广告位预订。

- 🏢 **广告咨询入口**：面向希望在 Web Tools Weekly 投放广告的读者，可先在 Advertising Plans 页面查看广告选项并发送消息询问当前档期，也可填写表单讨论方案或预订广告位。
- 📦 **广告方案选项**：表单中的 Ad Plan Desired 提供 Top Ad + Top Text Link、Paid Product Review、Middle Image Ad、Text Link Combo、Classified Listing 和 Ad Swap 六种选择。
- 📝 **咨询表单字段**：表单要求填写 Name、Email Address、URL to Advertise 和 Ad Plan Desired，并提供 Comments / Instructions 用于补充说明。
- ⚠️ **用途与限制**：该表单仅用于广告咨询，提交表单不构成预订；新闻简报的一般咨询或工具提交需通过其他渠道联系。
- 🔗 **其他联系渠道**：一般咨询或提交工具可通过 X 直接私信、Bluesky 聊天，或在订阅后回复 newsletter 邮件。

### [获取失败](https://recs.page/web-tools-weekly?ref_code=e7203316fc&lc=link_campaign_4a0e9a5f3b69&email=<<subscriber@example.com>>)

无法总结：获取内容失败，状态码 403。

### [Tech Productivity | 面向科技专业人士的新闻简报](https://techproductivity.co/)

Tech Productivity 是一份面向技术专业人士、每周一发送的邮件通讯，目前有 3,430 名订阅者，主打精简且信息密度高的内容；页面展示的读者反馈集中称赞其能帮助发现可长期使用的新工具。

- 🗓️ **发行节奏**：邮件每周一发送一封，面向技术专业人士；页面标注已有 3,430 名订阅者，并注明不会发送垃圾邮件。
- 💬 **读者反馈**：多位读者在留言中表示，该通讯简短但价值高，常能从中发现新的实用工具，有人称它是自己每周最期待阅读的邮件之一。
- 🛡️ **订阅与数据说明**：订阅即表示同意接收 Tech Productivity 邮件并接受相关条款，数据将按 EmailOctopus 的隐私政策与条款存储和追踪；表单受 reCAPTCHA 保护，适用 Google 隐私政策与服务条款。

### [内置分析功能的 JavaScript 数据网格 | Lattice Grid](https://www.latticegrid.dev/?utm_source=webtoolsweekly&utm_medium=newsletter&utm_campaign=lg_launch_2026q3&utm_content=text_ad_w35)

Lattice Grid 将数据网格、仪表盘、甘特图、看板、日历、调度器和表单整合进同一产品与同一份实时数据之上，并通过数据路由引擎把单一实时数据流拆分给各个视图。产品在浏览器端提供派生网格、分组比较、数值解释与聚类等分析能力，演示环境使用 5000 条生成的云成本数据，过滤时所有结果都会基于剩余行重新计算。它可直接接入 JavaScript、React、Vue、Svelte、Angular、Web Component、htmx 和 Python 等栈；商业授权为每域名 $1,000，包含不限开发者数量和一年支持，localhost 上免费使用。

- 📦 **一体化套件**：数据网格、仪表盘、甘特图、看板、日历、调度器和表单共用同一份实时数据，每个视图都是运行中的组件；一个许可证覆盖全部模块。
- 🧩 **数据路由引擎**：订单、发货和事件进入同一实时流后，只需让一个 router 指向该数据流并按记录类型分区，每个网格和图表就只接收属于自己的分片并实时更新，无需为每个面板单独建立连接。
- 🔍 **浏览器端分析**：支持从现有行派生新网格（如按服务汇总成本）、选择两个以上服务后自动选择检验并报告 p 值、差值区间和结论、解释某个数值的构成并对各项排序、按成本和变化为每行赋予 Segment 聚类；过滤网格后，所有结果都会基于剩余行重新计算。
- 🔄 **多视图联动**：在看板移动卡片会改回对应行，日历可对日期列拖拽重排，调度器把人员和机器分配到工作并标记过度分配，表单、记录编辑器和应用外壳都操作同一份数据。
- 🎨 **仪表盘构建**：KPI 卡片、图表和地图可直接基于已有行构建，既能在 Designer 中搭建，也能用代码创建。
- 🔗 **多技术栈接入**：提供 JavaScript（`createGrid`）、React（`createLatticeGrid`）、Vue（`createLatticeVue`）、Svelte（`Grid.svelte`）、Angular（`LatticeGridComponent`、`provideLattice`）、Web Component、htmx（在表格上标注 `data-lattice-grid`）和 Python（`lattice_grid_dash`）的接入方式。
- 🔑 **授权与使用限制**：每个域名 $1,000，包含不限开发者数量和一年支持；localhost 上无需密钥、无时间限制即可使用完整网格；staging、preview 或 CI 环境可使用带小水印的完整版本；个人、教学或开源项目可申请非商业密钥，无水印，限一个域名、六个月且可续期。

### [获取失败](https://recs.page/web-tools-weekly?ref_code=fde5b5c207&lc=link_campaign_24165f0d883f&email=<<subscriber@example.com>>)

无法总结：获取内容失败，状态码 403。

### [错误](https://recs.page/web-tools-weekly?ref_code=1fb93bdda8&lc=link_campaign_e05498137566&email=<<subscriber@example.com>>)

无法总结：获取内容时出错 - HTTPSConnectionPool(host='recs.page', port=443): Max retries exceeded with url: /web-tools-weekly?ref_code=1fb93bdda8&lc=link_campaign_e05498137566&email=%3C%3Csubscriber@example.com%3E%3E (Caused by SSLError(SSLEOFError(8, '[SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1010)')))

### [获取失败](https://recs.page/web-tools-weekly?ref_code=83b3d45872&lc=link_campaign_5be03b8d3cc6&email=<<subscriber@example.com>>)

无法总结：获取内容失败，状态码 403。

### [获取失败](https://recs.page/web-tools-weekly?ref_code=baac0cf2bb&lc=link_campaign_45fe0dda1b4b&email=<<subscriber@example.com>>)

无法总结：获取内容失败，状态码 403。

### [X](https://x.com/vonixskulls/status/1737686737600516459)

提供的正文并非技术文章，而是 x.com 在浏览器禁用 JavaScript 时显示的提示页面。页面要求启用 JavaScript 或切换到受支持浏览器，并列出帮助中心及政策页脚链接，未包含可整理的技术发布、版本或机制信息。

- ⚠️ **页面性质**：x.com 检测到当前浏览器禁用了 JavaScript，并提示用户无法继续使用该网站。
- 🧩 **解决方式**：页面建议启用 JavaScript，或改用受支持的浏览器继续访问。
- 📚 **支持信息**：受支持浏览器列表可在 Help Center 中查看。
- 📝 **页脚信息**：页面包含 Terms of Service、Privacy Policy、Cookie Policy、Imprint、Ads Info 等链接，以及 © 2026 X Corp. 版权声明。
- 🔍 **内容判断**：正文没有技术文章内容，也没有可提炼的产品、版本、功能或数据信息。

### [HackerTV](https://hackertv.org/)

HackerTV 提供仿 HN-1986 电视机界面的观看入口，用户按 TURN ON 后可通过 YouTube 播放节目；界面同时显示 NOW/NEXT 节目信息、画面与静音等电视控件，并给出遥控器式键盘映射。由于节目时长在获取 YouTube 元数据前只能估算，部分节目可能提前进入 please stand by 状态或被截断。

- 🚀 **启动观看**：HackerTV 界面按 TURN ON 开始观看，并提供 Watch on YouTube 入口。
- ⚠️ **时长估算限制**：NOW/NEXT 的节目时长在 YouTube metadata 获取前为估算值，部分节目可能提前显示 please stand by 或被截断。
- ⚙️ **键盘遥控映射**：支持 ↑/↓ 换台、0-9 调台、G 打开 guide、F 切换 picture、M 静音、C 字幕、I 信息、T theater、双击屏幕全屏、P 电源。
- 🎨 **电视界面控件**：界面包含 CH、GUIDE、PICTURE、MUTE、THEATER、FULLSCR、INFO、CC、POWER 等电视机控制项，并显示当前画面状态 CLEAN。

### [Web Tools Weekly | 面向网页开发者的每周通讯](https://webtoolsweekly.com/)

Web Tools Weekly 是面向 Web 开发者的每周邮件周刊，页面通过订阅表单和读者评价介绍其内容与价值：每周整理新的 Web 工具、库以及 JavaScript 技巧，帮助前端开发者保持技术更新，并通过隐私政策说明数据收集与使用方式。

- 🗓️ **订阅方式**：读者可通过页面表单订阅，每周收到一封邮件，页面说明无垃圾邮件，并提供隐私政策说明数据收集与使用。
- 🧩 **内容重点**：周刊面向 Web 开发者，重点介绍新的 Web 工具和库，并附带每期 JavaScript 技巧。
- 🎯 **目标读者**：主要服务前端开发者，帮助其发现可日常使用的新工具并跟上 Web 工具与库的更新。
- 💬 **读者反馈**：页面收录多封邮件和社交媒体评价，读者提到长期订阅、每周阅读，并因周刊发现常用工具或获得 JS 技巧。

### [X](https://x.com/LouisLazaris)

提供的正文并非技术文章，而是 x.com 浏览器提示页：检测到 JavaScript 被禁用后，请求启用 JavaScript 或改用受支持的浏览器以继续使用 x.com，因此没有可供整理的产品发布、机制变化或技术细节。

- ⚠️ **正文不可用**：所提供内容为 x.com 的 JavaScript 检测提示页，未包含任何技术周刊所需的文章正文或事件信息。
- 🌐 **访问条件**：页面提示需启用 JavaScript 或切换到受支持的浏览器，并指向帮助中心查看支持浏览器列表，其余仅列出服务条款、隐私政策、Cookie 政策、Imprint、Ads Info 及版权信息。
