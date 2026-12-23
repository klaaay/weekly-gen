# [Issue #816: Bun 1.5 compiles JavaScript to machine code — JavaScript Weekly](https://javascriptweekly.com/issues/816)

### [Bun 1.5 | Bun Blog](https://bun.com/blog/bun-v1.5)

Bun 1.5 是涵盖 Bun 1.4.0 以来大量更新的大型版本，核心是 `bun compile` 将 TypeScript、JavaScript 及 npm 依赖提前编译为原生可执行文件，并把类型检查、lint、格式化、Vitest 兼容测试和 Rust 重写的高性能运行时组件整合进单一工具链；同时改进 HTTP/2、构建、包管理、Node.js 兼容与生产空闲开销，但引入生产模式默认值、异步断言必须 `await` 等破坏性变更。

- 🚀 **正式发布**：Bun 1.5 汇集自 1.4.0 以来的更新并关闭超过 1,300 个 issue；可通过 `bun upgrade` 升级，版本包含破坏性变更。
- ⚡ **AOT 编译**：`bun compile` 提供面向整个语言的提前编译，npm 包、CommonJS、Proxy 和 `any` 仍可工作；编译后的 Express 启动速度是 Bun JIT 的 3.5 倍、内存少 39%，Claude Code 的生产应用内存和 CPU 各降约 40%。
- 🧠 **类型驱动**：编译器先做类型检查并利用类型生成代码，例如将同构对象按类似 struct 的内存布局访问；遇到不可信类型时走较慢路径并保持与 `bun run` 相同结果，类型错误会使构建失败。
- 📦 **裁剪共享**：`--trim` 可移除未使用的 Bun 与 Node.js API，hello world 从 `bun build --compile` 的 160.5 MB 降到 19.4 MB；`--no-compile-runtime` 只写编译代码，hello world 为 0.6 MB，多程序可共享同一 Bun 版本运行时。
- 🛠️ **内置工具链**：内置 `bun check`、`bun lint` 和 `bun fmt`：类型检查器移植自 typescript-go，支持 TypeScript 7.1，最高比 `tsc` 7.1 快 3.7 倍；linter 提供 1,048 条规则并读取 ESLint/oxlint 配置；格式化器兼容 Prettier 配置。
- 🧪 **Vitest 兼容**：`bun test` 可直接运行 Vitest 测试文件，内置 `vitest` 模块并把 `vi` 能力扩展到 45 个函数，支持模块 mock 提升、fixtures、jsdom/happy-dom 和快照；暂不支持 `vitest.config.ts`、浏览器模式、bench 和 Chai 链式断言。
- 🔄 **Rust 重写**：以 Rust 替换 16 个 C/C++ 库，覆盖压缩、图像、归档、DNS、ICU、分配器和 Windows 事件循环；gzip 压缩约 5 倍、Brotli 最高 30 倍、zstd 2.3 倍，部分频繁 flush 或无 AVX2 场景会变慢。
- 🌐 **HTTP/2 支持**：`Bun.serve()` 支持 HTTP/2，与 HTTP/1.1 共用端口、routes 和 fetch handler；WebSocket、server push 与 response trailers 暂未在 HTTP/2 上支持。
- 💡 **运行时 API**：新增 `Bun.diff` 文本与数组差异及 unified diff 应用、`Bun.FetchSession` 独立 TLS/代理连接池、`Promise.allKeyed()`、`import.meta.glob`、`Bun.Archive` zip 读写，以及 WebSocket `pause()`/`resume()` 背压。
- 🎯 **构建增强**：构建器可树摇命名空间和动态导入，使 Effect/Zod 小示例包体最多缩小 79%；新增 `--dts` 生成声明文件、`--library` 生成可发布包、二进制/base64/dataurl 等加载器及 `--css-target`。
- ⚙️ **数据客户端**：`Bun.SQL`、`bun:sqlite` 与 `node:sqlite` 修复 51 个问题，支持 PostgreSQL 查询取消、COPY 流、JS 数组参数和 better-sqlite3 风格自定义函数；`Bun.redis` 支持 `{ buffer: true }` 读二进制、重连恢复订阅和更明确的错误。
- 📈 **引擎提速**：JavaScriptCore 优化使 Map 遍历最高 6.9 倍、对象数组 JSON 处理最高 2.3 倍、大 BigInt 最高 15 倍、部分 TypedArray 操作最高 8 倍、数字 `toLocaleString()` 最高 57 倍。
- 💻 **空闲开销**：生产空闲开销下降：空闲服务器 CPU 降低 71% 至 91%，JIT 生成的机器码可在闲置后删除，Next.js SSR、Express、Fastify、Hono 的闲置内存均下降。
- 🔗 **Node.js 兼容**：Node.js 兼容继续补齐，版本报告为 26.12.1 且 `NODE_MODULE_VERSION` 保持 147；`node:diagnostics_channel` 通过 71 项测试，内置 `ws` 通过 234/271 项，并补充 crypto、sqlite、dns、tls、http2 等 API。
- 🔧 **包管理**：`bun install` 修复 133 个问题，热缓存 hoisted 安装在 Linux 最高快 3.8 倍，新增 Yarn Berry lockfile 迁移、`bun pm fetch` 与 `--offline`、指数退避、`bun publish --recursive`、pnpm 风格 peer 解析和 `packageExtensions`。
- ⚠️ **破坏性变更**：破坏性变更包括 `Bun.serve()` 与 `bun build` 默认生产模式、异步断言必须 `await`、`vi.mock()`/`jest.mock()` 提升、从 `vitest` 导入采用 Vitest 语义、CSS 默认面向较新浏览器、无法完成的顶层 `await` 以代码 13 退出。
- 🛡️ **安全修复**：版本包含 TLS、HTTP、WebSocket、归档解压、数据库客户端和包管理器等安全修复，文章建议所有用户升级；同时提示部分 Windows 原生插件因移除 libuv 不再工作。
- 🔍 **编译限制**：`bun compile` 只能为当前平台构建，默认不读取 `.env` 或 `bunfig.toml`，`import()` 仅加载构建内代码，`node:fs`/`Bun.file()` 读取的文件需用 `--asset` 嵌入；依赖替换内置方法或模块加载钩子的部分包不兼容，且未类型化代码上预热后的 JIT 可能更快。

### [ClickHouse 托管 Postgres | ClickHouse](https://clickhouse.com/campaigns/clickhouse-managed-postgres?utm_medium=sponsored-content&utm_source=javascriptweekly&utm_campaign=2026-12-22_Primary_Clickhouse)

ClickHouse 推出 ClickHouse Managed Postgres，将 Postgres 的事务能力与 ClickHouse 的分析能力整合为统一数据栈，面向实时和 AI 驱动应用。该服务已在 AWS 正式可用、在 GCP 私有预览，并提供 30 天免费试用及符合条件工作邮箱的 300 美元试用额度。其核心卖点包括本地 NVMe 性能、企业级高可用与灾备、Postgres 到 ClickHouse 的实时 CDC 复制，以及通过 `pg_clickhouse` 实现统一查询层。

- 🚀 **发布与试用**：ClickHouse Managed Postgres 现已在 AWS 正式可用，GCP 处于 Private Preview；提供 30 天免费试用，工作邮箱可获 300 美元试用额度，并支持邮箱、Google 和 Microsoft 注册。
- ⚡ **NVMe 性能**：企业级 Postgres 运行在本地 NVMe 存储上，面向 I/O 密集型负载宣称最高 10 倍性能提升，具备微秒级延迟和数百万 IOPS，避免 EBS 限流和网络抖动，并加速 `VACUUM`、检查点和逻辑复制等操作。
- 🛡️ **高可用与灾备**：按设计内置高可用，最多可预留两个专用 standby 实例；读副本单独提供以保障可靠性。支持自动备份、基于 WAL 归档的时间点恢复、端到端加密和私有网络，基础设施由 Ubicloud 提供。
- 🔄 **实时 CDC 复制**：通过 ClickPipes Postgres CDC 连接器将 Postgres 数据实时复制到 ClickHouse，支持初始快照和基于 CDC 的增量更新，复制延迟低至数秒，宣称可带来最高 100 倍分析加速；后续将增加亚秒级延迟、持续事务复制下的可靠 slot 刷新等能力，且仅面向 ClickHouse Managed Postgres。
- 🧩 **统一查询层**：使用 `pg_clickhouse` 扩展可直接从 Postgres 查询 ClickHouse，无需代理或额外查询层；查询会透明下推到 ClickHouse，支持连接、过滤、聚合和函数。目前 22 个 TPC-H 查询中有 14 个可完全下推，实现 60 倍以上加速，并继续扩展到 CTE、窗口函数等。
- 📦 **开源技术栈**：技术栈由 Postgres 负责事务、ClickHouse 负责分析、PeerDB 负责 CDC、`pg_clickhouse` 提供统一查询层，强调无供应商锁定并让用户完全控制数据。
- 🏢 **客户验证**：原文客户案例提到，有客户从 Aurora 迁移后在生产环境运行约 8.5 TB 热数据并获得 NVMe 低延迟；也有客户在 ClickHouse 团队支持下将多个多 TB 工作负载从 RDS 和 Aurora 迁移至 ClickHouse Postgres。

### [Node.js — Node.js 26.15.1 修复了 JSON.parse 中的一个严重漏洞](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)

Node.js 项目发布安全公告称，Node.js 26.15.1 修復了 JSON.parse() 中的一个严重内存损坏漏洞（CVE-2026-143945），该问题影响 26.x 线所有早先版本及部分 27 alpha 版本，可导致进程崩溃，并在特定条件下实现远程代码执行。由于 JSON.parse() 由 Node.js 内置的 V8 引擎实现，此次修复是对上游 V8 改动的回移植；Node.js 22 和 24 不受影响。项目表示，修复已在 12 月 17 日的常规版本 26.15.1 中发布，但完整安全影响是在发布准备之后才确认，因此单独发布公告，提醒用户将 26.15.1 视为安全更新并尽快升级。

- 🚀 **发布与范围**：Node.js 26.15.1 修復了 26.x 线全部早先版本的漏洞，27 alpha 版本则从 27.0.0-alpha.0.4.0 起获得修复；Node.js 24 和 22 不包含受影响的 V8 代码，无需处理。
- 🐛 **漏洞机制**：在 V8 14.6 中，JSON.parse() 拒绝某些深度嵌套的畸形文档时会按预期抛出 SyntaxError，但会留下不一致的内部状态，使进程在内存损坏的情况下继续运行；用 try/catch 捕获错误，或使用框架的 JSON body parser，都无法规避。
- ⚠️ **影响与利用条件**：攻击者可远程、未经认证地发送 JSON，导致进程崩溃；项目收到并复现了针对官方 Node.js 26.15.0 二进制的最小 HTTP 应用 PoC，其远程代码执行利用需要：一个会回传解析后 JSON 的端点、匹配特定构建的二进制，以及没有 HTTP 反向代理的连接。在 nginx 之后时该利用失效，但仍可能被崩溃。
- 🔧 **修复来源**：该修复是上游 V8 改动 `c00d450dc609` 的回移植，合入 #68338。
- ✅ **建议操作**：运行 `node --version` 检查版本；任何低于 `v26.15.1` 的 26.x 版本都应立即升级，并重启所有 Node.js 进程，包括长运行服务和基于旧基础镜像构建的容器。

### [TypeScript 全新的 Content Mapper API 意义重大](https://colinhacks.com/essays/typescript-content-mappers)

TypeScript 7.1 引入 Content Mappers，把外部格式到 TypeScript 类型的映射做成 tsc 原生插件机制，使 .sql、.toml、.vue 等非 TS 文件可以直接被 import，并获得类型检查、源码诊断和编辑器导航。它旨在替代 codegen watcher、框架包装编译器和把其他语言改写进 TS DSL 等长期权宜方案，同时为 TypeScript 7 的 Go 编译器提供统一的框架与工具集成路径。

- 🚀 **正式发布**：TypeScript 7.1 已发布 Content Mappers，这是直接内建于 TypeScript 编译器的一等插件系统；工具和框架作者可在普通 .ts 中直接 import .sql、.toml、.vue 等文件，悬停变量即可查看推导出的类型签名。
- 🧩 **注册与协议**：在 tsconfig.json 的 contentMappers 中注册包，包在 package.json 的 typescript.contentMapper 下声明 exec 命令和 extensions；tsc 遇到已注册扩展名时，通过 stdio 上的 JSON-RPC 把文件内容发给 mapper 进程，并取回虚拟 TypeScript 模块。
- 🛠️ **诊断与范围映射**：mapper 可额外返回 diagnostics 和 span mappings：前者把 .sql 错列、.csv 坏行等源码问题以正常 tsc 错误显示在正确行列，后者把虚拟 TS 范围映射回原文件，使 hover、go-to-definition、rename 和符号高亮可在非 TS 文件内工作，由原生 tsc 和 TypeScript 7 内置语言服务器直接处理。
- ⚠️ **仅限类型检查**：Content Mappers 只服务 tsc 和编辑器类型检查，TypeScript 不会为映射文件生成 JS；运行时仍需搭配 Vite、webpack、Next.js 等 bundler 插件或 Node --import loader。CLI 运行需要 --runExternalCode，VS Code 中则受 workspace trust 限制。
- 🔄 **替代旧工作流**：过去项目依赖 graphql-codegen、prisma generate、sqlc、typed-css-modules 等 codegen watcher，或 vue-tsc、svelte-check、astro check 等包装编译器，或把非 JS 格式重写成 TS DSL；Content Mappers 让 tsc 直接读取外部格式，减少过期产物、合并冲突和 CI 漂移，也避免 TS 7 转到 Go 后 JS monkey-patching 失效的问题。
- 💡 **类型安全 SQL**：Reylo 的 mapper 直接解析 .sql，并用 Rust 引擎对照 Postgres、MySQL、SQLite 或 DuckDB 开发数据库，推导参数类型、列类型、可空性、嵌套 JSON 形状和行基数；修改数据库列名或写错查询会被 tsc 立即标记，生产运行时则由 bundler 插件把 .sql 编译成小型 JS 模块。
- 🎨 **CSS 与 GraphQL**：css-modules-content-mapper 为 .module.css 生成真实 class 名类型，提供补全、跳转到 CSS 源文件和拼写错误提示；@gql.tada/content-mapper 让 .graphql 中的操作和片段作为带类型的 gql.tada document 导入，并对照 GraphQL schema 检查，把语法和缺字段错误直接报在 .graphql 文件上。
- 📦 **生态与扩展**：awesome-content-mappers 已收录面向 TOML、YAML、JSONC、CSV、Markdown frontmatter、.env、GROQ、Protocol Buffers、JSON Schema、WGSL、通过 Node-API 导入 C/C++/Rust 函数、自定义语言和 prompt 模板等格式的 mapper；content-mapper-starter 还提供预接好 tsc 与运行时 loader 的起点。

### [宣布 TypeScript 7.1 发布 - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)

TypeScript 7.1 于 2026 年 12 月 17 日正式发布，在导入属性环境模块声明、源码阶段导入、es2026 标准库、分入口新 API、内容映射器、实验性 WebAssembly 支持和大量性能优化方面带来更新，同时以更强分布类型参数检查等行为变更提示升级者。其核心意义在于增强对多格式框架与嵌入代码的支持，并为工具链和构建性能提供更现代的基础设施。

- 🚀 **正式发布**：TypeScript 7.1 正式稳定，可通过 `npm install -D typescript` 安装。相较 Beta/RC，正式版包含更多性能与内存改进、API 与内容映射器能力及默认值、新增 `--disableDynamicImportExtensionRewriting`，并发布实验性 WebAssembly 包；编译器继续负责类型检查并剥离类型语法输出 JavaScript。
- 🧩 **导入属性环境模块**：环境模块声明支持 import attributes，可写 `declare module "*" with { type: "css" }` 等，从而按属性而非扩展名推导 `CSSStyleSheet`、`string`、`Uint8Array` 并拒绝缺少必需属性的导入。此类声明不会校验磁盘文件，也不内置于 TypeScript 库，建议库作者不要随包发布，由最终用户在项目中声明。
- 🔄 **源码阶段导入**：新增 `import source` 与动态 `import.source`，导入结果为 `AbstractModuleSource`（在 `lib.esnext.d.ts` 中），WASM 导入为 `WebAssembly.Module`，可直接传给 `WebAssembly.instantiate` 并保持对象身份，适用于 `Map`、`Set` 和比较。使用需 `--module` 为 `esnext`、`nodenext` 或 `preserve`，且 `--lib` 或 `--target` 启用 `esnext`；JavaScript 源导入仍缺乏广泛工具支持。
- 📦 **es2026 目标与库**：`--target es2026` 与 `--lib es2026` 成为稳定选项，把已稳定的 ECMAScript 2026 声明纳入其中，包括 `Math.sumPrecise()`、`Iterator.concat()`、`JSON.rawJSON()`、`Error.isError()`、`Map`/`WeakMap` 的 `getOrInsert*`、`Uint8Array` 的 Base64/Hex 方法及 `Array.fromAsync()`。
- 📚 **esnext 库方法**：`--lib esnext` 增加提案方法：`Promise.allKeyed`、`Promise.allSettledKeyed`、`Iterator.zip`、`Iterator.zipKeyed`、`Iterator.prototype.chunks`、`Iterator.prototype.join`、`Iterator.prototype.includes`。
- 🛠️ **新 API 入口**：新 API 拆分为多个入口：`typescript/sync`、`typescript/async`、`typescript/fs`、`typescript/ast`、`typescript/ast/is`、`typescript/ast/factory` 及实验性 `typescript/wasm`，分别提供同步/异步编译器客户端、请求级文件系统、AST 类型与节点守卫、构造与不可变更新函数等。
- ⚙️ **快照与文件系统**：核心模型是 snapshot：`api.createSnapshot` 创建某个时点的项目与程序，`snapshot.update` 可基于旧快照增量派生并保留 Program id；API、Program、Snapshot 均为 Disposable，需用 `using` 或显式 `close`/`dispose`。文件系统提供 `createFileSystem`、`createFileSystemWithLib`、`createFileSystemLayer`、`createFileSystemFromSnapshot`，支持内存虚拟文件、分层覆盖、`emitToString` 和通过 `fileNotifications` 提供文件变更，当前文件监视需外部完成。
- 🎨 **内容映射器**：内容映射器成为一等插件点，可把 Vue、Astro、Svelte、MDX、Ember、CSS Modules 等嵌入 JS/TS 的文件转换成带源映射的虚拟表示，从而在类型检查、诊断和编辑器中支持这些区域。需在 `tsconfig.json` 的 `contentMappers` 注册包并可指定 `extensions`；命令行需 `tsc --runExternalCode`，VS Code 需信任工作区并授予权限，也可用 `js/ts.contentMappers.enabled` 关闭。
- 🔧 **禁用动态重写**：新增 `--disableDynamicImportExtensionRewriting`，在启用 `--rewriteRelativeImportExtensions` 时不再为动态 `import()`/`require()` 的非字面量路径生成运行时扩展名重写辅助函数，静态相对导入重写仍保留；适用于内容映射器指定 `outputExtensions` 且配合 `include` 过滤导致辅助函数无法可靠重写的场景，但路径正确性改由开发者或工具保证。
- 🌐 **实验性 WASI 支持**：实验性支持 `wasip1/wasm`，新包 `@typescript/typescript-wasip1-wasm` 提供 `lib/tsc.wasm`，可经 `instantiateWasm` 作为库调用 API，也可在 wasmtime、wasmer、wazero 等 WASI 运行时中运行 `tsc` CLI 或 LSP；这使 TypeScript 7.1 可在浏览器、TypeScript Playground 及 VS Code Web 中实验运行。
- ⚡ **性能优化**：大量优化降低内存压力并加速构建；默认 4 个类型检查线程、`--noEmit` 下，mui-docs 从 19.1s 降至 8.77s（2.2x，减少 54.2%），sentry 从 17.5s 降至 12.8s，vscode 从 19.4s 降至 14.9s，bluesky 从 3.97s 降至 3.3s；内存方面 mui-docs 减少 49.2%，t3code-server 减少 29.0%，bluesky 减少 28.0%，sentry 减少 27.7%，vscode 减少 26.6%。
- ⚠️ **行为变更**：分布类型参数检查更严格：条件类型在类型参数上分布时，分支内的 `T` 应视为原类型的新子类型参数，不再与其他受原参数约束的类型自动兼容，例如 `Show<A, B>` 在分布后的 `A` 上可能报 `B` 不满足 `A` 的约束；升级时可能需要移除不必要约束或补充条件检查。本版 DOM/`lib.d.ts` 类型更新也可能影响现有类型检查。
- 🔮 **后续计划**：TypeScript 7.2 是下一步重点，将强调构建速度和内存效率，迭代计划将在未来几周公布。

### [Node.js 2026 年度回顾](https://node-wrapped-2026.jasnell.me/)

该页面未能提供可整理的技术内容，正文只显示标题「Node.js 2026, wrapped」和首页提示「Loading a year of commits.」，没有给出任何版本、提交、功能变更或具体数据，因此无法据此形成有效的技术周刊摘要。

- 📝 **内容范围**：原文正文只有标题「Node.js 2026, wrapped」及首页提示「Loading a year of commits.」，没有实际文章正文。
- ⚠️ **信息不足**：页面只有标题和加载占位提示，没有具体版本号、技术机制或示例，因此无法总结任何实质更新。

### [我们已经摆脱 Electron 了吗？](https://areweoverelectronyet.com/)

这份 Electron 迁移追踪页覆盖 197 款热门桌面应用，统计显示 29 款已离开 Electron，其中 17 款转向原生、12 款为其他退出；另有 7 款迁移中、161 款仍在使用、4 款有原生计划。按受欢迎度加权后，原生迁移仅占 81.6/525.2 分（7.8%），前 25 名中只有 Xbox 和 Unity Hub 转向原生，说明开源与独立工具中的迁移案例增多，但头部主流应用仍高度依赖 Electron。

- 📊 **总体盘点**：197 款应用中，29 款已离开 Electron（17 款转向原生、12 款其他退出），7 款处于迁移中，161 款仍在使用，4 款有原生计划；未加权看，离开 Electron 的比例为 29/197，约 14.7%。
- ⚙️ **加权口径**：每款应用先得 1 分，开启加权后榜首额外得 9 分，此后每 25 名加分减半，权重四舍五入到 0.1；用离开 Electron 应用所得分数除以全部应用总分，原生占比使用同一分母，受欢迎度由名称认知度和公开项目统计估算。
- 🎯 **前 25 名**：前 25 款中仅 Xbox 和 Unity Hub 转向原生：Xbox 于 2020 年从 Electron 迁到 React Native，2026 年 Insiders 测试 Rust+GPUI 预览；Unity Hub 4 改用 Rust+GPUI，启动约快 10 倍，Windows 下载包从 248 MB 降至 58 MB。
- 🔄 **迁移中案例**：Discord 的 Phoenix（Rust+GPUI）向 Nitro 会员开放 Mac、Windows、Linux 早期访问，默认客户端仍是 Electron 且未定全面推出日期；抖音 Windows 仅在启动阶段改用 Lynxtron，冷启动后首屏等待的 90 分位从 19 秒降到 10.8 秒；Loom 仅为 macOS 15+ 提供原生版，体积约缩小 80%；Screen Studio 的 Swift 公测要求 Apple silicon 和 macOS 27+，体积从 984 MB 降到 274 MB；Wappler 8 的 Rust+GPUI 重写仍在开发。
- 🧩 **原生重写**：OpenCode Desktop 2.6 用 Rust+Rune 替换 Electron+SolidJS，启动不再加载 Chromium，但保留可选内置浏览器；Longbridge Pro 1.0 以 Rust+GPUI 重写并开源 GPUI Kit；Ray 4 用 Rust+GPUI 后空闲内存约为旧版四分之一、下载体积约为五分之一；CodeNomad 2.0 改用 Rust+Rune，OP Studio 使用 Rust+wgpu。
- 🌐 **Tauri/WebView**：Plexamp 4.50.3、AMD Lemonade 10.3、CC Switch 3.0.1、Jan、IMGo 1.0、OhMyGame、Fluxzy Desktop 2 等改用 Tauri 或系统 WebView；AMD Lemonade 的 Windows 安装包从 112.6 MB 降至 8.1 MB，但 Linux AppImage 因仍需携带 WebKitGTK 仅从 106.1 MB 降到 77.2 MB。
- 🛡️ **仍用 Electron**：161 款仍在使用，包括 ChatGPT/Codex、Canva、QQ、VS Code、Slack、Notion、Dropbox、Claude Desktop、Signal、Figma、GitHub Desktop、Docker Desktop、1Password、Trello 和 Obsidian；部分采用混合方案，如 WhatsApp 在 Mac 用 Catalyst、Windows 用 WebView2，Teams 双平台用 WebView2，VS Code 仅在 Electron 内测试 Rust+WebAssembly 与 WebGPU 渲染器而非独立重写。
- ⚠️ **限定与范围**：部分迁移只覆盖启动阶段、单一平台或小范围测试，例如抖音仅启动画面、Loom 仅公布 Mac、Discord 仍为早期访问、Screen Studio 为公测且系统门槛较高、Desktop Docs 的 2025 年切换虽记录在案但当前构建未核实；另有项目评估后放弃或回退，如 GitHub Desktop 重看 Tauri 后无迁移计划、Rancher Desktop 承诺继续用 Electron、Chatbox 试用 Tauri 后回到 Electron。

### [告别 Electron：在 Rune 上实现原生桌面与 Web | OpenCode](https://opencode.ai/changelog/v2.6.0)

总结失败：模型未返回符合格式的摘要。

### [2026年回顾 | e18e](https://e18e.dev/blog/year-in-review-2026.html)

e18e 回顾 2026 年：围绕现代、轻量依赖与运行时性能，`module-replacements` v3、框架性能跟踪站、ESLint 插件与 CLI 等核心工具完成发布或扩展，并通过 npmx、上游框架修复、下载增长以及 Chrome、Depot、Cloudflare 的赞助扩大影响；2027 年计划推进框架性能 v2、AI 工具链与 Baseline 支持。

- 🚀 **数据发布**：`module-replacements` 3.0.0 在 2 月起九个 beta 后于 7 月 3 日发布，至 12 月 2 日的 3.5.0 已累计五个 minor 版本；全年收到 537 个合并 PR、来自 50 位贡献者，新增 533 个 issue，映射模块从约 570 个增至 1000 多个。
- 🧩 **v3 数据模型**：v3 增加引擎约束，使工具只推荐目标运行时支持的替代项；加入经上游数据校验的 `web-features` ID；并为原生替代和代码片段替代补充描述与示例，而 v2 仅对已文档化的替代项提供这些信息。
- 🔗 **npmx 集成**：3 月起与 npmx 合作，在用户查找包的位置标出冗余包、较上一版本体积或依赖增长的包，以及有更轻替代方案的依赖；已促成此前未主动寻找 e18e 工具的人提交清理 PR。
- 🌐 **框架性能跟踪**：`frameworks.e18e.dev` 于 11 月上线，以纯 HTML 为基线跟踪 Astro、Next.js、Nuxt、Pracht、React Router、Solid、SvelteKit、TanStack Start 和 Void 的开发时间与运行时指标；该仓库全年 829 个合并 PR，是最活跃仓库，@alexanderkaran 主导。
- 🐛 **上游性能修复**：剖析测试应用推动上游修复：Nuxt 4.7.0 较 4.6.4 将 1000 个 `<NuxtLink>` 的 SSR 负载从 134 提升到 547 请求/秒，客户端首次内容绘制从 225ms 降至 106ms，初始加载从 80 kB/14 请求降至 61 kB/3 请求；Solid 2.0 的 SSR 负载在并发下从约 200 提升到约 390 请求/秒，其中一个非 ASCII 字符 `→` 曾导致 V8 将整页存为双字节字符串；React 的 RSC 载荷改用 `JSON.parse` 加遍历替代 reviver，解析约快 75%，惠及 Next.js 等框架；TanStack Router 与 Vue Router 的链接渲染修复已提交上游。
- ⚡ **ESLint 插件**：ESLint 插件首版于 2025 年圣诞节前一周发布，1 月约 1,000 周下载；3 月 `@antfu/eslint-config` 默认启用后，周下载从约 16,000 升至近 100,000；4 月加入 `ban-dependencies` 规则，使 `module-replacements` 数据集每条记录都显示为编辑器 lint 警告，@webpro 贡献包括 `prefer-static-collator`、`no-spread-in-reduce` 在内的九条规则；目前成为 Vite、Sentry、Mapbox GL JS、Leaflet、changesets、lint-staged、knip 等的依赖，并突破 100 万周下载。
- 🛠️ **CLI 状态**：`e18e` CLI 检查整个项目、依赖树和目标运行时；今年迁移到 `module-replacements` v3，可读取 `engines` 字段与 browserslist 配置，仅建议目标支持的替代项，并通过 `web-features-codemods` 建议现代语法；尚未到 1.0，当前可试用 0.8.0 预发布版并反馈问题。
- 📦 **新项目**：新增 `replacements.fyi`（4 月上线，搜索替代数据集）、`@e18e/deopt`（追踪并可视化 Node.js 中 V8 反优化）、`@e18e/mcp`（为智能体推荐现代高性能包的 MCP 服务器）、`e18e/skills`（以 Claude Code 插件分发的性能技能）、`npm.rest`（带额外元数据的 npm registry 数据库与 API，仍在早期开发）和 `esmodule.com`（ES 模块入门及 esbuild、Rolldown、Rollup、webpack 迁移指南）；`setup-publish` 达到 1.0。
- 💬 **社区与议题**：`e18e & Friends` 由 @thealexlichter 主持，2 月 10 日首播，全年已播四集，嘉宾涵盖 typescript-eslint 维护者 Josh Goldberg、Vue Amsterdam 线下性能讨论、微软 Jake Bailey 谈 TypeScript 移植到 Go、Porffor 作者 Oliver Medhurst；`ecosystem-issues` 跟踪器新增 90 个汇总议题，包括用 Clipboard API 替换剪贴板包、迁移离开 Babel 7。
- 📈 **下载里程碑**：`tinyglobby` 达 3.4 亿周下载（原 6200 万），`tinyexec` 2.67 亿（原 3600 万），`obug` 1.99 亿（原 670 万），`knip` 3700 万（原 600 万），`modern-tar` 3000 万（原 30.9 万）；`module-replacements` 超过 130 万，`@e18e/eslint-plugin` 首发不到一年超过 100 万。
- 🏢 **赞助与基础设施**：Google Chrome 于 1 月通过 Chrome Performance fund 赞助；Depot 作为基础设施伙伴，`frameworks.e18e.dev` 的所有基准都在其 runner 上运行，包括上述 Nuxt 数据；Cloudflare 的 Vite Ecosystem Fund 于 10 月开始赞助。
- 🔮 **2027 路线**：Framework Performance v2 将扩展到非元框架并单独基准测试框架，改进站点可读性，增加大规模数据集的渲染/交互基准和 CVE 等安全信息；AI 工具方面要让 MCP 服务器和 skills 更实用，并让 e18e 数据进入更多既有工具；Baseline 工具与 Google 合作，已在路线图中，计划为 `@e18e/eslint-plugin` 和框架性能项目加入 Baseline 信息，以 limited availability、newly available、widely available 阶段设定目标。

### [replacements.fyi - 性能更出色、更安全的 npm 包替代方案](https://replacements.fyi/)

replacements.fyi 是一个面向 JavaScript 项目的依赖精简查询工具：输入包名即可获知哪些依赖不再需要，并支持扫描 package.json、浏览全部条目和随机探索。它帮助开发者快速发现可移除或可替换的依赖，降低项目依赖负担。

- 🔍 **包名查询**：输入包名后，站点会告诉你哪些内容不再需要，帮助快速判断依赖是否可以精简。
- 📦 **示例包**：页面列出 `is-number`、`left-pad`、`is-odd` 和 `object-assign` 作为示例包名。
- 🛠️ **扫描依赖清单**：提供 `Scan package.json` 入口，可直接扫描项目的 package.json，辅助发现可精简的依赖。
- 🧭 **浏览与随机探索**：提供 `Browse all` 浏览全部条目，以及 `I'm feeling lucky` 随机推荐入口。

