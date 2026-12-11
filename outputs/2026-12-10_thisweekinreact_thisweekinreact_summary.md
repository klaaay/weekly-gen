# [This Week In React #309: Motion, shadcn, Laravel, Web Components, Hook Form, Torph, CSS Hooks, Preact, React Aria | RN 0.89, NitroUI, Yoga, SwiftPM, RNW, Screens, Skia, Orbit | TypeScript, TC39, Hono, ArkType, ESLint | This Week In React](https://thisweekinreact.com/newsletter/309)

### [Meticulous AI - 无需编写测试的自动化前端测试](https://www.meticulous.ai/?utm_source=this_week_in_react&utm_medium=newsletter&utm_campaign=26q4_1&utm_content=primary)

Meticulous 提供面向复杂代码库的自动化、穷尽式、确定性端到端视觉测试平台，通过录制真实开发交互并由 AI 持续生成测试，在 PR 阶段提前展示代码改动对用户工作流的影响。其目标是让开发者和 AI agent 高速交付代码时，无需编写或维护测试，也能获得完整回归验证，并通过 Chromium 级确定性调度消除 flaky。

- 🧩 **交互录制**：通过可选的 recorder script 标签记录开发者与 agent 在本地开发、staging 和 preview 环境中的会话以增强覆盖率，也可完全依赖 agent 生成的会话。
- 🧠 **AI 测试生成**：AI 引擎跟踪代码执行分支，持续演化视觉端到端测试套件，目标覆盖代码库每一行、每个用户流程和边界情况。
- 🔄 **自动演化**：新功能或边界情况出现时自动新增测试，过时测试自动移除，开发者无需编写、修复或维护测试；可与现有测试套件互补或完全替换。
- 💬 **PR 影响预览**：在每个 pull request 上自动评论，按边界情况拆分展示对现有工作流的影响和新功能行为；agent 可看到类似视图并在人工审查前迭代代码。
- ⚡ **确定性调度**：从 Chromium 层构建确定性调度引擎，旨在消除 flaky 并提升执行速度；测试跨计算集群高度并行，数千屏幕可在 120 秒内返回结果。
- 📦 **框架接入**：支持 NextJS、React、Vue、Angular、Nuxt、SvelteKit，通过 script tag 或 `@alwaysmeticulous/recorder-loader` 接入，需配置 `projectId`，并仅在非生产环境启用录制。
- 🏢 **规模化采用**：页面称已有 100+ 组织使用，Dropbox、Notion 等工程负责人在案例中强调其减少合并后调试、无需维护，并可作为软件研发流程中的回归防护。

### [最受信赖且功能丰富的所见即所得富文本编辑器 | TinyMCE](https://www.tiny.cloud/?utm_source=react_newsletter&utm_medium=email&utm_campaign=tiny_2026q4_react_newsletter_collab&utm_content=newsletter_feature)

TinyMCE 推出 TinyMCE AI，提供 Chat、Quick Actions 和 Review 模式的 AI 协作，并继续以可嵌入的 WYSIWYG 编辑器为核心，通过少量代码接入、免费计划与 21+ 高级功能试用服务 Web 应用开发。

- 🚀 **AI 功能上线**：TinyMCE AI 已发布，支持通过 Chat、Quick Actions 和 Review 模式进行 AI 协作；页面提供 AI Chat、AI Quick Actions、AI Reviews 与 MCP 入口。
- 🔑 **免费接入**：开发者注册 API key 后可接入 TinyMCE Cloud；Free Plan 包含每月 1,000 次编辑器加载和核心编辑功能，并提供 21+ 高级功能的 14 天免费试用。
- 🧩 **集成与 API**：TinyMCE 提供 12+ 集成和 400+ 灵活 API，支持 Angular、Blazor、React、Rails、Django、jQuery、Vue、Svelte、Bootstrap、Laravel、Node.js、Web Components 和 WordPress，可用少量代码嵌入。
- 📦 **高级功能**：页面列出 21+ Premium WYSIWYG 功能，重点包括 PowerPaste、Revision History、Comments、Document Converters 和 Media Optimizer。
- 🛠️ **PowerPaste**：PowerPaste 可从 Word、Excel 和 Google Docs 清理粘贴内容，支持剥离或保留高级格式，保持底层 HTML 不破坏，页面称准确率 99.9%，并帮助开发团队将支持工单减少 40%。
- 📊 **使用规模**：TinyMCE 页面给出 1.5M+ 开发者使用、每年 350M+ 下载、100M+ 产品使用、每日 35M+ CDN 命中、GitHub 23,000+ 提交和 194 名贡献者等数据。

### [React 喜欢 Web Components（大部分情况下）](https://marmelab.com/blog/2026/12/03/react-loves-web-components-mostly.html)

React 19 为自定义元素补上了完整支持，Custom Elements Everywhere 的评分因此升到 100%，但测试分数并不能回答「能否把设计系统以 Web Components 形式交付给 React 应用」。作者搭建了一个带日志的实验室：自定义元素记录每次生命周期回调的时间戳，配一个视频播放器探测稳定性，每个组件都有纯 React 对照组，并在 Chrome 与 Firefox 中做了九组压力实验。结论是 props、重渲染、表单、打包都站得住，真正会咬人的是自定义事件命名、元素注册顺序和服务端渲染。

- 🚀 **支持到位**：React 19 完整支持自定义元素，测试评分从长期垫底跳到 100%。作者用九个实验验证：把共享组件（如设计系统）做成 Web Components 供 React 19 应用使用是可行的，但自定义事件、加载顺序和 SSR 需要额外处理。
- 🧩 **Props 分配规则**：React 19 只有一条规则：元素上存在同名 property 就赋 property，否则写 attribute。对象也能沿 property 路径完整传入，不再出现 `[object Object]`。前提是元素必须在 React 渲染它之前完成定义。
- 🛠️ **两个残留陷阱**：`title`、`id`、`hidden`、`lang`、`dir`、`slot`、`inert`、`translate` 等 HTML 原生属性会按原生含义生效，例如 `title` prop 会变成浏览器 tooltip；非原始类型 prop 只按引用比较，内联对象字面量在父组件每次渲染时都会重跑 setter，需要 memo 或交给 React Compiler。
- 📦 **打包与类型**：用 Vite library mode 加声明文件发布，`package.json` 提供 `./react` 子路径导出，其中只有 JSX 类型、没有代码，包本身不依赖 React；同一份构建产物既能被普通 `<script type="module">` 页面加载，也能被 React 19 应用加载。TypeScript 会跳过带连字符 JSX 属性的多余属性检查，`video-titl` 这类拼写错误不会被拦截（5.9 与 7 均如此），拼写敏感处优先用 camelCase 属性。
- ⚡ **重渲染不重置状态**：父组件每秒重渲染 20 次、持续 15 秒，播放从未中断，页面保持 60fps，日志显示对元素零写入；输入标题和拖动音量滑块每次变化恰好一次写入。React 只写发生变化的 prop，所以元素内部的 `<video>` 不会被碰。
- 🎯 **表单控件可用**：声明 `static formAssociated = true` 并用 `ElementInternals.setFormValue()` 提交值，自定义元素即可参与 React 19 的 form action，值以元素 `name` 出现在 action 收到的 `FormData` 中；React 重置表单时，`formResetCallback` 与原生输入一起被调用。
- 🔄 **移动播放中的元素**：React 不会跨父节点移动 DOM，手动用 ref 执行 `appendChild`（或 `moveBefore()`）可让同一个元素和 `<video>` 继续播放，但会触发一次 disconnect/connect，必须在同步的一步内完成移动。三条规则：移回 React 渲染的原位、不要在 `disconnectedCallback` 里销毁、移入 React 不渲染子节点的容器。移动后 React 仍更新其 props；纯 React 组件一旦移出根容器，`onClick` 就不再触发。
- 🔗 **在 Web Component 内嵌 React**：内部是独立 React root，context 不跨越边界，只能通过 attribute 和事件传数据；shadow root 内派发的事件需要 `composed: true` 才能到达宿主，要继续向上还需 `bubbles: true`。不要在 `disconnectedCallback` 中同步调用 `root.unmount()`，应在 `queueMicrotask` 里检查 `isConnected` 后延迟卸载，并复用已存在的 root，否则快速重连会创建第二个 root。
- 📊 **性能以生产构建为准**：开发构建下 Web Components 看似更快（Firefox 挂载 1000 个 53ms，React 版 141ms），生产构建结论反转：纯 React 挂载更快（Firefox 37ms 对 45ms），全量更新接近；每 1000 张卡片 Chrome 多约 20ms、Firefox 多约 8ms。Web Components 只在多数 prop 不变时占优，因为 React 对未变化的 prop 不写任何东西。
- 🧠 **React Compiler 的收益**：编译器围绕 ref、命令式调用和自定义元素属性更新的 memo 都没有出问题，还顺带修好了内联对象陷阱（对象被缓存，内容不变就不触发 setter）。在无变化的重复渲染中，它把 React 的开销降低两到三倍，足以追平 Web Components，代价是挂载时多几毫秒。
- 💬 **自定义事件名必须完全一致**：React 19 去掉 `on` 后按原样（含大小写）监听事件名：`onPlayStateChange` 等的是 `PlayStateChange`，而元素派发的是 `play-state-change`，静默失败无警告；`onplay-state-change` 才能命中。按平台风格命名（`playstatechange`，类似 `timeupdate`）只在客户端渲染的元素上有效，SSR 时 hydration 不挂 `on*`。通用解法是用基于 callback ref 的 `useCustomEvent` hook 手动 `addEventListener`，它在 hydration 期间也会被调用。
- ⚠️ **Prop 只在值变化时写入**：React 与上一次渲染做 diff 而非与 DOM 比较：传入 `volume={0.5}`，用户把内部滑块拖到 0.9，父组件再渲染也不会写入任何东西，「受控」就此失效，行为更像 `defaultValue`。应把 props 当作初始值或一次性指令，通过元素派发的事件把真实状态传回 React。
- 🔍 **先定义元素再渲染**：元素尚未定义时 React 会创建普通 `HTMLElement`，找不到 property 就回退到 attribute，对象变成 `[object Object]`；之后 `define()` 升级元素，但已写入的 attribute 不会修正，而 React 只在值变化时才重写，永久不变的 prop 会一直是个无用字符串。应在应用入口先注册元素，并在 `connectedCallback` 读取已有 attribute 兜底（可恢复字符串和数字，恢复不了对象）。
- 🐛 **排序会断开元素**：keyed 列表重排时 React 移动 DOM 节点，自定义元素会收到 disconnectedCallback 加 connectedCallback（元素本身不重建，构造器不重跑）。因此在 `disconnectedCallback` 里停视频、关连接或清状态，会在一次简单排序中出错。用索引当 key 更糟：React 不移动元素，只就地改 label，内部状态与卡片彻底错位，删除中间项还会销毁最后一个元素。
- 🛡️ **服务端渲染是最大难点**：`class X extends HTMLElement` 在 Node 中导入即抛 `ReferenceError: HTMLElement is not defined`，只守护 `customElements.define()` 不够。`renderToString` 只把原始类型 prop 转成 attribute，对象被静默丢弃；hydration 不赋任何 property，也不为事件 prop 调用 `addEventListener`，稳定的处理器永远不会挂载（已有未确认的 React issue）。Declarative Shadow DOM 在 React 19.3 上能存活 hydration，19.2 会在下一次重渲染时被内联 `dangerouslySetInnerHTML` 对象的重写销毁，需传入稳定对象。
- ✅ **适用边界与清单**：适合跨框架共享的设计系统、稳定的自包含控件（播放器、编辑器、图表、地图）、需要移动到其他容器的组件，以及迁移期间两套技术栈的边界；服务端渲染页面、依赖 React context、事件 API 丰富的组件仍应用纯 React。清单：给稳定 key 且不在 `disconnectedCallback` 里拆东西、按平台方式命名事件并为 SSR 提供 ref 监听 hook、把 props 当单向消息、先注册元素、让元素模块不进 Node、memo 对象 prop、拼写敏感处用 camelCase、用生产构建做基准。

### [Next.js App Router 的视觉回归测试](https://argos-ci.com/blog/nextjs-visual-regression-testing)

文章基于 Next.js 16.4.0、React 19.3.0 和 Playwright 1.63.0 的实测，介绍如何为 Next.js App Router 建立稳定的视觉回归测试：针对生产构建启动服务，处理 next/image 懒加载、Suspense 流式内容、Server Component 数据 mock 和 loading.tsx 截图，并在 CI 中用 Docker 与 Argos 对比审查差异。

- 🚀 **生产构建**：Playwright 截图应针对 `next build` 后再 `next start` 的生产构建；`next dev` 会渲染开发工具指示器并按键打开路由编译，导致像素和时序差异，必须测 dev 时可设 `devIndicators: false`。
- ⚙️ **测试编排**：用 Playwright `webServer` 数组先启动返回固定 JSON 的 stub API，再执行 `npm run build && npm run start` 并通过 `env` 注入 `API_URL`；本地可复用服务器，CI 中构建并启动全新服务器。
- 🎨 **图片加载**：`next/image` 默认 `loading` 为 `lazy`，不阻塞 `page.goto()` 等待的 `load` 事件，截图可能捕获模糊占位图；测试中把 `document.images` 全部设为 `eager`，再等待每个 `img.complete` 后再截图。
- ⚡ **流式内容**：`page.goto()` 返回时流式 Suspense 内容可能尚未可见，需用 web-first assertion 等待目标文本出现再截图；`loading.tsx` 可标记 `aria-busy` 为 `true`，便于测试和 Argos 等待。
- 🧩 **服务端 Mock**：`page.route()` 只能拦截浏览器请求，拦截不到 Server Component 的服务端 `fetch`；可用 stub server 加环境变量，或启用实验性 `experimental.testProxy: true`，在 `next/experimental/testmode/playwright` 中用 `next.onFetch()` 拦截服务端请求。
- 🗓️ **时间控制**：`page.clock.setFixedTime()` 只固定浏览器时间，Server Component 仍读取真实时间；相对时间应在客户端组件格式化，或由 stub 数据提供固定日期。
- 🧪 **loading 截图**：启用 Cache Components 时，可用 `@next/playwright` 的 `instant()` 在回调内截取只含静态 shell 和预取 UI 的 `loading.tsx` 状态；需 `cacheComponents`、`partialPrefetching` 和 `experimental.exposeTestingApiInProductionBuild`，该包仍为实验性且不应部署到生产。
- 🔧 **内部请求**：没有 Cache Components 时，可暂扣点击产生的 `_rsc` 请求、跳过带 `next-router-prefetch` 的预取，以保持 `loading.tsx` 回退界面可见；该做法依赖 Next.js 内部实现，升级后需复测。
- 📦 **CI 镜像**：在固定 Playwright 版本的 Docker 镜像（如 `mcr.microsoft.com/playwright:v1.63.0-noble`）中运行 `npm ci` 和 `npx playwright test`，确保浏览器与字体渲染一致；提交基线时每次预期变更都要在该镜像中重新生成 PNG。
- 🎯 **Argos 审查**：用 `@argos-ci/playwright` reporter 上传截图，并用 `argosScreenshot()` 替代 `toHaveScreenshot()`；它会等待图片 eager/complete 和 `aria-busy` 消失，但不冻结时间或 mock 数据，CI 可用 OIDC 或 tokenless 认证。
- 🔍 **方案选型**：页面少、贡献者少且能在 CI 镜像重建基线时用 `toHaveScreenshot`；多人审查 UI 或不想提交 PNG 用 Argos；UI 主要在 Storybook 且需跨 Chrome、Firefox、Safari、Edge 时用 Chromatic；无论哪种比较器都要先处理 App Router 的稳定化问题。

### [React 表单不止于 onSubmit：使用与不使用 useActionState 时的 action 属性](https://www.gmoniava.com/blog/react-forms-beyond-onsubmit-useactionstate)

文章以 React 表单提交为场景，对比仅使用 `action` prop 和配合 `useActionState` 的两种方案：后者统一托管提交结果与 pending 状态、按顺序执行多次 dispatch，并可在使用 Server Function 时于无 JavaScript 环境显示服务端返回状态；前者需要借助子组件读取 `useFormStatus` 并自行管理结果状态，且在并发提交、渐进增强等场景存在更多手工处理。

- 🧩 **核心机制**：`useActionState(reducerAction, initialState)` 返回 `[state, dispatchAction, isPending]`；调用 `dispatchAction(payload)` 会在 Transition 中执行 `reducerAction(previousState, payload)`，首次 `previousState` 为 `initialState`，后续为上一次返回值，返回值成为新的 `state`，执行期间 `isPending` 为 `true`。`dispatchAction` 必须在 Transition 中调用，可通过 `startTransition` 或表单 `action` prop 自动启动 Transition。
- 🎨 **输入校验**：示例改用受控输入并在 `onChange` 中调用 `validateEmail`，避免提交后输入自动重置，同时提供打字时校验；表单使用 `noValidate` 关闭浏览器内置校验，并用 `aria-invalid`、`aria-describedby` 和 `role=alert/status` 呈现错误与成功信息。
- ✅ **独立管理**：仅用 `action` prop 时，提交函数接收 `FormData`，需自行维护 `error` 和 `success` 状态；pending 状态要在子组件中通过 `useFormStatus().pending` 读取，示例拆出 `SubmitButton` 与 `FormMessages` 组件。
- 🔄 **统一结果**：配合 `useActionState` 时，`NewsletterForm` 可直接从 hook 读取 `isPending` 和提交结果 `result`，无需为读取 pending 拆分组件，也无需单独的 `success`/`error` 状态；提交消息仍描述上一次提交，用户继续输入时不会自动消失。
- 🛠️ **隐藏消息**：仅用 `action` prop 可直接清空 `error` 和 `success`；`useActionState` 可通过单独的 `showResult` 标志隐藏旧消息，或让提交函数识别重置 payload，但重置返回状态会成为下一次调用的 `previousState`，应只清除结果消息以保留其他状态信息。
- ⚡ **await 后更新**：仅用 `action` prop 时，`await` 之后的状态更新不是 Transition 更新，需要额外包在 `startTransition` 中；使用 `useActionState` 时可直接返回结果作为新状态，无需包装，但若在提交函数内 `await` 后调用 setter，仍需要用 `startTransition` 包装。
- 📦 **顺序队列**：`useActionState` 会排队并顺序执行多次 `dispatchAction`，每次调用接收上一次返回的状态；直接给表单 `action` 传函数不具备该队列，多次提交可能并发执行。例如快速三次从 0 自增，前者依次得到 1、2、3，后者可能都读到 0 并写成 1；`setCount(previous => previous + 1)` 只能修复丢失增量，异步调用仍并发。
- 🌐 **渐进增强**：把 React Server Function 传给表单 `action` prop 时，表单可在 JavaScript 未加载或禁用时提交；配合 `useActionState` 并将返回的 dispatch 作为 `action`，不仅能无 JavaScript 提交，还能在无 JavaScript 时显示 Server Function 返回的状态，而仅用 `action` prop 不支持显示该返回状态。
- 🎯 **onSubmit 补充**：可在 `action={dispatchAction}` 之外添加 `onSubmit`，在 JavaScript 加载并 hydration 后运行；其中调用 `event.preventDefault()` 阻止 action 自动执行，先做客户端字段校验，再在 `startTransition` 中调用 `dispatchAction(formData)`，从而兼顾无 JavaScript 提交与有 JavaScript 时的更丰富校验体验。

### [React Fiber 如何工作 - Ben Gubler](https://www.bengubler.com/posts/2026-12-05-react-fiber-architecture)

React Fiber 通过把更新拆成 render 与 commit 两个阶段实现可中断渲染，并用 lanes 表示优先级、用 baseState 和 baseQueue 重放被跳过的更新，从而同时保证高优先级交互的即时响应和更新顺序的一致性；文章从 current/alternate 双树、Hook 链表、5ms 时间切片、31 条 lane 的位运算一直讲到高优先级中断后的重放机制与具体示例。

- 🧩 **双树与渲染阶段**：React 维护已提交的 `current` 树和通过 `alternate` 链接的 work-in-progress 树；render 阶段深度优先调用组件函数并协调返回值，fiber 同时表示组件、DOM 节点、文本和边界，干净子树复用已提交子节点，发生变化的 fiber 会带上 `ChildDeletion` 等 flags 供 commit 使用。
- 🔗 **Hook 与更新队列**：组件调用 `useState` 时，React 在该组件 fiber 的 Hook 链表中加入 Hook，保存 `memoizedState`、永不改变的 `queue.dispatch` setter、按 dispatch 顺序存放 `{ action, lane }` 的 `queue.pending`，以及 `baseState` 和 `baseQueue` 重放账本；Hook 取值纯按顺序，因此不能条件调用。
- ⚡ **提交阶段**：commit 阶段同步把 render 阶段标记的变化应用到 DOM，并将 `root.current` 指向完成的工作；上一代仍通过 `alternate` 链接以便下次 render 复用，同时利用 render 阶段设置的 flags 跳过无需处理的子树。
- 🗓️ **可中断调度**：Fiber 让 render 可暂停、恢复或在更高优先级工作到来时放弃，解决长任务阻塞浏览器绘制与输入、以及不同更新价值不同的问题；调度任务有 5ms 的 yield budget，React 在预算内处理 fiber 后保存位置让出，浏览器用 `MessageChannel`、Node 用 `setImmediate` 投递调度宏任务，同步 render 一旦开始则不进行时间切片。
- 🧭 **Lanes 优先级**：每个更新带有一个 lane 表示调度类别和优先级，共 31 条 lane，各对应一个特定位；`SyncLane` 高于 `OffscreenLane`。调用 `setState` 时 React 计算 lane 并推入 Hook 队列，fiber 用 32 位 `lanes` 属性按位 OR 记录，再沿树向上 OR 进祖先的 `childLanes`。
- 🔍 **选择与跳过**：每次 render 选择一组以最高优先级待处理工作为首的 lanes，transition 和 retry 的 lane 可成组处理，相关 lane 也可 entangled；如果 fiber 输入未变且 `lanes` 与本次渲染的 lanes 不相交，React 不重渲染它，若 `childLanes` 也干净则跳过整个子树，Hook 状态通过应用该 lane 集合中的队列更新来计算。
- 🔄 **中断与重放**：渲染中遇到更高优先级更新时，React 丢弃当前 WIP 树并转向高优先级状态；为避免跳过较早的低优先级更新造成顺序错乱，React 用 `baseState` 和 `baseQueue` 记录被跳过的更新，之后重放，且不改变更新最初 dispatch 的顺序。
- 🧪 **顺序保持示例**：示例中 `ExpensiveChart` 渲染较慢，用户点 add ten 后又在 transition 渲染期间点 double；React 取消昂贵的 transition render，跳过 +10 更新并把 `baseState` 固定为 1，将 +10 放入 `baseQueue`，先应用 `c => c * 2` 得到 2 并提交，使点击即时生效；稍后 transition 从 `baseState` 重放 +10 得 11，再执行克隆的 `c => c * 2` 得 22，最终结果保持原始 dispatch 顺序。

