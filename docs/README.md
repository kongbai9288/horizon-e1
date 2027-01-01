# Horizon 文档
要游玩，请使用[启动器](../launcher/README.md)；项目网站是[playhorizon.dev](https://playhorizon.dev)。这些页面面向开发者、模组制作者和服务器运营者。如需报告错误、提出修改建议或选择任务，请参阅[贡献指南](../CONTRIBUTING.md)。
## 从这里开始与工作流程
- [AGENTS.md](../AGENTS.md) 和[架构](architecture.md)：crate 布局、`Game` 组织方式，以及各区域由哪个测试框架检查。
- [从源码构建](native-client.md#run-from-a-checkout)：使用你自己的 Minecraft 26.4.1 副本准备资源，并通过 `cargo run` 运行。
- [无需 Java 的准备](prepare-without-java.md)：`horizon-prepare pack-facts` 会一次性写入计算好的表格，而 `assemble` 会在没有 JDK 的机器上，将它们与你的客户端 jar 和资源文件合并。
- [Horizon 的构建方式](how-horizon-is-built.md)：谁负责编写 Horizon、变更如何接受检查，以及它为何可以安全运行。
- [层级](layers.md)：引擎、平台以及 Horizon 的依赖边界，Horizon crate 如何接入，以及 CI 如何强制执行这些边界。
- [Forking](forking.md）：`horizon-extras` 功能（外观、好友、Horizon 设置）、不构建该功能，以及针对分叉版本的 Microsoft 登录规则。
- [发布流程](release-flow.md)：拉取请求检查、合并以及自动夜间版发布。
- [版本管理](versioning.md)：从 0.2 开始的发布编号（`v0.2.x`、`launcher@0.2.x`、夜间版标签）以及从 0.2 之前版本的安装进行升级。
- [运维](operations.md)：在没有代理运行时手动运行 Horizon——合并、发布、离线运行器、模组注册表、Kira、官方服务器以及安全。
- [安全](security.md)：保护代码、CI 和自动发布免受不可信输入的影响。
- [范围限定源码审查](security-reviews.md)：`docs/security-reviews/` 中的 JSON 记录，用于记录审查者在特定提交和文件哈希处检查了哪些内容。
- [构建时间](build-times.md)：`tools/build_times.py`，用于测量冷启动和增量 crate 构建以及关键路径。
- [调优发布构建](tuned-build.md)：`tools/tuned_build.py` 配置文件引导优化（PGO）构建及其权衡。
- [已知问题](known-issues.md)：按发布跟踪的玩家端问题，并在 PR 修复后移除。
## 游玩与客户端

- [原生客户端](native-client.md)：选项、控件、musl Linux 安装、专用服务器使用、`horizon-ctl` 脚本编写、打包和架构。
- [图形](graphics.md)：图形设置界面（页面、搜索、说明）和图形基准测试说明。
- [HDR 与渲染通道](hdr-passes.md)：色彩和通道要求，以便放大、抗锯齿、帧生成、后处理效果和截图能够保留 HDR。
- [控制器](controllers.md)：PlayStation、Xbox、Nintendo Switch Pro 和 Steam Deck 的操控、模拟移动以及输入层。
- [附加功能](extras.md)：可选的内置功能（动态光源、自动重连）以及已移至官方模组的功能。
- [PvP 与 HUD](pvp.md)：面向 PvP 玩家的可选客户端设置（自定义准星、方块轮廓、命中颜色、HUD 组件）以及公平竞技边界。
- [外观](cosmetics.md)：仅限 Horizon 的可选外观、表情和徽章——规则、服务协议和设置。
- [与好友游玩](play-with-friends.md)：邀请码、加密隧道以及无需端口转发即可共享本地世界的中继服务。
- [旁白](narrator.md）：原版文本转语音（`Ctrl+B`）、平台语音、`horizon-ctl` 旁白，以及与原版的其余差异。
- [资源包](resource-packs.md)：26.4.1 资源包可以更改哪些内容、Horizon 是否会遵循这些更改，以及验证方法。
- [Realms 可用性](realms-availability.md)：原版的 Realms 检查、其五种结果、缓存，以及测试消费者。
- [翻译](translations.md)：覆盖约 85 种语言，并对机器生成的字符串进行人工审核。
**菜单：** 每个界面都遵循原版（标题、世界列表、创建世界、多人游戏、选项、暂停），但 Horizon 的图形设置除外，它使用设计系统的 Blocks 调色板绘制。Horizon 自己的设置依附于原版的“选项”：打开“**视频设置...**”可进入图形设置和着色器包，打开“**控制 → 控制器设置...**”可进入控制器设置，而“**模组...**”和“**Horizon 设置...**”则占据“选项”网格的最后两个位置。标题界面和暂停菜单中的“好友”按钮会打开“加入好友”和“与好友一起玩”（[play-with-friends.md](play-with-friends.md)）。
## 模组开发与 API
- **[模组开发路线图](design/mod-api/roadmap.md)**：当前 mod 作者可以发布的内容、下一步将解锁哪些旗舰 mod 原型，以及后续会推出什么。
- **[Horizon Mods Hub](mods.md)**：内容、原生 Rust 和 WebAssembly `.hmod` 包、官方模板、注册表以及 Java 桥接策略的概述。
- **[The Modding Book](modding/src/introduction.md)**：构建、测试和发布 Horizon mod 的实操手册。
- **[Where the mod API is going](design/mod-api/direction.md)**：钩子、s 的架构原则