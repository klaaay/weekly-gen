# [Issue #813: A month with JavaScript off by default — JavaScript Weekly](https://javascriptweekly.com/issues/813)

### [你应该使用哪个 JavaScript 表格库？Tables Bakeoff](https://tables.datahub.io/)

Tables Bakeoff 用同一份数据、同一页面和同一格式化器，把同一张表用八个 JavaScript 表格库及原生 `<table>` 各实现一次，覆盖 1,000 到 500,000 行，计时渲染、滚动和排序，比较 13 项功能并测试编辑与粘贴，最后按页面小表、大网格、可编辑网格和自建 React 表格四类任务给出选择。结论是：小表可直接用原生 `<table>`，大网格首选 AG Grid Community，可编辑网格选 Tabulator，自建则用 TanStack Table，并明确测量口径与免费功能边界。

- 🎯 **九种实现**：同一张表由八个库和原生 `<table>` 各实现一次，覆盖 1,000 到 500,000 行，测试渲染、滚动、排序，并比较 13 项功能及编辑粘贴。
- 📦 **页面小表**：报告、文章、文档等最多几千行的场景选原生 `<table>`，无需库；1 kB、39 行、1,000 行约 55 ms，打印、复制和 Ctrl-F 可直接工作。备选 Observable Inputs，一次调用并支持点击排序；需要搜索框时用 DataTables。
- 🚀 **大网格首选**：数万至 500,000 行、需内置排序过滤且不限框架时选 AG Grid Community（MIT，vanilla）；500,000 行约 233 ms、60 fps、约 40 行代码、333 kB。RevoGrid 为备选，500,000 行约 62 ms。
- 🧩 **可编辑表格**：需要编辑单元格和粘贴区域时选 Tabulator（MIT，vanilla），编辑与粘贴测试均通过，免费、无需框架，112 kB，但需给父容器设置高度；RevoGrid 也能零配置通过编辑测试。
- 🛠️ **自建 React 表格**：要完全掌控标记和 CSS 时用 TanStack Table 加虚拟化器：在 React 之上增加 24 kB，约需自己写 150 行；DataHub 采用该方案。
- 📊 **测量口径**：渲染时间为同一台笔记本当天五次页面加载的中位数，宜作数量级参考；体积为库新增的 gzip 后 JS/CSS，React、后续 chunk 与 WASM 另列不计入；功能数只统计 13 项中免费可得的项目，付费层单列，“自己写”不计；GitHub 星数截至 2026-11-21。
- 🧪 **实验**：两个基于 TanStack 的实验：表格上方按列显示迷你直方图及 min/max/mean，并支持表内过滤；另一个用 DuckDB-WASM 在 Web Worker 中查询 500,000 行 Parquet，浏览器仍下载整个文件，查询离开主线程且仅结果行进入表格。

### [AG Grid：高性能 React 网格、Angular 网格、JavaScript 网格](https://www.ag-grid.com/)

AG Grid 是一个开源 JavaScript 数据表格库，提供高性能、功能丰富且可深度定制的 Data Grid，支持 React、Angular、Vue 和原生 JavaScript，也可通过社区集成用于 Solid、Svelte、Python 等框架。其核心卖点包括能处理百万行数据和每秒数千次更新的虚拟化性能、Theming API 与自定义组件扩展能力，以及由 AG Charts 驱动的内置图表；官方保持每 6 周一次小版本、每 6 个月一次大版本的发布节奏，最新版本 36.3.0 于 2026 年 11 月 4 日发布。社区版免费，企业版按每份许可证 999 美元收费。

- 🚀 **产品定位**：AG Grid 是开源 JavaScript Data Grid，免费即可使用过滤、排序、单元格编辑、分页等核心功能，官方提供 React、Angular、Vue 和 JavaScript 版本，其他框架可借助社区集成接入。
- 📈 **采用规模**：官网数据显示 90% 的 Fortune 500 企业使用 AG Grid，每周 NPM 下载量超过 500 万，GitHub 星标超过 13k，提交数超过 40K；J.P. Morgan Salt、Microsoft MSR Gamut、MongoDB Compass、NASA AMMOS 和 React Admin 均为典型案例。
- ⚡ **性能机制**：开箱即可处理数百万行数据和每秒数千次更新，行与列均采用虚拟化，以保证大数据量下的流畅体验。
- 🎨 **主题与扩展**：提供 Theming API 和 Theme Builder，内置 Quartz、Alpine、Balham 三套主题，也可通过 CSS 变量自定义；例如 `themeQuartz.withParams({ "spacing": 8 })`。开发者可向单元格和表头插入自定义组件，并替换过滤器、浮层和 tooltip。
- 📊 **集成图表**：Integrated Charts 由 AG Charts 驱动，用户可直接在表格中可视化数据，并与 AG Charts 图表库无缝配合。
- 🚀 **最新版本 36.3.0**：2026 年 11 月 4 日发布，重点包括 Set Filter 持久化选择、计算列改进、高对比度与强制颜色模式支持，以及无障碍和性能优化。
- 🔄 **近期版本演进**：36.2.0（2026 年 9 月 16 日）加入 PDF 导出、Advanced Filter 对 Set Filter 的支持、Advanced Filter 自定义过滤选项、连续列自动调整宽度和 Columns Tool Panel 列项自定义渲染器；36.1.0（2026 年 8 月 5 日）加入列标题编辑、Columns Tool Panel 自定义右键菜单项、AI Coding Skill 和 Markdown 格式文档。
- 🔑 **授权与价格**：AG Grid Community 永久免费，包含基础功能；生产环境使用 AG Grid Enterprise 需购买许可证，价格为每份 999 美元，可申请试用许可证以去除水印和控制台提示。
- 🔗 **扩展能力**：AG Studio 面向嵌入式分析，可直接在应用中嵌入 Web 仪表盘；通过与 Bryntum 合作，可将 AG Grid 与 Bryntum Gantt 搭配，实现依赖关系、关键路径、基线等项目计划与排程功能。

### [TanStack Table](https://tanstack.com/table/latest)

TanStack Table 是面向 Data Grids 的无头表格引擎，强调对渲染结果的 100% 控制：它只提供状态与类型化 API，不规定标记、样式或组件，同时覆盖排序、分页、过滤、分面、分组、聚合、行与单元格选择、单元格合并、行和列固定、列排序、可见性与尺寸调整等能力。其状态由 TanStack Store 和 alien-signals 支持细粒度更新，行处理采用可组合的 row model 流水线并支持 tree-shaking、memoization 与服务器处理，还通过自定义 feature、可复用 table hook 和 Devtools 提升工程化与可调试性。

- 🧩 **无头控制**：TanStack Table 提供无头表格逻辑、状态、行处理和类型化 API，用户完全掌控标记与语义、样式与组件、事件与交互，可搭配任意组件库或设计系统，也可使用自带客户端处理或服务器处理后的行数据。
- ⚙️ **内置能力**：覆盖排序、分页、过滤、分面、分组、聚合、行展开、行与单元格选择、单元格合并、行和列固定、列排序、可见性与尺寸调整等，并可用于构建 Data Grids。
- ⚡ **细粒度状态**：每个注册状态切片由 TanStack Store 支撑，响应式基于 alien-signals；可从 `table.state` 读取，用 `table.Subscribe` 创建局部订阅岛，或将所有权交给外部可写 atom。
- 🔄 **行模型流水线**：客户端 row model 依次经过 Core、Filter、Group、Sort、Expand、Paginate 阶段，对应 `createFilteredRowModel()`、`createGroupedRowModel()`、`createSortedRowModel()`、`createExpandedRowModel()`、`createPaginatedRowModel()`；每个注册阶段会 memoize 派生结果，未注册或手动阶段直接传递上一行模型。
- 📦 **性能设计**：功能可完全 tree-shake 以减小包体，表格逻辑共享内存高效原型并通过 memoization 实现低开销更新；需要更大规模时可将处理卸载到服务器并自行提供行数据。
- 🛠️ **组合工具**：公开架构作为工具包：用 `tableFeatures({ densityFeature })` 通过内置功能同一扩展系统添加状态、选项和 API，用 `createTableHook({ features, ... })` 共享类型化功能、选项、列助手和注册组件，用 `useTanStackTableDevtools(table)` 检查实时实例。
- 🌐 **组件集成**：官方示例覆盖 shadcn/ui + Base UI、Base UI、shadcn/ui + Radix UI、Radix UI、HeroUI、React Aria、Material UI、Mantine、Chakra UI，展示将无头逻辑接到不同 UI 栈的方式。
- 📈 **采用规模**：页面展示 1.6B 总下载量、39,380,728 周下载量和 28,675 GitHub stars。

### [在 AI 时代找到工作 | Master.dev](https://master.dev/courses/getting-a-job-v4/?utm_source=email&utm_medium=javascriptweekly&utm_content=gettingajobcooper)

课程《Job Hunting in the Age of AI》v4 于 2026-11-20 发布，时长 3 小时 1 分钟，面向软件工程师并兼顾其他求职者，讨论 AI 时代软件工程岗位的演化，并用基于真实岗位数据的 JobHunt 工具链评估和强化简历、LinkedIn、GitHub 与作品集，覆盖 ATS、作品集、AI 面试、求职漏斗和 offer 谈判。

- 🚀 **v4 发布**：2026-11-20 发布的 v4 聚焦 AI 对软件工程岗位的影响，配套 `JobHunt` 和 `ai-era-job-kit`，用真实岗位数据评估简历、LinkedIn、GitHub 和作品集。
- 🧩 **工具机制**：演示安装 JobHunt、运行评分命令、查看结果并解读机器可读性和人类可读性分数，把求职材料转成可量化的改进项。
- 🧠 **岗位演化**：课程认为 AI 带来的是岗位演化而非简单消失，重点介绍 AI 工程师、AI agent 工程师、ML 工程师和设计工程师等新兴角色，并说明传统开发者如何转型。
- 🛠️ **简历与 ATS**：把求职当作数据驱动的工程项目；依据 ATS 规则以及 O*NET、BLS 等数据，把综合简历裁成岗位定制版，量化影响力，只写能经得起追问的技能，避免无依据关键词、隐藏文本和夸大表述，并将职位要求逐条映射到可信证据。
- 🌐 **作品集真相源**：个人作品集应作为单一事实来源；GitHub 要像面向用户的专业作品集，只置顶文档完善且有在线演示的项目，README、安装说明、测试、评估、关键决策说明齐全，最好有真实用户、可衡量结果、持续改进和可公开展示的深度。
- 🔗 **LinkedIn 定位**：LinkedIn 主要作为职业信号、作品集和 networking 平台，而非投递主渠道；应让 headline、技能、经历、项目和作品集对齐目标岗位，补齐认证与管理者推荐，并通过 Dice 或公司官网等定向渠道申请。
- 💬 **AI 面试**：AI 面试官可能按招聘方 rubric 评估 transcript，包括停顿、填充词、简历证据和回答质量，但因残障歧视顾虑通常不做面部表情、性格或情绪评分；应练习简洁、基于证据的 STAR-L 回答，突出个人贡献与经验教训，并用模拟 transcript 和 AI 学习指南守住简历每一行。
- 🧪 **AI 求职工具**：AI 应用于定向岗位研究、准备、模拟面试和作品集推广，而不是批量投递申请。
- 📊 **求职漏斗**：像数据项目一样跟踪申请、面试阶段、响应时间、简历版本和结果，定位卡点并据此调整后续准备。
- 🔑 **Offer 规则**：收到 offer 后要求 48 小时决策并坚持书面 offer；谈判和比较时关注 base salary、签字奖金、股权和风险。
- 🎯 **初级工程师**：初级机会可出现在 AI enablement、文档、培训和软件开发流程改进中；入门要求已超出写代码，还需理解系统设计、SDLC、沟通以及如何有效与 AI 协作。
- 💡 **长期心态**：求职者本人是“产品”，技能和作品集是事实来源；应持续维护求职工作流，把职业成长视为马拉松，入职后仍要继续学习和改进。

### [Hammerspoon](https://www.hammerspoon.org/)

Hammerspoon 2 已作为主版本推出并进入 beta，核心变化是从 Lua 重写为使用 JavaScript（JavaScriptCore）进行 macOS 自动化。它作为独立应用与 Hammerspoon 1 并存，需要 macOS 27 或更高版本，并保留 Hammerspoon 1 的下载、文档和既有配置。

- 🚀 **主版本发布**：Hammerspoon 2 成为 Hammerspoon 的主版本，采用现代重写，当前为 beta，可能有粗糙边缘；需要 macOS 27 或更高版本。
- 🧩 **脚本引擎**：核心是 macOS 与 JavaScriptCore（Safari 使用的同款引擎）之间的桥接，通过模块向用户暴露系统功能，配置使用 JavaScript 编写。
- 🛠️ **自动化能力**：JavaScript 代码可调用 macOS API 操作应用、窗口、热键、键盘鼠标、屏幕与 Spaces、文件系统、音频设备、蓝牙、Wi-Fi、通知、AppleScript、Shortcuts 等。
- 🎨 **界面与绘图**：可用 `hs.ui` 构建自定义窗口和菜单，或用 `hs.canvas` 直接在屏幕上绘制。
- 📦 **安装与共存**：Hammerspoon 2 是独立应用，下载后拖入 `/Applications/`；它与 Hammerspoon 1 配置分离，可同时保留 Hammerspoon 1 试用。
- ⚙️ **配置初始化**：首次运行会帮助选择配置位置，通常为 `~/.config/Hammerspoon2/`，并创建 `init.js` 供编辑。
- 📚 **文档与迁移**：提供 Getting Started、完整 API、Spoons、TypeScript 指南和 Migration Guide；应用内可运行 `hs.docs.show()` 查看文档。
- 💬 **社区与反馈**：项目在 GitHub 开发，可通过 Discord 交流，在 issue tracker 报告 bug 或提出建议。

### [入门 - Hammerspoon 2 API](https://www.hammerspoon.org/2/main/js/getting-started.html)

这篇 Getting Started 指南介绍 Hammerspoon 2 如何以单个 JavaScript 文件 `init.js` 作为配置入口，在真实 macOS 应用中向脚本开放窗口、热键、文件系统、Wi-Fi、AppleScript、通知和基于 SwiftUI 的 UI 等系统 API，并强调运行态对象生命周期、热键与事件监听、Promise、窗口操作、`hs.ui` 响应式 UI 以及 `require` 多文件组织等约定。其意义在于帮助用户从空配置搭建可工作的自动化，并说明 v2 中哪些对象会持续运行、如何调试与拆分配置。

- 📦 **配置与重载**：Hammerspoon 2 启动或重载时自上而下执行一次 `~/.config/Hammerspoon2/init.js`，没有专用配置格式或入口函数；`hs.appinfo.configPath` 和 `hs.appinfo.configDir` 可查路径，`hs.reload()` 或菜单 Reload Config 触发重载，默认只重建 JS 运行时并重新求值 `init.js`，可选 Relaunch on reload 获得干净进程；`hs.openConsole()` 打开日志/REPL，`hs.docs.show()` 打开离线 API 文档。
- 🔄 **运行态对象**：绑定热键、启动定时器/任务、显示窗口等处于运行态的对象会连同回调持续运行，即使没有 JS 引用；要控制或停止必须保留引用并调用 `stop()`、`disable()`、`hide()`、`terminate()` 或 `destroy()`，丢弃引用不会停止。未启动或已停止的非运行对象按普通 JS 值被 GC；`hs.reload()` 停止全部，`hs.activeObjects()` 可列出当前运行对象。
- 🎯 **热键绑定**：`hs.hotkey.bind(mods, key, onPress, onRelease)` 支持任一回调为 `null`，返回对象提供 `enable()`、`disable()`、`isEnabled()`、`destroy()`；`hs.hotkey.bindSpec(spec)` 接受 `mods`、`key`、`pressed`、`released`、`repeat` 和用于自描述的 `message` 字段。
- 🔍 **事件监听**：多数状态变化模块采用 `on()`/`off()`/`once()`，首个参数为事件名，覆盖剪贴板、应用启动退出、USB、Wi-Fi、电源等；`off()` 按函数身份移除监听，因此用 `on()` 时需保留回调引用，`once()` 自动移除。`hs.ax.on(element, notification, listener)` 参数顺序不同，监听器绑定到具体辅助功能元素。
- ⚠️ **监听启动失败**：`on()`/`once()` 正常返回意味着监听已注册且系统 watcher 已运行；若缺少硬件、辅助功能权限或目标应用退出等导致 watcher 无法启动，会抛出 `Error` 并记录到 Console，且不会注册，可稍后重试；配置需继续运行时可包在 `try`/`catch` 中。
- 🧩 **Watcher 对象**：`hs.location`、`hs.eventtap` 的 `addWatcher()` 及 `hs.fs` 路径监视器返回可配置 watcher 对象而非直接接收回调；`hs.eventtap.addWatcher()` 还接受事件类型数组和仅监听标志，启动后持续运行到显式停止，需保留对象引用。`hs.fs.createPathWatcher(path)` 通过 `setCallback((paths, flags) => ...).start()` 使用，文件系统事件约 1 秒批量延迟，不保证亚秒级交付。
- ⚡ **Promise API**：可能耗时的操作如 AppleScript/JXA、HTTP 请求、启动应用返回 Promise，而非完成回调；`hs.osascript` 的 Promise 即使脚本失败也总是 resolve，需检查 `result.success`，失败时可用 `result.raw` 查看原始输出，其他模块可能 reject，未处理 rejection 会记录到 Console，应加 `.catch()`。`hs.application.launchOrFocus(bundleID)` 同样返回 Promise 并给出是否成功。
- 💻 **窗口操作**：`hs.window` 提供直接查询和单窗口操作，没有持久化 filter/subscription/layout 系统；`hs.window.focusedWindow()` 获取焦点窗口，给可设置的 `win.frame` 赋新的 `HSRect` 可一步移动并调整大小，`HSPoint`/`HSRect`/`HSSize` 提供几何计算，`centerOnScreen()` 可直接居中。
- 🎨 **声明式 UI**：`hs.ui` 用链式构建器一次性创建声明式树：`hs.ui.window({x,y,w,h})` 后接 `.vstack()`/`.hstack()`/`.zstack()` 容器、`.text()`/`.image()`/`.button()`/`.rectangle()`/`.circle()` 内容、`.fill()`/`.frame()`/`.font()`/`.foregroundColor()` 样式及 `.onClick()`/`.onHover()` 交互，容器以 `.end()` 关闭，最后 `.show()`；没有向已有窗口追加元素的 API，结构变化需重建新树并显示。
- 🧠 **响应式更新**：窗口显示后的动态内容通过响应式值更新：用 `HSString`/`hs.ui.string(...)`、`HSColor.hex(...)`/`.rgb(...)`/`.named(...)` 或 `HSImage` 创建值，传入元素后调用该值的 `.set()`，屏幕元素自动更新，无需再操作窗口对象；示例中 `clockText`、`clockWindow` 和 `clockTimer` 都需保持可达，隐藏窗口若之后要再显示也需保留引用。
- 🔗 **require 多文件**：`require(path)` 以 Node 风格加载模块，通过 `module.exports`/`exports` 导出函数、常量、配置对象或 `HSRect`/`HSColor` 值；本地文件必须带 `./` 或 `../`，`require("foo.js")` 与 `require("./foo.js")` 不同；绝对路径和 `~/...` 可用，`.js` 可省略，目录查找 `index.js`，`.json` 自动解析，模块按解析路径缓存并重复返回同一 exports 对象。
- 🛡️ **作用域规则**：每个被 require 的文件顶层代码运行在私有函数作用域，声明对 `init.js` 和其他 required 文件不可见，只能经 `module.exports` 传递；`init.js` 是例外，在真正全局作用域运行，因此 required 文件可读取 `init.js` 顶层声明，但反向不可，两个 required 文件也不能互相看到声明。
- 📚 **延伸文档**：API Reference 覆盖所有模块和类型的完整参数与示例；安装或分享打包自动化看 Spoons guide，TypeScript 配置看 TypeScript guide，从 Hammerspoon 1 迁移看 migration guide。