### [Sentry 应用指标：最佳实践与用例 | Sentry](https://sentry.io/resources/metrics-workshop/?utm_source=thisweekinreact&utm_medium=paid-community&utm_campaign=metrics-fy27q4-metricsworkshop&utm_content=newsletter-react-link-register)

Sentry 将于 2026 年 12 月 10 日举办 Application Metrics 研讨会，介绍如何将指标与 traces、logs、errors 联合埋点，以便用可筛选、可聚合的上下文追踪关键信号，更快从图表尖峰定位根因，并将指标转化为仪表盘和告警。

- 🗓️ **研讨会安排**：活动日期为 DEC 10, 2026，主题为 Sentry Application Metrics 的最佳实践与用例，标签为 Metrics 和 Workshop。
- 🧩 **指标选型与属性**：讲解 counters、gauges、distributions 的适用场景，并通过 attributes 按用户、地区、release 或 feature flag 过滤和分组，以回答“为什么”。
- 🔍 **联合排障**：将 metrics 与 traces、logs、errors 联合埋点，支持从指标尖峰跳转到其背后的具体 traces、errors 和 logs，加快根因定位。
- 📊 **仪表盘与告警**：把关键查询固定到 dashboard，并配置 monitors 捕捉阈值突破或异常，以便在用户之前发现问题。

### [Motion Performance Lab 的惊人发现 | Motion Magazine](https://motion.dev/magazine/surprising-findings-of-motion-performance-lab)

Motion 发布 Motion Performance Lab 的初步发现，并随 Motion 15 推出 adaptive acceleration：实验室用高、低功耗设备自动运行基准，发现硬件加速并非总是更快，`translate3d` 在 Chrome 中不再等同 `will-change`，基准本身也有显著方差；这些结论被用于按设备和工作负载调整分层策略，同时通过按需加载减小包体。

- 🧪 **性能实验室**：Motion 构建 Motion Performance Lab，用高、低功耗设备自动运行每个新分支的基准，监控性能变化和回归，并由其机器学习与统计学负责人校准基线、理解方差。
- ⚠️ **硬件加速反例**：在同时动画 `transform` 与需要每帧重绘的 `border-radius` 或 `box-shadow` 时，硬件加速层可能更慢：1000 至 4000 个元素下 CSS 约 70fps，而 `requestAnimationFrame` 加 `element.style` 的 JS 动画维持设备上限 120fps；低端设备为 CSS 21fps 对 JS 60fps。
- 🧩 **分层与重绘**：浏览器把元素切成 layer 上传 GPU；硬件动画的优点是帧率一致，而非上限更高。仅 `opacity`、`transform` 等可完全在 GPU 运行，其他属性需主线程重绘；加入每帧 25ms 主线程工作后，CSS 仍 68fps，主线程动画降至 32fps。
- ⚙️ **组合与分离**：低端设备上单独 `translate` 为 60fps、单独 `box-shadow` 为 47fps、JS 同时动画且不建层为 47fps；CSS 分离 `@keyframes` 为 12fps，合并为 6fps，说明分离动画可把部分工作交给 GPU，而 CSS `transform` 会自动建层。
- ⚠️ **translate3d 失效**：Motion 布局动画测试中 GPU 时间为 `translate` 9x、`translate3d` 8x、`will-change: transform` 1x；Chrome 会因亚像素平移在每帧重绘 `translate3d` 层。将 x/y 取整可回到 1x，但低端设备因亚像素比 2.8 仍会重绘：`will-change` 58fps、取整 `translate3d` 16fps、`translate3d` 15fps、`translate` 12fps。WebKit 中 `translate3d` 仍表现如 `will-change`。
- 📊 **基准方差**：文章使用中位数，但方差同样关键：低功耗手机冷机时慢 40%，需预热才稳定；主线程与 CSS 动画的 CPU/GPU 方差不同，五次运行最快最慢差在 750 个元素时主线程 0.5fps、CSS 9.4fps，2000 个元素时主线程 2.8fps、CSS 13.2fps。测量方式本身也会改变结果。
- 📝 **基准发布原则**：Motion 将发布基准套件并把方差纳入报告；团队承诺不挑数据，每个写出的基准都会公开，避免把存在真实取舍的测试变成营销。
- 🚀 **Motion 15 自适应加速**：Motion 15 今日发布，引入 adaptive acceleration：默认优先硬件加速和 GPU 渲染，但在能获得更高帧率时调整分层策略、更多依赖主线程。低端手机上 `transform` 与 `box-shadow` 同时动画达 60fps，对比 Motion 14 的 23fps 和 CSS 的 21fps。
- 🎯 **避免过拟合**：自适应加速的启发式规则仍会随实验变化；团队避免只为数千元素的压力测试过拟合，审计数百个 Framer 网站后发现同一时间动画元素超过 11 个的情况很少。
- 📦 **按需加载**：Motion 15 的布局动画和拖拽手势改为异步按需加载：若从不使用可让包体缩小约 30%，若使用则页面 hydration 更快。

### [推出 CSS Hooks v4 — nsaunders.dev](https://nsaunders.dev/posts/css-hooks-v4/)

CSS Hooks v4 发布，核心变化是引入可通过 CSS 继承传播的布尔上下文 flags，让元素无需 JavaScript 或 React Context 就能继承、转换并传递样式状态；同时带来内置样式组合、类型级属性冲突保护、可序列化条件样式、条件嵌套和 @scope hooks 等更新。

- 🧩 **Flags 机制**：用 `%` 前缀声明 flag hook，`createHooks` 返回 `enable` 和 `disable`；flag 默认关闭，启用后沿元素树通过 CSS 继承影响自身及后代，可像选择器和 at-rule hooks 一样被消费。
- 🔄 **继承与反转**：元素可根据继承的 flag 派生新值，例如 `invertDark` 在 `%dark` 未启用时 `enable`、启用时 `disable`，实现嵌套层级主题反转；条件化启停按继承值求值以避免循环逻辑，普通声明则按元素自身值求值。
- 🎨 **样式组合**：新增 `mergeStyles` 组合样式对象，后面的参数覆盖前面匹配的属性，并支持用 `mergeStyles` 分组样式和嵌套条件。
- 🛡️ **冲突保护**：编译期检查不可组合的样式属性，覆盖 shorthand/longhand 冲突如 `margin` 与 `marginTop`、物理/逻辑属性重叠如 `marginLeft` 与 `marginInlineStart`，以及 `wordWrap` 与 `overflowWrap` 等别名。
- 📦 **可序列化条件样式**：`on()` 返回普通可序列化样式对象，可跨 React Server Component 边界从服务端传给客户端组件的 `style` prop，再由客户端用 `mergeStyles` 合并。
- 🌐 **嵌套与 @scope**：`on()` 可嵌套，等价于用 `and` 组合条件；新增 `@scope` hooks，例如 `@scope ([data-theme="dark"]) to ([data-theme])` 在最近的 `data-theme` 元素为 `dark` 时匹配并应用条件样式。
- 🏢 **框架兼容**：Preact 要求 v10.27.2 或更高并新增 v11 支持；Solid 更新到 v2 并使用 `@solidjs/web`；Qwik 更新到 v2 并使用 `@qwik.dev/core`。v4 还更新了文档和 recipes，并提供 v3 迁移指南。

### [shadcn@4.24.0 发布 · shadcn-ui/ui · GitHub](https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.24.0)

shadcn-ui 发布 shadcn@4.24.0，核心变化是将 UI SDK 作为 `init`、`add` 和 presets 的基础选项，并同步更新 `@shadcn/registry` 至 0.3.0，影响使用 shadcn CLI 与 registry 工作流的开发者。

- 🚀 **版本发布**：发布 shadcn@4.24.0，属于 minor release，包含自上一版本以来的 46 个提交，面向使用 shadcn CLI、组件添加和预设配置的用户。
- 🧩 **UI SDK 基座**：新增 `ui-sdk` 作为 `init`、`add` 和 presets 的基础选项，改变初始化项目、添加组件以及使用预设时的可选基础配置。
- 📦 **依赖同步**：同步更新依赖 `@shadcn/registry@0.3.0`，与本次 UI SDK 相关变更配套。

### [推出 Laravel Go | Laravel Blog](https://laravel.com/blog/introducing-laravel-for-go)

Taylor Otwell 于 2026 年 12 月 2 日发布 Laravel Go 首个 beta，这是一个基于 Go 标准库 net/http 与 goroutine 的全栈 Web 框架，把 Laravel 的路由、验证、模型、队列、工作流、邮件、广播、Inertia 和测试等能力以符合 Go 习惯的方式带入 Go，并内置 agent skills、自动 OpenTelemetry 跟踪和 Reverb WebSocket 服务，目标是在 AI 时代为高要求应用提供高性能、约定优先且便于代理与人类协作的开发体验。

- 🚀 **首个 Beta**：Laravel Go 发布首个 beta，定位为 Go 的全栈 Web 框架，内置路由、中间件、会话、认证、数据库模型、队列、邮件、工作流和测试助手；每个新应用还带有内置 agent skills，指导编码代理编写和测试符合 Go 习惯的 Laravel Go 代码。
- 🧩 **标准库与 Go 习惯**：框架直接构建在 Go 标准库 `net/http` 和 goroutine 上，不依赖第三方 Web 框架；每个请求在独立 goroutine 中运行，应用本身是 `http.Handler`，`*web.Request` 内嵌 `*http.Request`，应用状态与数据库事务通过 `context.Context` 显式传递，共享依赖在 `services/services.go` 启动时装配。
- ⚡ **性能与取舍**：Laravel Go 相比 Laravel PHP 有数量级的性能提升；相比 Laravel Rust，它牺牲少量魔法语法、宏和极限峰值速度，换取接近的真实吞吐、更快的编译时间、更少磁盘占用和更简单的 Go 语法，适合需要快速反馈又不放弃编译语言性能的团队。
- 🌐 **路由与绑定**：请求在 `routes/web.go` 和 `routes/api.go` 中注册的路由匹配，支持路由组、中间件、命名路由 URL 生成 `web.RedirectRoute` 和路由模型绑定 `model.FromRoute[models.Post]`，模型绑定时自动加载记录或返回 404。
- 🛡️ **类型化验证**：表单和 JSON 负载用带 `json` 标签和 `Rules` 方法的普通 Go struct 描述；`r.Validate[StorePost]()` 绑定请求并自动检查字段 Go 类型和验证规则，失败时 `web.Fail(err)` 让浏览器回跳或向 API 返回 422；字段通过结构体指针引用，拼写错误会在编译期暴露，`validation.Sometimes[T]` 可区分 PATCH 或 Inertia 更新中省略字段与显式 null。
- 🧩 **模型与预加载**：模型是普通 Go struct，字段映射数据库列，关系通过 `model` 结构体标签声明；查询使用泛型构建器返回 `[]models.Post` 等类型化切片，支持过滤、排序和预加载，列名与关系名会按模型字段校验，拼错时测试中 panic 并列出合法名称；读取关系字段不会隐式查询，需用 `With` 提前加载以避免 N+1。
- 📦 **迁移与 Schema**：迁移是 `database/migrations/` 中的 Go 函数，会连同内嵌视图和种子一起编译进应用二进制，部署服务器无需源码树即可运行 `migrate`；流式 schema builder 自动为 PostgreSQL、MySQL、MariaDB 或 SQLite 生成 SQL，迁移在 PostgreSQL 和 SQLite 上以事务运行，传入的 `ctx` 会自动加入事务。
- ⚡ **并发任务**：`task` 包可并发执行多个独立数据获取，并自动传播应用上下文、认证用户和跟踪 span；传给 `task.Run` 的任一函数失败会立即取消其余函数上下文，任务内 panic 会被恢复为错误而不是让进程崩溃；还提供 `task.Go`、响应后的 `r.Background`，以及在 `bootstrap/app.go` 注册的周期性 tick 和关闭时最终执行。
- 📦 **队列任务**：队列任务定义为带 `Handle(ctx context.Context) error` 方法的 Go struct，模型字段可标记为仅存 ID 的队列模型，执行前重新加载最新记录；可从 handler、命令或监听器分发，数据库、Redis、Amazon SQS 和 Laravel Cloud 托管队列共用统一 API，并支持重试、任务中间件、链和批处理。
- 🔄 **持久工作流**：跨天或跨周流程可写成单个 Go 方法，运行在现有队列 worker 上，无需额外编排服务；Laravel 确保每步只执行一次并保存结果，在睡眠、等待外部 webhook 或审批链接时挂起运行，等待两周也不占用 worker 资源，并可在部署和 worker 重启后干净恢复。
- 💬 **邮件与广播**：事务邮件使用类型化 mailable struct，`Build` 方法返回 `mail.Message`，自动渲染 HTML 视图并生成纯文本版本，可一次调用排队或发送，开发时用 `mail.Render` 预览，内置 Resend、Amazon SES、故障转移、附件和本地 log mailer；事件添加 `BroadcastOn` 后可通过 `event.Dispatch` 广播 JSON 字段到私有频道，`json` 短横线字段和未导出字段不会发出，私有与 presence 频道在 `routes/channels.go` 授权，前端用 Laravel Echo 的 `useEcho` 订阅，框架还自带 Go 编写的 Reverb WebSocket 服务器，可用 `laravel reverb:start` 本地开发并切换到 Laravel Cloud 托管 Reverb。
- 🎨 **Inertia 与视图**：完整支持 Inertia 构建 React、Vue 和 Svelte 前端，无需单独维护 JSON API，包含 deferred props、live props、预取、轮询、flash 数据、历史加密和服务端渲染；live props 可与事件广播联动自动刷新页面，deferred props 接收 `func(context.Context) (T, error)`，可直接传入查询的 `Get` 方法；也支持服务端 HTML 视图和模板，布局、组件及 Vite 资源会编译进二进制。
- 🔍 **可观测性与服务**：自动 OpenTelemetry 跟踪覆盖入站请求、数据库查询、缓存读取、出站 HTTP 调用、队列任务和控制台命令，配置 OTLP 端点后可将 trace 发往 Sentry、Grafana 或 Jaeger；共享客户端在 `services/services.go` 启动时构造，并可通过 `services.From(ctx)` 从请求或上下文中读取，便于测试替换。
- 🔑 **其他内置能力**：框架内置 Google、GitHub 和 Microsoft 的 OAuth 社交登录、用于渐进发布的持久功能开关，以及为普通视图和 Inertia 页面生成的服务端 `head` 元数据标签。
- 🧪 **隔离测试**：使用标准 `go test` 和 `tests.New(t)` 启动隔离的内存应用、缓存与可控时钟，无需启动服务器即可测试完整 HTTP 栈、fake 和依赖时间的逻辑。
- 🛠️ **上手与部署**：安装新的 Laravel CLI 后即可创建 Laravel Go 应用；已有旧版 `laravel` CLI 或 Laravel Herd 的用户需按安装指南配置 `PATH`。部署时可将编译后的二进制运行在自有服务器，或推送到 Laravel Cloud 使用托管 PostgreSQL/MySQL、Valkey 缓存、缩容到零的计算、托管队列、WebSocket 和对象存储。

### [v1.23.0 | React Aria](https://react-aria.adobe.com/releases/v1-23-0)

React Aria 发布 v1.23.0，重点面向多步骤流程新增 ProgressList 与 Wizard 组件，同时让 Slider 支持通过插槽 NumberField 编辑数值，并为 GridList、Table、Tree 增加仅拖动把手的指针拖放能力；该版本还补充集合项焦点事件、TreeItem 描述插槽，并集中修复组件与 hooks 的多项可访问性、焦点、表单重置和本地化问题。

- 🚀 **正式发布**：发布 react-aria-components@1.23.0、react-aria@3.54.0、react-stately@3.52.0 等包，并将 @types/react 声明为可选 peer dependency，以改善 pnpm workspace 中的 TypeScript 解析。
- 🧩 **多步流程组件**：新增非交互式 ProgressList，用于展示流程中的已完成、当前和未完成步骤；新增交互式 Wizard，允许用户在已经到达的步骤之间导航，并内置 Back、Next 等流程操作。
- 🎨 **可编辑 Slider**：Slider 现在可通过插槽 NumberField 提供可编辑数值，用于更精确的输入；同时修复受控滑块在同一步长内拖动时重复触发 onChange 的问题。
- 🔗 **仅手柄拖动**：GridList、Table 和 Tree 在拖放中支持 pointerDragSource: 'handle'，将指针拖动限制在拖动手柄上，使条目其余区域仍可用于其他交互。
- 🎯 **集合焦点事件**：GridListItem、Table 的 Row 和 TreeItem 新增 onFocus、onBlur、onFocusChange；TreeItem 还支持 slot="description" 的 Text 描述内容，并改进空集合加载条目时的焦点跟踪。
- 🛠️ **修复与改进**：修复 useSelectableCollection 的 Home、End、PageUp、PageDown 与范围选择快捷键，改进 ComboBox 的 VoiceOver 公告和跨 shadow root 键盘导航，修复 usePress 在 Space/Enter 下的重复点击及 macOS Enter 默认行为，并处理 NumberField 的 Intl.NumberFormat 选项与 Sindhi、阿拉伯数字 locale 分隔符等问题。
- 🔄 **焦点恢复与表单行为**：Modal、Popover、Sheet 新增 restoreFocus 属性以自定义或禁用焦点恢复；CheckboxGroup 和大型 Select 列表在表单重置时恢复默认选择，Checkbox、ColorField 继承父级 validationBehavior，并防止嵌套 Form 继承父级属性。

### [发布版本 7.93.0 · react-hook-form/react-hook-form · GitHub](https://github.com/react-hook-form/react-hook-form/releases/tag/v7.93.0)

react-hook-form 发布 v7.93.0，核心变化是新增内置轻量 DevTools，通过 `react-hook-form/devtools` 独立入口按需引入，未使用时不会进入核心 bundle；同时集中修复了注册、原生校验、异步校验、reset、useFieldArray、useController、setValue 等表单状态问题，并包含性能优化、测试扩展和依赖更新。

- 🚀 **内置 DevTools**：v7.93.0 新增无需额外安装包的内置 DevTools，用于检查和调试表单；从 `react-hook-form/devtools` 单独入口导入 `<DevTool control={control} />`，未使用时保持核心包不包含该功能。
- 🐛 **注册与校验修复**：修复 `register` 首次注册未记录 disabled 状态、`handleSubmit` 和 `isValid` 在嵌套字段原生校验时未在首个无效字段停止、禁用组输入的原生校验报告，以及 `Controller` 对空 file input 的 required 校验错误通过等问题。
- 🔄 **reset 与异步校验状态**：修复 pending 异步校验覆盖 reset 状态、`reset` 在控件名为 `reset` 时失败、`reset` 和 `resetField` 保留原生校验消息、`resetField` 未丢弃 pending 异步校验结果，以及 `keepValues`、`keepDefaultValues`、`shouldUnregister` 组合下的状态保持问题。
- 🧩 **字段数组与控制器**：修复 `useFieldArray` 在 `onTouched` 模式为未触碰行显示 resolver 错误、移除行后丢失剩余行注册、提供校验规则时丢失每行 dirty 状态，以及 `useController` 在 `shouldUnregister` 字段重新挂载时 dirty 状态不一致。
- 🛠️ **值操作修复**：修复 `setValue` 设置父值时未保留已注册对象字段、nullish 值未清除多选 select 选项，`getValues` 在 `dirtyFields` 或 `touchedFields` 为 false 时过滤值，以及 `clearErrors` 保留原生校验消息等问题。
- ⚡ **性能与重构**：优化 `cloneObject` 改为遍历对象自身键；移除冗余 promise 校验保护，并统一内部工具中的 `FileList` 检查。
- 🧪 **测试与依赖**：扩展异步校验、原生校验、字段数组、dirty 状态和 reset 行为的回归覆盖，为 DevTools 增加单元和端到端测试，并修复 Jest coverage 配置；`terser` 从 5.48.0 升至 5.51.4，`cross-spawn` 从 7.0.6 升至 7.1.2。

### [发布 v1.4.0 · nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect · GitHub](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect/releases/tag/v1.4.0)

eslint-plugin-react-you-might-not-need-an-effect 发布 v1.4.0，扩展规则对 useReducer 状态和 React 19 use(Context) 上下文读取的识别，并修正规则消息及 no-event-handler 的重复报告、短路条件报告问题，帮助更准确地发现不必要的 Effect。

- 🚀 **正式发布**：eslint-plugin-react-you-might-not-need-an-effect 发布 v1.4.0，包含新识别能力和规则报告修复。
- 🧩 **识别 useReducer 状态**：规则现在能识别 `useReducer` 产生的 state，扩展对状态来源的覆盖。
- 🧩 **支持 React 19 use(Context)**：规则将 React 19 的 `use(Context)` 识别为上下文读取，扩展对上下文读取方式的识别。
- 🐛 **规则消息更精确**：在规则消息中更精确地命名发生变化的值，便于定位问题。
- 🐛 **条件源去重**：`no-event-handler` 对每个条件源只报告一次，避免同一条件被重复提示。
- 🐛 **报告短路守卫**：`no-event-handler` 现在会报告短路守卫（short-circuit guards），扩大该规则的检测覆盖。

### [Torph • 无依赖文本变形](https://torph.dev/)

TextMorph 是面向 Web 界面的文本连续性库，当前版本为 v0.2.0，以 npm 包 `torph` 分发。它提供文档、插件和示例，并支持在 React、TypeScript、Vue、Svelte 中使用；核心用法是导入 `TextMorph` 组件并传入文本内容，用于让界面中的文本切换保持连续过渡。

