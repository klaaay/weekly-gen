# [Action prop with and without useActionState](https://reactdigest.net/newsletters/2430-action-prop-with-and-without-useactionstate)

### [React Digest：电子邮件通讯](https://reactdigest.net/)

React Digest 是面向 React 开发者的每周精选邮件通讯，通过人工挑选文章并附简短摘要，帮助前端工程师减少筛选内容的时间，并持续跟进 React 生态的变化。

- 🗓️ **每周通讯**：以每周一封邮件的形式向订阅者提供内容，定位为面向 React 开发者的精选资讯。
- 📚 **精选文章与摘要**：由人工挑选文章并附上简短摘要，帮助读者快速判断内容价值并节省查找 worthwhile 内容的时间。
- 📈 **订阅规模**：页面显示已有超过 20,776 名前端软件工程师订阅该通讯。
- 💬 **读者反馈**：读者评价提到文章质量高、React 生态持续演进，以及从 React 并发模式相关文章中有所收获。

### [React 表单不止于 onSubmit：action Prop 使用与不使用 useActionState](https://www.gmoniava.com/blog/react-forms-beyond-onsubmit-useactionstate)

文章围绕 React 表单提交中单独使用 action prop 与 action 配合 useActionState 的差异展开，先解释 useActionState 如何管理 action 返回值、pending 状态和 Transition 调用，再通过订阅表单示例比较两种方案在结果展示、重置与保留值、await 后状态更新、多次提交排队、渐进增强和校验上的取舍。核心意义是 useActionState 让表单提交状态更内聚，并能配合 Server Function 在无 JavaScript 时提交和展示结果，但隐藏消息、保留字段值和校验错误来源等细节仍需按场景设计。

- 🧩 **核心机制**：useActionState 管理目标函数的返回值和 pending 状态，返回 state、dispatchAction、isPending；dispatchAction 必须在 Transition 中调用，或传给表单 action prop 以自动启动 Transition。调用 dispatchAction(payload) 时，React 以 previousState 和 payload 调用传入函数，其返回值成为新的 state。
- ⚡ **读取 pending**：使用 useActionState 时，表单组件可直接读取 isPending 来控制提交按钮的 disabled 和文案，不再需要拆出子组件通过 useFormStatus().pending 读取 pending；示例中 isPending 为 true 时显示 Subscribing...。
- ✅ **管理结果**：useActionState 将提交结果存为 result，替代单独维护的 success 和 error 状态。提交消息仍描述上一次提交，用户继续输入时不会自动消失；隐藏消息可用单独的 showResult 标志，或让 action 识别 reset payload，但要注意返回状态会成为下一次调用的 previousState。
- 🛠️ **重置与保留值**：两种方案都使用非受控输入，action 函数正常结束后 React 会自动重置表单。仅用 action prop 时需自行保存提交值并设为 defaultValue；使用 useActionState 时可直接从 action 返回 email 等提交值，再用 state.email 作为 defaultValue 保留字段内容。
- 🔄 **await 后更新**：仅使用 action prop 时，await 之后的状态更新不属于 Transition 更新，需要再包一层 startTransition；使用 useActionState 时通常直接返回结果即可避免额外包裹，但若在传给 hook 的函数内部 await 后调用 setter，仍需要用 startTransition 包裹该更新。
- 📊 **多次调用排队**：useActionState 会排队并按顺序执行多个 dispatchAction，每次调用接收上一次调用返回的状态；仅把函数直接传给 action prop 不提供该队列，多次提交可能并发执行，示例中快速三次递增可能都读到 0 并各自写为 1。
- 🌐 **渐进增强**：将 React Server Function 传给 useActionState，并把返回的 dispatch 函数作为表单 action，可在 JavaScript 未加载或禁用时提交，并能展示 Server Function 返回的状态；仅使用 action prop 虽也支持无 JavaScript 提交，但不支持在无 JavaScript 时展示返回状态。
- 🧪 **校验策略**：示例在 onChange 中即时校验并只把字段错误存入本地状态，同时保持输入非受控，提交时在 action 或 useActionState 内再次校验。若把字段错误放入 useActionState 返回状态，通常要提交后才显示，但在 Server Function 场景下可用于无 JavaScript 展示，此时还需协调服务端返回错误和本地校验错误两个来源。

### [Meticulous AI - 无需编写测试的自动化前端测试](https://www.meticulous.ai/?utm_source=React+Digest&utm_medium=newsletter&utm_campaign=26q4_1&utm_content=primary)

Meticulous 面向 AI 代理加速写码的场景，提供无需开发者编写和维护的自动化回归验证：通过在本地开发、staging 和 preview 环境录制会话，由 AI 生成并持续演化覆盖代码分支的视觉端到端测试，在 PR 中预览变更对现有流程和新功能的影响，并以基于 Chromium 的确定性调度和并行计算集群消除 flake、提升测试速度，可与现有测试套件组合使用或直接替换。

