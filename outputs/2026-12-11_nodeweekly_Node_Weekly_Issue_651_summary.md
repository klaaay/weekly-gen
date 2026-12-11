# [Issue #651: A proposal that could double Node HTTP server throughput — Node Weekly](https://nodeweekly.com/issues/651)

### [http：由 mcollina 添加实验性批量服务器选项 · Pull Request #68139 · nodejs/node · GitHub](https://github.com/nodejs/node/pull/68139)

Node.js 核心仓库的 PR #68139 提出为 http.createServer() 和 https.createServer() 增加实验性的 { batched: true } 选项，通过新的原生传输把每个事件循环迭代内解析的请求和产生的响应批量送入和送出 JavaScript，以减少 C++ 与 JS 的往返及 net.Socket 流开销；该选项默认关闭，PR 当前仍为 Open。

- 🚀 **新增实验选项**：http.createServer() 和 https.createServer() 支持 { batched: true }，返回运行在新原生传输上的服务器；选项默认关闭，原有默认代码路径除 createServer() 中的选项检查外不变。PR #68139 当前为 Open，含 26 个提交。
- ⚙️ **原生批量传输**：src/node_http_batch.cc 持有 uv_tcp_t/uv_pipe_t 和 llhttp 解析器，HTTPS 为每个连接在 memory BIO 上维护一个 SSL 对象；每个事件循环迭代中解析的请求头与 body 块写入扁平缓冲区，由 uv_check_t 通过一次调用交给 JavaScript，响应再通过一次 writeResponses() 调用交回原生代码并在返回前写入 socket。
- 🧩 **兼容层与连接处理**：lib/internal/http/batched_server.js 将批次解码为普通 http.IncomingMessage 和 http.ServerResponse；BatchedSocket 实现 HTTP 服务器用到的 net.Socket 子集但不触发 'data'；服务器通过 instanceof http.Server 检查；流水线请求每连接最多预解析 32 个并按序响应；'upgrade' 和 'connect' 会接管连接，listener 收到真实 net.Socket 或由传输供给的 stream.Duplex（TLS、请求带 body 或 Windows 场景）。
- 🛡️ **已知限制**：req.socket 不是 net.Socket，连接不是独立 async resource；HTTPS 不支持 'newSession'/'resumeSession' 事件、PSK、OCSP 和 secureContext 选项；Windows 上 cluster 不支持 handed-over descriptors。
- 📈 **性能基准**：单核 i7-7700、wrk -t4 -c256 的 hello world 中，http.createServer() 中位 36.0k req/s、p99 95–428 ms，batched 为 83.1k req/s、p99 4.0–4.5 ms；https 从 19.4k 升至 49.0k req/s；内部 createBatchedServer() 达 99.2k req/s。
- 🧪 **兼容与测试**：强制启用 batched 时 296/306 个使用 http.createServer() 的 node:http 测试通过，其余检查解析器或 socket 内部；Express 和 Fastify 测试套件通过。后续提交补齐 async_hooks 资源（TCPSERVERWRAP、TCPWRAP、HTTPINCOMINGMESSAGE、SHUTDOWNWRAP）、cluster 和 TLS 错误处理，并对 16 KB 以上 body 使用零拷贝 writev 写出。
- 📚 **文档与基准入口**：doc/api/http.md 新增 Batched servers 差异说明，benchmark/http/simple.js 增加 batched 参数；测试位于 test/parallel 的 test-http*batched* 和 test-https*batched*。
- 🏢 **设计取舍**：采用 opt-in 而非直接替换默认服务器，因为 req.socket 是真实 net.Socket 这一事实会在 'connection'、'clientError'、升级接管和 TCPWRAP async 资源图等多处被观察到；审查中有意见建议把改进放到新的 serve API 下，作者认为当前方案基本向后兼容并可在未来考虑设为默认。

### [http: 由 mcollina 添加实验性批处理服务器选项 · 拉取请求 #68139 · nodejs/node · GitHub](https://github.com/nodejs/node/pull/68139#issuecomment-7579655848)

Node.js 社区提交了 PR #68139，为 `http.createServer()` 和 `https.createServer()` 增加实验性 `{ batched: true }` 选项：服务器运行在新的原生传输层上，由 C++ 接管 socket、TLS 和 llhttp 解析，并把一个事件循环轮次内解析到的请求合并为一次 JavaScript 调用，响应也批量交回原生代码写出；该选项默认关闭，现有默认路径不受影响，目标是大幅降低 HTTP/HTTPS 服务器的跨语言调用与流机制开销。

- 🚀 **实验性选项**：`http.createServer({ batched: true })` 与 `https.createServer({ batched: true })` 返回基于新原生传输的服务器；该选项仍为实验性且默认关闭，不启用时除 `createServer()` 中的选项检查外默认代码路径不变；PR #68139 目前处于开放待合并状态。
- 🧩 **原生批量传输**：`src/node_http_batch.cc` 持有 `uv_tcp_t`/`uv_pipe_t`、llhttp 解析器，HTTPS 下每个连接一个基于 memory BIO 的 `SSL`；请求头和 body chunk 追加到扁平缓冲区，由 `uv_check_t` 每个事件循环轮次向 JavaScript 投递一次记录，响应在一次 `writeResponses()` 调用中写回。
- 🛠️ **JavaScript 兼容层**：`lib/internal/http/batched_server.js` 把批次解码为常规 `http.IncomingMessage` 和 `http.ServerResponse`，后者自行组帧并以原始字节交回；服务器满足 `instanceof http.Server`，每个连接由 `BatchedSocket` 代理 `net.Socket` 的地址、`write()`、`end()`、`destroy()`、超时、暂停/恢复和 close/timeout/drain 等部分，且不触发 `'data'`。
- 🔄 **升级与管线化**：`'upgrade'`/`'connect'` 会把连接移出 HTTP 处理，监听器收到复制描述符后的真实 `net.Socket`；连接使用 TLS、请求带 body 或在 Windows 上时改由传输层供给 `stream.Duplex`。每连接最多预解析 32 个管线化请求并按序响应，集群 worker 支持两种调度策略，但 Windows 上不适用于交接描述符。
- 🧠 **async_hooks 与超时**：batched 服务器补齐 node:http 的 async_hooks 资源：server handle 为 `TCPSERVERWRAP`，每连接有 `TCPWRAP` 和 `HTTPINCOMINGMESSAGE`，服务端关闭有 `SHUTDOWNWRAP`；请求及 body 在连接的 `HTTPINCOMINGMESSAGE` 作用域运行，socket 事件在 `TCPWRAP` 作用域运行，避免同一批次请求间 async context 泄漏；TLS socket 超时在握手完成后启动。
- 📦 **大响应体与背压**：16 KB 及以上响应体不再经过响应批次：由原生代码持有 Buffer 内存直到内核接收，字符串由原生编码一次；输出成为一组 segment 并用一次 `writev()` 发送，部分写只推进偏移不复制剩余数据。写回调在之前字节进入内核后执行，调用方可复用 Buffer，升级流也获得写背压。
- ⚠️ **兼容限制**：`req.socket` 不是 `net.Socket`；HTTPS 下不支持 `'newSession'`/`'resumeSession'` 事件、PSK、OCSP 和 `secureContext` 选项；TLS 上的 upgrade 不能交接会话，会按普通请求处理。
- 📈 **基准数据**：Hello World 基准在 Linux i7-7700 单逻辑 CPU、`wrk -t4 -c256` 下：`http.createServer()` 中位 36.0k req/s、p99 95–428 ms，`batched` 为 83.1k req/s、p99 4.0–4.5 ms；`https.createServer()` 为 19.4k req/s、p99 20–23 ms，`batched` 为 49.0k req/s、p99 10–12 ms；未暴露的内部 `createBatchedServer()` 达 99.2k req/s、p99 3.4–4.6 ms。`benchmark/http/simple.js` 新增 `batched` 参数用于对比。
- 🧪 **测试与生态兼容**：强制开启 `batched` 后，306 个使用 `http.createServer()` 的 node:http 测试中有 296 个通过，其余依赖解析器或 socket 内部结构；Express 与 Fastify 测试套件通过。新增测试位于 `test/parallel/test-http*batched*` 与 `test-https*batched*`，覆盖通用行为、服务器选项、socket、请求解析（管线化、upgrade、宽松解析、HTTP/1.0）、客户端重置、async_hooks、cluster、大 body、worker threads、父进程继承 socket、TLS 和重协商等。

### [开始使用 WarpBuild | 50 美元免费额度 | WarpBuild](https://www.warpbuild.com/start?utm_source=cooperpress&utm_medium=newsletter&utm_campaign=h2-2026&utm_content=nodeweekly-2026-12-10)

WarpBuild 面向 GitHub Actions 提供托管 CI 运行器，宣称作业运行速度提升 2 倍、成本降低 50%，只需修改工作流中的 `runs-on` 即可迁移；它覆盖 Linux、macOS、Windows 以及 x86-64/ARM64，并支持 macOS 无限并发、BYOC 和 SOC 2 Type 2 等能力，同时通过促销码 `START50` 提供 50 美元试用额度。

- 🚀 **迁移方式**：作为 GitHub Actions 的即插即用替代，只需修改工作流中的 `runs-on`，例如从 `ubuntu-latest` 改为 `warp-ubuntu-latest-x64-2x`，其余工作流不变。
- ⚡ **速度与成本**：官方称 CPU 和磁盘更快、缓存快 3 到 10 倍，作业运行快 2 倍且费用为 GitHub 托管运行器的一半；按更低单价和更少分钟数计费。
- 📦 **平台覆盖**：提供 Linux、macOS 和 Windows 运行器，均支持 x86-64 与 ARM64，macOS 包含 M4/M5 Pro Mac，且 macOS 并发不设上限。
- 🧩 **并发与调度**：Matrix 作业可并行运行，不会排在其它作业之后；macOS 作业可按代理创建数量同时运行，避免 Mac 任务排队。
- 🛡️ **安全与企业能力**：作业运行在临时 VM 上，SOC 2 Type 2 认证，提供 SSO、访问控制和 24x7 SLA 支持；客户覆盖单人开源项目到千人研发组织。
- 🔄 **部署模式**：可使用 WarpBuild 云托管运行器，也可通过 BYOC 部署在自己的 AWS、GCP 或 Azure 账户中，支持静态 IP 和自定义机器镜像。
- 💡 **试用优惠**：在 `app.warpbuild.com` 注册无需信用卡，在 `Settings > Billing` 输入促销码 `START50` 可获得 50 美元额度，设置约 2 分钟。
- 📈 **客户案例**：WarpBuild 称 Braintrust、Raycast、OpenRouter、Comcast、Jane Street 等团队使用其 CI；有客户运行时间从约 25 分钟降至约 9 分钟，Bazel 缓存加载快 30%，另有 macOS 构建从 30 分钟降至 8 分钟。

### [Node.js — 2026年12月9日星期三安全版本发布](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)

Node.js 项目于 2026 年 12 月 9 日发布 v26.15.0、v24.24.0 和 v22.24.0 安全版本，修复 26.x、24.x、22.x 版本线中的多项 HIGH、MEDIUM 和 LOW 级漏洞，涉及 HTTP/2 释放后使用、TLS 客户端证书与会话恢复绕过、crypto PEM 解析阻塞、Permission Model 绕过、代理凭据泄露及 Worker 转移后访问控制失效等问题，并同步更新 llhttp、openssl、undici 和 zstd 依赖。

- 🚀 **安全版本发布**：发布 `v26.15.0`、`v24.24.0`、`v22.24.0`，对应 26.x、24.x、22.x 版本线，最高修复等级为 HIGH，版本在 2026 年 12 月 9 日或之后可用。
- 🛡️ **HTTP/2 释放后使用**：`CVE-2026-143941` 为 HIGH。`stream.respondWithFD()` 的在途文件读取通过裸指针引用弱对象 `FileHandle`，客户端用 `RST_STREAM` 重置流后触发 GC，libuv 继续访问已释放的 `uv_fs_t`，导致远程未认证崩溃；TLS 和明文 HTTP/2 默认配置均受影响。
- 🛡️ **TLS 重协商授权残留**：`CVE-2026-143942` 为 HIGH。TLS 1.2 重协商切换客户端证书后，`socket.authorized` 仍可能保持 `true`；`onServerSocketSecure()` 在校验成功时设为 `true`，但后续证书失败时未重置，使用 `requestCert`、`ca` 和 `rejectUnauthorized: false` 的应用可被冒充。
- 🛡️ **IPv6 主机名校验绕过**：`CVE-2026-143943` 为 HIGH，是 `CVE-2026-106072` 的不完整修复。`tls.checkServerIdentity()` 用 `net.isIP()` 判断 IP，但带方括号的 IPv6 字面量如 `[::1]` 不被识别为 IP，转而匹配 DNS 名称；仅含 DNS 名称 `[::1]` 的证书可认证该 IPv6 端点。
- ⚙️ **crypto PEM 解析阻塞**：`CVE-2026-143948` 为 HIGH。带 `Proc-Type: 4,ENCRYPTED` 和 `DEK-Info` 的 PEM 公钥会使 OpenSSL 回退到 `PEM_def_callback()`，同步读取 stdin 或 TTY；传入 `crypto.createPublicKey()`、`crypto.verify()`、`crypto.publicEncrypt()` 等接口的不可信密钥可阻塞事件循环。
- 🔄 **HTTP/2 会话挂起**：`CVE-2026-143884` 为 MEDIUM，是 `CVE-2026-123865` 的不完整修复。发送 `GOAWAY` 或对端重置流后，nghttp2 可能因协议错误终止会话，但 `HasStreamsAbandonedByNghttp2()` 未检测，Node.js 停止读 socket 且不感知 TCP 关闭，导致会话、流和套接字泄漏。
- 📈 **HTTP/2 内存预算绕过**：`CVE-2026-143936` 为 MEDIUM，是 `CVE-2026-123868` 的不完整修复。`Http2Session::OnStreamAfterWrite` 完成写操作后重启读取却未检查 `maxSessionMemory` 已排队数据；处于读取模式但应用未消费的 `DATA` 块也未计费，远程客户端可用大量小帧耗尽内存。影响 26.x 和 24.x。
- 🔑 **代理凭据泄露**：`CVE-2026-144275` 为 MEDIUM，是 `CVE-2026-123871` 的不完整修复。`redactProxyUrl()` 的回退逻辑无法覆盖凭据中包含未编码斜杠、反斜杠、问号、井号、换行，或缺少 scheme、异常分隔符等情况，用户名和密码可能进入 `ERR_PROXY_INVALID_CONFIG`；`ERR_PROXY_TUNNEL` 中的 `ProxyConfig.href` 也未始终脱敏。
- 🔑 **PSK 会话跨认证域**：`CVE-2026-143937` 为 MEDIUM。多个服务器套接字共享 `SecureContext` 和 ticket key、但使用不同 `pskCallback` 且无 `sessionIdContext` 时，持有低权限 PSK 的客户端可在一个服务取得会话票据，再到另一服务恢复会话并跳过其 PSK 校验。
- 🛡️ **SNI 空 CA 继承默认 CA**：`CVE-2026-143938` 为 MEDIUM，是 `CVE-2026-123867` 的不完整修复。无服务器证书的 SNI 上下文调用 `server.addContext(host, { ca: [] })` 本应不信任任何客户端 CA，但空列表未标记自有信任库，握手继续使用默认上下文的客户端 CA，默认 CA 签发的客户端可访问受保护主机名。
- 🛡️ **SNI CRL 撤销绕过**：`CVE-2026-143940` 为 MEDIUM。无服务器证书的 SNI 上下文仅设置 `crl` 时，`TLSWrap::CertCbDone` 因该上下文既无证书也无自有 CA 列表而跳过它，CRL 未生效；持有可信 CA 签发但已被撤销证书的客户端在 TLS 1.2 和 TLS 1.3 下仍可被接受。
- ⚠️ **Permission Model 路径竞态**：`CVE-2026-143946` 为 MEDIUM。`fs.readFile()`、`fs.writeFile()` 及其 Promise 版本的单次往返快速路径由 `ReadFileJob`、`WriteFileJob` 实现，对 `Buffer` 或 `Uint8Array` 路径复制两次；权限检查用 `run()` 中的第二份副本，实际打开用构造时副本，修改缓冲区可绕过 `--allow-fs-read` 和 `--allow-fs-write`。影响 26.x。
- 🛡️ **HTTPS Agent 校验回调绕过**：`CVE-2026-144276` 为 MEDIUM，是 `CVE-2026-58040` 的不完整修复。标记仅在 `https.request()` 内设置，使用 `http.request({ protocol: 'https:', agent, checkServerIdentity })` 的请求不会标记，可能复用 keep-alive socket 或恢复 TLS 会话而不执行每请求校验回调，导致证书 pinning 绕过。
- 🛡️ **TLS 会话恢复跳过主机名校验**：`CVE-2026-144277` 为 MEDIUM，是 `CVE-2026-48934` 的不完整修复。客户端以 `rejectUnauthorized: false` 连接且证书不匹配时仍完成连接，并把会话绑定到声称的 `servername`；之后以 `rejectUnauthorized: true` 和同一 `servername` 恢复会话时不再运行 `checkServerIdentity`，套接字被报告为已授权。
- 🛡️ **外部会话缓存跨 SNI**：`CVE-2026-143947` 为 MEDIUM。通过 `newSession` 和 `resumeSession` 实现外部会话缓存时，`loadSession()` 在新连接的 SNI 上下文选择前把缓存会话交给 OpenSSL，且缓存会话未绑定主机名；客户端可用一个租户的客户端证书会话恢复至另一租户的 SNI 主机名。
- 🧩 **Worker 转移丢失 blockList**：`CVE-2026-143949` 为 MEDIUM。`net.Server` 使用 `blockList` 时会在 `onconnection()` 拒绝名单内对端，但通过 `worker.postMessage(..., [server])` 转移监听服务器时，`Server.prototype[kTransfer]` 未复制 blockList，Worker 中重建的服务器接受所有连接且无错误或警告。影响 26.x 和 24.x。
- 🛡️ **secureConnection 拒绝仍处理请求**：`CVE-2026-144283` 为 MEDIUM。HTTPS 或 HTTP/2 服务器在应用 `secureConnection` 监听器运行前已把 HTTP 解析器或 HTTP/2 会话挂到 TLS socket，`socket.destroy()` 仅延迟关闭原生句柄；与握手结束同批到达的请求仍会进入 `request` 或 `stream` 处理器，包括请求体，导致应用本想拒绝的客户端仍被处理。
- ⚠️ **堆快照绕过写权限**：`CVE-2026-123873` 为 LOW。`v8.setHeapSnapshotNearHeapLimit()` 在 V8 堆接近上限时向 `--diagnostic-dir` 或当前工作目录写入 `.heapsnapshot`，`Environment::HeapSnapshotNearHeapLimitCallback()` 未检查 `--allow-fs-write` 授权，且目标路径在回调触发时才解析，`process.chdir()` 后可写到未授权位置并泄露内存中的秘密。
- 📦 **依赖更新**：该安全版本在 26.x、24.x、22.x 上更新 `llhttp`、`openssl`、`undici` 和 `zstd`，以修复相关公开漏洞。

### [Node.js — Node.js 26.15.0 (LTS)](https://nodejs.org/en/blog/release/v26.15.0)

Node.js 26.15.0 'Lithium'（LTS）于 2026-12-09 发布，是一次安全版本，修复 17 个 CVE（4 个 High、12 个 Medium、1 个 Low），主要集中在 http2、tls、http/https 以及 crypto、fs、permission、net 等模块，并同步更新多项依赖和运行时修复。

