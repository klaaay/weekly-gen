# [Issue #771: The story of frontend development in 2026 — Frontend Focus](https://frontendfoc.us/issues/771)

### [适用于任意规模时序工作负载的 Postgres。| Tiger Data](https://www.tigerdata.com/go/trial?utm_source=content-syndication&utm_medium=referral&utm_campaign=frontend-focus-newsletter&utm_content=primary-spinner-1216)

Tiger Data 的 Tiger Cloud 定位为面向任意规模时序工作负载的 Postgres 服务，原文以单个服务达到每天 3 万亿条指标、3PB 数据和 1 千万亿个数据点，展示其规模能力，并围绕弹性扩展、计算与存储解耦、高可用、企业合规、可观测性、生态集成和快速交付构建完整能力组合，主要面向 IoT 等时序场景。

- 🚀 **产品定位**：Tiger Cloud 面向任意规模的时序工作负载，原文称单个 Tiger Cloud 服务可承载每天 3 万亿条指标、3PB 数据和 1 千万亿个数据点。
- 🧩 **读写与存储扩展**：通过最多 10 个节点的副本集分离读写，并支持 SSD/S3 分层存储，以实现近乎无限且成本更低的存储容量。
- ⚙️ **计算存储解耦**：计算与存储分离，可分别独立扩展，从而降低成本并优化性能，同时避免为闲置容量付费。
- 🔄 **高可用**：提供多可用区集群、自动故障转移、时间点恢复和跨区域备份。
- 🛡️ **企业合规与安全**：支持 SOC 2、HIPAA 和 GDPR 合规，提供始终加密、SSO 集成、RBAC 和审计日志。
- 📊 **可观测性**：通过查询下钻和仪表盘查看性能与错误，并可将指标发送到 CloudWatch、Datadog 和 Prometheus。
- ⚡ **快速交付**：可在数分钟内创建数据库，并通过 SQL、CLI、Terraform、Cursor 或 Claude Code 进行管理。
- 🌐 **生态集成**：可与偏好的云服务商以及更广泛的 Postgres 生态集成。
- 🏢 **企业支持**：提供合同化正常运行时间 SLA、区域数据隔离、企业级合规认证，以及由全球 Postgres 专家提供的 24/7 支持和有保障的企业响应时间。
- 🎯 **新用户优惠**：新账户可获得 1000 美元额度，有效期 30 天，无需信用卡。

### [过了这么久，我终于能删掉的字节](https://remysharp.com/2026/01/13/bytes-i-can-delete-after-all-this-time)

一位长期从事后端与 API 开发的工程师在 2026 年 1 月 13 日发布的短文中，回顾了这几年积累的前端技巧，发现不少已可被现代 CSS、JavaScript 和图片格式能力替代，于是列出一份可以放心删除旧代码的清单：从取整黑魔法到 margin 拼间距、双击与触摸事件处理等，都有更简洁清晰的写法。

- 🐛 **过时技巧可删除**：用 `~~1.4 === 1` 或 `float | 0` 取整的 JavaScript 性能技巧，如今并不比可读性更好的 `Math.floor(1.4)` 更快。
- 🎨 **CSS 布局与排版简化**：`text-underline-offset: 12px` 可直接控制下划线距离；flexbox 中使用 `gap` 后不再需要用 margin 拼间距；`clamp(min, variable, max)` 可用于响应式取值，作者在 FFConf 2025 的 CSS 中大量使用。
- 🧩 **原生的 CSS 嵌套**：选择器支持嵌套，并可在其中嵌套媒体查询，例如在 `h1` 内写 `@media (min-width: 600px)` 调整 `font-size`，无需重复写选择器。
- 💬 **自动本地化的引号**：`content: open-quote` 能根据语言环境自动生成本地化引号，`q` 标签默认已具备这一行为，这条来自 Stefan Judis 的发现。
- ⚡ **指针事件取代旧事件**：pointer events 已大幅改进，可用来替代过去的双击与触摸事件处理组合；作者也提醒，从实际经验看它仍不是 100% 完美。
- 📦 **AVIF 图片已可放心使用**：AVIF 支持已相当完善，相比 JPEG 能轻松节省约 50% 文件体积；作者常用 `avifenc -q 50` 批量转换，例如用 `xargs -P 8` 并行处理目录下的 JPG。

### [CSS大扩张 | Butler's Log](https://blog.gitbutler.com/the-great-css-expansion)

这篇文章梳理 CSS 平台正在补齐的一批原生能力：锚点定位、Popover、dialog、滚动驱动动画、视图过渡、可定制 select、focusgroup、Grid Lanes、field-sizing、scroll-state 查询和 CSS if() 等，目标是替代此前依赖 Floating UI、Popper、Radix/Headless UI、GSAP ScrollTrigger、Motion、react-select 等 JavaScript 库的 UI 模式；文中按 min+gzip 估算 16 个库合计约 322 kB，并讨论浏览器支持进度、可减少的包体与主线程开销，以及拖放和 overlay 滚动条仍未解决。

- 🎯 **主题与规模**：文章称 CSS 正以首类平台原语取代长期由 JS 处理的浮层定位、模态、滚动动画、页面过渡和表单控件；按 Bundlephobia 的 min+gzip 数据，16 个被替代库合计约 322 kB，典型内容应用保守可删约 44 kB，设计系统型 SPA 激进可删约 146 kB。
- 🧩 **锚点定位**：CSS Anchor Positioning 通过 `anchor-name`、`position-anchor`、`anchor()` 和 `position-try` 让浏览器处理浮层相对触发元素的位置计算、滚动与缩放跟随和溢出回退，替代 Floating UI、Popper、tippy.js 等；Chrome 125 已全面实现，Firefox 与 Safari 部分实现，`position-try`、`position-visibility` 等仍在推进。
- 🧩 **Popover API**：`popover` 与 `popovertarget` 以声明式 HTML 提供显示隐藏、点击外部关闭、Escape、`::backdrop`、焦点管理和 top layer，无需 JS；已 Baseline，适合 tooltip、菜单、toast 等非模态浮层，但不替代模态 dialog。
- 🧩 **Dialog 元素**：原生 `<dialog>` 配合 `.showModal()` 与 `::backdrop` 提供模态焦点陷阱、背景不可交互和滚动锁，Baseline 自 2022 起；可替代 Radix Dialog 与 focus-trap，而 popover 不阻断背景、dialog 无 light dismiss。
- ⚡ **滚动驱动动画**：`animation-timeline: scroll()` 与 `view()` 把 CSS 动画直接绑定滚动进度，可用 `animation-range` 限定区间，并在合成器线程运行；Chrome 已发布，Firefox 进行中，生产环境可加 JS 回退，替代 GSAP ScrollTrigger 与 Motion 的 useScroll/useTransform。
- 🎨 **视图过渡**：View Transitions API 通过 `document.startViewTransition()` 捕获前后 DOM 状态并交叉淡入，跨文档导航可用 `@view-transition { navigation: auto; }`，命名过渡可让元素跨页面变形；Chrome 已发布，Safari 与 Firefox 路线图推进中，替代 react-transition-group 和 Motion 页面过渡。
- 🎨 **可定制 select**：Customizable Select 提案让 `<select>` 通过 `appearance: base-select` 与 `::picker(select)` 支持按钮、下拉容器和 `<option>` 的 CSS 定制，甚至允许 option 内任意 HTML；Chrome 已有 flag 后初始实现，规范仍在演进，目标替代 react-select、Radix Select 与 downshift。
- 🧩 **Focus Group**：`focusgroup` HTML 属性由 Open UI 提出，可为 toolbar、tablist、radio group、menu 等复合控件声明式提供方向键导航，支持 `inline`/`block`、`wrap`、`no-memory` 及嵌套组；目前是非活跃提案，尚无浏览器发布，Scoped Focusgroup Explainer 正推动实现。
- 📦 **Grid Lanes**：CSS Masonry 提案使用 `grid-template-rows: masonry` 及列变体让浏览器自动填充不等高条目，替代 masonry-layout、isotope-layout；提案已更名为 Grid Lanes 并留在 CSS Grid 规范内，Firefox 有 flag 实验实现，Chrome 与 Firefox 推进中但尚无正式发布。
- 🔧 **Field Sizing**：`field-sizing: content` 让 `<textarea>` 和 `<input>` 随内容自动增长，取代通过 input 监听和 scrollHeight 调整高度的 JS；Chrome 于 2024 年发布。
- 🔄 **Scroll State Queries**：CSS scroll-state 查询在 Chrome 133 发布，把 `stuck`、`snapped`、`scrollable` 三种浏览器管理的滚动状态暴露给 CSS，替代 IntersectionObserver 哨兵、scrollsnapchange 监听和滚动阴影与回顶按钮的 JS；Firefox 与 Safari 支持进行中。
- 🔮 **原生 CSS if()**：即将到来的 `if()` 函数支持真正条件化的 CSS 值，如 `if(style(--variant: primary): blue; else: gray)`，配合现有 `@container style()` 形成组件级逻辑；实验实现进行中。
- 📊 **性能与维护**：除包体外，JS 还需下载、解析、执行并占用主线程；CSS 在独立线程解析、应用成本更低，原生布局可减少 INP、LCP、CLS 风险，尤其替换 GSAP ScrollTrigger、Masonry.js、Isotope 等主线程库，同时避免 peer dependency 冲突和破坏性大版本。
- ⚠️ **拖放未解决**：原生 HTML 拖放 `draggable`/`ondragover`/`ondrop` 触控支持差、拖拽图像控制有限且跨浏览器不一致，dnd-kit、react-beautiful-dnd、SortableJS 等仍不可替代；目前没有 CSS/HTML 提案将复杂手势、命中测试、拖拽中滚动和无障碍语义声明化。
- ⚠️ **Overlay 滚动条**：`scrollbar-color`、`scrollbar-width` 和 `scrollbar-gutter` 可样式化或预留空间，但不能控制滚动条是否覆盖内容；`scrollbar-style: overlay` 已提交 CSS WG，Microsoft 在 Chromium 加 flag 的 Fluent overlay 支持，但无规范决议和发布实现，Windows 上真正 overlay 行为仍需 JS。

### [为什么没有更多开发者“使用平台”？| Read the Tea Leaves](https://nolanlawson.com/2026/10/03/why-dont-more-developers-use-the-platform/)

Nolan Lawson 撰文反思「use the platform」口号，指出尽管浏览器原生能力通常更快、可用性和可访问性更好，开发者仍因历史兼容包袱、生态熟悉度、文档体验、自建代码的乐趣与学习价值、对平台机制了解不足等原因而偏好自建方案。文章还以 CSS 与 ClickHouse 为例说明重复造轮子的代价，并讨论 AI 编程可能放大或缓解这一现象。

- 🧩 **核心论点**：作者认同浏览器原生方案在性能与可用性上的优势，但主张理解平台怀疑者的动机，而不是只重复口号。
- 🗓️ **历史背景**：浏览器长期落后于 jQuery 等生态方案，IE6 等旧浏览器也拖慢了新 API 的采用；如今多数浏览器已常青化，Safari 约每年更新 7 次，但直到 2020 年前后 Web 仍相当割裂。
- 🔍 **生态惯性**：开发者习惯在 npm 或 React 生态中找组件，第三方库还填补了框架使用习惯与底层平台 API 之间的空白；例如虚拟列表库可用原生 DOM 追求性能，再向 React 新手暴露更易理解的高层接口。
- 📚 **文档体验**：npm 包常有详细 README、教程和截图，而平台文档曾分散在博客、StackOverflow 和 CSS Tricks，且常推荐 jQuery、GreenSock 等库；作者以 Dragula 与 MDN 拖放页面作对比。
- 💡 **自建动机**：对部分开发者而言，自建更有趣、更易推理，并会产生「宜家效应」；例如实现弹窗需处理 `position:absolute`、`z-index`、背景滚动、`Esc` 关闭、焦点陷阱和焦点归还，但这类过程也能让人深入理解平台。
- ⚙️ **学习路径**：许多平台倡导者曾是 polyfill、shim 和库的作者；作者在 PouchDB 中处理 `IndexedDB`、`WebSQL` 等存储 API 的经历，最终让他有信心参与 W3C 标准会议并直接修改 `IndexedDB` 规范。
- ⚠️ **认知盲区**：自建也可能源于不了解平台：CSS 的清除浮动、浮动、`min-width: 0` 等技巧并不直观，行截断、textarea 调整大小和隐藏滚动条曾缺少简单方案，开发者便倾向用熟悉的 JavaScript 命令式实现。
- 📊 **跨平台例证**：作者与同事曾在 ClickHouse 列中存大型 JSON 时分别自建压缩方案和外部键值存储，后来发现 ClickHouse 会自动压缩，且列式存储跨行压缩效果更好；这凸显阅读文档和基准测试的重要性。
- 🔮 **AI 影响**：乐观看法是 LLM 熟悉平台 API，可选出更快的原生方案并通过严格测试和基准验证，弱化宜家效应；悲观看法是模型爱重复造代码，开发者测试不足就提交初稿，导致过度设计和更多非平台惯用代码，作者两种现象都遇到过。