### [npm 暂存包批量批准发布 - GitHub Changelog](https://blog.github.com/changelog/2026-11-30-npm-batch-approval-releases-for-staged-packages/)

npm 于 2026 年 11 月 30 日发布 Staged Publishing Plans，允许维护者将多个已暂存的包版本按每个包最多一个版本组合成单个批次，并在一次 2FA 批准下统一发布。该机制面向多包 monorepo 发布场景，减少逐包逐版本审批，并避免发布过程中部分包已上线而依赖包尚未上线导致安装失败。

- 🚀 **正式发布**：npm 发布 Staged Publishing Plans，支持对 staged publishing 的多个包版本进行批量审批和发布，主要影响需要一次发布多个包版本的维护者与 monorepo 团队。
- 🧩 **批量绑定**：维护者可将多个 staged 版本组合为一个 grouped batch，每个包最多包含一个版本；整个批次只需一次 2FA 批准，且批准绑定当时展示的确切包和版本集合。
- ⚡ **审批简化**：此前 staged publishing 会为每个发布单独发起 2FA challenge，多包发布意味着每个包和版本各需一次批准；新机制将多包 monorepo 发布缩减为一次批准。
- 🔄 **发布协调**：过去批量发布可能出现部分包已发布、依赖的兄弟包尚未发布的时间窗口，从而在发布过程中破坏安装；Publishing Plans 将整个批次作为一次发布进行协调。
- 🔮 **后续方向**：npm 表示该能力也是让 staged publishing 成为使用 bypass-2FA 访问令牌的 monorepo 发布者可用的可行的强制性回退方案的一步。

### [AST Explorer](https://ast-explorer.dev/)

总结失败：模型未返回符合格式的摘要。

### [热门购物网站上发现使用 WebRTC 的信用卡侧录脚本 — InfoHawk News](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer)

2026 年 11 月 27 日披露，黑色星期五前一周，Lascana、Samsonite、American Tourister、Revolve 和 FWRD 的电商站点被植入基于 WebRTC 的信用卡盗刷脚本；在接到通报后，相关代码于 11 月 24 日至 25 日被移除。攻击只针对移动端结账页，在商店校验支付前读取卡号、有效期、安全码及姓名、地址、电话和邮箱，并通过 Cloudflare TURN 中继与 WebRTC 数据通道外传，凸显支付页第三方脚本和追踪像素的供应链风险。

- ⚠️ **受影响范围**：五个站点分别因被篡改的 Quorum 营销像素、被编辑的 Seers cookie-banner 设置、Revolve 自有 CDN 上的被篡改文件而受影响；Lascana 与 Quorum 于 11 月 24 日移除，Samsonite 和 American Tourister 的代码于 11 月 24 日 14:25 UTC 移除，Revolve 于 11 月 25 日确认移除；尚不清楚实际有多少购物者信息或支付凭据被捕获。
- 🐛 **实测窃取**：在 Lascana 结账页的实测中，脚本将测试卡信息发送至第三方；目标是卡号、有效期、安全码以及姓名、地址、电话和邮箱，且在商店校验支付前完成，因此订单被拒或取消时卡信息也可能已被窃取，消费者页面不会显示异常。
- 🧩 **攻击链**：加载器可经同意横幅、零售商 CDN 文件、共享营销像素或站点 HTML 进入，从 S3 桶加载 `Insds.js` 或 `gtage.js`；只在小型或触摸屏结账页启用，Samsonite 版本仅限 `/checkout`。随后 `GET /_cf/ice` 获取中继信息、`POST /_cf/rel` 向 `northbridgeads[.]com` 发送 WebRTC offer，实际使用 `turn.cloudflare.com` 中继；代码分块经 WebRTC 数据通道到达，按 SHA-256 摘要校验后用 `eval` 执行，数据也经同一通道回传，从而避开 `connect-src`。
- 🛠️ **阻断要点**：在每个收款页面设置 `connect-src` 规则，只列出实际使用的 host，可阻断 WebRTC 开启前所需的两个 Web 请求；这样无论哪个被篡改文件尝试加载加载器，盗刷脚本都无法到达。
- 🔍 **排查指标**：在页面源码、标签管理器、同意横幅和 CDN 中查找 `<brand>-static.s3.amazonaws[.]com` 的 `Insds.js`、`gtage.js`；检查 `qscripts.s3.amazonaws[.]com/pscript.js` 末行；Seers 配置的 URL 字段若藏有带 `onerror` 的隐藏图片需移除；手机尺寸触摸屏结账步骤查 `/_cf/ice`、`/_cf/rel`、`*.northbridgeads[.]com`；并搜索 `KghRtc`、`rtc-signal-v1`、`quickfetch`。
- 🏢 **供应链风险**：网站常经标签管理器从不受控服务器加载第三方代码，这些代码拥有与站点自身脚本相同权限，可读写页面、监听输入并继续加载代码；登录、个人信息和支付页不应加载营销脚本，卡字段应放在隔离支付框架中，第三方标签应完全移出这些页面。
- 🌐 **同类事件**：2026 年 11 月 16 日，攻击者据报利用 Optimizely Web Experimentation 缺陷向客户项目添加恶意代码，由 Optimizely 服务器投递到 178 个组织站点，包括 Zoom、BBC 和 CNN，站点自身代码无需改动。
- 💡 **用户处置**：担心卡被盗刷时，应检查近期账单中的陌生扣款，立即联系银行或发卡机构报告欺诈并换卡，并在显示扣款的账单后 60 天内提交书面争议；美国联邦法律下未授权信用卡扣款责任上限为 50 美元，若仅卡号被盗通常为零，借记卡保护较弱且取决于报告速度。

### [AWS Lambda 新增对 Node.js 26 的支持 - AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-nodejs-26/)

AWS Lambda 于 2026 年 11 月 20 日新增对 Node.js 26 的支持，覆盖 Lambda Web Functions 与 Lambda Event Functions，并可作为托管运行时以及基础容器镜像（仅 Event Functions）使用；Node.js 26 是当前最新 LTS，官方预计安全与缺陷修复支持至 2029 年 4 月，这意味着开发者可在 Lambda 上使用 Temporal API、Fetch API 增强等新特性，并沿用现有部署与工具链。

- 🚀 **正式支持**：AWS Lambda 支持使用 Node.js 26 创建无服务器应用，覆盖 Lambda Web Functions 和 Lambda Event Functions。
- 🧩 **运行时与镜像**：Node.js 26 可作为托管运行时使用，也可作为基础容器镜像使用，但基础容器镜像仅适用于 Event Functions。
- 🔄 **自动更新**：AWS 会在托管运行时和基础镜像的更新可用时自动应用更新。
- 🗓️ **LTS 支持**：Node.js 26 是最新长期支持版本，预计获得安全与缺陷修复直至 2029 年 4 月。
- ⚡ **新特性**：在 Lambda 中可使用 Node.js 26 的 Temporal API 简化日期、时间和时区处理，并受益于 Fetch API 增强。
- 🛠️ **工具链**：可配合 Powertools for AWS Lambda (TypeScript) 使用，并可通过 Lambda 控制台、AWS CLI、AWS SAM、AWS CDK 和 AWS CloudFormation 部署和管理应用。
- 🌐 **区域可用**：Node.js 26 运行时已在所有提供 Web Functions 和 Event Functions 的区域可用。

### [Vite 8.4 发布了！| Vite](https://vite.dev/blog/announcing-vite8-4)

Vite 8.4 于 2026 年 11 月 26 日发布，重点强化开发服务器的文件访问安全：在原有基于块列表的 server.fs 检查之外新增基于允许列表的严格模式，同时带来动态导入重试、CSS url() 中的子路径导入、重复 CLI 进程检测、Wasm 源阶段导入等改进，并首次提供高度实验性的 SSR 打包开发模式。

- 🛡️ **允许列表文件检查**：server.fs 原有的块列表方案需逐一列出敏感文件，且需不断修补文件系统与 HTTP 解析导致的绕过；8.4 引入更严格的允许列表检查。新增 server.fs.strict: 'extended'，将检查扩展到插件加载的模块，并让 Vite 登记通过 import 及 CSS url() 等方式引用的模块。
- ⚙️ **严格模式启用方式**：将 server.fs.strict: 'extended' 与 server.fs.allow: [] 组合，即可启用允许列表方案：仅允许入口点及其传递引用的文件被访问。Vite 计划在下一个大版本中默认切换到该方案。
- 🔧 **插件安全模块登记**：若插件生成的模块通过 import 之外的方式引用资源，可调用 this.environment.addSafeModule 登记，用户无需手动把被引用模块加入 server.fs.allow。
- 🔄 **动态导入重新获取**：HTML 规范于今年 7 月更新，允许浏览器对失败的动态导入模块请求进行重试，Chrome 156+、Firefox 155+、Safari Technology Preview 252 已实现。Vite 8.4 改进 preload helper，使动态 chunk 对应的 CSS 在动态导入重新执行时一并重新获取。
- 🧩 **CSS url() 子路径导入**：Vite 此前已支持 subpath imports，但 CSS url() 因与 hash URL 冲突而不支持；现在 Vite 先尝试按子路径导入解析，失败则回退为原始 hash URL。官方建议优先使用子路径导入而非 resolve.alias 或 tsconfig paths，因为 Node.js 与 TypeScript 均支持。
- ⚠️ **重复 CLI 进程检测**：当同一项目已有开发服务器运行且选项相近时，Vite 会报错退出，提示已在 http://localhost:5173/ 发现另一个进程及其 PID，可通过 --bypass-lock 跳过该检查。
- 📦 **Wasm 源阶段导入**：支持以源阶段导入 Wasm 文件并直接获得 WebAssembly.Module 值，再传给 WebAssembly.instantiate。TypeScript 7.1 将支持该语法（目前处于 beta）；其稳定后，Vite 将建议用它取代 Vite 专有的 .wasm?init 特性。
- 🧪 **SSR 打包开发模式**：提供高度实验性的 SSR bundled dev mode 支持，作为面向元框架的打包开发模式基础，后续仍将持续完善。

### [Rslib 1.1 发布公告 - Rslib](https://rslib.rs/blog/v1-1)

Rslib 1.1 于 2026 年 11 月 26 日发布，新增自动生成 package.json exports 和基于 TypeScript 7.1 Beta Content Mappers 的类型声明生成能力，并默认启用 Rspack 新 runtime mode 与新缓存实现，同时采用 SWC Next 加速声明文件解析；此外还包含 Wasm 内联、Solid v2、模块 ID 缩短、构建缓存可靠性和发布指南等改进。

- 📦 **自动生成 exports**：设置 `exports: true` 后，Rslib 会根据构建输出自动写入 `package.json` 的 `exports` 字段，保持包导出与产物同步；示例中 ESM 和 CommonJS 两个入口 `index`、`date` 分别映射到 `import` 和 `require` 路径。
- 🧩 **TypeScript 7.1**：支持用 TypeScript 7.1 Beta 生成类型声明，并可通过 `Content Mappers` 扩展到更多文件类型；在 `tsconfig.json` 的 `contentMappers` 中注册包名和扩展名后，Rslib 生成声明时会自动加载映射器，例如从 CSS Modules 类名推导类型。
- 🔄 **新 runtime mode**：默认使用 Rspack 新 `runtimeMode: 'rspack'`，运行时以命名 ESM 导出暴露模块加载器、模块工厂和辅助函数，产物 chunk 只导入用到的绑定，便于下游打包器静态分析和 tree shaking；旧 `webpack` 模式则是单个 `__webpack_require__` 挂载多个 helper。
- ⚡ **新缓存实现**：默认启用 Rspack 新缓存实现，目标是减少磁盘占用和缓存写入开销并提升恢复可靠性；Rspack 基准中磁盘占用约减少 79%，冷构建峰值内存约下降 16%。
- 🛠️ **声明解析加速**：集成 SWC Next 的 `@swc-next/parser` 和 `@swc-next/walker` 解析声明文件以重写导入路径，替代 `@ast-grep/napi`；安装体积约缩小 10%，导入路径重写耗时约减少 60%–70%，例如 `@rspack/core` 从 19.8 ms 降至 5.6 ms，`@rslib/core` 从 2.5 ms 降至 1.0 ms。
- 📦 **Wasm 内联**：支持用 `?inline` 将 Wasm 二进制嵌入 JavaScript 输出，使其随 JavaScript 文件一起发布和加载。
- 🎨 **Solid v2**：可使用 `create-rslib` 创建 Solid v2 项目。
- ⚙️ **模块 ID 缩短**：当 `output.target` 为 `'web'` 时，构建默认使用 `compact-hashed` 模块 ID，以更短且稳定的 ID 减小输出体积。
- 🛡️ **缓存可靠性**：`.env` 文件变更和 Rslib 升级现在会使相关构建缓存失效，确保重建使用最新配置和版本。
- 📚 **发布指南**：新增发布指南，覆盖版本管理、npm 发布、Agent Skills 交付以及 GitHub Actions 集成。

### [Node.js — Node.js 26.14.0 (LTS)](https://nodejs.org/en/blog/release/v26.14.0)

Node.js 26.14.0 'Lithium' LTS 于 2026-11-30 发布，在 LTS 线上集中加入多项 semver-minor 能力，包括 child_process 的 subprocess.timedOut、fs.mkstemp()、--experimental-strip-private-modules、test_runner 的 mockReturnValue 与 Promise 辅助、worker 启动快照预加载 streams、zlib 的 crc32c，并伴随 AbortSignal 提速、HTTP body spans 批处理以及 npm 11.21.3、V8/TLS/QUIC/SQLite/VFS 等更新和修复。

- 🚀 **LTS 发布**：Node.js 26.14.0 'Lithium' (LTS) 于 2026-11-30 发布，面向 LTS 用户提供 Windows x64/ARM64、macOS Intel/Apple Silicon、Linux x64/PPC64LE/s390x/ARM64、AIX PPC64 安装包或二进制及源码。
- 🧩 **child_process 超时状态**：新增 semver-minor 的 `subprocess.timedOut`（#66639），在 child_process 子进程对象上暴露超时状态。
- 🧩 **临时文件创建**：`fs` 新增 semver-minor 的 `mkstemp()`（#66484），扩展原生临时文件创建能力。
- ⚡ **AbortSignal 提速**：`lib` 对 `AbortSignal` 进行提速，作为 semver-minor 变更合入（#66789）。
- 🧪 **测试运行器增强**：`test_runner` 新增 semver-minor 的 `mockReturnValue` 和 Promise 辅助（#66631），便于对返回值与异步 Promise 行为进行 mock。
- 📦 **私有模块剥离实验开关**：`module` 新增 semver-minor 的 `--experimental-strip-private-modules` 实验性标志（#63869），仍带 experimental 限定。
- 🧩 **process 终结回调注销**：`process` 的 finalization 接口现在返回注销函数（#66482，semver-minor），调用方可用它取消已注册的终结回调。
- ⚡ **worker 快照预载流**：`worker` 将 streams 预加载进启动快照（#66311，semver-minor）。
- 📦 **zlib crc32c**：`zlib` 新增 semver-minor 的 `crc32c` 校验接口（#66828），并为 `ZipEntry` 增加原始内容读取方法（#66801）。
- 🌐 **依赖升级**：升级 npm 至 11.21.3，nghttp3 至 1.19.0、nghttp2 至 1.71.0、ngtcp2 至 1.26.0、simdjson 至 5.1.1、Amaro 至 1.3.0，并合入多项 V8 backport 与 cherry-pick。
- 🛡️ **安全与 TLS 修复**：修复 inspector WebSocket 帧解码越界读取（#64618）；TLS 拒绝包含禁用码点的 hostname（#67254）；net 在 BlockList 对端地址不可用时 fail closed（#66640）；并处理 X.509/OpenSSL 错误与权限模型 cwd 读取授予问题。
- 🔄 **HTTP 解析与别名兼容**：HTTP 解析器按 execute 批量处理 body spans（#67187，semver-minor）；同时重新引入 `_http_*` 别名（#67546），兼容相关内部模块迁移到 `internal/http` 后的引用。
- 🧭 **模块解析调整**：`module` 增加 Web Worker 线程的 `worker` 条件（#66635），避免 ESM 格式检测中重复解析 `package.json`（#66982），并修复 `module.register()` hooks 线程上的 `require(esm)`（#66770）。

### [Node.js — Node.js 24.23.0 (LTS)](https://nodejs.org/en/blog/release/v24.23.0)

Node.js 24.23.0「Krypton」LTS 于 2026-11-30 发布，带来多个 SEMVER-MINOR API：`Buffer.stringLength()`、`buffer.isLatin1`、HTTP 头校验函数、`perf_hooks` 直方图 `diff()`/`snapshot()`、`--test-coverage-include-all`，并让 `process.ref`/`unref` 从实验性毕业；同时集中改进 HTTP、流、WebCrypto、权限模型和依赖版本，Alpine Linux 被提升为 tier 2 支持。

- 🚀 **LTS 发布**：Node.js 24.23.0「Krypton」于 2026-11-30 发布为 LTS，由 @aduh95 发布，提供 Windows、macOS、Linux、AIX 等安装包和源码，面向 24.x LTS 用户。
- 📦 **Buffer API**：`buffer` 新增 `Buffer.stringLength()` 和 `buffer.isLatin1`，均为 SEMVER-MINOR；同时修复大 Buffer 负索引及奇数 UTF-16LE `indexOf` 起始位置问题。
- 🛡️ **HTTP 头校验**：`http` 新增 `isValidHeaderName()` 与 `isValidHeaderValue()`，用于在应用层校验 HTTP 头名称和值，属于 SEMVER-MINOR API。
- ⚡ **HTTP 性能**：HTTP 服务端路径减少 raw header name 分配、缓存 parser callbacks、避免响应对象进入 dictionary mode、避免热路径 `toLowerCase`，并规范化 CONNECT 请求路径、保留 socket 错误作为响应错误 cause。
- 📊 **Histogram 增强**：`perf_hooks` 新增 `histogram.diff()`、`histogram.snapshot()`，强化 histogram CBOR 导入校验，并修复 `uvMetricsInfo` 计数器截断、PerformanceObserver 计数泄漏和快照反序列化后的 GC 跟踪。
- 🔄 **Process 稳定化**：`process.finalization` 注册后返回注销函数并标记为 release candidate；`process.ref`/`unref` 从实验性毕业；`nextTick` 资源改用 class 实现。
- 🧪 **Test runner**：`test_runner` 改用 `AsyncLocalStorage` 替代 `async_hooks`，新增 `--test-coverage-include-all`，扩展 tag filter 布尔表达式 DSL、`t.assert` mock 调用断言，并改进 `--test-isolation=none` 的加载错误报告。
- ⚙️ **Crypto/WebCrypto**：WebCrypto/crypto 侧重移除密钥导出、KEM、RSA-OAEP、verify setup 等锁，Argon2 派生不再依赖 worker threads，使用后端 cSHAKE/KMAC，允许短 AES-GCM IV，处理 PBKDF2 迭代上限并补强多项输入校验。
- 🔄 **Streams/WebStreams**：流实现修复 `pipeTo` 的 async context 与 writer 释放断言，拒绝 `WritableStream` close 期间写入，改进 Broadcast/SyncShare 背压与取消，支持 `Utf8Stream.write()` 的 `ArrayBufferView`，并修复 pipeline 尾部死锁。
- 🧩 **Module 修复**：`module` 修复 package map 下 `require` 导入、规范化 package map 路径、避免每次 `require()` 分配 cache key 字符串，并让 portable compile cache 不再按 uid 拆分。
- 🐛 **FS 修复**：`fs` 停止递归 `mkdir` 对 ENOENT 的无限重试，修复负零文件描述符崩溃，并在丢弃 `FileHandle` transfer 及 fd 0 文件流场景正确关闭描述符。
- 🛡️ **安全与权限**：`net` BlockList 在 peer address 不可用时 fail closed；TLS 拒绝含禁用码点的 hostname；权限模型在删除覆盖目录时保留显式 fs grants；`child_process` 向子进程传递 config-file 权限标志。
- 🌐 **平台支持**：Alpine Linux 被提升为 tier 2 支持；构建侧增加 Python 3.15 支持、macOS/Linux clang PGO、macOS runner/Xcode 更新，并修复 `--shared-brotli`、`--shared-simdutf` 等共享库构建。
- 📦 **依赖更新**：升级 npm 至 11.21.3、nghttp2 至 1.71.0、nghttp3 至 1.19.0、ngtcp2 至 1.26.0、simdjson 至 5.1.1、zlib 至 1.3.2.1-motley，并包含多项 V8 backport。
- 🐛 **zlib 修复**：`zlib` 修复 `decodeStrings: false` 时 abort、reset 后 brotli 参数与字典丢失，并拒绝 gzip/deflate 不完整输出或 zstd frame 未完成时的 reset。

