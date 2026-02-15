# 网页审核（WebView）

Rust 版内置 Web 审核前端（WebView UI），用于替代/补充“审核群指令”。

## 启用
最小配置（示例）：

```json
{
  "common": {
    "webview": { "enabled": true, "host": "127.0.0.1", "port": 10924 }
  },
  "groups": {
    "default": {
      "mangroupid": "123456",
      "accounts": ["3995477265"],
      "napcat_base_url": "127.0.0.1:3001/oqqwall/ws",
      "napcat_access_token": "REDACTED",
      "webview_admins": [
        { "username": "op_a", "password": "sha256:REDACTED", "role": "group_admin" }
      ]
    }
  },
  "webview_global_admins": [
    { "username": "root", "password": "sha256:REDACTED", "role": "global_admin" }
  ]
}
```

说明：
- 监听地址由 `common.webview.host/port` 决定；建议先用 `127.0.0.1`，再按需放到内网/反代。
- 管理员账号来自两处：`groups.<id>.webview_admins` 与 `webview_global_admins`。

## 访问
打开：`http://<host>:<port>/`

## 登录与权限
- 登录用账号密码；会话存 `HttpOnly` Cookie。
- `global_admin` 可操作所有组；`group_admin` 仅能操作其授权组。

## 兼容迁移（旧字段）
启动时会自动迁移（若存在）：
- `groups.<id>.admins` -> `groups.<id>.webview_admins`

## 常见问题
- 页面打不开：检查 `common.webview.enabled=true` 与端口监听；再查服务日志。
- 登录失败：确认账号在 `webview_*_admins` 中，且密码为 `sha256:<hex64>` 或可被加载时归一化。

详细配置、接口与构建说明见 `docs/webview.md`。
