# [Things you can do with a browser in 2027](https://reactdigest.net/newsletters/2425-things-you-can-do-with-a-browser-in-2027)

### [React Digest：电子邮件简报](https://reactdigest.net/)

React Digest 是面向 React 开发者的每周精选邮件通讯，通过人工挑选文章并配简短摘要，帮助前端工程师节省筛选内容的时间并持续学习；页面显示其订阅者超过 20,983 名，并展示了读者对内容实用性和 React 相关文章的评价。

- 🗓️ **周刊定位**：React Digest 是面向 React 开发者的每周邮件通讯，主打人工精选文章和简短摘要，帮助读者节省寻找有价值内容的时间。
- 📈 **订阅规模**：页面称已有超过 20,983 名前端软件工程师订阅这份每周邮件。
- 📚 **内容形式**：每期提供手工挑选的文章并附短摘要，面向希望每周跟进 React 生态并学习新知识的开发者。
- 💬 **读者反馈**：读者评价提到文章质量实用、React 生态持续演进，并称从关于 React concurrent mode 的文章中收获较多。
- 🏢 **出版信息**：页面标注版权为 2013-2026 Bonobo Press，并提供 Newsletters、Privacy、Advertise 等入口。

### [GitHub - luruke/browser-2027:2027 年你能用浏览器做的事情 ☕️ · GitHub](https://github.com/luruke/browser-2027)

luruke 的 browser-2027 是 browser-2020 的续作，以非穷尽、面向非技术读者的方式盘点 2027 年前后浏览器已实现或即将落地的冷门能力，覆盖图形与 3D、动效与布局、端侧 AI、硬件设备、窗口捕获、应用身份与导航等方向；核心变化是 Web 平台正把 GPU/3D、端侧模型、设备与系统集成纳入标准能力，但跨浏览器支持仍高度碎片化，AI 与硬件接口尤为明显。

- 🚀 **续作定位**：browser-2027 是 browser-2020 的续作，按图形与 3D、动效与布局、浏览器内 AI、硬件与设备、窗口捕获与系统、应用身份与导航及即将落地分类，列举非穷尽、面向非技术读者的冷门浏览器能力。
- 🧩 **WebGPU 普及**：WebGL 继任者提供现代 GPU 渲染与通用计算，Chrome 113、Safari 26、Firefox 141 支持；Firefox 141 起支持 Windows、147 起支持 Apple Silicon Mac，尚未支持 Linux、Android 和 Intel Mac；Chrome Android 121 起、Linux 144 起部分支持。
- 🎨 **HTML 进画布**：HTML-in-Canvas 可把真实可交互 HTML 绘入 2D canvas、WebGL 或 WebGPU 纹理，文字仍可选、表单可用、屏幕阅读器可见，Chrome 157 支持，WebKit 已带 flag 实现，Firefox 无信号。
- 📦 **3D 与格式**：Safari 27 独有 `<model>` 元素，可像 `<img>` 一样嵌入交互式 3D 模型且无需 JavaScript/WebGL；JPEG XL 回归，Chrome 155、Safari 17、Firefox 158 支持，提供更小文件、HDR 和渐进加载。
- ⚡ **Wasm 3.0**：WebAssembly 3.0 支持 GC、超过 4 GB 内存和 JSPI 从同步代码调用异步 Web API；GC 与 JSPI 已入所有引擎，Memory64 在 Chrome 133、Firefox 134 和 Safari 27.3 beta。
- 🔄 **转场与滚动**：View Transitions 同页转场自 2025 年 10 月起所有引擎支持，跨页为 Chrome 126 与 Safari 18.2；滚动驱动动画三引擎可用，Firefox 159 支持；滚动触发动画仅 Chrome 146。
- 🧭 **CSS 布局增强**：Anchor positioning 在 Chrome 125、Safari 26、Firefox 147 可用；可定制 `<select>` 在 Chrome 135、Safari 27 支持、Firefox 需 flag；CSS carousels 仅 Chrome 135；interpolate-size: allow-keywords 修复动画到 height: auto，Chrome 支持、Safari Tech Preview、Firefox 未支持。
- 🧠 **端侧 AI**：Prompt API 让页面离线调用浏览器内置语言模型处理文本、图像和音频，Chrome 148 桌面为黄标且需约 22 GB 空闲磁盘，Mozilla 与 WebKit 正式反对；Translator、Summarizer、Language Detector 在 Chrome 138 桌面，端侧语音识别在 Chrome 139 桌面、Firefox 160 桌面。
- 💡 **AI 代理**：Chrome 的 Gemini 可按付费层级先在美国代用户点击完成任务，Safari 27 在 macOS 提供 MCP server 供编码代理打开和检查页面；WebMCP 让页面向浏览器 AI 代理暴露工具，Chrome 149 至 162 源试验，WebKit 反对、Mozilla 中立。
- 🛠️ **硬件接口**：Web Serial 不再限 Chrome 桌面，Firefox 151 桌面和 Chrome Android 148 支持；WebHID、WebUSB、Web Bluetooth、Web MIDI 主要由 Chrome 支持，Firefox 仅 MIDI，Safari 反对；Gamepad rumble 三引擎支持，Safari 16.4 起。
- 🛡️ **权限与系统**：Permission elements 让 `<geolocation>、<camera>、<microphone>` 变成浏览器绘制按钮，Chrome 144 至 153 交付；Keyboard Lock 可全屏捕获 Esc、Cmd-Tab 等系统键，Chrome 与 Safari 26.4 支持；Screen Wake Lock 三引擎可用，Compute Pressure 仅 Chrome 125 桌面且 152 加 CPU 性能层级。
- 💻 **窗口与捕获**：Document Picture-in-Picture 提供承载任意 HTML 的置顶浮窗，Chrome 116 桌面和 Firefox 151 桌面；Element Capture 可录制单个元素，Chrome 132，141 起 macOS 14.2+ 支持系统音频；Window Management、EyeDropper、Local Font Access 仍主要是 Chrome 桌面。
- 📱 **应用与身份**：iOS 26 起任意加入主屏幕的网站可作为独立应用打开且无需 manifest，Web Install API 在 Chrome 158 桌面；Declarative Web Push 无需 service worker，Safari 18.4 iOS、18.5 macOS；Digital Credentials 在 Chrome 141 与 Safari 26，Passkeys 三引擎可用。
- 🗓️ **Temporal 与导航**：Temporal 修复 JavaScript 日期与时区，Chrome 144、Firefox 139 支持，Safari 27.3 beta 测试；Speculation Rules 让 Chrome 后台完整渲染下一页实现秒开；Text fragments 三引擎支持可链接并高亮页面特定句子。
- 🧪 **Safari 27.3**：Safari 27.3 beta 自 2026 年 11 月 16 日起是一个大版本，包含 CSS if()、@function、corner-shape、Temporal、WebAssembly Memory64 和 WebGPU subgroups；Adaptive Dark Mode 也在该 beta，可自动压暗仅有浅色主题的站点且页面无法检测。
- ⚠️ **实验与未落地**：Web Haptics 在 Chrome 156 起 flag、无其他引擎承诺；HDR 2D canvas 计划 Chrome 160 于 2027 年 1 月；WebGPU bindless 仅 flag 且光追仍是 2026 年 10 月提案；WebNN 仅 Chrome/Edge flag，源试验 2026 年结束未交付；Safari 的 VP9-alpha 透明视频据称 2026 年 11 月入 WebKit 主分支但未随版发布；Overscroll Areas 在 Chrome 157 至 162 源试验；Web Coffee API 七年仍未交付且 WebKit 反对；Interop 2027 于 2026 年 12 月 17 日前选优先级。