### [ESLint v10.16.0 发布 - ESLint - 可插拔的 JavaScript 代码检查工具](https://eslint.org/blog/2026/11/eslint-v10.16.0-released/)

ESLint 发布 v10.16.0 小版本更新，重点是通过更新 `@eslint/config-array` 加快配置对象合并，并为多条核心规则补充建议，同时修复 TypeScript 语法、配置错误格式化等边界问题；该版本为 minor 升级，用户无需额外迁移。

- 🚀 **正式发布**：ESLint v10.16.0 于 2026-11-27 发布，属于 minor 升级，新增功能并修复上一版本发现的多个 bug。
- ⚡ **配置合并提速**：`@eslint/config-array` 更新至 `^0.23.7`，采用更快的配置对象合并实现；在匹配配置对象数量中等至较多的基准中，计算文件最终配置的步骤约快 2 倍。配置合并只是 ESLint 运行的一部分，总 lint 时间影响取决于项目，用户无需改动。
- 💡 **规则建议增强**：`no-new-native-nonconstructor` 新增建议，将无效构造函数调用转换为有效函数调用；`no-eq-null` 新增建议，将 `==`/`!=` 比较改为 `===`/`!==`，可选择是否包含 `undefined`；`eqeqeq` 增加包含 `undefined` 的比较建议。
- 🐛 **TypeScript 边界修复**：`no-shadow` 处理 `TSImportEqualsDeclaration` 类型导入；`no-use-before-define` 处理 heritage 和 qualified types；`no-invalid-this` 处理被调用方上的 TS 断言；`getOpeningParenOfParams` 跳过类型参数。
- 🛠️ **其他修复**：`no-unused-vars` 建议处理尾随逗号；配置错误格式化处理循环引用；为 `calculateConfigForFile()` 增加 `ESLint.CalculatedConfig` 类型。
- 📚 **文档维护**：修复 Node.js API 文档拼写错误，更新 README，并补充 Project Leads 说明。

### [GTKX 2.0 已发布 | GTKX](https://gtkx.dev/blog/gtkx-2-0)

GTKX 2.0 发布，把 React 组件式开发带到 Linux 的 GTK 与 Adwaita：用 TypeScript 编写 React 组件并渲染真实 GTK/Adwaita 控件，Node.js 承载进程并运行 GLib 主循环，可复用 npm 生态与 Vite/Vitest 工具链；2.0 将 1.6 的 opt-in 行为转为唯一行为，移除 1.x 弃用 API，并强化默认 Adwaita 绑定、GJS 风格 GObject API、Storybook、标签页导航、测试、部署与升级流程。

- 🚀 **正式发布**：GTKX 2.0 已发布，面向 Linux 上的 GTK 与 Adwaita，不追求跨平台子集；应用是普通 Node 程序，可运行 GLib 主循环并使用 npm 包，开发和测试基于 Vite 与 Vitest。
- 🔄 **从 1.x 升级**：1.6 中通过 opt-in 标志预览的 2.0 行为成为唯一行为，1.x 弃用 API 已移除；升级前应阅读 Upgrading to 2.0，其中列出移除项与迁移命令，并说明发布日如何绕过包管理器 release-age 门禁选中旧 CLI 的问题；1.x 安全更新随本版结束。
- 📦 **绑定与构建**：GTK 和 Adwaita 始终绑定，gtkx.config.ts 的 libraries 只列出额外命名空间；生成的类注册自身定义，生产构建仅保留应用实际触达的绑定，以缩小构建体积。
- 🧩 **JSX 与资源**：JSX 元素来自按命名空间拆分的子路径 @gtkx/jsx/gtk 与 @gtkx/jsx/adw；资源从所在位置以 ?resource、?icon、?font 或 ?url 后缀导入。
- 🧠 **GObject API**：更多 GObject API 采用 GJS 形态：用 new GLib.Variant(signature, value) 构建 Variant 并用 deepUnpack() 读取，应用通过 application.runAsync(argv) 运行，记录构造器调用原生 new，bindPropertyFull 接受 GJS 风格转换，构造对象时传入未知属性抛 TypeError，使 GJS 示例迁移改动更少。
- 🧪 **Storybook**：gtkx storybook 打开原生 Storybook 浏览器，可浏览项目故事、编辑参数、记录操作并实时查看修改；同一批故事可在 Vitest 中作为测试夹具运行。
- 🧭 **标签页导航**：来自 @gtkx/navigation 的 createTabViewNavigator 可在 AdwTabView 中以标签页打开任意数量文档，并提供标签栏与标签概览。
- ✅ **键盘测试**：userEvent 按键盘方式发送按键：每个键送达当时聚焦的控件，无控件处理的键交给窗口绑定，因此 {Tab} 可移动焦点。
- ⚙️ **部署与升级**：gtkx deploy --arch x64,arm64 一次为两种架构构建包，deploy.architectures 设置默认架构；gtkx upgrade 将项目或工作区内所有 GTKX 包迁移到同一版本并安装，从 2.0 起升级到下一版本只需一条命令。
- ⚠️ **运行要求**：GTKX 2.0 要求 Node.js 26.7+ 和 React 19.3+，@gtkx/testing 要求 Vitest 5；所有包仅提供 ESM，应用需设置 `"type": "module"`。

### [更新至 9.0 | Capacitor Documentation](https://capacitorjs.com/docs/updating/9-0)

Capacitor 9 升级指南面向从 Capacitor 8 迁移的应用，核心变化包括 Cordova 兼容层改为按需接入、iOS 改用 SwiftUI 入口、Android 升级到 AGP 9/Gradle 9 并默认启用 R8、CLI 与 NodeJS 基线提高，以及官方插件升至 9.0.0 后的默认值和权限调整。升级可通过 npx cap migrate 自动处理模板内的改动，但自定义原生代码、旧项目残留引用和平台配置仍需手动审计，否则可能出现构建失败、链接或方向锁定失效。

- 🛠️ **迁移入口**：安装 @capacitor/cli@latest 后运行 npx cap migrate，再执行 npx cap sync 生成依赖已安装插件的原生文件；迁移只可靠处理与模板匹配的内容，未完成步骤会输出到终端，iOS 迁移后需按验证清单检查。
- 🧩 **Cordova 可选**：Capacitor 9 仅在检测到 Cordova 插件时接入 Cordova 兼容层；Android 将 Cordova 运行时拆到 capacitor-cordova-android 模块，iOS 不再默认把 CapacitorCordova 加入 Podfile 或 Package.swift。需要保留时在 Capacitor 配置中设置 forceCordovaInclusion 为 true。
- ⚠️ **Cordova 清理风险**：旧 Android 项目若残留 capacitor-cordova-android-plugins 引用，在无 Cordova 插件时会因 cdvPluginPostBuildExtras 导致 Gradle 构建失败；npx cap migrate 只删除与 Capacitor 8 模板完全一致的行，需检查 settings.gradle 和 app/build.gradle，且其删除 repositories 块可能连 app/libs 的 .aar 配置一并移除。
- ⚡ **CLI 与运行时要求**：cap run 的 --live-reload、--host、--port、--https 合并为 --url，需直接传入开发服务器打印的完整 URL；Capacitor 9 要求 NodeJS 24 或更高，建议使用最新 LTS。
- 🏢 **Android 构建基线**：要求 Android Studio 2026.1.4+、AGP 9.4.1、Gradle 9.8.2，minSdkVersion 26、compileSdkVersion 37、targetSdkVersion 37；需清理 AGP 9 写入 gradle.properties 的旧标志，移除 app/build.gradle 中显式 targetSdkVersion，并将默认 ProGuard 文件改为 proguard-android-optimize.txt。
- ⚙️ **Android 依赖调整**：AndroidX Core 升至 1.19.1，core-ktx 合并进 core，旧 core-ktx 依赖可能造成重复类；AGP 9 内置 Kotlin 2.2.10，需移除单独 kotlin-android 插件和 kotlin-stdlib 依赖，移除 jcenter()，google-services 升至 4.5.0。Gradle 9.6 起隐式变量查找被弃用，需在 app/build.gradle 显式声明 variables.gradle 中的版本变量。
- 📦 **Android R8 与网络权限**：release 构建默认启用 R8，即 minifyEnabled true，需测试 release 包；如只需关闭可设回 false。targetSdk 37 下访问本地网络需声明并运行时申请 ACCESS_LOCAL_NETWORK，互联网连接不受影响，Capacitor 未内置申请该权限的插件。
- 🎨 **Android 边到边**：Capacitor 9 模板在 MainActivity 启用 edge-to-edge，System Bars 的 native 和 css 处理都依赖它；npx cap migrate 会在继承 BridgeActivity 的 Activity 中插入 EdgeToEdge.enable(this) 或 enableEdgeToEdge()，无法自动处理时需按输出手动修改。
- 🎨 **iOS SwiftUI 入口**：iOS 从 UIKit AppDelegate 启动改为 SwiftUI App struct：新增 App.swift 和 CapacitorView.swift，AppDelegate 通过 @UIApplicationDelegateAdaptor 保留并改为 NSObject，SceneDelegate 清空，删除 Main.storyboard，Info.plist 的 UIApplicationSceneManifest 精简为 UIApplicationSupportsMultipleScenes，@main 从 AppDelegate 移除。要求 Xcode 27 和 iOS 16.0+。
- 🔗 **iOS 链接与方向**：URL scheme 和 universal link 通过 App.swift 的 .onOpenURL 与 .onContinueUserActivity 转发到 SceneDelegateProxy；不要在 SceneDelegate 实现 scene(_:openURLContexts:) 或 scene(_:continue:)，否则会截走 SwiftUI 投递。AppDelegate 需新增 application(_:supportedInterfaceOrientationsFor:) 转发到 ApplicationDelegateProxy，保证 ScreenOrientation.lock() 生效。
- 🧩 **iOS SPM 变化**：SPM 项目改为从 node_modules/@capacitor/ios 源码编译 Capacitor，不再下载 capacitor-swift-pm 预编译包，也不再使用 debug.xcconfig 和 CAPACITOR_DEBUG；Package.resolved 应加入 ios/App/CapApp-SPM/.gitignore。首次更新后构建更慢，Xcode 解析失败时可重置包缓存。
- 🧪 **插件默认值变化**：官方插件升至 9.0.0；Splash Screen 的 launchFadeOutDuration 默认值由 200 改为 0；System Bars 的 insetsHandling 默认由 css 改为 native，不再注入 --safe-area-inset-*，依赖这些变量的 CSS 应改用 env(safe-area-inset-*)，或把 insetsHandling 设回 css。
- 🛡️ **权限与 API 限制**：InAppBrowser v5 不再声明 ACCESS_COARSE_LOCATION 和 ACCESS_FINE_LOCATION，如需在打开网页中使用定位要自行加入 Manifest；Push Notifications 在 iOS 不再支持已弃用的 alert 展示选项，改用 banner 和/或 list；Contacts 权限受 Google Play 限制，可能需要调整应用。
- 🔍 **自定义原生代码审计**：需检查自定义 AppDelegate、SceneDelegate 和插件：移除 SwiftUI 入口外的 UIWindow 配置、旧的 application(_:open:options:) 或 application(_:continue:restorationHandler:) 逻辑、SceneDelegate 的链接方法，以及 UIApplication.shared.applicationState、tmpWindow、TmpViewController 等旧模式；自定义方向锁定逻辑需合并到 application(_:supportedInterfaceOrientationsFor:) 中。

### [更新日志：Cypress 应用 | Cypress 文档](https://docs.cypress.io/app/references/changelog#16-4-0)

Cypress 在 2026 年 9 月至 12 月间连续发布 16.5.0 至 16.0.0 多个版本，重点转向原生浏览器网络拦截、HTTP/2 支持、性能与内存优化、AI 代理协作以及安全性加固，同时包含多项破坏性变更和回归修复。

- 🚀 **16.5.0 发布**：Cypress 16.5.0 可在未传 `--config-file` 时自动发现 `cypress.config.mts` 或 `cypress.config.cts`，并修复截图期间 `requestAnimationFrame()` 回调时间、`cypress.config.cjs` 在 module 类型项目中写入 import/export 后加载失败等回归。
- 🚀 **Agent 无头模式**：16.4.0 的 `cypress open` 新增 `--headless`，用于让 `cypress tap` 在 AI 编码代理场景下驱动浏览器且不抢占焦点；该选项要求同时指定 `--e2e` 或 `--component` 及浏览器，`cypress.open()` 对应接受 `headless: true`。
- ⚡ **性能优化**：16.4.0 降低 `cypress open` 与 `cypress run` 的启动时间、内存占用和安装磁盘占用，并优化超大 CI 环境下的 `--record` 启动、长堆栈错误显示、长字符串断言格式化、无 `Content-Type` 的 fixture/static body 拦截响应以及 Launchpad 加载速度。
- 🐛 **回归修复**：16.4.0 修复 16.4.0 及更早版本中的多项回归，包括 Chromium 大文件加载变慢后不再需要 `forceHttp1: true`、headless Firefox 截图变为 1280x719、Apple silicon 上无法清空旧运行资产、Windows 控制台表格宽度、超大 `cy.intercept()` 响应挂起以及视频/音频元数据加载问题。
- 🛡️ **安全加固**：16.3.0 修复 Launchpad GraphQL 服务监听所有网卡且不校验来源的问题，改为仅监听 `127.0.0.1` 并拒绝未知来源；同时修复 16.0.0 引入的测试运行器 WebSocket 端点可被任意网站连接的问题，Chrome、Chromium、Edge 相关端点现拒绝未知来源。
- 🔄 **事件处理**：16.3.0 中在 `setupNodeEvents` 重复注册同一事件时，`before:run`、`after:run`、`before:spec`、`after:spec`、`before:browser:launch` 和 `after:screenshot` 会按注册顺序执行全部处理器，而非只执行最后一个；`before:browser:launch` 与 `after:screenshot` 会接收前一个处理器的结果。
- 🎯 **ARIA 查询**：16.2.0 新增 `cy.getByRole()`，按 ARIA role 和可选 accessible name 查找元素，例如 `cy.getByRole('tab', { name: 'Billing' })`；默认跳过隐藏于无障碍树的元素，传 `{ hidden: true }` 可包含，传 `{ native: false }` 可匹配带 `role` 属性的非原生元素，并像 `cy.get()` 一样重试直到断言通过。
- 🔑 **证书信任**：16.1.0 新增 `trustedCertificates` 配置，在 Chrome、Chromium、Edge 的原生网络路径上声明自签名证书、内部 CA 或 SPKI 指纹后，相关源被视为可信并可跨导航缓存静态资源；Firefox、WebKit、Electron 和 `forceHttp1` 运行不受影响。
- 🧩 **原生网络架构**：16.0.0 在 Chrome、Chromium、Edge 中改用原生浏览器网络拦截并支持 HTTP/2/3，带来多路复用、摆脱六连接上限，并由浏览器校验真实证书；同时不再报告 `req.httpVersion`、拦截响应不再包含压缩头，`forceHttp1` 可临时切回旧网络路径。
- ⚠️ **重大变更**：16.0.0 要求 Node.js 22.x、24.x 或 >=26.x，移除 `Cypress.env()`、`cy.exec()`、`cy.end()` 及多个实验选项，`manageBrowserMemory` 默认启用，`cy.type()` 默认 `keystrokeDelay` 改为 0，可见性默认使用 modern 策略，Cookie/存储命令改为可重试查询命令，组件测试最低支持 Angular 21、Vite 8、Next.js 15.0.4+ 或 16+。

### [发布 24.1.0 · nrwl/nx · GitHub](https://github.com/nrwl/nx/releases/tag/24.1.0)

Nx 24.1.0 于 2026-11-26 发布，核心更新集中在 ESLint v10 默认迁移、Angular Rspack SSR 与开发服务器、UltraCache/Bun/pnpm 缓存与依赖解析、AI 代理集成、Release 边界校验和 Nx Cloud CI 工作流，同时包含大量任务哈希、守护进程、缓存安全与测试目标修复。该版本面向使用 Nx 管理多项目构建、测试和发布的团队，提升新版工具链兼容性、远程缓存可靠性与安全隔离。

