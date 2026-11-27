---
title: "页面卡 50 秒才报错：一次 SSE 吃光浏览器连接池的完整排查"
published: 2026-11-27
description: "后端 1 毫秒返回、带宽峰值 1.87Mbps，页面却转圈近一分钟。三层日志对齐定位堵点在浏览器侧，F12 数连接发现 HTTP/1.1 六连接池被每页签一条的 SSE 吃光；再挖出写操作触发全量预热抢 GIL。附 BroadcastChannel 选主的完整实现与三次翻车记录"
tags: [HTTP, SSE, BroadcastChannel, 性能排查, Flask, GIL, 状态码499]
category: 工程实践
draft: false
---

## 一、问题是怎么长出来的

公司内网一个自用管理门户：单进程 Python 后端（Flask），前面一层 Nginx 网关，一个源下挂十来个子系统的页面。用户侧的使用形态是浏览器里常开四五个页签。某天起陆续有人反馈：点开考勤页，数据看板一直空白，刷新一次还是转圈，要等将近一分钟，最后页面报错——而"等一分钟报错"和"报错后马上再点一次秒开"会交替出现，毫无规律。

当时的反直觉现象先摆出来，这是整个案子有意思的地方：

- 门户后端日志：相关接口全程 1ms 级返回，毫无压力
- 子系统后端（考勤服务）：全程空闲
- 带宽监控：全天峰值 1.87 Mbps，连 10% 都没用掉
- Nginx 错误日志：零异常

服务器三个组件全都"很闲"，用户端却卡死。先把全链路画出来，雷的位置后面就清楚了：

```
浏览器（4~5 个页签，每页签各自开 SSE 长连接）
   │  HTTP/1.1 同一源最多 6 条并发连接 ← 雷在浏览器的这行规矩上
   ▼
Nginx 网关（access.log 记完成状态）
   ▼
门户进程（单进程 Flask，GIL；对审计数据有内存缓存 + 后台预热线程）
   ▼
各子系统后端（考勤/会议室/请假…各自独立进程）
```

三个常驻 SSE 源：通知栏 `/api/notifications/stream`（每页签一条）、会议室事件 `/api/meeting/events`（会议室页一条）、加上页面自己的按需长连接。SSE 的协议本质是一个"发出去就不断开"的 HTTP 响应流——**每条都常驻占用一个连接位**。

一句话本质：**不是后端慢，是浏览器同源 6 连接的池子被长连接吃光了，普通请求在浏览器内部排队，压根没出门。**"后端 1ms 返回"和"用户等 60 秒"可以同时为真，因为那 60 秒里请求根本不存在于服务端。

## 二、溯源：三层日志对齐 + 一次对照实验 + 两颗雷

### 第一步：用 499 锁定"堵在门口"

Nginx 的 access.log 里，卡住时段的记录长这样：

```
[26/Nov/2026:16:32:11 +0800] "GET /zentao-audit/api/attendance/period HTTP/1.1" 499 ...
```

`499` 是 Nginx 的私有状态码：**处理完成前客户端主动断开**。不是后端 5xx，不是网关 502——是浏览器自己掐的线。这立刻把嫌疑人范围砍掉一半：服务端三兄弟（网关/门户/子系统）在"响应"这件事上都无罪，问题在请求到达之前。

再对时间线（三层日志按秒对齐）：

| 时刻 | 网关 access.log | 门户 journald | 考勤后端 journald |
|---|---|---|---|
| 16：32：04 | GET /api/attendance/period 到达，**无完成记录** | 收到请求，无完成日志 | 全程零请求 |
| 16：32：11 | 同请求 499（浏览器放弃）；同秒另一页面请求也 499 | —— | —— |
| 16：32：11–23 | **门户 12 秒没完成任何请求** | 空洞 | 空洞 |
| 16：32：23 起 | 门户 4 秒内完成该来源 36 个请求（恢复） | 恢复 | 毫秒级响应 |

两条关键读数：① **两个不同页面的请求同一秒一起被放弃**——堵的不是某个接口，是共享的入口；② 16：32：11~23 门户 12 秒"空洞"后突然一次性吐出 36 个请求——像是闸门打开，积压的请求一起涌进来。这个形状非常像"排队后放行"，不像"慢查询后完成"。

