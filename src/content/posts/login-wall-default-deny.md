---
title: "从默认放行到默认拒绝：一次登录墙与授权体系的收口复盘"
published: 2026-11-27
description: "功能测试全绿的系统，175 条路由里 20 条在登录墙外、发票后端可被伪造身份头直读、授权只控制卡片显隐。三层责任拆解 + Nginx auth_request 与 Flask before_request 的完整配置 + 未登录全路由扫描脚本，一次收口"
tags: [Web安全, 登录鉴权, Nginx, auth_request, Flask, 权限设计, before_request]
category: 软件设计
draft: false
---

## 一、问题是怎么长出来的

一个多子系统的内部管理门户（Flask 单体门户 + Nginx 网关 + 若干独立后端），跑了数月无人质疑。直到一次发版后的冒烟测试，我在未登录状态下顺手敲了一下说明书的网址——**页面直接打开了**，连登录页都不弹。

顺着这条线做了一次全量审计，用"不登录逐条访问"的脚本扫完整个门户，挖出三个层次的问题（数字都是实测，不是估计）：

- **门户全局门卫是黑名单思维**：`@app.before_request` 的 `_gate()` 默认放行，只点名保护 9 个页面和 `/api/` 前缀。全站 **175 条路由里 20 条在闸外**——10 份说明书、`/static/` 下全部 28 个页面文件、系统选择页、9 个 JS 脚本，不登录全部可取
- **两个独立后端有网关直达入口**：发票系统（独立 FastAPI，8083）的鉴权方式是信任门户代理注入的身份请求头；但网关同时留着绕过门户直达它的路由。实测：不带头访问 401，**自己伪造一个 `X-Uploader` 身份头，200，返回了 1 条真实发票记录**（金额/公司/文件路径字段齐全）。文件服务（8080）更彻底：零鉴权，`/fileserver/` 能列出并下载整个资质库目录
- **授权只管前端显隐**：`granted_systems()`（"谁开通了哪个子系统"的查询）全站只有 `/api/me` 一个调用点，用途是选择页卡片显隐。生产环境早把请假系统授权关到只剩 CEO 一人，但任何员工拿网址直接访问 `/leave`，照常进出

先把责任模型摆出来——三层各自都"有理由"，但叠起来就是筛子：

```
前端(隐藏按钮/隐藏卡片)  ← 只影响 UI，可被完全绕过
     ↓ 绕过方式：直接敲网址
网关(Nginx 路由)          ← 管端口暴露与入口封堵，看不懂业务规则
     ↓ 绕过方式：伪造身份头直达后端
后端(路由执法)            ← 本应是主防线，但 175 条路由只有部分点名保护
```

一句话本质：**把"用户看不到入口"当成了"用户进不来"。每层单独看都是合理取舍，但安全是攻击者视角的属性——它由链条上最弱的一环决定。**

## 二、溯源：怎么把三个问题逐层钉死的

### 2.1 先写扫描工具，让"裸奔"变成可数的数字

不写工具的话，"有没有漏洞"全靠拍脑袋。两个脚本：

```python
# probe_public.py — 不登录，从网关侧逐条访问全部路由
# 断言：页面应 302 → 登录页；接口/资源应 401
import requests
BASE = 'http://gateway:5002/zentao-audit'
for path in ALL_PAGE_AND_API_PATHS:          # 从 app.url_map 提取 + 静态文件枚举
    r = requests.get(BASE + path, allow_redirects=False)
    status = r.status_code
    flag = '页面' if is_page(path) else '接口'
    expect = 302 if is_page(path) else 401
    print(f"{'✗' if status != expect else '✓'} {flag} {path} → {status}")
```

```
开发环境旧代码实测：20 条"不登录就能打开"（15 条完全无校验 + 5 条部分）
修复后同脚本：103 条读取类路由零问题
```

数字摆出来，就不用争论"严不严重"了。

### 2.2 验证"前端显隐防不住"：一条 URL 的事