- 🧩 **会话录制**：用户可在本地开发、staging 和 preview 环境加入可选 script tag 录制用户与 agent 的会话以增强覆盖，也可仅依赖 agent 生成的会话。
- 🧪 **AI 生成测试**：AI 引擎跟踪代码分支执行情况，持续演化视觉端到端测试套件，覆盖代码库每一行、每条用户流程和边界情况。
- 🔄 **PR 影响预览**：Meticulous 会在每个 pull request 中发表评论，按边界情况拆分展示对现有工作流的影响和新功能行为，agent 也可看到类似视图并在代码提交评审前迭代。
- ⚡ **确定性执行**：该工具从 Chromium 层构建，配有确定性调度引擎，原文称可消除 flake，并能以很快速度在复杂应用上执行测试。
- 📈 **规模化并行**：测试会在计算集群中高度并行化，可测试数千个屏幕并在 120 秒内获得结果。
- 🛠️ **框架集成**：提供 NextJS、React、Vue、Angular、Nuxt、SvelteKit 集成示例，使用 `@alwaysmeticulous/recorder-loader` 的 `tryLoadAndStartRecorder` 或 `https://snippet.meticulous.ai/v1/meticulous.js`，并配置 `data-project-id`、`data-is-production-environment` 等属性。
- ✅ **使用方式**：Meticulous 可补充现有任意测试，也可完全替换现有测试；随着应用演进，它会自动增加新测试并移除过时测试，无需开发者干预。
- 🏢 **采用情况**：原文称其已被 100 多家组织使用，并引用 Dropbox、Notion 等团队对无 flake、零维护和开发流程防护价值的评价。

### [论绘制图标 :: Pierre Computer Company](https://pierre.computer/writing/on-drawing-icons)

Pierre 完成图标库从设计到代码的全面重做，提供超过 1,200 个图标，覆盖 12、16、24 三种尺寸以及 outline、fill、duo 最多三种变体，并同时交付 Figma、SVG 和 React。核心变化是以 Figma 组件化绘制、SVG 作为设计到代码的契约、仓库脚本生成 React 组件、SVG sprite 和预览，并以导出报告和预览页面做 QA；直接 Figma 到 React 与运行时徽标合成等方案因几何和体积问题被放弃或延后。

- 🚀 **新库发布**：新图标库包含超过 1,200 个图标，覆盖 12、16、24 三种尺寸和 outline、fill、duo 最多三种变体，提供 Figma、SVG 与 React 版本；首批 beta 暂不使用 tapered stroke，计划在后续版本加入。
- 🎨 **三尺寸设计**：12、16、24 像素分别绘制而非缩放同一 SVG；默认描边 token 为 1px、1.25px、2px，fill 变体提升至 1.25px、1.5px、2.5px，24px 可加入更多细节，例如信封线条、建筑窗户和锁孔。
- 🧩 **Figma 组件化**：用 base shapes、icon layers 和 masks 组合图标；共享 IconFile 等基础组件改动可联动多个相关图标，squircle、circle、comment、file、folder 等组合覆盖约 600 个图标。
- 🛠️ **自研插件**：为图标重绘编写 Layer Swap、Shape Language Overlay、Taper Stroke 和 Icon Preview Grid 等 Figma 插件；Layer Swap 可按属性匹配跨变体替换图层并旋转翻转，Taper Stroke 用于减轻箭头交汇处的视觉重量但尚未进入 beta。
- ⚠️ **直接导出受挫**：尝试 Figma 直接生成 React 并在运行时组合徽标，但布尔展平可能造成 1px 偏移，超出画框会产生更大 viewBox；带一个徽标的文件图标 gzip 为 2.81KB 对 1.40KB，文件夹为 2.88KB 对 1.36KB，最终放弃运行时组合。
- 🔄 **SVG 契约**：改为 Figma 负责视觉源，SVGO Exporter 输出每个变体的 canonical SVG、manifest.json 和 REPORT.md；SVG 已包含展平图形、固定 viewBox、visible overflow、命名空间 id 和稳定类名，本地不再二次运行 SVGO。
- ⚙️ **构建生成**：在 @pierre/icons 中运行 npm run icons，从 SVG 和 manifest 生成 React 组件、每个变体的 SVG sprite symbol、包导出索引和静态 HTML 预览；同一契约可复用于未来其他目标。
- 💻 **React API**：样式变体改为独立导出，如 IconFileBadgeGear、IconFileBadgeGearFill、IconFileBadgeGearDuo；size 选择实际的 12、16、24 绘制而非缩放，类型可精确到 12 | 16。组件支持 aria-*、data-*、事件和 role，默认 currentColor，并为可分类图形提供 .bg 与 .fg 钩子。
- 🔍 **预览与报告**：导出前生成 REPORT.md 标记缺失、空、重复、可疑或错位变体；本地静态预览支持切换已发布与重绘集合、按名称搜索、按 outline/fill/duo 过滤、单尺寸或三尺寸并排、列表视图和源码查看，用于发现 viewBox 变化、裁剪、缺失尺寸、duo 透明度错误及产品行内视觉问题。
- 📚 **经验教训**：最终架构比原型更简单：固定 viewBox 与 visible overflow 成为硬约束，徽标组合留在 Figma，代码只在可确定处增加复杂度；预览从文档演变为 API 和视觉测试面。

