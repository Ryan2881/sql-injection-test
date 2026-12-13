---
name: sql-injection-test
description: 授权 Web/API 安全测试中的 SQL 注入手工测试方法论。当用户要求测试 SQL 注入、验证注入点、判断注入类型（UNION/报错/布尔盲注/时间盲注/OOB）、测试登录认证绕过或过滤/编码/关键字绕过、做 SRC/CTF 注入验证与影响分析时使用。覆盖 URL/表单/JSON/Cookie/Header 注入点发现、True/False 行为差异探测、MySQL/MSSQL/PostgreSQL/Oracle 语法差异 payload、最小化数据证据、风险评级与参数化修复建议。仅限自有系统、靶场、CTF 或明确授权目标；不用于未授权扫描。
---

# SQL 注入手工测试

核心原则：**先确认行为差异，再扩大影响证明**。流程：注入点枚举 → 基线 → 差异探测 → 类型判定 → 最小影响证明 → 报告。每一步结论都对照基线响应，不凭单个 payload 的异常下结论。

## 授权与证据红线（先于一切动作）

1. 发送任何 payload 前确认目标属于：用户自有系统 / 本地或内部靶场 / CTF 题目 / 有书面授权（渗透测试合同、SRC 范围）的目标。用户未说明授权来源时先问一句，确认后再继续。无授权线索的公网目标不做批量探测。
2. 生产系统只读验证：只用 SELECT 类 payload。禁止 INSERT/UPDATE/DELETE/DROP、堆叠写操作、`INTO OUTFILE`、`load_file`、`xp_cmdshell`、`COPY TO PROGRAM` 等文件/命令执行类（靶场/CTF 且单独确认除外）。
3. 时间盲注延迟 ≤3-5 秒、单点 ≤3 次采样；禁止 BENCHMARK 大循环、笛卡尔积重查询、长睡眠等资源密集型 payload。
4. 数据提取 `LIMIT 1-3`，命中即停，禁止全表导出。真实用户数据只取最小证据：优先 `version()`/当前用户/库名等非敏感指纹；必须证明可读业务数据时，只用测试账号自己的数据，或取长度/哈希前缀，报告打码。
5. OOB 外带通道默认禁用，需单独确认（仅限授权且目标不出网、其他通道失效的场景）。
6. 控制速率（默认 ≤5 req/s）。每个结论保存请求/响应对，可复现。

## 阶段一：注入点枚举与基线

位置清单（逐个检查，不止 URL 参数）：
- URL query、REST 路径段（`/product/<id>`）
- POST 表单、JSON/XML body 字段（含嵌套字段）
- 搜索框、列表过滤、排序/分页参数（`sort`、`order`、`orderBy`、`limit`）
- Cookie（`lang=`、`tracking=` 等业务 Cookie）
- Header（`X-Forwarded-For`、`Referer`、`User-Agent`、`Accept-Language` 及自定义头）
- 二次注入点：注册/昵称/地址等先存储、后在别处拼接查询的字段

参数名启发：`id uid pid cat category keyword q search query sort order filter name user email status type year date`。

值形态决定闭合策略：纯数字 → 可能无引号包裹，先测数字型；字符串 → 单/双引号闭合；JSON 内 → 注意 JSON 转义层（`\"`）；base64/编码值 → 解码理解后，payload 同样编码发送。

记录基线：正常请求的状态码、响应长度、关键内容标记（如商品名/行数）、响应时间（取 3 次中位数）。后续所有判定对照基线。

功能优先级：搜索/详情/列表过滤（回显直接）→ 登录（认证绕过价值高）→ 后台查询 → Cookie/Header（常被遗漏）。

## 阶段二：行为差异探测（确认输入进入查询）

按成本从低到高，命中即停：

1. **语法扰动**：参数值后加 `'`、`"`、`` ` ``、`)`、`')`。观察 500、SQL 错误文本、长度/内容变化。
2. **注释恢复**：`' -- -`、`'#`、`') -- -` 等使响应回到基线 → 强信号（扰动破坏语法、注释修复语法）。
3. **算术等价**（数字型）：`id=2-1` 与 `id=1` 响应一致 → 输入被当 SQL 表达式求值。
4. **布尔差分**：`AND 1=1` vs `AND 1=2`（字符型用 `' AND '1'='1` vs `' AND '1'='2`，注意闭合）。True=基线、False=空/不同，且可互换复现 → boolean-based 成立。
5. **时间延迟**：按 DBMS 选条件延迟函数（见 references/dbms-payloads.md）。延迟生效且与条件相关 → time-based。
6. **报错触发**：详细 SQL 错误直接给出 DBMS 指纹与查询片段 → 报错注入路线。

路线选择表：

