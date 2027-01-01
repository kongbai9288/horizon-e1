<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/readme/title-dark.png">
    <img src="docs/media/readme/title-light.png" alt="Horizon" width="320">
  </picture>
</p>

<p align="center">
  <b>Minecraft 26.4.1，用 Rust 从零重写。</b><br>
  可直接游玩现有的存档和服务器。
</p>

<p align="center">
  <a href="https://playhorizon.dev/download"><img src="docs/media/readme/download-button.png" alt="下载适用于 Windows、macOS 和 Linux 的 Horizon 启动器" width="400"></a><br>
  <sub>你需要自备一份 Minecraft: Java Edition。请仅从 playhorizon.dev 或本仓库的 <a href="https://github.com/horizon-rust/horizon/releases">Releases</a> 下载 Horizon。其他来源均非 Horizon。参见<a href="docs/security.md#official-download-sources">官方下载来源</a>。</sub>
</p>

<p align="center">
  <a href="https://playhorizon.dev/docs/install"><b>安装指南</b></a> ·
  <a href="https://playhorizon.dev/docs/"><b>文档</b></a> ·
  <a href="https://playhorizon.dev/mods"><b>模组</b></a> ·
  <a href="docs/design/mod-api/roadmap.md"><b>模组 API 路线图</b></a> ·
  <a href="#official-smp"><b>官方 SMP</b></a> ·
  <a href="https://discord.gg/playhorizon"><b>Discord</b></a>
</p>

<p align="center">
  <img src="docs/media/readme/hero-lookout.webp" alt="从一座木制瞭望台看到的玩家视角：一位身穿钻石甲的朋友蹲在边缘，身后一只苦力怕正闪白，另一位朋友骑着马在下方房屋之间穿行，森林、雪峰与大海一直延伸到地平线" width="100%">
</p>

<p align="center">
  <img src="docs/media/readme/signs.webp" alt="三块木牌：启动速度比加了模组的 Java 快 3.5 倍，帧率比装了 Sodium 的 Java 高 38%，以及一套可把你的模组移植到 Rust 的模组 API" width="100%">
</p>

<p align="center">
  <sub>*<a href="benchmarks/perf/windows-9800x3d-5080-2026-10-29.md">2026 年 10 月基准测试</a>，Horizon v0.2.97 对比安装了 Sodium、Lithium、FerriteCore 和 ImmediatelyFast 的 Java Edition 26.3，平台为 Ryzen 7 9800X3D 搭配 RTX 5080。更多机器数据见<a href="https://playhorizon.dev/benchmarks">基准测试页面</a>。</sub>
</p>

<h2 align="center">官方 SMP</h2>

<p align="center">
  我们的社区生存服务器 <code>play.playhorizon.dev</code> 运行在 Horizon 自家的 Rust 服务端上。<br>
  欢迎所有人用 Horizon 或兼容 26.4.1 的客户端加入。
</p>

<h2 align="center">你能获得什么</h2>

· 原版 Minecraft： 所有维度下的生存、创造和极限模式，包含原版地形、生物、村民和红石。你现有的世界可以原样打开。
· 多人游戏： 加入原版和 Horizon 服务器，通过局域网游玩，或用邀请码与朋友共享本地世界。你也可以自行搭建服务器。
· 模组与光影： Horizon 自有的模组系统（内容模组、原生 Rust 模组、以及沙箱化的 WebAssembly .hmod 包）外加 WGSL 光影包。浏览模组目录、阅读模组开发手册，或查看模组 API 路线图。
· 超越原版： 最远 1,024 区块的地形视距、HDR、手柄支持、画质预设和动态光源。
· 专用服务端： 为高性能、低内存占用和近乎瞬时的启动而打造的 Rust 服务端软件。参见服务端基准测试。

<h2 align="center">你需要什么</h2>

· 自备一份 Minecraft: Java Edition。 Horizon 不附带任何 Minecraft 文件。请使用拥有 Java Edition 的 Microsoft 账号登录。启动器可以复用一份 26.4.1 安装，或从 Mojang 下载所需的文件。
· Windows、macOS 或 Linux： Windows 支持 x64 与 ARM64，macOS 12 及以上，Linux 支持 x86-64。

<h2 align="center">由 Horizon 团队打造</h2>

<table align="center">
  <tr>
    <td align="center" width="140"><a href="https://github.com/kacpherek"><img src="https://github.com/kacpherek.png?size=160" width="80" alt="Kacper"><br><b>Kacper</b></a></td>
    <td align="center" width="140"><a href="https://github.com/Online5277"><img src="https://github.com/Online5277.png?size=160" width="80" alt="Cosmic"><br><b>Cosmic</b></a></td>
    <td align="center" width="140"><a href="https://github.com/levzzz5154"><img src="https://github.com/levzzz5154.png?size=160" width="80" alt="levzzz"><br><b>levzzz</b></a></td>
    <td align="center" width="140"><a href="https://github.com/rdbtCVS"><img src="https://github.com/rdbtCVS.png?size=160" width="80" alt="rdbt"><br><b>rdbt</b></a></td>
    <td align="center" width="140"><a href="https://github.com/dezer-x"><img src="https://github.com/dezer-x.png?size=160" width="80" alt="Anthony S"><br><b>Anthony S</b></a></td>
    <td align="center" width="140"><a href="https://github.com/NikitaMGrimm"><img src="https://github.com/NikitaMGrimm.png?size=160" width="80" alt="Nikita"><br><b>Nikita</b></a></td>
    <td align="center" width="140"><a href="https://github.com/ludovic111"><img src="https://github.com/ludovic111.png?size=160" width="80" alt="Ludovic Marie"><br><b>Ludovic Marie</b></a><br><sub>创始人</sub></td>
  </tr>
</table>

<p align="center">
  <sub>以及所有曾做出贡献的人</sub><br><br>
  <a href="https://github.com/horizon-rust/horizon/graphs/contributors">所有为 Horizon 做出过贡献的人</a>
</p>

<p align="center">
  <sub>赞助方</sub><br><br>
  <a href="https://blacksmith.sh"><img src="docs/media/readme/blacksmith.png" alt="CI 由 Blacksmith 提供" width="280" align="middle"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://coderabbit.link/horizon">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/media/readme/coderabbit-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="docs/media/readme/coderabbit-light.png">
      <img src="docs/media/readme/coderabbit-light.png" alt="代码审查由 CodeRabbit 提供" width="260" align="middle">
    </picture>
  </a>
</p>

<p align="center">
  <a href="docs/native-client.md#run-from-a-checkout"><b>构建指南</b></a> ·
  <a href="docs/README.md"><b>开发者文档</b></a> ·
  <a href="CONTRIBUTING.md"><b>参与贡献</b></a> ·
  <a href="GOVERNANCE.md"><b>项目治理</b></a> ·
  <a href="https://opencollective.com/horizonrust"><b>赞助</b></a>
</p>

<sub>对于项目的原创工作，Horizon 以 GNU LGPL 第 3 版或更高版本 发布。在从 MIT 迁移之前合入的代码仍可依据 MIT 许可证 获取。依赖项遵循各自的许可证，详见声明文件。由 Ludovic Marie 创立，由 Horizon 团队及其贡献者共同打造（GitLab 时期：鸣谢）。你可以在 Open Collective 上支持本项目（由 Open Source Collective 提供财务托管），每一笔收入和支出均公开透明。</sub>

<sub>非 Minecraft 官方产品。未经 Mojang 或 Microsoft 批准或与之关联。Minecraft 是 Mojang Synergies AB 的商标；其代码与资源依据 Minecraft EULA 归 Mojang 和 Microsoft 所有。</sub>