### [- YouTube](https://www.youtube.com/watch?v=2JztBKcTULU)

提供的正文仅为 YouTube 页面页脚导航，未包含可摘编的技术新闻或产品更新；可见内容集中在新闻中心、版权、联络我们、创作者、刊登广告、开发人员、条款、私隐、政策及安全、YouTube 的运作方式与测试新功能等入口，并附有 © 2026 Google LLC 版权信息。

- 🧭 **页面结构**：正文为 YouTube 网站页脚导航，不包含文章正文或具体技术内容。
- 🔗 **站点入口**：列出新闻中心、版权、联络我们、创作者、刊登广告、开发人员等入口。
- 🛡️ **政策与条款**：提供条款、私隐、政策及安全、YouTube 的运作方式等信息入口。
- 🧪 **新功能测试**：提供「测试新功能」入口，但未说明具体测试项目、范围或时间。
- 🏢 **版权信息**：标注 © 2026 Google LLC，未提供其他公司或版本信息。

### [CSS Wrapped 2026 | 博客 | Chrome for Developers](https://developer.chrome.com/blog/css-wrapped-2026)

Chrome DevRel 团队与 Handy 发布第四届年度 CSS Wrapped 2026，集中盘点了 2026 年在 Chrome 中推出的 33 项 CSS、HTML 与 UI 改进，并按五大主题进行归类。该盘点提供了代码片段、实时交互演示和深入文章，展示了现代 Web 平台在 UI 组件、动态交互、排版布局、CSS 生产力以及下一代 API 方面的演进。

- 🚀 **年度发布**：CSS Wrapped 2026 是第四届年度盘点，由 Chrome DevRel 团队与 Handy 呈现，聚焦 2026 年在 Chrome 中推出的 CSS、HTML 和 UI 改进。
- 📈 **规模增长**：收录重点从 CSS Wrapped 2024 的 17 项、2025 的 22 项增至 2026 的 33 项，且仍只是已发布特性中的精选。
- 🧩 **五大分类**：内容分为 Foundational UI Components、Dynamic Interactions、Layout and Typography、CSS Productivity、Evolving & Next-Gen APIs，覆盖表单控件、声明式交互、滚动驱动效果、排版布局、CSS 表现力及新一代 API。
- 🔍 **体验入口**：文章为 33 项特性提供代码片段、实时交互演示和深入文章，可访问 `chrome.dev/css-wrapped-2026` 查看完整交互体验。
- 🎯 **目标价值**：这些特性帮助开发者构建更丰富、更快速、更无障碍的 Web 体验，并通过现代平台能力减少对 JavaScript 和自定义方案的依赖。

### [宣布 Interop 2026 | WebKit](https://webkit.org/blog/17818/announcing-interop-2026/)

Interop 2026 于 2026 年 2 月 12 日宣布，是 Interop Project 连续第五年推进跨浏览器互操作性，由 Google、Igalia、Microsoft 和 Mozilla 共同参与。项目通过 Web Platform Tests 自动测试衡量浏览器是否符合官方标准，今年覆盖 20 个重点领域（15 个全新、5 个延续自 Interop 2025），并设有 4 个调查方向。Safari 已率先实现 contrast-color()、Media pseudo-classes、shape() 和 Scoped Custom Element Registries 等功能，并将重点补充高级 attr()、IndexedDB 的 getAllRecords()、WebTransport 和 Wasm 的 JSPI，这四项占 2026 年得分的 20%。

- 🎯 **项目范围**：Interop 2026 共设 20 个重点领域，其中 15 个为全新、5 个延续自 Interop 2025，所有功能以是否完全符合官方规范、并通过 Web Platform Tests 的自动化测试来评判。
- 🚀 **Safari 现状与目标**：Safari 是首个发布 contrast-color()、Media pseudo-classes、shape() 和 Scoped Custom Element Registries 的浏览器，并已支持 Anchor Positioning、Style Queries、Custom Highlights、Scroll Snap、View Transitions；接下来将重点补齐高级 attr()、IndexedDB getAllRecords()、WebTransport 和 Wasm JSPI，这四项合计占 20% 得分。
- 🧩 **Anchor positioning**：该领域延续自 Interop 2025，用于让元素相对其他元素定位；今年重点是澄清规范、修复测试问题，并提升这一布局特性的可靠性。
- 🧩 **Advanced attr()**：attr() 原本仅用于 content 属性，高级用法将其扩展到所有 CSS 属性并支持类型转换，可把 HTML 属性值当作颜色、长度、角度等数据类型使用；规范中的安全顾虑已解决，各浏览器厂商希望以良好互操作性发布这一能力。
- 🧩 **Container style queries**：样式查询根据容器上自定义属性的值条件应用样式，例如 `@container style(--theme: dark)`，可响应主题、状态标志等上下文数据，Safari 18.0 等已开始支持。
- 🎨 **contrast-color()**：该 CSS 函数直接返回黑色或白色中与给定颜色对比度更高者，让设计系统无需手动穷举配色组合；Safari 与 Firefox 均在 2025 年发布支持，但原文强调它并不能解决所有无障碍问题。
- ⚙️ **CSS Zoom**：zoom 会缩放元素及其内容并参与布局计算，与仅影响视觉的 `transform: scale()` 不同；它曾长期作为非标准属性存在，现已标准化并在 Interop 2026 中继续处理边缘情况与布局交互的不一致。
- 🎨 **Custom Highlights**：CSS Custom Highlight API 允许在 JavaScript 中创建文本范围并用 `::highlight()` 伪元素样式化，无需改动 DOM，适用于页内搜索高亮、代码语法高亮和协同编辑光标；`::target-text` 则样式化文本片段链接跳转到的文本。
- 🔄 **Dialog 与 popover 增强**：本领域涵盖三项新增强：`closedby` 属性控制对话框如何被关闭（如点击外部或按 Escape）、`popover="hint"` 创建不会关闭其他自动 popover 的从属浮层（适合工具提示）、`:open` 伪类匹配处于打开状态的 `<dialog>`、`<details>` 和 `<select>`。
- 🌐 **Fetch 上传与范围请求**：`fetch()` 获得三项新能力：以 ReadableStream 作为请求体实现真正的流式上传（需 `duplex: 'half'`）、增强的 FormData 支持多部分上传与响应、以及通过 Range 请求头请求部分内容，用于视频流与断点续传下载。
- 🧠 **IndexedDB getAllRecords()**：新增面向 IDBObjectStore 和 IDBIndex 的 `getAllRecords()`，支持按查询条件分批、逆序读取记录（如 `count: 100, direction: 'prev'`）；Interop 2026 仅统计该方法的测试通过比例，而非全部 IndexedDB 测试。
- 🧩 **Wasm 的 JSPI**：JavaScript Promise Integration API 让期望同步操作的 WebAssembly 代码与 JavaScript 基于 Promise 的异步 API 协同工作，无需重写整个应用，便于把 C、C++ 或 Rust 应用移植到浏览器。
- 🎨 **Media pseudo-classes**：七个 CSS 伪类 `:playing`、`:paused`、`:seeking`、`:buffering`、`:stalled`、`:muted`、`:volume-locked` 可根据音视频播放状态应用样式；与 `:has()` 结合后能基于播放状态为页面任意元素设置样式，减少 JavaScript 同步 UI 状态的需求。
- 🔄 **Navigation API**：该领域延续自 Interop 2025，测试通过率为 92.3%；新增 `precommitHandler` 选项，可在关键资源就绪前推迟导航提交，避免闪烁不完整内容，并配合 `intercept()` 的异步处理流程。
- 🧩 **Scoped custom element registries**：`CustomElementRegistry()` 构造器允许创建作用域注册表，使不同应用区域或不同 shadow root 可为同一标签名定义不同组件，解决多个库定义同一 `<my-button>` 的冲突，适用于微前端和组件库；Safari 26.0 是首个发布该功能的浏览器。
- 🎨 **Scroll-driven Animations**：通过 `animation-timeline: view()` 或 `scroll()` 将 CSS keyframes 动画绑定到滚动进度，无需 JavaScript 即可实现滚动触发的显现、进度指示和视差效果；Safari 26.0 已发布支持。
- 🔧 **Scroll Snap**：该特性已在所有现代浏览器支持多年，但因早期实现与后续规范变更之间不一致，仍存在互操作差距；今年将借助自动化测试查找并修复这些不一致。
- 🧩 **shape()**：`shape()` 函数用于为 `clip-path` 和 `shape-outside` 创建复杂形状，支持 move、line、curve 等路径命令，同时使用基于百分比的坐标以随元素尺寸变化；Safari 18.4 已发布支持。
- 🔄 **View Transitions**：2025 年该领域仅限同文档视图过渡与 `view-transition-class`，Safari 通过率 99.2% 但整体互操作性为 90.8%，因此 2025 年测试被沿用；Interop 2026 扩展纳入跨文档视图过渡，后者已在 Safari 18.2 发布。
- 🧪 **Web Compat**：今年兼容性工作包含三项：让循环模块记录和多个顶层 await 一致工作的 ESM 模块加载、滚动事件相对动画事件的触发顺序，以及对 `user-select` 标准属性而非仅 `-webkit-user-select` 的支持。
- 📊 **WebRTC**：WebRTC 在 Interop 2025 达到 91.6% 通过率后继续作为 2026 年重点领域，目标是修复主规范中长期存在的互操作问题。
- 🌐 **WebTransport**：基于 HTTP/3 提供低延迟双向通信，单连接支持多流，并同时提供不可靠数据报（类似 UDP）和可靠流（类似 TCP）；适合游戏与实时协作等需要比 WebSocket 更强控制、又不想承担 WebRTC 复杂度的场景。
- 🔍 **调查方向**：四个调查领域分别是：延续自 Interop 2024 的无障碍测试（目标是生成一致的浏览器无障碍树）、为 Safari 17.0 已支持的 JPEG XL 开发完整测试套件、自 2025 年启动并聚焦动态视口等移动特性的 Mobile Testing、以及继续修复 WebVTT 测试套件与规范以实现一致的字幕与文本轨道行为。

### [web-platform-tests 仪表板](https://wpt.fyi/interop-2026)

本次请求中没有包含需要整理的文章正文，因此无法生成技术周刊摘要。请补充原文内容后，我会按概述与要点结构输出简体中文摘要。

- ⚠️ **缺少原文**：请求中只有格式要求与示例，未附带文章正文，无法提取事件、版本号或技术细节。
- 📝 **补充方式**：请直接粘贴文章正文或提供可读取的文本内容，并保留原始版本号、API 名称与限制性说明。

### [CSS的未来 ✨ • Josh W. Comeau](https://www.joshwcomeau.com/css/interop-2027/)

Interop 2027 正在规划中，Mozilla 建立排序系统供开发者投票以决定明年纳入互操作性项目的特性；文章以 Interop 在 Subgrid 等焦点领域一年内接近全浏览器支持的成功为背景，列出作者投票的 10 项 CSS 提案，展示未来一年可能普及的 CSS 能力及当前可用的渐进增强方式。截至 2026 年 12 月，文中多数特性已在 Chrome 155 和 Edge 154 实现，但 Firefox 157 与 Safari 27 尚未支持；`inherit()` 尚无浏览器实现。

