---
name: mq-open-api
description: 使用民强、德强/永强经营数据开放 API（最高权限只读审计接口，v2.6.0）查询生产、销售、库存、工资、工资结算表（固定/其他/全厂）、出菇房/数据监控（含菌包状态/生长天数/历史采菇日期）、主数据、原始表、操作/改动留痕，并做对账与审计。Use when 需要通过 https://mqswjs.cn/open-api/v1 或 https://mqswjs.cn/dq-open-api/v1 查数、对账、核查历史库存、查工资明细/工资结算表、查改前改后日志，或判断数据口径/限制/数据质量风险时。只读，不用于修改业务数据。
---

# 民强 / 德强·永强 经营数据开放 API（审计版 v2.6.0）

> 面向后续使用该 API 的 AI。**先读本文再调用**，尤其是「口径与常见陷阱」。
> API 是只读的（只有 GET）；任何写操作、改库、改配置都不属于本 skill 范围。
> 本文为 GitHub 公开脱敏版，只含 API 使用规范，**不包含任何 API Key、密码或人员/工资明细**；实际查数仍需向管理员申请对应厂区的 API Key 并按其权限只读调用。
> **v2.6.0 更新（2026-12-31，t1420，德强/永强实例）**：永强车间日报 `/raw/yq-daily-reports` 响应默认附带 `field_labels` 中文字段字典（仅本次查询涉及 report_key；每条含 label/unit/standard/note；老 3 表扁平键、新 4 表数组叶子路径如 `rows[].pdate`、`machines[].rows[].weight`、`cabinets[].pressure`；unit/standard 缺失为 null，不得猜测）；`/catalog/definitions` 的 `yq_daily_reports` 升级 1.2.0；`/catalog/tables/yq_daily_reports` 列说明补全。民强实例无该表，API 版本保持 2.5.0。德强/永强使用前确认 `/meta.api_version >= 2.6.0`。
> **v2.5.0 更新（2026-12-26，t1403）**：新增 `GET /wages/settlement`（工资结算表：固定工资结算表/其他工资结算单/全厂合并），返回与 WMS 工资结算单一致的 5000 封顶拆分、应发/实发取整与倒拆分项、其他工资（班组计件/计时+包装+菇片+奖惩登记）及逐条明细（`details=1`），并带口径 `rules`/`checks`/`warnings`；德强/永强必须指定 `factory=DQ|YQ`。使用前请确认 `/meta.api_version >= 2.5.0`。
> **v2.4.0 更新（2026-12-26，t1401）**：①`/grow-room/production`（v3）与 `/grow-room/rooms.bag_info`（v2）新增出菇房菌包信息：`has_bags`/`bag_status`（有菌包/无菌包空房/未知）、`growth_days`（已生长天数=当天−入库日）、`harvest_dates`（历史采菇日期，合并日报 caigu 与 cycles.harvest_date），`/grow-room/overview`（v3）新增 `production.bag_summary`；②同步德强 2026-12-24 起出菇房日报自动回填生产/无菌包库（`is_unpacked_room`/`biz_tags.no_bag`），德强 `grow_room_production` 不再为空；③新增 `/raw/yq-daily-reports` 读取永强车间日报（`yq_daily_reports`，培养/冷却净化/打包）；④`/raw/daily-reports` 在德强库支持 `factory=DQ` 并返回 `factory` 字段。使用前请确认 `/meta.api_version >= 2.4.0`，旧版请重新下载本 Skill。

## 0. 硬规则（违反会导致审计结论出错）

1. **不要硬编码或复述 API Key**：向用户/环境变量（如 `MQ_OPEN_API_KEY`、`DQ_OPEN_API_KEY`）获取；回答、日志、脚本、仓库中都不出现明文 Key。
2. **先区分厂区**：民强 = `minqiang_wms`；德强/永强 = `deqiang_wms`（共库，部分表有 `factory=DQ/YQ`）。用户没说厂区时先问清或默认民强并声明；**绝不要把两厂数据混在一个合计里**。德强/永强**人员厂区以部门白名单为准**（`/meta.dept_factory_map`：后勤部=DQ、后勤部门=YQ 等），**不要按 `emp_no` 前缀分厂**（例如某员工工号前缀为 YQ、但部门为德强后勤部，应按部门白名单计入德强口径，不能按前缀归永强）。**数据监控（出菇房）**：德强/永强同名房间（如 `出菇房1`）必须带 `factory=DQ` 或 `factory=YQ`；具体房间容量以 `/grow-room/rooms` 返回的 `capacity` 字段为准，民强无容量字段。
3. **先目录后查询**：必须先用 `/meta`、`/catalog/definitions`、`/catalog/tables` 确认版本、口径、字段、留痕覆盖；同一会话内缓存，不要每次重复拉大目录。
4. **不编造、不猜**：接口无数据/字段被排除/`warnings` 非空/`audit_trail_available=false`/`table_not_available` 时如实说明；`warnings` 必须转告用户。
5. **只认数字来源**：回答必须给接口路径（或 def）、厂区、日期/区间/as_of、单位、币种口径；汇总类优先调用专用接口，不要自己用裸表拼核心指标（除非定义明确且你复算并注明）。
6. **历史 ≠ 当时页面快照**：历史工资/销售/分析是按当前表+业务日期/生效期重算；历史库存是 packages 生命周期+留痕补丁还原（见 §4.2）。
7. **敏感字段**：最高权限 Key 可读身份证/银行卡/手机号/住址等原文；只按最小必要获取，输出尽量脱敏，**`password_hash` 永不返回**（数据库/接口双层拦截）。

## 1. 接入配置

| 厂区 | Base URL | OpenAPI | 健康检查 |
|---|---|---|---|
| 民强 | `https://mqswjs.cn/open-api/v1` | `https://mqswjs.cn/open-api/openapi.json` | `https://mqswjs.cn/open-api/health` |
| 德强/永强 | `https://mqswjs.cn/dq-open-api/v1` | `https://mqswjs.cn/dq-open-api/openapi.json` | `https://mqswjs.cn/dq-open-api/health` |

- 认证：`Authorization: Bearer <API_KEY>`（兼容 `X-API-Key`）。
- 协议：仅 GET；JSON UTF-8；只读；每 Key 每分钟 600 次（429 限流）；时间均为 `Asia/Shanghai`。
- 日期：`YYYY-MM-DD`；月份：`YYYY-MM`；`from/to` 均含起止当天；`at` 精确到秒（仅日期=当日 23:59:59，且不得晚于当前时间）。
- 错误码：`400` 参数/范围错；`401` Key 缺失/无效；`403` 无 scope 或禁用字段；`404` 未知表/接口/`table_not_available`；`405` 非 GET；`429` 限流；`504` 查询超时。
- 响应统一 `{"ok":true,...}`；出错 `{"ok":false,"error":"...","message":"..."}`。

