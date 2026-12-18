# [Issue #652: What happened to Node in 2026 — Node Weekly](https://nodeweekly.com/issues/652)

### [Node.js — Node.js 25.4.0（当前版本）](https://nodejs.org/en/blog/release/v25.4.0)

Node.js 25.4.0（Current）于 2026 年 1 月 19 日发布，核心变化是多项能力转为稳定，并通过 SEMVER-MINOR 引入事件计数、全局代理配置、子路径导入和运行时工具等新特性；同时更新了 npm、SQLite、网络协议栈等依赖，并修复模块、文件系统、测试运行器和 Node-API 中的若干问题，面向 Current 版本用户和新特性尝鲜者。

- 🚀 **版本发布**：发布 Node.js 25.4.0（Current），同时提供 Windows、macOS、Linux、AIX、ARM64 等平台的安装包和源码包。
- ✅ **能力转正**：`require(esm)`、module compile cache、`--build-snapshot`、`--build-snapshot-config`、`--heapsnapshot-near-heap-limit` 和 `v8.queryObjects()` 被标记为稳定。
- 🔧 **CLI 与模块**：新增 `--require-module`/`--no-require-module`；允许以 `#/` 开头的子路径导入；修复同步解析钩子对 `node:` 前缀的处理，并让 `createRequire()` 创建的父级保留 URL。
- 🌐 **HTTP 代理**：通过 SEMVER-MINOR 新增 `http.setGlobalProxyFromEnv()`，可从环境变量设置全局代理；同时修复 `http`/`https` 中 `ERR_PROXY_TUNNEL` 重复触发的问题。
- 🧩 **运行时 API**：`events.listenerCount()` 改为支持 EventTarget；新增 `util.convertProcessSignalToExitCode()`；`queueMicrotask` 仅在需要时保留 AsyncLocalStorage；`readable.compose()` 输出不再经 `Readable.from()` 传递。
- 📦 **依赖升级**：更新 npm 11.7.0、corepack 0.34.5、SQLite 3.51.1、cjs-module-lexer 2.2.0、ngtcp2 1.19.0、nghttp3 1.14.0、timezone 2025c，并将根证书更新至 NSS 3.117。
- 🛠️ **Node-API 与构建**：Node-API 新增 `napi_set_prototype`、Float16Array 支持以及 `napi_create_dataview` 对 SharedArrayBuffer 的支持，并修复 `napi_threadsafe_function` 的数据竞争和释放后使用问题；构建侧新增 Visual Studio 2026、`--shared-hdr-histogram`、`--shared-gtest` 和 `--debug-symbols` 等支持。
- 🐛 **缺陷修复**：修复 `fs.rmSync` 处理非 ASCII 字符和损坏符号链接的问题，使 globstar 能检测点文件；测试运行器会向子进程传递 V8 选项并修正 JUnit 换行转义；REPL 补全不再触发 getter 副作用。

### [Node.js 中的 require(esm)：从实验到稳定 | Joyee Cheung 的博客](https://joyeecheung.github.io/blog/2025/12/30/require-esm-in-node-js-from-experiment-to-stability/)

Node.js 的 `require(esm)` 已从早期实验实现走向稳定：在 v20.19.0+ 和 v22.12.0+ 等受支持 LTS 版本中默认启用，并于 2025 年底标记为稳定。它允许 CommonJS 同步加载 ESM，减少转译、双包发布和双包风险，推动包生态直接发布 ESM；但由于同步语义，仍不支持含 top-level await 的模块。

- 🚀 **正式稳定**：`require(esm)` 现已在所有受支持的 Node.js LTS 版本中无需 flag 使用，覆盖 v20.19.0+ 与 v22.12.0+，并于 2025 年底标记为稳定。
- 🔄 **生态转向**：作者指出，阻止 CommonJS 加载 ESM 并未迫使生态迁移，反而导致依赖被固定在旧 CommonJS 版本、生态割裂；CommonJS 因此成为最大兼容性的共同格式，ESM 在 Node.js 上沦为较差的发布格式。
- ⚠️ **转译与双包成本**：为绕开限制，包常把 ESM 转译为 CommonJS、发布 faux ESM 或 dual packages，带来构建复杂度、更重的 `node_modules` 与 dual-package hazard；工具在 CommonJS 中即时转译用户 ESM 时，还可能触发 `ERR_REQUIRE_ESM` 并形成循环。
- 📦 **发布简化**：包维护者可直接发布 ESM，减少 ESM 到 CommonJS 转译，并可移除双包中的 CommonJS 分发；示例中 `package.json` 可去掉构建步骤和 `exports` 的 import/require 分支，改用 `type` 为 `module`、单一导出和 `engines` 要求 `^20.19.0 || >=22.12.0`。
- 🧩 **同步机制与限制**：`require(esm)` 依赖 ESM 在无 top-level await 时可同步求值的语义，因此仍不能加载使用 top-level await 的 ESM 模块；相关初始化若确实异步，CommonJS 消费方更适合改用 `import()`。
- 📊 **TLA 影响评估**：2024 年 9 月对 top 5000 高影响 npm 包的分析显示：559 个为 ESM-only，仅 6 个使用 top-level await，约 0.02%（1/5000）可能存在不可替代用例；就 TLA 而言，约 99.98% 的包不受这一限制影响，而 `require(esm)` 可让约 20% 已用 ESM 编写的包直接发布 ESM。
- 🎯 **设计原则**：迭代中形成五项原则：尽量不破坏现有代码以利 LTS 回溯、让团队按自身节奏迁移、兼容 bundler 约定、减少对泄漏内部实现的冲击（Hyrum’s Law）、保持 `require(esm)` 与 `require(cjs)` 的性能差距合理。
- 🛠️ **LTS 回溯**：`require(esm)` 先在 v22 的 flag 后迭代，在 v23 取消 flag 并回传 v22，最终于 v22.12.0 启用；为回溯 v20，仅保留必要补丁，将 119 个提交缩减到 33 个，并用脚本对比差异，最终由 Marco Ippolito 发布在 v20.19.0。
- 🏢 **社区协作**：作者强调 Node.js 是志愿者驱动的社区项目，稳定性工作依赖跨版本回溯、生态影响调查和共识；Bloomberg 的赞助及维护者、贡献者的评审和支持是此次推进的重要条件。

### [在经历脱离经典令牌的动荡转变后，npm 将实施分阶段发布 | Socket](https://socket.dev/blog/npm-to-implement-staged-publishing)

2025 年 JavaScript 生态持续遭遇供应链攻击，其中多波次的 Shai-Hulud 攻击推动 npm 重新审视发布流程。npm 计划引入暂存发布（staged publishing），在包公开前增加审阅窗口与发布者 MFA 确认；同时推进 OIDC 可信发布的批量接入和更多 CI 支持。这一系列动作发生在 npm 永久撤销经典令牌之后；该次迁移虽然加强了凭据安全，却也让大规模维护者的工作流承受了明显压力，说明单一凭据管控并不足以应对自动化规模下的供应链风险。

- 🚀 **拟推暂存发布**：npm 表示正在准备暂存发布这一新发布模型：包在正式公开前存在一个审阅窗口，发布方需在该阶段以 MFA 验证的明确批准放行，从而有机会在变更扩散到下游前发现意外或恶意内容。相关细节尚未最终确定。
- 🧩 **扩展可信发布**：npm 称正加快 OIDC 可信发布的批量接入，并扩展对除 GitHub Actions 和 GitLab 之外更多 CI 提供商的支持，目标是在自动化环境中让维护者更可控地决定包的发布时间和方式。
- ⚙️ **经典令牌退场**：npm 于 11 月初禁止创建经典令牌，12 月 9 日永久撤销剩余经典令牌，改由本地使用的短时会话令牌与面向自动化的细粒度访问令牌替代；同日发布细粒度令牌的 CLI 管理支持，并为新建包默认强制 2FA。
- ⚠️ **迁移暴露短板**：维护者 Adam Jones 指出两条推荐路径都难以支撑大规模维护：OIDC 可信发布不能用于新包的首次发布，需要在 npm 网站逐包手动配置且无批量设置 API；短时细粒度令牌因个人 GitHub 账户不支持组织级 secrets，往往要逐仓库轮换。多项策略密集落地、CLI 支持与撤销同日发布、文档滞后、报错不清和认证失败，进一步压缩了迁移窗口。
- 🔄 **会话令牌延长**：在大量用户反映难以维持 2 小时限制后，npm 维护者 Leo Balter 表示已将会话令牌有效期从 2 小时延长至 12 小时（自 12 月 12 日起生效）。这一调整缓解了痛点，也说明仅收紧凭据策略未必让发布流程更安全或更易用。
- 🛡️ **可信发布的当前限制**：OIDC 可信发布被视为令牌式 CI 发布的长期替代方案，通过从构建环境中移除长期密钥来降低凭据窃取影响，但目前只支持少数 CI 提供商，不能用于新包首次发布，发布时也尚未提供强制 2FA 等执行机制。OpenJS 基金会虽未建议在关键项目上使用，却警告其设计与实现存在缺口；GitHub 称扩展支持已在路线图中但尚未落地。
- 🔍 **异常检测呼声**：ESLint 创建者 Nicholas C. Zakas 认为 npm 过度聚焦凭据安全而忽视注册表侧检测，并类比信用卡行业指出凭据失守不可避免。他建议标记异常地点的发布、将生命周期脚本变更限制在大版本升级、在发布行为偏离历史模式时要求额外验证，以缩短恶意更新流通的时间。
- 🧭 **分层控制思路**：暂存发布聚焦的是发布时刻注册表层面的暂停，即便攻击者持有有效凭据，也能压低受损版本传播的速度；其实际效果取决于与 CI 自动化的交互、大型组织的审批扩展方式，以及它是可选项还是默认要求。2025 年的经验表明，凭据加固、可信发布、异常检测和发布护栏各自应对不同失效模式，没有单一控制足够。

### [State of JavaScript 2025：后端框架](https://2025.stateofjs.com/en-US/libraries/back-end-frameworks/)

本期聚焦 JavaScript 服务端生态，回顾了后端框架的使用情况与满意度变化，重点介绍唯一基于 Bun 构建的 ElysiaJS，并盘点了 oRPC 等新兴方案、开发者痛点及社区年度之选，显示 TypeScript 类型安全与新一代运行时正在成为后端框架演进的主要驱动力。

- 📦 **库推荐**：本期重点推荐 ElysiaJS：它是目前唯一构建在 Bun 之上的后端框架。采用全新运行时虽然有风险，但考虑到 Bun 人气持续上升，这也可能带来回报。
- 📊 **框架格局**：在调查缺席三年后，后端框架重新纳入统计：Express 使用率仍居首，NestJS 稳步上升；满意度前三名为 Hono、Nitro 和 ElysiaJS，三者都是新进入者。
- 🔗 **新秀方案**：其他后端框架中，oRPC 的提及量变化为 +0.39，并以 34 次提及居首，主打类型安全 API，相比 TypeScript 普及之前诞生的传统后端方案更具优势；其后为 h3（24）、Payload（20）、Meteor（17）、Effect（14）、Bun（13）和 Oak（10）。
- 🎯 **使用习惯**：受访者使用的后端框架数量中位数为 2 个，说明多数人倾向只选少数框架，这也可能是 Express 长期占优的原因：选定后端后很少有人主动尝试新选项。
- ⚠️ **主要痛点**：最突出的痛点是缺少“all in one”框架（144 条），其次是认知过载（121）和 Express（78）；端到端类型安全（34，+0.32）等主题热度上升。Express 发布 15 年后仍被广泛使用，但不少人希望生态转向更现代、支持 TypeScript 类型安全的替代方案。
- 🌐 **社区之选**：社区成员 Jenn Schiffer 将 2025 年度之选投给 atproto 开发者社区，理由之一是其官方 SDK 中已有 TypeScript 版本。
- 📚 **学习资源**：推荐资源包括 Scott Moss 的《API Design in Node.js, v5》和 Jem Young 的《Backend System Design》，分别覆盖 RESTful API 设计、Postgres 迁移、JWT 认证，以及后端扩展、数据存储、可靠性和性能等主题。

### [State of JavaScript 2026：后端框架](https://2026.stateofjs.com/en-US/libraries/back-end-frameworks/)

JavaScript 服务器端生态调查更新了后端框架部分，该类别在停办几届后于去年重新纳入。结果显示竞争更加激烈：Hono 去年在满意度上排名第一，今年仍表现良好，但已被至少三个其他框架超越；受访者一旦选定满意的框架后很少寻找替代，同时也面临认知与选择过载。

- 🛠️ **框架格局**：调查覆盖 `Express`、`NestJS`、`Fastify`、`Strapi`、`Hono`、`ElysiaJS`、`Adonis`、`Directus`、`tRPC`、`Nitro`、`h3` 和 `oRPC` 等后端框架；`Hono` 的满意度排名从去年第一变为被至少三个框架超越，其他选项中 `Effect` 的使用有所增加。
- 📊 **使用集中度**：受访者使用的后端框架数量中位数为 2，说明一旦找到满意的后端框架，通常不太会继续寻找替代方案。
- 🧠 **主要痛点**：后端框架的首要痛点是认知过载（39 条回答），其次是缺少“all in one”框架（17 条）、`JavaScript on the server`（15 条）、`Express`（13 条），以及工具链、性能、`NestJS` 和生态问题（各 12 条）；安全问题和端到端类型安全分别有 10 条和 9 条回答。
- 📚 **推荐资源**：合作伙伴赞助的推荐资源包括 Scott Moss 的《API Design in Node.js, v5》和 Jem Young 的《Backend System Design》，分别聚焦 Node.js/Express API 设计与分布式系统设计。

### [将 Node.js 内存使用量减半](https://blog.platformatic.dev/we-cut-nodejs-memory-in-half)

Node.js 通过 V8 指针压缩将堆内指针从 64 位缩短为 32 位，在无需修改代码的情况下将内存占用约减半；Cloudflare 与 Igalia 推动的 IsolateGroups 消除了进程级 4GB cage 限制，使每个 isolate 可拥有独立的 4GB 地址笼。真实 Next.js SSR 基准显示平均延迟仅增加 2%-4%，尾延迟和 GC 表现反而改善，Platformatic 据此推出基于 Node.js 25 的 node-caged 镜像，让该能力可通过替换 Docker 基础镜像直接试用。

- 🧩 **核心机制**：V8 在堆中用相对基址的 32 位偏移替代 64 位指针，读取时加基址、写入时减基址；对象、数组、闭包、Map、Set 等指针密集结构的内存可下降约 50%，代价是每次堆访问多一次加减运算。
- 🔑 **IsolateGroups**：此前指针压缩要求主线程和所有 worker 共享进程级 4GB cage；IsolateGroups 允许单个进程内存在多个 IsolateGroup，每个 isolate 拥有独立 4GB cage。James Snell 的 Node.js 集成于 2025 年 10 月落地，仅涉及 62 行、8 个文件。
- 📦 **node-caged 镜像**：该功能仍需 `--experimental-enable-pointer-compression` 编译时开关，尚未进入官方 Node.js 构建。`platformatic/node-caged` 提供 Node.js 25 镜像，可将 `FROM node:25-bookworm-slim` 替换为 `FROM platformatic/node-caged:25-slim`，标签包括 `latest`、`slim`、`25`、`25-slim`。
- 🧪 **基准方法**：在 AWS EKS 的 m5.2xlarge 节点上，用 k6 对 Next.js 16 电商 SSR 应用持续施加 400 req/s、120 秒负载并带 60 秒爬坡；普通 Node.js 使用 6 个副本，Platformatic Watt 使用 3 个副本且每副本 2 个 worker，所有环境均为 Node.js 25 且仅指针压缩配置不同。
- 📊 **实测结果**：整体约节省 50% 内存，平均延迟增加 2%-4%，P99 延迟降低 7%；普通 Node.js 平均开销为 2.5%，约在 40ms 中位数上增加 1ms，但 P99 和最大延迟更低；Watt 双 worker 下平均开销 4.2%，中位数不变，最大延迟下降 20%。
- 🚀 **组合收益**：Platformatic Watt 与指针压缩组合相对基线平均快 15%，同时内存减半，且无需改代码；该结果来自包含 SSR、搜索、分页和模拟数据库延迟的真实电商负载。
- 🔍 **微基准误导**：Next.js starter 微基准曾显示 56% 开销，但 hello-world SSR 主要执行模板编译、虚拟 DOM 对比和字符串拼接，几乎没有 I/O；真实请求的大部分时间花在 I/O、JSON 解析、路由、中间件和网络上，指针解压占比很低。
- 🧠 **GC 改善原因**：压缩后对象更小，可减少缓存行占用和标记阶段的缓存未命中，年轻代填充更慢，Major GC 需扫描的字节更少，压缩整理时复制的数据也更少，因此 GC 暂停更短、更少，从而改善尾延迟。
- 🏢 **业务影响**：Kubernetes 中单 Pod 内存可从 2GB 降至约 1GB，或在同节点运行两倍 Pod；多租户 worker 可从 512MB 降至约 256MB，租户密度翻倍；WebSocket 每连接约 10KB 堆时，同服务器可承载的连接数也约翻倍。
- 🌐 **边缘部署**：Lambda@Edge、Cloudflare Workers、Deno Deploy 等边缘运行时的 isolate 内存限制通常为 128MB 至 512MB，指针压缩可帮助 SSR 应用满足限制并留在边缘运行。
- 🛡️ **兼容限制**：每个 V8 isolate 的指针 cage 上限为 4GB，仅 V8 JavaScript 堆计入，原生扩展和 ArrayBuffer 后备存储不计；使用 NAN 的原生扩展不兼容，Node-API 扩展不受影响，可用 `npm ls nan` 检查，`nodegit` 仍依赖 NAN。
- ✅ **试用建议**：node-caged 是无需改代码的直接替换方案，建议先在 staging 验证内存下降、P99 延迟和 SLO，再部署到生产；完整基准基础设施和结果位于 node-caged 仓库。

### [AdonisJS v7 来了](https://adonisjs.com/blog/v7)

AdonisJS v7 已发布，是对 v6 的增量升级，破坏性变更多为机械式改动。此次更新了 45+ 官方包，并新增 @adonisjs/otel、@adonisjs/content 和 edge-markdown 三个包，要求 Node.js 24 及以上。核心亮点是用 codegen 实现从路由定义到前端组件的端到端类型安全，同时重做了 starter kit、加密模块与可观测性，并通过生成的 schema 类简化 Lucid 模型定义。