- 🚀 **正式发布**：Nx 24.1.0 发布，覆盖核心、Angular/Rspack、ESLint、Vitest、Release、Nx Cloud、.NET/Gradle 等模块，面向多项目工作区的构建、测试、发布和 CI 用户。
- 🧩 **ESLint v10**：linter 默认使用 ESLint v10 并迁移现有工作区；@nx/eslint-plugin 在 ESLint v10 下确保安装 @eslint/js，并将 @eslint/js 和 typescript-eslint 声明为可选 peer。
- 🎨 **Angular Rspack SSR**：angular-rspack 新增从 dev server 提供 SSR 的选项，并修复 SSR 应用刷新、dev-server reload、只注册一次 afterEmit、CORS 限制 localhost、诊断位置和警告文本、预渲染失败按构建错误上报。
- ⚡ **Rspack 2 行为**：angular-rspack 在 rspack 2 上默认关闭 lazy compilation，并让开发构建保留用户 optimization 设置、组件样式压缩，并将 browserslist targets 应用到 scripts、styles 和 runtime。
- 🧩 **UltraCache**：core 可从文件导入精简 UltraCache 配置，默认按录制内容哈希不稳定文件、仅哈希稳定文件并匹配学习到的排除项；任务跳过会回报 tasks runner，dependentTasksOutputFiles 保持在 UltraCache 下并移除覆盖读取。
- 📦 **Bun 与 pnpm**：core 为 Bun 部署输出生成精简 bun.lock，处理 vendored/patched Bun 包、pnpm 全局虚拟存储安装、pnpm workspace overrides 和 catalog: 依赖，并用 POSIX 分隔符为精简 pnpm importers 建键。
- 🛡️ **安全加固**：core 将 undici 升至 7.30.1 以修补安全公告，将 minimatch 升至 11 以避开 10.2.x CVE，并限制图服务为本地同源请求、保护临时安装/缓存/数据目录和守护进程 socket 所有权、过滤远程缓存终端输出、避免凭据和任务参数进入分析或 URL。
- 🧩 **NX_DB_NAME**：core 支持通过 NX_DB_NAME 指定本地数据库名称，便于隔离不同工作区或环境的本地缓存数据库。
- 🧠 **AI 代理集成**：core 检测 Google Antigravity AI agent 并过滤 daemon 环境，支持 GitHub Copilot CLI 的 agentic nx migrate，遵循 --aiAgents=none，并通过 file URL 在 daemon 中导入 AI agent 工具。
- 🔄 **推断目标根目录**：misc 让 ESLint 和 Vitest 的推断目标从工作区根目录运行，并将现有目标转换为该模式；Vitest 原子化测试文件支持 @nx-depends-on。
- 🧪 **原子化测试**：testing 修复原子化 Jest 目标只运行自身测试文件、选择 Jest 运行文件、生成 TS solution 工作区的 spec tsconfig，并为 Playwright 原子化目标引用 spec/输出路径、在 Windows 隐藏配置求值控制台、从 bunx 前缀 webServer 推断 serve 任务。
- 🏢 **发布边界校验**：release 新增可选的 releaseBoundaryCheck，用于检查依赖是否跨越发布边界；发布时只发布由依赖方引入的分组中选中的可发布项目，保留 catalog 中本地依赖协议，并在创建提交和标签后再推送。
- 🏢 **Nx Cloud CI**：nx-cloud 新增 nx cloud ci 作为 ci-workflow provider，并从 ci-workflow 生成 .nx/pipelines/ci.yaml；同时修复 nx-cloud bin 命令行传递、logout URL 参数、客户端 bundle 加载失败恢复。
- 🛠️ **Node 与构建工具**：node 支持 NestJS 12；dotnet 增加 evaluated MSBuild 项目标签并停止在测试项目上推断 publish/run；Gradle 在 9.9+ 解析任务 dependsOn，并将 nxProjectReport 标记为 configuration-cache 不兼容。
- 🐛 **Next.js 与 Storybook**：nextjs 将 Next.js 15 和 16 升级到修复关键 RCE 的版本；storybook 迁移工作区以绕过 dev server 安全公告，并在 stories 或配置变化时重建 build-storybook。
- ⚙️ **任务与守护进程修复**：core 修复大量任务运行与守护进程问题：readyWhen 探测残留进程和匹配命令行、TUI 跨模式计时、并行 run-commands 的 MaxListenersExceededWarning、缓存恢复/存储越界、重复项目图重建、文件锁等待超时，以及失败任务依赖跳过时的退出码。
- 🛠️ **convert-to-inferred**：devkit 让 convert-to-inferred 按项目选择插件选项，跳过 --project 模式下未推断目标，保持 targetDefaults 解析稳定，并解释保留插件 include 列表的原因。
- ⚠️ **移除与默认调整**：core 停止为 preset generators 脚手架 apps 和 libs 文件夹；js 移除已废弃的 classproperties Babel preset 选项；angular 移除 Rspack SSR 应用无法运行的 serve-ssr 目标。

### [未竟之事 | Rich Harris | Svelte Summit 2026 - YouTube](https://www.youtube.com/watch?v=v83Nh7EYJZg)

提供的正文并非技术文章，而是 YouTube 页面底部的导航与法律信息区块，仅包含 About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features、NFL Sunday Ticket 等站点链接，以及「© 2026 Google LLC」版权声明，不含任何产品发布、版本更新或技术机制内容，因此无法整理出实质性的技术周刊摘要。

- ⚠️ **内容缺失**：正文只有站点导航与页脚法律链接，没有任何可提炼的技术主题、事件或产品变更，无法形成有效摘要。
- 📝 **可识别信息**：唯一可确认的具体信息是版权行 `© 2026 Google LLC` 及 `NFL Sunday Ticket`、`How YouTube works`、`Test new features` 等页面入口名称，均属站点框架元素，不构成新闻要点。

### [庆祝 Svelte 十周年](https://svelte.dev/blog/ten-years-of-svelte)

Svelte 迎来十周年，社区在卢布尔雅那举办第三届线下 Svelte Summit 庆祝，并集中公布自定义渲染器、异步 Svelte、开发者工具、Rust 工具链及生态集成等多项进展；在 agentic coding 热潮中，大会现场依然展现出强烈的社区活力。

- 🚀 **实验性自定义渲染器**：Svelte 现可在 experimental 标志后支持自定义渲染器，让开发者用 Svelte 构建原生应用、终端 UI、PDF 以及更多类型的界面。
- 🧩 **Async Svelte 进展**：Async Svelte 正朝生产可用推进，目前尚未宣布正式生产就绪。
- 🛠️ **Vite 开发者工具**：`vite-devtools-svelte` 已迁移到 Svelte 组织，集成 `Vite DevTools`，并正推进 1.0 发布。
- ⚡ **Rust 工具链**：Svelte 核心团队成员 Yuichiro Yamashita 推出用 Rust 编写的统一 Svelte 工具链 `rsvelte`；尚未达到生产可用，但比 JavaScript 等价实现快得多。
- 📦 **Storybook 集成**：Svelte 现已成为 Storybook 的核心框架。
- 📝 **mdsvex 1.0**：面向 Svelte 组件的 Markdown 工具包 `mdsvex` 达到 1.0 版本。
- 🧠 **AI 与代理开发**：大会大量讨论 AI，多项发布与 agentic development 直接相关：开发者工具暴露 MCP server，`rsvelte` 使大量 agent 并发处理大型应用更可行；与会者多自称频繁但态度矛盾的用户。

### [Trigger.dev | 面向持久化 AI 智能体的开源平台](https://trigger.dev/?utm_source=fnf&utm_medium=newsletter&utm_campaign=october&utm_term=js-weekly&utm_content=homepage)

Trigger.dev 是 Apache 2.0 开源的 TypeScript 平台，用于构建和部署持久 AI agents 与工作流，核心能力包括长运行任务、自动重试、队列、实时流、人类审批、AI 可观测性和弹性扩缩容，并按实际执行付费且支持自托管；页面还展示了持久聊天代理示例、Realtime、构建扩展、可靠性机制、近期更新和合规信息。

- 🚀 **平台定位**：Trigger.dev 以 Apache 2.0 开源，面向 TypeScript 开发持久 AI agents 和工作流，提供长运行任务、重试、队列、AI 可观测性与弹性扩展，支持自托管，页面显示 16.9k+ GitHub stars 和 5.1k+ Discord 成员。
- 🧩 **持久聊天代理**：示例用 `chat.agent` 定义 `supportAgent`，工具 `searchDocs` 和 `refundOrder` 声明一次后在 `run()` 中线程化并保持类型；`refundOrder` 设置 `needsApproval: true` 暂停等待人工审批且运行保持存活；`chat.toStreamTextOptions` 接入系统提示、工具审批、压缩、回合中引导和遥测，模型为 `claude-sonnet-4-5`，`stopWhen: stepCountIs(15)`，可承受刷新、重新部署和崩溃并向无 API 路由的前端流式输出。
- 💡 **Agent 模式**：页面列出自主代理、提示链、路由、并行化、编排器和评估器 - 优化器等模式，用于把长运行异步 AI 任务卸载到基础设施，并结合人类在环和响应流。
- ⚡ **弹性与计费**：平台宣称无超时限制，开发者只在实际代码执行时付费，无需管理服务器，部署和扩缩容由 Trigger.dev 处理。
- 🌐 **Realtime**：Realtime 可在应用任意位置展示任务运行状态（进行中、已完成、失败）和元数据，并实时更新 UI；Realtime streams 可转发任意提供商的 LLM 流，把运行中的流式输出管道到前端。
- 🛠️ **运行时自由**：可自定义构建过程、产物和最终容器镜像；支持通过 `requirements.txt` 自动安装包执行 Python、生成 Prisma 客户端并迁移数据库、Puppeteer、esbuild 插件、FFmpeg 二进制、`apt-get` 安装 libreoffice 或 git 等系统包、`additionalPackages`、`audioWaveform` 和自定义构建扩展。
- 🛡️ **重试机制**：任务级 `retry` 可配置 `maxAttempts: 3`、`minTimeoutInMs: 1000`、`maxTimeoutInMs: 5000`、`factor: 2`、`randomize: true`；`catchError()` 支持按错误条件重试，`retry.onThrow()` 在任务内细粒度重试，`retry.fetch()` 按响应自动重试请求，`trigger.config` 可设默认重试；捕获后的错误不重试，抛出错误会触发重试。
- 🔍 **可观测与排障**：提供 LLM 可观测性、日志与追踪、标签、高级运行过滤、运行元数据、批量操作、通过邮件 Slack 或 webhook 的实时告警，以及查询、仪表盘和错误视图；近期支持在一个环境中一次性搜索所有运行的日志，并可由 Ask Trigger 检查日志。
- 📦 **部署与版本**：每次部署是原子版本，已启动任务不受代码变更影响，并提供版本偏差保护；支持 Vercel 和 GitHub 集成；GitHub Actions 可信发布可限制仅指定仓库、分支或环境能部署到项目。
- 🗓️ **功能覆盖**：开发侧包括 AI Prompts、持久 cron 调度、实时更新与流式传输、React hooks、MCP Server、Python、最大时长、批量触发、类型化校验载荷、等待、持久 webhook、等待 HTTP 回调、预览分支和输入流；生产侧包括持久聊天代理、多区域 worker、静态 IP、AWS PrivateLink、并发与队列、人类在环、多环境、弹性基础设施、自动重试、构建扩展、检查点、机器、Vercel/GitHub 集成和版本偏差保护。
- 🔑 **安全与身份**：API key 支持自定义访问权限和团队保存的预设；工作负载身份 OIDC 让任务证明自身身份，使 Anthropic 等服务无需存储 API key；合规方面提供 SOC 2 Type II、HIPAA BAA 和 GDPR 合规。
- 🏢 **客户与规模**：页面称平台已驱动数十亿次运行，客户包括 Cal.com、Magic Patterns、MagicSchool AI、Pallet、DRPCRD、HeroUI、Midday、Papermark 等；Cal.com 表示每月运行数百万工作流，用于编排、日历同步以及钓鱼、欺诈和账单 AI agent，并用加密快照避免 PII 进入平台、用 `retry.onThrow` 处理预期失败、用批量重放处理意外失败。

### [Noscript 十一月挑战 – David Bushell – Web Dev (UK)](https://dbushell.com/2026/11/30/no-javascript-november-challenge/)

作者在 2026 年 11 月整月默认阻止 JavaScript，记录 Noscript November 实验：近 150 个网站需手动放行，多数站点无 JS 不可用，最终重新默认启用 JS，并由此讨论渐进增强、框架性能与可访问性。

- 🧪 **实验规则**：2026 年 11 月整月默认禁用或阻止 JavaScript；不强制寻找无 JS 替代，仅在无选择（如银行）、网站实际需要（如所用 web tools）或自身沉迷时按站点启用。
- 🛠️ **浏览器配置**：桌面使用 Vivaldi、移动端使用 Orion；Vivaldi 可通过全局和站点权限界面及地址栏盾牌图标管理，`chrome://settings/content/javascript`仍有效；Firefox 据称需第三方扩展，且支持页面本身依赖 JavaScript。
- 📊 **实验结果**：作者未预设成败，最终为近 150 个网站手动启用 JavaScript，多数网站无 JS 几乎不可用，称 Noscript November 是彻底灾难，最常见提示为“Javascript required”。
- 🔍 **必需原因**：`wordpress.com`博客不提供无 JS 内容；常见 JS“必需”原因包括机器人检测（如 Anubis 或 Cloudflare）和疏忽的网站开发；作者自托管 git forge 也放在 Anubis 后，cookie 可关闭一周，手动修改过期日期未成功。
- ⚠️ **最差体验**：有些网站看似可用，但关键内容或功能缺失，需点击或键盘浏览后才发现；这比直接显示“Javascript required”更具迷惑性。
- ✅ **可用例外**：BBC 无 JS 体验总体较好且重视可访问性；The Guardian 等新闻站无 JS 更可用；Wikipedia 缺少 hover 卡片，但汉堡菜单靠隐藏`<input>`与`:checked ~`选择器工作；`medium.com`等弹窗在无 JS 下反而可容忍。
- 🧩 **渐进增强**：除高度交互工具外，网站不应依赖 JavaScript 可用；渐进增强能建立可访问性基础并支撑更好的 JS 体验。Rich Harris 的“0kB of JavaScript is not a feature”应结合语境理解：特性是使用感受，正确使用 JS 可减少加载时间，但权衡极其微妙。
- 🧠 **框架争议**：作者认为 React 十年滥用破坏了讨论，TanStack 向浏览器发送 markdown 渲染器是例子；SvelteKit 最符合渐进增强思路，Nuxt 社区好但性能比较常垫底；React 或 JS 框架获得好性能并非不可能但概率低。
- 📈 **性能判断**：不存在合理的 JS 千字节数定论，但通常少于多数开发者预期（见 The Performance Inequality Gap）；应评估缓存、首屏交付、平均访问页数、回访频率和设备，并用真实用户和真实数据测试，避免合成基准；0kB 不是特性但是基线。
- 🔄 **后续决定**：作者已重新默认启用 JavaScript，并将尝试对 BBC 等高频访问网站按站点选择退出。

### [使用 Service Worker 和 Pyodide 在浏览器中运行完整的服务器端 Datasette Python 应用](https://simonwillison.net/2026/Nov/17/datasette-lite/)

2026 年 11 月 17 日，Simon Willison 发布基于 service workers 完整重写的 Datasette Lite，使完整的服务器端 Datasette Python 应用能通过 WebAssembly 和 Pyodide 在浏览器中运行；新版支持加载数据库、选择 Datasette 与 SQLite 版本、安装插件，并可用 URL 链接复现演示，效果已接近真实服务器端应用。

- 🚀 **完整重写**：Datasette Lite 完成完整重写，用户可在 lite.datasette.io 用浏览器加载 SQLite 数据库、JSON、CSV 或 SQL 脚本，选择 PyPI 上的 Datasette 版本、GitHub commit/tag/branch、100 多个 SQLite 版本，并从 PyPI 或 wheel URL 安装插件；这使开发者无需服务器即可演示和复现 Datasette 功能。
- 🧩 **Service Worker 路由**：新版为整个 lite.datasette.io 域注册 service worker，父页面创建 iframe，页面和静态资源请求带 /app/`<session>`/ 前缀；service worker 用随机会话 ID 将请求路由到对应 web worker 中的专用 Datasette 实例，避免多个标签页共享同一实例。
- ⚠️ **状态限制**：旧版通过 innerHTML 注入页面，导致 JavaScript、CSS 和插件功能失效；新版用 service worker 拦截请求解决该问题，但 Datasette 仍在 web worker 中运行，因为 Pyodide 在 service worker 中的状态只能维持约 30 秒，具体依浏览器而定。
- 🔗 **URL 可寻址**：URL 参数可重复使用 install 安装插件，url 加载需开放 CORS 的 SQLite 数据库，metadata 加载元数据文件，fragment hash 定位视图并向插件传参；示例用 ?install=datasette-maplibre、&url=...demo.db、&metadata=...metadata.yml 和 #/demo/capitals_and_countries%23map=0/4.2/180&color=continent 加载地图演示。
- 🐛 **Bug 复现**：通过 ?ref=1.0a42 和 ?ref=1.0a43 的 Datasette Lite 链接，可分别展示分页 bug 的旧行为和修复后行为；作者已将其用于 Datasette 开发流程，说明该工具适合链接演示进行中的功能和 bug 复现，无需启动完整 Web 服务器。
- 📦 **SQLite 版本选择**：新增 ?sqlite= 参数，接受如 3.54.1 的版本号，解析到对应 pysqlite3 WebAssembly wheel，下载并安装到 Pyodide 环境后配置 Datasette 使用；datasette/pysqlite3-wasm-wheels 仓库为 163 个 SQLite 版本提供 wheel，例如 pysqlite3-0.6.2-3.54.1-cp314-cp314-pyemscripten_2026_0_wasm32.whl。
- 🧪 **跨版本比较**：附带工具可在选定的 SQLite 版本间比较同一 SQL 查询的结果，例如通过 ?versions=3.54.1,3.54.0&sql=... 选择版本，并展示 select json_object('a', (select json_array(1))) 在 SQLite 3.54.0 与 3.54.1 之间的差异。
- 🌐 **生态泛化**：作者认为几乎任何 Python 应用都可用 WebAssembly 和 Pyodide 在浏览器中运行，作为预览环境、功能演示和 bug 复现的廉价方式；C 和 Rust 扩展可编译为 Pyodide 兼容 WebAssembly，PEP 783 自 2026 年 4 月起允许发布到 PyPI，但 PostgreSQL/MySQL 在 WebAssembly 中仍较少见，SQLite 则没有问题。

### [Service Worker API - Web API | MDN](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)

Service Worker 是一种事件驱动的 Web Worker，注册在源和路径上，充当 Web 应用、浏览器与网络之间的代理，可拦截并修改导航和资源请求、细粒度缓存资源，从而支持离线体验、推送通知和后台同步；它运行在独立线程、完全异步且无 DOM 访问，仅限安全上下文。

- 🧩 **核心机制**：Service Worker 以 JavaScript 文件形式注册并对源和路径生效，运行于 worker 上下文、无 DOM、非阻塞且全异步；不能使用同步 XHR 和 Web Storage，动态 import() 会报错，静态 import 允许。
- 🛡️ **安全限制**：仅在安全上下文中可用，文档需通过 HTTPS 提供，浏览器也将 http://localhost 视为安全上下文以便本地开发；HTTP 连接易受中间人注入攻击。Firefox 可通过 DevTools 选项在 HTTP 下测试 Service Worker。
- 🔑 **注册范围**：首次通过 ServiceWorkerContainer.register() 注册；成功后 Service Worker 会下载到客户端，并尝试对用户访问的整个源或指定子集内的 URL 进行安装和激活。
- 🔄 **生命周期**：用户首次访问受控站点时立即下载；之后在导航到作用域内页面或 Service Worker 上触发事件且最近 24 小时未下载时更新。下载文件按字节比较为新的才安装；已有旧版本时新版本进入 waiting 状态，直到旧版本控制的页面全部关闭才激活，可用 ServiceWorkerGlobalScope.skipWaiting() 提前激活，并用 Clients.claim() 接管现有页面。
- ⚙️ **安装激活**：可在 install 事件中创建缓存并放入离线所需资源，在 activate 事件中清理旧缓存及上一版本相关资源；install 和 activate 可调用 waitUntil() 延长生命周期，使 fetch、push 等功能事件等待 Promise 成功完成后再执行。
- 🌐 **请求拦截**：Service Worker 通过 FetchEvent 响应请求，并可使用 FetchEvent.respondWith() 返回任意定制响应。
- ⚡ **静态路由**：InstallEvent.addRoutes() 可用于静态路由：当已知某些内容应从何处获取时，绕过 Service Worker 直接立即获取资源，避免首次加载时等待 Service Worker 启动和运行。
- 📦 **缓存接口**：Cache 表示按 Service Worker 生命周期缓存的 Request/Response 对象对，CacheStorage 保存所有命名 Cache 的目录；Client 和 Clients 表示受控客户端及其容器，另有 ServiceWorker、ServiceWorkerContainer、ServiceWorkerGlobalScope、ServiceWorkerRegistration、WindowClient、NavigationPreloadManager 等接口。
- 💡 **扩展用例**：还可用于后台数据同步、响应其他源的资源请求、集中接收地理定位或陀螺仪等高成本数据更新、客户端编译和依赖管理 CoffeeScript/less/CJS/AMD 模块、后台服务钩子、基于 URL 模式的自定义模板、预取用户可能需要的资源以及 API mocking。
- 🔮 **未来方向**：文中展望 Service Worker 未来可支持后台同步、响应推送消息、响应特定时间和日期、进入地理围栏等能力，使 Web 平台更接近原生应用。
- 🔗 **相关 API**：与 Service Worker API 相关的 Web API 包括 Background Fetch、Background Synchronization、Content Index、Cookie Store、Notifications、Web-based Payment Handler、Push 和 Web Periodic Background Synchronization。