### [随着 Next.js 转向 Turbopack，弃用 webpack 支持 | Next.js](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack)

Next.js 宣布在 2027 年初发布的 Next.js 17 中让 Turbopack 成为唯一 bundler 并移除 webpack 支持，同时提前给出迁移时间表、发布 Turbopack 迁移指南并把 Next.js 16 LTS 支持延长至 2028 年底。当前 Next.js 16 中 Turbopack 已承担超过九成生产构建和开发会话，目标是统一框架与编译器的集成、提升构建和开发性能并降低长期维护成本。

- 🚀 **移除 webpack 时间表**：Next.js 17 将于 2027 年初发布，届时 Turbopack 成为唯一 bundler，webpack 支持将被移除；官方提前公告以提供可预测的迁移时间，并已发布 Turbopack 迁移指南。
- 📊 **采用率现状**：过去一个月，Next.js 16 工作负载中 Turbopack 承担了 90.4% 的生产构建和 91.0% 的开发会话；仍在用 webpack 的 9.0% 开发会话中，超过一半即全部会话的 4.6% 没有自定义 webpack 配置。
- ⚡ **构建性能提升**：在匹配 CPU 核数运行两种 bundler 的 Next.js 16 项目中，`next build` 总耗时中位数在 4 核、8 核和 30 核机器上分别减少 70%、75% 和 85%；Turbopack 跨 CPU 核并行编译，而非单线程处理模块图，并配合构建持久化文件系统缓存避免重新编译未变更模块。
- 🧩 **开发与产物优化**：`next dev` 的持久化磁盘缓存加速重启，`Fast Refresh` 与 `Server Fast Refresh` 保持客户端和服务端热更新，长会话通过自动内存回收避免持续占用 RAM；生产包通过 tree shaking、chunking 和 export mangling 与 webpack 持平，并提供 `next build --analyze` 的 Turbopack Bundle Analyzer 及 `next-bundle-optimizer` agent skill 按路由检查浏览器与服务端产物。
- 🔄 **单一 bundler 设计**：webpack 模式下 Next.js 需要启动并协调多个编译器实例，分别构建服务端、浏览器和边缘目标；Turbopack 以单一多运行时模块图移除这一协调层，使 Server Components、Server Actions 以及开发与生产一致性更快、更易推理。
- 🛠️ **双 bundler 成本**：同时维护两套 bundler 会增加 `next` 包安装体积；Turbopack 与 webpack 使用不同的 Fast Refresh 协议，双分支代码路径中容易出现陈旧状态 bug；webpack 的 Babel 集成还重复了 SWC 中已维护的转换，可能造成两者细微差异。
- 🔮 **后续功能依赖**：跨部署的 “use cache: remote” 缓存、不可变静态资源、实验性 Go 支持（`route.go` 与 `proxy.go`）以及实验性 Rust React Compiler 都依赖与 Turbopack 的深度集成；维护 webpack 第二实现会拖慢开发与生产服务器改进，单一编译器还提供内置性能分析能力。
- 📝 **迁移路径**：没有自定义 webpack 配置的项目通常只需升级到 Next.js 16.5 并从脚本移除 `--webpack`；使用自定义 loader、plugin 或 alias 的项目可依赖 Turbopack 对多数 webpack loader 及 loader API（`utils`、`fs` 和构建依赖）的支持，迁移指南把常见 webpack 模式映射到内置功能或 loader 等价方案，缺失 API 或不兼容可在迁移讨论中反馈，官方会在 Next.js 17 前继续补齐缺口。
- 🛡️ **延长 LTS 支持**：Next.js 16 LTS 将在 2027 年初 Next.js 17 发布后继续获得至少 18 个月的关键 bug 修复与安全更新，支持延续到 2028 年底；Next.js 16.5 还允许使用自定义版本的 webpack，使留在 16 LTS 的团队在支持窗口内采用更新 webpack 版本。

### [全新推出 Redux Waypoint 🧭 | Redux Waypoint](https://waypoint.reduxjs.org/blog/introducing-redux-waypoint)

Redux 团队宣布推出 Redux Waypoint，一个构建在 Redux 上的全栈 React 框架，统一处理路由、服务端数据加载与 SSR，并支持 React Server Components、流式渲染、Managed Components、服务端 actions/forms、Redux Toolkit 与 RTK Query 集成，首个版本为 0.9.0。其意义在于让链接点击和直接请求复用同一套数据加载与渲染代码，同时把服务端数据、Redux 状态和浏览器交互连接起来。

- 🚀 **正式发布**：Redux Waypoint 0.9.0 是首个版本，定位为基于 Redux 的全栈 React 框架，提供路由、数据获取和服务端渲染；官方称已接近 1.0，但希望进一步减少路由和 Managed Components 的 TypeScript 类型标注。
- 🧩 **路由与加载**：支持配置式与文件式路由；路由模块可导出 `loader`，在 URL 匹配时于服务端运行，并把结果作为 `data` prop 传给组件；示例 `blog/:slug` 按 slug 查找已发布文章，不存在时返回 HTTP 404。
- 🧠 **服务端组件**：组件使用 `.server.tsx` 扩展名即作为 React Server Component 完全在服务端运行；普通 `Button.tsx` 可照常使用 hooks 和事件处理器，无需添加 use client 指令；同一 `.tsx` 路由文件可同时包含直连数据库的 loader 和调用 `useState()` 的组件，Vite 插件会把 loader 及其服务端依赖排除出浏览器包。
- ⚡ **流式渲染**：路由可导出 `Pending` 与 `ErrorBoundary`；loader 可以不在服务端 await，而是返回包含 Promise 的对象，由 React Flight 流式传输结果，先显示 `Pending`，失败时仅替换对应区域；若希望等数据就绪后再发送页面，可把 loader 改为 async 并 await，组件代码和 TypeScript 推断类型不变。
- 📦 **托管组件**：Managed Component 可自带服务端 loader、Redux selector 或两者兼具，可在应用任意位置按 props 渲染；`Reviews` 示例通过 `bookId` 加载评论，并在首次渲染或打开对话框时只调用组件 loader；`select` 可基于 loader 结果、Redux state 和调用方 props 计算，切换 Redux 中的偏好即可更新列表而无需再次请求。
- 🔄 **服务端操作**：路由可导出 `actions` 在服务端修改数据，可从事件处理器调用，也可通过 `Form` 提交，表单在 JavaScript 加载前仍可工作；成功 action 默认刷新当前路由和可见 Managed Components 的数据，例如 Add to cart 可同时更新页头数量与侧栏小计。
- ⚙️ **Redux 集成**：Waypoint 自动创建 Redux store，每个服务端请求获得全新 store，状态转移到浏览器后在同一 store 中跨页面导航保留；可添加 Redux Toolkit slice，通过 `state.waypoint.pathname` 读取当前路径，并照常使用 `useSelector` 与 `useDispatch`；注册 API 后可在路由 loader 中于服务端启动 RTK Query，浏览器中相同参数的 `useQuery` 可立即使用缓存结果。
- 🔧 **编码代理**：框架强调统一模式以方便编码代理理解和复用：路由与 Managed Components 共用 `loader`、`Pending`、`ErrorBoundary` 约定，Managed Components 指南集中说明首次加载、加载状态和重试按钮，文档中的 TypeScript 示例在 CI 中做类型检查以跟随 API 变化。
- 📚 **入门教程**：Quick Start 可在约 5 到 10 分钟内构建双页 todo 应用；Storefront tutorial 覆盖商品目录展示到下单结账，并指出在完成下单前无需编写第一行 Redux 代码。

### [tsrs 7.1：Rust 中的 TypeScript | JavaScript 氧化编译器](https://oxc.rs/blog/2026-12-18-tsrs-7-1)

tsrs 7.1 是 TypeScript 编译器和语言服务器 Rust 移植版的首个稳定版本，已在 Cloudflare、OpenAI、Owner.com、Miro 等团队投入生产使用。该版本在类型检查速度与峰值内存上优于 TypeScript 7.1，并通过 Oxlint 复用类型信息实现类型感知 lint，同时扩展到编辑器、WebAssembly、Node.js API 和原生编译等场景。

- 🚀 **正式发布**：tsrs 7.1 是项目推出两个月后的首个稳定版，每周 npm 下载量已超过 1600 万；可在现有 tsconfig.json 旁运行 tsrs --noEmit，Cloudflare 将其作为默认 TypeScript 工具，OpenAI 和 Owner.com 用于基于 Oxlint 的类型感知 lint。
- ⚡ **性能与内存**：针对四个项目重跑基准：在 fast 模式下比 TypeScript 7.1 快 1.4–5.1 倍，默认设置快 1.3–3.0 倍；默认峰值内存降低 49–61%，启用 --fast 会提高内存但仍低于 TypeScript 7.1。
- 🧩 **Oxlint 集成**：Oxlint 1.92.0 及更高版本在安装 tsrs 后默认使用 tsrs-lint 进行类型感知 lint；在 oxlint --type-aware 中加入 --type-check，可复用已有类型信息报告 TypeScript 错误而避免重复检查；Vite+ 1.7 及更高版本的 vp check 在启用类型感知 lint 时已使用 tsrs。
- 🏢 **生产采用**：Miro 用其检查 700 万行代码的最大 monorepo；Owner.com 将 3.7 万个后端文件的检查时间从 80 秒降至 7 秒；OpenClaw 在 Linux 和 Apple Silicon Mac 上将其设为默认，完整检查从 tsgo 的 447 秒降至 64 秒；Linear 报告类型感知 lint 约快 3 倍且内存减半。
- 🛠️ **生态扩展**：同一检查器可驱动 VS Code 的 tsrs SDK 获取诊断、补全和跳转定义，@tsrs/wasm 在浏览器中以内存文件系统运行编译器，Node.js API 暴露编译器和语法树；ArkType 的 attest 可用 tsrs 测试类型，tsn 则用其 fork 先分析 TypeScript 子集再编译为原生可执行文件。
- 🔄 **后续计划**：团队将持续移植并针对真实项目测试 TypeScript 7.2 的上游变更，差异可在 GitHub 提交 issue，也可在 Oxc Discord 反馈 tsrs 在项目中的使用情况。

### [Rollup 5 发布公告 | Rollup](https://rollupjs.org/rollup-5-announcement/)

Rollup 发布 5，这是距 version 4 三年多后的重大版本，也是项目规模最大的发布之一，附带较长的 changelog 和迁移指南。核心变化包括让 import attributes 参与模块身份、改用自有二进制 AST 以支持原生代码和新插件 API，并加入对 sourcemap scopes 的支持；官方尽量保证未使用导入属性的构建无需修改配置或插件，同时明确运行不可信输入或配置并不安全。

- 🚀 **正式发布**：Rollup 5 在 version 4 三年多后发布，是一次重大版本更新，提供较长的变更日志和迁移指南；官方表示已尽量避免多数现有构建在升级后需要额外调整。
- 🧩 **导入属性**：import attributes 现在可成为模块身份的一部分，从而允许同一模块使用不同属性。不使用导入属性的构建保持原有配置和插件行为；使用时提供通常为文件名的 `rawId` 和带 `?attributes=%7B%22type%22%3A%22json%22%7D` 等后缀的唯一 `id`，仅当该片段位于 `id` 末尾且右侧为键排序、字符串值的规范 URI 编码 JSON 对象时才识别，以减少冲突。
- ⚙️ **自有 AST**：最大破坏性变化是 Rollup 不再接受插件返回的任意 AST。Rollup 将所有语法树序列化为自有二进制格式，可在 JavaScript 与原生代码间传递，为后续把更多逻辑移到原生代码铺路且不增加破坏性变更；新 AST 具备精确类型和类型收窄支持。作者同时说明该版本整体性能可能不会明显提升。
- 🧩 **插件解析 API**：新插件 API 可在不同线程把代码解析为二进制格式，而不在 JavaScript 中完整物化 AST；插件遍历时只惰性转换感兴趣的节点，适合只查找函数声明或 import 等场景。若确实需要完整 AST，仍使用 `this.parse`，它新增了部分 off-thread 解析选项。
- 🛠️ **内置 magic-string**：`this.parse` 和 `this.parseAndWalk` 新增 `codeEditor` 选项，提供预创建的 magic-string 实例并预加载正确源码位置，以减少中间 sourcemap；独立代码转换可使用 `this.createCodeEditor`，它利用 magic-string 的 word boundary approximation 达到类似效果。
- 📊 **Sourcemap 作用域**：支持 sourcemap scopes 提案，让调试器在作用域被合并、删除或新增时获得更准确的原始作用域信息。首个 `load` 或 `transform` sourcemap 需包含正确作用域信息，现由 `this.parse` 和 `this.parseAndWalk` 封装；若 `transform` 钩子链中没有先前 sourcemap，则自动加入作用域信息，除非插件显式退出。
- ⚠️ **安全边界**：维护者强调 Rollup 不是 Web 服务器，运行不可信输入、不可信配置或配置片段本身并不安全，可能导致崩溃或对系统执行操作；项目会修复最严重问题，并在指南中明确这一限制。

### [Webpack 5.114 | webpack](https://webpack.js.org/blog/2026-12-17-webpack-5-114/)

Webpack 5.114 于 2026-12-17 发布，核心变化包括默认启用 webpack 自研 JavaScript 压缩器、为 loader 和插件提供基于 worker 线程的并行执行能力、进一步缩小 CSS 体积，并支持 chunk 间使用原生 import 和 export 链接；同时带来 watch 构建的异步迭代读取、构建性能与 tree shaking 改进及大量修复。现有项目可通过 `npm install --save-dev webpack@5.114.0` 升级。

- ⚡ **默认 JS 压缩器**：生产构建默认使用 webpack 自研 JavaScript 压缩器替代 Terser，无需修改配置；20,000 个组件的 React 基准中，压缩耗时从 33.41 s 降至 6.93 s，完整构建从 48.64 s 降至 22.16 s，gzip 后 JS 从 534.4 KB 降至 522.7 KB。24 核下压缩耗时为 23.24 s 对 8.04 s，差距缩小。`optimization.minimizeOptions.javascript` 仍接受 `compress`、`mangle`、`format` 等 Terser 风格选项；压缩器也可通过 `webpack.javascript.jsMinify` 单独调用，并可通过 `MinimizerPlugin.terserMinify` 继续使用 Terser。
- 🧩 **Loader 线程化**：开启 `experiments.threads` 并在规则上设置 `threads: true` 后，webpack 可自行在线程上运行 loader 链，无需 `thread-loader`，loader 仍可访问 `this._module`、`this._compilation` 和 `this.emitFile()`。600 个模块、4 CPU 的 `ts-loader` 基准从 25.3 s 降至 14.0 s，比 `thread-loader` 快 15%，且无需 `happyPackMode`；无法线程化的模块会回退主线程，后续规则可设 `threads: false`。该功能仍为实验性，线程数、`resourceLimits` 和 `idleMemoryLimit` 可配置。
- 🔧 **插件线程池**：插件可通过 `compiler.worker()` 提交任务，由 webpack 维护进程级共享线程池，在 watch 重建间复用线程并在 `compiler.close()` 时关闭；未启用 `experiments.threads` 时任务直接在主线程执行，插件代码只需一条路径。从 `jest-worker` 迁移的插件可传 `numWorkers`，即使未启用 `experiments.threads` 也能使用线程。
- 🎨 **CSS 压缩增强**：CSS 压缩器默认将精确的 `grad` 和 `turn` 角度转换为 `deg`、移除 `@supports` 与 `@container` 后的空格，并删除被后续简写覆盖的 `margin` 或 `padding` 长写；新增 `renameKeyframes` 和 `rebaseZIndex` 可进一步缩短输出，但均默认关闭，因为跨样式表、内联样式或脚本引用会导致名称或层级失配。
- 🔗 **跨 Chunk 原生导入**：在 `output.module: true` 下，可用 `optimization.concatenateModules.crossChunkImports: true` 让共享 chunk 以单一提升作用域加 `export { … }` 暴露，并由使用方通过静态 `import` 绑定，替代逐模块的 registry 调用；仅在不会增大输出时链接，需要 registry 的 CommonJS 模块或位于多个 chunk 的模块保持原样。该选项为实验性。
- ⚠️ **保留 Classic Worker**：`output.module` 默认会把 classic 类型的 `new Worker()` 转为 module worker，可能破坏依赖 `importScripts()` 的代码；新 parser 选项 `classicWorker: "preserve"` 可将其打包为不含 `import`、`export` 或 `import.meta` 的经典脚本，也可用 `/* webpackClassicWorker: "preserve" */` 注释对单个 worker 生效，默认仍为 `"module"`。
- 🔄 **Watch 构建异步迭代**：`compiler.watch()` 不再必须提供回调，返回的 `Watching` 可用 `for await` 读取统计结果；以 `break`、`return` 或抛错退出循环会关闭 watcher，若构建在循环体执行期间结束则只保留最新结果。
- 💻 **开发与运行时改进**：Web Workers 内支持热更新：`WorkerAndWorkletPlugin` 新增 `additionalEntries` 钩子，供开发服务器向 worker 注入客户端；运行时辅助代码在目标支持时使用更短的对象、DOM 和 Base64 API；JavaScript 与 HTML 解析更快，持久缓存读写和 watch 模式资源释放也得到优化。
- 🧠 **Tree Shaking 与错误定位**：无副作用且同时导出 `default` 的 `export *` 透传现在可被跳过，未使用的派生类也会被移除；错误可借助 loader 提供的 source map 指向原始源文件。
- 🧪 **异步解析与资源限制**：parser 的 `parse` 与 generator 的 `generate` 现在可以返回 Promise；`experiments.buildHttp.maxSize` 可限制通过 HTTP 获取的资源在解压后的大小，默认值为 256 MiB。
- 🐛 **修复与稳定性**：热更新在 hash 复用、chunk 删除、模块移动或导入顺序变化时更可靠，编辑 HTML 入口页会重新加载页面；非 UTF-8 编码的 HTML（如 Shift_JIS）会按原编码读取、压缩和写入；CSS 保持 `@layer` 位于后续 `@import` 之前，条件 `@import` 循环的解析不再依赖首次到达路径；Module Federation 远程模块加载失败后，下一次 `import()` 会重试；长导入链不再触发 `Maximum call stack size exceeded`。
- 📦 **升级方式**：现有项目运行 `npm install --save-dev webpack@5.114.0` 即可升级，完整改进与修复见 webpack 5.114.0 changelog。

### [发布 v5.0.0-alpha.0 · nuxt/nuxt · GitHub](https://github.com/nuxt/nuxt/releases/tag/v5.0.0-alpha.0)

Nuxt 于 12 月 15 日发布 Nuxt 5 首个 alpha 版本 v5.0.0-alpha.0，面向早期采用者在真实项目中测试。该版本将 Nitro 改为项目可选安装的 server builder，默认采用 Vite Environment API 统一客户端与服务端构建，并把此前可在 Nuxt 4 上通过 `future.compatibilityVersion: 5` 或 Nitro v3 提前验证的变更设为默认，同时移除一批已弃用 API，模块作者需要重点适配。

- 🚀 **首个 Alpha**：v5.0.0-alpha.0 是 Nuxt 5 的首个 alpha，供早期测试使用；alpha 阶段仍计划有破坏性变更并可能出现缺陷，beta 阶段原则上不再计划破坏性变更但仍可能发生，release candidate 阶段仅预期修复缺陷，遇到问题应反馈给 Nuxt 或所用模块。
- 🧩 **Nitro 可选**：`nitro` 和 `nitropack` 变为可选 peer，由 `package.json` 中安装的包选择服务端引擎：Nitro v3 使用 `nitro` 和随 Nuxt 提供的 `@nuxt/nitro-server`，Nitro v2 使用 `nitropack` 和需自行安装的 `@nuxt/nitropack-server`，两者都未安装时 Nuxt 会提议安装 `nitro` v3；因为 Nitro v3 尚未稳定，项目可提前选择 v3，也可继续使用 v2。
- 📈 **Nitro v3 性能**：4.7 中约 170 页的基准应用在首页使用 Nitro v3 时每秒请求数比 Nitro v2 高 33%，因此值得尝试；从 Nitro v2 迁移到 v3 时，可先启用 `nitroLegacy: true` 兼容层，保留 `h3`、`nitropack`、`#imports` 解析以及 Nitro v2 自动导入、`useRuntimeConfig(event)`、`event.node` 和 hooks，待应用运行后再关闭兼容层定位依赖。
- 🔄 **nuxt/server**：推荐服务端代码使用基于 Web 标准的 `nuxt/server`，由 Nuxt 处理差异，使同一代码可运行于 Nitro v2、Nitro v3、实验性的 `@nuxt/vite-server` 对应 Vite Environment API 或后续 server builder；它包含 sessions、CORS、基于 Standard Schema 的请求体和查询校验、cookies、route rules、runtime/app config、`serverFetch` 和 `useServerHooks`，Nuxt 5 默认关闭服务端自动导入并通过 `NUXT_B9007` 提示需补的导入。
- ⚡ **单一 Vite 构建**：使用 Vite builder 时，Nuxt 采用 Vite Environment API，Nitro v3 通过 `nitro/vite` 作为 Vite 环境参与构建，客户端和服务端由一次 Vite 构建完成，服务端代码经过与应用代码相同的 Vite 插件和解析流程；`vite-node` 已移除，因此 SSR 期间导入的依赖在开发与构建中的解析方式一致，模块作者需注意 Vite 插件现在按环境注册和配置。
- ⚙️ **配置加载时解析**：Nuxt 现在在 `nuxt.config` 加载时解析 options 且不再依赖 `untyped`；Vite、webpack、Rsbuild、Nitro 等 builder 专属默认值由对应 builder 添加，不再放入 `nuxt.options`，解析后的 `nuxt.options` 类型也更窄；值类型错误的 option 会被默认值替换并给出警告，读取 builder options 的模块可能需要调整。
- 🧠 **默认类型化**：`$fetch` 和 `useFetch` 根据生成的服务端路由类型推断，typed pages 默认开启，因此 `navigateTo`、`<NuxtLink>` 和 `useRoute` 能识别路由；添加服务端路由的模块可扩展这些类型并获得自动补全。
- 🧭 **静态路由与提前 404**：页面路由在应用构建时固定，服务端只构建一次路由匹配器而非每个请求构建，4.7 中这项改动使 SSR 吞吐量提升一倍以上；生产环境中无法匹配任何页面的路径会在 Vue 应用、插件和中间件加载前返回 404，运行时通过 `router.addRoute()` 添加路由的项目需优先检查。
- ✅ **Standard Schema**：继 4.7 的 runtime config 校验后，`defineNuxtModule` 的模块 options 和 app config 现在也可使用 Zod、Valibot、ArkType 等 Standard Schema；`nuxt.schema` 文件被移除，改为在 `nuxt.config` 中声明 app config schema，`untyped` schema 已弃用。
- 📦 **更小安装体积**：`vue` 和 `vue-router` 变为 peer 依赖，其中 `vue-router` 仅在使用 pages 时需要；`jiti`、`giget`、`@vitejs/plugin-vue-jsx`、`autoprefixer`、`cssnano` 变为可选 peer，只在用到时安装，`undici` 被 Node 内置代理支持替代，Nuxt 运行时改为发布 `.mjs` 和 `.d.mts`。
- 🔧 **清理弃用 API**：移除了 `useServerHead`、`useServerHeadSafe`、`useServerSeoMeta`，已弃用的 `app.rootId` 和 `app.teleportId`（改用 `app.rootAttrs` 和 `app.teleportAttrs`），插件的 `ssr` 选项（改用 `mode: 'server'`），`experimental.externalVue`、`experimental.serverAppConfig`、`experimental.normalizeComponentNames`、`generate` 选项、`experimentalNoScripts` route rule、`#app` 对 `useId` 的再导出，以及 `getRouteRules()` 字符串重载和 `setResponseStatus()` message 重载。
- 📚 **尝试与迁移**：可执行 `pnpm install nuxt@alpha nitro` 尝试 Nitro v3；若要保留 Nitro v2，则安装 `nitropack` 和 `@nuxt/nitropack-server`。升级时先阅读 upgrade guide，若已设置 `future.compatibilityVersion: 5` 可移除该配置；Nitro v3 下旧服务端代码可先用 `nitroLegacy: true` 启动，再逐步迁移到 `nuxt/server`，并运行测试和构建检查，诊断码通常会链接到说明与修复方法。
- ⚠️ **待定破坏性变更**：后续 alpha 仍在考虑多项变更：调整 `useCookie` 默认序列化器和 `CookieOptions` 类型并引入 `$cookie` 与 `createUseCookie`，更严格地阻止应用代码导入 `server/` 或服务端代码通过 `~/` 等应用别名导入，runtime config 中保留显式 `null` 而非转为空字符串，让 `navigateTo` 的路由路径编码与 vue-router 对齐，以及对 vue-router v6 的支持。
- 🗓️ **后续计划与支持**：接下来几周将测试并升级 `nuxt/modules` 注册表中的模块、向上游提交 PR、移除不再需要的实验性选项并决定上述待定变更；进入 release candidate 后会再次邀请广泛测试。Nuxt 4 将在 Nuxt 5.0.0 稳定版发布后继续支持一年，其中前六个月继续向 4.x 回移植功能，剩余工作可在 GitHub 的 v5 release PR 中跟踪。

### [pnpm 12.30.0 | pnpm](https://pnpm.io/blog/releases/12.30.0)

pnpm 12.30.0 发布，核心是把 npm 包、Node.js 等运行时以及 crate:、aqua:、gh-release: 工具统一为仅向 node_modules/.bin 暴露命令的工具安装模型，并让 configDependencies 能通过静态配置分发安全补丁。该版本还细化了构建与技能权限审批、可选依赖解析失败、供应链与 semver 校验，补强补丁与 PowerShell 安全，并优化大型工作区和锁文件的性能，从而更好地隔离工具依赖与项目代码、提升 CI 可复现性和安全性。

- 🚀 **工具安装模型**：npm 包可通过 dependenciesMeta.<name>.tool=true 或 `pnpm add --save-tool` 安装为工具，pnpm 只把命令链接到 node_modules/.bin，项目代码不能导入，也不会提升工具的依赖；未设置 frozenStore 或 symlink:false 时，工具及依赖进入全局虚拟存储供同工具项目共享。node@runtime:24 及 crate:、aqua:、gh-release: 工具同样处理，不再生成 node_modules/node 或 node_modules/<name>；add --save-tool 添加的 crate 不需要 cargo.enabled，hoisted 链接器仍按普通依赖安装。
- 🛡️ **配置补丁分发**：configDependencies 可通过 pnpm-workspace.yaml 的 include 加载 patchedDependencies（补丁路径限定在包内）和 allowUnusedPatches，从而以静态配置分发安全补丁。新增 patchedDependencies.unused（error、warn 或 ignore）及单条补丁覆盖、fixes 中的 GHSA 公告编号；pnpm audit 在 lockfile 记录补丁时抑制匹配公告。补丁应用还拒绝绝对路径或以 .. 开头的 ---/+++ 路径，超大 hunk 行号不再导致崩溃。
- 🔑 **权限审批细化**：pnpm permissions approve 和 list 新增 --capability=build|skills 与 --status=granted|denied|pending；带 --capability 时，即使没有待处理请求也可不提示直接批准或拒绝，适合 CI。pnpm approve-builds 成为 permissions approve --capability=build 的别名，ignored-builds 对应 list 的 denied,pending 视图；对无法识别 file:、link: 或 tarball 待审批项的裸包名，approve 会拒绝，但仍可用裸名拒绝 Git 依赖。
- 🧩 **构建时隔离 Node**：批准含 binding.gyp 的包构建时，若工作区项目使用不同 Node.js 版本，pnpm 会在 packageExtensions 中为该包添加可选 node peer，使各项目用自身 Node 构建独立副本；`pnpm add node@runtime:<version>` 会为所有此类已批准构建补上条目，若构建不依赖 Node 版本则需手动移除。
- ⚠️ **可选依赖失败语义**：pnpm install 现在在无法解析项目或本地目录依赖声明的可选依赖时直接失败，而不再只以 info 忽略；来自 registry 的包的可选依赖仍可省略。frozen-lockfile 下 package.json 声明但 lockfile 无条目的可选依赖会以 ERR_PNPM_OUTDATED_LOCKFILE 失败，使用 supportedArchitectures.resolve 的 lockfile 仍可省略部分可选依赖。
- 🛡️ **安全加固**：非工作区安装时，查找 Python 解释器不再检查项目自身 PATH 目录（如 node_modules/.bin）或相对 PATH 条目；PowerShell 命令 shim 会把 bin 路径、解释器路径和 NODE_PATH 中的 $、反引号和双引号保留为字面文本；运行时校验和列表错误不再暴露工具镜像 URL 的凭据或查询字符串。
- 🌐 **GitHub 下载回退**：从 GitHub Releases 下载在重试后仍遇服务器错误、408 或 429 时，pnpm install 会改用 GitHub API 下载，并按 pnpm-lock.yaml 中的校验和校验文件；覆盖 gh-release:、aqua: 工具以及 Bun、Deno 等 GitHub 发布的运行时。
- 📚 **semver 对齐**：范围、覆盖和锁文件校验改用与 npm semver 一致的规则：拒绝 * || latest 等无效范围，x、X、>=0.0.0 等价于 *，接受 ==*、1.2+build 和带构建元数据的连字符范围，版本数字上限提高到 9007199254740991；区分可匹配 0.0.0 预发布的范围。补丁键 foo@v1.2.3 可匹配 foo@1.2.3，重复版本报 ERR_PNPM_PATCH_DUPLICATE_VERSION。
- ⚡ **性能优化**：缓存命中时的元数据解析、锁文件校验、分支锁文件合并、v13 下深 peer 链或循环依赖读写、postinstall 构建缓存及 store 索引写入均得到优化；大型锁文件校验缓存哈希的 CPU 时间约减少三分之一，构建产物并行哈希写入，索引写队列受限以降低峰值内存。readPackage hook 在序列化时校验 manifest，Python wheel 复用 store 摘要，YAML 多处编辑改为批量写入。
- 🔄 **脚本与信号处理**：pnpm -r run 与 pnpm -r exec 的并发脚本改为获得空管道作为标准输入，避免读取终端导致挂起；运行超过 TMOUT 的脚本不再在 TMOUT 秒后被 SIGKILL；非终端收到 SIGTERM 等信号时，pnpm 会等待所运行脚本及其进程组完成关闭，作为 PID 1 时重新受容器宽限期约束。
- 📦 **版本与发布校验**：pnpm version、from-git 和 dist-tag add 对 1.2.0beta、01.2.0 等非严格 semver 写法报错；publish --new-version 在写入任何 manifest 前检查所有 publishConfig.directory，非法目录报 ERR_PNPM_INVALID_PUBLISH_DIRECTORY；预发布编号溢出和空、纯数字或含非法字符的 lane 名称也会被拒绝。
- 📈 **审计修复增强**：pnpm audit --fix=override 会更新仍锁定漏洞版本的旧 override，避免其压过新条目；audit 修复支持 1.0.0 - 2.0.0 这类连字符漏洞范围，多个范围时选择高于全部范围的补丁版本；audit --fix=update 仅在选中公告时更新依赖，否则不再改写 package.json。
- 📊 **SBOM 与许可证**：pnpm sbom --split 在每项目独立 lockfile 的工作区从各项目自身安装读取依赖；SBOM 识别旧式 licenses 数组和 license 对象，空字符串不再产生空许可名。SPDX 格式把 UNLICENSED 等非 SPDX 值写成 LicenseRef- 并在 hasExtractedLicensingInfos 保留原文，同时规范化大小写不同的 SPDX 标识符。
- 🧠 **Agent skills 控制**：skills.dirs 可在全局 config.yaml、PNPM_CONFIG_SKILLS_DIRS 或 --config.skills.dirs 配置，[] 可在本机关闭 agent skills；pnpm approve 将选中的技能目录保存到全局 config.yaml，项目 pnpm-workspace.yaml 仅允许 skills.dirs: [] 以关闭项目级技能，非空列表会被忽略并警告；skills.gitignore:false 可避免把技能链接写入 .gitignore。
- ⚙️ **配置与命令兼容**：package.yaml 按 YAML 1.2 读取，仅 true 和 false 为布尔值，n、yes、off 等依赖名不再被误转；private 的任意真值也视为私有。pnpm_config_<key> 与 PNPM_CONFIG_<KEY> 并存时采用环境顺序靠后的变量，空值不再隐藏另一拼写的值。pnpm outdated -r 仅列出声明方式或版本不同、或部分已是最新的项目，且不再按依赖类型拆分同一包的行。
- 🧪 **安装器与 WASM**：下载 pnpm 可执行包时移除会令 Azure Artifacts 返回 400 的 sec-fetch-* 请求头；npm 签名验证接受任一受信任且未过期密钥的签名，以支持密钥轮换；截断或非 JSON 的 registry 响应会重试；HTTPS_PROXY、HTTP_PROXY、PROXY 和 NO_PROXY 优先于小写拼写。@pnpm/wasm 退出时只关闭命令打开的标准描述符，不再误关被继承的标准流，主机资源关闭失败改为报告 close error。