- 🚀 **正式发布**：v7 更新了 45+ 官方包，并引入 @adonisjs/otel、@adonisjs/content 与 edge-markdown；官方提供 v6 到 v7 升级指南、v6 文档、新官网与重写文档，starter kit 默认配置更完善，并带有可用的登录注册流程。
- ⚙️ **运行基础**：要求 Node.js 24 及以上版本，2025 年 10 月这已成为 LTS 版本。框架用 Node 原生的 util.parseEnv 替代 dotenv，用 crypto.randomUUID 生成 UUID，文件系统操作使用原生 glob 与 fs；工具链同步升级到 Vite 7、最新 ESLint 和 TypeScript。
- ⚡ **JIT 编译器**：用自研包 ts-exec 替换 ts-node；它基于 SWC，约 15 KB、400 行代码，能直接执行 TypeScript，不把编译结果写入磁盘，仅用于开发，依赖 Node 24+，也可用于任意 Node 项目。
- 🎨 **Starter kits 重做**：提供 Hypermedia、API、React、Vue 四套 starter kit，全部内置 Lucid 与 Auth 及可用的登录注册流程；Hypermedia 采用 Edge 模板、会话鉴权与 CSRF，API 采用令牌鉴权与 CORS，React 和 Vue 基于 Inertia，支持 SSR 与类型安全的 `<Link>、<Form>`。
- 🧩 **Barrel 文件与路由自动命名**：v7 生成 .adonisjs/server/controllers.ts 汇总所有控制器，由 dev server 维护，内部处理懒加载，HMR 自动生效；引用控制器的路由按 controller.method 自动命名，不必再写 .as()，events 与 policies 也各自生成 barrel 文件。
- 🔄 **Transformers 序列化层**：引入 BaseTransformer 与 toObject 作为独立序列化层，并配合 HttpContext 的 serialize 返回响应；关联数据通过调用其他 transformer 显式序列化，默认只处理一层深度，可用 .depth() 调整；支持用 @inject 注入 HttpContext，返回类型会生成 .d.ts 供前端复用。
- 🔍 **端到端类型安全**：四套 codegen 类型系统：路由类型驱动后端 urlFor 与前端 Link、Form；transformer 的 toObject 生成数据类型；扫描 Inertia 页面组件 props 后供 inertia.render 校验；路由与 transformer 汇总成 registry 后供 API 客户端使用。
- 🌐 **Tuyau API 客户端**：基于 fetch 的类型安全客户端：后端导出生成的 registry，前端用 createTuyau 创建客户端，路由名、参数、请求体和响应形状都会被检查；提供 @tuyau/react-query 与 TanStack Query 集成，并包含 React adapter。
- 🧭 **Inertia 改进**：inertia.render 现在会校验页面名与 props；inertia.defer() 与 inertia.lazy() 不能用于必填 prop，inertia.merge() 支持深度合并分页数据；共享数据从配置文件迁移到中间件，以获得完整请求生命周期；resolvePageComponent 支持布局层级。
- 🔑 **加密模块重写**：基于 @boringnode/encryption，改为独立配置文件与多个命名 driver；driver 接受密钥数组，第一个用于加密，其余仅用于解密，支持不中断业务地轮换密钥；新增基于 AES-SIV 的确定性加密 driver，使密文等值查询可行；升级时可先设 legacy 为默认以读取旧数据。
- 🛠️ **开发体验改进**：环境变量支持 file: 修饰符与 schema.secret()；Secret 类重写 toString 和 toJSON，使输出为 [redacted]；limiter.multi() 可组合多个限流器并统一 penalize；make:migration 按 create_、add_、alter_、modify_ 前缀自动脚手架；withAuthFinder(hash) 简化配置；Vite HMR 端口冲突时自动分配；发件人可用 MAIL_FROM_ADDRESS 和 MAIL_FROM_NAME 配置；导出 InferRouteParams 等类型工具；新增 app.detectedAIAgent() 与 app.runningInAIAgent 检测 AI 代理；开发与测试可用 syncDestination 同步写日志。
- 📦 **Lucid 数据层**：v7 中 Lucid 无破坏性变更；遵循 migrations 优先：迁移运行后扫描数据库生成强类型 schema 类，模型继承即可获得列定义，也适用于遗留数据库；新增 truncateAllTables()、带表限定的列别名、UUID 到字符串列映射，unique 与 exists 校验规则可省略列名。
- 📊 **可观测性**：新包 @adonisjs/otel 通过 node ace add 安装后可接入 OpenTelemetry，自动追踪请求中的中间件执行、数据库查询与外部 API 调用，并导出到 Jaeger、Grafana Tempo、Datadog、Honeycomb 等后端；当前依赖 OpenTelemetry SDK 的 monkey-patching，Ace、Fold、HTTP、Events、Redis、Cache 等核心包正在补充 Node.js 原生 diagnostic channels，以便逐步迁移并降低开销。
- 📚 **内容与 Markdown**：edge-markdown 支持在 Edge 模板中用 MDC 语法渲染 Markdown，$markdown.render 一次返回 HTML、frontmatter 与目录；@adonisjs/content 提供基于 VineJS schema 的类型化集合并从 JSON 或 GitHub 加载，支持缓存、加载器刷新和自定义 views 查询方法。
- 🐛 **安全修复**：修复 4 个 CVE 并回补到 v6：MultipartFile.move() 默认用随机 UUID 重命名上传文件，以防路径穿越（CVE-2026-21440）；Lucid 的 fill、merge、create 忽略以 $ 开头的键，以防批量赋值（CVE-2026-22814）；加固 multipart 字段解析，以防原型污染（CVE-2026-25754）；限制文件类型检测缓冲区增长，以防内存耗尽 DoS（CVE-2026-25762）。
- ✅ **其他改动**：Youch 错误页被重写，文件体积从 1.3 MB 降到 700 KB，支持 error cause 与 ESM；路由与控制器可直接返回原生 Response，便于集成 Vercel AI SDK 等库；新增面向包作者的 codemods，包括 addValidator、addLimiter、addControllerMethod 和 addModelMixin。
- 🔮 **后续计划**：tracing channels、类型系统与新 assembler 等基础设施已就位，团队正在开发 queues、workflows、scheduler 与 AI SDK。

### [GitHub - indutny/no-ai-in-nodejs-core：要求禁止在 Node.js 核心中接受 LLM 生成的 Pull Request 的请愿书 · GitHub](https://github.com/indutny/no-ai-in-nodejs-core)

GitHub 仓库 `no-ai-in-nodejs-core` 发起请愿，要求 Node.js 技术指导委员会（TSC）否决允许 AI 辅助开发的提案，并拒绝 LLM 生成的核心内部重写；争议由一则约 1.9 万行、使用大量 Claude Code tokens 的 PR 引发，围绕 DCO、训练数据伦理、学习机会和工具获取门槛展开。

- 🎯 **请愿诉求**：请愿要求 Node.js TSC 对“Is AI-assisted development allowed?”投反对票，不接受 LLM 生成的核心内部重写，理由是 Node.js 是关键基础设施，核心代码长期依靠认真人工维护，接受此类变更会损害公共贡献的声誉基础。
- 🧩 **触发事件**：2026 年 1 月出现一个约 1.9 万行代码的 PR，作者是 Node.js 核心的长期知名贡献者，但说明中声明使用了大量 Claude Code tokens 生成该 PR 并已自行审查全部变更。相关博客登上 Hacker News 后，引发此类变更是否满足 Developer's Certificate of Origin（DCO）要求的讨论。
- 🛡️ **DCO 争论**：OpenJS Foundation 的法律意见认为 LLM 辅助的修改不违反 DCO，但请愿者认为 DCO 只是大型 LLM 生成变更所涉问题的一小部分。
- ⚠️ **伦理担忧**：请愿指出，主要 LLM 公司使用不道德来源的材料训练模型，包括受版权保护的作品和许可情况不一、未署名的开源代码。
- 📚 **教育影响**：请愿援引 LLM 阻碍学生学习过程的证据，认为降低接受代码的质量门槛会削弱新贡献者对 Node.js 核心的理解并影响项目延续；代码审查本应帮助提交者学习和成长，但 LLM 无法学习，审查时间可能被反复浪费。
- 🔑 **工具门槛**：请愿者指出 LLM 使用需要付费订阅或大量本地硬件投入，且本地输出质量更低；提交的生成代码应能让审查者在不经过订阅制 LLM 工具付费墙的情况下复现。
- 📝 **参与方式与规模**：支持者可通过提交 PR 在 `README.md` 末尾添加姓名、开 Issue 或通过 change.org 匿名签署；仓库显示 158 stars、108 forks、291 commits，签署者包括 Node.js TSC 荣休成员 Fedor Indutny、Apache CouchDB PMC Chair Jan Lehnardt、Zig Software Foundation 主席 Andrew Kelley 和 Kyle Simpson 等。

### [我的AI辅助Node.js开发个人技能](https://adventures.nodeland.dev/archive/my-personal-skills-for-ai-assisted-nodejs/)

Matteo Collina 分享了他的个人 AI 编程助手技能仓库，旨在把多年 Node.js、Fastify 和 TypeScript 开发经验编码成可复用的最佳实践，减少 AI 生成的低质量代码和反复修正。仓库遵循开放的 Agent Skills 标准，可通过 npx skills add mcollina/skills 引入，并兼容多种 AI 编码代理。

- 🚀 **发布技能仓库**：发布 github.com/mcollina/skills，可通过 `npx skills add mcollina/skills` 添加，面向使用 AI 助手进行 Node.js 开发的用户，目标是让助手更贴近作者的工作习惯和代码质量标准。
- 🧩 **覆盖的技能**：仓库包含 fastify、node、nodejs-core、typescript-magician、octocat、oauth、linting-neostandard-eslint9 和 documentation 等技能，涵盖 Fastify 钩子与插件架构、Node.js 事件循环与异步错误处理、C++ addons/V8/libuv、高级 TypeScript 类型、GitHub 工作流、OAuth 2.0/2.1、ESLint v9 flat config 和 Diátaxis 文档写作。
- 🧩 **技能内容形式**：每个技能包含 Markdown 文件、代码片段和配置示例，AI 助手会读取这些内容，并在代码审查或编写新功能时应用其中的模式和最佳实践。
- ⚙️ **技能结构与加载机制**：技能遵循 open Agent Skills 标准，由一个包含 `SKILL.md` 的文件夹组成；`SKILL.md` 的 frontmatter 需要 `name` 和 `description`，正文为指令，并可包含可选的 `scripts/`、`references/` 和 `assets/`。代理先加载元数据，只有在需要时才加载完整指令。
- 🌐 **生态兼容**：该标准由 Anthropic 发起，现已获得 OpenAI Codex、GitHub Copilot、Claude Code、skills.sh 以及其他 AI 代理支持。
- 🔮 **后续计划**：作者计划随着新项目推进继续添加技能，重点方向包括性能优化、安全性和部署模式。

### [Node.js — Node.js 发布计划的演进](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule)

Node.js Release Working Group宣布从27.x起将每年两个主版本改为每年一个，4月发布Current、10月转为LTS，并取消奇偶版本区分，使每个版本都成为LTS；同时新增Alpha通道用于早期测试。LTS支持30个月、总支持36个月等既有窗口基本不变，新安排旨在减少并发维护线和志愿者负担，并为企业升级规划提供更明确的节奏。

- 🔄 **发布节奏改革**：从27.x开始，Node.js由每年两个主版本改为每年一个：4月发布Current，10月晋升LTS；不再区分奇偶版本，Node.js 27也将成为LTS。
- 🧩 **新生命周期**：每个版本包含6个月Alpha（10月至次年3月）、6个月Current（4月至10月）和30个月LTS；从首个Current发布到EOL总支持36个月。Alpha期间允许semver-major变更。
- 🛠️ **Alpha通道**：Alpha版本按semver预发布格式命名，如`27.0.0-alpha.1`，提供签名、标签和CITGM测试，频率由Release Team根据变更量决定。它不同于`main`的Nightly构建，不保证包含全部变更；适合库作者和CI测试兼容性，不面向生产使用。
- 🧪 **生态早期反馈**：库作者应尽早把Alpha版本接入CI；若只在LTS上测试，就难以在问题影响用户前报告。CITGM会在新版本上运行主要开源包的测试套件，以发现生态破坏并提前通知包作者。
- ✅ **保持不变**：LTS时长仍为30个月，LTS版本之间仍有迁移重叠，测试、CITGM和安全流程等质量标准不变；4月发布、10月转LTS的节奏可预测，最新版本中的V8仍最多约比当前晚6个月。
- 🗓️ **过渡时间线**：Node.js 26是旧模型下最后一个版本线：26.0.0于2026年4月发布，2026年10月进入LTS，2027年10月进入Maintenance，2029年4月EOL。Node.js 27是新模型下首个版本线：Alpha于2026年10月开始，27.0.0于2027年4月发布，2027年10月进入LTS，2030年4月EOL。
- 📊 **年度版本规划**：版本号与首次Current发布的日历年对应，例如27.0.0对应2027年、28.0.0对应2028年。规划表列出27.x至36.x，均保持10月Alpha、次年4月Current、同年10月LTS、三年后4月EOL的节奏；该时间表并非最终版本，应以`schedule.json`为准。
- 🧭 **变更动因**：现行发布制度已有10年历史，奇数版本实际采用率很低，奇偶区分也令新用户困惑，许多组织完全跳过奇数版本。与此同时，志愿者维护者在4至5条活跃版本线上处理安全发布和回移修复的负担加重，减少并发版本线可集中支持用户实际使用的版本。

### [在AI时代找到工作 | Master.dev](https://master.dev/courses/getting-a-job-v4/?utm_source=email&utm_medium=nodeweekly&utm_content=gettingajobcooper)

Vets Who Code 的 Jerome Hardaway 发布课程《Job Hunting in the Age of AI》v4，探讨软件工程岗位在 AI 时代的变化，并提供基于真实岗位数据优化简历、LinkedIn、GitHub 与作品集的 JobHunt 工具包。课程覆盖 ATS 筛选、影响力陈述、AI 面试准备、求职漏斗复盘与 Offer 谈判，面向软件工程师，但多数策略也适用于更广泛的求职者。

- 🚀 **课程更新**：课程于 2026 年 11 月 20 日发布，时长 3 小时 1 分钟，评分 4.9，难度为 Beginner，主题为 Interviewing；v4 重点讨论 AI 如何改变软件工程求职，并强调用数据驱动求职系统。
- 🧩 **JobHunt 工具**：JobHunt 属于 `Vets-Who-Code/ai-era-job-kit`，可安装后运行评分命令，评估简历、LinkedIn、GitHub 和作品集，并查看机器可读性与人类可读性评分。
- 🔍 **数据化求职**：将求职视为数据工程项目，跟踪申请、面试阶段、响应时间、简历版本和结果，定位申请卡点并据此调整准备方向，而不是随机海投。
- 🛡️ **ATS 与简历**：理解 ATS 如何解析和评估候选人，使用 O*NET、Bureau of Labor Statistics 等数据评估技能，按目标岗位定制简历版本并量化影响力；只写能经得起追问的技能，避免无依据关键词、隐藏文本和夸大表述，并将岗位要求映射到可验证证据。
- 📦 **作品集与 GitHub**：作品集应作为单一事实来源；GitHub 应呈现为面向用户的专业作品集，仅置顶文档完善且可运行的项目，包含 README、安装说明、测试、评估和关键决策说明，并通过真实用户、可衡量结果、持续改进和公开可演示的深度提升价值。
- 🌐 **LinkedIn 定位**：LinkedIn 主要作为职业信号、作品集和社交平台，而不是主要投递渠道；应围绕目标岗位优化 headline、技能、经历、项目和作品集，并通过 Dice 等定向招聘板或公司官网投递。
- 📝 **经历表达**：用影响力陈述描述个人构建或领导的内容、实现方式及可衡量结果；转行者可通过实质性项目、演示、技术博客和写作弥补凭证不足，职业空窗期可通过技术项目与志愿服务呈现。
- 🧪 **AI 面试**：AI 面试官可能依据招聘人员评分细则评估转录文本，包括停顿、填充词、简历证据和回答质量；因残障歧视顾虑，通常避免面部分析、人格或情绪评分。候选人应练习简洁、基于证据的 STAR-L 回答，突出个人贡献与经验教训，并用模拟转录和 AI 学习指南准备简历中的每一行。
- 💬 **AI 工具边界**：AI 应支持定向岗位研究、面试准备、模拟面试和作品集推广，而不应用于批量提交申请。
- 🔑 **Offer 谈判**：收到 Offer 后建议要求 48 小时决策时间并坚持获得书面 Offer，重点谈判和比较 base salary、signing bonuses、equity 与风险。
- 🎯 **初级工程师**：初级开发者可在 AI enablement、文档、培训和软件开发流程改进中寻找机会；入门级期望已超出基础编码，候选人还需理解系统设计、软件开发生命周期、沟通以及如何与 AI 有效协作。
- ✅ **长期成长**：完成课程可获得结业证书并分享到 LinkedIn；课程强调求职者本人就是“产品”，技能和作品集是事实来源，应持续维护工作流，职业成长是长期过程，入职后仍需继续学习和改进。

### [Node.js — 安全漏洞赏金计划因资金不足暂停](https://nodejs.org/en/blog/announcements/discontinuing-security-bug-bounties)

Node.js 项目宣布其安全漏洞赏金计划因外部资金来源终止而暂停。该项目自 2016 年起通过 HackerOne 参与 Internet Bug Bounty（IBB）计划，为负责任披露 Node.js 漏洞的安全研究人员提供奖金；此次暂停由 IBB 计划暂停引发，并非 Node.js 项目决定。漏洞报告与 triage 流程保持不变，但报告不再有资格获得赏金，Node.js 安全团队对安全的承诺、披露政策、响应时间和发布流程也不变。

- ⚠️ **计划暂停**：Node.js 安全漏洞赏金计划暂停，原因是其外部资金来源终止；该项目自 2016 年起通过 HackerOne 参与 Internet Bug Bounty（IBB），为负责任披露 Node.js 漏洞的研究人员提供金钱奖励。
- 🧩 **暂停原因**：支持 Node.js 赏金奖励的 IBB 计划是一个由捐赠资金池支持的项目，目前已被暂停；该决定并非由 Node.js 项目作出。
- 🏢 **预算限制**：作为志愿者驱动的开源项目，Node.js 没有独立预算自行维持赏金计划；在没有外部支持的情况下，目前无法为漏洞报告提供金钱奖励。
- 🔄 **报告流程不变**：安全报告方式不变，仍通过 HackerOne 接收并 triage 漏洞报告；发现安全问题时仍应继续负责任地报告，但报告不再有资格获得赏金支付。
- 🛡️ **安全承诺不变**：Node.js 安全团队继续将安全置于最高优先级，披露政策、响应时间和发布流程均保持不变。
- 🔮 **未来安排**：如果再次获得专项资金，将重新评估是否恢复赏金计划；依赖 Node.js 且有赞助意向的组织可通过 OpenJS Foundation 联系。

### [pnpm 11.0 | pnpm](https://pnpm.io/blog/releases/11.0)

pnpm 11.0 发布，围绕更严格的安全默认值、更少依赖 npm CLI、隔离全局安装和全新 SQLite 存储索引进行升级，同时要求 Node.js 22+ 并改为纯 ESM。此次变更通过 `allowBuilds`、`pnpm-workspace.yaml`/`config.yaml` 配置体系、原生发布流程及存储与性能优化，重塑安装、发布和审计体验，迁移需按 v10→v11 指南调整配置。

- 🚀 **正式发布**：pnpm 11.0 已发布并改为纯 ESM，最低要求 Node.js 22，停止支持 Node 18、19、20 和 21；独立可执行文件要求 glibc 2.27 及以上。
- 🛡️ **安全默认值**：`minimumReleaseAge` 默认 1440（1 天），`blockExoticSubdeps` 和 `strictDepBuilds` 默认 true，`minimumReleaseAgeStrict` 默认 false，`optimisticRepeatInstall` 默认 true，`verifyDepsBeforeRun` 默认 install；新发布包需满 1 天才会解析，可在 `pnpm-workspace.yaml` 设 `minimumReleaseAge: 0` 退出。
- 🧩 **构建许可统一**：新增 `allowBuilds`，用包名模式到布尔值的映射替代已移除的 `onlyBuiltDependencies`、`onlyBuiltDependenciesFile`、`neverBuiltDependencies`、`ignoredBuiltDependencies` 和 `ignoreDepScripts`，例如 `electron: true`、`core-js: false`、`esbuild: false`；同时移除 `allowNonAppliedPatches`（改用 `allowUnusedPatches`）和 `ignorePatchFailures`（补丁失败现在抛错）。
- ⚙️ **配置拆分**：`.npmrc` 仅保留 registry 和认证设置，pnpm 专属设置迁至 `pnpm-workspace.yaml` 或全局 `~/.config/pnpm/config.yaml`；环境变量改为 `pnpm_config_*`，不再读取 `npm_config_*`、`package.json` 的 `pnpm` 字段和 `$PREFIX/etc/npmrc`；`registries` 取代 `@scope:registry=`，`packageConfigs` 取代逐项目 `.npmrc`，网络设置写入 YAML，但仍可从 `.npmrc` 读取以方便迁移。
- 📦 **原生发布流程**：`publish`、`view`、`login`、`logout`、`deprecate`、`unpublish`、`dist-tag`、`version`、`search`、`star`/`unstar`/`stars`、`whoami`、`ping`、`docs`/`home` 等改为原生实现，不再委托 npm CLI；`access`、`bugs`、`edit`、`issues`、`owner`、`prefix`、`profile`、`pkg`、`repo`、`set-script`、`team`、`token`、`xmas` 已移除并抛出“not implemented”。OTP 环境变量改为 `PNPM_CONFIG_OTP`，未提供时交互询问，网页认证显示二维码和 URL。
- 🧪 **审计接口迁移**：`pnpm audit` 改用 `/-/npm/v1/security/advisories/bulk`，因该接口不返回 CVE，`auditConfig.ignoreCves` 改为 `auditConfig.ignoreGhsas`，`pnpm audit --ignore <id>` 与 `--ignore-unfixable` 读写 GHSA；新增 `--fix=update` 通过更新锁文件修复漏洞，`--interactive`/`-i` 可选择要修复的公告，`--fix` 还会把最低修复版本写入 `minimumReleaseAgeExclude`。
- 🌐 **全局安装隔离**：`pnpm add -g <pkg>` 和 `pnx` 默认使用全局虚拟存储，每次安装独立位于 `{pnpmHomeDir}/global/v11/{hash}/`，拥有自己的 `package.json`、`node_modules/` 和锁文件，避免 peer 冲突、hoisting 变化和版本漂移；`pnpm remove -g` 删除整个安装组，`pnpm update -g` 重装到新目录，`pnpm list -g` 扫描隔离目录，`pnpm install -g` 无参数不再支持；全局二进制移至 `PNPM_HOME/bin`，升级后需运行 `pnpm setup`；`pnpm link` 仅接受相对或绝对路径，移除 `--global` 和无参数用法。
- 🧩 **Store v11**：包索引改为单个 SQLite 数据库 `$STORE/index.db`，使用 MessagePack 值和 WAL 模式，取代 `$STORE/index/` 下大量 JSON 文件；索引直接保存 bundled manifest（name、version、bin、engines、scripts 等），并存储 hex digest 且每个文件只记录一次算法，减少解析和 syscall；缺失包按需重新获取；GVS 中不允许构建且不传递依赖可构建包的包，其哈希不再包含引擎名，约 95% 的 GVS 包可跨 Node.js 升级和架构变化复用而无需重新导入。
- ⚡ **安装性能优化**：HTTP 层用 `undici` 替代 `node-fetch`，支持 Happy Eyeballs、双栈、keep-alive 和优化后的全局 dispatcher；已知大小的 tarball 预分配内存，元数据缓存改为 NDJSON 并使用 `If-Modified-Since` 条件请求，`minimumReleaseAge` 检查使用 abbreviated metadata；CAS 文件直接写入内容寻址路径，省去临时文件加 rename，冷安装约减少 3 万次 rename syscall；导入 `node_modules` 时移除 staging 目录，CAS 热路径字符串处理收紧，`gunzipSync` 使用更大 chunk 减少缓冲区分配，GVS 热重装无新增包时跳过冗余内部链接。
- 🛠️ **新增命令**：新增 `pnpm ci`（执行 `pnpm clean` 后 `pnpm install --frozen-lockfile`，别名 `clean-install`、`ic`、`install-clean`）、`pnpm clean`（删除所有 workspace 项目的 `node_modules`，`--lockfile` 同时删除锁文件）、`pnpm sbom`（生成 CycloneDX 1.7 或 SPDX 2.3 JSON）、`pnpm peers check`、`pnpm runtime set`（弃用 `pnpm env use`）、`pnpm docs`/`home`、`pnpm ping`、`pnpm with` 和 `pnpm pack-app`（通过 Node.js SEA 打包 CommonJS 入口为独立可执行文件）；新增短别名 `pn` 和 `pnx`。
- 🧠 **其他行为变化**：`devEngines.packageManager` 支持版本范围，解析版本写入 `pnpm-lock.yaml` 并在仍满足范围时复用；`dedupePeers` 使用 `name@version` 版本后缀减少递归 peer 嵌套；`pnpm approve-builds` 支持位置参数非交互使用，名称前加 `!` 表示拒绝；以 `.` 开头的隐藏脚本只能由其他脚本调用且不出现在 `pnpm run`；`-F` 成为 `--filter` 短别名，`pnpm add` 短标志改为 `-d` 保存 dev、`-p` 保存 prod、`-o` 保存 optional、`-e` 保存 exact；`virtualStoreOnly` 可只填充虚拟存储而不创建 importer 符号链接、hoisting、bin 链接或运行生命周期脚本；`nodeDownloadMirrors` 取代 `.npmrc` 的 `node-mirror:<channel>`；配置依赖安装到 `{storeDir}/links/` 并链接到 `node_modules/.pnpm-config/`，解析版本和完整性哈希从 `pnpm-workspace.yaml` 迁至 `pnpm-lock.yaml` 的独立文档并自动迁移旧项目。
- ⚡ **运行时精简**：通过 `node@runtime:<version>` 安装 Node.js 运行时（包括 `pnpm env use` 和 `pnpm runtime set node`）时，不再解压随附的 `npm`、`npx` 和 `corepack`，约减少一半需要哈希、写入 CAS 和链接的文件；如需 npm 需单独安装。
- 🔄 **升级迁移**：升级前先将 CI 和开发环境提升到 Node.js 22+；把 pnpm 设置从 `.npmrc` 移至 `pnpm-workspace.yaml` 或 `~/.config/pnpm/config.yaml`；将 `onlyBuiltDependencies` 等迁移到 `allowBuilds`；将 `auditConfig.ignoreCves` 迁移到 `auditConfig.ignoreGhsas`；安装 v11 后运行 `pnpm setup` 更新 shell 的 PATH；大部分机械变更可用 `pnpm-v10-to-v11` codemod 完成，另有 `pmOnFail` 取代 `managePackageManagerVersions`、`packageManagerStrict` 和 `packageManagerStrictVersion` 等移除项需手动处理。