### [React Testing Library 作为 DOM 的一部分时速度更快 • sigh.dev](https://sigh.dev/posts/vibecoding-faster-react-tests/)

Scott Cooper 发布 @ctrl/dom：一个面向 React 组件测试、内建 Testing Library 的 DOM 实现。它延续此前对 jsdom 和 DOMSelector 热路径的优化（多数已进入 jsdom 30.1.0），在未改测试套件的情况下把 Sentry、Base UI、React Router、React Hook Form 的测试耗时分别降低 32%、42%、48%、54%。其核心变化是把节点模型、角色查询、缓存和定时器都针对 Testing Library 重构，同时明确只支持 Node 26+ 与 React 19，并跳过脚本、导航、fetch、图片加载、iframe src 和真实布局等能力。

- 🚀 **发布与定位**：@ctrl/dom 以 0.x 发布，定位为 React 组件测试专用 DOM，自带 React Testing Library 版本；安装为 `pnpm add -D @ctrl/dom`，要求 Node 26+ 和 React 19。
- 📈 **项目实测**：四个项目未改测试套件，从 jsdom 切到 @ctrl/dom（含其 RTL）的耗时：Sentry 138.2 s→94.2 s（32%）、Base UI 59.7 s→34.5 s（42%）、React Router 17.1 s→8.9 s（48%）、React Hook Form 5.9 s→2.7 s（54%）。
- 🧩 **单对象节点**：jsdom 每个节点是包装对象加隐藏实现对象，且每个 window 生成一套类；@ctrl/dom 所有节点共用同一 `NodeImpl` 普通对象形状并在 window 间共享类。首个测试后堆内存 41 MB→16 MB，Vitest worker 完成一个文件 171 MB→111 MB，每文件环境初始化 259 ms→5.13 ms（happy-dom 147 ms）。
- ⚙️ **内建查询与缓存**：原版 `getByRole` 先跑一个会同时抓到 `input` 和 `button` 的 `querySelectorAll`，再对每个匹配用 aria-query 的 113 个元素选择器做 `matches()`，并计算名称、对每个祖先调 `getComputedStyle()`；@ctrl/dom 用元素创建时的数字 tag id 直接查角色表，并按文档版本缓存查询结果、可访问名称、计算样式和 live collections。
- 🔍 **查询基准**：在约 4,000 个元素中查找一个 input，原版要做 12,000 次 `matches()` 和 2,007 次 `getComputedStyle()`，@ctrl/dom 为 0；首个查询 28.3 ms→0.62 ms，重复查询 13.4 ms→0.08 ms。20 字段表单加 10 次 `getByRole`：4.55 ms→798 µs（原版 TL 跑在 @ctrl/dom 上）→182 µs（自带 TL）。
- ⚡ **虚拟时钟**：jsdom 定时器按真实时间等待，`findBy*`、`waitFor`、`user-event` 都花真实毫秒；Sentry 套件 13% 测试时间在等待。@ctrl/dom 在只剩定时器时立即触发，并把 `Date.now()` 和 `performance.now()` 前移，保持触发顺序；可用 `timeSkip: false` 关闭。基准：20 ms 定时器后的 `findByRole` 23.3 ms→108 µs（216×），点击 10 次 53.2 ms→249 µs（213×），输入 hello world 22.9 ms→285 µs（80×）。
- 📊 **合成基准**：100 个 React 测试文件：Vitest 下 jsdom 12.59 s、happy-dom 21 9.29 s、@ctrl/dom+stock RTL 6.55 s（1.9×）、@ctrl/dom+自带 RTL 2.42 s（5.2×）；Jest 2.34 s→1.80 s（1.3×）/741 ms（3.2×）；Bun 1.69 s→465 ms（3.6×）/271 ms（6.2×）。只用 stock Testing Library 时只获得更快的 DOM，主要收益来自 RTL 重写；Benchmark 中 Vitest/Bun 用 jsdom 31，Jest 用 jsdom 26，Vitest 每文件新建 worker，Jest 复用 worker，bun test 单 window。
- 🧪 **性能边界**：Base UI 套件在 @ctrl/dom 上的剖析显示 @ctrl/dom 自身约 10%（DOM 7.3% + testing ~3%），Node 模块加载 23.1%、Vitest 14.1%、Base UI 14.1%、react-dom 11.9%；因此 Sentry 只快 32%，因为其大应用和组件树的大部分时间不在 DOM，快的 DOM 只能削减 DOM 部分。
- 🛠️ **接入方式**：Vitest 配置引入 `@ctrl/dom/vitest` 的 `ctrlDom` 插件后，会把 `@testing-library/*` 导入指向 @ctrl/dom 版本；传 `ctrlDom({ testingLibrary: false })` 可保留原版包、只替换 DOM，速度较慢但迁移更稳；Jest 配置见 README。
- ⚠️ **限制与状态**：不实现 scripts、navigation、fetch、图片加载、iframe src 和真实布局，需要这些能力应继续用 jsdom；仅支持 Node 26+ 与 React 19。项目仍是 0.x，作者称几乎肯定会被套件发现问题，遇到应开 issue，并希望增加更多下游测试套件。