| 观察到的行为 | 判定与下一步 |
|---|---|
| 引号触发 SQL 错误，注释后恢复基线 | 确认注入；按错误文本定 DBMS；有回显走 UNION，无回显走报错 |
| True/False 响应稳定不同 | boolean-based；先试 UNION，失败转布尔盲注 |
| 页面无差异，条件延迟稳定生效 | time-based blind |
| 错误被吞、布尔无差异、延迟有效 | time-based blind |
| 登录处 True 条件直接放行 | 认证绕过，单独记录 |
| 全部无差异 | 换闭合方式/编码/参数位置重试；仍无 → 可能已参数化或参数不进查询，如实记录 |

误报排除：WAF 拦截页（长度固定）、自定义 200 错误页、缓存（加随机无关参数破缓存）、参数被忽略、网络抖动（时间判定需 3 次采样 + 无延迟对照）。布尔差分必须同一会话、同一参数、只改条件。

## 阶段三：类型判定与验证

### UNION（有回显首选）
1. 定列数：`ORDER BY n` 二分（报错/异常即越界），或 `UNION SELECT NULL,NULL,...` 逐列递增。
2. 找显示列：把各列 NULL 换成常量（数字/字符串），观察页面回显位置。
3. 指纹提取：显示列替换为 `version()`、`database()`、当前用户（按 DBMS 语法，见参考）。
4. 注意：前后查询列数/类型需兼容；原查询需返回空（`id=-1` 或 False 条件）才能看到 UNION 行。

### 报错注入（有详细错误、无数据回显）
按 DBMS 选函数：MySQL `extractvalue`/`updatexml`；MSSQL/PG `CAST(... AS INT)`；Oracle `UTL_INADDR`/`CTXSYS`。payload 见 references/dbms-payloads.md。单条错误只带一个指纹字段。

### 布尔盲注（无回显无报错，True/False 可区分）
`SUBSTR`+`ASCII` 二分逐字符。只取指纹字段（版本/库名/当前用户），不逐字符拖业务数据。

### 时间盲注（只有延迟可区分）
条件延迟：MySQL `IF`、MSSQL `IF...WAITFOR`、PG `CASE WHEN...pg_sleep`、Oracle `DBMS_LOCK.SLEEP`（需权限）。每字符 3 次采样取一致结果；先用"条件真睡/条件假不睡"验证通道可靠，再提数据。

### 堆叠查询
MSSQL/PG 默认支持、MySQL 视驱动。仅靶场/CTF 验证；生产不测写操作，只在报告中注明"堆叠可行→理论可写"。

### OOB 外带
默认禁用。授权且目标不出网、其他通道全部失效时，单独确认后用 DNS 通道（MySQL `load_file` UNC、MSSQL `xp_dirtree`、Oracle `UTL_HTTP`/`UTL_INADDR`）。只外带指纹，不外带业务数据。

### 认证绕过
登录框用户名/密码分别测：`' OR '1'='1' -- -`、`admin' -- -`、`' OR 1=1 LIMIT 1 -- -` 及变体（见 references/bypass.md）。注意失效场景：密码先哈希再比对、ORM 参数化、多结果集拒绝登录。绕过成功只证明"可登录"，不进一步操作账户。

## 阶段四：最小影响证明

证明层级（逐级，命中即停）：
1. `version()` / DBMS 指纹
2. 当前数据库用户、当前库名
3. 表名一个（`information_schema` 等，`LIMIT 1`）
4. 业务数据可读性：仅测试账号自己的记录，或真实数据的长度/哈希前缀

权限边界：查当前用户权限标志（MySQL FILE 权限、MSSQL sysadmin 角色、PG superuser、Oracle DBA），只报告"具备该权限→理论影响"，不实际利用。

报告中严格区分"已验证"与"理论可行"。

## 阶段五：报告

按 assets/report-template.md 输出：注入点、数据库指纹、注入类型、复现请求（curl/Burp）、最小化证据（打码）、风险等级、修复建议。

风险评级参考：
- 严重：认证绕过、可读写真实业务数据、堆叠可写（已验证）
- 高危：可提取任意数据（UNION/报错/高效盲注已验证到表级）
- 中危：仅指纹提取、低速时间盲注
- 低危：仅 SQL 错误信息泄露

修复建议按上下文给（详见模板）：拼接→参数化查询；ORM→安全用法（MyBatis `#{}` 等）；排序/表名→白名单映射；权限→最小权限；报错→统一错误处理。

## Resources

- `references/dbms-payloads.md`：MySQL/MSSQL/PostgreSQL/Oracle 探测、指纹、UNION、报错、盲注、时间 payload 与系统表速查。
- `references/bypass.md`：认证绕过模式、过滤/编码/关键字/WAF 绕过、二次注入。
- `assets/report-template.md`：报告模板与分场景修复建议。