### [Meticulous AI - 无需编写测试的自动化前端测试](https://www.meticulous.ai/?utm_source=react_digest&utm_medium=newsletter&utm_campaign=26q4&utm_term=primary+content)

Meticulous 提供面向高速编码与 Agent 工作流的自动化端到端测试平台：通过可选录制开发、预发和预览环境中的真实交互，由 AI 持续生成并演化覆盖代码分支与边界场景的可视化测试，在 Pull Request 中展示变更对现有流程和新功能行为的影响，并用确定性调度引擎和并行计算集群实现无 flake 的快速回归验证。

- 🧩 **交互录制与测试生成**：可在本地开发、staging 和 preview 环境加入 recorder script tag 记录用户及 Agent 会话，也可仅依赖 Agent 生成的会话；系统跟踪实际执行到的代码分支，持续生成覆盖每行代码、用户流和边界情况的可视化端到端测试。
- 🔄 **测试自动演化**：新功能或边界场景出现时自动新增测试，过时测试自动移除，开发者无需编写、修复或维护测试，可将其作为现有测试套件的补充或替代。
- 🎯 **PR 影响预览**：在每个 Pull Request 中发布评论，按边界场景拆分展示代码变更对现有工作流的影响和新功能行为；Agent 可查看类似视图，并在代码提交人工评审前继续迭代。
- ⚡ **确定性执行**：从 Chromium 层构建，采用确定性调度引擎，宣称可消除 flake 并提升执行速度，面向复杂应用。
- 📦 **框架接入**：提供 recorder script tag 和 `@alwaysmeticulous/recorder-loader`，示例覆盖 NextJS、React、Vue、Angular、Nuxt、SvelteKit，并展示在 `_document.js` 或应用启动流程中接入。
- 📈 **规模化并行**：测试在计算集群中高度并行化，可覆盖数千个页面并在 120 秒内返回结果。
- 🏢 **组织采用**：页面称已有超过 100 个组织使用，并引用 Dropbox、Notion 和 Engine 等团队的评价。

### [I built a React tool to trace where a 464 ms click spent its time](https://hackernoon.com/i-built-a-react-tool-to-trace-where-a-464-ms-click-spent-its-time)

Aditya Reddy 发布 `react-inp-blame`，将浏览器 Event Timing 与 Long Animation Frames 记录的 INP 交互时间和 React 提交/渲染对齐，用报告指出一次 464 ms 登录点击的 405 ms 处理时间更可能落在 `onClick` 还是 React 渲染，并区分浏览器样式布局开销；1.0.0 已发布，支持 Vite、Next.js、web-vitals 及实验性 OpenTelemetry 接入，但组件归因准确性仍是明确限制。