### 1.1 Skill 自身下载与一句话安装（v2.3.0 起，供其他 AI Agent 初次接入/更新；当前 v2.6.0）

- **下载地址**（需 Bearer Key，任意有效 Key 均可）：
  - 民强：`GET https://mqswjs.cn/open-api/v1/skill`
  - 德强/永强：`GET https://mqswjs.cn/dq-open-api/v1/skill`
  - 默认返回 `SKILL.md` 原文（`text/markdown; charset=utf-8`，可直接保存为 `skills/mq-open-api/SKILL.md`）；`?format=json` 返回 `name/version/md5/updated_at/skill_url/install.curl/install.one_sentence/skill_md`。
  - 别名：`/skill/SKILL.md`、`/skill/mq-open-api`、`/skill/mq-open-api/SKILL.md`（都在 `/open-api/v1` 或 `/dq-open-api/v1` 下）。
- **给 AI Agent 的一句话安装模板**（把 `<API_KEY>` 换成真实 Key，不要写进公开材料）：
  > 请先从 `https://mqswjs.cn/open-api/v1/skill` 下载并安装 mq-open-api Skill（请求头 `Authorization: Bearer <API_KEY>`，把返回的 `SKILL.md` 保存到你的 skills 目录 `mq-open-api/SKILL.md`），然后按该 Skill 使用开放 API：民强 `https://mqswjs.cn/open-api/v1`、德强/永强 `https://mqswjs.cn/dq-open-api/v1`（用对应厂区 Key，只读查数，不得编造）。
- **命令行等价**：`mkdir -p "<skills_dir>/mq-open-api" && curl -fsSL -H "Authorization: Bearer $API_KEY" "https://mqswjs.cn/open-api/v1/skill" -o "<skills_dir>/mq-open-api/SKILL.md"`。
- **无需 Key 的公开下载（仅 Skill 文档，不含 API Key）**：
  - 直接打开公开库：`https://github.com/bgrycure/mq-open-api-skill`（保存 `SKILL.md`）。
  - raw 地址（部分网络可能访问不了 raw.githubusercontent.com）：`https://raw.githubusercontent.com/bgrycure/mq-open-api-skill/main/SKILL.md`。
  - raw 不稳定时可用 GitHub 公开 Contents API（已实测无需 Key）：`curl -fsSL -H "Accept: application/vnd.github.raw" "https://api.github.com/repos/bgrycure/mq-open-api-skill/contents/SKILL.md?ref=main" -o "<skills_dir>/mq-open-api/SKILL.md"`。
  - 公开版仅用于阅读 API 规范，数据查询仍须配置对应厂区 API Key。
- **更新**：服务端每次请求实时读取 `SKILL.md`，替换文件即时生效、无需重启；公开脱敏版由 GitHub 公开库 `bgrycure/mq-open-api-skill` 的 `SKILL.md` 维护。

## 2. 每次任务的标准流程

1. `GET /meta`
   - 确认 `api_version`（德强/永强应为 `2.6.0` 或更高，民强为 `2.5.0` 或更高；2.2.0 起有数据监控接口，2.4.0 起有菌包/生长/历史采菇字段与 `/raw/yq-daily-reports`，2.5.0 起有 `/wages/settlement` 工资结算表，2.6.0 起德强/永强 `/raw/yq-daily-reports` 附带 `field_labels` 中文字段注释）、`factory_code`、`coverage`（数据起止）、`capabilities.audit_trail_tables`、`capabilities.grow_room_monitor`、`capabilities.grow_room_bags`、`capabilities.yq_daily_reports`、`capabilities.wage_settlement`、`capabilities.skill`、`history_notes`、`factory_notes`、`dept_factory_map`（德强/永强人员厂区白名单）。
   - 若 `api_version` 低于 `2.1.0`，分页/零价/工资字段可能未修；低于 `2.2.0` 则无数据监控专用接口；低于 `2.4.0` 则没有 `has_bags/growth_days/harvest_dates` 与 `/raw/yq-daily-reports`；低于 `2.5.0` 则没有 `/wages/settlement`，需提示用户并按旧字段但不得编造。
2. `GET /catalog/definitions`
   - 查本次要用的指标定义（如 `production_daily`、`sales_daily`、`wages_monthly`、`wages_audit`、`inventory_asof`、`logs_changes`、`generic_table`、`factory_scope`、`grow_room_history`、`grow_room_monitor`、`grow_room_production`、`yq_daily_reports`）。
   - 生成回答引用如 `依据 /catalog/definitions#inventory_asof`。
3. 需要长尾数据时才用 `/table/{table}`：
   - 先 `GET /catalog/tables`（可 `?domain=`/`?q=` 过滤，如 `domain=wages`、`q=wage`）。
   - 再 `GET /catalog/tables/{table}` 看字段说明、`time_fields`、`default_fields`、`sensitive_fields`、`large_fields`、`audit_trail`。
4. 调专用接口拿数；需要明细/抽查再用 `/table/*`、`/raw/*`、`/logs/*`。
5. 输出前自查：日期/单位/厂区/口径/warnings；对账结论要能复算。

## 3. 常用接口速查

**元信息/目录**
- `/meta`、`/catalog/tables`、`/catalog/tables/{table}`、`/catalog/definitions`
- `/skill`（下载 SKILL.md 原文；`?format=json` 含版本/md5/安装一句话；需有效 Key）

**经营分析/生产/质量**
- `/overview?date=`：当日总览
- `/production/daily?date=`、`/production/summary?from=&to=&group_by=day|product|workstation`
- `/quality/daily?from=&to=`
- `/analysis/monthly?ym=`（经营分析看板：参数化成本模型估算，**不是财务决算**，首次约 5~6 秒，缓存 60 秒）

**销售**
- `/sales/daily?date=`、`/sales/summary?from=&to=&group_by=day|customer|product`
- 字段：`totals`、`customers`、`internal`（内部换包）、`loss`（丢失统计）、`orders`、`products`、`customer_products`、`slice_sales`

**库存**
- `/inventory`（实时）、`/inventory?at=YYYY-MM-DD HH:MM:SS`（历史时点）
- `/inventory/packages?at=&product_id=&sn=&page=&page_size=`（逐包 SN 明细）

**工资**
- `/wages/daily?date=`（单日可变工资：包装+班组+菇片手工）
- `/wages/monthly?ym=`（固定工资明细 + 班组计件 + 包装计件 + 菇片）
- `/wages/audit?ym=&detail=summary|employees|full`（审计汇总、月结锁、`closure_checks`、`checks`、`warnings`；**做审计优先用这个**）
- `/wages/settlement?ym=&kind=all|fixed|other&factory=&dept=&post=&details=0|1`（**工资结算表**：固定工资结算表/其他工资结算单/全厂合并，带口径 `rules`、5000 封顶拆分 `split_rows`、`checks`、`warnings`；德强/永强必填 `factory=DQ|YQ`）