- 🚀 **版本与分发**：TextMorph 当前标注为 v0.2.0，通过 npm 包 `torph` 提供，页面包含 Docs、Plugins、Examples、GitHub、Showcase 和 Testbench 入口。
- 🧩 **核心组件**：使用 `TextMorph` 组件包裹文本内容，例如 `import { TextMorph } from 'torph/react'`，再以 `<TextMorph>{'Hello world'}</TextMorph>` 渲染，目标是实现 Web 界面文本的连续性。
- 💻 **多框架支持**：Usage 示例覆盖 React、TypeScript、Vue、Svelte，其中 React 入口为 `torph/react`。
- 📦 **安装方式**：提供 npm、pnpm、yarn、bun 安装选项，npm 安装命令为 `npm i torph`。
- 🎨 **示例场景**：页面展示 Processing Transaction 与 Running late, be there soon. 等文本示例，用于演示界面文案的连续性切换。

### [Preact 11.3.0 版本发布 · preactjs/preact · GitHub](https://github.com/preactjs/preact/releases/tag/11.3.0)

Preact 11.3.0 正式发布，重点是在 preact/debug 中新增对深度嵌套非法 HTML 结构的告警，并依据 HTML 解析器处理 SVG/MathML 命名空间；同时修复样式更新、useId 与 Suspense 场景、挂起组件卸载、vnode 循环引用、cleanup 顺序和 DOM 游标等问题，补全 compat/hooks 类型，并在 core、hooks、compat 上降低包体积与工作量。

- 🚀 **正式发布**：Preact 11.3.0 发布，包含 preact/debug 新告警、多项运行时修复、类型补全以及 core、hooks、compat 的体积和工作量优化，面向升级到该版本的用户。
- 🧩 **非法 HTML 告警**：preact/debug 会对深度嵌套的非法 HTML 结构发出警告，并遵循 HTML 解析器对 SVG 和 MathML 内容的命名空间处理（#5358、#5426）。
- 🐛 **样式更新修复**：修复样式值在 0 与空字符串之间变化时未正确应用的问题（#5365）。
- 🧠 **useId 与 Suspense**：同一容器上重复调用 render() 时保留 useId 计数器（#5370）；每个 Suspense 边界拥有独立 useId 计数器，避免乱序解析导致 id 不匹配（#5402、#5423）；Suspense 边界解析前已卸载的挂起组件会被跳过（#5375）。
- 🛠️ **生命周期与 DOM 游标**：防止旧 vnode 通过循环引用泄漏（#5406）；已卸载组件的 cleanup 在排队重渲染前执行（#5416）；重排子节点卸载其指向的节点时保持 DOM 游标有效（#5422、#5424）。
- 📝 **类型补全**：在 compat 中声明 isElement 并将 isValidElement 收窄为元素；为 ToggleEvent 增加 source；新增 toggle、dialog、command 事件处理器的 capture 变体（#5363、#5425、#5368、#5387）。
- 🔧 **hooks 与事件类型**：补充缺失的 DOM 事件处理器和属性，修复 compat 与 hooks 类型，包括 use()、useDeferredValue()、useImperativeHandle()、findDOMNode()、Children.map/forEach 和导出事件类型；`<input type>` 接受多种输入类型的 signal；补充库使用的 React 类型；onFormData 使用 FormDataEvent（#5391、#5417、#5418、#5419）。
- ⚡ **性能优化**：在 core、hooks 和 compat 中降低包体积与运行工作量（#5376、#5377、#5378、#5379、#5380、#5381、#5382、#5383、#5412、#5413、#5414）。

### [发布 v2.0.0 · jchiatt/react-chaos · GitHub](https://github.com/jchiatt/react-chaos/releases/tag/v2.0.0)

react-chaos 发布 v2.0.0，将 2019 年的概念验证重建为面向 React 18 和 19 的可控故障注入库。新版本引入基于 seed 与 id 的确定性、可回放失败，默认关闭，并重做 API、包格式和类型导出；同时以破坏性变更替换旧版接口，旧 0.1 包曾因无法安装而影响有限。

- 🚀 **正式发布**：react-chaos v2.0.0 已发布，可通过 `npm install react-chaos` 安装，支持 React 18 和 19，并提供基于 Vite 与 React 19 的新 demo。
- 🎯 **确定性故障**：`shouldFail({ seed, id, probability })` 会对 seed 和 id 做哈希，使相同 seed 每次都让相同组件失败；通过 `?chaos=<seed>` 分享链接后，其他人可看到一致失败，并可用 `readChaosSeedFromLocation()` 读取 seed。
- 🧩 **React API**：提供 `withChaos`、`<Chaos>`、`useChaos` 和 `ChaosProvider`。单个 provider 可为整棵组件树开启 chaos，并设置 seed 与 probability。
- 🛡️ **默认关闭**：在开发和生产环境中默认均不启用，只有 `ChaosProvider` 或相关选项设置 `enabled` 后才生效；关闭状态保持静默，不触碰全局对象。
- 🐛 **错误上下文**：`ChaosError` 携带 `seed`、`id` 和 `probability`，便于错误边界展示或精确回放失败信息。
- 📦 **打包与适配**：同时提供带类型的 CommonJS 和 ESM，并通过 `exports` map 暴露；两种格式共享同一实现，ESM 应用中的 provider 可触达 CJS 库中的组件。另设置 `'use client'` 以适配 Next.js App Router，并标记 `sideEffects: false`。
- ⚠️ **破坏性变更**：2.0 替换 2019 年 API（0.1.0 和 1.0.2–1.0.6）。改为仅命名导出，例如 `import { withChaos } from 'react-chaos'`；`withChaos(C, level, message, runInProduction)` 变为 `withChaos(C, { level, message, enabled })`；`level` 现在严格等于 `level / 10`，level 10 即 100%，默认 probability 为 0.5；peer dependency 为 React `^18 || ^19`，不再支持 React 16 和 17。
- 🔮 **后续路线**：路线图包括 Playwright 回放、Storybook 灾难画廊、hydration 与 Suspense 故障、DevTools 面板等；README 提供从 0.1 或 1.0 迁移的说明。

### [dx-styles 中的原子化 CSS：一种构建选项，以及何时使用它 — dx-styles 博客](https://dx-styles.dev/blog/atomic-css-in-dx-styles/)

dx-styles 在 1.6 引入原子化 CSS 构建选项，并在 1.7 优化原子类在页面渲染时的合并开销：设置 `output: "atomic"` 后，每条声明被拆成可跨样式复用的 atom，默认语义模式保持不变；文章用设计系统与应用两套基准比较两种输出在体积、缓存、构建时间、首屏和其他原子化引擎上的取舍，结论是原子模式适合高度依赖设计 token 的应用，而一次性值多、需外部覆盖或使用 `@layer`/`@scope`/`:has(&)` 等场景应保留语义模式。

- 🚀 **新增输出模式**：dx-styles 1.6 新增 `output: "atomic"`，1.7 继续降低原子模式的渲染成本；不设置该选项或使用 `output: "semantic"` 时，CSS 和类名与旧版一致。用户可按构建配置切换，写入样式的方式不变，影响构建输出和运行时类名。
- 🧩 **atom 复用机制**：原子模式下每条声明生成独立共享类，例如 `color: red` 生成 `dx-39_vtc9dhbe`，其他设置相同值的样式复用同一类；开启 `minifyClassNames: true` 时，元素类名变为多个 atom 组成的字符串。CSS 中规则只保留一份，但类名进入 JavaScript。
- ⚙️ **级联与合并规则**：`cx`、recipe 和 `css(a, b)` 只保留每个属性与条件下最后一个 atom，避免依赖样式表顺序；atom 按 `r = 1 + L + 4·A + 8·P` 排名，`L` 表示 shorthand 深度、`A` 表示位于 `@media`/`@supports`/`@container`、`P` 表示伪类优先级，最长选择器重复类名 40 次。结果依赖声明顺序、重叠 `@media` 等情况会使构建失败，样式其他元素的规则是文档化例外。
- 📊 **体积基准**：小场景包含 104 个 token、34 个 recipe 家族、1,308 个变体、3,642 个元素；应用场景覆盖 250 到 2,000 个 feature。V=0 且 2,000 features 时，semantic CSS 为 119.3 KB gzip，atomic CSS 加新增 JS 为 86.4 KB，atomic CSS 单独为 7.6 KB；gzip 下约 10% 一次性值、brotli 下约 25% 时打平，V=50% 时 atomic CSS 177.5 KB 反超 semantic 的 163.5 KB。27 组 Chromium 计算样式对比未发现渲染差异。
- 🔄 **缓存行为**：原子 CSS 在只修改已有组件的 token 值时字节不变，有利于回访缓存；新增组件仍会使文件变化。2,000 features 下新增 250 个纯 token feature 只新增 1 个 atom，10% 一次性值时新增 318 个，50% 时新增 1,656 个，而 semantic 模式均新增 1,448 条规则。
- ⚡ **压缩器影响**：使用 Vite 默认的 lightningcss 时，`@media` 内重复 atom 不会被合并，原子 CSS 随 feature 增长；esbuild 会合并。B=25%、2,000 features 时 lightningcss 为 444 KB raw / 14.5 KB gzip，esbuild 为 95 KB / 8.2 KB；Vite 下建议设置 `build.cssMinify: "esbuild"`。重叠的 `min-width` 查询会构建失败，需改写成区间写法。
- 🗓️ **构建与首屏**：原子 pass 增加构建时间：小场景从 0.62 s 增至 0.89 s，应用 2,000 features 从 9.68 s 增至 10.28 s，约多 6.2%。首屏方面，1.6 原子模式为 166 ms、semantic 为 148 ms；1.7 优化 recipe 中 `cx` 的 atom 解析后为 160 ms 对 152 ms，接近 StyleX 的 156 ms。
- 🌐 **横向对比**：小场景总 gzip：dx-styles atomic 90.0 KB、StyleX 89.5 KB、Panda 93.8 KB、Compiled 88.7 KB；应用 2,000 features：dx-styles atomic 990.2 KB、StyleX 931.3 KB、Panda 981.6 KB、Compiled 935.5 KB。Panda 构建 3.32 s，快于 dx-styles 的 10.28 s；StyleX 类名约为 dx-styles atom 名长度的一半；Compiled 默认 hash 在应用场景有 243 个元素渲染不同。
- ✅ **选型标准**：值几乎来自 token、发布以编辑已有页面为主时选 atomic；一次性值多、构建速度优先、库、需要外部 CSS 覆盖、使用 `@layer`/`@scope`/`:has(&)`、重叠断点时选 semantic 或先改写。样式含 `@media` 且用 Vite 默认压缩器时选 semantic，或 atomic 配 esbuild；小应用两者总 gzip 在 250 features 时相差不超过约 11 KB。
- ⚠️ **迁移限制**：原子模式把类名放进 JS，recipe 调用在渲染时做更多合并；部分样式会构建报错，包括顺序依赖、重叠 `@media`、`marginTop` 与 `marginInlineStart`、`:has(&)`、`@layer`/`@scope` 等。外部覆盖需更高 specificity 或改用 CSS 变量、`cx`、`!important`；`minifyClassNames: false` 才有 devtools 标签；CSS 代码分割会复制共享 atom；库应保持 semantic。
- 🔧 **升级方式**：同时升级 `dx-styles@^1.7.0` 与 `@wyw-in-js/vite@2.7.2`，设置 `output: "atomic"`；用 `cx` 连接类名而非模板字符串，发布时使用 `minifyClassNames: true`，样式含 `@media` 时考虑 `build.cssMinify: "esbuild"`。wyw-in-js 2.7.2 将 `minimatch` 移到修复拒绝服务公告的版本。

### [我从 Remix 迁移到 TanStack Start - YouTube](https://www.youtube.com/watch?v=ouYp-wz0K0w)

提供的正文是 YouTube 网站的页脚导航与版权信息，列出简介、新闻中心、版权、联络我们、创作者、刊登广告、开发者、条款、隐私、政策及安全、YouTube 的运作方式、测试新功能等入口，并标注 © 2026 Google LLC；原文未包含具体产品发布、功能变更或事件说明。

- 🧭 **页脚导航**：包含简介、新闻中心、版权、联络我们、创作者、刊登广告、开发者、条款、隐私、政策及安全、YouTube 的运作方式等站点入口。
- 🧪 **测试入口**：页面列出测试新功能链接，但原文未说明具体测试项目、适用范围或发布时间。
- 📝 **版权标识**：页脚标注 © 2026 Google LLC，表明版权归属与年份信息。

### [如何以最低崩溃风险发布 OTA 版本 | Codemagic Patch](https://patch.codemagic.io/docs/safety?utm_source=twir&utm_medium=newsletter)

Codemagic Patch 的指南围绕 React Native OTA 更新中 JavaScript 包与设备原生二进制不匹配导致崩溃的风险，给出四类控制：原生指纹检查、通过 deployment key 在商店构建上测试、按 crash rollback 率自动禁用发布，以及用 Slack 摘要查看发布指标；同时说明 OTA 崩溃在启动阶段未执行 notifyAppReady() 且耗尽启动尝试预算时会回滚并记录 crash rollback。

- ⚠️ **崩溃成因**：OTA 只替换 React Native 的 JavaScript bundle，不改原生代码；若新 JS 调用安装包不存在或签名不同的原生代码，可能在启动或后续页面崩溃。启动阶段在 `notifyAppReady()` 前崩溃且耗尽启动尝试预算（默认连续 2 次未确认启动，可用 `CodemagicPatchMaxLaunchAttempts` 配置）时，SDK 回滚到上一 bundle 并记录 crash rollback。
- 🛡️ **原生指纹检查**：`cmpatch` 在发布时基于 `ios`、`android` 目录、`node_modules` 中自动链接的原生依赖及相关输入计算原生指纹；CI/CD 中用 `cmpatch binary register --app MyApp-iOS --deployment Production --artifact build/MyApp.ipa --yes` 注册二进制版本。每个面向该二进制版本和部署的发布都与注册指纹比较，不一致默认阻止，除非覆盖；该检查可与二进制版本定向并用，但哈希的是原生源输入而非编译后二进制，存在漏检边界。
- 🧪 **商店构建测试**：开发或 staging 构建不一定与商店构建一致，Xcode/Gradle 版本、编译设置或环境变量差异都可能改变编译代码，因此即使指纹匹配，OTA 仍可能在商店构建崩溃。Patch 的 Staging/Production 部署各有 key；在 `sync({ deploymentKey: STAGING_DEPLOYMENT_KEY })` 中按调用传入不同 key，可让测试用户在相同二进制上从 Staging 加载更新，在提升到 Production 前验证。
- ⚙️ **自动禁用**：当新 bundle 未在启动尝试预算内确认就绪并回退到上一 bundle 时记录 crash rollback，Patch 将其纳入发布指标。auto-disable 默认关闭，可按部署通过 dashboard 或 CLI 启用；当 crash-rollback 率超过阈值时自动禁用发布，设备收到该二进制版本上一个启用发布，若无则用内置 bundle。默认 warning threshold 关闭并可向订阅 webhook 发送 `release.health_alert`，disable threshold 50%，minimum reports 100，minimum age 0 分钟；检查约每 5 分钟基于日累计运行，可设置更低阈值触发 webhook 告警；CLI 示例为 `cmpatch deployment setting --app MyApp-iOS --deployment Production --auto-disable=true --auto-disable-warning-threshold=0.15 --auto-disable-disable-threshold=0.5 --auto-disable-min-reports=200`。
- 🔍 **源映射排查**：发布更新时可生成 source map 并上传到 Sentry、Datadog 等崩溃工具，把崩溃关联到具体 OTA 发布而不只是二进制版本。
- 💬 **Slack 摘要**：Patch 提供 Slack bot，管理员或所有者用 `cmpatch slack connect` 连接工作区后，在 Slack 使用 `/patch` 可返回团队最近发布及指标；响应列出过去 48 小时有发布的部署，例如 `AcmeApp-ios / Production · v42` 的 rollout 25%、applied 1,204、failed 12，以及 `AcmeApp-android / Production · v17` 的 rollout 100%、applied 860、failed 0，并提示 9 个部署在该窗口无发布。该功能与通过 webhook 发送告警相互独立。

### [React Native 0.89 - 默认使用 Swift Package Manager、iPhone Duo 改进、structuredClone 以及默认共享动画后端 · React Native](https://reactnative.dev/blog/2026/12/09/react-native-0.89)

React Native 0.89 于 2026 年 12 月 9 日发布，新项目默认改用 Swift Package Manager，增强 iPhone Duo 对横向安全区和竖向边栏的适配，将 structuredClone 与 DOMException 暴露为全局，并默认启用 Shared Animation Backend；同时加入 useAppState、DevTools 性能与 Suspense 调试能力，继续移除 Legacy Architecture API，并提升 Metro、C++ API 和运行时性能。

- 🚀 **正式发布**：0.89 成为最新稳定版，0.86.x 转入不支持；该版本包含 903 个提交和 134 位贡献者，Expo 项目将通过 SDK 59 提供。
- 📦 **SwiftPM 默认**：Community CLI 新建应用在 macOS 默认使用 SwiftPM：`init` 执行 `react-native spm add --deintegrate` 且不再执行 `pod install`，`run-ios` 与 `build-ios` 在构建前同步 Swift 包。CocoaPods 仍受支持，新建可用 `--skip-spm`，已有应用执行 `react-native spm add --deintegrate` 迁移，回退用 `spm deinit` 后 `pod install`；从 0.88 升级需补 `@react-native/community-cli-plugin`、运行 `spm update` 并清理构建目录。
- 📱 **iPhone Duo 适配**：ScrollView 和 FlatList 通过 `contentInsetAdjustmentBehavior` 的 `automatic` 模式处理跨轴设备 inset，支持 iPhone Duo 横向安全区且多数列表可去掉嵌套 `SafeAreaView`；内层 `contentContainerStyle` padding 在安全区边缘变为最小 padding，属于破坏性行为。新增 `StatusBar.getVerticalBarEdgeIOS()` 和 `useVerticalBarEdgeIOS()`，返回 `leading`、`trailing` 或 `null`，不是设备检测 API。
- 🧩 **结构化克隆**：`structuredClone` 和 `DOMException` 成为全局，可直接深拷贝并保留 `Date`、`Map`、`Set`、`RegExp` 和循环引用，也支持 `ArrayBuffer`、`DataView`、TypedArray、装箱 `BigInt` 与 `Error` 子类；不支持 transfer。运行时缺失时还 polyfill `Array.prototype.toSorted` 与 `toReversed`。
- ⚡ **动画后端默认**：0.85 引入的 Shared Animation Backend 及 C++ Native Animated 默认启用。使用 native driver 的 Animated 现在可动画化尺寸、位置、flex、margin、padding、边框宽度和 gap 等布局属性，也可动画化 Text 节点文本，并提升更新路径性能；iOS 上仍引用 `RCTNativeAnimatedModule` 的库需迁移。
- 🔄 **应用状态 Hook**：新增 `useAppState()`，返回 `active`、`background`、`inactive`（仅 iOS 过渡态）或首次状态前的 `unknown`，状态变化时触发重渲染；仅需副作用时应使用 `AppState.addEventListener` 避免重渲染。
- 🔍 **DevTools 增强**：Performance 面板新增 Frames 轨道和可选 Screenshots 开关，记录变化帧截图并以胶片条展示帧时长；Network 面板记录 WebSocket 事件，CDP 调试代理可用；React DevTools 8 新增 Suspense 面板，可查看边界揭示顺序和挂起 Promise。
- ⚙️ **C++ API 检查**：0.89 为 0.88 引入的 C++ stable API 增加 opt-in 检查：Android 设 `strictCxxApiEnabled=true`，CocoaPods 运行 `RN_STRICT_API=1 bundle exec pod install`，SwiftPM 运行 `RN_STRICT_API=1 npx react-native spm update`；框架作者可用 `RN_ALLOW_FRAMEWORKS=1`。开关默认关闭，开启后标记稳定 API 之外的头文件。
- 🛠️ **Metro 0.88**：Metro 升级到 0.88，无 Watchman 时开发服务器启动在 Linux/Windows 快约 2.5–3 倍、macOS 快约 15%，CI 开始打包快约 25–35%；每个懒加载 `import()` 的开发服务器内存降低约 95%，请求快约 2 倍；transform cache 可跨 worktree/CI 共享，大型包 source map 合成至少快 10 倍，`exports` 解析对齐 Node。
- 📈 **运行时性能**：Android 触摸事件负载改为原生构建，滚动事件负载通过一次 JNI 调用构建；TurboModules 的 JNI/方法签名每次调用只查找一次，iOS 字符串转换更快；Yoga 移除每次子节点的 `dynamic_cast` 并修复多行 flex wrap 的二次方布局时间；VirtualizedList 与 Animated 插值减少分配。
- ⚠️ **破坏性变更**：最低工具链要求提升：Android Gradle 插件最低 Kotlin API 2.1、内置 Kotlin 2.3.21、`targetSdk` 37。移除 `@react-native/assets-registry`、`TextInput` 的 `blurOnSubmit`、`View` 的 `hasTVPreferredFocus`、`ScrollView.unstable_getScrollParent`、示例 TurboModule、iOS 的 `RCTNativeAnimatedModule` 及多项 Legacy Architecture API；`blurOnSubmit` 改用 `submitBehavior`。

### [NitroUI 将 React 放上 UI 线程](https://www.callstack.com/blog/nitroui-puts-react-on-the-ui-thread)

Callstack 与 Margelo 于 2026 年 12 月 1 日发布开源框架 NitroUI，用 React 和 TypeScript 构建原生 iOS 与 Android 应用。它不是 React Native，而是让 React 运行在 UI 线程并同步更新 UIKit 和 Android 视图，面向性能受限且正在考虑原生重写的场景；团队强调仍会继续投入 React Native，同时保留 React 团队的开发模式与逐流程迁移路径。

