# mq-open-api-skill

民强 / 德强·永强经营数据开放 API 的公开脱敏版 Skill（`v2.5.0`，2026-12-26）。

本仓库只包含供 AI 阅读的 API 使用规范 `SKILL.md`：

- 不包含任何 API Key、密码、Token 或数据库凭据；
- 不包含人员姓名、工资明细等个人信息；
- 已移除内部服务器路径、备份与私有仓库信息。

> 下载 Skill 不需要 Key；但实际调用 API 查询数据仍需向管理员申请对应厂区的 API Key。请勿在公开渠道传播 API Key。

## 下载 Skill（无需 Key）

直接打开仓库页面保存 [SKILL.md](./SKILL.md) 即可。

命令行方式一（raw，部分网络可能访问不了 `raw.githubusercontent.com`）：

```bash
mkdir -p "<skills_dir>/mq-open-api" && curl -fsSL \
  "https://raw.githubusercontent.com/bgrycure/mq-open-api-skill/main/SKILL.md" \
  -o "<skills_dir>/mq-open-api/SKILL.md"
```

命令行方式二（GitHub 公开 Contents API，无需 Key，已实测）：

```bash
mkdir -p "<skills_dir>/mq-open-api" && curl -fsSL \
  -H "Accept: application/vnd.github.raw" \
  "https://api.github.com/repos/bgrycure/mq-open-api-skill/contents/SKILL.md?ref=main" \
  -o "<skills_dir>/mq-open-api/SKILL.md"
```

## 需要 Key 的官方下载方式

```bash
mkdir -p "<skills_dir>/mq-open-api" && curl -fsSL \
  -H "Authorization: Bearer $API_KEY" \
  "https://mqswjs.cn/open-api/v1/skill" \
  -o "<skills_dir>/mq-open-api/SKILL.md"
```

德强/永强把 URL 换成 `https://mqswjs.cn/dq-open-api/v1/skill`，并使用对应厂区的 Key。

## API 入口

| 厂区 | Base URL | OpenAPI | 健康检查 |
|---|---|---|---|
| 民强 | `https://mqswjs.cn/open-api/v1` | `https://mqswjs.cn/open-api/openapi.json` | `https://mqswjs.cn/open-api/health` |
| 德强/永强 | `https://mqswjs.cn/dq-open-api/v1` | `https://mqswjs.cn/dq-open-api/openapi.json` | `https://mqswjs.cn/dq-open-api/health` |

## 版本

- 当前 Skill / API：`2.5.0`（新增 `/wages/settlement` 工资结算表：固定/其他/全厂口径、5000 封顶拆分与明细）
- 更新摘要见 `SKILL.md` 顶部及 `/meta.api_version`；服务端官方 `/skill` 始终为最新完整版。