- 🚀 **正式发布**：项目于 2026-09-12 启动，0.1.0 五天后登上 npm，1.0.0 于 2026-10-10 发布；MIT 许可、无运行时依赖，提供可交互的 Framely 登录页 demo，用于演示慢点击归因。
- 🧩 **核心机制**：Event Timing 提供 interaction ID 与耗时，Long Animation Frames API 记录长帧中的脚本及强制样式/布局时间；React 侧监听 React DevTools 同一开发钩子，在 commit 后遍历 fiber 树统计渲染组件。工具保留最近 8 个输入，按事件时间戳把 commit 关联到交互；next paint 之后的渲染作为 follow-up 单列，仅有时间证据时不强行归因触发源。
- ⚠️ **兼容降级**：依赖非稳定的 React 内部接口；当 `react-dom` 不在 17–19 或 fiber 树结构不符合预期时，组件名部分会自动关闭，警告一次后继续输出不含组件名的报告。生产 React 构建没有渲染耗时，只能用组件数量，组件名应作为线索；强制样式/布局归因还依赖浏览器暴露 Long Animation Frames。
- 📊 **慢点击案例**：Framely 登录页一次点击 INP 为 464 ms，其中处理 405 ms；报告更倾向 `onClick` 处理器，因为 React 只重渲染 2 个组件。邮箱输入每次按键重渲染 1,004 个组件，其中 1,000 个是无关的 `PostTile`，最慢按键 232 ms、典型 160 ms；密码框最慢 168 ms，时间在其 `onChange`。屏幕更新 274 ms 后另有 256 个组件渲染，INP 不计入；0.26.0 起报告只说明 INP 不计入该渲染，不再断言它由点击触发。
- 🧪 **反模式实验**：8 个慢交互加 1 个对照：Slow render 2,552 ms（251 个组件）、Layout thrash 1,128 ms（881 ms 强制样式/布局，`PriceTicker` ×400）、Restyle storm 792 ms（30,000 个单元格，773 ms 浏览器更新）、Big list 264 ms（1,441 个组件）、Context storm 224 ms（801 个组件）、Lifted state 160 ms（602 个组件）、Handler hog 128 ms（处理器 120 ms）、Cascading effect 16 ms（401 个组件在 paint 后 100 ms 渲染）；对照 Fine 16 ms 无报告。
- 🎯 **非 React 瓶颈**：Layout thrash 的 1,090 ms 处理时间中，浏览器重算样式和布局占 881 ms，仅 209 ms 留给 React 渲染、提交、layout effects、库读取和点击处理器；Restyle storm 的 773 ms 更新屏幕中有 735 ms 是浏览器主线程工作，没有组件名可归因，修复方向是减少单元格或使用 CSS containment。
- 🛠️ **接入方式**：安装 `react-inp-blame` 后，Vite 用 `inpBlame` 插件，Next.js 14.2+ 用 `withInpBlame` 包装配置；Next.js 15.3–16.2 还需在 `instrumentation-client.ts` 增加导出。React Router framework mode、Remix、TanStack Start、Astro 各有单独设置。插件默认只在开发环境运行，生产构建默认不启用。
- ✅ **CI 验证**：CI 覆盖 `react-dom` 17.0.2–19.3.0 与 canary、Next.js 14.2.35–16.3.5 与 canary、Vite 6.4/7.3/8.3，并把打包 tarball 安装进 `create-vite`、`create-react-router`、TanStack Start CLI、`create astro` 生成的新应用，验证慢点击仍归因到正确组件。
- 🔗 **现有管道**：`web-vitals` attribution 的 `onINP` 可配合 `generateTarget` 使用，需 web-vitals 5.1+；完整报告走 `attributeINP` 路径发往 Sentry 或 GA4。实验性的 `react-inp-blame/otel` 将 `react_inp_blame.*` 属性加到已有 OpenTelemetry INP 事件，不导入 OTel 或厂商 SDK，属性名仍可能在小版本中变化。
- 📦 **开销与包体**：每次报告带 `overheadMs`；文章登录页 24 次报告每次 0.1–3.2 ms，首次按键异常为 12 ms，实验场景 0.5–5.6 ms。`react-inp-blame/auto` 压缩前 ESM 101.3 KB、gzip 35.8 KB；badge/panel 18.1/7.1 KB；web-vitals 附加 1.6/0.9 KB；otel 附加 3.5/1.6 KB。生产环境需通过 `sampleRate` 采样启用。
- ⚠️ **准确性限制**：作者明确 demo 标题“It can be wrong”。1.0 前目标是 62 个判定中至少 38 个正确、最多 6 个错误；0.25.0 在 hyperdx 和 kaneo 上为 8 对、35 错、19 误导，未达标。1.0 只承诺 API 和报告字段在 1.x 保持含义，不承诺准确性。下一轮测试 Actual、myfin、Kresus、Manage My Damn Life、Reactive Resume，测试用例先冻结，集成仍在构建。

### [深入解析 View Transitions：如何终于开始使用它们 | Ondrej Velisek](https://ondrejvelisek.github.io/view-transitions-in-depth/)

文章系统讲解 View Transitions API 在 MPA 与 SPA 中的启用方式、元素选择和动画定制，并补充列表唯一命名、进入退出动画、过渡类型作用域等真实项目中的坑位。其核心是基于前后状态截图和伪元素树完成过渡，性能较好，能帮助引导用户注意力并维持界面方位感。