- 🚀 **正式发布**：NitroUI 是开源跨平台框架，一套 React 和 TypeScript 代码运行在 iOS 与 Android，屏幕上是 UIKit 和 Android 视图，底层为 Swift 和 Kotlin；它是独立框架而非 React Native 的新版本。
- ⚡ **UI 线程渲染**：组件、React 和原生视图更新都在 UI 线程执行，没有异步渲染阶段等待；点击到来后 React 在同帧完成渲染、提交和视图更新，原生代码也能调用 JavaScript 并在同帧使用结果。
- 🧩 **Nitro Modules 基础**：NitroUI 构建在 Nitro Modules 之上；现有 Nitro 模块迁移到 Nitro V1 后只需少量修改即可使用，Nitro 生态已有超过 400 万周下载量。
- ⚙️ **Static Hermes 编译**：发布构建用 Static Hermes 将 React、协调器和 NitroUI 渲染器编译为原生代码，并通过 FFI 调用布局引擎 SH Unit；应用代码以 Hermes 字节码加载，支持快速刷新和 OTA，保存文件无需原生重建，也是启动快的重要原因。
- 📈 **列表与输入性能**：同步渲染让回收列表单元格在同帧填充并绘制，长列表滚动不出现空白行；受控文本输入始终与原生输入保持同步。
- 🛠️ **渐进迁移**：可按流程迁移，组件、hooks、状态、服务和既有原生代码可沿用，只改与 React Native 宿主绑定的部分；可先在现有原生应用中接入一个页面，完整 brownfield 支持仍在推进。
- 🏢 **原生工程归属**：签名、能力和发布流水线仍留在 Xcode 与 Gradle；CLI 跟踪原生修订，升级需要时指向迁移指南，团队继续拥有原生项目。
- 🧪 **早期案例**：发布一天内出现首批应用和页面：T3 Code 内部测试其作为潜在替代方案；Catalin Miron 构建含上拉详情、视差遮罩分页、共享元素转场和 Metal 着色器的电影浏览器；Kiryl Ziusko 用 JavaScript 编写插值器实现 Android 原生返回手势并由原生代码同步调用；Hur Ali 在不动其余 Swift 代码的情况下重建 Mastodon iOS 的 Hashtags 页面。
- 📦 **模块与限制**：SDK 已提供 Storage、SQLite、网络和导航，并继续补充原生组件，也提供技能与文档帮助迁移模块；Web 支持已规划但无日期，包体积和内存对比数据尚未公布，可先测量自身应用。
- 🔑 **上手方式**：创建并进入项目可运行 `bunx create-nitro-ui@latest MyApp`、`cd MyApp`，再用 `bun run start` 启动。

### [NitroUI 目录](https://www.nitro.directory/)

NitroUI 上线 packages registry 页面，用于浏览开源包，帮助开发者为当前或下一个项目挑选合适的包；页面提供「Copy prompt for your agent」入口，并可将 agent 指向 `/llms.txt`，包列表支持按「Recently updated」排序，但正文中列表与排序区域仍处于 Loading 状态，未给出任何具体包名、版本或安装方式。

- 🧩 **包注册表**：NitroUI packages registry 定位为开源包浏览入口，面向正在选型或为下一个项目寻找依赖的开发者。
- 💻 **Agent 接入**：页面提供「Copy prompt for your agent」按钮，也可让 agent 直接读取 `/llms.txt`，使 AI 编程助手能获取包信息。
- ⚙️ **列表与排序**：包列表支持按「Recently updated」排序，但正文中 Packages list 与排序组件均显示 Loading，实际数据未呈现。
- ⚠️ **信息缺口**：提供的正文不含具体包名、版本号、API 或安装命令，无法进一步核对功能与兼容性细节。

### [发布 Unistyles for NitroUI 0.1.0 · jpudysz/react-native-unistyles · GitHub](https://github.com/jpudysz/react-native-unistyles/releases/tag/unistyles%400.1.0)

Unistyles 发布面向 NitroUI 的 unistyles@0.1.0，将集成升级到 NitroUI 0.4.0 并移除补丁，同时集中修复包装组件、编译产物、ref 和渲染调度以及打包插件等问题，并补充文档与性能优化。

- 🚀 **正式发布**：发布 unistyles@0.1.0（Unistyles for NitroUI 0.1.0），自上一版本以来包含 11 个提交，目标用户是使用 NitroUI 的 React Native 项目。
- 🧩 **核心集成**：新增 Unistyles for NitroUI，并迁移到 NitroUI 0.4.0、移除补丁；在 0.1.0 前收紧公开 API，同时保持 StyleSheet 类型兼容 TypeScript 5.9 和 6.0。
- 🐛 **稳定性修复**：修复包装组件中的联合类型 props、断点下的阴影判断、仅类型导出未阻止 registerApp 重定向，以及 CodeRabbit 评审发现的运行时和打包器问题；打包插件现在对每个模块都安全。
- ⚙️ **渲染与生命周期**：调整 ref 和渲染调度到 React 处理完视图之后，仅把新视图交给新 ref，并在一个任务中保留被移动的屏幕；关闭的屏幕可被垃圾回收，根节点挂载期间变更的视图也会重新布局，同时保持编译元素的 props 顺序和 source map、更新缓存帧依赖。
- ⚡ **性能优化**：仅在 variant 名称乱序时排序；对一批过时挂载的视图只请求一次布局；复用样式数组、内联对象、动态样式和 props 的帧；仅当有代码读取 rt.insets.ime 时才监听键盘。
- 📚 **文档完善**：README 增加横幅和 npm 徽章，横幅改为从 GitHub 加载以在 npm 显示；文档明确 NitroUI 0.4.x，要求先导入配置，并补充 homepage 和 bugs 信息，另合入 CodeRabbit 评审的文档修正。

### [我试用了 NitroUI：它比 Expo's Exact 更好吗？- YouTube](https://www.youtube.com/watch?v=ZoVVEPBopmA)

提供的正文仅包含网站页脚与导航条目，涉及简介、新闻中心、版权、联络我们、创作者、刊登广告、开发人员、条款、隐私、政策及安全、YouTube 的运作方式、测试新功能以及 © 2026 Google LLC，未包含可供整理的技术新闻、产品发布或功能机制信息。

- 🔍 **内容性质**：正文为网站导航与页脚文本，没有文章主体、版本号、功能机制或发布说明。
- 📝 **可确认信息**：仅可确认出现 YouTube 相关链接及 © 2026 Google LLC 版权标识，无法据此生成技术周刊要点。

### [React 还是不 React：Expo Exact 与 NitroUI 对比 - YouTube](https://www.youtube.com/watch?v=4gklZZdnlNc)

提供的正文仅包含 YouTube 页面的导航、版权声明与政策链接，以及“测试新功能”等入口，未包含具体功能发布、版本号或技术机制说明，因此无法整理出实质性的技术周刊摘要。

- 📝 **内容缺失**：正文只有新闻中心、版权、联络我们、创作者、刊登广告、开发人员、条款、隐私、政策及安全、YouTube 的运作方式和测试新功能等导航项，没有可核查的产品更新或技术细节。
- 🗓️ **版权信息**：页面标注 © 2026 Google LLC，但未说明具体发布日期、更新范围或新功能内容。

### [多模态模型需要视频，我们冻结了时间以满足它们](https://posthog.com/blog/multimodal-models-need-video?utm_source=twir&utm_campaign=dec9)

PostHog 为 Replay Vision 构建了将 rrweb 会话回放光栅化为 MP4 的服务，因为多模态模型需要真实视频而非 DOM 变更流；团队用 HeadlessExperimental.beginFrame 和虚拟时钟让渲染与采集锁步，解决 CPU 争用导致的冻结、丢帧和结果不确定问题，并已投入生产。

- 🎯 **背景与目标**：大多数会话录制从未被观看，PostHog 的 Replay Vision 尝试用多模态 AI 自动理解所有录制；直接把 rrweb 数据交给 LLM 不可行，因其体积大、超出上下文且模型无法还原布局和绘制。
- 🧩 **核心障碍**：rrweb 捕获的是 DOM 快照加上节点插入、属性变更、鼠标移动和滚动等事件流，不是视频；模型只能看到 div 获得 is-disabled 类，无法知道结账按钮变灰并被 cookie 横幅遮挡，因此需要把回放渲染成 MP4 像素流。
- ⚙️ **光栅化流程**：服务由专用前端播放器、预热的无头 Chromium 池、Puppeteer 控制的 Node.js 进程、Temporal 任务队列和 ffmpeg 组成；浏览器以 8 倍速播放，CDP 在重绘时推送帧，再由 ffmpeg 编码为单个 MP4。
- ⚠️ **并发问题**：同机多实例运行时，渲染与采集两个进程受 CPU 争用影响：采集按计划继续会重复上一帧导致冻结，采集被饿死会丢帧导致跳过，同一录制还会生成不同长度视频。
- 🔑 **确定性方案**：使用 HeadlessExperimental.beginFrame 让合成器每次只渲染一帧并等待采集完成；同时在页面内覆盖 Date.now、performance.now、requestAnimationFrame、setTimeout 和 setInterval，使虚拟时间只在 beginFrame 时前进一个帧间隔；puppeteer-capture 封装了这套机制。
- 📈 **生产成效**：该光栅化器自 2026 年 3 月起生产运行，跨多个 pod 以数百并发任务处理，已把超过 370 年的录制转成约 350 万个视频，支撑全部 Replay Vision 及 Session Replay 的部分功能。
- 🔮 **后续挑战**：把录制送进多模态模型只是第一步；如何选择展示内容、省略什么以及避免模型执着于无关细节是另一个问题，作者称将另文讨论。

### [从原生到 JS 的同步与异步事件 · react-native-community/discussions-and-proposals · Discussion #1043 · GitHub](https://github.com/react-native-community/discussions-and-proposals/discussions/1043)

React Native 社区讨论 #1043 提出为 native 到 JS 的事件增加可选的同步变体，以解决受控输入等场景中异步事件导致旧状态多显示 1 到 3 帧的闪烁问题。提案建议采用 `on<Event>Sync` 命名约定，在保持现有异步事件兼容的同时允许应用和库按需启用同步处理，并围绕事件范围、慢处理函数保护和第三方库开放能力继续讨论。

- 🧩 **核心建议**：提出用 `on<Event>Sync` 作为同步事件命名约定，例如在 `TextInput` 上新增 `onChangeSync`；现有 `onChange` 等事件保持异步和兼容，应用或库只在需要时 opt-in，名称也提示处理函数会阻塞 UI、必须快速执行。
- ⚠️ **异步事件代价**：默认异步事件进入队列后 native 继续执行，JS 通常在下一帧之后处理；当事件后需要立即更新 UI 时，用户会先看到一帧或多帧旧状态，典型例子是受控 `TextInput` 做大小写转换或仅允许数字时短暂显示错误文本。
- 🔍 **候选事件范围**：文本变化和选择变化、原生导致的内容尺寸与布局变化被视为同步候选；滚动等高频事件通常不应同步。原生尺寸变化场景下 `useLayoutEffect` 加 `measure` 目前无帮助，提案认为同步提交文本后可能可用，但尚未测试。
- 🏢 **内部同步路径**：React Native 已有同步路径但仅供内部使用，目前只有 VirtualView 和 safe area insets 使用；Android 和 iOS 上的该路径仍标记为实验性，应用和库尚不能为自己的事件选择同步。
- 📝 **替代方案风险**：`react/react-native#60611` 曾尝试在受控输入时让 `onChange` 同步，虽能修复显示问题，但会改变现有 `onChange` 行为，使现有处理函数可能阻塞 UI 线程，属于破坏性变更且难以合并，因此提案倾向通用 opt-in 方案。
- 🌐 **Web 对照**：Web 上键盘和点击等事件通常阻塞且同步，用户不会在事件与监听器更新之间看到一帧；滚动通常由合成器线程处理且非阻塞异步。React Native 的滚动已类似 Web，但输入等事件缺少公开同步选项，`on<Event>Sync` 可补齐同步部分。
- 🛠️ **待讨论保护**：讨论仍需确定哪些事件应有同步变体、哪些永远不应同步、命名约定是否合适、如何在开发环境警告过慢的同步处理函数，以及是否向第三方库开放公开的同步事件发送能力。

### [框架集成 | React Navigation](https://reactnavigation.org/docs/8.x/framework-integrations/)

React Navigation 8.x 的未发布文档面向框架作者，说明如何基于平台无关的 @react-navigation/core 构建 React Navigation 集成。集成包应重新导出核心包，提供带平台能力的 NavigationContainer 和静态配置入口，并处理主题、URL/深链、URL 同步、链接 API 与开发者工具等能力。

- 🧩 **核心依赖**：框架集成包应以 `@react-navigation/core` 为直接依赖并重新导出，避免用户直接引用核心包；至少导出 `NavigationContainer` 和 `createStaticNavigation`，可参考 `@react-navigation/native` 的实现。
- 🛠️ **容器封装**：`NavigationContainer` 应包裹核心的 `BaseNavigationContainer`，通过 `linking` 支持深链和浏览器历史，通过 `theme` 支持主题，并接受 `ref` 暴露导航容器 ref 以读取状态、派发 action 和监听变化。
- 🎨 **主题扩展**：核心只导出空 `Theme` 接口，集成方需通过模块扩展补充平台所需颜色字段，并为 `theme` 提供默认值；否则 `useTheme` 会抛错。
- 🔗 **URL 解析**：`linking` 配置格式应与 `@react-navigation/native` 一致；使用 `getStateFromPath`、`getPathFromState`、`getActionFromState`，首次渲染将 URL 转为 `initialState`，后续 URL 变化转为 action 派发，且需尊重 `linking.enabled === false`。
- 🔄 **URL 同步**：监听容器 ref 的 `state` 事件，用 `getRootState` 和 `getPathFromState` 生成路径并更新 URL；浏览器中还需根据状态历史长度决定 push、replace 或 back，具体可参考 `@react-navigation/native` 的 Web 实现。
- 🌐 **链接 API**：若框架支持 URL，应提供按屏幕名和参数生成链接、构建 `href` 或导航到路径的 API；`@react-navigation/native` 提供 `Link`、`useLinkProps`、`useLinkBuilder`、`useLinkTo` 可供参考适配。
- ⚙️ **静态配置**：需实现 `createStaticNavigation` 包装容器，并用 `createPathConfigForStaticNavigation` 生成静态导航的 linking 配置；当 `linking.enabled === true` 但未找到屏幕配置时应抛错。
- 🔍 **开发者工具**：devtools 不依赖特定平台，可与 `BaseNavigationContainer` 配合；集成方需把容器 ref 注册到 `REACT_NAVIGATION_DEVTOOLS` 这个 `WeakMap`，并在 URL 处理前调用其 `listeners` 传入 `{ type: 'link', url, state }`。

### [原生缓冲区与帧的心跳](https://wcandillon.dev/articles/native-buffers-and-the-heartbeat-of-a-frame)

React Native Skia 3.0 以 WebGPU 为核心，完善 Native Buffer API 并引入由平台合成器直接显示的 NativeBufferView，同时把渲染循环与显示刷新节拍对齐。配合 React Native WebGPU 的原生缓冲导入和 vsync 版 requestAnimationFrame，它让视频、相机与 Skia 内容尽量留在 GPU 上，并在高刷新率屏幕上改善帧调度、内存占用和导出链路。

- 🚀 **Skia 3.0 与 WebGPU**：React Native Skia 3.0 于上月发布，核心是 WebGPU；其目标是让浏览器 WebGPU 代码可直接运行，同时通过原生扩展开放平台能力。
- 🧩 **Native Buffer API**：原生缓冲在 Android 是 `AHardwareBuffer`，在 Apple 平台是 `IOSurface`；`importExternalTexture` 和 `copyExternalImageToTexture` 可只读接收原生缓冲，Dawn 的 `importSharedTextureMemory` 则提供可采样或渲染的纹理。
- 🎨 **零拷贝视频链路**：借助原生缓冲，视频和相机帧可导入、渲染 2D/3D 场景并编码为视频文件，全程不经过 CPU；React Native Skia Video 1.0 RC 基于 Skia 3 和 WebGPU，用时间线加 `drawFrame` worklet 接收解码帧并支持导出。
- 🛡️ **显式同步**：`importExternalTexture` 会自动处理同步；通过 `importSharedTextureMemory` 写入原生缓冲时，需要用 `beginAccess()` 和 `endAccess()` 包住工作，并用 fence 通知 GPU 与外部所有者何时完成。
- 📱 **NativeBufferView**：NativeBufferView 把原生缓冲直接交给平台合成，像没有交换链的 Canvas，只持有最后传入的一个缓冲，适合数据驱动、偶发更新的绘图；200 个实时图表测试中内存从 218 MB 降到 40 MB，约为 5 倍差距，缓冲按行填充耗时 160 到 190 ms，而 Canvas 最后一张卡在挂载后 235 到 260 ms 出现。
- ⚡ **帧心跳与 rAF**：120 Hz 屏幕每 8.3 ms 一帧；React Native 原生 rAF 实为计时器，Android JS 约 6 ms 预算、iOS 计时器 60 Hz、worklet 为 16 ms 计时器。React Native WebGPU 自 0.23 起提供连接 vsync 的 `requestAnimationFrame` 和 `cancelAnimationFrame`，7 ms 工作下 Galaxy S25 Edge 与 iPhone 14 Pro 的 JS 循环从 59/60 fps 提升到 120 fps，worklet 从 49/45 fps 提升到 120 fps，10 ms 工作下分别约为 79/80 fps。
- 🔄 **vsync 上游支持**：团队向 React Native 和 Reanimated 上游反馈；Software Mansion 提交 PR，为 `createWorkletRuntime()` 增加 `enableVSync` 选项，发布后 `enableVSync: true` 的 worklet runtime 将拥有跟随显示心跳的 rAF，并成为推荐方案。
- ⚙️ **Canvas 调度器**：每个 Skia Canvas 有调度器，根据显示心跳、帧截止时间、上一帧 GPU 是否完成以及录制/提交耗时决定节奏；录制超过 8.3 ms 时从逐帧模式切换为链式录制，10 ms 录制可由约 60 fps 提升到约 100 fps，连续四次中有两次迟到后切换，恢复逐帧则需约 1 秒稳定。
- 🌐 **Web 对称与反哺**：项目保持与 Web 的 API 对称，但在 iOS 和 Android 上实现了比 Web 更深的帧节奏整合；作者希望把这些渲染技术带回 Web，形成闭环。

### [Re.Pack 将 Expensify 的生产环境热打包时间缩短了 82%](https://www.callstack.com/blog/re-pack-cut-expensifys-warm-production-bundling-by-82)

Expensify 将 React Native 应用的原生生产打包从 Metro 迁移到 Re.Pack，以复用 Web 端已采用的 Rspack/OXC 工具链并缩短频繁打包的等待时间。迁移基准显示温生产 JavaScript 打包从 11 秒降至 2 秒，冷打包和开发服务器启动也明显加快；同时团队保留 Babel 处理部分依赖，并暴露出 Hermes 字节码增大等需要继续观察的权衡。

- 🚀 **迁移落地**：Expensify 把 React Native 原生生产打包从 Metro 切到 Re.Pack，核心动机是与已使用 Rsbuild/Rspack 的 Web 共享底层打包器和编译器配置，减少两套构建体系及重复等待。
- ⚡ **打包提速**：基准中温生产 JavaScript bundle 从 11 秒降至 2 秒，约减少 82%；冷打包从 88 至 94 秒降至 54 秒，约快 1.7 倍；单平台冷启动开发服务器从 63 秒降至 47 秒，温启动从 8 秒降至 4 秒。
- 🧩 **统一编译器**：原生端改用 Web 已有的 OXC React Compiler 管线，避免 Babel 与 OXC 对同一代码产生不同编译行为；共享 OXC 配置覆盖原生、Web、Jest transform 和编译器检查，但两端仍保留各自构建配置。
- 🛠️ **依赖处理**：Re.Pack 将应用源码和多数依赖交给 OXC、SWC 等 Rust 工具转换，依赖 loader 在并行 worker 池中运行；需要 Flow 类型处理或 React Native codegen 的包仍在 Babel allowlist 中，并由 CI guard 在依赖变化时检查。
- 🧪 **解析器补丁**：测试发现单个 0.5 MB 预构建 JavaScript 文件用 `hermes-parser` 需 95 秒，而 `@babel/parser` 仅需 0.1 秒；Expensify 的 parser shim 只让带 `@flow` 标记的文件走 `hermes-parser`，该处理路径上的其他文件改用 `@babel/parser`。
- 📦 **体积权衡**：压缩后 JavaScript 从 38.12 MB 降至 35.73 MB，缩小 6.3%；但 Hermes 字节码从 45.15 MB 增至 46.75 MB，增大 3.5%，PR 作者怀疑与重复 import wrapper 有关并计划继续调查。
- 🔄 **渐进切换**：初始 PR 通过环境变量保留 Metro 回退，便于工程师切换；HybridApp 发布打包也经 Rock 迁到 Re.Pack 后，cleanup PR 移除回退，仅保留部分 Babel 包和用于错误栈映射的 Metro 相关工具。
- ⚠️ **测量边界**：结果主要衡量 JavaScript 打包及开发服务器启动，不等同于完整原生构建或应用启动性能；冷跑清空缓存、温跑复用缓存，Hermes 字节码变大和启动表现仍需单独测量。

### [Maestro MCP 服务器 | Maestro Docs](https://docs.maestro.dev/get-started/maestro-mcp?utm_source=this-week-in-react)

Maestro 在 Maestro CLI 中内置了 MCP Server，通过 stdio 把 Maestro 的流程编写、设备操作和 Maestro Cloud 能力开放给 Claude Code、Claude Desktop、Cursor、GitHub Copilot CLI、Codex、Gemini CLI、Windsurf、JetBrains AI Assistant 等编码代理，让代理直接编写、运行和调试移动端与 Web UI 测试；配套的 Maestro Viewer 可把 iOS 模拟器、Android 模拟器或真机嵌入代理或浏览器，实时显示命令并支持交互。MCP 随 CLI 一起发布，升级 CLI 就升级 MCP，代理需重新加载连接才能使用新版本。