### [Datasette：一个用于探索和发布数据的开源多功能工具](https://datasette.io/)

Datasette 项目在 2026 年末发布 1.0a46，重点是把任意大小的 CSV/TSV 导入放到浏览器端完成，并重做行页面的外键相关行展示；同时 1.0a45 引入多对多关系的展示与编辑，近期 alpha 还推进了 JSON API、SQL 写查询、Datasette Apps 和 AI 助手等能力。sqlite-utils 4.2.2 修复 upsert、FTS 和类型转换问题，datasette-charts 等插件也持续扩展图表与兼容性。

- 🚀 **浏览器导入大文件**：Datasette 1.0a46 的 Create table from data 支持导入任意大小 CSV/TSV：超过 1MB 不再载入 textarea 或内存，而是分片读取、按批插入，带进度条和停止按钮；预览前 100 行，从前 1,000 行检测列类型，每列菜单可改类型。
- 🧩 **导入细节与限制**：导入失败行可选择跳过该行、跳过同类行或停止；未完成的导入在具备 drop-table 权限时可删除已建表。Insert multiple rows 同样支持任意大小 CSV/TSV；JSON 仍整体读取并限制 50MB；过大的 64 位整数不再被 JS 舍入，01234 和 0x1A 等值会存为文本列。
- 🧩 **行页面相关行**：行页面的 Referenced by 行数列表被 Related rows 取代：指向该行的外键表显示在多对多关系之后，标题如 reviews where movie_id = this，带 N total 链接和最多 20 个最近行 pill；pill 显示 label column 或另一外键所指行的 label，无相关行表合并成一句，模板可用 referenced_by。
- ⚠️ **破坏性变更**：create table API 对 rows 应用 max_insert_rows，默认超过 100 行返回 400 且不建表；update-row 和 delete-row 事件的 pks 改为 SQLite 存储的主键值，如整数主键为 [1] 而非 URL 字符串 ["1"]，datasette.resolve_row() 新增 row_pk_values。
- 🛠️ **索引与批量写入**：create table API 以及 alter table API 的 add_foreign_key、set_foreign_keys 会为新外键列创建 idx_`<table>_<column>` 索引，除非该列是主键或已位于索引首列；insert 和 upsert API 新增 columns 列名列表加 rows 值列表的紧凑批量格式，受 max_post_body_bytes 而非 max_insert_rows 限制。
- 🚀 **多对多关系**：Datasette 1.0a45 在表页和行页展示多对多关系，并可在编辑行时增删改链接；普通 junction table 和带额外列的 junction table 均可编辑，repeatable junction table 默认只能编辑其自身行，且关系仅在外键有索引时显示。
- 🧩 **多对多配置与 API**：1.0a45 新增 m2m 表配置、?_m2m_size=、?_m2m_truncate=0、?_nom2m=1、?_m2m.TABLE=value 过滤器和 ?_facet_m2m=TABLE 分面；新增 POST `/<database>/<table>/<row-pks>/-/m2m/<relationship> 与 GET /<database>/<table>/-/m2m` API，行编辑和删除在同一事务中保存链接变更。
- ⚠️ **多对多兼容变更**：1.0a45 移除 ?_through={json} 表过滤器，改用 ?_m2m.TABLE.COLUMN=value 且只匹配外键列，暂时重定向可转换的旧 URL；drop table API 仅在 confirm 为 JSON 布尔 true 时删表；row delete API 以 application/json 发送时必须带有效 JSON body。
- 🛡️ **安全修复**：Datasette 0.65.6 和 1.0a43 修复数据库下载权限绕过：以不同于名称的路由注册的数据库可能被无权访问者下载；1.0a43 还修复私有 stored queries 暴露问题。0.65.5 和 1.0a40 修复表权限绕过，1.0a40 增加插件后台任务机制。
- 🧪 **项目能力进展**：近期 alpha 还加入 Datasette Apps 以在实例内托管自定义 HTML 应用；1.0a33 推进稳定且有文档的 JSON API 并加入 JSON extras；1.0a31 支持有权限用户执行写查询和保存 stored queries（由 canned queries 更名），可私有或共享。
- 🧠 **AI 与扩展**：Datasette Agent 是开源插件，为 SQLite 数据库提供可扩展的 AI 助手；1.0a30 增加可扩展的 Jump to 菜单，1.0a26 引入 column_types 和列显示排序 UI，1.0a25 增加 write_wrapper() 与 register_token_handler() 插件钩子。
- 📦 **sqlite-utils 4.2.2**：sqlite-utils 4.2.2 修复 upsert_all 在同一批记录键不同时用 NULL 覆盖已有值、upsert 更新时省略无默认值 NOT NULL 列报 IntegrityError、conversions 在 upsert 更新时执行两次等问题；还修复 FTS4 触发器、CSV/TSV 引号内回车保留、transform 保留 COLLATE，以及 numpy 标量存为 BLOB 等问题。
- 📊 **图表插件**：datasette-charts 0.5a0 新增日历热力图、箱线图和 active count 三种默认图表；0.4a0 改进插件工具并提供 ctx.helpers 等文档；0.3a0 增加图表标注、水平/垂直柱状图和 Agent 标注能力；datasette-charts-pie 0.1a0 新增饼图、环形图、旭日图和玫瑰图。
- 🔄 **插件兼容**：datasette-remote-metadata 0.2 同时兼容 Datasette 0.65.x 和 1.0a44+，datasette-cluster-map 0.19.1 兼容 1.0a44，datasette-psutil 0.2.1 修复最新 alpha 的警告，datasette-agent-charts 0.1a3 提供 Observable Plot 图表，dogsheep-beta 0.11.1 修复与 1.0a44+ 的兼容性。

### [类型错误只耗费我们编码代理不到 1% 的时间——Martian Chronicles，Evil Martians 团队博客](https://evilmartians.com/chronicles/type-errors-cost-our-coding-agents-under-one-percent-of-their-time)

Evil Martians 用公开基准、自建的 Ruby 与 Rust 对照以及 typed Ruby 实验，检验“静态类型让 coding agent 更强”这一流行说法：在同等任务难度下，类型语言与动态语言的解决率都在 65% 左右，TypeScript 相对 JavaScript 没有优势，agent 极少主动运行类型检查器，类型错误在 Ruby 和 Rust 运行中耗时不到 1%，时间主要花在读代码和验证上；作者据此建议按 agent 的实际开销来选择语言与框架，而不是指望类型迁移带来提升。

- 🧪 **实验设计**：团队检查了 TypeScript、JavaScript、Python、Ruby、PHP、Go、Rust、Java、C、C++ 十种语言的公开仓库 issue 基准，另外运行了 24 次 Ruby on Rails 与 Rust 对照，以及 104 次同一 Rails 应用在纯 Ruby、RBS、Sorbet 三种配置下的运行，全部脚本和运行记录都公开。
- 📊 **同难度打平**：按任务难度对齐后，类型语言和动态语言都解决约 65%，Python 为 67%；类型语言内部差异更大，Rust 为 72%、Go 为 53%，说明区分它们的是项目而非类型。Python 的高分主要来自未启用类型检查的 Django，500 个任务中有 231 个属于 Django。
- 🔍 **TypeScript 标签重标**：三个基准的 823 个任务中，472 个任务的参考修复实际编辑的是与自己标签相反的代码类型；Preact、Svelte 的“JavaScript”本身做类型检查，Material UI 的“TypeScript”大量是纯 JavaScript。按修复文件重新标注并在同难度比较后，TypeScript 在 SWE-bench Multilingual 落后 2 分、Multi-SWE-bench 落后 4 分、SWE-PolyBench 落后 6 分；在 Material UI 内部，两类任务在 38 个 setup 中打平。
- ⚙️ **agent 几乎不查类型**：在 TypeScript 运行中，agent 约每 10 次才运行 1 次 `tsc`；Claude Code 的 `typescript-lsp` 插件只对通过 Edit/Write 工具做的编辑报错，而 agent 在 75 次运行中有 70 次改用 `sed -i` 和内联 Python 走 shell 编辑，插件完全没生效。添加拒绝 shell 编辑的 `PreToolUse` hook 后，39 次 TypeScript 运行中有 23 次看到类型错误，但 234 条报告中 agent 只收到 66 条，解决率未提升，装插件反而从 92% 降到 85%。
- 🐛 **类型错误耗时不到 1%**：在 24 次 Ruby 和 Rust 运行中，人工核对出 16 个真实 Ruby 类型错误，修复它们耗时不到总时间的 1%，最差一次不到 2%；Rust 编译器错误在 greenfield 占不到 1%、在 Campfire 占 3%。没有任何一次运行因类型错误失败，失败原因都是缺失需求、契约破损、竞态或授权规则等行为问题。
- 📈 **typed Ruby 对照实验**：在 37signals 的 Fizzy 应用上运行四个功能请求、四种模型：纯 Ruby 解决 58%，RBS+Steep 为 61%，Sorbet+Tapioca 为 57%；68 次 typed trial 全部以 clean check 收尾，但类型工具占用 agent 时间 20%（Sorbet）到 28%（RBS），且没有抓到任何测试未覆盖的 bug，agent 常用 `#: as !nil` 或 `untyped` 让检查通过。
- ⚡ **时间去向**：跨 Ruby 和 Rust 运行，验证工作（测试、编译、试跑应用）占 agent 时间 30%-55%，阅读项目代码占 14%-44%，修复类型或编译错误在所有任务和栈上都低于 4%；最长弯路来自浏览器驱动、资源路径和框架设置，GPT-6 Luna 曾在一个浏览器检查上花近 13 分钟，超过 12 次 Rails 运行中所有 Ruby 类型错误的总耗时。
- 💡 **选型建议**：作者建议按 agent 实际花时间的地方选语言和框架：改一个功能要读多少代码、测试跑多快、应用有多少现成组件，类型不在这个清单上；已在用 TypeScript 或 Sorbet 的团队无需迁移，但别指望迁移能提升 agent。若想让类型真正帮上忙，应通过 language server 插件加 hook、在 `AGENTS.md` 中明确要求类型检查、保持增量检查在秒级、禁止 `any`、类型断言、非空断言和 `@ts-ignore`，并以快速测试套件作为最终门禁。
- 📦 **可复现与限制**：所有 24 次 Ruby 和 Rust 运行、typed Ruby 实验、Claude Code 会话和分析脚本都以 MIT 许可发布在 `coding-agents-myths` 仓库，基准输入按固定 revision 下载并校验 SHA-256；作者强调样本规模有限，例如每个配置仅一次 trial，公开基准还存在标签和记忆化问题，结论截至 2026 年 11 月。

### [我如何用 1KB 的 JavaScript 制作一款 3D 游戏：Skydreams - YouTube](https://www.youtube.com/watch?v=rFjkGBYDIP0)

所提供的正文仅为 YouTube 页面底部的导航与版权信息，包括 About、Press、Copyright、Contact us、Creators、Advertise、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features、NFL Sunday Ticket，以及 © 2026 Google LLC；其中没有任何文章主体、产品发布或技术说明，因此无法整理出技术周刊摘要。

- ⚠️ **内容缺失**：正文只有站点导航链接与版权声明，没有可供摘要的报道、版本发布、功能机制或其他技术信息。
- 📝 **页面属性**：这些条目属于 YouTube 页脚，涵盖 About、Developers、Terms、Privacy、Policy & Safety、How YouTube works、Test new features 与 NFL Sunday Ticket，末尾版权为 © 2026 Google LLC，并非文章正文。

### [错误](https://js1024.fun/demos/2026/25/bar)

无法总结：获取内容时出错 - HTTPSConnectionPool(host='js1024.fun', port=443): Max retries exceeded with url: /demos/2026/25/bar (Caused by SSLError(SSLEOFError(8, '[SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1010)')))

### [错误](https://js1024.fun/)

无法总结：获取内容时出错 - HTTPSConnectionPool(host='js1024.fun', port=443): Max retries exceeded with url: / (Caused by SSLError(SSLEOFError(8, '[SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1010)')))

### [你的工具正在对你隐藏 npm 审计—zachleat.com](https://www.zachleat.com/web/npm-audit-report/)

文章以同一天生成的两个全新项目为例，指出仅看 `npm audit` 结果会被误导：Gatsby 项目报告 78 个漏洞，而 Next.js 项目显示 0 个漏洞，但 Next.js 通过打包自身依赖，绕过了标准审计机制，隐藏了 139 个依赖中的多项高危和严重漏洞。作者还梳理了 create CLI 与 pnpm、yarn 在安装阶段隐藏审计输出的现象，并发布按日更新的 Prototype Pollution Report，以更透明的方式比较不同生态的依赖安全状况。

- ⚠️ **审计假象**：全新 `create-gatsby` 项目显示 78 个漏洞（7 low、23 moderate、46 high、2 critical），全新 `create-next-app` 默认项目显示 0 个漏洞；作者强调 0 漏洞并不必然代表 Next.js 项目更安全。
- 📦 **Next.js 隐藏依赖**：`next` v16.4.6 完全绕过 `node_modules` 管理自身依赖，`node_modules/next/dist/compiled` 中有 139 个唯一依赖；单独审计这些依赖会得到 11 low、2 moderate、19 high、3 critical，而标准审计报告机制看不到这些结果。
- 🧩 **Vite 的类似做法**：Vite 在 `node_modules/vite/dist` 中也对依赖做了类似打包，但属于 bundler 生成的产物，且 Vite 是本地开发工具；文章认为其保持打包依赖最新、无审计问题方面的记录很好，但让依赖完全退出审计仍像过度矫正。
- 🛠️ **CLI 安装时遮蔽**：`create-gatsby` 使用 `npm install --no-audit`；`create-astro`、TanStack CLI、`create-preact` 不显示控制台输出；`create-nuxt` 与 `ng new` 仅在安装失败时打印；`sv create` 短暂显示后清空日志。
- ⚙️ **包管理器差异**：`npm` 会在 `npm install` 后显示审计报告，而 `pnpm` 和 `yarn` 不会显示，进一步影响开发者对依赖风险的可见性。
- 📊 **公开对比报告**：作者发布 `ppr.zachleat.dev` 上的 Prototype Pollution Report，约每天更新；Ecosystem Scoreboard 统计各项目发布的全部未废弃包并要求维护者废弃不再维护的包，Core-only Scoreboard 只统计核心包，文末附完整包列表与审计计数。

### [Googlebot 渲染未公开的 249 文件限制 - Full Stack Optimization](https://www.fullstackoptimization.com/a/googlebot-249-file-rendering-limit)

2026 年 11 月的一项实测披露，Googlebot 渲染页面时最多只加载 249 个页面资源，HTML 本身不计入，第 250 个及之后资源不会被请求；若被截断的是关键 JavaScript，Google 会渲染出空白页，而 Search Console 仍可能显示绿色通过。该限制未见于 Google 文档，作者通过 13 种页面规模、预注册的 18 次 Rich Results Test 及服务器日志验证，并给出排查与优化方法。

- 🧩 **硬性上限**：每个页面最多加载 249 个页面资源，包括样式表、脚本、图片、字体和 API 调用，HTML 不计入；第 250 个及之后不会被请求。Google 文档只写明单文件 2 MB，没有说明文件数量上限。
- 🧪 **实测截断**：在 13 种页面规模中，243 张图片加 6 个资源共 249 个时全部加载，244 张图片加 6 个资源共 250 个时报告 1/250 couldn't be loaded；此后每次固定加载 249 个，服务器日志一致。预注册 18 次测试中，超限 12 次均恰好 249，未超限 6 次全部加载；每次 live test 以手机和桌面各渲染一次，均停在 249。
- ⚠️ **绿勾假象**：超限时关键脚本可能未被请求，应用崩溃显示 0 个产品，但 Search Console 仍显示 URL 可索引、Page can be indexed 和绿色检查；浏览器访问、HTML 返回 200、单文件返回 200 均正常。
- 🔄 **加载顺序**：Google 按发现顺序加载前 249 个资源，后发现的被丢弃；现代页面常在应用启动后才请求代码，导致 JavaScript 位于队尾而被截断，测试中编号较大的图片也总被丢弃。
- 📊 **计数规则**：API 调用计入上限：测试中先发 300 个 fetch/XHR，247 个后停止，后续代码未加载；loading 为 lazy 的图片仍计数，300 张中仍请求 243 张；同一 URL 只算一个不同文件，300 个相同图片标签总计 8 个请求。
- 🔍 **自检方法**：Search Console 的 URL Inspection > Test live URL > View tested page > More info > Page resources 可查；若显示 X/Y couldn't be loaded，且 Y-X=249、失败项为 Other error，即触达上限；404 或 robots.txt 阻止也会显示 couldn't be loaded，需看标签并找 Script 和 XHR 项。
- 🛠️ **优化策略**：把代码放前面，用 modulepreload 或尽早的 script 标签让脚本先被发现；减少不同 URL，复用图片 URL、使用 sprite 或内联图标、打包小文件；批量 API 请求；把内容放入服务端 HTML。同一 300 图片页加入 modulepreload 后，57/306 失败但均为图片，应用仍渲染 20 个产品，说明同数量下顺序改变结果。

### [推出 eve 1.0 - Vercel](https://vercel.com/blog/eve-is-now-generally-available)

开源 agent 框架 eve 1.0 正式 GA，目标是让开发者构建生产级 agent。自 6 月公开预览以来，eve 已发布 230+ 个版本并合并数千个 PR；1.0 重点提升速度、集成和可观测性，加入审批与数据采集等安全控制，并改进编码 agent 的构建体验。eve 负责 harness 与基础设施，开发者可把精力放在 agent 本身。