### [你应该使用哪个 JavaScript 表格库？Tables Bakeoff](https://tables.datahub.io/)

2026年11月的 Tables Bakeoff 用同一份数据、同一页面和同一格式化器，把同一张表实现九次（8个 JavaScript 表格库加原生 table 标签），在1,000至500,000行规模下对渲染、滚动和排序计时，比较13项免费功能并测试编辑与粘贴，最后按页面小表、大数据网格、可编辑网格和自建表格四类任务给出选择。

- 📊 **九种实现横向评测**：八个库加原生 table 标签各实现一次，统一数据、页面和格式化器；覆盖1,000到500,000行，记录渲染、滚动和排序耗时，并检查13项功能及编辑、粘贴能力。
- 🏢 **页面小表选原生**：报告、文章或文档中最多几千行的表格可不用库：原生 table 方案约1 kB、39行代码，1,000行渲染约55 ms，且打印、复制和 Ctrl-F 查找每一行都可用；需要搜索框时选 DataTables，Observable Inputs 为备选。
- ⚡ **大网格首选 AG Grid**：数万到500,000行、需要内置排序筛选且不绑定框架时选 AG Grid Community（MIT、vanilla）：500,000行约233 ms、60 fps，约40行代码、333 kB；备选 RevoGrid 在500,000行约62 ms。
- 🎨 **可编辑网格选 Tabulator**：需要编辑单元格和粘贴区域时选 Tabulator（MIT、vanilla）：编辑与粘贴测试均通过，免费、无需框架，约112 kB，但必须给父容器设置高度；备选 RevoGrid 无需配置也通过编辑测试。
- 🛠️ **自建选 TanStack**：要保留自己的 React 标记和 CSS 时用 TanStack Table 加虚拟化器：在 React 之上约24 kB，需自行编写约150行代码，也是 DataHub 采用的方案。
- 🧩 **评测口径**：渲染时间取同一台笔记本同一天五次页面加载的中位数，应视为数量级参考；体积按构建产物中库新增的 gzip JS/CSS 计算，React、延迟加载 chunk 和 WASM 单列而不计入；13项功能只计免费能力，付费层单列，“自己写”不计分。
- 🧪 **TanStack 实验**：两个基于 TanStack 的试验：一是表头按列显示迷你直方图和最小值/最大值/均值并支持表内筛选；二是用 DuckDB-WASM 在 Web Worker 中对500,000行 Parquet 执行 SQL，再渲染到 TanStack Table，查询离开主线程且只有结果行进入表格，但浏览器仍会下载整个文件。

### [React 喜欢 Web 组件（大部分情况下）](https://marmelab.com/blog/2026/12/03/react-loves-web-components-mostly.html)

React 19 对自定义元素提供完整支持后，作者用九个 Chrome/Firefox 实验和纯 React 对照组验证：把设计系统作为 Web Components 交给 React 应用使用已可行，Props、重渲染、表单 action、移动中的视频和嵌套都表现稳定，生产构建性能也接近纯 React；但自定义事件命名、元素定义顺序、属性写回语义和 SSR/水合仍是主要坑，需要封装 hook、事件约定和加载顺序来规避。