- 🧩 **三步流程**：使用 View Transitions 分三步：启用、选择要动画的元素、定制动画。MPA 需在两个页面的 CSS 加入 `@view-transition { navigation: auto; }`；SPA 用 `document.startViewTransition` 包裹更新 DOM 的回调，React 的 setter 需用 `flushSync` 确保立即更新。
- 🔄 **默认交叉淡入**：启用后默认对整个页面做 crossfade，而不只作用于单个元素。要动画指定元素需设置 `view-transition-name`，该名称在变更前后都必须唯一。
- 🎨 **伪元素分层**：过渡时浏览器生成 `::view-transition-group`、`::view-transition-old`、`::view-transition-new` 等伪元素树，`group` 控制位置和尺寸，`old` 控制旧元素退出，`new` 控制新元素进入。动画基于前后状态截图，符合 FLIP，常可在合成线程执行，性能较好。
- ⚙️ **动画定制**：可通过 `::view-transition-group(name)` 设置 `animation-duration` 和 timing function 实现 spring 等效果；对 `::view-transition-old` 和 `::view-transition-new` 可用 keyframes、`animation-delay` 分别控制退出与进入。
- ⚠️ **列表命名限制**：`view-transition-name` 在变更前后必须唯一，否则会出现 `Unexpected duplicate view-transition-name`。列表场景用唯一 name 配对元素，用 `view-transition-class` 在 CSS 中按类定位 `::view-transition-group(.model)`，避免为每个项目单独写动画。
- 🧪 **进入与退出**：对 `old` 或 `new` 配合 `:only-child` 可只命中无配对的一侧。例如 `::view-transition-old(.fadeout):only-child` 快速淡出旧内容，`::view-transition-new(.fadein):only-child` 加 `animation-delay` 延后显示新内容。
- 🛡️ **过渡类型作用域**：用 `types` 区分 `tab-switch` 和 `model-detail` 等过渡，避免卡片等无关元素被意外动画。MPA 在 `@view-transition` 中设 `types`，或在 `pageswap`/`pagereveal` 事件中通过 `event.viewTransition.types` 按导航设置；SPA 在 `startViewTransition` 的 `types` 数组设置；CSS 用 `:active-view-transition-type(tab-switch)` 限定。
- 🛠️ **调试与 React**：DevTools 的 Animations 面板可慢放、暂停并检查正在动画的伪元素和时间线。React 19.3 提供稳定 `<ViewTransition>` 组件，是浏览器 API 的薄封装，实际项目优先使用，但理解底层 API 便于调试。
- 📦 **层级控制**：可对 `::view-transition-group` 使用 `z-index` 调整过渡元素的叠放顺序，避免页面浮动元素出现不期望的重叠。

### [React 表单：不止于 onSubmit](https://www.gmoniava.com/blog/react-forms-beyond-onsubmit)

React 19 的 form `action` prop 让表单提交可直接接收 `FormData` 并自动运行在 Transition 中，文章以订阅表单为例对比传统 `onSubmit`、`action` 与 `onSubmit` + `useTransition` 三种方式，并梳理自动重置、`useFormStatus`、`await` 后状态更新限制及 Server Function 渐进增强等差异。

- 🚀 **新提交方式**：React 19 支持给 `<form>` 的 `action` 传函数，React 接管提交以避免浏览器默认导航，函数直接收到 `FormData`，无需 `event.preventDefault()` 或自行从 `event.currentTarget` 构造 `FormData`。
- 🧩 **action 与 Transition**：传给 `action` 的函数在 Transition 内执行，因此可使用乐观更新、错误边界等 Transition 特性；文章用 `useFormStatus().pending` 读取提交状态，而不是依赖手写 loading flag。
- ✅ **自动重置**：`action` 函数不抛错完成时 React 会自动重置非受控字段，即使业务返回失败；示例中订阅失败也会清空 email，而 `onSubmit` 示例只在成功后调用 `form.reset()`。若要保留值，可在 state 中保存并作为 `defaultValue`；`onSubmit` + `useTransition` 也可用 `requestFormReset(form)` 在 Transition 完成后重置。
- 🧩 **useFormStatus 约束**：`useFormStatus` 读取父级 `<form>` 状态，需在表单内部子组件中调用，不能在返回该表单的 `NewsletterForm` 自身追踪；文章用 `SubmitButton` 读取 pending 禁用按钮并显示 Subscribing，用 `FormMessages` 在 pending 时隐藏旧消息，因为同步状态更新在 Transition 中可能被延后。
- ⚠️ **await 后更新**：在 Transition 内 `await` 之后的状态更新不会自动标记为 Transition，而是紧急更新；需再包一层 `startTransition`，否则可能短暂混合旧新 UI。文章在 `action` 示例中把 `setError`、`setSuccess` 等 `await` 后的更新包进额外 `startTransition`。
- 🛠️ **onSubmit + useTransition**：可用 `useTransition` 获得 `isPending` 和 `startTransition`，在 `onSubmit` 中自行启动 Transition；示例在调用 `startTransition` 前清空旧错误或成功消息，使其立即消失，并用 `isPending` 控制按钮 loading。
- 🌐 **渐进增强差异**：`onSubmit` 处理器始终在客户端运行，需 JavaScript 加载并 hydration 后才能执行；把 Server Function 传给 `action` 时，兼容框架可在 JavaScript 加载前支持表单提交，这是 `onSubmit` + `useTransition` 无法提供的。
- 📊 **三方案对比**：表格归纳：`action` 自动处理提交、接收 `FormData`、自动进入 Transition 并自动重置；`onSubmit` + `useTransition` 需手动 `preventDefault()`、构造 `FormData`、启动 Transition 和重置；普通 `onSubmit` 的乐观更新与异步错误到达 Error Boundary 需手动启动 Transition。
- 🧪 **订阅示例**：文章使用模拟 `subscribe(email)` API：等待 1 秒，`test@example.com` 返回 `success: false` 和错误提示“This email is already subscribed.”，其他邮箱返回成功，用于对比三种提交实现。
- 🎯 **受控字段**：三个方案也适用于受控输入；受控时用 `value`/`onChange` 管理 email，从 state 读取值，并用 `setEmail("")` 清空，而非 `form.reset()`；`action` 的自动重置只适用于非受控字段，pending 与 Transition 行为不变。
- 🔮 **useActionState**：还可用 `useActionState` 配合 `action` prop，将函数结果存为 state 并暴露 `isPending`，从而省去独立的 `useState` 或仅为读取 pending 而创建 `useFormStatus` 子组件；文章称后续文章会深入比较。