- 🛡️ **高危修复**：本次包含 4 个 High 级 CVE：http2 在读操作进行中保持 FileHandle 存活（CVE-2026-143941），tls 重新协商时重置 authorized（CVE-2026-143942），tls 处理带方括号的 IPv6 服务器标识（CVE-2026-143943），crypto 解析公共 PEM 时避免交互提示（CVE-2026-143948）。
- 🧩 **TLS 中危加固**：TLS 相关 Medium 修复覆盖 PSK 服务器无 session id context 时禁用恢复（CVE-2026-143937）、显式空 ca 列表视为自有信任库（CVE-2026-143938）、无证书上下文应用 CRL（CVE-2026-143940）、外部会话增加 SNI 绑定（CVE-2026-143947，提交标记 SEMVER-MINOR）、验证下仅恢复已授权客户端会话（CVE-2026-144277）。
- 🌐 **HTTP/2 与 HTTP(S)**：http2 在发送 GOAWAY 后检测终止（CVE-2026-143884）、在入站 DATA 被消费前保留其内存（CVE-2026-143936）；http 对无法解析的代理 URL 隐藏凭据（CVE-2026-144275）；https 防止按请求复用身份检查（CVE-2026-144276）；tls、http、http2 停止在已销毁 socket 上派发（CVE-2026-144283）。
- 🛠️ **fs/net/permission**：fs 加固单次往返读写任务（CVE-2026-143946）；net 在将服务器转移到 worker 时保留 blockList（CVE-2026-143949）；permission 增加对堆快照目标路径的检查（CVE-2026-123873，Low）。
- ⚙️ **运行时修复**：src 使权限系统支持多线程；http 在复用 socket 刷新前重新检查待处理数据；http2 在流销毁时发送延迟的 RST_STREAM。
- 📦 **依赖更新**：更新 undici 至 8.14.1、llhttp 至 9.5.0、libffi 至 3.8.2、simdjson 至 5.3.0、nbytes 至 0.1.5、zstd 至 1.6.0、openssl 至 3.5.10，提交记录还包含 zlib 1.4 快照更新。
- 🗓️ **发布信息**：版本为 26.15.0 'Lithium'（LTS），发布于 2026-12-09，属于安全版本；提供 Windows、macOS、Linux、AIX、ARMv8 等安装包和二进制，以及源码包和 SHASUMS/PGP 签名。

### [Node.js — Node.js 24.24.0（LTS）](https://nodejs.org/en/blog/release/v24.24.0)

Node.js 24.24.0 'Krypton'（LTS）于 2026-12-09 发布，是一次安全版本，集中修复 `http2`、`tls`、`http`、`https`、`net`、`crypto` 和 `permission` 等模块的多个 CVE，并同步更新若干依赖，受影响用户应升级。

- 🚀 **版本发布**：发布 Node.js 24.24.0 'Krypton'（LTS），发布日期为 2026-12-09，发布者标注为 @aduh95，定位为安全版本。
- ⚠️ **高危修复**：修复 4 个 High 级 CVE：CVE-2026-143941（`http2` 在途读取期间保持 `FileHandle` 存活）、CVE-2026-143942（`tls` 重新协商时重置 `authorized`）、CVE-2026-143943（`tls` 处理带方括号的 IPv6 服务端身份）、CVE-2026-143948（`crypto` 解析公开 PEM 时避免提示）。
- 🧩 **http2 修复**：修复 CVE-2026-143884（发送 `GOAWAY` 后检测终止）和 CVE-2026-143936（保留入站 `DATA` 内存直到消费），并处理流销毁时发送延迟的 `RST_STREAM`。
- 🛡️ **TLS 信任库与会话**：修复多项 Medium 级 TLS 问题：CVE-2026-143937 对无 `session id context` 的 PSK 服务端禁用恢复，CVE-2026-143938 将显式空 `ca` 列表视为自有信任库，CVE-2026-143940 对无证书上下文应用 CRL，CVE-2026-144277 仅在验证下恢复已授权客户端会话。
- 🔗 **SNI 绑定**：CVE-2026-143947 在 `tls` 中用 SNI 绑定加固外部会话，提交标记为 `SEMVER-MINOR`。
- 🌐 **网络与 HTTP 修复**：修复 CVE-2026-143949（`net` 将 server 转移到 worker 时保留 `blockList`）、CVE-2026-144275（`http` 对无法解析的代理 URL 凭据脱敏）、CVE-2026-144276（`https` 防止按请求复用身份检查）、CVE-2026-144283（`tls`、`http`、`http2` 停止在已销毁 socket 上分发）。
- 🔑 **权限检查**：修复 Low 级 CVE-2026-123873：`permission` 模块检查堆快照目标位置。
- ⚡ **HTTP 复用修复**：在复用 socket 上刷新前重新检查待处理数据，避免异常状态下的数据发送问题。
- 📦 **依赖更新**：更新 `simdjson` 至 5.3.0、`nbytes` 至 0.1.5、`zlib` 至 1.4-401d185、`llhttp` 至 9.5.0、`corepack` 至 0.37.0、`undici` 至 7.30.4、`zstd` 至 1.6.0、`openssl` 至 3.5.10；提交中还包含 `zlib` 1.4-02826db、1.4-ec453dc 和 `simdjson` 5.2.0 等中间更新。
- 💻 **发布产物**：提供 Windows x64/ARM64 安装包与二进制、macOS x64/Apple Silicon 安装包与二进制、Linux x64/ppc64le/s390x/arm64 二进制、AIX ppc64 二进制、源码包，以及 SHASUMS 和 PGP 签名。

### [Node.js — Node.js 22.24.0（LTS）](https://nodejs.org/en/blog/release/v22.24.0)

Node.js 22.24.0（LTS，代号 Jod）于 2026-12-09 发布，是一次安全版本更新，修复 http2、tls、crypto、http、https 和 permission 中的多个漏洞，并同步升级 undici、llhttp、corepack、simdjson、zstd、openssl 等依赖。

- 🛡️ **安全版本**：该版本由 @aduh95 发布，定位为安全更新，覆盖高、中、低危 CVE，使用 Node.js 22 LTS 的用户应关注并升级到 22.24.0。
- ⚠️ **高危修复**：修复 4 个 High 漏洞：`http2` 在读取进行中保持 FileHandle 存活（CVE-2026-143941）；`tls` 重协商时重置 authorized（CVE-2026-143942）；`tls` 处理带方括号的 IPv6 服务器标识（CVE-2026-143943）；`crypto` 解析公共 PEM 时避免提示（CVE-2026-143948）。
- 🧩 **TLS 加固**：多个 Medium 级 TLS 修复包括：无 session id context 的 PSK 服务器禁用恢复、显式空 ca 列表视为自有信任库、为无证书上下文应用 CRL、外部会话通过 SNI 绑定加固、验证下仅恢复已授权客户端会话（CVE-2026-143937/143938/143940/143947/144277）。
- 🔄 **HTTP/2 与 HTTP**：修复 `http2` 在发送 GOAWAY 后检测终止、在 DATA 被消费前保留入站内存、在流销毁时发送延迟的 RST_STREAM 等；同时修复 `http` 对不可解析代理 URL 的凭据脱敏、`https` 防止按请求身份检查复用，以及 `tls,http,http2` 停止在已销毁 socket 上分发（CVE-2026-143884/143936/144275/144276/144283）。
- 🔧 **低危与构建**：低危修复为 `permission` 检查堆快照目标（CVE-2026-123873）；源码修复 `--shared-brotli` 构建问题。
- 📦 **依赖更新**：更新 `undici` 至 6.29.2、`llhttp` 至 9.5.0、`corepack` 至 0.37.0、`nbytes` 至 0.1.5、`minimatch` 至 10.2.6、`simdjson` 至 5.3.0、`zstd` 至 1.6.0、`openssl` 至 3.5.10。

### [宣布 TypeScript 7.1 RC 发布 - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)

TypeScript 7.1 RC 于 2026 年 12 月 4 日发布，在 7.0 基础上补齐环境模块导入属性、Source Phase Imports、es2026 目标与新 API，并把 Volar 的内容映射模型、实验性 WASI/WASM 支持和大量性能优化纳入 RC；该版本已功能完整，官方预计约两周后稳定发布，后续转向 7.2。

- 🚀 **RC 发布**：发布 TypeScript 7.1 RC，可通过 `npm install -D typescript@rc` 安装；版本已 feature-complete，官方预计约两周内稳定发布，之后转向 7.2。
- 🧩 **环境模块**：环境模块声明现支持导入属性，可写 `declare module "*" with { type: "css" }`、`type: "text"` 或 `type: "bytes"`，按属性返回 `CSSStyleSheet`、`string` 或 `Uint8Array`，缺少必需属性会报错；匹配项不校验磁盘文件，且不随 TypeScript 内置库发布，库作者不应在包中提供，终端用户需自行声明。
- 🔗 **源阶段导入**：新增 ECMAScript 提案中的 `import source` 与 `import.source()`，仅默认导入可写 `import source`，返回 `AbstractModuleSource`，Wasm 导入得到 `WebAssembly.Module` 并可传给 `WebAssembly.instantiate`；source import 保留标识可用于 Map/Set 比较，但需 `--module` 为 `esnext`、`nodenext` 或 `preserve` 且启用 `esnext` 的 `--lib`/`--target`，JavaScript source import 仍受环境与工具支持限制。
- 📦 **目标与库**：`--target es2026` 和 `--lib es2026` 成为稳定选项，纳入 `Math.sumPrecise()`、`Iterator.concat()`、`JSON.rawJSON()`、`Error.isError()`、`Map`/`WeakMap` 的 `getOrInsert` 系列、`Uint8Array` 的 base64/hex 方法和 `Array.fromAsync()`；`--lib esnext` 还加入 `Promise.allKeyed`、`Promise.allSettledKeyed`、`Iterator.zip`/`zipKeyed` 及 `chunks`/`join`/`includes`。
- 🛠️ **新 API**：7.1 新 API 按入口拆分：`typescript/sync`、`typescript/async`、`typescript/fs`、`typescript/ast`、`typescript/ast/is`、`typescript/ast/factory` 和实验性 `typescript/wasm`；同步客户端支持编译器选项、类型检查器和 Program API，示例直接传入文件名与选项，不像 `tsc` 那样发现或加载 `tsconfig.json`，也不支持 `--project`。
- 🔄 **快照机制**：API 以 snapshot 表示某一时刻的全部项目和程序，可用 `api.createSnapshot` 新建或 `snapshot.update` 从旧快照派生，并通过 `ensurePrograms` 指定需要观察更新的 Program；Program 的 `id` 在快照间保持，旧快照仍可查询，不同快照派生的 program/project/checker 对象不可混用，Snapshot/API/Program 都需 `using` 或手动 `dispose()`。
- 🧭 **虚拟文件系统**：文件系统 API 包括 `createFileSystem`、`createFileSystemWithLib`、`createFileSystemLayer` 和 `createFileSystemFromSnapshot`：可定义全虚拟文件系统、挂载只读默认库、在基础快照或宿主文件系统上叠加变更，并用 `emitToString()` 不写盘获取输出；文件监听需单独实现，创建/删除/修改通过 `snapshot.update()` 的 `fileNotifications` 提供。
- 🎨 **内容映射器**：内容映射器把 Volar 核心模型变为一等能力，可为 `.vue`、`.svelte`、`.astro`、MDX、CSS Modules、Ember 等格式生成带回映区域的虚拟文件，从而让类型检查、错误定位和工具支持嵌入的 JS/TS；需在 `tsconfig.json` 的 `contentMappers` 注册包和扩展名，CLI 运行 `tsc` 时需加 `--runExternalCode`，VS Code 需工作区信任和授权，可用 `js/ts.contentMappers.enabled` 关闭。
- ⚙️ **动态导入重写**：新增 `--disableDynamicImportExtensionRewriting`：启用 `--rewriteRelativeImportExtensions` 时，TypeScript 默认会为 `import()`/`require()` 的非字面量路径发出运行时扩展名重写辅助函数；该选项可完全关闭该辅助函数，适用于内容映射器同时指定 `outputExtensions` 和 `include` 过滤等无法可靠重写的场景，但开发者或工具需自行写入并验证正确路径。
- 🧪 **WASM 支持**：实验性 `wasip1/wasm` 支持已发布，包 `@typescript/typescript-wasip1-wasm` 内含 `lib/tsc.wasm`，可作为库经 `instantiateWasm` 实例化以访问 API，也可在 wasmtime、wasmer 或 wazero 等 WASI 运行时中执行 `tsc` CLI 或 LSP；该能力使 TypeScript 7.1 可运行在浏览器、TypeScript Playground 和 VS Code Web 扩展中，但仍属实验性。
- ⚡ **性能优化**：RC 在 7.0 约 10 倍于 6.x 的基础上继续优化内存和构建速度；默认 4 个类型检查线程且 `--noEmit` 时，mui-docs 从 19.1s 降至 8.77s（2.2x，54.2%），vscode 从 19.4s 降至 14.9s（1.3x，23.0%），内存 mui-docs 从 7043 MiB 降至 3580 MiB（49.2%），vscode 从 8401 MiB 降至 6162 MiB（26.6%）。
- ⚠️ **行为变更**：行为变更包括分布式类型参数检查更严格：条件类型在联合类型上分发后，分支内的 `T` 应视为原类型参数的子类型而非同一类型，因此 `A extends B ? never : Show<A, B>` 这类代码可能报 `Type 'B' does not satisfy the constraint 'A'`；升级时可能需要移除不必要约束或增加条件类型检查，同时留意 DOM 的 `lib.d.ts` 更新带来的类型检查影响。

### [宣布 TypeScript 7.1 RC - TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/#typescript-7.1-api)

TypeScript 7.1 发布 Release Candidate，在 7.0 基础上补齐环境模块导入属性、source phase imports、es2026 目标库、模块化编译器 API、content mappers 和实验性 WASM 支持，并继续大幅优化编译速度与内存；RC 已功能完成，预计两周内进入稳定版，同时包含更严格的分布式类型参数检查等行为变更。

- 🚀 **RC 发布**：TypeScript 7.1 RC 可通过 `npm install -D typescript@rc` 安装。该版本已功能完成，预计两周内发布稳定版，期间主要只做关键 bug 修复，之后团队转向 TypeScript 7.2。自 Beta 以来还改进了 API、content mapper 能力和性能。
- 🧩 **环境模块导入属性**：环境模块声明现支持导入属性，例如 `declare module "*" with { type: "css" }`、`type: "text"`、`type: "bytes"`，并据此给出 `CSSStyleSheet`、`string`、`Uint8Array` 等类型；缺少所需属性会报错。匹配这些声明的导入不会按磁盘文件校验，失败会在运行时或打包构建时暴露；这些声明不随 TypeScript 内置库发布，建议库作者不要发布，由最终用户在项目中按需声明。
- 🧩 **Source Phase Imports**：新增 ECMAScript 提案中的 `import source`，仅支持默认导入，返回新全局类型 `AbstractModuleSource`，位于依赖加载、校验、链接和模块代码执行前；wasm 导入得到 `WebAssembly.Module`，可直接传给 `WebAssembly.instantiate`。也支持动态 `import.source()`，且 source import 保持同一性，可用于 `Map`、`Set` 和可靠比较。使用需 `--module` 为 `esnext`、`nodenext` 或 `preserve`，并在 `--lib` 或 `--target` 中启用 `esnext`；JavaScript source import 目前用途有限，许多环境和工具尚未支持。
- 📦 **es2026 目标与库**：新增稳定的 `--target es2026` 和 `--lib es2026`，主要变化是库声明稳定或从 `esnext` 移入，包括 `Math.sumPrecise()`、`Iterator.concat()`、`JSON.rawJSON()`、`JSON.parse()` 原文解析重载、`Error.isError()`、`Map`/`WeakMap` 的 `getOrInsert()` 与 `getOrInsertComputed()`、`Uint8Array` 的 base64/hex 方法以及 `Array.fromAsync()`。
- 🧩 **esnext 新库方法**：`--lib esnext` 新增提案中的 `Promise.allKeyed`、`Promise.allSettledKeyed`、`Iterator.zip`、`Iterator.zipKeyed`，以及 `Iterator.prototype.chunks`、`join`、`includes`。
- 🛠️ **模块化 API**：TypeScript 7.1 提供按用途拆分的 API 入口：`typescript/sync` 为同步编译器客户端，支持编译器选项、type-checker 和 program API；`typescript/async` 为 Promise 版本；另有 `typescript/fs`、`typescript/ast`、`typescript/ast/is`、`typescript/ast/factory` 和实验性 `typescript/wasm`。`API`、`Program`、`Snapshot` 等对象是 `Disposable`，需显式 `close`/`dispose` 或用 `using` 管理，否则可能在 Go 侧泄漏。
- 🔄 **快照与文件系统**：`Snapshot` 表示某一时点所有项目和程序，可用 `api.createSnapshot` 新建，也可用 `snapshot.update()` 从旧快照派生；`Program` 的 `id` 跨快照保留，`ensurePrograms` 指定需要观察更新的程序。文件系统默认操作宿主磁盘，`createFileSystem` 定义完整虚拟文件系统，`createFileSystemWithLib` 挂载只读默认库，`createFileSystemLayer` 覆盖变化的文件，`createFileSystemFromSnapshot` 复用旧快照的合成覆盖；`emitToString()` 可不写盘获取输出，文件变更需通过 `fileNotifications` 提供，文件监听需另行实现。
- 🎨 **Content mappers**：TypeScript 7.1 将 Volar 核心模型作为一等插件点，content mapper 可按扩展名注册并为 `.vue` 等文件生成带映射回原文件区域的虚拟表示，用于准确报错和工具支持。项目在 `tsconfig.json` 的 `contentMappers` 中配置 `package`、`extensions`、`options`；CLI 需加 `--runExternalCode`，VS Code 需工作区信任和 content mapper 权限，可用 `js/ts.contentMappers.enabled` 禁用。Astro、CSS Modules、Ember、MDX、Svelte、Vue 等已有原型或实现。
- ⚙️ **关闭动态导入重写**：启用 `--rewriteRelativeImportExtensions` 时，TypeScript 通常为非字面量 `import()` 和 `require()` 调用生成运行时辅助函数来重写扩展名；新增 `--disableDynamicImportExtensionRewriting` 可完全关闭该辅助函数，仅保留静态相对导入的扩展名重写。它适用于 content mapper 同时指定 `outputExtensions` 和 `include` glob 导致无法可靠重写等场景，但关闭后路径正确性和运行时解析需由开发者或工具负责。
- 🌐 **实验性 WASM 支持**：新增实验性 `wasip1/wasm` 支持，发布包 `@typescript/typescript-wasip1-wasm` 包含 `lib/tsc.wasm`；可作为库用 `instantiateWasm` 实例化后访问 API，也可在 wasmtime、wasmer、wazero 等 WASI 运行时中运行 `tsc` CLI 或 LSP 服务器。该能力还使 TypeScript 7.1 可在 TypeScript Playground 及 VS Code Web 扩展中实验性运行。
- ⚡ **性能优化**：7.1 包含大量减少内存压力和加速构建的优化。默认 4 个 type-checker 线程且 `--noEmit` 的基准中，mui-docs 从 19.1s 降至 8.77s（2.2x，54.2%），vscode 从 19.4s 降至 14.9s（1.3x，23.0%），sentry 从 17.5s 降至 12.8s（1.4x，26.6%）；内存方面 mui-docs 从 7,043 MiB 降至 3,580 MiB（49.2%），vscode 从 8,401 MiB 降至 6,162 MiB（26.6%）。bluesky 和 t3code-server 也分别有 1.2x 和 1.4x 提速。
- ⚠️ **更严格的分发类型检查**：条件类型对类型变量分发时，每个分支中的 `T` 现在视为原类型参数的新子类型参数，不再与原约束中的其他类型参数自动相关。像 `Show<A, B>` 在 `Issue<A, B>` 的 false 分支中使用会报 `Type 'B' does not satisfy the constraint 'A'`，相关代码可能需要移除不必要约束或增加条件类型检查。
- 📝 **lib.d.ts 影响**：本版 DOM 类型生成为 `lib.d.ts` 带来更新，可能影响现有代码库的类型检查；升级时应关注该版本相关的 DOM 与 `lib.d.ts` 问题链接。

### [GitHub - wooorm/npm-esm-vs-cjs：公共 npm 注册表中 ESM 与 CJS 的占比数据 · GitHub](https://github.com/wooorm/npm-esm-vs-cjs)

GitHub 仓库 wooorm/npm-esm-vs-cjs 汇总公共 npm registry 上高影响包暴露 ESM、dual、faux ESM 与 CJS 的历史数据，用于粗略观察 ESM 迁移进展；数据表从 2021-08-24 延续到 2026-06-08，最新快照列出 ESM 2590、dual 3574、faux ESM 1689、CJS 8378，但 2025-12-04 起数据源迁移使流行包样本扩大，解读趋势需结合分类口径与已知数据限制。