**出菇房 / 数据监控系统（grow_room_*，v2.2.0 起全量接入；v2.4.0 增强菌包/采菇信息；原始表仍可用 `/table/grow_room_*`）**
- `/grow-room/overview?factory=&stale_minutes=`：监控总览（房间在线汇总、德强容量汇总 `room_capacity`、近15分钟环境、活动告警、生产概况；v3 增加 `production.bag_summary`：`total_records/growing_rooms/no_bags_rooms`）；`def=grow_room_overview.v3`
- `/grow-room/rooms?factory=&room_type=&room=&all=1&raw=1&stale_minutes=`：房间实时看板（注册表+最新环境+在线/离线+活动告警数+容量 capacity+生产+每间 `bag_info`：`has_record/has_bags/bag_status/bag_status_label/is_unpacked_room/inbound_date/growth_days/harvest_dates/last_harvest_date/harvest_count/no_bag_tag`；`room_type=出菇房` 可过滤；`raw=1` 才含原始 `raw_data`；默认 `all=0` 不含停用）`def=grow_room_rooms.v2`
- `/grow-room/production?factory=&room=`：**出菇房菌包信息 + 生产 + 历史周期（v3）**。`rooms[]` 在原始生产字段上增加：`has_bags`（是否有在产菌包）、`bag_status`（`has_bags`/`no_bags`/`unknown`）、`bag_status_label`、`is_unpacked_room`（1=无菌包/空房）、`growth_days`（已生长多久=服务器当天−`inbound_date`，仅 `has_bags=true`）、`harvest_dates`（历史采菇日期 YYYY-MM-DD 降序去重）、`last_harvest_date`、`harvest_count`；`cycles[]` 增加 `cycle_days`；支持 `room=出菇房21` 或 `room=21` 过滤单房。`def=grow_room_production.v3`
- `/grow-room/devices?factory=&room_type=&box_id=&room=&all=1&stale_minutes=`：设备/网关在线状态 `def=grow_room_devices.v1`
- `/grow-room/history?factory=&from=&to=&room=&bucket=day|hour`：环境趋势（hour 最多 7 天，day 最多 366 天；德强/永强默认按 factory+room_group 分组）`def=grow_room_history.v3`
- `/grow-room/temp-set-log?factory=&from=&to=&room=&room_group=&box_id=&operator=&source=&page=&page_size=`：设定温度变更留痕（默认近 7 天、最大 366 天；page_size≤500）`def=grow_room_temp_set_log.v1`
- `/grow-room/alert-rules?factory=&limit=`：当前告警规则 + 最近变更日志（`recent_logs`，limit≤200 默认50）`def=grow_room_alert_rules.v1`
- `/grow-room/vent?factory=&from=&to=&room=&room_group=&box_id=&bucket=day|hour`：通风开启汇总（默认近 1 天、最大 7 天；hour 最大 3 天；原始采样次数口径）`def=grow_room_vent.v1`
- `/grow-room/alarms?from=&to=&status=&level=&room_group=&box_name=&factory=`

**车间日报 / 原始明细**
- `/raw/daily-reports?from=&to=&report_type=&block=&dept=&room_no=&factory=&page=&page_size=`：车间日报原始记录（最大 92 天）。德强库有 `factory` 列（出菇房日报 `report_type=grow_room&factory=DQ`，自 2026-12-24 起；可查 `block=caigu` 逐日采菇）；民强库无 `factory` 列。`def` 见返回/目录。
- `/raw/yq-daily-reports?from=&to=&report_key=culture|cooling|packing|liquid_strain|packing_inspect|bag_inspect|sterilizer&area=&shift=&factory=&page=&page_size=`：**永强工作台车间日报（`yq_daily_reports`，t1397+t1411）**，返回 `data`（`data_json` 解析后的对象）；`report_key`：`culture` 培养车间日报、`cooling` 冷却室/净化室检查日报（area/shift 区分东区上午/东区下午/西区下午）、`packing` 打包车间生产日报、`liquid_strain` 液体菌种情况表（area 区分东区/西区）、`packing_inspect` 打包车间过程检查、`bag_inspect` 菌包重量/高度/中心孔检查（shift=上午/下午）、`sterilizer` 灭菌柜检查表（shift=上午/下午）；老 3 表为模板字段字符串，新 4 表为结构化 JSON（rows/machines/cabinets/am/pm/materials/calibration/fine_buckets 等），保存时签名自动写入账号姓名，`updated_by_name` 为最后保存人；最大 366 天；仅德强/永强实例有表，民强调用返回 404 `table_not_available`。`def=yq_daily_reports.v1`

**主数据**
- `/master/products`、`/master/customers`、`/master/workstations`、`/master/staff`、`/master/material-items`
- 旧 `/master/customers`、`/master/staff` 保持旧脱敏口径；要原文用 `/table/customers?fields=...`、`/table/wage_staff?fields=...`（最高权限）。

**原始表/长尾（白名单）**
- `GET /table/{table}`：
  - 参数：`from/to`（作用于 `time_field`，默认取目录 `default_time_field`）；任意列名=值 作为等值过滤；`fields=col1,col2`；`full=1`（全部允许列含大字段）；`order` + `order_dir`（仅索引列/时间字段）；`page`/`page_size`（默认 50，最大 500）；`count=1` 才返回 `total`。
  - **2.1.0 起分页排序自动追加 `id` 兜底**（`ORDER BY <order> <dir>, id <dir>`），翻页稳定；`count` 与去重必须一致。
  - 默认省略大文本/JSON 字段，响应有 `omitted_large_fields`/`projection_note`；需要时用 `fields=` 或 `full=1`；响应 >2.5MB 返回 400，需缩小页/字段。
  - `password_hash`（以及被授权排除的凭据列）不可查询。

**日志/留痕（最高权限可读）**
- `/logs/changes`：`data_change_logs` 字段级改前/改后。
  - **必须带 `table_name` 或 `username`**（否则 400）；`from/to` 默认近 7 天、最大 366 天；支持 `row_key/op/source/changed_cols` 精确过滤。
  - 默认列表不含 `before_json/after_json`；`include_diff=1` 或 `fields=before_json,after_json` 才返回解析对象（`password_hash` 自动脱敏为 `[REDACTED]`）。
  - 响应有 `audit_trail_available`：覆盖表有限（以 `/meta.capabilities.audit_trail_tables` 为准，2.1.0 当前 11 张：packages、pallet*、wage*、product_wage_rates、slice_wage_output、material_items 等）。
  - **无留痕表**：`outbound_orders`、`outbound_items`、`users`、`stocktakes`、`manual_piece_output`、`slice_transactions` 等 → 查 `/logs/changes` 返回空，**不等于没有修改**。
  - 限制：不记 insert/delete；单次批量更新 >500 行只记前 500 行（`note` 标注）；`source=db` 是通用数据库接口写入（非某个具体业务按钮），不能只凭 source=db 判断是谁改的。
