Horizon 原生客户端

horizon-client 是 Minecraft Java Edition 26.4.1 的可玩 Rust 客户端。它在工作线程上围绕玩家流式加载世界，渲染所有原版方块模型并带平滑光照和生物群系着色，并以每秒 20 tick 运行经过验证的玩家物理、生命值和饥饿系统。你可以按照原版硬度/工具规则进行挖掘，从方块战利品表中收集掉落物，放置方块，在 2×2 物品栏网格或工作台上合成，并以原版的 Anvil 格式保存和重新加载世界。

通过启动器获取客户端。关于我们如何与原生版本对比行为，请参阅对等性工作流；关于当前限制，请参阅已知问题。

在 Windows 上，启动器为每个游戏主目录使用稳定的可执行文件路径，跨越发行版和原生模组更新。其私有运行时副本位于启动器数据文件夹下的 run/<home key>/game/；已安装的版本保持不变。向其他机器开放世界仍可能需要一次初始的 Windows 防火墙权限。启动器不会创建防火墙规则或更改网络配置文件设置。

找到最佳图形设置

从标题屏幕打开 Options → Video Settings → Graphics Benchmark。基准测试只更改两个设置：渲染距离和图形 API。GPU 剔除在每个试验期间都保持 Auto，从不更改，远处地形、着色器、渲染分辨率、模拟距离、呈现模式、工作线程和预算也同样不变。

Find my best settings 在一个渲染距离下比较此系统提供的每种图形 API（Linux 上的 Vulkan 和 OpenGL，Windows 上的 DirectX 12、Vulkan 和 OpenGL，macOS 上的 Metal），然后在第二个距离下测量最佳 API。它将帧时间对渲染距离进行拟合，以预测每个预设的目标在何处达成，并用真实试验检查该距离。Run thorough benchmark 测量到渲染距离 64 并重复每次测量。它尝试的渲染距离是从 8 起的 4 的倍数。每个试验都是自己的游戏进程，因此某个 API 崩溃只会跳过该试验。GPU 没有适配器的 API 显示为“Not supported by this GPU”，并在下次跳过。

首次运行会生成一次基准测试世界（“Preparing benchmark world”），并将其保存在游戏文件夹的 graphics-benchmark/ 下；每个试验都会得到一份副本。新的游戏构建会重新生成它。Quick 生成到渲染距离 32 并计时：如果以该速度到达 64 所需的额外区块耗时少于一分钟，它会继续到 64，因此 quick 可以测量最多到 64 的真实试验。否则它停留在 32，并将任何更高的距离标记为估计值。当 RD 32 试验加载缓慢时，Quick 也会在 32 停止。Thorough 始终到 64。

由此产生三个预设，并排显示渲染距离和几句简短说明，指向某个预设时显示完整理由：

· Performance：最高帧率，渲染距离为 8，除非连 8 都无法保持 60 FPS。
· Balanced：1% low 保持 60 FPS 且平均值保持显示器刷新率的最高渲染距离。
· Quality：1% low 保持 60 FPS 的最高渲染距离（最多 64）。

如果没有渲染距离能达到 60 FPS，页面会说明并提供一个最快选项。速度差异小于测量噪声的两个 API 不进行排名：Horizon 已在使用的那个保持不变。每个试验列在预设下方，格式为“平均 FPS | 1% low FPS”，当 1% low 保持 60 时为绿色，从 30 起为橙色，低于则为红色；指向某个试验可查看其范围、卡顿以及是 CPU 还是 GPU 拖了后腿。测量时让 Horizon 停留在标题屏幕：另一个世界或游戏会扭曲比较结果。

基准测试会打开带有各自设置的独立工作窗口。如果某个试验崩溃或超时，Horizon 会跳过该组合。如果你关闭 Horizon 或它崩溃了，下一个标题屏幕会从停止处继续。保存的结果是相对于实例、GPU、驱动程序和游戏构建的本地结果。更新后，请再次运行以获得当前推荐。

在你按下某个预设之前不会有任何更改。新的图形 API 在下次启动游戏时生效。Undo benchmark settings 如果在应用后设置未被手动更改，则恢复之前的设置。

musl Linux：手动安装

在 x86-64 musl 发行版上，当可用时，从 Nightly 发布下载 horizon-linux-musl-x86_64.tar.gz。此可选构建如果构建失败则会被省略。启动器不会安装或更新它。其桌面游戏体验和原版对等性仍未验证；请参阅 musl 构建限制。

你需要一个可用的 X11 或 Wayland 桌面、musl、libgcc、ALSA 和 libudev。对于 Vulkan，请同时安装加载器（libvulkan.so.1）和你的 GPU 驱动程序。在 Alpine 上，常见的运行时包是：

```sh
sudo apk add musl libgcc alsa-lib eudev-libs vulkan-loader
```