- 📊 **数据快照**：表格从 2021-08-24 的 total 5617（esm 341、dual 95、faux 832、cjs 4349）记录到 2026-06-08 的 total 16231（esm 2590、dual 3574、faux 1689、cjs 8378），可用于粗略观察 ESM 迁移进展，但总数和构成会受流行包列表与数据源变化影响。
- 🧩 **分类口径**：仓库把高影响包按暴露代码类型分为 ESM（如 `package.json` 中 `type: 'module'`）、dual（export map 同时含 `import` 和 `require` 条件）、faux ESM（`package.json` 的 `module` 字段，部分旧打包器支持）和 CJS（其他，排除 `@types/*`）。
- 🔄 **数据源迁移**：2025-12-04 的 crawl 从 libraries.io 和 npm 本身迁移到 ecosyste.ms，得到更大的流行包列表，尤其包含更多被大量依赖的包。
- 🗓️ **口径调整**：2024-05-27 的 crawl 调整了若干此前被错误分类为 dual 的包；2022-11-04 之前的 crawl 使用 2022-11-04 的流行包列表，之后使用各日期当天的流行包列表。
- ⚠️ **数据限制**：数据并不完美：下载量可被操纵，libraries.io 有时会把 webpack 的 fork 当作 webpack，因此存在 false positives；虽然过滤了 `@types/*`，仍可能包含并非真正代码的包，尤其默认归入 CJS 的包。
- 🛠️ **抓取脚本**：仓库不发布到 npm；克隆后运行 `npm install`，`script/crawl.js` 分析高影响 npm 包最新版本的 `package.json` 并写入 `data/yyyy-mm-dd.json`，约 15 分钟完成，需要 `NPM_TOKEN` 环境变量或 `.env` 文件，建议先向 `npm-high-impact` 贡献。
- 🔧 **分析脚本**：`script/analyze.js` 分析 `data/` 中的文件并生成 `index.svg` 和 `index.csv`，运行 `node script/analyze.js` 后需把新的 `index.csv` 复制到 readme 中。
- 💻 **运行兼容性**：脚本兼容 maintained 版本的 Node.js，当前需要 Node.js `22.22.2+`、`24.15.0+` 或 `26+`。
- 🛡️ **令牌安全**：crawl 脚本会把 npm token 发送到 npm registry，不要把 `.env` 文件提交到仓库。

### [lib：添加实验性的 node:formats/yaml 模块，作者 marcopiraccini · 拉取请求 #67157 · nodejs/node · GitHub](https://github.com/nodejs/node/pull/67157)

Node.js 合并 PR #67157，在主分支加入实验性、仅解析的 `node:formats/yaml` 模块，通过 `--experimental-yaml` 启用，提供符合 YAML 1.2 core schema 的 `parse()`；这为 Node.js 内置配置解析补上 YAML 能力，并回应 #53787 中因核心缺少解析器而只能使用 JSON 的 `.noderc` 讨论。

- 🚀 **合并落地**：PR #67157 以 14 个提交合并到 `nodejs:main`，最终合并提交为 `ba63411`；模块入口移到 `node:formats/yaml`，早期提案名为 `node:yaml`，功能限定为解析且通过 `--experimental-yaml` 启用，标志模式沿用 `node:vfs` 的设置，并被标记为 `semver-minor`、`notable-change`、`experimental`。
- 🧩 **解析 API**：`yaml.parse(input)` 接受字符串或 `ArrayBuffer`/`TypedArray`/`DataView` 二进制输入并按 UTF-8 解码；单文档返回其值，多文档流返回数组，空流返回 `null`，无效输入抛出带 `ERR_INVALID_YAML` 及行列信息的 `SyntaxError`。
- 🔄 **Bun 对齐**：`yaml.parse()` 对齐 Bun 自 v1.2.21 提供的 `Bun.YAML.parse()`，以便相关代码可不变运行；支持锚点、别名、标签和多文档流，核心 schema 标签如 `!!str`、`!!int` 会应用，锚定集合的别名指向同一对象且结果可含循环引用。
- 🗓️ **版本策略**：解析器按 YAML 1.2 core schema 工作；接受 `%YAML 1.1` 指令但按 1.2 规则读取，拒绝 `%YAML 2.x`；作者暂不加入 1.1 兼容模式，因为差异主要在标量解析且官方套件仅覆盖 1.2。
- 🧪 **测试结果**：测试纳入固定修订的官方 YAML Test Suite，402 例中 400 通过；失败的两例 `2JQS` 和 `X38W` 涉及重复键，解析器按 YAML 1.2 的唯一键要求抛出 `Duplicate mapping key`，与 `yaml`、`js-yaml` 默认行为一致，若改为 `JSON.parse()` 的后值覆盖语义可移除检查使两例通过。
- ⚠️ **当前限制**：当前未覆盖 `Bun.YAML.stringify(value, replacer, space)`、`Blob` 输入和以模块方式导入 `.yaml` 文件；这些被列为下一步，不包含在本次 parse-only 合并中。
- ⚡ **性能对比**：作者基准显示在 332 KiB 输入下 `node:yaml` 为 6.49 ms，rapidyaml C++ addon 为 3.54 ms，yaml-rust2 Wasm 为 7.81 ms，`JSON.parse` 为 1.26 ms；17 KiB 输入下 addon 相比 JS 仅节省约 0.20 ms，作者据此主张首版保留 JS 实现。
- 🛠️ **实现取舍**：早期提案称解析器从零编写、无外部依赖并约 1500 行；合并提交列表显示后续引入 `igname` 并将解析切换为 `igname`，讨论中也比较了 vendoring `yaml`/`js-yaml` 与原生 addon 的维护和性能成本。
- 🔮 **后续计划**：合并后列出的下一步包括与 Bun 语义一致的 `yaml.stringify(value, replacer, space)`、`import data from './config.yaml' with { type: 'yaml' }`、`--experimental-config-file` 的 YAML 支持、`yaml` 子系统标签，并在 API 稳定后退出实验标志；已有 `stringify()` 的 PR #68137 处于打开状态。

### [V6 规划 · 议题 #6834 · fastify/fastify · GitHub](https://github.com/fastify/fastify/issues/6834#issuecomment-7549727721)

Fastify v6 的规划从最初计划 7 月发布 alpha、9 月发布稳定版，逐步收敛为一次以 Node.js 运行时门槛提升和弃用清理为主的发布；5.x 分支已切出，main 进入 v6 alpha，6.0.0-rc.0 的冻结日定为 2026-12-14，随后按组织包预发布、稳定版的顺序推进。与此同时，插件与依赖需要按依赖关系协调升级，未能在冻结前合入的 semver-major 变更转到 v7。

- 🚀 **发布节奏**：5.x 分支已创建，next 合并到 main，fastify@6.0.0-alpha.0 已以 next dist-tag 发布；完整发布从 2026-12-14 开始，先发 fastify@6.0.0-rc.0，再发各组织模块的 -rc.x 预发布，最后发稳定版。
- 🎯 **6.0 冻结**：6.0.0-rc.0 的冻结日为 2026-12-14；任何 semver-major 变更必须在此前合入，未合入的转到 v7。6.0 被定位为运行时支持收缩加弃用清理，而不是大规模破坏性重构。
- ⚙️ **Node 门槛**：最低 Node.js 要求提升到 v24，移除 Node 20/22 支持（#6904）；这是 v6 的主要破坏性变更，插件测试矩阵也要移除 Node 20/22。
- 🛠️ **弃用清理**：移除 FSTDEP022、FSTDEP023、FSTDEP024、FSTDEP025；移除 Promise.withResolvers ponyfill 和 ResSerializerReply 类型；allowErrorHandlerOverride 默认改为 false，并移除 FSTWRN004。
- 🔄 **生态版本**：fastify 发布 6.0.0-rc.N；组织包在 next dist-tag 发布下一主版本的 X.0.0-rc.N（如 @fastify/static@12.0.0-rc.0），稳定后改发 X.0.0 到 latest；0.x 包从 1.0.0-rc.0 起步；旧主版本分支用 fastify5 dist-tag，fastify 自身保留 five。
- 📦 **依赖与冷却**：发布推进期间各仓库在 .npmrc 中豁免 @fastify/* 及无 scope 组织包的 min-release-age，第三方依赖仍保留 7 天冷却；该设置需要 npm 11.17+（Node 24.19+），稳定版超过 7 天后移除豁免。fast-uri、secure-json-parse、@fastify/busboy 保持当前主版本和 Node 支持。
- 🧩 **schema 配置迁移**：顶层 ajv 选项迁移到 schemaController.validatorOptions（#7273），serializerOpts 迁移到 schemaController.serializerOptions（#7299）；fast-json-stringify 和 @fastify/fast-json-stringify-compiler 继续作为 Fastify 依赖。
- 🔧 **插件升级**：插件按依赖关系从无依赖到有依赖自底向上更新，需先有 fastify@6 的预发布再推进；插件发布 -rc.X 预发布，需更新 fastify-plugin 校验的版本串和 README 兼容表，fastify@6 稳定后再按同样顺序去掉预发布标签重发。
- 🧭 **延后到 v7**：#6581 的 registration-scoped decorator typing 未进入 6.0，插件继续使用 declare module 'fastify'；#7219 将所有应用钩子传入 Fastify 实例因会静默改变钩子签名，建议留到 v7。
- ✅ **自身依赖**：fastify 自身依赖跳过 rc 直接升级，包括 @fastify/error 5.0.0、process-warning 6.0.0、avvio 10.0.0、light-my-request 7.0.0、@fastify/proxy-addr 6.0.0 等；因 v5 使用 caret 范围，这些升级不影响 v5 用户。@fastify/ajv-compiler 5、fast-json-stringify 8、@fastify/fast-json-stringify-compiler 6 也按此路径，插件侧从 fastify-plugin@7.0.0-rc.0 开始。
- 📝 **迁移指南**：需要准备 Migration-Guide-V6.md，但按讨论应在稳定版 6.0.0 发布前最后阶段完成。

### [一个微小的 HTTP 响应预览如何最终缓冲了 64 MB 的下载](https://octri.dev/blog/how-a-response-preview-buffered-an-entire-download)

Octri 工程团队在监控 SDK 中尝试用 Node.js 原生 `fetch` 的 `Response.clone()` 截取 4 KB 响应预览，以低成本定位解析失败，却发现在只读取少量预览的情况下，未消费的克隆分支会把整个 64 MB 下载排队在内存中。文章通过 16 MB 与 64 MB 流式下载对比，解释 `ReadableStream.tee()` 的背压与排队行为，并给出按应用消费节奏内联采集预览的 `TransformStream` 方案，把额外 `arrayBuffers` 内存从约 64.07 MB 降到约 0.07 MB，同时保留原始响应元数据与取消语义的限制。

- 🧪 **测试设置**：使用分块返回的 64 MB 重复字节文件，客户端以流方式读取；在 Node.js v22.16.0 上每种场景跑 3 次取中位数，并在下载完成、GC 后观察 `arrayBuffers`。另测 16 MB 文件验证内存随响应体大小变化。
- 🐛 **内存问题**：保留未读取的 `Response.clone()` 分支时，`arrayBuffers` 从无克隆的 0.07 MB 增至 16.07 MB（16 MB）和 64.07 MB（64 MB）；4 KB 预览计划仍会让整个下载留在内存。`heapUsed` 仅从 6.69 MB 变到 6.91 MB，容易误判；应看独立的 `arrayBuffers`，它也被计入 `external`，不可相加。
- 🧩 **tee 机制**：`Response.clone()` 通过 `ReadableStream.tee()` 把响应体拆成两个可独立读取的分支。较快消费者继续拉取数据，较慢分支未读的 chunk 会排队，且队列没有固定上限；应用读完文件时，克隆侧已排队整个文件。
- 🔄 **提前读取取消**：先读克隆的前 4,096 字节再取消可把 `arrayBuffers` 降到约 0.26 MB；但取消一个 teed 分支时 promise 可能要等另一分支结束或取消，因此不能立即 `await reader.cancel()`，可先发起取消、待应用下载完成后再等待。该方法仍会拆分流并抢在应用前读取。
- ⚡ **内联预览**：用 `TransformStream` 包住 `response.body`，在应用消费 chunk 时把前 4,096 字节复制进预分配的 `Uint8Array`，随后原样 `enqueue`；应用读取转换后的 `body`，通过 `preview.subarray(0, captured)` 取预览。复制可避免持有大 chunk 的 backing buffer，背压可传播，监控侧无需独立拉流；16 MB 与 64 MB 场景均约 0.07 MB，且 SHA-256 校验通过。
- ⚠️ **方案限制**：内联方案在应用完全不读响应时收集不到预览，提前取消时也只能拿到已通过 transform 的字节。若把转换后的 body 包装成新的 `Response`，需自行保留原响应的 `url`、`redirected` 等元数据和取消行为，直接构造会丢失。
- 🛡️ **诊断边界**：多数监控指标（耗时、状态码、解析异常）无需单独读 body。4 KB 预览可识别预期 JSON 却返回 HTML 错误页等情况，但问题数据在响应后段时未必能解释解析失败；预览也可能含敏感信息，本地检查与上传服务器应分开决策。建议对大文件端点复测，关键变量是何时读取克隆而非读取多少。

### [发布 v5.0.0 · honojs/hono · GitHub](https://github.com/honojs/hono/releases/tag/v5.0.0)

Hono 发布 v5.0.0 重大版本，核心变化是包体积约减半、仅支持 ESM、运行时适配器拆分为 @hono/* 独立包并移除弃用 API，同时新增 hono/handler、Hono JSX Signals，以及以 Hono CLI 1.0、新模板和 skills 为核心的 agent-first 工具链；该版本含破坏性变更，升级前需按迁移指南处理。

- 🚀 **正式发布**：Hono v5.0.0 是重大版本，包体积约减半，并被称为首个 agent-first Hono；包含破坏性变更，升级前需阅读 Migration Guide。
- 📦 **体积减半**：安装体积从 1.32 MB 降至 0.71 MB（-46%），文件数 577 降至 318（-45%），tarball 251 KB 降至 172 KB（-32%）；原因是移除 CommonJS 构建、拆出运行时适配器、发布 .js 不再带 JSDoc。
- ⚙️ **仅 ESM**：hono 仅发布 ESM，CommonJS 构建移除；Node.js 需 22.12 或更高，require('hono') 在 Node 22.12 仍可用；TypeScript 的 moduleResolution 设为 bundler、node16 或 nodenext。
- 🧩 **适配器拆包**：运行时适配器不再随 hono 捆绑，改为独立版本的 @hono/* 包，如 @hono/aws-lambda、@hono/bun、@hono/cloudflare-workers、@hono/deno、@hono/netlify、@hono/vercel 等；@hono/cloudflare-pages 移除且无替代，hono/adapter 的 env() 与 getRuntimeKey() 保留；这些包兼容 Hono v4.13.9+，可先行迁移。
- 🛠️ **hono/handler**：新增 hono/handler，提供 defineHandler()、defineMiddleware()、composeHandlers()；defineHandler() 在 app 外定义处理器，返回对象转 JSON，字符串或 JSX 转 HTML；选项通过 Standard Schema 同时校验 param、query、json、form、header、cookie、body 与响应，可使用 Zod、Valibot、ArkType 且不增加依赖；请求无效返回 400，返回值不符 response 返回 500；handler.respondWith() 可复用处理器生成页面；defineHandler() 仍为实验性，API 可能变化。
- 🎨 **JSX Signals**：hono/jsx/signal 引入 signal、computed、effect、batch、untracked；signal 作为子节点或属性时 hono/jsx/dom 只更新对应文本或属性而不重渲染组件；HonoX islands 可共享组件外创建的 signal，无需 Context 和 props；服务端渲染读取创建时的值并忽略写入，信号应在浏览器写入；v5 中 Signals 为实验性。
- 🏢 **Agent-first CLI**：Hono CLI 1.0 面向编码 agent，所有命令输出 JSON，直接加载 Hono app 而无需启动服务器；提供 request、batch、routes、snapshot、diff、browse、init、agent-init 等命令；Cloudflare Workers 下 c.env 暴露真实的本地 KV、D1、R2 bindings。
- 📚 **模板与 skills**：create-hono 0.20 生成 Hono v5 项目，每个模板包含 AGENTS.md 指示 agent 使用 Hono CLI 而非启动 dev server；honojs/skills 提供 hono、hono-jsx、hono-void 三个 skill，可通过 npx skills add honojs/skills 添加。
- 📊 **Agent DX 数据**：Agent DX 测试中，无 Hono CLI 时 agent 在 15/15 次运行中启动 dev server，部分因服务器未退出而未完成；使用 CLI 和 skill 后为 0/15 启动且全部通过；无 CLI 时 24/44 次运行用 pkill -f vite 等停止其他项目服务器，使用后为 0/84；用 Hono 构建同一应用代码少 30-40%、token 少 15-30%。
- 🛡️ **安全默认**：c.req.json() 返回 unknown 而非 any；c.req.query() 与 c.req.queries() 不传 key 时可能返回 undefined；c.json() 对 undefined 等不可 JSON 序列化值抛出 TypeError，与 Response.json() 一致；handler 或中间件抛出的非 Error 值现在交给 onError。
- 🔑 **签名 cookie**：签名 cookie 的签名包含 cookie 名称；v4 签发的签名 cookie 在 v5 验证失败，应用需重新设置这些 cookie。
- 🔄 **路由与其他变更**：各路由器通配符匹配统一，修复 RegExpRouter 与 TrieRouter 的边界情况；段尾 * 是通配符且可匹配空，段中 * 如 /x*y 不是通配符，通配符后的可选参数如 /files/*/:name? 不再支持；c.executionCtx.access 在 Cloudflare Workers 上类型化；新增 @hono/ant 适配器；移除 app.fire()、app.mount()、req.matchedRoutes、req.routePath 等弃用 API。
- 🗓️ **v4 维护**：Hono v4 仅接收安全修复至 2027 年 4 月底，从 v4 分支发布；新功能和其他修复进入 v5，建议尽快升级。

### [Standard Schema](https://standardschema.dev/)

Standard Schema 项目提出一组用于 TypeScript 生态互操作的规范接口，包含基础的 Standard Typed、Standard Schema 和 Standard JSON Schema，通过 `~standard` 统一暴露版本、厂商、输入/输出类型、验证和 JSON Schema 转换能力。其目标是让工具只需接受一个符合规范的输入即可获得所需类型与能力，避免库专用适配器和额外依赖，规范全文可复制到代码库使用，也可通过 `@standard-schema/spec` 的 npm 与 JSR 包获取。

- 🚀 **规范发布**：项目发布一套 TypeScript 接口规范，覆盖数据验证、转换和 JSON Schema 生成；库作者可复制规范代码或使用 `@standard-schema/spec` 包，工具消费者可据此统一接入不同库。
- 🧩 **基础类型**：所有规范扩展 `StandardTypedV1`，要求实现 `~standard` 属性，其中包含 `version: 1`、`vendor` 和可选的 `types`；`types` 提供 `input` 与 `output`，并配套 `InferInput`、`InferOutput` 类型推断。
- ✅ **验证接口**：`StandardSchemaV1` 增加 `validate(value, options?)`，可同步或异步返回结果；成功时为 `{ value }`，失败时为 `{ issues }`，每个 issue 包含 `message` 和可选 `path`，`options.libraryOptions` 可传递厂商特定参数。
- 🔄 **JSON Schema 转换**：`StandardJSONSchemaV1` 增加 `jsonSchema.input/output(options)`，用于生成输入或输出 JSON Schema；转换不支持时应抛出错误。`target` 包含 `draft-2020-12`、`draft-07`、`openapi-3.0` 及未来字符串，建议实现者优先支持前两者，其中 `openapi-3.0` 是 `draft-04` 的超集。
- 🌐 **生态意义**：规范旨在让工具接受单一输入即可获得全部所需类型与能力，不再依赖库专用适配器或额外依赖，从而对实现者公平、对消费者友好，并让最终用户受益。

### [迁移到 v5 - Hono](https://hono.dev/docs/guides/migrating-to-v5)

Hono v5 保持核心精简，将运行时适配器拆分为独立包并改为仅发布 ESM，同时调整请求解析、通配符路由、签名 Cookie、JSX 属性类型和错误处理等行为，并移除多项废弃 API；升级时需要同步修改 TypeScript 配置、依赖包和调用方式。