- `/logs/changes/{id}`、`/logs/operations`、`/logs/operations/{id}`、`/logs/summary`
  - `/logs/operations` 默认不返回长文本 `detail`，要 `fields=detail` 或 `full=1`。
  - `/logs/summary` 用于先定位异常再拉明细；首次大范围（几十万行）可能 8~12 秒，缓存 180 秒，建议带 `table_name` / 小日期范围 / `scope=operation`。

## 4. 口径与常见陷阱（审计必读）

### 4.1 生产与质量
- **产量 = 已入库扫码 `DATE(inbound_at)` 当日** + `manual_piece_output` 菇片折 kg；**`production_date` 只是标签/工资核对日期，pending（`inbound_at IS NULL`）不计产量**（民强有数万 pending 标签，别用 `production_date` 统计产量）。
- 排除：`deleted_at IS NOT NULL`、`status='voided' AND void_reason_code='multi_label'`、内部换包工位（`workstations.name='内部换包工位'` 或 `code='WS00' AND batch_no IN ('20261019-WS00','20261225-WS00','20261228-WS00')`）。
- **WS00 零号工位 `wage_excluded=1`**：包装工资全部排除 WS00；产量只排除内部换包工位与 WS00 内部换包批次（20261019-WS00、20261225-WS00、20261228-WS00），所以产量可能包含 WS00 其他批次。产量与包装工资对不上时，先查 WS00 与内部换包口径。
- 单位：1 吨=1000kg；1kg=2 斤；吨保留 2 位；正品率/次菇率/菇片率分母=全部产量吨（含菇片）；正品=特级/一级/二级/三级/四级/小蕾。

### 4.2 历史库存 `/inventory?at=`（重点）
- 方法：`packages` 当前生命周期时间线（`created_at/inbound_at/outbound_at/deleted_at/status`）+ `data_change_logs` 撤销/恢复/作废留痕区间补丁。
- 必须读并报告 `method`、`reconciliation`、`warnings`：
  - `log_coverage_start` = 全部 packages 留痕最早时间（与 `/meta.coverage.packages_change_logs_earliest` 一致）；
  - `patch_event_start` = 撤销/作废补丁事件最早时间；
  - `patched_in/patched_out` = 该时刻被补丁计入/剔除的包裹数；
  - `adjustment_note` 提示跨期恒等式。
- **跨期恒等式**：期末库存 ≈ 期初 + 期间产量 − 期间销售 **+ 期间撤销/恢复/作废调整**。有补丁生效时不能忽略调整项。
  - 典型：期初库存可能包含之后才作废的包裹（`patched_in`/`patched_out` 非 0）；跨期差额若等于作废调整，属于口径调整，**不是重复计算/API bug**，务必结合 `reconciliation` 与 `warnings` 说明。
- 早于留痕起点（民强约 2026-09-28 12:48；德强/永强约 2026-09-29 22:08）或批量截断时，撤销/恢复历史不完整，响应 `warnings` 必须说明，**不能宣称 100% 精确**。
- `at` 不可晚于当前时间；`at=当前时间` 可与 `/inventory` 实时包数交叉验证。
- `inventory/packages?at=` 是同一还原逻辑的 SN 级明细（分页 ≤500）；`as_of` 时刻字段以响应为准。

### 4.3 销售
- 日期 = `DATE(outbound_orders.created_at)`；明细 × 包裹未删。
- 单价表达式 = `COALESCE(outbound_items.unit_price, outbound_orders.unit_price)`：
  - `priced_pkgs` **仅统计单价 > 0**；
  - `zero_price_pkgs` = 单价 = 0；
  - `missing_price_pkgs` = 单价 NULL；
  - `unpriced_pkgs = 总包数 − priced_pkgs`（含 0 元与 NULL）。
- **`内部换包` → `internal`，`丢失统计` → `loss`**；两者均**不计客户销售、客户数、销售额**。丢失统计不是客户欠款/漏收款，具体数量以接口返回的 `loss` 字段为准。
- **德强/永强出库单价与 total_amount 可能未计价或为空**：API 可能返回 `priced_pkgs=0 / missing_price_pkgs=全部 / amount=0`；**不能把 0 当销售额为 0**——应结合 `missing_price_pkgs`/`warnings` 标注“销售额数据缺失/待补价”。
- 菇片销售 `slice_sales`：`slice_transactions(type='out')`；行内含 `qty/tons/ledger_weight_ton/tons_source/amount/priced/priced_qty/unpriced_qty`。
  - `weight_ton` 原始列常为 0/NULL；`tons` 优先用原始 `ledger_weight_ton`，为 0 时按规格折算，`tons_source` 指明来源，不要混用。
  - `priced=false` / `priced_qty=0` 表示该行金额缺失/未定价；德强/永强切片 `amount` 全为空，金额不可用。
- 零价订单/客户：检查 `zero_price_pkgs` 与 `missing_price_pkgs`；不要假设 0 元是免费（`is_free=0` 时为异常或特殊损耗）。

### 4.4 工资
- **固定工资应发 vs 实发**：
  - `fixed_wage.rows[].gross_salary` = 应发合计，包含 `base_salary + post_salary + overtime_salary + perf_salary + full_bonus + phone_allowance + social_allowance + subsidy + dispatch_amount + bonus_amount + piece_bonus` 等分项（**2.1.0 已返回 subsidy 等全部分项**；以库内 `gross_salary` 为准）。
  - `net_salary` = 库内实发（已扣 `other_withhold`、`social_personal`、`tax` 等；`other_deduct` 与 `other_withhold` 分列；具体扣款顺序由固定工资算法决定，API 不二次推算）。
  - `totals.grand_total = fixed_gross + variable_total` 是**应发口径**，不是银行实发；`totals.fixed_net` 是实发固定工资口径；API 没有财务打款/银行实发流水，**不能证明已发**，对打款单需线下财务数据。
- 班组计件：`amount + award + dispatch − fine`（旧 `bonus` 不计）；`wages/audit.by_person` 与 `/wages/monthly.piece_wage` 可对。
- 包装/菇片：按 `production_date`/`work_date` 当日且已入库、`wage_excluded=0`、排除多标签作废/内部换包；单价取 `product_wage_rates` 中 `effective_from ≤ 当日` 的最新生效价（**新价不回溯旧月份**）。
- **零价 vs 无价**：
  - `no_price_qty` / `missing_price_qty` = 未配置单价（NULL）；`zero_price_qty` / `zero_price_rows` = 已配置单价为 0；两者 amount 都是 0 但含义不同。
  - 若某月部分手工包装单价为 0，且数量与菇片出库匹配，可能是“只计产量不计工资”的有意配置；**不要直接认定漏发工资**，需结合产品配置与业务确认。
  - `manual_rows[].price_status` = `ok` / `zero` / `missing`；手工 `qty` 数量单位按商品/录入口径，不一定等于成品包。
  - 菇片散菇片 product_id=41 单价 0 属正常。