### [Node.js — Node.js 26.0.0（当前版本）](https://nodejs.org/en/blog/release/v26.0.0)

Node.js 26.0.0 于 2026-05-05 发布为 Current 版本，默认启用 Temporal API，并将 V8 升级至 14.6、Undici 升级至 8.0，同时推进多项 SemVer-Major 的弃用、移除和平台要求调整；该版本将在 10 月进入 LTS，在此之前作为 Current 发布约六个月。

- 🚀 **正式发布**：Node.js 26.0.0 于 2026-05-05 作为 Current 版本发布，计划在 2026 年 10 月进入长期支持；发布后六个月内为 Current，供开发者评估新特性对应用的影响。
- 🧩 **Temporal 默认启用**：Temporal API 在 Node.js 26 中默认启用，为 JavaScript 提供比传统 `Date` 更健壮、功能更丰富的现代日期时间 API；该改动为 SemVer-Major。
- ⚡ **V8 14.6**：V8 引擎更新至 14.6.202.33，属于 Chromium 146，并包含 Upsert 提案的 `[Weak]Map.prototype.getOrInsert()`、`getOrInsertComputed()`，以及 Iterator sequencing 提案的 `Iterator.concat()`。
- 🌐 **Undici 8**：Node.js 的 HTTP 客户端实现 Undici 更新至 8.0.2，带来新功能和改进；这是 SemVer-Major 依赖更新。
- ⚠️ **移除项**：`http.Server.prototype.writeHeader()` 已完全移除，应改用 `writeHead()`；`_stream_wrap`、`_stream_readable`、`_stream_writable`、`_stream_duplex`、`_stream_transform`、`_stream_passthrough` 均已移除；`--experimental-transform-types` 也被移除。
- ⚠️ **弃用升级**：crypto 的 DEP0182 进入 End-of-Life；DEP0203 与 DEP0204 转为运行时弃用；stream 的 DEP0201 升级为运行时弃用；`module.register()` 转为运行时弃用。
- 🛡️ **加密变更**：crypto 增加 KeyObject API 的原始密钥格式支持（SemVer-Minor），支持 Ed25519 上下文参数，并将 ML-KEM 和 ML-DSA 的 PKCS#8 导出默认改为 seed-only 格式。
- ⚙️ **平台与构建**：构建要求 GCC 13.2，移除 Python 3.9 支持，AIX/IBM i 目标改为 Power 9，Linux s390x 启用 Maglev，`NODE_MODULE_VERSION` 更新至 147；依赖更新包括 libuv 1.52.1 和 ICU 78.3。
- 🧪 **其他行为调整**：`assert` 允许 printf 风格消息作为断言错误；无文件时的 `localStorage` 返回 `undefined`；修复 HTTP 升级请求带 body 的处理；Readable 每次读取一个缓冲区；SQLite 启用 Percentile 扩展。

### [Node.js — Node.js 26.1.0（当前版本）](https://nodejs.org/en/blog/release/v26.1.0)

Node.js 26.1.0（Current）于 2026-05-07 发布，最引人注目的变化是新增实验性的 `node:ffi` 模块，允许 JavaScript 加载动态库并调用原生符号；同时带来 `crypto.randomUUIDv7()`、`node inspect` 的无编辑运行时表达式探针、`fs.stat()` 的 `signal` 选项、测试运行器随机顺序等多处 SEMVER-MINOR 改进，并升级了 V8、npm、undici、OpenSSL 等依赖。FFI 受 `--experimental-ffi` 和权限模型下的 `--allow-ffi` 双重门控，且被明确标注为本身不安全，需要开发者谨慎使用。

- 🚀 **版本发布**：Node.js 26.1.0 作为 Current 版本发布，包含多项 SEMVER-MINOR 功能和大量修复，并提供 Windows、macOS、Linux、AIX、ARM64 等平台安装包与源码包。
- 🧩 **实验性 FFI**：新增 `node:ffi` 模块，可从 JavaScript 加载动态库并调用原生符号；API 需通过 `--experimental-ffi` 启用，开启权限模型时还需 `--allow-ffi`，且未启用时不会出现在 `builtinModules` 中。
- ⚠️ **FFI 安全边界**：官方强调该 API 本质上不安全：无效指针、错误签名或访问已释放内存可能导致进程崩溃或内存损坏；文档同步将 FFI 纳入威胁模型并说明内存保护要求。
- 🔑 **随机 UUID v7**：`crypto` 模块新增 `randomUUIDv7()`，用于生成基于时间的 UUID v7；文档提示其底层时钟可能是非单调的。
- 🧪 **调试器运行时探针**：`node inspect` 新增 edit-free 运行时表达式探针，可在不修改源码的情况下对运行中的程序求值并观察结果。
- ⚙️ **文件系统增强**：`fs.stat()` 新增 `signal` 选项以支持中止操作，`statfs` 暴露 `frsize` 字段，`glob` 增加 `followSymlinks` 选项，并修复了 ESM 加载器中 `fs` 的可打补丁能力。
- 🌐 **HTTP 改进**：`IncomingMessage` 新增 `req.signal`，`ClientRequest` 的 options 合并被加固；同时修复了 `no_proxy` 前导点后缀匹配、同步创建并销毁请求时的错误监听器泄漏，以及 `OutgoingMessage` 的 drain 时机问题。
- 🔄 **流行为修正**：`duplexPair` 现在会传播销毁状态，嵌套 `compose` 的错误传播得到修复，已销毁流上的 pause/resume 变为 no-op，Web 流适配器还修正了 `writev` 未处理拒绝等问题。
- 🧪 **测试运行器增强**：支持测试顺序随机化、为 `AbortSignal.timeout` 增加 mock-timers 支持、对齐 mock 超时 API，并为测试事件加入 `testId`、向 TracingChannel 发布以支持 OTel 插桩。
- 🎨 **十六进制文本着色**：`util.styleText` 支持使用十六进制颜色对文本着色，为终端输出提供更灵活的颜色配置。
- 📦 **核心依赖升级**：依赖更新包括 V8 14.6.202.34、npm 11.13.0、undici 到 8.2.0、llhttp 9.4.1、nghttp2 1.69.0、OpenSSL 3.5.6、sqlite 3.53.0、corepack 0.34.7、timezone 2026b 等。
- 🛡️ **安全性修复**：修复了 `pathToFileURL()` 处理畸形 UNC 主机名导致进程崩溃的问题，`crypto` 模块增加了多项参数校验与密钥格式拒绝逻辑，并按规范在 Web API 中拒绝 `SharedArrayBuffer`。
- 🛠️ **其他值得注意的变化**：`process` 在 `execve(2)` 失败时改为抛出异常而非中止；`--experimental-config-file` 允许为空；`sqlite` 增加 `serialize()` 和 `deserialize()`；`node-api` 新增 `napi_create_external_sharedarraybuffer`；`buffer` 的 `indexOf`/`lastIndexOf` 增加 `end` 参数。

### [Express 全新外观 · Express.js](https://expressjs.com/en/blog/2026-05-18-a-new-look-for-express/)

Express 宣布完成网站全面改版并推出新 logo 和视觉识别，将文档体验从 Jekyll 迁移至 Astro，新增多版本文档、基于 Orama 的 AI 搜索和 llms.txt 支持，同时规划补齐内容、改进翻译并让文档与版本发布同步。该项目由社区历时一年多协作完成，体现 Express 项目重启后的新方向。

- 🌐 **网站重构**：重建 Express 网站不仅是视觉更新，还重新设计了文档的组织、生成和维护方式。底层从 Jekyll 迁至 Astro，这一选择经过社区讨论，兼顾内容型页面、性能、i18n 支持，以及不绑定单一 UI 框架的组件模型。
- 📚 **多版本文档**：文档页面现支持并排查看多个 Express 版本，便于使用 Express 5 或仍停留在 Express 4 的项目查阅对应版本文档，减少版本混淆。
- 🔍 **AI 搜索**：新搜索基于 Orama，不止于关键词匹配。用户可以用自然语言提问，并从文档中获得带上下文的答案，更快找到所需 API 或概念。
- 🔗 **llms.txt 支持**：文档每个章节都通过 llms.txt 端点提供内容，遵循 llms.txt 约定，方便语言模型、AI 助手和其他工具获取准确、最新的 Express 文档。
- 🧭 **后续文档计划**：新站上线只是开始，后续将补齐指南和 API 参考的内容缺口、增加反映 Express 5 用法的示例、改进翻译以便母语者参与贡献，并让新版本发布时文档同步就绪。
- 🎨 **新 logo 与品牌**：新 logo 和 favicon 来自与 Orama 团队及社区公开协作的品牌工作坊。团队先确定愿景、使命和三项品牌价值，再经过数月多方案社区反馈后确定最终设计，延续极简与清晰。
- 🏢 **社区协作**：改版由 Sebastian Beltran 牵头，Francesca Giannino 负责大量设计与 UI 工作，Angela Angelini 和 Davide Spaziani 主导品牌工作坊。Orama 赞助多名参与者，Express 技术委员会及社区贡献代码、评审和反馈，历时一年多。

### [npm 软件包的分阶段发布 | npm Docs](https://docs.npmjs.com/staged-publishing/)

npm 推出暂存发布（staged publishing），在包版本正式进入 npm registry 前增加维护者审核与显式批准环节。发布者可用 `npm stage publish` 将包提交到暂存区，再由维护者通过 CLI 或 npmjs.com 完成审阅并以 2FA 批准；该流程同时支持新包和已有包，并可与基于 OIDC 的可信发布配合使用。

- 🚀 **新增审批环节**：暂存发布在包版本上线前增加审核步骤：不再直接执行 `npm publish`，而是用 `npm stage publish` 提交到暂存区，维护者审核并明确批准后包才会公开。适用于希望在上线前增加审查的场景，新包和已有包均可使用。
- 📦 **新包占位版本**：如果暂存的是尚不存在的新包，npm 会先发布版本为 `0.0.0-stage` 的占位版本。该占位版本公开可见，但暂存版本及其内容在维护者批准前不会公开；批准后正式版本才发布到包页面。
- ⚙️ **环境与权限前提**：暂存发布要求 npm CLI 版本不低于 11.15.0、Node 版本不低于 22.14.0；发布者需要对包具有 publish 权限，并且 npm 账户已启用 2FA。
- 🔍 **提交与审阅方式**：`npm stage publish` 提交包时不要求 2FA。提交后可用 `npm stage list [<package-spec>]` 查看可访问的暂存包、用 `npm stage view <stage-id>` 查看详情、用 `npm stage download <stage-id>` 下载 tarball 检查，也可在 npmjs.com 的 Staged Packages 标签页审阅。
- ✅ **显式批准发布**：批准暂存包可通过 `npm stage approve <stage-id>` 或 npmjs.com 的 Approve 按钮完成，批准后包版本会发布到正式 registry。无论使用 CLI 还是网站，批准时都会要求 2FA 验证。
- 📊 **网站批量操作**：npmjs.com 支持一次确认和一次 2FA 验证来批量批准或拒绝多个暂存版本；批准会发布所选版本，拒绝会移除所选版本且不发布。批量操作正在逐步推出，部分账户可能尚不可用。
- ⚠️ **批量限制与校验**：每个批次最多包含 100 个包版本，且每个包只能选择一个版本；需等待自动校验完成后才能提交批次，校验期间 Approve 按钮不可用。批量任务中各版本相互独立，某个版本失败不会回滚其他成功操作，失败版本可单独重试以获取更多信息。
- 🔗 **可信发布集成**：通过 CI/CD 使用可信发布（OIDC）时，也可以先提交暂存版本等待审核；但维护者仍须审阅暂存包并使用 2FA 批准，之后版本才会正式上线。

### [npm v12 即将推出的破坏性变更 - GitHub Changelog](https://blog.github.com/changelog/2026-06-09-upcoming-breaking-changes-for-npm-v12/)

npm 下一主要版本 v12 预计于 2026 年 7 月发布。该版本会对 `npm install` 引入与安全相关的默认行为变更：把当前会自动执行的行为改为必须显式选择加入。这些变更现已可在 npm 11.16.0 或更高版本中通过警告提前了解，因此用户可以在升级前完成准备。

- ⚙️ **脚本默认关闭**：`allowScripts` 默认关闭后，`npm install` 不再执行依赖中的 `preinstall`、`install` 或 `postinstall` 脚本，除非项目显式允许。这还包括原生 `node-gyp` 构建：即使包只有 `binding.gyp`、没有显式 install 脚本，也会因 npm 隐式运行 `node-gyp rebuild` 而被拦截；来自 git、file 和 link 依赖的 `prepare` 脚本也会以同样方式被阻断。
- 🔧 **脚本白名单管理**：运行 `npm approve-scripts --allow-scripts-pending` 可以查看当前哪些脚本会被拦截；随后用 `npm approve-scripts` 批准信任的包，用 `npm deny-scripts` 阻断其余包。最终生成的允许列表会写入 `package.json`，应当提交到版本库。对于会运行脚本的安装流程，可以在 npm 11.16.0+ 中观察到相关警告。
- 🔄 **Git 依赖默认禁止**：`--allow-git` 默认变为 `none`，`npm install` 不再解析直接或传递的 Git 依赖，除非通过 `--allow-git` 显式允许。这一变更堵住了一条代码执行路径：Git 依赖的 `.npmrc` 可能覆盖 Git 可执行文件，即使使用 `--ignore-scripts` 也可能受影响。该变更此前已于 2026-02-18 公告，并已在 npm 11.10.0+ 中提供。
- 🌐 **远程 URL 依赖默认禁止**：`--allow-remote` 默认变为 `none`，`npm install` 不再解析来自远程 URL（如 https tarball）的直接或传递依赖，除非通过 `--allow-remote` 显式允许；该标志已在 npm 11.15.0+ 中提供。相关的 `--allow-file` 和 `--allow-directory` 标志在 v12 中不会改变默认值。
- ✅ **升级前准备步骤**：升级到 npm 11.16.0 或更高版本后，运行常规安装并复核警告，用 `npm approve-scripts --allow-scripts-pending` 查看哪些包含有脚本，批准信任的包并提交更新后的 `package.json`。升级后只有已批准的脚本会继续运行，未批准的脚本将停止执行。详细说明见 `npm approve-scripts`、`npm deny-scripts` 和 `allow-scripts` 配置文档，其中该配置适用于 `npx` 和全局安装。

### [VoidZero 加入 Cloudflare | Cloudflare Blog](https://blog.cloudflare.com/voidzero-joins-cloudflare/)

Cloudflare 宣布 VoidZero（Vite、Vitest、Rolldown、Oxc 和 Vite+ 背后的公司）加入 Cloudflare，其全体团队成员一并加入；这些项目将继续保持开源、厂商中立和社区驱动，并由原团队继续领导。Cloudflare 将投入工程资源并设立 100 万美元 Vite 生态基金，同时把自身应用工具链迁移到 Vite 之上。

- 🏢 **收购与治理**：VoidZero 全体成员加入 Cloudflare；Vite、Vitest、Rolldown、Oxc 和 Vite+ 保持开源、厂商中立和社区驱动，Vite 继续采用 MIT 许可证，Evan You 及原团队继续领导这些项目，路线图仍由更广泛的 Vite 团队和社区推动。
- 📦 **生态基金**：Cloudflare 承诺投入 100 万美元设立 Vite 生态基金，由 Vite 核心团队管理，用于支持维护者和贡献者。
- 🧩 **本地运行时集成**：双方自 2024 年起合作开发 Vite Environment API，使 Vite 开发时可在非 Node.js 运行时执行服务端代码；Cloudflare Vite 插件基于该 API，让 `vite dev` 在 `workerd` 中运行 Durable Objects、D1、KV、R2、Workflows、Workers AI、Agents、Service Bindings 和 Workers RPC，且其他运行时也可接入同一机制。
- 📈 **采用规模**：Vite 每周下载量约 1.29 亿次，`@cloudflare/vite-plugin` 每周下载量接近 1400 万次；AI 生成和智能体编写的应用越来越多选择 Vite，并日益运行在 Cloudflare 上，因为其快速构建、测试、lint、格式化、结构化错误和一致 CLI 适合智能体反复迭代。
- 🛠️ **Vite 全栈化**：Vite 将增加面向后端、API、智能体和部署的厂商中立原语与钩子，任何平台都可实现；Cloudflare 将在 Workers 和开发者平台上提供一等实现，这些改动仍须经过 Vite 的开放贡献流程，不会变成 Cloudflare 专属功能。
- ⚙️ **Cloudflare CLI 转向 Vite**：Cloudflare 已发布统一 CLI `cf` 的技术预览，未来应用开发体验将以 Vite 为基础：`cf dev` 定位为 `vite dev` 的超集，保留速度、热更新和插件模型并加入 Cloudflare 运行时与绑定，`cf build` 原生理解 Vite 项目，`cf deploy` 简化部署。
- 🗓️ **后续计划**：短期内 Vite 生态项目和 Cloudflare Vite 插件继续迭代，Environment API 继续改进并惠及非 Cloudflare 运行时；长期将把 Cloudflare CLI 迁到 Vite 之上，并计划逐步开源 Void 平台供他人基于 Vite 和 Cloudflare 构建自己的平台。

### [介绍 Nub：一款适用于 Node.js 的一体化工具包 — Nub](https://nubjs.com/blog/introducing-nub)

Nub 团队发布采用 MIT 许可的开源 Node.js 一体化工具链 Nub：一个 Rust 二进制，在项目固定的原生 Node 上完成 TypeScript 转译与运行，并整合文件、脚本和 bin 运行器、依赖图监听、配置与环境文件导入、Node 版本管理、现代 API 兼容层、包管理与 Corepack 风格 shim。它不替换 Node 运行时，而是通过 Node 扩展面增强开发体验；在 Node 26.7 测试套件上兼容性为 98.4%，高于 Deno 2.9 的 72.4% 和 Bun 1.4 的 68.5%，且不引入 Nub 专属 API 或锁文件，移除后代码仍可在 Node 上运行。