- 🚀 **仅 ESM**：`hono` 移除 CommonJS 构建，仅发布 ESM；Node.js 需 22.12 或更高版本，`require('hono')` 在该版本仍可用，因为它能 require ES 模块。
- ⚙️ **TypeScript 配置**：`moduleResolution` 需设为 `bundler`、`node16` 或 `nodenext`；`node`（node10）无法解析 `hono/cookie` 等子路径。若编译为 CommonJS，用 `module: nodenext`；`node16` 会对 `import { Hono } from 'hono'` 报 TS1479。
- 📦 **适配器独立发布**：`hono/<runtime>` 运行时适配器不再随 `hono` 打包，需安装并改从 `@hono/aws-lambda`、`@hono/bun`、`@hono/cloudflare-workers`、`@hono/deno`、`@hono/lambda-edge`、`@hono/netlify`、`@hono/service-worker`、`@hono/vercel` 等独立包导入；`hono/cloudflare-pages` 无替代，Cloudflare 建议改用 Workers 静态资源。`hono/adapter` 中的 `env()` 和 `getRuntimeKey()` 仍留在 `hono`。
- 🐛 **非 Error 异常**：处理器或中间件抛出的字符串、普通对象等非 `Error` 值现在会包成 `Error` 进入 `onError`，默认 500；原值在 `err.cause`，字符串也作为 `err.message`，且不再从 `app.fetch()` 向外传播。
- 🔧 **颜色工具调整**：`hono/utils/color` 移除 `getColorEnabledAsync()`，改用 `getColorEnabled()`；在 Cloudflare Workers 需传入 bindings。`logger()` 中间件已自动处理，无需修改。
- 🔍 **查询类型变化**：不带 key 的 `c.req.query()` 和 `c.req.queries()` 现返回 `Record<string, string | undefined>` 和 `Record<string, string[] | undefined>`，解构值可能为 `undefined`。
- 🧠 **请求体解析**：`c.req.json()` 返回 `Promise<unknown>` 而非 `Promise<any>`，需显式传类型或用 `c.req.valid()`；`HonoRequest` 只缓存 body 的一个来源（text 或 bytes）并据此构建其他形式，`c.req.json()` 每次返回同一对象，`cloneRawRequest()` 在从 text 重建 bytes 且长度变化时去掉 `Content-Length`，由运行时重设。
- ⚠️ **JSON 响应校验**：`c.json(undefined)` 以前返回空 body，现在像 `Response.json()` 一样抛 `TypeError`；函数或 symbol 等不可 JSON 序列化的值同样抛错。
- 🧭 **通配符语义统一**：各路由器统一 `*` 通配符语义：段尾 `*` 可匹配空内容，段中如 `/x*y` 不是通配符，单独 `*` 匹配一个非空段；`/x*/y` 可匹配 `/xz/y` 但不匹配 `/x/z/y`，`/wild/*/card` 不匹配 `/wild//card`。RegExpRouter 不能同时注册 `/x*/y` 和 `/x/*` 并抛 `UnsupportedPathError`，SmartRouter 回退 TrieRouter；通配符后的可选参数如 `/files/*/:name?` 不再支持。
- 🛡️ **签名 Cookie 更新**：`setSignedCookie()`、`getSignedCookie()`、`serializeSigned()`、`parseSigned()` 现在把 Cookie 名称和值一起签名，某个名称签出的值不能在另一个名称下通过校验；v4 签发的签名 Cookie 在 v5 校验失败，应用应重新设置，secret 可继续使用。
- 🎨 **JSX 属性信号**：`hono/jsx/signal` 的 signal 可作为内置元素属性，`JSX.IntrinsicElements` 的属性类型变为 `T | SignalLike<T>`；从该类型 props 读取属性时需先收窄，例如判断 `typeof props.href === 'string'`。
- 🛠️ **废弃 API 移除**：移除 `app.mount()`，改用 `hono/mount` 的 `mount()` 中间件；移除 `app.fire()`，改用 `@hono/service-worker` 的 `fire(app)`；`c.req.matchedRoutes` 和 `c.req.routePath` 改用 `hono/route` 的 `matchedRoutes()`、`routePath(c)`。
- 📝 **SSG 钩子改插件**：`toSSG()` 的 `beforeRequestHook`、`afterResponseHook`、`afterGenerateHook` 改为通过 `plugins` 传入；`defaultPlugin()` 仅在省略 `plugins` 时自动应用，需要时须显式加入。
- 📚 **其他 API 清理**：Bearer Auth 的 `noAuthenticationHeaderMessage` 等改到 `*.message`；Serve Static 移除 `pathResolve`；SSG Helper 用 `X_HONO_DISABLE_SSG_HEADER_KEY` 替代 `SSG_DISABLED_RESPONSE`；`timingSafeEqual()` 只接受字符串，Basic/Bearer Auth 的 `hashFunction` 类型改为 `(input: string) => string | null | Promise<string | null>`；`getQueryStrings()` 移除并改用 `URL` API；`UnOfficalStatusCode` 改为 `UnofficialStatusCode`；`checkOptionalParameter()` 不再从 `hono/utils/url` 导出。

### [为 Lockfile 辩护 | Andrew Nesbitt](https://nesbitt.io/2026/12/07/in-defence-of-lockfiles.html)

2026年12月7日，针对 Mike McQuaid 提出的「也许 lockfile 是个坏主意」，文章主张 lockfile 仍是语言包管理器最好的特性之一：它固定一次依赖解析结果，让部署、回滚、CI、安全响应和审计可复现，并让开发者自己决定何时更新依赖；代价是安全更新要经过 PR/CI/部署且易冲突，但不应因此放弃 lockfile。

- 🧩 **核心机制**：lockfile 保存一次解析后的版本答案，安装时只下载锁定版本；`Gemfile.lock` 有 `PLATFORMS` 段，`uv.lock` 按所有操作系统和架构解析，一个文件可覆盖 Linux 服务器和 Mac 笔记本。
- 📦 **可复现部署**：同一提交在两台服务器、不同时间或自动扩缩容新增实例上安装相同版本；重试部署沿用失败部署的依赖，回滚坏提交恢复上一提交测试过的依赖；六个月前部署的一行热修复仍基于同一组依赖发布。
- ⚡ **安装与 CI**：解析器已运行过，包管理器只需下载 lockfile 中的版本，安装更快；CI 矩阵中每个任务从同一文件安装，若只有 Windows 任务失败，平台就是与通过任务的主要差异。
- 🛡️ **安全与审计**：安全公告或恶意发布出现时，搜索 lockfile 可找到受影响仓库（含仅传递依赖），Dependabot、SBOM 生成器、漏洞扫描器和许可证检查器都读取它；注册表或镜像返回不同字节时校验和会让安装失败。恶意版本会在人或机器人下次更新时安装，`cooldown` 可推迟数天；每次构建都解析则下一次构建就可能装上，且常带生产凭据。
- 🔍 **历史与审查**：`git log -p Gemfile.lock` 能看出每个版本由哪个提交加入，评审者在 PR diff 中看到每次版本变化；超出 `git log` 的查询可用作者写的 `git-pkgs` 探索这段历史。
- 🔄 **替代方案**：Docker 镜像冻结整个文件系统，编译后的 Go/Rust 二进制在构建时链接依赖，vendoring 提交依赖源码，发行版稳定版只收安全补丁，日期快照让包索引候选固定，venv/`node_modules` 保留上次安装版本，Homebrew 用滚动公式并由 CI 测试依赖。局限：镜像/二进制需重建才能更新且平台单一、体积大难审查；快照每次安装仍要重新解析，解析是 NP-complete 且解析器输出可能随版本变化；lockfile 是可读的版本列表，可 grep、可在 diff 中审查，并覆盖多平台。
- ⚠️ **更新成本**：今年安全发布更多，有 lockfile 时每个更新都是每个仓库的 PR、CI 和部署；Dependabot 开 PR 快于维护者合并，后续 PR 易产生 lockfile 冲突；更新单个包也可能改变树中其他包版本。删除 lockfile 只能让下一次全新安装拿到修复，运行中的服务器和已构建镜像仍需重新部署；作者希望包管理器改善安全更新的用户体验。
- 🎯 **控制权**：作者最看重 lockfile 让自己决定依赖何时变化；每次安装都解析会把安装和更新变成同一操作，而人往往只想做其中一个。希望更新更容易，但不放弃在不更新依赖的情况下安装。

### [为什么我还不能完全迁移到后量子密码学](https://adventures.nodeland.dev/archive/why-i-cannot-fully-migrate-to-post-quantum/)

一位开源维护者在尝试把日常开发与开源维护工作流迁移到后量子密码学时发现，后量子加密已基本可用，但 GitHub 与 GnuPG 仍把 SSH 身份认证和软件签名身份留在经典密码学时代；标准化的后量子算法虽已出现，开发工具链、互操作性和密钥轮换仍未跟上，完整迁移因此受阻。

- 🛡️ **三类密码用途**：作者依赖密码学完成 SSH 认证以访问代码仓库和基础设施、用数字签名认证 Git 提交/标签/软件发布、以及加密机密通信；目前加密支持在增加，认证和数字签名仍是主要障碍。
- 🧩 **GitHub SSH 进展**：GitHub 已引入基于 `ML-KEM-768` 与 `X25519` 组合的后量子 SSH 密钥交换，用于抵御 harvest-now-decrypt-later 攻击，但认证仍推荐非量子抗性的 `Ed25519`。
- ⚠️ **供应链风险**：对公开开源仓库而言，真实性可能比机密性更重要；未来量子攻击者若可伪造维护者凭据或软件发布签名，将构成显著的软件供应链风险。
- 🔄 **GnuPG 局限**：GnuPG 2.5 通过 `ML-KEM` 支持后量子加密，但尚不支持后量子数字签名或主认证密钥；给经典主密钥添加后量子加密子密钥只是部分方案，主密钥一旦失陷，攻击者仍可授权欺诈子密钥并冒充所有者，不过此前加密的后量子消息仍受保护。
- 📚 **标准已备**：`RFC 9980` 已标准化混合 `ML-DSA` 签名和基于哈希的 `SLH-DSA` 签名，缺的是广泛实现与互操作性；从 GPG Suite 切换到上游 GnuPG，或生成更大的 RSA/ECC 密钥，都不能解决根本问题。
- 🛠️ **GitHub 待补**：完整迁移需要 GitHub 支持后量子 SSH 认证，包括用户密钥和服务器主机密钥，并支持通过 SSH 与 OpenPGP 验证后量子 Git 提交和标签签名。
- 🔧 **GnuPG 待补**：还需要 GnuPG 支持后量子主认证密钥和签名子密钥，包括 `ML-DSA` 与 `SLH-DSA`，并让图形密钥管理器、CI/CD 系统和软件发布验证基础设施具备互操作性。
- 🧭 **生态要求**：生态还需密码学敏捷性和算法多样性，让用户能采用更强参数及基于不同数学基础的备选算法，并开展大规模教育与密钥轮换行动，帮助数百万开发者和维护者在经典密码学实际可被量子攻击前迁移现有身份。
- ✅ **结论**：问题已不只是后量子算法是否可用，而是其在软件开发生态中的采用；作者可以把部分工作流迁移到后量子加密，但在保持与日常依赖基础设施兼容的同时，尚不能完整迁移认证凭据和软件签名身份。

### [tui | 用 TypeScript 编写的终端应用，可编译为原生程序](https://tui-sdk.dev/)

Vercel Labs 的 tui 是面向终端应用的 TypeScript 框架，可经 scriptc 编译为原生可执行文件：产物约 2 MB、启动约 2 ms、内存约 4 MB，宣称相较 Node 最高快 80 倍、小 50 倍、省 20 倍内存，同一份代码也能跑在 Node.js 上。它同时强调 agent-native：应用可一行接入 MCP 服务，并能在没有真实终端的环境中按键、点击和读取屏幕文本进行自动化测试。

- 🚀 **安装与发布**：通过 `npm install tui` 安装框架，并用 `npx skills add vercel-labs/tui` 添加相关技能；目标用户是构建终端应用的人类开发者和代理开发者。
- ⚡ **原生编译**：`npx scriptc build app.ts -o app` 将 TypeScript 应用编译为单个原生可执行文件，约 2 MB、启动约 2 ms、内存约 4 MB；相较 Node 最高快 80 倍、小 50 倍、省 20 倍内存，同一代码仍可在 Node.js 运行。
- 🧠 **Agent 原生**：通过 `agentServer` 一行配置即可把应用变成 MCP server，代理按名称列出并操作屏幕元素，无需截图读取；示例通过 `allow` 回调过滤 `dialog` 组件，并可用 `fx mcp add files -- files mcp` 接入。
- 🧪 **无终端测试**：`createTestApp` 在无终端环境下运行应用，屏幕以文本行和单元格字符/样式返回；测试可调用 `press`、`click` 和 `cell` 等读取状态，示例验证水果列表选中并点击 `cherry`。
- 📚 **代理友好文档**：每个文档页面都提供 Markdown 版本，在地址后加 `.md` 即可获取，也可从 `llms.txt` 开始，方便代理读取文档。
- 🔍 **编译覆盖诊断**：`scriptc coverage` 会列出每一行无法编译为原生代码的位置及原因，帮助定位原生编译限制。
- 🧩 **布局与渲染**：布局按终端尺寸把矩形拆成行列；渲染逐帧与上一帧比较，只发送变化的单元格；Unicode 17 宽度覆盖宽字符、emoji 序列和组合字符。
- 🎨 **图形与动效**：支持逐像素着色、kitty 和 Ghostty 图片、弹簧/过渡/缓动、像素与盲文点阵、折线图和 sparklines。
- 📦 **组件与交互**：内置 Listbox、Tabs、Table、Input、Dialog 及同契约自定义组件，支持 Markdown、文本/选择/确认/加载/进度提示，以及修饰键、kitty 键盘协议、粘贴、点击和滚轮。
- 📈 **长列表与游戏**：可每帧在数毫秒内过滤百万行；游戏能力包括精灵、瓦片地图、碰撞、相机和固定步长。

### [scriptc | TypeScript 转原生编译器](https://scriptc.dev/)

scriptc 是 TypeScript-to-Native 编译器，可将 TypeScript 和 JavaScript 编译为 macOS、Linux、Windows 原生可执行文件或 WebAssembly 模块，产物运行不依赖 Node.js。其流程先用 TypeScript 编译器按 tsconfig.json 做类型检查并选择原生表示，再由 LLVM 生成机器码并纳入 npm 依赖，最终产出单文件；同时提供 coverage 报告、跨平台构建和与 Node.js 的对照测试能力。

- 🎯 **编译目标**：将 TypeScript 和 JavaScript 编译为原生可执行文件或 WebAssembly 模块，面向 macOS、Linux、Windows，运行时不要求安装 Node.js。
- 🧩 **三步流程**：先由 TypeScript 编译器检查程序并利用类型选择原生表示，再由 LLVM 为程序和导入的 npm 包生成机器码，最后产出单个可执行文件或 WebAssembly 模块；不支持项会给出代码、位置和提示。
- 🔍 **覆盖检查**：可用 `scriptc coverage` 在构建前查看程序有多少内容可编译，报告会解释不支持项并建议修复；示例中 hello.ts 的 2 条语句全部静态编译，达到 100%。
- 🧠 **类型驱动**：编译器使用 TypeScript 的类型信息和收窄规则选择原生表示，并识别不受支持的操作。
- 📦 **依赖打包**：程序导入的 npm 包会编译进可执行文件，运行时不再读取 node_modules。
- 🌐 **跨平台构建**：可从一台机器构建 Linux、Windows 和 WebAssembly 目标，也能为 iOS 和 Android 应用构建静态库。
- 🧪 **Node 对照**：测试套件会分别在 Node.js 和编译后的可执行文件中运行每个测试程序，比较输出和退出码，并用 AddressSanitizer 构建检查内存错误。
- 🛠️ **CLI 使用**：可通过 `scriptc run fib.ts` 直接运行 TypeScript，或用 `scriptc build fib.ts -o fib` 产出原生二进制；quickstart 覆盖平台要求和 npm 依赖。

### [示例 | tui](https://tui-sdk.dev/docs/examples)

`tui` 以单个 TypeScript 文件为示例，展示应用既能在浏览器中运行，也能在 Node.js 中执行并通过 `scriptc` 构建为原生可执行文件；示例覆盖动画、游戏、数据可视化、聊天、日志和 agent 交互，体现跨端运行与丰富的界面能力。

- 🌐 **跨端运行**：每个示例都是 `examples` 目录中的一个 TypeScript 文件，同一文件可在浏览器中运行，也可用 `node examples/<name>.ts` 在 Node.js 中运行。
- 🛠️ **原生构建**：任意示例可通过 `npx scriptc build examples/<name>.ts -o <name>` 构建为原生可执行文件，页面为精选示例分别列出 node 与 scriptc 命令。
- 🎨 **交互示例**：精选应用包括烟花、锦鲤池、第一人称射击、部署地球、仪表盘、墨水模拟、风暴雷达、桌面窗口、依赖图、滚动部署、延迟山脊线、Trace 缩放、聊天、日志、命令面板和部署命令，支持点击、拖动、键盘、滚轮、悬停和文本输入等交互。
- 🧩 **逐像素机制**：多个示例采用逐像素渲染或光线投射：`shooter.ts` 每像素光线投射并以 W/A/D 和 Space 操作，`dashboard.ts` 每帧重绘所有像素，`earth.ts` 为每个像素着色并展示云层、夜间城市灯光和城市间请求。
- 🔍 **大数据检索**：`finder.ts` 的命令面板在每次按键时搜索 12,480 个文件和命令；`logs.ts` 支持实时请求日志按 `status:500` 等条件过滤；`million.ts` 展示百万行日志在追加和输入时过滤。
- 📊 **界面与可视化**：示例覆盖 Listbox、Tabs、Input、Table、Dialog、流式 Markdown、图表、仪表、sparkline、像素缓冲区图像、braille 点阵地球和延迟直方图等界面与可视化能力。
- ⚙️ **输入与终端**：`events.ts` 展示按键及修饰键、粘贴、点击、滚轮和对应字节；`unicode.ts` 处理宽字符、emoji 序列、旗帜、keycap 和组合标记；`keys.ts` 展示不使用 `runApp` 的终端与单元格。
- 🧠 **Agent 集成**：`driven.ts` 展示文件选择器及通过 `snapshot` 和 `act` 使用它的 agent；`agent-chat.ts` 展示编码 agent 聊天、工具执行和 Markdown 流式回答；`agent.ts` 展示可被 MCP 读取和操作的列表应用。
- 📦 **动画与物理**：`glide.ts` 展示弹簧和过渡效果，包括滑动高亮、滑入面板、数字计数和移动行；`fluid.ts` 与 `ink.ts` 展示指针搅动的流体或墨水模拟；`ember.ts` 展示像素精灵、tilemap、相机、碰撞和固定步长的洞穴射击。

### [GitHub - vercel-labs/tui：用 TypeScript 构建快速终端应用，可编译为原生程序 · GitHub](https://github.com/vercel-labs/tui)

vercel-labs 开源了 tui，一个用 TypeScript 编写终端应用的库：应用通过 view 函数从状态绘制整屏，输入处理、Unicode 宽度和屏幕差异渲染由库负责；同一份代码可在 Node.js 24 或更高版本运行，并可用 scriptc 编译成单个原生可执行文件。项目目前处于实验阶段，1.0 前 API 会发生变化。

- 🚀 **实验性发布**：vercel-labs/tui 以 Apache-2.0 许可证发布，定位是快速 TypeScript 终端应用并可编译为原生程序；当前 API 尚未稳定，1.0 前会调整。
- 🧩 **核心模型**：`runApp` 接收 `view` 函数，根据状态绘制整个屏幕；tui 负责按键、粘贴、鼠标、Unicode 宽度和屏幕 diff 等底层处理。
- 📦 **安装与构建**：通过 `npm install tui` 和 `npm install -D scriptc` 安装，需在 `package.json` 设置 `"type": "module"`；构建原生可执行文件需要 clang 和链接器，`node app.ts` 可直接运行，`npx scriptc build app.ts -o app` 生成原生程序。
- 🛠️ **CLI 与脚手架**：`npx tui` 可交互浏览并运行仓库示例，`npx tui hello` 直接运行单个示例，`npx tui init my-app` 生成 `app.ts` 和 `package.json`，`--example dashboard` 可从示例起步；`tui` 命令不运行用户应用，也不改变库导出。
- 🎨 **组件与绘制**：内置 `Listbox`、`CheckboxGroup`、`Tabs`、`Table`、`Tree`、`Input`、`Textarea`、`Dialog`、`ScrollArea` 等组件；支持 `definePrimitive` 自定义组件、`tui/prompt` 提示、Markdown、Canvas、Shader、图表、图片、弹簧动画、过渡、过滤匹配、进度条和 Unicode 17 宽度工具。
- 🧠 **面向 Agent 与测试**：`tui/agent` 是 MCP server，提供 `snapshot` 和 `act`，让 agent 读取并操作运行中的应用；`createTestApp` 可在无终端环境下运行应用，测试中可按键、输入、点击并读取屏幕。
- ⚡ **性能数据**：原生可执行文件启动约 2ms，首帧比 Node.js 最多快 80 倍；二进制体积约为 Node.js 运行时的 1/50（stripped 后 2.2MB），内存占用约为 1/20（约 4MB 对 93MB），基准命令为 `pnpm bench:node-vs-native`。
- 📚 **示例与文档**：提供 `hello.ts`、`table.ts`、`logs.ts`、`motion.ts`、`shader.ts`、`fluid.ts` 等示例，覆盖聊天、表格、百万行日志过滤、动画图表、shader 和流体模拟；文档包含 Quick Start、Components、Agents、Performance 和 API reference。

