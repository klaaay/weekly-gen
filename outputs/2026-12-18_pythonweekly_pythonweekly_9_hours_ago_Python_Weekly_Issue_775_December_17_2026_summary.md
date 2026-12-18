# [Python Weekly (Issue 775 December 17 2026)](https://www.pythonweekly.com/p/new-post-6ddae4b8b8fd63a9)

### [orjson 中存在未修补的严重漏洞 - The Trail of Bits 博客](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

Python JSON 库 orjson 存在未修复的高危漏洞：Trail of Bits 与 OpenAI 独立发现漏洞并演示了代码执行，攻击者可利用不可信数据的序列化或键值缓存机制篡改反序列化结果；项目维护者未确认或修复问题，多个版本受影响。社区因此推出临时分支 meteorjson，并建议尽快迁移到 Python 标准库 json 或 jiter。

- ⚠️ **未修复高危漏洞**：orjson 在序列化不可信数据时可导致任意代码执行，在解析不可信 JSON 时可让攻击者改变应用读取到的数据；约 3000 个包直接依赖、17000 个包间接依赖，日下载约 800 万次，且两组研究者均复现了代码执行。
- 🐛 **缓存投毒机制**：反序列化键值缓存优化使用弱哈希，攻击者可制造哈希碰撞、驱逐和覆盖缓存项，在单次 loads 或跨多次 loads 中伪造、改写 JSON；示例中合法 JWT 的 admin: false 经 orjson.loads 后变为 admin: true，并可能影响共享 worker 中其他用户的请求。
- 📦 **受影响版本**：没有已修复的上游版本；最新 orjson 3.13.0、整个 3.12.x 和 3.11.x 系列以及至少可追溯至 3.10.6 的版本均受影响，更旧版本也可能受影响，不能通过降级规避。
- 🧭 **迁移建议**：若性能和 API 可接受，应迁移到 Python 标准库 json 或 jiter；orjson 比标准库约快十倍，并内置 NumPy 类型支持，这是部分迁移的主要障碍。12 月 11 日更新把建议从 pydantic_core 改为 jiter。
- 🧩 **临时分支 meteorjson**：Trail of Bits 因上游不响应且部分工作负载依赖 orjson 而创建 meteorjson，保持 orjson 3.13 的相同 API，已针对主要下游测试；改动限于漏洞修复、CI 改进和新增威胁模型。
- 🗓️ **维护窗口**：meteorjson 的确认漏洞修复由 Trail of Bits 维护至 2027 年 5 月 31 日，无论漏洞由谁报告；期间可考虑移植有用的上游改动。维护或交接不保证继续，用户须在窗口结束前规划迁出。
- 🛠️ **迁移操作**：可使用 migrate-orjson-to-meteorjson 技能，或手动把 import orjson 改为 import meteorjson as orjson、from orjson import 改为 from meteorjson import；依赖管理用 uv add meteorjson / uv remove orjson 或更新 requirements.txt，并运行完整测试。需人工检查多模块导入、别名和字符串误替换。
- 🔍 **传递依赖检查**：安装后可用 uv tree --frozen --invert --package orjson 或 pip show orjson 检查仍依赖 orjson 的包；若无法升级，可安装 meteorjson[orjson] 导入钩子重定向，但该方案可能在加载顺序、其他钩子或 API 不兼容时失效，且不会移除原包。使用 uv 时可在 pyproject.toml 的 [tool.uv] 下设置 exclude-dependencies = ["orjson"]。
- 🛡️ **披露与 CVE**：Trail of Bits 于 2026 年 7 月 25 日发现问题，8 月 6 日联系维护者；OpenAI 于 8 月 19 日独立发现，截止 11 月 17 日维护者仍未回复或修复，期间发布的 3.12.0 和 3.13.0 也未修复。OpenAI CNA 分配 CVE-2026-111182、CVE-2026-111186、CVE-2026-111189，CERT 分配 CVE-2026-120505、CVE-2026-120506，12 月 10 日公开披露。

### [- YouTube](https://www.youtube.com/watch?v=oWF_G5O8Z2I&utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

所提供的正文仅为 YouTube 网站页脚与导航链接，包含新闻中心、版权、联络我们、创作者、刊登广告、开发人员、条款、隐私、政策及安全、YouTube 的运作方式、测试新功能等入口，并标注 © 2026 Google LLC；未包含可供整理的技术周刊文章内容。

- 🧭 **页面导航**：正文列出新闻中心、版权、联络我们、创作者、刊登广告、开发人员、条款、隐私、政策及安全、YouTube 的运作方式、测试新功能等站点入口。
- 📝 **版权信息**：页脚标注 © 2026 Google LLC，未提供其他版本、功能或技术机制信息。

### [通过走棋用时识别国际象棋棋手 — Andrew Healey](https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

一项关于国际象棋棋钟与着法行为指纹的研究，在 Chess.com 的 1490 名有称号棋手 3+0 闪电战对局上，用 20 盘较早对局建立指纹并识别 20 盘较晚对局；联合棋钟与着法特征达到 75.5% 的公平测试识别率，并揭示棋钟时间顺序、快速着法、对手节奏、失利后状态、跨站差异及约三年衰减等行为信号。

- 🎯 **研究问题**：给定 20 盘 3 分钟闪电战，从 1490 名有称号棋手中判断对局作者；模型必须泛化到训练未见玩家，采用 Enrol/Identify：用 20 盘较早对局生成玩家指纹，再用 20 盘较晚对局匹配最近指纹。
- 🧩 **特征与架构**：棋钟每步取 5 个特征：思考时间、思考时间除以 3 分钟、剩余时间、步数、是否为瞬间着法；着法使用 20 个局面事实和 6000 个常见着法的 128 维可学习嵌入，经 3 层 Transformer 后对每维取均值和标准差，输出 128 维单位向量。
- 📊 **识别结果**：公平测试下，棋钟加着法为 75.5%，只用棋钟为 34.1%，只用着法为 51.5%；两个单独模型拼接为 73.1%，联合模型还能学习“对特定类型着法思考多久”等交互。
- ✅ **公平测试**：测试玩家不进入训练；只用较早对局 Enrol、较晚对局 Identify；并剔除与 Enrol 共享对手的 Identify 对局。随机切分会把联合模型抬到 90%、棋钟模型抬到 46%，按时间切分则约为 73% 和 30%。
- 🔄 **时间顺序**：只用思考时间直方图为 6.8%，按最近等级分猜为 0.8%；训练和测试都打乱时间顺序的“时间袋”模型为 9.9%，保留真实顺序则升至 23.4%，说明棋钟时间的排列顺序本身携带身份信号。
- 🧭 **阶段差异**：按 15 步窗口测试：着法在开局为 38.2%，第 16–30 步为 3.1%，第 31–45 步为 0.9%；棋钟分别为 12.8%、5.7%、5.3%，最后 15 步仍有 5.1%，后段棋钟约为着法信号的 5 倍。
- ⚡ **快速着法**：只看 1 秒内着法的棋钟仍能以 21.1% 识别（1131 名玩家），5 秒以上着法降至 2.4%；1 秒内着法本身的信号为 38.2%。预走比例跨玩家从 0% 到 23%，分半相关 0.89，一年后仍有 0.83。
- 🧠 **节奏同步**：1560 万步、3670 名有称号棋手的数据显示：对手瞬间回应后，下一步思考时间中位数为本人常态的 0.77 倍；对手思考 16 秒以上后为 1.50 倍。Hikaru 的同步程度处于第 88 百分位，Magnus 为第 19 百分位。
- ⚠️ **失利倾斜**：前一盘输棋后，下一盘棋钟更像本人常态的程度下降 0.057 个本人波动单位，着法下降 0.007 但不显著；61% 的玩家出现下滑，连败会加重。输后前 10 步更快，终局平均多剩 2.4 秒。
- 🗓️ **指纹衰减**：在 Lichess 对 184 名强手、1967 名候选做跨时间识别：2024 年 1 月 Enrol 后 1 个月为 80.0%，6 个月为 71.8%，1 年为 64.2%，2 年 9 个月后仍有 57.7%，多数衰减发生在第一年。
- 🌐 **跨站匹配**：144 对疑似同一账号的 Lichess/Chess.com 账号中，棋钟单独跨站匹配为 0.0%，而单盘棋钟有 88% 可判断站点；做平台均值校正后棋钟升至 8.3%（类似校正可达 14.6%），棋钟加着法为 50.7%、Top 10 为 75.7%。Lichess 预走占 8.4%，Chess.com 为 5.1%，跨站预走率相关 0.82；样本较小，区间较宽。
- 🛡️ **隐藏成本**：每步加 0–0.3 秒随机延迟，3 分钟对局约多花 6 秒，棋钟单独识别从 45.2% 降至 3.4%；该数字来自随机切分的简化测试。
- 🔍 **慢思考局面**：对 760 万步按同一玩家、同一棋钟和步数基准比较，25 个最慢的常见局面都在开局；最慢的是 Elephant Gambit 白方走子，中位思考 2.1 秒。文中还引述 Naroditsky 的 15 秒规则、Carlsen 关于闪电战靠直觉的说法，以及 2025 年关于思考时间反映计算价值的研究。
- 📦 **数据与算力**：Chess.com 五个快照保留约 94.3 万盘 3+0 对局、5452 名有称号棋手，其中 3952 人训练、1500 人保留测试；项目约使用 50 GPU 小时和 30 CPU 小时，数据下载约 24 小时 Lichess 加 6 小时 Chess.com。

### [为什么异常在存储前需要谨慎处理](https://octri.dev/blog/how-storing-python-exceptions-retained-memory?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

一项 Python 异常缓冲实验发现，仅保存 12 个异常就可能因 traceback 栈帧和异常属性而保留 96 MiB 数据；根因是栈帧局部变量以及 `JSONDecodeError.doc` 对原始响应的引用。文章比较了 `MemoryHandler`、`TracebackException` 与 `QueueHandler` 三种方案，说明应在异常处理阶段提取必要字段、限制消息和堆栈长度并控制队列内存，而不是长期持有原始异常对象。

- 🧪 **实验设置**：测试基于 CPython 3.13.5，使用 `tracemalloc` 测量调用 `gc.collect()` 后的存活分配，每种配置在独立进程中运行 3 次取中位数；`process_file()` 每次创建 8 MiB `bytearray` 并抛出 `ValueError`，共记录 12 次，使用容量为 100 且未绑定目标 handler 的 `MemoryHandler` 缓冲日志。
- 🧩 **内存根因**：`MemoryHandler` 中的日志记录通过 `exc_info` 持有异常类型、异常对象和 traceback；沿 `tb_next` 找到 `process_file()` 栈帧后，可通过 `f_locals['data']` 访问 8 MiB 的 `data`，因此 12 条记录最终保留 96.01 MiB，垃圾回收也无法释放这些对象。
- ⚠️ **隐藏引用**：对 `JSONDecodeError` 仅设置 `error.__traceback__ = None` 后仍保留 96.02 MiB，因为 `doc` 属性保存了传给 `json.loads()` 的完整 8 MiB 响应；改为保存 `str(error)` 可降至 1.09 KiB，但会丢失堆栈，而且移除 traceback 也不会消除 `__cause__` 或 `__context__` 可能持有的引用。
- 🛠️ **无栈帧堆栈**：`traceback.TracebackException.from_exception(error, capture_locals=False)` 可在不保留实际栈帧的情况下记录后续格式化所需信息；对 12 个 `process_file()` 异常仅保留 9.63 KiB，且之后仍可用 `format()` 生成堆栈。显式关闭 `capture_locals` 可避免把大型局部变量转换为字符串。
- 🔍 **保留解析定位**：针对 `JSONDecodeError`，保存类型、消息、`lineno`、`colno`、`pos` 以及格式化后的堆栈，并省略 `doc`，12 条记录约占用 14.96 KiB；同时不修改原始异常，SDK 仍可将其重新抛给应用开发者处理。
- ⚡ **QueueHandler 方案**：`QueueHandler.prepare()` 会先格式化日志记录，再创建浅拷贝并移除 `args` 和 `exc_info`，因此堆栈已进入格式化消息；同样 12 次失败操作下仅保留 12.14 KiB。可配合 `QueueListener` 在单独线程中投递记录，但格式化仍发生在调用方；若通过 `extra={'original_error': error}` 添加原始异常字段，浅拷贝仍会保留该引用。
- 🎯 **监控实现建议**：Monitoring 的 Python SDK 应在仍处理异常时提取所需字段，再交给后台上报流程，以便限制消息和堆栈长度并清洗敏感字段；还应限制队列可累积的数据量。仅限制队列条目数不能保证内存可控，因为实际占用更多取决于抛出异常时函数持有的数据。