生产环境请假系统授权已关到只剩 CEO。普通员工登录 → 选择页看不到请假卡片（`/api/me` 里 `granted_systems` 不含 `leave` → 前端不渲染该卡片）。

但直接访问 `https://门户/leave`：

```
HTTP/1.1 200 OK        ← 页面正常渲染，表单正常提交
```

原因链：`granted_systems()` 的调用点全站仅一处（`/api/me`，管卡片显隐）；`/leave` 页面路由没有查它，`/api/leave/*` 接口也没有查它。"没开通的人不能用"这条业务规则，在服务端不存在任何执法点。

### 2.3 验证"伪造身份头"：反代信任模型的崩塌

发票后端不认 Cookie，认请求头（设计注释原文：*前端不可伪造*）——这句话**在它的预设里是对的**：门户代理转发时注入 `X-Uploader`，浏览器 JS 确实无法替用户伪造。但它预设了"所有请求都经过门户代理"。而网关配置里有这么一条：

```nginx
# 网关上留着的直达规则（历史遗留）
location /invoice/ { proxy_pass http://127.0.0.1:8083/; }
```

于是从外部构造（只发 GET，不碰任何写操作，不打印返回内容——排障纪律）：

```bash
$ curl -s -o /dev/null -w "%{http_code}" https://网关/invoice/api/invoices
401                                          # 不带头：拒绝，看似安全
$ curl -s -H "X-Uploader: 某真实账号" -o /dev/null -w "%{http_code}" https://网关/invoice/api/invoices
200                                          # 带伪造头：放行
```

**鉴权模型完整崩塌**：后端把"门户会替我把好关"写进了信任假设，而网关的另一条路由把这个假设打穿了。角色是按请求头里的账号名查的——填管理员账号名，理论上就是管理员视角。这类问题的共性：**反向代理注入身份头的方案，安全性完全依赖"没有绕过代理的路径"这个前提；网关每加一条直达规则，都是在给这个前提拆墙。**

### 2.4 盘点生产授权现状，确认执法不会误伤

收口前先看数据：生产 121 个在职账号中，考勤 4 人、车辆 4 人、发票 3 人、AI 办公 3 人、资质库 2 人、请假 2 人有授权。也就是说**执法上线后大部分系统对大部分人是关的**——这正好符合"开通哪个看哪个"的业务预期，但必须先和授权数据owner对齐，不然上线当天就是"全员进不去"的故障。

## 三、可照抄的收口方案

### 第零步：止血——网关层封掉裸奔入口

后端代码要走发版流程，网关配置可以立刻上。三件事：

**① 关闭两个零鉴权后端的直达路由**（保留 `/api/status` 健康检查公开）：

```nginx
# 发票直达入口：关闭（原 location /invoice/ → 8083）
location /invoice/ { return 503; }          # 503 带提示语，不暴露细节
# 文件服务：同理 503；/health 类真探活接口走内部网段
```

**② 给自己不鉴权的独立服务（AI 办公，8085）挂 Nginx 原生登录校验**：

```nginx
# 8 条 AI 办公接口规则统一挂 auth_request
location ~ ^/ai-office/api/(weekly|image|diagram|bid|query|doc-modify|feasibility|design)/ {
    auth_request /_aioffice_api_auth;
    proxy_pass http://127.0.0.1:8085;
}

# 子请求：拿原请求的 Cookie 去门户问"这个人登录了吗"
location = /_aioffice_api_auth {
    internal;                                    # 只允许内部子请求，外部直打 404
    proxy_pass http://127.0.0.1:8088/api/me;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header X-Original-URI $request_uri;
}
```

未登录访问这些接口 → 401 JSON，与门户自己的口径一致。

**③ 两个真实的运维坑，单独记录：**

**坑一：`auth_request` 的参数不吃变量。** 第一版写成 `auth_request $auth_target;` 想按环境切换校验目标——Nginx 把变量名当成了**字面路径**去发起子请求。上线后约 40 秒内这 8 条接口全部 500：

```
2026/11/26 11:28:50 [error] 3132#3132: *8 auth request unexpected status: 500 ...
```