### 第二步：嫌疑人一——带宽，用监控排除

服务器在小水管上，第一嫌疑是带宽。查监控：峰值 1.87 Mbps；请求都是几十 KB 的 JSON。排除。

顺带记录一条弯路：当时怀疑网关 gzip 对代理响应不生效（JS 裸传导致慢），后来 curl 实测响应头，`Content-Encoding: gzip` 全部在——`gzip_proxied` 只管带 `Via` 头的场景，网关站点配置的 `gzip_types` 早已覆盖 JS/JSON。**实测推翻猜测，nginx 一个字没改**。教训前置：怀疑配置前，先 `curl -sI` 看实际响应头，五秒钟的事。

### 第三步：数连接——发现池子被吃光

F12 打开 Network 面板数连接：通知 SSE 1 条（本页）+ 会议室事件 SSE 1 条 + 前一个页签的通知 SSE 1 条 + ……同一个源下 4~5 条常驻长连接。HTTP/1.1 下浏览器对同源只开 6 条连接，**剩余 1~2 个位置跑全部普通请求**。考勤页一次加载要发页面 + 3 个数据接口，排队就排疯了。

对照实验（土办法但一锤定音）：

- 关掉多余页签只留一个 → 刷新，秒开
- 逐个加开页签 → 第四个页签开始，新页签必卡 50s+
- **连接数和卡顿的相关性 100%**

到这里第一颗雷定性。但注意 16：32：11~23 那个"12 秒空洞后恢复"的形状还没解释——它为第二颗雷埋了伏笔。

### 第四步：第二颗雷——写操作触发全量预热抢 GIL

SSE 修到一半（详见下节），又抓到新现象：有人在会议室页建了三条预约，几分钟后打开部门审计页，卡 30 秒。这次连接池没满——F12 里普通请求正常发出去了，是**门户进程自己不动了**。

看门户 journald，发现每次任何子系统有写操作（建预约、考勤导入、甚至每次 SSO 登录），日志都出现一行：

```
[cache-warmer] generation bumped → warming 26 groups, est 45~125s
```

这个门户对审计数据做了进程内聚合缓存，失效机制设计成：**任何不在白名单里的 POST/PUT/DELETE 都让缓存翻一代（generation+1），后台线程对全部 26 个组的聚合指标全量重算**——单轮 45~125 秒 CPU 密集计算。而这个门户是单进程 Python：**重算线程和用户请求抢同一个 GIL**。等价于办事窗口只有一个办事员，每来一张表格他就跑去做一个 60 秒的大报表，窗口前排队的全部干等。

实测复现很直接：用户当天建 3 条测试预约，日志里 17：16 起连环出现三轮 30.7s 的预热。

最冤的是：会议室预约、考勤导入、请假单写入——这些子系统的数据和**审计聚合缓存根本无关**（审计缓存的数据源是禅道任务/工时，不是预约记录）。它们触发重算纯属误伤：写操作失效清单只排除了审计自己的写路径，其他子系统的写路径全被"宁可错杀"地算了进去。而这颗雷之所以一直没爆，是因为预热是后台线程，平时顶多页面钝一下；等 SSE 把连接问题推着大家多开页签、写操作频率上来，它就浮出水面了。

还有个加速因素值得记：这个门户进程常驻内存大（上个生产进程 3 天峰值 3.7GB）。大内存 Python 进程 + 高频创建/销毁对象 → GC 暂停时间变长，这解释了"12 秒整段停摆"里 GIL 之外的那部分（未完全定案，如实记录：16：32：23 恢复后简单请求在预热期间并不变慢，单用预热解释不了整段停摆，GC 停顿是两个候选解释之一，没有实锤到具体哪一次 GC）。

## 三、可照抄的修复

### 修复一：SSE 多页签共享（BroadcastChannel 选主）

思路：同一个浏览器里，同一环境的所有页签**只保留一条 SSE**。页签之间用 BroadcastChannel 开小会：选一个"主"页签真连 SSE，收到事件广播给所有"从"页签。