- 🧩 **CSS 函数**：提案引入 `@function` 定义可复用函数、用 `result` 返回，支持参数默认值并在属性中调用；示例包括 `--gradient-to-transparent()` 和极坐标转笛卡尔坐标的 `--translate-polar()`。Chromium 已实现。
- 🎨 **corner-shape**：`corner-shape` 在 `border-radius` 基础上提供 `squircle`、`bevel`、`notch`、`scoop` 等连接四边的新方式，并会改变实际 border-box，使边框、轮廓和阴影正确跟随；`bevel` 适合游戏或科幻 UI，可作为渐进增强使用。
- 🛠️ **border-shape**：`border-shape` 是更底层的提案，允许用直线、弧线和贝塞尔曲线自绘边框形状；它同样改变元素实际 border-box，边框、轮廓和阴影会沿形状绘制，并可在不同边框形状间动画。
- 🔗 **锚定容器查询**：Anchor Positioning API 已因 Interop 2026 广泛可用，其 Level 2 新增容器查询，用于判断目标元素是否处于回退位置，例如提示框翻转到锚点下方时可据此调整指向箭头。
- 🧪 **inherit() 函数**：提案中的 `inherit()` 会取出继承值并允许通过 `calc()` 修改，例如 `border-radius: calc(inherit() - 4px)`，用于嵌套圆角等需要调整继承值的场景；目前尚无浏览器实现，作者认为进入 Interop 2027 的可能性不高。
- 🔄 **滚动触发动画**：与滚动驱动动画不同，滚动触发动画在用户滚动到特定位置时启动关键帧动画，再按指定时长正常播放，类似接近传感器；目前需用 JavaScript 的 `IntersectionObserver`，提案希望改用纯 CSS。
- ♿ **阅读流与顺序**：`reading-flow` 可让 Grid 或 Flexbox 的 Tab 顺序跟随视觉顺序，`reading-order` 则提供类似 HTML `tabIndex` 的自定义顺序，解决响应式布局中 DOM 顺序与视觉顺序不一致对辅助技术导航的影响。
- ⚙️ **关键字尺寸动画**：`interpolate-size: allow-keywords` 配合 `calc-size()` 允许在 `auto` 等关键字值之间做动画，典型用途是 `height: 0` 到 `height: auto` 的折叠面板；Chrome 自 2024 年已实现，使用时应将 `transition` 放在 `@supports` 中，避免不支持浏览器出现延迟。
- 🔧 **网格间隙装饰**：gap decorations 提案为 Grid 自身增加类似边框语法的 `rule` 简写，可指定宽度、颜色和样式，并用 `row-rule`、`column-rule` 只画行或列间线；这解决了空网格单元没有元素可加边框的问题，旧方案需背景色、gap 和大量空 DOM 节点。
- 🔍 **滚动状态容器查询**：新增 `container-type: scroll-state` 和 `@container scroll-state(...)`，可查询 `position: sticky` 元素是否处于 `stuck: top` 等状态，也可查询滚动容器是否还能向顶部或底部滚动，用于吸顶头部样式或滚动提示渐变。
- 💡 **渐进增强与投票**：作者认为多数特性今天即可作为渐进增强使用，按历史经验不少会很快广泛可用；在 LLM 训练数据滞后的背景下，开发者仍需掌握现代 CSS，才能指导智能体使用新特性并构建更好的用户体验，同时鼓励开发者参与 Interop 2027 排序投票。

### [- YouTube](https://www.youtube.com/watch?v=uOtxiH3QiPg)

所提供的正文实际是 YouTube 网站的页脚导航与政策链接，并非技术文章，也未包含可摘录的产品发布、技术机制或版本信息，因此无法形成实质性的技术周刊摘要。

- 🧩 **内容性质**：正文由「簡介」「新聞中心」「版權」「聯絡我們」「創作者」「刊登廣告」「開發人員」「條款」「私隱」「政策及安全」「YouTube 的運作方式」「測試新功能」等导航项构成，属于站点页脚而非技术报道。
- 🏢 **版权信息**：仅出现「© 2026 Google LLC」这一权利声明，未附带任何产品、版本或功能说明。
- 🔍 **信息缺口**：原文没有可核实的发布内容、技术机制、数字或示例，无法提炼技术要点；若需摘要，应补充真正的文章正文。

### [谁先发货？](https://patrickbrosset.com:443/lab/who-shipped-first/)

该页面基于 web-features 数据集，按桌面版首个支持版本的发布日期统计 Chromium、Gecko 和 WebKit 谁先发布每个 Web 特性，用于比较各浏览器引擎的创新先后，并提供按支持引擎数量筛选和累计首次发布趋势的视图。

- 🧩 **统计口径**：对每个 Web 特性，以 Chromium（Chrome 和 Edge）、Gecko（Firefox）或 WebKit（Safari）桌面版首个支持版本的发布日期判定谁先发布，仅纳入非 discouraged 特性并使用 web-features 数据集。
- 🗓️ **历史基线**：任何引擎在 2008-12-11 前已支持的特性全部忽略，共 178 项；原因是 Safari 和 Firefox 早于 Chrome 多年，计入它们不能反映谁先创新。
- 🔄 **同月判定**：若最早引擎在同一月发布某特性，则视为协同发布，不把功劳归给任何单一引擎，并在统计中标记为 no one (same month)。
- 📊 **筛选与视图**：可按 All features、至少在 2 个引擎支持、仅 3 个引擎均支持的范围筛选，并查看按引擎划分的首次发布数量及随时间累计的首次发布趋势。
- 🧪 **数据排除**：数据生成于 2026-12-16，另有 32 个特性因首个支持版本仅近似已知（如 ≤79）而被排除。
- 🔍 **结果表格**：结果表格按特性列出 First shipped by 的 anyone、Chromium、Gecko、WebKit、no one (same month) 等归属，并给出三个引擎各自的版本或信息列。

### [支持的框架 | Laravel Cloud](https://laravel.com/cloud/frameworks?utm_source=cooperpress&utm_medium=newsletter&utm_campaign=laravel_launch_dec26&utm_content=frontend_1216)

Cloud 平台集中展示了跨语言框架的托管部署能力：连接代码仓库即可上线，并按框架提供后台 Worker、队列、定时任务、迁移、自动扩缩容与托管数据库；平台同时给出 $5 免费使用额度和文档入口。

- 🚀 **框架覆盖**：平台支持 PHP、Rust、Go、Ruby、Python 以及 Node/Bun/Deno 生态中的 17 种框架，包括 Laravel 系列、Rails、Actix Web、Axum、Django、Express、FastAPI、Flask、Go、Hono、NestJS、Next.js、Nuxt、Symfony 和 TanStack Start。
- 🧩 **Laravel 运行时**：Laravel PHP 开箱即用支持队列、调度器、Octane 和 Reverb；Laravel Rust 将路由、模型、队列与认证编译为单一二进制；Laravel Go 在 Go `net/http` 上提供路由、模型、队列与认证。
- ⚙️ **任务与数据**：Rails 提供后台 Worker 和托管数据库；Django 将迁移作为部署命令并可一键附加 Postgres；Symfony 无需自建服务器即可使用 Messenger Worker、cron 和 Doctrine 迁移；NestJS 配套 Worker 与队列。
- 🛠️ **Rust Web 服务**：Actix Web 支持中间件、会话和上传并从 Git 部署；Axum 基于 Tokio 与 Tower 提供模块化 API，可直接从代码仓库部署。
- ⚡ **扩缩容 API**：Express 提供自动扩缩容和托管数据库；FastAPI 以异步 Python API 搭配自动扩缩容算力；Flask 从首次推送即达生产可用；Go 编译为单一二进制并在自动扩缩容实例上运行；Hono 可在 Node、Bun 或 Deno 上任选运行时，主打轻量快速。
- 🌐 **全栈与 SSR**：Next.js 支持 SSR、ISR 和 API 路由，并在每次部署时设置站点 URL；Nuxt 以零配置构建并服务 Nitro 输出；TanStack Start 提供带服务端函数的全栈 React 并可直接从 Git 部署。
- 🔗 **接入方式**：连接代码仓库后可在数分钟内上线，平台提供文档，新用户可从 $5 免费使用额度起步。

### [WebMCP 现已开放早期预览 | 博客 | Chrome for Developers](https://developer.chrome.com/blog/webmcp-epp)

Chrome for Developers 宣布 WebMCP 进入早期预览，面向早期预览计划参与者开放原型开发。WebMCP 旨在为网站提供标准化方式，向 AI agent 暴露结构化工具，使其能够更快速、可靠和精确地代表用户执行操作，并减少传统原始 DOM 操作带来的歧义。

- 🚀 **早期预览**：WebMCP 目前可用于原型开发，参与者需报名加入早期预览计划，以获取文档、演示和最新 API 更新。
- 🧩 **两类 API**：Declarative API 用于在 HTML 表单中直接定义标准操作；Imperative API 用于需要 JavaScript 执行的复杂、动态交互。
- 🎯 **核心目标**：网站通过定义结构化工具，告知 agent 如何以及在哪里与站点交互，从而构建比原始 DOM actuation 更可靠、更高性能的 agent 工作流。
- 💡 **典型场景**：客户支持中自动填写工单所需的技术细节；电商中查找商品、配置购物选项并完成结账；旅行中搜索、筛选航班并处理预订。
- 🔗 **网站接入价值**：这些 API 充当网站与 agent 之间的桥梁，使网站成为 agent-ready，并让 agent 能代表用户执行预订、提交工单或导航复杂数据等操作。

### [Customizable Select 的黄金法则 | WebKit](https://webkit.org/blog/18117/the-golden-rule-of-customizable-select/)

WebKit 博客介绍了即将随 Safari 27 推出的 Customizable Select 技术：开发者无需 JavaScript 库或大量 div 元素即可完全自定义 select 的外观，同时保留原生控件的键盘导航与无障碍语义。文章强调一条黄金规则：每个 option 都必须提供文本内容或可访问文本属性，否则会同时损害可用性、无障碍支持和渐进增强效果。

- 🚀 **Safari 27 新特性**：Customizable Select 即将登陆 Safari 27，支持自定义箭头、选项布局、色板、图标和完整视觉样式，并且作为内置控件不牺牲键盘导航与无障碍语义。
- 🎯 **黄金规则**：始终为 option 元素提供文本内容或可访问文本属性；图标、色板和插图只能作为选项的补充，不能替代文本。
- ⚠️ **破规的三重后果**：一旦选项只显示视觉元素而无文本或无障碍回退，菜单对所有人都更难用、对无障碍工具完全不可用，并在尚未支持该特性的浏览器中呈现空选项的破损体验。
- 🧩 **无障碍实现方式**：可用 .visually-hidden 类在视觉上隐藏文本但保留在无障碍树中，供屏幕阅读器、盲文显示器和语音识别使用；若用 img 图标，应提供 alt 或 aria-label，或用 alt="" 标记为装饰并由标签承载含义。
- 🔄 **渐进增强与回退**：用 @supports (appearance: base-select) 包裹增强样式，保留纯文本基线；不支持的浏览器会回退到原生 select，但若删除文本换成图标或色板，回退结果将是空白下拉项，CSS 加载失败时同理。
- 💡 **UX 示例**：摄影师画廊站点用建筑、花朵、蜂鸟图标单独表示分类时，用户难以辨认选中项；为每个选项补充文本标签后，选中的状态一目了然，图标仍可保留。

### [用 CSS random() 函数拥抱充满趣味的不完美 — Smashing Magazine](https://www.smashingmagazine.com/2026/10/embracing-playful-imperfection-css-random-function/)

文章围绕 CSS Values and Units Level 5 新增的原生 `random()` 函数展开：它已在 Safari 落地，并随 Chrome 156 推出，Firefox 也有积极信号。作者介绍其语法、步进、缓存键和渐进增强方式，并通过文字微倾斜、程序化弹跳、卡片扇形散开、滚动速度与景深模糊等示例，说明如何在不引入 JavaScript 或大量预处理器生成 CSS 的前提下，为设计系统加入受控的随机不完美；同时强调应避开核心布局，并兼顾屏幕阅读器、键盘焦点和 `prefers-reduced-motion`。

- 🚀 **浏览器落地**：Safari 已率先支持，Chrome/Edge 正随 Chrome 156 推出，Firefox 在标准轨道上有积极信号。由于仍处于铺开阶段，实验性样式应通过 `@supports` 包裹，并保留 `rotate: 0deg` 等基线样式实现渐进增强。
- 🧩 **函数语法**：规范形式为 `random(<random-key>?, <min>, <max>, <step>?)`，当前可按逗号参数使用，例如 `rotate: random(-3deg, 3deg)` 和 `inline-size: random(20px, 80px, 10px)`。最小值和最大值必须使用相同单位，混用长度单位无效，需要借助 `calc()` 解析。
- 🔑 **步进与缓存**：可选的 step 参数会把随机值四舍五入到离散增量，例如 `random(0px, 60px, 15px)` 只产生 0px、15px、30px、45px、60px。缓存键可让同一元素的多个属性共享随机结果；规范中的裸 `--square-size` 会全局共享，需配合 `element-scoped`，如 `--square-size element-scoped`，才能让每张卡独立随机且宽高保持 1:1。
- 🎨 **文字微瑕疵**：把标题拆成字符后，可用随机 `rotate`、`translate` 和 `opacity` 制造轻微倾斜、位移和墨色差异，并在悬停时将字符对齐归位。拆分后的视觉 `span` 应设置 `aria-hidden="true"`，同时为完整单词提供 `aria-label`，避免屏幕阅读器逐字朗读。
- ⚡ **程序化弹跳**：每个字符可用 `element-scoped` 随机生成跳跃高度、倾斜角度、动画时长、负延迟和落地挤压量，再配合 `@keyframes` 形成各自不同的弹跳节奏。负 `animation-delay` 可让页面加载时动画仿佛已运行一段时间，避免字符先静止等待。
- 🎯 **卡片倾斜**：卡片可通过随机 `--tilt` 和 `--shift-y` 获得轻微倾斜与垂直偏移，并用 `calc()` 和 `abs()` 让阴影随倾斜角度变化；悬停或 `:focus-visible` 时恢复水平、抬升并置于顶层，以保留可操作性。
- 🧭 **散射卡组**：卡组示例用 `sibling-index()` 与 `sibling-count()` 计算围绕中心的均匀扇形角度和位移，再用 `random()` 叠加小旋转和位移抖动；`animation-timeline: scroll(root)` 与 `animation-range` 把展开和阴影变化绑定到滚动进度，悬停卡片会放大并置顶。
- 🌐 **滚动与景深**：横向文本行可用 `random(15%, 44%)` 为每行生成不同滚动位移速度，并用 `calc(pow(-1, sibling-index()))` 交替方向；随机 `blur()`、`opacity` 和 `scale` 可模拟浅景深，悬停或聚焦时再清晰对焦。
- ✅ **使用边界**：随机性适合装饰性 UI 的细微不完美、环境动画解同步、生成式背景、编辑排版，以及在数学结构上叠加少量随机偏移。不应随机化核心网格、表单宽度、容器内边距、正文排版或交互目标；倾斜的小按钮和链接必须在悬停与聚焦时复位。
- ♿ **无障碍降级**：使用动画时应通过 `prefers-reduced-motion: reduce` 禁用动画并将 `rotate`、`translate` 归零，也可进一步展平随机角度，减少滚动时可能引起的不适。设计可以有趣，但不能以牺牲无障碍为代价。
- 🔮 **未来函数**：规范还定义了 `random-item()`，可从预定义 token 或关键字列表中随机选择，例如从调色板中随机选取背景色；该函数目前尚无浏览器支持，但适合未来与设计 token 结合。