### [Next.js 16.5 | Next.js](https://nextjs.org/blog/next-16-5)

Next.js 16.5 正式发布，重点提升 Turbopack 生产构建速度与资源效率，支持 `'use cache: remote'` 缓存跨部署复用，并改进 Bundle 分析、磁盘缓存清理、请求性能洞察和按链接预取；同时引入 Go Route Handlers 与图像优化安全模式等实验能力。

- 🚀 **正式发布**：Next.js 16.5 已可用，可通过 `npx next@canary upgrade --agent=latest` 让编码代理升级，或运行 `npm install next@latest` 手动安装。
- ⚡ **Turbopack 构建提速**：在 Vercel dashboard 基准中，冷编译约快 4.2 倍（183s 降至 44s），热缓存约快 2.7 倍（12.0s 降至 4.4s）；完整生产构建冷缓存约快 2.0 倍，热缓存约快 1.3 倍。冷编译峰值内存减少 38%，磁盘缓存缩小 14%。
- 🧩 **跨部署缓存**：使用 `'use cache: remote'` 的函数在代码和依赖未变时可复用上一部署的缓存条目。Turbopack 会扫描函数本身、依赖代码和读取的环境值来生成缓存键；条目仍会过期和重新验证，传递依赖或环境值变化时停止复用。动态访问 `process.env[variable]` 或 `parseConfig(process.env)` 时会回退到部署专属键。
- 📊 **构建期 Bundle 报告**：新增 `next build --analyze`，可在正常生产构建的编译阶段生成 Bundle 报告，避免额外二次编译，并保证报告中的 JavaScript、CSS 和 source map 与生产部署一致。此前可用 `npx next analyze --output` 输出到 `.next/diagnostics/analyze`。
- 🛠️ **磁盘缓存自动清理**：Turbopack 的垃圾回收器在 16.5 中默认启用，使缓存主要随应用规模增长，而不是随改动次数增长，从而在长时间开发会话和重建时保持更新速度。
- 🔍 **Request Insights**：实验性 `experimental.requestInsights` 可在开发时显示慢 App Router 请求在编译、模块加载、数据获取和渲染上的耗时。`next dev` 会在内存中保留最近 500 个请求；示例中一次 metadata 获取占 3.65 秒请求中的 3.53 秒。可配合 `next-performance` 技能和 `next-bundle-optimizer` 排查慢请求。
- 🔗 **按链接预取**：`<Link prefetch="navigation">` 可让单个链接预取目标页面的全部可缓存内容，包括原本被 `await navigation()` 延迟的内容。例如“Next unread”进入视口后即预取完整 thread，用户点击时内容已就绪。
- 🔄 **CI 自动升级**：`npx next@canary upgrade --ci` 会配置 GitHub Actions 工作流，可选择只检查安全公告或每个稳定版本，并选择 Codex 或 Claude Code 及凭据。工作流每天检查新版本，命中策略后由代理升级应用并打开 PR 供审查。
- 🧪 **Go Route Handlers**：实验性原生 Route Handler 支持从 Go 开始。在 App Router 中可添加 `route.go`，与 TypeScript 路由并存，Turbopack 会将其编译为在该路由路径提供服务的原生可执行文件。需 Go 1.24 或更高版本，并启用 `experimental.goRoutes`；示例 `GET /api/hello` 返回 `Hello from Go!`，修改处理器后会自动重新编译。
- 🛡️ **图像优化安全模式**：实验性 `experimental.imgOptSafeMode` 使用内存安全图像解码器、进程隔离和 Linux `seccomp` 沙箱，降低处理不可信图像的安全风险。若部署平台如 Vercel 已提供图像优化服务，该选项在生产环境可能被忽略。

### [AI 在 Web 开发中常犯的 10 个错误 | 博客 | Chrome for Developers](https://developer.chrome.com/blog/top-10-things-ai-gets-wrong-in-web-dev)

Chrome for Developers 于 2026 年 11 月 11 日宣布 Modern Web Guidance 发布 1.0 稳定版，这套技能将经专家审核的 Web 平台最佳实践和浏览器兼容数据嵌入 AI 编码智能体；评测显示未引导智能体平均仅通过约 50% 检查，引导后约 90%，文章据此列出 AI 在无障碍、用户体验、性能和安全四类十个高频错误，并说明 1.0 已覆盖这些缺口。