### [探索 Python 函数检查的极限 | Dhruv Ahuja](https://dhruvahuja.me/posts/python-function-inspection/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

作者受 agent 沙箱和受限 REPL 启发，构建了一个轻量级 Python 函数检查器原型：它读取函数源码并比对受限调用集合，递归判断代码是否直接或间接调用 `os.listdir`、`sys.exit` 等受限函数。文章记录了从 AST 提取、名称解析、递归检查，到动态重绑定、属性访问、`exec` 等边界情况的全过程，并说明仅靠源码级检查存在根本局限，`APPROVED` 结果并不等于安全。

- 🎯 **实验目标**：受虚拟机级沙箱和受限 Python REPL 启发，作者构建了一个策略检查器原型，扫描函数源码并对照受限调用集合，判断函数是否直接或间接调用 `os.listdir` 等被禁止的函数。
- 🧩 **AST 与调用提取**：用 `inspect.getsource` 获取函数源码，经 `textwrap.dedent` 后交给 `ast.parse`，再用 `ast.walk` 收集 `ast.Call` 节点，并用 `ast.unparse(node.func)` 得到 `os.listdir`、`os.path.join` 等完整调用字符串；同时解析 `Import` 和 `ImportFrom` 以捕获函数体内的本地导入。
- 🔄 **递归解析调用链**：检查器把调用表达式解析成真实函数对象：先查 `__globals__` 再查 `__builtins__`，对 `module.function` 形式沿 `Attribute` 链逐层访问模块 `__dict__`；通过 `co_varnames`、`co_cellvars`、`co_freevars` 识别并跳过参数、局部变量和闭包，再用 `sandbox` 递归检查目标函数。
- 🧭 **四种检查结果**：`sandbox` 返回 `APPROVED`、`BLOCKED`、`UNRESOLVED` 或 `SKIPPED`；`UNRESOLVED` 表示无法解析调用目标或读不到 Python 源码，`SKIPPED` 用于非函数或类。递归中只有 `BLOCKED` 和 `UNRESOLVED` 会向上冒泡，`SKIPPED` 被忽略，因此类构造器未被检查时父函数仍可能 `APPROVED`。
- ⚠️ **静态解析盲区**：作为参数传入的 `operation`、闭包变量、实例调用 `self.helper()`，以及尚未实现的本地导入别名 `from os import listdir as scan`，都会因无法解析而得到 `UNRESOLVED`；即使别名 `scan = os.listdir` 能解析到真实对象，原型也不会先把该对象与受限集合比对，而且 C 内置函数没有 Python 源码可供递归，结果仍是 `UNRESOLVED` 而非 `BLOCKED`。
- 🌐 **运行时不可冻结**：`__globals__` 只反映检查时的绑定：函数内的 `global selected; selected = blocked` 可在运行时重绑定，导致同一函数前后两次检查分别返回 `APPROVED` 和 `BLOCKED`。检查器只看 `ast.Call`，会漏掉 `@property` getter、运算符、迭代和自定义属性访问中的隐式调用，`exec` 的字符串代码和外部传入代码也无法静态判断。
- 💡 **结论与替代方案**：作者强调 `APPROVED` 仅表示已实现的检查流程执行完毕且未遇到 `BLOCKED` 或 `UNRESOLVED`，并不意味着函数安全。若要继续改进，可把检查下移到运行时并包装调用点，或自建仅暴露部分 Python 能力的受限 REPL，但这需要大量投入，因此原型停在此处。

### [在 Django 中实现实时聊天，无需 Channels | Andros Fenollosa](https://en.andros.dev/blog/877489ba/a-real-time-chat-in-django-without-channels/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

`django-asgi-realtime` 是一体化的 Django 实时通信包，目标是无需 Channels、Daphne、独立 `routing.py` 或 Redis 即可使用 WebSocket，并利用 Django 与 Python 的新特性降低资源占用。文章以带私信、在线状态和房间的实时聊天为例，展示了从安装配置、Topic 授权与消息校验、前端 `realtime.js` 到私有房间设计的完整用法，说明以 Topic 为中心即可实现消息隔离、在线状态、断线重连和遗漏消息恢复。

- 🚀 **项目发布**：发布一体化 Django 实时包 `django-asgi-realtime`，目标是无需 Channels、Daphne、Redis 和独立 `routing.py` 即可使用 WebSocket；文章称其利用 Django 与 Python 的新特性，资源占用低于官方栈。它已用于作者博客，并自 Django LiveView 3.0.0 起成为其基础，作者承诺长期维护。
- 🧩 **Topic 机制**：实时能力围绕 Topic 组织，Topic 在任意应用的 `realtime.py` 中通过 `@register` 声明，`pattern` 复用 URL 转换器，如 `chat:<slug:room>`。`authorize()` 默认拒绝，示例仅允许已登录用户进入指定房间；`receive()` 校验文本并调用 `self.broadcast()`，后者只发给该 Topic 的订阅者。单个 WebSocket 连接最多可同时订阅 100 个 Topic，`presence = True` 会跟踪加入和离开。
- ⚙️ **发布订阅后端**：默认的发布/订阅后端位于内存中，示例将其改为 `SQLitePubSub`，位置为 `BASE_DIR / "pubsub.sqlite3"`；该后端既向订阅连接分发消息，也保留历史供断线恢复。`pubsub.sqlite3` 首次使用时自动创建，无需 `migrate`，应加入 `.gitignore`；文档还支持 PostgreSQL 和 Redis 后端。
- 🌐 **客户端能力**：`realtime.js` 随包提供且无 npm 依赖，通过 `new Realtime('/realtime/')` 连接并调用 `subscribe(topic, handlers)` 和 `chat.publish(data)`。它负责指数退避加抖动的重连、按最后消息 ID 补发遗漏消息、无法补齐时触发 `onGap`、心跳检测、请求与响应匹配以及在线列表维护；连接状态和发布被拒错误也可监听和处理。
- 🛡️ **私有房间**：私有会话同样是 Topic，命名为 `private:<int:first>:<int:second>`，两人的用户 ID 排序后会计算出相同名称；`authorize()` 只允许 ID 匹配这两位的已登录用户进入，其他用户即使知道 Topic 名也无法加入。私有 Topic 继承 `ChatRoom`，复用消息校验、广播和 presence 逻辑，前端代码无需改变。
- 📦 **安装配置**：需要 Python 3.12+、Django 6.1+ 和 `django-asgi-realtime` 1.2.0+；安装 `django-asgi-realtime[server]` 会带入 Uvicorn，使 `runserver` 可直接服务 WebSocket。配置时需将 `django_asgi_realtime` 放在 `django.contrib.staticfiles` 之前，并在 `asgi.py` 使用库提供的 `get_asgi_application()`；WebSocket 端点作为普通路由注册为 `/realtime/`。
- 🧪 **演示验证**：示例用 `ana`、`bob`、`eva` 三个用户验证：同一房间消息即时互通，不同房间因 Topic 不同而完全隔离，关闭窗口会从在线列表消失；停止并重启服务器后不刷新页面，客户端会自动重连并恢复遗漏消息。服务端以会话中的 `user.get_username()` 设置发送者名称，客户端不能伪造身份。
- 💡 **扩展与迁移**：文档还涵盖从视图、命令或任务直接 `publish()`、消息恢复、PostgreSQL/Redis 后端、按连接限制、监控与信号，以及与 Channels 共存以支持逐步迁移；完整聊天代码位于 `django-asgi-realtime-demo-chat`。

### [所有数据管道概念13分钟讲透 · Python In Production](https://oedokumaci.com/blog/posts/data-pipeline-concepts/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

文章围绕数据管道从定时触发到受控发布的全链路概念，解释 cron、DAG 与编排器如何管理依赖，重试、幂等、回填、增量加载、CDC 和流式处理如何保证可重放与正确写入，并介绍 ELT/dbt、数据质量测试、write-audit-publish 及这些模式在 ML 训练和 RAG 索引管道中的应用；核心意义在于，可靠管道不仅要按时运行，还要把日期作为输入、以事务和幂等写入应对失败，并在发布前验证数据。

- 🗓️ **Cron 定时调度**：Linux 和 macOS 的 cron 用分钟、小时、日、月、星期五个字段定时启动任务，`0 2 * * *` 表示每天凌晨 2 点运行，这一记法也被 Kubernetes、GitHub Actions 和 Airflow 采用。它适合简单调度，但不能原生判断上游文件是否就绪；若 1 点的抽取延迟超过一小时，2 点的转换可能静默读取前一天文件且不报错。
- 🧩 **DAG 与拓扑执行**：管道步骤作为节点、依赖作为有向边，无环图即 DAG；按依赖满足先后执行的顺序是拓扑序。Python 内置 `graphlib` 可用于判断每轮哪些任务可并行，示例中 7 个步骤分 5 轮完成；加入环会抛出错误。
- ⚙️ **编排器与主流工具**：编排器按拓扑序运行任务，支持定时或事件触发、失败重试和运行记录。Airbnb 于 2014 年发起 Airflow，AWS 和 Google Cloud 提供托管服务；Dagster 以数据资产声明建图，Prefect 在代码运行时建图。文中同一出租车日处理示例分别使用 apache-airflow 3.3.2、dagster 1.13.28、prefect 3.9.1 和 polars 2.1.0。
- 🔄 **重试**：失败步骤再次运行即重试，三个示例的首步最多重试 3 次，Prefect 还设置 10 秒重试延迟，并可采用指数退避。重试会重新执行整个步骤；非幂等任务可能重复写入，例如 2 月 15 日约 12 万条行程在崩溃后重试前 12 小时，最终表中约 16 万条。
- 🛡️ **幂等性**：同一输入运行一次或多次都留下相同结果的步骤是幂等的。示例通过先删除当天数据再整日插入，并要求数据库把两次变更作为一个事务提交；若在提交前崩溃则保留旧数据，重试后数量正确。也可通过跳过表中已存在的 ID 实现幂等，upsert 同样有助于达到这一效果。
- 🎯 **回填**：回填是按过去日期重跑管道，通常用于修复缺陷后补数或让新步骤处理历史数据；任务应把目标日期作为输入，而非读取当前时钟。Airflow 3 和 Dagster 可从 Web 界面发起回填，Prefect 可用循环逐日调用 flow；幂等任务可安全重跑已有日期，Iceberg 可按日分区并在一次提交中替换整天分区。
- 📦 **增量加载**：增量加载只复制上次运行后变化的行，加载器用时间列上的最新已复制时间作为游标；行数据与游标必须原子提交，否则先存游标后崩溃会漏行，先写行后崩溃会重复复制。加载器通常对已有 ID 更新、其余插入，即 upsert。
- 🔍 **变更数据捕获**：仅靠时间列游标会漏掉晚提交事务和删除：晚提交的行时间戳可能早于已推进游标，删除行则没有内容可复制。CDC 直接读取数据库变更日志，按提交顺序获得插入、更新和删除；Debezium 是流行的开源 CDC 工具，可把变更作为事件发送到 Kafka。
- 🌐 **流式处理**：流式管道在每个事件到达时处理，而不是按固定时间间隔批处理；Kafka 为日志中事件分配递增 offset，读取方保存下一个待读 offset，类似加载器的游标。为避免失败重放导致重复，流式写入也应使用 upsert 或跳过已存在 ID；实时看板常可用短间隔批处理满足。
- 🧪 **ELT 与 dbt**：加载器先把原始数据写入仓库，再由 Snowflake、Databricks 等执行 SQL 转换，即 ELT，区别于加载前转换的 ETL。dbt 用 SELECT 定义模型，通过 `ref` 建立依赖并按拓扑序执行、尽可能并行，便于组织、版本控制、测试和文档化 SQL 转换；它不是摄取工具或通用编排器，但 2026 年 6 月 dbt Labs 与摄取厂商 Fivetran 合并。
- ✅ **数据质量测试**：所有步骤成功仍可能写入错误数据：Public Health England 曾因实验室结果文件过大，约 1.6 万例阳性病例连续一周未进入日报。测试可检查行数、缺失值、重复 ID 和取值合理性；NYC 出租车 2 月数据中有 7 条行程结束早于开始，约 6% 没有乘客数。Dagster 的阻塞式资产检查可阻止下游，dbt 内置缺失值和重复 ID 测试，并在构建下游模型前运行测试。
- 🔑 **Write-Audit-Publish**：write-audit-publish 先把新数据写到读者不可见的位置，审计通过后再一次提交发布。Iceberg 用 snapshot 表示表版本、branch 表示独立快照线；写入和审计在分支进行，读者继续读主线。示例中首版因分支行程数多于 2 月源文件而不发布，修正后的第二版通过审计；发布只需把主线移动到分支 snapshot，毫秒级完成且不重写数据文件。
- 🔮 **ML 与 RAG 编排**：ML 训练管道同样是 DAG，包含加载、测试、特征、训练和模型测试；若各步骤幂等，重试或回填不会把同一天数据重复放入训练集。RAG 搜索索引管道只加载变更文档以避免重复付费处理，同时必须处理删除事件，防止应用继续引用已删除文档。文章建议按现有云环境选 Airflow、按资产图选 Dagster、按运行时依赖选 Prefect，SQL 转换交给 dbt。