### [发布 v8.4.5 · vitejs/vite · GitHub](https://github.com/vitejs/vite/releases/tag/v8.4.5)

Vite 发布 v8.4.5，新增 lightningcss 的 CSS 构建目标支持，并集中修复构建、开发服务器、样式表 HMR、模块解析和 Windows 扫描等问题，同时优化构建期查找开销并更新相关依赖。该版本提升了开发与构建的稳定性和兼容性，适合升级以获取修复与性能改进。

- 🚀 **正式发布**：Vite v8.4.5 已发布，包含新的 CSS 构建目标支持、多项缺陷修复、性能优化及依赖更新，面向所有 Vite 用户。
- 🎨 **CSS 与构建修复**：为 lightningcss 增加 `es2026` 构建目标支持（#24533）；样式表 HMR 中保留 bare query 标志（#24496）；构建在 watch 出错时关闭 result（#24226）；查找 license 文件时跳过目录（#24530）。
- 🛠️ **开发与解析修复**：开发环境下为原生 dynamic import vars 插件启用 sourcemap，并让 `this.load()` 向 transform hooks 转发 `moduleType`；`glob` 在 `buildStart` 时仅清理当前环境的 matchers；`resolvePackageEntry` 处理 browser field 的 false 排除；`isFileReadable` 忽略目录；Windows 上避免入口文件被重复扫描。
- ⚡ **性能改进**：`injectSsrFlag` 避免克隆 hook 选项（#24512），`vite:build-html` 避免入口 chunk 的二次复杂度查找（#24478），降低构建期开销。
- 🔄 **依赖与内部维护**：更新所有非主版本依赖及 rolldown 相关依赖（#24529、#24490、#24528）；内部使用 `inlineChunks` 替代已废弃的 `experimentalInlineCommonChunks`，并移除未使用的 resolver 函数和参数。

### [Expo SDK 59 测试版现已推出](https://expo.dev/changelog/sdk-59-beta)

总结失败：模型未返回符合格式的摘要。

### [MDN 新前端的幕后](https://developer.mozilla.org/en-US/blog/mdn-front-end-deep-dive/)

MDN 发布新前端，在简化并统一站点视觉的同时，重写了支撑前端的代码架构。新方案用 Lit Web Components 承载交互岛，用基于 Lit 模板的自定义 Server Components 组装静态 HTML，不再以 React SPA 包裹静态内容，并配合 Rspack、按需 CSS/JS 加载、Declarative Shadow DOM 渐进增强和 Baseline 策略，解决旧前端的技术债、冗余 JavaScript 与开发体验问题。

- 🚀 **前端重构**：MDN 去年上线新前端，最明显的变化是样式被简化和统一；更大的变化在于重写了驱动前端的代码，而不只是读者可见的界面调整。
- 🐛 **旧架构债务**：旧前端 `yari` 是 React 应用，从 Create React App 起步后被迫 eject，留下复杂 Webpack 配置和 hack 构建脚本；CSS 混用 Sass 与 CSS 变量且作用域混乱，还会下发阻塞渲染的大块样式。
- 🧩 **架构转向**：旧 React 应用无法理解构建工具生成的静态 HTML，只能用 `dangerouslySetInnerHTML` 插入内容，并用原生 DOM API 为静态内容添加交互；新架构把交互视为可独立加载的 Web Components 岛，静态部分由模板直接组装。
- 🧪 **Lit 组件**：2024 年起团队试验 Lit 和 Web Components，首个生产实现是 MDN Curriculum 中的 `MDNScrimInline`：点击后才加载 Scrimba 的 `iframe`，用 `<dialog>` 支持全屏，并通过 `static properties`、`willUpdate` 和事件绑定管理状态与交互。
- 🔄 **交互示例**：交互示例此前分散在四个 git 仓库中，作者难以联调；新实现提供 `<interactive-example>` 自定义元素和 `{{InteractiveExample(...)}}` 宏，并把 Playground 拆成 `<play-editor>`、`<play-console>`、`<play-runner>`、`<play-controller>`，借助 Lit 的 React 集成逐步迁移。
- 💡 **放弃 RSC**：React Server Components 能缓解 SPA 重渲染静态内容的问题，但有效使用它需要迁移到团队未采用的框架，仍需大量重写；MDN 页面绝大多数是 HTML 和 CSS，更适合少量独立交互组件而非复杂应用框架。
- 🧩 **服务端组件**：团队用 Lit 的 `html` 模板字面量实现自定义 `ServerComponent`，在 Node.js 中把导航栏等组件渲染为 HTML，再输出为 Declarative Shadow DOM；服务端组件只运行一次，因此不需要生命周期方法。
- 📦 **按名加载**：所有组件位于 `./components/` 的扁平命名结构中，约定 `element.js`、`server.js`、`server.css`、`global.css` 等文件；客户端扫描 DOM 中的 `mdn-*` 标签并动态 `import` 对应 `element.js`，只加载页面实际出现的 Web Component。
- ⚡ **渐进增强**：`<mdn-dropdown>` 利用 slot、`loaded` 反射属性和 `:host(:not([loaded], :focus-within))` 样式，在 JavaScript 未加载时提供可用的原生 CSS 下拉交互，加载后再增强为完整组件，使顶部导航等关键菜单在首屏即可使用。
- 🎨 **CSS 按需**：`ServerComponent.render` 通过 `asyncLocalStorage` 记录实际渲染出内容的 `componentsUsed`，`OuterLayout` 再结合 Rspack 的 `compilationStats` 只插入所需 `server.css` 的 `<link>`；`global.css` 则统一打包并全局加载，用于变量、重置样式和无 DSD 时的布局兜底。
- 📈 **性能取舍**：新前端会产生许多小型 CSS 和 JavaScript 文件，依赖 HTTP/2、HTTP/3 的并行与连接复用、组件异步加载和缓存获益；初步结果显示合并打包在冷缓存下最多只是持平或更慢，构建配置也保留后续按基准测试调整合并粒度的空间。
- ✅ **Baseline 策略**：团队按 Baseline 状态决定技术采用方式：Widely Available 直接使用，Newly Available 先评估 polyfill 或渐进增强，Limited Availability 或缺少 API 时重新评估需求；Custom Elements 和 Shadow DOM 已广泛可用，DSD 作为渐进增强，并用 PostCSS mixin 扩展 `light-dark` 处理图片。
- ⚡ **开发体验**：旧环境启动约需两分钟，命令复杂、重启不可靠且默认不渲染 SSR；新环境只需 `npm run start`，约 2 秒启动，使用 Rust 编写且兼容 Webpack API 的 Rspack，650 行配置承担打包、polyfill、mixin 和优化，开发时几乎无需重启。

### [axios在npm上遭入侵 - 恶意版本投放远程访问木马 - StepSecurity](https://www.stepsecurity.io/blog/axios-compromised-on-npm-malicious-versions-drop-remote-access-trojan)

2026年3月30日至31日，npm 上 axios 的两个恶意版本 1.14.1 和 0.30.4 通过被劫持的维护者账号 jasonsaayman 发布，并注入未在源码中使用的依赖 plain-crypto-js@^4.2.1；该包借 postinstall 执行跨平台 RAT dropper，连接 C2 并投放 macOS、Windows、Linux 二阶段载荷，随后自删与替换 package.json 规避取证。axios 周下载量超过1亿，恶意版本上线约2小时15分至2小时53分后被 npm 撤销，事件暴露了长期 npm 令牌、CI 出网控制与发布链路校验等风险。

- 🚀 **恶意版本发布**：攻击者劫持 axios 主维护者 jasonsaayman 的 npm 账号并将邮箱改为攻击者控制的 ProtonMail 地址，在39分钟内先后发布 axios@1.14.1 和 axios@0.30.4，覆盖1.x与0.x分支；两版本绕过 GitHub Actions 的 OIDC Trusted Publisher，无 trustedPublisher、无 gitHead，也无对应 GitHub commit 或 tag，符合使用长期经典 npm 令牌手动发布的特征。
- 🧩 **依赖注入机制**：恶意 axios 版本仅在 package.json 中加入 plain-crypto-js@^4.2.1 作为运行时依赖；从 1.14.0 到 1.14.1 的86个文件对比中仅 package.json 变化，除版本号和新增依赖外还移除了 prepare 脚本 husky。plain-crypto-js 在所有 axios 源码中从未被 import 或 require，唯一作用是触发其 postinstall 钩子。
- 🧪 **投毒包伪装**：plain-crypto-js 冒充 crypto-js，描述、仓库地址和56个加密源码文件与合法的 crypto-js@4.2.0 逐位一致；攻击者先发布干净诱饵 plain-crypto-js@4.2.0，18小时后再发布恶意 4.2.1，新增 postinstall 为 node setup.js 的脚本、混淆 dropper setup.js 以及用于反取证的 package.md。
- ⚙️ **Dropper 执行链**：setup.js 使用 stq[] 字符串表及 XOR、反转、下划线替换和 Base64 两层混淆，运行时解码 child_process、os、fs、平台标识与 C2 地址；入口为 _entry(6202033)，连接 http://sfrclak.com:8000/6202033，按 darwin、win32 和其他 Unix 分支投放载荷，顶层 try/catch 吞掉异常，即使 C2 不可达 npm install 仍以0退出。
- 🌐 **跨平台载荷**：macOS 写入并执行 AppleScript，下载第二阶段到 /Library/Caches/com.apple.act.mond 后 chmod 770 并运行；Windows 将 PowerShell 复制为 PROGRAMDATA 目录下的 wt.exe，通过 VBScript 以隐藏窗口和 ExecutionPolicy Bypass 下载执行 PowerShell；Linux 及其他 Unix 使用 curl 下载 /tmp/ld.py 并以 nohup python3 后台运行。三个平台分别向 C2 POST packages.npm.org/product0、product1、product2 以伪装 npm 流量。
- 🔄 **反取证清理**：载荷启动后 setup.js 删除自身、删除含 postinstall 的恶意 package.json，再把预置的 package.md 重命名为 package.json；替换后的清单报告版本 4.2.0 且无 scripts，导致 npm list 与 npm audit 看似正常。可靠指标是 node_modules/plain-crypto-js 目录是否仍存在，因为该包不属于任何合法 axios 版本。
- 🗓️ **攻击时间线**：2026-03-30 05:57 发布诱饵 plain-crypto-js@4.2.0；23:59 发布恶意 4.2.1；2026-03-31 00:21 发布 axios@1.14.1；01:00 发布 axios@0.30.4；约03:15 npm 撤销两个 axios 版本并将 latest 回退到 1.14.0；03:25 对 plain-crypto-js 启动安全保留；04:26 发布安全占位包。
- 🔍 **运行时检测证据**：StepSecurity AI Package Analyst 与 Harden-Runner 在多个开源项目中发现向 sfrclak.com:8000 的异常外连，Backstage 确认相关 workflow 已沙箱化且未受影响；审计模式下安装 1.14.1 后，npm install 开始约2秒即出现 curl 外连，36秒后 nohup 的 Python 载荷再次回连且 ppid 为1，package.json 在36秒间隔内被写入恶意内容后再被干净存根覆盖。
- ⚠️ **影响判定与检查**：在恶意版本上线窗口约 2026-03-31 00:21 至 03:15 UTC 内执行过一次 npm install 即可能触发 dropper；应检查仓库的 package.json、package-lock.json 是否引用 1.14.1、0.30.4 或 plain-crypto-js，并在 CI 日志与出网监控中搜索 sfrclak.com、142.11.206.73 和8000端口。自托管持久化 runner 应按失陷主机处理，托管临时 runner 虽会销毁，但运行期间注入的密钥必须立即轮换。
- 🛡️ **IOC 与失陷指标**：恶意包 shasum 为 axios@1.14.1 2553649f2322049666871cea80a5d0d6adc700ca、axios@0.30.4 d6f3f62fd3b9f5432f5782b62d8cfd5247d5ee71、plain-crypto-js@4.2.1 07d889e2dadce6f3910dcbc253317d28ca61c766；C2 域名为 sfrclak.com，IP 为 142.11.206.73，文件指标包括 /Library/Caches/com.apple.act.mond、PROGRAMDATA 目录下的 wt.exe 和 /tmp/ld.py。
- 🛠️ **修复与凭据轮换**：确认受影响后应回退到 axios@1.14.0 或 axios@0.30.3，并在 package.json 中用 overrides 或 resolutions 固定安全版本，删除 node_modules/plain-crypto-js 后以 npm install --ignore-scripts 重装；CI 建议使用 npm ci --ignore-scripts。发现 RAT 产物的开发机应断网隔离、清点并轮换 npm 令牌、SSH 私钥、云凭据、Git、Docker、Kubernetes 及本地 .env 密钥，随后格式化并从可信状态重建，同时封锁 C2 域名与 IP。
- 🎯 **版本年龄纵深防御**：攻击者提前18小时发布 plain-crypto-js@4.2.0 以建立历史，因此对刚发布版本的冷却策略可形成缓冲：Dependabot 可设 cooldown.default=3，npm v11.10.0+ 支持 min-release-age=7d，pnpm v10.16+ 支持 minimum-release-age=7d 及排除列表，Yarn v4.10+ 使用 npmMinimalAgeGate，Bun v1.3+ 在 bunfig.toml 设置 minimumReleaseAge。这些策略不能单独根治风险，但能减少自动拉取新恶意版本的窗口。

### [事后复盘：axios npm 供应链遭攻击 · Issue #10636 · axios/axios · GitHub](https://github.com/axios/axios/issues/10636)

2026年3月31日，axios 的两个恶意版本 `1.14.1` 和 `0.30.4` 通过项目负责人的被入侵 npm 账号发布，并向依赖中注入安装远程访问木马的 `plain-crypto-js@4.2.1`，影响 macOS、Windows 和 Linux。恶意版本在 npm 上存活约 3 小时后被移除，官方强调这不是底层代码变更，而是维护者账号失陷；事件已进入修复阶段，项目正在推进设备与凭证重置、OIDC 发布、不可变发布和安全流程改进。

- 🛡️ **受影响版本**：恶意版本为 `axios@1.14.1` 和 `axios@0.30.4`，于 2026 年 3 月 31 日发布并在约 3 小时后被移除。仅在 00:21 至 03:15 UTC 之间执行全新安装且锁文件命中恶意版本或依赖的机器需要按已失陷处理；已固定到干净版本且未在该时段重新安装的用户不受影响。
- 🐛 **恶意依赖**：两个版本注入了 `plain-crypto-js@4.2.1`，该依赖会在 macOS、Windows 和 Linux 上安装远程访问木马，并回连 `sfrclak[.]com` 或 `142.11.206.73` 的 8000 端口。`plain-crypto-js@4.2.0` 已于 3 月 30 日 05:57 UTC 先行发布。
- 🔍 **排查处置**：检查 `package-lock.json`、`yarn.lock` 等锁文件是否包含 `axios@1.14.1`、`axios@0.30.4` 或 `plain-crypto-js`；命中后应降级到 `axios@1.14.0` 或 `0.30.3`，删除 `node_modules/plain-crypto-js/`，轮换该机器上的所有密钥和凭证，并检查网络日志以及 CI 构建期间注入的密钥。
- 🗓️ **攻击时间线**：攻击者约在 3 月 31 日前两周发起社会工程攻击；3 月 30 日发布 `plain-crypto-js@4.2.0`；3 月 31 日 00:21 发布 `axios@1.14.1`，约 01:00 发布 `0.30.4` 并出现外部检测，01:38 协作者 `DigitalBrainJS` 提交 PR #10591 请求弃用恶意版本并联系 npm，03:15 移除恶意 axios，03:29 移除 `plain-crypto-js`。
- 🧩 **入侵原因**：攻击者通过针对项目负责人的定向社会工程活动和 RAT 恶意软件控制其 PC，取得 npm 账号凭证后发布恶意版本；该手法与针对开源维护者的类似活动一致，具体初始入侵细节尚未确认。
- 🔄 **整改措施**：项目已彻底清除所有负责人设备并重置个人及各类平台凭证，同时计划或正在采用不可变发布设置、OIDC 发布流程、改进整体安全态势，并按最佳实践更新全部 GitHub Actions；该清单仍会继续扩展。
- ⚠️ **经验教训**：事件暴露了个人账号直接发布、缺少未授权发布自动检测以及完全依赖社区发现等风险；高影响开源维护者是社会工程重点目标，需要持续监控、强化账号保护，并与 OpenJS Security Working Group 等合作改进安全实践。
- 💬 **社区建议**：评论区建议默认禁用 post-install 脚本或设置 `ignore-scripts=true`，采用短期令牌和密钥管理，减少依赖面，并警惕 `npnjs[.]org` 等仿冒域名及邮件链接；也有观点认为应推行无责事后复盘，把事故视为系统性风险。

### [JavaScript 电子表格 AI 智能体 | 可选电子表格组件插件 | SpreadJS](https://developer.mescius.com/spreadjs/javascript-spreadsheet-ai-agent?utm_source=CooperPress&utm_medium=JavaScript-Weekly&utm_campaign=SPJS-JSWeekly-Classified-12-26)

MESCIUS 介绍 SpreadJS 的可选 AI Agent 插件 V20.0.0，帮助开发者在 JavaScript 电子表格应用中集成自然语言代理，让用户构建、修复、检查和分析工作表，同时由应用控制工作簿访问、权限与存储。该插件为可选付费组件，不提供自有 AI 服务，而是连接用户配置的第三方 AI 服务；SpreadJS 核心功能不依赖 AI。

- 🚀 **AI 代理插件**：SpreadJS AI Agent Add-On V20.0.0 可嵌入开发者创建的电子表格 UI，提供自然语言辅助；页面提供免费试用和演示。
- 🧩 **四类能力**：插件支持 Build、Fix、Check、Analyze：从单个公式到完整财务报告，清理格式和重复记录，检查公式、缺失值与总计，并识别趋势、异常值和潜在离群点。
- ⚙️ **协作架构**：SpreadJS 提供电子表格体验，插件将工作簿操作连接到可扩展的 AI agent 框架；应用仍控制工作簿访问、权限和存储。
- 🎨 **可定制集成**：教程覆盖最小全栈代理、带自定义提示词和选择上下文的聊天 UI、带发现、审批、撤销、快照和重绑定的工具集成，以及结合截图、MCP、Skills 和会话管理的 Designer 代理。
- 🛡️ **数据边界**：MESCIUS 不提供 AI 服务，也不查看、保存或存储插件处理的数据；信息直接发送到用户配置的第三方 AI 服务，不会传输到 MESCIUS 服务器。
- 🔗 **模型兼容**：可使用任何兼容 OpenAI schema 的 AI 服务提供商，只需将 SpreadJS AI Assistant 指向自定义端点并指定模型。
- 🔧 **开发辅助**：MESCIUS 提供 SpreadJS MCP Server，可连接开发者的 AI 编码 Agent，以改善 AI 生成代码并减少调试。
- 🏢 **授权方式**：提供按开发者和按主机名的授权，适用于商业与非商业部署；可联系销售申请 SpreadJS 及其可选插件 30 天试用 Distribution Key。

### [Remix 3 Beta 预览 | Remix](https://remix.run/blog/remix-3-beta-preview)

Remix 团队发布 Remix 3 beta 预览版，这是一个尚未达到生产可用状态的预发布版本，面向实验、演示、原型和反馈。与以往专注路由和渲染的“center stack”路线不同，Remix 3 转向全栈设计，将路由、请求处理、响应、中间件、会话、认证、表单、上传、资源、数据与数据库管理、UI 组件、主题、网络和测试统一纳入一个 remix 体系，同时由可独立使用的小型可组合包构成，目标是让开发者安装后即可开始构建，并贴近 Web 本身。

- 🚀 **Beta 预览发布**：Remix 3 beta 预览版允许开发者抢先体验并提出反馈，但仍是预发布版本，尚未准备好用于生产环境，团队表示后续会每周发布新功能和版本。
- 🏢 **从 center stack 到 full stack**：旧版 Remix 和 React Router 只负责路由与渲染层，其余交给开发者；Remix 3 则覆盖 routes、request handlers、responses、middleware、sessions、auth、forms、uploads、assets、数据与数据库管理、UI 组件、theming、networking 和 tests 等全栈内容。
- 📦 **可组合的包结构**：全栈并不意味着把各部分焊接成一个庞大的单体；Remix 3 由小型、可组合、能独立使用的包构成，但默认体验保持连贯，开发者无需先拼凑大量互不相关的依赖。
- 🌐 **基于 Web 原语**：路由即 Fetch API 路由，控制器返回响应，中间件管理请求生命周期，表单提交到 URL，会话与认证和数据、UI 共享上下文，测试也复用服务端所用的同一套路由器。
- 🧩 **Frames 机制**：Frame 是带有 `src` 的服务端渲染 UI，客户端可以独立加载、导航或重新加载，而服务端持续渲染 HTML；它通过 URL、请求、响应和标记实现服务端与客户端通信，替代独立的 RPC 层，书店演示中的购物车页面就是实例。
- 🎨 **过程式组件模型**：Remix 组件使用普通 JavaScript 变量保存状态，更新显式进行，异步任务可中止，并通过 mixins 组合可复用行为；样式、tooltip 和事件处理直接在元素上组合，例如 `CopyToClipboard` 示例中用 `on("click", ...)` 和 `signal` 处理复制、错误与超时重置。
- ⚡ **Unbundling 资源方案**：Remix 3 采用名为 unbundling 的资源处理方式，运行时是唯一的依据，资源由 Remix 编译并提供，但应用模型不依赖运行前的大规模分析，`import` 语句等也不再带有特殊语义。
- 🧠 **对 AI Agent 友好**：清晰的结构对人和 Agent 都更易理解：路由集中在一处，控制器返回响应，中间件负责请求生命周期，数据表管理数据，表单提交到 URL，frame 从 URL 加载并可重新获取和重新加载，只有需要交互的 UI 才由客户端入口处理。
- 🔧 **默认体验减少依赖负担**：beta 预览已包含路由、会话、认证、表单、上传、静态文件、资源交付、数据、服务端渲染、UI 等构建严肃 Web 应用所需的核心部分，让应用基础不必过度依赖第三方 roadmap，先给开发者一套连贯的默认工具，再让其做选择。
- 💻 **试用方式**：可通过 `npx remix@next new my-remix-app` 创建项目，适合做小型实验或较大胆的尝试，团队希望听到哪些设计顺畅、哪些地方会出错、哪些概念直观以及哪些仍然不习惯。

### [发布 remix v3.0.0 · remix-run/remix · GitHub](https://github.com/remix-run/remix/releases/tag/remix%403.0.0)

Remix 发布首个稳定版 `remix@3.0.0`，并带来一项主要破坏性变更：大部分 `remix/ui` 用法迁移到 `remix/component`，UI 组件、原语和动画工具不再由 `remix` 包导出。原语与动画移至独立且仍不稳定的 `@remix-run/ui`，同时相关配置、HMR 入口和依赖版本需要同步更新。

- 🚀 **正式发布**：Remix 3.0.0 是 Remix 3 的首个稳定版本，安装与新应用示例改用稳定版发布。
- 🧩 **入口重命名**：大部分 `remix/ui` 用法迁移至 `remix/component`，组件运行时、JSX 运行时、服务端渲染、测试辅助、样式和通用 mixin 均从重命名后的入口提供；`remix/ui/server`、`remix/ui/test`、`remix/ui/dev/refresh` 等运行时子路径也应用相同重命名。
- ⚙️ **JSX 与 HMR 配置**：使用 Remix JSX 运行时的应用需将 `jsxImportSource` 从 `remix/ui` 改为 `remix/component`；组件 HMR 入口从 `remix/ui-hmr` 改为 `remix/component-hmr`，资产加载器从 `uiHmr()` 改为 `componentHmr()`，Node hook 也改为 `remix/component-hmr/node`。
- 📦 **UI 拆分**：`remix` 包不再导出 UI 组件、原语或动画工具；无头可访问 UI 原语和动画工具保留在单独安装的 `@remix-run/ui`，该包当前不稳定、独立按 v0.x 版本发布，且不属于 Remix 3.0 候选发布。
- 🧭 **原语迁移**：动画导入改从 `@remix-run/ui/animation` 引入；accordion、anchor、combobox、listbox、menu、popover、select、tabs、toggle 等无头原语改走 `@remix-run/ui/<名称>` 扁平子路径，原有视觉样式组件和样式 mixin（breadcrumbs、button、checkbox、input、radio 等）已移除。
- 🔧 **资产白名单**：若资产服务器通过 `allowPackages` 限制导入，使用原语或动画时需同时加入 `@remix-run/ui` 和 `remix`。
- 📈 **依赖更新**：多个 `@remix-run/*` 依赖升至 `1.0.0`，覆盖 assert、assets、auth、cli、component、cookie、data-table、file-storage、form-data、session、spa、test 等包；`lazy-file` 升至 `5.0.8`。

### [框架基准测试 - 前端框架对比](https://framework-benchmarks.as93.net/)

Framework Benchmarks 对同一应用在多个前端 Web 框架中的实现进行基准测试，并按夜间任务使用各框架最新版本更新数据。项目提供可视化对比、原始 JSON 与完整结果数据，以及基于基准数据的 Stack Match 选型推荐工具，帮助开发者从性能、包体、构建和开发体验等维度比较框架。

- 🎯 **项目定位**：同一应用分别在 React、Angular、Svelte、Preact、Solid.js、Qwik、Vue、Vue Vapor、jQuery、Alpine.js、Lit、VanJS、Astro、Lume.js、Octane、Gea 和 Vanilla JS 中构建并进行基准测试，项目代码托管在 GitHub。
- 📊 **对比指标**：可视化结果涵盖总体表现、性能与包体关系、源码大小与复杂度、总包体及压缩包体、Lighthouse 性能分数（以 80% 为基线）、加载性能随时间变化、测试期间 CPU 与内存占用、构建时间与包体关系、包体和构建时间分布、开发服务器启动与 HMR 时间，以及生产构建时间与输出大小。
- 🔄 **数据更新**：基准测试每晚运行，并使用每个框架的最新版本；最新及历史原始结果以 JSON 格式存放在 Git 仓库的 `results` 分支中。
- 📦 **完整数据**：可下载原始结果、完整结果文件和汇总 TSV；完整结果包含所有框架与测试的原始数值和基准数据，文件可能较大。
- 🧭 **选型工具**：Stack Match 根据用户偏好和基准数据提供定制化的框架推荐，适合尚不确定选择哪个框架的开发者。
- 🌐 **结果展示**：页面支持按框架开关筛选总体摘要，并提供统计、应用、文档和 GitHub 入口，便于查看不同框架之间的对比结果。

### [FP术语——交互式函数式编程知识图谱](https://hemanth.github.io/functional-programming-jargon/)

总结失败：模型未返回符合格式的摘要。

### [Web 依赖已经损坏。我们能修复它们吗？ • Lea Verou](https://lea.verou.me/blog/2026/web-deps/)

文章讨论 JS Web 生态中依赖管理被外包给 bundler 的结构性问题，认为依赖管理应成为 Web 平台的一等能力。核心主张是保留 specifier 抽象、改进 import maps、将依赖部署到 URL，并解决依赖图解析；意义在于降低无构建使用依赖的门槛，减少对 bundler 的唯一依赖和生态碎片化。

- 🎯 **核心问题**：文章指出 bundler 承担性能优化、转译、依赖管理和调试改进四类职责，其中依赖管理是基础且无处不在的需求；当使用一个拖放库都要先选择并配置 bundler 时，Web 平台出现可用性悬崖，且依赖管理不应与打包绑定。
- 🔄 **历史成因**：bundler 普及的主要驱动力并非性能，而是 NodeJS 式体验：npm install 后直接 import；此前需手动添加 script 标签、处理传递依赖和版本冲突，如 jQuery.noConflict()。依赖管理牵动整个代码库，因此催生单体 bundler。
- 📊 **采用与情绪**：State of JS 2024 显示 Webpack 被约九成开发者使用，依赖管理位列痛点第三；作者 2026 年 3 月投票中 88% Twitter/X 与 72% Mastodon 用户使用 bundler，但三分之一和一半希望不用；此前 17.6% 与 40% 表示跳过 bundler，投票存在选择偏差。
- 🧩 **路径方案**：直接引用 node_modules 路径会部署整个目录，既浪费又有安全风险，Netlify、Vercel 等还会移除；复制所需包会破坏传递依赖。更根本的是路径破坏封装，specifier 抽象包位置、包内文件路径、版本和导入条件，并保证跨代码库一致性，传递依赖也需可引用。
- 🌐 **CDN 风险**：从 Unpkg、JSDelivr 等 CDN 导入虽快捷，却引入不可控域、供应链和可用性风险，polyfill.io、RawGit 停服等是例子；2020 年起双键缓存使跨站缓存收益消失；URL 还允许同一依赖在不同文件引用不同版本，造成意外漂移。esm.sh 动态重写 specifier 可扩展但仍受上述问题影响。
- 🧩 **Import maps**：import maps 让浏览器把 specifier 映射到 URL，但当前需内联在 HTML 中逐页包含，并映射所有传递依赖；可通过 classic script 的 DOM 注入模拟外部 map，JSPM 4.0 即如此。它违反 locality、composability、scalability，且 JSPM 生产流依赖 CDN，因此不是完整方案但仍是必要组成。
- 🧪 **无构建现状**：今天无 bundler 使用依赖技术上可行但方案都脆弱；非平凡应用不用 bundler 不现实。问题不是编译本身而是碎片化：其他语言有官方且始终存在的编译器，Web 开发者却要面对 specifier 解析失败、配置文件山和无法轻松让包依赖另一个包。
- 🔧 **Specifier 扩展**：文章主张 specifier 应无处不在：import maps 只覆盖 JS，CSS、图标、字体等资源仍只能用 URL；worker 尚不支持 specifier，相关 issue whatwg/html#10858 停滞，<script type=module src="foo"> 仍把 foo 当 URL。可新增 ESM 式引用语法或 specifier: URL scheme 统一高层与低层引用。
- 📦 **Import maps 改进**：import maps 需改进：原生外部 import maps（<script type=importmap src>）是明显缺口，曾由 WebKit 原型但进展停滞，Firefox 尚未支持且被提议纳入 Interop 2027；还可让 JS 导入 map（import attribute 或 JS API）实现局部组合，并通过 HTTP Link 头由服务器透明下发。
- ⚙️ **部署与依赖图**：还需把 node_modules 的相关子集部署到公开 URL，可能通过在 package.json 中标记 clientDependencies 或客户端导出；同时浏览器解析数千 package.json 构建依赖图成本高且无法 tree-shaking，依赖图解析可能应交给服务器处理。

### [外部 import maps，今天就能用！• Lea Verou](https://lea.verou.me/blog/2026/external-import-maps-today/)

