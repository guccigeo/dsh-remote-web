# 当前状态与待办

> 这份文档回答一个问题：**「现在到哪一步了，接下来从哪继续？」**
> 最后更新：2026-12-18（DSH 桌面 `0.3.0-rc.3`）。

## 一、一句话现状

**功能已可用并已上生产路径**：手机上通过 `http://<服务器IP>:17933` 经自家中转服务器控制本机 DSH，能对话、看会话、传文件、跑命令。移动端布局已做过四轮优化（最新一轮修的是「DSH 原生抽屉与我们自造抽屉打架」：侧栏可见但整页点不动），**回归断言全绿（含 WebKit 引擎的 iPhone 冒烟）**。

> 🔁 **2026-12-18：DSH 升级到 `0.3.0-rc.3` 后远程曾失效，已修复。** 两个变化叠加：① Web 端口变到 `9549`；② 新版把未鉴权响应从纯文本 401 换成了「Connect to this Host」配对登录页，并把浏览器 cookie 换成 **v2 格式**（新密钥 `client-remote-connection/browser-session`、cookie 名 `dsh-remote-*`、载荷带 `deviceId/deviceKind`）。代理端口探测只认旧文案 → 找不到新端口；即使找到，旧 v1 cookie 也会被拒。现代理**同时支持 v1/v2**，按探测结果自动切换。详见 [5.4](#54-dsh-版本差异与待适配)。

## 二、验证状态

### 2.1 回归审计（主验证手段）

```sh
cd <仓库目录>     # 默认 %USERPROFILE%\.dsh\remote-web
python tools/mobile-audit.py            # 可加 --webkit 追加真 Safari 引擎冒烟
```

最近一次结果（桌面 `0.3.0-rc.3`，原生抽屉模式）：

```
共 59 项，失败 0 项，已知可接受 1 项        # 不含 --webkit
共 66 项，失败 0 项，已知可接受 1 项        # 含 --webkit（真 Safari 引擎）
```

> 上一轮（npm `0.1.7-alpha.2`）是 54 项全过；本轮新增 5 条断言都是围绕「原生抽屉让位」的
> 不变量（侧栏 z > 遮罩 z、会话行命中元素属于侧栏、原生汉堡展开时被盖住、入口尺寸、自注入汉堡已移除）。
> 唯一 WARN 仍是「工具行展开区 DOM 已变」（新版 `_bodyWrap` 不存在，降级为 WARN，不假绿）。

覆盖 12 组：DOM 契约 / 加载态 / 选会话后 / 抽屉 / 轨迹 tab / 工具行展开 / 右栏全屏 / 手势 / 设置对话框 / 设置-模型子页 / 桌面 1440px 回归 / WebKit iPhone 冒烟。
**改任何布局前先跑一遍确认是绿的，改完再跑一遍做回归。**

### 2.2 公网链路

```sh
TOK=$(python -c "import json;print(json.load(open('remote.config.json'))['token'])")

curl -s -o NUL -w "%{http_code}\n" http://<服务器IP>:17933/                          # 期望 401
curl -s -o NUL -w "%{http_code}\n" "http://<服务器IP>:17933/?token=$TOK"             # 期望 303
curl -s -o NUL -w "%{http_code} %{size_download}\n" \
     -H "Cookie: dsh-remote=$TOK" http://<服务器IP>:17933/                           # 期望 200 ~31KB
```

最近一次：`401 / 303 / 200 (57276 字节，已注入移动层)`，反代→9549、认证 v2。日期 2026-12-18。

WebSocket（DSH 流式走 `/api/remote.mux`，不是 SSE）也在本地验证过：无凭证 `401`，带凭证 `101 Switching Protocols`。

**链路质量实测（2026-11-07，判「是不是服务器的问题」用这组数）**：

| 指标 | 实测 | 结论 |
|---|---|---|
| RTT（50 次 ping） | p50 **20ms**，p90 20ms，最大 168ms（1 次尖峰） | 正常 |
| TCP 握手到 17933 | 19–23ms | 正常 |
| 经隧道下载静态资源 | 724KB/948KB → **2.9MB/s ≈ 23Mbps** | 正常（远超 UI 需求） |
| 服务器 load / 内存 | 0.15 / 1.8GB（用 1.1GB，swap 463MB） | 空闲，不是瓶颈 |
| 服务器 TCP 重传率 | 3.4M / 359M ≈ 0.96%（165 天累计） | 偏高但非主因 |
| 隧道连续在线 | 3 天未断（`ssh -R` 进程启动于 11-04） | 稳定 |
| mux 长连接稳定性 | 空闲 90s / 带负载 170s 各 1 次建连、**0 次断开** | 稳定 |

→ 结论：**不是服务器的问题**，不需要迁移服务器（详见 [5.6](#56-连接稳定性连接中断正在重试)）。

### 2.3 服务健康

| 检查 | 命令 | 期望 |
|---|---|---|
| 代理在听 | `Test-NetConnection 127.0.0.1 -Port 19390` | True |
| 隧道在服务器上 | ssh 到服务器 `ss -ltn \| grep 17933` | `0.0.0.0:17933` 由 sshd 监听 |
| 代理日志 | `Get-Content access.log -Tail 20` | 有 `upstream 可用/切换为 …`、`minted DSH session cookie`、`listening`、`ws open/close … (client\|upstream\|error)` |
| 上游端口对不对 | 日志里的 `upstream …` | 与 `$env:DSH_WEB_URL` 的端口一致（不一致时代理会自己发现并切换） |
| 服务实例唯一 | `Get-NetTCPConnection -LocalPort 19390` | **只有一个** OwningProcess；`node.exe`/`ssh.exe` 各一个（多开会出现 `listen EADDRINUSE`，见 [PITFALLS D16](PITFALLS.md)） |
| 公网三层 | 裸访问 `401` / 带 `?token=` `303` / 带 Cookie `200` | 见 2.2 |

> **重启 DSH 后按顺序查**：① 代理还在不在（19390）→ 不在就 `start-all.bat`；② 隧道还在不在（服务器 17933）→ 不在就重启隧道；③ 上游端口（日志里的 `upstream`）→ 代理会自动发现，正常会看到一行 `upstream 切换为 …`。

### 2.4 脱敏闸门（提交前必跑）

```sh
python tools/check-secrets.py            # 扫全部被跟踪文件
python tools/check-secrets.py --staged   # 只扫暂存区（pre-commit 钩子用）
git config core.hooksPath .githooks      # 启用钩子（每个 clone 一次）
```

最近一次：`干净：已扫 N 个文件，含本机真实令牌/服务器地址比对`。

规则与占位符规范见 [README §十一](../README.md)。闸门已实测能拦住违规提交（故意种入假 IP/邮箱/路径 → `git commit` 被拒绝）。

## 三、已完成功能

| 功能 | 状态 | 验证方式 |
|---|---|---|
| 手机经公网访问 DSH GUI | ✅ | 公网 curl 200；真机使用 |
| 稳定令牌（29 天 Cookie） | ✅ | 303 换 Cookie 实测；页面重启后仍有效 |
| 自家令牌鉴权（`?token=` / Cookie / Basic） | ✅ | 审计 + curl 401 |
| 把 DSH 进程级 token 换成长期稳定令牌 | ✅ | 读 `.credentials.yaml` 持久密钥自签 cookie，实测 200 |
| HTTP / SSE / **WebSocket** 透传 | ✅ | WS 无凭证 401、带凭证 101 |
| 反向隧道 + 断线自动重连 | ✅ | 杀掉代理子进程后监管器 5 秒重启；隧道 `ServerAliveInterval=25` |
| 登录自启（Windows） | ✅ | `dsh_remote_web.vbs` 已在 `shell:startup` |
| 移动端适配层（25 项修复） | ✅ | 审计 64 项全绿，见 [MOBILE.md](MOBILE.md) |
| 滑动手势（边缘右滑开抽屉 / 左滑关） | ✅ | 审计合成 TouchEvent 断言 |
| WebKit（Safari 引擎）冒烟 | ✅ | `--webkit` 7 项全过；**真机 Safari 仍待**（5.3） |
| macOS / Linux 支持 | ⚠️ **部分** | 脚本语法 + 参数推导已验证；**真机 ssh -R / LaunchAgent 未验** |
| HTTPS | ❌ 未做 | 见 README §七；需要 DNS 子域名 |

## 四、关键实测数值（改动的对照基线）

| 指标 | 原生 | 现在 | 说明 |
|---|---|---|---|
| 手机 420px · 侧栏轨道宽 | 56px | **0 / 1px** | 桌面测量值不变（280px） |
| 手机 420px · 主区域宽 | 364px | **420px** | 轨道归零后拿满 |
| 手机 420px · 正文列宽 | 290px | **386px** | 比原生 **+33%** |
| 设置对话框内容内宽 | 136px | **388px** | 原生会中文逐字竖排 |
| 桌面 1440px · 设置面板 | `800x800` `flex-row` | **完全一致** | 适配层对桌面惰性 |
| 输入区指标胶囊 label | 76px（截断） | 133/153px（完整） | — |
| 输入框字号（防 iOS 缩放） | 14px | **16px** | iOS 对 <16px 输入框自动放大页面 |
| composer 文本最大高度 | 写死 336px | **min(336px, 30dvh)** | 矮屏不再占半屏 |
| 工具行展开区按钮 | 26×18 / 56×22 | **≥32px** | 复制钮 / 查看钮 |
| 标题行角落按钮 | 28px | **36px** | 右栏开关、更多操作等 |
| iPhone 390px（WebKit）正文列 | — | **356px** | 与 Chromium 模拟一致 |

## 五、已知问题

### 5.1 审计里的 WARN（已知可接受）

| 项 | 现象 | 为什么不修 |
|---|---|---|
| 输入区紧凑触发器截断 | 模型名显示 `deepseek-v4.1-fla…`、推理等级显示 `H.`（**条件出现**：取决于当前模型名长短） | 是 App 的紧凑缩写控件；手机横向空间有限，点开就是完整选择器 |

### 5.2 外观细节 / 功能限制

1. **交付物卡片的「打开」按钮压在预览图上** —— `_cardPreview` 是整卡隐形点击层（z-1），`_open` 是叠在上面的 44px 按钮。当前审计会话里没有可见卡片，**等有交付物卡出现时再量再修**（别盲改）。
2. ~~工具行单行摘要截断狠~~ —— **查明是 App 端预截断**（`sw==cw`，"…"是文本自带），CSS 救不回也不该救；点行展开即见全文。**按设计关闭**。
3. ~~会话标题面包屑略挤~~ —— 实测容器无溢出（`sw==cw==129px`），是第一轮主动的让位截断，标题在侧栏/标签页都有。**保持现状**。
4. 底部 `%` 环形指标换行后与胶囊贴得较近（无重叠，只是不够整齐）。
5. **「添加工作区」在手机上不可用**：`directory-picker-auto` 判定 loopback+win32 → 弹**电脑屏幕上**的系统目录对话框（[PITFALLS B19](PITFALLS.md)）。工作区一般电脑前配好；要手机可选目录需钉成 `browse` 交互（未做）。

### 5.4 DSH 版本差异与待适配

**当前跑的是桌面 `0.3.0-rc.3`（Electron 打包，2026-12-18 实测）。** 这一版**布局/抽屉与 0.2.2 一致**（审计 59 项、含 WebKit 66 项仍全过），变的是**认证与上游特征**：

| 0.3.0-rc.3 的差异 | 现象 | 状态 |
|---|---|---|
| **Web 端口变到 `9549`**（7640 → 9549） | 代理连 3080 失败后自动探测，但探测失败（见下条）→ 手机看到「连不上上游 DSH (127.0.0.1:3080)」 | ✅ 已修：探测能识别新版 |
| **未鉴权 `GET /` 响应改了**：不再是 401 纯文本 `dsh web authentication required`，改为 401 HTML 配对登录页「Connect to this Host」（内联脚本含 `authenticationTitle`） | 旧 `probeUpstream` 只认旧文案 → 90+ 个候选全部判否 → `upstream 探测失败：90 个候选里没有 DSH` | ✅ 已修：`probeUpstream` 返回 `'v1' \| 'v2' \| null`，两种特征都认（NEW 页 12.9KB，body 读取上限从 2048 提到 16384） |
| **浏览器 cookie 改 v2**：新密钥 `client-remote-connection/browser-session`；名 `dsh-remote-<b64url(sha256(origin))>`；值 `v2.<b64url(json)>.<hmac>`，载荷 `{version:2, authority:origin, issuedAt, expiresAt, deviceId, deviceKind}`；`origin` 是带 scheme 的 `http://host:port`；DSH 校验 `expiresAt-issuedAt ≤ cookieMaxAgeDays`（默认 30）且 `issuedAt ≤ now` | 旧 v1 cookie（`dsh-auth-*`）被拒 401 | ✅ 已修：`readSecrets()` 同时读两代密钥；`mintV2Cookie()` 按新格式签发（`issuedAt = now - 2000` 留时钟余量）；`currentDshCookie()` 按探测到的 `authStyle` 选用 v1/v2。实测直接打 9549：无 cookie 401 → 自签 v2 200 |
| **认证页/配对流程**（扫码、设备授权）是 DSH 新 UI 的事 | 代理走的是「已鉴权 owner 浏览器 cookie」路线，不经过配对页 | ✅ 不影响手机访问 |

**上一轮记录（0.2.2-rc.1）：**

DSH 从 Electron 打包版切到 **npm 安装的 `0.1.7-alpha.2`** 后，实测到的差异（都已复查）：

| 差异 | 影响 | 状态 |
|---|---|---|
| **Web 端口变了**（19387 → 3080，0.2.2 起实测 7640） | 代理写死的上游失效 → 远程 502 | ✅ 已修：代理自动发现（[D6](#七关键设计决策)） |
| **`data-rightbar-collapsed` 开关时一直存在** | 按属性判断右栏状态永远错 | ✅ 已修：改认「收起右侧边栏」按钮是否在视口内 |
| **右栏"关闭态"也把面板容器留在屏内**（内容 `translateX(420px)` 推出屏幕） | 按容器宽度判断会把"关着"当"开着" → 汉堡被误藏 | ✅ 已修：同上，认语义按钮 |
| **开关右栏只改内联 `style`** | MutationObserver（只监听 class）不触发 → 状态不刷新 | ✅ 已修：`attributeFilter` 加 `style` + 800ms 低频兜底巡检 + sync 幂等 |
| **会话行中间挂了 `_iconButton`** | 点行中心命中操作按钮 → 不触发"选中后自动收起" | ✅ 行为正确；审计改为点标题（`_title`） |
| **选会话时侧栏重渲染** | +120ms 时切换按钮可能已脱离文档 → 收起失败 | ✅ 已修：改成最多 4 次重试 |
| **工具行标签本地化**（`Pwsh` → `运行命令`） | 审计按 `Pwsh` 找不到行 | ✅ 已修：按中英文标签匹配 |
| **工具行展开区类名全变**（`_bodyWrap`/`_block`/`_copyButton`/`_inspectButton` 全为 0） | 那几条适配规则在新版成了空操作；展开区适配待做 | ⚠️ **待适配**：审计已降级为明确 WARN；新版类名线索 `O_Ebla_*`（工具卡）、`ztWv_q_*`（行）、复制钮 `_action[aria-label="复制"]`（已补 32px 点击目标） |
| CSS-module hash 全换（`ONzo8q` → `EvIC1a` 等） | — | ✅ 无影响：适配层只认 local 名与语义属性（[MOBILE.md 第四节](MOBILE.md)），契约断言全过 |
| **`0.2.2-rc.1` 原生抽屉**（`data-sidebar-drawer` / `drawerMask` z-70 / 侧栏 z-71 / 原生汉堡 `[data-sidebar-opener]`） | 我们的抽屉规则（侧栏 z-15）权重更高，把侧栏压到遮罩底下 → **侧栏可见但整页点不动**（用户报障） | ✅ 已修：整组规则加 `:not([data-sidebar-drawer])` 让位；原生汉堡 28→36px；不再注入自己的遮罩/汉堡。审计加 3 条命中测试不变量（[PITFALLS B23](PITFALLS.md)） |
| 设置面板结构变（`panel > navTitle + nav + header + options`；多出 0 高 `_overlayAnchor`） | 审计按旧结构取 `_content`/`_nav` 会取错元素（假 PASS / None） | ✅ 审计选择器已收紧：挑「真有 `_panel` 的 overlay」、导航限定 `nav` 标签、内容 `_content` 或 `_options` |
| 「设置」入口收进左下角**账号菜单** | 侧栏里不再有独立设置按钮 | ✅ 审计改两步（点账号菜单 → 点设置），顺带验证菜单（portal z-1100）在遮罩之上 |

> 教训：**升级 DSH 后第一件事是跑审计**。这次 9 项差异里，契约断言（frame/sidebarCol/sessionRow/composerSeat…）全过，说明「只认 local 名 + 语义属性」的选择器策略是对的；出问题的都是**行为/状态判断**（端口、属性语义、动画残留）。

### 5.5 未验证 / 风险

| 项 | 风险 | 说明 |
|---|---|---|
| **macOS 真机** | 中 | `sh -n` 语法通过、隧道参数推导正确（`root@<服务器IP> 17933 19390`），但 `ssh -R` 与 LaunchAgent 必须在 Mac 上跑一次才算数 |
| **iOS Safari 真机** | 低-中 | **WebKit 引擎冒烟已过**（`--webkit`，7 项：390px 视口、16px 输入框、抽屉收起、正文列 356px、无溢出）；但地址栏/手势条的真实伸缩行为只有真机准 |
| **明文 HTTP** | 中 | 手机↔服务器是明文传令牌。野 WiFi 有嗅探风险；消除需上 HTTPS |
| **DSH 升级** | 低-中 | 适配层靠 DOM 契约。升级后跑一次审计即可发现（契约断言的用途） |
| **Windows 与 Mac 同时启动** | 低 | 会抢远端端口 17933，后启动的一方 `ExitOnForwardFailure` 失败后进重试循环 |

### 5.6 连接稳定性（「连接中断，正在重试」）

**症状**：手机端偶尔/经常在侧栏底部出现连接状态提示（`连接中断，正在重试` / `重新连接中`），伴随卡顿感。

**先排除服务器**：见 [2.2 的链路质量实测](#22-公网链路) —— RTT 20ms、23Mbps、load 0.15、隧道 3 天未断、mux 在 90s 空闲 + 170s 带负载下 **0 次断开**。所以**不是服务器的问题，不需要迁移**。

**真正的机制（DSH 侧，已从 asar 源码核对）**：

| 项 | 值 | 含义 |
|---|---|---|
| `websocketHeartbeatIntervalMs` | 默认 **2000ms** | Host 发 Ping 的周期，**同时是活动截止时间** |
| `MAX_MISSED_HEARTBEATS` | **2** | 连续 2 个周期没有任何活动 → Host **终止 socket** |
| 净效果 | **停顿 4 秒就断** | 手机在 4G/5G 切换、弱信号、切前后台时停顿几秒是常态 → 反复重连 |

官方文档原话：*"a deployment whose event loop or network can stall longer than this interval must raise it."*

**已做的两件事**：

1. **调大心跳容忍度**（本机 `~/.dsh/profiles/desktop/cordis.patch.yml`，需**重启 DSH 生效**）：
   ```yaml
   - id: typert-gateway
     name: "@deepseek-ai/dsh-api-gateway"
     config:
       websocketHeartbeatIntervalMs: 10000   # 10s ping → 容忍 20s 停顿
   ```
   备份：`cordis.patch.yml.bak-20261107-conn`。
2. **代理侧加连接日志**（`access.log`），下次再出现时能直接判因：
   ```
   ws open /api/remote.mux
   ws close /api/remote.mux after 10672ms (client)     # 手机侧先关：切后台/切网络/重载
   ws close /api/remote.mux after 185431ms (upstream)  # DSH 心跳判定无活动后踢的
   ws close /api/remote.mux after 812ms (error: ...)   # 管道/隧道报错
   ```
   → 看到 `upstream` 且寿命接近「上一次活动 + 4s」，就是心跳太紧（调大即可）；
   → 看到 `client`，是手机侧主动断的（切后台/锁屏/网络切换），属于预期，刷新即恢复。

**卡顿感的另一半在客户端渲染，不在网络**：见 [PITFALLS B24](PITFALLS.md)。长会话（200+ 工具行、1 万 DOM 节点、130MB 堆）本身就是重活，适配层若再「每帧全量扫按钮 + 常驻非 passive touchmove」会雪上加霜 —— 已修（收窄查询 + 120ms 节流 + 手势期间才挂非 passive）。

## 六、环境事实

| 项 | 值 |
|---|---|
| 中转服务器 | `<你的服务器IP>`（自建 Linux，SSH key 见 `remote.config.json` 的 `tunnel.identityFile`） |
| 公网端口 | `17933/tcp` |
| 端口放行 | firewalld + **云安全组**（两层都要放行；安全组 SSH 改不了） |
| sshd | 需要 `GatewayPorts clientspecified`（否则 `-R` 只绑到 127.0.0.1） |
| 云安全组实际放行 | 以自己服务器为准（本项目默认用 `17933/tcp`） |
| DSH GUI 端口 | **动态**（实测 `19387` → `3080` → `7640` → `9549`）。代理自动发现，配置里的 `upstream` 只是候选提示 |
| DSH 版本 | **桌面 `0.3.0-rc.3`（Electron 打包，2026-12-18）**；之前依次是 `0.2.2-rc.1`、npm `0.1.7-alpha.2`。0.2.2 起 App 自带响应式抽屉；0.3.0 起浏览器认证改 v2（见 [5.4](#54-dsh-版本差异与待适配)） |
| mux 心跳 | Host `websocketHeartbeatIntervalMs` 默认 2000ms、`MAX_MISSED_HEARTBEATS=2`（停顿 4s 即断）。本机已在 profile patch 里调到 **10000ms**（需重启 DSH 生效，见 [5.6](#56-连接稳定性连接中断正在重试)） |
| 代理监听 | `127.0.0.1:19390`（固定） |
| 隧道 | `本机 19390 → 服务器 0.0.0.0:17933` |
| 令牌 | `remote.config.json` → `token`（该文件不入库） |
| 仓库 | GitHub 公开仓库 [guccigeo/dsh-remote-web](https://github.com/guccigeo/dsh-remote-web)。分支约定：`main` = 公开（只放脱敏内容）；`master` = 本地私有历史（**永不可推送**）。提交闸门见 [2.4](#24-脱敏闸门提交前必跑) |

## 七、关键设计决策

改动这些决策前请先理解理由。

**D1. 用代理，而不是给 DSH 加 `--host 0.0.0.0`。**
DSH 启动时**硬拒绝** `0.0.0.0`（理由：会把 RCE 暴露到网络），`/api` 还有 Host/Origin 栅栏防 DNS rebinding。代理不绕过这些设计，而是把 Host/Origin 规范成 loopback 权威，**对外鉴权由代理承担**。

**D2. 自行签发 DSH cookie，而不是用 `dsh web` 打印的 token。**
那个 token 是**进程级**的，每次重启 DSH 都变，做不了手机书签。DSH 的浏览器会话 cookie 用 `.credentials.yaml` 里**持久化**的签名密钥，代理读它自签 cookie，因此对手机而言令牌长期稳定（29 天）。代理**同时支持两代格式**，由探测结果 `upstreamState.authStyle` 自动选择：
- v1（DSH ≤ 0.2.x）：密钥 `client-connection/browser-session`；名 `dsh-auth-<b64url(sha256(authority))>`；值 `v1.<b64url(json)>.<hmac>`；载荷 `{version:1, authority:"host:port", issuedAt, expiresAt}`。
- v2（DSH 0.3.0+）：密钥 `client-remote-connection/browser-session`；名 `dsh-remote-<b64url(sha256(origin))>`；值 `v2.<b64url(json)>.<hmac(secret, "v2."+body)>`；载荷 `{version:2, authority:"http://host:port", issuedAt:issuedAt-2000, expiresAt, deviceId:uuid, deviceKind:"browser"}`。DSH 首次使用会把该 deviceId 记入 `client-remote-connection/device-credentials-<sha256(realm)>` 日志；同一进程复用同一个 `deviceId`。
👉 代价：格式是复刻 DSH 内部实现，**跨大版本会变**（0.3.0 就同时改了特征响应和 cookie 格式，旧的探测认不出、旧 cookie 被拒）。上游 401 时有自动重读密钥 + 明确诊断页兜底。

**D3. 适配层注入代理层，而不是改 DSH 源码。**
见 [MOBILE.md 第一节](MOBILE.md)。

**D4. 手机上把侧栏轨道收到 0 宽 + 浮动汉堡按钮。**
56px 常驻占 13% 屏宽。用「grid 轨归零 + `overflow:hidden`」而不是 `display:none`，因为侧栏里的切换按钮仍在 DOM 里、`HTMLElement.click()` 对不可见元素同样派发事件 —— 汉堡按钮因此能直接调 App 自己的 `_toggle`，不碰 React 状态。

**D5. 停止逻辑靠 PID 文件，不靠命令行匹配。**
`Get-CimInstance` 在受限环境下会「拒绝访问」静默失败；而且按命令行匹配会把自己也匹配进去（[PITFALLS A5](PITFALLS.md)）。

**D6. 上游端口动态发现，而不是写死在配置里。**
DSH 的 Web 端口**每次重启都可能变**（实测 `19387` → `3080` → `7640` → `9549`），写死的话 DSH 每重启一次远程入口就 502 一次。代理启动时先试配置/`DSH_WEB_URL`，不通就扫本机 LISTEN 端口 + 常见端口，用 DSH 的未鉴权特征响应认出来（`401` + 旧文案 `dsh web authentication required` 或新版登录页里的 `authenticationTitle`），并**并发探测**（串行要 6 秒以上）。探测同时返回认证版本 `v1`/`v2`，供 cookie 签发使用。
👉 代价：多了一次本机端口探测（约 0.8 秒，只在启动或连接失败时发生）。端口变化时会自动重签 cookie（cookie 名与内容都绑定 authority）。

**D7. 代理与隧道必须是独立进程，不能挂在 DSH 下面。**
从 DSH 的终端里启动它们，它们就是 DSH 的子进程 —— **DSH 一重启就被连带杀掉**（实测踩过：重启 DSH 后 17933 的隧道消失，只剩另一个服务的隧道在跑）。所以用独立启动器：Windows 的登录自启 VBS、macOS 的 launchd、或 `start-all.bat`（都是 `start` / `Run` 方式脱离父进程）。

## 八、建议的下一步

按性价比排序：

1. **真机 iPhone Safari 打开一次**（引擎级已由 `--webkit` 覆盖，真机只差地址栏/手势条实感）与**真机安卓各滑一遍手势**。
2. **在 Mac 上跑通一遍**（`./mac/start.sh` + `./mac/autostart.sh install`），把 [5.3](#53-未验证--风险) 里的 macOS 项划掉。
3. **决定是否上 HTTPS**：需要先加一条 DNS A 记录（如 `dsh.example.com` → `<你的服务器IP>`），然后在服务器上建站 + Let's Encrypt + nginx 反代（WebSocket 与 SSE 的 nginx 配置见 README §七）。
4. 外观细节只剩 [5.2](#52-外观细节--功能限制) 的 1（交付物卡）和 4（环形指标）——都要等真实场景出现再量，别盲改。
5. 可选：给仓库加 gitee 远程（目前是纯本地仓库）。

## 九、仓库提交历史

> 下面是**开源前的本地历史**。开源时压缩成单个脱敏初始 commit 推到 GitHub（`main` 分支），
> 这些 hash 只存在于本地 `master`（私有历史，不推送）。

```
a4bf5c3  feat(audit): 组件态全覆盖 + WebKit 冒烟（42 → 64 项断言）
3db3bed  feat(mobile): 滑动手势（边缘右滑开抽屉 / 左滑关）
f7eec94  feat(mobile): 右栏全屏态适配 + 标题行按钮 36px + 触屏隐藏 tooltip
59b707b  feat(mobile): 行内卡片适配（diff 单列 / 审批换行 / 展开区按钮 32px）
3985809  feat(mobile): composer 文本上限随视口 + 审计加轨迹 tab 场景
7c62fba  feat(mobile): 通用原语（16px 输入框 / 菜单 dvh / 模态可滚 / hover 死功能复活）
1772304  fix(audit): 竖排探针排除行内元素（修自身误报）
8ad126b  docs: 完善说明文档 —— 状态看板 + 适配层详解 + 踩坑独立成篇 + 回归审计工具
aad0b41  feat: 跨平台支持（macOS）+ 修 USERPROFILE 路径 bug + 补 Mac 启动器
8859751  fix(mobile): 手机上彻底隐藏侧栏图标轨道，补左上角浮动入口
bfae51f  fix(mobile): 正文列加宽 14%、指标胶囊不再截断、注入资源加版本号
a774c5c  feat: DSH 远程 Web 控制（手机远程控制本机 DSH）
```

**敏感文件按设计不入库**：`remote.config.json`（含明文令牌）、`access.log`、`*.pid`、`tools/out/`。提交前扫一遍暂存区：

```sh
TOK=$(python -c "import json;print(json.load(open('remote.config.json'))['token'])")
git add -A && git grep --cached -n "$TOK" ; echo "exit=$?"   # 期望非 0（无匹配）
```

> 别把令牌（哪怕只是前缀）写进任何被跟踪的文件 —— 包括像上面这种"扫描示例"。
> 写死了前缀会让闸门永远报警，也等于把线索留在历史里。