### [从2分钟到15秒，每次运行仅需1美分：为AI编码代理重建CI | Vladimir Korobkov](https://servletcloud.github.io/blog/2026/12/15/rebuilding-ci-for-ai-coding-agents.html?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

作者为 AI coding agents 重建个人项目的全量验证循环：借助 Render Sandboxes 运行态快照、Zstd 增量源码传输和 pytest 剖析优化，把包含真实 PostgreSQL、Valkey、RustFS 与 Playwright Chromium 的验证从本机约 2 分钟压缩到约 15 秒、每次约 1 美分，并可通过 `make verify` 直接验证含未提交改动的工作树，核心意义是缩短 agent 任务收尾等待并减少本机资源与上下文消耗。

- 🚀 **验证入口**：`make verify` 直接针对当前工作树运行，包含未提交改动，无需 `git push` 或远程 CI 队列；完整套件覆盖单元测试、真实 PostgreSQL/Valkey/RustFS 集成测试和 Chromium Playwright 测试，目标流程约 15 秒、每次约 1 美分且不占本机风扇。
- 🧩 **初始并行架构**：约 800 行 `uv` 单脚本，格式化和 lint 留在本地，测试分发到 4 台 `8c-16g` Render Sandbox，共 32 核、64 GB 内存、18 个并发 pytest worker，跑完立即销毁；调参后最优为单元测试 6 个 worker、三个集成套件各 4 个，首版热运行 21.6 秒。
- 🧩 **运行态快照**：利用 Render runtime snapshot 捕获内存、运行进程和磁盘状态：PostgreSQL 预先在 `worker_0` 应用 `schema.sql` 并用 `createdb -T` 克隆到 `worker_1` 至 `worker_3`，Valkey 隔离 DB 0 至 3，RustFS 使用 4 个 worker 前缀和 12 个 bucket，Chromium 及系统依赖预装；若环境变量中没有预置 URL，Testcontainers 仍按原方式启动容器。拆分 1451 行 Playwright 文件为 5 个模块后热运行降至约 19 秒，Integration API 从 10.1 秒降至约 6.5 秒。
- ⚡ **源码增量传输**：每个快照内置 `HEAD` 源码压缩包 `/tmp/base.tar.zst`，本机按快照 ID 缓存匹配副本；运行时以固定时间戳 `--mtime=2000-01-01T00:00:00Z` 打包工作树，用 Python 内置 `compression.zstd` 的 `zstd.ZstdDict(base, is_raw=True)` 以基础包为原始字典压缩。base64 增量小于 96 KiB 时完全跳过文件上传，通过 `VERIFY_DELTA` 环境变量传入（低于 Linux 128 KiB 单变量限制），沙箱解压并校验 SHA-256；典型单沙箱载荷从 768 KiB 降至 3084 字节，减少约 99.6%，超限则刷新快照基础包或回退完整上传。
- ⚡ **本地并行**：格式化是唯一会改文件的本地步骤，完成后 lint、创建工作树归档、列出快照和计算 Zstd 增量并行执行；`make lint` 约 1.2 秒结束时远程载荷通常已准备好，总耗时降至约 17.1 秒，沙箱启动和源码传输仅 0.87 秒。
- 📊 **双机收益有限**：单元套件成为 17.1 秒阶段的最慢项后，将 6 个 worker 从 1 台 `8c-16g` 扩到 2 台仅把中位耗时从 14.19 秒降到 12.32 秒，提升 13%；剖析显示 Python 与 pytest 启动约 1.3 秒、收集约 4.3 秒、执行约 6.0 秒、收尾约 1.6 秒，每个 worker 都重复导入代码并收集全部 1585 个测试，受 Amdahl 定律限制。
- ⚙️ **字节码与分片**：快照准备阶段加入 `compileall` 和 `pytest --collect-only` 并把生成的 `.pyc` 放入快照；因 tar 时间戳被归一化，使用 `--invalidation-mode checked-hash` 按源码内容哈希校验字节码。单元测试从所有 worker 收集后切片 `items[index::workers]` 改为按 102 个测试文件确定性分片、每个 worker 17 个文件，并校验合并后的 1585 个唯一测试 ID 无重复或遗漏。结果 worker 收集中位从 2.63 秒降至 1.97 秒、CPU 时间从 58.82 降至 48.66 CPU-s（-17%），但平均墙钟从 12.22 秒升至 12.76 秒，因为单个慢文件会固定拖慢其所在 worker。
- 🐛 **复用 autospec**：`test_sessions.py` 的 29 个测试单独耗时 5.5 至 6.3 秒，根因是每个测试都执行 `create_autospec(Valkey, instance=True, spec_set=True)`；改为模块级 fixture 构建一次，并在每个测试前 `reset_mock(return_value=True, side_effect=True)`。注意 `reset_mock()` 不清除直接赋值的属性，异步上下文管理器返回的共享 mock 需显式 `name="connection"` 防止被父 mock 当作子属性；同法应用于 `asyncpg.Connection`、AI `Agent`、Auth0 客户端和 ETL 依赖，并写入 `tests/AGENTS.md`。单元套件中位从文件分片后的 12.39 秒降至 Valkey mock 后的约 10.9 秒，再降至 9.14 秒，浏览器测试 11.9 秒成为新瓶颈。
- 💬 **Agent 友好输出**：用 `pytest_report_teststatus` hook 隐藏通过测试的点号，输出简洁的来源哈希、快照 delta、各套件耗时和通过数；详细日志保存在本地缓存目录的 `summary.json`、套件日志、`failures.txt` 及失败时的 Playwright 截图和 trace。运行器区分测试失败 `FAIL` 与基础设施错误 `ERROR`，记录 pre-commit 验证标记前检查工作树在运行中未变化，并对每个沙箱施加强制超时。Python 3.15 的 PEP 810 顶层 lazy import 让本地协调器、远程套件运行器和 pytest worker 三种模式只加载所需依赖。
- 📈 **最终成绩**：连续三次热运行均为 1865 passed、0 failed、1 skipped；中位数为 Integration API 3.89 秒、Unit 9.14 秒、Integration modules 9.54 秒、Browser 11.89 秒，总墙钟 14.47 秒，相比早期远程 CI 的 21.6 秒降低 33%，比本机约 120 秒快约 8 倍。日常缓存快照热运行约 14.5 秒；lockfile、`schema.sql` 或 setup 脚本变化时，冷快照重建需约 90 至 105 秒。
- ⚠️ **成本与省略**：早期 Linux cgroup CPU 测量估计完整运行约 0.01 美元（100 次约 1 美元，不含快照构建和存储）；分片和 mock 复用降低 CPU 用量后可能更便宜，但作者尚未按当前配置重测账单。为保持运行器简单并贴近生产 Python 行为，未采用 pytest 收集后 pre-fork、子解释器、自定义 GC 或线程调优，也未加入基于历史耗时的测试调度器。
- 💡 **关键经验**：先快照运行中的服务，使数据库和 schema 免于每次启动；用上一版归档作为 Zstd 字典，把 768 KiB 上传压到约 3 KiB 环境变量；分别跟踪 CPU 时间与墙钟时间，从而发现 CPU 降 17% 但墙钟升 0.5 秒背后的慢文件；在购买 32 核前先剖析测试，启动开销、重 fixture 和重复 mock 创建往往比被测代码更贵。

### [自由线程构建的稳定 ABI | Python Insider](https://blog.python.org/2026/12/abi3t/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

CPython 3.15 通过 PEP 803 将 Stable ABI 拆分为 abi3 与 abi3t 两套：前者继续服务非自由线程构建，后者移除 PyObject 内存布局等不稳定承诺，使扩展可同时兼容自由线程与非自由线程构建。此举解决了自由线程改造迫使对象头布局变化、进而破坏既有稳定 ABI 的问题，但现有扩展需修改源码才能迁移，生态短期可能继续按 Python 版本多次编译。

- 🚀 **引入 abi3t**：Python 3.15 引入新的 Stable ABI abi3t（PEP 803），与既有 abi3 并存；abi3t 面向自由线程构建提供长期兼容接口，而 abi3 的稳定承诺现在只覆盖非自由线程构建，原文承认这在技术上打破了原有承诺。
- 🧩 **兼容机制**：abi3t 不再承诺 PyObject 的内存布局及相关项，因此不受自由线程所需对象头改动影响，可同时用于自由线程和非自由线程构建；对应 wheel 使用 abi3.abi3t 组合标签。
- ⚙️ **变更动因**：PyObject 的引用计数和类型头布局自 1990 年基本未变，但自由线程需要对引用计数机制大改，并要求更大的对象头；扩展若仍按固定偏移读取对象自身数据就会失效。PEP 697 和 PEP 793 分别处理类型数据与模块定义的布局问题。
- 🧪 **历史问题**：PEP 683 的不朽对象需要额外信息位，但 PyObject 没有空位且布局被 Stable ABI 固定，只能采用较脆弱的变通实现，相关 bug 仍在被发现。
- 🛠️ **迁移成本**：现有扩展要面向 abi3t 必须修改源码，尤其定义扩展类的库改动可能很大；不少扩展可能认为收益不抵成本，继续使用 CPython 的普通公共 ABI，或只支持非自由线程构建。
- 📦 **生态影响**：支持自由线程但不用 abi3t 的扩展，可能需要在每个 Python 版本上编译两份；例如 Markupsafe 3.0.4 发布包含 150 个独立 wheel，PySide6 则继续仅支持非自由线程构建。
- 🔮 **未来方向**：abi3t 在 Python 3.15 只是第一版，Python 3.16 可继续增加 API；若稳定 ABI 的取舍变得更有利，Cython、nanobind 等扩展生成器与框架可能更愿意采用。

### [BPE分词详解](https://flaviocopes.com/bpe-tokenization/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

文章解释了大语言模型如何通过 Byte-Pair Encoding（BPE）把文本转换成 token ID，并说明这一中间步骤如何造成字母计数、数字运算、空格与大小写敏感、JSON 膨胀和跨语言成本差异；作者结合 tiktoken 在英语、意大利语、日语、TypeScript、JSON 和 UUID 上的实测，给出了控制 API 成本与模型行为的工程建议。