万幸是深夜上线，日志核实只有自己的验证请求撞上，无真实用户。立即回退，改在**临时实例**（18088 端口、独立配置文件）上把写法验通，再上生产。教训两条：`nginx -t` 只查语法不查语义，`auth_request` 的路径参数必须写字面量；**网关逻辑改动必须先起临时 nginx 实例实测**，语法检查过了不等于行为对了。

**坑二：`nginx -t | tail && nginx -s reload` 的管道会吞失败。** `nginx` 不在 PATH，命令报 `command not found`——但管道让整条命令退出码变成 0，**校验根本没跑就 reload 了**。这次万幸配置本身合法。铁律：

```bash
/usr/sbin/nginx -t && /usr/sbin/nginx -s reload     # 全路径，分开判断，不接管道
```

### 第二步：后端标准件——黑名单思维翻转成白名单

Flask 的话就是一个 `before_request` 钩子。核心是三段逻辑：**默认拒绝 → 登录执法 → 授权执法**。

```python
# backend/server.py
import re
from flask import request, redirect, jsonify

# ── 白名单：只有这几条不需要登录 ──────────────────────
# 登录页、登录/登出接口、两个自带密钥鉴权的内部回调（考勤↔请假联动）
_PUBLIC_PATHS = frozenset({
    '/', '/login', '/api/login', '/api/logout',
    '/api/sso_verify', '/api/leave/fact-summary',
})

# ── 系统授权映射：子系统 key → (页面路径, API 前缀) ──
_SYSTEM_ROUTES = {
    'attendance':  ('/attendance',  ('/api/attendance/',)),
    'vehicle':     ('/vehicle',     ('/api/vehicle/',)),
    'leave':       ('/leave',       ('/api/leave/',)),
    'invoice':     ('/invoice',    ('/api/invoice/',)),
    'qualification':('/qualification', ('/api/qualification/',)),
    'meeting':     ('/meeting',    ('/api/meeting/',)),
    'ai-office':   ('/ai-office',  ()),
    'manual':      ('/manual',     ('/api/manual',)),   # 说明书跟所属系统权限走
}

@app.before_request
def _gate():
    if app.config['TESTING'] or request.method == 'OPTIONS':   # 预检不拦，夜间任务走 TESTING
        return None
    path = request.path
    if path != '/' and path in _PUBLIC_PATHS:
        return None
    account = verify_session()                      # ── 第一执法：登录 ──
    if not account:
        if path.startswith('/api/'):
            return jsonify({'error': 'unauthorized'}), 401
        return redirect(_login_redirect_url(path))          # 带 ?next= 回跳
    # ── 第二执法：系统授权 ──
    reason = _access_denied_reason(account, path)   # 命中 _SYSTEM_ROUTES 且未开通
    if reason:
        if path.startswith('/api/'):
            return jsonify({'error': reason, 'system': sys_key}), 403
        return denied_page(reason), 403             # "尚未开通「XX系统」"提示页
    return None

def _login_redirect_url(path):
    prefix = request.headers.get('X-Forwarded-Prefix', '')   # 网关子路径部署
    return f'{prefix}/login?next={quote(path)}'
```

**翻转的关键收益：新路由默认在墙内。** 旧模式下每加一个页面都是一次"忘了挂校验"的机会；新模式下忘了 = 被拦（安全方向的失败），开放才需要显式动作——需要显式做的事，才会在 code review 里被看见。

配套三个必须处理的细节：

**① 登录校验散落 30 处、12 种写法——不删但封冻。** 旧代码里 `verify_session` 被每个处理函数自己抄了一遍，变量名有 `acc/actor/account/_acc` 四种、跳转写法三种。**不必急着删**：它们还兼职"把当前账号取出来给业务用"，且夜间冻结任务靠 TESTING 模式绕闸直调接口。规矩改为：**执法只认 `_gate` 一处；旧代码保留但不再新增；新代码禁止手写。**

