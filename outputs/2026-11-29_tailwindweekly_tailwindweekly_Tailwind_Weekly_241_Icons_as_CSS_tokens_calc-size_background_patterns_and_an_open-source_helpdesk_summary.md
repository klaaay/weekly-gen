# [Tailwind Weekly #241: Icons as CSS tokens, calc-size() background patterns, and an open-source helpdesk 🧩](https://tailwindweekly.com/issue-241/)

### [获取失败](https://github.com/hunvreus/basecoat/blob/main/CHANGELOG.md?ref=tailwindweekly.com)

无法总结：获取内容失败，状态码 429。

### [tailwind-variants/CHANGELOG.md（main 分支）· heroui-inc/tailwind-variants · GitHub](https://github.com/heroui-inc/tailwind-variants/blob/main/CHANGELOG.md?ref=tailwindweekly.com)

tailwind-variants 的 CHANGELOG 显示，4.1.0 于 2026-11-26 发布，新增 defineVariants 类型辅助函数，并优化 props 缓存与复合变体匹配，同时修复缓存键冲突和槽位结果污染；4.0.0 通过编译合并表、模块化导出和缓存策略显著提速，并带来多项破坏性变更，后续 4.0.1/4.0.2 补齐数值键与 TypeScript 5.7+ 类型性能问题。

- 🚀 **4.1.0 发布**：新增 defineVariants，可从 .、/lite 和 /config 导出，用于在 tv() 外定义带类型的选项，并通过 VariantProps 读取（#325、#326）。
- ⚡ **props 缓存优化**：4.1.0 的 props 缓存严格按 variant 轴和 compound 条件键索引，使 id、aria-label、onClick、children 等透传 props 命中缓存而不再破坏或序列化缓存（#327）。
- 🧩 **复合变体匹配**：4.1.0 增加 compound variant 匹配的字符串快速路径；修复冷调用与缓存调用在 false/"false" 匹配 null 或缺省无默认值属性、1 匹配 "1" 以及 prototype 命名变体上的一致性问题。
- 🐛 **缓存与槽位修复**：4.1.0 让缓存槽位结果复制实际 props，避免后续变更泄漏到 slot 覆盖；同时修复 null/"null"、NaN/"NaN"、数组/对象造成的缓存键冲突，以及原地修改 compound 默认值未刷新静态结果的问题。
- 📦 **4.0.0 模块化导出**：4.0.0 默认入口导出 twMerge、twJoin 和 clsx；新增 /merge 提供不带 tv 的 merger，/config 提供 twMergeConfig、extendTailwindMerge、createTailwindMerge、createTwMerge、fromTheme、validators、mergeConfigs、getDefaultConfig 等。支持 extend: [a, b, c] 多重扩展（#297）。
- ⚡ **4.0.0 性能提升**：4.0.0 使用预合并静态核心和编译合并表，热 tv() 约比 3.3.1 快 3.5 倍，含 compound variants 时超过 6 倍；cn() 在 join-and-merge 上约 2 倍，插值参数超过 7 倍，唯一任意值约 2 倍。compound variants 不进入缓存键（#317）。
- ⚠️ **破坏性变更**：4.0.0 将 twMergeConfig 限定在 /config，默认入口调用会抛错；移除 experimentalParseClassName；cn("a", 0) 返回 "a"、cn(0) 返回 "0"；空类列表返回 "" 而非 undefined；未知 variant/slot 键报错；移除 tailwind-merge 与 tailwindcss peer。迁移见 .docs/migrations/v3-to-v4.md。
- 🔧 **4.0.0 行为修复**：4.0.0 修正未标注的 font-[Inter] 归为字体家族、font-[700] 归为字重，并补齐 contain-*、bg-gradient-to-*、bg-conic、columns-auto、max-h-none 及额外尺寸刻度；生产环境移除 debug reporter；compoundSlots 不再扩大 variant 推断（#316）。
- 🧪 **后续补丁**：4.0.1 让 props 和 VariantProps 接受数值 variant 键（#318）；4.0.2 使 compoundVariants 在 TS 5.7+ 且条目很多时保持线性类型检查（#322）。
- 🛠️ **工程维护**：项目引入 pnpm compile-tables、隔离 benchmark 套件和 pkg.pr.new，工具链升级到 Vitest 5、tsup 9、Biome 2.6、pnpm 12，并完成 audit clean（#315）。
- 📈 **版本演进**：历史版本中，3.0.0 将 tv 拆分为原始版和 lite 版；2.1.0 为 tailwind-merge 模块加入懒加载；2.0.0 将 tailwind-merge 改为可选 peer，性能提升 37%–62%，包体从 5.8KB 降至 5.2KB。