- 🚀 **集成范围**：Maestro 实现 MCP 协议，通过本地 stdio 服务器接入 Claude Code、Claude Desktop、Cursor IDE/CLI、GitHub Copilot CLI、Codex CLI/Desktop、Gemini CLI、Windsurf、JetBrains 与 VS Code 等代理；前提是先安装 Maestro CLI，配置完成后重启代理即可使用。
- 🧩 **通用配置**：未列出的代理可用标准 stdio 配置：command 为 `maestro`，args 为 `mcp`。这要求 `maestro` 位于 PATH 中，否则需替换为可执行文件的完整路径（如 `/opt/homebrew/bin/maestro`），也可显式指定 PATH 与 `JAVA_HOME` 以排查启动问题。
- ⚠️ **Claude Desktop 限制**：Claude Desktop 的 Connectors 界面只支持使用 OAuth 的远程 MCP 服务器，Maestro 这类本地 stdio 服务器必须直接编辑 `claude_desktop_config.json`（macOS 在 `~/Library/Application Support/Claude/`，Windows 在 `%APPDATA%\Claude\`）；由于它从最小 shell 启动，需显式传入 `JAVA_HOME` 并使用 maestro 的完整路径。
- 📱 **Maestro Viewer**：MCP 自带 Maestro Viewer Web 应用，通过 `open_maestro_viewer` 工具返回运行中的 URL，把 iOS 模拟器、Android 模拟器或物理设备嵌入编码代理或浏览器，实时展示 Maestro MCP 执行的命令，并支持对设备进行完整交互，使端到端迭代可在代理内完成。
- 🛠️ **本地工具集**：`list_devices` 列出可自动化的 Android 模拟器、iOS 模拟器和 Chromium Web 设备；`inspect_screen` 返回当前屏幕视图层级的紧凑 JSON，需在定位元素前调用并在 UI 变化后重新调用；`take_screenshot` 用于视觉消歧；`cheat_sheet` 在编写陌生命令前调用；`run` 接受且仅接受 `{yaml}`、`{files}` 或 `{dir, include_tags, exclude_tags}` 之一，并在调用时校验语法。
- 🌐 **Cloud 工具与鉴权**：`list_cloud_devices` 列出 Maestro Cloud 上合法的 `{device_model, device_os}` 组合，OS 版本须原样传入（如 `iOS-17-5`、`android-34`）；`run_on_cloud` 提交流程或流程目录，可选 priority 为 `low`、`normal`、`high`，立即返回 `upload_id`、`project_id` 和 dashboard URL；`get_cloud_run_status` 每 60 秒轮询一次，直到状态变为 `SUCCESS`、`ERROR`、`CANCELED` 或 `WARNING`。这三个工具需要 Maestro Cloud 鉴权：运行 `maestro login`（推荐），或在非交互环境设置 `MAESTRO_CLOUD_API_KEY`。
- 🔄 **升级方式**：Maestro MCP 打包在 Maestro CLI 内，升级 CLI 即升级 MCP 服务器；升级后代理需重新加载 MCP 连接：Claude Code 执行 `/mcp` 后选 `maestro` 再 `Reconnect`，其余客户端重启即可，`cursor-agent` 没有会话内重载命令，只能重启。
- 🎯 **使用价值**：代理可对照运行中的模拟器或真机检查自身改动，并在功能完成后生成可重复的端到端测试，防止后续回归；MCP 协议本身基于 JSON-RPC 2.0，传输层可为 stdio、HTTP+SSE 或 WebSocket。

### [发布 0.22.0-rc.0 · necolas/react-native-web · GitHub](https://github.com/necolas/react-native-web/releases/tag/0.22.0-rc.0)

react-native-web 发布 0.22.0-rc.0 预发布版本，包含 24 个提交，围绕 React 19 和 ESM-only 打包做破坏性升级，同时内置 TypeScript 类型、调整浏览器基线，并改动布局、文本输入、无障碍和模态焦点等行为；该版本仍为预发布，升级前需按移除项和新用法迁移。

- 🚀 **预发布版本**：发布 `0.22.0-rc.0` 预发布版本，包含 24 个提交；这是面向 0.22 的候选版本，升级前需按破坏性变更迁移。
- 📦 **运行与打包**：要求 React 19 的 `react` 和 `react-dom`；包仅提供 ESM，Jest 需在 `transformIgnorePatterns` 中加入 `/node_modules/(?!react-native-web/)`；支持 Chrome/Edge 96+、Firefox 94+、Safari/iOS Safari 15.1+，供应商前缀仅保留必要的 `-webkit-`。
- 🛠️ **类型与工具链**：TypeScript 类型内置到包中，需卸载 `@types/react-native-web`，并在 `tsconfig.json` 的 `compilerOptions.types` 加入 `react-native-web/types`；类型要求 `react-native` 0.88 或更高，纯 Web 应用应把 `react-native` 安装为开发依赖；Flow 类型不再随包发布，`react-native-web/asset-registry.js` 改为 `react-native-web/asset-registry`，`babel-plugin-react-native-web` 的 `commonjs` 选项被移除。
- ⚠️ **移除项**：移除 `CheckBox`、`Picker`、`ProgressBar`、`InteractionManager`、`Touchable` mixin、`YellowBox`、`StyleSheet.absoluteFillObject`、`AccessibilityInfo.fetch`、`AccessibilityInfo.removeEventListener`、`Linking.removeEventListener` 以及 React Native 没有的 `accessibility*` props；`TextInput` 的 `blurOnSubmit` 改用 `submitBehavior`，`autoCompleteType` 改用 `autoComplete`。
- 🔄 **布局与样式行为**：数组样式值不再输出为 CSS fallback 声明，改用 `StyleSheet.firstThatWorks('flex', '-webkit-flex')`；`Text` 默认加入 `flexShrink: 0`、`minWidth: 0`、`minHeight: 0`；`onLayout` 不再发送 `left`/`top`，改用 `x`/`y`，且不再扣除父滚动偏移。
- 💡 **新增组件能力**：`Pressable`、`Button` 和 `Touchable*` 新增 `type` 属性，可取「button」「reset」「submit」；新增 `StyleSheet.firstThatWorks`、`PlatformColor`、`useAnimatedValue`、`useAnimatedValueXY`、`useAnimatedColor`；`Image.getSize` 无回调时返回 Promise，并新增 `Image.resolveAssetSource`。
- ♿ **无障碍与主题**：`accessibilityHint`、`accessibilityState`、`accessibilityValue` 映射到 `aria-*`，`aria-description` 会被转发；`aria-disabled` 和 `accessibilityState.disabled` 不再设置原生 `disabled`，应使用 `Pressable` 或 `Touchable*` 的 `disabled`；新增 `Appearance.setColorScheme`，并同步设置根元素的 `color-scheme`。
- 📝 **输入与文本**：`TextInput` 的 keydown 事件会冒泡，父级 `onKeyDown` 和 document 监听器可收到输入内容；不再默认设置 `autocomplete` 为 `on`，`multiline` 默认 1 行；新增 `submitBehavior`、`textAlign`，`autoComplete` 接受 React Native 值并映射为 HTML token；`Text` 新增 `onTextLayout` 和 `ellipsizeMode` 的 `clip`。
- 🐛 **模态与焦点修复**：`Modal` 显示时即启用焦点陷阱并处理 Escape，而不是等动画结束；Escape 只关闭最顶层模态框；内容挂载获取焦点时把焦点还给触发元素；打开时不再滚动到首个可聚焦元素。
- 🐛 **列表与图片修复**：`Animated.loop` 不再阻塞 `FlatList` 的 `onEndReached`；`VirtualizedList` 不阻塞另一轴滚轮；`keyboardShouldPersistTaps` 为 `never` 时失焦输入框；`Image` 首次渲染即显示已加载图片并支持 `src` prop；修复 `filter` 被应用两次。
- 🌐 **其他新特性**：所有元素新增 `title` prop；数组可用于 `filter`、`backgroundImage`、`backgroundPosition`、`backgroundRepeat`、`backgroundSize` 和 `transitionProperty`；`AccessibilityInfo` 新增 `isHighTextContrastEnabled`、`isReduceTransparencyEnabled` 及变更事件，`setAccessibilityFocus` 可聚焦节点。

### [发布 4.31.0 · software-mansion/react-native-screens · GitHub](https://github.com/software-mansion/react-native-screens/releases/tag/4.31.0)

react-native-screens 发布 4.31.0，最低支持 React Native 提升至 0.86，并增加对 react-native 0.89.0-rc.0 与 iOS SPM 的支持；同时为 iOS Tabs、SplitView、Stack v4 和 form sheets 带来多项导航与动画控制能力，并集中修复 Android/iOS 在 Stack v4、Tabs、FormSheet 和 Web 上的行为问题。

- 🚀 **版本发布**：react-native-screens 发布 4.31.0，最低支持 React Native 提升至 0.86，并加入 react-native 0.89.0-rc.0 适配。
- 📦 **SPM 支持**：iOS 新增 SPM 支持，CI 的 iOS build job 会用 SPM 构建 FabricExample；后续修复让依赖 RNScreens 的包可导入其头文件。
- 🎨 **Tabs 动画**：iOS Tabs 新增 `animation` prop，可在切换标签时跳过系统交叉淡入淡出。
- 🧩 **SplitView 集成**：SplitView 与 Stack v4 更好地集成：支持原生列隐藏、列导航栏默认启用大标题，并新增 `RNSNavigationItemCustomizerProtocol`。
- ⚙️ **FormSheet API**：Stack v4 为 form sheets 增加 `selectDetent` 命令，可通过命令式 API 选择 detent；还新增 `sheetBackgroundEffect` prop。
- ⚙️ **导航栏控制**：iOS Stack v4 增加 `minimizationBehavior` 和 `restorationBehavior`，控制滚动时导航栏何时最小化与恢复；`safeAreaAdjustment` 用于 iOS 27 上导航栏最小化时的安全区调整。
- 🛠️ **其他 iOS 改进**：Stack v4 头部标题、大标题、返回标题和 bar button items 支持字距；iOS header bar button items 支持 `axisBehavior` prop。
- 🐛 **Android 修复**：Android 通过 SoLoader 加载原生库；Stack v4 在退出动画期间保留被弹出屏幕内容；Tabs 从 JS 移除时同步原生移除 TabsScreen。
- 🐛 **iOS 与 Web 修复**：修复 iOS Stack v4 回收时隐藏工具栏、取消返回后保留导航栏等问题；Web 在 `enabled` 为 false 时保留 Screen 样式。
- 🔧 **构建与测试**：Android standalone library 升级 Gradle 9.4.1、AGP 9.2.1、Spotless 8；示例工程替换为私有 RNSAppRestart TurboModule，并准备自动化应用构建脚本。

### [React Native Nano Icons 1.1.0](https://swmansion.com/changelog/react-native-nano-icons-1-1-0/)

React Native Nano Icons 1.1.0 是一次小版本发布，重点改进符号图标的缩放与渲染、iOS 绘制性能、macOS 字体平滑和重叠路径的正确性，并新增 CLI 检查与面向 Next.js 和 React Server Components 的 Web 渲染支持；同时带来若干破坏性变更，涉及 Web 默认尺寸与颜色、无障碍行为以及 Expo CI 预构建。

- 🚀 **1.1.0 发布**：React Native Nano Icons 发布 1.1.0 小版本，核心变化集中在 Symbols、iOS 与 macOS 渲染、CLI、Web 以及 Expo 工作流。
- 🧩 **Symbols 新增 fit**：图标集可选择 fit: 'viewBox'，按 viewBox 缩放整套图标以保留相对尺寸，适用于 SF Symbols 和 Android VectorDrawables；该选项本版为选择性启用，后续版本将成默认。
- ⚙️ **Symbols 缩放与多色**：新增按集设置 scale，配合 fit: 'viewBox' 时值 1 可匹配原生 SF Symbols；多色模式下 currentColor 图层会跟随 tint。
- ⚡ **iOS 绘制提速**：图标视图对每个 glyph 轮廓只向 CoreText 请求一次并缓存后直接填充；iPhone 15 Pro 上挂载 1000 个 52 pt 双色图标的主线程耗时从 99.5 ms 降至 71 ms，并去掉后台线程 50 ms 的 CoreText glyph mask 工作。
- 🛠️ **渲染正确性**：构建字体时统一 glyph 各轮廓绕向，修复 macOS 字体平滑下的粗细不均，并合并重叠轮廓避免覆盖度累加；路径操作在可靠缩放下执行并校验结果，测试覆盖超过 12000 个图标。
- ✅ **CLI 检查模式**：npx react-native-nano-icons --check 会列出构建将改动的图标集及原因并以 1 退出，不写入或链接项目文件，适合 CI 校验生成文件是否最新。
- 🌐 **Web 与 RSC**：Web 构建新增无 hooks 的专用 React 渲染器，可在 Next.js 的 webpack 和 Turbopack 中无需 alias 或 .web.js 后缀使用，并支持 React Server Components；尺寸和颜色默认走 CSS，font 参数与 Icon.loadFont() 可在浏览器加载字体，服务端渲染需要 React 19。
- ⚠️ **Web 默认值变更**：未设置 size 的图标高度改为 1em 并跟随 CSS font-size，原为 12px；未设置 color 且仅用黑色或 currentColor 绘制的图标跟随 CSS color。
- ♿ **无障碍行为变更**：没有 accessibilityLabel 的图标被视为装饰性内容，屏幕阅读器会跳过；独立图标需要显式提供 label。
- 🏢 **Expo CI 预构建**：CI 中预构建遇到提交的生成文件过期会失败而非重新生成；从 1.0.1 升级后需本地运行 npx expo prebuild 并提交更新后的 .ttf 与 .glyphmap.json，或在插件选项中设置 frozen: false。CI 指设置了 CI 环境变量且其值不为 false 或 0，例如 EAS Build。
- 📦 **其他改进**：新增 frame="square" 属性、同步检查静态图标字体和 useFontIntegrityIssue hook、Expo frozen 选项、nanoIconsFingerprintSources 指纹源配置以及 curveTolerance 图标集选项。
- 🐛 **问题修复**：保留符号图层中的半透明层和环形孔并闭合堆叠层间发丝缝隙；Android release 构建在资源收缩时保留链接 drawable；CLI 同时支持 @xmldom/xmldom 0.8 与 0.9。

### [发布 v2.8.0 · callstackincubator/voltra · GitHub](https://github.com/callstackincubator/voltra/releases/tag/v2.8.0)

Voltra v2.8.0 于 12 月 8 日发布，重点增强 Dynamic Widget 的可控刷新与可配置性：新增 `timeline(props)` 定时重绘、运行时动态选项、Android 桌面重配置，并在 iOS 上通过命名 intent/entity 保留迁移后的 Edit Widget 选择；同时修复服务端驱动 Widget 在 `UserDefaults.synchronize()` 返回 false 时的抓取状态记录。

- 🚀 **正式发布**：v2.8.0 面向 Voltra Widget 开发者，新增定时重绘、运行时选项和 Android 已放置 Widget 重配置等能力，并包含 iOS 抓取状态修复。
- ⚡ **定时重绘**：Dynamic Widget 可导出 `timeline(props)`，返回 `Date` 或 epoch 毫秒数组；Widget 在 props 更新和 serverUpdate 之间按这些时间重绘，支持倒计时或日程。iOS 生成 WidgetKit timeline entry 并以 `env.date` 渲染；Android 每次放置使用一个不精确闹钟，重绘可能晚至 10 分钟且无需精确闹钟权限。非数组或非法值抛错并记录日志，Widget 仍渲染；ISO 字符串需先转为 `Date`，未导出时无额外成本。
- 🔄 **运行时选项**：`appIntent` 参数可用 `dynamicOptions: true` 替代固定 `options`，应用通过 `setWidgetParameterOptions(widgetId, parameter, options)` 设置选项；每个放置的选项属于其 `configuration`，服务端驱动 Widget 按选项抓取。选项失效回退第一项，无选项时参数为空字符串；未知 Widget、payload 驱动 Widget、未声明 `dynamicOptions`、空值或重复值会被拒绝并报相应错误。仅支持 Expo prebuild，`voltra apply` 会报错而非丢弃。
- 📱 **Android 桌面重配置**：Android Dynamic Widget 设置 `configurationScreen: true` 后，用户可在 Android 12 及以上通过启动器 Reconfigure 修改该放置的 `appIntent` 值，支持固定选项、运行时选项和自由文本；保存后成为该放置自身配置，等同 `setWidgetInstanceConfiguration`。添加 Widget 时不会打开该屏幕，Android 12 以下无变化，仅支持 Expo prebuild。
- 🔗 **保留 iOS 选择**：可配置 Widget 可用 `appIntent.intentName` 与 `dynamicOptions` 实体的 `entityName` 匹配手写 Swift 类型名，从而在迁移到 Voltra 后保留 Edit Widget 选择。共享名称的 Widget 共用生成类型且必须声明相同参数；共享实体选项只存储一次，对任一 Widget 调用 `setWidgetParameterOptions` 会影响全部。固定 `options` 的选择尚未保留，仅支持 Expo prebuild。
- 🐛 **修复抓取状态**：在 `UserDefaults.synchronize()` 返回 false 的设备上，服务端驱动 Dynamic Widget 现将成功抓取记录为 `fresh` 并带 `fetchedAt`，同时存储 ETag；此前即使新 props 已保存并展示，每次抓取仍被报告为 render 错误。

### [发布 v2.3.0 · appandflow/stim · GitHub](https://github.com/appandflow/stim/releases/tag/v2.3.0)

总结失败：模型未返回符合格式的摘要。

### [版本 v3.14.0 · wcandillon/react-native-skia · GitHub](https://github.com/wcandillon/react-native-skia/releases/tag/v3.14.0)

react-native-skia 发布最新版 v3.14.0（2026-12-03），集中修复渲染器、原生裁剪、WebGPU/Dawn 与错误处理相关问题，并新增离线程图片解码、GPU 内存预算暴露、命名错误体系和 wasm 能力，同时优化动画录制路径，提升跨原生、WebGPU 与 JS 侧的一致性和可诊断性。

- 🚀 **版本发布**：react-native-skia 发布 v3.14.0（2026-12-03），包含缺陷修复、功能新增和性能改进，涉及原生、WebGPU/Dawn、wasm 与 JS API。
- 🧩 **Reconciler 初始化**：React reconciler 改为首次渲染时构建，而非在模块导入时构建（#4546），避免导入阶段提前初始化。
- 🎨 **属性更新校验**：拒绝可能被取消设置的 prop 的非法更新（#4569），减少无效属性状态。
- 🎨 **Group 裁剪抗锯齿**：在原生端对 `Group` 裁剪进行抗锯齿，与 JS recorder 的行为保持一致（#4548）。
- 🐛 **路径字形绘制**：修复绘制适配路径的每个字形的问题（#4568）。
- 📖 **字体管理器兼容**：在期望 `FontMgr` 的位置接受 `TypefaceFontProvider`（#4541），提升字体相关 API 的兼容性。
- 🐛 **示例修复**：修复 Images 和 Gradients 示例抛错的问题，关闭 #4535。
- 🌐 **WebGPU 兼容回退**：在没有 core adapter 时按 WebGPU compatibility level 渲染（#4563）。
- ⚠️ **Dawn 诊断与后端**：Dawn 找不到 GPU adapter 时输出原因，并停止构建 Null 后端（#4562，关闭 #4488）。
- 🧠 **渲染线程空闲任务**：渲染线程在首次未服务请求后的延迟再运行空闲任务（#4502），调整任务调度时机。
- 🔄 **异步等待与刷新**：在 Dawn 中让 await readbacks 和 `flushAsync()` 不再等待（#4576），避免额外阻塞。
- ⚡ **wasm 能力开启**：在 Skia wasm 构建中开启 storage buffers 和 immediates（#4558）。
- 📊 **GPU 内存预算**：将 GPU memory budgets 暴露给 JS（#4556、#4557），便于 JS 侧读取和适配显存限制。
- 🎨 **离线程图片解码**：新增 `MakeFromEncodedAsync`，可在 JS 线程之外解码图片（#4571）。
- 🛡️ **命名错误体系**：增加命名 Skia 错误并由原生代码抛出；WebGPU device loss 时遵循 WebGPU 语义，GPU factories、readbacks、decoding/compiling factories 均使用命名错误（#4533、#4536、#4535、#4534）。
- ⚡ **动画录制优化**：将动画值移出 recorder 的命令（#4559），减少录制路径开销。

### [发布 · mdjastrzebski/test-renderer · GitHub](https://github.com/mdjastrzebski/test-renderer/releases)

test-renderer 发布页汇总了从 v0.14.0 到 v1.3.3 的更新：项目进入稳定 1.x 版本线，并建立按 React 19 次版本划分的首选兼容线；最新版新增 createPortal、原生容器与 flushSync，同时持续跟进 React 19.x 的 react-reconciler 与测试 API 变化。

- 🚀 **最新发布**：v1.3.3 于 2026-12-07 发布，新增 createPortal、native containers 和 flushSync（#65），面向需要测试 Portal、原生容器和同步刷新行为的用户。
- 🧩 **refValue API**：v1.3.2 新增 createRefValue root option 和 TestInstance.refValue（#62），扩展测试实例的 ref 值读取能力。
- ⚠️ **unstable_fiber 提示**：v1.3.2 文档新增警告，说明 unstable_fiber 已过时（stale）。
- 🐛 **ESM 解析修复**：v1.3.1 修复 ESM 构建中 react-reconciler/constants 的解析问题（#60）。
- ✅ **React 19.3 支持**：v1.3.0 增加 React 19.3 支持（#56），并补充 async 与 act 测试相关文档。
- 🔄 **React 19.2 兼容线**：v1.2.0 支持 React 19.2，并将 1.2.x 设为 React 19.2 的首选兼容线，内置 react-reconciler 升级到 ~0.33.0，覆盖 Activity 与 useEffectEvent 等特性。
- 🔗 **React 19.1 兼容线**：v1.1.0 支持 React 19.1，并将 1.1.x 设为 React 19.1 的首选兼容线，内置 react-reconciler 升级到 ~0.32.0，覆盖 Owner Stack 和 CSS-selector-safe 的 useId() 格式。
- 🏢 **稳定 1.x 版本线**：v1.0.0 标志 test-renderer 进入稳定 1.x；每个 minor 跟踪首选的 React/react-reconciler 线，同时 peerDependencies.react 保持覆盖 React 19 的宽范围以避免阻塞安装，并在 README 和 docs/versioning.md 记录兼容表与版本策略。
- ⚠️ **破坏性变更**：v1.0.0 移除已弃用的 HostElement 别名，迁移时改用 TestInstance；Root.render 仅接受 ReactElement，支持 Fragment，不支持 null 或裸字符串等非元素根值，并会以明确错误失败。
- ⚡ **性能与隐藏实例**：v0.15.0 新增性能指标（perf metrics）和隐藏实例转换（transform hidden instance）（#41、#44）。
- 📦 **构建迁移**：v0.16.0 将打包器迁移到 tsdown，并重构 agents.md 文档与版本方案说明。
- 🐛 **入口修复**：v0.14.0 修复 package.json 入口点导出（2ace00f）。

### [用 E2E 测试你的 macOS 应用](https://e2e.com/blog/test-your-macos-app-with-e2e)

e2e 发布 `@e2e-dev/desktop`，把端到端测试从 Web 和移动应用扩展到原生 macOS 应用，任何框架构建的 macOS 原生应用都可使用现有 `agent`、`screen`、`expect` API 测试。引擎在后台通过 macOS Accessibility API 操作应用，隔离敏感环境并对密码截图做遮蔽，在相同登录流程基准中明显快于 XCUITest 和 Appium；当前为实验性功能，要求 macOS 13 或更高，且不支持浏览器窗口、Electron 应用或 WebView。

- 🚀 **桌面引擎发布**：发布 `@e2e-dev/desktop`，为原生 macOS 应用提供端到端测试；支持任意框架构建的 macOS 原生应用，并复用现有的 `agent`、`screen`、`expect` API。
- 📦 **安装与初始化**：通过 `npm install --save-dev e2e @e2e-dev/desktop` 安装，npm 会一并安装对应的 Mac 原生驱动；没有 e2e 配置的项目可用 `npx e2e init --yes --engine desktop` 生成配置和示例测试，并在 `targets` 中把 `appPath` 指向构建好的 `.app`。
- 🔑 **权限要求**：启动 e2e 的终端、IDE 或 CI agent 需要在系统设置中授予辅助功能权限以读取和驱动应用，以及屏幕录制权限以截图；`npx e2e doctor` 可检查这两项权限。
- 🧩 **测试 API 一致**：桌面测试沿用 Web 和移动端相同的定位器、断言与 `agent.act` 等 agent 步骤；`screen.getByRole` 支持 `textbox`、`checkbox`、`combobox`、`button` 等与 Web 一致的角色名。
- 💻 **后台执行**：默认 `app.open()` 让应用留在后台，操作通过 macOS Accessibility API 而非真实指针和键盘完成，因此测试运行时用户仍可使用 Mac；这对让 AI agent 跑测试、开发者同机继续工作尤其重要。
- 🛡️ **敏感数据隔离**：被测应用只获得最小环境，避免机密信息、模型密钥和 CI token 泄漏进去；密码字段不会暴露取值，并会在截图中涂黑，如果截图无法覆盖密码字段则测试失败而不是保存截图。
- ⚡ **性能对比**：在相同登录流程中，使用 `physicalInput: true` 的 e2e 中位耗时为 1.34 s，XCUITest 为 5.61 s，Appium Mac2 为 5.70 s；e2e 默认模式为 1.03 s。AppleScript 的 0.93 s 是下限而非可比方案，因为它没有自动等待、定位器、报告和截图。
- ⚠️ **基准局限**：该基准只覆盖一台机器上的一个简单 AppKit 表单、仅 macOS，且只测速度；桌面引擎仍处于早期，尚未开始优化，基准代码已在 GitHub 开源，可自行运行。
- 🛠️ **Rust 驱动架构**：引擎通过操作系统辅助功能树读取和驱动应用；驱动用 Rust 编写并经 `napi-rs` 加载进测试进程，测试进程直接调用，没有独立进程和 JSON-RPC。选择 Rust 是为了避免每次操作都付出 IPC 开销、避免双 GC 的内存管理复杂性、借助 `napi-rs` 封装 `unsafe`，并利用成熟的跨语言生态；用户无需 Rust 或 Xcode，npm 会安装驱动。
- 🧭 **适用边界**：桌面引擎面向原生控件，不支持浏览器窗口、Electron 应用或 WebView；这些场景应分别使用 `@e2e-dev/web` 和 `@e2e-dev/electron`。
- 🔮 **实验状态与规划**：桌面支持以实验性功能发布，稳定前选项和行为可能随版本变化，应把 `@e2e-dev/desktop` 固定到精确版本；当前要求 macOS 13 或更高，并计划支持其他桌面操作系统。

### [版本 1.25 — 更可靠的键盘和输入追踪 🎯 | Keyboard Controller](https://kirillzyusko.github.io/react-native-keyboard-controller/blog/release-1-25)

react-native-keyboard-controller 发布 1.25.0，这是一次聚焦键盘与输入时序的小版本更新，主要解决屏幕在键盘已显示时打开、旋转或切换焦点而错过键盘高度和选区事件的问题，并同步改善 Android 键盘事件一致性与 iOS 焦点处理。

- 🚀 **正式发布**：发布 `react-native-keyboard-controller@1.25.0`，面向使用该库处理 React Native 键盘与输入行为的应用；升级后需重新构建应用，iOS 使用 CocoaPods 时先在 `ios/` 执行 `pod install`。
- 🎯 **当前键盘状态**：`useKeyboardHandler` 新增可选 `onSync` 回调，在处理器挂载以及冻结屏幕重新激活时上报当前键盘高度和进度，可用于初始化动画回调更新的共享值；`KeyboardAvoidingView` 也开始用它读取当前高度，避免新屏幕沿用键盘关闭前的旧高度而出现底部空隙。
- 🔍 **聚焦输入可见性**：`useFocusedInputHandler` 的 `onSelectionChange` 在输入框已聚焦且处理器挂载时会立即收到当前选区，即使光标未移动；Android 的 `KeyboardAwareScrollView` 借此在键盘打开时把 `autoFocus` 字段带入视野，而此前可能等到用户输入才显示。该修复改变 `onSelectionChange` 触发时机，因此放在次版本发布，现有应用升级即可。
- 🛠️ **Android 事件一致性**：Android 在旋转等场景可能只报告新的键盘高度而不触发常规动画回调；原生实现现在统一同步键盘位置，并在打开键盘因切换表情键盘等发生尺寸变化时走同一路径，更新高度并派发相同事件序列：Worklet 收到 `onStart`、`onMove`、`onEnd`，JavaScript 监听器收到对应的 `will` 与 `did` 事件。
- 🛡️ **iOS 焦点修复**：字段失焦后立即恢复原始输入代理，避免原生视图被回收用于掩码输入时崩溃；文本输入获得焦点时，库改为直接检查原生视图类以查找 `KeyboardToolbar.Group`，即使应用从未渲染工具栏也适用，从而减少每次焦点变化的主线程工作，降低旧设备或低端设备及视图较多界面的卡顿风险。
- 🔮 **后续计划**：作者仍在处理 iOS 交互式返回滑动时键盘与屏幕保持同步，`onSync` 是其中一部分；同时开发 `CustomKeyboard`，用于以自定义 UI 替换系统键盘，目标是实现类似原生应用的切换体验；目前约有 100 个未关闭 issue，赞助者提交的 bug 报告优先处理。

### [发布 v2.10.0 · expo/orbit · GitHub](https://github.com/expo/orbit/releases/tag/expo-orbit-v2.10.0)

Expo Orbit v2.10.0 发布，重点增强 iOS 设备签名与无线配对、调试体验和模拟器能力，并加入 Orbit 账号登录开发构建、远程会话徽标等改进；同时修复多平台连接、权限提示、DeviceHub 与 Linux 打包问题，更新 Electron 和 CLI 运行方式。

- 🚀 **iOS 重签名**：支持用 Apple ID（免费或付费开发者账号）为未配置到目标 iPhone 或 iPad 的 iOS 构建重签名；免费 Apple ID 签名的应用会在 7 天 profile 过期前自动续签。
- 🔍 **调试菜单重做**：Debug Menu 支持按文本或错误过滤日志、展开条目查看彩色 JSON 输出、复制或清空日志；命令运行时列表实时更新，调试操作结果写入日志，点击系统颜色可复制名称。
- 🧪 **虚拟摄像头**：macOS 上为 iOS 模拟器提供实验性虚拟摄像头，可在 Settings → Experiments 开启并选择 Mac 摄像头、图片、视频或二维码，前后摄像头可分别设置；模拟器中应用通过 AVFoundation 看到前后摄像头，支持拍照、扫码、录像和 `UIImagePickerController`，无需改代码。
- 📊 **远程会话徽标**：macOS 菜单栏图标显示启动或运行的远程会话数量徽标。
- 🔗 **Wi-Fi 配对**：通过 iOS 27 Remote Device Pairing 在 Wi-Fi 下配对 iPhone，并在 macOS 和 Windows 上无电缆安装、启动构建。
- 🔑 **开发构建登录**：在 iOS 模拟器和 Android 模拟器上用 Orbit 账号登录开发构建；当应用使用 `expo-dev-launcher` 58.1.0 或更高版本时，Orbit 会在启动 URL 中加入已批准的设备码，Settings 中可关闭该功能。
- 🛠️ **连接与窗口修复**：修复 Windows 和 Linux 上 Wi-Fi 配对 iPhone 后安装启动连接失败、同一 iPhone 被多台电脑配对后 Paired Devices 不显示，以及 Windows 和 Linux 上 Sign in with Apple ID 窗口的 Cancel 和 Continue 按钮被裁切。
- 🛡️ **本地网络权限**：首次启动时改为用户离开 onboarding 后再请求本地网络访问，避免 macOS 权限提示覆盖 Onboarding；onboarding 期间打开 popover、Settings 或通过链接进入 Orbit 时，权限提示保持在 Get Started 之后。
- 💻 **模拟器与 DeviceHub**：Orbit 启动 DeviceHub（Xcode 27）时只打开选中的模拟器，不再恢复上次会话窗口；修复 device-specific runtime 模拟器 OS 版本显示为 `27.2.iPhone19.4` 而非 `27.2`。
- 📦 **Linux 打包**：修复 `yarn make` 构建 Linux `.rpm` 失败：`wdio-electron-service` 改为 devDependency，打包应用不再携带其跨平台预编译二进制，`node_modules` 从 193 MB 降至 45 MB。
- ⚡ **Electron 升级**：升级 `electron` 到 34.5.8，Electron 应用内 `ipa-resign` 到 0.0.29 以匹配 CLI；Electron 33 加载 `ipa-resign` WASM signer 会崩溃。
- ⚙️ **Hermes CLI**：macOS CLI 默认通过 `hermes-node` 运行在应用自带 Hermes 上（`Podfile.properties.json` 启用 `hermesCli`），替代 `pkg` 构建的 Node 二进制；另提供实验性 opt-in macOS 构建（`ORBIT_HERMES_CLI=1 pod install`），CLI 从 199 MB 缩至 34 MB，默认构建不变。
- 🗓️ **模拟器会话时长**：Expo Simulators 会话取消 30 分钟最长限制，改为使用账号套餐允许的最长时长。

### [版本 5.5.0 · callstack/repack · GitHub](https://github.com/callstack/repack/releases/tag/%40callstack%2Frepack%405.5.0)

@callstack/repack 发布 5.5.0，多个配套包同步升至 5.5.0，并在 RepackPlugin 中新增 jsonParse 选项，用于调整 JSON 模块的打包方式以改善 Hermes 发布构建性能。

- 🚀 **版本发布**：@callstack/repack 发布 5.5.0，@callstack/repack-dev-server、@callstack/repack-init、@callstack/repack-plugin-reanimated、@callstack/repack-plugin-nativewind 和 @callstack/repack-plugin-expo-modules 同步发布 5.5.0。
- 🧩 **新增 jsonParse**：RepackPlugin 新增 jsonParse 选项，用于设置 module.generator.json.JSONParse，控制 .json 文件的模块生成方式。
- ⚡ **性能优化**：设置 jsonParse: false 后，.json 文件会作为 JS 对象打包，而不是生成 JSON.parse('...') 调用，在 Hermes 的 release 构建中更快。
- ⚠️ **默认与依赖**：jsonParse 默认关闭，使用该能力需要 Rspack 1.3.0+ 或 webpack 5.99.0+。

### [发布 8.38.0 · getsentry/sentry-react-native · GitHub](https://github.com/getsentry/sentry-react-native/releases/tag/8.38.0)

sentry-react-native 发布 8.38.0，新增实验性 enableJsHangTracking 选项以在 Android 上把 JS 线程挂起报告为错误，并修复 Hermes 采样线程崩溃、InternalBytecode.js 帧参与问题分组、设备休眠后 span 与 log 时间戳不准等问题，同时升级 Android 与 Cocoa SDK，以提升稳定性与数据准确性。

- 🚀 **版本发布**：sentry-react-native 8.38.0 发布，包含新特性、多项修复和依赖升级。
- 🧩 **实验性挂起追踪**：新增实验性 `enableJsHangTracking` 选项，可在 Android 上将 JS 线程挂起报告为错误。
- 🐛 **Hermes 采样崩溃修复**：修复 Android 新架构下 reload 期间运行 profile 时 Hermes sampler 线程崩溃，错误为 `invalid pthread_t passed to pthread_kill`。
- 🔍 **问题分组调整**：将 Hermes `InternalBytecode.js` 帧移出 app 并发送为 `app:///node_modules/hermes/InternalBytecode.js`，使其不再驱动 sentry.io 问题分组，相关分组可能重新分组。
- 🔄 **时间戳修正**：使用 `Date.now()` 作为 span 和 log 时间戳，设备休眠后仍保持正确；同时修复包含休眠时间且以 `deadline_exceeded` 结束的 span 的显示时间。
- 📦 **依赖升级**：Android SDK 从 v8.66.0 升级到 v8.67.0，Cocoa SDK 从 v9.36.0 升级到 v9.36.1。

