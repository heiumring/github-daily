# GitHub 领域日报 · 2026-12-31

生成时间：2026-12-31 07:37（北京时间）。数据拉取开始于 2026-12-31 07:33:19（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-12-01（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-24 及之后有推送、总 star > 3。轮换页 `page = (当年第 365 天 mod 4) + 1 = 2`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 6 到第 10 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [opendatalab/MinerU](https://github.com/opendatalab/MinerU) 把复杂的 PDF、扫描件和 Office 文档收成可供大模型使用的 Markdown 或结构化 JSON。领域：AI。总 star 89677，24 小时新增 star 487。它是今日热度里唯一的领域命中。
2. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 给编程代理一套三维建模程序，用短脚本做出带检查的网格和 CAD 文件。领域：AI。总 star 42496，没有 24 小时新增数据。它仍排在 AI 新项目第一。
3. [Skeegan123/bloodspatial](https://github.com/Skeegan123/bloodspatial) 在本机把照片或未拼接的 360° 视频收成三维场景，并训练高斯泼溅。领域：自动控制 Control。总 star 50，没有 24 小时新增数据。它新进入自动控制新项目前 5。

今日热度页解析到 16 条，领域命中 1 条。页面上 24 小时新增最高的是 [cursor/plugins](https://github.com/cursor/plugins)，stars today 2631；描述是插件规范和官方插件，没有领域关键词。其次是 [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)，stars today 2252；“Agent skills” 不等于 `ai-agents`。新项目窗口起点从 2026-11-30 移到 2026-12-01，常青推送窗口从 2026-12-23 移到 2026-12-24，常青页从第 1 页换到第 2 页。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 12348，今日是 12441。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 16 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条。清单类排除 0 条。页面顺序不是严格按 stars today 降序，未命中列表已重排。`opendatalab/MinerU` 与 `OpenBMB/VoxCPM` 的 stars today 都是 487，命中条目写在本节，未命中条目写在数据源状态。

### AI

- [opendatalab/MinerU](https://github.com/opendatalab/MinerU)
  - 说明：把复杂的 PDF、扫描件和 Office 文档收成可供大模型使用的 Markdown 或结构化 JSON，抽出正文、表格、公式和插图，而不必先手工拆页。搜索描述写的就是把这类文档变成 LLM-ready 的 markdown/JSON。README 写当前是 MinerU 4.5，并写 Standard 在 OmniDocBench 1.6 上是 95.71，在 Real5-OmniDocBench 上是 95.07，在 Wild-OmniDocBench 上是 91.85。这些是 README 的数字，不是本次实测。许可证写基于 Apache 2.0，另有附加条件。页面没有 topics，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：89677
  - 24 小时新增 star：487

嵌入式、功率器件、电力电子电源、自动控制在这 16 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发蜂窝信号，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的套接字。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 标题写成 4G 和 5G；任意 ESP32-S3 都应能用，框架徽章是 ESP-IDF 6.1.1；默认固件是只收的扫描器，扫描器不含发射代码。进度表写 4G 手机做到 85%，4G 小区做到 79%，5G 手机做到 14%，5G 小区做到 80%；表下写明部分完成或只在自家板子之间互通的格子按 0 计。同一页写移动频率属于运营商，未经许可发射几乎到处都违法，支持的用法是屏蔽实验室里接到有权使用的测试基站。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：12441
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1348
- [Het-Bhavsar/loop0](https://github.com/Het-Bhavsar/loop0)
  - 说明：做一条没有屏幕的开源腕带，把脉搏光、心电、运动和皮肤温度的原始数据留在带子上，再经蓝牙按公开格式交给佩戴者，而不只交出厂商算好的分数。搜索描述写的就是这块腕带，以及板子、外壳、固件和 SDK。README 写处理器是 Ambiq Apollo4 Blue Plus，固件目录写带子一侧用 Zephyr；并写原始信号按计算大约能存 23 天。同一页写这是研究用途，不是医疗器械。进度表写原理图已完成，板子还没有厂家确认，固件在电脑上对着芯片模型通过测试并能编译，但从未在真芯片上跑过；第一只带子还没有做出来。台架表写用 Analog Devices 评估板在作者手腕上测到干净脉搏，和作者的 WHOOP 相差不到 2 bpm，并写这是一个人、一次对照，用的也不是 LOOPØ 自己的传感器板。这些是 README 的说法，不是本次实测。硬件和结构写 CERN-OHL-S v2，固件、SDK、协议和手机应用写 Apache 2.0。话题含 `zephyr`。烧录和佩戴步骤不写入正文。`created_at` 为 `2026-12-24T21:01:54Z`。
  - 领域：嵌入式 Embedded
  - 总 star：784
- [Keven-Crick/esp32-space-observatory](https://github.com/Keven-Crick/esp32-space-observatory)
  - 说明：用一块便宜的 ESP32-C6、一张贴纸天线和一扇窗，只收不发地听卫星和附近基站向所有手机公开广播的系统信息，并在本机页面上画出头顶的天空，而不能去解通话、短信或其他加密的私人流量。搜索描述写的是用 6 美元的 ESP32-C6 和贴纸天线听卫星，并写固件只收不发。README 写这是被动扫描：测无线电能量，读公开、未加密的广播，首先是每个小区发给所有手机的系统信息；并写任何版本都不会加入发射。同一页写没有本地运营商开通相应卫星直连服务的地方，同一块板仍可扫附近的 LTE、5G、蓝牙、Wi-Fi 和频谱。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0，Linux 模块是 GPL-2.0。话题含 `esp32`，描述也含 `esp32`。频率、烧录和接入步骤不写入正文。`created_at` 为 `2026-12-25T23:05:16Z`。
  - 领域：嵌入式 Embedded
  - 总 star：753
- [HeroesLament/newmodem](https://github.com/HeroesLament/newmodem)
  - 说明：用一份不依赖操作系统、运行时也不用堆和浮点的 Rust 程序，把 ESP32-S3 或一台电脑做成 5G NR 手机，从找小区、登记到发出数据包，而不必另加一块调制解调器芯片。搜索描述是 “Rust 5G NR phone (UE) for the ESP32-S3, an iteration on NoModem”。README 标题写的是 nrwave，并写它在仿真里、以及在带自己射频的 ESP32-S3 上隔空，都能对一个 OCUDU 小区完成登记和 ping，还能按小区的命令、根据自己的测量报告在两个小区之间切换。同一页写这是单独的 Rust 实现，和 NoModem、esp-sdr 不共享代码，只从它们那里了解过硬件事实；开发板是 Waveshare ESP32-S3 工业控制器，任何在 Wi-Fi 口接了天线的 ESP32-S3 都应能用。发射之前那一节写这是实验，在某个频段上发送需要执照或屏蔽室。这些是 README 的说法，不是本次实测。许可证写 MIT 或 Apache-2.0，可任选。话题为空，靠描述里的 `esp32` 计入。烧录、频点和接入步骤不写入正文。`created_at` 为 `2026-12-20T21:00:27Z`。
  - 领域：嵌入式 Embedded
  - 总 star：591
- [lipanlp/Tesla-P4CAN-Ultra](https://github.com/lipanlp/Tesla-P4CAN-Ultra)
  - 说明：给特斯拉准备一套跑在 ESP32-P4 上的三路 CAN 固件，用来在车上查看电池健康和行车状态，而不必另买一套专用诊断盒。搜索描述写的是 ESP32-P4 三路原生 CAN 增强固件，并点了双环电池健康看板和中文 CAN 抓包。README 写当前版本是 `v3.48.9-Ultra`，电池健康体检是双环只读；并写固件和实验性车控只供封闭场地与台架研究，涉及辅助驾驶、召唤和自动泊车的功能要求驾驶员全程接管。许可证写 GPL-3.0。话题含 `esp32` 与 `can-bus`，所以完整条目放在嵌入式；话题含 `bms`，电力电子一节一行带过。这条来自电力电子新项目检索，不在嵌入式本查询前 5。解锁、注入、刷写和接线步骤不写入正文。`created_at` 为 `2026-12-06T05:46:37Z`。
  - 领域：嵌入式 Embedded
  - 总 star：97

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一套三维建模程序，用几行文字描述零件，得到经过检查的模型和 CAD 文件，而不必为这些步骤启动 Blender，也不需要 GPU。搜索描述仍为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 写本机程序各不到 9 MB，或 3 MB 的 WebAssembly；许可证徽章是 MIT。同一页写更早一版用 12 个模型测过，三试之内通过率 95.5%，对照 Blender 的 Python 接口是 79.1%。这些是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。搜索描述里的 1.2 MB 和 README 写出的体积不一致，正文以 README 为准。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：42496
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：8504
- [future-agi/omega](https://github.com/future-agi/omega)
  - 说明：给要连续跑几个小时、跨过崩溃、还能组成小队的代理准备一套 TypeScript 框架，让人交出目标和工具之后，代理按日程和事件自己往下做，而不是一轮问答就结束。搜索描述是 “Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)”。README 写代理、工具和团队用 TypeScript 定义，需要 Node.js 22.18 或更新；Python 一侧用客户端去调用已经起来的服务。同一页写它面向一直在线的代理：可以按 webhook、日程和睡眠时段的记忆整理醒来，并用持久工作流跨过崩溃。许可证徽章是 Apache-2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。README 里的内部评测数字写明不是独立审计，正文不把它们写成实测。安装命令不写入正文。`created_at` 为 `2026-12-10T07:24:56Z`。
  - 领域：AI
  - 总 star：8153

### 功率器件 Power Devices

- [MMNT-ai/CMOS-Analog-Design-Cadence](https://github.com/MMNT-ai/CMOS-Analog-Design-Cadence)
  - 说明：用 Cadence Virtuoso 做一套模拟 CMOS 课程作业，先对照两只 NMOS 的阈值和本征增益，再搭差分对和共源共栅放大器，用来把器件特性和放大器指标放在同一份仿真记录里。搜索描述写的是 MOS 器件表征、差分对放大器（20.5 dB、共模抑制比 53 dB）和共源共栅放大器（增益 37.25 dB、带宽 1.04 MHz）。README 写差分对仿真增益是 20.5 dB、共模抑制比 53 dB；共源共栅在 1 pF 负载、1 MHz 带宽约束下，仿真增益 37.25 dB、带宽 1.041 MHz；再用一种直流和交流阻值不同的负载想法，增益到 45 dB。这些是 README 的数字，不是本次实测。许可证写 MIT。话题含 `mosfet`。打开原理图库需要同一套 PDK 的 Virtuoso，步骤不写入正文。`created_at` 为 `2026-12-24T20:39:00Z`。
  - 领域：功率器件 Power Devices
  - 总 star：4

### 电力电子电源 Power Supply

- [lipanlp/Tesla-P4CAN-Ultra](https://github.com/lipanlp/Tesla-P4CAN-Ultra) — 见上方「嵌入式」完整条目。话题含 bms，此处不展开。领域：电力电子电源 Power Supply。总 star：97。这条来自电力电子新项目检索。

### 自动控制 Control

- [yandanshu/AA-LIO](https://github.com/yandanshu/AA-LIO)
  - 说明：给高速、几何退化、车流又密的公路隧道准备一套只在 CPU 上跑的激光雷达惯性里程计，进隧道后改按隧道轴线来估姿态，并把动态车辆从单帧里拿掉，而不让高度在长距离上漂走。搜索描述是 “AA-LIO: Axis-Aware LiDAR-Inertial Odometry for Dynamic and Geometrically Degenerate Road Tunnels”。README 写它在进入隧道后打开轴线感知分支：用轻量卷积网络判断是否在隧道里，估局部圆弧轴线，再在横截面上去掉动态交通，并把激光残差按轴向和非轴向分开归一。基准表写 GEODE 上三维绝对位姿误差 20.27–70.70 m、每帧 9.25 ms，HK-MEMS 上平均二维绝对位姿误差 24.28 m、每帧 17.62 ms。这些是 README 的数字，不是本次实测。许可证徽章是 BSD 3-Clause。话题含 `slam`。依赖写的是 ROS Noetic，话题里的 `ros` 不等于 `ros2`。编译和运行步骤不写入正文。`created_at` 为 `2026-12-14T13:57:18Z`。
  - 领域：自动控制 Control
  - 总 star：53
- [Skeegan123/bloodspatial](https://github.com/Skeegan123/bloodspatial)
  - 说明：在本机把照片或未拼接的 360° 视频收成三维场景，查看相机路径、补缺口，再训练高斯泼溅，用来做本地重建，而不把这一步交到云端。搜索描述写的是 Blood 里的本地三维重建和高斯泼溅，并写了双鱼眼、视觉 SLAM 和 macOS 查看器。README 写 BloodSpatial 仍在很早的开发阶段，扭曲或不准确的重建要先核对；并写 Apple M4 Pro 上 5 张 EPFL Fountain 照片的中位墙钟时间是 0.324 秒，得到 5/5 相机和 13425 个点，22 分钟的 Insta360 X5 步行是更早的一次运行，墙钟 11 分 30 秒，选出 2811/2811 个位置、767321 个点。同一页写这两次计时都不含泼溅训练。这些是 README 的数字，不是本次实测。许可证写 MIT。话题含 `slam`。描述里的 “visual SLAM” 是空格写法，不另计。构建和复现步骤不写入正文。`created_at` 为 `2026-12-25T18:42:49Z`。
  - 领域：自动控制 Control
  - 总 star：50

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 2 页，本页是各查询按总 star 排序后的第 6 到第 10 条。推送窗口是 2026-12-24 及之后，和 2026-12-27 那次第 2 页用的 2026-12-20 不是同一批候选。

### 嵌入式 Embedded

- [wled/WLED](https://github.com/wled/WLED)
  - 说明：用 ESP32 经 Wi-Fi 控制可寻址的彩色灯带、二维灯阵和 HUB75 面板。搜索描述写控制 WS2812B 等数字 RGB 灯。README 写有 200 多种内置效果，并写 ESP32 全系列含原版、S2、S3 和 C3。文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。许可证写 EUPL v1.2。话题含 `esp32`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：19394
- [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo)
  - 说明：把 Go 程序编译到单片机、WebAssembly 和体积更小的命令行工具上。搜索描述写基于 LLVM。README 写同一份闪灯示例可以不改就跑在 Arduino Uno、Circuit Playground Express 和 XIAO-ESP32S3 上。许可证写 BSD 3-clause。话题含 `esp32` 与 `stm32`。示例代码不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：18292
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)
  - 说明：让 Arduino 的写法和库能用在乐鑫 ESP32 系列芯片上。搜索描述是 “Arduino core for the ESP32 family of SoCs”。README 的芯片表把 ESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-H2、ESP32-P4、ESP32-S2、ESP32-S3、ESP32-S31 标成稳定支持；ESP32-C2 和 ESP32-C61 也支持，但要换成另一种构建方式。构建步骤不写入正文。话题含 `esp32`。
  - 领域：嵌入式 Embedded
  - 总 star：18089
- [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)
  - 说明：给 RepRap 一类的 3D 打印机提供固件，同一套代码兼顾 8 位和 32 位控制板。搜索描述写很多商品打印机出厂就带 Marlin。README 写 2.1 支持 32 位 ARM 和 8 位 AVR，最多 9 个联动轴、8 个挤出机，并写明当前这个分支是 2.1.x 的补丁分支，标题下写 “Not for production use. Use with caution!”。话题含 `esp32` 与 `firmware`。配置步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17719
- [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr)
  - 说明：面向资源受限设备的实时操作系统，从简单传感器做到物联网网关。搜索描述写它是可扩展、面向安全的 RTOS。README 写内核覆盖 ARM Cortex-A、Cortex-R、Cortex-M，以及 Intel x86、ARC、Xtensa、RISC-V、SPARC 和 MIPS。文件名是 `README.rst`。话题含 `embedded`、`rtos`、`zephyr` 与 `mcu`。构建步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17461
- [okalachev/flix](https://github.com/okalachev/flix) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：2671。这条来自自动控制常青检索，不在嵌入式本查询本页。

### AI

- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
  - 说明：用节点图把扩散模型的推理和生成串起来，让图像、视频、音频和三维的每一步参数都能单独换，而不是只给一个黑盒按钮。搜索描述写它是模块化的扩散模型界面和后端。README 写节点图覆盖图像、视频、三维、音频和文本，并写重点是本地消费级硬件。搜索描述里的 “fastest” 和 README 里的 “most optimized” 都是仓库自己的说法，不是本次实测。话题含 `pytorch` 与 `stable-diffusion`（按词边界计入 `diffusion`）。安装步骤不写入正文。
  - 领域：AI
  - 总 star：153991
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  - 说明：给编程代理一套做网站、作品集和看板的技能，用同一套版式、文案和浏览器检查，避免交上一页看不出行业的通用页面。搜索描述写的是艺术方向、参考图和浏览器检查。README 写当前是 Taste Skill 2.6，发行包指向 v2.6.0，并在页首放了 TasteCode：把这项技能做成带设计代理的桌面程序。检查器表写在无头 Chrome 里按 1440、1024、820、768 和 390 渲染。这些宽度是 README 的说法。许可证写 MIT。话题含 `ai-agents`。安装命令不写入正文。
  - 领域：AI
  - 总 star：135467
- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
  - 说明：给编程代理准备一个命令行，让它去读和搜索若干网站上的内容，而不必为每个站点单独接一套接口。搜索描述写的是给 AI agent 眼睛去看互联网，并点了 Twitter、Reddit、YouTube、GitHub、Bilibili 和小红书。README 写可以装进 Claude Code、Codex、Cursor 等代理，许可证徽章是 MIT，Python 要求 3.10 及以上。话题含 `llm-tools`，按词边界计入 `llm`。话题里的 `ai-agent` 是单数，不等于 `ai-agents`。话题里的 mcp 不是本次 AI 关键词。采集步骤不写入正文。
  - 领域：AI
  - 总 star：131233

### 功率器件 Power Devices

- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware) — 见下方「电力电子电源」完整条目。话题含 igbt，此处不展开。领域：功率器件 Power Devices。总 star：32。这条来自功率器件常青检索，不在电力电子本查询本页。

### 电力电子电源 Power Supply

- [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms)
  - 说明：给 ESPHome 做一个组件，经串口或蓝牙去监视极空电池管理系统，把电芯和保护状态接到家里的自动化里，而不必另开厂家应用。搜索描述写的是经 UART-TTL 或 BLE 监视和控制 JK-BMS。README 写软件版本不低于 6.0 的 JK-BMS 应能用这套协议；并写 BLE 选项 `JK02_24S` 和 `JK02_32S` 选的是帧格式，不是电池串数。同一页的接线图写通用 ESP32 或 ESP8266 板。这些是 README 的说法，不是本次实测。话题含 `jikong-bms`（按词边界计入 `bms`），描述也含 `bms`。搜索话题没有 `esp32`，分类不看 README 正文，不跨到嵌入式。接线步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：1084
- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware)
  - 说明：公开一套三相电压源逆变器的硬件设计，给电机驱动提供带独立安全协处理器和隔离栅极驱动的功率级，而不必从零画功率板。搜索描述写的是开源高功率三相 VSI，固件、RTE 和遥测在另一个仓库。README 写这是三相交流驱动用的电压源逆变器，控制板是双 MCU，带独立安全协处理器、全隔离栅极驱动和传感，以及双隔离 CAN；并写 C2 机箱的分析额定是连续 465 A、60 秒峰值 600 A，当前这套用 200 V 铝电解电容组。同一页写功率级是三相两电平 IGBT 桥，C2 推荐 600 V 的 CM600DY-13T。这些是 README 的说法，不是本次实测。话题含 `traction-inverter`（按词边界计入 `inverter`），所以完整条目放在电力电子；话题含 `igbt`，功率器件一节一行带过。话题还含 `motor-control`，同一仓库最多两节，自动控制不再单列。装配、放电和高压步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：32

### 自动控制 Control

- [RainerKuemmerle/g2o](https://github.com/RainerKuemmerle/g2o)
  - 说明：用一个可扩展的 C++ 框架去优化能画成图的非线性误差，给 SLAM 和光束法平差这类问题提供现成解，而不必每个新问题都重写一套求解器。搜索描述是 “g2o: A General Framework for Graph Optimization”。README 写当前实现覆盖若干种 SLAM 和 BA。许可证写 BSD，部分库另有 LGPL 或 GPL。话题含 `slam`。示例代码不写入正文。
  - 领域：自动控制 Control
  - 总 star：3491
- [luigifreda/pyslam](https://github.com/luigifreda/pyslam)
  - 说明：在一套 Python 环境里串起视觉 SLAM，单目、双目和 RGB-D 都能跑，并换用不同的局部特征、回环和稠密重建，用来试流水线而不是只跑一个固定算法。搜索描述写的就是这条混合 Python/C++ 流水线。README 标题是 v2.16.2。许可证写 GPLv3。话题含 `slam`。安装和数据集路径不写入正文。
  - 领域：自动控制 Control
  - 总 star：3467
- [okalachev/flix](https://github.com/okalachev/flix)
  - 说明：用通用零件从零做一台基于 ESP32 的四旋翼，给飞行控制的教学和研究一个能飞的最小系统。搜索描述是 “Making an ESP32-based quadcopter from scratch”。README 写固件大约 2000 行 Arduino，通信用 MAVLink，走 Wi-Fi 或 ESP-NOW；机架文件名是 flix-frame-1.1，写明用 3D 打印。话题含 `flight-controller`，所以完整条目放在自动控制；话题含 `esp32` 与 `firmware`，嵌入式一节一行带过。物料表里写了 MOSFET，分类不看 README 正文，搜索描述和话题都没有 `mosfet`，不跨到功率器件。焊接和接线不写入正文。
  - 领域：自动控制 Control
  - 总 star：2671

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 Tesla-P4CAN-Ultra（嵌入式完整，电力电子新项目一行）、flix（自动控制完整，嵌入式常青一行）、OpenVVVF/Hardware（电力电子完整，功率器件常青一行；自动控制因最多两节不再单列）。同一领域不再写第二行。`jonathanmuller/NoModem` 只出现在嵌入式新项目。搜索总 star 是 12441，低于嵌入式常青本页最低 17461，本次常青第 2 页没有它。`infiniflow/ragflow` 出现在今日热度页：热度页没有 topics，描述里的 RAG 是弱词，`agent-native` 不等于 `ai-agents`，也没有 `llm`。仓库 API 的话题含 `ai-agents`，但 A 块不按仓库 API 的话题补计。`Panniantong/Agent-Reach` 今日不在热度页，出现在 AI 常青第 2 页，靠话题 `llm-tools`。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`。下列 37 个仓库 HTTP 200：`opendatalab/MinerU`、`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`Het-Bhavsar/loop0`、`Keven-Crick/esp32-space-observatory`、`HeroesLament/newmodem`、`lipanlp/Tesla-P4CAN-Ultra`、`wrong-nebula/sculta`、`ACE-Music/ACE-Music-V1-Flash`、`future-agi/omega`、`Manas-H13/SIC-Ecommerce-MVK`、`MMNT-ai/CMOS-Analog-Design-Cadence`、`sickerine/sic`、`yandanshu/AA-LIO`、`Skeegan123/bloodspatial`、`wled/WLED`、`tinygo-org/tinygo`、`espressif/arduino-esp32`、`MarlinFirmware/Marlin`、`zephyrproject-rtos/zephyr`、`Comfy-Org/ComfyUI`、`Leonxlnx/taste-skill`、`Panniantong/Agent-Reach`、`Shubhamsaboo/awesome-llm-apps`、`OpenVVVF/Hardware`、`syssi/esphome-jk-bms`、`RainerKuemmerle/g2o`、`luigifreda/pyslam`、`okalachev/flix`、`vedderb/bldc`、`jslee02/awesome-robotics-libraries`、`rmingon/Cogless`、`SICKAG/sick_scan_xd`、`opencad-abu/SiCo`、`hexlet-volunteers/hexlet-sicp`、`SicuWave/SicuSDK`、`wlcrs/huawei_solar`。其中 `wled/WLED` 的文件名是 `readme.md`，`zephyrproject-rtos/zephyr` 的文件名是 `README.rst`，其余路径都是 `README.md`。另 118 次仓库 API 读取 HTTP 200。`chukwudiwhite/platformio`、`vinodsite8596/melodics-ultimate`、`bluestonepatch98/espressif-esptool`、`Craftloophill/3df-zephyr`、`Agarwal60/stm32cubeide`、`linhhidayat/zed-rules` 的仓库 API 是 HTTP 404，正文按本次搜索结果处理，不补昨日星数。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`esp32-space-observatory` 的频率、烧录和接入步骤未写入正文。`newmodem` 的烧录、频点和接入步骤未写入正文。`loop0`、`sculta`、`ACE-Music`、`omega`、`CMOS-Analog-Design-Cadence`、`AA-LIO`、`bloodspatial`、`WLED`、`tinygo`、`arduino-esp32`、`Marlin`、`zephyr`、`ComfyUI`、`taste-skill`、`esphome-jk-bms`、`g2o`、`pyslam`、`flix` 的安装、烧录、装配、配网或运行步骤未写入正文。`Tesla-P4CAN-Ultra` 的解锁、注入、刷写和接线步骤未写入正文。`OpenVVVF/Hardware` 的装配、放电和高压步骤未写入正文。`Agent-Reach` 的采集步骤未写入正文。`zword` 的逆向步骤未写入正文。`Decepticon` 的手法未写入正文。`nv-uefi-unlocker` 的解锁步骤未写入正文。`jailbreaks` 的清单内容未写入正文。`lumix-s5m2x-ai-af` 的刷写步骤未写入正文。`ChongYep/sicnu-edu-toolkit`、`yetone/alma`、`sai2fast/zword`、`Phamjie/klanghelm-dc1a`、`proxy-client-server/klanghelm-dc8c-3`、`Mut9u/dcent-os`、`1RHorizon/lumix-s5m2x-ai-af`、`nicholaslocascio/glassvoice`、`Sixxxb/Afterfield`、`tum-vision/OrthoSLAM`、`dvt3d/dc-sdk`、`DCMTK/dcmtk`、`postgrespro/rum`、`pbakaus/impeccable` 未读取 README，按搜索描述和名称词边界判断。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 16 条，规则命中 1 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 16 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 16 条，仓库集合和顺序相同。stars today 全部不变。总 star 有几条比第一次多 1 到 3：`cursor/plugins` 32583、`agent-sprite-forge` 14729、`Decepticon` 32026、`skills` 362343、`VoxCPM` 46666、`impeccable` 133965、`ragflow` 97190、`MinerU` 89680、`firecrawl` 226357、`superpowers` 346094、`nv-uefi-unlocker` 5799、`hermes-agent` 278190、`jailbreaks` 32896。正文用第一次解析的数字。今日页面本身有 16 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`cursor/plugins`（32580，2631；插件规范和官方插件，没有领域关键词）、`0x0funky/agent-sprite-forge`（14728，2252；把请求做成二维游戏素材的代理技能。“Agent skills” 不等于 `ai-agents`）、`BitterSecurity/Decepticon`（32025，2028；红队用的自主代理。手法不写入正文）、`mattpocock/skills`（362342，1703；工程师技能目录，没有领域关键词）、`physicsdolphin/nv-uefi-unlocker`（5797，1217；UEFI 预驱动里的显卡解锁工具。解锁步骤不写入正文）、`togg53192-cmd/jailbreaks`（32895，1158；越狱清单。清单内容不写入正文）、`pbakaus/impeccable`（133964，1077；给编程代理的设计用语，描述里的 AI 是弱词）、`thisnick/agent-wechat`（5772，978；页面描述写成已暂停，没有领域关键词）、`NousResearch/hermes-agent`（278188，779；会跟着人一起长的代理，描述没有领域关键词）、`infiniflow/ragflow`（97189，626；代理原生的检索库。描述里的 RAG 是弱词，`agent-native` 不等于 `ai-agents`）、`yushui2022/Moltskin-Browser`（2796，600；反检测指纹浏览器，描述里的 AI agents 是空格写法）、`obra/superpowers`（346092，580；代理技能框架，没有领域关键词）、`firecrawl/firecrawl`（226354，504；给代理接上网的知识库，描述没有领域关键词）、`OpenBMB/VoxCPM`（46663，487；多语言语音合成，没有领域关键词。它的 stars today 与命中的 MinerU 相同）、`coreyhaines31/marketingskills`（69903，409；营销技能，描述里的 AI agents 是空格写法）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。昨日热度里的领域命中是 0 条。昨日未命中列表里的 `Panniantong/Agent-Reach`、`Thysrael/Horizon`、`HeyPuter/everything`、`shinyobjectz/raea` 这次不在这 16 条里。仓库 API 的 `stargazers_count` 分别是 131233、24553、18796、8759。`Agent-Reach` 今日出现在 AI 常青第 2 页，搜索总 star 也是 131233。昨日 Trending 总 star 是 Agent-Reach 130199。这是页面总 star 和仓库 API 或搜索总 star，来源不同，不把差值写成今日新增。`opendatalab/MinerU` 昨日不在热度页，仓库 API 昨日星数是 89032；今日 Trending 总 star 是 89677，stars today 是 487。页面总 star 和仓库 API 星数来源不同，24 小时新增只采用今日页面的 stars today。

### B. 领域新项目（`created:>=2026-12-01 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-12-01 stars:>2`。HTTP 200。`total_count=576`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。正文保留 `jonathanmuller/NoModem`（12441）、`whstudio123/ChipCell`（1348）、`Het-Bhavsar/loop0`（784）、`Keven-Crick/esp32-space-observatory`（753）、`HeroesLament/newmodem`（591）。窗口起点从 2026-11-30 移到 2026-12-01。昨日这几条里，NoModem、ChipCell、loop0、observatory 的 `created_at` 都不早于 2026-12-01，仍在结果里。昨日搜索总 star 是 NoModem 12348、ChipCell 1325、loop0 760、observatory 693。今日是 12441、1348、784、753。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`newmodem` 重新进入本页。昨日它不在返回的 5 条里，仓库 API 的 `stargazers_count` 是 586；今日搜索总 star 是 591。两处来源不同，不把差值写成今日新增。`boraiks/circuitplan.com` 的 `created_at` 是 `2026-12-02T18:56:07Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 445。`TKasperczyk/jarvis-arc` 的 `created_at` 是 `2026-12-16T17:27:52Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 315。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 313。`chukwudiwhite/platformio`、`bluestonepatch98/espressif-esptool`、`Craftloophill/3df-zephyr`、`Agarwal60/stm32cubeide` 本次仓库 API 是 HTTP 404。另有 1 条完整条目来自电力电子新项目：`lipanlp/Tesla-P4CAN-Ultra`（97）。它不在本查询本页。昨日搜索总 star 是 94，今日是 97。这是两次搜索的总 star，没有 24 小时字段。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-12-01 stars:>2`。HTTP 200。`total_count=3506`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（42496）、`ACE-Music/ACE-Music-V1-Flash`（8504）、`future-agi/omega`（8153）。昨日搜索总 star 是 sculta 41878、ACE-Music 8385、omega 7777。今日是 42496、8504、8153。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`alesha-pro/llm.asm` 的 `created_at` 是 `2026-11-25T07:28:51Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 9966。`nexu-io/opengame` 的 `created_at` 是 `2026-11-25T10:35:45Z`，同样早于本次窗口。仓库 API 的 `stargazers_count` 是 8166。`clipy-recorder/clipy` 的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 6656。`Robbyant/lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 863。`sculta` 的搜索描述仍写 1.2 MB；README 写本机各不到 9 MB、WASM 3 MB，许可证徽章是 MIT。
  - 未命中：`yetone/alma`（总 star 8263；描述是 “AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android”。“AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。`sai2fast/zword`（总 star 7371；描述是 “The reverse engineering engine built for AI agents”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。逆向步骤不写入正文。昨日搜索总 star 是 alma 8030、zword 7239。今日是 8263、7371。这是两次搜索的总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-12-01 stars:>2`。HTTP 200。`total_count=8`，返回 5，规则保留 3，未命中 2。剩余配额 25。`total_count=8`，第 6 到第 8 条未返回，不猜测。规则留下的 `SIC-Ecommerce-MVK` 和 `sickerine/sic` 经人工剔除后，正文保留 `MMNT-ai/CMOS-Analog-Design-Cadence`（4）。按总 star，本页顺序是 `SicuWave/SicuSDK`（6）、`Manas-H13/SIC-Ecommerce-MVK`（4）、`ChongYep/sicnu-edu-toolkit`（4）、`MMNT-ai/CMOS-Analog-Design-Cadence`（4）、`sickerine/sic`（3）。三条 4 星的接口先后没有完整保留，未补查。昨日 `total_count` 是 8，本次仍是 8。昨日搜索总 star 是 CMOS 4，本次仍是 4。`MONader30NK/SICXE_OnePass_Assembler` 的 `created_at` 是 `2026-12-07T20:16:06Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 3。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`sickerine/sic`（总 star 3；名称命中 `sic`）。搜索描述是用 Blood 从零写的、兼容 Meilisearch 的实验性搜索引擎。README 标题是 sic，写的是按词、按意思或两者一起搜，目标是做成 Meilisearch 的替换，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-26T21:01:38Z`。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。README 标题是 SICUWAVE Python SDK）、`sicnu-edu-toolkit`（4；名称 `sicnu` 里 sic 后面还有字母，不等于 `sic`。搜索描述是四川师范大学课表和教务 PDF 工具，与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-12-01 stars:>2`。HTTP 200。`total_count=118`，返回 5，规则保留 1，未命中 2，另有 2 条只命中其他领域。剩余配额 23。正文没有以电力电子为最贴近领域的完整条目；`Tesla-P4CAN-Ultra` 在嵌入式一节完整展开，这里一行带过。按总 star，本页顺序是 `Phamjie/klanghelm-dc1a`（583）、`proxy-client-server/klanghelm-dc8c-3`（581）、`Mut9u/dcent-os`（111）、`lipanlp/Tesla-P4CAN-Ultra`（97）、`1RHorizon/lumix-s5m2x-ai-af`（87）。窗口起点从 2026-11-30 移到 2026-12-01。昨日搜索总 star 是 klanghelm-dc1a 503、klanghelm-dc8c-3 495。今日是 583、581。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`klanghelm-dc1a`（583）是压缩效果器的模型，名称里的 dc 不等于 `dc-dc`。`klanghelm-dc8c-3`（581）是压缩效果器，名称里的 dc 不等于 `dc-dc`。`dcent-os`（111）的名称 `dcent` 里 dc 后面还有字母；脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。`lumix-s5m2x-ai-af`（87）的描述里 Lumix DC-S5M2X 是相机型号，不等于 `dc-dc`；脚本匹配是 AI 的 `topic:computer-vision` 与 `topic:pytorch`，不在 AI 新项目前 5，不跨节。刷写步骤不写入正文。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-12-01 stars:>2`。HTTP 200。`total_count=91`，返回 5，规则保留 2，未命中 3。剩余配额 21。正文保留 `yandanshu/AA-LIO`（53）、`Skeegan123/bloodspatial`（50）。按总 star，本页顺序是 `nicholaslocascio/glassvoice`（117）、`Sixxxb/Afterfield`（74）、`tum-vision/OrthoSLAM`（53）、`yandanshu/AA-LIO`（53）、`Skeegan123/bloodspatial`（50）。OrthoSLAM 与 AA-LIO 的总 star 相同，脚本把命中和未命中拆开保存，同星条目的接口先后没有完整保留，未补查。窗口起点从 2026-11-30 移到 2026-12-01。昨日 `total_count` 是 95。昨日搜索总 star 是 glassvoice 97、Afterfield 74、OrthoSLAM 53、AA-LIO 50。今日是 117、74、53、53。这是两次搜索的总 star，没有 24 小时字段。`bloodspatial` 新进入本页。`vinodsite8596/melodics-ultimate` 昨日还在控制新项目结果里，本次仓库 API 是 HTTP 404。`linhhidayat/zed-rules` 的仓库 API 也是 HTTP 404。`Robbyant/lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次窗口起点，不在新项目检索里。
  - 名称和 topics 未命中：`nicholaslocascio/glassvoice`（总 star 117；名称没有 `slam`。搜索描述写的是由肌肉和神经网络控制的三维声道模型，“motor network” 不等于 `motor-control`）。`Sixxxb/Afterfield`（总 star 74；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 53；名称 `OrthoSLAM` 里 slam 前面还有字母，词边界不等于 `slam`。描述也没有连字符 `slam`）。正文不收。

### C. 领域常青（`pushed:>=2026-12-24 stars:>3`，`sort=stars`，`per_page=5`，`page=2`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-24 stars:>3`。HTTP 200。`total_count=1669`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=2`、`per_page=5`，本页是总结果里按总 star 排序后的第 6 到第 10 条。本查询正文：`wled/WLED`（19394）、`tinygo-org/tinygo`（18292）、`espressif/arduino-esp32`（18089）、`MarlinFirmware/Marlin`（17719）、`zephyrproject-rtos/zephyr`（17461）。上次第 2 页写在 2026-12-27 的报告里，当时推送窗口是 `pushed:>=2026-12-20`，正文是 WLED 19339、tinygo 18277、arduino-esp32 18055、Marlin 17716、zephyr 17428。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`WLED` 的文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。`zephyr` 的文件名是 `README.rst`。另有 1 条一行来自自动控制常青：`okalachev/flix`（2671，话题含 esp32）。它不在本查询本页。2026-12-27 第 2 页给它的一行是 2655，那也是当时的搜索总 star。`ruvnet/RuView` 的仓库 API `pushed_at` 是 `2026-12-30T18:10:58Z`，满足本次窗口；`stargazers_count` 是 110896，高于本页最高搜索总 star 19394，所以不在第 6 到第 10 条里。`jonathanmuller/NoModem` 这次不在返回的 5 条里。搜索总 star 是 12441，低于本页最低 17461。`flipperdevices/flipperzero-firmware` 的仓库 API `pushed_at` 是 `2026-12-24T20:14:59Z`，满足本次窗口；`stargazers_count` 是 17310，低于本页最低搜索总 star 17461。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-24 stars:>3`。HTTP 200。`total_count=11475`，返回 5，规则保留 3，未命中 1，排除清单 1。剩余配额 26。正文保留 `Comfy-Org/ComfyUI`（153991）、`Leonxlnx/taste-skill`（135467）、`Panniantong/Agent-Reach`（131233）。`page=2` 是总结果里的第 6 到第 10 条。按总 star，本页顺序是 awesome-llm-apps、ComfyUI、taste-skill、impeccable、Agent-Reach。`ComfyUI` 靠话题 `pytorch` 与 `stable-diffusion`。`taste-skill` 靠话题 `ai-agents`。`Agent-Reach` 靠话题 `llm-tools`。上次第 2 页（2026-12-27，推送窗口 `pushed:>=2026-12-20`）的正文是 taste-skill 133886、pi 129838。taste-skill 两处都是总 star，没有 24 小时字段。`ComfyUI` 昨日在第 1 页，搜索总 star 是 153812。`earendil-works/pi` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-30T01:00:41Z`，满足本次推送窗口；`stargazers_count` 是 130727，低于本页最低搜索总 star 131233。`browser-use/browser-use` 的仓库 API `pushed_at` 是 `2026-12-28T19:28:53Z`，满足本次窗口；`stargazers_count` 是 124717，也低于本页最低。`DietrichGebert/ponytail` 的仓库 API `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次 `pushed:>=2026-12-24`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 222655，话题仍含 `llm` 与 `ai-agents`。`rasbt/LLMs-from-scratch` 的仓库 API `pushed_at` 是 `2026-12-29T17:26:30Z`，满足本次窗口；`stargazers_count` 是 110796。`huggingface/transformers` 的仓库 API 星数是 170534，`langgenius/dify` 是 164001，都高于本页最高，应在第 1 页。`taste-skill` 的 README 这次仍写 Taste Skill 2.6，发行包指向 v2.6.0。
  - 清单排除：`Shubhamsaboo/awesome-llm-apps`（总 star 150091；名称命中 `llm`，但是 awesome 合集）。
  - 未命中：`pbakaus/impeccable`（总 star 133965；描述是 “The design vocabulary for your coding agent”。“coding agent” 不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 taste-skill 和 Agent-Reach 之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-24 stars:>3`。HTTP 200。`total_count=42`，返回 5，规则保留 1，未命中 4，排除清单 0。剩余配额 24。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条，不是失败。本页没有以功率器件为最贴近领域的完整条目；`OpenVVVF/Hardware` 在电力电子一节完整展开，这里一行带过。按总 star，本页顺序是 `SICKAG/sick_scan_xd`（184）、`hexlet-volunteers/hexlet-sicp`（113）、`opencad-abu/SiCo`（41）、`rmingon/Cogless`（39）、`OpenVVVF/Hardware`（32）。星数各不相同，顺序由总 star 决定。上次第 2 页（2026-12-27，推送窗口 `pushed:>=2026-12-20`）返回的是 OpenVVVF 31、epilys/sic 27、HuSIC 20、sickle-public 19、libresidfp 17，`total_count` 当时是 30。`total_count` 本次是 42。OpenVVVF 两处都是总 star，没有 24 小时字段。`epilys/sic` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-28T06:36:53Z`，满足本次推送窗口；`stargazers_count` 是 29，低于本页最低搜索总 star 32。`source-academy/sicp` 的仓库 API `pushed_at` 是 `2026-12-30T21:15:43Z`，满足本次窗口；`stargazers_count` 是 1027，高于本页最高 184，应在第 1 页。`SickChill/sickchill` 的仓库 API 星数是 2447。`w1213ph/virtuoso-circuit-skills` 的仓库 API `pushed_at` 是 `2026-12-28T02:40:26Z`，满足本次窗口；`stargazers_count` 是 8。`SubhashUFlorida/SiC-MLIP` 的仓库 API `pushed_at` 是 `2026-12-24T23:14:59Z`，满足本次窗口；`stargazers_count` 是 7。
  - 名称词边界未命中：`sick_scan_xd`（184；名称 `SICK` 是激光雷达厂家名，不等于 `sic`。搜索描述是 SICK 激光雷达和雷达驱动。README 标题写 ROS 2 Driver。脚本匹配是控制的 `topic:ros2`，不在自动控制常青本页，不跨节）、`hexlet-sicp`（113；名称 `sicp` 里 sic 后面还有字母。搜索描述是学习 SICP 的进度服务。README 写的是同一本书）、`SiCo`（41；名称 `SiCo` 不等于 `sic`。搜索描述写 SiCo（矽科）是基于 Codex CLI 的定制集成电路设计平台智能助手。README 写 Silicon Copilot，面向全定制集成电路，不是碳化硅器件）。
  - 未命中功率器件：`Cogless`（39；名称没有功率器件词。搜索描述写单芯片无刷电调，并写 six MOSFETs。“MOSFETs” 是复数，词边界不等于 `mosfet`。脚本匹配是嵌入式的 `topic:risc-v` 与 `desc:risc-v`，以及控制的 `topic:foc`、`topic:motor-control` 与 `desc:foc`。它不在这两个领域常青本页，不跨节）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-24 stars:>3`。HTTP 200。`total_count=442`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 22。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。本查询完整条目是 `syssi/esphome-jk-bms`（1084）。另有 1 条完整条目来自功率器件常青：`OpenVVVF/Hardware`（32，话题含 traction-inverter）。它不在本查询本页。按总 star，本查询本页顺序是 `esphome-jk-bms`（1084）、`wlcrs/huawei_solar`（966）、`dvt3d/dc-sdk`（937）、`DCMTK/dcmtk`（927）、`postgrespro/rum`（849）。星数各不相同，顺序由总 star 决定。上次第 2 页（2026-12-27）的完整条目是 Sungrow 744、BYDMate 620，当时本页另外是 huawei_solar 965、dcmtk 924、dcs_liberation 810。huawei_solar、dcmtk 两处都是总 star，没有 24 小时字段。`esphome-jk-bms` 重新进入本页。它的仓库 API `pushed_at` 昨日报告写的是 `2026-12-14T09:10:02Z`，当时不满足窗口；本次仓库 API 的 `pushed_at` 是 `2026-12-30T18:32:55Z`。`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant` 的仓库 API `pushed_at` 是 `2026-12-30T22:04:37Z`，满足本次窗口；`stargazers_count` 是 748，低于本页最低搜索总 star 849，所以不在第 6 到第 10 条里。`AndyShaman/BYDMate` 的仓库 API `pushed_at` 是 `2026-12-28T16:39:01Z`，满足本次窗口；`stargazers_count` 是 627。`davidrapan/ha-solarman` 的仓库 API `pushed_at` 是 `2026-12-21T10:23:08Z`，早于本次 `pushed:>=2026-12-24`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 573。`fl4p/batmon-ha` 的仓库 API `pushed_at` 是 `2026-12-29T10:13:22Z`，满足本次窗口；`stargazers_count` 是 540。`hypery11/flipper-tesla-fsd` 的仓库 API `pushed_at` 是 `2026-12-23T18:17:54Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 2062。`dalathegreat/Battery-Emulator` 的仓库 API 星数是 3100，`tbnobody/OpenDTU` 是 2226，都高于本页最高，应在第 1 页。
  - 名称和搜索描述未命中电力电子：`huawei_solar`（966；描述里的 “inverters” 是复数，词边界不等于 `inverter`。它是把华为光伏逆变器经 Modbus 接到 Home Assistant 的集成，规则未计入电力电子。脚本匹配是嵌入式的 `topic:modbus`，不在嵌入式常青本页，不跨节）、`dc-sdk`（937；名称 `dc` 不等于 `dc-dc`。搜索描述是基于 Cesium 的 WebGis 框架）、`dcmtk`（927；名称 `dcmtk` 里 dc 后面还有字母。搜索描述是 DCMTK 的官方镜像）、`rum`（849；描述里的 inverted 不等于 `inverter`。搜索描述是 PostgreSQL 的倒排索引访问方法）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-24 stars:>3`。HTTP 200。`total_count=256`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `RainerKuemmerle/g2o`（3491）、`luigifreda/pyslam`（3467）、`okalachev/flix`（2671）。按总 star，本查询本页顺序是 bldc、g2o、pyslam、awesome-robotics-libraries、flix。`page=2` 是总结果里的第 6 到第 10 条。上次第 2 页（2026-12-27）的正文是 g2o 3489、pyslam 3462、flix 2655。同一批仓库，两处都是总 star，没有 24 小时字段。`introlab/rtabmap` 的仓库 API `pushed_at` 是 `2026-12-22T01:16:19Z`，早于本次 `pushed:>=2026-12-24`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 4190。`google-deepmind/mujoco_mpc` 的仓库 API `pushed_at` 是 `2026-12-23T14:51:30Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 1803。`NVIDIA-ISAAC-ROS/isaac_ros_visual_slam` 的仓库 API `pushed_at` 是 `2026-12-22T00:24:17Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 1519。`AtsushiSakai/PythonRobotics` 的仓库 API 星数是 31264，`makerspet/oomwoo` 是 13523，`betaflight/betaflight` 是 12000，`MichaelGrupp/evo` 是 4394，都高于本页最高搜索总 star 3653，应在第 1 页。`pyslam` 的 README 标题这次仍是 v2.16.2。`flix` 同时命中嵌入式的 esp32，完整条目在这里。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 未命中：`vedderb/bldc`（总 star 3653；描述是 “The VESC motor control firmware”。“motor control” 是空格写法，不等于 `motor-control`。名称 `bldc` 不在控制关键词表的仓库名一侧。README 写这是 VESC 的直流、无刷和 FOC 控制器固件。正文不收）。
  - 清单排除：`jslee02/awesome-robotics-libraries`（总 star 3157；话题含 `slam`，但是 awesome 合集）。