### [最新更新 - 最新的 Shadcn UI 区块、组件、页面与主题](https://www.shadcnblocks.com/new?ref=tailwindweekly.com)

shadcn/ui 的 What's New 更新日志显示，过去 90 天新增 1696 个条目、更新 77 个条目，其中包含 1563 个 blocks、137 个 components、48 个 pages 和 25 个 themes；完整库规模达到 3503 个 blocks、2241 个 components、97 个 pages 和 23 个 templates，更新重点从基础组件扩展到可直接组合的页面区块、应用外壳、电商流程和主题体系。

- 📦 **发布规模**：过去 90 天新增 1696 个、更新 77 个 shadcn/ui 条目，其中 1563 个 blocks、137 个 components、48 个 pages、25 个 themes。
- 🧩 **区块覆盖**：新 blocks 覆盖音频播放器、预约通话、倒计时、Hero、画廊、展示型 Bento、统计、时间线、电商商品页、日历、Dashboard、应用外壳和背景图案等场景。
- 🛠️ **组件扩展**：新 components 包含大量 Accordion 变体、Calendar 的月/周/日/年视图、data toolbar、filter panel、sparkline、stat、地址簿、产品库存、客户详情、结账、订单管理和发货等管理型组件。
- 🎨 **主题新增**：25 个新 themes 包括 AstroVista、Autoblog、Bold Wikipedia、Celestial、Chalk、Deep Purple、Japan Blues、VS Code、WhatsApp 和 Zen Inspired，覆盖编辑、企业、作品集与产品界面风格。
- 📚 **页面模板**：48 个新 pages 覆盖 About、Portfolio、Projects、Services、Careers、Case Studies 和 Changelog 等企业站与作品集页面。
- 📈 **电商与后台**：电商部分新增 Hero、商品卡、产品列表、产品详情、快速查看、结账、购物车、商店定位和愿望单等区块，后台部分补充订单管理、发货、库存、客户详情、收件箱、看板、项目与团队列表。
- 💻 **应用外壳**：Application Shell 示例包括 AI 聊天、邮件、Issue 跟踪、Wiki、代码仓库、CI 流水线、电子表格、幻灯片编辑器、云控制台和 IDE 等布局。
- ✅ **发布节奏**：站点标注自 2024 年起按月发布，由 12 人团队维护，已持续 35 个月且 0 次错过，并显示所有系统正常。

### [Glance：原生 macOS Markdown 查看器](https://glance.md/?ref=tailwindweekly.com)

Mac 原生 Markdown 查看器与编辑器 Glance 发布 v0.3.0，安装包 15.0 MB，主打在 Finder 中通过 Quick Look 即时预览 .md 文件，并用原生引擎渲染 LaTeX、Mermaid、表格与代码。产品采用免费阅读、Pro 付费编辑模式：阅读永久免费，Pro 提供 14 天试用和 9.99 美元一次性授权，最多覆盖三台 Mac；应用离线优先，仅保留更新检查与许可证验证两类网络请求。