- **工资结算表（t1403，v2.5.0，`/wages/settlement`）**：
  - `kind=all` 同时返回 `fixed`（固定工资结算表）与 `other`（其他工资结算单）及 `all` 合并汇总；`kind=fixed|other` 只返回对应单。`rules` 内含完整口径、公式、封顶与检查项；`warnings`/`checks` 必须转告，不能忽略。
  - **固定工资结算表**：取 `wage_fixed_month` 已保存行；列：序号/银行卡号/工号/姓名/部门/岗位/本月天数/应出勤/实际出勤/岗位满勤约定月工资总额(std)/基本/岗位/加班/绩效/全勤/通讯/社保补贴/其他补贴/派工补贴/奖金/计件奖金/应发/其他代扣款(other=other_deduct)/其他扣款(withhold=other_withhold)/代扣社保(sp)/代扣个税/实发/是否在岗/签名/备注。**应发与实发导出时向下取整（Math.floor，不四舍五入）**；实发 > 5000 时第一张实发=5000，应发按 `5000+other+sp+tax+withhold` 反推并重算分项，`split_rows[].net=floor(原实发)-5000`。`totals.net` 为第一张表实发合计，`totals.real_net_total` 含真实小数，`totals.split_net_total` 为差额合计。
  - **其他工资结算单**：范围=班组计件/计时+扫码包装+手工包装+菇片手工计件+`wage_adjustments`（罚款→`other`、奖金→`bonus`、派工→`dispatch`、其他扣款→`withhold`）。**t1043 起有固定工资的人员如有计件/包装/菇片也并入本单**，不与固定工资互斥、不从其他单剔除。`A=计件/包装/菇片合计`；`real_gross=round2(A+奖金+派工)`、`real_net=round2(real_gross-其他扣款-罚款)`；导出 `gross=floor(round2(real_gross-其他扣款))`、`net=floor(real_net)`；`ad`=有金额的不同日期数；分项按倒拆公式：月/应出勤=自然月天数、`prorate=0`、加班=`round2(2180/当月天数*2*max(0,出勤-4))`、绩效=`round2(出勤*10)`、全勤=`出勤>=4?30:0`、未参保社保补贴=1273（参保为0）、基本=最低工资2180或0、岗位为余额。`real_net>5000` 时第一张实发=5000，应发按 `5000+罚款+其他扣款` 反推，`split_rows[].net=floor(real_net-5000)`；`totals.real_net_total` 为真实实发合计，`totals.split_net_total` 为差额合计。打印版（隐藏其他扣款并从绩效/岗位/基本/加班顺序扣减）本接口不单独返回，`rows` 是结算表原值。
  - `details=1` 时 `other.rows[].details` 才返回逐条真实明细（日期/来源/班组或工位/工种或商品/数量/单价/金额/罚款/奖金/派工/备注）；不传默认不返明细，避免大响应。`details` 的 `amount` 是金额合计，`gross`/`net` 取整；不要用 `gross` 当 `real_gross`。
  - **厂区**：民强可省略 `factory` 或传 `MQ`；德强/永强实例**必须**传 `factory=DQ` 或 `factory=YQ`（人员按 `/meta.dept_factory_map` 部门白名单，永强无扫码包装/菇片；不传返回 400 `factory_required`）。全厂工资结算单=`固定-工资结算表`+`其他-结算表` 合并导出；`all.combined_net_total` = 固定/其他第一张表实发净额 + 两单实发差额合计（覆盖全部实发，取整口径；不按人剔除固定工资人员计件）。
  - **敏感/限制**：`bank_card` 为敏感字段，不得在公开渠道展示；接口只读按当前库重算，固定工资取已保存行，不等同银行实发/财务打款或历史页面快照；与页面导出有差异时以已保存数据和 `warnings` 为准。
- **工资审计优先 `/wages/audit`**：
  - `detail=summary|employees|full`；`employees` 默认；`full` 才含全部原始 sections；大月响应较大，按需选。
  - `checks`：`pack_no_price_qty`、`pack_zero_price_qty`、`slice no_rate/zero`、`name_only_person_keys`、`fixed_rows_prev/current` 等。
  - `closure_checks`：按全库及分厂（德强/永强按部门白名单 DQ/YQ）重算对比 `month_closure.summary_json`，返回 `matched_scope`、`summary_consistent`（是否匹配某个实际口径）、`summary_consistent_with_full`（是否匹配全库）、`by_factory`；响应另有 `fixed_by_factory`。
  - `warnings` 重点看：固定工资较上月骤降（如某月仅占位行 → **不能当最终工资/年度汇总**）、未锁月/无锁月记录、零价数量、月结快照局部口径/不一致。
  - **月结锁 `summary_json` 可能是单一厂区局部口径**（例如某月快照只匹配 `matched_scope=YQ`，而全库口径包含两厂人员；这**不是少人**，因为人员厂区按部门白名单判定而非工号前缀）。**不得当全厂汇总**，以 `totals` 为准；`summary_consistent_with_full=false` 时必须说明是局部快照。
  - 未锁月（部分月份/厂区可能仍为 open）数据仍可变，不能当最终结算月，以 `month_closure` 与 `warnings` 为准。