请单独为你的桌面安装相应的 Mesa/Vulkan 驱动程序和窗口系统库；OpenGL 还需要一个可用的、兼容 musl 的 OpenGL/EGL 栈。NVIDIA 的专有用户空间驱动程序需要 glibc，无法被此构建加载；请参阅 Alpine 的 GPU 要求。

资源准备需要一个兼容 musl 的系统 JDK 25（包括 java 和 javac）。Mojang 捆绑的 Linux Java 运行时需要 glibc。请从你的发行版或其他兼容 musl 的提供方安装 JDK 25，将 JAVA_HOME 设置为该 JDK，并检查 "$JAVA_HOME/bin/java" -version。你还需要你自己的 Minecraft Java Edition 26.4.1 安装及其服务器 jar。请自行从该版本的启动器 JSON 中的 downloads.server.url 下载服务器 jar。Horizon 的准备程序不会下载它。

解压归档，并在其文件夹内使用你的实际路径运行以下命令：

```sh
./horizon-prepare --prepare --minecraft-dir /path/to/minecraft --server-jar /path/to/server.jar
./horizon-prepare sounds --minecraft-dir /path/to/minecraft
./horizon-client --resources "$PWD/.local/horizon-client/26.4.1"
```

sounds 命令从你的 Minecraft 安装的资源存储中复制声音。如果该存储不完整，请先通过你的 Minecraft 启动器获取缺失的资源。准备细节和其他布局如下所述。

更新是手动的：下载并解压下一个 musl 归档，准备其资源，并使用该版本的程序。将你的存档放在单独的 HORIZON_HOME 中，并让每个版本指向它。更新前备份存档。捆绑的 horizon-server 也拒绝自动更新，因为服务器更新归档使用 glibc。缺少 musl 归档并不是在 musl 系统上安装 glibc 归档的理由。

FreeBSD

在 FreeBSD x86-64 上，支持的目标是 FreeBSD 15.1 或更新版本，其中 libc 包含 renameat2。Horizon 在运行时解析该符号，因此构建也能在较旧的 FreeBSD 发行版上链接和启动：在符号缺失的地方，文件发布回退到硬链接，目录发布回退到其创建目录声明。没有硬链接的文件系统需要 FreeBSD 15.1 才能使用这些路径。从检出中构建客户端并使用原生目标。完整桌面构建需要 ALSA 和 libudev 库（pkg install alsa-lib libudev-devd）以及可用的 Vulkan 驱动程序；--no-default-features 构建无头服务器，不需要它们。启动器目前没有官方的 FreeBSD 二进制文件。

FreeBSD 根据 RLIMIT_STACK 设置主线程栈大小。Horizon 在需要时提高其软限制并重新执行；如果硬限制太低，请用 ulimit -Hs 提高它。不要设置 LIBPTHREAD_SPLITSTACK_MAIN，它会将主栈减少到 4 MiB 并阻止 guest 模组启动。

从检出运行

使用当前稳定版 Rust（1.95 或更新）和 JDK 25（Python 3.11+ 仅用于开发测试工具）。检出从不下载游戏：资源准备导入你自己的副本（来自官方启动器安装的 26.4.1 客户端，以及你自行下载的 26.4.1 服务器 jar），根据固定的校验和进行验证，对这些 jar 运行原版的数据生成器和小型导出器，并将 jar 的资源和数据提取到被忽略的 .local/horizon-client/26.4.1/。声音（约 380 MB）由 horizon-prepare sounds 从你启动器的资源存储中复制，每个文件根据资源索引的 SHA-1 进行检查。准备过程还会尝试用该资源存储中的完整纹理替换 JAR 的灰色 1×1 标题全景占位符。如果存储缺失或不完整，准备过程会记录警告并保留占位符。要稍后导入全景而无需重新运行 Java 导出器，请运行 horizon-prepare panorama（或在检出中运行 cargo run --release -p horizon-prepare -- panorama）。使用不同的 Minecraft 安装时传入 --minecraft-dir PATH。准备好的资源是私有的；切勿提交它们。

准备工具是 horizon-prepare（crates/horizon-prepare，Rust）：它不需要 Python，只需要 JDK，用于调用 Mojang 自身代码的小型导出器。发布文件夹将其与 horizon-client 一起提供，启动器用它进行准备，并在准备过程中复制声音。

--output DIR 将资源放在别处（导出器的临时文件保留在版本文件夹的 .local/ 中），适用于准备和资源命令。horizon-prepare --check 在资源对本准备程序完整且最新时以 0 退出，否则在 stdout 上打印每个缺口及其填补命令并以 1 退出。它无法检查时也以 1 退出，并在 stderr 上显示 error:（例如没有 research-lock.json）。它不运行 Java 也不读取任何游戏文件：它测试存在哪些文件以及它们是为哪些版本制作的，而不是它们的内容，因此怀疑损坏的启动器会重新准备。准备过程会在 [此处文本截断] 时用准备程序的 OUTPUT_VERSION（horizon-prepare.json）标记其资源。