- 🚀 **版本与平台**：Glance v0.3.0 以 15.0 MB DMG 分发，要求 macOS 14 Sonoma 及更高版本和 Apple Silicon Mac；没有 Intel 构建，也没有 iPad 或 iOS 版本且暂无计划。安装时拖入 /Applications，首次打开以让 macOS 注册 Quick Look 预览。
- 🧩 **原生渲染**：内置原生渲染引擎而非 WebView，支持 LaTeX、Mermaid、表格和代码即时渲染；代码、配置、JSON、YAML、CSV、日志和纯文本以带语法颜色与行号的代码视图打开。
- 📦 **免费阅读与 Pro 编辑**：阅读永久免费且无需账号；编辑需 Glance Pro，试用从首次编辑开始，14 天、无需信用卡和注册，之后一次性 9.99 美元，授权最多三台 Mac 并含一年更新；试用结束后应用退回查看器，文件保持原样。
- 💻 **Quick Look 与文件夹**：在 Finder 中按空格即可用 Quick Look 预览 Markdown；可用 ⌘O 打开文件夹或拖到 Dock 图标，Markdown 文件显示在侧边栏，输入即保存，外部修改就地更新，且不会向文件夹写入索引或配置文件。
- 🛠️ **编辑与源码**：Pro 支持在渲染页面上直接选中文本并输入，或并排显示 Markdown 源码编辑；提供内联格式、表格列插入与单元格就地编辑、Mermaid 源码调整并用 ⌘↩ 更新，保存为干净 Markdown 回写同一文件。
- 🔍 **查找与缩放**：⌘F 可在文件内查找并高亮所有匹配项；双指捏合可围绕指针位置智能缩放，便于查看图表、公式或代码细节。
- 🌐 **网络与隐私**：网络请求仅两类：检查 glance.md 更新，以及启动时通过 Polar 验证 Pro 许可证；不上传用户或文件信息，无分析和跟踪，更新检查可在设置中关闭；文档引用网络图片时会下载该图片。
- 📚 **文件格式**：支持 .md 和 .markdown，也支持较少见的 .mdown、.mkd、.mkdn；文件夹侧边栏和 Quick Look 预览覆盖 Markdown 笔记，源码与数据文件则进入代码视图。

### [使用 calc-size() 让高度适配背景图案尺寸](https://ishadeed.com/article/fit-height-background-pattern-calc-size/?ref=tailwindweekly.com)

这段文字不是技术文章或产品发布信息，而是一则内容推荐说明：推荐内容应简洁讲清观点，至少包含一个图示或清晰示例，并让读者学到新知识或至少复习已有知识，同时强调推荐质量。

- 💬 **内容定位**：文本是内容推荐承诺，并非技术公告或功能说明，未涉及具体产品、版本或技术机制。
- 🎯 **表达标准**：要求用较少文字清晰解释观点，避免冗长表述。
- 📊 **示例要求**：每条内容至少包含一个图示或一个清晰示例，以增强理解。
- 🧠 **学习目标**：内容需让读者学到新东西，或至少提醒其已了解的知识。
- ✅ **质量承诺**：强调将提供高质量的内容推荐，但未给出具体推荐主题或来源。

### [在 Web UI 中使用图标的最佳方式 • Lea Verou](https://lea.verou.me/blog/2026/icons/?ref=tailwindweekly.com)

文章介绍一种以 CSS 自定义属性和设计令牌为中心的图标系统：把图标定义为 `--icon-[name]` 的 `<image>` 值，通过 `--icon`、`--icon-start`、`--icon-end` 在选择器、交互状态、媒体查询和容器查询中声明，再由伪元素以 `mask` 绘制，从而无需在 HTML 中内联 SVG 即可插入和覆盖图标。文章还给出 Safari/WebKit 兼容性绕行方案、远程图标与多色图标的限制、未来 CSS 规范方向，并发布 `@nudeui/icons` 包。