完整实现（生产版骨架，三处翻车修复都在）：

```js
// notifications.js 顶部 — 全局共享器
window.SSEShare = (() => {
  // 频道名必须带环境标识(dev/test/prod)，否则不同环境的页签会互相广播
  const ch = new BroadcastChannel('sse-share-' + window.__ENV__);
  const myId = Math.random().toString(36).slice(2);   // 随机 ID 用于撞车仲裁
  let master = false, masterId = null, lastHB = 0, es = null, hbTimer = null;

  function join(url, eventName, handler) {
    ch.onmessage = (e) => {
      const d = e.data;
      switch (d.type) {
        case 'hello':                       // 新页签报到
          if (master) ch.postMessage({ type: 'hb', id: myId });  // 声明主权
          break;
        case 'claim':                       // 有人宣布当主
          // 🔴 撞车仲裁：ID 小者胜。claim 和 hb 都参与裁定
          if (master && d.id < myId) downgrade();
          else if (!master && d.id > myId) ch.postMessage({ type: 'hb', id: myId });
          break;
        case 'hb':                          // 心跳
          lastHB = Date.now(); masterId = d.id;
          if (master && d.id !== myId && d.id < myId) downgrade();  // 双主仲裁
          break;
        case 'event':                       // 主页签广播的事件
          if (!master) handler(d.payload);
          break;
        case 'bye':                         // 主页签要关了
          if (d.id === masterId || master) electSoon();
          break;
      }
    };
    ch.postMessage({ type: 'hello', id: myId });
    // 400ms 内没收到任何主的应答 → 自己当主
    setTimeout(() => { if (!lastHB) becomeMaster(); }, 400);
    // 从页签看门狗：12s 没心跳 → 主死了，接管
    setInterval(() => {
      if (!master && lastHB && Date.now() - lastHB > 12000) becomeMaster();
    }, 1500);
  }

  function becomeMaster() {
    master = true; lastHB = Date.now();
    es = new EventSource(url);
    es.addEventListener(eventName, (e) => {
      handler(e);                                        // 自己也处理
      ch.postMessage({ type: 'event', payload: e.data }); // 广播给从页签
    });
    hbTimer = setInterval(() => {
      if (master) ch.postMessage({ type: 'hb', id: myId });
    }, 5000);
    addEventListener('pagehide', () => {                // 关页前喊一声
      ch.postMessage({ type: 'bye', id: myId });
      if (es) es.close();
    });
  }
  function downgrade() { master = false; if (es) es.close(); es = null; }
  function electSoon() { setTimeout(() => { if (!master && !lastHB) becomeMaster(); },
                                     150 + Math.random() * 350); }  // 随机延迟防惊群
  return { join };
})();
```

三处翻车，每处都值得单独记：

**翻车一：撞车仲裁只裁了 claim，没裁心跳。** 第一版只仲裁"谁宣布当主"（claim 消息）。两个页签同时 400ms 超时、同时 claim、同时收到对方的 claim——按"ID 小者胜"各自判断，理论上能收敛。但实测出现过双主并存：因为一个先当选的主发出心跳 `hb`，后到的页签只把 `hb` 当普通心跳记下，**没拿它参与"我该不该让位"的裁定**。结果两个主各自开一条 EventSource，白共享了。修复：**任何主类消息（claim/hb）都参与 ID 仲裁**——收到 ID 比自己小的主的消息，无条件让位降级。

**翻车二：主页签被强杀来不及喊 bye。** 正常关闭走 `pagehide` 能广播 bye，但任务管理器杀进程/浏览器崩溃时 bye 发不出去，从页签会永远等一个不会来的心跳。修复：从页签看门狗——12 秒没心跳自动升级当主。另外多个从页签同时升级会瞬间开多条连接，用 150~350ms 随机延迟错峰。

**翻车三：依赖顺序。** 共享器必须在业务脚本**之前**引入，否则 `window.SSEShare` 不存在整页报错。老浏览器没有 BroadcastChannel 直接退回每页一条（`typeof BroadcastChannel === 'undefined'` 分支），不炸。