该文提出一种无需原生外部 import map 支持的集中管理方案：使用经典阻塞脚本动态创建并插入 `type=importmap` 的 script 元素，即可让同一份映射脚本在各页面复用。该方法兼容现有 import map 实现，并配合 URL 重基址与错误处理规避相对路径和模块脚本限制；不过作者仍认为 HTML 是引入 import map 的唯一方式属于架构性妥协，长期需要更深入的标准集成。

- 🚀 **核心方案**：可通过经典脚本模拟外部 import map：页面只需引入 `<script src=importmap.js></script>`，无需模板系统也能在 SPA 等手写 HTML 场景复用集中配置。
- ⚙️ **注入机制**：注入脚本必须是位于所有模块之前的阻塞式经典 script，不能使用 `type=module`、`async` 或 `defer`；脚本用 `document.createElement('script')` 创建 `type=importmap` 元素，填入 `JSON.stringify(map)` 后通过 `document.currentScript.after(script)` 插入。
- 🔗 **相对 URL 处理**：动态插入的是页面内联 import map，映射中的相对 URL 会按当前页面解析，因此需要用 `document.currentScript.src` 作为基准，通过 `new URL(m[k], mapUrl).href` 分别重写 `imports` 和 `scopes` 中的地址。
- ⚠️ **错误处理**：`document.currentScript` 在模块脚本中为 `null`，因此注入器必须检查 `mapUrl` 是否存在，不存在时抛出错误提示；未来若支持从模块注入，可使用 `import.meta.url`。
- 🧩 **兼容性**：该注入方式可追溯至 Chrome 89、Safari 16.4+ 和 Firefox 108+ 的 import map 实现；JSPM v4 也采用了相同技术。
- 🧭 **标准演进**：作者认为外部 import map 仍能改善开发体验并减少易错点，但将 import map 与 HTML 唯一绑定的方式存在局限，例如 specifier 无法用于 worker 脚本；相关提案包括通过 HTTP `Link` 头关联 import map、`specifier:` URL，以及同步 import map API。
- 🛠️ **后续工具**：作者正在基于 JSPM Generator 构建一个无需构建流程的端到端依赖管理工具，仓库和 npm 包已公开，正式发布计划另行公告。

### [Nudeps：像打包器一样的导入，不带任何累赘 • Lea Verou](https://lea.verou.me/blog/2026/nudeps/)

Nudeps 是一款新发布的轻量构建工具，目标是在保留 npm 依赖管理的同时减少对打包器的依赖：它把 node_modules 中的依赖复制为可部署文件，并借助 import map 让浏览器直接按包名导入；项目自身代码完全不被处理，因此可与编译工具、静态站点生成器和岛屿架构并用。项目经数月多项目测试后发布，定位为让构建工具更轻、更可组合，而不是消灭构建。

- 🚀 **正式发布**：Nudeps 从 2 月的 MVP 经多项目测试后发布，可在浏览器中继续使用 npm 管理的依赖并以裸标识符导入，且只处理依赖、不改动项目自身代码。
- 🎯 **设计目标**：目标是 light-build 而非 no-build，保留打包器在编译等必要场景中的角色；文章引用 State of JS 2025，指出管理依赖是第 3 大痛点、构建工具是第 6 大痛点。
- 🧩 **核心机制**：运行 `npx nudeps install` 后，Nudeps 把 `node_modules` 中所需文件复制到可部署但不提交的 `client_modules`，目录名带版本（如 `vue@3.5.45`）以去重和细粒度缓存失效；它利用已广泛可用的 import maps 和 JSPM 依赖图追踪能力，生成 import map 注入脚本。
- ⚙️ **使用与自动化**：在模块脚本前加载 `/importmap.js` 后即可按包名导入，例如从 `vue` 导入 `createApp`；安装会写入 `dependencies` 和 `prepare` 脚本，使每次 `npm install` 或 `npm uninstall` 自动重跑，无需 Nudeps watcher；生产环境可用 `prune` 只保留实际用到的标识符。
- 🔄 **兼容范围**：支持 `import()` 动态导入、`import.meta.resolve()`、本地包、npm aliases、git 依赖和实验性 npm workspaces；通过小型 `require()` shim 支持部分 CJS-only 包，如 `lodash`，并可用别名并存两个 jQuery 版本。
- 🌐 **非 JS 依赖**：Open Props 和 Bootstrap Icons 等 CSS/图标依赖可用，但因浏览器尚不支持通过标识符加载 CSS，需使用实际 URL；除非自行打包，这些包不能依赖其他包；Nudeps 用符号链接或重定向提供 `client_modules/open-props/` 这类无版本 URL。
- ⚠️ **限制**：不转换项目代码，JSX、TypeScript、Svelte 等仍需各自编译工具；目前仅支持 npm，pnpm/yarn 等支持在路线图前列；Workers 不支持标识符；尚无性能基准数据。
- 🛠️ **兼容与性能**：更偏好 ESM，CJS 支持仍很实验性；依赖 `process.env` 等 Node API 的包需要 stub，或用配置覆盖为打包版本；大量小模块可能增加首次加载耗时，包作者可适度合并模块，但不应把依赖一起打包。
- 🧠 **Agent 支持**：从 2 月测试起 Claude 基本能理解 Nudeps，常见问题是多余地修改 `.gitignore`、手动运行 `npx nudeps` 或不识别 `dependencies` 钩子；项目加入 `SKILL.md` 后可避免这些问题。
- 🗓️ **后续计划**：下一步包括修复缺陷、补齐已知缺口，并优先测试更多包以确认兼容性和发现边缘情况；更轻、更可组合的构建工具是项目希望推动的方向。

### [tinyjs — 约 6 MB 即可打造适用于 macOS、Windows 和 Linux 的桌面应用](https://tinyjs.app/)

tinyjs 推出一套面向桌面端的 JavaScript 应用运行时：后端运行在 txiki.js 上，窗口复用系统 WebView，整包约 6 MB，且不依赖 Electron、Chromium、HTTP 服务或监听端口。它把文件、进程、FFI、SQLite、原生菜单与对话框等系统能力做成统一 API，并提供热重载、签名打包、站点封装与能力门控，适合希望用纯 JavaScript 构建轻量跨平台桌面工具、同时接受各平台 WebView 差异的开发者。

- 🚀 **发布与平台**：tinyjs 支持 macOS 15+（Apple Silicon/Intel）、Windows 10/11（x86_64/arm64）和 Linux（x86_64/arm64，glibc 2.35+，需 `libwebkit2gtk-4.1-0`），采用 MIT 许可；安装脚本分别通过 `curl` 和 PowerShell 执行，Windows 预构建无需编译器，仅需 WebView2 运行时。
- 📦 **体积构成**：整包约 6 MB，其中 txiki.js 运行时 5.6 MB（含 QuickJS、libuv、sqlite、wasm），窗口启动器约 1–2 MB；对比 Electron ≥150 MB、Tauri ~10 MB。去掉 wasm 和 sqlite 预计可再省约 2 MB，但原文称这是已测量的方向而非承诺。
- 🧩 **零端口机制**：页面与后端通过私有临时目录（权限 0700）下的 Unix socket 做 RPC，Windows 使用命名管道；没有监听端口，避免冲突和扫描。后端运行 txiki.js，可直接使用 files、sockets、processes、FFI、sqlite、fetch、WebSocket 等系统能力。
- 🛠️ **开发体验**：`tinyjs new myapp`、`tinyjs dev`、`tinyjs build` 构成主流程；前端修改热替换到窗口，后端修改重启进程；API 通过 `tiny.api.call` 调用，菜单和文件对话框分别为 `tiny.menu.set`、`tiny.dialog.openFile`。原生菜单栏、文件面板和 alert/confirm/prompt 由系统提供；每个项目附带 skill 文件供编码代理使用。
- 🌐 **站点封装**：可将窗口指向已有 URL，获得 JS 对话框、下载、弹窗、页内查找和可控导航策略；`tinyjs.json` 中的能力门控按 origin 决定页面可调用哪些原生 API，未列出的能力无法触达后端。
- 🧪 **模板兼容**：支持 React、Vue、Svelte、Solid、Preact、Lit、Alpine 等 Vite 模板及 TypeScript 后端，`tinyjs dev` 可在原生窗口内运行 Vite HMR，TypeScript 后端经 esbuild 打包后可使用纯 JS npm 包；默认模板零依赖、无构建步骤，前端以 `file://` 提供真实文件。运行时和 CLI 不需要 Node，Vite 模板才在开发和构建时依赖 Node/npm；`.node` 原生插件不适用。
- 🛡️ **平台差异**：三平台使用不同 WebView：macOS WebKit、Windows WebView2、Linux WebKitGTK，因此渲染边缘行为可能不同；Linux 媒体编解码依赖 GStreamer 插件，WebKitGTK 下经 `ctx.destination` 的 Web Audio 会爆音，音频应用需直接播放元素。未移植调用会带原因失败或返回 `null`；Quick Look、OCR、AppleScript、端侧 AI 等主要为 macOS-only，且不支持 iOS/Android。
- 🎨 **示例应用**：shelf 是 4.4 MB 的原生示例商店，可一键安装、更新、删除示例，目录自动从 examples 仓库更新并提供分平台下载；Tally、Time、Nib、amp、World Clock、Tiny Deck 等示例覆盖单文件记账、菜单栏计时、Markdown 编辑、音频播放、世界时钟和 API 演示。
- ⚙️ **构建分发**：`tinyjs build` 使用宿主平台启动器和签名工具，不能从 Mac 构建 Windows 应用，CI 三平台矩阵可一次发布；macOS 可用 `--arch x86_64` 或 `arm64` 构建另一 CPU，`--universal` 生成通用包。构建可输出代码签名且可公证的 `.app`（可加 `--dmg`），`tinyjs notarize` 提交并装订票据；Windows 输出便携 `dist/`，Linux 输出按架构的 tar 包并首次运行时注册 `.desktop`；`tinyjs publish` 生成 zip 和 manifest，内置更新器校验 sha256 与代码签名，失败可回滚。
- 🔍 **方案对比**：与 Electron 相比，tinyjs 放弃统一渲染引擎、原生 Node addon 和成熟工具链，保留全 JavaScript 开发并显著缩小体积；与 Tauri 相比，后端为 JavaScript 而非 Rust，无需编译，系统能力是内置 API 而非逐项插件，但 Tauri 的生态、移动端和跨平台打包更成熟；与 Neutralino 相比，tinyjs 有真实 JS 后端进程，不用 localhost WebSocket 服务，而通过私有 Unix socket 通信。

### [小巧的 JavaScript 运行时 | txiki.js](https://txikijs.org/)

这是一则关于某 JavaScript 运行时的简短介绍，强调其体积小且功能强大，并提供“Get Started”入口；原文未给出具体产品名称、版本或技术细节。

- 🚀 **运行时定位**：原文将该产品描述为一个小巧且强大的 JavaScript 运行时。
- 🔑 **开始入口**：提供“Get Started”入口，用于引导用户开始使用。

### [获取失败](https://blog.x.com/en/engineering/rebuilding-the-global-town-square-from-scratch)

无法总结：获取内容失败，状态码 403。

### [JavaScript 框架 - 迈向 2026 - DEV Community](https://dev.to/playfulprogramming/javascript-frameworks-heading-into-2026-2hel)

文章回顾 JavaScript 框架进入 2026 年的方向变化：AI 完全主导讨论，React 经历艰难一年，但行业并非出现新的架构范式，而是从追求性能特性转向更具战略性的核心精炼。框架设计开始回应 AI 生成代码的现实，同时重新审视同构与异步这两条基础路径，目标是在复杂性之后提炼更普适的工程原则。

- 🧠 **AI 优先设计**：LLM 已改变文档与工具形态，部分工具加入 MCP servers，但此前对框架设计影响有限。如今 Remix 3 脱离 React 从零重思全栈开发，并有意减少领域特定语言，让 AI 更容易生成通用解决方案；这与以领域原语提供保证的路线形成取舍。
- 🧩 **同构优先**：在 Islands 与 React Server Components 推高服务端架构后，开发者对复杂边界和类多页应用的导航、变更模型产生反弹。TanStack Start 与 SvelteKit 跟随 SolidStart 引入 Out-of-Order streaming、Server Functions、细粒度 Optimistic UI 和 Single-Flight mutations，重申同构优先：仍可 SSR，但核心应用代码在两端运行，无需切换架构。
- ⚡ **异步优先**：2025 年最深层的变化围绕 async 展开，出现 Angular Resource API 等专用原语。React 通过 Concurrent mode、Transitions、useOptimistic 和 Actions 把用户交互纳入 Transition，按值可用情况协调显示更新；Svelte 则用编译器把触发异步的更新分组以保证屏幕一致性。该方向仍需精炼，设计系统适配可能带来较大成本。
- 🔄 **元框架层受冲击**：社区曾通过元框架和精选默认值规避选择瘫痪，例如 Redwood 和 create-t3-app，但这些组合维护困难。AI 削弱了这一层的价值，倾向拼接模块并退回更底层、更熟悉的原语，使整体方案更难被完整审视。文章认为未来需要局部显式控制、整体隐式协同的设计。
- 🛠️ **AI 与框架生态**：AI 成为最大的回音室，让 React 等已有大量训练数据的方案触达更多用户，也使每个框架都受制于既有成功。文章质疑“React 是最后一个框架”的说法：经由编译器变高效并不等于无需变化，关键问题是训练集质量何时能超过历史流行度带来的数据体量。
- 🎯 **进入核心精炼期**：2025 年挑战了框架的角色：减少复杂性的诉求一直存在，但 HTMX、无构建、Web Components 等替代方案只在特定问题范围内足够。当前不是 Islands、Resumability 或 RSC 式的新架构突破，而是把经验提炼为更普遍原则的核心精炼；文章预计这些变化会在 2026 年开始变得具体可见。

### [获取失败](https://frontendmasters.com/blog/what-to-know-in-javascript-2026-edition/)

无法总结：获取内容失败，状态码 429。

### [jQuery 4.0.0 | jQuery 官方博客](https://blog.jquery.com/2026/01/17/jquery-4-0-0/)

jQuery 团队发布 jQuery 4.0.0 正式版，这是近 10 年来首个大版本，也恰逢 jQuery 诞生 20 周年。该版本清理旧代码、移除多项弃用 API 和内部方法，并加入 Trusted Types/CSP、ES 模块与更小的 slim 构建等现代化改进；由于包含破坏性变更，升级前需阅读升级指南，必要时配合 jQuery Migrate 插件迁移。

- 🚀 **正式发布**：jQuery 4.0.0 结束长期预发布周期正式发布，团队预计多数用户只需少量代码调整即可升级，但明确指出存在破坏性变更，并提供升级指南和 jQuery Migrate 插件版本。
- 📦 **获取方式**：发布文件可通过 jQuery CDN 获取，也可执行 `npm install jquery@4.0.0`；第三方 CDN 的更新节奏由各平台控制，可能需要数天同步。
- 🛡️ **浏览器支持**：jQuery 4.0 移除对 IE 10 及更早版本的支持，IE 11 计划在 jQuery 5.0 中再移除；同时放弃 Edge Legacy、最后 3 个版本之前的 iOS、最后 2 个版本之前的 Firefox（Firefox ESR 除外）与 Android Browser，需要支持这些浏览器的项目应继续使用 jQuery 3.x。
- 🛡️ **CSP 支持**：新增 Trusted Types 支持，使 `TrustedHTML` 可作为 jQuery 操作方法的输入而不违反 `require-trusted-types-for` CSP 指令；多数异步脚本请求改用 `<script>` 标签以避免内联脚本导致的 CSP 错误，但传入 `headers` 选项等少数情况仍使用 XHR，此时建议改用 `scriptAttrs`。
- 🧩 **ES 模块**：jQuery 源码从 AMD 迁移到 ES modules，打包工具改用 Rollup，并单独对 ES 模块运行全部测试，使其可直接配合现代构建工具、开发流程以及 `<script type=module>`。
- 🔄 **移除弃用 API**：移除 `jQuery.isArray`、`jQuery.parseJSON`、`jQuery.trim`、`jQuery.type`、`jQuery.now`、`jQuery.isNumeric`、`jQuery.isFunction`、`jQuery.isWindow`、`jQuery.camelCase`、`jQuery.nodeName`、`jQuery.cssNumber`、`jQuery.cssProps` 和 `jQuery.fx.interval`，应改用 `Array.isArray()`、`JSON.parse()`、`String.prototype.trim()`、`Date.now()` 等原生等价物；这些移除与旧 IE 支持代码清理合计使 gzip 体积减少超过 3k 字节。
- 🧩 **原型方法**：长期仅供内部使用的 `push`、`sort`、`splice` 已从 jQuery 原型移除；原先的 `$elems.push( elem )` 可替换为 `[].push.call( $elems, elem )`。
- ⚙️ **焦点事件**：焦点与失焦事件顺序改为遵循当前 W3C 规范：`blur`、`focusout`、`focus`、`focusin`，不再覆盖浏览器原生行为；此前 jQuery 的顺序为 `focusout`、`blur`、`focusin`、`focus`，这是一项破坏性变更。
- 📦 **Slim 构建**：slim 构建进一步移除 Deferreds 与 Callbacks，体积约为 19.5k gzip 字节，比常规版小约 8k；除 IE11 外的受支持浏览器均已提供原生 Promise，若仍需支持 IE11，应使用主构建或为原生 Promise 添加 polyfill。

### [Astro 加入 Cloudflare | Cloudflare Blog](https://blog.cloudflare.com/astro-joins-cloudflare/)

Cloudflare 宣布 Astro 技术公司加入 Cloudflare，Astro 框架团队将在加入后继续投入开源开发，并推进即将发布的 Astro 6。此次变化强化了 Cloudflare 对内容驱动型 Web 框架、跨云可移植性和 Astro 社区生态的承诺，同时 Astro 6 带来基于 Vite Environments API 的新本地开发服务器、稳定的 Live Content Collections 以及对内容安全策略的一等支持等改进。

- 🏢 **团队加入**：Astro Technology Company 加入 Cloudflare，所有全职员工成为 Cloudflare 员工并继续开发 Astro；Cloudflare 的开发者文档、官网、落地页和博客等已在用 Astro。
- 🔑 **开源与治理**：Astro 继续开源、采用 MIT 许可、开放贡献，并保持公开路线图和开放治理；Cloudflare 继续通过 Astro Ecosystem Fund 支持社区，合作伙伴包括 Webflow、Netlify、Wix、Sentry、Stainless 等，且坚持可部署到任意平台或云。
- 🧩 **核心设计**：Astro 围绕内容驱动、服务器优先、默认快速、易用、开发者关注五条原则设计；Islands Architecture 让大部分页面保持静态 HTML，按需将局部渲染为客户端岛，并可在同页混用 React、Vue、Svelte、Solid 等 UI 框架。
- 🚀 **Astro 6 Beta**：Astro 6 首个公开 beta 已可用，GA 将在未来几周发布；新开发服务器基于 Vite Environments API，配合 Cloudflare Vite 插件时 `astro dev` 可在 `workerd` 运行，并使用 Durable Objects、D1、KV、Agents 等，其他支持该 API 的运行时插件也可受益。可运行 `npm create astro@latest -- --ref next` 试用，或运行 `npx @astrojs/upgrade beta` 升级。
- 🔄 **实时内容集合**：Live Content Collections 在 Astro 6 中稳定并退出 beta，可实时更新数据而无需重建站点，适用于商店库存等频繁变化内容，同时保留 Astro 内容集合的验证和缓存能力。
- 🛡️ **安全与升级**：Astro 6 还将包含对内容安全策略（CSP）的一等支持（最多投票的功能请求）、更简单的 API，以及升级到 Zod 4 等改进。
- 🌐 **平台采用**：Webflow Cloud、Wix Vibe 和 Stainless 等平台把 Astro 与 Cloudflare 结合：Webflow Cloud 将 Astro 站点部署到 Cloudflare 网络，Wix Vibe 在后台创建运行于 Cloudflare 的 Astro 站点，Stainless 生成基于 Astro、Starlight 并运行在 Cloudflare 的开发者文档站点；Porsche、IKEA、Opencode、OpenAI 等也在使用 Astro。

### [React 基金会：由 Linux 基金会托管的 React 新家园 – React](https://react.dev/blog/2026/02/24/the-react-foundation)

React Foundation已于2026年2月24日正式启动，由Linux Foundation托管。React、React Native及JSX等支持项目不再由Meta拥有，转归该独立基金会；基金会公布了八家白金创始成员和董事会安排，并成立临时领导委员会确定React技术治理结构，后续还将完成仓库与基础设施转移、探索生态支持项目并规划下一届React Conf。

- 🚀 **正式启动**：React Foundation正式启动，由Linux Foundation托管；React、React Native及JSX等支持项目从Meta转归基金会所有。
- 🏢 **创始成员**：八家白金创始成员为Amazon、Callstack、Expo、Huawei、Meta、Microsoft、Software Mansion和Vercel，其中Huawei在10月宣布意向之后加入；董事会由各成员代表组成，Seth Webster任执行董事。
- 🧩 **技术治理**：React技术治理独立于基金会董事会，技术方向仍由贡献者和维护者决定；已成立临时领导委员会来确定治理结构，并将在未来数月公布进展。
- 🔄 **过渡计划**：未来数月将敲定React技术治理结构，转移仓库、网站及其他基础设施，探索支持React生态的项目，并启动下一届React Conf的规划。
- 💬 **社区致谢**：基金会感谢过去十年参与React的数千名贡献者，以及提交pull request、报告issue、帮助他人学习React和每天使用React的开发者。

### [ESLint v10.0.0 发布 - ESLint - 可插拔的 JavaScript 代码检查工具](https://eslint.org/blog/2026/02/eslint-v10.0.0-released/)

ESLint v10.0.0 于 2026-02-06 发布，是一次包含新特性与多项破坏性变更的大版本升级。主要变化包括默认从被检查文件所在目录查找配置、彻底移除 eslintrc 配置系统、支持 JSX 引用跟踪，以及提高 Node.js 和 jiti 版本要求；同时增强 RuleTester、内置类型定义和若干规则及格式化器能力。

- 🚀 **正式发布**：ESLint v10.0.0 已发布，属于重大版本升级；npm 不会自动升级，可使用 `npm i eslint@10.0.0 --save-dev` 安装。官方提供迁移指南，预计多数用户无需修改构建即可升级，但需关注破坏性变更。
- ⚙️ **运行环境**：要求 Node.js `^20.19.0 || ^22.13.0 || >=24`，不再支持 v20.19.0 之前版本以及 v21.x、v23.x；加载 TypeScript 配置文件所用的 jiti 也需为 v2.2.0 或更高版本。
- 🧭 **配置查找**：`eslint.config.*` 现在从每个被检查文件所在目录开始查找，而不是从当前工作目录开始；同一次运行可使用多个配置文件，尤其适合 monorepo。该行为此前由 `v10_config_lookup_from_file` 标志控制，现已成为默认且标志已移除。
- 🛠️ **移除 eslintrc**：eslintrc 配置系统被彻底移除：`ESLINT_USE_FLAT_CONFIG` 不再生效，CLI 不再支持 `--no-eslintrc`、`--env`、`--resolve-plugins-relative-to`、`--rulesdir`、`--ignore-path`，`.eslintrc.*` 和 `.eslintignore` 不再被识别，`/* eslint-env */` 会报错。`loadESLint()` 始终返回 `ESLint`，`Linter` 的 `configType` 仅接受 `flat`，相关 eslintrc 方法及 `/use-at-your-own-risk` 中的 `LegacyESLint`、`FileEnumerator` 被移除。
- 🧩 **JSX 引用跟踪**：ESLint 现在跟踪 JSX 引用，`<Card>` 会被当作作用域中变量的正常引用。这修复了 `no-unused-vars` 将已使用组件误报为未使用、以及删除导入后 `no-undef` 未报未定义变量等问题，使 JSX 作用域分析与预期一致。
- 📦 **内置类型定义**：Espree v11.1.0 和 ESLint Scope v9.1.0 开始内置类型定义，不再依赖 Definitely Typed 的 `@types/espree` 和 `@types/eslint-scope`；新旧类型存在差异，依赖这些类型的代码需检查更新。
- 🧪 **RuleTester 增强**：`RuleTester#run()` 新增 `assertionOptions`，支持 `requireMessage`、`requireLocation` 和 `requireData`，要求无效测试用例显式检查消息、位置和占位符数据。失败测试的堆栈还会标出用例在 `invalid` 数组中的索引及源码位置，便于定位；行号无法精确确定时仍保留索引和代码片段。
- ⚡ **max-params 选项**：`max-params` 新增 `countThis` 选项并取代已弃用的 `countVoidThis`；设置 `countThis: "never"` 时，TypeScript 函数参数列表中的 `this` 类型标注不计入参数数量，例如 `doSomething(this: SomeType, first, second)` 按 2 个参数计算。
- 🎨 **格式化器颜色**：命令行指定 `--color` 或 `--no-color` 时，传给 formatter 的上下文对象会新增 `color` 属性，分别为 `true` 或 `false`；自定义格式化器可据此决定是否应用颜色样式。
- ✅ **推荐配置更新**：`eslint:recommended` 已更新，加入新的规则；同时 `no-shadow-restricted-names` 默认报告 `globalThis`，`radix` 的 `always` 和 `as-needed` 选项被弃用，`func-names` 的 schema 被收紧。
- ⚠️ **废弃 API 移除**：移除了 `context.getCwd()`、`getFilename()`、`getPhysicalFilename()`、`getSourceCode()`、`parserOptions`、`parserPath` 等规则上下文成员，以及 `SourceCode.getTokenOrCommentBefore()`、`getTokenOrCommentAfter()`、`isSpaceBetweenTokens()`、`getJSDocComment()` 等废弃方法；部分有替代，部分无替代。
- 🔄 **AST 范围变化**：`Program` AST 节点的 range 现在覆盖整个源码文本，包含此前未计入的前导和尾随注释及空白。另有多项内部和类型修复，包括更新 minimatch 至 v10、移除 `LintMessage#nodeType` 和 `TestCaseError#type` 等。

### [Oxfmt Beta | JavaScript 氧化编译器](https://oxc.rs/blog/2026-02-24-oxfmt-beta)

Oxfmt 已进入 Beta，这是一款用 Rust 编写、兼容 Prettier 的 JavaScript 生态代码格式化器，目标是在保持现代工具链兼容性的同时显著提升性能。自 2025 年 12 月 Alpha 以来，它扩展了文件格式和嵌入语言格式化，加入导入排序、Tailwind CSS 集成、Node.js API 与配置迁移能力，并已被多个主流开源项目采用。

- 🚀 **Beta 发布**：Oxfmt 进入 Beta 阶段；官方基准显示，在无缓存的首次运行中，它比 Prettier 快 30 倍以上、比 Biome 快 3 倍，并已被 `vuejs/core`、`vercel/turborepo`、`getsentry/sentry-javascript` 等项目采用。
- ✅ **Prettier 兼容性**：已通过 Prettier 全部 JavaScript 与 TypeScript 一致性测试的 100%；少数剩余格式差异已反馈给 Prettier 团队并协作收敛，遇到未覆盖情况可提交报告。
- 🔄 **迁移路径**：可通过 `pnpm add -D oxfmt && pnpm oxfmt --migrate prettier && pnpm oxfmt` 迁移配置并重新格式化；也提供可交给 AI 编程助手的迁移提示词，覆盖脚本、CI、lint-staged、编辑器和文档更新。
- 🎨 **文件格式覆盖**：支持 JavaScript、JSX、TypeScript、TSX、JSON、JSONC、JSON5、YAML、TOML、HTML、Angular、Vue、CSS、SCSS、Less、Markdown、MDX、GraphQL、Ember 和 Handlebars，可用单一格式化器处理整个项目。
- 🧩 **Tailwind 集成**：内置 Tailwind CSS 类名排序，覆盖 JS/TS 与非 JS/TS 文件；原 `prettier-plugin-tailwindcss` 的功能已内置，不再需要该插件。
- 🔗 **导入排序**：内置导入排序并支持配置：`ignoreCase` 控制大小写不敏感排序，`sortSideEffects` 控制副作用导入，`newlinesBetween` 控制导入组空行，`groups` 与 `customGroups` 定义分组和排序规则。
- 📦 **package.json 排序**：默认启用 `package.json` 字段自动排序，使包配置保持一致的字段顺序。
- 🧠 **嵌入语言格式化**：支持格式化模板字面量中的代码，包括 styled-components 风格 CSS-in-JS、`styled-jsx`、CSS prop，以及 Angular `@Component` 的模板和样式。
- 💻 **Node.js API**：提供编程式格式化 API，可从 `oxfmt` 导入 `format` 和 `FormatOptions`，传入文件名、代码及选项后异步获得格式化结果，例如设置 `semi: false`。
- 🔧 **CLI 与配置**：新增 `--init`、`--migrate prettier`、`--migrate biome`、`--stdin-filepath` 和 glob 展开；配置新增 `overrides`、`insertFinalNewline`，并支持 `.editorconfig` 的 `insert_final_newline`。
- 🛠️ **编辑器支持**：支持 VS Code、Cursor、Zed、IntelliJ IDEA、WebStorm、Neovim，以及其他支持 LSP 的编辑器。
- 🔮 **后续路线**：面向稳定版，后续计划支持 Prettier 插件、改进 `xxx-in-js` 格式化，并继续提升稳定性和性能。

### [Vite 8.0 正式发布！| Vite](https://vite.dev/blog/announcing-vite8)

Vite 8 于 2026 年 3 月 12 日发布稳定版，最大变化是用 Rust 编写的 Rolldown 取代 esbuild 与 Rollup 的双打包器架构，成为唯一统一打包器，在保持插件兼容的同时将构建速度提升至 10-30 倍，这是 Vite 2 以来最重要的架构调整。版本还带来 Devtools、TypeScript 路径别名、装饰器元数据、Wasm SSR、浏览器控制台转发等能力，并公布了实验性的 Full Bundle Mode 等后续计划。

- 🚀 **统一打包器**：Vite 8 正式用 Rolldown 作为单一的 Rust 打包器，取代此前开发期使用 esbuild、生产构建使用 Rollup 的双打包器方案，官方称这是 Vite 2 以来最重大的架构变化，构建速度提升 10-30 倍。
- 🧩 **插件兼容**：Rolldown 支持与 Rollup、Vite 相同的插件 API，大多数现有 Vite 插件可在 Vite 8 中开箱即用；统一管线消除了两套插件系统和同步胶水代码带来的模块处理差异。
- 📈 **实测提速**：预览与测试阶段多家公司报告生产构建耗时下降：Linear 从 46s 降至 6s，Ramp 减少 57%，Mercedes-Benz.io 最多减少 38%，Beehiiv 减少 64%，大型项目收益更明显。
- ⚙️ **端到端工具链**：Vite 8 将构建工具 Vite、打包器 Rolldown 与编译器 Oxc 连成统一工具链，从解析、转换到压缩行为一致，并可利用 Oxc 的语义分析改进 Rolldown 的 tree-shaking。
- 🛠️ **Devtools 与 TypeScript 支持**：新增 `devtools` 选项启用 Vite Devtools；设置 `resolve.tsconfigPaths` 为 `true` 可启用 TypeScript 路径别名解析，但有少量性能开销且默认关闭；内置支持 `emitDecoratorMetadata`，无需外部插件。
- 🌐 **SSR 与浏览器日志**：`.wasm?init` 导入现在可在 SSR 环境使用；`server.forwardConsole` 可将浏览器控制台日志和错误转发到开发服务器终端，检测到编码代理时会自动启用。
- 🎨 **React 插件 v6**：@vitejs/plugin-react v6 使用 Oxc 进行 React Refresh 转换，移除 Babel 依赖并减小安装体积；需要 React Compiler 的项目可通过 `reactCompilerPreset` 配合 `@rolldown/plugin-babel` 显式启用，v5 仍兼容 Vite 8。
- 🔄 **平滑迁移**：兼容层会自动把现有的 `esbuild` 和 `rollupOptions` 配置转换为 Rolldown 与 Oxc 等价配置，多数项目无需改动；复杂项目建议先在 Vite 7 上切换到 `rolldown-vite` 排查打包器问题，再升级到 Vite 8。
- ⚠️ **安装体积增加**：Vite 8 单独安装体积比 Vite 7 大约多 15 MB，其中约 10 MB 来自 lightningcss 从可选 peer 依赖变为普通依赖，约 5 MB 来自 Rolldown 二进制，官方表示会继续优化。
- 🔮 **后续计划**：正在推进实验性的 Full Bundle Mode，初步结果显示开发服务器启动快 3 倍、完整重载快 40%、网络请求减少 10 倍；此外还有 Raw AST transfer、Native MagicString transforms 以及 Environment API 稳定化。
- ✅ **Node.js 要求**：Vite 8 要求 Node.js 20.19+ 或 22.12+，与 Vite 7 一致，这些版本无需标志即可支持 `require(esm)`，使 Vite 可以仅以 ESM 形式分发。
- 🌐 **生态与插件目录**：Vite 目前每周下载量达 6500 万次；官方推出 registry.vite.dev，每日从 npm 收集数据，提供面向 Vite、Rolldown 和 Rollup 的可搜索插件目录。
- 📚 **社区协作与致谢**：Rolldown 迁移经过 `rolldown-vite` 技术预览和 2025 年 12 月发布的 Vite 8 beta 验证，SvelteKit、React Router、Storybook、Astro、Nuxt 等框架团队参与早期测试，Vite Core 贡献者已超过 1.2K。