- 🎯 **设计目标**：将图标作为设计令牌管理，追求高信噪比：用最少声明表达增改图标意图；默认图标可由组件 CSS 统一赋予，调用处只按需覆盖；覆盖和响应状态变化不应产生可用性断崖。
- 🧩 **核心机制**：图标存为 `--icon-trash` 等 CSS 变量，值为内嵌或远程 `<image>`；`--icon-start`、`--icon-end` 分别经 `::before`、`::after` 插入，伪元素设为 `1em` 方块，以 `currentColor` 为背景并用 `mask` 裁出图标形状；`--icon` 作为高层入口由组件重定向到底层位置变量。
- ⚙️ **条件启用**：用 `@container style(--icon-start)` 仅在属性存在时应用伪元素样式，并用 `@property --icon-start { syntax: '*'; inherits: false }` 阻止继承，再在伪元素内显式 `inherit`；否则带图标的容器会让所有后代甚至行内元素长出图标。
- 📈 **兼容策略**：样式查询已被列为 Baseline 2026，但文章称全球约 93% 用户可用；Chrome 自 2023 年 111 版支持，Firefox 到 2026 年 5 月才支持。图标可作渐进增强，关键场景用 `.icon`、`.icon-start` 等类回退，`image-set()` 可让无变量时伪元素消失。
- 🎨 **样式与无障碍**：通过 `--icon-style-color`、`--icon-style-size`、`--icon-style-voffset`、`--icon-style-spacing` 定制颜色、尺寸、垂直偏移和间距；加入 `forced-color-adjust: none`、`pointer-events: none`、`flex: none` 与按 cap height 对齐；用 generated content 的替代文本机制为纯图标控件提供可访问名称。
- 🐛 **Safari 首次修复**：WebKit bug #301609 会导致图标在 Safari 中要等用户交互后才显示；绕行方案是在 `@container` 外对 `::before, ::after` 施加零时长动画 `webkit-301609 0s` 强制重算样式，并用仅 Safari 18+ 的 `@supports` 和 `@layer` 限制范围；同一方案也顺带修复 #320220。
- 🐛 **继承修复**：WebKit bug #325900 涉及非继承注册属性上的 `inherit` 不可靠：悬停时直接设置 `--icon-start` 的按钮不更新。绕行方案是在 Safari 条件块中把 `--icon-start` 重新注册为 `inherits: true`，再在 `@container style(--icon-start)` 内用 `* { --icon-start: initial }` 在后代重置，并放入 layer 让无 layer 声明优先。
- 🌐 **远程图标**：远程 SVG 的相对 URL 会按使用图标的 CSS 文件解析，因此实践中需根相对路径；注册为 `<url>` 或 `<image>` 并用 `initial-value` 只有 Firefox 完全正确，Safari 和 Chrome 有解析差异。当前跨浏览器方案是以 `<url> | <image> | none` 注册且 `initial-value: none`，再在 `:root` 声明实际图标；缺点是每个图标写两处，注册属性仍是全局且不进入 shadow root。
- ⚠️ **限制**：mask 方案只适合单色图标，透明度变化可以；多色可用 Allegro 的堆叠 mask 最多三色，全彩图标改用背景图，文本图标可直接放 `content`。整个伪元素被 mask 后无法再单独加背景或边框；任意动画仍需内联 `<svg>`，预定义动画仍在探索。
- 🔮 **规范方向**：未来方向包括 CSS Linked Parameters 向 SVG 传颜色、accent-color、stroke width 等参数而无需图标库适配；`ident()` 支持 `--icon: trash` 这类标识符写法并结合 `attr()`；更紧凑的 `@property` 注册语法与 `@mixin` 集中伪元素样式；content 属性规则调整后有望不再依赖背景图。
- 📦 **可用实现**：作者发布 `@nudeui/icons`，只含图标系统不含图标，提供 `--icon-start`、`--icon-end` 及 `.icon`、`.icon-start`、`.icon-end` 类；为保留最大控制权未默认包 layer，但建议使用方以 layer 导入。

### [use client 是做什么的？—— overreacted](https://overreacted.io/what-does-use-client-do/?ref=tailwindweekly.com)

React Server Components 中的 `'use client'` 与 `'use server'` 被解释为模块系统内的客户端/服务器边界语法：前者把服务端对客户端代码的引用类型化为 `<script>`，后者把客户端对服务端函数的调用类型化为 `fetch()`/RPC。由此，跨两台机器的前后端可按单一程序建模，实现跨网络组合，并让类型检查、引用查找和死代码分析覆盖边界。

- 🧩 **核心命题**：`'use client'` 是类型化的 `<script>`，`'use server'` 是类型化的 `fetch()`；二者把客户端/服务器边界放进模块系统，使跨机器应用可按单一程序建模并组合。
- 🔄 **`'use server'`**：在模块级标记导出函数为可从客户端调用；客户端 `import` 得到执行 HTTP 的 `async` 函数，服务端 `import` 仍是普通函数，HTTP 端点可自动生成，本质是面向客户端-服务器应用的 RPC 变体。
- ⚠️ **采用代价**：文章承认 `'use server'` 不如手写 `fetch` 显式，且 API 多消费者受限于同一代码库，并需考虑版本与部署；示例也未处理竞态和错误。
- 🎨 **`'use client'`**：从服务端 `import` 标记为 `'use client'` 的模块不会拿到真实函数，而是客户端引用，如 `/src/frontend.js#LikeButton`；JSX 可序列化为含引用和 props 的 JSON，再生成加载对应文件并调用对应函数的 `<script>`，也可用同一原语预渲染初始 HTML。
- 🔗 **两扇门**：`'use server'` 打开客户端到服务端的门，`'use client'` 打开服务端到客户端的门；两个 `import` 都不执行对方代码，只允许一侧引用另一侧代码并传信息，因为运行时没有共享执行上下文。
- 🛠️ **工程收益**：边界成为语法连接后，可做类型检查与可序列化约束、Find All References、未使用端点分析和死代码消除；前后端逻辑可封装为自包含抽象，按 `export`/`import` 组织，无需全局 API 命名方案。
- 🔮 **长期判断**：作者认为这两个指令的重要性可比结构化编程、一等函数和 `async`/`await`，预期其影响会超出 React 甚至 JavaScript，成为模块系统层面的 RPC 与向客户端发送代码的通用模式。