- 🚀 **正式发布**：eve 1.0 从公开预览进入一般可用，定位为构建生产级 agent 的开源框架；官方称已发布 230+ 个版本并合并数千个 PR，同时通过严格评估套件衡量编码 agent 体验。
- 🧩 **自有 harness**：eve 的 harness 负责调用模型、运行工具和委派子 agent；用户可选择模型、增删工具、编辑指令并决定哪些动作需要审批。开源 Workflow SDK 会保存进度，崩溃后可从最后完成的步骤恢复；多人会话和 agent 间调用为内置能力。托管到 Vercel 时，Vercel Workflows 负责持久执行，Vercel Sandbox 隔离运行 agent 生成的代码。
- 🏢 **生产案例**：Rillet 用 eve 构建软件工厂，把客户请求转为规格、测试变更并开 PR 供人工审查，三个月内交付速度提升到 3 倍；Clay 的 monty 在 Slack 回答员工数据问题，上线两个多月后每周有 30–40% 的员工使用；Lindy 的 agent 框架汇总将 eve 称为最适合持久后端 agent 的方案。
- 💬 **多人会话与渠道**：Multiplayer 让多人共享一个 agent 会话，记录谁说了什么，并把审批和登录引导给正确的人，可按用户或团队设置记忆。Slack 中每个 thread 是共享会话，审批按钮只允许正确的人回答，任务卡展示进度和耗时，可在 thread 中继续对话、取消当前轮次或重置会话。Ambient mode 可让 agent 监听指定频道，由小型决策模型先筛选消息以控制模型成本。原生渠道包括 Slack、Microsoft Teams、Discord、Telegram、GitHub、Linear、Twilio、Web Chat 和 iMessage；Chat SDK channel 还支持 WhatsApp、Messenger、Google Chat 和 email，每个渠道一个文件，同一 agent 可跨渠道工作。
- 🌐 **Web 框架集成**：1.0 扩展了 Next.js、Nuxt、SvelteKit、TanStack Start 和 Vite 的原生集成，可在构建应用时一并构建 agent 并配置路由；在 Vercel 上可作为一个项目部署，也可分开托管。客户端库统一处理工具调用、审批请求和问题，便于把回复流式接入聊天、嵌入页面或在自定义组件中展示工具调用。可用 `eve add channel/web` 结合 AI Elements 生成聊天应用，也可给现有 UI 添加 React、Vue 或 Svelte 绑定。
- 🔑 **多租户 agent**：同一套客服 agent 部署可连接不同客户的工单系统，使用各客户自己的凭据并应用其审批规则。应用负责认证用户并识别租户，然后为该租户和用户设置记忆、连接凭据和审批策略；主 agent 循环每次调用模型前，动态定义会从会话和外部数据加载模型、连接、子 agent、工具、技能和指令。
- 🧠 **跨会话记忆**：新增原生记忆，让 agent 把上下文带到后续会话；可选择记忆范围，并使用内置文件记忆、记忆提供商或自建实现。内置 `fileMemory` 在 `eve dev` 中把数据保存在内存，在 Vercel 上保存到配置的私有 Vercel Blob 存储。其他提供商包括 `claude-mem`、Hindsight、Kybernesis Arcana、Memanto、memco、Supermemory 和 Upstash AgentKit。
- 🔍 **OpenTelemetry 追踪**：eve 的追踪围绕 OpenTelemetry 重建，可接入现有追踪工具；`eve dev` 默认本地记录，自托管可导出到 OpenTelemetry 后端，集成包括 Raindrop。追踪会显示 agent 等待人工的时点，包括工具审批、问题、预算提示和登录，并记录模型选择、审批决策、模型用量与成本，还能跟踪到 MCP server 和远程 agent 的调用。用户可选择采集内容，被排除的内容不会进入任何目的地，可按目的地过滤 span 或脱敏输入输出；生产中的私密对话默认只发送元数据。Vercel 的 Agent Runs 用同一批追踪在仪表盘展示会话、模型调用、工具执行、子 agent 活动和审批决策，`eve deploy` 创建项目时会自动设置追踪采样。
- ⚡ **降低延迟**：9 月的 Vercel Workflows 托管压力测试中，每轮中位延迟为 3.036s；1.0 在同样 100 轮负载下降到 414ms，p95 从 3.692s 降到 633ms，官方称快 7.3 倍。Workflow spec 9 让每次运行只有一个 orchestrator，后台步骤不再重放工作流；事件和流写入改为 WebSocket，并减少冗余历史读取。eve 还缓存会话路由信息，可在轮次之间把空闲会话迁移到更新部署，Web UI 可预热会话以更快开始首轮回复。
- 💡 **降低工作流成本**：一个 50 轮的 Evo Docs 会话，Vercel Workflows 估算成本从 5.4¢ 降到 1.3¢，约降低 76%，假设每轮约两个模型步骤并保留 30 天。eve 使用 Workflow SDK 5.5，只保存轮次之间发生变化的会话数据；工作流步骤引用已存数据而不是反复复制会话，不需要历史的步骤不再接收历史；检查点保存工具返回图片的引用而非图片字节；准备好的快照可跳过重复沙箱设置，停止沙箱后保留文件复用，会话结束时清理。部分存储优化进入开源 Workflow SDK，其他 Workflow 后端也减少重复会话数据；在 Vercel 上步骤运行于 Fluid compute，输入超过负载上限时仍需额外存储写入。模型调用方面，工具和技能列表可按需进入初始提示，连接工具通过 `eve__search` 和 `eve__tool` 运行，并调整提示缓存标记以复用更多内容。
- 🛠️ **扩展共享**：Extensions 让团队共享工具、技能、指令、连接、渠道、计划、hooks 和子 agent，无需在 agent 之间复制文件；可使用扩展目录，或用 `npx eve@latest extension init <name>` 创建。示例包括 `agent-browser` 的浏览器自动化、Mux Video 的视频资产工具和 Link 的钱包与购买工具。eve 从源码构建工作区扩展，并在开发中重新加载变更。
- 💻 **编码 agent**：1.0 的 `code` extension 基于 eve 默认文件工具，增加遵循仓库 `AGENTS.md` 的编码指令和技能，已包含在 `eve` 包中无需额外安装。把仓库放入沙箱后，agent 可调查代码、编辑文件并运行项目检查；沿用同一 harness 和扩展系统，可替换或禁用工具、覆盖技能并添加指令。配套 `eve/extensions/git` 增加 GitHub 和 PR 工作流，使用配置的凭据和授权；Vercel 上的可选远程自我修改扩展可让 agent 在草稿 PR 中提议修改自身源码，由人审查、合并并部署。
- ⚙️ **公共 API**：eve 的 subagents、sleep 和 question 工具构建在用户也可通过 `defineWorkflowTool` 使用的同一工作流系统上。工具可返回结果、启动后台任务，或作为可恢复任务继续接收消息；它们可等待人员、webhook 或定时器而不必持续占用计算资源，运行可在重启后存活，无需单独的 background-job 系统来协调。
- 🔄 **升级与创建**：已有 agent 需按 1.0 升级指南处理扩展构建、agent API、会话事件、客户端和保存历史等变更。eve 遵循语义化版本，稳定 API 的破坏性变更只发生在主版本；实验性和内部 API 包括实验字段可能在主版本间变化。新建 agent 需 Node.js 24 或更新版本，可运行 `npx eve@latest init my-agent`，也可使用浏览器 agent builder 或按编码、知识数据、应用界面、消息、记忆、内容营销等场景选择模板。

### [GitHub - github/hotkey：使用键盘快捷键在元素上触发操作。· GitHub](https://github.com/github/hotkey)

@github/hotkey 是 GitHub 开源的快捷键行为库，允许通过 `data-hotkey` 或 `install` 为元素注册单键、别名、组合键和按键序列；触发时默认聚焦表单字段或点击其他元素，并发出可取消的 `hotkey-fire` 事件。它支持作用域、`Mod` 平台本地化和序列前缀等待，已用于 GitHub 几乎所有页面的服务端模板快捷键声明，同时需处理字符键快捷键的无障碍风险。

- 🧩 **默认行为**：按下快捷键时，`input`、`textarea`、`select` 或带 `contenteditable` 的元素默认调用 `focus()`，其他元素调用 `click()`；所有元素都会发出可取消的 `hotkey-fire` 事件，可 `preventDefault()` 后执行自定义行为。
- 🛠️ **注册与注销**：默认从目标元素的 `data-hotkey` 读取快捷键，也可调用 `install(el, hotkey)` 传入字符串覆盖；调用 `uninstall(el)` 可注销该元素上的快捷键。
- 🎯 **快捷键作用域**：`data-hotkey-scope` 可把快捷键限定到指定表单字段，例如只有焦点在 id 为 `text-area` 的 `textarea` 内时，按 `Meta+d` 才会点击绑定按钮。
- 🔑 **字符串语法**：快捷键匹配 `event.key`，使用 W3C 键名；逗号分隔多个别名，空格表示按键序列，`+` 连接修饰键，组合顺序为 `Control+Alt+Meta+Shift+KEY`，例如 `a b,Control+Alt+/` 表示先按 `a` 再按 `b` 或同时按 `Control+Alt+/`。
- 🌐 **Mod 修饰键**：`Mod` 是特殊修饰键，在 macOS/iOS 映射为 `Meta`，在 Windows/Linux 映射为 `Control`；`Mod+` 可在字符串任意位置，但同一字符串不能同时使用 `Mod` 与 `Control` 或 `Meta`。
- 💡 **特殊键名**：`Plus` 和 `Space` 是表示 `+` 与空格的特殊键名；逗号键本身也可作快捷键，如 `a,,` 表示 `a` 或 `,`，`Control+,,x` 表示 `Control+,` 或 `x`。
- 🔄 **序列等待**：两键序列如 `g c` 和 `g i` 共享 `g` 前缀；按下 `g` 后，`c` 快捷键会等待最多 1500 ms 以判断是 `g c` 还是 `g i`，因此 `g c` 与单独的 `g` 不能共存，但 `g c` 与 `c` 可同时存在。
- ⚠️ **Shift 与平台差异**：若按键为大写需包含 `Shift`，如 `Shift+A` 而非 `A`；macOS 上 `Modifier+Shift` 可能报告小写字母，`hotkey` 会把 ASCII 字母规范化为大写，因此应写 `Meta+Shift+A` 或 `Mod+Shift+A`，其他字符保持报告值，macOS 的 `Alt` 组合仍使用美式布局 Option 映射。
- ♿ **无障碍考虑**：字符键快捷键可能给部分用户带来障碍，应提供禁用或重映射方式；快捷键应尽量加到可交互且可聚焦元素上，若使用静态元素需遵循键盘可访问操作指南。
- 📦 **安装与示例**：通过 `npm install @github/hotkey` 安装；HTML 示例包括单字符 `j`、多别名 `s,/`、序列 `g c`、组合 `Control+Alt+h` 和 `Mod+s`，也可用 Hotkey Mapper 辅助生成字符串。
- 🏢 **GitHub 应用**：GitHub 上的 `g i`、`.`、`Meta+k` 等快捷键均在服务端模板中用 `hotkey` 声明，几乎每个页面都会使用该库。

### [GitHub/hotkey 发布 v4.0.0](https://github.com/github/hotkey/releases/tag/v4.0.0)

hotkey 发布 v4.0.0，这是一次包含破坏性变更的版本，主要调整 macOS 热键归一化逻辑：Shift 修饰的符号和数字将保留当前键盘布局实际报告的字符，而 Shift 修饰的字母仍按原有方式归一化。该变化会影响在 macOS 上依赖热键匹配与键盘布局处理的用户，相关集成可能需要检查兼容性。

- 🚀 **发布 v4.0.0**：hotkey 发布 v4.0.0，由 JelloBagel 于 11 月 30 日发布到 main，包含 3 个提交，并明确标注了 Breaking changes。
- 🧩 **macOS 归一化调整**：Shift 修饰的符号和数字不再统一转换，而是保留当前活动键盘布局报告的字符；Shift 修饰的字母继续沿用原有归一化逻辑，关联 #162。
- ⚠️ **破坏性变更**：由于归一化结果可能随键盘布局变化，依赖旧行为的 macOS 热键配置或调用方需要验证并适配 v4.0.0。

### [推出 Expo Simulators：专为智能体打造的云端模拟器](https://expo.dev/blog/introducing-expo-simulators-cloud-simulators-built-for-agents?utm_campaign=agentic-development&utm_source=JavaScriptWeekly&utm_medium=awareness&utm_term=newsletter&utm_content=simulators)

当前消息未附带文章正文，只有整理格式与返回要求，因此无法提炼事件主题、核心变化、版本号或技术机制；请补充待摘要的文章内容后再生成技术周刊摘要。

- ⚠️ **缺少正文**：未提供可整理的文章正文，无法生成符合要求的 overview 与要点摘要。

### [rsvelte](https://baseballyama.github.io/rsvelte/)

rsvelte 发布实验性 CLI，用 Rust 编写的原生工具为 Svelte 5 提供 lint、format 和 typecheck。它通过移植现有 ESLint 规则、扩展 oxfmt 的 Svelte 格式化能力，并调用外部 TypeScript 7 类型检查器来工作，但结果可能与官方工具不同，且只支持 Svelte 5 runes 模式及 TypeScript、JavaScript 文件，不支持 Svelte 4。

- 🧪 **实验性发布**：该版本为实验性，lint、format 和 typecheck 的结果可能不同于官方工具。
- 📦 **安装与命令**：通过 `npm install --save-dev @rsvelte/cli` 安装，并提供 `npx @rsvelte/cli lint`、`format`、`typecheck` 三个命令；也可在 playground 中免安装试用。
- 🔍 **lint 规则来源**：lint 报告来自 `eslint-plugin-svelte`、ESLint 和 typescript-eslint 移植规则的问题。
- 🎨 **format 机制**：format 使用 oxc 项目的 oxfmt，并扩展了 Svelte formatter 来格式化文件。
- 🧠 **typecheck 机制**：typecheck 运行你安装的 TypeScript 7 类型检查器，例如 `tsrs` 这一 TypeScript 的 Rust 移植，报告与 `svelte-check` 相同的类型错误。
- ✅ **支持范围**：检查 Svelte 5 runes 模式组件以及 TypeScript 和 JavaScript 文件，不支持 Svelte 4。

### [获取失败](https://tangled.org/nibling.dev/typestrip#typestrip)

无法总结：获取内容失败，状态码 403。

### [GitHub - bloomberg/ts-blank-space：一个使用官方 TypeScript 解析器的小型、快速、纯 JavaScript 类型剥离器 · GitHub](https://github.com/bloomberg/ts-blank-space)

Bloomberg 开源的 ts-blank-space 是一个小型、快速、纯 JavaScript 的 TypeScript 类型剥离器，使用官方 TypeScript parser 将类型语法原地替换为空格，输出保留原始行列和字节偏移，因此无需 SourceMap，适合在 Node.js 加载阶段预处理 .ts/.mts 文件；它不做降级转换，也不支持所有 TypeScript 语法。

- 🚀 **项目定位**：ts-blank-space 以纯 JavaScript 实现类型剥离，不依赖 Wasm、native-addons 或子进程，代码约 800 行且仅依赖 TypeScript；性能微基准显示比原生多线程 transformer 慢约 4 倍，但在非原生方案中最快。
- 🧩 **核心机制**：它把 TypeScript 类型标注等语法替换为空格，复用原始源码切片，不生成新 JavaScript；输出代码与源码保持相同行列和字节偏移，因此无需额外 SourceMap 处理。
- 🛠️ **API 与集成**：提供 `tsBlankSpace(ts: string, onError?)` 和 `blankSourceFile(ts.SourceFile, onError?)` 两个 API，支持直接字符串转换或复用已有 AST；另提供 Node.js module loader hooks。
- ⚙️ **Node 加载器**：使用 `node --import ts-blank-space/register` 可在 Node.js >= v18.20 中预处理被导入的 `*.ts` 和 `*.mts`；loader 假定这些文件均为 ESM，并注册 import resolver，在 `*.js`/`*.mjs` 导入失败时尝试替换为 `.ts`/`.mts`。
- ⚠️ **语法限制**：不支持的 TypeScript 语法无法原地擦除；也没有 down-leveling，JavaScript 保持原样。遇到不支持语法时会调用可选 `onError` 回调并继续，`as`/`satisfies` 等仅编译期断言在特定优先级敏感位置也可能不支持。
- 🔄 **ASI 处理**：为避免自动分号插入问题，`ts-blank-space` 会在仅类型语句末尾补 `;`，并在移除前导类型标注可能引入 ASI 风险时补 `;`；箭头函数参数类型标注跨行时，可能同时移动参数两侧的 `(` 或 `)`。
- 📦 **TSX 与 ESM 输出**：`.tsx` 输入会生成 `.jsx` 输出，JSX 部分保留不变；默认按 `.ts` 解析，含 JSX 时需手动用 `ts.ScriptKind.TSX` 创建 `SourceFile`。由于只删除代码，不会自动补 `export {};`，需要 ESM 语法标记时可手动追加。
- ✅ **推荐配置**：推荐 `tsconfig.json` 设置 `target: "esnext"`、`useDefineForClassFields: true`、`verbatimModuleSyntax: true` 和 `erasableSyntaxOnly: true`；`typescript@5.8` 的内置检查可报错提示参数属性等不可擦除语法。
- 🌐 **生态插件**：Webpack/Rspack 可使用第三方 `ts-blank-loader`；项目采用 Apache-2.0 许可证。

### [Leaflet/Leaflet.markercluster 发布 v2.0.0 · GitHub](https://github.com/Leaflet/Leaflet.markercluster/releases/tag/v2.0.0)

Leaflet.markercluster 发布 v2.0.0，这是自 2021 年以来的首个版本，对插件进行了全面现代化：同一包同时支持 Leaflet 2.0 与 1.9，改为 ES module 并提供 TypeScript 类型，尽可能只使用 Leaflet 公共 API；同时带来约 2 倍加载速度、显著内存下降、基于 Web Animations API 的动画、键盘与屏幕阅读器可访问性改进，并修复 30 多个 bug。该版本面向 Baseline 2022 浏览器和 Leaflet 1.9+，包含多项破坏性变更。

- 🚀 **正式发布**：发布 `v2.0.0`，是 2021 年后的首个版本；同一包同时支持 Leaflet 2.0 和 1.9，要求 Leaflet 1.9+ 与 Baseline 2022 浏览器，IE 及旧浏览器 CSS 回退被移除。
- ⚡ **性能提升**：`addLayers` 添加 20 万标记从 900 ms 降至 415 ms，5 万从 172 ms 降至 72 ms；先添加标记再把组加到地图的常见模式从 21 s 降至 0.4 s；每标记内存约从 600 字节降至 370 字节；大组跨 12 个缩放级别缩放从 230 ms 降至 60 ms，`clearLayers` 最多快 40%。
- 🎨 **动画重构**：集群动画改用 Web Animations API 而非 CSS transition，动画期间标记停留在真实位置，不再触发 `move` 事件或使用临时 latlng；新缩放会取消运行中的动画；新增 `animationDuration` 选项，默认 300 ms；spider legs 会绘制并淡入，且尊重 `prefers-reduced-motion`。
- ♿ **无障碍改进**：集群图标获得可访问名称（如“12 markers”），可用新增 `clusterLabel` 翻译；spiderfy 作为 disclosure，集群带 `aria-expanded`，展开后的标记紧随集群进入 Tab 顺序，再次激活可关闭；Escape 可关闭 spider 并把焦点移回集群，键盘聚焦时显示覆盖多边形。
- 🧩 **模块与类型**：包入口改为 ES module，导出 `MarkerClusterGroup` 和 `MarkerCluster`，不再设置 `L.MarkerClusterGroup`、`L.markerClusterGroup` 等全局变量；提供从源码生成并在 strict 模式检查的 TypeScript 类型，支持 `MarkerClusterGroup<CircleMarker>` 等泛型；普通 `<script>` 标签需用 `dist/leaflet.markercluster-global.js`。
- 🔧 **API 调整**：新增 `getParent(layer)` 获取标记或集群的直接父集群，替代 `marker.__parent`；`clusterclick` 处理器可用 `e.originalEvent.preventDefault()` 取消默认缩放或 spiderfy；`polygonOptions` 可为接收集群并返回选项的函数；新增 `spiderfiedClusterOpacity`，默认 0.3；提供压缩构建和 source map。
- ⚠️ **破坏性变更**：移除 `MarkerCluster.css`，动画不再依赖 CSS；移除插件设置在标记上的 `_spiderLeg`、`_preSpiderfyLatlng`、`_backupLatlng`、`__dragStart` 等属性；`DistanceGrid`、`QuickHull`、`MarkerClusterNonAnimated` 不再公开；一个标记同时只能属于一个组；Leaflet 2.0 下需用 `class extends MarkerClusterGroup` 子类化；`getLayer(id)` 对未知 id 返回 `undefined`。
- 🐛 **缺陷修复**：修复 30 多个问题，包括地图缩放范围变化后标记消失、拖拽中地图缩放导致标记被聚合并消失、分块 `addLayers` 期间 `clearLayers` 未停止后续块、分数 `minZoom` 下未聚合标记不显示、无效 latlng 或过高 `maxZoom` 导致浏览器冻结、`zoomToShowLayer` 在标记移除或未入组时抛错等。
- 🛠️ **工程流程**：测试从 Karma/PhantomJS 迁移到浏览器中的 Vitest，并在 Leaflet 1.9 和 2.0 上运行；使用 Rolldown 构建、ESLint 按 Baseline 2022 检查、GitHub Actions 跑 CI 和 npm 发布；新增加载、缩放和内存基准测试 `npm run bench`；演示更新为 ES module 和 Leaflet 2.0，并使用推荐的 OpenStreetMap 瓦片 URL。