### [Postgres 中的 JSON：100 万行 JSONB 依然快吗？ - 博客](https://exobench.ai/blog/jsonb-at-scale?utm_source=nodeweekly&utm_medium=newsletter&utm_campaign=nw-2026-12-10-sponsoredlink)

ExoBench 作者 Alexander Ioffe 在 Postgres 17.11 上用 1M 行订单表实测 jsonb 列上的计数查询，发现 jsonb_path_ops GIN 索引无法处理大于比较，查询仍全表扫描 34,598 页、283 MB，耗时 76 ms；在字段上建普通表达式索引也不会被采用，只有使用与查询一致的 ::int 转换建表达式索引才会走 Bitmap Heap Scan，但仍读取约 74% 的表；把字段提升为普通 int 列后走 Index Only Scan，只读 45 页、369 KB、8 ms，数据读取量相差 769 倍。文章借此说明开发库小数据量下的“快”具有误导性，并给出迁移字段、表达式索引和用 ExoBench 验证的实践建议。

- 🧪 **实测方法**：在 Postgres 17.11 上用 ExoBench 对 1M 行合成订单表各跑 10 次，每个字段约 10% 缺失，对比 GIN、普通路径索引、带 cast 表达式索引和普通列，基准查询为 count(*) WHERE (details->>'units_shipped')::int > 950。
- 🐛 **GIN 索引未被使用**：jsonb_path_ops GIN 只能回答 @> 包含问题，无法处理大于比较；Postgres 走 Parallel Seq Scan，1M 行读取 34,598 页、283 MB，耗时 76.19 ms，过滤掉约 955,000 行才得到 44,982 行。
- ⚠️ **普通路径索引无效**：在 (details->>'units_shipped') 上建 btree 索引后计划仍是 Parallel Seq Scan，页数完全不变，56.01 ms 与 61 ms 的差别只是运行噪声。
- 🔧 **带 cast 的表达式索引**：索引和查询使用相同的 ::int 转换后，Postgres 才采用 Bitmap Heap Scan，1M 行读 25,595 页、210 MB、31.95 ms；由于匹配行分散，仍需读取约 74% 的表。
- ⚡ **普通列最优**：把 units_shipped 提升为普通 int 列并建 btree 索引后走 Index Only Scan，1M 行只读 45 页、369 KB、8.02 ms，Heap Fetches 为 0，与 GIN 方案相差 769 倍数据量。
- 📊 **三类查询对比**：在 count、region 等值查询、top 100 排序三类查询中，GIN 只加速其擅长的 @> 查询（14,003 页），对 count 和 top 100 仍扫全表；普通列分别只读 45、20、100 页。三个面板刷新一次，GIN 方案读 683 MB、约 190 ms，普通列读 1.4 MB、约 10 ms。
- 🎯 **迁移建议**：优先把需要过滤或排序的字段提升为普通列；暂时不能迁移时，为每个字段建与查询 cast 一致的表达式索引，排序索引需匹配 ORDER BY 的 DESC NULLS LAST 等方向；可用 pg_stat_statements 找总耗时最高的 jsonb 查询，Prisma 的 log: ['query'] 和 Drizzle 的 logger: true 可打印实际 SQL。
- 🛠️ **ExoBench 预览**：ExoBench 让 AI 助手在一次性数据库上按指定行数基准测试查询，现处于预览、无需信用卡，可在浏览器中运行，也可通过 MCP server 接入 Claude Code 或 Cursor；一次回放约 32 秒，实际运行约 2 分钟。
- ⚠️ **测试限制**：数据为合成且分布均匀，extra 列为空；只测读取，未计 GIN 等索引的写入成本；每行约 280 字节；相同计划下毫秒波动可达 36%，页数最多差 6 页；测试为热缓存、最高 1M 行。

### [GitHub - rivet-dev/open-orange：在 AWS、GCP、Azure 或自己的服务器上原样运行 Cloudflare Workers 和 Durable Objects。 · GitHub](https://github.com/rivet-dev/open-orange)

OpenOrange 是 Rivet 维护的开源项目，目标是在 AWS、Google Cloud、Azure 或自有服务器上原样运行现有 Cloudflare Workers 和 Durable Objects，提供 `orange dev`、`orange deploy` 和 `orange migrate` 等命令完成本地开发、部署和零停机迁移，并通过 Rivet Actor、容器和 S3 支撑 Durable Objects 的放置、路由与 SQLite 数据存储；其卖点包括保留 Wrangler 配置、按底层资源计费、较低成本以及取消 Cloudflare 的多项运行时限制。

- 🚀 **项目定位**：OpenOrange 让现有 Cloudflare Workers 项目无需改代码运行在 AWS、Google Cloud、Azure 或自有服务器，目标是零重构、零停机迁移、保留开发体验、简化账单并便于扩展。
- 🛠️ **开发命令**：安装 `open-orange` 后，在含 `wrangler.jsonc`、`wrangler.json` 或 `wrangler.toml` 的项目中运行 `orange dev`，对应 `wrangler dev`；Worker 默认监听 `http://localhost:8787`，每个 Durable Object 作为 Rivet Actor 运行并拥有独立 SQLite 数据库，数据保存在 `.open-orange/`。
- 📦 **部署流程**：`orange deploy` 会构建 Worker 镜像并发布到 Rivet 集群，然后输出公开 URL；使用前需 `orange login` 和 `orange link --cluster <cluster-name>`，部署还需要 Docker，运行环境要求 Node.js 22 或更高版本和 pnpm。
- 🔄 **迁移能力**：`orange migrate` 可在应用持续服务时把 Durable Objects 从 Cloudflare 迁出并声称零停机；D1 复制期间会中断数分钟，R2 兼容 S3，可用 `rclone` 或 `aws s3 sync` 搬迁存储桶。
- 🌐 **运行形态**：支持 Rivet Cloud 全托管专用集群、BYOC 在用户自己的 AWS、Google Cloud 或 Azure 账户中由 Rivet 运维，以及 Apache 2.0 开源自托管，可部署在任意云、Hetzner、本地或隔离环境。
- ⚙️ **架构机制**：用户容器运行 Workers 和 Durable Objects，Rivet 负责把每个 Durable Object 放置到容器并将请求路由到它，S3 存储每个对象的 SQLite 数据，扩容通过增加机器实现；OpenOrange 在 Node.js 上实现 Workers API，不运行 workerd，使用 Wrangler 读取配置并复用部分 MIT 许可代码如 Workflows 引擎。
- 📈 **成本对比**：按原始 AWS 资源计价，Durable Object 计算为每 GB-小时 0.0094 美元，对比 Cloudflare 的 0.045 美元，便宜 4.8 倍；存储为每 GB-月 0.023 美元，对比 0.20 美元，便宜 8.7 倍；SQLite 写入约每百万行 0.18 美元，对比 1.00 美元，便宜 5.7 倍。
- ⚡ **运行时限制**：不采用 Cloudflare 的 128 MB 内存、单请求 30 秒默认和 5 分钟上限、每请求 6 个并发连接、每 Durable Object 10 GB 存储和 64 MiB Worker bundle 等限制；Node.js 堆默认约 4 GB 且可配置，CPU、Cron、队列和 alarm handler 无固定上限。
- 🔗 **绑定兼容**：Durable Objects 为部分支持，每个对象对应一个 Rivet Actor；KV、D1、Rate Limiting、Queues、Cron Triggers、Hyperdrive 为 drop-in；R2、Workers AI、Send Email、Browser Rendering、Sandbox 为可插拔；Workflows、Tail Workers、Worker Loader 为部分支持；Analytics Engine、Vectorize、Images、Media、Stream、Pipelines、AI Search 等不支持。
- 🏢 **许可维护**：OpenOrange 采用 Apache-2.0 许可，由 Rivet 维护，声明与 Cloudflare 无关联或背书；自托管 Rivet 时只需承担云账单，Rivet Cloud 和 BYOC 的定价另行公布。

### [Helmet v9 发布](https://evanhahn.com/helmet-9/)

Helmet.js 发布 v9 大版本，这个模块用于设置与安全相关的 HTTP 响应头。此次更新包含少量破坏性变更：不再支持不受支持的 Node.js 版本，并收紧对部分无效或异常输入的处理；官方认为多数用户不会受影响。项目继续维持低维护成本和尽量少的破坏性变更策略，同时保留多年遗留的旧别名，以避免给下游用户带来升级负担。

- 🚀 **发布 v9**：Helmet.js 发布下一个大版本 v9，模块用于设置与安全相关的 HTTP 响应头，完整变更见 changelog。
- ⚠️ **破坏性变更**：v9 不再支持不受支持的 Node.js 版本，并收紧部分无效或异常输入；官方预计多数用户不会遇到问题。
- 🧩 **兼容策略**：Helmet 以低维护为目标，尽量减少破坏性变更；多年保留的 legacy aliases 旧别名仍继续存在，因为移除它们可能对不想改代码的用户造成干扰。
- 📈 **下载规模**：今年下载量超过 600 million，接近去年的 3 倍；作者称它是可能并非必需的小工具，但对此关注度感到荣幸。

### [Helmet.js](https://helmet.js.org/)

Helmet 是用于 Node.js/Express 应用的安全中间件，通过设置 HTTP 响应头缓解跨站脚本、点击劫持、MIME 类型嗅探和 HTTPS 降级等风险；调用 `helmet()` 可默认设置 13 个响应头，并支持逐项禁用、针对单个响应头配置，也可作为独立 Node.js 或其他框架的中间件使用。

- 🛡️ **默认防护**：在 Express 中执行 `app.use(helmet())` 即设置 13 个 HTTP 响应头，目标是快速集成且后续低维护；Helmet 也可用于独立 Node.js 或其他框架。
- 🧩 **配置机制**：每个响应头都可通过传入 `false` 禁用，也可用对应响应头的选项对象进行配置；每个响应头还能作为独立中间件使用，例如 `helmet.contentSecurityPolicy()` 或 `helmet.xFrameOptions()`。
- 🎯 **CSP 默认策略**：`Content-Security-Policy` 默认包含 `default-src 'self'`、`object-src 'none'`、`script-src 'self'`、`script-src-attr 'none'`、`style-src 'self' https: 'unsafe-inline'`、`upgrade-insecure-requests` 等指令，可缓解大量攻击但通常需要按应用配置；Helmet 对 CSP 校验很少，应借助 CSP Evaluator 等工具检查。
- ⚙️ **CSP 定制**：配置 `contentSecurityPolicy.directives` 时，键可用 camelCase 或 kebab-case，值为字符串或函数的数组/可迭代对象，函数会收到 req 和 res；指令会合并进默认策略，`useDefaults: false` 可关闭合并，`reportOnly: true` 可改为设置 `Content-Security-Policy-Report-Only`，`dangerouslyDisableDefaultSrc` 不推荐使用。
- ⚠️ **开发环境限制**：默认的 `upgrade-insecure-requests` 会让浏览器把 HTTP 升级到 HTTPS，Safari 可能将 `http://localhost` 升级为 `https://localhost` 并造成问题；开发时可把 `upgrade-insecure-requests` 设为 `null` 禁用，HSTS 在本地开发也可能导致类似重定向问题。
- 🔑 **HSTS 默认值**：`Strict-Transport-Security` 默认值为 `max-age=31536000; includeSubDomains`；`maxAge` 以秒计且默认 365 天，`includeSubDomains` 默认 `true`，`preload` 默认 `false`，可按需调整或禁用。
- 🌐 **跨源相关头**：`Cross-Origin-Opener-Policy` 默认 `same-origin`，`Cross-Origin-Resource-Policy` 默认 `same-origin`，`Origin-Agent-Cluster` 默认 `?1`；`Cross-Origin-Embedder-Policy` 默认不设置，可显式启用为 `require-corp` 或 `credentialless`。
- 🧪 **其他默认响应头**：默认还包括 `Referrer-Policy: no-referrer`、`X-Content-Type-Options: nosniff`、`X-DNS-Prefetch-Control: off`、`X-Download-Options: noopen`、`X-Frame-Options: SAMEORIGIN`、`X-Permitted-Cross-Domain-Policies: none` 和 `X-XSS-Protection: 0`；`X-Frame-Options` 支持 `DENY` 和 `SAMEORIGIN`，不支持 `ALLOW-FROM`。
- 📦 **移除 X-Powered-By**：Helmet 默认移除 Express 等框架设置的 `X-Powered-By` 响应头，安全收益有限，主要节省带宽；可通过 `xPoweredBy: false` 让 Helmet 忽略该行为，Express 用户也可使用内置方式禁用该头。

### [GitHub - oozcitak/xmlbuilder2：用于 node.js 的 XML 构建器 · GitHub](https://github.com/oozcitak/xmlbuilder2)

xmlbuilder2 是面向 Node.js 的 XML 构建器，它在 DOM 节点之上提供可链式调用的函数，支持从链式调用、JS 对象或 XML 字符串创建和解析文档，并能在不同格式间转换、输出格式化 XML；项目还提供浏览器端压缩包与 CDN 用法，并明确以用户预期优先、参考成熟实现和遵循 XML 规范的设计原则。

- 🧩 **链式构建**：create({ version: '1.0' }) 返回的节点可连续调用 ele()、att()、txt()、com()、up() 等方法构建 XML 树，最后用 end({ prettyPrint: true }) 序列化为字符串。
- 🔄 **格式互转**：create() 可接收 JS 对象（用 @att 表示属性）或解析 XML 字符串；end({ format: 'object' }) 可输出 JS 对象，convert(xmlStr, { format: 'object' }) 可一步完成转换。
- 📦 **安装与浏览器包**：通过 npm install xmlbuilder2 安装；浏览器端可使用 npm 包内的 lib/xmlbuilder2.min.js，也可从 jsDelivr 或 unpkg CDN 引入该压缩包。
- 🛠️ **构建方式**：克隆仓库后执行 npx webpack 可构建压缩生产包；该库作为 DOM 节点包装层，通过增加链式函数简化 XML 文档创建和处理。
- 🧭 **设计原则**：维护者按优先级决策：先做用户预期行为，即使偏离 XML 规范也会记录并提供严格规范行为选项；再遵循 libxml2、DOMParser、XMLSerializer 等参考实现；最后遵循 XML 规范。

### [GitHub - appfeel/node-pushnotifications：适用于 GCM、APNS、MPNS、AMZ 的推送通知（根据设备令牌自动检测） · GitHub](https://github.com/appfeel/node-pushnotifications)

node-pushnotifications 是一个面向 Node.js 的统一推送通知库，通过单一 API 支持 FCM、APNs、Web Push、WNS 和 ADM，允许在一次 send() 调用中混合不同平台设备并返回一致的结果结构。版本 7 将最低 Node.js 要求提升至 24，调整 FCM topics/conditions 为目标格式，废弃 data.recipients，升级 firebase-admin 14，并将包结构从 lib/ 迁移到 src/，影响深导入路径和类型使用。

- 🌐 **统一多平台推送**：一次 `send()` 调用可混合 Android、iOS、Web、Windows 和 Amazon 设备，各服务返回统一结果结构；底层基于 `firebase-admin`、`@parse/node-apn` 和 `web-push`，支持 APNs `.p8` 与证书认证、iOS/Android 静默推送、Promise/回调 API 和 TypeScript 类型。
- 📦 **安装与运行要求**：通过 `npm install node-pushnotifications` 安装，要求 Node.js 24 或更高版本；包为 CommonJS，兼容 `require` 和 `import`；TypeScript 类型随包发布，需 TypeScript 5.5 及以上和 `@types/node`，若已安装 `@types/node-pushnotifications` 应移除，payload 建议标注为 `PushNotifications.Data`。
- ⚙️ **配置与目标格式**：初始化时按服务传入 `fcm`、`apn`、`web`、`wns`、`adm` 配置，设置与默认值仅一层合并，传入 `apn` 会替换整个默认对象；`isAlwaysUseFCM: true` 可让除 Web Push 订阅外的目标走 FCM；目标为带 `id` 和 `type` 的对象，Web Push 订阅对象可直接传入，FCM 的 `topic`/`condition` 也可作为目标；纯字符串 token 仍可用但不推荐，库按格式猜测服务。
- 💻 **发送 API 与错误处理**：`send(devices, data, callback)` 返回 Promise，即使传入回调也会返回，服务失败时 Promise 会 reject；只用回调时需加 `.catch(() => {})` 避免未处理拒绝；`data` 为所有服务共用的一个对象，各服务使用适用字段，如 `title`、`body`、`topic`、`custom`、`badge`、`sound`。
- 🔍 **结果结构与失效清理**：`send()` 解析为按服务分组的数组，每项含 `method`、`success`、`failure`、`message`；`success` 表示服务接受数量，不确认到达设备；单设备失败仍 resolve，条目中带 `error`，可据此清理失效 FCM token 或 Web Push 订阅；整个服务失败时 Promise reject，其他服务结果会丢失；无法路由返回 `method: 'unknown'`，无目标返回 `method: 'none'`。
- 📊 **支持的服务矩阵**：支持 FCM（Android、Firebase iOS，需 Firebase 服务账号）、APNs（iOS、iPadOS、macOS、watchOS、tvOS，需 APNs 密钥或证书）、Web Push（浏览器，需 VAPID 密钥对）、WNS（Windows，需包 SID 和客户端密钥）、ADM（Fire TV、Fire 平板、Vega OS，需 ADM 客户端 ID 和密钥）。
- 🔄 **版本 7 升级要点**：要求 Node.js 24 或更高；FCM topics 和 conditions 改为目标 `{ type: 'fcm', topic }` 或 `{ type: 'fcm', condition }`；`data.recipients` 在近期版本无效且现在会让 `send()` reject；使用 `firebase-admin` 14，若传入非服务账号 credential（如 `applicationDefault()`）需同时设置 `settings.fcm.projectId`；包内容从 Babel 输出的 `lib/` 改为 `src/`，深导入路径从 `node-pushnotifications/lib/...` 变为 `node-pushnotifications/src/...`，使用 `import` 时需带 `.js` 扩展名并使用默认导入。
- 🗓️ **旧版本迁移**：版本 6 要求 Node.js 20 或更高；版本 5 移除 GCM，Android 通知改走 FCM，需将 `settings.gcm` 替换为 `settings.fcm`。

### [GitHub - moscajs/aedes：能以任意流服务器方式运行的极简 MQTT broker，Node 风格 · GitHub](https://github.com/moscajs/aedes)

Aedes 是 moscajs 组织下的一款轻量级 MQTT broker，用 Node.js 编写，可运行在任何 stream server 上，定位为 Mosca 的后续替代方案。它完全兼容 MQTT 3.1/3.1.1，并以分阶段方式部分支持 MQTT 5.0；同时通过磁盘持久化与消息发射器实现集群部署，提供桥接协议、可插拔中间件和丰富的扩展生态，基准测试中吞吐明显高于 Mosca。

