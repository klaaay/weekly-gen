# [Top 10 things AI gets wrong in web development](https://reactdigest.net/newsletters/2420-top-10-things-ai-gets-wrong-in-web-development)

### [React Digest：电子邮件通讯](https://reactdigest.net/)

`React Digest` 是面向 React 开发者的每周精选邮件周刊，由 Bonobo Press 运营，版权标注为 2013-2026。该页面是它的订阅推广页，核心内容是向读者介绍这份周刊。它每周发送一封邮件，人工挑选文章并配简短摘要，帮助前端工程师节省筛选内容的时间；页面同时展示已有超过 21,108 名前端软件工程师订阅，并附有读者评价作为社会证明。

- 📚 **周刊形态**：每周一封邮件，手工挑选 React 相关文章，并为每篇附上简短摘要，让读者能快速判断是否值得深入阅读。
- 📈 **订阅规模**：页面显示已有超过 21,108 名前端软件工程师订阅，并把这一数字作为主要的社会证明。
- 💡 **核心价值**：定位是帮读者节省寻找优质内容的时间，并承诺每周都能学到新东西，面向需要持续跟进 React 生态的前端开发者。
- 💬 **读者反馈**：页面引用读者评价，称周刊一贯保持高质量和实用文章，并提到关于 React 并发模式（concurrent mode）的文章收获很大，反映出读者关注生态持续演进。
- 🏢 **运营与合规**：由 Bonobo Press 运营，版权区间为 2013-2026，页面底部提供 Newsletter、Privacy、Advertise 等入口，表单中含供机器人忽略的隐藏字段。

### [AI 在 Web 开发中常犯的 10 个错误 | 博客 | Chrome for Developers](https://developer.chrome.com/blog/top-10-things-ai-gets-wrong-in-web-dev)

Chrome for Developers 于 2026 年 11 月 11 日宣布 Modern Web Guidance 1.0 稳定发布，它把 Web 平台专业知识、最佳实践和浏览器兼容性数据作为 skills 注入 AI 编码代理；官方评估显示，未引导代理平均仅通过约 50% 的检查，引导后约 90%，文章据此列出无障碍、用户体验、性能和安全方面 AI 最常出错的 10 类问题，并提供安装与反馈入口。