- 🚀 **React 19 支持**：Custom Elements Everywhere 的评分从低位升至 100%，React 19 可按属性是否存在选择 property 赋值或 attribute 设置，对象 prop 不再变成 `[object Object]`；成立前提是元素已在 React 渲染前定义。
- 🧩 **Props 规则**：React 19 对已定义元素先查 property，存在则赋 property，否则设 attribute；`observedAttributes` 只影响 attributeChangedCallback。`title`、`id`、`hidden` 等原生属性名会覆盖原生语义，内联对象因按引用比较会在每次父渲染触发 setter，需要 memo 或 React Compiler。
- 📦 **设计系统打包**：Vite library mode、声明文件和 `package.json` 的 `./react` 类型入口可让同一份构建同时服务 `<script type=module>` 页面和 React 19 应用，包本身不依赖 React；TypeScript 对带连字符 JSX 属性跳过多余属性检查，`video-titl` 等拼写错误可漏过，易错处优先 camelCase property prop。
- 🔄 **重渲染稳定**：父组件以每秒 20 次重渲染 15 秒，播放器未重置、页面保持 60fps、对未变化的元素零写入；media-chrome 播放器同样不重置，Chrome 帧率仅降到 54 至 55fps，React 只写发生变化的 props。
- ✅ **表单控件**：`static formAssociated = true` 加 `ElementInternals.setFormValue()` 让自定义元素进入 FormData，`formResetCallback()` 随 React 19 form action 后的表单重置执行；星级评分示例在 Chrome 和 Firefox 行为一致。
- 🎯 **移动视频**：React 不移动 DOM 节点，跨容器重渲染会重建并让视频归零；用 ref 把元素 `appendChild` 到另一容器可保留播放和同一 `<video>`，React 仍持续更新其 props。移动须同步完成，避免 disconnectedCallback 拆卸，并在 React 重新挂载该子树前放回原处；否则可能抛 NotFoundError 并卸载根。`moveBefore()` 配合 `connectedMoveCallback` 可跳过断连重连。Web Component 内部控制用原生监听，移出 React root 仍可用；普通 React 组件移出 root 后 onClick 失效。
- 🧠 **React 嵌套**：Web Component 内嵌 React 是独立 root，Context 不跨界，需通过 attribute/event 传数据；shadow root 事件需 `composed: true`，继续向上冒泡还需 `bubbles: true`。`disconnectedCallback` 中不要同步 `root.unmount()`，应 `queueMicrotask` 后检查 `isConnected` 再卸载并复用已有 root；该模式不能应对 React 因 key、条件渲染或 JSX 父节点变化真正卸载宿主。
- 📊 **生产性能**：开发构建会高估 Web Components，生产构建中纯 React 挂载更快，Firefox 为 37ms 对 45ms，完整更新接近；Web Components 只在多数 props 不变时占优。React Compiler 将空更新成本降低 2 至 3 倍追平，代价是每 1000 张卡片在 Chrome 多约 20ms、Firefox 多约 8ms 挂载开销。
- 🔍 **事件命名**：React 19 对 `on*` prop 去掉 on 后按剩余部分原样监听，大小写敏感：`onPlayStateChange` 等待 `PlayStateChange`，不会响应 `play-state-change`；`onplay-state-change` 可用。建议按平台命名如 `playstatechange`，但 SSR 水合不会挂载 `on*`，需用 callback ref 加 `addEventListener` 的 `useCustomEvent` hook，或 `@lit/react` 的 `createComponent()`。
- ⚠️ **属性写回**：自定义元素不是原生受控输入：React 只与上一次渲染 diff，`volume={0.5}` 在用户把内部音量拖到 0.9 后再渲染父组件不会写回，直到 prop 值变化；组件作者需用事件回传状态，消费方再用状态更新 prop，否则 prop 更接近初始值或一次性命令。
- ⚙️ **定义顺序**：若 React 先渲染未定义标签，会得到普通 HTMLElement，property 检查失败后退化为 attribute，`config` 变成 `[object Object]` 字符串；之后 `customElements.define()` 虽升级元素，已写 attribute 不会变成 property，且 React 只在值变化时再写。应在 React 首次渲染前导入元素模块，并在 `connectedCallback` 读取已有 attribute 作为字符串/数字回退，对象仍无法恢复。
- 🔗 **列表排序**：React 重排 keyed 列表会移动 DOM，自定义元素收到 disconnectedCallback/connectedCallback，但并非真正卸载；若在其中停止视频、关连接或清状态，简单排序就会破坏组件。`key={index}` 更糟：React 不移动节点，只原地改 label，内部计数器会错配，删除中间项还会销毁最后一个元素；Web Component 状态藏在 DOM 实例里，React 和开发者都不易看见。
- 🛠️ **SSR 限制**：SSR 是最大短板：`class X extends HTMLElement` 在 Node 导入即抛 `ReferenceError: HTMLElement is not defined`，元素模块应只在客户端入口、`hydrateRoot()` 前加载。`renderToString` 把原始 prop 写成 attribute，对象被静默丢弃；hydration 不赋 property、不挂 `on*` 事件，稳定 handler 永不会附加，只有 ref 在水合时可用。Declarative Shadow DOM 在 React 19.3 可存活水合，19.2 会因 `dangerouslySetInnerHTML` 对象身份变化在下次渲染被破坏，应复用同一对象。
- 🧭 **适用边界**：适合跨框架共享设计系统、播放器/编辑器/图表/地图等稳定自包含组件、需要跨容器移动的组件和迁移期两栈边界；不适合 SSR 页面、依赖 React Context 的组件和事件 API 丰富的组件，因为要写长期 wrapper 或撞上 React 不报错的失败。设计系统团队应把 wrapper 成本一次付清，随包提供事件 hook 和会在导入时注册元素的 React 入口。

### [GitHub - luruke/browser-2027：2027 年你能用浏览器做的事 ☕️ · GitHub](https://github.com/luruke/browser-2027)