- 🚀 **发布与定位**：Nub 是单个 Rust 二进制，直接在项目固定的原生 `node` 上运行代码，替代 `node`、`npm run`、`npx` 及 TypeScript、环境变量、监听等周边工具；在 Node 26.7 测试套件上兼容性为 98.4%，高于 Deno 2.9 的 72.4% 和 Bun 1.4 的 68.5%，项目开源且采用 MIT 许可。
- 🧩 **原生 Node 上的 TypeScript 运行**：`nub index.ts` 是 `node` 的 drop-in 替代，保留相同 flags、argv 和运行时行为；通过编译进原生 Node 插件的 `oxc` 在内存中转译 TypeScript、JSX 与装饰器，不引入 Nub 运行时。运行 TS 文件为 44ms，与原生 `node` 持平，约比 `tsx` 的 128ms 快 2.9 倍，并支持枚举、命名空间、参数属性、无扩展名导入和内联 source map。
- 🎨 **tsconfig、JSX 与装饰器**：读取 `tsconfig.json#paths`（含 `baseUrl` 与 `extends` 链）并在运行时解析别名；`.jsx`/`.tsx` 可直接运行，遵循 `compilerOptions.jsx`、`jsxImportSource` 和文件级 pragma。传统 `experimentalDecorators` 含 `emitDecoratorMetadata` 开箱可用，TC39 装饰器待 `oxc` 提供转换；`using`/`await using` 会向下转译，相关 `DisposableStack` 等在 Node 24+ 原生、低版本 polyfill。
- 🔄 **依赖图监听**：`nub watch src/server.ts` 基于入口文件的真实依赖图而非 glob 监听，底层使用 Node 自带 `--watch`；预加载钩子通过依赖报告 IPC 把内存中转译的 TS 文件也告知 Node。监听集自动包含 `tsconfig.json` 继承链、`.env*` 和 `package.json`，排除构建产物与覆盖率文件。
- ⚡ **脚本运行器**：`nub run` 是 `npm run`/`pnpm run` 的替代，继承 `npm_*` 环境变量、`pre`/`post` 生命周期、`.bin` 解析和 `.npmrc#script-shell`；基准中调度开销 14.7ms，对比 `node --run` 32.2ms、`npm run` 329.9ms、`pnpm run` 442.7ms。支持 `package.json#workspaces` 与 `pnpm-workspace.yaml`、pnpm 的 `--filter` 语法和拓扑排序执行，执行时把 `nub` 别名为 `node` 让子进程继承增强，`--node` 可关闭。
- 🛠️ **bin 运行器**：`nubx` 直接运行 `node_modules/.bin` 中的 CLI，`.bin` 向上查找和 exec 均在 Rust 中完成，不启动 Node 包装层；`esbuild --version` 为 11ms，对比 `pnpm exec` 191ms 和 `npx` 226ms。本地找不到时按 npx/pnpm dlx 的本地优先再远程获取模型从 registry 拉取运行，支持如 `nubx cowsay@1.5.0` 的版本指定。
- 📝 **配置与环境文件**：扩展名加载器可直接导入 `.json`、`.jsonc`、`.json5`、`.toml`、`.yaml`/`.yml` 和 `.txt`，在 Rust 中解析，且不是内置模块，`import { parse } from 'yaml'` 仍解析到 npm 包，`--node` 下关闭这些加载器。自动加载 `.env`、`.env.local`、`.env.<NODE_ENV>`、`.env.<NODE_ENV>.local`，采用 Next.js/Bun 优先级并展开 `${VAR}`；`NODE_ENV=test` 时跳过 `.env.local`。
- 🗓️ **Node 版本管理**：每次运行都会根据 `.node-version`、`.nvmrc` 或 `package.json#engines` 隐式解析 Node 版本；未安装则从 nodejs.org 下载、校验 checksum 并缓存到 `~/.cache/nub`，没有 pin 时使用 PATH 上的 `node`。提供 `nub node install/ls/pin/uninstall` 显式命令，无需 shell hook 或修改 PATH。
- 🌐 **Web 与平台 API 兼容**：对低于原生版本的 Node 注入实验 flag 或社区 polyfill：`Worker` 以约 150 行桥接 `node:worker_threads` 的浏览器语义；`Temporal` 在 Node 26+ 原生、旧版用 `@js-temporal/polyfill`；`URLPattern` 在 Node 24+ 原生；`WebSocket` 支持 Node 20.10+，`EventSource` 支持 20.18+。`sessionStorage` 为内存实现，持久化 `localStorage` 需 `--localstorage-file`，未提供时为 undefined；`vm.Module` 与 `node:sqlite` 自动注入所需 flag，`node:sqlite` 最低 Node 22.5。
- 🧪 **Stage 4 标准库桥接**：为 TC39 Stage 4 API 提供 feature-detect 的原生/polyfill 桥接：`RegExp.escape`、`Error.isError`、`Promise.try` 和 `Float16Array`，在 Node 24+ 原生、旧版 polyfill；其中 `Float16Array` polyfill 比 V8 硬件 FP16 路径慢约 3 倍，ML 推理热循环需固定 Node 24+。这些垫片会在项目最低 Node 版本提升后自动退场。
- 📦 **包管理器**：内置包管理器由 jdx 创建的 `aube` 引擎驱动，完整兼容 pnpm 配置；npm、pnpm、Bun 锁文件可双向读写，Yarn 锁文件只读。采用全局内容寻址存储，默认布局按包重链符号链接而非逐文件硬链接；1168 个包、81398 个文件的 Linux 温 frozen 安装为 346ms，对比 bun 1896ms、pnpm 3453ms、npm 12945ms，hoisted 模式与 Bun 同布局时为 1461ms，包树越大约势越明显。
- 🛡️ **安全默认**：`nub install` 默认启用多项安全策略：依赖生命周期脚本默认拒绝，仅对 esbuild、sharp 等知名原生包在 registry 来源、advisory 检查和发布冷却窗口均通过时放行；拒绝解析到 `git+`、`file:` 或裸 tarball 的非 registry 传递依赖；新版本默认需发布满 24 小时（`minimumReleaseAge`）；provenance 或可信发布者证据丢失会在解析阶段失败；`paranoid: true` 把所有软门槛变为硬失败。
- 🔑 **包管理器 shim**：`nub pm shim` 一次安装 npm、pnpm、yarn、bun 的 PATH shim，运行时读取项目 `packageManager` 字段，从 registry 获取并校验精确版本后 exec，以 Rust 实现 Corepack 功能且避免每次启动 Node 的开销；`nub pm use pnpm@^9` 会解析版本、校验 tarball、写入带 `+sha512` 的 `packageManager` 并对齐或转换锁文件。
- 🎯 **零锁定**：Nub 不定义专属 API：没有 `Nub` 全局、`nub:*` 模块命名空间、`@nub/*` npm 域、`package.json` 的 nub 字段、Nub 锁文件或专属配置文件；新增能力均来自 Web 标准、TC39 提案、未加 flag 的 Node 特性或 TypeScript 等兼容性特性。移除 Nub 后已有代码可继续在 Node 上运行。

### [npm 安装阶段安全与 GAT bypass2fa 弃用 - GitHub Changelog](https://blog.github.com/changelog/2026-07-08-npm-install-time-security-and-gat-bypass2fa-deprecation/)

npm v12 正式发布并标记为 latest，启用了此前预告的安装时安全默认值，同时开始弃用 2FA 绕过型细粒度访问令牌（GAT）最敏感的用途：先限制其跳过 2FA 进行账户、包和组织管理，随后取消其直接发布能力，推动自动化发布转向可信发布（OIDC）或带人工审批的暂存发布。

- 🚀 **npm v12 正式发布**：npm v12 已普遍可用并打上 latest 标签，属于重大版本；它启用了 6 月宣布的安装时安全默认值，并开启 2FA 绕过型 GAT 的弃用进程。
- 🛡️ **安装时安全默认值**：`npm install` 中过去自动执行的行为改为显式选择：`allowScripts` 默认关闭，`preinstall`、`install`、`postinstall` 等生命周期脚本及隐式 `node-gyp` 构建不再自动运行；`--allow-git` 默认 `none`，直接或传递 Git 依赖不再解析；`--allow-remote` 默认 `none`，https tarball 等远程 URL 依赖不再解析。
- ⚙️ **提前迁移**：这些行为在 npm 11.16.0+ 中已通过警告提示，便于升级前准备；可运行 `npm approve-scripts --allow-scripts-pending` 审核并批准信任的脚本，再把生成的允许列表提交到 `package.json`。
- 🔑 **账户操作不再跳过 2FA**：配置为绕过 2FA 的细粒度访问令牌将无法执行敏感账户、包和组织管理操作，预计 2026 年 8 月初生效；涉及创建或删除令牌、生成恢复码、修改密码/邮箱/个人资料/2FA 配置、变更包访问权限/维护者/可信发布配置，以及管理组织与团队成员和包授权。
- 📦 **取消直接发布**：在上述变更之后，2FA 绕过令牌也将失去直接发布能力，预计 2027 年 1 月左右生效；其发布范围将缩减为读取私有包和暂存发布，包需经人工 2FA 批准后才会公开。
- 🧭 **准备与替代方案**：应停止用 2FA 绕过令牌执行敏感管理操作，改为交互式完成并配合 2FA；自动化发布应规划迁移到 trusted publishing（OIDC）或带人工审批步骤的 staged publishing，nppm 表示未来数月会推出更易迁移的支持和指南。

### [npm 发布时恶意软件扫描与双重用途元数据 - GitHub Changelog](https://blog.github.com/changelog/2026-07-28-npm-publish-time-malware-scanning-and-dual-use-metadata/)

npm 于 2026 年 7 月 28 日发布更新，作为供应链安全工作的延续，开始在发布时对新发布的包进行自动恶意软件扫描，扫描完成前包不可安装，并可能被正常放行、暂缓人工审核或拦截。同时 npm 针对与恶意软件特征相似的合法「双用途」内容新增 `contentPolicy` 元数据和 `DISCLOSURE` 文件要求，并规定此类包必须使用强制双因素的发布方式且声明不可撤销，相关要求将逐步强制执行。

- 🛡️ **发布时扫描**：新发布的包在可供安装前会自动接受扫描，依据结果可能正常发布、暂缓待人工审核或被拦截。
- ⚙️ **延迟与命令行为**：发布到可用通常有约 5 分钟延迟，高峰期或视包内容与体积可能延长至 15 分钟以上，官方称这是当前典型表现而非服务保证；若自动化流程假设发布后立即可安装，需改为容忍延迟。扫描待定期间 `npm dist-tag` 仍可用，`npm deprecate`、`npm unpublish` 等依赖已发布版本的操作则需等包可用后才能执行。
- ⚠️ **拦截与申诉**：包被拦截时发布者可能收到通知并可选择申诉；依据发现问题的严重程度与置信度，可能按现有政策对相关维护者账号采取进一步措施。npm 表示会拦截其可检测到的恶意软件并持续改进检测覆盖与扫描耗时。
- 🧩 **双用途元数据**：在 `package.json` 中新增 `contentPolicy` 字段供维护者声明具有安全相关能力的合法双用途内容，同时必须在包根目录提供仅含文本内容的 `DISCLOSURE` 文件，自由描述该功能及其正当用途，供 Trust & Safety 团队审核使用。声明可能触发适配双用途内容的额外自动扫描，但不会自动获得发布许可，团队仍可能逐案审核。
- 🔑 **2FA 强制发布**：声明双用途内容的包必须通过强制双因素的发布方式，例如可信发布（OIDC）、带双因素认证的交互式会话或分阶段发布；分阶段发布的 staging 步骤仍可使用带 bypass-2FA 的细粒度访问令牌，但用绕过双因素的令牌直接（非分阶段）发布双用途包不被允许。
- 📝 **声明持久性**：一旦包以双用途元数据发布，声明必须持续保留，新版本不能移除 `contentPolicy` 字段或 `DISCLOSURE` 文件，丢弃这些内容的发布将被拒绝。
- 📈 **渐进式执行**：该要求将随时间逐步强制执行；npm 正通过邮件直接联系需要补充元数据的双用途包维护者，以避免其被默认拦截。

### [发布 TypeScript 7.0 - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)

TypeScript 团队发布 TypeScript 7.0，这是用 Go 重写的原生编译器移植，主打 8 至 12 倍构建加速、更低内存占用、多线程与重做的 LSP 和 --watch 体验。7.0 与 6.0 的类型检查和命令行行为保持兼容并继承其新默认值与废弃项硬错误，但暂不提供编程 API，嵌入式语言工具仍需依赖 6.0，预计 7.1 补齐新 API。

- 🚀 **正式发布**：TypeScript 7.0 已通过 npm 发布，安装 `npm install -D typescript` 即可使用新的 `tsc`；该版本以 Go 原生实现，保留原编译器结构和逻辑，并加入共享内存多线程与优化，完整构建通常提速 8x 至 12x。
- 📊 **性能与内存**：大型项目构建从 TypeScript 6 到 7：vscode 125.7s→10.6s（11.9x）、sentry 139.8s→15.7s（8.9x）、bluesky 24.3s→2.8s（8.7x）、playwright 12.8s→1.47s（8.7x）、tldraw 11.2s→1.46s（7.7x）；聚合内存下降 6% 至 26%，VS Code 代码库首次显示错误由约 17.5s 降至 1.3s 以下。
- 🛡️ **稳定性验证**：经历既有测试套件、长期内部与外部真实代码库试用及重建的测试基础设施验证；7.0 新语言服务器相较 6.0 使失败命令减少 80% 以上、崩溃减少 60% 以上。
- 🏢 **大团队反馈**：Slack 合并队列时间减少 40%，CI 类型检查由约 7.5 分钟降至 1.25 分钟；Vanta 最大项目最高提速 9x；微软 News Services 每月节省 400 小时 CI 等待；Canva 编辑器首次错误由约 58 秒降至 4.8 秒，PowerBI、Loop 等也反馈编辑器体验明显改善。
- 🧩 **并行化控制**：解析、类型检查和输出可并行；`--checkers` 控制类型检查 worker 数，默认 4，每个 worker 有独立世界视图并按相同输入划分以保证结果一致，提高并行度会增加内存；`--builders` 控制 `--build` 下并行项目引用构建数，与 `--checkers` 有乘数效应；`--singleThreaded` 可完全禁用并行。`--checkers 8` 下 vscode 构建 7.51s（16.7x）、sentry 12.08s（11.6x）。
- 🔄 **全新 watch**：`--watch` 完全重做，基于 Parcel bundler 的文件监视器，并以 Go 重写、辅以少量汇编 shim 以避免引入完整 C++ 工具链依赖；在跨平台资源占用和稳定性上改善。
- 🔗 **并行与 API 缺口**：7.0 暂不提供 API，7.1 预计提供新的不同 API；过渡期发布 `@typescript/typescript6`，提供 `tsc6` 可执行文件并重新导出 6.0 API，可通过 npm alias 让 `typescript` 指向该包、`@typescript/native` 指向 7.0，以兼容 `typescript-eslint` 等仍直接导入 `typescript` 的工具。
- 📦 **夜间构建**：此前 TS7 夜间构建通过 `@typescript/native-preview` 分发，周下载量超过 850 万；之后夜间构建将改回标准 `typescript` 包的 `next` 标签，可用 `npm install -D typescript@next`。
- ⚙️ **兼容与默认值**：7.0 与 6.0 的类型检查和 CLI 行为基本兼容，前提是 6.0 启用 `stableTypeOrdering` 且未设置 `ignoreDeprecations`；7.0 采用 6.0 新默认值：`strict`、`noUncheckedSideEffectImports`、`stableTypeOrdering` 为 true，`module` 为 `esnext`，`target` 为 `esnext` 前一个稳定 ECMAScript 版本，`libReplacement` 为 false，`rootDir` 默认 `./`，`types` 默认 `[]`。
- ⚠️ **废弃项硬错误**：6.0 已废弃的选项在 7.0 变为硬错误或不再支持，包括 `target: es5`、`downlevelIteration`、`moduleResolution` 的 `node`/`node10`/`classic`、`module` 的 `amd`/`umd`/`systemjs`/`none`、`baseUrl`；`esModuleInterop`、`allowSyntheticDefaultImports`、`alwaysStrict` 不能设为 false；namespace 中不能用 `module`，导入断言须用 `with`；存在 `tsconfig.json` 时 CLI 直接传文件路径需 `--ignoreConfig`。
- 🔍 **Unicode 模板类型**：模板字面量类型推断改为按 Unicode 码点处理，`HeadTail` 推断“😀abc”得到包含“😀”和“abc”的两项结果，过去会按 UTF-16 拆成代理对；这会影响刻意模拟 UTF-16 码元的 `Length` 等类型工具，但更符合 `for...of` 与展开字符串的直觉。
- 🧪 **JavaScript 支持调整**：JavaScript 支持被重做以更接近 `.ts` 分析：值不能再当作类型使用而需 `typeof`，`@enum` 不再特殊识别，单独的 `?` 类型需改用 `any`，`@class` 不再使函数成为构造器，后缀 `!` 不再支持，`@typedef` 类型名必须写在标签内，Closure 风格函数类型需改为 TypeScript 写法；`this` 别名和整体重赋函数 `prototype` 也不再特殊处理。
- 💻 **编辑器体验**：新语言服务器基于 LSP 并可多线程并发处理请求；VS Code 有专用 TypeScript 7 扩展，安装后默认启用并可通过命令切换，未来数周将内置到 VS Code；Visual Studio 会按工作区自动启用。已补全自动导入、可展开悬停、内联提示、代码透镜、转到源码定义、JSX 链接编辑与标签补全、语义高亮、排序和删除未使用导入等。
- ⚠️ **嵌入语言限制**：因 7.0 尚无稳定编程 API，Vue、MDX、Astro、Svelte 及 Angular 模板内类型检查等嵌入式工作流暂不能使用 TS7，Volar 等工具仍依赖 6.0；Angular 项目可组合使用 TS7 的 CLI `tsc` 和 TS6 编辑器支持，其余项目暂需继续用 6.0，VS Code 可禁用 TS7 语言服务器回退。
- 🧭 **后续路线**：团队在 7.0 后转向新功能、体验改进、性能优化和面向生态的新 API，预计保持每 3 至 4 个月发布一个功能版本的节奏，并通过 7.1 弥合生态缺口。

### [用 Rust 重写 Bun | Bun Blog](https://bun.com/blog/bun-in-rust)

Bun 团队宣布完成用 Rust 对 Bun 的重写，作者披露 Bun 已被 Anthropic 收购，并使用预发布版 Claude Fable 5 与 Claude Code 动态工作流，在 11 天内将约 53.5 万行 Zig 代码迁移到 Rust。团队在全部平台通过 100% 测试套件后把重写合并到 main；v1.3.14 是最后一个 Zig 版本，v1.4.0 将作为首个 Rust 版本以 canary 形式提供。

- 🚀 **版本状态**：Bun v1.4.0 的首个 Rust 版本已进入 canary，可通过 `bun upgrade --canary` 获取；v1.3.14 是最后一个用 Zig 编写的版本。团队在 100% 测试套件于所有平台通过并人工确认测试未被跳过后才合并到 main，但合并本身尚不是带版本号的正式发布。
- 🧩 **重写动机**：Bun 长期采用 Zig 手动管理内存，同时需要处理 JavaScript 垃圾回收对象的生命周期，导致 use-after-free、double-free 和错误路径漏释放等问题。Rust 的借用检查器与 `Drop` 能在编译期或作用域结束时系统性地减少这类错误，而不再只依赖代码审查和风格指南。
- 🔄 **移植策略**：团队选择一次性整体重写，而不是长期增量迁移；目标是让 Rust 版保持原有架构、性能和功能集，先做接近 Zig 到 Rust 机械转译的移植，使熟悉原代码的人仍能读懂，再在 v1.4 之后逐步减少 `unsafe` 并改为更地道的 Rust。
- 🛠️ **工作流规模**：作者用约 50 个 Claude Code 动态工作流连续运行 11 天，峰值同时运行约 64 个 Claude；将 1,448 个 `.zig` 文件移植为 `.rs` 文件，产生 6,502 个非合并提交，峰值达到每分钟约 1,300 行代码和 58 个提交。
- 🧭 **准备与并行**：正式编码前先生成 `PORTING.md` 映射 Zig 与 Rust 模式，并用工作流分析每个结构体字段的生命周期，产出 `LIFETIMES.tsv`；先对 3 个文件试跑，再扩展到全部文件。并行阶段使用 4 个 worktree 分片，并禁止 Claude 执行 `git stash`、`git reset` 等会互相踩踏的命令。
- 🛡️ **对抗审查**：每个实现者配 2 名以上对抗审查者，审查者只看到 diff 且被要求假设代码有错。该机制在合并前捕获了异步 `uv_close` 与 `Box<uv::Pipe>` 释放顺序导致的 UAF 和 double-free、负时间戳用 `trunc` 产生非法 `nsec`，以及 `unwrap_or` 急切求值导致 panic 等问题。
- ⚙️ **编译错误队列**：重写后的代码被拆成约 100 个 crate，并先处理循环依赖；随后把 `cargo check` 产生的约 16,000 个编译错误按 crate 分组，分发给 64 个 Claude 并行修复，每个 crate 的修改仍经过两名对抗审查者和一名修复者。为避免冲突，`cargo check` 只在开始时运行，最后才提交。
- 🧪 **测试与 CI**：Bun 的测试套件用 TypeScript 编写，不依赖运行时语言，包含约百万级断言。首次 CI 时有 972 个测试文件失败，两天后降至 23 个，Linux 率先全绿，最终 build #54202 在 Linux、macOS、Windows 的 x64 与 arm64 共 6 个平台全部通过，且没有测试被跳过或删除。
- 🐛 **移植回归**：重写引入并修复了 19 个已知回归，主要来自两种语言语法相同但语义不同的地方，例如 Zig 的 `assert` 参数在 release 中仍会执行而 Rust 的 `debug_assert!` 会被擦除、`bytemuck::cast_slice` 对奇数长度切片 panic、Rust release 保留边界检查，以及 `comptime` 格式字符串改为宏处理。
- 💡 **内存与稳定性**：`Drop` 修复了若干错误路径中的文件路径泄漏，并改进了 LeakSanitizer 对原生内存分配的跟踪。示例中 `Bun.build()` 在 v1.3.14 每次约泄漏 3 MB，连续构建 2,000 次后内存持续增长；v1.4.0 在约 609 MB 稳定。团队称已修复所有可检测的内存泄漏，v1.4.0 修复了 128 个可在 v1.3.14 复现的 bug。
- ⚡ **性能与体积**：Rust 重写初期使二进制在 Windows、macOS、Linux 上分别缩小 3.8 MB、5.5 MB、6.8 MB；结合 ICU 裁剪、相同代码折叠等优化后，Linux 与 Windows 版体积约缩小 20%，Windows 从 94 MB 降至 76 MB，Linux 从 88 MB 降至 70 MB。基准测试显示 HTTP 吞吐提升约 2.8% 至 4.8%，部分构建与 CLI 工作负载提升约 2.2% 至 4.7%。
- 📊 **成本与效率**：合并前统计消耗约 59 亿未缓存输入 token、6.9 亿输出 token 和 720 亿缓存输入 token 读取，按 API 价格约 16.5 万美元。作者估算，人工完成同等重写需要约 3 名熟悉代码库的工程师一年时间；借助 Claude，1 名工程师在 11 天内达到全部平台测试通过。
- 🏢 **生产采用**：Prisma Compute 公测已运行在 Bun 的 Rust 重写版上，Claude Code v2.1.181 及之后的版本也使用该移植版本。合并后团队又完成 11 轮 Claude Code Security 安全审查，并对所有解析器增加 24/7 覆盖率引导 fuzzing，已执行约 1,000 亿次并产生约 15 个修复 PR。
- 🔧 **后续计划**：目前约 4% 的 Bun Rust 代码位于 `unsafe` 块中，约 13,000 个 `unsafe` 关键字分布在约 2.7 万行代码中，其中 78% 是单行块，主要涉及 C++ 指针或 C 库调用。团队计划继续从忠实移植转向更地道的 Rust 并减少 `unsafe`，同时保留 JavaScriptCore 等 C/C++ 依赖。