- 🚀 **正式发布**：Modern Web Guidance 发布 1.0 稳定版，目标是让使用 AI 编码代理的开发者充分利用现代 Web 平台能力；可通过 `npx modern-web-guidance@latest install` 安装，或在代理的插件市场搜索安装。
- 🧪 **评估机制**：每个 guide 定义一组 expectations，评估套件用同一 prompt 分别运行安装与未安装 Modern Web Guidance 的代理，并按 expectations 检查输出；未引导代理平均通过约 50%，引导代理约 90%，完整检查项和模型得分可在 eval dashboard 查看。
- ♿ **焦点与 inert**：常见错误包括打开新视图不把焦点移入、返回时不恢复到触发元素；自定义 modal 依赖 JS tab trap 和 `aria-modal="true"` 而不用 `<dialog>` 或 `inert`；工具栏或方向网格每个项都成为 tab stop 而不用 roving `tabindex`；`:focus-visible` 轮廓与相邻背景对比度不足 3:1。
- ♿ **减少动态效果**：AI 常在新特性中漏掉 `prefers-reduced-motion`，例如根元素无条件设置 `scroll-behavior:smooth`、滚动驱动动画不做检查、轮播只移除 transition 时长而未移除 transform、对 `*` 统一重置为 `0.01ms` 导致必要状态过渡也被清除、跨文档视图过渡未把 `@view-transition` 置于减少动态效果检查之下。
- 📝 **表单与自动填充**：常见问题是用 JavaScript blur 验证重新实现 `:user-invalid`、`aria-invalid` 与可见错误不同步、用会消失的 placeholder 显示格式而非持久 hint 加 `aria-describedby`、把格式提示放在 input 下方而被移动键盘或自动填充弹层遮挡、`:autofill` 只改边框颜色而没有非颜色且不引发布局偏移的提示如 inset `box-shadow`。
- 🔄 **触摸手势**：模型常用 `pointermove` 或 `touchmove` 手写 swipe，而非用 CSS Scroll Snap 让浏览器在主线程外处理手势物理；tab swipe 漏 `overscroll-behavior-x:none` 可能触发浏览器前进或后退；swipe 进度在主线程 JS 回调计算而非用 scroll-driven animations；基于滚动的 swipe-action 面板未正确支持键盘焦点。
- 💬 **对话框与弹出层**：常见错误是手写 `position:fixed` overlay 和 click-outside 处理轻关闭而不用 `popover`；用 transition class 配合 `requestAnimationFrame()`、`transitionend` 和 `setTimeout()` 做进出动画而不用 `@starting-style` 与 `transition-behavior`；用 `<html>` 的 `overflow:hidden` 锁滚动而不用 `<dialog>` 限制 overscroll；用 `popstate` 检测 Android 返回关闭 modal 而不用 `<dialog>` 的原生返回关闭。
- 🎨 **深色模式**：未在 head 中声明 `<meta name="color-scheme" content="light dark">` 会让深色模式用户在外部样式加载时看到白屏闪烁；未设置 `color-scheme` 会使原生滚动条和表单控件停留在浅色；定义主题自适应颜色时忽略 `light-dark()`；只提供二元切换并写入 `localStorage` 而无回到系统默认选项；缺少 `storage` 事件监听导致多标签不同步。
- ⚡ **运行时响应**：模型常自定义 `setTimeout()` 队列处理后台或低优先级任务，而不用 `scheduler.postTask()` 或 `scheduler.yield()`；复杂布局如密集数据网格不用 `content-visibility:auto` 与 `contain-intrinsic-size`，交互后触发整页 reflow；SPA 非活动视图用 `display:none` 或销毁而不用 `content-visibility:hidden` 配合 `inert`，丢失缓存渲染状态；离屏 canvas 动画用 Intersection Observer 而非 `contentvisibilityautostatechange`；滚动提示用 scroll 事件而非 CSS scroll-state queries。
- 📊 **布局偏移**：除 `<img>` 外，模型常漏掉 `<video>` 的显式 width 和 height，导致未加载播放器默认 300×150 并在元数据加载后偏移；web 字体与系统回退字体配对时不用 `font-size-adjust` 导致可见重排；hero 和全屏布局用静态 `vh` 而非 `dvh` 或 `svh`，移动浏览器工具栏伸缩时内容跳动；用 `opacity:0` 或 `visibility:hidden` 加数秒 timeout 做客户端 A/B 测试而非 `blocking="render"`；跨文档视图过渡未用 `rel="expect"` 与 `blocking="render"` 等待首屏关键标记解析。
- 🛡️ **DOM XSS 与消毒**：模型很少主动加 CSP 或跨源隔离头；即使提示安全，未引导模型仍失败超过半数安全检查；常见错误是手写 DOMParser allowlist sanitizer 作为 `setHTML()` fallback 或放在 Trusted Types policy 中，而不用 DOMPurify；每页 eager bundle DOMPurify 而不用原生 `setHTML()` 并在不支持时懒加载 fallback；注册 `(input) => input` 这类宽松透传 Trusted Types policy；静态页用 host-allowlist 的 `script-src 'self'` 而不用 SHA-256 hash 锁内联脚本；nonce 型 `script-src` 漏 `'strict-dynamic'` 和 `'report-sample'`。
- 🔑 **Passkey 与 WebAuthn**：实现 passkey 时，模型常手写 `atob()` 或 `btoa()` 做 Base64URL 转换，而不用 `parseCreationOptionsFromJSON()`、`parseRequestOptionsFromJSON()` 和 `credential.toJSON()`；登录时服务器报告未知 credential ID 却漏 `PublicKeyCredential.signalUnknownCredential()`；渲染创建或管理 UI 前漏 `PublicKeyCredential.getClientCapabilities()`；启动 step-up 重新认证请求时漏 `AbortController` 和 `AbortSignal`；继续使用旧 `mediation:"immediate"` 而非 `uiMode:"immediate"`。

### [我们如何利用 AI 让 Next.js 更安全 | Next.js](https://nextjs.org/blog/how-were-using-ai-to-make-nextjs-more-secure)

Next.js 团队回顾 2024—2026 年安全公告从 6 条、14 条增至 51 条的现象，指出 AI 降低了发现和利用历史边缘漏洞的成本，其中 70% 涉及至少一年前的代码、43% 涉及三年以上的代码，部分严重问题来自图像优化等上游依赖；团队通过漏洞赏金、AI 安全机器人、Trail of Bits 审计、每月安全发布、PR 对抗性安全审查、Adapters 服务边界和依赖替换等措施修复旧漏洞并阻止新漏洞，同时在 Next.js 16.4 中加入版本漏洞提示和面向编码代理的升级命令。