作者发布 browser-2027，作为 2020 年 browser-2020 的续作，以非技术读者为目标，非穷尽地盘点 2027 年前浏览器中较少人知但已可用或临近可用的能力。内容覆盖 WebGPU 与 3D、Canvas 中的 HTML、WebAssembly 3.0、视图过渡与 CSS 新布局、端侧 AI、浏览器代理、硬件和系统接口、应用安装与身份导航，并逐项标注 Chrome、Safari、Firefox 的支持版本、实验标志、Origin Trial 和平台限制，展示 Web 平台正从页面渲染扩展到 GPU、本地 AI 与设备系统集成。

- 🚀 **续作定位**：browser-2027 延续 browser-2020 的规则，按图形与 3D、动效与布局、浏览器内 AI、硬件与设备、窗口捕获与系统、应用身份与导航、临近发布等分类，列出浏览器当前已实现但较少人知的功能，并声明列表非穷尽、面向非技术读者。
- 🎨 **WebGPU 普及**：WebGPU 作为 WebGL 继任者提供现代 GPU 渲染和通用计算，已进入所有引擎；Chrome 113、Safari 26、Firefox 141 为正式或部分支持，Chrome Android 121 起、Linux 144 起部分支持，Firefox 仅 Windows 141 和 Apple Silicon Mac 147，尚未覆盖 Linux、Android 和 Intel Mac。
- 🧩 **Canvas 内嵌 HTML**：HTML-in-Canvas 可把真实可交互的 HTML 绘入 2D canvas、WebGL 或 WebGPU 纹理，文本仍可选中、表单仍可用、屏幕阅读器仍可读取；Chrome 157 支持，WebKit 在 flag 后实现，Firefox 未表态。
- 📦 **WebAssembly 3.0**：WebAssembly 3.0 可运行 C++、Rust、Kotlin、Dart、C# 等代码，新增 GC、超过 4GB 内存和从同步代码调用异步 Web API 的 JSPI；GC 与 JSPI 已进入所有引擎，Memory64 在 Chrome 133、Firefox 134 和 Safari 27.3 beta 中。
- 🔄 **过渡与滚动动效**：View Transitions 支持同页和跨页动画变形，同页自 2025 年 10 月起各引擎可用，跨页在 Chrome 126 和 Safari 18.2，多个元素同时过渡在 Chrome 147；滚动驱动动画各引擎可用，滚动触发动画仅 Chrome 146，anchor positioning 已在 Chrome 125、Safari 26、Firefox 147 支持。
- 🎨 **CSS 表单与组件**：原生 select 可完全定制并支持选项内图片，Chrome 135、Safari 27 支持；CSS carousels 由浏览器生成箭头和圆点，Chrome 135；popover 与 invoker commands 各引擎可用，interestfor 悬停卡仅 Chrome 142；squircle 和 border-shape 在 Chrome 139/147 与 Safari 27.3 beta 实验。
- ⚙️ **CSS 计算与布局**：CSS 新增 if() 条件、@function 自定义函数、random() 和 sibling-index() 交错效果；if() 在 Chrome 137、@function 在 Chrome 139 且进入 Safari 27.3 beta，random() 在 Safari 26.2、Chrome 156、Firefox 161 beta，sibling-index() 各引擎可用；interpolate-size: allow-keywords 可动画到 height: auto，Grid Lanes 瀑布流在 Safari 26.4。
- 🧠 **端侧 AI API**：Prompt API 在浏览器内内置语言模型，可用文本、图像和音频离线提示且不发送服务器，Chrome 148 桌面为限量支持，需要约 22GB 空闲磁盘，Mozilla 与 WebKit 正式反对；Translator、Summarizer、Language Detector 在 Chrome 138 桌面限量，设备端语音识别在 Chrome 139 桌面和 Firefox 160 桌面。
- 🧭 **浏览器代理**：浏览器可被 AI agent 驱动：Gemini 在 Chrome 中可代用户点击完成任务，先面向付费层级和美国市场；Safari 27 在 macOS 提供 MCP server，让编码 agent 打开并检查页面。
- 🛠️ **硬件与设备接口**：Web Serial 可与 Arduino、3D 打印机等串口硬件通信，Chrome 全平台且 Android 148 起，Firefox 151 桌面；WebHID、WebUSB、Web Bluetooth、Web MIDI 覆盖 Stream Deck、手柄、合成器、心率带等，Chrome 支持，WebHID Android 158 起，Safari 反对；另有手柄震动、折叠屏检测、Wake Lock、Keyboard Lock、Compute Pressure 和权限元素。
- 💻 **窗口与系统集成**：Document Picture-in-Picture 可把任意 HTML 放入置顶浮窗，Chrome 116 桌面和 Firefox 151 桌面；Element Capture 可只录制单个元素，Chrome 132 桌面并在 macOS 14.2+ 支持系统音频；Window Management、EyeDropper、Local Font Access 仅 Chrome 桌面，File System Access 在 Chrome 完整支持，Safari 和 Firefox 仅 OPFS。
- 📱 **应用与身份导航**：iOS 26 上添加到主屏幕的任意网站可作为独立应用打开且无需 manifest，Web Install API 在 Chrome 158 桌面；Declarative Web Push 在 Safari 18.4 iOS 和 18.5 macOS；Digital Credentials 在 Chrome 141 和 Safari 26，Passkeys 各引擎可用；Speculation Rules 仅 Chrome，text fragments 各引擎可用，Temporal 在 Chrome 144、Firefox 139 和 Safari 27.3 beta。
- 🧪 **临近发布**：Safari 27.3 beta 自 2026 年 11 月 16 日起包含 CSS if()、@function、corner-shape、Temporal、WebAssembly Memory64 和 WebGPU subgroups；Adaptive Dark Mode 会压暗仅有浅色主题的网站且页面无法检测；Spatial CSS 在 visionOS 27.3 开发者预览 flag 后提供 3D 空间布局。
- 🔮 **实验与提案**：WebMCP 让页面向浏览器 AI agent 暴露工具函数，Chrome 149 至 162 Origin Trial，WebKit 反对、Mozilla 中立；Web Haptics 在 Chrome 156 起 flag 后；HDR 2D canvas 与更丰富文本度量计划 Chrome 160（2027 年 1 月）；WebGPU bindless 在 flag 后，光线追踪仅为 2026 年 10 月工作组的提案；WebNN 仅 Chrome/Edge flag，Origin Trial 于 2026 年结束未发布。
- ⚠️ **未落地与互操作**：Safari 尚未正式支持透明 VP9-alpha 视频，尽管 WebKit 主分支据称 2026 年 11 月已落地；Overscroll Areas 在 Chrome 157 至 162 Origin Trial；Web Coffee API 七年仍未发布且 WebKit 立场为反对；Interop 2027 将在 2026 年 12 月 17 日前确定，热门提案包括 border-shape、moveBefore()、Temporal、gamut mapping 和 customizable select。

