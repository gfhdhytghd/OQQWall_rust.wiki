# 文档（Rust 版）

推荐从 [快速开始](快速开始) 开始，再按需查 `docs/`：
- `docs/oobe.md`：生成 `config.json` 与首次跑通
- `docs/config.md`：配置字段与兼容迁移
- `docs/command.md`：审核群指令
- `docs/runbook.md`：部署/升级/备份/排障
- `docs/webview.md`、`docs/api_v1.md`：Web 审核（可选）

## 简介
OQQWall_RUST 是 OQQWall 的 Rust 单机版重写：通过 NapCat/OneBot 接入 QQ 投稿，经过“聚合 → 成稿 → PNG 渲染 → 审核群指令 → 排程 → QQ 空间发送”的流水线，尽量保持原版的群内操作体验。

本仓库的工程目标是把原版“脚本串联”的系统，重构成可测试、可回放、可演进的事件驱动架构（Functional Core / Imperative Shell）。

> 注意：NapCat/OneBot 属于 QQ 非官方接入方式，存在账号风控风险；请自行评估并在可控账号上使用。

## 已知限制（当前阶段）
- 仍在快速迭代中：部分原版功能可能“未支持/待接入”，以 `docs/config.md` 的状态标注为准。