### [GitHub - Developing-Gamer/agent-sim：面向 AI 智能体的 MacOS 与 iOS 模拟器，运行于 Linux 虚拟机（无需 GPU） · GitHub](https://github.com/Developing-Gamer/agent-sim)

agent-sim 是构建在 x86Sim 之上的 AI agent 层，可在 x86-64 Linux VM 上无 GPU 运行 Apple iOS 模拟器，向脚本、CI 和 Claude Code、Cursor、Codex 等 agent 提供安装 .ipa、读取屏幕文本、点击输入滚动、浏览器实时查看以及手机池和分片测试能力；项目仍处于 early 阶段，端到端可用但存在粗糙边缘，并明确区分模拟器可验证与必须用真机验证的场景。

- ⚠️ **早期状态**：README 将项目状态标为 early，强调已可端到端运行，但会有 rough edges，并链接 docs/KNOWN_ISSUES.md 说明尚不支持的功能。
- 🛠️ **安装要求**：在 Ubuntu 24.04 的 x86-64 机器上需 8+ CPU、16 GB 内存、60 GB 空闲磁盘；install.sh 后执行 agent-sim setup 约半小时，下载 x86Sim、Apple iOS runtime（8 GB）并创建首台手机；agent-sim up 启动约 12-30 秒，取决于 CPU。
- 🎨 **保真度档位**：agent-sim setup --fidelity high --device hifi 提供 3x、保留全部模糊与动画的 Apple 模拟器观感，适合截图；默认 2x、降低特效且滚动快一倍；--fidelity compact 为 1x，适合多台手机同时动画，例如单台 8-vCPU VM 上六台约 27 fps。
- 🧠 **MCP 接口**：MCP server 可通过 `claude mcp add agent-sim -- agent-sim mcp` 接入 Claude Code，也可经 SSH 运行同一 stdio server；工具包括 `snapshot`、`tap`、`type`、`scroll`、`swipe`、`press`、`launch`、`terminate`、`install`、`uninstall`、`apps`、`open_url`、`wait_for`、`screenshot` 和 `boot`，每次动作返回后续屏幕，agent 无需再次查询。
- 💻 **命令行能力**：支持安装设备构建 `.ipa`（转换为模拟器可用）、模拟器 `.app`，或路径/URL 指向含 `.app` 的 `.tar.gz`、`.zip`；可 `launch`、`snapshot`（默认文本，`--json` 输出帧/ID/状态）、按元素 ID/文本/坐标 `tap`、`type`、`scroll`、`wait`、`screenshot`、`press home`、`open`，并支持 `--device NAME` 和 `agent-sim doctor`。
- 🔍 **快照机制**：`snapshot` 读取前台应用、其网页及 SpringBoard 的无障碍树，因此系统弹窗、主屏和状态栏也会出现；进程外选择器显示为 `app <bundle> (modal PhotosPicker)`，锁屏显示为 `lock screen`。
- 🌐 **浏览器串流**：`agent-sim serve --listen 0.0.0.0:7979` 打印带访问令牌的 URL，页面通过 WebSocket 以 H.264 串流屏幕并用 WebCodecs 解码，需要较新的 Chrome、Edge 或 Safari；页面回传触摸、键盘、滚动及 Home/Lock 按键，屏幕边缘起始的触摸作为系统手势（如底部上滑回主屏），访问令牌需保密。
- 📦 **手机池**：`agent-sim pool up 3` 准备并启动 pool1..pool3，`pool take` 取得无人占用的已启动手机，`pool release` 后该手机后台重启供下次使用；手机通过内核 KSM 共享内存，三台合计 6.8 GB 而非 8.7 GB；`pool up` 会请求 sudo 开启 KSM，无终端时需缓存 sudo 或跳过，`AGENT_SIM_KSM=0` 可关闭；在支持 VM 内存快照的云上，启动中的手机可保存并在约 20 秒恢复。
- 🧪 **CI 分片测试**：`agent-sim test --xctestrun build/App.xctestrun --shards 3 --retry-failed 1 --artifacts out/ --junit out/junit.xml` 将 UI 套件分片到多台手机并行运行；手机死亡或挂起会被替换并重跑该分片，重试通过记为 flaky，JUnit 覆盖所有分片，`out/index.html` 展示每个失败的截图和视频；另有 `agent-sim env`、`snapshot-phone save|restore`、`screenshot --compare` 和 GitHub Action `Developing-Gamer/agent-sim@main` 与 cleanup。
- ✅ **能力边界**：可做 agent 驱动或脚本化 UI 检查（启动、点击、输入、读屏、录制）和基于像素差、容差、遮罩的视觉回归；`agent-sim test` 通过 x86Sim 0.7 运行 Xcode 构建的 XCTest/XCUITest（`--xctestrun` 或 `--ui-test-runner` 配 `--app`），需要机器上有 Xcode 的 XCTest 框架，且尚未在此端到端跑通；相机、推送投递、签名、FairPlay/DRM、真机性能不可用，应使用真机。
- 🏢 **macOS VM**：`agent-sim mac` 在同一 Linux 主机运行真实 macOS 26 VM，供 Xcode、`xcodebuild` 和 Apple 自家 iOS Simulator 与 x86Sim 手机并存；无需 GPU，Reims vGPU 在 Mesa lavapipe 或实际 GPU 上运行 Metal，从 Apple 恢复镜像安装无人工步骤，每台 Mac 是一个已安装磁盘的写时复制克隆；macOS 许可证限制 Apple 硬件，agent-sim 不附带 Apple 软件或密钥，并要求用户确认 Apple 许可。
- 🧩 **底层机制**：x86Sim 在 x86-64 Linux 上运行 Apple arm64 模拟器 runtime：Darling 提供 macOS 内核接口，dynarmic 翻译 ARM 代码，Mesa CPU Vulkan 驱动经 metal2vulkan 绘制 Metal；agent-sim 增加预翻译 runtime、必要服务、2x 绘制和降低透明/动态效果，Zen 5 VM 上滚动约 55 fps、触摸到屏约 14 ms；`patches/x86sim` 修复多手机并发崩溃、动态链接器检查崩溃及大 Mach 消息开销，hooks 提供快照无障碍读取和清理过期权限弹窗。
- 🛡️ **许可证与合规**：项目主体 Apache-2.0；`patches/x86sim` 遵循 x86Sim 的 GPL-3.0-or-later，`patches/reims-qemu` 遵循 QEMU 的 GPL-2.0-or-later；Apple runtime 由 x86Sim 下载器从 Apple 下载到用户机器，不进入仓库；项目与 Apple 无关联，iOS、Safari、Xcode 为 Apple 商标，用户需自行确认 Apple 模拟器 runtime 许可。

### [版本发布 · software-mansion/argent · GitHub](https://github.com/software-mansion/argent/releases)

总结失败：模型未返回符合格式的摘要。

### [版本发布 · callstackincubator/simlock · GitHub](https://github.com/callstackincubator/simlock/releases)

callstackincubator/simlock 从 v0.4.0 到 v0.11.0 连续发布，核心是把移动设备农场扩展为支持 gateway/worker、远程 CLI/HTTP/MCP、TTL 租约、seed/baseline、端口隧道和按需组件安装的编排系统；最新 v0.11.0 增加只读 viewer 角色、远程 adb/simctl 字节输出与 iOS 模拟器按租约沙箱化，强化多租户隔离和远程执行能力。