**② `/static/` 里的页面文件也进墙。** 单体 Flask 的 `backend/static/` 下混着 28 个 HTML 页面文件——它们能看到界面结构和业务字段名，属于敏感内容。决策：全部进登录墙（`/static/<path>` 不在白名单）；登录页自己的 CSS/JS 按路径精确放行。`Vary: User-Agent` 这类响应头按需加，先不过度设计。

**③ 授权提示要区分"没登录"和"没开通"。** 401 跳登录页（你可能还没登录），403 渲染"尚未开通"页（你登录了但没这个系统的权限）——两种失败用户看到不同的下一步指引，客服工单量完全不同。

### 第三步：让"没权限进不来"变成可回归的断言

**单测：桩掉业务，扫全路由 × 全方法**：

```python
# tests/test_login_wall.py（骨架）
def test_no_route_reachable_without_login(monkeypatch):
    for rule in app.url_map.iter_rules():
        if rule.endpoint == 'static': continue
        # 把每个视图函数换成桩，返回固定标记
        monkeypatch.setattr(app.view_functions[rule.endpoint],
                            lambda *a, **k: 'REACHED')
        for method in (rule.methods - {'HEAD', 'OPTIONS'}):
            client = app.test_client()
            rv = client.open(rule.rule, method=method)
            assert 'REACHED' not in rv.get_data(as_text=True), \
                f'未登录到达了 {method} {rule.rule}'
```

**上线检查脚本**（部署后跑，不依赖测试桩）：

```
✓ 页面 /attendance            302 → /login?next=/attendance
✓ 接口 /api/attendance/period  401 {"error":"unauthorized"}
✗（修复前）页面 /manual/vehicle  200 ← 说明书裸奔，就是被这个脚本抓的第一批
```

**授权执法用例**（真实账号 + 临时摘授权）：

```
1. zhaopz 登录 → 临时移除资质库授权
2. GET /qualification       → 403 页面，含「尚未开通"资质库系统"」
3. GET /api/qualification/list → 403 JSON
4. GET /manual/qualification  → 403（说明书跟权限）
5. 恢复授权 → 其余 12 个已开通页面/接口全部正常
```

数字对比：**同一脚本，生产旧代码报 15 处裸奔，新代码 103 条路由零问题。**

## 四、复盘

### 为什么几个月没人发现

所有历史验证都在回答"正常人能不能用"，没有一个用例回答"不正常的人能不能用"。功能测试天然站在用户视角；而安全是攻击者视角——它要求你把自己的系统当成对手，挨个入口问"我绕过你行不行"。这次的三个洞，每一个都有一条具体的绕过路径，而每条路径的"功能测试"都是绿的。

### 三条可以直接带走的

1. **黑名单永远追不上新增，白名单才是稳态。**"默认放行 + 点名保护"里，每个新功能都是一次遗忘的机会；"默认全拦 + 点名放行"里，新功能自动受保护，开放才需要显式动作。这个原则同时适用于登录墙、防火墙、CORS、Feature Flag。
2. **授权必须执法，否则只是装饰。** 检查你们代码里权限查询的调用点分布：只出现在渲染层 = 它只负责"藏按钮"；服务端没有任何对它的判断 = 门上没锁。判断标准粗暴但有效——**把权限数据清空后系统还能不能用？能用的，授权就没执法。**
3. **反代注入身份头，前提是封死所有绕过代理的路径。** 这类方案的信任模型里写着一个隐藏前提，而网关的每条直达规则都在拆这个前提。审计方法：对每个"后端信任注入头"的服务，grep 网关配置里所有指向它的 `proxy_pass`，逐条问"这条路径上谁来验身份"。

### 过渡期现实

收口不是一次改完的：30 处手写校验留给后续迭代清；AI 办公的授权执法（网关校验目标从"登录了吗"换到"开通了吗"）要等门户接口进生产后切；网关上还有历史遗留的死路由等确认后清。安全收口的真实节奏是**止血 → 标准件 → 执法 → 清理**四步走，一步到位只存在于演示里。