- 🚀 **稳定发布**：`Modern Web Guidance` 发布 1.0，面向 AI 编码智能体提供经专家审核的 Web 开发最佳实践与浏览器兼容数据；安装命令为 `npx modern-web-guidance@latest install`，也可在智能体插件市场搜索。
- 📊 **评测方法**：每个指南定义期望，评测将同一提示分别交给装与不装指南的智能体并检查输出；未引导平均约 50% 通过，引导后约 90%，说明前沿模型仍不能稳定遵循最佳实践。
- ♿ **键盘焦点与 inert**：常见问题包括打开新视图不转移焦点、返回不恢复焦点；自定义模态框用 JS 焦点陷阱和 `aria-modal="true"` 而非 `<dialog>` 或 `inert`；工具栏或网格每个项都成为 Tab 停靠点；`:focus-visible` 轮廓与相邻背景对比度不足 3:1。
- ⚠️ **减少动态**：模型常忘 `prefers-reduced-motion`：根元素无条件 `scroll-behavior:smooth`；滚动驱动动画无检查；轮播只移除 `transition` 未移除 `transform` 导致尺寸跳动；用 `0.01ms` 全局重置抹掉必要状态过渡；跨文档视图过渡未在 `@view-transition` 层做门控。
- 📝 **表单与自动填充**：常见错误包括用 JS `blur` 重造 `:user-invalid` 导致未触碰必填项过早报错；`aria-invalid` 与可见错误不同步；用会消失的 `placeholder` 展示格式而非 `aria-describedby` 持久提示；提示放在输入框下方易被移动键盘或自动填充遮挡；`:autofill` 只用边框色而非不引发布局的非颜色提示。
- 💬 **触控手势**：不应只用 `pointermove` 或 `touchmove` 写滑动关闭或揭示；优先 CSS Scroll Snap 和原生滚动 API；标签滑动界面遗漏 `overscroll-behavior-x:none` 会误触浏览器前进或后退；滑动进度用主线程 JS 而非滚动驱动动画；滚动式滑动操作面板需支持键盘焦点。
- 🧩 **弹层与顶层过渡**：应用 `popover` 实现轻关闭，用 `<dialog>` 承载模态和滚动约束；用 `@starting-style` 与 `transition-behavior` 做纯 CSS 入场退场，而非切换类名配合 `requestAnimationFrame()`、`transitionend`、`setTimeout()`；不要用 `overflow:hidden` 锁滚动或 `popstate` 监听 Android 返回。
- 🎨 **深色模式**：缺少 `<meta name="color-scheme" content="light dark">` 会导致加载时白屏闪烁；自定义深色组件未设 `color-scheme` 使原生滚动条和表单控件仍为浅色；可用 `light-dark()` 定义主题自适应颜色；切换器需允许回到系统默认，并用 `storage` 事件同步其他标签页。
- ⚡ **运行时响应**：面向 INP 的常见缺口：用自定义 `setTimeout()` 队列而非 `scheduler.postTask()` 或 `scheduler.yield()`；复杂布局未用 `content-visibility:auto` 和 `contain-intrinsic-size`；SPA 非活动视图用 `display:none` 而非 `content-visibility:hidden` 配合 `inert`；离屏 `<canvas>` 未用 `contentvisibilityautostatechange`；滚动提示用 `scroll` 监听而非 CSS 滚动状态查询及 Intersection Observer 回退。
- 📈 **布局偏移**：除 `<img>` 外常遗漏 `<video>` 的 `width`、`height`、`aspect-ratio` 和 `object-fit`；Web 字体回退未配 `font-size-adjust` 致文字重排；首屏用静态 `vh` 而非 `dvh` 或 `svh`，移动浏览器工具栏伸缩时跳动；A/B 测试用 `opacity:0` 或长超时而非 `blocking="render"`；跨文档视图过渡未用 `rel="expect"` 与 `blocking="render"` 等首屏解析。
- 🛡️ **DOM XSS 与清洗**：模型通常不会主动加 CSP 或跨源隔离头；即使提示安全需求，未引导模型仍失败超过一半安全检查；应优先原生 `setHTML()`，不可用时懒加载 DOMPurify，而非手写 `DOMParser` 允许列表；避免 `(input) => input` 透传 Trusted Types；静态页应使用 SHA-256 哈希锁定内联脚本而非主机允许列表 `script-src 'self'`；nonce 型 `script-src` 应包含 `'strict-dynamic'` 和 `'report-sample'`。
- 🔑 **Passkey 与 WebAuthn**：常见问题：手写 `atob()` 与 `btoa()` Base64URL 而非 `parseCreationOptionsFromJSON()`、`parseRequestOptionsFromJSON()`、`credential.toJSON()`；服务器报告未知凭证 ID 时未调 `PublicKeyCredential.signalUnknownCredential()`；渲染管理 UI 前未查 `PublicKeyCredential.getClientCapabilities()`；升级认证未带 `AbortController` 或 `AbortSignal`；使用过时 `mediation:"immediate"` 而非 `uiMode:"immediate"`。

### [Programming Digest：电子邮件通讯](https://programmingdigest.net/?utm_source=web-archive&utm_campaign=react)

Programming Digest 是一个面向软件工程师的精选技术周刊，每周通过一封邮件提供人工挑选的文章及简短摘要，帮助读者节省筛选内容的时间并持续学习；页面显示其已有超过 19,857 名软件工程师订阅，并用读者反馈说明内容涉及 API 设计等主题。

- 🗓️ **周刊定位**：面向软件工程师，每周一封邮件，提供 handpicked articles with short summaries，即精选文章配简短摘要，目标是节省寻找优质内容的时间并保持每周学习。
- 📈 **订阅规模**：页面显示已有超过 19,857 名软件工程师订阅；原文未给出该数字的具体统计时间或增长趋势。
- 💬 **读者反馈**：读者评价提到对 API 设计等内容感兴趣，认为 Moving Faster 是值得关注的内容来源，并表示每期都能学到东西。
- 📚 **内容价值**：强调由人工精选文章并附短摘要，但未展示具体单篇文章、版本发布、代码示例或技术实现细节。
- 🔍 **页面性质**：提供的正文实际是 Programming Digest 的订阅介绍页，包含订阅入口、隐私与广告导航及读者评价，不包含具体技术周刊期号内容。

