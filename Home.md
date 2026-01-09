# <div align=center >文档</div>
### <div align=center > [快速开始](快速开始) | 全部文档</div>

## 简介
OQQWall_RUST 是 OQQWall 的 Rust 单机版重写：通过 NapCat/OneBot 接入 QQ 投稿，经过“聚合 → 成稿 → PNG 渲染 → 审核群指令 → 排程 → QQ 空间发送”的流水线，尽量保持原版的群内操作体验。

本仓库的工程目标是把原版“脚本串联”的系统，重构成可测试、可回放、可演进的事件驱动架构（Functional Core / Imperative Shell）。

> 注意：NapCat/OneBot 属于 QQ 非官方接入方式，存在账号风控风险；请自行评估并在可控账号上使用。

## 文档入口
- [快速开始](快速开始)：首次部署/本地跑通
- [运维指南](使用过程运维)：升级、备份、恢复与排障
- [其他文档](其他文档)：配置、指令、架构等索引页

## 已知限制（当前阶段）
- 仍在快速迭代中：部分原版功能（Web 审核、NapCat 内部管理、自动重新登录等）可能“未支持/待接入”，以 `docs/config.md` 的状态标注为准。
- 持久化（journal/snapshot/blob）逐步接入中；相关设计与约束见 `docs/engineering.md`。