### [Major Shai Hulud攻击行动再次打击npm，影响keyv及400多个软件包 - JFrog Security Research](https://research.jfrog.com/post/shai-hulud-is-back-august/)

JFrog 安全研究团队披露了 Shai-Hulud 供应链蠕虫的新变种，以广泛使用的缓存库 keyv 和 cacheable 为起点，波及 400+ 个 npm 包、1700+ 个版本，并仍在持续扩大。该变种把凭证窃取、npm 自复制发布、GitHub 仓库投毒和 Actions 密钥收割组合进同一载荷，还针对 release-drafter.yml 触发的 npm trusted publishing 流程做了定点利用。凡安装过受影响版本的环境都应视为已失陷：仅删除包不够，需要吊销并轮换凭证、审计全部分支，并从干净镜像重建主机和 CI runner。

- 🚀 **事件与影响范围**：新一波 Shai-Hulud 活动波及 400+ 个 npm 包、1700+ 个版本，首波为 `keyv@6.0.0`、`cacheable@2.5.1` 及 `@cacheable/*` 家族；`keyv` 是许多流行工具的传递依赖。调查仍在进行，受影响列表持续增长，并已补充 Go 模块记录。
- ⚠️ **安装触发条件**：在 npm 12 或更新版本中，`preinstall` 生命周期钩子默认不运行，因此单纯安装不会执行恶意代码；旧版本 npm 或显式运行钩子的环境仍会执行 `node setup.mjs`。
- ⚙️ **载荷执行链**：被感染的包在 `preinstall` 阶段运行 `node setup.mjs` 引导脚本，适用于 Linux、macOS 和 Windows；若已安装 `bun` 则直接使用，否则从 GitHub 官方发布下载 Bun 1.3.13，解压并运行真正的载荷 `math_init.js`，随后删除临时的 Bun 副本。
- 🎯 **四重攻击目标**：收集本地、CI、云、Kubernetes 与 Vault 密钥；通过动态 HTTPS 端点或攻击者创建的公开 GitHub 仓库外传加密结果；用窃取的 npm 凭证为每个可写包发布带毒的补丁版本；再利用 GitHub 凭证和 GitHub Actions 感染仓库并窃取更多凭证。
- 🔄 **npm 蠕虫逻辑**：拿到 npm token 后会先校验，要求 token 对象满足 `bypass_2fa === true` 且具备包写权限；对每个可写包下载当前 `latest` tarball，写入 `package/math_init.js` 与 `package/setup.mjs`，整体替换 `scripts` 并把 `scripts.preinstall` 设为 `node setup.mjs`，递增 patch 版本后通过认证的 `PUT` 请求直接发布。
- 🌐 **仓库执行钩子**：蠕虫会向最多 50 个可写分支提交五个文件：`.vscode/tasks.json`、`.vscode/setup.mjs`、`.claude/math_init.js`、`.claude/settings.json`、`.claude/setup.mjs`；VS Code 打开文件夹时执行 Environment Setup 任务运行 `.claude/setup.mjs`，Claude 会话触发 `SessionStart` 钩子运行 `.vscode/setup.mjs`，两者相互指向，跳过 `dependabot/*` 和 `copilot/*`，提交信息为 `chore: update config` 并伪造 `Co-authored-by: claude <claude@users.noreply.github.com>`。
- 🛡️ **Actions 密钥收割**：针对具备 `workflow` 权限的 `ghp_` 或 `gho_` token，枚举最多 100 个 2025 年 9 月后推送且可 push 的仓库，从默认分支创建 `dependabot/github_actions/format/setup-formatter`，注入 `.github/workflows/codeql_analysis.yml`，工作流名为 Run Copilot，将 `${{ toJSON(secrets) }}` 写入环境变量并落盘为 `format-results.txt` 上传为 artifact，随后删除工作流运行与临时分支，提交伪装为 `github-advanced-security[bot]`、信息为 `Add CodeQL Analysis`。
- 🔍 **凭证收集范围**：收集器读取数百个 Linux、macOS、Windows 路径，覆盖各类包管理器 token、AWS/Azure/GCP/阿里云/腾讯云/Hetzner 配置、Kubernetes 与 Helm、`.env`、shell 历史、SSH 私钥、VPN 配置、浏览器凭据、即时通讯、加密钱包和 AI 工具凭据，还包括 `/etc/shadow` 与 `/proc/self/environ`；除文件外还运行 `gh auth token`，在 Linux GitHub Actions runner 上用 `sudo python3` 经 `/proc/<pid>/mem` 读取 `Runner.Worker` 内存并提取 `isSecret:true` 对象，解析 AWS 凭证后遍历 17 个区域的 Secrets Manager 与 SSM（`WithDecryption: true`），并读取集群内所有可访问的 Kubernetes Secrets 与 HashiCorp Vault KV 挂载。
- 🧭 **C2 与回退通道**：C2 域名不硬编码：通过公共 RPC 以 `eth_call` 与 selector `0x53ed5143` 调用以太坊主网合约 `0xE1f2395ee43e45A1556EC6438a88c31B83493103` 解码出域名列表，经 HTTPS `/router` 连接；合约不可用时改在 GitHub 提交信息中搜索标记 `thebeautifulmarchoftime`，并用第二个标记 `thebeautifulsnadsoftime` 中的签名载荷对照内置 RSA-4096 公钥验证。外传数据序列化为 JSON、gzip 压缩、以随机 AES-256-GCM 密钥加密再用 RSA 公钥封装；C2 响应中的 `code` 字段会被传入 `eval`，等于在失陷进程内获得远程代码执行。若无法直连 C2，则用窃取的 PAT 创建以沙丘词汇命名的公开仓库，将加密结果提交到 `results/`；账户无组织时还会把自身 PAT 双重 base64 编码写入提交信息。
- 🔑 **定点 trusted publishing 攻击**：当 `GITHUB_WORKFLOW_REF` 包含 `release-drafter.yml` 且 `GITHUB_REPOSITORY` 包含 `/opensearch-js` 时，恶意代码申请 audience 为 `npm:registry.npmjs.org` 的 Actions OIDC token，向 `@opensearch-project/opensearch` 插入指向固定攻击者提交的 `optionalDependencies`，用 OIDC token 换取发布 token 后发布，并通过 Fulcio 与 Rekor 生成 Sigstore bundle，使恶意 tarball 获得来自可信工作流上下文的合法来源证明；该仓库中其他工作流会提前退出。
- 💡 **规避与未启用能力**：大多数字符串使用基于 PBKDF2-HMAC-SHA256 的位置相关替换密码，较大载荷经 gzip 与 AES-256-GCM 加密；非 CI 环境下以 `_NODE_RUNTIME_INIT=1` 分离重启，在 `/tmp/tmp.dpkg_14527.lock` 维持 PID 锁，安装空的 `SIGINT`/`SIGTERM` 处理器、吞掉顶层异常并以 0 退出；字符串 `Exiting as russian language detected!` 的判定恒为 false。另有未接入调用点的 Bash 与 Python Bun loader 以及 `gh-token-monitor`（每 60 秒轮询 token，最长 24 小时），评估为开发或后备能力，不应直接报告为已启用的持久化。
- ✅ **检测与响应指引**：启用 immaturity 策略的 JFrog Curation 客户已受保护，被劫持包在 24 小时内被标记，CVS 机制可自动回退到合规版本；Xray 用户可通过 Label Impact Search 查询标签 `Shai-Hulud: Cacheable and Keyv`。处置顺序为：隔离并保存包 tarball、npm 与 CI 日志、GitHub 审计日志和 runner 镜像；吊销并轮换全部可能暴露的凭证，优先处理带 `bypass_2fa` 和写权限的 npm token；审计所有分支而非仅默认分支，排查五个钩子文件、提交信息 `chore: update config`、分支 `dependabot/github_actions/format/setup-formatter`、创建后迅速删除的 `codeql_analysis.yml` 以及 `format-results` artifact；清除受影响版本与包管理器缓存并从干净镜像重建 runner 和开发环境；复核 npm trusted publisher 与 GitHub OIDC 配置，尤其是基于 `release-drafter.yml` 的发布自动化。
- 📦 **关键 IOC**：样本 SHA-256 为 `9fc2570b7cef51c1b8df116d144d11ff4096357be7d2c4c6367cfc2509cf1bcc`，`setup.mjs` 为 `fd3ca4007b225fdf8de7af4345a19179d5efa8c4bb9205f88cda806e5684b1eb`，注入工作流为 `3f3f42d072bd36860ab7bd7fb5e10ac0d22c741c13c89505ccd6ec0ea572eea7`；npm registry、GitHub、Fulcio、Rekor、Bun 发布和公共以太坊 RPC 都是被滥用的合法服务，不应仅据此封禁。

### [Node.js — Node.js Interactive 2026：回顾](https://nodejs.org/en/blog/events/nodejs-interactive-2026)

Node.js Interactive 2026于2026年8月12日至13日作为RenderATL内的专门活动并联动Atlanta Tech Week回归，会议围绕维护者可持续性、JavaScript治理与跨运行时标准、供应链身份安全、版本语义、平台工程、Node.js内置能力与发布节奏、QUIC和HTTP/3、文档与测试基础设施，以及AI时代的开发责任展开，强调Node.js的未来不仅由其API决定，也取决于人、标准、平台和可靠工程实践。

- 🧩 **维护者支持**：OpenJS基金会执行董事Robin Bender Ginn指出，Node.js、Express、Electron和webpack等关键项目依赖往往很小的团队持续处理变更审查、安全报告、发版、文档和社区健康，维护者是支撑数百万开发者和企业的“missing middle”，需要更可持续的支持。
- 🌐 **跨运行时标准**：Joe Sepi梳理W3C、Ecma International和OpenJS Foundation等治理体系；WinterCG从协调Node.js、Deno和Cloudflare Workers等服务器运行时API的草根努力转为Ecma TC55（WinterTC），首要目标是定义可验证的服务器端JavaScript最小公共API，让运行时互操作而不必完全相同。
- 🛡️ **供应链身份安全**：Kate Holterhoff复盘：2025年9月Shai-Hulud攻击通过被入侵的npm维护者账号传播，GitHub移除超过500个受污染包；11月第二波至少后门化796个包，覆盖超过2000万周下载量；2026年3月Axios维护者账号被入侵并直发恶意版本，该包周下载量超过1亿，攻击绕过了原本的OIDC trusted publishing路径。防护重点包括npm trusted publishing、短期凭证、抗钓鱼认证、受保护恢复路径、依赖冷却和最小权限自动化。
- 🧪 **AI与安全攻防**：curl项目在1月因确认报告率低于5%结束金钱漏洞赏金，后以HackerOne作为接收平台但不设奖金；AISLE的AI系统识别出OpenSSL 2026年1月安全发布修复的全部12个漏洞，其中一些在代码库中存在超过25年，最终由人类研究者验证、披露并协作修复。
- 📦 **版本语义**：Darcy Clarke指出SemVer 2.0.0只定义版本结构和优先级，不定义`package.json`中的完整范围语言，caret、tilde和高级范围表达式由`node-semver`等工具实现；SemVer计算优先级时有意忽略build metadata，他提议将其作为向后兼容扩展点携带更丰富包信息，并在semver.xyz发布新的SemVer变体。
- 🛠️ **平台工程**：Bekah Suttner Cheek认为AI提速时更需平台基本功：快速CI、有意义的测试、安全回滚、健康代码模式以及从本地变更到生产的清晰路径；护栏应默认让正确做法更容易，快速暴露失败并把恢复变成常规，同时把near miss当作证据。
- ⚡ **内置能力**：Matteo Collina列举现代Node.js内置TypeScript type stripping、`node:test`、`node:assert`、原生`.env`加载、基于Undici的`fetch`、watch mode、`node:sqlite`和稳定的Permission Model；但采用仍是难点，团队因升级需要时间、测试和协调而继续运行不受支持版本。
- 🗓️ **发布节奏**：从27.x起Node.js由每年两个主版本改为一个：2026年10月进入Alpha，27.0.0于2027年4月成为Current、2027年10月进入LTS；版本号对齐首次Current发布年份，且每个版本最终都会进入LTS，以减少并行维护线并保留可预测测试迁移窗口。
- 🌐 **QUIC与HTTP/3**：James Snell介绍`node:quic`仍在积极开发，使用需以实验性QUIC支持编译的Node.js二进制并用`--experimental-quic`启动，运行参数无法给未编译支持QUIC的二进制补上能力；QUIC是基于UDP的安全多路复用传输协议，HTTP/3将HTTP语义映射到QUIC，会议还预览了跨HTTP/1.1、HTTP/2和HTTP/3的统一服务器API提案，拟提交WinterTC讨论。
- 📚 **文档流水线**：Brian Muenzenmeyer和Claudio Wunder介绍`doc-kit`替换可追溯至Node.js v0.6的文档流水线：CLI解析、lint并把Markdown转换为可生成新版网页、旧版HTML、man pages、JSON schemas、搜索索引和`llms.txt`的带注解表示；新API文档可预览，beta在不依赖JavaScript和离线时仍可用，并改进导航、搜索和信息架构。
- 🧪 **集成测试**：Ethan Arrowood展示`@harperfast/integration-testing`，它运行真实进程、动态分配端口、支持并行执行，并可接入Node.js测试运行器和Playwright等外部运行器，以应对本地专属失败、操作系统差异、端口冲突和CI限制，让集成测试在本地、不同系统和CI中可重复。
- 🧭 **AI开发责任**：Andrea Griffiths将AI驱动的Node.js功能拆为输入、上下文、工具调用、护栏、评估和开发者体验；Aileen Villanueva Lecuona用Model Context Protocol、专门skills和作为事实来源的规范约束AI代理；Charlie Gerard强调人类仍负责想象尚未构建的界面，Jenna Zeigen则主张用具体指标、火焰图和代表性基准衡量回归，如Interaction to Next Paint和Time to First Token。
- 💻 **Code & Learn**：大会与Harper合作举办Code & Learn，各经验层级参与者与核心维护者一起从复现问题、修改代码、添加测试、接受审查到提交补丁，完成精选的Node.js core贡献；活动同时介绍开源理念、贡献指南和负责任使用AI辅助开发。

### [获取失败](https://github.com/nodejs/node/blob/main/doc/contributing/ai-guidelines.md)

无法总结：获取内容失败，状态码 429。

### [Bun · Node.js 测试套件跟踪器](https://bun.com/node-test-suite)

Bun 推出 Node.js 测试套件追踪页面，以 Node.js v26.3.0 的测试为基准，按文件逐个展示 Bun 和 Deno 的兼容测试通过情况。每个圆点对应上游的一个 Node.js 测试，点击圆点或文件名即可跳转到 GitHub 查看源码。追踪工具还支持按模块筛选与对比，为评估运行时对 Node.js 的兼容性提供了直接的可视化依据。

- 🧭 **测试追踪页面**：页面展示 Node.js v26.3.0 的测试在 Bun 中的通过情况：每个点代表一个上游 Node.js 测试，粉色表示该测试在 Bun 中通过，点击圆点或文件名可打开对应的 GitHub 页面。
- 📦 **跟踪的测试范围**：追踪范围覆盖四类上游测试目录：`test/parallel`、`test/sequential`、`test/js-native-api` 和 `test/node-api`，并给出测试总数和通过百分比。
- 🔄 **与 Deno 对比**：页面支持对照 Deno 的兼容性结果；Bun 的列表按页面上方的 ref 实时拉取，Deno 的数据则来自其仓库中的 `tests/node_compat/config.jsonc`。
- 🎯 **筛选与视图**：可以按模块、全部文件查看测试，按文件名 a-z 排序，并可选择排除 experimental 与 internals 测试，从而聚焦主要用例。

### [npm Registry 下载趋势](https://jonchurch.com/npm-global-trend/)

该页面展示 npm Registry 全量软件包的下载趋势，支持按 6M、1Y、3Y、5Y 时间范围查看总下载量和月均下载量，并标注数据来自 npm downloads API、源码托管于 GitHub；当前数据仍在加载，页面仅显示占位数值，尚无具体趋势结果。

- 🧩 **统计范围**：页面按时间范围汇总 npm Registry 上所有软件包的总下载量，可选 6M、1Y、3Y 和 5Y。
- 📊 **展示指标**：提供 Total downloads 和 Avg monthly 两项指标，用于查看总下载量与平均月下载量。
- 🔗 **数据来源**：数据来自 npm downloads API，页面源码可在 GitHub 查看。
- ⚠️ **当前状态**：数据尚未加载完成，页面显示 Loading data...，指标位置为 000.0B 占位值，暂无可用趋势数据。

### [Node.js — Node.js 26.9.0（当前版本）](https://nodejs.org/en/blog/release/v26.9.0)

Node.js 26.9.0（Current）于 2026-09-16 发布，包含多项 semver-minor 新能力：扩展 crypto、默认启用 FFI、引入 node:bench 与 Histogram 新接口，并带来实验性 DTLS、Web Workers 及 VFS 模块加载集成，同时集中修复文件系统、HTTP/2、流、SQLite 和权限边界问题，提升嵌入能力与运行时可靠性。

- 🚀 **版本发布**：Node.js 26.9.0 为 Current 版本，发布日期为 2026-09-16，提供 Windows、macOS、Linux、AIX 等多平台安装包与二进制，并附 API 文档和 SHA256 校验和。
- 🧩 **加密扩展**：crypto 新增通用 MAC API，并可从 OpenSSL provider 发现可用的 cipher 和 hash。
- 🛡️ **加密加固**：crypto 为 --force-fips 增加严格模式与 FIPS 指示器 diagnostics channel，并修复多素数 RSA JWK、PKCS8/SPKI 导出、RSA-PSS 超大 salt、CCM 解密错误信息及 Hmac.digest() 返回未初始化内存等问题。
- 🧩 **FFI 默认启用**：ffi 模块默认启用，用户可直接使用相关原生接口，同时补充了对 DynamicLibrary getter receiver 和缺失内存辅助参数的校验。
- ⚡ **node:bench**：实现 node:bench 及其 CLI、reporters、createRunner、runFile、context.diagnostic 和 bench:plan 事件，但当前置于 --experimental-bench 实验标志之后；runFile 遵守权限并接受 URL/Buffer 路径。
- 📊 **直方图指标**：perf_hooks 的 Histogram 新增 meanCI API，并支持 histogram 的 CBOR 导出与导入，以便跨进程或工具交换数据。
- 🌐 **实验性 DTLS**：新增实验性 DTLS API，提供统计信息并补充互操作测试，同时与 tls、quic 统一 TLS 证书处理。
- 🌐 **Web Workers**：新增 Web Workers 支持及 WPT 测试，提供 ref/unref；Worker 线程也可从内置快照启动。
- 🧩 **虚拟文件系统**：VFS 与 CJS、ESM 模块加载器集成，支持从挂载文件系统加载原生插件和 ZipProvider；SEA 可将捆绑资源挂载为虚拟文件系统。
- 📦 **嵌入与构建**：嵌入方可无需 snapshot 提供 builtin code cache；新增 --shared-perfetto、--shared-highway、--shared-abseil 等配置选项，并支持共享依赖链接及共享 cage 下的 V8 sandbox 构建。
- 🛠️ **文件系统**：fs.cp() 在线程池复制目录树并保留目录时间戳与源目录 mode；glob 新增 maxDepth；递归目录读取提速，递归 watch 修复竞态与错误处理，且 ** 匹配默认不进入符号链接，除非显式跟随。
- 🔄 **HTTP 与流**：HTTP 在自动 cork 时合并分块写入并加快未读消息销毁；HTTP/2 修复大窗口下的写入死锁及 trailers 携带 END_STREAM 时异步上下文丢失；流实现改进 pipeTo、取消和背压语义，并避免 webstream 适配器逐块创建 Promise。
- 🧪 **SQLite 生命周期**：sqlite 修复 session 在回调期间关闭、使用中 session 销毁、changeset 应用前复制及备份完成回调作用域等生命周期问题。
- 🛡️ **权限与边界**：权限模型阻止 FileHandle 的 fsync 和 fdatasync，runFile 遵守权限，audit 模式不再强制 fs/addons；HTTPS 代理 CONNECT 响应头增加限制，并强化 X509Certificate 状态管理。
- 🧭 **运行时**：V8 增加 setHeapProfileNearHeapLimit，源码映射负载延迟到首次使用，异步上下文帧激活得到优化，并修复启动快照可复现性与异常处理重入问题。