### [Programming Digest：电子邮件通讯](https://programmingdigest.net/?utm_source=web-archive&utm_campaign=react)

Programming Digest 是面向软件工程师的精选技术周刊，每周通过一封邮件提供人工挑选的文章和简短摘要，帮助读者减少筛选内容的时间并持续学习；页面还展示了读者评价、订阅者规模以及由 Bonobo Press 运营等信息。

- 🎯 **产品定位**：面向软件工程师的技术周刊，以每周一封邮件的形式提供精选文章和短摘要，强调节省寻找优质内容的时间。
- 📈 **读者规模**：页面称已有超过 19,730 名软件工程师加入订阅，用于体现读者覆盖和社区规模。
- 💬 **读者反馈**：页面引用读者评价，提到 API 设计主题契合兴趣、发现 Moving Faster 是很好的收获，以及每期都能学到新东西。
- 🏢 **运营信息**：页面版权标注为 © 2013-2026 Bonobo Press，并提供 Newsletters、Privacy、Advertise 等入口。

### [科技领导力：邮件通讯](https://leadershipintech.com/?utm_source=web-archive&utm_campaign=react)

Leadership in Tech 是一份面向 CTO、工程经理和资深工程师的精选通讯，定位为帮助技术管理者提升领导力；它每周一和周四各发送一封邮件，汇总带简短摘要的精选文章，声称已有超过 27,676 名工程领导者订阅，并通过读者评价强调领导力、架构讨论、会议规划、沟通和授权等主题。

- 🎯 **目标读者**：面向 CTO、工程经理和资深工程师，核心目标是帮助订阅者成为更好的技术领导者。
- 🗓️ **发送频率**：每周一和周四各发送一封邮件，以固定节奏提供精选内容。
- 📚 **内容形式**：每期提供人工挑选的文章并附简短摘要，帮助读者节省寻找有价值内容的时间，并争取每周学到新东西。
- 📊 **订阅规模**：页面称已有超过 27,676 名工程领导者订阅该通讯。
- 💬 **读者反馈**：读者评价集中在领导力建设文章、架构讨论、会议与规划、沟通，以及授权技能的重要性等主题。
- 🏢 **出版信息**：页面版权信息显示为 © 2013-2026 Bonobo Press，并列出 Newsletters、Articles、Privacy、Advertise 等站点入口。

### [C# Digest：邮件简报](https://csharpdigest.net/?utm_source=web-archive&utm_campaign=react)

提供的资料是 C# Digest 的订阅推广页，面向 .NET 开发者提供每周一封人工精选文章邮件并附简短摘要，已吸引超过 21,691 名订阅者；读者反馈提到功能标志、LINQ、DiagnosticListener、Operation Result Pattern 和迁移 Azure Function 等主题，但页面未展开具体技术文章内容。

- 📚 **周刊定位**：C# Digest 是面向 .NET 开发者的每周精选技术通讯，订阅用户超过 21,691。
- 🧩 **内容形式**：通过每周邮件推送人工筛选文章并附简短摘要，帮助读者节省寻找有价值内容的时间并持续学习。
- 💬 **读者反馈**：读者称曾在工作中使用其中内容，并提到标准功能标志、LINQ、DiagnosticListener、Operation Result Pattern 以及迁移 Azure Function 等主题。
- ⚠️ **资料限制**：提供的文本是订阅推广页，未包含具体文章正文，因此无法进一步总结版本、API、实现机制或限制。