### [TypeScript 6.0 正式发布 - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/)

TypeScript 6.0 于 2026 年 3 月 23 日发布，定位为 TypeScript 5.9 到 7.0 的过渡版本，也是计划中最后一个基于当前 JavaScript 代码库的版本。它在类型推断、模块解析、标准库类型和 DOM 类型方面带来改进，同时通过新默认值、弃用项和迁移辅助标志，帮助项目为基于 Go 原生实现、支持并行类型检查的 TypeScript 7.0 做准备。

- 🚀 **正式发布**：TypeScript 6.0 已可通过 `npm install -D typescript` 安装，作为稳定版本可立即采用。
- 🧭 **桥接 7.0**：6.0 是 5.9 到 7.0 的桥梁，并被计划为最后一个基于当前 JavaScript 代码库的版本；7.0 将基于 Go 重写、利用原生速度和共享内存多线程的新代码库，目前已可试用 VS Code 扩展和 npm 原生预览。
- 🧠 **推断改进**：未被使用的 `this` 不再使方法语法函数被视为上下文敏感，泛型调用中先推断其他参数后即可正确推断无类型参数，修复属性顺序翻转时 `y` 被推断为 `unknown` 的问题；函数表达式和泛型 JSX 的类型检查也更严格，可能需显式类型参数。
- 🔗 **子路径导入**：当 Node.js 支持以 `#/` 开头的子路径导入后，TypeScript 6.0 在 `nodenext` 和 `bundler` 模块解析下支持 `imports` 中的 `#/*` 映射，避免多余前缀；同时允许 `--moduleResolution bundler` 与 `--module commonjs` 组合，作为弃用 node10 后的升级路径。
- 🔄 **稳定排序**：新增 `--stableTypeOrdering`，让 6.0 的联合类型和属性排序匹配 7.0 的确定性算法，便于对比声明输出和排查差异；该标志可能使类型检查最多慢 25%，只用于诊断 6.0 与 7.0 的差异，不适合长期启用。
- 📦 **ES2025 与 Temporal**：`target` 和 `lib` 新增 `es2025`，将 `Promise.try`、`Iterator` 方法、`Set` 方法等声明从 `esnext` 移入；同时通过 `esnext` 或 `esnext.temporal` 提供阶段 4 的 `Temporal` 内置类型。
- 🧩 **新标准库类型**：为 `Map` 和 `WeakMap` 的 `getOrInsert`、`getOrInsertComputed` 增加类型，后者仅在键不存在时调用回调并传入键；`RegExp.escape` 在 `es2025` lib 中可用，用于转义正则特殊字符。
- 🌐 **DOM 类型合并**：`lib.dom.d.ts` 现已完整包含 `dom.iterable` 和 `dom.asynciterable` 的内容，使用 `document.querySelectorAll` 等 DOM 集合迭代不再需要额外配置；旧配置项仍可写但对应文件为空。
- ⚙️ **默认值变化**：`strict` 默认 `true`，`module` 默认 `esnext`，`target` 默认当年最新 ES 版本（当前 `es2025`），`noUncheckedSideEffectImports` 默认 `true`，`libReplacement` 默认 `false`；依赖旧默认值的项目需显式配置。
- 🔧 **根目录变化**：`rootDir` 默认改为包含 `tsconfig.json` 的目录，不再按非声明输入文件的公共目录推断；源文件位于更深层或 tsconfig 之外时，应显式把 `rootDir` 设为 `./src` 等目录，否则输出可能多出 `src` 路径。
- ⚡ **类型包默认清空**：`types` 默认从枚举 `node_modules/@types` 改为空数组 `[]`，避免意外加载大量声明；通常需在 `types` 中显式列出 `node` 或按需加入 `jest` 等，写入 `*` 可恢复 5.9 行为，文章称合理设置后不少项目构建时间改善 20-50%。
- ⚠️ **旧目标与模块弃用**：`target: es5` 与 `--downlevelIteration` 被弃用；`--moduleResolution node`（`node10`）和 `classic` 被弃用；`module` 的 `amd`、`umd`、`systemjs`、`none` 不再支持，`--outFile` 被移除；ES5 输出需借助外部编译器或后处理。
- 🔍 **解析与互操作弃用**：`baseUrl` 被弃用且不再作为模块解析查找根，常用路径映射应把前缀写入 `paths`；`esModuleInterop` 和 `allowSyntheticDefaultImports` 不能设为 `false`，`alwaysStrict` 不能设为 `false`，代码按严格模式处理。
- 📝 **语法弃用**：旧的 `module` 命名空间语法改为硬弃用，应使用 `namespace`；导入断言 `asserts` 应改为导入属性 `with`，`import()` 中的 `assert` 形式也被弃用；`no-default-lib` 指令不再支持，可考虑 `--noLib` 或 `--libReplacement`。
- 💻 **命令行行为**：在存在 `tsconfig.json` 的目录运行 `tsc foo.ts` 现在会报 `TS5112`，避免配置被静默忽略；如确需忽略配置，使用新标志 `--ignoreConfig`。
- ✅ **迁移建议**：6.0 的弃用项可通过将 `ignoreDeprecations` 设为 `6.0` 暂时忽略，但 TypeScript 7.0 将完全移除这些选项；团队应先在 6.0 处理弃用并试用 7.0 原生预览，7.0 预计数月内发布。许多项目还需优先检查 `types` 和 `rootDir`。

### [Temporal：修复 JavaScript 时间问题的九年历程 | Bloomberg JS Blog](https://bloomberg.github.io/js-blog/post/temporal/)

Temporal 在经历近九年标准化与实现后达到 TC39 Stage 4，将纳入下一版 ECMAScript 规范 ES2026。它为 JavaScript 提供替代 Date 的现代日期时间 API，以不可变值、显式时区和日历、纳秒精度及多类型模型解决长期存在的可变性、隐式时区、月份溢出和跨日历运算等问题；同时，多引擎共享 Rust 库 temporal_rs 的协作模式也成为提案落地的重要实践。

- 🚀 **正式标准化**：Temporal 已达到 TC39 Stage 4，将进入 ES2026；目前 Firefox v139（2025 年 5 月起）、Chrome v144 和 Edge v144（2026 年 1 月起）已支持，TypeScript 6.0 Beta 自 2026 年 2 月起支持，Safari 在 Technology Preview 中部分支持，Node.js v26 尚待确认。
- 🧩 **核心设计**：Temporal 是全局命名空间对象，提供多种构造函数类型；所有值不可变，并显式携带时区和日历信息。若不确定该用哪种类型，可从最接近 Date 概念替代品的 `Temporal.ZonedDateTime` 开始，它表示带显式时区、显式日历并正确处理夏令时的精确时刻。
- ⚡ **纳秒级精确时刻**：`Temporal.Instant` 表示自 Unix 纪元以来的精确时刻，不带时区、夏令时或日历，内部以纳秒而非 Date 的毫秒计量；可存储 Instant，再通过 `toZonedDateTimeISO` 转换到不同时区进行展示。
- 🗓️ **无时区墙钟类型**：`PlainDate`、`PlainTime`、`PlainDateTime`、`PlainYearMonth` 和 `PlainMonthDay` 表示不考虑时区与夏令时的墙钟时间，并按信息量递减拆分，适合仅展示或不需要跨时区、跨夏令时运算的场景，降低误用风险。
- 🧠 **日历感知运算**：Temporal 对象支持内置日历，并能按目标日历规则执行“加一个月”等运算，而不仅是改变显示格式。例如希伯来历日期加一个月会从 Adar 到 Nisan；旧 Date 的月份运算仍按公历执行，再格式化时可能得到不同日期。
- 🔄 **时长类型**：`Temporal.Duration` 可与其他 Temporal 类型配合进行加减，并支持换算为不同单位，例如将 130 小时 20 分钟转换为总秒数 469200；它也让比较时间或日期时间后返回时长成为可能。
- 🐛 **修复 Date 痛点**：Date 存在原地可变、月份算术溢出和解析不明确等问题：`setDate` 会修改原对象；1 月 31 日加一个月可能静默滚到 3 月 2 日而非 2 月 28 日；类似 ISO 8601 但不完全一致的字符串在不同浏览器中可能被解释为本地时间、UTC 或直接报错。
- 🛠️ **实现规模与挑战**：Temporal 是自 ES2015 以来 ECMAScript 最大的新增内容，规范规模超过整个 ECMA-402 国际化规范，并在 Test262 中带来约 4500 个测试；规范长期演进造成的移动目标、浏览器性能和跨引擎实现都是主要挑战。
- 🔗 **共享 Rust 实现**：2024 年 6 月，Google 国际化团队与 Boa 决定合作实现 Temporal，并开发可服务多个引擎的 Rust 库 `temporal_rs`。该库目前通过 100% 测试并服务 V8、Boa 之外的更多引擎，降低了贡献门槛，也便于长期维护和审查。
- 🔮 **后续生态集成**：Temporal 仍需与现有 Web 生态整合，例如为 `input type="date"`、`time`、`week`、`month` 等日期选择器提供 `valueAsPlainDate`、`valueAsPlainTime`、`valueAsPlainYearMonth` 等标准能力；其纳秒级 Instant 也可用于补充 `DOMHighResTimeStamp` 的使用场景。

### [发布 TypeScript 7.0 Beta - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0-beta/)

TypeScript 7.0 Beta 发布，核心是将原有 TypeScript 编译器代码库系统移植到 Go，在保持与 TypeScript 6.0 类型检查语义一致的前提下，利用原生执行和共享内存并行获得约 10 倍速度提升，并同步推进编辑器体验、6.0 迁移路径和破坏性变更适配。

- 🚀 **Beta 发布**：可通过 `npm install -D @typescript/native-preview@beta` 安装，并用 `tsgo` 替代 `tsc` 运行；未来稳定版将回到 `typescript` 包名和 `tsc` 入口。VS Code 的 TypeScript Native Preview 扩展可立即体验编辑功能，且基于语言服务器协议。
- 🧩 **Go 新基础**：编译器从原有实现系统移植到 Go，而非推倒重写，类型检查逻辑与 TypeScript 6.0 结构一致；在已有庞大测试集和多个数百万行代码库中验证，使用原生代码速度和共享内存并行，通常比 6.0 快约 10 倍。
- ⚙️ **并行与检查器**：解析、类型检查和生成等步骤可并行。TypeScript 7.0 使用固定数量的类型检查 worker，默认 4 个，可通过 `--checkers` 调整；相同输入下文件和结果保持一致，但可能重复部分公共工作，增加数量会提升大项目速度并增加内存，少数情况下不同数量可能暴露顺序相关问题。
- 📦 **项目构建并行**：新增 `--builders` 控制并行项目引用构建器数量，适合多项目 monorepo，并与 `--checkers` 形成乘数效应，例如 `--checkers 4 --builders 4` 最多可同时运行 16 个类型检查器；增加并发会增加内存，项目依赖图仍是主要瓶颈。
- 🔧 **单线程模式**：新增 `--singleThreaded`，把类型检查 worker 限制为 1，并让解析和生成也在单线程执行；适用于调试、与 TypeScript 6/7 对比性能、外部编排并行构建或资源受限环境。
- 🔄 **与 6.0 并行**：新增 `@typescript/typescript6` 包，暴露 `tsc6` 入口并重新导出 6.0 API，便于 7.0 与 6.0 并存；工具依赖 `typescript` 时可用 npm alias，如 `npm install -D typescript@npm:@typescript/typescript6`。7.0 的稳定编程 API 至少要等到 7.1。
- ⚠️ **6.0 默认值与硬错误**：7.0 采用 6.0 默认值，包括 `strict` 为 true、`module` 为 `esnext`、`noUncheckedSideEffectImports` 为 true、`libReplacement` 为 false、`stableTypeOrdering` 为 true 且不可关闭、`rootDir` 默认为 `./`、`types` 默认为 `[]`。同时把 `target: es5`、`downlevelIteration`、`moduleResolution: node/node10/classic`、`module: amd/umd/systemjs/none`、`baseUrl`、将 `esModuleInterop` 设为 false、命名空间中的 `module` 关键字等变为硬错误。
- 🎨 **JavaScript 支持重构**：JavaScript 分析更贴近 TypeScript 文件：值不能直接当作类型，需用 `typeof someValue`；`@enum`、独立 `?`、`@class`、后缀 `!` 和 Closure 风格函数类型不再特殊支持；类型名必须写入 `@typedef` 标签，部分 `this` 别名和整体重写函数 `prototype` 的模式也不再特殊处理。
- 💻 **编辑器体验**：Native Preview 扩展已补齐自动导入、可展开悬停、内联提示、代码透镜、转到源定义、JSX 链接编辑和标签补全等功能，并沿用内置 TypeScript 扩展的大部分设置；语义增强高亮、更细粒度导入管理命令等仍在完善。
- 🔮 **后续计划**：未来数周将推出更高效的 `--watch` 实现、补齐 JavaScript 声明文件生成，并改进编辑器功能缺口；稳定编程 API 计划在 7.1 或以后推出。当前计划是在未来两个月内发布 TypeScript 7.0，发布候选版将提前数周提供。

### [pnpm 11.0 | pnpm](https://pnpm.io/blog/releases/11.0)

pnpm 11.0 发布，要求 Node.js 22 及以上并以纯 ESM 分发，同时收紧供应链安全默认值，用原生实现替代 npm CLI 的发布流程，将 store 索引改为单个 SQLite 数据库，并让全局安装相互隔离且默认使用全局虚拟存储。升级涉及 .npmrc 配置拆分、构建许可与审计配置迁移，以及重新运行 pnpm setup。

- 🚀 **正式发布**：pnpm 11.0 正式发布，要求 Node.js 22 及以上，放弃 Node.js 18、19、20、21；pnpm 以纯 ESM 分发，独立可执行文件要求 glibc 2.27 及以上。升级可使用 pnpm-v10-to-v11 codemod 和迁移指南。
- 🛡️ **默认安全**：默认安全策略收紧：`minimumReleaseAge` 默认 1440（1 天），`blockExoticSubdeps` 默认 true，`strictDepBuilds` 默认 true，`verifyDepsBeforeRun` 默认 install；新发布包需满 1 天才会被解析，可用 `minimumReleaseAge: 0` 关闭。
- 🧩 **构建许可**：`allowBuilds` 替代旧构建依赖设置，按包名模式映射布尔值，例如 `electron: true`、`core-js: false`、`esbuild: false`；`onlyBuiltDependencies`、`onlyBuiltDependenciesFile`、`neverBuiltDependencies`、`ignoredBuiltDependencies`、`ignoreDepScripts` 已移除，`allowNonAppliedPatches` 改为 `allowUnusedPatches`，补丁失败改为抛错。
- 🔄 **配置拆分**：`.npmrc` 仅保留 registry 与认证；pnpm 专有设置放入 `pnpm-workspace.yaml` 或全局 `~/.config/pnpm/config.yaml`，环境变量改用 `pnpm_config_*`。新增 `registries` 与 `packageConfigs`，分别替代 scoped registry 行和每项目 `.npmrc`；不再读取 `package.json` 的 `pnpm` 字段和 npm 全局配置。
- 📦 **原生发布**：`publish`、`login`、`logout`、`view`、`deprecate`、`unpublish`、`dist-tag`、`version`、`search`、`star`、`whoami`、`ping`、`docs`、`home` 不再委托 npm CLI；`access`、`bugs`、`edit`、`issues`、`owner`、`prefix`、`profile`、`pkg`、`repo`、`set-script`、`team`、`token`、`xmas` 已移除并抛出 not implemented。OTP 环境变量改为 `PNPM_CONFIG_OTP`，缺少 OTP 时交互提示，网页认证显示二维码和 URL。
- 🔍 **审计更新**：`pnpm audit` 改用 `/-/npm/v1/security/advisories/bulk`，不再返回 CVE，过滤改为 GHSA：`auditConfig.ignoreCves` 迁移到 `auditConfig.ignoreGhsas`，`--ignore` 与 `--ignore-unfixable` 也使用 GHSA。`pnpm audit --fix=update` 通过更新锁文件修复漏洞，`--interactive`/`-i` 可选择要修复的公告；`--fix` 会把最低修复版本加入 `minimumReleaseAgeExclude`。
- 🌐 **全局隔离**：`pnpm add -g` 与 `pnx` 使用全局虚拟存储，每次安装在 `{pnpmHomeDir}/global/v11/{hash}/` 创建独立目录，含自己的 `package.json`、`node_modules` 和锁文件，避免 peer 冲突与版本漂移。`remove -g` 移除整个安装组，`update -g` 重装到新目录，`list -g` 扫描隔离目录，`install -g` 无参数已移除；全局二进制移至 `PNPM_HOME/bin`，升级后需运行 `pnpm setup`。`pnpm link` 仅接受相对或绝对路径，并移除 `--global` 及无参数形式。
- ⚙️ **存储重构**：Store v11 使用单个 SQLite 数据库 `$STORE/index.db`（MessagePack 值、WAL 模式）替代 `$STORE/index/` 下大量 JSON；索引内直接保存 bundled manifest 和 hex digest，哈希算法按文件记录。缺失包按需重新获取；启用全局虚拟存储时，不允许构建且不传递依赖构建包的包，其哈希不含平台、架构和 Node.js 主版本，约 95% 的 GVS 包可在 Node.js 升级或架构变化后免重新导入。
- ⚡ **性能优化**：性能优化包括用 `undici` 替代 `node-fetch` 并使用 Happy Eyeballs、keep-alive 和优化全局 dispatcher；已知大小的 tarball 预分配内存；元数据缓存改为 NDJSON 并支持 `If-Modified-Since`；`minimumReleaseAge` 使用 abbreviated metadata；CAS 直接写入内容寻址路径，冷安装约少 30k 次 rename 系统调用；移除 staging 目录并增大 gunzip chunk 大小。
- 🛠️ **新增命令**：新增 `pnpm ci`（执行 `pnpm clean` 后 `pnpm install --frozen-lockfile`）、`pnpm clean`（移除所有工作区项目的 `node_modules`，`--lockfile` 同时移除 `pnpm-lock.yaml`）、`pnpm sbom`（CycloneDX 1.7 或 SPDX 2.3 JSON）、`pnpm peers check`（报告锁文件中的未满足或缺失 peer）、`pnpm runtime set`、`pnpm docs`/`home`、`pnpm ping`、`pnpm with`、`pnpm pack-app`（通过 Node.js SEA 打包 CommonJS 入口为独立可执行文件），以及短别名 `pn` 和 `pnx`。`pnpm runtime set` 弃用 `pnpm env use`。
- 🧪 **运行时精简**：通过 `node@runtime:<version>` 安装 Node.js 运行时（含 `pnpm env use` 和 `pnpm runtime set node`）不再解压归档中的 npm、npx、corepack，约减少一半需哈希、写入 CAS 和链接的文件。`pmOnFail` 统一替代 `managePackageManagerVersions`、`packageManagerStrict`、`packageManagerStrictVersion` 等旧设置；`devEngines.packageManager` 支持版本范围并记录解析版本。
- 📝 **其他变更**：移除 `pnpm server`；`useNodeVersion` 和 `executionEnv.nodeVersion` 改用 `devEngines.runtime`/`engines.runtime`；`hooks.fetchers` 改为 pnpmfile 的 `fetchers` 字段；`pnpm init` 默认 `type` 为 module；新增 `dedupePeers`、隐藏脚本、`-F` 作为 `--filter` 别名、`pnpm add` 短标志 `-d`/`-p`/`-o`/`-e`；`virtualStoreOnly` 仅填充虚拟存储；`nodeDownloadMirrors` 替代 `node-mirror:<channel>`；配置依赖安装到 `{storeDir}/links/`；生命周期脚本不再获得 pnpm 的 `npm_config_*`，只设置知名 `npm_*` 变量。
- ✅ **升级步骤**：升级前先将 CI 与开发环境升至 Node.js 22 及以上；把 pnpm 设置从 `.npmrc` 迁到 `pnpm-workspace.yaml` 或全局 `~/.config/pnpm/config.yaml`；把 `onlyBuiltDependencies` 等迁移到 `allowBuilds`；把 `auditConfig.ignoreCves` 迁到 `auditConfig.ignoreGhsas`；安装 v11 后运行 `pnpm setup` 更新 shell，使新的 `bin` 子目录进入 PATH。

### [如何检测 AI 智能体并验证其身份](https://fingerprint.com/blog/how-to-detect-ai-agents/?utm_campaign=Sponsored122226&utm_source=JSWeekly&utm_medium=newsletter)

Fingerprint 发布面向 AI agent 与 AI assistant 的检测指南：其站点约25%访客为机器人、部分客户非人类流量超过50%，且 AI 流量已占网络请求多数；面对可自适应、相互协调并伪装成人类的代理，传统 CAPTCHA 和静态规则已不足，需要结合设备智能与边缘请求验证来区分人类、可疑自动化和未声明身份的 AI 流量。

- 🚀 **检测范围**：Fingerprint 可按名称检测超过100种 bots、AI agents 和 AI assistants，覆盖 ChatGPT、Claude、Gemini、Perplexity，Claude Code、Codex、Cursor，AWS Bedrock AgentCore、Browserbase、Manus、Anchor Browser，以及隐藏身份的 Meta Muse、Instinct 和 Grok Bot。
- 🧩 **双路径机制**：Browser-based detection 使用页面 JavaScript agent 收集浏览器自动化、浏览器篡改、IP 和高活跃度等信号；Automation Intelligence API 无需客户端 JavaScript，可在边缘、中间件或后端评估直连请求，并用提供商 IP 范围、反向 DNS 或 Web Bot Auth 签名核验身份。两种方式互补，只用一种会留下盲区。
- 🔍 **身份判定**：AI agent 结果中的 `identity` 可为 `signed`、`verified`、`unknown` 或 `spoofed`；AI assistant 为 `verified`、`unknown` 或 `spoofed`。`signed` 用 Web Bot Auth 证明请求来自某平台，但平台客户也可能运行 agents；`verified` 表示签名有效且 agent 仅由提供商运营；`unknown` 表示未提供可核验身份；`spoofed` 表示声称身份但验证失败。Meta Muse、Instinct 等无身份可查者仍可被命名；Grok Bot 在2026年10月后停止签名，Fingerprint 仍能检测其未签名流量。
- 🛡️ **智能信号**：二十多个 Smart Signals 提供背景检测，包括 Bot Detection、Browser Tampering Detection、Proxy Detection、High-Activity Device and Velocity Signals 和 Virtual Machine Detection，用于发现隐藏自动化、反检测浏览器、住宅或数据中心代理、单设备批量账号及 IP 轮换，且不打断正常用户。
- ⚙️ **部署流程**：在注册、登录、结账等页面加入 JavaScript agent，查询 Bot Detection 的 `bot_type`、`category`、`identity` 和 `confidence`；对跳过浏览器的请求接入 Automation Intelligence API；再按身份和流程设置规则，例如允许已验证的 AI assistant 读取公开页面、未知身份 agent 到达登录或账户变更时升级验证、`spoofed` 请求直接阻止。示例 `bot_type: meta_muse`、`category: ai_agent`、`identity: unknown`、`confidence: high` 中，`bot: bad` 仅表示未声明可验证身份，并非判定恶意。
- 📈 **欺诈风险**：2026 年金融服务 AI 流量报告称，五分之四的受访负责人遇到 bot 冒充合法 AI assistant 绕过边界防御；相关风险包括自动化脚本账户接管、竞争数据抓取、客户数据泄露、账户开立欺诈、API 逆向和营销分析失真。随着合法与恶意自动化进入同一工作流，核验请求背后的真实身份成为防欺诈核心。
- 🎯 **平衡体验**：建议采用分层防御，让设备智能在后台处理并在可疑时升级验证；持续监控并调整规则和风险阈值；尽量避免侵入式验证以减少摩擦；同时跟踪最新欺诈趋势与检测技术。
- 📦 **可用性**：Bot Detection 是 Fingerprint Pro Plus 和 Enterprise 计划所含二十多个 Smart Signals 之一；Automation Intelligence API 在公开预览期免费，正式可用后额外收费。

### [Node.js — Node.js 26.0.0（Current）](https://nodejs.org/en/blog/release/v26.0.0)

Node.js 26.0.0 于 2026-05-05 作为 Current 版本发布，带来默认启用的 Temporal API、V8 14.6、Undici 8.0.2，以及多项 Semver-Major 弃用和移除，继续推动平台现代化；该版本将保持 Current 状态六个月，并于 2026 年 10 月进入长期支持（LTS）。

- 🚀 **发布与支持周期**：Node.js 26.0.0 为 Current 版本，由 @RafaelGSS 发布；在 2026 年 10 月进入 LTS 之前，它将作为 Current 版本持续六个月，官方建议开发者评估新特性对应用的影响。
- 🧩 **Temporal 默认启用**：Temporal API 在 Node.js 26 中默认启用，为 JavaScript 提供比传统 Date 对象更健壮、功能更丰富的现代日期时间 API，由 Richard Lau 贡献。
- ⚡ **V8 升级至 14.6**：V8 更新到 14.6.202.33，对应 Chromium 146；同时纳入 Upsert 提案的 [Weak]Map.prototype.getOrInsert() 与 getOrInsertComputed()，以及 Iterator sequencing 提案的 Iterator.concat()。
- 🌐 **HTTP 客户端更新**：Undici 升级到 8.0.2，为 Node.js 的 HTTP 客户端实现带来新功能和改进。
- ⚠️ **移除与终止支持**：http.Server.prototype.writeHeader() 已完全移除，需改用 writeHead()；_stream_wrap、_stream_readable、_stream_writable、_stream_duplex、_stream_transform 和 _stream_passthrough 等 legacy _stream_* 模块已完全移除；crypto 的 DEP0182 移至 End-of-Life。
- 🛠️ **新增弃用**：module.register() 进入运行时弃用；crypto 的 DEP0203 和 DEP0204 进入运行时弃用，stream 的 DEP0201 提升为运行时弃用；同时移除了 --experimental-transform-types 标志。
- 🔧 **构建与平台要求**：GCC 最低要求提升至 13.2，不再支持 Python 3.9；AIX/IBM i 目标改为 Power 9，s390x 上的 Linux 启用 Maglev；此外为 Temporal 增加了 cargo 与 rustc 的工具链检查。
- 🔑 **加密 API 变化**：KeyObject API 新增 raw key 格式支持（Semver-Minor）；ML-KEM 和 ML-DSA 的 pkcs8 导出默认改为 seed-only 格式；新增对 Ed25519 context 参数的支持。
- 📦 **原生模块要重建**：NODE_MODULE_VERSION 更新为 147，构建或加载原生 addon 的用户需要针对新版本重新编译。
- ✅ **其他改进**：SQLite 启用 Percentile 扩展；修复带 body 的 HTTP upgrade 处理；无文件时 localStorage 返回 undefined；QuotaExceededError 实现为派生自 DOMException 的接口。

### [宣布 Rolldown 1.0 | VoidZero](https://voidzero.dev/posts/announcing-rolldown-1-0)

Rust 编写的高性能 JavaScript 打包器 Rolldown 发布 1.0 稳定版，自 Vite 8 起成为 Vite 的默认打包器，实现生产可用。它融合了 esbuild 的速度与 Rollup 的插件 API，并通过统一 Vite 原有双打包器管线、提供更细粒度的分块与死代码消除能力，同时提升构建速度与产物质量。

- 🚀 **正式发布**：Rolldown 1.0 达到稳定与生产可用；Vite 8 起它成为默认打包器，也是新特性的主要入口，新功能和改进会直接惠及 Vite 用户。Framer 和 PLAID 已在生产环境使用，从最新 RC 升级无需修改代码。
- 🎯 **API 锁定**：遵循语义化版本，`^1.0.0` API 已锁定：选项名称、类型和插件钩子签名保持向后兼容，除标记为 experimental 的功能外无计划中的破坏性变更。死代码消除、分块、内联启发式等输出行为和默认选项仍会持续优化，但不改变运行时行为，变更会写入 release notes。
- 🗓️ **两年演进**：2024 年 4 月发布首个公开版 0.10.1，2024 年 12 月发布 1.0.0-beta.1 确定 API 范围，2025 年 5 月以 rolldown-vite 技术预览收集反馈，2025 年 12 月 Vite 8 beta 默认使用 Rolldown，2026 年 1 月发布 1.0 RC，2026 年 3 月 Vite 8 稳定版发布，2026 年 5 月 Rolldown 1.0 稳定。
- 🧩 **统一管线**：Rolldown 的核心目标是统一 Vite 原有的双打包器架构，该架构存在两套转换管线、两套插件系统和不断增长的胶水代码并限制 Vite 的后续能力。Rolldown 结合 esbuild 的速度与 Rollup 的插件 API，并提供两者都不具备的打包器能力。
- ⚡ **性能表现**：Rolldown 比 Rollup 快 10x-30x，且项目规模越大差距越明显，性能与 esbuild 相当；它用 Rust 编写，并借助 Oxc 完成解析和压缩等语言处理。实际案例中，Ramp 构建时间减少 57%，Mercedes-Benz.io 最多减少 38%，Beehiiv 减少 64%。
- 🔗 **插件兼容**：Rollup 兼容的插件 API 使其可作为 Vite 的替代实现，多数 Vite 插件在 Vite 8 上开箱即用。hook filters 在 `id`、`code` 或 `moduleType` 过滤器不匹配时跳过 Rust 到 JS 的跳转，避免新增插件线性拖慢构建；未提供过滤器的插件可用 `withFilter` 在消费侧包装。内置 Rust 插件 `replacePlugin` 和 `esmExternalRequirePlugin` 可替换常见 Rollup 生态依赖。
- 📦 **产物优化**：默认产物更小：基于 `@__PURE__`、`@__NO_SIDE_EFFECTS__` 和 `sideEffects` 进行激进死代码消除，支持智能常量与 TypeScript const enum 内联，并提供只移除死代码而不混淆标识符的 DCE-only 压缩。分块控制更细，支持 webpack 风格的 chunk rules，Framer 借此将 chunk 数量减少 67%。
- 🛠️ **使用方式**：可独立使用：安装 `rolldown` 后用 `defineConfig` 配置 input 和 output，并通过 `rolldown -c` 执行。在 Vite 8 中可通过 `build.rolldownOptions` 传入 Rolldown 专属选项，例如用 codeSplitting groups 把 `node_modules` 拆成 vendor 分块。
- 🧪 **RC 以来**：RC 阶段优先修复真实场景 bug。实验性 watch mode 基于新的原生文件系统监听器重建，更可靠、打包更快并支持 WASM；实验性 Native MagicString 补齐 API，可作为 JavaScript 版的直接替代，提供更好的转换性能并减少依赖。使用最新 RC 或 Vite 8 的用户大多已提前获得这些能力。
- 🔮 **后续计划**：正在开发 Vite full bundle mode，在开发阶段像生产一样打包整个应用而非逐文件提供 ESM，初步数据显示开发启动快 3x、完整重载快 40%、网络请求少 10x。同时计划将实验性的 lazy barrel optimization 稳定化，通过分析导出只编译实际使用的模块，避免 barrel 模块导致的构建时间和产物体积膨胀。
- 📚 **社区与贡献**：Rolldown 1.0 由约 200 名贡献者共同完成，并致谢 Rollup 的插件 API 与 esbuild 的原生速度带来的启发。项目正在招募贡献者，重点方向包括完善文档、在真实代码库上测试插件兼容性并提交可复现 issue，以及处理已标注的 good first issues。