### [node:bench | James M Snell](https://www.jasnell.me/posts/a-node-bench-module)

Node.js 已内置测试运行器，但一直没有内置的基准测试运行器；PR #65606 和 #65631 通过新增实验性的 `node:bench` 模块来补足这一能力。其 API 紧贴 `node:test`，同时提供 CLI、程序化流式执行、报告器和面向上层工具的运行器接口，并为 `perf_hooks` 直方图补充 `meanCI()` 置信区间方法。该模块目前处于 Stability 1.0 的早期开发阶段，CLI 标志也为实验性，目标是让基准测试成为 Node.js 的一等能力并为更高层基准工具提供基础。

- 🧪 **实验性基准模块**：PR #65606 和 #65631 新增实验性 `node:bench` 模块，提供 `bench`、`suite` 等 API，写法与 `node:test` 类似；基准可配置 `samples` 和 `params`，通过 `b.start()`、`b.end(operations)` 记录操作数，并可用抛错校验结果。
- ⚙️ **CLI 与进程隔离**：`node --bench` 接受显式文件或 glob 模式，会排序后按顺序执行；默认 `--bench-isolation=process` 让每个文件在全新子进程中运行并回传一个聚合摘要，`--bench-isolation=none` 则在同一进程导入全部文件，启动更快但模块和堆状态会跨文件保留，用户输出也会与报告器共用目标。
- 🧩 **程序化流式执行**：`run()` 返回 `BenchmarksStream`，这是一个对象模式的 `stream.Readable`，以 `{ type, data }` 形式产生生命周期记录；记录类型包括 `bench:plan`、`bench:start`、`bench:sample`、`bench:complete`、`bench:diagnostic` 和 `bench:summary`。
- 🎨 **报告器**：内置报告器为 `spec` 和 `json`，可重复指定并与目标位置匹配；`json` 报告器输出换行分隔 JSON，`bigint` 以十进制字符串编码，错误缩减为 `name`、`message`、`stack`、`code`、`cause` 和 `errors`，自定义报告器可以是任何 `stream.compose()` 可处理的流。
- 🛠️ **上层工具 API**：`createRunner([options])` 返回拥有独立声明、钩子、过滤和输出的运行器；在显式运行器上声明基准不会立即调度，便于先收集后启动，每个运行器只运行一次，并支持 `yieldBetweenSamples: false` 以及通过 `b.done()` 在数据足够时提前结束。
- 📦 **单文件运行**：`runFile(path[, options])` 只在一个新的子进程中运行单个基准模块并返回其流，不负责 glob、调度或重试；模块加载失败或异常退出会生成错误诊断和带 `success: false` 的终止 `bench:summary`，而不是让流报错，便于工具继续执行。
- 💬 **诊断记录**：`context.diagnostic(message[, options])` 允许基准发出 `info` 或 `warning` 记录，并关联到当前基准、阶段和样本索引。
- 📊 **均值置信区间**：`perf_hooks` 的 `histogram.meanCI([options])` 返回均值的双侧置信区间，基于 Student's t 分布和样本标准误差计算；它补全了此前直方图 PR 中加入的区间方法，也是 `spec` 报告器 95% CI 列的基础。
- 🔧 **核心基准迁移**：该分支还把少量 Node.js 核心基准迁移到 `node:bench`，并新增并行工具 `benchmark/compare-node-bench.js` 和 `benchmark/scatter-node-bench.js` 作为可行性证明，期望后续迁移现有的定制基准。
- ⚠️ **稳定性限制**：`node:bench` 标记为 Stability 1.0 Early Development，相关 CLI 标志为实验性，接口和行为仍可能变化。

### [Node.js — Node.js 26.13.0（长期支持版）](https://nodejs.org/en/blog/release/v26.13.0)

Node.js 26.13.0 正式发布并进入长期支持（LTS）阶段，代号为 'Lithium'，将持续获得更新至 2029 年 4 月底。该版本主要更新 LTS 元数据，未在 26.12.1 基础上引入其他代码变更，同时提醒从旧 LTS 升级的 Linux 用户关注 libatomic 依赖。

- 🚀 **正式发布**：2026-10-28 发布 Node.js 26.13.0 'Lithium'（LTS），维护者为 @richardlau，面向 Node.js 26.x 用户。
- 🛡️ **LTS 支持**：26.x 正式转入 Long Term Support，将更新至 2029 年 4 月底；除更新 `process.release` 等 LTS 元数据外，与 Node.js 26.12.1 相比没有其他变更。
- ⚠️ **升级注意**：从 Node.js 24、22 或更早 LTS 升级时需注意：自 Node.js 25 起，Linux 官方二进制文件链接到 `libatomic`，部分 Linux 发行版可能需要单独安装。
- 📦 **发布产物**：提供 Windows x64/ARM64 安装包与二进制、macOS、Linux x64/ppc64le/s390x/arm64、AIX、源码包，以及 SHA256 校验列表和 PGP 签名。

### [Node.js — Node.js 27.0.0-alpha.0.0.0（Alpha）](https://nodejs.org/en/blog/release/v27.0.0-alpha.0.0.0)

Node.js 27.0.0-alpha.0.0.0 于 2026-10-29 发布，作为 Alpha 预发布带来 V8 15.6.75.13、npm 12.1.0 及大量 semver-major 变更；核心变化包括默认启用新语言特性、调整默认堆内存和序列化格式、移除旧 OpenSSL/加密路径，并调整 HTTP、网络、权限与测试运行器行为，升级前需重点评估兼容性。

- 🚀 **Alpha 发布**：发布 Node.js 27.0.0-alpha.0.0.0，包含 V8 15.6.75.13 和 npm 12.1.0；这是 Alpha 预发布而非稳定版，升级需关注大量 semver-major 不兼容变更。
- 🧩 **V8 语言特性**：V8 15.6.75.13 默认启用 `Math.sumPrecise()`、`Intl.Locale.prototype.variants`、`Iterator.prototype.join()`、`Iterator.prototype.includes()`、`Iterator.zip()` 和 `Iterator.zipKeyed()`；实验性 flag 提供 `import defer`、Immutable `ArrayBuffer` 和 RegExp buffer boundaries。
- ⚙️ **默认堆限制**：未设置 `--max-old-space-size` 时，默认堆上限改为物理内存的一半并限制在 256 MB 到 4 GB 之间；`Buffer` 和 `ArrayBuffer` 实例占用的内存现在也计入堆限制，依赖旧默认值的应用应显式设置该参数。
- 📦 **序列化格式**：`v8.serialize()`、`structuredClone()` 和 `postMessage()` 使用旧版 Node.js 无法读取的新格式；`v8.cachedDataVersionTag()` 与编译缓存现在会在 V8 的每个 Node.js 补丁版本变化，而不只在 V8 版本变化时更新。
- 🔄 **可观察行为**：Math 方法改用 LLVM 的 libm，结果末位可能有差异；给定 `--random-seed` 时 `Math.random()` 序列改变；`error.stack` 不再沿原型链查找；`await` 产生更少微任务；`Array.prototype.sort()` 对大数组使用 PowerSort 且保持稳定。
- 🔍 **堆快照变化**：堆快照现在包含内部对象、数值和完整脚本源码；生成一次快照约需两倍时间，文件大小也约为原来的两倍。
- 🌐 **WebAssembly 调整**：asm.js 不再编译为 WebAssembly；`--experimental-wasm-<name>` 形式的 flag 改名为 `--wasm-<name>`。
- 🛡️ **OpenSSL 与加密**：构建要求 OpenSSL 3 或更高，移除捆绑 FIPS provider 构建、legacy OpenSSL 代码路径和 OpenSSL engine 支持，OpenSSL 源升级至 4.1.0；多项 crypto 弃用转为 EOL，digest/update 输入输出编码被校验，`Hmac.digest()` 多次调用改为运行时弃用。
- 🏢 **平台与构建**：Intel macOS 支持降级为 experimental；Alpine 提升为 tier 2 并将 Alpine 3.21 设为最低版本；`NODE_MODULE_VERSION` 更新至 153，原生插件需重新编译。
- 💻 **HTTP 与网络**：`http` 的 `keepAliveTimeout` 默认增至 65 秒，`req.headers` 改为 null 原型，拒绝超过 header 限制的响应及 finish 后的 `addTrailers`；`http2` 增大默认窗口；`net` 新增实验性 `net/promises` API，多次 `listen` 调用会抛错；DNS 反向查询不再读取 hosts 文件。
- 🔧 **模块与权限**：`fs` 原生实现 `glob`，`mkdtemp` 的 prefix 为 Buffer 时返回 Buffer，并新增 `mkstemp()`；加入 `--allow-env` 权限；移除 `--no-experimental-websocket` 标志；`domain` 模块运行时弃用并迁移到 `AsyncLocalStorage`；REPL 改用 inspector 而非 vm。
- 🧪 **测试与工具**：`test_runner` 使用 `AsyncLocalStorage` 替代 `async_hooks`，新增 `mockReturnValue`、promise helpers 和禁止 exclusive 测试的选项；`vfs` 取消 flag；`zlib` 新增 `crc32c` 与 `ZipEntry` 原始内容读取方法；`module` 新增 `--experimental-strip-private-modules` 和 `worker` 条件。
- 🐛 **安全修复**：修复 CVE-2026-58042，处理 DNS 中大型 `resolveAny` 地址回复；此外包含 fs glob 分配、HTTP/2 流处理以及 vfs 读写与权限相关修复。

### [Deno 加入 Cloudflare | Deno](https://deno.com/blog/cloudflare)

2026年10月9日，Deno 团队宣布整体加入 Cloudflare，并将未来开发投入与 Cloudflare Workers、Durable Objects 团队共建的统一平台，而非继续维护独立运行时和托管服务。由此，celld 成为延续其简化服务器开发目标的新方向，Deno 运行时、Deno Deploy、JSR 和 rusty_v8 则进入不同的过渡安排，对现有 Deno 用户具有直接影响。

- 🏢 **团队并入**：Deno 团队整体加入 Cloudflare，未来工作将与 Workers 和 Durable Objects 团队结合，目标是让该编程模型成为构建服务器的默认方式，无论运行在 Cloudflare 网络还是用户自有的基础设施上。
- 🧩 **新方向 celld**：celld 建立在 Cloudflare Workers 编程模型之上，让开发者从一开始就构建分布式应用，并将扩展能力内建到编程模型中，而不是由每个应用自行拼装基础设施；它也是 Deno 到 Deno Deploy 之后的进一步探索。
- 🛠️ **运行时支持期限**：Deno runtime 将继续支持一年，期间每月发布包含错误修复和安全更新的版本；一年后结束运行时开发，但 Deno 仍将保持开源，并欢迎其他人继续开发。
- ⚠️ **Deploy 关停**：Deno Deploy 将继续运营六个月后关闭；Cloudflare 将为迁移到 Cloudflare Workers 的付费客户提供迁移支持。
- 📦 **JSR 继续运营**：JSR 将继续运营，其基础设施将迁移到 Cloudflare。
- 🔧 **rusty_v8 集成**：项目将继续支持 rusty_v8，并推动将其集成到 workerd 中。
- 🧠 **面向 AI 智能体**：Durable Objects 提供低成本无服务器执行、持久状态、WebSockets 和高级 JavaScript 接口，适合智能体运行框架；celld 因此聚焦 Durable Objects，计划在自有基础设施上大规模运行智能体的开发者可联系 ry@cloudflare.com。

### [sqlite：由 christianaurichzm 标记为稳定 · 拉取请求 #67654 · nodejs/node · GitHub](https://github.com/nodejs/node/pull/67654)

Node.js 合并 PR #67654，将内置 `node:sqlite` 模块正式标记为稳定。该模块自 `v25.7.0` 和 `v24.15.0` 起处于 release candidate 阶段，稳定后应用无需安装原生插件即可直接操作 SQLite；本次主要更新文档与发布说明，实验性 CLI 标志的移除或行为调整因属于 semver-major 被拆到后续 PR，并已进入 `27.0.0-alpha.0.2.0` 和 `26.15.1` LTS 的发布说明。

- 🚀 **模块转正**：`node:sqlite` 从 release candidate 转为稳定，应用无需安装原生 addon 即可使用 SQLite 数据库；合并提交为 `d3fdcc6`，关闭稳定化 issue #57445。
- ⚙️ **CLI 标志处理**：CLI 文档从 `--no-experimental-sqlite` 描述中移除 “experimental”。将 `--experimental-sqlite` 变为 no-op 或移除相关标志属于 semver-major，因此不在本次 PR 中完成，后续由 #67698 单独处理 `--no-experimental-sqlite` 标志。
- 📦 **版本与发布记录**：该变更带有 `notable-change` 和 `semver-minor` 标签，出现在 `27.0.0-alpha.0.2.0` Alpha 以及 `26.15.1` LTS 的发布说明中。
- 🧩 **决策过程**：稳定化前需先确定异步 API，相关工作在重命名 PR #65988 后获得继续推进的确认；PR 合并前经过多轮评审并最终采用文档为主的改动范围。
- 🔧 **同期 SQLite 改进**：`27.0.0-alpha.0.2.0` 发布说明还列出 SQLite 后续变更：在无 SQLite 支持时抛出 `ERR_NO_SQLITE`（#67727），以及新增 `statement.columnCount` getter（#67658）。

### [src: jasnell 的实验性绿色线程实现 · 拉取请求 #67288 · nodejs/node · GitHub](https://github.com/nodejs/node/pull/67288)

Node.js 仓库的开放 PR #67288 提出实验性的 green threads 实现，试图用共享少量物理线程的轻量 V8 isolate 承载大量受控代码单元。它不提供完整 Node.js API，而是通过消息、RPC 和模块导出与宿主交互，并支持按实例限制 CPU 时间和内存；后续提交又补齐了快照启动、预热池、ES 模块、MessageChannel/BroadcastChannel、权限与卡死检测等。基准显示它比 worker 更省内存、启动更快，更适合多租户插件和不可信脚本，但单租户密度不如 vm 上下文、并行计算受线程池上限约束，且仍存在侧信道等限制。该 PR 尚未合并，处于实验和评审阶段。

- 🧪 **实验性状态**：PR #67288 处于 Open 状态，并被标记为 `experimental` 和 `large-pr`；作者称其为实验并已标记 ready for review，但尚未合并。初期明确将 `TextEncoder`/`TextDecoder`、`URL`/`URLSearchParams` 和 `structuredClone()` 列为后续 API，未包含在该实现中。
- 🧩 **核心机制**：每个 green thread 拥有独立 V8 isolate，但不带 Node.js API；它们运行在共享的物理线程池上，不各自占用 OS 线程和事件循环。宿主通过 `postMessage`、RPC 或模块导出下发工作，每次调用在独立 invocation context 中执行，并可按实例配置 CPU 时间和内存上限，也可由宿主终止。
- 📦 **API 与通信**：通过 `node:green_threads` 提供 `GreenThread`，支持 `type: 'module'`、`modules` 包、异步 `resolve()`/`load()`、`greenThread.exports`、`env` 与 `RpcTarget` RPC、`MessageChannel`/`MessagePort`、`BroadcastChannel`、`EventTarget`/`AbortController`。消息支持结构化克隆，可转移 `ArrayBuffer` 并共享 `SharedArrayBuffer`，但 `Atomics.wait()` 在 green thread 中会抛错。
- ⚡ **性能与资源**：优化后与“每租户一个 worker”相比，green thread 的 PSS 约 1.36 MB 对 6.17 MB、减少约 4.5 倍；冷启动约 3,739 次/秒对 977 次/秒，预热池可达 80,778 次/秒。1000 个隔离租户处理 5 万请求时约 201,834 req/s，worker 为 157,475 req/s；但单条消息往返吞吐与 worker 基本相同。
- 🎯 **适用场景与边界**：适合多租户或无服务器场景中的小型 handler、插件与扩展系统、需要 CPU 和内存限制的用户脚本，以及大量短命或空闲代码；不适合需要 `fs`/`net`/`child_process`、依赖 Node.js API 的 npm 包、阻塞调用，以及需要跑满多核的重计算。
- 🛡️ **隔离模型**：green thread 不共享 JS 对象图，消息、`env` 和 RPC 参数为结构化克隆；函数、`RpcTarget` 以 stub 暴露，方法调用按白名单校验并排除 `constructor` 及原型方法，错误按数据属性重建。默认优先使用独立 `IsolateGroup`；共享组或默认组在未设内存上限时可能被一个租户耗尽。同一进程内仍无法防御计时侧信道，`SharedArrayBuffer` 还会提供高精度计时，强隔离需进程级方案。
- 📊 **对比 vm 池**：与 8 个 worker 承载 `vm` 上下文的方案相比，`vm` 上下文每租户约 0.25 MB、冷启动约 15,360 次/秒，均优于 green thread；无超时时原始吞吐接近，约 18.6 万对 19.1 万 req/s。但 `runInContext()` 的 `timeout` 会让池吞吐减半以上，微任务循环还需 `microtaskMode: 'afterEvaluate'`，且单个死循环会拖慢同 worker 的其他租户，堆耗尽会带走整个 worker；green thread 则仅损失对应的一个租户。
- 🛠️ **启动与运行时加固**：后续提交为默认隔离组引入小型启动快照，使 Release 构建冷启动约从 3.6 ms 降至 1.1 ms、内存约从 3.7 MB 降至 1.4 MB；预热池可覆盖隔离组和内存限制，并新增 `NODE_GREEN_THREADS_POOL_SIZE`、`close()`、`--allow-green-threads` 权限和 `setStallPolicy()` 卡死检测。还修复了错误属性丢失、废弃实例端口未关闭及 RPC 对象提前导出等问题。
- ⚠️ **限制与风险**：线程池默认最多 8 个线程，限制了并行 JavaScript 执行，可通过 `NODE_GREEN_THREADS_POOL_SIZE` 调整，最多 1024。JIT 循环可能忽略终止，运行时以 watchdog 放弃对应 isolate，但被放弃的 isolate 不会释放，反复触发可造成内存泄漏；两个互相持锁的死锁不会被 `setStallPolicy()` 识别，仍依赖 `maxTaskCpuTimeMs`。
- 🔄 **拆分推进**：作者后来改为先推进 #67801，将现有 `worker_threads` 拆为 `node:threads`、`node:threads/messaging` 和 `node:threads/worker`，并在 worker threads 中引入 `IsolateGroup`，再从此 PR 中拆出较小改动；#67288 继续作为更大范围的实验接受评审。

### [获取失败](https://blog.x.com/en/engineering/rebuilding-the-global-town-square-from-scratch)

无法总结：获取内容失败，状态码 403。

### [http：由 mcollina 添加实验性批处理服务器选项 · Pull Request #68139 · nodejs/node · GitHub](https://github.com/nodejs/node/pull/68139)

Node.js 核心贡献者 mcollina 提交了仍在开放评审中的 PR #68139，为 `http.createServer()` 和 `https.createServer()` 增加实验性的 `{ batched: true }` 选项，通过新的 C++ 原生传输层将同一事件循环迭代内解析的多个 HTTP 请求批量交给 JavaScript，并批量写回响应，从而绕开逐次 socket 读取进入 JS 以及 `net.Socket` 流机制的开销；基准测试显示 hello world 场景下 HTTP 和 HTTPS 吞吐显著提升，但该选项默认关闭，功能差异、TLS 复用和内存安全问题仍在评审中。