- 🚀 **最新版本**：v0.11.0 于 12 月 09 日发布，新增面向 fleet inspection 和 console 的只读 viewer 角色，并让 remote simlock adb/simctl、simlock/client 和 HTTP exec 以字节形式携带命令输出。
- 🛡️ **iOS 沙箱**：v0.11.0 让 worker 启动每个租用模拟器时启用沙箱并校验；simctl passthrough 变为 allow-list，反向隧道只开放到租约自身模拟器的端口，安装通过 sandbox grant 读取租约目录。
- ⚡ **热模拟器**：v0.11.0 支持热模拟器不重启即被租用，并以租约 label 命名；slim features 可按租约声明的 needs 启动，agent-device 前端把 deviceNeeds 映射为 needs。
- 🌐 **远程农场**：v0.9.0 新增 WebSocket 会话路径承载 daemon 协议、connectSimlock 与 connectSimlockAdmin，以及 CLI 通过 --url 或 SIMLOCK_URL 加 token 操作远程 farm；同时要求 agent-device 0.21.40+ 和 RPC protocol 3。
- ⚠️ **HTTP 安全**：v0.9.0 对普通 http:// farm URL 要求显式 opt-in：--allow-insecure-http、SIMLOCK_ALLOW_INSECURE_HTTP=1 或 Node 客户端 allowInsecureHttp: true；指向 127.0.0.1、[::1] 或 localhost 时除外。
- ⚙️ **预热延迟**：v0.9.0 的 warm pool 在租约授予后等待 60 s 再补充（warmPool.refillDelayMs），设为 0 可保留旧行为；@simlock/e2e 需要 @e2e-dev/mobile 0.12.9 或更高版本。
- 🧩 **租约标签**：v0.10.0 增加按平台的 virtual tags 和已登记手机的 operator tags，租约可要求这些标签；device attached 可列出 worker 上已插入但无记录的手机，并支持从列表或按 id 登记/移除手机。
- 📦 **seed 与 baseline**：v0.6.0 到 v0.8.0 建立 seed/baseline 模型：每个 iOS 模拟器和 Android 模拟器都是 seed 的副本，租约可指定 baseline；v0.7.0 让 warm pool 在 24 h 内第 N 次租用后学习 baseline 并预热其最新版本。
- 🔗 **端口隧道**：v0.5.0 和 v0.7.0 加入端口隧道：支持将租用设备端口正向/反向转发到调用者机器，iOS 模拟器隧道按精确端口反向，Android emulator adb 可通过 simlock tunnel 暴露给本地 adb。
- 💻 **控制面与组件**：v0.4.0 引入 HTTP 控制面、按需安装 iOS runtime 和 Android system image、opt-in slim simulator、类型化 daemon contract、TTL-first lease 以及 gateway/worker 模式。
- 📈 **内存压力**：v0.7.0 增加 host memory pressure 分级：worker 在 new-devices-paused 时不为租约创建或启动设备，warm pool 在 warming-paused 时停止预热并释放设备，gateway 将内存暂停的 worker 排后。
- 🎨 **屏幕共享**：v0.8.0 让同一 worker 上同一设备的多个 viewer 共享一次采集，经 gateway 的 viewer 共享一次 relay；iOS 和 Android 流至少每 5 s 发送关键帧。
- 🔍 **模型目录**：v0.10.0 在 modelDetails 中提供稳定 model id 和 tool-sourced legacy flags；v0.6.0 的 MCP list_devices 可列出已登记手机。
- 🐛 **稳定性修复**：v0.11.0 修复 seed-settle 在单平台 nuke 后另一平台 settle 残留、nuke 输出 deletedSeeds 并删除 iOS seeds/simulators、iOS 对 simctl 已不认识的模拟器执行 destroy 能成功、Android 热授权先确认 emulator 存活、中断的 simctl boot 在 boot deadline 内重试，以及 Android boot timeout 错误携带 emulator 日志尾部。
- 🏢 **Windows worker**：v0.9.0 在 Windows 上把 daemon 安装为登录任务并由 Simlock supervisor 运行，同时修复模拟器 qemu 子进程终止、SIMLOCK_HOME 位于盘符根目录时启动、npm 无符号链接时从 node_modules 旁运行等路径问题。

### [React Native Radio - RNR 378 - 与 Riccardo Cipolleschi 和 Christian Falch 聊 React Native 的 SwiftPM](https://infinite.red/react-native-radio/rnr-378-swiftpm-for-react-native)

本期 React Native Radio 讨论 Swift Package Manager 在 React Native 中的落地：Meta 与 Expo 合作把 iOS 依赖从 CocoaPods 迁向 SwiftPM，React Native 0.87 首次实验性支持、0.88 继续实验、0.89 计划默认启用并保留回退 CocoaPods 的选项。对库维护者而言，核心工作是为包补上 `Package.swift` 清单或通过插件生成依赖图；对应用团队而言，`pod install` 将被自动解析取代，同时要关注混合语言、预编译二进制、ABI 兼容和 CocoaPods 只读带来的迁移时限。

- 🚀 **版本路线**：React Native 0.87 首次提供实验性 SwiftPM 支持，0.88 仍为实验且被设计为非破坏性版本，可从 0.87 平滑升级；0.89 计划在 12 月中旬默认启用 SwiftPM，并提供回退 CocoaPods 的选项。
- 🧩 **迁移工具**：React Native Community CLI 暴露脚手架工具，可根据现有 podspec 生成 `Package.swift`，并在 `package.json` 中写入 SPM 配置；简单纯 Objective-C 或纯 Swift 包可自动迁移，复杂包需人工或借助 agent 调整。
- 🛠️ **复杂包改造**：SwiftPM 不支持单个 target 混用 Objective-C 和 Swift，混合语言包需拆成两个 target，并处理双向依赖；引号导入需改为尖括号导入，以满足 Swift 包清单的暴露规范。
- 🔗 **插件机制**：对 Expo 这类不使用 React Native Community CLI 的场景，提供插件接口：包可声明支持 SwiftPM 并交由 JavaScript 插件返回合法的 SPM 依赖图；插件还能在构建时读取配置、处理传递依赖和配置变化。Expo SDK 58 已支持 SwiftPM，但并非所有 Expo 包已有清单，将在 0.89 前持续补齐。
- ⚙️ **清单限制**：`Package.swift` 是 Swift 文件，但执行受沙箱和权限限制，不能像 podfile/Ruby 那样任意读写文件；因此 React Native 的构建基础设施改用 JavaScript 实现，Swift 插件只能在受限阶段和位置读写。
- ⚡ **构建流程**：迁移后应用不再需要手动执行 `pod install`，依赖图由脚本自动解析并交给 Xcode；依赖解析通常更快，SPM 更严格的变更检测可能减少重复编译，但单个源文件的编译时间基本不变。
- 📦 **预编译与调试**：React Native 和 Expo 的大型依赖仍会以预编译 Xcode framework 分发，需注意不同版本的 ABI 兼容；RN 提供调试符号，可进入源码调试但不能修改预编译源码，多数第三方包仍可源码断点。
- ⚠️ **CocoaPods 时限**：CocoaPods 计划在 12 月进入只读状态，现有 RN 应用不会立即失效，但新安全补丁无法再上传到 CocoaPods；库维护者在 RN 不再使用 podspec 前应同时保留 podspec 与 `Package.swift`。
- ✅ **行动建议**：库维护者可用 agent 生成 `Package.swift`，并在 RN 0.88 工具链中测试，验证后向开源仓库提交 PR 并发布新版本；应把修复上游化，避免只在本地用 agent 生成清单而让社区重复解决同一问题。
- 🔍 **参考样例**：新建 React Native 应用默认包含的 React Native Safe Area Context 已支持 SwiftPM，可作为查看 `Package.swift` 与 SPM 配置的起点；Brownfield 应用也可使用 Swift 清单，但需要额外设置。

### [Node.js — 2026 年 12 月 9 日星期三安全版本发布](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)

总结失败：模型未返回符合格式的摘要。

### [提交 · tc39/proposals · GitHub](https://github.com/tc39/proposals/commits/main?since=2026-11-30&until=2026-12-04)

TC39 提案仓库 `tc39/proposals` 在 2026.12.01—2026.12.02 的提交记录显示多项 ECMAScript/Intl 提案晋级：`Import Text` 进入 Stage 4，`Fused Multiply-Add` 进入 Stage 2.7，`Bitwise Counting` 达到 Stage 2，另有 `Intl Supported Time Zone Options`、`Trim Specific Characters`、`Iterator Transfer` 进入 Stage 1；这些提交反映了 TC39 标准化流程中的阶段性进展。

- ✅ **进入 Stage 4**：`Import Text` 依据 2026.12.01 TC39 记录进入 Stage 4，属于提案流程中的后期阶段。
- ⚡ **Stage 2.7**：`Fused Multiply-Add` 依据 2026.12.01 TC39 记录推进到 Stage 2.7。
- 🧩 **Bitwise Counting**：`Bitwise Counting` 在 2026.12.02 的提交中先记录为 Stage 1，随后更新为 Stage 2，最终状态为 Stage 2。
- 📦 **Intl 时区选项**：`Intl Supported Time Zone Options` 依据 2026.12.02 TC39 记录进入 Stage 1。
- 🛠️ **特定字符裁剪**：`Trim Specific Characters` 依据 2026.12.02 TC39 记录进入 Stage 1。
- 🔗 **迭代器转移**：`Iterator Transfer` 依据 2026.12.01 TC39 记录进入 Stage 1。

### [eslint/eslint · 讨论 · GitHub](https://github.com/eslint/eslint/discussions)

ESLint 的 GitHub Discussions 页面集中展示社区讨论入口：General 分类置顶了 nzakas 发起的“ESLint Modernization Plan”（2026-12-02）和“Why not rewrite ESLint in Rust?”（2026-12-03），并按 General、Ideas、Polls、Q&A、Show and tell 组织讨论。页面目前只给出议题标题、分类和状态，没有展开置顶议题的具体方案，因此主要反映社区对 ESLint 现代化、是否用 Rust 重写，以及规则、配置和插件生态的持续关注。

- 🧭 **置顶现代化计划**：“ESLint Modernization Plan”由 nzakas 于 2026-12-02 发在 General 并置顶，当前标记为 Unanswered；页面未提供计划正文，具体改动范围和发布时间无法从本页确认。
- 🔄 **Rust 重写讨论**：“Why not rewrite ESLint in Rust?”由 nzakas 于 2026-12-03 发在 General 并置顶，当前标记为 Unanswered；这是关于是否用 Rust 重写 ESLint 的公开讨论入口，并非已确定的重写计划。
- 🛠️ **规则与配置问答**：Q&A 涉及 flat config 中按文件忽略预设、CSS 自定义规则编写、`no-useless-escape` 是否忽略正则字符类中的转义连字符、`no-unused-vars` 是否应让合法代码报错、`no-self-assign` 对解构默认值自赋值的检测，以及圈复杂度是否排除默认参数等规则行为问题。
- 🧪 **插件与兼容测试**：Show and tell 中出现了 `eslint-plugin-portable-paths`（跨平台文件和目录名校验）、`eslint-plugin-webhook-safety` 与 `eslint-plugin-bullmq`（针对生产环境 webhook 和队列缺陷的规则），以及 `eslint10-matrix`：用 54 个插件在 ESLint 9、10 和 nightly 上执行兼容性测试。
- 📈 **版本与迁移议题**：讨论列表还包含 ESLint v8 与 v9 的性能差异、`globals` 和 `eslint/js` 包解析失败，以及大型遗留代码库中规则采用的 baseline/回归模式等议题；这些均为社区提问或想法，页面未给出结论。

### [面向两台电脑的 WebGPU](https://wcandillon.dev/articles/webgpu-for-two-computers)

文章以 Dan Abramov 的“closures over the network”为类比，把 CPU 与 GPU 之间的总线视为两台联网计算机，探讨如何像 React Server Components 消除客户端/服务端边界那样，消除 GPU 编程中不必要的边界。作者虚构了以 JavaScript 为着色语言的 JSSL Prime 世界，提出用 `"use gpu"` 指令标记函数运行位置、用 JSX 表示留给下一个 pass 的潜在调用，并实现概念验证编译器 `Rétine`：把单个 TypeScript 程序编译到 CPU、GPU 和多个 compute pass，分别输出 JavaScript 与 WGSL。

- 🧠 **核心类比**：作者把 CPU/GPU 总线类比为客户端/服务端网络，受 Dan Abramov 2023 年“React from Another Dimension”和一年后“React for Two Computers”启发，主张只保留物理定律决定的边界，减少分布式 GPU 编程的认知负担。
- 🌐 **JSSL Prime 设定**：文章虚构 2003 年 Khronos Group 选择 JavaScript 作为默认着色语言 JSSL，并指出 GPU 程序有两个边界：CPU 与 GPU 之间，以及相邻 GPU pass 之间；示例用 `new ComputePipeline(draw)` 和 `pipeline.run(canvas)` 把 JavaScript 函数派发到 GPU。
- 🧩 **跨总线闭包**：`circle` 等函数一部分参数绑定 CPU，如 `{ center, radius }`，另一部分绑定 GPU，如 `pos`；`"use gpu"` 告知编译器代码在 GPU 执行，闭包必须序列化为带 `$closure` 标签和捕获值的数据，再在 GPU 上重建。
- 🔄 **跨 pass 闭包**：通过 defunctionalization，`Tile` 先过滤出触碰当前 tile 的 drawings，再返回 `<Drawings drawings={tiled} />`，把像素参数留给第二个 pass；JSX 在这里表示“写下调用而不立即执行”的潜在函数调用。
- ⚙️ **两个语法工具**：`"use gpu"` 回答函数在哪里运行，JSX 回答调用何时发生；这与 Dan 在客户端/服务端之间使用的 directive 和 tags 对应。文章引用 Whitehead 关于好记号法让大脑专注更高级问题的观点。
- 🚀 **Rétine 概念验证**：作者实现 `Rétine` 编译器，将单个 TypeScript 程序编译到 CPU、GPU 和任意数量的 compute pass；CPU 半部输出 JavaScript，每个 pass 输出 WGSL 模块，并依赖 `tsover` 的运算符重载让 TypeScript 中的 GPU 编程可行。
- 📦 **示例管线**：花朵示例用 `TILE=16` 的 tile pass 为每个 tile 过滤 drawings，类型为 `List<Drawing, 32>`，像素 pass 再绘制；CPU 每帧生成 150 个花瓣，按黄金角螺旋排布，由时间和 `PETALS` 控制展开，两种 aqua、一种 pink 的 ink 循环使用。
- 🛠️ **工程反思**：作者在 Redraw 中反复先处理 GPU、直接处理 Bézier 曲线；后来改为先写单体程序、在 CPU 逐层模拟 SIMD，再分布到 GPU，并发现缺少管理分布式程序复杂度的高层构造，于是写下本文并构建 Rétine 概念验证。

### [Patrick - 如果你的 SVG 能接受参数会怎样？](https://patrickbrosset.com/articles/2026-12-07-what-if-your-svg-could-take-arguments/)

文章介绍了 SVG 链接参数（link parameters）：让通过 `<img>` 或 CSS `background-image` 引用的外部 SVG 也能从外部接收 CSS 参数，并在 SVG 内部以环境变量参与样式计算，从而解决外部 SVG 无法随站点主题、状态或交互动态定制的问题。该能力由 `link-parameters` 属性、`url()` 的 `param()` 修饰符和 `#:~:param(...)` URL 片段三种机制组成，目前仍处于实验阶段，已在 Firefox Nightly、Chromium Canary 等推进支持，尚不适合生产使用。

- 🧪 **实验特性**：链接参数尚未正式发布：Firefox Nightly 早期支持逗号语法 `param(--icon-color, red)`，Chromium Canary 支持冒号语法 `param(--icon-color: red)`，WebKit 和 Edge/Chromium 仍在实现；可在 Chromium 的 `about:flags` 启用 `Experimental Web Platform features` 本地测试。
- 🧩 **三种传参机制**：`link-parameters` CSS 属性作用于 SVG 元素，如 `link-parameters: param(--color-1: red), param(--color-2: blue)`；`url()` 的 `param()` 修饰符用于 CSS 加载资源，如 `url("sprite.svg" param(--icon-color: red))`，多背景图时只作用于对应的一张；`#:~:param(...)` 片段用于 URL，如 `<img src="sprite.svg#:~:param(--icon-color: red)">`。传入参数在 SVG 内成为 CSS 环境变量。
- 🎨 **颜色主题**：外部 SVG 可通过 `env()` 读取 `--fill-color` 和 `--stroke-color` 等环境变量并设置默认值；页面用 `link-parameters` 覆盖后，同一个 SVG 文件可生成无限颜色组合，无需复制文件或内联 SVG。
- 📦 **精灵图参数化**：一个 240×144 的 SVG 可容纳 10×6 个 24×24 图标，并用 `<view id="icon" viewBox="0 0 24 24"/>` 定义单图标视图；内部将 `--icon-index` 限制在 0–53，计算列 `mod(index, 10)` 和行 `round(down, index/10, 1)`，再平移 `<g id="icons">` 到目标图标；外部用 `sprite.svg#icon` 加 `param(--icon-index: 14)` 选择图标，配合 `@property` 注册整数还可做动画。
- ⚡ **更多动态场景**：同一机制可传任意 CSS 可用参数，文章演示了天气图标（降雨/降雪及强度、云量）、四轴可变插画（树木密度、形状、昼夜、细节）以及滚动进度指示器；滚动 demo 未嵌入页面，需单独访问。
- 🛠️ **临时替代**：生产环境仍需谨慎；文章给出当前可用的近似方案：通过 SVG 尺寸传数据的 linked parameters workaround，以及用 CSS `mask` 处理纯色变化。
- ⚠️ **复杂度权衡**：链接参数让 SVG 可高度定制，但把大量逻辑放入 SVG 会增加文件体积，文章提醒在增强可配置性时权衡复杂度与体积。

### [将 CSS 选择器替换为属性选择器如何使移动端 INP 提升 20 – Performance @ Shopify](https://performance.shopify.com/blogs/blog/how-swapping-a-css-selector-for-an-attribute-improved-mobile-inp-by-20)

一家大型 Shopify 商店把移动筛选抽屉中一条会放大样式重算的 `:has()` 规则，改为由状态变更代码写入属性的方案后，集合页和搜索页的移动端 INP p75 分别下降 20% 和 23%。文章从该案例出发，解释 `:has()` 的锚点、条件与目标如何触发祖先遍历和子树重算，比较 Chromium、WebKit、Firefox 的失效处理差异，并给出测量方法和替代模式；核心结论是，性能问题不在于 CSS 或 JavaScript 本身，而在于每次状态变化触及的页面范围是否与变化规模匹配。

- 📦 **问题现场**：该商店集合页约 9,000 个元素，移动筛选抽屉点击约占移动交互的五分之一，其中 34% 超过 200 ms；p75 的 presentation delay 为 123 ms，而 processing 仅 42 ms，说明瓶颈在样式、布局和绘制而非 JavaScript。实验室中每次点击重算约 7,700/9,300 个元素，修复后仅 327 个，相差约 24 倍，而视觉上只是为了加粗一个标签页标题。
- 🧩 **核心机制**：`:has()` 规则可分锚点、条件和目标：条件中提到的 class、属性或状态变化时，浏览器会从变化元素向上重新检查锚点，并重设其目标，且不会先确认匹配结果是否真的翻转。成本由目标范围决定：锚点越大、规则越倾向样式化其内部元素，代价越高；尾部 `*` 会把目标扩大为“下面的一切”。案例中的 `.tab:has(.category-item.active) > .tab-header` 及其 `*` 选择器，叠加 `body:has(theme-drawer[open])` 等 body 锚点规则和 `innerHTML` 重渲染，放大了每次点击的重算范围。
- 🌐 **引擎差异**：三种引擎都按条件涉及的 class、属性或状态索引 `:has()` 规则，但后续处理不同。Chromium 会重新检查变化元素上方的所有 `:has()` 锚点，即使该锚点规则没有提到变化；它还把“样式化锚点内部”的规则目标放入一个按 `:has` 伪类而非规则键控的共享集合，任一尾部 `*` 可将其扩大为“一切”。WebKit 按规则形状处理，样式化内部时只在外层匹配祖先下重新匹配，无法限定表单场景时退回整个文档。Firefox 使用分离的依赖映射，并过滤 compound 未变化的情况，部分插入删除可由相邻兄弟接管。
- 🧪 **基准测量**：在 `main` 内放 20,000 个链接测 `main:has(.promo) .nav-link`，第二个 `.promo` 出现但匹配已为真时，Chromium 158、WebKit 27.2、Firefox 159 分别耗 10.3、26.6、23.4 ms；真正翻转时为 10.6、26.2、23.8 ms，说明三者都会重设目标而不先检查结果。改为 `main:has(.promo)` 只样式化锚点后降至 0.24、0.28、0.70 ms。只改变无关 class `d` 时，仅 Chromium 因页面上存在大规则而重算 20,000 个链接，约 10.3 ms，其余约 0。相同点击后一帧：Chromium 带 `:has()` 为 168 ms、修复后 6 ms；WebKit 均为 6 ms；Firefox 为 13 ms 和 14 ms。
- 📈 **线上收益**：部署前后各取 7 天且排除部署日：集合页 INP p75 从 360 ms 降至 288 ms，下降 20%；搜索页从 344 ms 降至 264 ms，下降 23%；抽屉点击的 presentation p75 从 123 ms 降至 75 ms，下降 39%；processing p75 从 42 ms 升至 57 ms，增加 15 ms。主要收益来自减少样式重算带来的 presentation delay。
- 🛠️ **修复路径**：按顺序判断：相邻元素能表达外观时用兄弟选择器，如 `input:checked + label`，零 JavaScript、零关系查询；平台已有更便宜的标准时优先使用，如 `:focus-within`、`:empty`、`details[open]`、`:checked`；状态变化代码本来就知道状态时，直接在同一个函数里把它写成祖先上的属性。最终上线的是 B2 方案：四行 `change` 处理器写入属性，不再使用 `:has()`，新增 JavaScript 为亚毫秒级，实测 processing 为 0 ms。
- 🧪 **交互实验**：笔记本 Chrome 158、6 倍 CPU 降速、每个 demo 取 10 次点击中位数：基线 A 每次重算约 4,750 个元素，点击中位数 144 ms，presentation 中位数 143 ms；修复 B 约 100 个元素，分别为 40 ms 和 39 ms。中端 Android 手机 Chrome 156、真实手指点击且不降速：A 为 88 ms 中位数，B 为 56 ms，差异全部落在 presentation delay。
- ✅ **实践清单**：优先让规则样式化锚点自身；锚点选包含条件与目标的最小元素；警惕 `body`、`html`、`main` 或页面包裹层等大锚点通过 `:has()` 样式化内部元素，必要时改写成 `body[data-menu-open] .card` 这类属性选择器；避免尾部 `*` 目标；别把 `.active`、`.selected`、`.open` 等通用状态类放进 `:has()` 条件；在 Chromium 中合并统计全局样式表里的 `:has()` 规则。用 DevTools Performance 的 Recalculate Style 切片看 Elements affected，Safari Timelines 和 Firefox Profiler 也能观察样式重算。
- ⚠️ **边界与限制**：这不是对 Chrome 的最终判决：Blink 自 2022 年起已有专门的 `:has()` 机制，包括按参数遍历限定、检查缓存和快速拒绝过滤，并在 2024 年继续修复失效处理，文章命中的缺口也出现在其自身 TODO 中，未来可能变便宜。小锚点上的局部 `:has()` 仍然合理，也不应把 `:has()` 一概替换为 JavaScript；关键是在无法由兄弟选择器或平台状态表达、且代码已经知道状态时，把状态写下来，并持续测量重算影响。

### [TypeScript 7.1 RC 发布公告 - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)

TypeScript 7.1 于 2026 年 12 月 4 日发布候选版本（RC），在 Beta 基础上补齐 API、内容映射器默认能力与性能改进，并加入环境模块导入属性、源码阶段导入、es2026 目标、新编译器 API、内容映射器、实验性 WebAssembly 支持等；该版本已功能完备，预计两周内稳定发布，对使用现代模块、单文件组件和工具链集成的用户影响较大。