### [opendesk · 开源帮助台与团队收件箱](https://opendesk.sh/?ref=tailwindweekly.com)

开源帮助台 opendesk 将邮件、实时聊天、帮助中心和团队自有邮箱整合为共享收件箱，以 Apache-2.0 同一代码同时提供 Cloud 与自托管，并内置可审批的 AI 助手 Ollie，支持跨语言回复、工单流转和工具调用。

- 🚀 **开源与同源**：opendesk 以 Apache-2.0 在 GitHub 公开开发，Cloud 与自托管使用同一代码库，不存在带额外功能的闭源版本；自托管可按一条 `curl -fsSL https://opendesk.sh/install.sh | sh` 安装。
- 🧩 **统一队列**：邮件、实时聊天、帮助中心和团队自有邮箱进入同一个共享收件箱；工单可分配、协作回复，所有变更实时同步到每个屏幕，回复可从 Gmail、Microsoft 365 或 SMTP 的自有地址发出。
- 🧠 **Ollie 助手**：Ollie 基于已发布文章回答聊天，按客户语言回复并给出来源；可根据会话、保存的回复和文章起草回复并支持双向翻译、分诊标签和优先级；通过 MCP 查询订单与账户，涉及更改时先请求批准，所有动作标记为 Ollie。
- 🛡️ **AI 边界**：客户内容只用于执行所请求的 AI 功能，不用于训练模型，管理员可对整个工作区关闭 AI；Collab 邮件不会发送给 AI 提供商；风险操作需人工确认。
- 🎨 **聊天与帮助中心**：网站可嵌入 15 种语言的实时聊天组件，用户要求真人时立即转交团队；帮助中心文章支持按语义搜索，并由 Ollie 从文章生成回答。
- 📈 **SLA 目标**：按优先级设置首次回复和解决目标，在工单上倒计时并计入工作时间；页面示例显示首次回复剩余 11m、6m 内达成和已违约状态。
- 🔄 **到达规则**：邮件到达即按条件路由、打标签和设优先级，例如消息提到 refund 时自动标记 Refund、分配给 Billing 团队并设为 high。
- 🏢 **Collab 自有邮箱**：成员可连接 Google、Microsoft 或 IMAP 账户并在 opendesk 内双向同步处理全部文件夹和标签；账户可私有（连管理员也不可见）或共享给指定团队和人员，也可只共享单个会话；从自有地址回复的工单回复回到工单，Collab 邮件不会变成工单。
- 💻 **桌面与移动端**：提供 Mac、Windows、Linux 桌面应用和带推送的 iPhone 应用，共享同一收件箱和实时更新，可登录多个工作区；桌面端支持原生通知、Dock 角标和快捷键。
- 🛠️ **自托管架构**：自托管由单个 Go 二进制、实时网关和 Postgres 组成，放在 Caddy 后自动处理 HTTPS，不需要 Redis 或 Kafka；安装脚本会校验 SHA256SUMS、生成 `.env`、`docker-compose.yml` 与 `Caddyfile`，升级是拉取后重启。
- 🔗 **开放 API**：应用自身使用的 API 对外开放：支持 scoped keys、幂等创建（`Idempotency-Key`）、签名 webhook 和带重放的实时 socket；提供由服务端生成的 OpenAPI 3.1 规范，事件示例包含 `seq`、`OD-Event-Type` 和 `OD-Signature`。
- 📦 **定价**：Free 为 1 个邮箱和 1 名成员、每月 $0.50 AI 用量；Pro 为每回答用户 $18/月、邮箱和成员不限、每席位每月 $10 AI 用量池；Collab 为每回答用户 $38/月，在 Pro 基础上加入自有邮箱、每席位每月 $20 AI 用量池和每席位 25 GB 邮件池；自托管免费且不限量，使用自己的 AI key 或本地模型；Viewers 免费。
- 🔍 **数据可迁移**：所有数据可通过 REST API 访问，自托管数据位于可读的 Postgres schema，可从 Cloud 迁移到自有服务器并使用同一代码。