- 🐛 **公告增长**：2024 年 6 条、2025 年 14 条、2026 年截至文章发布 51 条；增长主要因为 AI 让发现和利用旧边缘漏洞变便宜，并非框架突然变差，70% 的漏洞位于至少一年前的代码，43% 位于三年以上的代码。
- 🎯 **漏洞赏金**：漏洞赏金计划向发现新漏洞的研究者付费，目标是让私下报告比自行利用更有利可图；过去几年许多公告源自赏金报告。
- 🧠 **AI 安全机器人**：团队用 Eve 开发内部安全机器人，用于发现漏洞、分诊报告、构建复现、确认严重性并分析修复是否完整，帮助处理远高于以往的入站报告量。
- 🔍 **外部审计**：聘请独立安全公司 Trail of Bits 对 Next.js 做人工安全审计，发现其他来源遗漏的问题，补足旧代码库的安全工作。
- 🗓️ **月度安全发布**：建立新的安全发布计划，约每月发布一次并提前公告，便于用户安排升级，也让托管商在细节公开前部署防护。
- 🛡️ **PR 对抗审查**：与 Vercel Agent 团队合作 Security Review 功能，每个 Next.js PR 都由代理按自定义安全准则以攻击者视角审查；审查由 GitHub push 事件触发，已拦截通过代码审查、CI 全绿且即将合并的 PR 中的问题。
- 🧩 **服务边界**：用 Adapters 明确 Next.js 应用应如何被托管商服务，规范 Next.js 与代理路由层、CDN、各类 JavaScript 运行时之间的接缝，减少层间不一致导致的绕过；随着 Adapters 成熟和采用，这类漏洞应消失。
- 📦 **替换脆弱依赖**：今年修复的严重问题中不少不在 Next.js 代码库本身，而来自图像优化等第三方依赖；这些库能力广、兼容性目标大且接触不可信输入；团队采用浏览器已在用的内存安全编解码器，并用 AI 加速集成原型和沙箱层迭代，后续会分享进展。
- 💻 **开发期漏洞提示**：从 Next.js 16.4 起，`next dev` 和 `next build` 会提示当前版本是否受已知漏洞影响；开发时 Next.js DevTools 还显示 Vulnerability Insight，并提供可复制到编码代理的提示。
- ⚡ **代理升级**：可运行 `npx next@canary upgrade --agent`，它会对照安全公告选择最新安全版本，并停留在有修复的最旧主版本内以避免仅为补丁做重大升级；随后把升级交给编码代理，附带迁移指南并验证应用仍可工作。

### [React Flow 13 - xyflow](https://xyflow.com/blog/react-flow-13-major-release)

React Flow 于 2026 年 11 月 16 日发布两年来的下一个大版本 13。起因是升级到 Zustand 5 以解决 Vite 8 和现代构建环境问题，最终演变为以性能为核心的更新，同时改善 ESM/React 18 支持、父子节点分组和样式主题等开发者体验；官方称其 npm 月下载量已从 2024 年的 100 万增长到本月预计超过 6000 万，约占 React 下载量的 6–8%。

- 🚀 **正式发布**：React Flow 13 于 2026 年 11 月 16 日发布，迁移指南已提供；大版本主要动机是升级到 Zustand 5，以解决 Vite 8 和现代构建环境的问题，并由此扩展为一次大规模性能更新。
- 📈 **下载增长**：官方称 React Flow 的 npm 月下载量从 2024 年的 100 万增长到本月预计超过 6000 万，约占 React 自身下载量的 6–8%；Google Stitch、Figma Weave、database.build 等项目在使用。
- ⚡ **性能优化**：React Flow 仍使用 DOM 渲染节点而非 canvas 或 SVG，以支持任意 React 自定义节点，但大型流程的 DOM 成本较高；13 版针对大型、复杂流程减少不必要的重渲染。
- 🧩 **状态与订阅**：内部状态从单一 store 拆分，`useStore` 被多个专用 hook 替代，可分别订阅 options、nodes、edges、selections、connections；新增 `useNode` 和 `useEdge`，让组件只订阅自己关心的节点或边。
- 🛠️ **构建与调试**：停止发布 UMD bundle，转向 ESM；最低要求 React 18，以利用 React Compiler 获得优化；包内包含 `src/` 目录和 source maps，编辑器的 Go to definition 可直接跳到 API 源码。
- 🔗 **父子节点**：父节点不再必须出现在子节点之前，动态分组更方便；`useReactFlow` 新增 `changeParentNode` 工具，会更新新父节点边界以包含新子节点，适合画布和设计工具。
- 🎨 **主题样式**：自动检测深色和浅色模式并应用相应样式；样式改为分层，可指定某些样式何时生效；新增 `xy-theme.css`，通过 `@xyflow/react/xy-theme.css` 引入。
- 🌐 **生态动态**：Vue Flow 加入 xyflow 并发布 Vue Flow 2；Strudel Flow 2 发布；Pro 内容迁至 reactflow.dev，新增自由绘制、基于 libavoid 的边路由和 AI 工作流构建器模板等 Pro Examples。