### [JPEG XL 与 AVIF 在网页使用场景下的对比 - JakeArchibald.com](https://jakearchibald.com/2026/jpeg-xl-vs-avif/)

文章在 JPEG XL 已进入所有主流浏览器的背景下，基于 2024 MacBook Pro（M4 Pro）和多类图像，对 AVIF、JPEG XL（libjxl 与 jixel 两个编码器）及 WebP 的压缩率、编解码性能、渐进渲染、HDR、无损和动画等 Web 用例做系统比较。结论是当前 Web 有损场景应默认使用 AVIF 4:4:4，照片、截图、插画和透明图通常更小且编解码更均衡；JPEG XL 在无损、JPEG 无损转码和少数离群图像上有优势，jixel 的竞争推动了进步，但透明通道、质量指标和部分设置仍有明显局限。

- 🧪 **基准设置**：测试使用 `avifenc` 1.4.2、`libjxl` 0.12.0 的 `cjxl`、`jixel` 0.4.2（git `f487299`）和 `cwebp` 1.6.0，多数图像缩放到 1598 像素宽；质量用 SSIMULACRA2 与 ColorVideoVDP 评价，HDR 图像使用实验性 HDR SSIMULACRA2 模式，因此不能与普通 SSIMULACRA2 分数直接比较。
- 📦 **有损照片**：对 Web 有损照片，AVIF 几乎总是更小。默认 effort 下最佳 JPEG XL 通常比等效 AVIF 大 15-25%，最大 effort 下差距收窄到 6-20%；F1 图在 SSIMULACRA2 约 70 时 AVIF 为 41.4 kB，`libjxl` 为 58.4 kB（+41%），`jixel` 为 46.6 kB（+12%）。离群图 weasel 中 JPEG XL 反而可小 12-27%。
- 🧩 **编码器差异**：`jixel` 通常比 `libjxl` 生成更小文件，但在细节丰富的透明图像上例外；部分案例中 `jixel` 似乎针对指标优化，视觉结果明显更差，例如 F1 低质量下的噪点和插画色块。`libjxl` 提高 effort 往往收益很小，甚至可能产生更大文件。
- 🎨 **截图插画**：对截图和插画，AVIF 明显优于 JPEG XL：默认 effort 下 JPEG XL 大 30-90%，最大 effort 下仍大 20-70%。截图示例在 SSIMULACRA2 约 80 时 AVIF 为 20.7 kB，`libjxl` 为 34.1 kB（+65%），`jixel` 为 25.4 kB（+23%）；有损 AVIF 已能很好处理这类图像，除非要求位精确，否则不必使用无损格式。
- 🛡️ **透明图像**：含透明度图像中 AVIF 优势很大：`libjxl` 默认 effort 大 31-44%，最大 effort 大 61-70%；`jixel` 始终无损编码 alpha，文件可达 AVIF 的 2-3 倍。`libjxl` 默认也无损编码 alpha，基准测试把其 alpha 质量设为与主图像相同；SSIMULACRA2 会把完全透明像素视为完美，导致分数偏高。
- ⚡ **编解码性能**：计入文件大小后，AVIF 通常编码更快、内存更少；`jixel` 默认设置比 AVIF 快，但文件明显更大。解码方面 AVIF 通常更快，JPEG XL 在中高质量下耗时约为 AVIF 的 2-3 倍，极高质量下差距收窄，Chrome 中有时可反超；Safari 的 JPEG XL 解码器通常最慢。
- 🔄 **努力级别**：AVIF 提高 effort 值得：`s5` 约以 3 倍编码时间换取约 10% 更小文件，`s0` 则非常耗时。`jixel` 提高到 `slow` 值得，`slow` 比默认 `fast` 小 9-13% 但耗时约 3.7 倍；`extraslow` 再小 3-8%，却比 `slow` 慢约 8 倍、内存约 9 倍。`libjxl` 的最大 effort 基本不值得，耗时约 18 倍而质量改进极小。
- 🎯 **色度采样**：AVIF 的 4:2:0 不应作为默认：它很少显著减小文件，且更难达到高质量，只是编码和解码略快、内存略低。截图在 SSIMULACRA2 70 以上时 4:2:0 可小 7-18%，但透明图会大 4-27% 且难以超过约 79 分；没有时间逐一比较时建议保持 4:4:4。
- ✅ **质量稳定性**：三个编码器的质量设置总体可靠。单一质量值在不同图像上的 SSIMULACRA2 分数会有波动，但 AVIF、`libjxl` 和 `jixel` 往往对同一图像同向变化，例如 weasel 都偏低、截图都偏高；样本虽小，作者未发现使用单一质量设置存在明显风险。
- 🔍 **渐进 JPEG XL**：渐进式 JPEG XL 在高 effort 下几乎免费：`libjxl` 渐进文件反而小 6-10%，默认 effort 下编码更快、内存更少；`jixel` 的 progressive DC 在默认 `fast` 下文件大 12%，在 `extraslow` 下小 10%。Firefox 和 Chrome 支持渐进预览，Safari 只渲染最终图；但渐进 JXL 可能让用户误以为已加载完成但画质差。
- 🌐 **渐进 AVIF**：渐进 AVIF 目前仅 Chrome 支持，Firefox 仍在推进；它最多提供四帧、三个阶段，预览内容更可控，文件通常更小且解码更快。普通渐进 AVIF 编码时间和内存约翻倍，Chrome 解码慢 29-44%，将最终帧设为关键帧可消除解码开销但增加编码时间；其文件通常为 152-181 kB，比渐进 JXL 解码快 1.6-6 倍。
- 🛡️ **HDR 增益图**：JPEG XL 格式支持增益图，但浏览器解码器不支持且编码方案仍混乱实验；AVIF 可通过分别提供 SDR 与 HDR 图像来生成增益图，在设备 HDR 余量不足或 SDR 显示时表现更稳。非增益图 HDR 比较中两个质量指标分歧很大，但部分指标显示 JPEG XL 文件更小；AVIF 的 PQ 和增益图版本解码速度接近，JPEG XL HDR 在 Firefox 中约慢 4 倍。
- 🔗 **JPEG 转码**：JPEG XL 可把现有 JPEG 无损转为更小的 JPEG XL，文件小 9-20%，节省幅度随分辨率增加、随 JPEG 质量升高略降；`libjxl` 与 `jixel` 文件大小几乎一致。小图解码比 JPEG 慢 1.4-2.7 倍但只差几毫秒；大图在 Chrome 和 Safari 中更快，最大尺寸约快一倍，Firefox 最终基本持平。
- 📦 **无损压缩**：无损场景 JPEG XL 明显胜出：默认 effort 下 `libjxl` 对除插画外所有图像最小，插画中 WebP 持平；WebP 对照片大 9-17%，AVIF 大 33-122%。`jixel` 的 `medium` 是文件大小甜点，但其 `slow`/`extraslow` 对照片解码很慢，可比 `libjxl` 慢 2-13 倍；`libjxl` 最大 effort 需 9-46 秒，收益仅 2-7% 或约 25%。
- ⚠️ **动画格式**：作者认为动画图像格式仍不合适，应使用视频格式。相同 ColorVideoVDP 9.5 下，动画 AVIF 为 725 kB，动画 JPEG XL 为 2.17 MB，且 JXL 因逐帧独立编码出现明显噪点和闪烁；动画 AVIF 本质上是 AV1 视频的重新封装，压缩效率高，但在 Chrome 和 Safari 中播放实现较差。
- 🧭 **选型建议**：当前 Web 用例建议默认选择 AVIF 4:4:4，并使用可接受的最高 effort；若某张图 AVIF 异常大，可用 `jixel` 尝试 JPEG XL。作者强调 AVIF 与 JPEG XL（尤其 `jixel`）近期都在快速改进，推荐可能变化，且网络存在大量误导信息，应以自己的图像实测为准。

### [CSS 现在帮你搞定提示框定位 - Matt Smith](https://allthingssmitty.com/2026/10/05/css-does-your-tooltip-positioning-now/)

CSS 锚点定位让 tooltip、footnote、popover 和下拉菜单等元素无需 JavaScript 即可相对触发元素定位：通过 anchor-name 与 position-anchor 建立关联，用 position-area 描述位置，用 position-try-fallbacks 在视口溢出时自动翻转，并可结合原生 popover 和 anchor-size() 实现显示层级、外部点击关闭与宽度同步。文章同时说明非兄弟节点的显隐仍需 :has() 或少量 JavaScript，并提醒浏览器兼容差异和屏幕阅读器只能按文档顺序感知的问题。