### [Lucide Extended：填充版与双色调版 Lucide 图标](https://lucideextended.applifted.work/?ref=tailwindweekly.com)

总结失败：模型未返回符合格式的摘要。

### [RenderPixels · 从你的 AI 助手获取像素级精确图像](https://renderpixels.com/?ref=tailwindweekly.com)

RenderPixels 是面向 AI 助手的图片渲染服务，通过远程 MCP 和 OAuth 接入 Claude、ChatGPT 等助手，让助手用自然语言编写 HTML/Tailwind CSS 设计并在真实浏览器中按平台精确尺寸渲染，输出可下载文件和永久链接，并提供品牌套件、渲染前检查和每月免费额度；其定位是解决 OG 图、社媒图、logo 和 favicon 等确定性尺寸需求，而不是生成照片或插画。

- 🚀 **产品定位**：RenderPixels 让 AI 助手根据自然语言生成 Instagram 帖、横幅、logo 或 favicon 集，并按各平台要求的精确尺寸返回可直接使用的文件，每个文件都有永久 URL。
- 🧩 **核心机制**：AI 助手把设计写成 HTML 和 Tailwind CSS，RenderPixels 在真实浏览器中渲染；每次渲染会报告文字被裁切、字体或图片缺失，助手可修正后重试；同一设计可一次返回多个尺寸。
- 🔗 **连接方式**：通过远程 MCP 和 OAuth 接入，无需 API key，支持 Claude、Claude Code、ChatGPT、GrokBot 及任何支持远程 MCP with OAuth 的助手；MCP server URL 为 `https://renderpixels.com/mcp`，不支持 OAuth 的助手无法连接。
- ⚡ **与图像模型对比**：2026 年 11 月的同 prompt 对比中，要求 1200 × 630 的 OG 图，ChatGPT 内置图像生成器返回 1731 × 909、2.5 MB PNG，约重 29 倍且需再调整压缩；RenderPixels 返回 1200 × 630、85 KB PNG，文字全对，不到一秒渲染完成。
- 📱 **输出示例**：示例覆盖 Instagram 帖 1080 × 1440 PNG、X header 1500 × 500、透明 logo 1200 × 480 PNG、favicon 集含 `favicon.ico`、apple-touch-icon、PWA 和 maskable 图标、Open Graph 1200 × 630，以及本页分享图的 1200 × 630 和 1600 × 900。
- 🎨 **品牌套件**：可把颜色、字体和 logo 保存为品牌套件，之后按名称调用，每次渲染使用同一套件并适配平台尺寸；没有 logo 也可在服务中制作并存入套件，logo 可来自 https URL 或早前渲染，字体可用 Google Fonts 或自有 `.woff2`。
- 🛠️ **设置步骤**：Claude 在 Settings 的 Connectors 添加自定义连接器并填入 MCP URL；Claude Code 运行 `claude mcp add --scope user --transport http renderpixels https://renderpixels.com/mcp` 后用 `/mcp` 认证；ChatGPT 添加自定义 MCP server 插件并在消息中 `@RenderPixels`；其他助手使用 Streamable HTTP 传输和 OAuth。
- 💡 **免费额度与计费**：每月有 50 次免费渲染，无需银行卡，额度在每月 1 日 UTC 重置；超出后 1 credit 等于 1 次渲染，credit 永不过期且无订阅，整套 favicon 仍算 1 次渲染，编辑和修复裁切文字或缺失字体的重新渲染各算 1 次。
- 📊 **价格**：使用代码 `BF2026` 在结账时享 20% 折扣，截至 Nov 30；2,000 credits 为 $10 或 $8，6,000 为 $25 或 $20，15,000 为 $50 或 $40，40,000 为 $100 或 $80，原文标注每渲染成本分别为 $0.005、$0.0042、$0.0033、$0.0025。
- 🔍 **能力边界**：不生成照片或插画，只渲染 HTML 和 CSS，可绘制文字、形状和 SVG 插画，并可通过任意 https URL 放置照片；照片级写实图片应先用图像模型生成再以 URL 引入。
- ✅ **商业使用**：用户拥有所制作的图片，但需对输入内容如字体、logo 和照片拥有相应权利，具体以 Terms 为准；删除账号会删除渲染及其图片，相关链接将停止加载，需提前下载要保留的内容。