### [React 19.3 让 View Transitions 进入稳定版，但 setState 依然不会触发动画。—— Esteban Trillo](https://devtrillo.com/writing/react-19-3-view-transitions/)

React 19.3 将 `<ViewTransition>`、`addTransitionType` 等 API 转为稳定后，作者用 `react@19.3.1` 在 Chromium 中验证了视图过渡的触发条件、共享元素、Suspense、Fragment refs 和 `browser()`，并指出普通 `setState` 不会触发动画、必须置于 `startTransition` 中，同时记录了 Next.js 内置版本、浏览器兼容性与上线前注意事项。

- 🚀 **正式稳定**：React 19.3 将 `<ViewTransition>` 和 `addTransitionType` 转为稳定，并加入 `<Fragment>` ref 与 `react-dom` 的 `browser()`；实验基于 `react@19.3.1`、`react-dom@19.3.1`，19.3.1 相对 19.3.0 只改 Server Components 传输，相关 API 行为一致。
- ⚙️ **触发条件**：`<ViewTransition>` 只在 Transition、`<Suspense>` 揭示或 `useDeferredValue` 更新中激活；普通 `setState` 会直接渲染新内容而不动画且无警告，最小修复是用 `startTransition(() => setState(...))` 包裹状态更新。
- 🧩 **过渡类型**：过渡按树变化分为 `enter`、`exit`、`update`、`share`，默认交叉淡入淡出；可用同名 props 指定 `auto`、`none` 或 CSS View Transition Class，并搭配 `onEnter`、`onExit`、`onShare`、`onUpdate`，每次过渡仅一个事件触发且 `onShare` 优先。`enter`/`exit` 要求 `<ViewTransition>` 位于挂载子树中任何 DOM 节点之前，同一 `name` 同时只能有一个已挂载实例。
- 🔗 **共享元素**：列表缩略图与详情大图使用相同 `name`，就能在 Transition 中让浏览器执行 `::view-transition-group(...)` 的移动缩放；`addTransitionType` 添加的类型会传入 enter/exit 等 props，可用 `{ next: 'from-right', previous: 'from-left', default: 'none' }` 控制方向，也可在 CSS 中用 `:active-view-transition-type(next)`。本质仍是两张快照间的图像变换，内部元素不会像布局动画库那样独立动画。
- ⚡ **Suspense 过渡**：推荐用 `update` 设为 `auto`、`default` 设为 `none` 的 `<ViewTransition>` 包住 `<Suspense>`：fallback 立即出现且不动画，fallback 切到内容时交叉淡入淡出，未挂起的子节点即时更新；实验中数据 800ms 后返回，`onUpdate` 只触发一次。
- 📦 **Fragment ref**：`<Fragment ref={ref}>` 返回 `FragmentInstance`，提供 `addEventListener`、`observeUsing`、`focus`、`focusLast`、`getClientRects`、`scrollIntoView` 等方法且不增加 DOM 节点；简写 `<></>` 不能带 ref。事件、观察器和 rect 只作用于第一层宿主子节点，`focus()`/`focusLast()` 则深度优先搜索所有后代，分别可落到嵌套在 `<fieldset>` 里的 `#street` 和 `#city`，但这不构成焦点陷阱。
- 🌐 **浏览器限定**：`react-dom` 的 `browser()` 返回可传给 `use()` 的值，SSR 时报错并在浏览器中 resolve，配合 `<Suspense>` 可替代 mounted-flag；服务端输出只含 fallback 和 `Switched to client rendering because a component requested it.` 模板，适合地图、图表等依赖 `window` 的内容，不适合需要出现在 HTML 中的正文。`onError` 不触发，`onBrowserBailout` 在 `renderToReadableStream` 触发、在 `renderToString` 未触发。
- 🏢 **Next.js 版本**：Next.js 16.4 宣称内置 React 19.3，但 App Router 使用 `next` 内嵌副本；`next@16.4.2` 中是 `19.3.0-canary-278794d7-20261002`，API 相同但版本字符串不同。若在 Next 中尝试应使用 16.4.2 或更高，因 10 月 14 日安全更新修复了 16.4.1 的严重 RCE；作者未在 App Router 中实测。
- ⚠️ **上线注意**：每次过渡还会在 `::view-transition-old(root)` 上运行 `-ua-view-transition-fade-out`，导致整页交叉淡入淡出，可用 `:root { view-transition-name: none; }` 尝试关闭但作者未验证；React 不会自动处理 reduced motion，需自行用媒体查询禁用动画；`popstate` 动画需路由器使用 Navigation API，且 `<ViewTransition>` 目前仅支持 DOM renderer。
- 📊 **浏览器兼容**：浏览器支持仍决定生产可用性：`document.startViewTransition` 在 Chrome/Edge 111、Safari 18、Firefox 144 支持；`addTransitionType` 的 view transition types 与 `:active-view-transition-type()` 在 Chrome/Edge 125、Safari 18.2、Firefox 147 支持；`view-transition-class` 在 Chrome/Edge 125、Safari 18.2、Firefox 144 支持。Firefox 144 至 146 有视图过渡但不支持类型，方向感知动画需要 147。