- 🧩 **核心机制**：模型不直接读取字母或单词，而是由 tokenizer 将文本编码为整数 token ID，再把预测 ID 解码回文本；BPE 最早由 Philip Gage 在 1994 年作为压缩算法提出，现被 GPT-4、GPT-4o、Llama 3、Claude 等现代模型用于构建词表。
- ⚙️ **字节与合并**：Byte-Level BPE 以 256 个 UTF-8 字节为初始字母表，反复统计相邻 token 对的频率，将最高频对合并并分配新 ID，同时记录 merge table；训练结束后合并表固化，编码时按创建顺序重放规则，解码时按 ID 查字节并还原 UTF-8。常见词可成为一个 token，罕见词拆成可复用子词，且不会产生 `<UNK>`。
- 🔧 **生产分词规则**：纯 BPE 会跨空格粘连，因此 `cl100k_base`（GPT-4，约 10 万 token）和 `o200k_base`（GPT-4o，约 20 万 token）会先切分小块再运行 BPE：保留标点独立、数字按 1 到 3 位分组、允许单词吸收一个前导空格，并保留 `<|im_start|>`、`<|im_end|>` 等控制 token 绕过 BPE。
- 📊 **跨语言实测**：在 tiktoken 的 8 个样本中，英语散文均为 36 token；意大利语从 `cl100k_base` 的 54 降到 `o200k_base` 的 52，仍约为英语的 1.44 倍；日语从 79 降到 54，减少 31.6%。`o200k_base` 多出的词表容量主要改善了非拉丁文字，英语和 TypeScript 基本不变，每 token 字符数从英语的 5.47 降到日语的 1.44。
- 📦 **JSON 与 UUID 成本**：删除缩进后，同一份 JSON 在 `cl100k_base` 从 79 token 降到 42，减少 46.8%；在 `o200k_base` 从 81 降到 45，减少 44.4%。更大词表在 JSON 上反而可能消耗更多 token，因为 `o200k_base` 将更多词表槽位给了多语言文本。随机 UUID 平均仅 1.95 字符每 token，500 个数据库 UUID 就超过 9,000 token，建议在提示中换成短整数 ID 并在代码中映射。
- 🐛 **字母计数与数字**：`strawberry` 被切成 `['str', 'aw', 'berry']` 或 `['st', 'raw', 'berry']`，模型看到的是少量子词 ID 而非 10 个字母，因此计数必须依赖记忆中的拼写；`1234567890` 被切成 3 位一组，前面新增一位会让所有分组移位，因此字母计数、字符串检查和多位数运算应交给普通代码。
- 🔍 **空格与大小写敏感**：`tokenization` 以 `token` 开头，而带前导空格的 ` tokenization` 以 ` token` 开头，`yes`、`Yes` 和 ` yes` 是不同 token ID；使用 `logit_bias` 或读取 `logprobs` 做分类时应合并大小写并去除首尾空格。原始补全提示末尾的孤立空格会生成单独的 `' '` token，训练中更常见的是 `[' is', ' Rome']` 这类形式，因此模板应裁剪尾随空白。
- 🛠️ **工程实践**：工具应返回紧凑 JSON，避免 `JSON.stringify(data, null, 2)` 的格式化输出在多轮对话中反复发送并挤占 `prompt caching`；token 预算应使用 `tiktoken` 或厂商端点计算，而不是用 `length / 4` 猜测；为意大利语、日语等非英语内容单独预算，并在原始补全提示中去除尾随空格。
- 🎯 **优化重点**：不值得把短提示缩写成晦涩简写来省 20 token，真正影响账单的是工具输出、RAG 分块和长聊天历史；也不要为了省 token 压缩源代码，因为 Python、YAML、TypeScript 的缩进有语义，而现代 tokenizer 已能较好压缩空格。

### [在Django中使用Q构建动态查询集 : Juha-Matti Santala](https://hamatti.org/posts/crafting-dynamic-querysets-with-q-in-django/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

这篇技术文章介绍作者在 Pokémon TCG 卡牌搜索引擎中，使用 Django 的 Q 对象把用户输入解析结果动态组合成复杂 queryset 过滤条件，并展示如何按查询限定符生成、取反和跳过无效 Q 对象；作者强调实现仍处早期，安全与错误边界尚未完全定型，后续还会优化查询性能。

- 🧩 **解析到 Q 列表**：`create_q_from_query` 先调用 `parse_query` 解析用户查询，再遍历 `query.params`，把每个查询参数转换为一个 `Q` 对象并收集到列表中。
- 🔍 **按限定符定制**：无 qualifier 时用 `name__icontains`、`set__name__icontains`、`set__ptcgo_code__icontains` 或 `number` 匹配；`pokemon` 限定符附加 `supertype="Pokémon"`；`evolves_to` 先按名称精确查找 `Evolution`，存在时生成 `evolves_to__in` 条件，不存在时返回空 `Q()`。
- 🔄 **取反与兜底**：查询参数标记为不包含时用 `q = ~q` 反转条件，例如 `-pikachu` 排除 Pikachu；未专门处理的限定符会以 `f"{qualifier}__icontains"` 构造兜底条件。
- ✅ **跳过空条件**：每个参数处理结束后用 `if q` 判断，避免把空 `Q()` 或无操作条件加入最终列表。
- ⚙️ **组装 queryset**：视图中若存在查询条件，就从 `Card.objects.all()` 开始逐个执行 `qs.filter(q)`；没有查询时返回 `Card.objects.none()`。
- ⚠️ **早期限制**：作者说明代码仍在早期开发，搜索选项和设计未锁定，错误边界与安全尚未完全处理；当前只有一个用户，因此有意在安全与完整错误处理之间做取舍。查询构建性能、额外 SQL 或低效查询的优化留待后续基准测试和调试。

### [- YouTube](https://www.youtube.com/watch?v=NZ87ZO9WPIs&utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

提供的正文仅包含 YouTube 网站页脚导航与版权信息，未包含可整理的技术新闻或产品更新内容。

- ⚠️ **内容缺失**：正文只有「簡介」「新聞中心」「版權」「聯絡我們」「創作者」「刊登廣告」「開發人員」「條款」「私隱」「政策及安全」「YouTube 的運作方式」「測試新功能」等页脚链接，以及「© 2026 Google LLC」，没有可提炼的版本、功能、机制或影响范围。
- 🔍 **处理建议**：如需生成技术周刊摘要，请补充实际文章正文，而非网站导航或页脚文本。

### [用笔记本电脑在电视上播放电影 - Giampaolo Rodola](https://gmpy.dev/blog/2026/play-movies-from-laptop-on-tv?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

一位用户为简化旧 Sony Bravia 电视的观影流程，移除 Google 相关组件后，改用笔记本电脑通过 HTTP 向电视上的 VLC 推流。核心是编写支持 Range 请求的 Python HTTP 服务，以便 VLC 在拖动进度时能从指定位置读取影片；再通过 adb 让电视上的 VLC 打开该 URL，并解决了字幕必须保存在电视本地的问题。随后这些步骤被整合进一个脚本，并加入 KDE Dolphin 右键菜单，从而免去拷贝到 U 盘的步骤。