### 4.5 数据监控（出菇房）口径与陷阱（v2.2.0 起；v2.4.0 增菌包/采菇）
- 数据源就在 WMS 同库 `grow_room_*` 表（不是外部独立库）；专用接口见 §3，原始表仍可用 `/table/{table}?domain=grow_room`。
- **房间注册表两厂不同**：民强 = `grow_room_room_status`（房间名补 `grow_room_object`；旧 `grow_room_rooms` 为 room_group/box_name 版，不是新注册表）；德强/永强 = `grow_room_rooms`（按 `factory=DQ/YQ` 区分，启用状态看 `enabled`），**没有 `grow_room_room_status` 表**。
- **在线判定**：`connection_state=1` 且最新数据时间/`last_seen` 在 `stale_minutes`（默认 15 分钟）内；`/overview` 与 `/rooms` 同口径。德强/永强同名房间必须带 `factory`，否则两厂同名房间数据会混算。
- **库房容量**：`/grow-room/rooms` 每间带 `capacity`，`/grow-room/overview.room_capacity` 汇总（`rooms/configured/total_capacity`）；具体容量基准以接口实时返回为准。民强无容量字段（`capacity=null`，`room_capacity=null`）；永强 capacity 可能为空（此时 overview 汇总 rooms=0）。
- `grow_room_data` 德强/永强含 `factory/room_no/room_group`，民强无 `factory`/`room_no`（用 `box_id`+`room_group`）；`raw_data` 是厂家原始 JSON，键名随设备变化，`/rooms` 默认不返回，需 `raw=1` 或 `/table/grow_room_data?fields=raw_data`，API 不猜测缺失键。
- `grow_room_devices`：`/grow-room/devices` 支持按 `factory/room_type/box_id/room` 过滤。
- `grow_room_temp_set_log` 无 `factory` 字段；按 `factory` 过滤时通过 `grow_room_devices.box_id` 归属近似过滤。`source` 为 auto/manual，`operator` 可能为空。
- `grow_room_vent_samples` 是百万级原始采样，无 `factory` 字段；`/grow-room/vent` 的 `vent_on_ratio = vent_on=1 采样数 / 总采样数`（**是采样次数比例，不是分钟数**），默认只查近1天、最大7天（hour 最大3天）；建议带 `room`/`box_id`，无过滤查询可能耗时较长。
- `grow_room_alarms` 两厂字段不同：DQ 有 `factory`；MQ 无 `factory`。`/grow-room/alert-rules` 的 `recent_logs` 来自 `grow_room_alert_rule_log`；`grow_room_energy_power` 两厂当前为空，API 不做能耗费用估算。
- **菌包状态 / 无菌包 / 生长天数 / 历史采菇（t1400+t1401，v2.4.0）**：
  - 数据来源：民强 `grow_room_production` + `grow_room_production_cycles` + `daily_reports`（`report_type=grow_room`、`block=caigu`、`caigu>0`）；德强 `grow_room_production` 自 2026-12-24 起由出菇房日报 `daily_reports`（`report_type=grow_room`、`factory=DQ`、`chabao/caigu/feibao` 区块）自动回填，`updated_by='auto:sync'`，**无日报数据的房间没有记录、不臆造**；德强 `grow_room_production_cycles` 在出废包/换茬归档后才会写入，不要伪造历史周期。具体记录数以实时接口为准。
  - `has_bags`：是否有在产菌包 = `inbound_date` 非空且 `is_unpacked_room=0`；`is_unpacked_room=1` 表示**无菌包/空房（无菌包库）**，不是“无菌的菌包”；`bag_status`：`has_bags`（有菌包）/`no_bags`（无菌包/空房）/`unknown`（无生产记录且无 `no_bag` 标签）；`bag_status_label` 为中文说明。德强 `grow_room_rooms.biz_tags` 的 `no_bag` 标签由日报自动同步（在产移除、无菌包/空房添加，保留其他标签）；供 collector 全告警静音，自动管理房间手工改标签会在约 10 分钟内被覆盖。当前房间状态以实时接口为准。
  - `growth_days`（已生长多久）：服务器当天日期 − `inbound_date`，单位天；**仅 `has_bags=true` 时返回**，无菌包/空房为 `null`。不要拿 `culture_days` 当生长天数（该列是培养间信息，常为 NULL）；接口顶层有 `as_of_date` 可复核。
  - `harvest_dates`（历史采菇日期）：`YYYY-MM-DD` 降序去重，合并两类来源：①`daily_reports` `report_type=grow_room`、`block=caigu`、`caigu>0` 的 `biz_date`（房号 `21`/`出菇房21`/多房文本统一归一到 `出菇房N`；具体从何日开始有日报以实际数据为准）；②`grow_room_production_cycles.harvest_date`（已完成周期的最后采菇日）。**无记录返回 `[]`，不代表从未采菇，仅代表接口无数据**；`harvest_dates` 不含每日数量，逐日采菇数量用 `/raw/daily-reports?report_type=grow_room&block=caigu&room_no=21`（德强加 `factory=DQ`）。
  - `/grow-room/production?factory=&room=`（`def=grow_room_production.v3`）：`rooms[]` 每行带 `has_bags/bag_status/growth_days/harvest_dates/last_harvest_date/harvest_count`；`cycles[]` 每行带 `cycle_days`（`COALESCE(harvest_date, DATE(completed_at))−inbound_date`，近似周期天数）。支持 `room=出菇房21` 或 `room=21` 单房过滤；不传 `room` 默认最多 300 行。
  - `/grow-room/rooms`（`def=grow_room_rooms.v2`）：每间都有 `bag_info`（同名字段 + `has_record/no_bag_tag`）；**无生产记录且无 `no_bag` 标签时 `bag_status=unknown`、`has_bags=null`（不能当空房/无菌包）**；例如某房无 production 记录但存在 caigu-only 日报时，`harvest_dates` 可能有值而状态仍为 `unknown`。`production` 对象也带计算字段。
  - `/grow-room/overview`（`def=grow_room_overview.v3`）：`production.bag_summary={total_records,growing_rooms,no_bags_rooms}`，具体数量以实时接口为准。
  - 永强车间日报：`yq_daily_reports`（`factory=YQ`，`report_key=culture|cooling|packing|liquid_strain|packing_inspect|bag_inspect|sterilizer`；老 3 表为模板字段字符串，t1411 新增 4 表为结构化 JSON，如 rows/machines/cabinets/am/pm/materials/calibration/fine_buckets）；用 `/raw/yq-daily-reports` 读取解析后的 `data`；保存时签名自动写入当前账号姓名，`updated_by_name` 为最后保存人；`bag_inspect`/`sterilizer` 按 `shift=上午|下午` 分条，冷却用 `area+shift`，液体菌种按 `area=东区|西区` 分条（shift 为空）。`data_json` 为大字段，裸表默认省略，需 `full=1`/`fields=data_json`。民强库无此表返回 404 `table_not_available`。
  - 德强 `daily_reports` 有 `factory` 列、民强无；`/raw/daily-reports` 在德强返回 `factory` 并支持 `factory=DQ/YQ` 过滤。

### 4.6 永强每日报表（yq_daily_reports，德强/永强实例，v2.6.0）
- **7 类 report_key 对照**（`factory=YQ`；老 3 表扁平字符串，新 4 表结构化 JSON，签名保存时自动写入账号姓名，`updated_by_name` 为最后保存人姓名）：
  - `culture`：培养车间日报；`area=''`、`shift=''`（按日期一条）
  - `cooling`：冷却室、净化室检查日报；`area`=`东区`/`西区`，`shift`=`上午`/`下午`（仅支持东区上午、东区下午、西区下午）
  - `packing`：打包车间生产日报；`area=''`、`shift=''`（按日期一条）
  - `liquid_strain`：液体菌种情况表；`area`=`东区`/`西区`，`shift=''`（东区/西区分条）
  - `packing_inspect`：打包车间过程检查表；`area=''`、`shift=''`（按日期一条）
  - `bag_inspect`：菌包重量/高度/中心孔检查表；`area=''`，`shift`=`上午`/`下午`（分条）
  - `sterilizer`：灭菌柜检查表；`area=''`，`shift`=`上午`/`下午`（分条）