### [科技领导力：电子邮件通讯](https://leadershipintech.com/?utm_source=web-archive&utm_campaign=react)

Leadership in Tech 是面向 CTO、工程经理和资深工程师的技术领导力通讯，主打人工精选文章与短摘要，每周一和周四发送一封邮件，帮助读者节省筛选内容的时间并持续学习；目前已有超过 27,835 名工程领导者订阅，内容侧重领导力建设、架构讨论、会议与规划以及沟通、授权等管理技能。

- 🎯 **目标读者**：面向 CTO、工程经理和资深工程师，定位为帮助其提升领导力的精选通讯。
- 🗓️ **发布节奏**：每周一和周四各发送一封邮件，每期提供人工挑选的文章及简短摘要。
- 📚 **内容重点**：读者反馈集中提到领导力建设、架构讨论、会议与规划、沟通以及授权等主题。
- 📈 **订阅规模**：已有超过 27,835 名工程领导者订阅，并被技术领导者阅读。
- 💬 **读者评价**：读者认可领导力文章、架构与会议规划沟通内容，并特别提到授权技能的重要性。

### [C# Digest：电子邮件新闻简报](https://csharpdigest.net/?utm_source=web-archive&utm_campaign=react)

C# Digest 是面向 .NET 开发者的每周技术通讯，通过人工筛选文章并附上简短摘要，帮助读者节省寻找有价值内容的时间，并持续学习新知识；页面显示已有超过 21,762 名 C# 工程师订阅，读者反馈提到特性开关、LINQ、DiagnosticListener、Operation Result Pattern 等内容在实际工作中具有参考价值。

- 🗓️ **每周通讯**：每周发送一封邮件，面向 .NET 和 C# 开发者提供人工精选文章及简短摘要。
- 📈 **订阅规模**：页面称已有超过 21,762 名 C# 工程师通过每周邮件阅读该通讯。
- 🎯 **内容价值**：通过筛选值得阅读的内容并配摘要，减少查找时间，帮助读者每周学习新知识。
- 💬 **读者反馈**：读者提到曾将部分内容用于工作，并对标准特性开关、LINQ、DiagnosticListener 和 Operation Result Pattern 等主题印象深刻，有人因此迁移了 Azure Function。
- 🏢 **运营信息**：页面版权标注为 2013-2026 Bonobo Press，并提供 Newsletters、Privacy、Advertise 等入口。

### [让开发者随时了解最新动态 – Bonobo Press](https://bonobopress.com/)

Bonobo Press 自 2013 年起发布面向软件开发者的软件新闻通讯，覆盖超过 94,000 名软件开发者、IT 专业人员和技术从业者，并通过精选通讯和广告合作连接技术受众。

- 📚 **内容定位**：提供多份面向软件开发者、工程经理、技术负责人和 CTO 的通讯，强调简洁、精炼并帮助读者节省时间，可查看具体出版物并订阅。
- 📈 **受众规模**：自 2013 年起持续更新开发者资讯，覆盖超过 94,000 名软件开发者、IT 专业人员和技术从业者。
- 🎯 **广告合作**：面向细分技术受众提供广告服务，可借助媒体资料包接触软件工程师、团队负责人、工程经理、CTO 和 IT 决策者。
- 💬 **联系入口**：提供联系渠道，用于处理问题、建议以及广告合作咨询。

### [往期简报：第 1 页](https://reactdigest.net/newsletters)

这份 2026 年 7 月至 12 月的 React 周刊围绕三条主线展开：React 19.3 让 View Transitions 和 Fragment Refs 稳定，React Compiler 通过内联和更智能的记忆化，让 context 和渲染成本更低；Next.js 的内存泄漏与 SSR 缓存问题、INP 和浏览器主线程的 10ms 帧预算成为性能优化的重点；AI 编码代理在实际 Web 项目中也暴露出许多基础实践缺口，Google 的 modern-web-guidance 把通过率从 50% 提升到 90%。同时，框架选型出现明显变化：Astro 等 MPA 在 AI 写代码的场景下更省更快，TanStack 放弃 RSC，Shopify 转向原生 Swift 和 Kotlin。

