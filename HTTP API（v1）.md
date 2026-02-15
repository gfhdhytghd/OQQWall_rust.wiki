# HTTP API（v1）

Rust 版对外提供审核与运维 API（v1），用于第三方接入或自动化。

## 启用
最小配置：

```json
{
  "common": {
    "web_api": {
      "enabled": true,
      "port": 10923,
      "root_token": "REDACTED_32+"
    }
  }
}
```

推荐用环境变量注入 token（不落盘）：
- `OQQWALL_API_TOKEN=...`

## 鉴权
- 登录：`POST /v1/auth/login`，请求体 `{ "token": "root_or_sub_token" }`
- 其他接口：`Authorization: Bearer <session_id>`

## 兼容迁移（旧字段）
启动时会自动迁移（若存在）：
- `common.use_web_review` -> `common.web_api.enabled`
- `common.web_review_port` -> `common.web_api.port`
- `common.api_token` / `common.token` -> `common.web_api.root_token`

## 文档
完整接口清单与字段约束见 `docs/api_v1.md`。
