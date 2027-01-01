# 为 Horizon 做贡献
感谢你的帮助。Horizon 是用 Rust 重写的 Minecraft: Java Edition 26.4.1，而塑造一切的核心规则是：**它像原版一样可玩**：首先完全像原版，然后在玩家能受益的地方做得更好（[先原版，后更好](#vanilla-first-then-better)）。本页简要介绍我们的工作方式；欢迎在 [Discord](https://discord.gg/playhorizon) 上提问。
该仓库包含游戏和启动器，以及用于构建、检查和发布它们的工具、测试和文档。在开始工作之前，请先查看 [开放问题](https://github.com/horizon-rust/horizon/issues) 并 [认领任务](#claim-before-you-start)。这个
[网站](https://playhorizon.dev) 位于 [horizon-site](https://github.com/horizon-rust/horizon-site)。
其 API 参考文档来自本仓库的 `docs/api/`。

- **Bug** 请提交到 [GitHub Issues](https://github.com/horizon-rust/horizon/issues)。请包含复现步骤、你的预期结果、实际发生的情况、你的 Horizon 版本以及操作系统。
- **Mod-first 设计。** 将专用算法保留在共享的 Rust 库中，将已完成的功能放在 Mod 中。对于新的 Mod API、平台功能或内置玩法，在认领或编写代码之前，请先[提出最小的缺失原语](docs/design/mod-first.md)，即使是小 PR 也是如此。请先查看[Mod 开发路线图](docs/design/mod-api/roadmap.md)和[API 方向](docs/design/mod-api/direction.md)。
- **其他想法** 请提交到 [Discord](https://discord.gg/playhorizon) 的 #suggestions 频道，或提交带有 `suggestion` 标签的 Issue。

**与 Mod 相关的 Pull Request 也在这里提交，与其他 Pull Request 一样。** 这涵盖 Mod API、面向 Mod 的原生钩子和事件、原生 Mod、内容 Mod（`.hmod`）、Mixin、Wasm Mod、`cargo horizon-mod`、`horizon-mods`、Mod 构建和注册表，以及它们的文档（[mods](docs/mods.md）、[Modding Roadmap](docs/design/mod-api/roadmap.md)、[native mods](docs/native-mods.md)）。
## 构建它
- **前置条件：** Rust（稳定版）、Python 3.11+、JDK 25、git 2.38 或更高版本；在 Linux 上还需要 ALSA 和 udev 头文件（`libasound2-dev libudev-dev`；Void Linux：`base-devel pkg-config alsa-lib-devel eudev-libudev-devel`）。
- **资源：** Horizon 不会下载游戏；它会使用你自己的 Minecraft 26.4.1 副本准备资源，如 [Build from source](docs/native-client.md#run-from-a-checkout) 中所述。
- **命令：** ```sh cargo run --release -p horizon-prepare -- --prepare --server-jar ~/Downloads/server.jar cargo run --release -p horizon-game ```
- **启动器：** 它有自己的 Cargo 工作区，位于 `launcher/` 中（`cd launcher && cargo run`；在 NixOS 上，先运行 `nix-shell`）。
## 先原版，再更好
Horizon 分两个阶段实现这一目标。首先，它完全像原版一样运行；这正是 parity 工作的目的。然后它
在原版玩家能从中受益的地方，Horizon 会进行改进，主要是速度：帧率、TPS、加载和内存。
只要原版有某项功能，原版就是规范，甚至包括随机调用的顺序。这里的“一致性”是指：
Horizon 对相同输入会给出与固定版本 26.4.1 的客户端和服务器相同的结果，并通过一个 **测试框架** 进行检查：一个 `tools/test_*_parity.py` 脚本，它会针对真实游戏运行一个小型 Java 预言机，并针对 Horizon 运行一个 Rust 探针，然后比较它们的输出。
- **在编写 Horizon 的代码之前，先阅读原版代码。** `tools/rea_vanilla.py` 会查询固定版本的字节码：`python3 tools/rea_vanilla.py method net.minecraft.world.level.block.DispenserBlock dispenseFrom`。请在你的拉取请求中说明你遵循了哪些原版类和方法。
- **一个版本：26.4.1。** 一致性工作以 26.4.1 为目标，直到其一致性达到良好水平，优先处理红石。目前不要打开将 Horizon 迁移到更新 Minecraft 版本的拉取请求；要加入更新版本的服务器，请在它们前面放置一个 Via 代理（ViaVersion、ViaProxy）。
- **原版行为的移植会附带测试框架**，无论是新建还是扩展，这样后续更改就不会无声地破坏它们。[一致性工作流](docs/parity-workflow.md）展示了 harness 的运行方式；复制一个附近的 harness 即可。对于原版没有可比项的内容（Horizon 自身功能、性能优化、重构），不需要 harness：只需一个 Rust 测试来验证变更后的行为，或提供变更前后的数据。
- **Horizon 自身功能**（启动器、新菜单）遵循[设计系统](docs/design-system.md)，并在会改变原版外观的地方默认关闭。
- **三层：引擎、平台、Horizon。** - 原版代码从不依赖平台（模组、着色器包、HDR、设置系统）或 Horizon（其附加功能、外观装饰、商店、官方服务器、遥测数据）。- 平台从不依赖 Horizon。- Horizon 只使用平台，从不使用引擎：它将位于自己的仓库中。[docs/layers.md](docs/layers.md) 说明了新功能应放在哪里；CI 会检查依赖关系。
- **玩家运行的所有代码都是 Rust。** Python 和 Java 可用于 `tools/` 中的开发工具和 harness 驱动，但绝不能用于