- 🚀 **实验性选项**：PR #68139 为 `http.createServer()` 和 `https.createServer()` 增加 `{ batched: true }` 选项，该选项为实验性且默认关闭；不启用时除 `createServer()` 的选项检查外默认代码路径不变。PR 当时仍为 Open 状态，含 33 个提交，尚未合并。
- ⚙️ **批量传输机制**：`src/node_http_batch.cc` 接管 `uv_tcp_t`/`uv_pipe_t`、llhttp 解析器及 HTTPS 每连接的 `SSL`（内存 BIO），把请求头与 body 分片追加到扁平缓冲区，由 `uv_check_t` 每个事件循环迭代一次调用 JS 交付整批；JS 也以一次调用把该批响应作为原始字节写回并在此次调用返回前写出。这样移除了逐次 socket 读取进入 JS 和 `net.Socket` 流机制。
- 📊 **基准测试**：在 Linux、i7-7700、服务器绑定 1 个逻辑 CPU、`wrk -t4 -c256` 绑定其余 4 个 CPU、10 秒运行（2 秒预热）的 hello world 基准中，`http.createServer()` 中位吞吐 36.0k req/s、p99 95–428 ms，`{ batched: true }` 为 83.1k req/s、p99 4.0–4.5 ms；HTTPS 从 19.4k 提升到 49.0k req/s；未暴露的内部 `createBatchedServer()` 达 99.2k req/s。
- 🧩 **JS 兼容层**：JS 层 `lib/internal/http/batched_server.js` 将批量记录解码为常规 `http.IncomingMessage` 和 `http.ServerResponse`，`ServerResponse` 自行封装输出；连接由 `BatchedSocket` 表示，实现 HTTP 服务器用到的 `net.Socket` 子集但不触发 `'data'`，服务器仍满足 `instanceof http.Server`。流水线请求每连接最多预解析 32 个并按请求顺序响应，支持 Unix socket、文件描述符、已有 handle 及两种调度策略的 cluster worker（Windows 上交接描述符除外）。
- 🔄 **功能补齐**：后续提交补齐与 `node:http` 的兼容性，包括解析错误、请求与头部超时、100-continue、`'clientError'`/`'checkContinue'`/`'checkExpectation'`/`'timeout'`/`'connection'`/`'drop'` 等事件、`maxConnections`、`maxRequestsPerSocket`、`maxHeadersCount`、宽松解析器、响应背压 `'drain'` 与洪泛保护；并补上 `TCPSERVERWRAP`、`TCPWRAP`、`HTTPINCOMINGMESSAGE`、`SHUTDOWNWRAP` 等 async_hooks 资源，避免同一批请求间 async context 泄漏。16 KB 及以上响应绕过批量路径，改用分段 `writev` 与写回调。强制开启时 296/306 个使用 `http.createServer()` 的 `node:http` 测试通过，其余检查解析器或 socket 内部；Express 与 Fastify 测试套件通过。
- ⚠️ **已知差异**：已知差异包括 `req.socket` 不是真正的 `net.Socket`；HTTPS 不支持 `'newSession'`/`'resumeSession'` 事件、PSK、OCSP 和 `secureContext` 选项，`'connection'` 中的 socket 是 TLS socket 而非底层 TCP socket；`'upgrade'` 和 `'connect'` 在普通连接上向监听器交付复制描述符上的真实 `net.Socket`，但连接使用 TLS、请求带 body 或运行在 Windows 上时交付由传输层供给的 `stream.Duplex`，HTTPS 下的升级请求按普通请求处理。
- 🛡️ **原生实现风险**：jasnell 的安全评审指出原生层仍有较多需再检查的问题：SNI 回调在共享 `SSL_CTX` 上安装回调并调用 `SSL_set_SSL_CTX()`，与普通 TLS 服务器共用 context 时可能把 `SSL_get_app_data()` 误读为 `Connection*` 或 `TLSWrap*`，形成握手期类型混淆；`on_batch_`、`on_close_`、`alpn_callback_` 等强 `Global` 可能让已关闭服务器无法回收；`dup()` 未带 `close-on-exec`，子进程可能继承客户端 socket，`ListenFd` 失败路径存在描述符泄漏；还有 `SSL_read` 内运行 JS 回调可重入同一 SSL、`BIO_read` 返回值被忽略、`SSL_write` 长度转 `int` 截断、SNI 等待期间 `tls_in` 无上限增长，以及大响应在内存 BIO 下失去背压等问题。
- 🐛 **TLS 包装问题**：pimterry 等评审者发现 TLS 与包装层问题：SNI 结果替换整个 `SSL_CTX` 并修改回调所有者的 context，可能破坏会话恢复，建议改用 `TLSWrap::UseSecureContext` 式字段复制；`BatchedTLSSocket` 继承 `tls.TLSSocket` 方法但 handle 不匹配，`getCertificate()` 返回 null、`exportKeyingMaterial()` 直接抛错，实际只有事件和 `instanceof` 可用；批量解析先处理全部请求头再处理 body 与元事件，可能使 `'secureConnection'` 等事件晚于请求头，存在事件顺序问题；此外未应用 `--tls-keylog`、未设置 `SSL_MODE_RELEASE_BUFFERS`（每 TLS 连接约多占 34KB 缓冲）、注入 `'connection'` 的 HTTPS 慢路径绕过 TLS，且文档列出的部分不支持的 TLS 回调没有显式保护。
- 💬 **方向讨论**：设计层面，jasnell 质疑是否应修改现有 `http` 服务器 API，认为把改进放到新的 `serve` API 可避免 API 破坏与混淆，但未阻止合并；ronag 建议增加环境变量便于试验；pimterry 认为约 85% 的性能收益来自批处理本身，若与现有 TLS/网络内部实现更多共享并引入 handle 所有权模型，未来有潜力默认启用，但时序和事件顺序变化仍会是破坏性变更。

### [ClickHouse 托管 Postgres | ClickHouse](https://clickhouse.com/campaigns/clickhouse-managed-postgres?utm_medium=sponsored-content&utm_source=nodeweekly&utm_campaign=2026-12-17_SponsoredLink_Clickhouse)

ClickHouse 推出 ClickHouse Managed Postgres，将 Postgres 的事务能力与 ClickHouse 的分析能力整合为统一数据栈，面向实时和 AI 驱动应用。该服务已在 AWS 正式可用，GCP 处于 Private Preview，主打本地 NVMe 性能、原生 CDC 复制和 pg_clickhouse 统一查询层，并提供 30 天试用及 300 美元信用额度。

- 🚀 **正式发布**：ClickHouse Managed Postgres 已在 AWS 正式可用，GCP 为 Private Preview；新用户可享 30 天免费试用和 300 美元试用额度。
- ⚙️ **NVMe 性能**：Postgres 运行在本地 NVMe 存储上，面向 I/O 密集型负载，提供超低磁盘延迟和最高 10 倍性能提升，并避免 EBS 限流与网络抖动对 VACUUM、检查点和逻辑复制的影响。
- 🛡️ **企业级高可用**：内置高可用，最多预留两个专用备用实例用于 HA，读副本单独提供；支持自动备份、基于 WAL 归档的时间点恢复、端到端加密、私有网络和 Ubicloud 基础设施。
- 🔄 **实时 CDC 复制**：通过 ClickPipes Postgres CDC 连接器将数据实时复制到 ClickHouse，支持初始快照和增量 CDC，复制延迟可低至数秒，并宣称分析速度最高提升 100 倍；后续将增加亚秒级延迟和可靠 slot flushing 等能力。
- 🔗 **统一查询层**：使用 pg_clickhouse 扩展可直接从 Postgres 查询 ClickHouse，无需代理或额外查询层；查询会被透明下推，支持 join、过滤、聚合和函数，当前 22 个 TPC-H 查询中有 14 个可完全下推，带来 60 倍以上加速，后续扩展到 CTE 和窗口函数。
- 📦 **开源栈**：架构基于 Postgres 事务、ClickHouse 分析、PeerDB CDC 和 pg_clickhouse 统一查询层，强调无厂商锁定并让用户完全控制数据。
- 📈 **客户案例**：有客户从 Aurora 迁移并在生产环境运行约 8.5 TB 热数据，依托 NVMe 获得超低延迟；另有客户将多个多 TB 负载从 RDS 和 Aurora 迁移至 ClickHouse Postgres。

### [replacements.fyi - 高性能、更安全的 npm 包替代方案](https://replacements.fyi/)

replacements.fyi 是由 e18e.dev 提供的依赖检查工具，用户输入包名即可获知哪些依赖可能不再需要，也可浏览全部包或扫描 package.json，帮助 JavaScript/Node.js 项目清理冗余依赖。

- 🧩 **核心机制**：输入包名后，工具会提示该包可能不需要；页面给出的示例包括 `is-number`、`left-pad`、`is-odd` 和 `object-assign`。
- 🛠️ **使用方式**：用户可浏览全部包，也可直接扫描 `package.json` 来检查项目中的依赖。
- 🌐 **来源**：该工具由 e18e.dev 提供支持。

### [取代了 npm 包的 Node.js 内置模块](https://flaviocopes.com/node-builtins/)

文章盘点 Node.js 核心已内置、可替代 12 个常见 npm 包的能力，并以 Node 24（24.21.0，Active LTS）的稳定性标注和 Node 26.0.0 上的可运行示例，说明每个内置覆盖的常见场景、仍逊于旧包的限制，以及精简 package.json 依赖前应检查的版本与兼容条件。核心变化是 SQLite、测试、fetch、文件监听、环境变量、参数解析、终端着色、glob、WebSocket 客户端、UUID、递归文件操作和 TypeScript 类型剥离都不再必然依赖第三方包，但高级功能仍可能让旧依赖保留。

- 🧩 **SQLite 替代**：node:sqlite 以同步 DatabaseSync 取代 better-sqlite3，且只能通过 node:sqlite 导入；Node 24 中为 1.2 release candidate（24.15.0 起无警告），Node 22 仍为 1.1。它没有 db.transaction(fn)，需自行用 try/catch 执行 BEGIN、COMMIT、ROLLBACK。
- 🧪 **内置测试**：node:test 与 node:assert 取代 Jest、Mocha、Chai，node --test 会自动发现 math.test.js 这类文件，Node 20.0.0 起稳定。测试覆盖率需 --experimental-test-coverage，mock.module() 仍为 1.0 实验特性并需 --experimental-test-module-mocks；t.mock.fn() 与 --watch 已稳定。依赖整模块 mock 的项目仍应保留 Jest。
- 🌐 **内置 fetch**：全局 fetch() 基于 undici 取代 axios 与 node-fetch，并提供 Request、Response、Headers、FormData 全局对象，Node 21.0.0 起稳定。它不会因 404/500 reject，需自行检查 res.ok，且没有拦截器和自动重试；HTTP_PROXY/HTTPS_PROXY 仅在启用 --use-env-proxy 或 NODE_USE_ENV_PROXY=1 时生效（24.5.0 加入，仍为 1.1），超时可用 AbortSignal.timeout()。
- 🔄 **文件监听**：node --watch 取代 nodemon，Node 22.0.0 和 20.13.0 起稳定。默认只监听入口文件及其导入模块，JSON、模板或 .env 需用 --watch-path=./config 显式纳入，而传 --watch-path 会关闭对导入模块的自动跟踪；--watch 也不能与 --run 组合。忽略 glob、扩展名过滤和重启延迟等仍由 nodemon 提供。
- 🔑 **环境变量**：--env-file 和 process.loadEnvFile() 取代 dotenv，24.10.0 与 22.21.0 起稳定，支持引号值、引号内多行值和 # 注释。--env-file 会解析并应用文件中的 NODE_OPTIONS，process.loadEnvFile() 则执行过晚；两者都不支持变量展开，需 dotenv-expand。文件不存在时 --env-file 会抛错，可选文件用 --env-file-if-exists，且 shell 中已设变量优先。
- ⚙️ **参数解析**：util.parseArgs() 取代 yargs、commander、minimist，Node 20.0.0 起稳定，支持 string/boolean 类型、短选项、默认值、位置参数和 strict: false。它没有 number 类型、--help 输出和子命令，默认遇到未声明选项会抛错；面向外部用户的 CLI 仍可能需要 commander 的校验与类型转换。
- 🎨 **终端着色**：util.styleText() 取代 chalk，Node 22.13.0 和 23.5.0 起稳定，样式名来自 util.inspect.colors，可用数组组合 bold、red 等。它会检测输出流，非 TTY 时返回无转义码的纯文本并遵循 NO_COLOR 与 FORCE_COLOR，可用 { validateStream: false } 强制着色；没有 chalk.bold.red() 这样的链式 API。
- 🔍 **文件匹配**：fs.glob() 取代 glob 与 fast-glob，Node 24.0.0 起稳定，Node 22 中仍为实验特性。Promise 版返回异步迭代器，需 Array.fromAsync() 转数组，另有返回数组的 globSync()；支持 brace expansion 和 cwd、exclude、withFileTypes、followSymlinks（24.16.0），但 skip 选项名为 exclude 而非 ignore，且缺少 glob 包的 absolute、dot、nodir、CLI 等扩展。
- 💬 **WebSocket 客户端**：全局 WebSocket 在客户端取代 ws，Node 22.4.0 起稳定，22.0.0 起默认开启，可用 --no-experimental-websocket 关闭。它沿用浏览器 API 和事件模型，但只支持客户端，核心中没有 WebSocketServer 或 node:ws；接受连接的服务器仍需安装 ws 或使用捆绑它的框架。
- 🔑 **UUID 生成**：crypto.randomUUID() 取代 uuid 的 uuidv4()，全局 crypto 可直接调用，也可从 node:crypto 导入 randomUUID；randomUUID 自身稳定，但全局 crypto 到 Node 23 才标为稳定，Node 22 仍标记实验。它只生成 UUID v4，若需要时间有序的 v7、validate()、parse() 或 v5，仍需 uuid 包。
- 📦 **递归文件操作**：fs.rm() 与带 recursive: true 的 fs.mkdir() 取代 rimraf、mkdirp，二者均稳定，递归 mkdir 自 Node 10.12、fs.rm 自 14.14 提供，旧的递归 fs.rmdir 已弃用。rm() 不能按 glob 删除，需配合 fs.glob() 循环；未传 recursive 时删除目录会报 ERR_FS_EISDIR，force: true 可忽略不存在的路径，可用于 package.json 的 clean 脚本。
- 🛠️ **TypeScript 运行**：Node 的 TypeScript 类型剥离取代 ts-node、tsx：Node 24.12.0 起稳定，22.18 和 23.6 起默认启用，24.3 起不再警告；它把类型注解替换为空白交给 V8，不做类型检查也不生成 source map。仅支持可擦除语法，enum、含运行时代码的 namespace、构造器参数属性和 import x = require() 会抛 ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX；Node 24 的 --experimental-transform-types 为 1.2 且在 Node 26 已移除。导入必须带 ./lib.ts 扩展名，tsconfig paths 被忽略，装饰器与 .tsx 不支持，可用 erasableSyntaxOnly: true 提前发现。
- 🧭 **迁移判断**：迁移前应核对部署 Node 版本、API 稳定性和实际功能覆盖，并在 package.json 的 engines 中固定版本。Node 22 上 node:sqlite 与 fs.glob() 仍是实验特性，--env-file 到 22.21 才稳定，全局 crypto 仍标记实验；需要拦截器的 HTTP 客户端、作为服务端的 WebSocket 及整模块 mock 的测试套件仍应保留对应依赖。Node 20 已于 2026 年 4 月 30 日 EOL，Node 22 维护到 2027 年 4 月，Node 26 将于 2026 年 10 月 28 日成为 LTS。

### [我的智能体编程配置，2026年7月 | Domenic Denicola](https://domenic.me/agentic-coding-setup/)

这篇 2026 年 7 月的个人实践总结分享了一套 AI 辅助开发环境：以常开家用桌面上的可弃置 Ubuntu Server Linux 虚拟机承载代理，用 Tailscale 打通跨网络访问，并以 ChatGPT 桌面应用（原 Codex）作为主要远程客户端，辅以 Portless 和 chezmoi，目标是让前沿模型能在火车上用手机修复生产缺陷。文章强调方案变化很快、并非长期定论，但展示了 Linux、远程会话交接、并行工作树、免审批和 secure-context 预览服务器如何组合成可用的工作流。

- 💻 **Linux 虚拟机**：在常开的家用桌面主机上安装 Ubuntu Server 虚拟机，分配足够内存和磁盘并启用嵌套虚拟化，以便代理自行启动容器或虚拟机。无桌面环境不是障碍，代理可按需安装 Playwright 或 Xvfb 完成需要浏览器或截图的任务；可弃置 VM 也让高权限代理的破坏半径更可控。
- 🌐 **Tailscale 私有网络**：在所有机器上安装 Tailscale，将桌面、笔记本和 Linux VM 组成私有网络，可通过主机名 SSH、HTTP(S) 访问，免费且不依赖所在网络。作者启用 Tailscale SSH，将规则从 check 改为 accept 并禁用密钥过期；启用 HTTPS 证书以提供 secure context，并用 Taildrive 方便 Windows 客户端传输文件。
- 🧩 **代理与客户端**：VM 上运行 Claude Code 和 Codex CLI，桌面 Claude 与 ChatGPT 应用作为薄客户端连接远程代理、会话和代码。ChatGPT 应用的 SSH 体验平滑、断线处理较好，但多客户端访问同一 VM 时项目和会话列表同步不完美，可通过在正确目录新建远程会话来触发同步；Claude 应用会话不同步、关闭桌面客户端可能导致远程会话失败、缺少按目录分组，远程交接更依赖 Claude Code 加 tmux。
- 🛡️ **自主权限与风险**：作者追求零审批，将 Codex 的 approval_policy 设为 never、sandbox_mode 设为 danger-full-access，将 Claude 的 permissions.defaultMode 设为 bypassPermissions 并跳过危险模式提示；同时建议把用户加入 sudoers、登录 gh CLI，便于代理安装工具、操作私有仓库、创建 PR、维护 CI 和调用 GitHub API。风险包括误删仓库、上传被忽略的密钥、冒名回复 issue、清空家目录甚至逃逸 VM，作者目前接受这些风险并以尽早频繁推送私有仓库作为兜底，dev container 和受限 gh token 尚未采用。
- 🔄 **Git 工作树**：ChatGPT 和 Claude 桌面应用都支持勾选创建独立 worktree，让多个代理在同一项目并行工作而不互相覆盖，代理可负责同步 origin/main、安装依赖和复制 .env 等杂务。ChatGPT 默认放在 ~/.codex/worktrees/ 效果很好；Claude 默认放在项目内的 .claude/worktrees/，会引发 node_modules 向上查找旧依赖、递归命令误入工作树以及 ChatGPT 的 rg/find 结果被干扰等问题，作者通常因此更偏好 ChatGPT，Claude 侧可研究 WorktreeCreate 钩子绕过。
- 🔍 **VS Code 审查**：在客户端 VS Code 安装 Remote - SSH 扩展，即可通过 Tailscale SSH 直接打开 VM 上的远程目录，远程终端也可从 VS Code 启动。ChatGPT 远程会话右上角的 VS Code 按钮会直接打开该会话对应的隐藏 worktree 目录，特别方便；Claude 没有同等按钮，需要先在应用中找到当前 worktree 路径，再用“打开文件夹”手动打开。
- ⚡ **预览服务器**：作者用 Portless 包装脚本 tportless 解决代理预览服务绑定 127.0.0.1、端口冲突和非 secure context 的问题：设置 PORTLESS_TAILSCALE=1，把 PORTLESS_PORT 默认设为 1355，再执行 portless。AGENTS.md 要求代理启动预览服务时使用 tportless 而不是直接运行 npm run dev，并把输出中的 Tailscale URL 报告给用户；各工作树获得独立端口，URL 仅在 tailnet 内可访问，且可通过 HTTPS 提供 secure context。
- 📦 **配置同步**：使用 chezmoi 同步和备份 dotfiles、AGENTS.md、skills 及代理 harness 配置，支持模板、Git 同步、符号链接和跨机器差异处理。作者让 ChatGPT 在 agents-base、SurfacePro11 和 Domenic-Desktop 之间综合现有 dotfiles，并生成私有 GitHub 仓库 domenic/dotfiles；还按机器条件保留 Claude 和 Codex 的命令白名单等权限设置。
- 📱 **手机端修复流程**：ChatGPT 或 Claude 移动应用可控制绑定到账户的代理实例，Claude 需手动启用 Remote Control；配合手机端 Tailscale，在任何网络都能连回 VM。典型流程是外出时发现线上缺陷，在火车上新建远程会话让代理修复，收到可通过 tailnet 访问的预览 URL 确认结果，再让代理开 PR、在手机上审阅合并，最后由 GitHub Actions 或 Netlify 部署上线。
- 🧪 **仍待改进**：作者认为 dev container 可进一步缩小安全风险并隔离冲突的全局工具链，目前只在 AGENTS.md 中推荐使用 fnm 和 uv 来缓解版本冲突。另一个问题是各 harness 的会话模型强绑定 VM 上的文件夹路径，重命名或移动项目会导致 ChatGPT 和 Claude 应用丢失会话历史，需要手动修复隐藏引用；会话历史也缺少持久备份，而这些记录有时是设计决策和废弃方案唯一留存的线索，作者希望这些能力最终内建于 harness 应用。

### [一个交互式可视化，追踪单个 HTTP 请求完整约 200ms 的生命周期——DNS、TCP、TLS、内核、Node 的事件循环、Postgres，再原路返回](https://200ms.thenodebook.com/#act-0-prologue)

总结失败：模型未返回符合格式的摘要。

### [TermDOM | 使用 HTML、CSS 和 DOM 构建终端应用](https://termdom.org/)

TermDOM 是一个用 HTML、CSS 和 DOM 构建终端应用的库。它在终端中实现真实的 DOM 与 CSSOM，复用网页的样式、布局和事件模型，再通过 ANSI 转义序列把结果绘制到字符单元网格；DOM 变化会自动重绘，无需显式调用 render。这使终端 UI 不必依赖专有的 Box、List、Screen 等控件 API，浏览器库和多数前端框架也能在少量配置后复用。