### [当一次导入变成 zip 炸弹：Next.js 中的打包体积回归 — Sergey Patrakeev](https://bra31k.dev/en/blog/bundle-size-regressions/)

Next.js 16.4 提供可导出的 `next analyze` 后，作者把原先只能人工查看的包体积分析做成可自动执行的 `bundle-gate` 0.1.0：它基于官方分析器生成快照、按规则比较基线并给出增长模块。文章用一个仅新增 7 KiB 代码却让页面膨胀 153 KiB 的 PR 说明，桶文件导入会把重模块带入无关路由，而基于 merge base 的体积门禁能在合并前发现这类组合性回归，也能用于验证重构收益。

- 🚀 **工具发布**：`bundle-gate` 0.1.0 基于 Next.js 16.4 的 `next analyze` 构建，已在 GitHub 和 npm 发布，支持 App Router 与 Pages Router，使用 `npx bundle-gate` 即可运行，无需安装。
- 🧩 **快照与比较**：`snapshot` 直接运行 `next analyze` 而无需 `next build`，读取导出数据并把每个路由首屏加载的客户端 JS 和 CSS 以 gzip 大小保存为小文件；异步 chunk 只列出不判定。`diff` 比较两个快照、应用限制、列出增长模块，超限时以错误退出。
- ⚙️ **规则配置**：限制写在 `bundle-gate.config.json` 的 rules 中，支持路由名或 `*`、`**`、`?` glob，限制可写 `+30 KiB`、`+10%`、`<= 400 KiB`；首个匹配规则生效，同一限制内所有条件都要满足，无匹配路由默认 `+2%`，也可设为 `ignore`。
- 🛡️ **merge base 基线**：GitHub Action 在同一个 job 中取 PR 最新提交为 head、分支离开 main 的点为 base，分别检出到两个 worktree 并运行 snapshot，再执行 diff。这样不依赖 main 产物缓存，避免分支未 rebase 造成的假失败；需要 `fetch-depth: 0` 获取完整历史。
- 📊 **假失败数据**：作者称 v1 失败中约一半是假阳性：与 main 同步的分支失败率 5.7%，落后 20 多个提交的分支失败率达 43%，因此改用 merge-base 流程后，同一 PR 每次运行结果稳定，main 新提交不会改变结论。
- ⚠️ **跳过与报告**：若分析器导出格式变化，工具会检查 `schema_version` 并报错停止；若两个快照无法公平比较，例如 Next.js 版本不同，`diff` 会警告并以退出码 0 跳过，Action 在 base 无法分析时也警告并通过。发生超限时 Action 会上传 `bundle-gate-analyzer-report`，包含 base 和 head 的官方分析报告。
- 🐛 **桶文件回归**：一个 PR 看似正常，但某页面体积增加 153 KiB，而新增代码只有 7 KiB。原因是新模块通过 `@/shared/lib/utils` 桶文件导出，4 个样式页面的 `import { formatPrice }` 把重代码带入；与 main 上另一组合法改动叠加后触发膨胀。AI agent 根据报告定位后只改 4 个导入，类型导入继续走桶文件，最终改为从 `@/shared/lib/price` 导入。
- 🔍 **诊断输出**：失败输出会直接点名增长模块，例如 `/about` 从 167.3 KiB 增至 191.79 KiB、`lodash` 增加 24.38 KiB；官方分析报告的 treemap 可进一步显示 `lodash.js` 被新增，也可配合 Vercel 的 `next-bundle-optimizer` skill 让 AI agent 修复。
- 📈 **重构收益**：作者删除旧 UI 时移除了 220 个文件和 19,354 行代码，`/projects` 首屏 JS 减少 26%，22 个路由变轻；体积门禁不仅拦截劣化，也能量化重构对用户体验的改善。
- ⚠️ **使用限制**：工具要求 Next.js 16.4+ 和 Node.js 22.18+；分析器仍属实验性并始终用 Turbopack 构建，若线上使用 webpack，数字描述的是同一代码的 Turbopack 构建；只判定首屏客户端 JS 和 CSS。Action 需要 PR merge commit，不支持 push 事件和存在合并冲突的 PR；因与 merge base 比较，无法发现只有结合 main 更新提交才出现的问题；路由重命名会显示为一个删除加一个新增。