- 🎯 **目标与方案**：此前每次看电影都要把文件复制到 U 盘再插到电视上。作者利用电视已安装的 VLC，通过 Media → Open Network Stream 播放网络流，在笔记本上启动 HTTP 服务，再用 adb 让电视上的 VLC 播放该 URL。
- 🧩 **支持拖动进度的 HTTP 服务**：Python 标准库的 http.server 无法满足需求：VLC 每次向前或向后拖动进度都会断开连接，并从新位置重新请求影片，而 http.server 总是从头发送，导致无法 seek，相关问题自 2020 年起仍未解决。自定义 Handler 解析 Range 请求头中的 bytes=起始值-，返回 206、Content-Range 和 Content-Length，并从对应位置读取文件；VLC 在 seek 时断开连接产生的 BrokenPipeError 和 ConnectionResetError 被忽略。
- 🛠️ **电视端启动方式**：需要开启电视的 Debug ADB 模式，在笔记本安装 adb 并确保电视安装 VLC。已知电视 IP 为 10.0.0.100、笔记本 IP 为 10.0.0.5 时，先执行 adb connect 10.0.0.100:5555，再用 adb shell am start 启动 org.videolan.vlc/.gui.video.VideoPlayerActivity，并通过 android.intent.action.VIEW 传入 http://10.0.0.5:8099。可在笔记本上先用 vlc http://127.0.0.1:8099/movie.mkv 验证机制。
- 📝 **字幕限制与处理**：VLC 支持 subtitles_location extra，但只接受电视本地的路径，指向笔记本的 URL 会被忽略。因此需要先用 adb push 把同名 .srt 复制到电视，例如 /sdcard/Download/movie.srt，再在 am start 命令中通过 --es subtitles_location 传入该路径。
- ⚙️ **一键脚本 tvplay.py**：脚本自动通过 UDP socket 连接电视端口 9 来获取笔记本在电视网络中的 IP，启动监听 8099 端口的 ThreadingHTTPServer，检测到同名 .srt 时将其推送到 /sdcard/Download/tvplay.srt 并传入 subtitles_location，然后调用 adb 启动 VLC。按 Ctrl+C 或在终端关闭触发 SIGHUP 时，脚本会执行 am force-stop 停止 VLC，并删除电视上的字幕文件。
- 🎨 **Dolphin 右键集成**：作者为 KDE 添加了 Play on TV 菜单项，文件保存为 ~/.local/share/kio/servicemenus/tvplay.desktop 且需 chmod +x，否则 Dolphin 会忽略。该菜单项匹配 video/*，通过 konsole 运行 tvplay.py 并传入 %f，在打开的终端中按 Ctrl+C 即可停止播放。

### [当 Python 在 Postgres 基准测试中领跑时](https://richyen.com/postgres/2026/12/14/benchmarking_the_python_benchmark.html?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

文章通过同一套 Postgres 基准测试比较 Python 与 Go 压测程序，发现 Python 单进程多线程下大量会话处于 idle in transaction 并等待 ClientRead，吞吐显著低于 Go；进一步用多进程和 free-threaded CPython 关闭 GIL 验证，确认 GIL 是重要瓶颈之一，提醒基准测试工具本身不能成为数据库性能的限制。

- 🧪 **基准现象**：Python 压测器为每个连接开一个线程，循环执行 `BEGIN`、语句、消费结果和 `COMMIT`；在 30 GB 数据集、128 连接、约一小时运行中达到 1,309 transactions/sec，59 次 `pg_stat_activity` 采样平均有 106 个会话同时处于 idle in transaction 且等待 `ClientRead`，按 `pg_stat_database` 计算为每次提交 81.6 ms 事务内空闲。
- ⚡ **Go 对照**：同一运行 VM、数据库集群、schema、查询和连接数下，Go harness 达到 21,405 transactions/sec，为 Python 的 16.35 倍，事务内空闲降至每次提交 2.5 ms，说明差异不在数据库侧。
- 🔄 **多进程拆分**：在 CPython 3.12.3 和 Psycopg 3.3.9 的 binary 实现下，每个 writer 预热 40 个事务并测量 320 个事务；1 进程 128 连接为 1,249 TPS、76.8 ms/commit，8 进程各 16 连接提升到 6,655 TPS、4.7 ms/commit，吞吐约 5.3 倍。
- 🧩 **GIL 机制**：CPython 线程可重叠网络 I/O，但同一解释器一次只能执行一个线程的 Python 字节码；短事务频繁唤醒线程消费结果并发送下一条命令，线程会排队等待解释器，即使 VM 仍有空闲核。原始 Python 进程最忙 CPU 样本不足 16 vCPU 的 12%。
- ✅ **关闭 GIL 验证**：使用 free-threaded CPython 3.14.10、Psycopg 3.3.9 的 Python 实现，以 `PYTHON_GIL` 切换 GIL，在 1 进程 128 连接下，GIL 开启为 338 TPS、每次提交 301.7 ms 事务内空闲，关闭后为 5,666 TPS、4.1 ms，吞吐提升 16.7 倍。
- ⚠️ **实现注意**：检查 GIL 状态应在导入驱动之后调用 `sys._is_gil_enabled()`，因为扩展可能在加载时重新启用 GIL；测试可通过 `PSYCOPG_IMPL=python` 选择 Psycopg 的 Python 实现。
- 🎯 **结论**：作者认为 Python 的易用性和普及度不应掩盖其对压测结果的影响；要准确刻画数据库性能，必须确保压测工具本身没有先成为瓶颈，而 Go/Python 原始差距中有多少由 GIL 解释仍是开放问题。

### [在 DigitalOcean MicroVMs 上构建 AI 智能体值班团队 | DigitalOcean](https://www.digitalocean.com/blog/ai-agents-incident-response-microvms?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

DigitalOcean 工程团队以 AI 值班代理团队为例，展示如何用 MicroVMs 将每个代理或子代理的工作隔离在独立 Firecracker 虚拟机中，并配合检查点克隆、Action Gateway 策略审批与暂停计费，实现可审计、抗提示注入且等待成本低的代理基础设施。

- 🧩 **基础设施**：每个 MicroVM 在独立轻量 Firecracker 虚拟机中运行容器镜像并拥有独立内核，可从已准备好的检查点快速热启动，空闲时暂停并在下一次请求时恢复内存、文件和进程。运行期间按秒计费，暂停后仅磁盘计费。Direct MicroVMs 面向自选框架和 harness 的团队，Managed Agents 则代管 harness、工具访问与扩展，每个会话同样运行在独立 MicroVM 中。
- 🛡️ **访问与出网**：访问 MicroVM 端点必须携带 `microvm:access` 范围的团队 API token，或仅能访问单个 MicroVM 的独立 token；二者都不能创建或删除 MicroVM。VPC 中未配置 NAT 网关的 MicroVM 无互联网访问，公网模式下可按域名或 IP 配置出网白名单。
- 🧭 **代理编排**：团队包含六个代理、四种职责：事件指挥官读取告警、分派任务并撰写复盘；Metrics、Change、Infra 三名调查员并行只读调查；修复代理是唯一可请求外部变更的角色；验证代理独立检查修复结果。指挥官和修复代理运行在受信任控制平面，调查员与验证代理各自使用独立 MicroVM。指挥官使用 Claude Sonnet 4.6，其余角色使用 Claude Haiku 4.5，模型由 DigitalOcean Serverless Inference 提供。
- ⚙️ **沙箱集成**：使用 LangChain Deep Agents 的 `create_deep_agent(model=model, backend=backend)`，返回普通 LangGraph 图，后端决定文件与命令运行位置。调查员通过 `FilesOnly` 后端访问自己的 MicroVM，只能读写文件、不能执行 shell；模型可选择调用固定的分析脚本，但不能改变脚本行为。外部数据工具运行在 MicroVM 外，经 Action Gateway 读取提交历史、经 HTTP 读取指标后写入 `/data/`；MicroVM 内不保存任何外部系统凭据，仅保留该 MicroVM 专属的文件与命令服务密钥。
- 📦 **检查点克隆**：`TemplateCache` 与 `build_template` 将准备好的环境、依赖安装命令和辅助脚本固化为 MicroVM 检查点，告警发生时可同时克隆三个调查员沙箱。模板按输入哈希标识，输入变化会重建；检查点以存储形式保存而非运行中实例，因此不占用团队 MicroVM 配额，适合承载较重的预装环境。
- 🔑 **策略审批**：Action Gateway 在代理之外持有 GitHub 和 DigitalOcean API 凭据，并按 `allow`、`ask`、`deny` 三档执行策略：只读操作放行，Droplet 恢复进入人工审批，Droplet 删除直接拒绝。审批中断会转为 LangGraph interrupt，审批台自行查询 Droplet 与快照名称并在用户决定后以独立 token 恢复图。所有允许、询问、批准和拒绝动作均写入审计日志；生产环境建议接入 SSO 并为破坏性操作增加第二名审批人。
- 🔄 **暂停计费**：等待人工审批时，运行中断会在数秒内暂停本次调查使用的所有 MicroVM，保留内存、文件和进程，只收取磁盘费用。由于启用 `on_demand=True`，调查员仅在角色再次被调用时唤醒；若编排进程在暂停前崩溃，每个 MicroVM 会在空闲超时后自动暂停，本示例中为 10 分钟。
- ✅ **验证与防注入**：修复后由独立验证代理在自身 MicroVM 中采样 `/health` 并运行脚本，仅返回 `healthy` 或 `not_healthy`；只有健康结论才关闭事件，随后指挥官生成包含时间线、根因、处置和后续事项的 Markdown 复盘。最后的删除 Droplet 指令会被策略层拒绝。文章假设模型可能被提交信息或日志中的提示注入欺骗，但调查员只读、指挥官无基础设施工具、所有变更必经策略层，因此注入最多浪费事件处理时间，不能直接执行破坏性动作。
- 🐛 **故障隔离**：在单个 MicroVM 中执行 `rm -rf --no-preserve-root /` 后，该沙箱无法运行 `ls`，但同级 MicroVM 文件保持不变且宿主机不受影响；启用 `--heal` 后会删除损坏实例并在下次请求时从模板重建。检查点被删除时模板缓存会重建一次并重试；编排进程崩溃时 MicroVM 会自行暂停，清理脚本只删除本次运行创建的资源。文章建议将指挥官放在值班工具所在环境，并把 MicroVM 部署在与被监控服务不同的区域。
- 🧪 **运行与扩展**：本地模式用本地目录模拟 MicroVM，并模拟 Droplet 和 Action Gateway，只需模型密钥，但代理命令会直接在本机执行，应使用一次性目录。真实运行需配置 `DO_MICROVM_API_TOKEN`、仅含 `microvm:access` 的 `DO_MICROVM_ACCESS_TOKEN` 和 `DO_MICROVM_IMAGE`，另需 Action Gateway token、公开演示仓库和 Droplet；暂停的 MicroVM 仍计入团队配额，示例 API 标记为实验性。另一种模式让每个完整代理运行在独立 MicroVM 的 LangGraph Agent Server 中，仅携带自身模型密钥和角色 token，外部操作由沙箱外的中继执行；该模式应使用专用团队，因为团队级 `microvm:access` token 可访问团队内所有 MicroVM。

### [通用脑模型 | Meta FAIR](https://aidemos.atmeta.com/universal-brain/blog/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

研究团队发布跨设备脑活动基础模型 Universal Brain Model，并推出新基准 NeuralBench；模型基于 113,000 小时、526 项研究、逾 35,000 人的五类神经影像数据训练，在每种设备的 74 项任务上均排名第一，显示统一建模脑活动可连接认知与临床神经科学研究。

- 🚀 **模型与基准发布**：发布 Universal Brain Model 与 NeuralBench，覆盖 EEG、MEG、iEEG、fMRI 和 fNIRS 五类设备，包含 74 项任务；模型、代码和基准均开放。
- 📦 **训练数据规模**：模型学习 13 年积累的 113,000 小时记录，来自 526 项研究和超过 35,000 人，覆盖五类神经影像设备。
- 🧩 **预训练机制**：同一编码器读取所有设备；训练时隐藏每段记录的四分之三并预测被隐藏的活动，同时预测受试者看到或听到的内容。解码器仅用于预训练，下游任务再适配编码器。
- ⚡ **规模扩展性**：在每种设备上，更大模型都能更准确地补全被隐藏的脑活动，并在训练过程中持续改进，NeuralBench 得分也随之提高。
- 📊 **基准结果**：与 60 个现有模型在 NeuralBench 的 74 项任务上比较，Universal Brain Model 在五类设备上均排名第一，并在大多数领域领先。
- 🔍 **神经科学解析**：经模型读取后，同一批记录在 12 项任务中的 10 项上比原始记录更能区分任务，并更清晰地显示大脑处理图像、语音和运动的空间位置与时间进程；评估使用留出数据。
- 🎯 **解码示例**：在 Brain2Qwerty 的 MEG 打字数据上，可仅凭脑记录解码受试者输入的西班牙语句子；在图像任务中，可从 100 张图像中找出受试者看到的一张。
- 🧪 **临床应用**：睡眠分期在 31 个夜晚达到 79% 平衡准确率，高于频带功率读出方式的 69%，且模型未见过这些受试者；在 9 名患者的真实头皮 EEG 中，以每小时 1 次误报为代价检出 82% 的癫痫发作，训练未使用这些患者的记录。

### [GitHub - Gradiated/grad：面向开发者的开源后训练栈。训练、评估并交付特定任务模型。· GitHub](https://github.com/Gradiated/grad?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

grad 是面向开发者的开源后训练栈，当前处于 Beta，目标是把生产轨迹和自有数据训练成 100M-27B 参数的任务专用小模型，并完成评估与部署。它既可本地运行、在 Kubernetes 自托管，也可使用 Gradiated 托管服务；用户保留数据和模型所有权，并可选择自行提供服务。

- 🚀 **项目定位**：grad 面向模型路由、安全分类器、决策模型和嵌入等场景，主张用合适上下文训练的小模型替代昂贵的前沿模型；当前 Beta 阶段，API、CLI 参数和 recipes 可能随版本变化。
- 🧩 **训练配方**：已提供 RouterRecipe、DecisionModelRecipe 和 SFTRecipe，分别训练模型路由器、结构化决策模型和监督 LoRA 微调模型；DPORecipe、GRPORecipe、CartridgeRecipe、EmbeddingRecipe、DistillRecipe 标注为即将推出。数据可来自 JSONL/Parquet、Hugging Face，或 Langfuse、LangSmith、Braintrust、PostHog 等轨迹源。
- 🛠️ **自定义训练**：Trainer API 将训练循环、数据加载和环境代码留在本地，把权重更新放到云 GPU；支持 forward_backward、optim_step 和 export，并内置 GRPO、DAPO、Dr. GRPO、GKD、SDFT 等训练方法。
- ⚙️ **本地训练**：grad train --local 或 --direct 可直接训练，无需登录、Docker、Node.js 或 Grad 服务；自动检测设备并支持 --device cpu/mps/cuda:0/rocm:0、--plan、--json、--resume 和 CUDA 上的 --qlora 4-bit NF4。直接训练不产生 Grad 费用，但服务端标注、检查点评估任务和云端预算需要排队运行；切换目标不会上传本地文件。
- 📦 **产物与部署**：运行会生成 plan.json、metrics.jsonl 和 canonical artifact.grad.tar.gz；可用 grad serve 提供本地回环 /v1/chat/completions，也可导出 merged_hf、peft_dir、gguf 或 ollama 格式并推送到 Hugging Face。LoRA 产物也可下载后用 vLLM 或 SGLang 部署。
- 🏢 **本地服务与自托管**：grad local 包含 CLI、grad-server 和 Valkey，首次启动会校验并下载 PostgreSQL 17，使用私有 Unix socket，并提供队列、仪表盘、评估、指标、取消和产物下载；自托管版本要求 PostgreSQL、S3 兼容存储，多 API 副本还需共享 Valkey，并可在 Kubernetes 上部署。
- 🔄 **SDK 与 CLI**：提供 Python 的 grad-sdk、TypeScript 的 @gradiated/grad、Go 和 Rust SDK；CLI 可通过 Homebrew、cargo install --locked grad-cli@0.5.2 或 GitHub Releases 安装，所有命令支持 --json，且内置 grad docs list 文档查询。

### [GitHub - couchmix/couchmix：面向玩家和构建者的现代、开放控制台 · GitHub](https://github.com/couchmix/couchmix?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

Couchmix 是一个面向玩家和开发者的开源游戏主机控制台项目，目标是把单板计算机（SBC）、迷你 PC 或手持设备变成可安装、运行和开发游戏的主机。仓库展示了其 ARM/x86 硬件支持、GitHub 游戏分发、主流手柄兼容、家长控制以及开发套件工作流，并采用 MIT 许可。

- 🎯 **项目定位**：Couchmix 将单板计算机（SBC）、迷你 PC 或手持设备转化为开源游戏主机，同时面向玩家和游戏构建者。
- 💻 **硬件覆盖**：支持 arm64 与 x86-64；已测试设备包括 x86-64 PC、Raspberry Pi 5、Radxa ROCK 5C、Orange Pi 5B 和 AYN Odin 2 Portal。
- 🔗 **游戏分发**：可从 GitHub 直接安装游戏并通过 GitHub 发布；支持在 itch.io 售卖游戏或通过 GitHub 接受打赏。
- 🧩 **手柄兼容**：兼容 Xbox、PlayStation 和 Switch Pro 控制器，可用作游戏输入设备。
- 🛡️ **家长控制**：可为游戏和互联网访问设置家长控制。
- 🛠️ **开发套件**：Couchmix dev kit 可在 Linux 或 Apple silicon Mac 上通过 `curl -fsSL https://couchmix.gg/install.sh | sh` 安装；Windows 需使用 PowerShell 7 运行安装脚本。
- ⚙️ **开发部署**：用 `couchmix new my-game` 创建项目；在控制台开启 Settings → About → Developer mode，用 `couchmix find` 与 `couchmix pair --development` 配对；启动 Docker 后运行 `couchmix dev` 部署游戏。
- 📝 **许可与商标**：项目以 MIT License 开源，按原样提供且无保修；Couchmix 名称和 logo 为 Weldloop LLC 商标。

### [开源网络爬虫 — 2scraper](https://2scraper.com/?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

2scraper 汇集了 65 个按网站拆分的公开爬虫仓库，每个仓库只面向一个站点，并记录支持的页面、采集字段、安装步骤和输出格式。项目提供可本地运行的 Python 实现、JSON/CSV 结构化输出，以及 Playwright、Selenium、Puppeteer、直接 API 和 Scraping Browser API 等多种执行路径，并针对分页、动态内容、代理、指纹和 CAPTCHA 流程提供可选配置，目标是减少针对站点逆向和基础设施搭建的时间。

- 📦 **65 个公开爬虫**：按主要用途分为电商与零售 24 个、分类信息/房产/旅行 11 个、社交媒体与视频 9 个、金融市场 6 个、出版与社区 5 个、商业数据与评论 4 个、招聘 3 个、食品配送 1 个、体育 1 个、公共记录 1 个。
- 🧩 **一仓一站**：每个仓库只针对一个网站，并说明支持的页面、采集字段、安装和输出；各仓库支持范围不同，README 是引擎、语言地区、字段和基础设施要求的最终依据。
- 🚀 **开箱运行**：克隆仓库并按 README 的 quick start 操作即可在自己的机器上采集数据；仓库通常包含可运行的 Python 实现和命令行示例。
- 📊 **结构化输出**：默认提供可预测的 JSON 或 CSV 记录，并附带字段说明、Schema 和样本输出，便于直接检查和使用数据。
- ⚙️ **多执行路径**：可按目标站点选择 Playwright、Selenium、Puppeteer、直接 API 或 Scraping Browser API 等执行方式。
- 🛡️ **真实站点适配**：针对目标站点需要，处理分页、动态内容、代理、浏览器指纹和 CAPTCHA 流程；CAPTCHA 仅在页面确实被拦截时处理，支持 reCAPTCHA、Turnstile 等。
- 🔑 **可选付费服务**：2Captcha 的 CAPTCHA 解决、通过 CDP 提供的托管 Chromium Scraping Browser API、经 `2prx` 轮换的住宅代理和每次运行保持一致的设备指纹均为可选集成；除非仓库明确说明，付费服务不是必需，一个密钥可覆盖四项服务。
- 💡 **代表爬虫**：Amazon 支持 21 个站点市场的搜索、畅销榜、商品页和评论；YouTube 通过普通 HTTPS 获取评论、回复、视频元数据和搜索且无需 API key、配额或浏览器；Catawiki 无需密钥、代理或账号；StockX 从自身 payload 提取最低卖价、最高买价和最近成交价；Transfermarkt 覆盖 5 个站点；Medium 无需密钥和代理。
- 🗓️ **三步流程**：先在 scraper directory 选择目标网站，再打开对应仓库并按 README 的 quick start 操作，最后在本地运行，并根据该目标的文档增加浏览器、代理或 CAPTCHA 配置。
- 🏢 **自有基础设施**：所有爬虫均运行在用户自己的基础设施上；缺少目标站点时可提交包含网站、所需页面、字段和预期规模的请求，私有或定制提取项目可通过 inquiry 发起。
- ⚠️ **合规使用**：项目要求负责任地使用采集数据，并遵守目标网站条款和适用法律；发现 bug 时应在对应爬虫仓库提交 issue，并附上 URL、命令和相关日志输出。

### [GitHub - sipyourdrink-ltd/hireex：用于求职的本地工作空间。查找职位、与你的简历进行对比并跟踪申请进度。可自带 AI，也可完全不用。求职者免费使用。https://hireex.ai · GitHub](https://github.com/sipyourdrink-ltd/hireex?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

Hireex 是一个本地优先的求职工作区，面向求职者收集职位、将职位与简历对比并跟踪申请，用户可选择本地模型、自有云端 API 或完全关闭 AI，数据默认保留在自己的安装中。项目近期强化了本地模型与 Docker companion、匹配评分 v2、来源准入和隐私控制，同时以 Hireex Job Seeker License 1.0 提供源码可得的非商业许可，适合关注数据主权和可自托管求职工具的用户。

- 🎯 **项目定位与许可**：Hireex 面向求职者提供职位收集、简历匹配、申请跟踪和笔记管理，默认数据在本机；许可为 Hireex Job Seeker License 1.0，源码可得但非开源，个人求职和向他人免费运行可用，禁止商业使用，免费服务不得收支付信息或收集营销/分析数据。
- 📦 **本地安装**：新安装需 Git 与 Docker Compose，推荐执行 `docker compose -f compose.lite.yml up --build -d`，待 `http://localhost:8080/api/healthz` 就绪；Compose 绑定 `127.0.0.1`，数据在 `hireex-lite-data` 卷，默认无登录模式应保持端口私有。也可用一行脚本安装固定为 `v0.5.5` 的发布镜像。
- 🧠 **AI 与模型选择**：可在 `Settings → AI and models` 选择关闭 AI、Ollama、Apple Foundation Models、OpenRouter、Hugging Face、Cloudflare Workers AI 或兼容 API；Ollama 可选已安装、建议或自定义模型，Apple 需兼容 Mac 与 Apple Intelligence，Docker 需单独配置 Mac companion。保存密钥只配置 provider，需用 `Test model` 验证；远程 provider 可能计费且失败时不静默切换，Ollama 下载需确认且不改变当前 provider，远程 CV 提取需逐次明确同意，模型地址由 Hireex 服务端解析，Docker 内 `localhost` 指容器。
- 📊 **匹配评分 v2**：当前 v2 评分将正向维度、惩罚、风险、摩擦和年龄分开，并区分必需、偏好和未知条件；模型生成证据与标准，分数按确定性规则计算，用户应查看原始职位后再行动。近期本地模型变化包括 Apple Foundation Models 就绪检查与 Docker companion，以及四个建议 Ollama 模型与已安装/自定义模型并列。
- 🔍 **岗位来源**：所有来源默认关闭，注册表包含 Greenhouse、Lever、Ashby、RemoteOK、SmartRecruiters、Workable、Rippling、Airtable 和内置 Jobicy 适配器；Airtable 可导入获授权的 CSV，实时导入需自有 view URL 和授权 API，Jobicy 无需密钥但共享刷新间隔，过早重试显示 deferred。LinkedIn 标为不可用且不包含 scraper，可选适配器须通过 version/hash allowlist，随意放入 Python 文件不会安装来源。
- 🔗 **本地 Agent 与 MCP**：本地 MCP server 通过 HTTP 暴露 setup、模型控制、来源选择、discovery 和 job review 等工具，`tools/list` 可查看当前连接暴露的工具；Claude Code/Claude 插件可使用 hireex-setup 与 job-search skill，后者最多审阅三条已收集职位并建议一个待确认问题，必要时点名调用 `find_jobs_to_review`。浏览器-only 助手无法访问本机 localhost，需使用已连接的本地客户端，并可用仅 review 工具限制连接权限。
- 🛡️ **数据与隐私**：默认将 profile、职位、笔记和设置保存在运行 Hireex 的机器；上传 CV 文件字节不持久化，onboarding 提取草稿 24 小时后过期，远程模型只接收请求所需文本且远程 CV 提取需显式确认。API 密钥保存在每用户私有设置中，不出现在 API 视图或导出；隐私控制提供脱敏导出和键入确认的删除，共享职位在账户数据删除后仍保留，无法删除的记录会报告为 retained，项目不收集中央 CV/profile 副本。
- 📈 **求职工作流**：职位支持卡片、列表、表格、搜索、筛选、保存视图和详情抽屉；申请状态包括 saved、applied、interview、offer、rejected、skipped，并支持笔记、历史、归档和撤销；发现任务支持手动运行、暂停/停止/恢复、去重和可选计划任务。另有浏览器内回复检查，用英语、俄语和希伯来语常见短语辅助判断，无需邮箱连接或 AI 设置，消息留在浏览器；打开原始职位不会自动标记为已申请，界面支持英语、俄语和希伯来语。
- 🔄 **升级与回滚**：升级前记录当前源码 revision 和镜像 ID，停止 Hireex 并完整备份 `hireex-lite-data` 卷及其生成密钥，先验证备份可恢复再更新源码和重建，保留原始备份与镜像直到升级安装通过就绪检查和数据检查。启动会应用数据库迁移，换回旧镜像不会撤销迁移；回滚需将上一应用镜像与兼容的升级前数据备份恢复到独立卷，不能把 `docker compose down -v` 或删除数据卷作为升级步骤。
- ⚠️ **部署限制**：Lite 不迁移旧 `docker-compose.yml` 和 `compose.public.yml` 的数据卷；`compose.public.yml` 需要私有 API 镜像和检出代码构建 Web，SMTP 必须显式配置且绿色测试不等于真实投递。合成演示模式使用隔离的一小时身份、会话复用、过期清理和全局 1000 身份上限；远程多用户部署需要认证模式和运维配置，不得暴露无密码本地模式。项目没有计费，模型调用使用用户自己的 provider 密钥或本地模型，评分只辅助审阅，不保证适配或录用。
- ⚙️ **技术架构与 CI**：本地 Docker 镜像将 Python 3.12/FastAPI、PostgreSQL 17（pgvector）、Redis 和 Next.js 静态导出服务运行在一起，并由同一应用提供 UI 与 API。CI 检查后端、前端、迁移、provenance 和原生适配器验证；镜像检查覆盖 AMD64/ARM64 构建与冒烟测试但不发布到 registry；Lite 发布流程在发布检查后发布 `hireex-oss`，手动 `docker.yml` 流程面向私有 `hireex-api` 和 `hireex-web` 包。

### [GitHub - Elfonie/TypePatchLLM：在 Ghidra 中本地恢复 C 和 C++ 类型。通过 MCP 从你的编码代理查询已保存的结构体。类型恢复无需 API 密钥。· GitHub](https://github.com/Elfonie/TypePatchLLM?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

TypePatchLLM 发布 v2.0 本地类型恢复方案，面向 Ghidra 和 MCP 编码代理：用 1.7B 量化模型（1.16 GiB）在本地从 stripped 二进制恢复 C/C++ 结构体、指针和 vtable，覆盖 x64、x86、ARM64、ARM32/Thumb-2、MIPS32、PowerPC32、RISC-V 及 Rust；推理无需 API key 或云端 token。核心变化是 v2.0 模型与插件/stitcher 工作流配合，在保持本地离线可用的同时提升类型与指针恢复效果，并提供可复现基准、安装包和 agent 演示。

- 🚀 **本地推理**：v2.0 的 1.7B 模型以 Q4 量化后约 1.16 GiB，负责类型、指针和 vtable 恢复；模型权重来自 LiquidAI/LFM3-1.7B，Ghidra 插件和 MCP 均可查询保存的结构体，推理不需要 API key 或云 token。
- 🧩 **恢复机制**：Ghidra 插件提取反编译代码、内存访问和调用关系；确定性静态证据标记器结合控制流活性跟踪提取指针、API、vtable 和存储线索，模型输出锁定到观测偏移的受限 JSON patch；stitcher 合并调用者与被调用者的兼容布局，并执行第二轮过程间处理，最后由 Ghidra 应用类型并重新反编译。
- 📊 **基准表现**：在 967 个未见 stripped 函数、零基准重叠的评估中，200 个 C++ -O2 held-out 函数达到 92.1% field kind accuracy 和 98.0% pointer precision；相对 Qwen4-35B-A3B high thinking，磁盘占用约 1/28、吞吐约 11.5 倍。
- ⚡ **成本对比**：15 个 TinyXML2 函数上，v2.0 在 Intel Arc B580、4 workers 下用 12.53 秒和 $0.00 将原始指针解引用从 87 降到 0，匹配 Mistral Large 4 的 138.06 秒和 $0.1364。
- 🛠️ **安装条件**：交互式 Ghidra 插件需要 Python 3.12+、Ghidra 12.2 与 JDK 25、`llama.cpp` 的 `llama-server` 在 PATH 或设置 `TYPEPATCH_LLAMA_SERVER`；安装 `typepatch-2.1.0` wheel 后执行 `typepatch setup`、`typepatch serve`，首次启动会下载 1.16 GiB v2.0 Q4 模型和校准文件到 `~/.cache/typepatch/` 并校验 SHA-256，再通过 ZIP 安装 Ghidra 扩展。
- 🧪 **演示与连接**：`python agent_setup.py --demo` 会创建隔离 Python 环境、用样例数据测试四工具 MCP 连接并打印客户端设置，不需要 GPU、模型下载或 Ghidra；插件连接 `127.0.0.1:8765`，模型服务器使用 `127.0.0.1:8080`，可用 `typepatch doctor` 检查，离线前执行 `typepatch download`。
- 🛡️ **使用边界**：类型是预测结果，依赖前应验证指针目标和合并结构体，相同偏移的两个无关结构体可能被误合并；Rust 二进制默认仅将指针/结构体注释写成 EOL 注释（`--rust-comment-only`），Go 二进制由 CLI 干净跳过。
- ⚠️ **校准提醒**：随附的 `typepatch_v1_calibration.json` 一致性阈值基于 v1.0 校准；v2.0 直接提升原始指针精确率和召回率，但在 v2 阈值重拟合前应谨慎看待 v1 阈值。
- 📚 **许可信息**：仓库源码采用 MIT License；模型权重基于 LiquidAI/LFM3-1.7B，并受 LiquidAI LFM Open License v1.0 约束。

### [GitHub - ds-kimi/keytremor：你的 MacBook 能感知你的输入：通过内置运动传感器（加速度计+陀螺仪）读取击键。一个浏览器游戏、完整评估与防御措施。· GitHub](https://github.com/ds-kimi/keytremor?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

安全研究项目 keytremor 以 MIT 许可证公开了 BRUTUS 所描述攻击的独立实现：利用 Apple Silicon MacBook 内置加速度计和陀螺仪（800 Hz 可读）推断键入内容，并配套浏览器游戏、完整评估与实验性防御。发布时在单一受试者、单一 MacBook Air M5 的留一会话测试中，结合加速度计与陀螺仪及语言模型可恢复 87.9% 字符；随后仅通过解码改进在 2026-12-15 和 2026-12-16 分别提升至 91.5% 和 93.0%，凸显无需权限的运动传感器侧信道风险及评估边界。

- 🚀 **开源发布**：项目由 Kimi Kuc 发布，定位为非商业安全研究，包含浏览器游戏、完整评估和实验性防御，面向 Apple Silicon MacBook 用户与安全研究者；它不是苹果官方项目，可用于在自有设备上复现攻击与测试防御。
- ⚡ **传感器暴露**：在 macOS 26.6.2 与 27.3 上，任意应用可无 root、无权限提示、无指示灯地以 800 次/秒读取 Apple Silicon MacBook 的内置加速度计和陀螺仪；作者在 MacBook Air M5 验证，M1 至 M4 未测试。
- 🧩 **识别机制**：按键使机身产生百分之几 g 的弯曲和扭转；小型残差网络从每次按键 130ms 的振动中学习键位特征，语言模型把逐键猜测组合成词，无需麦克风、摄像头或传统 keylogger；`play --sensor-only` 也可仅凭振动找按键但会漏检。
- 🔑 **无权限时序**：`HIDIdleTime` 是任意进程可读的 IOHIDSystem 注册表值，按键时重置，也是 BRUTUS 使用的方法；`kt-hidtime` 约每秒读取 40 万次并用 `CGEventSourceSecondsSinceLastEventType` 过滤触控板和鼠标事件，在 317 键对照中命中 99.7% 按键、精确率 99.7%，84% 在 1ms 内、95% 在 2.85ms 内，最差 4.4ms，且无需 Input Monitoring 或 Accessibility 权限。
- 📊 **发布结果**：单名打字者、MacBook Air M5，12 个会话共 17,458 次标注按键；发布结果使用其中 7 个同时记录陀螺仪的会话（8,212 键，桌面、腿上、毛巾）做留一会话验证。加速度计加陀螺仪首猜 67.9%、前 3 含正确键 88.3%、语言模型后字符 87.9%；仅加速度计为 38.4%、63.9%、55.4%；盲猜为 3.2% 和 9.7%。
- 🔍 **陀螺仪审计**：陀螺仪单独首猜 66.6%，相对仅加速度计贡献 29.5 个百分点；把陀螺仪与按键错位 7.3 秒后降至 35.2%，同会话内打乱后降至 35.0%，说明增益来自按键振动而非时序或会话伪影；加入陀螺仪后的首猜正确率在桌面 70.8%、腿上 70.0%、毛巾 53.5%。
- 🔄 **解码更新**：2026-12-15 在不新增录音、同折分、种子和模型下，以词对语言模型和测试时 AdaBN 将字符从 87.9% 提至 91.5%、首猜从 67.9% 提至 70.2%、前 3 达 90.3%、词级 78.7%；AdaBN 需整个会话且实时游戏未使用，毛巾表面首猜提升约 6 点。
- 📚 **词表更新**：2026-12-16 将词表从 10 本小说约 1.6 万词扩至 Project Gutenberg 英文 Top-100 中至少出现 3 次的 6.1 万词，并剔除与提示文本有 6 个连续词重合的书（如林肯文集）；配合 AdaBN 后字符 93.0%、整词 81.8%、首猜 70.2%，不加 AdaBN 时字符 91.0%。
- 🎯 **评估假设**：字符与词级数字假设按真实 key-down 时间切出每个 130ms 窗口，且语言模型知道按键总数和行结束位置但不知道空格位置；时序可由 `HIDIdleTime` 无权限获得，但尚未用该时序做端到端测量。随机切分同会话数据可得 94.0% 字符，仅用于对比。
- 🛡️ **防御工具**：`keytremor whoreads` 无需 root 列出打开运动传感器的进程；实验性 `shield` 用触控板线性马达以 noise、burst、decoy、sync 四种模式在打字时干扰传感器，强度受限且马达运行不超过 50%，`keytremor stop` 可停止；尚未对抗会带干扰重训的攻击者，不能依赖其防护。
- ⚠️ **限制边界**：结论来自单一打字者、单一机型、单次就坐的 42 行文本（约 2,400 字符，1 点约合 24 字符），跨日、跨机、跨人未测；逐人训练是演示限制而非防御，因为键位引起的机身振动在同型号 MacBook 间一致，资源更充足者可训练通用模型但作者未构建。
- 💻 **隐私存储**：全部推理和训练在本地运行、不上传；`play` 将教学轮次的传感器轨迹和输入字符保存到被 gitignore 的 `data/me/play-*/`，`record` 与 `leakcheck --keep` 使用 Input Monitoring 并可能记录其他应用输入（密码域受 macOS 安全输入保护），`shield` 日志在 `~/.keytremor/`，可用 `rm -rf data/ ~/.keytremor/` 清除。

### [GitHub - R3DRUN3/loop: Kubernetes原生的智能体攻击性框架 · GitHub](https://github.com/R3DRUN3/loop?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

loop 是一个 Kubernetes 原生代理式攻防框架，通过规划器与并行沙箱 worker 围绕共享图协作完成授权外部安全评估等任务，并自动决定下一步、控制 token 预算与终止条件。项目基于 kagent 与 gVisor 代理底座，当前处于早期阶段，已在本地 k3s v1.37 + kagent 1.0.2 和 EKS 集群完成端到端测试，主要面向 API 集成与自定义安全工作流，架构仍可能变化。

- 🚀 **项目定位**：loop 是 Kubernetes 原生代理式攻防框架，主要作为暴露 API 的后端引擎，供团队编程集成并构建自己的安全评估工作流；README 中的脚本用于示例部署与 API 交互。
- 🧩 **核心机制**：用户只给目标，loop-engine 在图变化时唤醒 planner，planner 下发 intent，一组 worker 并行执行并写回观察与发现；引擎负责租约认领、token 预算和基于结论或预算耗尽的终止。
- 🧠 **共享记忆**：graphd 保存资产图、探索图（goal/intent/fact/finding）、锚点与覆盖账本，并兼作引擎工作队列，支持 SQLite 单副本或 Postgres 多副本。
- 🛡️ **安全模型**：planner 与 worker 采用最小权限分离和不相交工具集，写入受 lease 保护，finding 必须有证据；worker 运行于 gVisor 沙箱，工具通过沙箱外 MCP 服务访问公网，禁止私有、集群内和云元数据地址，并由 netguard 与 NetworkPolicy 防护。
- 🔧 **工具服务器**：fetchd、scand、reconsd 以 MCP 工具服务运行，支持网页抓取、nmap 扫描、subfinder、httpx、wafw00f、katana、nuclei 和 ffuf 内容发现，另可选 Tavily 搜索 CVE 与公告。
- 🎯 **范围控制**：run-task.sh 的 --scope 接受空格或逗号分隔的主机、通配符、IP 或 CIDR，所有工具被限制在该授权范围内；未设置 scope 时仅有 loop 的外部目标规则作为边界。
- 🔄 **实时观测**：任务运行中可通过 GET /api/tasks/<TID>/findings 查看结构化发现，findings.sh 实时输出，attach.sh 重新跟随并保存完整报告，stop-task.sh 停止任务且保留已有发现；完整报告由 /api/tasks/$TID/report 返回，?format=json 提供结构化 JSON。
- 📝 **示例任务**：示例要求对 https://demo.owasp-juice.shop/#/ 进行授权 Web 应用渗透测试，产出含 name、severity、description、poc 和 remediation 的专业报告，并在找到至少 7 个已确认漏洞前不停止；报告样例展示 SQL 注入、JWT alg:none 绕过和 mass assignment 提权等发现。
- 🌐 **模型与扩展**：模型通过 kagent ModelConfig 配置，可指向 Azure AI Foundry（默认）、OpenAI、Anthropic 或本地模型；换领域时只替换 worker 工具与提示词，规划器、共享记忆和引擎不变，也可新增 RemoteMCPServer 接入 Jira、仓库、数据仓库或工单系统。
- 📦 **部署与测试**：部署需 docker、k3d、kubectl、kagent CLI、envsubst 和 python3 venv，按 00-cluster、10-kagent、20-model、30-deploy 四个脚本执行；仅 00-cluster.sh 为 k3d 专用，30-deploy.sh <flavor> 支持 k3d、kind、minikube、云集群和 OpenShift。离线测试无需集群或 LLM，python tests/e2e.py 应输出 ALL PASS。
- 🧪 **当前状态**：项目仍处早期，已在本地 k3s v1.37 + kagent 1.0.2 与 EKS 集群完成端到端测试，但可能含 bug 且架构可能变化；docs/status.md 说明已验证与未验证内容，docs/deployment.md 提供部署矩阵与移植性限制。

### [GitHub - pirateface/pirateface\_cli：用于AI模型P2P共享的BitTorrent瑞士军刀 · GitHub](https://github.com/pirateface/pirateface_cli?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

Pirate Face CLI 是一个面向 AI 模型 P2P 分发的 BitTorrent 命令行工具，可将 Hugging Face 模型下载与分享接入 Pirate Face swarm，并通过下载钩子让 `transformers`、`diffusers` 和 `hf download` 自动走 swarm，同时保留哈希校验与 Hugging Face 回退路径。项目还提供流式建种、离线索引、DHT 指针和缓存去重等机制，用于在模型源或站点不可用时继续发现和获取模型。

- 🛠️ **工具定位**：Pirate Face CLI 通过 `uv tool install pirateface` 安装，要求 Python 3.12 或 3.13；`pf download` 可将 HF 模型下载到缓存或 `--local-dir`，也支持 magnet/infohash 原始目标、单文件选择和 `--max-download-rate` 等参数。
- 🌐 **下载钩子**：在运行 `transformers`、`diffusers`、`hf download` 的环境中安装后，下载会优先从 swarm 拉取；文件先按 Hugging Face SHA-256 校验，离线时使用缓存索引并按 torrent piece hashes 校验，模型未在 Pirate Face 列出或 peer 停滞时回退 Hugging Face；`PF_HF_FIRST=1` 可反转为 HF 优先。
- 📦 **做种与提交**：`pf seed org/model [FOLDER]` 可做种模型并在未列出时提交，`--hf-cache` 扫描 HF 缓存，`--comfyui DIR` 按内容哈希匹配 ComfyUI 权重，`--per-file` 默认按 1 MiB+ 文件分 swarm，`--budget 200G` 下载并做种最需要的文件；`pf submit` 可打包提交目录。
- ⚡ **流式建种**：`pf work` 将排队模型从 Hugging Face 流式读入内存并构建 torrent，不把模型字节写入磁盘；默认逐文件处理并定期保存已完成 piece 和未完成文件的 SHA-256 状态，`--hashing-threads N`（1-256，默认 1）可并发下载和哈希同一模型的多个文件，共享租约和限速预算，支持中断恢复与 `--clear-progress`。
- 🔍 **离线索引**：站点 magnet 索引以周度 torrent 镜像到 `$PF_CACHE/index/shards/`；站点不可达时已列模型仍可下载，先按 HF 指纹校验，HF 不可答时按 infohash 指向的 torrent piece hashes 校验；`pf index` 可查看、同步或添加索引，`pf find-model FILE` 按 sha256 查找持有文件的已列模型。
- 🔑 **DHT 指针**：`pf keep` 使用 BitTorrent DHT BEP 44 按 repo id 存储到 torrent 的指针，模型离线后仍可按 repo id 发现 magnet；指针最多保留 4 个 torrent（最新优先），`resolve` 会先查 Pirate Face 的 witness record；指针可被任何人写入，只用于发现而非来源证明，需持续做种。
- ⚙️ **配置与网络默认**：支持 qBittorrent（`QBT_URL`）、Transmission（`TR_HOST`、`TR_AUTH`）、Ollama 模型目录和 `spill >= 0.8.4` 控制 socket；`PF_NO_UPLOAD`、`PF_MAX_UPLOAD_RATE`、`PF_NO_DHT`、`PF_LISTEN`、`PF_NO_INCOMING` 控制上传、DHT 和监听，下载默认启用 DHT、禁用 LSD/UPnP，hook 模式不解析 CLI 标志且 torrent 在 Python 进程生命周期内保持打开。
- 📝 **运维与开发**：其他命令包括 `pf restore` 上传 `.torrent` 修复停滞列表、`pf origin` 追踪本地文件来源、`pf dedupe` 对 HF 缓存重复 blob 硬链接（默认 dry run）；贡献规范要求每个 PR 一个改动，当前不添加测试，`ruff check` 和格式化检查需通过。

### [GitHub - Ziqi/truthlens-openaudit：零依赖 Python 3 OOXML 源数据数值一致性、314 万单元格 OA 基线校准与 Levenberg-Marquardt 生物物理曲线拟合灵敏度审计器（Zenodo DOI：10.5281/zenodo.24943547）· GitHub](https://github.com/Ziqi/truthlens-openaudit?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

TruthLens OpenAudit 发布 v0.5.0：这是一个零依赖、可离线运行的 Python 3 预提交审计与可复现性工具包，要求 Python >= 3.10 且仅用标准库，提供 19 个 CLI 子命令和 19 个只读 MCP 工具。该版本新增 50 位精度 SEM CR/AVE 闭区间与联合注水可行性验证、8 流 PRNG 校验及 2D 分类 Plot Jitter 豁免、64 点仿射二面体向量曲线复用检测，并把公开审计校准扩展到 10,613 条记录、14,390,211+ 个单元格。其意义在于让实验室、编辑部和 AI 代理在数据未离开本机的前提下完成提交前数值一致性与可复现性预检，同时将输出限定为客观的算术、结构和密码学观察，而非指控或裁决。

- 🚀 **正式发布 v0.5.0**：提供 `truthlens-openaudit` v0.5.0 的离线预提交检查能力，依赖为空，支持 Python >= 3.10；包含 19 个 CLI 子命令、19 个只读 MCP 工具，以及 GitHub Action `Ziqi/truthlens-openaudit@v0.5.0`。
- 🧩 **SEM CR/AVE 验证**：`openaudit sem-verify` 对 CB-SEM、CFA、PLS-SEM 的反映性构念测量表执行 50 位 `Decimal` 舍入原像检查，覆盖 `ROUND_HALF_UP` 与 `ROUND_HALF_EVEN`，并用 O(k log k) 分段线性注水计算 `S_max(Q)`、凹割线弦计算 `S_min(Q)`，联合判断 (CR, AVE) 可行性；示例中报告 CR=0.94 与可行区间 [0.6406, 0.6596] 不一致。
- 🔍 **PRNG 与 Plot Jitter 校验**：`openaudit rng-verify` 用双变量 Fourier-Motzkin 仿射区间消元及 Bonferroni FWER 控制（1e-12），比对 8 条参考 PRNG 流，覆盖 Python、NumPy、R、MATLAB 的 MT19937 与 NumPy PCG64；对已披露的 Monte Carlo 模拟，以及正交测量轴并非 PRNG 时的 2D 分类条带 geom_jitter/Prism x-jitter 自动豁免，在 3.36M+ 真实单元格上未出现无法解释的误报。
- 🧩 **向量曲线复用检测**：`openaudit curve-reuse` 从 `.pdf`、`.pzfx`、`.prism`、`.xlsx`、`.csv/.tsv`、`.json` 提取多顶点向量曲线，生成 64 点弦长重采样的 [0,1]^2 仿射不变签名，覆盖 IDENTITY、VERTICAL_FLIP、HORIZONTAL_MIRROR、ROTATE_180 四种轴对齐二面体反射，并采用二次残差复杂度门控及共享对照、图到源数据溯源豁免。
- ⚡ **统计核验与临床试验**：支持精确有理数 GRIM/GRIMMER、零递归 CLOSURE-SPRITE、O(1) 二值 DEBIT 与有限 N 连续 TIDES，覆盖 7 种舍入模式及 N=1..4 的丢番图可实现性；`stat-verify` 可做闭区间 t/F/χ²/Q/r/z 与 p 值、两组 Mean±SD 和 2x2 表验证，`clinical-verify` 可审计 ClinicalTrials.gov v2 JSON 并反演精确 Clopper-Pearson 95% CI。
- 🛡️ **OOXML 与安全防护**：`lint` 对 OOXML 设置流式 ZIP 炸弹限制（文件 <=32 MiB、解压 <=64 MiB、条目 <=2,000、压缩比 <=100:1）及 UTF-8/16/32 防 XXE 的 XML 保护，支持 `--post-correction-check`、堆叠子表分段、0.5 ULP 显示容差、pstdev 警告和公式缓存失步检查；另提供 Prism `.pzfx/.prism` 审计、`.abf/.fcs` 二进制头只读校验、D3 重复块抑制及零版权 T0 Merkle watch ledger。
- ⚠️ **边界与诚实弃权**：所有诊断按观察事实、多舍入/正交分母测试、良性技术解释三部分输出；严格限制 GRIM 的 N*k<10^d，离散 GRIM/GRIMMER/SPRITE 要求 N<=100,000 且 k<=1,000，CLOSURE 覆盖 W<=15 与 N<=5,000（<=50,000 个直方图），DEBIT/TIDES 支持 N<=100,000,000；超预算返回 INCONCLUSIVE_DOMAIN_TOO_WIDE、INCONCLUSIVE_BUDGET_LIMITED 或 ENGINE_LIMIT（退出码 3）。重复块扫描将异质高熵块转至 TIER2_MANUAL_TRIAGE。
- 📦 **验证、复现与公共校准**：仓库提供 1,525 个确定性验证向量、52 个 JS/Python Golden 对等向量、57 个单元测试、500 次随机 SEM 健全性试验、5,000 轮标准库解析器模糊测试，并可构建可复现 wheel、sdist、`openaudit.pyz` 与 SPDX 2.3 SBOM；公共校准累计 10,613 条去重记录、14,390,211+ 个单元格和 13 个 DigiCert RFC 3161 时间戳批次，同时保留冻结的 v0.4.1/906 记录 Paper 1 锚点用于复现。

### [GitHub - NousResearch/proof-finder：用于 Hermes Agent 的自主 Lean 4 定理证明、反例证伪和多内核验证插件 · GitHub](https://github.com/NousResearch/proof-finder?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

NousResearch 公开了 MIT 许可的 `proof-finder` 仓库，这是一个面向 Hermes Agent 的 Lean 4 自动定理证明、反例 disprove、多内核验证与对抗式论文撰写插件。它把持久化 warm Lean LSP、SQLite proof ledger、多轮 Kanban campaigns 和实时 Desktop UI 组合成 Phase 0/A/B/C 工作流，并通过 SHA-256 锁定挑战文件、标准公理检查、隔离 `bwrap` sandbox 与 `lake comparator` 强化验证可信度。

- 🧭 **项目定位**：`proof-finder` 是 Hermes Agent 插件，支持自主 Lean 4 定理证明、反例 disprove、机器验证和对抗式论文撰写，核心组件包括持久化 warm Lean LSP、SQLite proof ledger、多轮 Kanban campaigns 与实时 Desktop UI。
- 💻 **跨平台运行**：Linux 使用 local 模式，提供原生 Lean 4、`bwrap` sandboxing 和 `lake comparator`；macOS 使用 local 模式与原生 Lean 4，缺少 `bwrap` 时 `math_python` 回退到隔离临时子进程；Windows 通过 WSL 桥接 Lean 4、`lake`、`bwrap` 和 `math_python`，默认发行版为 Ubuntu。
- ⚙️ **安装与依赖**：需要启用 Desktop / Gateway 的 Hermes Agent、runner 环境中的 `elan`（Lean 4 + `lake`）与 `ripgrep`，Linux/WSL 还需 `bwrap`；可选安装 `python3` 及 `sympy`、`numpy`、`mpmath`、`z3-solver`，以及 `tectonic` 和 `poppler-utils` 以支持 Phase C 论文编译。安装后需验证插件、重启 Gateway，并在 Desktop 的 `/proofs` 点击一次 Setup Mathlib 初始化共享 Mathlib 模板。
- 🧩 **阶段流水线**：Phase 0 草拟并锁定 `Challenge.lean`；Phase A 进行研究与跨模型裁判；稿件获批后进入 Phase B 批量生成 Lean Blueprint 并并行运行 workers；停滞叶节点会升级回 Phase A；全部引理证明后经过 `lake build`、公理检查和 `lake comparator` 门禁，接受后进入 Phase C 的对抗式 LaTeX 论文与裁判流程。
- 🛡️ **零信任校验**：项目创建时以 SHA-256 锁定 `Challenge.lean`；`proof_submit_lemma` 强制运行 `lake build` 和 `#print axioms`，仅允许 `propext`、`Classical.choice`、`Quot.sound` 标准公理；`proof_verify` 在隔离 `bwrap` sandbox 中运行 `lake comparator` 的 `plain` 或 `--paranoid` 模式。
- 🔄 **双极性发现**：Phase A 可在证明研究者之外并行运行结构引导的反例 worker；根级 disproof 必须通过 `proof_submit_disproof` 提供经内核检查的 Lean 矛盾桥。
- 📚 **工具文档**：文档覆盖安装配置、WSL 设置、`math_python` venv、`plugin.yaml` 设置、全部 16 个 agent tools、REST 路由、worker skill，以及包含 blind mode、sandboxing 和验证保证的架构与安全说明。
- 🧪 **测试覆盖**：测试命令包括 `ruff check`、`node tests/js/render_test.mjs`、`pytest -v tests/test_store.py tests/test_api.py`；`tests/test_lean_integration.py` 会对真实 Lean 4 + Mathlib 模板执行端到端测试，未初始化模板时自动跳过。

