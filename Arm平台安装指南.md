# Arm 平台安装指南（Rust 版）

Rust 本身支持 Arm（如 aarch64 Linux）构建与运行；但整体可用性取决于你选择的 QQ/OneBot 接入实现（NapCat 是否支持目标平台、是否能稳定运行）。

## 建议结论
- 若你的 OneBot 接入（NapCat/替代实现）能在 Arm 上稳定运行，OQQWall_RUST 通常也可以运行。
- 若 NapCat 仅在 x86_64 环境可用：建议在 x86_64 机器上部署，或使用可在 Arm 上运行的 OneBot 实现并按 WS 协议对接。

## 构建方式
最简单的方式是在目标机器上直接构建：

```bash
cargo build -p OQQWall_RUST --release
```

如需交叉编译，请按你的发行版/工具链配置 `aarch64-unknown-linux-gnu` 或 `aarch64-unknown-linux-musl`，并确保依赖（尤其是渲染相关）可在目标环境链接。

## 运行与运维
运行与运维方式与 x86_64 相同，参考：
- `OQQWall_rust.wiki/快速开始.md`
- `docs/runbook.md`