### [不使用框架的 React Server Components？](https://timtech.blog/articles/react-server-components-rsc-no-framework/)

文章围绕React Server Components在React Canary和Next.js 14 Server Actions稳定后的社区热潮，梳理RSC、Client Components、Shared Components、Suspense与use()等概念，并记录作者不借助框架、用React Canary和react-server-dom-webpack把Create React App版React Notes App迁移为RSC的实验，展示Flight流、内联SSR、服务端数据获取、路由和表单限制，最后评估自建RSC框架与迁移的可行性和风险。

- 🧩 **RSC模型**：RSC严格指只在服务器运行的React组件，不进入客户端包也不水合；RSC模型默认所有组件为Server Components，Server Components不能直接导入或渲染Client Components，但可向后者传可序列化props；Shared Components按渲染上下文成为Server或Client Component。
- 🗓️ **Actions时间线**：React Server & Client Actions于2023年10月23日宣布进入React Canary，起始版本为`18.3.0-canary-546178f91-20231005`；Next.js于2023年10月26日在Next.js 14中宣布Server Actions stable；当时生态主要采用者是Next.js，Remix有类似的Remix Actions。
- 🧪 **无框架实验**：作者把2020年用Create React App写的React Notes App迁移到无框架RSC，依赖Node `v18.8.1`、npm `v9.8.1`、Fastify、Webpack、Babel、a-route和React Canary `18.3.0-canary-8039e6d0b-20231026`，并强调实验实现刻意朴素、不完整，只用于学习和演示。
- ⚙️ **Flight API**：使用`react-server-dom-webpack`实验包：`plugin`根据`use client`生成客户端chunk和`react-client-manifest.json`；`node-register`在Node运行时创建client/server引用；`server#renderToPipeableStream`把RSC树渲染成Flight流；客户端用`createFromReadableStream`或`createFromFetch`得到Thenable，再由`use()`消费。
- 📦 **非常规SSR**：无框架SSR采用非常规方案，将RSC Flight payload序列化后内联到HTML的`react-flight` script标签，客户端读取后转成ReadableStream并交给`createFromReadableStream`；这样首次加载无需额外fetch，但提高TTFB，且Server Components并未渲染成HTML，客户端仍需JavaScript才能渲染。
- ⚡ **Suspense与use**：Server Component中的`async/await`与`Suspense`配合时，pending阶段先发送fallback chunk，Promise resolve后再流式发送后续chunk；`use()`通过检查Thenable.status在pending或rejected时挂起组件，fulfilled后返回结果并重放渲染，服务端日志可见before the use()打印两次，最终RSC payload与async/await示例一致。
- 🔄 **瀑布问题**：父子组件内直接用`async/await`或`use()`取数会形成waterfall；把Promise下移或直接把Promise作为prop传给子组件并让使用它的组件await，略好但不消除瀑布；Suspense只改善流式体验，缓解方式包括组合、移动取数位置、BFF、Remix/React Router Loaders或Relay/GraphQL，以及未来编译器自动优化部分瀑布。
- 🧭 **路由限制**：原Notes App的React Context加a-route客户端路由不适用于RSC；实验中路由在服务端和客户端分别匹配`routes.js`，服务端匹配后推导location并作为props传给App，所有路由组件均为Client Components，仅根布局及部分子组件为Server Components；作者建议路由匹配逻辑放在React外，路由组件统一为client或server，避免同时支持两者带来的复杂度。
- 📝 **表单与Client Actions**：实验环境不支持Server Actions，笔记创建、编辑、删除表单均为客户端；作者试了React Client Actions，可把async函数传给`<form action={...}>`等属性；但`useFormStatus`只能用于`<form>`内部的组件，提交按钮若通过form id放在form外就无法使用，作者希望该hook支持传入formId。
- 🛡️ **安全机制**：安全方面建议使用`server-only`和`client-only`包，它们借助package.json conditional exports中的`react-server`条件在错误环境抛错或注入空模块，防止服务端代码被客户端误导入；React Taint API的`experimental_taintUniqueValue`和`experimental_taintObjectReference`可标记不得从服务器传给客户端的值，应与server-only配合处理密钥。
- 🎯 **自建与迁移建议**：作者不建议产品团队在当前阶段自建RSC框架，因为React Team提供的共享building blocks不足且大量未文档化，Next.js掌握了模型很大一部分并可能导致实现不兼容；已有自建全栈React框架可渐进迁移到RSC，但需要数月甚至数年的研究、逆向工程、迁移和文档工作，收益包括更简单的code-splitting、组件内服务端取数、Flight流式SSR、渐进增强和包体积缩减，总体建议再等一段时间。