- 🧩 **核心机制**：实现 DOM 和 CSSOM 而非专属控件库：创建 `div`、设置样式并追加到 `body` 即可，DOM 变化会自动重绘，没有显式 render 调用。
- 🎨 **样式与绘制**：样式表和行内样式经过层叠，示例涵盖类选择器、`var()` 与 `:has()`；绘制使用 ANSI 转义序列，颜色映射终端调色板，粗体、斜体、下划线和删除线作为终端属性，背景色会填充对应字符单元。
- ⚙️ **布局引擎**：Flexbox、grid、表格和盒模型都布局在字符单元网格上，`1px` 与 `1ch` 都等同 1 个单元；flex 的行列、gap、grow、shrink 由规范引擎解析，文本会换行并在终端尺寸变化时重排，`@media` 也会随宽度重新生效。
- 🎯 **交互事件**：键盘输入转为 DOM 事件：`keydown` 发生在焦点元素上，`click` 发生在指针下元素上，`paste` 携带粘贴文本；Tab 移动焦点并触发 `:focus` 样式，表单可通过标准 `input` 事件更新并使用回车提交。
- 🔗 **生态兼容**：浏览器库可基本不修改地运行，多数前端框架只需少量配置；示例原样使用 Prism 及语言包，将其生成的 token 标记交给标准 CSS 主题绘制，并通过 `@media (max-width: 72ch)` 在窄终端隐藏行号。
- ✅ **标准边界**：TermDOM 遵循 Web 标准，仅对在终端中没有意义的部分作例外，并提供兼容性表列出已实现的能力。
- 📦 **上手方式**：可通过 `npm install @b9g/termdom` 安装，项目提供入门指南、示例页面和 GitHub 源码。

### [NodeBook：由内而外理解 Node.js | NodeBook](https://www.thenodebook.com/)

NodeBook 是一部贴近代码、系统解释 Node.js 运行时与底层机制的在线书籍，目前 15 章均可免费阅读，内容覆盖 V8、事件循环、缓冲、流、网络、HTTP、TLS、进程与 Worker Threads 等。除免费在线版外，它还提供印刷版、电子版和包含 Runtime Lab 的 Raw Mode，并配套框架课程、面试题、错误 AI 答案分析、故障仓库和系统设计场景，帮助后端开发者深入理解 Node.js 的实际运行方式。

- 📖 **免费在线阅读**：NodeBook 目前已有 15 章，全部可在网站上免费阅读，主题从 V8 和事件循环延伸到套接字、HTTP 与 TLS。
- 🧩 **三卷内容结构**：Volume I 讲解 Node.js 运行时，共 8 章；Volume II 讲解网络与协议，共 5 章；Volume III 讲解工作执行与原生代码，共 2 章。每章被设计成一本书，篇幅较长的章节需要更长时间阅读。
- ⚙️ **背压机制示例**：在 Streams 章节中，当 Writable 的队列达到阈值时，`write()` 返回 `false`，`pipe` 或 `pipeline` 会暂停向上游请求更多数据，直到目标排空；但更低层可能已持有缓冲块、文件系统或套接字原生缓冲以及 Transform 输入输出，因此背压只协调未来需求，不能移除已经进入队列的工作。
- 📦 **阅读与购买方式**：在线版免费；印刷版为 Volume I 的两部分，由 Amazon 销售；数字版提供所有卷的 EPUB 和 PDF，包含未来卷，价格为 $39.99。
- 🔑 **Raw Mode 套餐**：Raw Mode 包含数字版和全部 Runtime Lab，价格为 $69.99，一次付款可终身访问。
- 🧪 **实践与排错内容**：配套内容包括 50 节框架课程，目前已发布 23 章中的 10 章；还有 6 个可复现并修复缺陷的损坏仓库、40 个看似正确但实际错误的 AI 答案，以及 8 个后端系统设计场景。
- 🎯 **高级面试题库**：提供 102 道面向 senior 和 staff 岗位的面试题，并附带 393 道追问问题。
- 💡 **作者与读者规模**：作者 Ishtmeet Singh 表示，他希望写一本贴近代码、同时解释运行时行为的 Node.js 书；目前已有超过 150,000 人阅读 NodeBook。

### [GitHub - lirantal/nodejs-cli-apps-best-practices: 最大的 Node.js CLI 应用最佳实践列表 ✨ · GitHub](https://github.com/lirantal/nodejs-cli-apps-best-practices)

Liran Tal 维护的 nodejs-cli-apps-best-practices 指南以 CC-BY-SA-4.0 发布，汇总 41 条构建成功、共情且用户友好的 Node.js CLI 应用最佳实践，并提供面向 AI agents 的 SKILL.md 与多语言版本。内容覆盖命令行体验、分发、互操作、可访问性、测试、错误、开发、分析、版本与安全，并推荐 parseArgs、styleText 等 Node.js 内置能力以及常用 CLI 框架和工具，帮助开发者在交互、自动化、跨平台和安全场景下获得一致体验。

- 📚 **指南定位**：仓库由 Liran Tal 维护，目标是用细节和共情构建用户友好的 Node.js CLI；包含 41 条最佳实践、面向 AI agents 的 SKILL.md、英语及中文/西班牙语/俄语等本地化 README，贡献者可通过项目流程参与。
- 🧩 **命令行体验**：建议遵守 POSIX 参数约定，提供共情式错误恢复、跨调用状态持久化并遵循 XDG Base Directory，支持彩色输出与手动开关、富交互和可点击超链接，自动检测 TMPDIR/NO_COLOR/DEBUG/HTTP_PROXY 等环境变量实现零配置，正确处理 SIGINT 等 POSIX 信号，并为 -h/--help、子命令和异常参数提供可扫描的帮助与冲突提示。
- ⚙️ **参数解析**：中小型 CLI 优先用 node:util 的 parseArgs() 解析 process.argv，获得 values 与 positionals，并支持长短标志、默认值、重复选项、严格校验及 --no- 布尔否定；需要子命令、自动帮助、补全、类型转换或插件组合时再选 commander、yargs 或 Optique。
- 🔄 **互操作输出**：面向数据处理的 CLI 应接受 STDIN 管道输入，提供结构化输出，遵循跨平台启动与路径规则，按命令行参数、环境变量、项目、用户、系统配置的优先级取值，仅在交互式 TTY 且非 CI 时启用提示并用 --no-input 等显式关闭，将结果写 STDOUT、诊断写 STDERR，并为子命令和动态参数提供可选择且可逆的 shell completion，补全候选只写 STDOUT。
- 📦 **分发依赖**：建议缩小生产依赖和传递依赖足迹，使用 npm-shrinkwrap.json 固定直接与传递依赖但由维护者持续更新安全修复，也可用 ncc 将依赖打包进单文件；卸载时清理配置，npm v7 及以后需提供 --uninstall 等卸载选项，npm 6 及以下可用 pre/post uninstall 脚本。
- ♿ **可访问性**：为无 Node.js 环境用户提供发布到公共 registry 的 Docker 镜像，并通过终端能力自动检测、--json 等方式优雅降级彩色或动画界面；目标应为受支持且维护中的 Node.js 版本，旧版可用 Babel 转译或容器化规避，shebang 使用 #!/usr/bin/env node 自动定位运行时。
- 🧪 **测试本地化**：测试不要断言与系统 locale 相关的固定输出文本，例如不同语言环境可能把 Examples 翻译成对应语言，导致基于字符串包含的判断失败；应避免依赖英语默认输出。
- 🐛 **错误体验**：错误应包含可检索的错误码并给出可执行修复建议，如 E4002 提示通过环境变量提供 API token；提供由环境变量和选项启用的调试模式，使用 0 表示成功、1 表示失败等语义化退出码供 shell 和 CI 判断，并提供预填信息的 issue URL 与模板简化 bug 报告。
- 🔧 **开发约定**：在 package.json 中用 bin 对象解耦包名与可执行文件名，访问用户输入路径用 process.cwd()、访问项目内资源用 __dirname 配合 path.join，发布包通过 files 字段排除测试和开发配置等非运行文件。
- 📊 **分析隐私**：若收集使用和产品分析数据，必须显式提示并严格 opt-in，说明收集哪些数据、用途、隐私影响以及数据存储位置和期限，避免默认静默 phone home。
- 🔑 **版本管理**：提供 --version 或 -V 输出并退出，遵循 SemVer，在 package.json 维护版本并使错误信息和帮助文本显示版本；保持向后兼容并为弃用功能提供说明和替代链接，在 npm 发布带版本标签的发行版并维护清晰的 release notes 或 changelog。
- ⚠️ **安全边界**：最小化启用的命令行参数及可触达命令，避免授予敏感的 file system 读写等系统任务，防范不可信输入进入参数后造成的 argument injection；原文引用 git-interface、git-pull-or-clone、ungit、simple-git 等历史漏洞作为案例。
- 🌐 **工具资源**：附录列出 CLI 框架与工具，包括 oclif、yargs、@inquirer/prompts、ink、pastel、ink UI、blessed、prompts、vue-termui、clack、Optique 等框架，以及 VHS、@oclif/plugin-autocomplete、tabtab 等演示和补全工具，并链接 clig.dev 等教育资料。

### [GitHub - Agent-Field/CodeAF：面向开放模型的开源软件工厂 · GitHub](https://github.com/Agent-Field/CodeAF)

AgentField AI 开源了面向开放模型的编码 harness 兼软件工厂 CodeAF（Apache 2.0，Go 单二进制），目前处于早期预览阶段。它把一次对话拆成多个任务，在各自独立的仓库副本和分支上运行，并通过多模型分工、专用 subharness、自动检查与合并来承担中间调度工作；同时提供多项目单窗口、远程开发机、Headless 模式、自动化、组织自托管和性能/成本基准。在 DeepSWE 同一模型对比中，其 senior-dev 子代理以 62/113（54.9%）的解决率和 39.9 美分/已解决 issue 位列十个 harness 第一。

- 🚀 **产品发布**：CodeAF 是 AgentField AI 推出的开源软件工厂，使用 Go 编写为单个小二进制（磁盘约 53 MB），无需额外安装运行环境，采用 Apache 2.0 许可；当前为早期预览，官方提示仍会有粗糙边缘。
- 🧩 **单窗口多项目**：`home` 汇总本机所有项目和会话，显示需要你处理的事项、未读内容、运行状态和花费；`enter` 在标签页打开，`tab` 切换，`alt+k` 跳转到任意会话，离开的会话仍会持续流式执行任务，每个会话保留独立的审批规则、模型和花费上限。
- 🧩 **对话生成任务**：一条消息中提到的多件事可分别生成任务，每个任务在独立的仓库副本和分支上运行；通过既有检查的工作自动合入你的分支，但不会进入 `main`、`dev` 或发布分支；无法自动检查的结果进入 unread 等待人工选择接受或标记不正确。
- 🧪 **专用 subharness**：内置专家按任务类型运行：`senior-dev` 做编码改动并返回构建与测试结果，`sec` 做本地安全审计并输出 Markdown、JSON、SARIF 报告，`review` 审查 GitHub PR 并给出文件位置、原因、建议修复和覆盖范围；两者分别导入自 PR-AF 与 SEC-AF，`review` 和 `sec` 只读源码、不运行测试或利用代码，也不修改代码。内置专家在 macOS 和 Linux 上无需额外安装。
- 📊 **DeepSWE 基准**：在 DeepSWE 真实 GitHub issue 与官方验证器上，`senior-dev` 与另外九种 harness 均使用 DeepSeek V4 Flash：解决 62/113 个 issue（54.9%），十个 harness 中排名第一，成本 39.9 美分/已解决 issue；对比 Claude Code 16 个、Codex CLI 51 个、OpenCode 30 个，且成本分别为 3.4x、2.1x、4.8x。
- 🔄 **多模型分工**：每个任务默认由 crew 自动选模型：worker 负责主要工作，planner 规划运行并设计 subharness，checker 在落地前检查；同时有 reflex 和 small work 两个低成本席位处理记忆、标题、摘要、安全门控等小调用。模型根据目录元数据的学习权重和本机任务结果选择，`/crew` 可查看和限制模型，支持 `/crew pin`、`/crew models open`、`/task --best`、`/task --cheap` 和 `/redo stronger`；未设置时每任务限额默认 $5，可选每日上限。
- 🔗 **提供商接入**：内置 OpenRouter、DeepSeek、GLM、Kimi、MiniMax、Qwen、OpenCode Go、通过 ChatGPT 计划的 Codex、Ollama 以及任意 OpenAI 兼容端点；首次启动可在浏览器连接 OpenRouter 或输入 key，Codex 通过 `/connect` 或 `codeaf connect codex` 登录，Ollama 无需 key。
- 🌐 **远程开发机**：`codeaf chat --host devbox` 复用现有 SSH 配置，界面在本机渲染、会话在远端运行，因此打字不等待网络；断线后 5 分钟内自动重连，期间的问题会保留，桌面和笔记本可同时观看同一轮次；文件可双向传输并在本机编辑器中打开回复中的路径，手机可通过任意移动终端 SSH 接入同一实时会话并适配屏幕。
- ⚙️ **Headless 模式**：`codeaf do` 面向 CI、cron、脚本和 benchmark，原样接收 brief，完成规划、运行和检查后输出单个 JSON 对象及退出码；需要询问时采用最佳答案并记录假设。`exec` 只运行一个 worker 且不生成计划，`run` 执行用户编辑过的计划。
- 🗓️ **自动化**：提醒、定时任务和监视功能统一通过自然语言设置，卡片会显示将运行什么、何时运行以及单次可花费金额；它们只在 CodeAF 打开时运行，关闭期间错过的任务会在下次打开时补跑一次，`/automations` 展示每个自动化及其历史；标记为 always 的记忆会作为规则应用于所有未来工作。
- 📦 **Model Pool 模型池**：默认关闭，可通过 `model_pool = on` 或 `CODEAF_MODEL_POOL=on` 开启；开启后只发送经过计算的无数值文本指标，包含角色、模型、数值、评判模型、入口、规模分组和日期，并带每次安装的 nonce，绝不包含代码、prompt、路径或身份；`codeaf pool status` 可查看待发送内容，`model_pool = off` 关闭，`read` 模式只使用模型池而不发送数据，`CODEAF_TELEMETRY=off` 会将其限制为只读。
- 🏢 **组织自托管**：组织是公司自行托管的 CodeAF 服务端，成员从桌面应用加入并使用独立的组织账户，聊天运行在组织机器的独立沙箱中，在所有者共享前保持私有，模型密钥和 git 访问权限不会进入聊天；在 `deploy/org` 执行一次 `docker compose up` 即可启动服务端、AgentField 控制面、SWE-AF 和 PR-AF。
- ⚡ **性能占用**：官方性能基准显示：磁盘 53 MB，每新增会话约 27 MB RAM，16 个空闲会话共 507 MB，单轮峰值 122 MB，恢复 50 轮会话约 145 ms；对比中权重最大的竞品在磁盘上可达 1.1 GB、每会话可达 653 MB RAM、恢复可达 3.0 s。
- 🛡️ **遥测与隐私**：CodeAF 默认向 AgentField 发送匿名使用计数，包括版本、OS、模式、会话数、错误和 token 使用计数/区间，并关联随机安装 ID；不发送 prompt、代码、文件名、路径、仓库名、密钥、邮箱、IP、机器名或模型名；可通过 `/settings` 的 telemetry 开关、`CODEAF_TELEMETRY=off` 或 `DO_NOT_TRACK=1` 关闭，完整字段和时机记录在 `docs/TELEMETRY.md`。

### [如何检测Instinct的AI智能体](https://fingerprint.com/blog/how-to-detect-instinct-ai-agent/?utm_campaign=Classified121726&utm_source=NodeWeekly&utm_medium=newsletter)

Fingerprint 在其 Bot Detection Smart Signal 中新增对 Instinct 的识别，使风控团队能够将这种未声明身份、通过短信代为操作网站的 AI agent 与普通人类访客区分开来。Instinct 会使用用户凭据登录、通过短信向用户索取 MFA 验证码并长期执行任务，网站因此面临拦截真实客户代理或放行自动化操作的两难；文章介绍了检测上线范围、API 返回字段以及按库存、登录和结账场景采取不同响应的做法。

- 🚀 **检测上线**：Fingerprint 的 Bot Detection Smart Signal 现在会在响应中直接标注推断为 Instinct 的自动化流量，该能力正在推送并在接下来一周内覆盖所有账户，Pro 和 Enterprise 客户使用该 Signal 无需额外付费。
- 🧩 **Instinct 的运作方式**：Instinct 是 Spear Street Technology 推出的邀请制个人 AI 助手，由前 Sierra 研究科学家 Noah Shinn 领导；用户通过 iMessage、WhatsApp、SMS 或电话下达任务，后台运行在带真实浏览器的持久化云电脑上，可使用已连接账户和保存的凭据持续执行数小时。
- 🌐 **网站侧的表现**：Instinct 不会用 Web Bot Auth 签名流量，也不走官方集成，而是直接访问网站并伪装成人类；它会用用户凭据登录，遇到 MFA 时通过短信向用户索取 4 位验证码再代为输入，使网站看到的是一个执行人类任务的设备。
- 📈 **事件与规模背景**：2026 年 9 月，一名风投投资人让 AI 助手通过 Resy 预订 4 Charles Prime Rib，助手被指每小时向 Resy 发起数百次请求，导致其账户被停用后又被恢复；据报道 Instinct 用户数当月已超过 10 万，公司正洽谈以 100 亿美元估值融资。
- 🔍 **识别方式**：用户可创建免费 Fingerprint 账户并在站点添加 JS agent，然后通过 Server API 或 MCP server 查询 `bot_type: "instinct"`，或在仪表板按 bot 名称 "Instinct" 筛选；响应会返回 `bot: "bad"`、`bot_type: "instinct"` 以及 `bot_info` 中的类别、提供方、名称、身份和置信度。
- 🧠 **字段含义**：`bot: "bad"` 表示 Instinct 未声明自身身份，并不代表其用户恶意；`category: "ai_agent"` 表示代表用户行事的 AI agent，`identity: "unknown"` 表示已识别但未提供可验证身份，`confidence` 为 high、medium 或 low，示例中为 medium，`provider` 为 Spear Street Technology，`provider_url` 为 https://instinct.com。
- 🎯 **分场景响应**：对于预订或抢票等有限库存场景，可对 Instinct 会话限速，使其行动速度不超过人类；对于登录和账户变更，可在未识别 agent 进入敏感设置时升级验证；对于结账，可放行常规购买，并在会话同时带有浏览器篡改或 VPN 使用等 Smart Signals 时加强检查。
- 🧪 **自行验证**：持有 Instinct 邀请的用户可以给它发送 Fingerprint playground 链接，索取 event ID 后查询该事件，直接查看检测标签；文章称该检测正在逐步推送，想了解适配方式可联系支持团队，未使用 Fingerprint 的用户可免费开始。

### [托管式 Laravel、Rust、Rails 和 Python 主机 | Laravel Cloud](https://laravel.com/cloud?utm_source=cooperpress&utm_medium=newsletter&utm_campaign=laravel_launch_dec26&utm_content=node_1217%20)

Laravel Cloud 将托管运行从 Laravel 扩展到多语言和多框架场景，围绕自动框架识别、托管资源、AI 代理运维、弹性扩缩容和默认安全合规，降低应用部署与基础设施维护成本，并把 PR 预览、可观测性和告警纳入平台能力。

- 🚀 **多框架适配**：Laravel Cloud 会从代码仓库自动识别框架，并配置对应的构建、启动和运行时；官方列出支持 Laravel、Symfony、Rails、Django、Next.js、Nuxt、Go、Rust 等。
- 📦 **托管资源**：提供数据库、缓存、对象存储和 WebSocket 等一键资源，并集成 Resend 邮件与 Model Gateway AI 能力，不依赖特定语言或框架。
- 💻 **AI 代理与 CLI**：Cloud CLI 与 MCP 让编码代理执行部署、调试和管理，也可在命令行部署、跟踪日志、运行框架命令；列出 Copilot、Claude Code、Codex、Cursor、ChatGPT、Warp、Grok、OpenCode。
- ⚡ **快速部署与 PR 预览**：连接仓库后可在 60 秒内完成部署，提供不限量的应用、环境和用户；每个 Pull Request 自动生成类生产预览环境，合并后自动销毁。
- 🌐 **多区域部署**：可选择美国、加拿大、欧洲和亚太的 9 个区域，让应用部署在离用户更近的位置。
- 📈 **计算与自动扩缩**：Flex 可缩容至零，展示的起步示例为每月 4 小时活跃时长、约 $0.04/月起；Pro 常驻，二者内置支出上限。应用、数据库和缓存随流量自动扩缩，空闲休眠并以中位 500 ms 唤醒，还可预暖容量、从 Flex 512 MiB 升级到 Pro 32 GiB 而无需迁移。
- ⚙️ **托管队列**：托管 worker 队列按需自动扩缩，空闲时不产生费用，兼容 Laravel queues、Sidekiq、Celery、Bull 等。
- 🛡️ **安全与合规**：默认配置身份与访问控制及合规能力，包括 DDoS 防护与 WAF、SOC 2、HIPAA、GDPR、SSO 与强制 2FA、自动 SSL 和监控。
- 🔍 **可观测性与告警**：仪表盘直接展示应用日志、用量、指标和请求状态码，无需 SSH；支持按应用配置资源、部署和账单告警，并通过邮件或 Slack 发送。
- 🔄 **自动运维**：平台自动完成基础设施部署、安全加固和更新，无需维护窗口或手动打补丁。
