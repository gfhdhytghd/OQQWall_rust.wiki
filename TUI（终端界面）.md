# TUI（终端界面）

Rust 版提供基于终端的 TUI，用于在无浏览器环境下进行配置编辑与基础运维查看。

## 启动

```bash
./OQQWall_RUST --tui
```

常用参数：
- `--config <path>`：编辑指定配置文件（默认 `./config.json`）
- `--data-dir <path>`：指定数据目录（默认 `./data`）

## 能做什么
- 编辑/归一化 `config.json`（把旧字段迁移到当前结构）
- 查看基础状态与提示信息（以界面显示为准）

## 常见问题
- 启动失败：多数是终端不支持或 `TERM` 配置异常；先换一个终端或设置 `TERM=xterm-256color` 再试。
- 配置写回：TUI 会在需要时写回归一化后的配置，建议先备份再批量改动。

更完整的功能列表见 `docs/tui_features.md`。