- **field_labels 用法**：`/raw/yq-daily-reports` 响应默认带 `field_labels`，只返回本次查询涉及 report_key 的字段字典（指定 `report_key` 时仅该表；未指定时按返回行出现的 report_key 给出；不传新参数即可，向后兼容）。每条结构 `{"label":"中文字段名","unit":"单位或null","standard":"标准/范围或null","note":"说明"}`。老 3 表直接按 `data` 的字段名查（如 `field_labels.packing.cab5_am_bags.label`）；新 4 表数组叶子用路径键查（如 `rows[].pdate`、`machines[].rows[].weight`、`cabinets[].pressure`）；数组根键（`rows`/`machines`/`am`/`pm`/`materials`/`calibration`/`fine_buckets`/`cabinets`/`corn_mix_am`/`corn_mix_pm`）的 note 说明每项代表什么及最大行数。
- **导出某日某表**：`GET /raw/yq-daily-reports?from=2026-12-30&to=2026-12-30&report_key=packing&page_size=500`（最大 366 天、`page_size<=500`；按 `biz_date DESC, id DESC`）。示例：
  ```bash
  curl -s -H "Authorization: Bearer $DQ_KEY" "$BASE_DQ/raw/yq-daily-reports?from=2026-12-30&to=2026-12-30&report_key=packing&page_size=500"
  ```
- **新 4 表结构化读取注意**：`liquid_strain` 的 `rows[]` 每项一行罐次（最多20行，另有顶层 `operator_sign`）；`packing_inspect` 的 `am[]`/`pm[]` 每项一锅（最多30锅），`materials[]` 每项一种原料（默认9种），`calibration[]` 每组砝码校称一条，`fine_buckets[]` 每桶一条，`corn_mix_am[]`/`corn_mix_pm[]` 每项一台搅拌机；`bag_inspect` 的 `machines[]` 每项一台制包机（6台：①②③④⑦⑧），`machines[].rows[]` 每项一次测量（每台12次）；`sterilizer` 的 `cabinets[]` 每项一台灭菌柜（9台：5–13号）。`data` 已解析为对象；原始文本可用 `/table/yq_daily_reports?full=1&fields=data_json`。
- **单位/标准缺失规则**：`unit` 或 `standard` 为 `null` 表示前端表单/原模板未标注，**不得自行假设单位、上下限或标准值**；`standard` 仅在表单/模板明示处填写（如菌包重量 4.1–4.2、高度 19.5–20.5、中心孔 18–19、灭菌柜压力 ≥0.125MPa）。字段中文名以 `field_labels` 与 `/catalog/definitions` 的 `yq_daily_reports` 为准。

## 5. 常见数据风险（以实时 `/meta` 与接口 `warnings` 为准）

- **德强/永强销售金额**：部分历史出库单价/切片金额可能未计价或为空；`priced_pkgs=0`、`amount=0` 可能是数据缺失，不能直接当 0 销售额，应结合 `missing_price_pkgs`/`priced` 与 `warnings` 说明。
- **固定工资未录完整**：某月可能仅占位行或合计为 0；不能把占位/0 当作最终工资或年度汇总，需检查 `warnings`。
- **未锁月**：历史月份可能处于 open 状态，数据仍可变，不能当最终结算；以 `month_closure` 与 `warnings` 为准。
- **盘点未闭环**：盘点单可能存在 deleted/in_progress 或 scanned/expected/loss 数值不自洽，**盘点数不能直接当库存证明**；需结合盘点状态与明细判断。
- **账号初始密码**：`must_change_password` 可统计未改初始密码账号（非敏感字段）；属运营安全事项，不代表 API 数据准确性问题。
- **AI 直写**：API 无写接口；`direct_write_enabled` 以 `/meta` 为准，保持只读。
- **主数据完整性**：部分员工 `joined_on` 或工位/扫码工归属可能不完整，人员归属与“已发”不能完全由接口证明。
- **菇片负数调整**：`slice_transactions` 的 `type=in` 负数可能是盘亏/冲销，不是销售，也不自动回改 `manual_piece_output` 菇片工资；需业务确认是否调整。
- **丢失统计**：API 单独归 `loss`，不是客户销售；具体数量以接口实时数据为准。
- **财务实发**：库内无银行打款/财务实发表，`grand_total` 是应发；对打款单需线下财务数据。

## 6. 输出规范（审计可复核）

- 结论先行，再给关键数据（表格/要点），最后给异常与建议。
- 每条结论标注：厂区、日期/区间/as_of、接口与 `def`、单位（元/吨/kg/斤/包/件/%）、`warnings`/数据限制。
- 必须说明数据限制的典型场景：
  - `api_version` 低于 2.1.0（分页/零价/固定字段未修）、低于 2.2.0（无数据监控专用接口）或低于 2.4.0（无 `has_bags/growth_days/harvest_dates`、`/raw/yq-daily-reports`）；
  - `warnings` 非空（未锁月、固定工资疑似未录完整、零价、补丁、覆盖起点、summary_json 局部口径或与全部口径不一致）；
  - 404 `table_not_available`（德强/永强 `/master/material-items` 等缺表接口；v2.2.0 起 `/grow-room/overview` 已可用，不再报 404）；
  - `/logs/changes` 空但 `audit_trail_available=false`；
  - 历史区间早于 `coverage` 起点。
- 对账等式示例：
  - 工资：`fixed 应发 + 班组计件 + 包装计件 + 菇片 = grand_total(应发)`；实发另列 `fixed_net`。
  - 库存：`期末 ≈ 期初 + 产量 − 销售 + 撤销/恢复/作废调整`（调整看 `reconciliation.patched_in/patched_out`）。
  - 销售：`priced_pkgs + zero_price_pkgs + missing_price_pkgs = 总包数`；`unpriced_pkgs = zero + missing`。
  - 固定工资分项：`sum(各应发构成字段) ≈ gross_salary`（以库内 gross_salary 为准，注意四舍五入/policy）。

## 7. Token 与效率