- 🎯 **项目定位**：Aedes 是采用 MIT 协议的"barebone" MQTT broker，用 `npm install aedes` 安装，另提供 Docker 镜像和 aedes-cli；仓库目前约 2k stars、241 forks、871 commits，提供 Aedes 与 Client 两套公开 API。
- ⚡ **核心特性**：支持标准 TCP、SSL/TLS、WebSocket 传输，具备消息持久化、自动重连、离线缓冲、支持背压的 API、高可用与可集群、认证授权、`$SYS` 主题、可插拔中间件和动态主题。
- 🧩 **MQTT 5.0 已实现**：已支持确认报文中的 reason codes 和 reason strings、服务端发起的 DISCONNECT，以及 session expiry、will delay、message expiry 间隔；转发 payload format、content type、response topic、correlation data 和 user properties；实现订阅选项（No Local、Retain As Published、Retain Handling）、订阅标识符、入站 topic alias、maximum packet size、receive maximum、server keep alive、assigned client identifier 等。
- ⚠️ **MQTT 5.0 限制**：MQTT 5.0 仍为部分支持且随 minor 版本演进，MQTT 3.1/3.1.1 客户端不受影响。共享订阅 `$share/...` 被以 `0x9E` 拒绝；增强认证 AUTH 交换、出站流控（未按客户端 receive maximum 投递）、broker 分配的出站 topic alias、单消息匹配多订阅时的多订阅标识符尚未支持；session expiry 与 will delay 计时器仅存于内存，不跨 broker 重启、也不在集群内协调。
- 🏢 **集群部署**：集群需 MongoDB、Redis 等磁盘数据库支撑；按官方测试与用户反馈，`aedes-persistence-mongodb` 搭配 `mqemitter-redis` 性能与稳定性最佳；`aedes-tests` 仓库提供集群测试及不同持久化/发射器组合的参考实现。
- 🔗 **桥接行为**：支持 Bridge Protocol 的 broker 可入站连接 Aedes，订阅照常工作，但包内 retain 标志会原样传播；普通发布场景下 Aedes 会消费 retain 并置为 false，原因是 MQTT-3.3.1-9 要求按已建立订阅下发时 RETAIN 必须为 0，且集群中只允许一个节点存储该包。
- 🔧 **扩展生态**：官方扩展包括 `aedes-logging`（基于 Pino）、`aedes-stats`、`aedes-cli`、`aedes-protocol-decoder`、`aedes-server-factory`；持久化可选内存、MongoDB、Redis、`node:sqlite`、LevelDB、NeDB；MQEmitter 提供内存、Redis、MongoDB、子进程、CS、P2P、Aerospike 等实现，也可自写中间件插件。
- 📊 **性能基准**：在 1000 客户端各发 5000 条 QoS 1 消息、使用 i7-6700HQ 的测试中，Aedes 内存无集群模式约 28,114 msg/s；Redis 持久化加 Redis 发射器集群约 45,896 msg/s；Mongo 持久化加 Redis 发射器约 47,464 msg/s；Mosca 约 18,926 msg/s。
- 🛡️ **安全边界**：消息只要通过 `authorizePublish` 回调即被视为有效，之后即使撤销该客户端权限，已通过的消息仍会继续投递；时效性强的消息建议使用 QoS 0 或 clean session 连接。

### [发布 2.0.0 版本 · moscajs/aedes · GitHub](https://github.com/moscajs/aedes/releases/tag/v2.0.0)

aedes 发布 v2.0.0，重点修复一个无需认证即可触发的高危事件循环阻塞漏洞，并合入 1.3.0 的多项安全修复；该版本将 mqtt-packet 升级到 10，要求 Node.js 22.19+ 且移除默认导出，属于包含破坏性变更的安全版本。

- 🛡️ **高危漏洞修复**：GHSA-pxv9-wgpm-p888（high）允许客户端把单个 MQTT 包拆成大量小 TCP 块，解析耗时随块数二次增长，阻塞 broker 事件循环，无认证即可每个包消耗数秒 CPU；通过 mqtt-packet 10 用 @platformatic/dynamic-buffer 替换 bl 修复。所有 1.x 版本和 2.0.0 beta 均受影响，且没有 1.x 补丁。
- 🚀 **版本发布**：v2.0.0 于 09 Dec 发布，包含 1.3.0 中对 GHSA-7rcr-g932-x8pv、GHSA-mc7q-4fqm-xcc7 和 GHSA-c2x5-2w4r-hm72 的修复，这些修复在此前的 2.0.0 beta 中尚未包含。
- ⚙️ **配置项**：针对 GHSA-7rcr-g932-x8pv，需要设置 maxSubscriptions；该配置默认值为 0，表示不限制。
- 🧩 **破坏性变更**：aedes 2.0 准备工作包括升级到 mqtt-packet 10、要求 Node.js 22.19+，并移除默认导出（#1170）。

### [GitHub - sindresorhus/globby：用户友好的 glob 匹配 · GitHub](https://github.com/sindresorhus/globby)

globby 是基于 fast-glob 的用户友好 glob 匹配库，提供 Promise、同步和流式 API，并扩展多模式与否定、目录自动展开、.gitignore/自定义 ignore 文件支持、URL cwd 和路径转 pattern 等能力；其重点在于把 Git 风格忽略规则、结果去重和 Windows/特殊路径处理封装进统一接口，同时明确若干 fast-glob 与 Git 语义限制。

- 🚀 **核心 API**：`globby()` 返回 `Promise<string[]>`，`globbySync()` 返回 `string[]`，`globbyStream()` 返回 `stream.Readable`；设置 `objectMode: true` 或 `stats: true` 时返回 entry objects 而非字符串，`cwd` 支持 `URL | string`。
- 🧩 **模式与否定**：支持多模式和否定模式，如 `['foo*', '!foobar']`；仅否定模式默认前置 `**/*` 后再应用排除，并受 `dot` 影响，可通过 `expandNegationOnlyPatterns: false` 改为返回空数组。
- 🧩 **目录展开**：`expandDirectories` 默认 `true`，会把 `foo` 展开为 `foo/**/*`；可传入数组限定匹配模式，或传入含 `files`/`extensions` 的对象；设为 `false` 可关闭正反模式的自动目录展开，`onlyFiles: false` 可包含目录。
- ⚠️ **路径限制**：glob 模式只能使用正斜杠；Windows 反斜杠模式会静默失败，需用 `path.posix.join()` 或 `convertPathToPattern()`；`constructor`、`toString`、`__proto__` 等无前缀 base 可能抛错，需加 `./` 或设置 `cwd` 后使用 `*.js`。
- ✅ **结果语义**：结果始终唯一且为规范化路径；globby 会把多次搜索合并为一个列表，因此 `unique: false` 无效，`b/` 与 `b` 视为同一结果。
- 🛡️ **Git 忽略**：`gitignore: true` 会从 cwd 向下搜索 `.gitignore`，检测到 Git 仓库时还读取父目录直到仓库根的规则；Gitignore 规则优先于用户模式，匹配遵循 `core.ignoreCase`，`?` 和括号表达式按 UTF-8 字节匹配，并支持 Git 的括号表达式语义。
- ⚡ **忽略性能**：读取 `.gitignore` 后可向 fast-glob 提供可证明被忽略目录的跳过模式，如大型 `node_modules` 或构建输出；存在 `!important.log` 等否定和父级 `.gitignore` 时仍做最终完整过滤，`ignoreFiles: '.gitignore'` 可只读根忽略文件。
- 🌐 **全局忽略**：`globalGitignore: true` 读取 `git config core.excludesfile` 指定的全局忽略文件，并尊重用户级配置中的 `[include]` 与 `gitdir`/`gitdir/i` `[includeIf]`；全局规则视为根级模式，优先级低于仓库忽略文件，不支持 `onbranch:` 和 `~user/` 路径。
- 🧩 **忽略文件**：`ignoreFiles` 可指定兼容语法的忽略文件，如 `.babelignore`、`.prettierignore`、`.eslintignore`；`ignore` 在 glob 函数中只过滤结果，在谓词函数中会排除忽略文件搜索本身，`.git` 与 `node_modules` 下的忽略文件不读取。
- 🛠️ **路径工具**：`convertPathToPattern()` 转义 `()`、`[]`、`{}` 等 glob 特殊字符并在 Windows 转换反斜杠；`generateGlobTasks()`/`generateGlobTasksSync()` 返回可传给 fast-glob 的 `{patterns, options}` 任务，但不包含 `gitignore`、`globalGitignore`、`ignoreFiles` 过滤，且任务是文件系统快照。
- 🔍 **忽略谓词**：`isGitIgnored()`/`isGitIgnoredSync()` 返回判断路径是否被 `.gitignore` 忽略的谓词，也会读取 cwd 以上直到仓库根的规则；以分隔符结尾的规则表示目录，例如 `isIgnored('build')` 为 `false` 而 `isIgnored('build/')` 为 `true`；`isIgnoredByIgnoreFiles()` 支持 `.eslintignore` 等通用忽略文件，`deep` 默认 `Infinity` 控制忽略文件搜索深度。
- 📦 **文件系统适配**：`fs` 选项支持自定义 `FileSystemAdapter` 以用于测试或虚拟文件系统；异步搜索可使用 promise、callback 或同步的 `stat`、`lstat`、`readFile`，目录迭代异步用 callback `readdir`、同步用 `readdirSync`，虚拟树需提供对应 `readFile`/`readFileSync`。

### [globby 发布 v17.0.0 · sindresorhus/globby · GitHub](https://github.com/sindresorhus/globby/releases/tag/v17.0.0)

globby 发布 v17.0.0，这是一次包含破坏性变更的大版本更新：最低要求 Node.js 22，统一返回规范化路径并跨相对/绝对模式去重，同时大幅改进 Git ignore 语义、忽略文件发现、自定义文件系统适配和 TypeScript 类型；官方基准显示 Git-aware 搜索性能显著提升，并修复了多项 Git ignore 与路径展开相关的问题。

- 🚀 **版本与运行时**：发布 v17.0.0，破坏性变更之一是要求 Node.js 22。
- 🔄 **路径规范化**：返回规范化路径，并在相对模式和绝对模式的匹配结果之间去重；目录结果需使用 `markDirectories: true` 才带尾部斜杠。
- 🧩 **Git 忽略语义**：`.gitignore` 和全局忽略规则遵循仓库的 `core.ignoreCase` 设置；在大小写不敏感文件系统且 `core.ignoreCase=false` 时，字面路径使用磁盘上的大小写。
- 📚 **父级忽略文件**：`isGitIgnored()` 和 `isGitIgnoredSync()` 会读取直到仓库根目录的父级 `.gitignore` 文件。
- 🔗 **符号链接处理**：`.gitignore` 发现过程中按 Git 行为跳过符号链接；自定义忽略文件仍遵循 `followSymbolicLinks`。
- ⚙️ **配置路径解析**：相对 `core.excludesFile` 和 `GIT_CONFIG_GLOBAL` 路径从工作树根目录解析；在仓库外则从 `cwd` 解析。
- ⚠️ **ignore 选项变更**：`ignore` 选项跳过否定模式，按顺序的包含/排除应改用 `patterns` 参数；忽略谓词函数拒绝 `globalGitignore`，应将其传给 glob 搜索。
- ⚡ **性能提升**：通过限制定向模式的忽略文件发现、在绝对和大小写不敏感搜索中跳过被忽略子树、避免不必要元数据读取来加速 Git-aware 搜索；macOS + Node.js 26 下异步搜索 30,680 个文件从 v16.2.4 的 481 ms 降至 142 ms，流式 32,679 个文件/目录从 2.26 s 降至 307 ms，均使用 `gitignore: true` 且返回路径一致。
- 🛠️ **文件系统适配**：改进自定义文件系统在目录展开、路径解析和忽略文件发现上的支持，并导出 `FileSystemAdapter` 类型。
- 💻 **TypeScript 类型**：改进 `ignore` 字符串和只读数组、生成的 glob 任务，以及 `objectMode` 或 `stats` 为布尔变量时的结果类型。
- 🐛 **Git ignore 修复**：更正确处理括号表达式、POSIX 字符类、转义空白和仅目录规则；允许仓库规则重新包含全局忽略的目录，同时保留其内容的全局规则。
- 🔍 **忽略文件发现修复**：修复有限 `deep` 值、符号链接工作目录和 `cwd` 外自定义忽略文件的发现问题，并读取 `coverage` 与 `flow-typed` 中的忽略文件。
- ✅ **组合忽略规则**：在 `isIgnoredByIgnoreFiles()` 或 `isIgnoredByIgnoreFilesSync()` 传入 `gitignore: true` 时，将 `.gitignore` 规则与自定义忽略文件一并应用。
- 🎯 **模式与展开修复**：保留重复模式以支持有序重新包含，修复绝对和父级相对排除，识别 `!(*.test.js)` 等前导 extglob；修复转义路径和带点隐藏目录名展开，并在目录结果启用且展开不受限时包含展开目录本身。

### [GitHub - porsager/postgres: Postgres.js - 最快的全功能 PostgreSQL 客户端 · GitHub](https://github.com/porsager/postgres)

Postgres.js README 介绍这款无依赖 ES module PostgreSQL 客户端，面向 Node.js 18+、Bun 与 Cloudflare Workers，并给出 v4 升级要点：默认由服务端决定参数类型，保留 tagged template 防注入查询方式，同时覆盖事务、批处理、流式 COPY、逻辑复制订阅、连接池、TLS/认证与可观测性等完整能力。

- 🚀 **v4 运行时定位**：Postgres.js 以 ES module 发布且无依赖，要求 Node.js 18+、Bun 或 Cloudflare Workers，Deno 通过 Node.js 兼容层运行；CommonJS 在 Node.js 20.19 和 22.12 起可用 `require('postgres').default`。
- 🧩 **服务端决定参数类型**：`sql` 标签模板先处理插值再发送，值序列化为 `$1`、`$2` 等占位符，由服务端按查询推断类型；v4 默认不再用 JS 值推断，`infer: true` 恢复 v3 行为。非 UTC 场景下 `Date` 写入 `timestamp`/`date` 的语义变化，类型不明确处需显式 cast。
- 🛠️ **动态查询构建**：动态列/表名用 `sql('name')` 或 `sql.identifier` 引用，点号默认作分隔符；对象/数组传给 `sql()` 生成 insert/update，多行 insert 合并为单条；`sql([...])` 用于 `where in`，`sql({ days: 1 })` 生成函数命名参数。
- ⚡ **高级查询方法**：支持 `.cursor([rows], fn)` 以回调或 `for await...of` 分批读取，`.forEach` 逐行处理，`.describe()` 不执行查询而返回描述与最终 SQL，`.values()`/`.raw()` 改变结果形态，`.parsers()` 为单条查询覆盖解析器，`.transform(false)` 禁用实例转换，`sql.file()` 执行 SQL 文件，`.simple()` 发送多语句无参数查询，`.execute()` 同 tick 执行。
- 📦 **COPY 流式接口**：`COPY ... FROM STDIN` 通过 `.writable()` 暴露 Node.js Writable，`COPY ... TO STDOUT` 通过 `.readable()` 暴露 Readable，可与 `pipeline` 或 `for await...of` 配合；这是低层 API，无类型安全，需自行匹配格式并处理背压。
- 🗓️ **超时与取消**：查询支持 `.cancel()` 与 `.signal(AbortSignal)`；`queue_timeout` 在排队超时后以 `QUEUE_TIMEOUT` 拒绝且不发送，`query_timeout` 同时限制等待与运行并以 `QUERY_TIMEOUT` 取消，`cancel_timeout` 默认 5 秒；取消无响应会关闭连接，相关查询以 `CONNECTION_DESTROYED` 或带 `CANCEL_UNANSWERED` cause 的 `QUERY_TIMEOUT` 拒绝。
- 🔄 **事务与批处理**：`sql.begin` 自动 BEGIN/ROLLBACK，回调内可用 scoped `sql`；未 await 的查询会流水线执行；`sql.savepoint`、`sql.rollback`、`sql.prepare` 支持保存点、非抛错回滚与 PREPARE TRANSACTION；嵌套 `sql.begin` 在 savepoint 中运行，模式冲突抛 `NESTED_TRANSACTION_MODE`；`sql.batch` 单 Sync 批量发送，失败时其余查询标记 skipped 并通过 `error.index` 定位。
- 🔗 **实时订阅**：`sql.listen`/`sql.notify` 使用专用连接并自动重连；`sql.subscribe` 基于逻辑复制，需 `wal_level=logical` 和 publication，可订阅 `insert/update/delete/truncate` 及指定主键行；持久 slot 保证至少一次投递，处理器需按 `lsn` 去重并手动 drop slot。
- 🏢 **连接池与高可用**：连接按查询懒创建，默认 `max: 10`、`max_pipeline: 100`；`max_lifetime` 默认 30 到 60 分钟随机，`idle_timeout`/`min` 控制回收；`sql.stats` 查看池状态；多主机按顺序重试，`target_session_attrs='primary'` 支持只连主库和零停机故障转移。
- 🔑 **连接安全**：`ssl` 支持 require/prefer/allow/verify-full 等 libpq 风格模式，PostgreSQL 17+ 可用 `sslnegotiation: 'direct'` 省一次往返；`channel_binding` 支持 prefer/require/disable，`require_auth` 可限制 password/md5/scram-sha-256/none；无密码时读取 `PGPASSFILE` 或 `~/.pgpass`。Workers 总是校验证书，不支持 direct TLS 和 channel binding。
- 🧪 **连接池器兼容性**：PgBouncer session 模式可用；transaction 模式需 `prepare: false`，且 `LISTEN`/命名 prepared statements 不可用；PgBouncer 1.21+ 的 `max_prepared_statements` 仍不支持 LISTEN；Supavisor 2.10 之前 transaction 模式需 `max_pipeline: 1`。`SET`、临时表等跨事务状态只能放在 `sql.begin` 内或改用直连。
- 🎨 **类型系统**：Temporal 的 `Instant`/`ZonedDateTime` 写 `timestamptz`，`PlainDateTime`/`PlainDate`/`PlainTime`/`Duration` 分别写 `timestamp`/`date`/`time`/`interval`，结果默认仍是 `Date`，需自定义 parser 读成 Temporal；自定义类型支持 oid 或 `schema.name`、`serialize`/`parse`/`decode`；`bigint` 可用 `postgres.BigInt`，`numeric`/`decimal` 默认返回字符串。
- 📊 **可观测性**：通过 Node.js diagnostics_channel 发布 `postgres:query`、`postgres:connect`、`postgres:transaction`、`postgres:pool`、`postgres:notice`；无订阅时无额外开销；可按 OpenTelemetry PostgreSQL 语义约定创建 span，并订阅 `tracing:postgres:query:asyncEnd` 记录指标。
- 🐛 **错误处理**：查询错误只抛给对应查询；服务端错误为 `PostgresError`，带 SQLSTATE `code`、`constraint_name` 等字段；`query`/`parameters` 非枚举，需显式访问或 `debug: true`；库定义 `UNSAFE_TRANSACTION`、`UNDEFINED_VALUE`、`QUEUE_TIMEOUT`、`QUERY_TIMEOUT`、`CONNECTION_DESTROYED`、`BATCH_UNSUPPORTED` 等错误码。
- 💻 **TypeScript**：支持 `sql<User[]>` 泛型指定行类型，并导出 `Sql`、`TransactionSql`、`Row`、`ISql` 与 `PostgresError`；`ISql` 可同时接收池、事务和保留连接；类型在 TypeScript 4.9+ 下测试，建议用元组处理解构后可能 `undefined` 的行。

### [发布 v4.3.0 · porsager/postgres · GitHub](https://github.com/porsager/postgres/releases/tag/v4.3.0)

postgres.js 发布 v4.3.0，新增 `sql.listen` 的 `onerror` 回调，让应用能感知监听连接断开及重连失败期间可能漏收的通知，并集中修复 URL 凭据解析、Cloudflare Workers/Hyperdrive 管线化、SQL 模板构建器解析、取消请求连接复用、`query_timeout`、批处理校验、`bytea`/`Temporal` 读取以及复制和大对象错误处理等问题。