### [无脑](https://brainless.swerdlow.dev/?ref=tailwindweekly.com)

brainless 把 Claude Code、Codex 和 Grok 的交互界面做成 shadcn 组件，并展示通过 shadcn CLI 添加 pricing block、再嵌入现有页面的流程；同一需求在三种 agent 界面中的读取、编辑、构建和状态反馈，说明这些组件可用于复用 AI 编程/终端界面的 UI 与交互。

- 🧩 **组件定位**：brainless 提供 Claude Code、Codex、Grok 三类 agent 界面的 shadcn 组件，页面标题为 Claude Code, Codex, and Grok interfaces as shadcn components，并标注 Copy agent prompt 与 Used by xulux.ai。
- 🛠️ **CLI 安装**：示例通过 `bunx shadcn add brainless/pricing` 添加 block，Claude Code 界面显示结果为 Added 1 block · 2 files。
- 📦 **页面集成**：添加后页面代码更新为 `<Pricing tiers={TIERS} />`，插入在 `<Features />` 与 `<Footer />` 之间；Claude Code 显示 app/page.tsx 有 3 处新增。
- 💻 **三端覆盖**：同一类需求分别出现在 Claude Code v2.1.206、OpenAI Codex v0.132.0 和 Grok Build Beta 0.2.93 的界面中，分别要求把 brainless pricing block/section 加到 landing page、docs site 和 marketing page。
- ⚙️ **执行链路**：Codex 示例显示读取 app/(marketing)/page.tsx、编辑 components/pricing.tsx（+22 −0）并运行 pnpm build；Grok 示例显示读取页面、写入 components/pricing.tsx、hooks 3/1、9.2s 完成，并处于 always-approve。
- 🎨 **状态与版本**：Claude Code 示例标注 Fable 7 with xhigh effort · Claude Max，并显示 xhigh、/effort、auto mode on 与 Thinking 状态；Codex 展示 gpt-6.9 low、步骤 2/3 和目录容量 16K/500K；Grok 展示 Grok 4.21、xhigh、Plan mode 提示与快捷键。

### [自托管数字产品店铺与结账 | Paymug](https://paymug.co/?ref=tailwindweekly.com)

Paymug 是一个可自托管的数字商品销售平台，定位为 Lemon Squeezy、Polar 和 Gumroad 的替代方案，强调 0% 平台费、资金直达商户自己的 Stripe/PayPal 或其他支付网关，并可一键部署到自己的 Cloudflare 账户。它基于 Cloudflare Workers、D1 和 R2 运行，提供商店前台、结账、订阅、席位、许可证密钥、客户门户、REST API 和内置 MCP 服务器；开源核心免费，Pro 版增加邮件营销、弃购挽回、联盟、CMS、多店铺和私有 GitHub 仓库交付等增长工具。