### [Programming Digest：电子邮件通讯](https://programmingdigest.net/?utm_source=web-archive&utm_campaign=react)

该页面是 Programming Digest 的订阅介绍，定位为面向软件工程师的精选技术周刊，通过每周一封邮件提供人工挑选的文章和简短摘要，帮助读者节省筛选内容的时间并持续学习；页面未包含具体某期技术文章或主题内容。

- 🗓️ **周刊定位**：Programming Digest 是面向软件工程师的精选周刊，以每周一封邮件的形式提供内容。
- 📚 **内容组织**：每期由人工挑选文章并附简短摘要，帮助读者减少寻找优质内容的时间。
- 🎯 **订阅价值**：页面强调读者可以每周学到新东西，定位为持续学习型技术资讯。
- 📈 **读者规模**：页面称已有超过 19,932 名软件工程师订阅，并展示读者对内容质量的正面反馈。
- ⚠️ **内容范围**：正文未包含具体某期文章、技术主题或版本发布信息，仅提供周刊订阅与价值说明。
- 🏢 **出版信息**：页面版权信息为 © 2013-2026 Bonobo Press，并提供 Newsletters、Privacy、Advertise 等站点链接。

### [科技领导力：电子邮件通讯](https://leadershipintech.com/?utm_source=web-archive&utm_campaign=react)

该页面介绍面向 CTO、工程经理和高级工程师的 Leadership in Tech 技术领导力通讯，定位为精选文章型 newsletter，帮助读者提升领导力；订阅规模超过 27,965 名工程领导者，每周一和周四各发送一封邮件，提供带简短摘要的手选文章，读者反馈集中在领导力建设、架构讨论、会议规划、沟通和授权等主题。

- 🎯 **目标读者**：面向 CTO、工程经理和高级工程师，核心目标是帮助其成为更好的技术领导者。
- 🗓️ **发送节奏**：每周一和周四各发送一封邮件，已吸引超过 27,965 名工程领导者订阅。
- 📚 **内容形式**：每期精选文章并配简短摘要，帮助读者节省筛选内容的时间，并每周学习新内容。
- 💬 **读者反馈**：读者认可领导力建设类文章的汇编质量，并提到架构讨论、会议、规划、沟通以及授权等主题有价值。
- 🏢 **出版信息**：页面标注由 Bonobo Press 运营，版权范围为 2013-2026，并提供 Newsletters、Articles、Privacy、Advertise 等入口。

### [C# Digest：电子邮件通讯](https://csharpdigest.net/?utm_source=web-archive&utm_campaign=react)

C# Digest 是面向 .NET 开发者的每周精选邮件通讯，页面显示已有超过 21,791 名 C# 工程师订阅；每期由人工挑选文章并附简短摘要，帮助读者节省筛选内容的时间并每周学到新内容。读者反馈提到标准 feature flags、LINQ、DiagnosticListener 和 The Operation Result Pattern 等具体主题，页脚标注该通讯由 Bonobo Press 运营，版权年份为 2013–2026。

- 📈 **订阅规模**：每周发送一封邮件，页面称已有超过 21,791 名 C# 工程师订阅，并列出读者所在公司作为背书。
- 📚 **内容形式**：每期精选文章并附简短摘要，定位是让读者不用自己花时间筛选值得读的内容。
- 💬 **读者反馈**：读者表示已在工作中实际用到其中若干篇，并计划在后续新 .NET 版本中继续采用；被点名的主题包括此前不了解的标准 feature flags、一篇关于 LINQ 的文章，以及可能派上用场的 DiagnosticListener。
- 🧩 **实践案例**：有读者称 The Operation Result Pattern 一文促使自己迁移了 Azure Function，并把该文推荐给朋友和同事。
- 🏢 **运营信息**：页脚标注 © 2013-2026 Bonobo Press，站点提供 Newsletters、Privacy、Advertise 入口。

### [让开发者随时了解最新动态 – Bonobo Press](https://bonobopress.com/)

Bonobo Press 自 2013 年起出版面向软件开发者的软件简报，为超过 94,000 名软件开发者、IT 专业人士和技术人员提供最新资讯；同时，Bonobo Press 向希望触达这一细分技术人群的广告主提供媒体资料包、广告合作和联系渠道。

- 📚 **简报定位**：Bonobo Press 出版多种简报，面向软件开发者、工程经理、技术负责人和 CTO。简报内容简洁精炼、节省时间，用户可查看各出版物并单独订阅。
- 📈 **受众规模**：自 2013 年起持续为超过 94,000 名软件开发者、IT 专业人士和技术人员提供最新资讯。
- 🎯 **广告合作**：广告主可触达细分的工程技术受众，包括活跃的软件工程师、团队负责人、工程经理、CTO 和 IT 决策者；官方提供媒体资料包，并开放广告合作入口。
- 💬 **联系渠道**：如有问题、建议或广告意向，可通过联系页面与 Bonobo Press 沟通。