### [Leaflet - 一个用于交互式地图的 JavaScript 库](https://leafletjs.com/)

Leaflet 发布 2.0 beta 5，继续推进 2.0 测试版并提供从 1.x 迁移的指引；该开源 JavaScript 交互地图库仍以约 40 KB 的体积提供图层、交互、渲染、定制和无障碍等核心能力，并通过 ES 模块、TypeScript 类型和零依赖支持现代前端开发。

- 🚀 **2.0 beta 5 发布**：Leaflet 2.0 beta 5 已发布，官方同时链接 2.0 beta 系列更新说明和从 1.x 迁移指南；当前版本仍处于 beta 阶段，并非 2.0 正式版。
- 🔄 **1.x 迁移**：官方提供从 Leaflet 1.x 迁移到 2.0 的指引，升级者需结合 beta 变更说明处理 API 与用法调整。
- 🧩 **图层与覆盖物**：支持瓦片图层和 WMS、标记与弹窗/工具提示、折线/多边形/圆、GeoJSON，以及图片、视频和 SVG 覆盖层。
- 🎯 **交互与控件**：提供带惯性的平滑平移，支持滚轮、捏合、双击或 Shift 拖拽缩放，兼容鼠标、触摸和手写笔，并支持可拖拽标记以及缩放、图层、比例尺、全屏和版权控件。
- ⚡ **渲染性能**：采用 GPU 加速缩放和平移，矢量可用 SVG 或 Canvas 并实时裁剪和简化，支持高 DPI 屏幕和分数级缩放，随容器尺寸变化自动调整。
- 🎨 **样式与定制**：使用纯 CSS 定制样式，支持图片和 HTML 标记、自定义投影（超出内置 EPSG:3857/4326/3395），也支持楼层平面图、游戏或图片等非地理地图。
- ♿ **无障碍**：支持地图、标记和控件的键盘导航，控件带标签和替代文本，弹窗与工具提示对屏幕阅读器友好，内置文本可翻译。
- 💻 **开发者体验**：提供可 tree-shaking 的 ES 模块和 TypeScript 类型，零依赖，可用纯 JS 类扩展；快速开始示例从 `leaflet` 导入 `LeafletMap`、`TileLayer`、`Marker`，以 `new LeafletMap('map')` 初始化并链式添加图层、标记和弹窗。
- 📦 **体积与采用**：核心 JS 约 40 KB，驱动数百万网站上的地图，每周 npm 下载量超过 1000 万次。

### [pnpm 12.25.0 | pnpm](https://pnpm.io/blog/releases/12.25.0)

pnpm 12.25.0 发布，核心变化是让 pnpm 原生管理和运行 Rust crate 与工具链，并扩展 `pnpm pack`、`pnpm config set`、`pnpm view node` 等命令；同时修复多项供应链安全、锁文件解析、安装兼容性、补丁与 store 问题，强化跨生态依赖管理的一致性和安全性。

- 🚀 **全局安装 crate**：`pnpm add -g crate:<name>` 会构建 crate 的可执行文件并链接到全局 bin，例如 `pnpm add -g crate:ripgrep@14`；`pnpm list -g` 以 `crate:<name>` 列出，`pnpm update -g` 和 `pnpm remove -g` 使用同一 selector。
- ⚡ **运行 crate 与 rustup**：`pnx crate:<name>` 将 crate 及依赖下载到 store 并离线构建运行，例如 `pnx crate:ripgrep@14 --version`；`--package=crate:<name>` 和 `pkg:cargo/ripgrep@14.1.1` 也可指定 crate；全局 crate 可用 pnpm 安装的 `rustup` 运行，toolchains 存在 store 且不修改 `~/.rustup`，`rustup@<version>` 指定版本。
- 🧩 **Rust 工具链联动**：`pnpm update --latest` 在 `cargo.enabled` 为 true 时把 `rust-toolchain.toml` 固定的 Rust 版本移到该 channel 最新版，例如 `1.95.0` 或 `nightly-2026-01-01`；`pnpm outdated` 以 `rust` 列出，可用 `rust` 或 `!rust` 过滤；Rust shim 支持 `+<toolchain>` 和 `RUSTUP_TOOLCHAIN`，并先把版本安装到 store，还支持 channel 以机器 host 结尾的 toolchain。
- 📦 **pack 接受包规格**：`pnpm pack` 现在像 `npm pack <spec>` 一样接受 package spec，可打包 registry 包、git 仓库、tarball URL、本地目录或本地 tarball；registry 下载会按 metadata 中的 integrity 校验，例如 `pnpm pack foo@1.0.0` 和 `pnpm pack github:user/repo`。
- 🔧 **配置 dotted keys**：`pnpm config set` 支持 dotted key 更新 YAML 单项，例如 `pnpm config set -g globalPackagesConfig.virtualStoreType project` 保留其他全局包设置；`pnpm config get ca` 和 `pnpm config list` 会显示 `ca=` 或 `ca[]=` 设置的全部证书，多个 CA 输出为 JSON 数组，单个仍为字符串。
- 🔍 **node 查询与 runtime**：`pnpm view node` 读取 Node.js release index，`pnpm view node versions` 列版本，`pnpm view node@22 npm` 查内置 npm，`node@npm:node` 查 npm 包 `node`；新增 `pnpm runtime unset` 移除 `pnpm runtime set` 安装的 runtime；`hoistingLimits` 停止逐 workspace 提升的新值为 `projects`，旧 `workspaces` 仍可用。
- 🛡️ **依赖名与锁文件安全**：pnpm 拒绝 tarball、git 或 directory 依赖的 `package.json` 含无效 `name`，报 `ERR_PNPM_INVALID_DEPENDENCY_NAME`，防止 `esbuild@0.20.0(` 被当作 registry 包；两个不同 resolution 的包不能共享 lockfile 的同一个 `packages` 条目。
- 🔗 **URL/jsr/store 安全**：URL 依赖的 virtual store 目录冲突时加 hash suffix，含 `(`/`)` 与 `_`、peer 或 hash 后缀的 URL 不再误共享；拒绝 scope 或包名含下划线的 `jsr:` specifier；Unix 下基于 verified directory handle 打开 store lock；解析 runtime 的 `SHASUMS256.txt` 时跳过非 64 个十六进制数字的 hash。
- 🧪 **package.yaml/json5**：修复 `package.yaml`/`package.json5` 在 `--frozen-lockfile`、`--filter`、`sharedWorkspaceLockfile:false`、`file:` 目录依赖、`link:`/workspace 注入、`nodeLinker:loaded`、`pnpm deploy --legacy` 以及 peer 通过 `link:` 解析时的读取、链接和部署问题；`file:` 目录按 `files` 字段复制并执行 install scripts。
- 🛠️ **安装兼容修复**：修复 `nodeLinker: hoisted` 加 `hoistingLimits: projects` 下依赖环项目安装崩溃、共享 Unix 项目可执行文件属主问题、全局虚拟 store bin shim 保留首检路径、Ctrl+C 遗留临时文件，以及 macOS 仅对带 quarantine 的原生二进制运行 `xattr`；更兼容 npm 方式读取畸形 tarball 和 end-of-archive 后数据。
- ⚙️ **构建与补丁**：`pnpm patch-commit` 记录二进制文件变更，`patchedDependencies` 补丁按字节应用；生命周期脚本总是在其可达依赖之后运行；修复 `pnpm rebuild <pkg>` 在 `--ignore-scripts` 后未准备已批准 Git 依赖，以及 `rebuild`/`approve-builds` 在 isolated/hoisted 下保留未选 `file:` 目录依赖构建输出。
- ✅ **运行前依赖校验**：`verifyDepsBeforeRun` 启用时，`pnpm run`/`pnpm exec` 把缺失 lockfile 视为依赖过期，`install` 动作先恢复 lockfile，`error` 动作拒绝运行；修复 alias 下 `file:` 目录误报、裁剪 `minimumReleaseAgeExclude`/`trustPolicyExclude` 后误报，以及过滤检查保留否定 name 模式和含 `?` 模式。
- 📦 **store 维护**：`pnpm store prune` 在项目删除后清理全局虚拟 store 包、未使用 Python 环境和未链接 Cargo crate；使用全局虚拟 store 的安装无法注册项目时失败；`pnpm store add` 支持指向目录外文件的符号链接 tarball，无 tarball 报 `ERR_PNPM_STORE_ADD_NO_TARBALLS`，并更稳健处理多行元数据和损坏索引。
- 📊 **输出与审计**：`pnpm sbom` 对同一 lockfile 输出稳定顺序；`pnpm audit deprecations` 合并共享同一弃用消息的版本并只显示一次消息，长依赖链只显示直接依赖和最近两个包；`pnpm docs`、`pnpm home` 和 `pnpm repo` 打开浏览器前先打印 URL。

### [pnpm 12.24.0 | pnpm](https://pnpm.io/blog/releases/12.24.0)

pnpm 12.24.0 发布，新增 `pnpm audit deprecations` 与 `pnpm audit engines`，把安装警告汇总到 `Done in` 上方的 checks footer，并支持全局安装链接已批准的 agent skills；同时改进工作区 overrides/catalog 配置、安装摘要与进度输出，包含 tarball 解析对齐 npm 的安全修复及多项安装、解析、平台问题修复。

- 🧩 **审计命令**：新增 `pnpm audit deprecations`，列出 registry 标记为弃用的已安装包及引入它们的项目或包，有弃用包时退出码为 1，安装末尾的 deprecated 行指向该命令；新增 `pnpm audit engines`，列出不支持当前 Node.js 版本或平台的已安装包、各自要求及引入者，有不兼容包时退出码为 1，安装末尾相关行指向该命令。
- 🧩 **检查页脚**：安装结束在 `Done in` 上方显示 checks footer，列出弃用包、peer 依赖问题、不支持的引擎和平台、运行的生命周期脚本及锁文件供应链结论；终端中运行时在进度下方实时显示。弃用包单行如 `✗ 2 packages are deprecated: request@2.88.2 and uuid@3.4.0`，peer 问题提示运行 `pnpm peers check`，不支持的 Node.js 版本或平台按需求分组并显示满足所有包的范围，因可选构建失败而跳过的依赖列为问题。`pnpm:install-check` 日志事件对不支持引擎或平台携带 `code`、`pkgId` 和 `wanted`，引擎事件还带 `current`。
- 🛡️ **安全修复**：pnpm 现在按 npm 的方式读取每个包 tarball，否则拒绝；对畸形 PAX 头、非零大小目录项、重复设置同一键的 PAX 头以及连续文件条目均按 npm 的方式解析，避免同一 tarball 在 pnpm 与 npm 下安装出不同文件。
- 🔑 **审批权限**：`pnpm approve <pkg>` 对没有待处理请求的包不再授予所有权限，而是询问授予哪些权限；CI 或非交互环境需配置 `permissions` 或提前用 `pnpm approve-builds` 授予构建权限。`pnpm approve` 可跨更新批准 Git 依赖：交互提示按 R，或传包名和仓库 URL 且不带 commit；无效选择器会失败且不保存决定。
- 🌐 **全局技能**：全局安装现在可将已批准的 agent skills 链接到用户主目录下的 skill 目录；`pnpm approve -g` 用于审查全局安装包的 skills 和构建脚本。
- ⚙️ **工作区配置**：`pnpm-workspace.yaml` 支持分组形式的 overrides 和 catalog 设置：`overrides.rules` 与 `overrides.unused`（warn/ignore），`catalog.entries` 与 `catalog.unused`（ignore/prune），`catalog.mode` 和 `catalog.defaultSaveTarget` 控制 `pnpm add` 如何使用 catalog 及保存新条目；现有 map 形式和扁平设置继续支持。`pnpm install` 在完整解析中遇到本地声明权限未匹配依赖时发出警告，可用 `permissions.unused: ignore` 关闭。
- 📊 **安装摘要**：安装摘要将更新依赖单行显示，如 `↑ lodash 4.17.20 → 4.18.1`，降级用 `↓`，新版本变化部分按 `pnpm outdated` 着色；工作区仅在变更来自不同项目时标注项目，如 `in @scope/app` 或 `in 5 projects`；有新版本依赖在末尾单行提示运行 `pnpm outdated`。摘要不再标记弃用包或显示 `(x is available)`，只有安装无变化才打印 `Already up to date`；无先前安装的项目只列新增或变更依赖，单项目全新安装不再列所有直接依赖。
- ⚡ **进度统计**：安装结束时进度行替换为统计，如 `Packages: +58 -2 (90% downloaded)`，显示下载或复用比例；下方进度条中下载包画作 `↓`、复用包画作 `+`。`Scope:` 仅在过滤器选中部分工作区项目时打印；`pnpm install --lockfile-only` 恢复显示解析进度；共享锁文件的工作区内项目安装不再在进度行前加工作区根路径；CI 和管道输出中的大下载完成时只打印一行且无起始 `0.00 B` 行。
- 🐛 **安装修复**：修复 `pnpm install --offline --frozen-lockfile` 在 `pnpm fetch` 后复制工作区清单时 release-age 检查失败、`catalog:` peer 依赖来自本地 `file:` 依赖、`file:` 路径含括号导致锁文件键不完整、冻结安装中工作区 override 与锁文件相对路径等价被拒、并发安装共享 store 偶发复制空或不完整包文件、作用域 registry 变更后 `pnpm run`/`pnpm exec` 前重复安装、`pnpm deploy --prod --legacy` 对排除包补丁失败，以及全局虚拟仓库槽位移动后 `node_modules/.bin` 缺失命令等问题。
- 🛠️ **平台与二进制**：修复 FreeBSD x64 构建；Linux 和 macOS 的 pnpm 二进制缩小 10 到 13 MB，去掉仅调试器使用的符号名；Unix 上通过 Corepack 启动的脚本现在能收到发给 pnpm PID 的信号，需 Node.js 22.15+（22.x 系列）或 23.11+。下载的 Node.js、Deno、Bun 运行时在 `package.json` 声明 MIT 许可证，使 `pnpm licenses list` 可报告。
- 📦 **命令与设置**：`pnpm info` 和 `pnpm view` 对完全未发布包返回 `ERR_PNPM_PACKAGE_NOT_FOUND`；`pnpm add --save-types` 跳过完全未发布的 `@types` 包；修复 `pnpm sbom --dev` 遗漏开发依赖的可选依赖；空的 `XDG_CONFIG_HOME`、`XDG_CACHE_HOME`、`XDG_DATA_HOME`、`PNPM_HOME` 视为未设置；从全局配置或 `PNPM_CONFIG_CACHE_DIR` 读取的 `cacheDir` 支持前导 `~/`；`pnpm config set` 保留 Unicode 行分隔符；`pnpm-workspace.yaml` 以双引号为主时新增引用值也用双引号；项目自身 `pnpm-workspace.yaml` 在根已设置所有项时不再警告；修复 `minimumReleaseAgeExclude`、`trustPolicyExclude` 和 `allowBuilds` 中带 SemVer build metadata 的精确版本。

### [宣布推出 AnalogJS 3.0 ⚡️ - DEV Community](https://dev.to/analogjs/announcing-analogjs-30-146n)

AnalogJS 3.0 发布，这一基于 Angular、Vite 与 Nitro 的全栈元框架更新重点提升构建与部署灵活性，拆分可组合 Vite 插件，支持 Nitro v2/v3 和自带服务器，并加入实验性类型安全路由、流式 SSR、Angular NGP 编译支持、Vite 插件集成与 AI 编码代理指引，要求 Angular v20+。

- 🚀 **正式发布**：AnalogJS 3.0 发布，基于 Vite 和 Nitro 提供全栈速度，保留文件路由、Markdown 页面与博客、API/服务器路由、SSR/SSG、站点地图和 RSS 等能力，面向 Angular v20+。
- 🧩 **可组合插件**：`analog()` 不再统一配置 Angular 和 Nitro；`@analogjs/platform`、`@analogjs/vite-plugin-angular`、`@analogjs/vite-plugin-nitro` 分别只接收自身选项，`ng update` 和 `nx migrate` 会拆分现有配置，也可替换为 OXC Angular 或 Angular NGP 编译插件。
- 🔄 **Nitro 双版本**：Nitro v2 仍通过 `@analogjs/vite-plugin-nitro` 作为默认；Nitro v3 可作为标准 Vite 插件从 `nitro/vite` 引入，Analog 自动检测并配置正确版本，用户可继续使用稳定版 v2 并在准备好后升级。
- 🛠️ **自带服务器**：新增 `server.entry` 指向自有服务器入口，使用 `createAnalogHandler()` 挂载到 Express 等服务器；Hono 等 Fetch 服务器用 `createAnalogRequestHandler()` 接收 `Request` 返回 `Response` 或 `null`，Analog 负责 SSR、页面端点和服务端函数，其他请求交给 `next()`。
- 🏢 **NestJS 集成**：NestJS 集成覆盖 Express 和 Fastify 适配器，在 `onModuleInit` 挂载 Analog 且控制器保持优先；服务端函数、页面 `load` 和 SSR 在 NestJS 进程内运行，可通过 `injectNest()` 注入 NestJS 服务。
- 🧭 **类型安全路由**：实验性 `experimental.typedRouting` 从页面生成路由表，模板用 `LinkTo`，代码用 `injectNavigate` 和 `injectParams`；开启 `strictTemplates` 后，无效路由和参数会产生编译错误。
- 🛡️ **API 路由校验**：`defineApiRoute` 可使用任意 Standard Schema 库如 Zod、Valibot 或 ArkType 校验请求体；无效请求返回 422 和校验问题，且不会调用 handler。
- ⚙️ **NGP 编译**：支持 Angular 实验性 hybrid preprocessor，通过 `compilation: 'ngp'` 启用，默认开启 TypeScript 7 和 Angular 模板类型检查；也可安装 `tsrs` 并将 `typeChecker` 设为 `tsrs` 以使用 Rust 版 TypeScript 7 类型检查器。
- ⚡ **流式 SSR**：实验性流式 SSR 通过 `experimental.streaming` 和 `renderStream` 启用，立即发送 document head，并在每个 `@defer (hydrate …)` 块就绪时发送；它基于 Angular 增量 hydration，对 SEO/bot 请求自动回退到缓冲渲染，要求 Angular v21+。
- 🧩 **Vite 插件集成**：新增 `analog.setup` hook，允许 Vite 插件介入 Angular 编译，注册组件样式预处理器、控制 Angular 编译哪些文件，并通过 Vite CSS pipeline 提供组件样式；示例用该机制为 Tailwind 组件样式注入 `@reference`。
- 🧠 **AI 编码代理**：`@analogjs/platform` 包含 `AGENTS.md`，并以 `analogjs` skill 出现在 Agent Plugins v1.0.0 manifest 中；create-analog 和 Nx 新项目生成 `AGENTS.md`、`CLAUDE.md` 指向 node_modules 指南，文档提供 `llms.txt`、`llms-full.txt` 和页面 `.md` 版本。
- 📦 **生态升级**：支持 Angular v20-v22、Vite 6.x/7.x/8.x（含 Rolldown 和 OXC）、Vitest 4.x/5.x、Nx 21.2+ 到 24.x、Storybook 10.x、Astro 6.x/7.x。
- ⚠️ **升级要求**：Analog 3.0 要求 Angular v20 或更新版本；需要停留在 Angular v17-v19 的项目应继续使用 Analog 2.x；升级使用 `ng update @analogjs/platform@latest` 或 `nx migrate @analogjs/platform@latest`，迁移会处理 Vite 配置变更。