### [GitHub - upsidelab/suvereo：开源 AI 智能体框架，可运行在你自己的基础设施上，并使用你选择的模型。· GitHub](https://github.com/upsidelab/suvereo?utm_source=www.pythonweekly.com&utm_medium=newsletter&utm_campaign=python-weekly-issue-775-december-17-2026)

Suvereo 是 upsidelab 开源的 AI Agent 框架（MIT 许可），目标是让团队在自己的基础设施上运行 AI Agent，并自由选择模型，无需从零搭建底层平台。它通过 data set 统一隔离 agent、集成、内容与模型配置，以 domain definition 插件描述业务领域的数据实体、集成类型和检索方式，并按需安装模型提供者、集成与 agent 等插件。框架提供对话、API 触发的 agentic execution、RAG 检索、外部系统集成（含 MCP）、评估与访问控制等能力，技术栈为 Python、Django、PostgreSQL/pgvector、Celery、React 与 Docker Compose，附带可直接运行的 starter 仓库。

- 🚀 **开源框架**：Suvereo 以 MIT 许可永久开源，定位为可在自有基础设施上运行、自选模型的 agentic AI 框架；仓库当前有 776 次提交、16 个 star，提供网站、安装指南与完整文档。
- 🧩 **插件与领域定义**：核心保持领域无关，通过 domain definition 包添加领域实体、集成类型及 agent 访问它们的方式，也可不定义领域直接给 agent 挂载任意 MCP server 提供的工具；模型提供者、集成、agent 与领域定义都以插件形式注册在实例设置中，并共享公共接口约定。
- 💬 **对话与 Agent 执行**：用户可在 Web UI 或 API 中与 agent 对话，支持流式回答并保存历史；API 还可触发自主的 agentic execution，接受结构化输入并返回结构化结果，由 validators 校验，校验不通过时把 agent 送回修正答案。
- 🔍 **RAG 语义检索**：内容会被切分并嵌入，再按语义检索，使 agent 能基于用户自己的数据作答。
- 🌐 **外部集成**：integration 把 data set 连接到外部系统，既可同步数据进来，也可让 agent 通过工具在外部系统中执行操作，支持 MCP server。
- 🧪 **评估与回归检测**：可在一组测试用例上运行 agent，对比不同模型与提示词，并在 CI 中捕获回归。
- 🛡️ **访问控制**：支持角色、组和服务账号，权限可按全局或某个 data set 的范围进行限定。
- 🧠 **多种模型选择**：支持 OpenAI、Azure OpenAI、Anthropic、Google Gemini、Mistral，以及通过 Ollama 运行的自托管模型。
- ⚙️ **标准技术栈**：后端使用 Python 和 Django，包含 REST API、Celery worker 与 WebSocket 对话；数据层使用 PostgreSQL 和 pgvector；前端使用 React 和 TypeScript 管理面板；开发和部署均由 Docker Compose 支撑。
- 📦 **快速开始**：克隆 suvereo-starter、配置 server 与 frontend 的环境文件并设置 `OPENAI_API_KEY`，执行 `docker compose build && docker compose up` 即可启动；管理面板位于 `http://localhost:10001`，默认账号为 `admin@example.com`、密码为 `changeme`。开发源码模式使用 `docker-compose.development.yml`，API 位于 `http://localhost:10000`。
- 🏢 **可接入的领域示例**：文档示例包括医疗（在数据进入模型前去除患者身份标识、依据获批医学来源核对答案）、法律（对照律所条款库审查合同）、客户支持（依据产品手册作答并在帮助台开立工单）；官方维护的 Enthusiast 是电商领域定义，包含店铺平台集成及商品搜索、订单录入与目录丰富化 agent。