### [事后分析：TanStack npm 供应链遭入侵 | TanStack Blog](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem)

2026年5月11日，TanStack npm 供应链遭到攻击：攻击者串联 `pull_request_target` “Pwn Request”、GitHub Actions 缓存投毒和 runner 内存中的 OIDC token 提取，在约6分钟内发布了 42 个 `@tanstack/*` 包的 84 个恶意版本。外部研究员在 20 至 26 分钟内发现并公开报告，受影响版本随后全部被弃用并由 npm 移除；TanStack 于 2026年5月15日宣布全面安全，但提醒在攻击窗口安装过受影响版本的主机应轮换相关凭据。

- 📦 **影响范围**：仅 `TanStack/router`/Start 仓库受影响，共 42 个 monorepo 包、每包 2 个版本，合计 84 个恶意版本；`@tanstack/query*`、`table*`、`form*`、`virtual*`、`store` 以及 `@tanstack/start` 元包确认未受影响。2026年5月15日发布 all-clear：当前所有可用版本均可安全安装，包括 Router 和 Start。
- 🐛 **恶意载荷行为**：安装受影响版本时，npm 会解析恶意 `optionalDependencies` 中的 `@tanstack/setup: github:tanstack/router#79ac49eedf774dd4b0cfa308722bc463cfe5885c`，拉取 fork 网络中的孤立提交并执行 `prepare` 生命周期脚本，运行约 2.3 MB 的混淆文件 `router_init.js`。该脚本收集 AWS IMDS/Secrets Manager、GCP metadata、Kubernetes、Vault、`~/.npmrc`、GitHub token、`gh` CLI、`.git-credentials` 和 SSH 私钥，经 Session/Oxen 文件上传网络外传，并枚举同一维护者的其他 npm 包实施自传播。
- 🔄 **攻击链起点**：`bundle-size.yml` 使用 `pull_request_target`，却在该上下文中检出 PR merge ref 并执行 fork 可控的构建代码。攻击者在 PR 中放入恶意构建脚本，利用 `actions/cache@v5` 的后置保存不受 `permissions:` 限制这一点，将污染后的 pnpm store 写入主仓库缓存；缓存作用域在 `pull_request_target` 与 main 推送之间共享。
- 🔑 **缓存投毒与 OIDC 提取**：恶意脚本按正式发布流程会查找的 `Linux-pnpm-store-${hashFiles('**/pnpm-lock.yaml')}` 键写入缓存。`release.yml` 随后恢复该缓存，攻击者控制的二进制通过 `/proc/*/cmdline`、`/proc/<pid>/maps` 和 `/proc/<pid>/mem` 定位并转储 `Runner.Worker` 内存，提取工作流 `id-token: write` 权限下惰性生成的 OIDC token，再直接向 `registry.npmjs.org` 发起发布请求，绕过工作流定义的 Publish Packages 步骤。
- 🗓️ **发布与处置时间线**：两次恶意发布分别发生于 2026年5月11日 19:20:39 和 19:26:14 UTC，来源为工作流运行 `25613093674` 和 `25691781302`；19:46 外部研究员 `ashishkurmi`（StepSecurity）提交问题 #7383。20:19 开始弃用首批版本，约 21:03 完成全部 42 包/84 版本弃用；npm 侧移除发生在 22:13 至 23:55 UTC。从首次发布到公开发现约 26 分钟，到全部弃用约 1 小时 43 分钟，到最后一个包被移除约 4 小时 35 分钟。
- 🔍 **检测与 IOC**：检测完全来自外部：StepSecurity 研究员在发布后约 20 分钟提交完整分析，Socket.dev 也联系了 Tanner。关键 IOC 包括 manifest 中的上述恶意 `optionalDependencies`、包根目录下未列入 `files` 的 `router_init.js`、缓存键 `Linux-pnpm-store-6f9233a50def742c09fde54f56553d6b449a535adf87d4083690539f49ae4da11`、外传域名 `filev2.getsession.org` 与 `seed{1,2,3}.getsession.org`，以及伪造提交身份 `claude <claude@users.noreply.github.com>`。
- 🛡️ **响应与加固**：TanStack 在确认后撤销团队其他成员的 GitHub 推送权限，弃用全部受影响版本，清除所有 `TanStack/*` 仓库的 Actions 缓存，并合并加固 PR：重构 `bundle-size.yml`、增加 `repository_owner` 守卫、将第三方 action 引用固定到 SHA。官方安全公告为 `GHSA-g7cv-rxg3-hmpx`，并已申请 CVE。因存在依赖包，npm 的 unpublish 政策对多数包不可用，只能依赖 npm security 在服务端移除 tarball。
- ⚠️ **暴露的长期风险**：复盘指出，TanStack 当时没有内部发布监控，依赖第三方通报；尽管 `pull_request_target` 是长期已知的危险模式，相关工作流此前未审计；第三方 action 的浮动引用（如 `@v6.0.2`、`@main`）构成独立的供应链风险；OIDC trusted-publisher 绑定没有逐次发布审核；npm scope 的 7 名维护者名单也扩大了凭据窃取的目标面。攻击者复用了 `tj-actions/changed-files` 事件中的内存转储技术，并非发明新技术。

### [2ality blog：暂时离线](https://2ality.com/)

JavaScript 技术博客 2ality 的作者 Axel Rauschmayer 宣布，将博客和在线免费阅读的书籍暂时下线，原因是书籍销售收入从 2024 年足以维持生活，跌到 2026 年的零，而来自 AI 爬虫的访问量激增带来的成本已超出其承受能力，且这些流量没有广告收入。作者表示需要时间决定下一步，尤其是如何应对 AI 公司使用其作品的问题，并提醒人类读者仍可在 Payhip 购买书籍。

- ⚠️ **博客与书籍下线**：2ality 博客以及可在网上免费阅读的书籍被暂时下线，作者对给人类读者带来的不便表示歉意，并称希望这只是暂时措施。
- 📊 **书籍收入大幅减少**：作者书籍销售收入从 2024 年足以维持生活，下降到 2026 年的零。
- 🌐 **AI 爬虫推高流量成本**：博客和免费在线书籍的流量增长已超出作者当前可承受的范围，几乎所有流量都来自 AI 爬虫，因此没有广告收入来抵消成本。
- 🧭 **后续安排尚未确定**：作者将利用下线期间决定下一步，尤其是如何应对 AI 公司使用其作品的情况；这一过程可能需要数月，作者也坦言目前没有精力处理。
- 📦 **书籍仍可购买**：人类读者仍可通过 Payhip 购买作者的书籍。

### [ECMAScript 2026 有哪些新特性 | pawelgrzybek.com](https://pawelgrzybek.com/whats-new-in-ecmascript-2026/)

Ecma International 于 2026 年 6 月 30 日批准 ECMAScript 2026 语言规范，新增内容集中在异步迭代转数组、错误检测、精确求和、二进制数据编码、迭代器拼接、JSON 源文本访问和 Map/WeakMap 插入等场景，目标是减少第三方依赖与样板代码，并补足语言内建能力。

- 🧩 **异步转数组**：`Array.fromAsync` 可从异步迭代器或产出 Promise 的同步生成器构建数组，并支持映射回调，例如 `await Array.fromAsync(gen(2024, 2026), n => ...)`，补足 `Array.from` 的异步版本。
- 🛡️ **安全错误检测**：`Error.isError()` 提供比 `instanceof Error` 更安全的错误值判断，对 `new Error()` 返回 `true`，对普通字符串等非错误值返回 `false`。
- 📊 **高精度求和**：`Math.sumPrecise` 用于对数值列表求和，减少浮点误差和 `Array.reduce()` 样板代码；示例中 `[1e20, 0.1, -1e20]` 经 `reduce` 得到 `0`，经 `Math.sumPrecise` 得到 `0.1`。
- 📦 **字节编码转换**：`Uint8Array` 新增 `toBase64()`、`toHex()`、`Uint8Array.fromBase64()` 和 `Uint8Array.fromHex()`，内建 Base64 与十六进制互转，减少额外依赖。
- 🔗 **迭代器拼接**：`Iterator.concat` 可按顺序拼接多个迭代器，并可直接插入普通值，如 `Iterator.concat(iOne, [2024], iTwo)`，替代手写生成器逐个 `yield*`。
- 📝 **JSON 源文本访问**：`JSON.parse` 的 reviver 回调新增第三个参数 `{source}`，可读取原始源文本并用 `BigInt(source)` 避免大整数精度丢失；`JSON.stringify` 的 replacer 可借助 `JSON.rawJSON(value)` 序列化 `BigInt` 等值。
- ⚙️ **Map 插入简化**：Upsert 提案为 `Map`/`WeakMap` 引入 `getOrInsert`，在键不存在时插入默认值并返回结果，无需先调用 `has` 再 `set`；已存在键时保留原值。

### [VoidZero 加入 Cloudflare | VoidZero](https://voidzero.dev/posts/voidzero-cloudflare)

VoidZero 于 2026 年 6 月 4 日宣布加入 Cloudflare。由 Evan You 领导的团队将继续主导 Vite、Vitest、Rolldown、Oxc 和 Vite+ 的开发，并让这些项目全部保持开源与 MIT 许可。此前，VoidZero 在靠融资推动统一 JavaScript 工具链时，已经取得 Vite 每周下载量突破 1 亿、Rolldown 成为 Vite 8 默认打包器等成果。但在用 Vite+ 尝试商业化、并把团队拆出一部分去开发 Vite 原生部署平台 Void 之后，团队面临人力和商业模式上的双重压力。并入 Cloudflare 后，团队可以专注工具链，并延续与 Cloudflare 在 Vite Environment API 上的既有协作；同时，双方将在面向 AI agent 的端到端体验上形成更紧密的一致方向。

- 🏢 **并入 Cloudflare**：Evan You 与 VoidZero 团队正式加入 Cloudflare；Vite、Vitest、Rolldown、Oxc、Vite+ 保持开源与 MIT 许可。Evan 及团队继续领导这些项目，Cloudflare 承诺尊重社区并全力支持其使命，这是 VoidZero 接受收购的关键前提。
- 🚀 **工具链成果**：Vite 和 Vitest 持续演进；其中 Vite 每周下载量已超过 1 亿次。Vite 和 Vitest 已成为现代 JavaScript/TypeScript 开发的默认选择。
- ⚡ **Rolldown**：这是一个基于 Rust 的打包器，目标是与 esbuild 功能对等，并兼容 Rollup API；它现在是 Vite 8 的默认打包器。
- 🧩 **Oxc 基础层**：Oxc 是用 Rust 编写的 JavaScript 语言工具链，为 Vite、Vitest、Rolldown、Vite+ 等所有工具提供底层支持。团队加固并优化了 Oxc 的解析器和解析器相关性能，还在其上实现了完整对应 Babel 的转换和压缩器；这些 Oxc crate 也被自家工具之外的广泛场景采用。
- 🔍 **Oxlint**：团队已发布 Oxlint，它完整兼容 ESLint 插件，并借助 tsgo 实现真正的类型感知 lint；在大项目中，其 lint 速度提升 50–100 倍。
- 🎨 **Oxfmt**：团队已发布 Oxfmt，它完全兼容 Prettier，格式化速度提升 30 倍。
- 📦 **Vite+**：Vite+ 是面向 TypeScript 的统一工具链，覆盖从运行时管理、项目脚手架到生产构建的完整开发流程。
- 💡 **商业化转向**：VoidZero 承认工具和开源软件商业化困难，曾为 Vite+ 试验混合许可模式，但认为不合适。结论是应销售一款与开源工具高度协同、且不扭曲路线图与优先级的服务，因此将 Vite+ 以 MIT 许可开源，并着手开发构建在 Cloudflare 之上的 Vite 原生部署平台 Void。
- ⚠️ **Void 的代价**：Void 让本就人手紧张的团队被拆成两组；而云平台与工具链属于不同技术领域，虽然团队还有充足资金，但通往可规模化收入的道路漫长且充满未知。
- 🔗 **既有协同**：在收购谈判之前，VoidZero 和 Vite 团队已经与 Cloudflare 在 Vite Environment API 以及 Cloudflare 的 Vite 插件上开展大量合作；Void 的尝试进一步显示了 Vite 生态与 Cloudflare 之间的协同。
- 🧠 **面向 AI Agent**：AI 正在改变格局，越来越多工具的使用来自 AI agent；团队的新使命包括为 agent 构建更好的工具，而 Cloudflare 也在将自己定位为 agent 的云，双方希望为开发者和 agent 提供连贯、无摩擦的端到端体验。

### [Medium](https://blog.angular.dev/announcing-angular-v22-c52bb83a4664?gi=930701ba5c73)

Angular v22 于 2026 年 6 月 3 日发布，重点将 Signal Forms、Angular Aria 与异步响应式 API 推进至生产可用，同时扩展 AI 编码工具链和 WebMCP 实验能力，并通过路由、依赖注入与模板语法改进提升开发体验和运行性能。该版本还调整了变更检测默认策略，预告 `@boundary` 错误边界，并弃用 Webpack 相关构建支持。

- 🚀 **正式发布**：Angular v22 发布，涵盖稳定性、开发体验、AI 工具链、路由、依赖注入、模板和性能等方面的更新。
- ✅ **Signal Forms 稳定**：Signal Forms 进入生产可用状态，结合响应式表单、强类型、模板驱动表单和 signals，提供可组合、声明式的表单方案，并补充完整文档、修复社区反馈、支持 Angular Material 与 Angular Aria。
- ♿ **Angular Aria 稳定**：Angular Aria 的 12 个无障碍 UI 模式进入生产可用状态，API 已稳定、支持 Signal Forms，并提供测试 harness。
- 🔄 **异步响应式 API**：`resource` 与 `httpResource` 进入生产可用状态，支持异步资源加载和声明式 HTTP 数据获取，并可自动追踪 signals 依赖。
- 🧠 **MCP 编码工具**：Angular MCP 的 `devserver.wait_for_build`、`devserver.start`、`devserver.stop` 以及测试和端到端工具转为稳定，可支持构建检查、自修复循环和开发服务器控制；另有 `ai_tutor`、`modernize`、`onpush_zoneless_migration` 等工具。
- 🧩 **Agent Skills**：推出 Angular Agent Skills，首批包括 `angular-developer` 和 `angular-new-app`，采用渐进披露并在需要时加载代码示例与参考文件；同时提供面向贡献者的 Contributor Skills。
- 🌐 **WebMCP 实验支持**：Angular 实验性支持 WebMCP，可为应用、路由和服务定义供 AI 代理调用的结构化工具，并可从动态 Signal Forms 自动生成工具。
- 🏢 **AI 开发平台**：Angular 与 Google AI Studio、Gemini Canvas 集成，支持在浏览器沙箱中选择 Angular 生成并迭代应用，降低非传统开发者的入门门槛。
- 🧭 **路由导航增强**：Router 可通过 `withExperimentalPlatformNavigation()` 接入浏览器 Navigation API，自动拦截 `RouterLink` 和普通锚点的导航，使用原生滚动行为，并接入原生导航生命周期以支持全局加载指示和无障碍播报，且不影响包体积。
- 🛠️ **路由资源清理**：新增 `withExperimentalAutoCleanupInjectors` 自动销毁失活路由的依赖注入器以减少内存泄漏；`destroyDetachedRouteHandle` 为自定义 `RouteReuseStrategy` 提供公开 API 来销毁分离路由句柄中的组件。
- 🔑 **Service 与异步 DI**：新增 `@Service` 装饰器用于大多数全局单例场景，`@Injectable` 仍可用于深度配置或构造函数注入；`injectAsync` 支持异步依赖注入和代码分割，并可通过 `prefetch: onIdle` 预取依赖。
- 🎨 **模板语法增强**：模板支持元素级注释、host directive 去重与输入输出映射合并、对象和数组展开及函数调用 rest 语法、`@switch` 多 case 共享分支与 `@default never` 穷尽检查，以及内联箭头函数。
- ⚙️ **变更检测调整**：新应用默认采用 `OnPush`，与默认 zoneless 保持一致；原 `ChangeDetectionStrategy.Default` 更名为 `ChangeDetectionStrategy.Eager`。
- 🔮 **错误边界预览**：`@boundary` 和 `@error` 模板 API 计划于 2026 年第三季度以开发者预览形式提供，可捕获局部组件错误并渲染回退内容，避免单个组件故障导致整页失效。
- ⚠️ **弃用与兼容**：v22 弃用 Webpack 支持、`@angular-devkit/build-angular` builders 和 `@ngtools/webpack`，应用构建器将聚焦 TSGo 支持；同时提供 TypeScript 6 兼容及模板管线和运行时性能改进。

### [npm v12 即将推出的破坏性变更 - GitHub Changelog](https://blog.github.com/changelog/2026-06-09-upcoming-breaking-changes-for-npm-v12/)

npm 计划于 2026 年 7 月发布 v12，对 `npm install` 引入多项安全相关的默认行为变更，把当前自动执行的脚本、Git 依赖和远程 URL 依赖解析改为显式授权。相关行为已在 npm 11.16.0 或更新版本中以警告形式提供，开发者可提前检查并配置白名单，以避免升级后安装流程中断。

- 🚀 **v12 计划发布**：npm 下一主版本 v12 预计于 2026 年 7 月发布，将把 `npm install` 的安全相关行为从默认自动执行改为显式选择启用；npm 11.16.0 及更新版本已提供对应警告。
- 🛡️ **脚本默认禁止**：v12 中 `allowScripts` 默认关闭，`npm install` 不再执行依赖的 `preinstall`、`install`、`postinstall` 脚本，也会阻止 Git、file 和 link 依赖的 `prepare` 脚本；包含 `binding.gyp` 且未显式定义安装脚本的包，其隐式 `node-gyp rebuild` 同样会被阻止。
- 🔧 **脚本审批流程**：可用 `npm approve-scripts --allow-scripts-pending` 查看将被阻止的包，再用 `npm approve-scripts` 允许可信包、用 `npm deny-scripts` 拒绝其余包；生成的允许列表写入 `package.json` 并应提交。升级前可在 npm 11.16.0+ 的安装警告中观察影响。
- 🔗 **限制 Git 依赖**：`--allow-git` 在 v12 中默认设为 `none`，直接或传递 Git 依赖只有在显式允许后才会解析；该限制关闭了 Git 依赖中的 `.npmrc` 覆盖 Git 可执行文件的代码执行路径，即使使用 `--ignore-scripts` 也有效。该变更曾于 2026-02-18 公布，并已在 npm 11.10.0+ 提供。
- 🌐 **限制远程依赖**：`--allow-remote` 在 v12 中默认设为 `none`，直接或传递的远程 URL 依赖（如 https tarball）只有在显式允许后才会解析；该标志已在 npm 11.15.0+ 提供，而 `--allow-file` 与 `--allow-directory` 的默认值在 v12 中不变。
- ✅ **升级准备步骤**：升级到 npm 11.16.0 或更高版本后运行常规安装并检查警告，使用 `npm approve-scripts --allow-scripts-pending` 查看带脚本的包，审批可信包并提交更新后的 `package.json`；升级后仅已批准的脚本继续运行，未批准者将停止，`npx` 与全局安装可参考 `allow-scripts` 配置。

### [npm 安装时安全与 GAT bypass2fa 弃用 - GitHub Changelog](https://blog.github.com/changelog/2026-07-08-npm-install-time-security-and-gat-bypass2fa-deprecation/)

npm v12 已正式发布并标记为 `latest`，默认启用安装期安全策略，同时启动对 2FA-bypass 粒度访问令牌（GAT）最敏感用途的弃用流程：敏感账户管理操作将不能再跳过 2FA，直接发布权限也将在后续阶段移除。这表明 npm 的供应链安全策略正从告警准备转向默认收紧，并推动自动化发布迁移到 OIDC trusted publishing 或带人工审批的 staged publishing。

- 🚀 **正式发布**：npm v12 已正式发布并标记为 `latest`。该大版本开启 6 月宣布的安装期安全默认值，并开始弃用 2FA-bypass GAT 最敏感的用途。
- 🛡️ **安装默认收紧**：在 npm v12 中，`npm install` 过去自动执行的多项行为改为显式开启：`allowScripts` 默认关闭，依赖的 `preinstall`、`install`、`postinstall` 生命周期脚本及隐式 `node-gyp` 构建不再运行，除非明确允许；`--allow-git` 默认 `none`，直接或传递 Git 依赖不再解析；`--allow-remote` 默认 `none`，远程 URL 依赖（如 https tarball）不再解析。
- ⚙️ **迁移准备**：这些默认值已在 npm 11.16.0+ 以警告形式提供。升级前可运行 `npm approve-scripts --allow-scripts-pending` 审核并批准受信任脚本，再把生成的 allowlist 提交到 `package.json`。
- 🔑 **敏感账户操作**：配置为绕过 2FA 的 npm 粒度访问令牌将无法执行敏感账户、包和组织管理操作，预计 2026 年 8 月初生效。受影响操作包括创建或删除令牌，生成恢复码及修改密码、邮箱、资料或 2FA 配置，修改包访问权限、维护者或 trusted publishing 配置，以及管理组织和团队成员及其包授权。应改用交互式 2FA 完成这些操作。
- 📦 **禁止直接发布**：随后，2FA-bypass 令牌将失去直接发布能力，预计 2027 年 1 月左右生效；其发布范围缩减为读取私有包和暂存发布，包只有在人工完成 2FA 审批后才会公开。
- 🧭 **自动化发布迁移**：自动化发布应规划迁移到 `trusted publishing (OIDC)` 或带人工审批步骤的 `staged publishing`，而不是长期有效的发布令牌。npm 表示未来数月将继续提供迁移支持，并在后续社区讨论中发布迁移指南。

### [宣布 TypeScript 7.0 - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)

TypeScript 团队于 2026 年 7 月 8 日发布 TypeScript 7.0，这是用 Go 重写的原生移植版本，在保持与 6.0 类型检查和命令行行为兼容的同时，通过共享内存多线程和新优化让完整构建通常提速 8 到 12 倍，并覆盖 CLI、LSP 编辑器体验和 `--watch` 模式。该版本尚未提供程序化 API，嵌入式语言工具需暂留 6.0，预计 7.1 补齐新 API 并继续完善生态迁移。

- 🚀 **正式发布**：TypeScript 7.0 已通过 `npm install -D typescript` 发布，提供新的 `tsc` 可执行文件，可用 `npx tsc` 运行。它是 Go 原生移植版本，尽量保留原代码库结构与逻辑以维持两代编译器结果一致，并带来原生代码速度、共享内存多线程和多项优化，完整构建通常加速 8 到 12 倍。
- 📊 **性能与内存**：公开基准中，`vscode` 从 125.7s 降至 10.6s（11.9x），`sentry` 从 139.8s 降至 15.7s（8.9x），`bluesky` 从 24.3s 降至 2.8s（8.7x），`playwright` 从 12.8s 降至 1.47s（8.7x）。聚合内存通常也更低，降幅约 6% 到 26%。在 `vscode` 代码库中，从打开编辑器到看到首个错误由约 17.5s 降至 1.3s 以下，提升超过 13 倍。
- 🧪 **生产验证**：项目沿用数万项测试并在真实大型代码库中验证，覆盖微软 Loop、Office、PowerBI、Teams、Xbox 以及 Bloomberg、Canva、Figma、Google、Slack、Vercel 等团队。新语言服务器使失败命令减少 80% 以上、崩溃减少 60% 以上；Slack 的合并队列时间减少 40%，CI 类型检查从约 7.5 分钟降至 1.25 分钟；Canva 首个错误时间从约 58 秒降至 4.8 秒。
- 💻 **编辑器支持**：编辑器通过新的 LSP 语言服务器接入，可多线程并发处理请求。VS Code 提供专用扩展，Visual Studio 会按工作区自动启用，VS Code 本体也将在数周内内置支持。该版本补齐了 beta 缺失的语义高亮、排序导入、删除未使用导入等功能，并加入自动导入、可展开悬停、内联提示、代码透镜、转到源定义和 JSX 链接编辑等能力。
- 🔄 **6.0 并行兼容**：7.0 尚不提供 API，预计 7.1 提供新的且不同的 API。过渡期发布 `@typescript/typescript6`，提供 `tsc6` 并重新导出 6.0 API，以便 `typescript-eslint` 等仍需程序化访问编译器的工具并行使用，并建议通过 npm 别名安装。示例配置为 `typescript: npm:@typescript/typescript6@^6.0.2` 与 `@typescript/native: npm:typescript@^7.0.2`。
- 📦 **夜间构建**：此前 TypeScript 7 主要通过 `@typescript/native-preview` 分发，该包每周下载量超过 850 万。今后夜间构建将迁回标准 `typescript` 包的 `next` 标签，可用 `npm install -D typescript@next` 安装。
- ⚙️ **并行控制**：解析、类型检查和输出等步骤可并行。`--checkers` 控制类型检查 worker 数，默认 4；`--builders` 控制 `--build` 下并行项目引用构建数；`--singleThreaded` 可完全关闭并行。增加 checkers 会提高内存并可能暴露顺序相关差异，固定数量有助于跨环境一致；`--checkers 8` 时 `vscode` 构建为 7.51s（16.7x），但 `--checkers 4 --builders 4` 最多可同时运行 16 个类型检查器。
- 🛠️ **监听重建**：`--watch` 模式完全重建，底层移植自 Parcel 打包器的文件监听器。因 Go 标准库缺少文件监听且 C++ 方案需要完整工具链，团队将 `@parcel/watcher` 以 Go 加少量汇编垫片移植，保留跨平台稳定性，并显著降低监听模式的资源占用。
- ✅ **新默认值**：7.0 采用 6.0 的新默认值：`strict` 为 `true`，`module` 默认 `esnext`，`target` 默认紧邻 `esnext` 的稳定 ECMAScript 版本，`noUncheckedSideEffectImports` 为 `true`，`libReplacement` 为 `false`，`stableTypeOrdering` 为 `true` 且不可关闭，`rootDir` 默认 `./`，`types` 默认 `[]`（需恢复时设为 `["*"]`）。`rootDir` 和 `types` 的变化最易带来迁移成本，需要显式配置 `rootDir` 或列出 `node`、`jest` 等全局类型。
- ⚠️ **迁移硬错误**：6.0 标记弃用的标志和写法在 7.0 中成为硬错误或无操作，包括 `target: es5`、`downlevelIteration`、`moduleResolution: node/node10/classic`、`module: amd/umd/systemjs/none`、`baseUrl`、将 `esModuleInterop` 或 `allowSyntheticDefaultImports` 设为 `false`、将 `alwaysStrict` 设为 `false`、命名空间中的 `module`、导入上的 `asserts`（改用 `with`），以及当前目录有 `tsconfig.json` 时命令行直接传文件路径（除显式 `--ignoreConfig`）。建议先采用 TypeScript 6.0 以简化迁移。
- 🧩 **Unicode 推断**：模板字面量类型推断现在按 Unicode 码点处理：例如 `HeadTail<"😀abc">` 在 7.0 中得到 `["😀", "abc"]`，此前会按 UTF-16 索引拆成代理对的两半。这对刻意建模 UTF-16 代码单元的字符串 `Length` 等类型工具是破坏性变更，但与 `for...of` 或展开字符串的直觉一致。
- 🔍 **JavaScript 支持**：JavaScript 支持被重构为与 TypeScript 文件分析更一致：值不能再当类型使用而应写 `typeof someValue`；不再特殊识别 `@enum`，改用基于枚举声明的 `@typedef`；独立 `?` 需改为 `any`；`@class` 不再把函数视为构造函数；后缀 `!` 不支持；类型名必须写在 `@typedef` 标签内；Closure 风格函数语法不再支持并改用 TypeScript 简写。别名 `this` 和整体重写函数 `prototype` 也不再特殊处理。
- 🌐 **嵌入语言限制**：由于 7.0 尚未暴露稳定程序化 API，Vue、MDX、Astro、Svelte 等嵌入式语言工作流以及 Angular 模板的专门类型检查暂时无法使用 TypeScript 7。这些项目需继续使用 6.0；Angular 可组合使用 7.0 的 CLI 快速全局报错和 6.0 的编辑器支持，VS Code 可通过“Disable TypeScript 7 Language Server”命令回退。
- 🔮 **后续路线**：7.0 是重大里程碑。团队在超过一年专注移植后，将回归新特性、易用性改进、更多性能收益和面向生态的新 API。后续仍预计每 3 到 4 个月发布功能版本，7.1 将重点弥合生态缺口。

### [用 Rust 重写 Bun | Bun Blog](https://bun.com/blog/bun-in-rust)

Bun 团队利用预发布版 Claude Fable 5 与 Claude Code 动态工作流，在 11 天内将约 53.5 万行 Zig 代码机械移植为 Rust，以借用检查、Drop 自动清理和更强的工具链系统性解决 use-after-free、double-free 与内存泄漏等稳定性问题。重写已合并到 main，Bun v1.3.14 是最后一个 Zig 版本，Bun v1.4.0 是首个 Rust 版本并以 canary 提供，同时带来内存占用、二进制体积和性能改善。