上线后的验证口径（要写清楚，不然没法回归）：**已开着的旧页签还持着旧 JS 的连接，必须 F5 重开**才吃到共享组件；F12 Network 里同环境全浏览器只应看到 1 条 `notifications/stream` + 会议室页 1 条 `meeting/events`。修完实测：5 页签并发时新请求即时响应，连接池还出 4~5 个位置。

会议室事件流用同一套共享器接入（`SSEShare.join(meetingEventsUrl, 'change', handler)`），一处基建两处受益。

### 修复二：写操作预热白名单（治理第二颗雷）

```python
# server.py — 写操作→缓存失效的入口
# 这些前缀的写操作与审计聚合缓存的数据源无关，翻代纯属误伤
_WARM_EXEMPT_PREFIXES = (
    '/api/meeting/', '/api/vehicle/', '/api/leave/',
    '/api/attendance/', '/api/invoice/', '/api/qualification/',
    '/api/notifications/',
)

def _group_cache_invalidate_on_write(method, path):
    if method in ('GET', 'HEAD', 'OPTIONS'):
        return
    if path.startswith(_WARM_EXEMPT_PREFIXES):
        return                        # 不翻代；数据一致性由各路由的定向逐出保证
    _bump_cache_generation()          # 审计自己的写：翻代 + 后台全量重算
```

两条配套原则（这次事故的直接产物）：

1. **失效粒度必须匹配影响面**。定级这类"只影响一个组"的写操作，本来就有定向逐出（只清那一个组的缓存，秒级重建）——它同时又被计入"全量翻代"清单，两套失效机制并存，重的那套成了事故源。加新失效机制前先查已有的。
2. **白名单方向要反过来**。不是"排除已知无关的"，而是"只有确认相关的才触发"。审计聚合的数据源是禅道任务——那就只让禅道同步和定级写入触发翻代。宁可漏杀（漏杀的后果只是缓存多算一次），不可错杀（错杀的代价是每次会议室预约全员页面卡 30 秒）。

实测验证：会议室建预约（触发修复前必现 30s 预热）后 50 秒观察窗口，`cache-warmer` 零输出。

### 修复三：顺手合并重复请求

页面有三处各自发 `/api/me`（页内用户名填充、excel-plan.js 取角色、nav-perm.js 取权限），三个页签就是 9 个请求。单次会话内的共享 promise：

```js
window.__ME_P = window.__ME_P || fetch('/api/me').then(r => r.json());
// 三处全部 await window.__ME_P；响应对象只读不改，共享安全
```

省 2/3 的 `/api/me` 请求——请求少了，对连接池的争抢也少。

## 四、复盘

**方法论沉淀（可迁移）：**

1. **三层日志按秒对齐**是内网系统排障的第一动作：网关 access.log（完成状态）→ 门户 journald（收到没）→ 子系统 journald（处理没）。两头一对，堵点在哪一跳立刻现形，比任何猜测都快。
2. **499 ≠ 服务端错误**。它是"客户端放弃"的记录——服务端 1ms 返回和"浏览器 60 秒没发出请求"可以同时为真。看到 499 第一反应应该是"往客户端方向查"，而不是查服务端。
3. **"后端很闲但页面很卡"的三查顺序**：先数连接（浏览器侧规则），再看线程（GIL/预热这类进程内争抢），最后才怀疑网络。前两者的诊断成本远低于第三者。
4. **修复顺序影响归因**：这次先修连接池、后修预热是运气好——如果反过来，连接池的实验数据（"开第 4 个页签必卡"）会被预热的偶发性污染，根因会难找得多。多因故障要先固定一个变量再修下一个。

**通用结论：**HTTP/1.1 的 6 连接上限平时无感，因为普通请求毫进毫出；但 SSE/WebSocket 这类**常驻连接会把它吃成死资源**。三个出路按成本排序：上 HTTP/2（多路复用，彻底解决，但要动网关和上游）、减连接数量（能合并的 SSE 合并）、应用层共享（本文方案，纯前端零后端改动）。内网系统动协议成本高，选了第三条。

留一句给后来者：给系统加"实时推送"之前，先把每个页面会开几条长连接数一遍——乘上页签数，再和 6 比一比。