- 🚀 **新增监听错误回调**：`sql.listen` 新增 `onerror`，在监听连接丢失及每次重连失败时触发，应用可判断通知可能被漏收，直到 `onlisten` 再次运行；`onclose` 的第二个参数也会收到该错误。
- 🔑 **URL 凭据按 libpq 解析**：URL 查询中的 `user`、`password`、`dbname` 现在按 libpq 方式读取；查询参数覆盖 URL 其余部分，options 覆盖两者。此前它们被当作 settings 发给服务器，导致 `?password=` 不参与认证、`?dbname=` 不选库、`?user=` 只到服务器而客户端默认到 OS 用户名。
- 🌐 **Cloudflare Hyperdrive 管线化修复**：当 Worker 加载 Node 入口时，排在已 describe 查询之后的查询在 Cloudflare Hyperdrive 上也能正确等待；4.1.1 只让 `workerd` 入口的 socket 等待，Node 入口在 `nodejs_compat` 下仍会管线化并可能挂起。现在所有 Cloudflare Workers socket 都等待。
- 🧩 **SQL 构建器解析修复**：helper 现在能在转义字符串或美元引用字符串之后被识别，也能处理 `is distinct from`、`similar to`、`within group`、`with time zone` 之后的场景；`merge` 中的 insert helper、`insert` 与 `into` 之间有注释、非 ASCII 表名后的 insert helper，以及 `case`、`and`、`is`、`in`、`left()` 等之后的 helper 均可正确构建，但直接位于操作符后或未闭合 `case` 中的 helper 仍不被视为列表项。
- 🐛 **helper 属性名冲突修复**：列名如 `constructor` 不再因普通对象属性查找而破坏其后的 helper；`select a as constructor, ${ sql({ b: 1 }) }` 可正常构建。
- 🗓️ **Temporal 偏移保留秒**：`Temporal.ZonedDateTime` 的偏移不再四舍五入到整分钟，而是保留秒级偏移；修复 1911 年前 `Europe/Paris` 等历史时区最多 30 秒的偏移误差。
- 📦 **bytea 支持 escape 格式**：`bytea` 值在 `bytea_output = 'escape'` 时也能正确读取；此前只解析 hex 格式，escape 格式会返回错误值。
- 📊 **稀疏数组按 undefined 序列化**：稀疏数组中的缺失元素现在按 `undefined` 处理：使用 `undefined` transform，或抛出 `UNDEFINED_VALUE`，不再发送空元素。
- 🛠️ **sql.batch 拒绝无效组合**：`sql.batch` 拒绝同一查询重复列出、`sql.file` 查询和嵌套 batch；重复查询此前会让 batch 永不 settle，另两种会被发送成文本 `undefined`。现在由 `sql.batch` 自身抛出 `BATCH_EXECUTED` 和 `BATCH_UNSUPPORTED`。
- ⚡ **query_timeout 覆盖 describe 卡死**：带字符串或数字参数的查询首次在连接上执行时会被 describe；取消该查询时未启动 `cancel_timeout` 计时，服务器静默会导致 Promise 永不 settle。现在会以 `QUERY_TIMEOUT` 拒绝，cause 为 `CANCEL_UNANSWERED`。
- 🔄 **取消请求连接等待关闭**：连接在发送下一条查询前会等待取消请求的连接关闭；此前被取消查询在取消请求仍在途时完成，postgres.js 会继续下一条，迟到的取消可能用 `57014` 中止无关查询。期间其他工作可路由到其他池化连接，若已发送的取消在 `cancel_timeout` 内未关闭则关闭该连接。
- 🐛 **copy 错误处理修复**：无法序列化的 copy chunk 现在会让流报错，而不是残留在连接缓冲区随后续数据发送；仅单个 2 GB 或更大的 chunk 可能触发。copy 读取在首批行即失败时改为稍后 reject pipeline，避免进程崩溃。
- 📦 **大对象错误处理修复**：大对象关闭失败会回滚并释放连接，不再让事务保持打开并永久占用连接；`readable()` 读取失败现在会销毁流并携带错误，而不是产生未处理的 rejection。
- 🧪 **监听重连不重复 onlisten**：在通道再次被监听期间加入的 listener，现在只从自己的 `sql.listen` 获得一次 `onlisten`；重连后重新监听不再给所有 listener 重复触发。
- 🧩 **sql.listen 忽略自定义类型**：监听连接不获取类型，因此按名称传入 `vector`、`citext` 等自定义类型时，每次 `sql.listen` 都会抛 `TYPE_NOT_FOUND`。现在会忽略自定义类型，因为监听既不发送参数也不读取行。
- 🔍 **prepared query 26000 仅绑定前重试**：执行期间抛出的 `26000` 不再被误判为 prepared statement 缺失并重新 prepare/execute；只有查询绑定前的 `26000` 会重试，避免重复 `nextval` 等副作用，行为与 3.x 一致。
- ⚙️ **配置与输入校验**：`max_pipeline` 小于 1 现在按 1 处理，避免为 0 时等待连接的查询永不执行；`sql()` 只把真正的 template strings array 当作 tagged template，其他值不再被误判，建议升级。

### [GitHub - cmake-js/cmake-js: CMake.js - 一个 Node.js 原生插件构建工具 · GitHub](https://github.com/cmake-js/cmake-js)

cmake-js 是 MIT 许可的 Node.js 原生插件构建工具，工作方式几乎与 node-gyp 相同但底层使用 CMake；它支持 Node.js 14.15+（自 v7.0.0 起）、NW.js 和 Electron，并通过 Node-API 获得 ABI 稳定性。README 说明了安装与命令、CMakeLists.txt 模板、npm 配置、下载缓存、运行时配置，以及 Electron、NW.js、Heroku 和外部 C/C++ 库等使用细节。

- 🚀 **项目定位**：cmake-js 是 MIT 许可的 Node.js 原生插件构建工具，几乎完全像 node-gyp 一样工作，但使用 CMake 而非 gyp。
- 🌐 **运行时兼容**：兼容 Node.js 14.15+（自 v7.0.0 起，旧运行时需用旧版 CMake.js），新版可为更旧运行时产出构建；NW.js 基于 CMake.js 的原生模块开箱即用，Electron 开箱即用且无需构建后步骤；使用 Node-API 而非 NAN 时同一模块可在上述运行时运行而无需分别构建。
- 📦 **安装与命令**：通过 `npm install cmake-js` 安装；默认命令为 build，另有 install、configure、print-configure、print-cmakejs-src/include/lib、build、clean、reconfigure、rebuild、compile 等；支持 --runtime、--runtime-version、--arch、--parallel、--CD、--out、--cache-dir 等选项。
- 🛠️ **环境要求**：需要 CMake 和对应平台 C/C++ 工具链；Windows 需 Visual C++ Build Tools，可经安装器提示或 Chocolatey 安装，多个版本可用 `npm config set msvs_version 2017` 选择；Unix/Posix 需 Clang 或 GCC，以及 Ninja 或 Make，两者都有时优先 Ninja。
- ⚙️ **CMake 模板**：模块根目录的 CMakeLists.txt 最小内容包含 `cmake_minimum_required(VERSION 3.15...3.31)`、`add_compile_definitions(NAPI_VERSION=4)`、以 `${CMAKE_JS_SRC}` 加入共享库、设置后缀 `.node`、包含 `${CMAKE_JS_INC}`、链接 `${CMAKE_JS_LIB}`、启用 `cxx_std_20`，并在 MSVC 下用 `${CMAKE_AR}` 生成 node.lib；另有 `CMAKE_JS_VERSION` 变量反映实际 CMake.js 版本。
- 📝 **package.json 配置**：建议在 scripts 中加入 `install`: `cmake-js compile`；使用 Node-API 时在 package.json 的 binary 中设置 `napi_versions`（示例为 `[7]`），需与 CMake 中的 NAPI_VERSION 一致，以便 cmake-js 跳过下载 Node.js 头文件。
- 🔗 **NPM 配置**：可通过 `npm config set cmake_<key> <value>` 设置 CMake.js 选项，全局与用户配置均支持且用户配置覆盖全局；CMake.js 会以 `-D<key>=<value>` 传入。还可用 `cmake_js_G` 等模式设置命令行参数，例如设置 `cmake_js_G` 为 `Visual Studio 56 Win128` 即可指定生成器；自定义 CMake 选项可用 `--CDFOO=bar` 传入。
- 📦 **缓存机制**：非 Node-API 构建运行时时会下载头文件和库并缓存：Linux 为 `$XDG_CACHE_HOME/cmake-js` 或未设置时 `~/.cache/cmake-js`，macOS 为 `~/Library/Caches/cmake-js`，Windows 为 `%LOCALAPPDATA%` 下的 `cmake-js/Cache`；可用 `--cache-dir`、`CMAKE_JS_CACHE_DIR` 或 `npm config set cmake_js_cache_dir` 修改，v9 前使用 `~/.cmake-js`。
- 🔄 **运行时配置**：runtime、runtimeVersion、arch 未显式配置时会按运行 CMake.js 的 JavaScript 环境自动检测；应在应用根 package.json 的 cmake-js 键中配置，而不是模块 package.json。可用 runtime 为 node、nw、electron，arch 如 x64、ia32、arm64、arm；非 Windows 仍使用 C++ 工具链架构，Windows 未指定时使用主 node 运行时架构；CMakeLists.txt 中可检测 NODE_RUNTIME、NODE_RUNTIMEVERSION、NODE_ARCH。
- 🧠 **Node-API 支持**：Node-API（原 N-API）提供 ABI 稳定的 C API，可在支持它的不同 Node.js 版本间编译和加载原生模块，覆盖 Node.js v10.x 及以后；纯 C Node-API 模块按普通 node 原生模块说明构建，并需在 Windows 的 CMakeLists.txt 中加入生成 node.lib 的 MSVC 片段；使用 node-addon-api 需 `npm install --save node-addon-api`，cmake-js 会自动加入包含路径。
- 💻 **Electron 细节**：Windows 上模块必须嵌入 win_delay_load_hook，否则在渲染进程加载失败；若 CMakeLists.txt 包含库 `${CMAKE_JS_SRC}`，cmake-js 会添加该钩子。没有钩子时模块只能通过 Electron remote 模块从渲染进程调用。
- 🌐 **NW.js 配置**：NW.js 应用若使用基于 NAN 的 CMake.js 模块，需在应用 package.json 的 cmake-js 键中设置 runtime 为 nw、runtimeVersion 和适配 Windows 构建的 arch；node-api 模块不需要此配置，CMake.js 模块对 NW.js 开箱即用。
- 🏢 **Heroku 部署**：Heroku 的 heroku/nodejs buildpack 提供 node-gyp 但不提供 CMake；可用 multipack：将 buildpack 设为 heroku-buildpack-multi，在应用根目录创建 .buildpacks 按顺序写入 brave/heroku-cmake-buildpack 和 heroku/heroku-buildpack-nodejs，然后部署。
- 🧩 **外部库与示例**：因使用 CMake，可按 CMake 方式引入外部 C/C++ 库，常见方案有 conan、vcpkg、hunter、CMake ExternalProject、Linux 系统包管理器库和 git submodule；README 注明 conan 与 vcpkg 当前可能无法正常工作，希望未来版本改进。真实用例包括 @julusian/jpeg-turbo、node-datachannel、aws-iot-device-sdk-v2。

### [发布 v9.0.0 · cmake-js/cmake-js · GitHub](https://github.com/cmake-js/cmake-js/releases/tag/v9.0.0)

cmake-js 发布 v9.0.0，这是一次包含破坏性变更的大版本更新，最低 Node.js 要求提升到 ^22.22.2 || ^24.15.0 || >=26，并升级到 tar 8；同时迁移下载缓存、强化命令行与配置校验、完善下载校验和跨平台构建修复，还新增缓存目录选择和 Electron 下载校验等能力。

- 🚀 **正式发布**：cmake-js 发布 v9.0.0，包含破坏性变更、功能新增和多项修复。
- ⚠️ **运行环境要求**：要求 Node.js ^22.22.2 || ^24.15.0 || >=26，并升级到 tar 8。
- 📦 **缓存目录迁移**：下载缓存从 ~/.cmake-js 移到平台缓存目录，Linux 为 $XDG_CACHE_HOME/cmake-js 或 ~/.cache/cmake-js，macOS 为 ~/Library/Caches/cmake-js，Windows 为 %LOCALAPPDATA%\cmake-js\Cache；设置 CMAKE_JS_CACHE_DIR=~/.cmake-js 可继续使用旧位置，否则旧目录可删除。
- ✅ **命令行校验**：命令行参数现在会被校验，未知选项或命令、缺失值以及无效的 --parallel 或 --log-level 会报错，而不再被静默忽略。
- ⚙️ **npm 配置优先级**：cmake_js_* npm 配置项现在由命令行覆盖，而不是与命令行合并，并且不再同时作为 CMake 变量传入。
- 🛡️ **配置文件隔离**：.npmrc 只从正在构建的项目或工作区以及用户和全局 npm 配置读取，不再读取 cwd 的任意父目录；此前共享目录如 /tmp 中的 .npmrc 可向构建注入 CMake 变量或 cmake-js 参数。
- 🧩 **缓存目录选项**：新增 --cache-dir、JavaScript API 中的 cacheDir、环境变量 CMAKE_JS_CACHE_DIR 或 npm 配置 cmake_js_cache_dir 来选择下载缓存位置。
- 🔧 **--CD 语法兼容**：除 --CD<name>=<value> 外，也接受 --CD <name>=<value>。
- 🛡️ **下载校验**：Electron 下载会使用 SHASUMS256.txt 校验；此前下载校验和从未验证，现在归档在解压或缓存前会先验证。
- 🔄 **运行时支持**：支持 NW.js 0.111.3 及更高版本。
- 🐛 **Electron V8 崩溃修复**：使用 V8 API 的 addon 在 Electron 及其他使用非默认 V8 选项构建的运行时中可能崩溃，原因是编译定义不匹配；现在像 node-gyp 一样从运行时头文件读取相关定义。
- 🛠️ **下载与缓存健壮性**：中断的下载可能留下损坏缓存，并发构建也可能相互干扰；现在会放弃停滞的下载而不是永久挂起，并加强对下载缓存防篡改的保护。
- 💻 **Windows 构建修复**：修复使用 MSVC 针对 Node.js 24 及更高版本头文件构建失败的问题，修复路径含单引号时的 Visual Studio 检测，以及 -GNinja 与 cmake_js_debug=true 同时使用失败的问题。
- 💡 **其他修复**：日志改为输出到 stderr，使 stdout 只包含 print-* 命令输出（#360）；JavaScript API 配置时不再改变进程工作目录；进程被杀死时会报告信号且错误不再重复打印；通过使用 Node.js 内置功能减少依赖。

### [GitHub - SBoudrias/Inquirer.js：一组常见的交互式命令行用户界面 · GitHub](https://github.com/SBoudrias/Inquirer.js)

Inquirer.js 是一套用于构建交互式命令行界面的 JavaScript/TypeScript 库，项目在 GitHub 上约有 21.6k 星标、1.4k 个 fork，采用 MIT 许可。README 显示，该库已从零开始重写，以减小包体积并提升性能，新版通过 `@inquirer/prompts` 提供 input、select、checkbox、confirm、search、password、expand、editor、number、rawlist 等常用 prompt；旧版软件包仍在维护，但不再积极开发，并保留了数百个社区贡献的 prompt。文档还介绍了 `@inquirer/i18n` 本地化替代实现、prompt 的双参数 API 与上下文配置、取消与超时处理、在终端中处理 ctrl+c 的做法，以及脚本/hook 和 `npx` 场景下的使用方式。

- 🚀 **重写与安装**：新版从零重写以减小包体积并提升性能；旧版 `inquirer` 仍维护但不再积极开发，包含大量未迁移到新 API 的社区 prompt。可用 `npm install @inquirer/prompts`、`yarn add`、`pnpm add`、`bun add` 或 `deno add npm:@inquirer/prompts` 安装。
- 🧩 **内置 Prompt 类型**：提供 input、select、checkbox、confirm、search、password、expand、editor、number、rawlist 十类 prompt；其中 editor 在临时文件上启动用户首选编辑器，编辑器由 `$VISUAL` 或 `$EDITOR` 决定，都未设置时使用系统默认值（Windows 为 notepad，Mac/Linux 为 vim）。
- 🌐 **国际化支持**：`@inquirer/i18n` 是 `@inquirer/prompts` 的本地化替代实现，根导入会从 `LANGUAGE`、`LC_ALL`、`LC_MESSAGES`、`LANG` 自动检测语言，回退到 `Intl` API，仍无匹配则用英语。内置英语、法语、西班牙语、简体中文和葡萄牙语，支持 `@inquirer/i18n/fr` 等子路径固定语言，并提供 `createLocalizedPrompts` 与 `registerLocale` 扩展自定义语言。
- ⚙️ **双参数 API 与上下文**：所有 prompt 都是接收两个参数的函数：第一个是各 prompt 特有的配置对象，第二个是运行时上下文，可设置 `input`（默认 `process.stdin`）、`output`（默认 `process.stdout`）、`clearPromptOnDone`（作答后清屏）和 `signal`（用于异步取消的 `AbortSignal`）。
- ⚠️ **stdin 与 readline 注意事项**：自定义 input 流或管道传入 `process.stdin` 时，通常需先调用 `process.stdin.setRawMode(true)`，否则箭头键等交互可能失效；在已有 `node:readline` 接口中运行 Inquirer 时，应在 prompt 前 `rl.pause()`、结束后 `rl.resume()`，明确移交 `process.stdin` 控制权。
- 🔄 **取消与超时**：可通过 `AbortController` 或 `AbortSignal` 取消 prompt，例如用 `AbortSignal.timeout(5000)` 或手动调用 `controller.abort()`，取消会让 promise reject，可用 `AbortPromptError` 判断并回退到默认值。
- 🛡️ **优雅处理 ctrl+c**：用户按 ctrl+c 会以 `ExitPromptError` 拒绝 prompt promise，未捕获时会打印堆栈。建议用 try/catch 包裹、交由 CLI 框架的 catch 机制处理，或监听 `uncaughtException` 并仅屏蔽 `ExitPromptError`、重新抛出其他错误。
- 🛠️ **常用配方**：文档给出将多个答案收集进对象、根据前一题答案条件性提问、用 `await` 在配置中动态生成 message、以及超时后返回默认值的写法；超时示例同时清理 `keypress` 监听并记录定时器。
- 💻 **脚本与 hook 场景**：在 husky/lint-staged 等非交互 shell 中需显式接入 tty，例如 `my-script < /dev/tty` 或脚本中 `exec < /dev/tty`；与 nodemon 配合需加 `--no-stdin`，也可改用 Node 内置的 `node --watch` 或 `node --watch-path=`。此外可用社区库 `@inquirer-cli` 通过 `npx` 在 bash 脚本中直接调用各 prompt。
- 📦 **社区 Prompt 生态**：README 列出多款社区 prompt，包括 Interactive List、Action Select、Table Multiple、Toggle、Sortable Checkbox（ctrl+up/down 排序）、Multi Select（支持过滤搜索）、File Selector、带 `setState` 状态横幅的 select、支持 ESM/CJS 且兼容 `@inquirer/core` v10+ 的 Checkbox Plus Plus、Tree 和 Grouped Checkbox。
- 📈 **项目概况**：仓库约 21.6k stars、145 watchers、1.4k forks、2491 次提交，采用 MIT 许可，Copyright (c) 2023 Simon Boudrias；可使用 `npx @inquirer/demo@latest` 在本地终端体验。

### [发布 inquirer@15.0.0 · SBoudrias/Inquirer.js · GitHub](https://github.com/SBoudrias/Inquirer.js/releases/tag/inquirer%4015.0.0)

Inquirer.js 发布 inquirer@15.0.0，这一大版本停止支持 Node.js 20，要求 engines 为 `^22.22.2 || ^24.15.0 || >=26.0.0`，并带来 `usePagination` 迁移等破坏性变更；同时修复 Select、Checkbox、Rawlist、Input、Search 等提示的导航、禁用项、校验和性能问题，并更新相关 @inquirer 包。对使用 Node.js 20 或自定义分页提示的用户，需要先完成运行时或 API 迁移。

- 🚀 **正式发布**：发布 `inquirer@15.0.0`，包含破坏性变更和多项提示交互修复，升级会影响 CLI 和 Node.js 用户。
- ⚠️ **Node.js 基线**：不再支持 Node.js 20，`engines` 改为 `^22.22.2 || ^24.15.0 || >=26.0.0`，Node.js 20 用户需先升级运行时。
- 🔄 **自定义提示迁移**：基于 `@inquirer/core` 的 `usePagination` 构建的自定义提示必须迁移到 `useListPrompt`，需参考迁移指南调整代码。
- 🧭 **禁用项导航**：Arrow-key navigation 现在会跳过 disabled choices，而不是停在 disabled 项上（#2492）；Checkbox 的箭头导航同样跳过禁用项。
- ✅ **Checkbox 校验**：Checkbox 列表没有可选项时会抛出校验错误（#2492），避免用户进入无法完成选择的状态。
- 🎯 **Select 键位**：Select 中输入无内容的按键不再把光标重置到第一个选项；在 vim keybindings 下会丢弃无关字母，使数字键仍可跳转（#2467、#2474）。
- 🎨 **Rawlist 禁用项**：Rawlist 的 choices 支持 `disabled`，禁用项以 dimmed 样式渲染，被选择时显示本地化错误（#2491）。
- 🐛 **Input 修复**：清空可编辑的预填默认值后按 Enter 会提交空值，`required` 也能正确触发校验（#2475）。
- ⚡ **Search 性能**：在大型结果列表中用箭头键导航显著加快。
- 📦 **依赖更新**：更新 `@inquirer/core@13.0.0`、`@inquirer/prompts@9.0.0`、`@inquirer/rawlist@6.0.0`、`@inquirer/select@6.0.0`、`@inquirer/checkbox@6.0.0`、`@inquirer/input@6.0.0`、`@inquirer/search@5.0.0` 及其他列表提示包。

### [GitHub - piscinajs/piscina：一个快速、高效的 Node.js 工作线程池实现 · GitHub](https://github.com/piscinajs/piscina)

Piscina 是面向 Node.js 的 Worker Thread 池实现，README 系统说明其能力、API、配置和限制；项目用 TypeScript 编写，要求 Node.js 24.x 及以上，采用 MIT 许可，支持 CommonJS、ESM 和 TypeScript。它通过池化工作线程执行外部文件导出的函数，提供任务取消、背压、资源限制、统计、自定义队列和 Linux 优先级等机制，目标是把同步计算密集型工作移出主事件循环。