- 🧩 **核心机制**：给触发元素设置 anchor-name: --my-anchor，目标元素使用 position-anchor: --my-anchor 和 position-area: bottom 等描述位置，如 bottom、top、bottom span-right；锚点定位仅对已绝对或固定定位的元素生效，浏览器会在页面滚动和窗口缩放时自动重算位置。
- ⚠️ **实例命名隔离**：每个锚点和目标需要匹配且独立的名称；在卡片网格中若所有 tooltip 复用同一个 anchor-name，它们会绑定到最近注册该名称的卡片，而不是当前悬停的卡片，因此需按实例生成名称。
- 🔄 **自动翻转避让**：position-try-fallbacks: flip-block, flip-inline 可在目标接近页面底部、即将溢出视口时让浏览器自动尝试翻到另一侧，替代 resize 和 scroll 监听以及手算溢出与翻转。
- 🎯 **与 popover 搭配**：将锚点定位与原生 popover 属性结合，可获得顶层渲染、无需与 z-index 竞争以及外部点击 light-dismiss；示例用 button 触发并让 div popover 设置 position-anchor，从而不写 JavaScript 构建下拉菜单。
- 📦 **同步宽度**：anchor-size(width) 可直接读取锚点的宽度，例如让 #menu 使用 width: anchor-size(width)，无需在 JavaScript 中测量按钮再设置内联宽度。
- 🔍 **显隐仍需单独处理**：锚点定位只解决元素出现在哪里，不解决何时显示；当 term 与 note 不是兄弟节点时，可在最近共同祖先上使用 :has()，如 .essay:has(#term-1:checked) .note[data-for="term-1"] 设置 display: block，否则可能仍需 popover 或少量 JavaScript。
- 🧭 **使用建议**：如果要相对某个特定元素定位，应优先使用 anchor-name 与 position-anchor；如果只是相对自身容器定位，则 position: absolute 配合 position: relative 父级即可，不需要锚点定位。
- 🛡️ **兼容与可访问性**：当前 Chrome、Firefox、Safari 和 Edge 均支持，但 Safari 与 Chrome 在部分 fallback 边界情况仍有分歧，popover 的默认 margin 可能干扰锚点定位，需要显式重置，旧浏览器应保留 @supports not (anchor-name: --a) 回退；锚点关系只是视觉关联，屏幕阅读器仍按文档顺序播报，aria-describedby 只能部分弥补，不能把它当作完整的无障碍方案。

### [使用“corner-shape”创建斜切角 • Josh W. Comeau](https://www.joshwcomeau.com/css/bevel-corners/)

文章结合 NPM 包“Button Sounds”的复古科幻按钮界面，介绍新 CSS 属性 `corner-shape` 如何把圆角变成斜切角，并讲解其浏览器支持、边框着色、伪元素拼边、焦点轮廓可访问性、嵌套边框和斜角等技巧。核心意义在于该属性会改变元素实际的边框盒，使 `outline` 和 `box-shadow` 也能遵循斜切轮廓，而不像 `clip-path` 那样在边框、轮廓和阴影之后才裁剪。

- 🌐 **浏览器支持**：截至2026年12月1日，`corner-shape` 仅在 Chromium 浏览器中受支持，但已进入 Safari 27.3 测试版和 Firefox 162 nightly。作者建议将其作为渐进增强使用，不支持时退化为普通圆角，功能仍然可用。
- 🧩 **基础机制**：设置 `corner-shape: bevel` 后，`border-radius` 不再绘制四分之一圆弧，而是绘制斜线；`border-radius` 的值决定斜切深度。该值按水平或垂直距离计算，最大为元素尺寸的一半；属性改变元素的实际边框盒，因此 `outline` 和 `box-shadow` 会遵循斜切角。
- 🎨 **边框着色与单边效果**：不同颜色的相邻边框会在斜切角中点突然分色。只设置单侧边框时，边框宽度会沿斜边从完整宽度逐渐收窄到0，可用来营造凸起平台效果。Chrome 中曾存在不同颜色相邻边框重叠的 bug，修复已进入 Canary，计划随2026年12月8日发布的 Chrome 159 推出；此前可用独立元素或伪元素规避。
- 🛠️ **上下边构造**：要让斜切角与上边框或下边框同色，可用 `::before` 和 `::after` 分别制作上、下三边结构。关键是把伪元素高度设为圆角半径，并且只给顶部两个角或底部两个角设置 `border-radius`，同时省略相对的边框，从而形成贴合主体的梯形边缘。
- 🔧 **侧边连接**：直接在父元素上设置 `border` 会包住上下边并产生空隙。更简单的做法是改用 `outline`，配合 `outline-offset: calc(var(--border-width) * -1)` 将轮廓向内推，使其位于上下斜边下方，从而补齐左右侧边。
- ♿ **焦点轮廓风险**：`outline` 常用于交互元素的焦点提示，直接覆盖会影响依赖焦点指示器的用户。可行方案是用父级 `div` 包裹按钮、链接或输入框并承载斜切边框，或省略轮廓和边框，改用两个绝对定位的 `span` 及 `calc()` 构造左右边缘；作者更推荐外层包裹组件。
- 📦 **嵌套边框**：通过外层和内层两个斜切盒子可以做出凹槽或平台效果。外盒使用上暗下亮的反向配色，暗示凹陷边缘；内盒使用上亮下暗配色，形成凸起主体。作者建议用 HSL 颜色格式反复调整饱和度和亮度来校准层次。
- 🎯 **斜角与椭圆变体**：`border-radius` 可用斜杠分隔水平半径和垂直半径，实际支持四组水平值和四组垂直值，斜杠是分隔符而非除法。为水平和垂直方向设置不同半径可得到斜切角或椭圆角，例如 `border-radius: 16px / 32px`；配合 `corner-shape: squircle` 时，非对称椭圆值还能产生更自然的超椭圆圆角。

### [用于 Web 应用的 JavaScript 条形码与二维码扫描 SDK](https://strich.io/?ref=frontend-focus)

Pixelverse GmbH（瑞士）推出面向 Web 应用的 JavaScript 条码扫描 SDK STRICH，完全在浏览器端处理，无需后端，内置 GPU 加速的 1D/2D 解码管线与现成扫描界面，并配套按扫描量计费的订阅方案。

- 🚀 **正式发布**：Pixelverse GmbH 发布 STRICH JavaScript SDK，可在浏览器中通过手机摄像头实时扫描 1D/2D 条码，用户无需安装 App，通过 `npm i @pixelverse/strichjs-sdk` 安装。
- ⚙️ **核心机制**：采用 GPU 加速的 1D/2D 解码管线，完全在设备端运行；以单个 JS 文件分发并内嵌 WASM，包体小于 1 MB，零依赖。
- 📦 **支持码制**：覆盖常见 1D 码（Code 128、EAN/UPC、Code 39、Code 93、ITF、GS1 DataBar、Codabar、MSI Plessey）和 2D 码（QR Code、Micro QR、Data Matrix、Aztec Code、PDF417）。
- 💻 **一行代码**：内置现成的 `PopupScanner` 扫描对话框，例如 `await PopupScanner.scan({symbologies:['code128','qr']})` 即可扫描 1D/2D 码，也可把扫描器嵌入自有布局。
- 🎨 **内置扫描界面**：提供定位覆盖层、摄像头选择器、闪光灯和点击对焦，并自动处理摄像头兼容性问题。
- 🔍 **复杂场景识别**：解码管线可读取褪色或损坏的印刷码、强反光和弱光环境下的码、瓶罐等曲面上的码，以及对所有支持码制读取反色码。
- 🌐 **框架兼容**：无其他依赖，适用于 vanilla JS、React、Angular、Vue 和 Svelte，可通过 NPM 或 CDN 安装，并附有各框架示例代码。
- 🧪 **真机测试**：每次发布都在实验室真机上进行 QA，覆盖最新 iPhone、iPad 到廉价 Android 设备，并针对低端硬件调优；同时跟踪 Safari、Chrome 和 Firefox 更新。
- 📊 **订阅定价**：Basic 为 €99/月（最高 1 万次扫描/月），Professional 为 €249/月（最高 10 万次扫描/月），Business 年度计划 €4,000/年起（含 1 个应用，每增一个 €1,500/年，无限扫描），Enterprise €7,000/年起；均提供 14 天免费试用，扫描量为软限制，不会拦截扫描，连续两个月超限后 7 天内提示升级。
- 🛡️ **隐私与离线**：解码完全在本地进行，条码数据不离开设备；可选 Offline Operation 插件实现零网络流量，并通过零依赖降低供应链风险。
- 🏢 **企业采购**：Enterprise 方案支持采购订单、供应商注册（SAP Ariba 等）、软件经销商（SoftwareOne、SHI、worldsoft 等）以及 OEM 许可；Business 与 Enterprise 按固定年费计费，不依赖扫描量或设备数。

### [当前正撞击前端 Web 开发的小行星 | Read the Tea Leaves](https://nolanlawson.com/2026/08/23/the-asteroid-currently-hitting-frontend-web-development/)

2026年8月23日，Nolan Lawson 在博文中以“小行星撞击前端开发”为喻，讨论生成式 AI 对前端教育、技术投入与职业路径的冲击。文章先展示 Claude Sonnet 对 Chrome trace 中高 Style、低 Layout 成本问题的专业分析，继而提出前端更易交给代理、开发者体验让位于代理体验、标准语法的人体工学价值下降等趋势，并给出面向代理的前端教育、代理友好网站与遗留代码咨询等可能方向，同时承认未来高度不确定。

- 🎯 **核心论点**：作者认为 AI 正在削弱传统前端知识传播与教育的价值，但这不是宣布前端终结，而是迫使其重新定位；多位前端教育者退出或转向 AI 话题，说明知识供给端已受影响。
- 🧩 **技术例证**：作者让 Claude Sonnet 分析 Chrome trace 中反复出现的高 Style、低 Layout 成本：答案指出这通常不是几何布局，而是选择器匹配或失效范围过大、继承属性或 CSS 变量传播、频繁触发重算、Shadow DOM 重复样式等，并建议用 Selector Stats、查看 Recalculate Style 的触发栈与 Elements Affected、检查强制同步样式。
- 🛠️ **代理风险更低**：前端代码相对短暂、可替换，代理写 React 组件后直接上生产的风险通常低于数据库迁移；但仍可能引入无障碍缺陷或无限循环，作者预期许多 AI 编码者会放手让代理处理。
- 🔄 **代理体验优先**：作者观察到 Cursor 和 Viget 分别把 Solid、Lit 代码库迁回 React，重要原因是代理更熟悉 React；训练数据中的过度代表使“agent experience”开始压过“developer experience”。
- 📚 **标准重点转移**：更好的 CSS 简写、更短 JavaScript 语法等开发者体验类标准可能失宠，因为代理不介意多写几行，且新语法可能不在训练数据中；标准议题会更集中于性能与能力，但这类新能力数量更少。
- 🧭 **教育新方向**：前端教育可转向教代理把握大局，例如营销站未必需要 SPA，Astro、Eleventy 等 MPA 可减少约 50% 代码；同时建设对代理友好的网站，回归服务端渲染、无障碍与页面速度等基础。
- 🏢 **咨询与不确定性**：AI 生成的前端代码大量进入生产，可能带来性能、合规和安全问题，为专家咨询创造空间；作者也推测到 2027 或 2028 年“自修复”Web 应用可能超越平均专家，且不确定 Web 能否维持当前形态。

### [AI 在 Web 开发中最常搞错的 10 件事 | 博客 | Chrome for Developers](https://developer.chrome.com/blog/top-10-things-ai-gets-wrong-in-web-dev?hl=en)

Chrome for Developers 本周发布 Modern Web Guidance 1.0 稳定版，将经过专家审定的 Web 平台知识、开发最佳实践和浏览器兼容性数据封装为技能，直接提供给 AI 编码智能体，目标是让开发者借助编码智能体充分发挥现代 Web 平台能力并改善用户体验。官方评测显示，未安装该指南的编码智能体平均仅通过约 50% 的检查项，安装后通过率约为 90%，说明即使是最新前沿模型也无法稳定遵循现代 Web 开发最佳实践；文章据此总结了无障碍、用户体验、性能和安全四个领域的 10 类高频错误。

- 🚀 **正式发布**：Modern Web Guidance 发布 1.0 稳定版，面向使用 AI 编码智能体的开发者，将 Web 平台专业知识、最佳实践和浏览器兼容性数据嵌入智能体工作流。
- 📊 **评测结果**：官方评测为每份指南定义 expectations，并将同一提示分别交给安装指南的 guided 智能体与未安装的 unguided 智能体，再按期望检查输出；未引导智能体平均通过约 50% 检查项，引导后约为 90%，可在 eval dashboard 查看各模型和检查项得分。
- ♿ **焦点与 inert**：键盘焦点和 inert 管理是评测中最大的无障碍缺口之一，也是使用指南后改善最明显的领域之一；常见错误包括打开新视图后未移动焦点、返回时未恢复焦点，用 JavaScript 手动 tab trap 和 aria-modal 实现自定义模态框而非使用原生 dialog 或 inert，工具栏和方向网格将每项都设为独立 tab stop 而非用 roving tabindex 维持单一 tab stop，以及自定义 focus-visible 轮廓与相邻背景对比度不足 3:1。
- 🎨 **减少动态效果**：模型通常会为普通 CSS 过渡检查 prefers-reduced-motion，但在平滑滚动、视图过渡和滚动驱动动画中容易遗漏；常见问题包括无条件下全局设置 scroll-behavior: smooth、滚动驱动动画未检查减少动态效果、移除 carousel 项 transition 时长却未移除 transform 导致滚动时尺寸跳变、对 * 及伪元素统一重置为 0.01ms 从而抹掉用于表达 UI 状态变化的非动态过渡，以及未将 @view-transition 规则置于减少动态效果检查之后。
- 🧩 **表单与自动填充**：表单问题集中在校验、格式提示和自动填充状态：用 JavaScript blur 校验重新实现 :user-invalid 会误标尚未触碰的 required 字段；aria-invalid 需与可见错误同步；不应只依赖会消失的 placeholder 展示格式，而应使用 persistent hint 并通过 aria-describedby 关联；格式提示和密码规则应放在 input 上方，避免被移动端键盘和自动填充浮层遮挡；:autofill 高亮不能只改边框色，应配合不引发布局偏移的非颜色线索，如 inset box-shadow。
- 📱 **滑动与触摸手势**：模型常用 pointermove 或 touchmove 加自定义 JavaScript 物理逻辑实现滑动，但通常不如原生滚动顺滑；文章建议优先使用 CSS Scroll Snap、为 tab 滑动界面设置 overscroll-behavior-x: none 以避免触发浏览器前进后退、用滚动驱动动画替代主线程 JavaScript 进度回调，并确保基于滚动的滑动操作面板支持键盘焦点。
- 🧭 **弹层与顶层过渡**：模型常在 dialog 和 popover 的动画、关闭与滚动包含上回退到 JavaScript：用 position: fixed 自定义遮罩和手动 click-outside 处理 light dismiss，而非使用 popover；通过切换类名并配合 requestAnimationFrame、transitionend 和 setTimeout 回退实现进出场动画，而非使用 @starting-style 与 transition-behavior；在 html 上设置 overflow: hidden 锁定页面滚动，而非使用 dialog 限制 overscroll；监听 popstate 处理 Android 返回手势，而非依赖模态 dialog 的原生返回关闭能力。
- 🌐 **深色模式与主题控件**：深色模式实现需补齐平台细节：在 head 中添加 meta name=color-scheme content=light dark，避免外部样式加载前的白屏闪烁；为深色主题和深色表面设置 color-scheme，让原生滚动条和表单控件跟随主题；使用 light-dark() 定义随当前 color-scheme 自动切换的颜色令牌；主题开关应允许恢复到系统默认，而非只在 localStorage 中写入显式覆盖；监听 storage 事件以同步其他已打开标签页。
- ⚡ **运行时响应与 INP**：模型通常能处理加载期最佳实践，但在主线程响应性上持续失分：用 setTimeout 自建后台队列而非使用 scheduler.postTask 按优先级调度、在支持时用 scheduler.yield 延续任务；构建密集数据网格等复杂布局时未使用 content-visibility: auto 与 contain-intrinsic-size；隐藏非活动 SPA 视图时使用 display: none 或销毁视图，而非 content-visibility: hidden 配合 inert，导致切回时重新布局和绘制；对离屏 canvas 动画未优先结合 content-visibility: auto 与 contentvisibilityautostatechange 事件暂停；用 scroll 事件监听实现滚动提示，而非在可用时使用 CSS scroll-state 查询并以 Intersection Observer 回退。
- 📊 **布局偏移与闪烁**：模型会为 img 添加 width 和 height，但常遗漏其他 CLS 来源：video 缺少显式 width 和 height，或只给包装元素设样式而非在媒体元素上设置 aspect-ratio 和 object-fit；Web 字体与系统回退字体配对时未使用 font-size-adjust，导致字体替换时文本重排；用静态 vh 而非 dvh 或 svh 设置英雄区和全屏布局，移动端浏览器工具栏伸缩时内容跳动；用 opacity: 0 或 visibility: hidden 的反闪烁片段和数秒超时延迟客户端 A/B 测试，而非在可用时使用 blocking=render 的脚本；跨文档视图过渡在首屏关键标记解析完成前触发，而未用 rel=expect 和 blocking=render 延后首次渲染。
- 🛡️ **DOM XSS 与消毒**：模型很少主动添加 CSP 或跨源隔离响应头，即使在提示中明确要求安全，未引导模型仍会失败超过一半的安全检查，并常采用脆弱的自定义回退或不完整策略：应优先使用原生 setHTML，在不支持时懒加载 DOMPurify，而非手写 DOMParser allowlist 消毒器；避免注册 (input) => input 这类宽松的 Trusted Types 透传策略；静态页面的内联脚本应使用 SHA-256 hash 锁定，而非仅依赖 script-src 的 self 主机白名单；nonce 型 script-src CSP 应加入 strict-dynamic 和 report-sample。
- 🔑 **Passkey 与 WebAuthn**：未引导模型常遗漏 WebAuthn 的序列化、能力检测和信号 API：应使用 parseCreationOptionsFromJSON、parseRequestOptionsFromJSON 和 credential.toJSON，而非手写 atob 与 btoa 的 Base64URL 转换；登录时服务器报告未知 credential ID 应调用 PublicKeyCredential.signalUnknownCredential，避免已删除或撤销的 passkey 留在密码管理器中；渲染 passkey 创建和管理 UI 前应检查 PublicKeyCredential.getClientCapabilities；升级认证请求应配合 AbortController 和 AbortSignal；应使用 uiMode 的 immediate，而非已过时的 mediation 的 immediate。
- 🛠️ **安装与反馈**：可通过运行 npx modern-web-guidance@latest install 或在智能体的插件市场中搜索安装 Modern Web Guidance；文章邀请开发者在 GitHub 仓库提交 issue 或参与贡献，以反馈模型在其他 Web 开发任务中的错误并补齐指南。

### [为什么AI不擅长前端 · 2026年4月12日](https://nerdy.dev/why-ai-sucks-at-front-end)

前端工程师 Adam Argyle 在《Why AI Sucks At Front End》一文中系统梳理了 LLM 在前端开发中的真实能力边界：它擅长脚手架搭建、design token 迁移、功能清单这类模式化且乏味的重复劳动，但在定制交互、布局计算、复杂状态、无障碍与性能上频繁翻车；文章从训练数据陈旧、模型无法真正“看见”渲染结果、不理解架构决策背后的原因、无法控制浏览器运行环境四个方面解释成因，并指出浏览器版本与用户行为本身就是一个不断变化的靶子，LLM 只在“人类主流”的常规行为范围内才真正有用。

- 🎯 **适用边界**：LLM 喜欢无聊的工作，擅长基于训练中见过的成熟模式做概率性猜测：快速产出通用 UI 脚手架、迁移和映射 design token、生成功能大纲，本质上帮助开发者更快地复制粘贴别人见过的套路。
- ⚠️ **虚假完成**：AI 会自信地交付有问题的代码：给出一个片段后便宣称工作完成，实际上并未完成，作者提醒不要轻信其“已完成”的声明。
- 🐛 **定制交互失效**：一旦离开常见模式，要求实现滚动驱动动画或自定义微交互，模型会编造自 IE6 时代就不存在的 CSS 语法。
- 📊 **布局与间距**：预测内在和外在的页面属性、判断对称间距都需要动态计算，而模型数学能力差，难以算出正确结果；按钮和间距的对齐同理。
- ♿ **无障碍与性能**：在无障碍方面，它会把 `aria-hidden="true"` 到处乱贴、碰运气；在性能方面，它默认给出最重、最卡的方案，除非你明确要求针对性能做优化。
- 🧪 **测试与复杂度**：写测试时数量多但质量差，数量多不代表质量好；组件越复杂，它给出的前端结果就越慢、越笨，它能一次生成尚可的界面，却会在后续修改请求上卡壳，这正说明它擅长什么。
- 🔄 **训练数据陈旧**：训练数据缺乏现代内容，模型过度依赖互联网上大量存在的标准模板，对现代 CSS 几乎不了解。
- 🔍 **看不见渲染结果**：LLM 是语言模型，不是渲染引擎，数学能力差，而且向它输入截图能提供的信息有限，等于在黑暗中摸索；于是就出现这样的情况：模型自称界面完美，用户指出图标处是空洞，模型道歉后再修改。
- 🧠 **缺乏“为什么”**：模型不理解架构决策背后的原因；SDD、BDD 或状态机或许能提供引导，但模型并未在这种方法与优秀方案的组合上训练过，需要它建立新关联时，人必须先把上下文说明清楚。
- 🌐 **环境不可控**：Rust、TypeScript、Python 有可固定版本（例如 `v14.4`）的可预测执行环境，而 HTML 和 CSS 没有：浏览器类型、窗口尺寸、浏览器版本、键盘、鼠标、触屏或语音等输入类型以及用户偏好都无法固定，即使提示使用 logical properties 也不保证生效。
- 💡 **人类是移动的靶子**：用户会切换视口、主题偏好、设备、浏览器、浏览器版本和输入方式，这不是可被学习的静态模式；在“人类主流”的行为、偏好和预期范围内 LLM 确实有用，但更个性化的需求范围仍将长期超出其输出模式。

### [我的网站流量99%都是机器人 | PatronView](https://patronview.com/news/99-percent-of-my-website-traffic-is-bots/)

PatronView 运营者复盘了一年来在约 150 万个捐赠者资料页面上对抗爬虫的经历：网站日志显示实际请求中超过 99% 来自机器人，而 JavaScript 分析工具只看到不到 0.5% 的人类访问。文章记录了大规模国家级流量、AI 爬虫、美国云主机和住宅代理的攻击方式，并给出在 Cloudflare Pro 上通过 ASN、国家、User-Agent、旧浏览器和速率限制组合规则进行防护的实践，核心结论是爬虫成本持续下降，长期解法可能只能依靠按次付费等经济机制。

- 📊 **流量真相**：发布当周服务器处理 250 万次外部请求并返回 128 万个完整页面，但 Plausible 只记录 5,977 次页面浏览，相当于每 1 次可见访问对应约 214 次机器人页面加载，人类流量不足 0.5%；只依赖 JavaScript 分析工具会严重低估服务器真实负载。
- 🌐 **中国洪水**：2026 年 4 月 22 日站点单日收到 360 万次请求，来自 361,844 个唯一 IP，绝大多数位于中国；Cloudflare Managed Challenge 在最初 10 小时吸收 118 万次挑战，但仍有大量机器人通过，随后作者直接屏蔽中国，并在越南和新加坡出现类似浪潮后继续按国家屏蔽。
- 🔍 **AI 爬虫**：六月测得 `Claude-SearchBot` 一周抓取 420,680 个页面，只带来 12 个人类访客，爬取与引流比达到 35,000:1，同期消耗 4.63 GB 带宽而人类访客仅 175 KB；屏蔽后该爬虫从每天约 6 万次请求降至约 25 次尝试。`Amzn-SearchBot` 后成为第一大爬虫，每天约 117,000 次请求且从未带来访客，也被屏蔽。
- 📈 **爬取比**：作者把“每带来 1 个人类访客所抓取的页面数”作为核心指标：Googlebot 为 46:1，Bingbot 为 406:1，`Claude-SearchBot` 为 35,000:1，而 Amazon 的 AI 搜索爬虫为无穷大；Cloudflare 曾表示 Anthropic 爬虫约为 3,000:1，作者实测更差。
- 🏢 **美国机房**：七月出现来自美国 AWS 的无头 Chrome 流量，运行 JavaScript 并制造数千个虚假访客；作者新增“挑战所有数据中心 ASN”规则，因为真实读者通常来自 Comcast、T-Mobile 等住宅网络，而非 `AWS us-east-1`，但对云桌面和 VPN 用户采用挑战而非直接屏蔽。
- ⚡ **性能税**：Cloudflare JavaScript Detections 注入的脚本在中端手机上耗时 2,875 毫秒，而站点自身 JavaScript 仅 278 毫秒，使移动端 Lighthouse 分数只有 58；8 月 5 日关闭后一小时内分数升至 99。关闭后 Azure 爬虫一小时内从 80 多个 IP 抓走 23,000 个页面，说明该功能此前确实在起作用。
- 🔄 **住宅代理**：住宅代理机器人通过租用的家庭宽带 IP 发起请求，看起来像真实用户，能绕过按国家和云厂商划分的规则；七月每日唯一 IP 从约 1.8 万基线升至 12.4 万，且流量来自 Spectrum 等美国住宅网络。作者新增云厂商 ASN 挑战，并挑战 Chrome 100 至 130 及旧版 Firefox，但豁免仍有真实访客使用的 Firefox 115 ESR；实际搜索访客中仅 0.54% 使用此类旧浏览器。
- 🛡️ **WAF 规则**：规则运行在 Cloudflare Pro（每月 25 美元）上，包括屏蔽中国和越南、按 User-Agent 屏蔽 12 个 SEO 爬虫及比例差的 AI 爬虫、在屏蔽规则之后跳过已验证机器人、挑战北美以外大陆、空 User-Agent、46 个数据中心 ASN、旧浏览器，以及每 IP 每 10 秒 30 次无扩展名路径请求的速率限制；`robots.txt` 仍允许被屏蔽爬虫读取。
- 🧪 **验证码数据**：近期 48 小时内 Cloudflare 发出 106,437 次挑战，仅 252 次被解决，解决率为 0.24%，巴西、新加坡、印度等地的失败率普遍超过 99%，说明规则主要拦机器人而非惩罚真实用户；作者建议用解决率判断规则是否过严。
- 📦 **成本冲击**：站点运行在 Cloudflare Workers、D1 和 KV 缓存上，正常月账单约 90 美元，一次严重峰值月份上涨约 500%；机器人占账单的 99%，还污染分析数据，并在 Azure 突发流量导致缓存未命中时让真实访客收到 504 错误。
- ✅ **规则成效**：规则完成后的 24 小时内，Cloudflare 直接拦截 46,729 次请求，其中 43,150 次来自仍在冲击屏蔽规则的 Amazon 爬虫；同期发出 63,969 次挑战，仅 552 次被解决。
- 💡 **应对建议**：作者建议查看服务器日志而非访客统计，按 ASN 而非 IP 屏蔽，在可能包含真人时使用挑战而非直接封禁，持续监控解决率，并评估安全功能自身的性能成本；长期看，住宅代理和 AI 爬虫会让网络层封禁越来越难，可能需要 Cloudflare 正在建设的按次付费抓取市场来解决。

### [Web 依赖已经损坏了。我们能修复它们吗？• Lea Verou](https://lea.verou.me/blog/2026/web-deps/)

文章指出，Web 平台将依赖管理这一基础能力外包给 Webpack、rollup、esbuild 等第三方打包器，导致开发者在只需引入一个库时也面临配置与构建工具的可用性悬崖。打包器的性能优化、转译和调试能力可以后置，但依赖管理本应由平台原生支持；文章分析了路径导入、CDN 和 import maps 的局限，并提出让 specifiers 覆盖全部资源类型、改进 import maps、将依赖部署到 URL、解决依赖图等方向。

- 🎯 **核心论点**：依赖管理是基础且无处不在的需求，不应与打包捆绑。打包器提供性能优化、转译或模板处理、依赖管理和调试改进四类能力，其中只有依赖管理是使用大多数项目时立即必需的部分，其余能力通常可以在之后叠加。
- 📊 **使用与情绪**：State of JS 2024 显示 Webpack 被约十分之九的开发者使用，认知度接近 100%，但依赖管理仍是第三大痛点，仅次于代码架构和状态管理；构建工具的满意度、兴趣和积极情绪逐年下降。作者在 2026 年 3 月的投票中看到，88% 的 X/Twitter 用户和 72% 的 Mastodon 用户使用打包器，但其中约三分之一和一半希望自己不必使用；1 月投票中分别有 17.6% 和 40% 跳过打包器，作者也提醒社交媒体投票存在选择偏差。
- 🧩 **打包器为何普及**：打包器在 2012 年由 browserify 开创，之后 Webpack、rollup、esbuild 等普及。它们真正带来的是接近 Node.js 的开发体验：先 `npm install`，再直接按 specifier 导入；性能优化、调试增强和转译只是附带收益。依赖管理还牵涉代码库的所有部分，因此比单独的转译步骤更难被拆开。
- ⚠️ **路径方案局限**：直接导入 `node_modules/` 或把所需文件复制到公共目录虽然能在部分场景工作，但部署整个 `node_modules` 既浪费又有安全风险，Netlify、Vercel 等无服务器托管通常还会在构建后移除它。复制文件无法处理传递依赖，因为依赖包不知道消费者的目录结构；即使今天没有依赖，明天也可能新增。htmx 作者因此选择不使用依赖，作者认为这是不应强加给库作者的妥协。
- 🔗 **specifier 不可替代**：用 `vue` 或 `lit` 这类 specifier 而不是文件 URL，是为了解耦包的位置、包内文件路径、源码所引用的具体版本以及浏览器、Node、types 等导入条件。没有 specifier，传递依赖就没有合理引用方式；任何要求开发者手写并维护路径的依赖管理方案都应被排除。
- 🌐 **公共 CDN 风险**：从 Unpkg、JSDelivr 等 CDN 导入确实无需安装，esm.sh 还能即时改写 specifier 使传递依赖工作，但把可执行代码依赖到不受控域名会带来供应链风险，polyfill.io 是前车之鉴；CDN 故障、离线和会议网络问题也会影响开发与演示。CDN 还会削弱跨代码库一致性，不同文件可能意外引入同一库的不同版本。自约 2020 年起，双键缓存使跨站点共享缓存失效，以避免跨站计时泄漏。
- 📦 **import maps 现状**：浏览器可通过 import map 将 specifier 映射到 URL，但当前必须把映射写在 HTML 中，不能原生外链到独立文件，必须为每个传递依赖逐一指定映射。DOM 注入可由模块加载前运行的传统脚本完成，JSPM 4.0 采用这种方式模拟外部 import maps。import maps 违背了局部性、可组合性和可扩展性：依赖声明集中在最终消费者的全局映射中，库无法自带回退映射，跨依赖组合需要全局协调。它是必要组成部分，但本身不是完整解决方案。
- 🛠️ **碎片化而非编译**：问题不是其他语言需要编译，而是 Web 缺少官方、始终存在的依赖管理路径。打包器的普遍存在使开发者反过来为打包器改写本可在浏览器中运行的代码，平台设计也被打包器主导，颠倒了优先满足消费者需求的架构原则。打包器可以存在，但不该成为 Web 获得一等依赖管理的唯一可行方式。
- 🧭 **让 specifier 普及**：当前 import maps 只覆盖 JavaScript，CSS 框架、图标、字体等资源仍只能使用 URL；JavaScript 依赖在 worker 中尚不支持，`<script type=module src="foo">` 也会把 `foo` 当作本地 URL 而非 specifier。作者建议为各资源类型增加 ESM 风格的 specifier 优先语法，或设计 `specifier:` URL 方案，把 specifier 作为高层原语、URL 作为低层原语。
- 🔄 **改进 import maps**：优先方向包括原生的外部 import maps，如 `<script type=importmap src>`，它曾在 2022 年由 WebKit 原型实现但进展停滞；进一步可让 JavaScript 直接导入 import map，从而摆脱 HTML 并支持渐进组合，或通过 HTTP `Link` 头由服务器透明发送映射，类似压缩机制的协商方式。
- 🗓️ **部署与依赖图**：还需要把 `node_modules` 中与客户端相关的子集部署到公开 URL，可考虑在 `package.json` 中用 `clientDependencies` 显式标记客户端依赖，甚至细化到导出。浏览器中读取并解析成千上万个 `package.json` 来构建依赖图并不现实，HTTP 往返成本高且无法处理 tree-shaking；作者认为该问题可能需要服务器承担更多职责，但尚未确定具体方案。
- ✅ **行动呼吁**：作者呼吁浏览器厂商、标准组织和开发者共同解决 Web 依赖管理问题，目标是让开发者安装包后即可使用 specifier，而不必为每个项目配置重型构建工具，同时保留后续按需优化的空间。

### [Nudeps：像打包器一样的导入，毫无包袱 • Lea Verou](https://lea.verou.me/blog/2026/nudeps/)

Nudeps 是一款新型轻量构建工具，延续 npm install 管理依赖并在浏览器中用裸标识符（如 "vue"）导入，无需打包器。它只处理依赖文件，不改写用户自己的代码，可与其他工具互补，目标是轻构建而非取消构建。作者在二月与 Dmitry 完成 MVP 后经多项目测试，现已正式发布，可通过 npx nudeps install 一键启用，支持 React、Vue、D3、Three.js 及动态 import()、npm 别名、git 依赖等场景，同时限制为仅支持 npm、非 JS 依赖需用真实 URL、暂无基准测试。

- 🚀 **正式发布**：Nudeps 是一款轻量构建工具，让开发者继续用 npm install 管理依赖，并在浏览器中通过裸标识符导入包名，例如 import { createApp } from "vue"，无需打包器。作者与 Dmitry 于二月完成 MVP，经过多项目测试后宣布可正式使用。
- 🎯 **定位**：目标是 light-build，而非 no-build：打包器和构建工具仍会保留，但被设计得更轻量、可组合、非必需。Nudeps 只触及依赖文件，不触碰用户自己的代码，也不需要监听源码改动，因此可与静态站点生成器、岛屿架构和编译工具配合使用。
- 🧩 **核心机制**：底层使用 JSPM 追踪依赖图并生成 import map，同时用外部脚本注入 import map 以规避内联要求。执行 npx nudeps 时，会把所需依赖从 node_modules/ 复制到待部署但不提交的 client_modules/，按 vue@3.5.45 形式把版本号编入目录名以增强去重与缓存失效控制，并生成 import map 注入脚本。
- ⚙️ **安装与钩子**：npx nudeps install 会把 Nudeps 加入 devDependencies，并在 package.json 中添加 dependencies 与 prepare 两个脚本。借助这些脚本，Nudeps 会在每次 npm install 或 npm uninstall 时自动重新运行，因此平时无需手动执行或启动 watcher；生产环境还可通过 prune 选项裁剪未使用的 specifier。
- 🔧 **兼容场景**：支持动态 import()、import.meta.resolve()、本地包（npm i ../foo）、npm 别名（npm i vue2@npm:vue@2）、git 依赖、实验性 npm workspaces；通过轻量 require() shim 也支持 lodash 等仅 CJS 的包，jQuery 演示还能同时加载两个 jQuery 版本。
- 📱 **非 JS 依赖**：Open Props 和 Bootstrap Icons 等 CSS 或图标包可用，但因浏览器尚不支持通过 specifier 引入样式表，必须使用真实 URL，且这类包不能依赖其他包。Nudeps 会创建符号链接或在必要时改用重定向，让 client_modules/open-props/ 这类无版本号 URL 可用。
- 🔍 **AI 助手支持**：测试中 Claude 能理解并正常使用 Nudeps，常见的小问题包括误加 .gitignore 条目、重复运行命令或添加不必要的配置覆盖；包内现已提供 SKILL.md，并在提示代理使用该文件后这些问题消失。
- ⚠️ **已知限制**：Nudeps 只支持 npm，pnpm、yarn 支持位于路线图前列；不转换源码，JSX、TypeScript、Svelte 仍需各自的编译工具；CJS 支持非常实验性，依赖 Node.js API 的包需要 stub 或单独打包；模块碎片较多的包初次加载可能更慢；目前尚无基准测试，路线图下一步是扩大包兼容性测试。

### [WebAIM：WebAIM百万站点——2026年前1,000,000个主页无障碍状况报告](https://webaim.org/projects/million/)

WebAIM 于 2026 年 2 月对 Tranco 排名前 100 万个网站首页进行第八次年度无障碍评估，使用 WAVE 独立 API 分析脚本和样式应用后的渲染 DOM，检测 WCAG 2.2 A/AA 自动可发现的失败。报告显示平均每页 56.1 个可检测错误、95.9% 首页存在 WCAG 失败，较 2025 年恶化；页面复杂度和 ARIA 用量继续快速上升，六类常见问题仍占全部错误的 96%，同时站点类别、TLD、语言和技术栈之间差异显著。

- ⚠️ **总体趋势**：错误数由 2025 年的每页 51 个升至 56.1 个，增长 10.1%；存在可检测 WCAG 2 失败的首页比例从 94.8% 升至 95.9%，扭转此前连续 6 年的小幅改善。自动工具存在局限，未检出错误并不代表页面可访问或符合 WCAG。
- 🧩 **样本与方法**：样本取自 Tranco 排名，排除无首页、404 等错误页、少于 10 个 HTML 元素及同一域名链接超过 5,000 个的页面；WAVE 分析渲染后 DOM，检测 WCAG 2.2 A/AA 失败，但无法自动发现全部合规问题。
- 📦 **复杂度与 ARIA**：首页平均 1437 个元素，同比增长 14.3%，样本共超 14 亿个元素，3.9% 的元素存在检测错误（约每 26 个元素 1 个）；最热门 10 万页平均 1584 个元素，比最冷门 10 万页的 1318 个多 20%。ARIA 属性达 1.335 亿个，平均每页超 133 个、同比增长 27%，82.7% 页面使用 ARIA；含 ARIA 页面平均 59.1 个错误，高于不含 ARIA 的 42 个，但报告强调这不一定代表 ARIA 引入了错误。
- ⚠️ **六类常见错误**：96% 的可检测错误集中在六类：低对比度文本 83.9% 页面、图片缺少替代文本 53.1%、表单输入缺少标签 51%、空链接 46.3%、空按钮 30.6%、缺少文档语言 13.5%；这六类过去 7 年基本未变。仅修复这些问题即可显著改善网络无障碍。
- 🎨 **对比度与图片**：低对比度文本是最常见问题，83.9% 首页存在，较 2025 年的 79.1% 上升，平均每页 34 处、增长 15%。首页平均 66.6 张图片，同比增长 13.6%；16.2% 的图片缺少替代文本（平均每页 10.8 张），其中 45% 为链接图片，四分之一链接图片缺少替代文本；另有 10.8% 的图片替代文本存疑或重复，如 `image`、文件名或与相邻文本相同。
- 🧪 **表单与标题**：首页平均 6.9 个表单输入，3 年增长 36%，其中 33.1% 未通过 `label`、`aria-label`、`aria-labelledby` 或 `title` 正确标注。平均每页 29.9 个标题，同比增长 20.4%；18.1% 页面有多个 `h1`，41.8% 存在跳级，7.5% 没有标题，`h6` 数量一年内翻倍以上，但 94.9% 含 `h6` 的页面同时存在标题级别跳跃。
- 🧭 **区域与导航**：84.3% 首页至少定义一个区域或 ARIA landmark，较 2025 年的 80.5% 上升；46.1% 含 `main` 元素或 main landmark，18.8% 含 search landmark。15.2% 页面有“click here”“more”等含糊链接文本；17.1% 提供跳过链接，但其中十分之一失效或目标不存在。93.2% 页面使用有效 HTML5 doctype，样本出现 468 种 doctype。
- 🌐 **站点、TLD 与语言差异**：类别中政府站点平均 42.4 个错误（比总体低 24.4%），体育站点 71.4 个（高 27.3%）；TLD 中 `gov` 为 18.5 个（低 67.1%），`ua` 为 103.1 个（高 83.7%）；语言中英语页面 46 个（低 18%），中文页面 136.2 个（高 142.8%），未声明语言页面 60.3 个。
- 🛠️ **技术栈关联**：检测到超 1200 种 Web 技术，关联错误差异明显：CMS 中 Adobe Experience Manager 平均 29.9 个、WordPress 52.8 个、1C-Bitrix 106.5 个；JS 框架中 Astro 9 个、React 43.5 个、Vue.js 64.6 个；Bootstrap 63.3 个；电商平台 Shopify 75.1 个、Prestashop 143.2 个。使用 ReCAPTCHA 的页面多 7.7 个错误，含 YouTube 视频的多 9.4 个；OneTrust 页面平均 34.6 个，FingerprintJS 页面 112.4 个。报告提醒关联不能直接归因于技术本身。
- 💡 **结论与成因**：错误数和 WCAG 失败率回升，主要担忧是首页复杂度和 ARIA 代码显著增加，二者均与更多可检测错误相关。报告认为这可能反映对第三方框架和库的依赖上升，以及自动或 AI 辅助编码（“vibe coding”）的普及；页面更大更复杂使无障碍更难实现和维护，规模化改善既需要更好实践，也需要更简单的系统，或让复杂系统更聚焦无障碍基础。

### [WebAIM：屏幕阅读器用户调查 #11 结果](https://webaim.org/projects/screenreadersurvey11/)

WebAIM 于 2026 年 7—8 月开展第 11 次读屏软件用户调查，共收到 1780 份有效回复，延续 2009 年至 2024 年间 10 次调查的脉络。结果显示：桌面端 JAWS 作为主读屏软件的使用率回升，NVDA 与 VoiceOver 下降；Windows 使用率升至 90.7%；免费/低成本方案被视为可行替代的比例小幅下降；移动端仍由 iOS/VoiceOver 主导，移动应用相对网站的偏好出现回落；用户对 Web 无障碍进展的评价略有走低，PDF 文档问题突出，而 AI 已被绝大多数受访者用于替代文本、网页摘要和任务指导等场景。

- 🗓️ **调查概况**：调查于 2026 年 7—8 月进行，收到 1780 份有效回复，是 2009 年 1 月至 2024 年 1 月间 10 次调查的后续。样本未受控，可能不代表全部读屏用户；因部分问题未作答，各题 n 值可能不等于 1780，百分比也可能因四舍五入不等于 100%。
- 📊 **样本构成**：受访者中北美占 54.1%、欧洲 27.7%、亚洲 6.2%、非洲/中东 5.1%、南美 3.7%、澳大利亚和大洋洲 2.7%；94.8% 因残障使用读屏软件，其中失明 83.2%、低视力/视障 18.0%、聋/听障 7.5%；16.9% 报告多重残障，6.5% 同时为聋/听障和失明。57.8% 自评读屏软件使用水平为高级，64.6% 自评互联网使用水平为高级。
- 💻 **桌面读屏格局**：主要桌面/笔记本读屏软件为 JAWS 55.0%、NVDA 32.9%、VoiceOver 6.5%、ZoomText/Fusion 2.1%、Orca 1.4%、Narrator 0.4%；2026 年 JAWS 回升，NVDA 和 VoiceOver 较 2024 年下降，三大主流之外合计仅 5.5%，低于 2024 年的 12.2%。区域差异显著：北美 JAWS 72.5% 对 NVDA 15.6%，欧洲 42.8% 对 42.3%，非洲/中东 13.6% 对 83%，亚洲 17% 对 77.4%，南美 18.8% 对 67.2%。
- 🧩 **常用读屏与浏览器组合**：常用桌面读屏软件为 JAWS 69.2%、NVDA 59.3%、VoiceOver 42.0%、Narrator 36.1%；70.3% 使用不止一种桌面读屏软件，38.4% 使用三种及以上。主要浏览器为 Chrome 52.3%、Microsoft Edge 23.6%、Firefox 15.9%、Safari 4.8%。最常见组合为 JAWS 配 Chrome 31.2%、NVDA 配 Chrome 17.3%、JAWS 配 Edge 17.0%。主要操作系统为 Windows 90.7%（2024 年为 86.1%）、Mac 6.3%、Linux 1.6%，99.7% 的受访者启用了 JavaScript。
- 🎯 **选择原因与满意度**：选择主读屏软件的主要原因依次为既有舒适度/专业经验 49.3%、功能 24.3%、可获得性 11.0%、成本 9.3%、支持 6.1%。66.3% 非常满意、28.8% 比较满意；非常或比较满意比例为 NVDA 96.7%、JAWS 95.9%、VoiceOver 90.3%。
- 💡 **免费方案可行性**：74.6% 认为免费或低成本桌面读屏软件是昂贵商业方案的可行替代，低于 2024 年的 78.1%；14.7% 认为不可行，10.7% 不清楚。JAWS 用户中仅 61.9% 回答可以，VoiceOver 用户为 91.2%，NVDA 用户为 94%；使用免费/低成本方案为主读屏软件者及高级用户对其评价更积极。
- 📱 **移动平台与读屏**：91.8% 使用移动设备读屏软件；主要移动平台为 Apple iPhone/iPad/iPod touch 73.3%、Android 24.0%，iOS 与 Android 之外合计仅 2.7%。常用移动读屏软件为 VoiceOver 72.2%、TalkBack 29.5%、Commentary/Jieshuo 8.2%、Voice Assistant 5.4%、VoiceView 4.2%；主要移动浏览器为 Safari 56.0%、Chrome 28.2%、Firefox 5.2%。
- 🔄 **移动应用与设备使用**：49.0% 使用移动/平板与桌面/笔记本读屏软件的时间大致相同，42.6% 更多使用桌面/笔记本，8.3% 更多使用移动/平板；过去 7 年基本未变。执行银行或购物等常见在线任务时，54.8% 更可能使用移动应用，45.2% 更可能使用网站；移动应用偏好从 2024 年的 58% 回落，残障受访者偏好应用的比例为 55.3%，非残障受访者为 44.8%。
- 📈 **Web 无障碍进展**：32.2% 认为过去一年 Web 内容更无障碍，44.9% 认为没有变化，22.9% 认为更差；整体评价从 2021 年到 2024 年、再到 2026 年略有下降。非残障受访者更积极，41% 认为有所改善，残障受访者为 31.8%。83.9% 认为更好的网站比更好的辅助技术（16.1%）更能推动无障碍改善，较 2024 年的 85.9% 略有回落；满意度较低者更倾向选择辅助技术（29.8% 对 15.2%）。
- 🧭 **导航与查找信息**：地标/区域的高频使用（总是或经常）从 2024 年的 31.8% 降至 28.3%，但仅 3.4% 将其作为长网页查找信息的首要方式。查找信息时，67.8% 首先通过标题导航，较 2024 年的 71.6% 略降；12.5% 使用查找功能，9.7% 通读页面，6.7% 通过链接导航。高级用户使用标题的比例为 72.1%，初学者为 41.4%；初学者使用查找功能的比例是高级用户的 2.7 倍。
- ✅ **标题与跳转链接**：88.3% 认为标题层级非常有用或比较有用，其中 51.9% 认为非常有用。跳过导航/跳转到主要内容链接的频繁使用率从 2021 年的 31.2% 升至 37.7%（总是或经常）；其对读屏用户的使用仍参差，但对有视觉的键盘用户也有明确益处。
- ⚠️ **文档可访问性**：85.6% 认为 PDF 很可能或比较可能带来显著无障碍问题，高于 2019 年的 75.1%；高级用户中该比例为 86.2%，初学者为 72.4%，表明熟练度提高并未降低不可访问 PDF 的影响。Microsoft Word 文档的对应比例为 31.1%，与 2019 年的 30.9% 基本持平。
- 🧠 **AI 使用**：受访者常用 AI 生成图像描述/替代文本（60.1%）、深入分析或描述复杂图像（49.7%）、为在线任务提供指导（40.6%）、生成网页或文档摘要（37.1%）、为多媒体生成文本替代（28.7%）、生成文本的音频替代（17.9%）、执行内容无障碍评估（19.5%）；仅 8.2% 未报告任何上述 AI 用途。

### [互联网正在失去个性](https://ishadeed.com/article/web-personality/)

该正文并非技术发布或工程实践文章，而是一段内容推荐质量说明，承诺所分享内容简洁明了、每篇至少配一个数字或清晰示例、能让读者学到新东西或得到提醒，并保证推荐质量。文中不含具体产品、版本、技术机制或发布信息，因此没有可提炼的技术变更要点。

- 🎯 **内容表达**：承诺分享的内容直接讲清要点，措辞不过度冗长。
- 📊 **示例要求**：每篇内容至少包含一个数字、图表或清晰示例，用于辅助说明。
- 💡 **阅读价值**：目标是让读者获得新知识，或至少对已有认知起到提醒作用。
- ✅ **质量承诺**：承诺提供高质量的优质内容推荐，但不涉及具体主题、来源或技术细节。

### [使用 Foxit API 从 JSON 生成动态 PDF - Foxit](https://developer-api.foxit.com/developer-blogs/use-cases-workflow-examples/automated-document-pipelines/generate-dynamic-pdfs-from-json-using-foxit-apis/?utm_source=draftdev&utm_medium=newsletter&utm_campaign=frontendfocus_20261216)

本文介绍如何用 Foxit Document Generation API 将 Word 模板变为动态文档引擎：通过简单 API 和双括号 token 语言，把数据库、表单提交或 JSON 响应数据填入模板，同步生成 PDF 或 Word，并延伸到 PDF 文本提取与 AI 工作流集成，适合发票、录用信和动态协议等场景。

- 🚀 **文档生成场景**：Foxit Document Generation API 可用自有数据驱动 Word 模板生成动态 PDF 或 Word 文档，适用于发票、录用信，以及可接入 eSign API 的动态协议。
- 🧩 **同步调用机制**：与 PDF Services API 不同，Document Generation API 为同步执行：调用时直接传入模板和数据，无需预先上传或事后下载，响应直接包含结果。
- 🛠️ **请求与返回**：调用 `/document-generation/api/GenerateDocumentBase64` 需在请求体提供 `outputFormat`、`documentValues` 和 `base64FileString`；`documentValues` 以 Python 字典为根，可包含字符串、数字和对象数组；响应含状态消息、扩展名与 `base64FileString`，解码后可保存文件。
- 🔑 **凭证配置**：从开发者门户获取免费 `client ID` 和 `secret`，通过环境变量 `CLIENT_ID`、`CLIENT_SECRET`、`HOST` 加载，避免把凭证硬编码进代码。
- 🎨 **Word 模板语言**：模板用双括号标记变量，如 `{{name}}`、`{{food}}` 和 `{{favoriteMovie}}`，并保留 Word 中的粗体、样式和布局；内置 `today` token 可插入当前日期并配合日期格式化。
- 📊 **表格循环**：用 `TableStart` 与 `TableEnd` 引用数组 `cats`，在表格单元格中引用数组项字段，从而按数据动态生成多行表格。
- 🔄 **PDF 提取**：PDF Services API 的 Extract endpoint 支持上传 PDF 后按 `TEXT`、`IMAGE` 或 `PAGE` 级别提取内容，返回结构化结果，文本输出可接入数据管道、搜索索引或 AI 工作流。
- 🧠 **AI 集成**：Foxit 提供 MCP server，可让 AI agents 或 LLM 工作流直接连接 PDF Services，完成文档生成、提取和处理而无需自定义胶水代码。
- 📦 **示例代码**：文章给出 Python 示例：读取 `.docx`、base64 编码、传入硬编码字典数据、将返回的 base64 解码为 PDF 并保存；同时提供 Node.js 版本 GitHub 示例。

### [JavaScript Weekly — 你的每周JavaScript通讯](https://javascriptweekly.com/?utm_source=frontendfocus&utm_medium=newsletter)

JavaScript Weekly 是一份聚焦 JavaScript 文章、新闻与项目的技术周刊，自 2010 年 11 月起已累计出版 815 期并持续更新。页面提供订阅、最新期、全部往期与 RSS 等入口，并强调其隐私、反垃圾邮件和 GDPR 政策；同时声明 JavaScript 是美国 Oracle Corporation 的商标，该周刊与 Oracle 无关联，也未获其背书。

- 📚 **刊物定位**：JavaScript Weekly 是一份以 JavaScript 文章、新闻和有趣项目为内容的技术通讯。
- 🗓️ **出版规模**：自 2010 年 11 月起已出版 815 期，并仍在持续更新。
- 📦 **访问方式**：页面提供订阅入口，以及最新一期、全部往期和 RSS 等获取渠道。
- 🛡️ **隐私与合规**：页面说明其隐私、反垃圾邮件和 GDPR 政策，并表示认真对待这些事项。
- ⚠️ **商标声明**：JavaScript 是 Oracle Corporation 在美国的商标，该周刊未获 Oracle 背书，也与 Oracle 无隶属关系。