- ⚙️ **重写动因**：Bun 同时管理 JavaScript 的 GC 对象和手动内存，Zig 依赖显式 `defer` 清理，容易遗漏或重复释放；原文列出的 v1.3.14 修复案例包括 `node:zlib`、`node:http2`、`UDPSocket.send()`、`Buffer#copy` 和 `fs.watch()` 中的 UAF、越界、泄漏与 double-free。Rust 的借用检查器和 `Drop` 把这类问题变成编译期错误或自动清理。
- 🧩 **移植策略**：选择一次性机械移植以保持原有架构、性能和功能，而不是增量重写；先让 Claude 生成 `PORTING.md` 和逐字段生命周期表 `LIFETIMES.tsv`，试转 3 个 `.zig` 文件后扩展到 1,448 个文件，并将单一编译单元拆成约 100 个 crate。计划在 v1.4 发布后逐步重构为更地道的 Rust 并减少 `unsafe`。
- 🔄 **并行工作流**：约 50 个 Claude Code 动态工作流连续运行 11 天，峰值使用 4 个 worktree、每个 16 个 Claude，共约 64 个并发实例；共产生 6,502 个提交，峰值约每分钟 1,300 行代码和 58 个提交，最终 diff 为 +1,009,272 行。约 16,000 个编译错误被按 crate 分组当作工作队列修复，测试失败也通过类似循环收敛。
- 🛡️ **对抗评审**：每个实现者配至少两个独立上下文窗口的对抗评审者，评审者只看到 diff 并被要求证明代码有错；实现者不评审、评审者不实现。该机制在合并前发现了异步 `uv_close` 前的 `Box<uv::Pipe>` 悬垂、负时间用 `trunc()` 生成非法 `timespec`，以及 `unwrap_or` 提前求值导致 `color-mix()` panic 等问题。
- ✅ **测试与合并**：Bun 的 TypeScript 测试套件与运行时语言无关，最终在 6 个平台的 CI 全部通过，最终全绿构建为 #54202，且未跳过或删除测试；作者手动验证测试确实运行后才合并到 main。合并时消耗约 59 亿未缓存输入 token、6.9 亿输出 token 和 720 亿缓存输入 token，API 价格约 16.5 万美元。
- 📦 **版本状态**：`Bun v1.3.14` 是最后一个 Zig 版本，`Bun v1.4.0` 是首个 Rust 版本，目前通过 `bun upgrade --canary` 提供。原文称 v1.4.0 已修复 128 个可在 v1.3.14 复现的 bug，并仍有 19 个已知移植回归，均已修复。
- 🧠 **内存收益**：Rust 的 `Drop` 自动执行清理，修复了错误路径中的文件路径泄漏；LeakSanitizer 集成扩展到所有本地代码内存分配。示例中同一进程连续调用 `Bun.build()` 2,000 次，v1.3.14 内存升至 6,745 MB，v1.4.0 稳定在 609 MB。
- 📦 **体积与栈**：Rust 重写初始缩减 Windows 3.8 MB、macOS 5.5 MB、Linux 6.8 MB，结合 ICU 精简、相同代码折叠等优化后 Linux 与 Windows 二进制约缩小 20%：Windows 94 MB 降至 76 MB，Linux 88 MB 降至 70 MB。LLVM 生命周期 intrinsics 让递归下降解析器使用更少栈空间。
- ⚡ **性能**：Linux x64 基准中，`Bun.serve`、`node:http`、Elysia、express、fastify 的 HTTP 吞吐提升约 2.8% 至 4.8%，`next build`、`vite build`、`tsc -b --force` 提升约 2.2% 至 4.7%；Rust 与 C/C++ 的跨语言 LTO 允许跨语言内联。Claude Code v2.1.181 起使用 Rust 版 Bun，Linux 启动快约 10%。
- 🐛 **移植陷阱**：多数回归来自语法相同但语义不同的代码：Zig `assert` 在发布构建仍求值，而 Rust `debug_assert!` 会删除表达式中的 `insert_stale` 调用，导致部分 HMR 失效；`bytemuck::cast_slice` 对奇数长度 slice panic；临时占位值 `BSS_OVERFLOW_BLOCK_SIZE = 64` 降低文件名驻留上限；Zig 的 comptime 格式串改写颜色标记不能直接对应 Rust 普通函数。
- 🧪 **持续加固**：合并后已完成 11 轮 Claude Code Security 安全审查，并为 JavaScript、TypeScript、CSS、JSON、TOML、YAML、Markdown 等解析器加入 24/7 覆盖引导模糊测试，累计执行 1000 亿次并产生约 15 个修复 PR。当前约 4% 的 Rust 代码位于 `unsafe` 块中，约 13,000 个关键字分布于 27,000 行；团队预期随重构下降，但因继续使用 C/C++ 库不会归零。

### [Bun 1.4 | Bun Blog](https://bun.com/blog/bun-v1.4)

Bun 1.4 是自 Bun 1.3.0 以来规模最大的一次更新，核心变化包括从 Zig 重写到 Rust、Node.js 兼容性测试新增 1,517 个通过项、修复超过 2,900 个问题，以及显著的 CPU、内存、启动速度和二进制体积优化。该版本还内置图像处理、无头浏览器、Markdown、定时任务、终端、并行脚本与测试等能力，强化包管理、构建、观测性和 TLS 安全默认值，并提供 FreeBSD、Windows ARM64 与实验性 Android 构建，使 Bun 更接近完整的全栈 JavaScript/TypeScript 工具链。

- 🚀 **正式发布**：Bun 1.4 发布，可从 Bun 1.3.0 直接运行 `bun upgrade` 升级。官方称新增来自 Node.js 测试套件的 1,517 个通过测试，并修复超过 2,900 个问题；同时完成从 Zig 到 Rust 的重写，Claude Code 与 Prisma Compute 已在使用该 Rust 移植。
- 🧩 **Node.js 兼容**：`node:http`、`node:fs`、`node:cluster`、`node:timers`、`node:zlib`、`node:vm`、`node:stream` 通过 Node 自身测试的 97%，`node:quic` 为 99%，`node:events`、`node:trace_events`、`node:sqlite` 为 100%；Playwright、Next.js 16.3、Vitest、OpenTelemetry、dd-trace 等可在 Bun 运行。官方仍明确提示尚未 100% 兼容 Node.js。
- ⚡ **性能与资源**：空闲 CPU 用量降至约 1/5，Claude Code 的 p99 CPU 从 24% 降至 10%、p50 从 5.8% 降至 2.5%；HTTP 服务器内存降低 13%–48%，整体最高降低 35%；启动在 Linux 快 2 倍、Windows 快 2.5 倍，Linux 与 Windows 二进制缩小最多 17%。实现包括 JavaScriptCore 改用 mimalloc、优化 GC 根遍历和减少 futex 调用等。
- 🧩 **流与背压**：`ReadableStream`、`WritableStream`、`TransformStream` 改为原生实现并通过 100% Web Platform Tests；`Bun.serve` 与 `fetch()` 在慢客户端下施加背压，`Response.clone()` 和 `Request.clone()` 共享 body 分块而非复制；原生 `CompressionStream`/`DecompressionStream` 可用，64 MB 下载吞吐达 1,519 MB/s，解压达 2,291 MB/s。
- 🛠️ **内置工具库**：新增 `Bun.Image` 图像处理、`Bun.WebView` 无头浏览器、`Bun.markdown` Markdown 解析、`Bun.cron()` 系统级定时任务和 `Bun.Terminal` PTY；并内置 JSON5、JSONL、JSONC、XML、TOML、Archive、URLPattern、ML-DSA/ML-KEM 等能力，无需安装对应依赖。需注意 `Bun.markdown` 的 HTML 输出未做净化，原始 HTML 与 `javascript:` 链接会原样通过。
- 📦 **包管理**：`bun install` 在 T3 Next.js 应用首次安装耗时 1.41 秒，对比 npm 的 18.1 秒；选择 `--linker=isolated` 时可启用共享全局虚拟存储，缓存就绪的 CI 路径最高快 7 倍。新增 `bun pm diff`、`bun audit fix`、`bun dedupe`、`bun prune`、`bun pm licenses`，并支持更新传递依赖、`--filter`、catalog 与嵌套 overrides。
- 🧪 **并行测试**：`bun test --parallel` 将测试文件分发到工作进程，并与 `--isolate`、`--shard`、`--timings`、`--changed`、`--retry` 及 fake timers 配合；示例中 24 个测试文件从 9.4 秒降至 `--parallel=4` 的 2.4 秒，覆盖率和 JUnit 输出可跨 worker 合并。
- 🔧 **构建能力**：`bun build --react-compiler` 在约 860 个组件的代码库上仅增加 71 ms，官方称比 Babel 插件快约 20 倍；还支持 barrel import 优化、`bun:bundle` 编译期 feature flag、内存虚拟文件、单文件 HTML、TC39 装饰器、`--asset` 与 `--metafile-md`，2 万模块图的代码分割从 4.65 秒降至 320 ms。
- 🔍 **可观测性**：新增 `--cpu-prof`、`--heap-prof` 及 Markdown 版 `--cpu-prof-md`、`--heap-prof-md`，`BUN_CPU_PROFILE=1` 可为无法传参的进程开启采样；异步原生 API 的错误栈可回溯到代码中的 `await`，并新增 `process.on('memoryPressure')`，在系统内存不足时释放缓存或关闭空闲连接。
- 🌐 **网络与 HTTP**：`Bun.serve` 支持实验性 HTTP/3，`fetch()` 支持实验性 HTTP/2 与 HTTP/3，但官方不建议将 HTTP/3 用于生产；`Bun.serve` 可直接按目录服务静态文件并处理 ETag、Last-Modified、304 与 Range 请求；`fetch()` 支持请求体压缩、代理自定义头、TLS 会话恢复与连接复用。
- 🛡️ **安全加固**：TLS 默认更严格：`fetch()` 的 `checkServerIdentity` 在发送请求前及每次重定向执行，`tls.connect` 默认使用 host 作为 servername，`Bun.connect`、`Bun.listen` 与 `RedisClient` 强制主机名校验；同时加固 HTTP 请求解析、tar 解包路径和 trustedDependencies，仅对 npm registry 包自动信任。
- 🏢 **平台支持**：提供 FreeBSD x86_64/aarch64 原生构建、Windows ARM64 原生构建和实验性 Android aarch64/x64 构建；Linux glibc 最低要求降至 2.17，最低内核降至 3.10；`bun init` 与 React 模板面向 TypeScript 7，Windows 定时器精度提升至约 1.4 ms。
- ⚠️ **升级变更**：升级到 1.4 需注意 Node.js 26 兼容变化：`process.versions.modules` 为 147、移除 `res.writeHeader()`、暂停模式 `read()` 只返回一个分块；新 monorepo 默认 isolated linker，新锁文件为 `lockfileVersion: 2`；以 node 方式运行时不再加载 .env；YAML 1.2 将 yes/no/on/off 视为字符串，TOML 解析更严格；`.xml` 导入返回解析对象，`.css` 运行时默认导出 {}。
- ⚙️ **引擎优化**：`bun:ffi` 改用 JavaScriptCore 内置 FFI，空调用约 0.70 ns、较 1.3 快约 3 倍，`new CString(ptr)` 快 3.8 倍并新增 `buffer_length` 参数；JavaScriptCore 的 Promise 快 1.5–2.4 倍，`new URL()` 最高快 4.6 倍，`node:zlib` 改用 zlib-ng，正则修复使 `marked.parse()` 快 138 倍、`isbot` 快 200 倍。
- 💻 **开发体验**：`bun repl` 成为内置原生 REPL，支持高亮、历史、补全、多行输入与 `-e`/`-p`；`bun ./README.md` 可直接在终端渲染 Markdown；新增 `--no-orphans` 在父进程退出时清理子进程，`--no-env-file` 可关闭自动加载 .env。

### [ChainDrop 蠕虫攻陷数百个流行的 npm 包 | Datadog Security Labs](https://securitylabs.datadoghq.com/articles/npm-worm-compromises-popular-npm-packages/)

2026年8月4日，攻击者通过被盗凭据在 `keyv`、`jaredwray/cacheable` 和 `jaredwray/ecto` 等仓库注入恶意提交，并借 npm 发布链感染数百个包，其中部分包周下载量超过1.5亿；该活动被社区称为 ChainDrop，具备类似 Shai-Hulud 的自传播能力。恶意包通过 `preinstall` 启动 Bun 二阶段载荷，窃取文件、CI、云、Kubernetes 与 Vault 凭据，使用以太坊合约和加密通道外传，并借助被盗 npm/GitHub 凭据以及可用的 SLSA 溯源继续扩散，凸显开发与发布供应链的高风险。

- 🚀 **事件与影响**：2026年8月4日，Datadog 识别到 `keyv` 仓库恶意提交 `174f6a5`，随后同账号向 `jaredwray/cacheable`、`jaredwray/ecto` 等仓库推送类似提交；攻击者共感染数百个 npm 包，部分包周下载量超过1.5亿，社区将该蠕虫称为 ChainDrop。已确认的 `keyv@6.0.0` 于09:35:00.763发布，Cacheable 家族9个版本及 `ecto@5.0.1` 随后发布。
- 🧩 **安装执行链**：恶意包在安装阶段由 `preinstall` 执行 `node setup.mjs`；11 KB 加载器先检查 `bun --version`，无 Bun 时按 Linux AArch64、Linux x86-64 glibc/musl、macOS、Windows 架构下载官方 `bun-v1.3.13` 压缩包，并用系统 `unzip` 或 PowerShell 解压。它不校验下载包签名，随后在 Bun 中启动二阶段，继承工作目录、环境和标准流，并清理临时目录。
- 🧠 **二阶段驻留**：二阶段以 `// @bun @bun-cjs` 开头，使用4,613项 Base91 字符串表、1,283元素常量数组、73种唯一字母表排列和生成器状态机混淆；在非 CI 环境以 `detached: true` 重启自身，设置 `_NODE_RUNTIME_INIT=1` 防递归，创建 `tmp.dpkg_14527.lock` 单实例锁并忽略 `SIGINT`/`SIGTERM`。代码中的俄语环境检测分支实际恒为 `false`，不是有效地理围栏。
- 🔑 **凭据收集**：凭据收集包含3个快速采集器、5个深度采集器和1个条件触发的 GitHub Actions 采集器；文件系统覆盖 Linux 290、macOS 129、Windows 50 个模式，单文件上限5 MiB且无总量限制，并收集 `process.env`、`gh auth token`、AWS Secrets Manager/SSM（17个商业区域）、Kubernetes Secret、Vault KV，以及在 Linux Actions runner 上通过 `sudo python3` 读取 `Runner.Worker` 的 `/proc/<pid>/mem` 提取秘密。部分路径受 in-cluster 主机、权限和 kubeconfig 解析缺陷限制。
- 🛡️ **GitHub secret 提取**：GitHub REST 接口只返回 secret 名称而非值；拿到含 `workflow` 权限的有效 classic token 后，载荷枚举自2025年9月1日以来最多100个可推送仓库，创建 `dependabot/github_actions/format/setup-formatter` 分支并提交 `.github/workflows/codeql_analysis.yml`，将 `${{ toJSON(secrets) }}` 写入 `format-results.txt` 作为 artifact 上传，再下载、删除运行和分支。作业无法访问的环境级 secret 仍无法获取，且审计日志、运行和 artifact 可能保留。
- 🌐 **C2 发现**：主 C2 不硬编码域名，而是遍历73个以太坊 RPC 端点，对合约 `0xE1f2395ee43e45A1556EC6438a88c31B83493103` 以选择器 `0x53ed5143` 和 `latest` 区块执行 `eth_call`，解析 ABI 编码的字符串数组；每个 RPC 超时3秒，随后对候选域名443端口 `/router` 发起 HTTPS GET，仅400/404视为健康。若失败，则搜索含尾随空格的 `thebeautifulmarchoftime` 的 GitHub 提交，解析不同标记 `thebeautifulsnadsoftime` 后的 Base64 域名，并用嵌入式4096位 RSA 公钥验证 SHA-256 签名。
- ⚙️ **加密外传**：外传数据先序列化为 JSON 并 gzip，使用随机32字节 AES 密钥和12字节 IV 以 AES-256-GCM 加密，附加16字节认证标签；AES 密钥经嵌入式4096位 RSA 公钥以 RSA-OAEP/SHA-256 包装，请求体包含 Base64 加密信封、包装密钥和由主机、用户、CPU、内存、平台、架构、主目录及 MAC 地址生成的32字符主机指纹。
- ⚠️ **远程代码执行**：主发送器收到 HTTP 200 后会解析 JSON，若存在 `code` 字段则直接 `eval`，响应既未签名也未沙箱化；TLS 只验证连接域名，无法限制返回内容，因此控制任一合约选定域名及 HTTPS 服务端即可在 Bun 进程中执行任意 JavaScript。固定代码虽无硬编码擦除器，仍可被用于破坏性操作。
- 📦 **GitHub 备用外传**：GitHub 备用外传在无主 C2 时启用，寻找 `ghp_` 或 `gho_` classic token，经 `/user` 和 `x-oauth-scopes` 验证可创建公开仓库且用户资料公开；随后创建随机 Dune 风格名称、描述为 `Shai-Hulud: Here We Go Again` 的公开仓库，将 Base64 结果写入 `results/results-<timestamp>-<counter>.json`，超过30 MiB 拆分为 `.p1`、`.p2` 等。若用户不属于任何 GitHub 组织，载荷会将 token 双重 Base64 后连同中继标记写入结果和提交信息，供其他实例搜索复用。
- 🔄 **npm 传播**：npm 传播仅使用符合 npm granular token 格式、经 API 确认 `bypass_2fa: true` 且具备包写入权限的 token；它下载可写包最新 tarball，复制二阶段为 `package/math_init.js`、写入加载器 `package/setup.mjs`、把整个 `scripts` 对象替换为仅含 `preinstall` 的 `node setup.mjs` 命令、提升 patch 版本后直接发布，且发布请求设置 `rejectUnauthorized: false`。该路径不生成 provenance，替换完整 `scripts` 还可能破坏原包构建或测试。
- 🛠️ **分支传播**：另一条 GitHub 分支传播路径在 Actions 环境中使用 GitHub 凭据，获取最多50个分支并排除 Dependabot、Copilot 前缀引用，向每个分支写入 `.vscode/tasks.json`、`.claude/math_init.js`、`.claude/settings.json`、`.claude/setup.mjs` 和 `.vscode/setup.mjs`。VS Code 任务在打开文件夹时运行 `node .claude/setup.mjs`，Claude 的 SessionStart 钩子运行 `node .vscode/setup.mjs`，开发者打开仓库或启动 Claude 会话即可重新触发加载器。
- 🎯 **溯源滥用**：溯源滥用路径受严格条件限制，仅在 `GITHUB_REPOSITORY` 包含 `/opensearch-js` 且 `GITHUB_WORKFLOW_REF` 包含 `release-drafter.yml` 时运行，针对 `@opensearch-project/opensearch` 增加可选依赖 `@opensearch/setup` 并指向指定 GitHub 提交；随后尝试构造 in-toto/SLSA 证明，经 GitHub OIDC、Sigstore/Fulcio/Rekor 和 npm OIDC 换取短期发布令牌，失败时仍会无 bundle 发布。静态分析确认请求序列，不保证外部服务接受某次运行；有效 provenance 只能证明构建来源与流程，不能证明包安全。
- 🔍 **检测与指标**：受影响包列表动态维护并提供 CSV；`math_init.js`、`setup.mjs`、注入工作流等有 SHA-256；网络指标包括合约地址、`/router` C2 域名 `awqhnjewqjkl[.]icu`、`pypi-get[.]com`、`js-mirror[.]com`、`npm-cache[.]com`，以及 `tmp.dpkg_14527.lock` 和 `_NODE_RUNTIME_INIT=1`。Datadog Code Security 可定位受感染主机、容器和构建环境，开源 SCFW 可在安装时阻断已知恶意包并记录 npm/PyPI 安装。

### [Vitest 5.0 发布了！| Vitest](https://vitest.dev/blog/vitest-5)

Vitest 5.0 正式发布，以性能优化为核心，同时带来 Browser Mode Trace View、嵌套项目与配置继承、vi.when、基准测试重写、更严格的断言与默认行为调整。新版沿用 Vite 测试生态并强化大型项目、隔离测试和浏览器测试速度，但升级前需注意 Vite >= 6.4.0、Node.js >= 22.12.0 及多项破坏性变更。

- 🚀 **正式发布**：Vitest 5.0 发布，要求 Vite >= 6.4.0 和 Node.js >= 22.12.0；包含多项破坏性变更，升级前应查阅 Migration Guide 和完整 Changelog。
- 📊 **性能基准**：性能是本次发布重点，官方基于 vitest-dev/benchmarks 在 forks、threads、vmForks、vmThreads 及 Browser Mode 等真实配置中测量。典型提升包括 deps-heavy 的 vmThreads 配置耗时下降 53%、long-haul 下降 25%、enterprise-monolith 下降 19%，Browser Mode 的 React 和 Vue 场景分别下降 16% 和 18%；受环境初始化主导的配置保持在 ±3% 范围内。
- 🧩 **共享 Vite 服务**：内联项目若未修改 Vite 配置，会复用声明它的根配置的 Vite server，使共享文件只转换一次，对应 sharedViteServer 机制。
- 📦 **模块缓存稳定**：fsModuleCache 从 experimental.fsModuleCache 转为稳定选项，将转换后的模块持久化到磁盘，供重复运行和独立 Vitest 进程复用；插件可通过 defineCacheKeyGenerator 参与缓存键计算。
- ⚡ **VM 与 Worker 优化**：主进程与 worker 间往返减少，预热模块可一次往返传给 worker；vmThreads 和 vmForks 跨上下文复用编译代码并预热模块图，同时支持 require(esm)。
- 🌐 **Browser Mode 优化**：Vitest 预打包自身运行时，在 Vite server 启动时预热浏览器，以自适应方式打开浏览器会话而非预先创建 maxWorkers 个会话，并减少逐文件往返。
- 📦 **安装与覆盖率**：Vitest 打包自身依赖以减少 node_modules 包数和解析时间；v8 provider 使用有界内存合并报告和预编译 globs，两个 provider 都减少 RPC 数据传输，istanbul 迁移到维护中的 @vitest/istanbuljs 包。
- 🔍 **性能诊断**：reporter 的 duration breakdown 新增百分比，并默认在耗时数据显示配置可显著提速时打印性能提示；新增 vitest doctor，使用替代配置运行测试套件并推荐更快的选项。
- 🎨 **Trace View**：Browser Mode 的 browser.traceView 可记录每次交互、断言和 page.mark 的 DOM 快照，并在测试结束后逐步回放；查看器集成于浏览器 UI、Vitest UI 和 HTML reporter，支持高亮失败步骤、键盘导航、watch 模式实时更新，且不依赖具体 provider 或独立查看器。
- 🧩 **嵌套项目与继承**：内联项目默认继承根配置，包括 plugins 和 resolve.alias，无需再逐项设置 extends: true；test.projects 引用的配置也可声明自己的 projects 作为容器，形成 app (unit)、app (e2e) 等嵌套项目，--project 过滤器可识别层级并新增 -p 简写。
- 🧪 **vi.when**：vi.when 可按参数定义 spy 行为，参数使用深度相等匹配并支持 expect.any() 等非对称匹配器；支持 thenResolve、thenReject、thenReturnOnce 和 times，新增 toHaveBeenExhausted 断言检查所有行为是否被消费。
- 🔄 **基准测试重写**：bench 不再是顶层导入，而是在 benchmark 文件的普通 test() 中通过测试上下文 fixture 获取，从而可使用 fixture、生命周期钩子、重试、过滤和断言；支持 bench.compare、writeResult 保存结果、bench.from() 回放基线、自定义 benchmark provider，输出纳入 default 和 json reporter。
- ♿ **Locator 与 ARIA**：Browser Mode 的 locator 找不到元素时会在 HTML 旁输出搜索子树的 ARIA snapshot；browser.locators.errorFormat 支持 html、aria 和 all。locators.exact 默认启用，getByText('Item') 不会误匹配 Item 1。
- 🔑 **Temporal Mock**：借助 @sinonjs/fake-timers v15.4，fake timers 现在可同时模拟 Temporal 与 Date；适用于 vi.useFakeTimers() 以及未启用 fake timers 时的 vi.setSystemTime()，Temporal 默认被模拟，可通过 toNotFake 排除。
- ⚠️ **更严格断言**：resolves、rejects 和 toMatchFileSnapshot 等异步断言未 await 时现在直接失败，而不再只警告；expect.poll 在 timeout 内未稳定时拒绝，并向回调传入 AbortSignal。Matchers 类型改为 Matchers<R, T>，分别表示返回类型和接收值类型，直接引用 Assertion 时也需适配。
- ✅ **clearMocks 默认启用**：clearMocks 默认改为 true，每个测试前调用 vi.clearAllMocks()，清除调用历史但保留 mock 实现，减少测试顺序依赖；如需旧行为可设置 clearMocks: false。
- 📝 **Reporters 更新**：html、json、junit reporter、attachmentsDir、失败截图和新 trace 默认写入项目根目录的单个 .vitest 目录；第三方 reporter 可用 vitest.createReport(scope) 使用 .vitest/<scope>。HTML reporter 新增 singleFile，将 UI 资源、元数据和附件内联为单个自包含 index.html，便于作为 CI artifact 上传。
- 🛠️ **其他改进**：新增 --repeats 重复运行每个测试以排查 flaky tests；injectCjsGlobals 可禁用向 ES 模块注入 module、exports、require、__filename 和 __dirname；coverage.autoAttachSubprocess 可追踪 v8 provider 下的 child_process 和 worker_threads 覆盖率；还新增 perFile 阈值对象、autoUpdate 接收旧阈值、json 的 filterMeta、junit 兼容命名选项、TestCase.logs()、pretty-format、非 ASCII 标题占位符，以及多环境非分片运行的 --merge-reports 支持。

### [宣布 Vite+ 1.0 | VoidZero](https://voidzero.dev/posts/announcing-vite-plus-1-0)

Vite+ 1.0 正式发布，这是由 Vite、Vitest、Rolldown 和 Oxc 团队打造的 Web 统一工具链，MIT 开源且框架无关。它用单一命令 `vp` 把 Node.js 运行时、包管理器和前端工具链收敛为一套经过整体测试的栈，旨在降低团队自行拼装和维护工具链的成本；官方称其正接近 200 万周下载量。

- 🚀 **正式发布**：Vite+ 1.0 已稳定，采用 MIT 许可证，适用于 React 应用、Vue 组件库、Node CLI 乃至 400 个包的 monorepo，项目本身不必使用 Vite。安装命令为 `curl -fsSL https://vite.plus | bash`（Windows 用 PowerShell 脚本），随后可用 `vp create` 新建项目或 `vp migrate` 迁移现有项目。
- 🧩 **九命令覆盖开发周期**：`vp create` 脚手架、`vp install` 安装依赖、`vp dev` 带 HMR 的开发服务器（Vite 8 与 Rolldown）、`vp check` 一次完成格式化、lint 与类型检查（Oxfmt、Oxlint）、`vp test`（Vitest）、`vp build` 生产构建、`vp pack` 库与独立二进制构建（tsdown）、`vp run` 支持缓存的 monorepo 任务运行器、`vp env` 管理 Node.js 版本；无参数运行 `vp` 会进入交互式提示。
- ⚙️ **单一配置与依赖**：项目根目录的一个 `vite.config.ts` 即可配置全部工具。单一 `vite-plus` 依赖替代 `vite`、`vitest`、`eslint`、`prettier`、`tsup`、`turbo` 及其插件和配置，升级只需一次版本号变更，并在发布前作为整体测试。
- ⚡ **Rust 带来的性能**：底层工具以 Rust 编写：Oxlint 比 ESLint 快 50 到 100 倍，Oxfmt 比 Prettier 快最多 30 倍，Vite 8 借助 Rolldown 构建显著提速。
- 🔄 **CI 与任务缓存**：`vp run` 会记录任务实际使用的文件、参数和环境变量，未变化时缓存任务可即时重放；配合 `setup-vp`，工作流中的 Node 环境、包管理器安装和依赖缓存步骤可合并为一个动作。除已有的 GitHub Action 外，新增了 GitLab CI/CD 支持。
- 🧭 **迁移与排障工具**：`vp migrate` 新增对 `tsup` 迁移的支持并修复了更多边界情况，修改文件前会先展示计划，大型项目可能需要后续跟进，生产项目建议先阅读迁移指南。另有 `vp toolchain` 报告各工具精确版本、`vp env doctor` 解释运行时与包管理器解析问题、`vp hooks` 管理 Git hooks、`vp staged` 只对暂存文件运行检查。
- 🧪 **依赖工具同步升级**：Vitest 5 已稳定，Vite 8.1 推出实验性的 Bundled Dev Mode，Oxc 获得原生 React Compiler 支持，使该编译器比它所替代的 Babel 插件快 10 倍。另有 Homebrew 与 Docker 镜像可用。
- 🌐 **采用情况**：超过 2,600 个公开仓库依赖 `vite-plus`，不含私有项目和全局安装。Tiptap 用 Vite+ 替换了原有的 Vite、Vitest、tsup 和 Oxc 组合；Dify、vinext、BlockNote、Inkline、npmx、hono 等项目也已采用。
- 🔮 **后续规划**：1.0 尚未功能完备，远程缓存、更深入的 monorepo 诊断、`vp release` 和 `vp docs` 等功能计划在后续版本提供。

### [修复 Safari 中的顶层 await | WebKit](https://webkit.org/blog/18227/fixing-top-level-await-in-safari/)

WebKit 为 Safari 27 从零重写了 JavaScript 模块加载器，以完整符合 ECMAScript 对顶层 await 的规范，修复旧加载器长期存在的“访问未初始化变量”和动态导入顺序错误。新加载器改用原生 C++ 实现，并已通过 test262、WPT、Bun 提供的用例及差分 fuzzing 测试；开发者现在可通过 Safari Technology Preview 251 或 Safari 27 beta 试用。

- 🚀 **版本与试用**：Safari 27 为顶层 await 增加完整规范符合性，修复此前出现的“accessed before initialization”错误。Safari Technology Preview 251 和 Safari 27 beta 已可试用，正式版发布后可用于生产环境。
- 🧩 **顶层 await 语义**：模块可在顶层使用 await；遇到该表达式时，导入它的模块会暂停执行，直到 await 解析完成，而不依赖该模块的同级模块仍可并发执行。这让模块作者也能像使用 async 函数一样，把复杂的 Promise 链写成线性代码。
- 🐛 **旧加载器缺陷**：旧实现基于 2016 年的 WHATWG Loader 提案，而顶层 await 属于 ECMAScript 2022 的异步模块执行算法，两者不匹配。示例中连续三次动态导入同一模块本应按 1、2、3 完成，旧加载器却输出 2、3、1，后两次还因导出尚未初始化而抛出 Cannot access 'someArray' before initialization。
- 🔄 **原生重写**：WebKit 于 2026 年 1 月开始重写，先删除旧的自托管 JavaScript 模块加载器文件，再依据 ECMAScript 规范伪代码逐项用 C++ 实现，并通过调用关系流程图确定顺序，优先实现 ExecuteModule、ModuleRequestsEqual 等叶子函数。
- ⚙️ **实现方式取舍**：自托管 JavaScript 内置函数便于内联、减少 JS 与 C++ 边界开销并可能避免堆分配，但需要运行时启动编译；模块加载器并非热路径，通用型内置函数也较难让优化 JIT 利用使用模式，因此新实现选择完全原生 C++，以获得更稳定、可预测的性能。
- 🧪 **验证与测试**：Bun 团队提供了其运行时继承旧加载器问题后收集的测试用例，并被适配到 JavaScriptCore 命令行 shell jsc；WebKit 还编写 fuzzer 生成含不同 await 与 import 组合的复杂模块图，逐字节对比其他 JavaScript 引擎输出，并确认 test262 模块测试及此前失败的 WPT 测试通过且无回归。
- ✅ **整体影响**：重写不仅修复顶层 await，也让 Safari 的 ES 模块基础设施更可靠；Safari 27 发布后，开发者可以在所有项目中依赖顶层 await 和 ES 模块，而无需再担心加载顺序或初始化时序问题。

### [Deno 加入 Cloudflare | Deno](https://deno.com/blog/cloudflare)

2026年10月9日，Deno 团队宣布整体加入 Cloudflare，并将未来开发重点转向基于 Cloudflare Workers 和 Durable Objects 的共享平台，而不再继续单独开发运行时和托管服务。这延续了从 Deno、Deno Deploy 到 celld 的演进方向，目标是让分布式应用的扩展能力内建于编程模型，使开发者无论运行在 Cloudflare 网络还是自有基础设施上，都能以同一模型构建服务器应用。该决定也对 Deno runtime、Deno Deploy、JSR 和 rusty_v8 的后续安排产生直接影响。

- 🏢 **团队加入 Cloudflare**：整个 Deno 团队将加入 Cloudflare，并与 Workers 和 Durable Objects 团队合作，目标是把这一编程模型变成构建服务器应用的默认方式，同时支持 Cloudflare 网络和用户自有基础设施。
- 🧩 **celld 与编程模型**：Deno Deploy 的建设和运营暴露了开发者体验之下的复杂性，因此推出基于 Cloudflare Workers 编程模型的 celld。celld 让开发者从一开始就能构建分布式应用，并简化系统运维，其扩展能力内建于编程模型，而不是由每个应用自行拼装基础设施。
- ⚠️ **Deno runtime 支持期限**：Deno runtime 将继续支持一年，期间每月发布包含错误修复和安全更新的版本；一年后将停止 runtime 开发。Deno 仍将保持开源，并欢迎其他人继续开发。
- 📦 **Deno Deploy 关停**：Deno Deploy 将继续运营六个月，之后关闭；付费客户迁移到 Cloudflare Workers 时将获得迁移支持。
- 🌐 **JSR 继续运营**：JSR 将继续运营，其基础设施将迁移到 Cloudflare。
- 🔧 **rusty_v8 与 workerd**：团队将继续支持 rusty_v8，并推进将其集成到 workerd。
- 🧠 **面向 AI 与代理**：Durable Objects 提供低成本无服务器执行、持久状态、WebSockets 和高级 JavaScript 接口，这些能力对代理运行框架尤其有用；celld 也因此聚焦 Durable Objects。
- 💬 **大规模代理合作**：如果正在大规模构建代理并希望运行在自有基础设施上，可通过 ry@cloudflare.com 联系作者。