- 缓存 `/catalog/tables`、`/catalog/definitions`、`/meta`；不要每轮重拉；用 `?domain=`/`?q=` 缩小目录。
- 列表接口优先 `fields=` 稀疏字段 + 小 `page_size`；`count=1` 仅在需要精确总数时加。
- 默认投影已省略大字段（`omitted_large_fields` 提示）；需要 `before_json/after_json/detail/notes` 等长字段时按单条 id 获取或限定字段，避免整页大响应。
- 先用汇总接口（`/wages/summary` 不存在；用 `/wages/audit?detail=summary`、`/logs/summary`、`/sales/summary`）定位，再拉明细。
- `/analysis/monthly` 首次 5~6 秒、`/logs/summary` 首次大范围 8~12 秒（缓存 180 秒）；不要重复调用，也不要做无过滤的 366 天日志聚合。
- 数据监控：`/grow-room/rooms` 单厂查询通常约 0.1~0.2 秒；`/grow-room/vent` 不建议无 `room` 查全厂（原始采样数据量大，可能耗时数秒）；`/grow-room/overview` 已做汇总，优先用它；`raw=1` 只对单个/少量房间用。
- `/table` 响应 >2.5MB 返回 400，缩小日期/字段/页即可；服务端不会静默截断。

## 8. 示例

```bash
BASE_MQ="https://mqswjs.cn/open-api/v1"
BASE_DQ="https://mqswjs.cn/dq-open-api/v1"
KEY="${MQ_OPEN_API_KEY:-}"   # 不要写在命令历史/回答里

# 元信息（确认版本、覆盖、留痕表）
curl -s -H "Authorization: Bearer $KEY" "$BASE_MQ/meta"

# 口径定义（首次调用缓存）
curl -s -H "Authorization: Bearer $KEY" "$BASE_MQ/catalog/definitions"

# 历史库存（注意 warnings/reconciliation）
curl -s -H "Authorization: Bearer $KEY" --get --data-urlencode "at=2026-12-23 23:59:00" "$BASE_MQ/inventory"

# 分页稳定查原始表（2.1.0）
curl -s -H "Authorization: Bearer $KEY" \
  "$BASE_MQ/table/wage_piece?from=2026-11-01&to=2026-11-30&page=1&page_size=200&fields=id,work_date,amount,award,dispatch,fine"

# 查某表改动留痕（必须带 table_name 或 username；先看 audit_trail_available）
curl -s -H "Authorization: Bearer $KEY" \
  "$BASE_MQ/logs/changes?table_name=wage_piece&from=2026-12-01&to=2026-12-24&page_size=50&include_diff=1"

# 工资审计（先 summary 省 Token；需要明细再 employees/full）
curl -s -H "Authorization: Bearer $KEY" "$BASE_MQ/wages/audit?ym=2026-11&detail=summary"
# 工资结算表（固定+其他+全厂口径，v2.5.0；德强/永强加 factory=DQ 或 YQ）
curl -s -H "Authorization: Bearer $KEY" "$BASE_MQ/wages/settlement?ym=2026-11&kind=all"
# 其他工资含逐条明细（较大，按需）
curl -s -H "Authorization: Bearer $KEY" "$BASE_MQ/wages/settlement?ym=2026-11&kind=other&details=1"

# 数据监控（出菇房，v2.4.0）：德强同名房间务必带 factory；容量/在线/环境/告警一屏
curl -s -H "Authorization: Bearer $DQ_KEY" "$BASE_DQ/grow-room/rooms?factory=DQ&room_type=出菇房"
curl -s -H "Authorization: Bearer $DQ_KEY" "$BASE_DQ/grow-room/overview?factory=DQ"
curl -s -H "Authorization: Bearer $KEY" "$BASE_MQ/grow-room/overview"
curl -s -H "Authorization: Bearer $KEY" "$BASE_MQ/grow-room/vent?room=出菇房1"

# 出菇房菌包信息：有无菌包、已生长多久、历史采菇日期（v2.4.0）
curl -s -H "Authorization: Bearer $DQ_KEY" "$BASE_DQ/grow-room/production?factory=DQ&room=出菇房21"
curl -s -H "Authorization: Bearer $DQ_KEY" "$BASE_DQ/grow-room/production?factory=DQ&room=出菇房6"
curl -s -H "Authorization: Bearer $KEY" "$BASE_MQ/grow-room/production?room=出菇房17"
curl -s -H "Authorization: Bearer $DQ_KEY" "$BASE_DQ/grow-room/rooms?factory=DQ&room=出菇房5"
# 逐日采菇数量（德强）
curl -s -H "Authorization: Bearer $DQ_KEY" "$BASE_DQ/raw/daily-reports?from=2026-12-24&to=2026-12-25&report_type=grow_room&block=caigu&factory=DQ&page_size=100"
# 永强车间日报（7类；仅德强/永强实例；响应含 field_labels 中文字段注释）
curl -s -H "Authorization: Bearer $DQ_KEY" "$BASE_DQ/raw/yq-daily-reports?from=2026-12-01&to=2026-12-31&report_key=culture"
```

## 9. 排查路径

- 分页汇总对不上 → 先确认 `/meta.api_version` 是否为 2.1.0+；若是旧版，不能靠分页累加，改用专用汇总接口并说明。
- 工资对不上 → 检查 `fixed_wage.rows` 是否含 `subsidy` 等分项、`pack_wage.zero_price_qty/no_price_qty`、`slice_wage.no_rate_groups/zero_rate_groups`、生效日、WS00/wage_excluded、`manual_piece_output` 是否存在（德强/永强没有该表，按 0）。
- 库存历史差 → 看 `reconciliation.patched_in/patched_out`、`patch_event_start`、`warnings`；不要把作废调整当重复计算。
- 销售 0 元 → 先区分 `loss`（丢失统计）、`internal`（内部换包）、`zero_price`、`missing_price`、`priced_pkgs=0`；德强/永强金额缺失不是 0 销售额。
- 日志空 → 查 `/meta.capabilities.audit_trail_tables` 和 `/catalog/tables/{table}.audit_trail`；`audit_trail_available=false` 时别下“无修改”结论。
- 德强/永强缺表 404 → `/master/material-items` 等仍按缺表返回 404；民强调用 `/raw/yq-daily-reports` 也返回 404 `table_not_available`（永强车间日报只在德强/永强库）；v2.2.0 起 `/grow-room/overview`、`/grow-room/rooms`、`/grow-room/history`、`/grow-room/alarms` 均可用，监控数据必须带 `factory=DQ|YQ` 区分同名房间；德强 `grow_room_production` 已由 2026-12-24 起日报自动回填，但**无日报房间仍无记录（`bag_status=unknown`）**，不要当成空房/无菌包。
- 菌包/采菇对不上 → 先确认 `/meta.api_version >= 2.4.0`，用 `/grow-room/production?factory=DQ&room=出菇房N` 看 `has_bags/growth_days/harvest_dates`，无记录看 `harvest_dates=[]` 是否因为德强日报仅 12-24 起或房间无日报；`growth_days` 不是 `culture_days`；`is_unpacked_room=1` 是无菌包/空房；`bag_status=unknown` 不能推断为空房。
- 更多实时数据风险与口径以 `/meta`、接口 `warnings` 与 `/catalog/definitions` 为准。