- 🚀 **发布候选**：可通过 `npm install -D typescript@rc` 试用；RC 已功能完备，稳定版预计两周内发布，之后团队转向 TypeScript 7.2。
- 🧩 **环境模块导入属性**：允许在 ambient module 声明中写 `declare module '*' with { type: 'css' }`、`type: 'text'`、`type: 'bytes'`，按导入属性给出 `CSSStyleSheet`、`string`、`Uint8Array` 类型，并在缺少必需属性时报错；匹配不校验磁盘文件，这些声明不随内置库发布，建议库作者不要放入发布包，由终端项目自行声明。
- 🔄 **源码阶段导入**：支持 `import source SomeModule from './some-module'` 和动态 `import.source()`，返回 `AbstractModuleSource`（`lib.esnext.d.ts` 新全局类型），WASM 导入得到 `WebAssembly.Module` 并可传给 `WebAssembly.instantiate`；保留模块身份，可用于 `Map`/`Set` 和身份比较。需 `--module` 为 `esnext`、`nodenext` 或 `preserve`，并启用 `esnext` 的 `--lib`/`--target`；JavaScript 源码导入仍受环境限制。
- 📦 **es2026 目标**：`--target es2026` 和 `--lib es2026` 成为稳定选项，纳入 `Math.sumPrecise()`、`Iterator.concat()`、`JSON.rawJSON()`、`Error.isError()`、`Map`/`WeakMap` 的 `getOrInsert()` 与 `getOrInsertComputed()`、`Uint8Array` 的 Base64/Hex 方法、`Array.fromAsync()` 等；`--lib esnext` 还加入 `Promise.allKeyed`、`Promise.allSettledKeyed`、`Iterator.zip`、`Iterator.zipKeyed`、`Iterator.prototype.chunks/join/includes` 等提案方法。
- 🛠️ **新 API**：新 API 按入口拆分：`typescript/sync`、`typescript/async`、`typescript/fs`、`typescript/ast`、`typescript/ast/is`、`typescript/ast/factory`，另有实验性 `typescript/wasm`；`API` 与 `Program` 等对象为 `Disposable`，需用 `using` 或显式 `close()`/`dispose()` 释放，避免 Go 侧泄漏。
- 🧭 **快照与文件系统**：API 以 snapshot 建模项目状态，可通过 `api.createSnapshot` 创建、`snapshot.update()` 增量派生，`Program` 的 `id` 跨快照保留；文件系统 API 支持完整虚拟文件系统、挂载内置库、分层覆盖和从旧快照复用覆盖，`emitToString()` 可不写盘获取输出；文件监听需另做，创建/删除/修改通过 `fileNotifications` 提供。
- 🎨 **内容映射器**：Volar 核心模型成为一等能力：在 `tsconfig.json` 的 `contentMappers` 中按包和扩展名注册，为 `.vue` 等文件生成带映射的虚拟表示，提升嵌入 JS/TS 区域的诊断和工具支持；命令行需 `tsc --runExternalCode`，VS Code 需工作区信任和权限，可用 `js/ts.contentMappers.enabled` 关闭；已有 Astro、CSS Modules、Ember、MDX、Svelte、Vue 等实现或原型。
- ⚙️ **动态导入扩展重写开关**：新增 `--disableDynamicImportExtensionRewriting`，在启用 `--rewriteRelativeImportExtensions` 时不再为非字面量 `import()`/`require()` 生成重写扩展名的运行时辅助函数；用于内容映射器同时指定 `outputExtensions` 和 `include` 等易冲突场景，启用后由开发者或工具负责写入正确路径并保证运行时解析。
- 🌐 **实验性 WASM**：发布实验性 `wasip1/wasm` 支持，包 `@typescript/typescript-wasip1-wasm` 内含 `lib/tsc.wasm`；可作为库通过 `instantiateWasm` 实例化以访问 API，也可在 wasmtime、wasmer、wazero 等 WASI 运行时中运行 `tsc` CLI 或 LSP，并支持浏览器、VS Code Web 和 TypeScript Playground 场景。
- ⚡ **性能优化**：7.1 加入大量内存与速度优化；官方在 4 个类型检查线程和 `--noEmit` 下对比 TypeScript 7：mui-docs 从 19.1s 降至 8.77s（2.2x，时间减少 54.2%），vscode 从 19.4s 降至 14.9s（1.3x，减少 23.0%）；内存方面 mui-docs 从 7043 MiB 降至 3580 MiB（49.2%），vscode 从 8401 MiB 降至 6162 MiB（26.6%）。
- ⚠️ **分发类型参数更严格**：对分布式条件类型中的类型参数检查更严格：分支内的 `T` 视为原类型参数的子类型，不再与原约束下的其他类型参数自动兼容；如 `Issue<A extends number, B extends A>` 的 false 分支写 `Show<A, B>` 会报 `B` 不满足 `A` 约束，可能需要移除不必要约束或增加条件检查。

### [博客 | pnpm](https://pnpm.io/blog?type=releases)

pnpm 在 2026-11-17 至 2026-12-09 期间发布 11.29.0 与 12.22.0–12.29.0，重点加入按过滤器安装、Rust crate 与来自发布方的命令行工具安装、审计和配置能力，并把多项安全修复、pnpm 13 弃用警告及平台变体移除等破坏性调整带入版本；其中 12.22.0 还修复了 registry 变更后可能绕过 minimumReleaseAge 和 trustPolicy 检查的问题。

- 🚀 **过滤安装**：`pnpm 12.29.0` 的 `pnpm install --filter` 只安装选定依赖，并让 pnpm 构建的 crate 遵循 `minimumReleaseAge`；同时构建 `crate:` 开发依赖的可执行文件，并把 `rustup` 加入工具依赖。
- 🛠️ **工具安装协议**：`12.28.0` 起可全局安装 `aqua:` 和 `gh-release:` 工具；`12.27.0` 新增 `gh-release:` 协议，可从任意 GitHub 仓库的 release 安装命令行工具并扩展 `aqua:` 工具格式；`12.26.0` 支持从发布方 release 安装 `jq`、GitHub CLI 等命令行工具。
- ⚡ **安装进度与弃用提示**：`12.28.0` 在解析 peer dependencies 时显示进度，并警告 pnpm 13 将不再读取的设置；`12.24.0` 把安装警告移入 `Done in` 上方的 checks footer；`12.23.0` 把弃用警告移入安装摘要。
- 🛡️ **安全修复**：`12.28.0` 修复构造 JSON 触发的栈溢出；`12.27.0` 修复 pnpm 内置 node-gyp 的安全问题；`12.26.0` 带多项安全修复，并让脚本使用绝对路径 `/bin/sh`、让 `pnpm view` 去除 registry 元数据中的控制字符；`12.25.0`、`12.24.0`、`12.23.0` 和 `11.29.0` 也包含安全修复。
- 🧩 **Rust crate 与打包**：`12.25.0` 支持 `pnpm add -g crate:<name>` 和 `pnx crate:<name>` 构建并运行 Rust crate；`pnpm pack` 接受包规格；`pnpm patch-commit` 记录二进制文件变更。
- ⚙️ **配置与命令**：`12.25.0` 为 `pnpm config set` 增加点号键；`12.23.0` 新增 `pnpm edit`、`pnpm catalog migrate`、`pnpm link --hard`；`12.22.0` 在全局 `config.yaml` 新增 `globalPackagesConfig` 段，用于仅对全局包生效的设置。
- 📊 **审计与列表**：`12.24.0` 新增 `pnpm audit deprecations` 和 `pnpm audit engines`；`12.22.0` 新增 `pnpm why --ranges`，并让 `pnpm list --recursive` 按依赖顺序列出 workspace 项目。
- 🎯 **全局安装与授权**：`12.24.0` 的全局安装可链接已批准的 agent skills；`pnpm approve <pkg>` 不再为没有待处理请求的包授予全部权限。
- ⚠️ **平台变体移除**：`12.23.0` 移除平台变体，发布这类变体的包需要迁移到 `optionalDependencies`。
- 🔑 **认证与依赖源安全**：`12.23.0` 和 `11.29.0` 不再从配置文件读取 `otp`，registry 凭证仅通过 HTTPS 发送；`11.29.0` 拒绝 registry 包声明的本地文件系统依赖，新增 `--minimum-release-age` 选项，并在无 TTY 时重建不兼容的 `node_modules`。
- 🔍 **registry 检查修复**：`12.22.0` 修复默认或作用域 registry 变更后，`pnpm install` 可能跳过对新 registry 的 `minimumReleaseAge` 和 `trustPolicy` 检查的问题。
- 🧪 **依赖校验**：`12.25.0` 拒绝 `package.json` 的 `name` 无效的 tarball、git 或目录依赖，并在 Unix 上相对已验证的目录句柄打开 store 锁文件；`12.24.0` 按 npm 方式读取每个包 tarball 或拒绝。
- 💻 **跨平台构建**：`12.27.0` 让 Windows 命令获得 Cargo 和 rustc 可运行的 `.exe`；`12.26.0` 为 lockfile 覆盖范围和本地下载新增独立的 `supportedArchitectures` 列表，并为面向其他 runtime 的构建新增 `sideEffectsCache.key`。

### [发布 v5.0.0 · honojs/hono · GitHub](https://github.com/honojs/hono/releases/tag/v5.0.0)

Hono 发布 v5.0.0 大版本，包体积约为 v4 的一半，转为 ESM only 并将运行时适配器拆到 @hono/* 包；同时新增 hono/handler 与 defineHandler()、Hono JSX Signals，以及 Hono CLI 1.0、模板和 skills 等 agent-first 工具。该版本包含破坏性变更，升级前需阅读迁移指南；v4 进入仅安全修复维护期至 2027 年 4 月底。

- 🚀 **大版本发布**：Hono v5.0.0 是 major release，包含破坏性变更，升级前需阅读 Migration Guide；v4 仅接收安全修复至 2027 年 4 月底并从 v4 分支发布，新功能和其他修复进入 v5。
- 📦 **体积减半**：hono 包体积约为 v4 一半：v4.13.23 到 v5.0.0 安装体积 1.32 MB 降至 0.71 MB（-46%），文件数 577 降至 318（-45%），tarball 251 KB 降至 172 KB（-32%）；原因是移除 CommonJS 构建、运行时适配器拆包以及发布 .js 不再带 JSDoc。
- 🔄 **ESM only**：hono 仅发布 ESM，移除 CommonJS 构建；Node.js 需 22.12 或更高版本，require('hono') 仍可用；TypeScript 需将 moduleResolution 设为 bundler、node16 或 nodenext，module 若已为 es2015 或更高则无需调整。
- 🧩 **适配器拆包**：运行时适配器不再内置，迁移到独立 @hono/* 包，如 @hono/bun、@hono/aws-lambda、@hono/deno、@hono/vercel 等，并可与 Hono v4.13.9 及以上配合；hono/cloudflare-pages 被移除且无替代，可改用 Cloudflare Workers 静态资源，hono/adapter 的 env() 和 getRuntimeKey() 仍留在 hono。
- 🛠️ **统一 handler**：新增 hono/handler 入口，提供 defineHandler()、defineMiddleware() 和 composeHandlers()；defineHandler() 可在 app 外定义处理器，返回对象作为 JSON、字符串或 JSX 作为 HTML，composeHandlers() 可将中间件与处理器组合。
- ✅ **校验处理器**：defineHandler() 可接收 Standard Schema 选项，一次校验 param、query、json、form、header、cookie、body 及 response，兼容 Zod、Valibot、ArkType 且不新增依赖；请求校验失败返回 400，返回值不符合 response 返回 500，校验后的值作为第二个参数传入；handler.respondWith() 可让同一处理器返回数据或页面，该 API 在 v5 仍为实验性。
- 🔗 **Void 互通**：defineHandler() 和 defineMiddleware() 的形状与 Void 相同，处理器可在 Hono 与 Void 间移动，只需改变导入来源；校验写法不同：Void 使用 defineHandler.withValidator({ body, query, params })，Hono 使用 defineHandler({ json, query, param })。
- ⚡ **JSX Signals**：hono/jsx/signal 为 Hono JSX 增加 signal、computed、effect、batch、untracked；把 signal 作为子节点或属性传入时，hono/jsx/dom 只更新对应文本或属性而不重新渲染组件，比 hooks 更轻量；HonoX islands 可共享组件外创建的 signal，但服务端会忽略对共享 signal 的写入，只应在浏览器写入；Signals 在 v5 为实验性。
- 💻 **Hono CLI 1.0**：Hono CLI 1.0 面向编码 agent，可直接加载 Hono app 而无需启动服务器，所有命令输出 JSON；npx @hono/cli agent-init 会把 @hono/cli 加入项目并将用法写入 AGENTS.md；提供 request、batch（支持 expect 和跨步骤 cookie）、routes、snapshot、diff、browse、init、agent-init 等命令，Cloudflare Workers 下 c.env 暴露 KV、D1、R2 等本地绑定。
- 🎯 **Agent 工具链**：create-hono 0.20 可创建 Hono v5 项目，每个模板带 AGENTS.md，指导 agent 使用 Hono CLI 而非启动 dev server；honojs/skills 提供 hono、hono-jsx、hono-void 三个 skill，可通过 npx skills add honojs/skills 安装。
- 📈 **Agent DX 数据**：在 Cloudflare Workers 的 create-hono 项目中让 agent 添加端点：无 Hono CLI 时 15/15 次启动 dev server，部分运行未结束；有 CLI 和 skill 时 0/15 次启动服务器且全部通过。无 CLI 时 24/44 次用 pkill -f vite 等停止其他项目 dev server，有 CLI 时 0/84 次；同一应用用 Hono 比不用框架少写 30–40% 代码、少用 15–30% tokens。官方也说明 CLI 不会让所有任务更快，但能让 agent 检查工作并避免破坏机器上的其他东西。
- 🛡️ **更安全默认值**：c.req.json() 返回 unknown 而非 any；无 key 的 c.req.query() 和 c.req.queries() 可能返回 undefined；c.json() 对 undefined 等不可 JSON 序列化值抛出 TypeError，与 Response.json() 一致；处理器或中间件抛出的非 Error 值现在进入 onError；签名 cookie 将 cookie 名纳入签名，v4 签发的 cookie 在 v5 验证失败，应用需重新设置。
- 🧭 **路由通配符**：所有路由器的通配符匹配行为统一，修复 RegExpRouter 和 TrieRouter 的多个边界情况；段末的 * 是通配符且可匹配空内容，段中间的 *（如 /x*y）不是通配符；通配符后紧跟可选参数（如 /files/*/:name?）不再支持。
- 🌐 **运行时与类型**：新增 Ant 运行时适配器 @hono/ant；Cloudflare Workers 上 c.executionCtx.access 已有类型，适用于经 Cloudflare Access 认证的请求。
- ⚠️ **移除废弃 API**：app.fire()、app.mount()、req.matchedRoutes、req.routePath 等废弃 API 被移除，Migration Guide 提供完整列表和替代方案。

### [ArkType 3.0 发布公告 · ArkType](https://arktype.io/docs/blog/3.0)

ArkType 3.0 正式发布，核心变化是引入 @ark/aot 预编译：构建时把每个 Type 转为只依赖 arktype/runtime 的独立校验器，定义与推断类型保持不变，并力争在验证速度、启动时间和体积上同时领先。发布同时提供从 Zod 的智能体迁移流程、Standard Schema/JSON Schema 兼容、构建期集合论优化和 codec 等增强；代价是需要构建步骤，纯运行时定义和完整 Type API 需通过 runtime island 或 runtime 设为 arktype 的构建来保留。

- 🚀 **正式发布**：ArkType 3.0 已 GA，主打 TypeScript 校验器在速度、体积和启动时间三项上兼得；原有 type() 运行时解析继续保留，预编译成为新的优化路径。
- ⚡ **预编译性能**：通过 @ark/aot/unplugin 接入 Vite、Rollup、Rolldown、webpack、Rspack、esbuild、Bun、Farm 和 Vitest；预编译后调用点不变。官方基准称在 32 个场景中全部快于 Zod 4，中位 15 倍，也全部快于 z.compile，中位 5.3 倍。
- 🧩 **构建期集合论**：Type 被归一化为约束集合，构建期自动判别联合、消除冗余检查；矛盾定义如 { id: string } 与 { id: number } 相交会抛 ParseError 并阻断构建。Scopes、Modules、Generics、循环 Type、match 和 type.fn 均可预编译。
- 🔄 **Zod 迁移**：运行 npx skills add arktypeio/arktype 后让智能体执行迁移提示词；智能体就地转换 schema，跑 typecheck 和测试，并对测试未覆盖的 schema 用相同输入对照 Zod 原版，依赖只接受 Zod 时保留 Zod 并提示。
- ✅ **消息与库兼容**：用户写的 message 原样显示且不带路径，summary 在日志中补路径；Type 是 Standard Schema 并自行生成 JSON Schema，tRPC、TanStack Form、@t3-oss/env、react-hook-form、AI SDK v6 和 MCP SDK v2 可按原调用接入。
- 🌐 **渐进迁移**：Zod schema 可嵌套在 ArkType 定义中，支持逐文件迁移；fromJsonSchema 可读取 Zod 4.2+ 或 JSON Schema，.extends() 可在 CI 判断新 schema 是否向后兼容。注意从 Zod 读取的是其写出的 JSON Schema，会遗漏 refinements 和 transforms。
- 🧩 **codec 与 encode**：codec 将 morph 与逆变换配对，Type.encode 可递归反转嵌套 morph；string.date.iso.parse 等解析关键字可编码回字符串，codec 同样可预编译。
- 🛠️ **成本与限制**：预编译需要插件和额外构建时间；仅运行时可知的定义会使独立构建失败，需保留为 runtime island 或使用 runtime 设为 arktype 的构建；独立校验器不支持运行时组合、内省和 locale。未用插件时动态 ArkType 为 98.1 kB gzipped，高于 2.2.9 的 47.8 kB。
- 📊 **基准数据**：预编译版在 4 个启动基准应用上从 import 到首次校验的指令数均少于所列库至少 23.8%；体积平均 1.19 kB gzipped，比 Typia 的 1.52 kB 低 21.7%；验证平均 658 CPU 指令，比 Typia 的 2,097 低 68.6%。
- 📚 **其他更新**：number 默认拒绝 Infinity；新增 en/de locale、errors first/none、mutatesInput；动态 Type 比 2.2 快约 10 倍；新增 !=、范围合并、@ 元数据键、string.nonblank、string.url.http 和 ambient scope；编辑器支持扩展到 JetBrains、Neovim 和 Helix。

### [Valibot v1.6：更快的 TypeScript 检查与更可靠的验证 | Valibot](https://valibot.dev/blog/valibot-v1.6-release-notes/)

Valibot v1.6 于 2026 年 12 月 4 日发布，重点降低大型对象 schema 的 TypeScript 类型检查成本、提升对象与校验位相关验证的运行时性能，并新增 `trimmed`/`nonTrimmed` 空白检查，同时收紧 `uuid`、`isbn`、`base64`、`ip`/`ipv6` 等格式校验，修复缓存、异步 schema、字符串转换和错误路径处理问题。

- 🚀 **发布与升级**：Valibot v1.6 发布，可通过 `npm install valibot@1.6.0` 升级，现有 schema 定义无需改动；但更严格的 `uuid` 可能影响测试或种子数据中形似 UUID 的 ID，如 `11111111-1111-1111-1111-111111111111`，需要时改用 `regex` 自定义模式。
- 🧩 **类型检查提速**：为 schema、validation、transformation、issue 和 Standard Schema 等核心接口加入 `in`/`out` 型变标注，让 TypeScript 直接获知类型使用方向，减少额外类型比较；Valibot 已要求 TypeScript 5 以上。
- ⚙️ **对象类型简化**：简化 `pick`/`omit` 等类型，不再对照 `object`、`looseObject`、`strictObject`、`objectWithRest` 的完整定义，只读取所需属性；对象 entries、optional keys、readonly values、variant schema 也做类似优化，无可选键对象跳过内部步骤，常用 schema 的 `InferInput`/`InferOutput` 不变。
- ⚡ **运行时提速**：对象验证对每个键的存在性检查从两次降为一次并复用结果；`isbn`、`creditCard`、`imei` 校验位计算改为直接从字符串读取数字，不再创建中间数组，适合请求、表单和 API 响应等高频验证场景。
- 🎨 **空白动作**：新增 `trimmed` 和 `nonTrimmed`：前者拒绝首尾有空白字符的字符串，字符规则与 JS `trim()` 一致，包括制表符、换行和不换行空格；后者拒绝首尾无空白字符的字符串。`trimmed` 与 `trim` 的区别是拒绝而非修改原值，适合密码、API key 等不应被改写的输入。
- 🛡️ **UUID 校验**：`uuid` 按 RFC 9562 校验版本位和变体位，无效版本或变体的值不再通过；全零 Nil UUID 和全 `f` Max UUID 仍被接受。
- 🛡️ **格式收紧**：`isbn` 对 13 位 ISBN 额外校验前缀必须为 978 或 979；`base64` 以及 `ip`/`ipv6` 的 zone ID 校验拒绝凯尔文符号等异常 Unicode 字符；这些修复会让部分 v1.5.0 可通过的值失败。
- ✅ **接受范围**：`hexadecimal` 接受大写前缀 `0X`/`0H`（如 `0X1F`），`octal` 接受大写前缀 `0O`（如 `0O17`），`creditCard` 接受前缀 644–649 的 Discover 卡。
- 🐛 **修复缓存与 schema**：修复 `base64`/`jwsCompact` 在 V8 处理超长字符串时的 `RangeError`；`cache`/`cacheAsync` 对字符串输入转义以避免与配置值生成相同键；`pick`/`omit` 用于带异步 rest schema 的 `objectWithRestAsync` 时不再返回 `never`；`checkItems`/`checkItemsAsync` 在启用 `abortEarly` 时遇到首个无效项即停止。
- 🔧 **字符串与路径**：`toCamelCase`、`toKebabCase`、`toPascalCase`、`toSnakeCase` 修正对由两个字符表示的罕见字母的词边界识别；`getDotPath` 和 `flatten` 保留空字符串对象键，避免错误指向错误字段。
- 📦 **弃用类型**：弃用未使用的 `OptionalEntrySchema` 和 `OptionalEntrySchemaAsync` 类型。