### [GitHub - erikbrinkman/d3-dag：用于可视化有向无环图的布局算法 · GitHub](https://github.com/erikbrinkman/d3-dag)

d3-dag 是一个面向 Web 的轻量级、TypeScript-first 的有向无环图（DAG）分层布局库，提供 Sugiyama、Zherebko、Grid 等布局算法，并新增了与 dagre 兼容的 API，可作为 React Flow 等场景中 dagre 的替代布局引擎；它通过 quality 预设、可组合的不可变 operator 以及更丰富的分层、去交叉和坐标分配策略，在包体积和布局质量之间提供可调的选择。

- 🎯 **dagre 兼容层**：把 `import dagre from "dagre"` 换成 `import { dagre } from "d3-dag"` 即可复用大部分图构建与布局方法，支持 `setGraph`、`setNode`、`setEdge`、`predecessors`、`successors`、`sources`、`sinks` 等，`dagre.layout(grf)` 还可选传入 `sugiyama()` 或 `zherebko()` 等 `Operator`，因此可直接作为 React Flow 的布局引擎。
- 🧩 **不可变 operator 模型**：库以 operator 为核心：带 fluent 接口的函数每次修改行为都会返回副本而不改动原 operator，例如 `graphStratify()` 后需用返回的新 operator 才能应用自定义 `id` 取值函数；泛型 operator 设计提供比 dagre v3 更深的类型安全。
- 🧠 **多种布局算法**：默认使用 Sugiyama 分层布局，`quality` 与 `ranker` 选项仅在其下生效；可将 `algorithm` 设为 `"zherebko"` 得到线性拓扑布局，或设为 `"grid"` 得到网格拓扑布局，并提供 JavaScript 中少见的算法与 ILP 最优交叉最小化。
- ⚡ **质量与速度预设**：`quality: "fast"` 采用 simplex 分层、DFS 去交叉和贪心坐标，在 184 节点的 genealogy 图上约 5.1 ms，比 dagre v3 快约 4 倍；默认 `"medium"` 采用两层去交叉和 simplex 坐标，约 49 ms、慢约 2 倍；`"slow"` 使用最优去交叉，仅适合小图。
- ⚠️ **兼容范围与差异**：不支持复合图（`setParent`、`parent`、`children`）、序列化（`json.write`、`json.read`）和 `alg.*`，需改用原生 operator；差异包括 `nodesep` 与 `ranksep` 默认均为 50、`layout` 把缺失的节点宽高设为 0、未设默认标签时新节点或边得到 `{}`、传入 `undefined` 等同于不传标签，且 `minlen`、`weight` 会保留但不影响布局。
- 📦 **安装与体积**：Node 环境可用 `npm i d3-dag` 或 `bun add d3-dag`，也可通过 unpkg 加载 `d3-dag@1.1.0`；打包体积仅为 elkjs 约 500KB 转译 Java 的一小部分，项目采用 MIT 许可证。

### [GitHub - posva/pinia-colada：🍹 Vue 的智能数据获取层 · GitHub](https://github.com/posva/pinia-colada)

总结失败：模型未返回符合格式的摘要。

### [GitHub - WebReflection/flatted：一个快速且极简的循环 JSON 解析器。· GitHub](https://github.com/WebReflection/flatted)

flatted 是一个超轻量（0.5K）且快速的循环 JSON 解析器，由 CircularJSON 作者维护，提供 ESM/CJS、CDN 以及 PHP、Python、Go、Rust 等语言版本；其 V1 对齐原生 JSON API，并通过扁平化索引机制处理循环引用，同时明确只支持 JSON 兼容值及必须成对使用 flatted 的序列化与解析方法。

- 📦 **包定位与分发**：flatted 定位为快速、极简的循环 JSON 解析器，可通过 `npm i flatted`、CDN 或普通模块使用，提供 ESM 与 CJS 导入方式，并有 PHP、Python、Go、Rust 版本。
- 🧩 **核心序列化机制**：`stringify` 会把对象、数组和字符串扁平化为唯一索引，索引以字符串表示以避免与数字冲突；`parse` 再通过扁平集合还原索引，例如循环数组可序列化为 `[["1","0"],{"a":"0"}]`。
- 🚀 **V1 API 对齐**：V1 增加与原生 JSON 一致的能力：`.parse(string, reviver)` 支持 `reviver` 参数，`.stringify(object, replacer, space)` 支持 `replacer` 和 `space` 参数。
- 🔄 **辅助方法**：提供 `toJSON` 和 `fromJSON` 两个辅助方法，用于让自定义对象在经历 JSON 序列化后仍能隐式恢复循环引用，例如在类的 `toJSON`/`fromJSON` 中包装 `Map` 条目。
- ⚠️ **混用与数据限制**：不能使用 `JSON.parse(Flatted.stringify(data))`，也不能使用 `Flatted.parse(JSON.stringify(data))`；要保证数据完整性只能使用 `Flatted.parse(Flatted.stringify(data))`。项目仅序列化和反序列化 JSON 兼容数据，socket 或内部类等非标准对象不会按预期处理，更复杂递归和数据类型可参考 Structured Clone polyfill。
- 🛠️ **运行兼容性**：所有兼容 `Map`、`Set`、`Object.keys` 和 `Array.prototype.reduce` 的 ECMAScript 引擎均可运行，即使这些能力由 polyfill 提供。

### [GitHub - visgl/luma.gl：用于基于 WebGL 的数据可视化的高性能工具包 · GitHub](https://github.com/visgl/luma.gl)

luma.gl 是 vis.gl 生态中的模块化 GPU 工具包，提供贴近 WebGPU 的可移植设备 API，并同时支持 WebGPU 与 WebGL 2，覆盖从 shader、GPU 资源、渲染管线、计算到 PBR 场景、glTF 2.0 资产和动画的完整能力，主要服务 deck.gl、kepler.gl、streetscape.gl 等数据可视化框架，同时允许应用按需采用模块而无需绑定单体渲染器。

- 🚀 **模块化定位**：luma.gl 是面向 Web 的模块化 GPU 工具包，提供贴近 WebGPU 的可移植设备 API，同时支持 WebGPU 和 WebGL 2，能力范围从底层 shader 与资源延伸到物理场景、开放 3D 资产、动画和数据可视化。
- 🧩 **分层能力**：提供可组合的 GLSL/WGSL shader 模块、PBR 材质、光照和基于图像的环境，以及共享的 scenegraph、动画、morph target、模型和资源管理原语；渲染管线和计算能力限于 WebGPU 支持的场景。
- 📦 **glTF 2.0**：一等支持 glTF 2.0 资产、物理材质、骨骼和变形动画，以及受支持的 glTF 扩展。
- 🧪 **ANARI 实验**：私有 @luma.gl/anari workspace 受 Khronos ANARI 对象模型启发，是实验性、私有的 retained scene 接口，并非官方 ANARI 实现，未认证或符合标准，也与 Khronos 无关联或背书。
- 🎯 **生态定位**：主要满足 vis.gl 套件中 kepler.gl、deck.gl、streetscape.gl 等数据可视化框架的 GPU 需求；应用可按需采用模块，无需引入独立渲染器、平行材质实现或单体场景运行时。

### [如何检测 Claude Duet](https://fingerprint.com/blog/how-to-detect-claude-duet/?utm_source=JSWeekly120126&utm_medium=newsletter)

Anthropic 推出个人 AI 代理 Claude Duet，以研究预览形式面向美国 Claude Pro、Max、Ultra 订阅者分批开放，当前流量较低但预计不会长期如此。它能在云端自有浏览器中代用户登录网站、读取收件箱并完成购买，因此更难与真实用户区分。Fingerprint 宣布其 Bot Detection Smart Signal 可将推断为 Claude Duet 的流量单独标记，帮助站点识别并制定允许、增加摩擦或阻止策略。

- 🚀 **正式发布**：Claude Duet 是 Anthropic 的新个人 AI 代理，用户可通过文本或语音下达任务，它在云端电脑上持续执行，关闭应用后仍会继续工作；当前以研究预览形式面向美国 Claude Pro、Max、Ultra 订阅者从 waitlist 分批开放。
- 🧩 **云端代理**：每个 Claude Duet 会话在自己的云端计算机和浏览器中运行；没有站点连接器时使用云端浏览器，能加载页面、填写表单、用用户真实凭据登录，并用 Link 或 Shop Pay 的一次性卡结账，对网站表现为普通浏览器用户。
- ⚠️ **检测难点**：Anthropic 表示 Claude Duet 会通过独特 User-Agent 和公布浏览 IP 声明代理身份，但这只是可复制的声明，并非 Web Bot Auth 式加密签名；真实云浏览器不带常见自动化标志，真实凭据和用户授权一次性卡也让账户与支付检查看到普通客户。
- 🔍 **识别结果**：Fingerprint 的 Bot Detection Smart Signal 现在会在响应中把推断为 Claude Duet 的自动化标记为 `bot_type` 为 `claude_duet`，与已识别的 Claude 助手流量分开；结果包含 `category` 为 `ai_agent`、`provider` 为 Anthropic、`identity` 为 `unknown`，以及 `high`、`medium`、`low` 的置信度。
- 🛠️ **落地步骤**：站点安装 Fingerprint 后，可通过 Server API 或 MCP Server 检查 `bot_type` 为 `claude_duet`，或在仪表盘按 bot 名称 Claude Duet 过滤；随后用规则引擎或自有系统决定允许、在登录和结账等敏感流程增加摩擦，或直接阻止。
- 🔄 **分类与上线**：Fingerprint 因 Claude Duet 声明自身为代理而将其归为 `good` bot，但这只描述其身份声明，不代表应允许其所有操作；已有 Bot Detection 客户无需额外费用，功能分阶段推出，此前被标为通用浏览器自动化的会话将改为按名识别，基于 `bot: bad` 或 `chromium_automation` 的规则可能出现小幅匹配变化。

### [DEVcember 2026 - 本季为你的开发注入动力！ | MESCIUS USA](https://developer.mescius.com/devcember?utm_source=CooperPress&utm_medium=JavaScript-Weekly&utm_campaign=SPJS-JSWeekly-Classified-11-26)

该页面仅说明某项促销在用户所在地区不可用，并建议改为联系销售讨论定价；未提供促销内容、适用地区或有效时间等细节。

- ⚠️ **区域限制**：该促销在用户所在地区不可用，页面未说明促销内容、适用地区或有效时间。
- 💬 **联系销售**：可通过电话 1.800.858.2739 或邮箱 us.sales@mescius.com 咨询定价选项。

### [GitHub - Pagepro/nexity：Nexity 是一个开源系统，用于在 Next.js + Sanity 上搭建和扩展 AI 原生网站。· GitHub](https://github.com/Pagepro/nexity)

Nexity 是 Pagepro 开源的 AI 原生网站搭建与增长系统，基于 Next.js + Sanity，把设计系统、页面区块、Sanity schema 和只读审查代理交给 Claude Code、Codex、Cursor 等编码代理，让营销人员借助 AI 新建区块、由开发者审核后上线。它同时提供无品牌基础模板、Meridian 演示站和可安装的代理层，并明确当前限制。

- 🚀 **开源定位**：Nexity 面向每次网站改动都落在开发者身上的团队，提供 Next.js + Sanity 开源起点；营销可用 AI 搭新区块，开发在上线前审核结果。
- ⚡ **快速开始**：要求 Node.js 22.12 或更高、pnpm 12.15 和 Sanity 账号（免费计划可用）；运行 `npm create sanity@latest -- --template Pagepro/nexity/base`，站点在 `http://localhost:3000`，Studio 在 `http://localhost:3000/admin`，可用 `pnpm agent:doctor` 检查代理层设置。
- 📦 **仓库与模板**：`base/` 是无品牌基础，`theme-meridian/` 是 Meridian 演示站，`.agents/` 是代理层；Base 为 pnpm monorepo，`web/` 是内嵌 Studio 的 Next.js 16 App Router 应用，`studio/` 是共享 schema 的独立 Sanity Studio，运行 `pnpm seed` 可导入 Meridian 数据，但会替换同 ID 文档，应使用全新数据集。
- 🧩 **技术栈**：最低版本包括 Next.js 16.4（App Router、Turbopack）、React 19.3、Sanity Studio 6.20（`next-sanity` 13.3、`@sanity/client` 8.11）、Tailwind CSS 4.3 与 shadcn/ui、TypeScript 7.0、Zod 4.6、Oxlint 1.89/Oxfmt 0.74、c15t 3.1 和 Resend 6.34。
- 🎨 **页面构建**：内置约两打区块，包括 hero、功能网格、bento 网格、分栏、统计、定价、对比表、推荐语、FAQ、联系表单、CTA 和列表等；每个区块有可见性、明暗主题、分隔线和锚点 ID 等共享选项。
- 🔄 **内容与编辑**：内容类型覆盖页面、博客、案例研究、播客、可复用库、共享区块、全局区块、页头和页脚；Studio 位于 `/admin`，支持点击编辑可视化预览、实时草稿预览、发布时基于标签重新验证而无需重建，以及带示例内容的 Sections Gallery。
- 🔍 **SEO 与 AI 可读**：提供逐页标题/描述/分享图/noindex/nofollow/canonical/hreflang、生成分享图、XML sitemap、带单一 `IS_INDEXABLE` 上线开关的 `robots.txt`、schema.org JSON-LD，以及发布前用 GROQ 检查标题和描述缺失或越界；站点还提供 `llms.txt`，任意 URL 加 `.md` 可取得 Markdown。
- 🧠 **代理层机制**：`AGENTS.md` 说明如何构建，`DESIGN.md` 定义视觉 token、区块结构和设计规则，`BRAND.md` 定义受众、语气与信息；`.agents/skills/` 提供开放 Agent Skills 格式的可重复工作流，`.agents/agents/` 提供带固定清单的只读审查者与审计者，如 `styling-fidelity-reviewer`、`sanity-schema-reviewer`、`groq-parity-reviewer`，可由 `create-section` 调用。
- 🛠️ **代理安装与更新**：starter 自带 `.agents/`、`.claude/` 符号链接和安装器；`pnpm agent:doctor` 检查环境，`pnpm agent:install --clients claude,codex,cursor` 可链接 Cursor，`pnpm agent:update --source <checkout>` 从指定检出更新技能和代理，`.agents/install-lock.json` 记录安装内容并阻止覆盖已修改文件。
- 💬 **营销技能**：`nexity-marketing-skills` 面向任意站点和 CMS，默认只读，包含 `brand-kit`、`site-contradictions`、`blog-post-quality-review`、`internal-links`、`blog-post-update` 等；可通过 `/plugin marketplace add Pagepro/nexity` 后 `/plugin install nexity-marketing-skills@nexity` 安装，或用 `npx skills add Pagepro/nexity`，且不包含在 starter 中。
- ⚠️ **已知限制**：starter 是用户自己的副本，不会自动更新；目前仅单语言；newsletter 表单只有 UI，未接邮件服务前不存储或发送地址；CMS 重定向和重写发布后约两分钟生效；部分技能需要 Chrome、Python 的 Pillow 或 ImageMagick、以及有写权限的 Sanity token；`product-mock` 仅在 `theme-meridian/` 可用；生产环境 Studio 仅提供于 `/admin`。

### [Advent of Code 2026](https://adventofcode.com/)

提供的正文只有多段 ASCII 图形、数字 1/2/3 和星号分隔符，未包含可识别的技术文章内容；因此无法整理出具体产品、版本、功能机制或影响范围的技术周刊摘要。

- ⚠️ **内容不足**：正文仅见图形与编号，没有发布信息、核心机制、版本号、限制条件或示例等可供摘要的技术信息。

### [请提供需要翻译的文章标题，我收到的只有“Reddit”这个来源名，没有标题正文。](https://www.reddit.com/r/adventofcode/)

总结失败：模型未返回符合格式的摘要。

### [活动 - Advent of Code 2026](https://adventofcode.com/2026/events)

Advent of Code 提供从 2015 年到 2026 年的历年活动统一入口，用户可由此访问每一届活动及其对应谜题、排行榜和统计数据，便于集中查阅历史内容与结果。

- 🗓️ **历年活动入口**：页面列出 2015 至 2026 年的 Advent of Code 活动，可按年份进入各届活动。
- 🧩 **配套内容与数据**：每个活动入口关联对应谜题、排行榜和统计数据，方便回看题目、成绩与统计信息。

### [第 21 天 - Advent of Code 2024](https://adventofcode.com/2024/day/21)

Advent of Code 第 21 天“Keypad Conundrum”描述了一个多级遥控按键谜题：玩家需在方向键盘上输入最短序列，经由两个机器人方向键盘逐级转发，最终让门前机器人操作数字键盘输入五个门禁码；题目要求计算每个码的最短按键序列长度与代码数字部分乘积之和。

- 🎯 **问题目标**：为数字键盘上的五个门禁码寻找你方向键盘上的最短按键序列，并求这些码的复杂度总和。
- 🧩 **键盘布局**：数字键盘为`789`、`456`、`123`、空位加`0A`；方向键盘为`^A`与`<v>`，所有机器人初始都指向所在键盘的`A`。
- ⚙️ **遥控机制**：方向键使机械臂移动一格，`A`使机械臂按下当前瞄准的按钮；上层方向键盘控制下层机器人，形成人、两个机器人方向键盘和门前数字键盘共四级操作链。
- ⚠️ **空洞限制**：机械臂只要瞬间瞄准键盘上无按钮的空洞就会不可恢复地 panic，因此最短序列还必须避开这些空洞位置。
- 📊 **复杂度计算**：单个码的复杂度为你在自己方向键盘上所需最短按键序列长度乘以代码去掉前导零后的数字部分，例如`029A`对应`68 * 29`。
- 🧪 **示例结果**：示例五码`029A`、`980A`、`179A`、`456A`、`379A`的最短长度分别为 68、60、68、64、64，复杂度总和为`126384`。
