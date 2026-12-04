# tincd 静态编译 · 按机型定制版

在 GitHub Actions 里交叉编译产出**纯静态的 tincd**，目标是直接丢进嵌入式路由器（OpenWrt / immortalwrt）跑，不需要在设备上装依赖。

和 [`tinc-build`](https://github.com/songqing1970-byte/tinc-build) 的分工：

| 仓库 | 定位 |
|---|---|
| `tinc-build` | 通用版：Alpine-musl 静态编译，aarch64 / armhf 两个架构，一个 workflow 全包 |
| `tinc-build-1006`（本仓库） | 按具体机型定制：针对每台路由器的 CPU 特性单独调 CFLAGS（`-mcpu` / `-mfpu` / `-flto`），一个机型一个 workflow |

## 工作流与机型对照

| Workflow | 目标设备 | 架构 / 编译参数 |
|---|---|---|
| `build-tinc-be3600.yml` | 小米 BE3600 | ARMv7 硬浮点，`-march=armv7-a -mthumb -mfpu=neon-vfpv3` |
| `build-tinc-be3600-v2.yml` | 小米 BE3600 | 同上，v2 迭代版 |
| `build-tinc-be3600-v2.1.yml` | 小米 BE3600 | ARMv7 硬浮点，`-mcpu=cortex-a53 -mfpu=neon-vfpv3` |
| `build-tinc-ax5400.yml` | 红米 AX5400（IPQ60xx） | ARMv7 硬浮点，`-mcpu=cortex-a53 -mfpu=neon-vfpv4` |
| `build-tinc-xiaomi4a-mipsel.yml` | 小米路由 4A 千兆（MT7621A） | MIPS32r2 小端，软浮点 |
| `build-tinc-xiaomi4a-mipsel-lto.yml` | 同上 | 同上，额外开 `-flto` 链接时优化 |

全部是 `workflow_dispatch` 手动触发，命名统一为 `build-tinc-{机型}.yml`，跑完在 Actions 的 artifact 里取二进制。

## 使用

1. Actions → 选对应机型的 workflow → Run workflow
2. 下载 artifact，解压出 `tincd-xxx-static`
3. 推到设备：`chmod +x tincd`，直接运行

> 注意：OpenSSL 的 `./Configure` target 也要跟着机型改（ARM 用 `linux-armv4`，MIPS 用 `linux-mips32`），只改 CFLAGS 会编出错架构的产物。