- 🚀 **React 19.3 稳定版**：稳定 View Transitions 与 Fragment Refs：前者可用两行代码动画化页面切换，后者能在不增加包裹元素的情况下对 DOM 节点分组；不过动画化状态更新仍存在实际限制。
- 🧩 **React Compiler 的收益**：通过内联和更智能的记忆化带来实际提速，并自动复用未变化的 JSX，让 context 的使用成本更低。
- 📈 **Next.js 内存从 5GB 降到 1GB**：一个 react-query bug 会让完整的 SSR 请求在内存中滞留最长 5 分钟；调整一处配置后，单 pod 内存从 4.8GB 降到 1.2GB。
- 🐛 **Next.js 内存泄漏**：15.3–16.2 存在三个内存泄漏，分别表现为缓慢漂移、随流量增长和超时导致的阶梯式跳升，均已在 16.3 修复。
- ⚡ **INP 与主线程预算**：含 1,175 个选项的 React 下拉框 INP 高达 1,256ms，只渲染可见行后降至 96ms；浏览器主线程每帧只有约 10ms 预算，因此需要批量更新并把工作交给 Web Worker。
- 🛠️ **测试与类型检查提速**：三处 React 修复阻止 jsdom 在每次查询时扫描表单标签，使测试运行时间缩短 43%；TypeScript 可在编译期强制稳定的 prop 引用，在运行前发现失效的记忆化。
- 🧪 **AI 编码代理的短板**：AI 代理常漏掉键盘焦点、动效检查和安全 HTML 处理；Google 的 modern-web-guidance 将其通过率从 50% 提升到 90%，并把建议绑定到 Baseline 日期，以判断模式何时可安全上线。
- 📊 **抽象的成本**：过度抽象的代码使 AI 代理费用高出 30%，在部分任务上甚至高达 5 倍，抽象层级需要按实际收益权衡。
- 🌐 **框架与迁移动向**：基准显示，Astro 等 MPA 在 AI 写代码的场景下于速度和成本上优于 SPA；一个项目从 Next.js 迁到 Astro 后页面加载快 87%、每月省 1 万美元；TanStack 在精简依赖使普通 SSR 足够快后放弃 RSC；Shopify 用原生 Swift 和 Kotlin 取代 React Native。
- 🎨 **CSS 与图片格式**：Interop 2027 带来 squircle、滚动动画和新 CSS 函数，其中多数已在 Chrome 可用；AVIF 在多数 Web 图片场景胜过 JPEG XL，文件更小、编码更快、内存占用更少。
- 🔮 **实验性工具**：Vidact 把 React 直接编译为 DOM 操作，无需虚拟 DOM；Claude Design 的 sync 命令把真实组件编译成可用的镜像，避免 AI 设计工具虚构组件；GitHub 从 CSS-in-JS 切换到 CSS Modules，服务端渲染时间减少 55%。

### [隐私](https://reactdigest.net/privacy)

本文是 React Digest 的隐私政策，并非 React 技术发布或版本更新；它说明该邮件通讯仅以邮箱地址发送内容，并明确目的限定、保留期限、数据质量、安全保护、儿童隐私、访问与删除请求以及反垃圾邮件承诺，运营方标注为 Bonobo Press，版权年份为 2013-2026，核心意义在于界定订阅用户数据的处理边界。

- 🛡️ **收集范围**：仅收集邮箱地址，用于向用户发送邮件通讯。
- 🎯 **目的限定**：在收集前或收集时说明目的，仅用于指定或兼容目的，除非获得个人同意或法律要求。
- 🗓️ **保留与质量**：仅在实现目的所需期间保留个人信息；数据需与用途相关，并在必要范围内准确、完整、最新。
- ✅ **安全与透明**：采用合理安全措施防止丢失、盗用及未授权访问、披露、复制、使用或修改，并向客户提供相关政策与实践信息。
- ⚠️ **儿童隐私**：遵循美国 COPPA，不主动收集或存储 13 岁以下儿童信息，网站也不面向或设计为吸引该群体；如发现相关记录应立即联系。
- 🔑 **访问与删除**：用户可依据英国《1998 年数据保护法》在受法律限制的情况下请求获取所持信息，也可请求删除数据；两者均需发送邮件至 [email protected] 并提供定位所需信息。
- 💬 **反垃圾邮件**：邮箱仅用于发送通讯，不用于其他目的；用户可随时点击邮件中的退订链接取消订阅，运营方明确反对并不参与任何形式 SPAM。

### [媒体资料包 – Bonobo Press](https://bonobopress.com/media-kit/)

Bonobo Press 更新媒体资料包，集中列出旗下四份开发者新闻通讯的受众、打开率、点击率、赞助价格和广告投放流程；其核心卖点是高互动、严格列表清理和文本原生广告，面向希望触达工程管理者、后端与全栈、.NET 及 React 开发者的广告主。

- 🎯 **受众与定位**：面向软件开发者、工程经理、CTO 等软件交付人群，广告合作覆盖软件工具与产品、招聘、会议、网络研讨会、书籍和课程，目标是获取互动、线索和转化。
- ✅ **列表质量**：Bonobo Press 称其新闻通讯互动率超过行业基准两倍，采用严格的列表清理做法，优先保留高活跃读者而非追求列表规模。
- 🏢 **Leadership in Tech**：面向工程经理、技术负责人、CTO 等决策者，每周一和周四发布；订阅者 29,158，独立打开率 51.47%，自然点击率 11.38%，单期赞助 2,570 美元，二级位置 1,799 美元，预估广告点击 365-585，CPC 4.39-7.04 美元；40% 来自欧洲、35% 来自美国。
- 💻 **开发者通讯**：Programming Digest 订阅者 21,149，打开率 45.57%，CTR 14.83%，单期 1,135 美元，CPC 2.3-4.16 美元；C# Digest 订阅者 21,077，打开率 53.41%，CTR 21.63%，单期 1,345 美元，CPC 2.13-3.27 美元；React Digest 订阅者 22,463，打开率 49.86%，CTR 12.17%，单期 1,375 美元，二级位置 962 美元，CPC 3.44-7.64 美元。
- 📦 **广告格式**：新闻通讯为纯文本格式，广告嵌入正文；文案包括链接 URL、少于 100 字符的标题和少于 400 字符的单段描述，文案截止时间为发布日前 4 天。
- 🗓️ **预订与交付**：多数广告位需提前 1-2 个月预订，时间敏感活动应至少提前 6-8 周联系；流程为需求沟通、可用性与排期、付款锁定档期、素材交付、上线和效果报告。
- 🔗 **合作伙伴**：近期合作伙伴包括 Okta、FusionAuth、GitLab、Datadog、Snyk、MongoDB、Twilio、Pluralsight、O'Reilly、Retool、Webflow 等，许多合作伙伴会重复预订。