### [让开发者紧跟最新动态 – Bonobo Press](https://bonobopress.com/)

Bonobo Press 是一家自2013年起面向软件开发者、IT专业人士和技术人员发布简报的出版机构，覆盖超过94,000名读者，并提供面向技术细分人群的广告与联系渠道，帮助读者高效获取行业动态并为广告主连接技术决策者。

- 📈 **受众规模**：自2013年起持续服务超过94,000名软件开发者、IT专业人士和技术人员。
- 📚 **简报定位**：面向软件开发者、工程经理、技术负责人和CTO提供精选简报，特点是简洁、精炼并节省时间。
- 🎯 **广告触达**：可连接软件工程师、团队负责人、工程经理、CTO和IT决策者，并提供媒体套件供广告合作了解。
- 💬 **联系渠道**：页面提供联系方式，供读者咨询、提出建议或洽谈广告合作。

### [往期新闻通讯：第 1 页](https://reactdigest.net/newsletters)

总结失败：模型未返回符合格式的摘要。

### [隐私](https://reactdigest.net/privacy)

React Digest 的隐私政策说明其仅收集电子邮箱用于发送邮件简报，并围绕目的限定、合法公平收集、必要保留、安全保护、儿童隐私、数据访问与删除、反垃圾邮件和随时退订等作出承诺；该内容不是功能发布，核心是明确订阅用户数据的处理边界与权利。

- 🎯 **目的限定**：收集前或收集时明确目的，仅在实现指定目的及兼容目的时使用，除非获得个人同意或法律要求；只保留实现目的所需时间。
- 📦 **信息收集**：收集电子邮箱地址，用于发送邮件简报，不用于其他目的。
- 🛡️ **安全保护**：以合理安全措施防止个人信息的丢失、被盗以及未经授权的访问、披露、复制、使用或修改。
- ⚠️ **儿童隐私**：遵循 COPPA，不有意收集或存储 13 岁以下儿童信息，网站也不以吸引 13 岁以下儿童为目标；如发现相关情况可联系处理。
- 🔍 **数据访问**：依据英国《1998 年数据保护法》，用户可请求获取所持有的其个人数据，但受某些法律限制。
- ✅ **数据删除**：用户可请求删除其数据，并提供定位所需信息。
- 💬 **SPAM 政策**：存储邮箱仅用于发送简报，用户可随时通过邮件中的退订链接取消订阅；反对并禁止任何形式垃圾邮件。

### [媒体资料包 – Bonobo Press](https://bonobopress.com/media-kit/)

Bonobo Press 的媒体资料页介绍了其面向开发者、工程管理者和技术领导者的四个技术周刊的广告合作方案，核心是用高打开率、严格名单清理和活跃读者优先的定位吸引赞助，并提供订阅数、开放率、点击率、价格、投放格式与预订流程等完整信息，页面最后更新于 2026-10-19。

- 📊 **周刊矩阵**：Bonobo Press 运营四个技术周刊：Leadership in Tech、Programming Digest、C# Digest 和 React Digest，分别覆盖技术管理者、软件工程师、.NET 开发者和 React 前端开发者；订阅数为 21,077–29,158，独立打开率为 45.57%–53.41%，自然点击率为 11.38%–21.63%。
- 🎯 **受众特征**：Leadership in Tech 面向 CTO、工程负责人等采购决策者；Programming Digest 偏后端和全栈；C# Digest 偏 Windows/.NET 与企业场景；React Digest 偏前端。四个列表多数订阅者来自欧洲（35%–48%）和美国（30%–35%）。
- 📈 **投放表现**：官方称周刊互动率超过行业基准两倍以上，并通过严格名单清理优先保留活跃读者而非追求列表规模；赞助每期价格分别为 Leadership in Tech $2,570、Programming Digest $1,135、C# Digest $1,345、React Digest $1,375，预计广告点击 180–631，CPC $2.13–$7.64。
- 🔗 **二级展示**：Leadership in Tech 提供二级展示位 $1,799/期，React Digest 提供二级展示位 $962/期。
- 📝 **广告格式**：广告为纯文本并嵌入主内容，素材格式为链接 URL、少于 100 字符的标题、少于 400 字符的单段描述；文案截止时间为发布日前 4 天。
- 🗓️ **预订流程**：多数档期需提前 1–2 个月预订，时间敏感活动应至少在目标日期前 6–8 周联系；流程为需求沟通、可用档期规划、付款锁定排期、素材交付、上线和效果报告。
- 🏢 **合作伙伴**：近期合作伙伴包括 Okta、FusionAuth、GitLab、Datadog、OWASP、Snyk、MongoDB、Twilio、Pluralsight、O’Reilly、Retool、Webflow、Linode、WorkOS、PostHog 等，且不少伙伴会重复预订。