- 🎯 **产品定位**：Paymug 是面向数字商品销售的自托管平台，定位为 Lemon Squeezy、Polar 和 Gumroad 的替代方案，强调商户在自己的 Cloudflare 账户部署并保留客户与收入控制权。
- 🛡️ **账户与费用**：部署后可即时开店，无平台人工审核；Paymug 收取 0% 平台费，商户仅承担支付网关费用。对比 Lemon Squeezy/Polar 为 5% + $0.50/订单、Gumroad 为 10% 固定费，且这些 Merchant of Record 平台可能延迟或冻结付款。
- 🧩 **Cloudflare 部署**：一键部署到 Cloudflare，Wrangler 自动创建 D1 数据库和 R2 文件桶；应用运行在 Workers、D1、R2 上，技术栈包含 Next.js 16 和 Drizzle ORM，无需自行管理服务器。
- 🌐 **支付与税务**：连接自有 Stripe、PayPal 或其他网关，支持 sandbox 与 live 模式，资金直接结算到商户账户，Paymug 不持有资金；可在 Settings → Tax 启用 Stripe Tax 自动计算 VAT/销售税，当地不支持 Stripe/PayPal 时可自行集成本地支付提供商。
- 📦 **商品与交付**：支持一次性数字下载、pay-what-you-want 定价、周/月/年订阅与免费试用，以及按产品追加团队席位；付款后自动交付 R2 文件、软件许可证密钥、私有 GitHub 仓库邀请和席位升级，并提供客户自助门户。
- 🛠️ **API 与 MCP**：内置 MCP 服务器，端点为 POST /api/mcp，AI 代理可在限定 API key 权限内管理产品、查看订单和查询客户；同时提供按资源读/写/删的 REST API（/api/v1/{products,orders,customers}）、签名 webhook 与可移植 JSON 备份。
- 🔄 **开源与 Pro**：开源核心包含商店前台、结账、Stripe/PayPal/自有网关、Stripe Tax、订阅、额外席位、许可证密钥、客户门户、REST API 和 MCP 服务器；Paymug Pro 增加邮件活动、弃购挽回自动化、联盟系统、页面/CMS、多店铺和私有 GitHub 仓库交付。
- ⚡ **运行成本**：Paymug 可运行在 Cloudflare Workers、D1 和 R2 的免费额度上，多数独立商店成本为 $0/月或 Workers Paid 的 $5/月；Pro 需购买许可证并在自己的 Cloudflare 部署中激活。

### [Thrift · 降低你的 Laravel Cloud 账单](https://thrift.laravelshift.com/?ref=tailwindweekly.com)

Shift 作者 Jason McCreary 推出 Thrift，一项针对 Laravel Cloud 账单的一次性付费优化服务。用户提交最新账单 PDF，以及只读 API token 或控制台截图；Thrift 会按环境梳理计算、数据库、缓存与队列资源，并对照十余种节省手段，给出「可立即执行」与「待评估」两类调整建议。官方称最高可省 43%，并承诺若报告找到的节省不足 20%，将由作者亲自复核。

- 🚀 **服务发布**：Thrift 由 Shift 作者 Jason McCreary 打造，面向 Laravel Cloud 用户，采用一次性付费、无订阅模式，官方宣称最高可节省 43% 账单；示例账单从每月 $558.40 降至 $317.40，每月省下 $241。
- 🧩 **三步流程**：用户提供最新 Laravel Cloud 账单 PDF，外加只读 API token 或最大生产环境的资源图、指标与请求截图；Thrift 解析账单并按环境归类计算、数据库、缓存和队列，再逐项比对节省方案。多环境或账单后有过变更时建议用 API token，单一生产环境可用截图。
- 🔍 **检查范围**：覆盖计算与副本规格、Flex 与 Pro 选型、数据库规格、托管队列配置、缓存优化、scale to zero、预览环境清理、备份保留策略、入站请求优化，以及能否降级 Laravel Cloud 套餐。
- 📊 **报告结构**：报告分为「立即节省」（有账单与监控指标佐证、当天可改）、「潜在节省」（需用户先复核，并列出要确认的内容）、「已考虑但排除」（附排除原因）和「更深层节省」（可直接复制给编码 Agent 的提示词）。
- 📦 **定价**：Starter Thrift $19、Growth Thrift $79、Business Thrift $199，均为一次性价格，需与账单上的 Laravel Cloud 套餐对应；Enterprise 因资源和定价多为定制，需单独联系。每份报告只覆盖一个 Laravel Cloud 组织，多组织或客户需分别下单。
- ✅ **20% 保证**：若报告发现的可节省比例低于 20%，作者将亲自复核账单寻找更多空间；官方称多数报告能在第一个月收回一次性成本，且改动一次后可长期在后续账单上持续生效。
- 🛡️ **隐私处理**：无需授权账号，仅凭截图即可完成；可选只读 API token，加密存储并在报告生成后删除。Thrift 不读取环境变量或凭证、不需要团队邀请，账单、截图和 token 在报告完成后即删除，仅保留报告本身。
- ⚡ **时效与限制**：多数报告在提交材料后数分钟内生成；「立即节省」只包含用量指标能证明安全的改动，并附后续需监控的事项，依赖 Thrift 无法观测信息的改动一律归入「潜在节省」。
- 💬 **用户反馈**：Laravel News 创始人 Eric Barnes、skoop CTO Kjell Kind 等用户报告节省 21%–47%，反馈提到账单近乎减半、报告按立即与潜在分类便于评估，以及应用变得更健壮。