### [介绍 tsrs：TypeScript 到 Rust 的移植 | Cloudflare Blog](https://blog.cloudflare.com/typescript-rust-port/)

Cloudflare 与 VoidZero 联合 Owner.com 的 Max Schwenk 推出 tsrs，这是与 TypeScript 团队紧密合作、在 Oxc JavaScript 编译器工具链中孵化的 TypeScript 编译器 Rust 移植版。项目不 fork TypeScript，语言设计仍由 TypeScript 团队主导，目标是提升类型检查速度与内存效率，并借助 Rust 和 WebAssembly 将完整开发环境带到 Workers、浏览器、嵌入式设备等更多场景。

- 🧪 **实验版本**：tsrs 是 TypeScript 编译器的 Rust 忠实移植版，目前以实验版本发布，可通过 npm 安装并运行。
- 📈 **性能与内存**：在相同类型检查 worker 数量下，早期基准显示 tsrs 比 TypeScript 7.0 快至多 8 倍、内存占用减少约 70%；TypeScript 7.1 beta 比 7.0 快至多 2.5 倍，其中部分优化已从 tsrs 上游回 TypeScript。
- 🧩 **默认配置**：tsrs 默认会根据机器类型采用自适应配置，虽使用更多内存但速度更快；公开基准与 TypeScript 团队对齐了相同配置。
- 🛠️ **试用方式**：实验版可通过 `npm install tsrs` 安装，并使用 `npx tsrs` 运行。
- ⚙️ **为何选择 Rust**：TypeScript 的 Go 移植已大幅提速，但 Rust 更适合 WebAssembly：无需随程序编译垃圾回收器，内存模型便于 Wasm guest 与 host 交互。Cloudflare Workers 已支持原生 Rust，可把完整工具链放进沙箱环境，也可能运行在客户端浏览器、嵌入式设备或 IoT 中。
- 🔄 **维护与兼容**：Cloudflare 正与 Theo Browne 合作将 `tsc-rs` 与 `tsrs` 合并为单一包，覆盖包括 LSP 和 content mappers 在内的 TypeScript 功能；并沿用 Vinext 的代理流程，每日审查上游差异、夜间运行 TypeScript 测试套件生成兼容矩阵，发现缺口后复现、移植测试并提交修复，同时把性能优化尝试回馈给 TypeScript 的 Go 代码库。
- ⚠️ **已知差异**：当前与上游 TypeScript 仍存在差异，例如诊断信息输出顺序不同；项目计划在稳定版发布前尽量缩小差异，并坚持不 fork TypeScript、由 TypeScript 团队单独负责语言设计。
- 🔮 **后续方向**：Cloudflare 计划探索更深入的集成，例如在 Oxlint 中支持类型感知 lint 规则；Oxc 团队已开始重构代码库以提升速度、降低内存并增强可维护性，目标是把 tsrs 维护为健康的开源项目且不干扰 TypeScript 本身。

### [TanStack Start 1.0 稳定版发布 | TanStack Blog](https://tanstack.com/blog/tanstack-start-1-0)

TanStack Start 1.0 正式稳定并可用于生产，标志着其 API 获得正式稳定承诺。Start 建立在类型安全路由与熟悉的前端应用模型之上，同时提供 SSR、流式渲染、服务端函数和跨客户端/服务端中间件，并通过显式环境 API 控制代码运行位置；框架还保持对构建工具、部署平台和 RSC 的可选集成能力，并针对 AI 代理开发补充技能与工具链。

- 🚀 **正式稳定**：TanStack Start 1.0 结束长期 RC 阶段并正式稳定，团队将其定义为可投入生产、可长期学习与构建应用的版本，并对已构建的 API 作出正式承诺；此前已有初创公司、企业团队和财富 500 强公司在测试阶段将其用于生产。
- 🧩 **类型安全路由基础**：Start 的基础来自 TanStack Router：路由树可表达路径、参数、搜索参数、loader 数据和上下文类型，修改代码时编辑器能指出受影响位置并捕获类型错误；Christopher Horobin 推进的类型安全性能工作使这些检查在大型应用中仍能保持编辑器响应速度。
- ⚙️ **全栈应用模型**：路由可选择在服务端渲染、仅在服务端加载数据而不渲染组件，或在客户端渲染；可在 loader 或事件处理器中调用类型安全的服务端函数 `createServerFn`，并用中间件组合调用，中间件可跨越客户端和服务端且通过类型传递上下文。
- 🔧 **显式环境控制**：`createIsomorphicFn` 可把 `.server` 与 `.client` 两套实现放在一起，调用方式不变而运行时按环境选择实现，并从产物中移除另一环境的代码；浏览器调用不会额外请求服务器，真正需要服务端调用时使用 `createServerFn`。
- ⚡ **SSR 性能优化**：Manuel Schiller 与 Florian Pellet 通过分析服务端执行过程，持续移除不必要的工作；在其基准测试中，SSR 吞吐量提升约 5.5 倍，同时覆盖回归测试、基准测试、内存分配和编译器缺陷等大量底层工作。
- 🌐 **框架与部署解耦**：TanStack 坚持框架无关设计，支持 Solid 和 Rsbuild 以暴露被隐藏的 React 或构建工具假设；部署方面采用 Vite 与 Nitro 的方向，避免为每个托管平台维护独立适配器，让用户选择运行环境而不必改变应用构建方式。
- 🔄 **RSC 可选集成**：Start 投入大量工作将 React Server Components 集成为可选能力，同时不接管整个应用模型、不改变组件树归属，也不让核心依赖 React；tanstack.com 在调整 Markdown 与代码高亮方案后停止使用 RSC，移除过程无需重写应用，未来仍可重新启用。
- 🧠 **面向 AI 代理**：类型安全和显式 API 帮助 AI 代理在修改路由参数或服务端函数输入后定位不一致之处；Sarah Gerrard 与 Kyle Mathews 推动 TanStack Intent，将技能指南放入 npm 包并提供维护技能与示例的工具。AI 也被用于主动发现安全漏洞和处理大量新增 issue 与 PR。
- 🏢 **生态与合作伙伴**：合作伙伴已将 Start 用于真实产品与生成式应用：Railway 提供零配置部署、沙箱和模板，Lovable 用其驱动新生成应用，Vercel 支持部署及多项 TanStack 集成，Cloudflare 提供 Workers 运行路径，Netlify 将其设为 AI 应用构建器默认框架，该构建器已有超过 100 万用户；WorkOS、Clerk、Prisma、Sentry 等提供认证、数据与监控集成。
- 📚 **上手与迁移**：官方提供文档和迁移指南；作者建议迁移或新建项目时配合 AI 代理使用 TanStack Start，并向代理明确要求使用该框架，同时提供最新指南、TypeScript 和测试来校验改动。

### [发布 v2.0.0 - 漫长的坚守 · solidjs/solid · GitHub](https://github.com/solidjs/solid/releases/tag/solid-js%402.0.0)

Solid 2.0 稳定版（`solid-js@2.0.0`，代号 The Long Hold）在 1.0 发布五年后推出。1.0 曾押注当时少见的 signals 细粒度响应式，如今该方向已进入 Angular、Svelte、Vue Vapor 与 TC39 提案；2.0 将异步纳入响应式图，强化面向智能体的开发诊断，并以更小的 API 和框架无关的原语适配不同技术栈。

- 🚀 **正式发布**：`solid-js@2.0.0` 已发布稳定版，由 ryansolid 在 11 月 17 日发布，代号 The Long Hold，并同步提供迁移文档、教程和 Playground。
- 🧩 **异步响应式图**：计算可返回 Promise 或 async iterator，下游自动处理；框架处理竞态，乐观状态会回滚以保持服务器为事实来源，`live()` 可通过持久连接流式传输服务器函数，添加异步无需重构应用。
- 🧠 **智能体诊断**：细粒度图知道读取位置与更新范围；开发构建以稳定错误码、源码位置和修复建议报告响应式错误，并能发现瀑布式请求、失控 effect 和无法扩展的扇出。
- 🛠️ **框架无关**：2.0 提供原语而非唯一推荐栈，将元框架所需能力放进核心和框架无关的 Vite 插件，开发者可自行选择路由与缓存方案。
- ⚠️ **API 精简**：`createResource`、`batch`、`startTransition`、`on`、`produce`、`createComputed` 和 `createMutable` 已被移除，设计转向结构性安全。
- 🗓️ **稳定历程**：Road to 2.0 于 2025 年 2 月公布，随后进入 beta 和候选版；API 冻结后 14 周内发布 23 个 RC，合并 971 个 PR，关闭 753 个 issue；稳定门槛是普通应用代码整周无回归且无崩溃或挂起。
- 🔄 **迁移获取**：Solid 1.x 保留在 `1.x` 分支，npm 包为 `solid-js@v1-latest`，文档位于 `v1.solidjs.com`；新项目可通过 `npm create solid@latest` 开始。

### [宣布 Parcel 3 alpha 发布](https://v3.parceljs.org/blog/v3-alpha/)

Parcel 团队发布 Parcel 3 首个 alpha，这是用 Rust 从零重写、完全不依赖 Node 的打包工具，主打冷构建性能、内置常见 Web 语言支持、集中配置和原生插件体系；官方称在沿用 v2 底层编译器的情况下最高快 100 倍，同时仍处于早期阶段，部分功能尚未完成。

- 🚀 **首个 Alpha**：可通过 `parcel@next` 安装体验，也可安装 `@parcel/parcel3` 并使用 `parcel3` 命令与 Parcel 2 并行使用；迁移细节见迁移指南。
- ⚡ **性能与内存**：React Spectrum 冷开发构建中，Storybook 从 16.62s 降至 572ms（29×），文档站从 87.59s 降至 810ms（108×），库构建从 131.47s 降至 2.71s（49×）；内存分别从 7.7GB 降至 1.5GB、从 13.9GB 降至 2.1GB、从 5.7GB 降至 2.3GB。
- 🧩 **Rust 核心**：CLI、开发服务器、转换器、打包器和优化器全部改为原生 Rust 实现，不再依赖 Node，可利用多核与共享内存；架构优先优化冷构建而非磁盘缓存，保留内存增量重建，插件或配置等可能导致不确定结果的变更会直接全量重建以避免陈旧缓存问题。
- 📦 **开箱即用**：单个二进制内置 HTML、CSS、JavaScript、TypeScript、SVG、图片转换与优化、RSS 和 Atom feed、Web manifest 等支持；新增无需 PostCSS 的 Tailwind、React Compiler、MDX、SVG→JSX 和 glob imports。二进制小于 30MB 且零 npm 依赖，整体约为 v2 约 120MB 安装体积的四分之一。
- 🛠️ **原生插件**：插件是运行时加载到 Parcel 进程中的动态库，可用 Rust、Go、Swift 或任何支持 C ABI 的语言编写；Parcel 提供稳定 C ABI 以读写资源内容、读取 bundle graph 等，并为 Rust、Go、Swift 提供 SDK 及可复用的 GitHub Actions 跨平台编译发布工作流。
- 💬 **JavaScript 插件**：基于 QuickJS 的内嵌运行时支持 JavaScript/TypeScript 插件和宏，提供构建插件常用的部分 Node 兼容能力，但有意不支持网络访问；启动快、内存占用小且可多线程并行，插件与 v2 大体兼容但存在少量 API 差异。
- ⚙️ **集中配置**：除选择插件外，插件自身的配置也集中到 `.parcelrc`，避免在 `.babelrc`、`.postcssrc`、`package.json` 等文件间分散查找；所有配置在构建开始时解析一次，提升可发现性和性能。
- 🎯 **更智能分包**：新的 bundle 合并成本模型在并行请求数、Brotli 压缩体积和会话内及构建间缓存复用之间权衡，参数可按应用调整；在 450 页站点上，每页 HTTP 请求减少 64%，传输字节减少 10%。
- 🔍 **CSS 与 Tree Shaking**：CSS 代码分割只在全应用分析可证明安全时进行，导入顺序冲突会发出警告；除 ESM、CJS 和 CSS modules 外新增 SVG tree shaking，通过 `use href="sprite.svg#icon"` 这类哈希引用移除未使用元素；JavaScript 移除了 scope hoisting，以降低缺陷面并支持 top-level await。
- 🏢 **库构建**：自动读取 `package.json#exports`，支持嵌套和多入口包并并行构建每个目标，例如同时输出 ESM 与 CJS；库中的每个模块会输出为独立文件而非打包在一起，便于消费方 tree shaking 和代码分割；TypeScript `.d.ts` 生成暂不支持，将在未来版本恢复。
- 🧪 **开发体验**：新增与操作系统集成的本地 CA 以支持可信 HTTPS；改进的 `--open` 在 macOS 上通过 Apple Events 复用已有浏览器标签；内置 bundle analyzer 可查看模块被包含的原因及 bundle 依赖关系；`parcel run` 可构建并运行 Node.js 入口并支持 HMR，仅在需要时重启进程。
- ⚠️ **早期限制**：仍在开发压缩器插件、`.d.ts` 生成、自定义 bundler 插件、程序化 JavaScript API，并存在已知问题，官方通过 GitHub 收集反馈。

### [2026 年 JavaScript 现状](https://2026.stateofjs.com/en-US/)

State of JS 2026 调查于 2026 年 11 月 5 日至 12 月 5 日进行，共收集 2,627 份回复，并公布复盘问题、调查存档与数据下载。Sacha Greif 在开篇中指出，当前前端生态的讨论被 AI 主导，React 与 Vue 之争已显得不合时宜；但 JavaScript 作为 Web 语言的长期地位仍然稳固，浏览器 API 的增强与普及也让它保留了大量尚未挖掘的潜力。

- 📊 **调查概况**：调查周期为 2026 年 11 月 5 日至 12 月 5 日，共有 2,627 名受访者；页面提供调查存档、复盘问题和数据下载入口。
- 🧠 **AI 主导讨论**：作者提到，参加某主流前端框架大型活动时，多数对话和演讲实际围绕 AI 而非前端开发，反映出当前生态的关注点变化。
- 🔄 **框架之争淡化**：在开发者职业本身面临重大变化的背景下，继续争论 React 与 Vue 孰优孰劣显得有些不合时宜。
- 🌐 **JavaScript 的长期价值**：即使越来越多项目被迁移到 Rust，JavaScript 仍将是可预见未来的 Web 语言；浏览器 API 正变得更强且支持更完善，语言仍有大量未开发潜力。
- 📚 **多语言社区协作**：调查内容提供西班牙语、法语、日语、韩语、简体中文、俄语、土耳其语、乌克兰语、阿拉伯语、葡萄牙语（巴西）、越南语、泰语等多语言翻译，并列出合作伙伴支持。

### [Safari 27.3 的 WebKit 功能特性 | WebKit](https://webkit.org/blog/18661/webkit-features-for-safari-27-3/)

Safari 27.3 正式发布，带来 JavaScript Temporal、CSS `@function`/`if()`/`attr()`/`random-item()`/`corner-shape`、HTML `popover` hint/`closedby`/`interactive-widget` 等 90 项新功能，并加入垂直标签页、自适应深色模式、Siri AI 页面操作及线程化动画，进一步缩小 Safari 在日期处理、现代 CSS、动画性能和 Web 平台能力上的差距。

- 🚀 **正式发布**：Safari 27.3 随 iOS 27.3、iPadOS 27.3、visionOS 27.3、macOS 27.3 Golden Gate、HomeView 27.3 更新提供，也支持 macOS 26 Tahoe 与 macOS Sequoia；旧版 macOS 可在软件更新的更多选项中单独更新 Safari。
- 💻 **界面与智能**：新增 Vertical Tabs，支持 iPhone Duo、iPad 和 Mac，可缩放到显示网站标题；Adaptive Dark Mode 会把不支持深色模式的浅色网站适配为深色，同时保持原生深色网站不变；Siri AI 可回答整页问题并移动、排序、整理、关闭标签页和窗口，还能管理浏览历史。
- 🧩 **Temporal 日期时间**：Safari 27.3 支持 Temporal，提供 `PlainDate`、`Instant`、`ZonedDateTime` 等不可变类型，区分日历日期、精确时刻和带时区时间；月份按 1 到 12 编号，日期运算能正确处理夏令时和月末，例如 2026 年 1 月 31 日加一个月得到 2 月 28 日，并可配合 `Intl` 支持本地化与非公历日历。
- 🧩 **JavaScript 扩展**：迭代器新增 `includes()`、`join()`、`chunks()`、`windows()` 以及 `Iterator.zip()`/`zipKeyed()`；`using` 声明基于 `Symbol.dispose` 自动清理资源；`import defer` 延迟执行模块，导入语句可用 `with { type: 'text' }` 直接导入文本；`Intl.PluralRules` 的 `select()`/`selectRange()` 支持 `BigInt`。
- 🎨 **CSS 函数与条件**：支持 `@function` 自定义函数及 `result` 返回值、`if()` 声明内条件（`media()`/`supports()`/`style()`/`else`）和可在任意属性使用的完整 `attr()` 类型解析与回退；`@supports` 可检测 `at-rule(@function)` 和 `named-feature()`，容器查询支持逗号分隔条件及 `sibling-index()`/`sibling-count()`。
- 🎨 **CSS 随机与计算**：Safari 27.3 是首个支持 `random-item()` 的浏览器，可从列表为每个元素随机取值，并可用命名参数让背景与文字保持同一随机选择；`random()` 扩展到自定义属性并新增 `property-scoped`、`property-index-scoped`；`inherit()`、`ident()`、`calc-mix()` 分别用于继承父级自定义属性、构造标识符和数值加权混合。
- 🎨 **corner-shape 圆角形状**：`corner-shape` 在 `border-radius` 基础上提供 `round`、`square`、`squircle`、`bevel`、`scoop`、`notch` 六个关键字，`superellipse()` 可沿同一尺度选择连续形状；边框、阴影、背景和裁剪会跟随，支持 `corner-top-left-shape` 等长写属性及平滑动画；`shape-outside` 现可用 `path()` 和 `shape()`。
- 📝 **排版与布局**：新增 `wrap-inside: avoid` 让短语尽量不换行、`white-space-trim` 清除标签外的格式化空白、`hyphenate-limit-chars`/`hyphenate-limit-lines` 控制断词；`@font-face` 支持 `ascent-override`、`descent-override`、`line-gap-override` 与 `size-adjust` 以减少字体切换抖动；`justify-self` 可用于块级元素，`text-overflow` 接受任意字符串，`ruby-overhang: spaces` 改善注音排版。
- 🎨 **CSS 其它能力**：`object-view-box` 可在不修改文件的情况下裁剪或缩放图片或视频；`outline-offset: inset` 让轮廓贴边；`user-select` 去除 `-webkit-` 前缀；自定义高亮支持 `::highlight(*)` 和 `HighlightRegistry.highlightsFromPoint()`。
- 🧩 **HTML 交互能力**：viewport meta 支持 `interactive-widget`（`resizes-content`/`resizes-visual`/`overlays-content`）控制软键盘出现时的布局；`<dialog>` 新增 `closedby` 属性实现外部点击关闭，`CloseWatcher` 可复用关闭请求；`popover` hint 可显示工具提示而不关闭已打开的 auto 弹层；`headingoffset`/`headingreset` 与 `:heading` 支持最高 9 级标题。
- 🌐 **网络与 Web API**：`fetch()` 支持以 `ReadableStream` 流式上传请求体并配合 `duplex: 'half'`；共享 Worker 可创建专用 Worker；IndexedDB 的 `getAllRecords()` 一次返回键和值，`getAll()`/`getAllKeys()`/`getAllRecords()` 支持 `direction`；`FileSystemHandle` 可序列化存储或 `postMessage`；`QuotaExceededError` 成为 `DOMException` 子类并带 `quota`/`requested`，`DOMException` 新增 `stack`；`NavigationTransition` 新增 `to`，导航支持 precommit 处理器；Digital Credentials API 可请求 OpenID4VP 凭证。
- ⚡ **线程化动画**：Threaded Animations 扩展主线程外动画：现在可加速 `offset` 动画、非 1 的 `playbackRate`、超出 0–1 范围的 `cubic-bezier()`、使用 `add` 或 `accumulate` 合成的动画，以及同时含滚动驱动和时间驱动动画的元素；开发者无需改代码即可获得更平滑、更省电且在 ProMotion 屏幕上支持 120Hz 的效果。
- ⚙️ **引擎与媒体能力**：WebAssembly 支持 relaxed SIMD 和 Memory64，后者可让模块使用超过 4GB 内存但相对 32 位内存有性能代价；WebGPU 支持 subgroups 和 `GPUVertexFormat` 的 `snorm10-10-10-2`；媒体侧新增 WebCodecs `ImageDecoder`、`HTMLMediaElement.removeTextTrack()` 和 WebRTC 的 AV1 软件回退；SVG 可引用外部文档资源，`<textPath>` 支持 SVG 2 `path` 属性，`text-overflow` 可作为 SVG 表现属性。
- 🔍 **Web Inspector**：新增被测页面网络限速；Canvas 面板可编辑 WebGPU 着色器、高亮渲染管线，并以 `GPUBufferUsage.COPY_DST` 等名称显示标志，录制可显示对象参数和返回值；WebGL/WebGPU 画布内存估算计入 GPU 资源。另支持 source map range mappings、按元素的 Layout Invalidated 事件，并在控制台记录页面启用的站点特定 quirk。
- 🛡️ **安全、隐私与扩展**：可发送 `Origin-Agent-Cluster` 头使页面不再遵循 `document.domain`，隔离其他子域访问；可查看网页的 2-QWAC 认证信息；新增高级用户设置启用 Global Privacy Control，并允许 `WKWebView`/`WebPage` 通过自定义设置控制；Web 扩展新增 `offscreen` API、`scripting.ExecutionWorld` 以及 `local`/`sync` 存储区的 `setAccessLevel()`。
- 🔮 **Spatial Web 预览**：visionOS 版 Safari 27.3 提供 Spatial CSS Portals 和 Connected Volumetric Scenes 功能预览，需在设置中启用 Spatial CSS Portals；给容器设置 `spatial: portal` 后可排列并用 CSS 变换、动画其内的 `model` 元素，元素上的 `requestVolumetricScene()` 可把门户内容拉入连接的体积场景。该有限预览也是 W3C CSS 工作组已采纳的草案提案一部分。
- ⚠️ **规范调整与移除**：`margin-trim` 按 CSS 工作组决议不再作用于 flex/grid 容器，并移除 `inline`、`inline-start`、`inline-end` 值；`-webkit-line-clamp` 的非标准 `percentage` 值被删除；`DataTransferItemList.prototype.item()` 被移除，改用索引访问；`dominant-baseline` 按 SVG 2 移除 `use-script`、`no-change` 和 `reset-size`。
- 🐛 **修复与质量**：本版包含 435 个已解决问题，使 2026 年累计修复超过 1500 个；修复覆盖无障碍、CSS 布局、媒体、网络、WebDriver、SVG 等领域，例如 VoiceOver 对 ARIA 菜单、`::marker` 内容和嵌套 iframe 的处理，并降低 `IntersectionObserver` 大量元素观察、`scroll-timeline` 样式解析等场景的 CPU 与主线程开销。

### [托管式 Laravel、Rust、Rails 和 Python 主机服务 | Laravel Cloud](https://laravel.com/cloud?utm_source=cooperpress&utm_medium=newsletter&utm_campaign=laravel_launch_dec26&utm_content=js_1222)

Laravel Cloud 推出面向多语言与多框架的托管部署平台，可自动识别仓库中的框架并配置构建、启动与运行时，同时提供一键式托管资源、AI 编码代理集成、预览环境、全球区域部署、自动扩缩容、可观测性与安全合规能力。平台还通过 Flex 按需唤醒和 Pro 常驻实例提供可预测计算定价，并内置支出上限，降低从零流量到企业级负载的运维成本。

- 🧩 **框架自动识别**：Laravel Cloud 可从仓库自动检测框架并配置正确的构建、启动和运行时，覆盖 Laravel、Symfony、Rails、Django、Next.js、Nuxt、Go、Rust 等。
- 📦 **一键托管资源**：无论使用何种语言或框架，都可一键启动数据库、缓存、对象存储和 WebSocket，并通过 Resend 提供邮件、通过 Model Gateway 提供 AI 能力。
- 🛠️ **CLI 与 MCP 集成**：Cloud CLI 和 MCP 让编码代理部署、调试和管理应用，支持 Copilot、Claude Code、Codex、Cursor、ChatGPT、Warp、Grok、OpenCode 等工具，也可通过命令行查看日志或执行框架命令。
- 🚀 **快速部署与预览环境**：连接仓库后可在 60 秒内完成部署，并支持不限数量的应用、环境和用户；每个 Pull Request 自动创建类生产预览环境，合并后自动销毁。
- 🌐 **全球区域**：可选择美国、加拿大、欧洲和亚太地区的 9 个区域部署，让应用更接近用户。
- ⚡ **自动扩缩容**：应用、数据库和缓存会随流量自动扩展，空闲时休眠并在中位 500 ms 内唤醒；托管 worker 队列按需求自动扩展且空闲时不收费，支持 Laravel queues、Sidekiq、Celery、Bull 等。
- 📈 **计算定价与扩容路径**：Flex 可缩容到零，Pro 保持常驻，两者均内置支出上限；Flex 按唤醒小时计费，4 小时/月起步约 $0.04/月；可从 Flex 512 MiB 升级到 Pro 32 GiB 而无需迁移，并支持预热门容量应对促销、发布或批处理。
- 🔍 **可观测与告警**：仪表盘直接展示应用日志、用量、指标和请求状态码，无需 SSH；可按应用配置资源、部署和账单告警，并通过邮件或 Slack 发送。
- 🛡️ **安全与合规**：平台自动配置身份、访问控制与合规能力，包括 DDoS 防护与 WAF、SOC 2、HIPAA 与 GDPR、SSO 与强制 2FA、自动 SSL。
- 🔄 **自动化基础设施维护**：Laravel Cloud 负责部署、保护和更新基础设施，无需维护窗口或手动打补丁，让团队把时间用于开发。

### [什么是文档生成？完整指南](https://developer-api.foxit.com/developer-blogs/api-guides-tutorials/what-is-document-generation/?utm_source=draftdev&utm_medium=newsletter&utm_campaign=reactstatus_20261218)

Foxit 介绍其 DocGen API 如何把标准 Word 模板与结构化 JSON 数据合并为可重复生成的 PDF 或 DOCX 文档：模板通过双花括号占位符、循环和 Word 原生条件字段定义版式与规则，单次同步 POST 即可完成生成并返回文件。文章同时剖析人工 Word 流程在规模化后面临的版本漂移、合并错误和审计缺失，并给出请求结构、格式与体积限制、行业落地场景及 API 选型维度。

- 🧩 **核心机制**：文档生成由模板、数据 payload 和渲染引擎三部分组成；模板负责版式、语言和品牌，数据负责字段值，渲染引擎执行二者的合并契约。同一模板版本处理同一 JSON payload 会产生确定性输出，修改模板无需改代码，修改数据模式只需更新模板。
- 🧭 **工具边界**：文档生成与电子签名、文档管理和 OCR 不同：电子签名在已有文档上收集具有约束力的签名，文档管理系统负责存储、版本管理和检索，OCR 从现有文档中抽取结构化数据，文档生成则把数据写入模板并产出新文档；实际流程常将生成后再送签串联。
- 🐛 **人工流程瓶颈**：共享文件夹中的 Word 模板会版本漂移，同一合同可能产出五种不一致版本且无法追溯；复制粘贴和邮件合并依赖人工逐字段替换，0.5% 错误率在每月 20 份时不明显，在每月 4,000 份时意味着 20 份错误文档流出；手工文档还缺少机器可读的生成记录，难以回答某批文档由哪张费率表生成。
- 📝 **占位符语法**：模板在标准 Microsoft Word 中制作，`{{ companyName }}` 渲染字符串；日期使用 `{{ invoiceDate \@ MM/dd/yyyy }}`，前导 `\@` 必需，缺少会渲染为空白；数字使用 `{{ totalDue \# "$#,##0.00" }}` 按 Word 数字图片格式转成货币，`\# Currency` 这类友好关键字不受支持并会渲染为空白。
- 🔄 **循环与条件**：`{{TableStart:lineItems}}` 和 `{{TableEnd:lineItems}}` 放在同一 Word 表格行的单元格中，可按 `lineItems` 数组为每个对象生成一行；循环内 `{{ROW_NUMBER}}` 自动递增，紧邻的页脚行可用 `{{=SUM(ABOVE) \# "$#,##0.00"}}` 汇总并格式化列合计。条件内容通过 Word 原生 Field Code View（ALT+F9）中的 IF 字段实现，例如仅当 `contractType` 等于 `enterprise` 时显示条款，无需额外脚本层或自定义表达式语言。
- 🔍 **令牌校验**：正式设计数据模式前，可用同一主机上的 Analyze Document API 以单次 POST 扫描 DOCX 模板，返回全部嵌入占位符名称及类型，从而先确认令牌与 JSON 键的映射关系。
- ⚡ **同步生成接口**：生成调用为单个同步 POST，dev 端点为 `https://na1.fusion.foxit.com/document-generation/api/GenerateDocumentBase64`；认证通过 `client_id` 和 `client_secret` 自定义 HTTP 头随 `Content-Type: application/json` 传入，无需 OAuth 交换或会话初始化。请求体包含 base64 编码的 DOCX 模板 `base64FileString`、与令牌名匹配的 JSON 对象 `documentValues`，以及小写 `outputFormat`（`pdf` 或 `docx`）；响应同步返回 `message`、用于拼接文件名的 `fileExtension` 和承载生成文档的 `base64FileString`，应用解码后送入存储、邮件或文档管理系统。
- ⚠️ **请求限制**：源 `.docx` 应小于 4 MB，因为 base64 编码会使 payload 增大约 33%；模板过大通常由嵌入图片造成，可先在 Word 的图片格式设置中压缩。`outputFormat` 必须严格使用小写 `pdf` 或 `docx`，包括 `PDF` 或 `DOCX` 在内的其他值会返回 HTTP 500。
- 🛠️ **开发接入**：免费 Developer 计划无需信用卡和销售沟通，注册后可立即从 dashboard 获取凭据；官方提供预配置 `GenerateDocumentBase64` 的 Postman collection，以及 Node.js、Python、Java、C# 和 PHP SDK。端到端冒烟测试可先用模板和 JSON 调通，再接入 CRM、数据库或上游 API 作为真实数据源。
- 🏢 **行业落地**：保险机构从 CRM 取保单数据批量生成续保文件，将单份准备时间从人工分钟级降到 API 毫秒级；医疗机构从 EHR 拉取患者和同意数据生成入院及 HIPAA 披露表单；政府与法院从结构化案件记录生成命令、通知和动议；SaaS 公司从 CRM 或 CPQ 触发 NDA 与报价生成；教育机构从学生信息系统批量生成录取通知。共同点是以系统记录为数据源，并保留输出与输入数据的关联。
- 📈 **市场驱动**：文档生成软件市场 2025 年估值 40.5 亿美元，预计到 2035 年以 9.2% CAGR 增长，主要动力是企业自动化与监管合规要求。
- 📊 **选型要点**：应核对输出格式覆盖，同一端点同时返回 PDF 和 DOCX 才能兼顾直接交付与生成后人工审阅；执行模型需匹配延迟需求，同步 API 适合用户操作或 CRM 事件触发，异步 API 适合大批量批处理，但会影响错误、重试和下游路由设计；模板最好采用标准 DOCX 以便 Git 版本控制和业务人员维护；涉及 PII、PHI 或财务数据时需确认 SOC 2、GDPR、HIPAA 等合规认证及多租户或单租户架构；免费层、Postman 和 SDK 能显著缩短验证周期。