- 🚀 **项目能力**：Piscina 覆盖固定任务和可变任务场景，支持灵活池大小、正确的异步跟踪、运行和等待统计、取消、内存资源限制、CommonJS/ESM/TypeScript、自定义任务队列和 Linux 可选 CPU 调度优先级。
- 🧩 **调度模型**：每个 worker 在独立文件导出单个函数；`run(task[, options])` 派发任务并返回 Promise，worker 执行导出函数后回传结果；实例继承 EventEmitter；worker 可为 async 函数或返回 Promise。
- ⚙️ **池参数**：`minThreads` 默认取 `os.availableParallelism` 的一半向下取整且至少 1，`maxThreads` 默认取 `os.availableParallelism * 1.5`；`idleTimeout` 默认立即关闭空闲线程，`Infinity` 可永不关闭但可能资源过度使用；`maxQueue` 默认无限制，`'auto'` 为 `maxThreads` 的平方；`concurrentTasksPerWorker` 默认 1；还支持 `resourceLimits`（如 `maxOldGenerationSizeMb`、`stackSizeMb` 默认 4）、`env`、`argv`、`execArgv`、`workerData`，其中 `workerData` 会为每个池化 worker 克隆，不能要求 `transferList`，`trackUnmanagedFds` 默认 `true`。
- ⚡ **Atomics 通信**：默认启用 Atomics API 加速线程通信，可用 `PISCINA_DISABLE_ATOMICS=1` 全局禁用；`sync` 模式在任务间暂停线程，`async` 模式允许打开句柄或异步任务但存在性能惩罚和句柄跟踪风险，可通过 `PISCINA_ENABLE_ASYNC_ATOMICS=1` 或 `options.atomics='async'` 启用。
- 🛡️ **取消任务**：`run()` 支持 `AbortSignal`，任务运行中取消会停止对应 Worker 线程；可中止任务无论 `concurrentTasksPerWorker` 如何都不能共享线程；`run()` 还支持 `transferList`、按任务覆盖 `filename` 和 `name`。
- 🔄 **关闭与销毁**：`destroy()` 立即停止所有 Worker 并拒绝待处理任务；`close([options])` 优雅停止并等待已启动任务完成，`force:true` 可中止尚未启动的排队任务；`closeTimeout` 默认 30000 ms，`Infinity` 表示不限时。
- 📦 **多函数与就绪**：单个 worker 文件可导出多个命名处理函数，通过 `run()` 的 `name` 选择；worker 可导出解析为处理函数的 Promise 来延迟可用时间，Piscina 会等 Promise 完成后再标记线程就绪。
- 📊 **背压与事件**：`maxQueue` 满后不再接收新任务直到队列低于限制；`drain` 在队列为空且所有任务已派发时触发，`needsDrain` 在排队任务超过池容量时触发；还有 `error` 和 `message` 事件，任务自身错误通常通过 `run()` 返回的 Promise 拒绝报告。
- 🔍 **状态与诊断**：提供 `completed`、`duration`、`options`、`threads`、`idleThreads`、`queueSize`、`needsDrain`、`utilization` 等只读属性；通过 `node:diagnostics_channel` 发布 `piscina:task:submit`、`piscina:task:start`、`piscina:task:done`、`piscina:pool:new_worker`、`piscina:pool:evict_worker`、`piscina:pool:drain`，其中 `task:done` 包含等待和运行时间。
- 🔗 **转移对象**：`Piscina.move(value)` 可标记 `ArrayBuffer`、TypedArray、`MessagePort` 等可转移值，使其在回传时转移而非克隆；自定义对象可实现 `Transferable` 接口，提供 `transferableSymbol` 和 `valueSymbol` 两个必需属性；`move()` 的对象不应作为嵌套值使用。
- 📈 **自定义队列**：默认使用数组 FIFO 队列，可用 `taskQueue` 传入实现 `TaskQueue` 接口的自定义队列，需提供 `size`、`shift()`、`remove()`、`push()`；`Piscina.queueOptionsSymbol` 可向自定义队列传任务级选项，但这类任务不能是 JS 原始值；内置 `FixedQueue` 基于 Node.js 实现，1000 队列下 push+shift 约 131,879 ops/sec，对比 `ArrayTaskQueue` 的 9,692；100,000 队列下约 1,026 对 0，Piscina 自身在 10 万排队任务下可快至 6 倍。
- ⚠️ **异步代码限制**：Worker 仅在返回同步结果或 Promise 落定前处于活动状态；返回后未 await 的异步代码不会被检测，将在下一次调用时恢复，可能导致行为不可预测，因此应在返回结果前正确处理所有异步任务。
- 🎯 **性能定位**：Worker 主要优化同步、计算密集型任务从主事件循环卸载；异步 I/O 和 crypto、压缩等在 Node.js/libuv 已并行处理，移入 Piscina worker 的收益通常很小。
- 🛠️ **调优与多池**：`maxQueue` 过大影响性能和内存，过小导致线程空闲关闭，约为最大线程数平方通常适用于许多场景但需基准测试；线程反复创建或终止会抖动，可通过保持队列压力、增大 `idleTimeout` 或 `minThreads` 缓解；多个 Piscina 实例彼此无感知，可能和主事件循环及其他池争抢 CPU，嵌入依赖应说明线程使用并尽量允许传入现有实例。

### [如何检测 Grok 机器人流量](https://fingerprint.com/blog/how-to-detect-grok-bot/?utm_campaign=Classified121026&utm_source=NodeWeekly&utm_medium=newsletter)

xAI 的 AI 代理 Grok Bot 可在持久云电脑中运行真实浏览器，代替用户登录网站、处理多步任务；它自 2026 年 10 月 9 日前后停止发送 Web Bot Auth 签名，因此难以识别。Fingerprint 的 Bot Detection Smart Signal 现可将未签名的 Grok Bot 推断标记为 `bot_type: "grok_bot"`，帮助安全团队对这类未声明身份的自动化流量实施策略。

- 🧩 **代理机制**：Grok Bot 是 xAI 的 AI 代理，用户可创建命名机器人并像分配同事一样分配任务；每个机器人运行在带真实浏览器的持久云电脑上，即使用户关闭笔记本仍继续工作，会加载页面、填写表单并使用真实凭据登录。
- ⚠️ **签名消失**：此前 Grok Bot 通过 Web Bot Auth 为请求签名，任何校验签名的站点都能识别它；约 2026 年 10 月 9 日起签名停止，它并未停止活动，只是不再声明身份。
- 🔍 **检测难点**：三个因素导致难以识别：未签名请求不携带可验证身份；运行真实的有头浏览器，不产生常见自动化标记；可将浏览器流量经由用户自己的连接路由，使 IP 信誉和数据中心检查看到普通访客。
- 🛠️ **检测方案**：Fingerprint 的 Bot Detection Smart Signal 会在响应中直接标注推断为 Grok Bot 的未签名自动化流量，并将其纳入已识别的 AI 代理名单，包括 Meta Muse、OpenAI 的 Cloud-Based ChatGPT Agent（Dots）、Google Gemini Deep Research、Anthropic Claude Code 和 Perplexity。
- 📦 **响应字段**：通过 Server API 或 MCP server 检查 `bot_type: "grok_bot"`，或在仪表盘按机器人名称 Grok Bot 过滤；响应包含 `bot: "bad"`、`category: "ai_agent"`、`provider: "SpaceXSI"`、`identity: "unknown"`，`confidence` 可为 `high`、`medium` 或 `low`。
- ⚙️ **策略处置**：可用规则引擎或自有系统决定放行、在登录和结账等敏感流程增加摩擦或阻止；将未签名 Grok Bot 标为 bad 是因其未声明身份，并不单独表示恶意活动，无法确认身份的代理需逐次操作赢得信任。
- 📈 **可用范围**：已启用 Bot Detection 的 Fingerprint 客户无需额外费用即可使用 Grok Bot 检测，需联系支持团队开通；为保护对模型变更有预告需求的算法敏感客户，未来几周将分批推出，非客户可免费注册开始检测。

### [Laravel、Rust、Rails 和 Python 托管服务 | Laravel Cloud](https://laravel.com/cloud?utm_source=cooperpress&utm_medium=newsletter&utm_campaign=laravel_launch_dec26&utm_content=node_1210)

Laravel Cloud 提供面向多语言与多框架的托管部署平台，可从代码仓库自动识别框架并配置构建、启动和运行时，同时整合数据库、缓存、对象存储、队列、预览环境、监控告警、安全合规、自动伸缩和按需计费；Cloud CLI 与 MCP 还支持编码代理参与部署、调试和管理，覆盖从缩容至零到企业级规格的场景。

- 🧩 **框架自动识别**：Laravel Cloud 会从仓库检测框架并自动设置构建、启动和运行时，已支持 Laravel、Symfony、Rails、Django、Next.js、Nuxt、Go、Rust 等。
- 📦 **托管资源**：提供数据库、缓存、对象存储和 worker 队列，且不依赖语言或框架；可一键启动数据库、缓存、存储和 WebSockets，并集成 Resend 邮件与 Model Gateway AI。
- 🚀 **快速部署与预览环境**：连接仓库即可部署，官方称 60 秒内上线，且提供不限数量的应用、环境和用户；每个 Pull Request 自动创建类生产预览环境，合并后自动销毁。
- 🌐 **多区域部署**：可选择美国、加拿大、欧洲和亚太的 9 个区域，把应用部署到接近用户的位置。
- 💻 **CLI 与编码代理**：Cloud CLI 与 MCP 让编码代理部署、调试和管理应用；命令行也可执行部署、查看日志和运行框架命令。
- 📊 **告警与可观测性**：支持按应用监控资源、部署和账单并通过邮件或 Slack 告警；应用日志、用量、指标和请求状态码可在仪表盘查看，无需 SSH。
- 🛡️ **安全合规**：基础设施自动部署、加固和更新，无需维护窗口或手动打补丁；内置 DDoS 防护与 WAF、SOC 2/HIPAA/GDPR、SSO 与强制 2FA、自动 SSL。
- ⚡ **计算与计费**：Flex 可缩容至零，Pro 常开，两者均内置支出上限；Flex 按清醒小时计费，约 $0.04/月起，并可从 Flex 512 MiB 升至 Pro 32 GiB 且无需迁移。
- 🔄 **自动伸缩**：应用、数据库和缓存会随流量自动伸缩，空闲时休眠并以 500 ms 中位数唤醒；托管 worker 队列按需伸缩且空闲不计费，支持 Laravel queues、Sidekiq、Celery、Bull 等，并可为促销、发布或夜间批处理预热容量。

### [合同生命周期管理 API：实现每个阶段自动化](https://developer-api.foxit.com/developer-blogs/use-cases-workflow-examples/automated-document-pipelines/contract-lifecycle-management-api-workflows/?utm_source=draftdev&utm_medium=newsletter&utm_campaign=nodeweekly_20261210)

Foxit 展示了一条把合同起草、审批签署、执行完成通知和签署后数据提取串起来的自动化流水线：DocGen 负责从 Word 模板生成合同，eSign 负责按顺序路由签署并用 webhook 发出完成事件，PDF Services 负责从已签 PDF 中提取结构化数据。文章以 World Commerce & Contracting 提到的合同管理不善平均造成 9.2% 年收入损失为背景，强调无需额外编排产品，四类 API 调用即可覆盖合同全生命周期。

- 📊 **业务痛点**：World Commerce & Contracting 研究显示，合同管理不善平均造成约 9.2% 的年收入损失，原因包括谈判周期慢、错过授予后里程碑等；很多泄漏来自 eSign 之外的起草、审批路由和执行后数据提取缺口。
- 🧩 **四段式流水线**：DocGen 负责模板起草，eSign 负责审批路由与签署，eSign webhook 在合同执行完成时触发下游，PDF Services 负责签署后提取结构化数据；整个生命周期由四类 API 调用覆盖，不需要第五层独立编排产品。
- 📦 **模板生成**：DocGen 使用含 `{{ field_name }}` 合并字段的 `.docx` 模板；应先调用 `AnalyzeDocumentBase64` 取得 `singleTagsString` 校验真实字段，再调用 `GenerateDocumentBase64` 输出 PDF；未知字段会被静默丢弃，模板经 base64 编码后超过 4 MB 会被拒绝。
- 🔑 **eSign 认证与签署顺序**：eSign 使用独立 `client_id`/`client_secret` 换取 OAuth2 bearer token；创建 folder 时用 `parties` 数组的 `sequence` 控制签署顺序，`processTextTags: true` 解析 `${signfield:...}` 文本标签，`createEmbeddedSigningSession: true` 返回 `embeddedSessionURL` 供应用内 iframe 嵌入签署。
- ✅ **执行完成与下载**：folder 状态会经 `SHARED`、`PARTIALLY SIGNED`、`COMPLETED` 最终到 `EXECUTED`；到达 `EXECUTED` 后可通过 `folders/download` 下载已签 PDF，响应类型为 `application/octet-stream`，文件包含填写字段值和每位签署人的证书。
- 🔍 **结构化提取**：PDF Services 先上传已签 PDF 获得 `documentId`，调用 `pdf-structural-extract` 获得 `taskId`，每 3 秒轮询任务状态直到 `COMPLETED`，再下载 ZIP 并读取 `StructureInfo.json`；`analyzeResult.elements` 包含 title、head、paragraph、table 等类型、文本和 `region.boundingBox`，签名区块可能被拆成多个碎片元素。
- 🔗 **Webhook 触发**：eSign 的所有者需在 API Settings 配置 webhook 并订阅 `folder_completed`；回调 URL 带 `signature` 查询参数，其值为用 webhook secret 对原始请求体计算的 base64 HMAC-SHA-256，需用 `hmac.compare_digest` 验证并幂等处理重复投递；事件到达时 `data.folder.folderStatus` 已是 `EXECUTED`。
- ⚠️ **常见坑**：合并字段名与模板不一致会静默丢字段；Word 自动更正可能把直引号变成弯引号并破坏标签；`${signfield:1: }` 因空格不会成为可签署字段，填充宽度须用下划线；模板 base64 后超过 4 MB 会被 DocGen 直接拒绝。

### [为什么不用 Rust 重写 ESLint？· eslint/eslint · 讨论 #21626 · GitHub](https://github.com/eslint/eslint/discussions/21626)

ESLint 维护者 Nicholas Zakas 在 GitHub Discussion #21626 回应“为什么不把 ESLint 重写成 Rust”，结论是当前不做全面重写：项目由业余志愿者维护，贡献者与插件生态深度绑定 JavaScript/TypeScript，重写会带来团队、核心代码和生态兼容的巨大成本；性能应优先通过优化 JavaScript 实现和 V8 使用方式来提升，同时保留以 `napi-rs` 编写原生 Node.js 模块、在解析器等局部探索 Rust 的路径。

- 🧩 **不重写结论**：全面重写无论目标语言都工作量巨大，且要叠加在现有维护工作之上；团队没有全职维护者，最多成员每周约 10 小时，其他人更少，缺乏协调和验证大型迁移的带宽。
- 🧠 **贡献者技能**：团队和新增贡献者主要是深度使用 JavaScript/TypeScript 的开发者，很多人因能用 JavaScript 参与而加入；Rust 贡献者池更小，要求现有志愿者学习 Rust 是巨大负担。
- 🔄 **狗粮测试**：ESLint 用自身 lint 自身代码库，启用大量规则、插件和功能，能暴露性能、错误信息和崩溃问题并生成大量内部 bug/需求；改用 Rust 会失去这些反馈闭环，也会远离 JavaScript 开发者的日常痛点。
- 🌐 **生态兼容**：ESLint 生态的自定义规则、解析器、插件和处理器都基于 JavaScript；Rust 重写若不想抛弃生态，就必须运行现有 npm 包，Rust 与 JavaScript 交互技术难度高，Rust linter 也较晚才支持 JS 插件。
- ⚡ **性能路线**：JavaScript 并不天然慢，V8 会将 JS 编译为机器码；主要性能陷阱是去优化、垃圾回收和慢路径，例如 `for-of` 迭代器协议可能慢于普通 `for` 循环。新的 AST 遍历方式在大型代码库中减少约 9-10% 运行时间，团队还将在未来几个月推出一系列优化，AI 有助于定位问题和原型验证。
- 📦 **启动缓存**：Node.js 可启用 V8 编译缓存减少未变化代码的重新编译，作者称启用后 ESLint 启动时间降低 90% 以上；讨论中补充澄清该缓存是字节码缓存，并非 JIT 缓存。
- 🧭 **项目身份**：重写意味着不同团队、全新未经验证的核心和生态动荡；若必须兼容所有现有包，新版本面世前需大量工作，不兼容则只是好奇项目而非可用工具。作者认为那可能已不配叫 ESLint，而从零新建项目又因 13 年维护后的健康和经济限制不可行。
- 🔧 **Rust 局部使用**：不关闭 Rust 的大门，但方向是通过 `napi-rs` 创建原生 Node.js 模块；新的 TypeScript 解析器同时有 TypeScript 和 Rust 版本，用于判断 Rust 是否带来额外收益，若验证有效可能扩大原生模块使用范围。

### [CSS 2026 年度回顾](https://chrome.dev/css-wrapped-2026/)

总结失败：模型未返回符合格式的摘要。

### [GitHub - IonicaBizau/node-cobol：:tv: 面向 NodeJS 的 COBOL 桥接工具，可让你从 NodeJS 运行 COBOL 代码。· GitHub](https://github.com/IonicaBizau/node-cobol)

node-cobol 是面向 Node.js 的 COBOL 桥接库，允许开发者直接在 Node.js 中编译和运行 COBOL 代码片段或文件，并处理命令行参数与标准输入输出。项目依赖 GnuCOBOL，宣称已达到生产可用状态，通过 npm 包 `cobol` 提供统一 API，降低 Node.js 项目接入既有 COBOL 逻辑的门槛。

- 🚀 **核心能力**：`cobol` 包可在 Node.js 侧运行内联 COBOL 代码、包含内联 COBOL 注释的函数或 `.cbl` 文件路径，执行结果通过回调返回；示例包括输出 `Hello World` 和接收参数后输出 `Your name is: Alice`。
- ⚙️ **安装依赖**：使用前需要安装 GnuCOBOL；Debian 系可通过 `sudo apt-get install gnucobol` 安装，旧系统使用 `open-cobol`，随后执行 `npm i cobol`。README 还提到未来可考虑用 Node.js 编写 COBOL 编译器作为回退方案。
- 🛠️ **主要 API**：`Cobol(input, options, callback)` 的 `input` 支持函数内联 COBOL、COBOL 代码字符串或文件路径；`options` 包含 `cwd`、`args`、`compileargs`、`stdin`、`stderr`、`stdout`、`remove`（默认 `true`）和 `precompiled`（默认 `false`）。
- 📦 **编译与运行辅助**：提供 `CheckCobc` 检查 `cobc` 是否可执行，`Compile` 编译 COBOL 文件，`Run` 运行编译产物，`Move` 将可执行文件移动到目标目录；回调接收 `err`、`stdout` 和 `stderr`。
- 🔄 **参数与流式 IO**：支持通过 `args` 向 COBOL 进程传参，并可将 `stdin`、`stdout`、`stderr` 流接入进程；示例从 stdin 逐行读取输入，输出 `You wrote: ...`，直到遇到 EOF。
- ✅ **项目状态**：README 明确表示项目 production ready，采用 MIT 许可证；同时提醒实际使用依赖外部 GnuCOBOL 编译器，README 中关于 Node.js COBOL 编译器的内容仍只是设想而非已实现功能。

### [IonicaBizau/node-cobol 3.0.0 版本发布 · GitHub](https://github.com/IonicaBizau/node-cobol/releases/tag/3.0.0)

node-cobol 发布 3.0.0，新增用 JavaScript 编写的 COBOL 解释器 `lib/interpret`，使受支持的 COBOL 子集无需 `cobc` 编译器即可运行，并覆盖若干核心语法与数据处理能力。

- 🚀 **正式发布**：node-cobol 3.0.0 作为最新版本发布，核心变化是加入 JavaScript 实现的 COBOL 解释器，面向希望在无 `cobc` 环境下运行 COBOL 子集的用户。
- 🧩 **核心机制**：解释器位于 `lib/interpret`，支持 working-storage items、`PICTURE`/`VALUE`/level 88 条件、`DISPLAY`、`ACCEPT`、`MOVE`、算术、`IF`、`EVALUATE`、`PERFORM`、`GO TO` 和 `STOP RUN`。
- ⚠️ **限制与报错**：仅覆盖 COBOL 的一个子集；遇到不支持的特性时会作为错误报告，并附带行号（#5）。