### [往期通讯：第1页](https://reactdigest.net/newsletters)

总结失败：模型未返回符合格式的摘要。

### [隐私](https://reactdigest.net/privacy)

React Digest 的隐私政策说明其仅收集用户电子邮件地址用于发送邮件通讯，并围绕目的限定、合法公平收集、必要保留、安全保护、儿童隐私、数据访问与删除及反垃圾邮件作出承诺；政策同时给出依据英国 Data Protection Act 1998 查询所存信息、申请删除数据以及随时退订的方式，页面版权标注为 2013-2026 Bonobo Press。

- 📦 **信息收集范围**：仅收集电子邮件地址，用于向用户发送 React Digest 邮件通讯，不将地址用于其他目的。
- 🛡️ **使用与保护原则**：个人信息仅用于事先明确的目的或兼容目的，除非取得个人同意或法律要求；仅在实现目的所需期间保留，并采取合理安全措施防止丢失、盗窃、未授权访问、披露、复制、使用或修改。
- 🔄 **退订与反垃圾邮件**：用户可随时点击邮件中的退订链接取消订阅；政策明确反对 SPAM，不推广也不参与任何形式的垃圾邮件。
- ⚠️ **儿童隐私**：依据 COPPA，不故意收集或存储其控制站点上 13 岁以下儿童的信息，站点也不以吸引 13 岁以下儿童为目标；若发现相关记录应立即联系。
- 🔍 **数据访问**：依据英国 Data Protection Act 1998，用户可要求提供其所存储的个人信息，但受某些法律限制；需通过电子邮件提出并提供定位所需信息。
- 🔧 **数据删除**：用户可通过电子邮件申请删除其数据，并提供处理所需信息。
- 🗓️ **页面信息**：页面版权标注为 2013-2026 Bonobo Press，并列出 Newsletters、Privacy、Advertise 等导航项。

### [媒体资料包 – Bonobo Press](https://bonobopress.com/media-kit/)

Bonobo Press 更新媒体资料页，面向软件开发者、工程经理和 CTO 等群体，公布四份开发者新闻通讯的赞助方案、受众数据与投放流程；其核心卖点是互动率高于行业基准两倍以上，并通过严格清理订阅列表优先保证活跃读者而非名单规模。

- 📈 **互动优先**：四份新闻通讯的互动率超过行业基准两倍以上；团队执行严格的列表清理，优先保留活跃读者而非追求订阅量。
- 🏢 **Leadership in Tech**：面向工程经理、技术负责人和 CTO 等决策者，每周一、周四发布；订阅者 29,158，独立打开率 51.47%，自然点击率 11.38%，单期赞助价 $2,570，预计广告点击 365-585，CPC 为 $4.39-$7.04，另有 $1,799 的次级展示位。
- 💻 **Programming Digest**：面向软件工程师、Web 和桌面应用开发者，每周发布；订阅者 21,149，独立打开率 45.57%，自然点击率 14.83%，单期赞助价 $1,135，预计广告点击 273-493，CPC 为 $2.3-$4.16。
- ⚙️ **C# Digest**：面向使用 C# 构建 Windows、.NET 桌面、Web 和移动应用的开发者，每周发布；订阅者 21,077，独立打开率 53.41%，自然点击率 21.63%，单期赞助价 $1,345，预计广告点击 411-631，CPC 为 $2.13-$3.27，受众更偏大型企业。
- 🎨 **React Digest**：面向使用 React 构建交互式 Web 应用的前端开发者，每周发布；订阅者 22,463，独立打开率 49.86%，自然点击率 12.17%，单期赞助价 $1,375，预计广告点击 180-400，CPC 为 $3.44-$7.64，另有 $962 的次级展示位。
- 📝 **广告格式**：广告采用纯文本形式并嵌入新闻通讯正文，以获得更高互动；文案包含链接 URL、少于 100 字符的标题和少于 400 字符的单段描述，素材截止时间为发布日前 4 天。
- 🗓️ **预订流程**：多数档期需提前 1-2 个月预订，时间敏感的活动应至少提前 6-8 周联系；流程包括需求沟通、可用档期与受众建议、发票付款锁定排期、文案协作、正式上线和效果报告。
- 🔗 **合作品牌**：近期合作伙伴覆盖 Okta、FusionAuth、GitLab、Datadog、OWASP、Snyk、MongoDB、Twilio、Pluralsight、O'Reilly、Retool、Webflow 等，且不少合作伙伴会重复预订赞助。
