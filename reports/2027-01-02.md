# GitHub 领域日报 · 2027-01-02

生成时间：2027-01-02 07:37（北京时间）。数据拉取开始于 2027-01-02 07:33:15（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-12-03（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-26 及之后有推送、总 star > 3。轮换页 `page = (当年第 2 天 mod 4) + 1 = 3`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 11 到第 15 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [Bndrwe/bob](https://github.com/Bndrwe/bob) 给编程代理一套三维建模、打光和渲染程序，用短脚本做出带检查的模型和图片。领域：AI。总 star 5684，没有 24 小时新增数据。它新进入 AI 新项目前 5。
2. [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 让一块 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频走蜂窝数据。领域：嵌入式 Embedded。总 star 12583，没有 24 小时新增数据。它同时出现在嵌入式新项目和嵌入式常青第 3 页。
3. [userjia123/RT-AGV](https://github.com/userjia123/RT-AGV) 用 STM32 和 RT-Thread 做一台四轮物流车，在网页上标停靠点、下发送货任务，并回看巡检照片。领域：自动控制 Control。总 star 45，没有 24 小时新增数据。它新进入自动控制新项目前 5。

今日热度页解析到 15 条，领域命中 0 条。页面上 24 小时新增最高的是 [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)，stars today 1568；描述是 UEFI 预驱动里的显卡解锁工具，没有领域关键词。其次是 [mattpocock/skills](https://github.com/mattpocock/skills)，stars today 1052；描述是工程师技能目录，没有领域关键词。新项目窗口起点从 2026-12-02 移到 2026-12-03，常青推送窗口从 2026-12-25 移到 2026-12-26，常青页从第 2 页换到第 3 页。[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 的 `created_at` 是 `2026-12-02T18:09:07Z`，早于本次 `created:>=2026-12-03`，不在新项目检索里。仓库 API 的 `stargazers_count` 是 43659。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 12536，今日是 12583。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 15 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。页面顺序不是严格按 stars today 降序，未命中列表已重排。

五个领域在这 15 条里都没有命中。`unslothai/unsloth` 的描述写 “LLMs”，词边界不等于 `llm`；`diffusion` 不在强特征描述词里。`AlexsJones/llmfit` 的名称 `llmfit` 里 llm 后面还有字母，词边界不等于 `llm`。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发蜂窝信号，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的套接字。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 标题写成 4G 和 5G；任意 ESP32-S3 都应能用，框架徽章是 ESP-IDF 6.1.1；默认固件是只收的扫描器，扫描器不含发射代码。进度表写 4G 手机做到 85%，4G 小区做到 79%，5G 手机做到 14%，5G 小区做到 80%；表下写明部分完成或只在自家板子之间互通的格子按 0 计。同一页写移动频率属于运营商，未经许可发射几乎到处都违法，支持的用法是屏蔽实验室里接到有权使用的测试基站。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。它也出现在嵌入式常青第 3 页，两处都是嵌入式。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：12583
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1361
- [Het-Bhavsar/loop0](https://github.com/Het-Bhavsar/loop0)
  - 说明：做一条没有屏幕的开源腕带，把脉搏光、心电、运动和皮肤温度的原始数据留在带子上，再经蓝牙按公开格式交给佩戴者，而不只交出厂商算好的分数。搜索描述写的就是这块腕带，以及板子、外壳、固件和 SDK。README 写处理器是 Ambiq Apollo4 Blue Plus，固件目录写带子一侧用 Zephyr；并写原始信号按计算大约能存 23 天。同一页写这是研究用途，不是医疗器械。进度表写原理图已完成，板子还没有厂家确认，固件在电脑上对着芯片模型通过测试并能编译，但从未在真芯片上跑过；第一只带子还没有做出来。台架表写用 Analog Devices 评估板在作者手腕上测到干净脉搏，和作者的 WHOOP 相差不到 2 bpm，并写这是一个人、一次对照，用的也不是 LOOPØ 自己的传感器板。同一页写 OSHWA 证书 IN000109 的日期是 2026-12-28，证书对应 12 月 25 日发布的 E7B，并写证书说明的是设计开放，不是带子安全或准确。这些是 README 的说法，不是本次实测。硬件和结构写 CERN-OHL-S v2，固件、SDK、协议和手机应用写 Apache 2.0。话题含 `zephyr`。烧录和佩戴步骤不写入正文。`created_at` 为 `2026-12-24T21:01:54Z`。
  - 领域：嵌入式 Embedded
  - 总 star：820
- [Keven-Crick/esp32-space-observatory](https://github.com/Keven-Crick/esp32-space-observatory)
  - 说明：用一块便宜的 ESP32-C6、一张贴纸天线和一扇窗，只收不发地听卫星和附近基站向所有手机公开广播的系统信息，并在本机页面上画出头顶的天空，而不能去解通话、短信或其他加密的私人流量。搜索描述写的是用 6 美元的 ESP32-C6 和贴纸天线听卫星，并写固件只收不发。README 写这是被动扫描：测无线电能量，读公开、未加密的广播，首先是每个小区发给所有手机的系统信息；并写任何版本都不会加入发射。同一页写当前版本是 v1.7.0，并写没有本地运营商开通相应卫星直连服务的地方，同一块板仍可扫附近的 LTE、5G、蓝牙、Wi-Fi 和频谱。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0，Linux 模块是 GPL-2.0。话题含 `esp32`，描述也含 `esp32`。频率、烧录和接入步骤不写入正文。`created_at` 为 `2026-12-25T23:05:16Z`。
  - 领域：嵌入式 Embedded
  - 总 star：816
- [HeroesLament/newmodem](https://github.com/HeroesLament/newmodem)
  - 说明：用一份不依赖操作系统、运行时也不用堆和浮点的 Rust 程序，把 ESP32-S3 或一台电脑做成 5G NR 手机，从找小区、登记到发出数据包，而不必另加一块调制解调器芯片。搜索描述是 “Rust 5G NR phone (UE) for the ESP32-S3, an iteration on NoModem”。README 标题写的是 nrwave，并写它在仿真里、以及在带自己射频的 ESP32-S3 上隔空，都能对一个 OCUDU 小区完成登记和 ping，还能按小区的命令、根据自己的测量报告在两个小区之间切换。同一页写这是单独的 Rust 实现，和 NoModem、esp-sdr 不共享代码，只从它们那里了解过硬件事实。发射之前那一节写这是实验，在某个频段上发送需要执照或屏蔽室。这些是 README 的说法，不是本次实测。许可证写 MIT 或 Apache-2.0，可任选。话题为空，靠描述里的 `esp32` 计入。烧录、频点和接入步骤不写入正文。`created_at` 为 `2026-12-20T21:00:27Z`。
  - 领域：嵌入式 Embedded
  - 总 star：597
- [lipanlp/Tesla-P4CAN-Ultra](https://github.com/lipanlp/Tesla-P4CAN-Ultra)
  - 说明：给特斯拉准备一套跑在 ESP32-P4 上的三路 CAN 固件，用来在车上查看电池健康和行车状态，而不必另买一套专用诊断盒。搜索描述写的是 ESP32-P4 三路原生 CAN 增强固件，并点了双环电池健康看板和中文 CAN 抓包。README 写当前版本是 `v3.48.10-Ultra`，电池健康体检是双环只读；并写固件和实验性车控只供封闭场地与台架研究，涉及辅助驾驶、召唤和自动泊车的功能要求驾驶员全程接管。许可证写 GPL-3.0。话题含 `esp32` 与 `can-bus`，所以完整条目放在嵌入式；话题含 `bms`，电力电子一节一行带过。这条来自电力电子新项目检索，不在嵌入式本查询前 5。解锁、注入、刷写和接线步骤不写入正文。`created_at` 为 `2026-12-06T05:46:37Z`。
  - 领域：嵌入式 Embedded
  - 总 star：102
- [userjia123/RT-AGV](https://github.com/userjia123/RT-AGV) — 见下方「自动控制」完整条目。话题含 stm32，此处不展开。领域：嵌入式 Embedded。总 star：45。这条来自自动控制新项目检索，不在嵌入式本查询前 5。

### AI

- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：9198
- [future-agi/omega](https://github.com/future-agi/omega)
  - 说明：给要连续跑几个小时、跨过崩溃、还能组成小队的代理准备一套 TypeScript 框架，让人交出目标和工具之后，代理按日程和事件自己往下做，而不是一轮问答就结束。搜索描述是 “Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)”。README 写代理、工具和团队用 TypeScript 定义，需要 Node.js 22.18 或更新；Python 一侧用客户端去调用已经起来的服务。同一页写它面向一直在线的代理：可以按 webhook、日程和睡眠时段的记忆整理醒来，并用持久工作流跨过崩溃。许可证徽章是 Apache-2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。README 里的内部评测数字写明不是独立审计，正文不把它们写成实测。安装命令不写入正文。`created_at` 为 `2026-12-10T07:24:56Z`。
  - 领域：AI
  - 总 star：8626
- [Bndrwe/bob](https://github.com/Bndrwe/bob)
  - 说明：给编程代理准备一套三维建模、打光和渲染程序，用几行脚本做出带检查的模型、图片或视频，而不必为这些步骤先学会一套三维软件。搜索描述是 “A 3D modeling, lighting and rendering engine for AI agents. One small file, no dependencies.” README 写静态程序是 1,299,010 字节；基准表写整次运行的几何平均是 1.97 ms，对照 Sculta 0.6.0 是 3.95 ms、Blender 4.0.2 是 482 ms，并写这些是作者自己的小零件，Blender 的启动时间占了它的数字。同一页写许可证是 MIT。这些是 README 的数字，不是本次实测。话题含 `ai-agents`，话题 `llm-tools` 按词边界计入 `llm`。话题里的 mcp 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-12-18T20:56:48Z`。
  - 领域：AI
  - 总 star：5684

### 功率器件 Power Devices

本日无新项目。本查询返回的 5 条经名称词边界和撞名判断后，没有留下可展开的功率器件仓库。

### 电力电子电源 Power Supply

- [lipanlp/Tesla-P4CAN-Ultra](https://github.com/lipanlp/Tesla-P4CAN-Ultra) — 见上方「嵌入式」完整条目。话题含 bms，此处不展开。领域：电力电子电源 Power Supply。总 star：102。这条来自电力电子新项目检索。

### 自动控制 Control

- [yandanshu/AA-LIO](https://github.com/yandanshu/AA-LIO)
  - 说明：给高速、几何退化、车流又密的公路隧道准备一套只在 CPU 上跑的激光雷达惯性里程计，进隧道后改按隧道轴线来估姿态，并把动态车辆从单帧里拿掉，而不让高度在长距离上漂走。搜索描述是 “AA-LIO: Axis-Aware LiDAR-Inertial Odometry for Dynamic and Geometrically Degenerate Road Tunnels”。README 写它在进入隧道后打开轴线感知分支：用轻量卷积网络判断是否在隧道里，估局部圆弧轴线，再在横截面上去掉动态交通，并把激光残差按轴向和非轴向分开归一。基准表写 GEODE 上三维绝对位姿误差 20.27–70.70 m、每帧 9.25 ms，HK-MEMS 上平均二维绝对位姿误差 24.28 m、每帧 17.62 ms。这些是 README 的数字，不是本次实测。许可证徽章是 BSD 3-Clause。话题含 `slam`。依赖写的是 ROS Noetic，话题里的 `ros` 不等于 `ros2`。编译和运行步骤不写入正文。`created_at` 为 `2026-12-14T13:57:18Z`。
  - 领域：自动控制 Control
  - 总 star：53
- [Skeegan123/bloodspatial](https://github.com/Skeegan123/bloodspatial)
  - 说明：在本机把照片或未拼接的 360° 视频收成三维场景，查看相机路径、补缺口，再训练高斯泼溅，用来做本地重建，而不把这一步交到云端。搜索描述写的是 Blood 里的本地三维重建和高斯泼溅，并写了双鱼眼、视觉 SLAM 和 macOS 查看器。README 写 BloodSpatial 仍在很早的开发阶段，扭曲或不准确的重建要先核对；并写 Apple M4 Pro 上 5 张 EPFL Fountain 照片的中位墙钟时间是 0.324 秒，得到 5/5 相机和 13425 个点，22 分钟的 Insta360 X5 步行是更早的一次运行，墙钟 11 分 30 秒，选出 2811/2811 个位置、767321 个点。同一页写这两次计时都不含泼溅训练。这些是 README 的数字，不是本次实测。许可证写 MIT。话题含 `slam`。描述里的 “visual SLAM” 是空格写法，不另计。构建和复现步骤不写入正文。`created_at` 为 `2026-12-25T18:42:49Z`。
  - 领域：自动控制 Control
  - 总 star：52
- [userjia123/RT-AGV](https://github.com/userjia123/RT-AGV)
  - 说明：做一台四轮物流巡检车，操作员在地图上标停靠点、下发送货目的地，并回看巡检快照；车上的 STM32 负责把电机转速环闭上。搜索描述写的是 STM32 加 RT-Thread 的自主物流车，并点了云上的 ROS、Cartographer SLAM、动态避障、二维码分拣和 Vue 控制台。README 写这是为在工位之间运送枸杞而做的四轮车；ROS 负责任务消息和导航目标，STM32 跑 RT-Thread 做电机速度环。同一页写演示登录在浏览器里，Express 接口接受未经认证的写入，服务应放在可信的开发网络上。许可证徽章是 GPL-3.0。话题含 `pid` 与 `motor-control`，所以完整条目放在自动控制；话题含 `stm32`，描述也含 `stm32`，嵌入式一节一行带过。话题里的 `ros` 与 `ros-noetic` 不等于 `ros2`。描述里的 “Cartographer SLAM” 是空格写法，不另计。部署和接线步骤不写入正文。`created_at` 为 `2026-12-26T14:05:40Z`。
  - 领域：自动控制 Control
  - 总 star：45

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 3 页，本页是各查询按总 star 排序后的第 11 到第 15 条。推送窗口是 2026-12-26 及之后。上次第 3 页写在 2026-12-28 的报告里，当时推送窗口是 2026-12-21 及之后。

### 嵌入式 Embedded

- [flipperdevices/flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware)
  - 说明：Flipper Zero 的官方固件源码，给这台便携设备提供射频、近场、红外和 GPIO 一类的现场工具。搜索描述是 “Flipper Zero firmware source code”。README 写固件主要用 C，并夹有 C++ 和 ARMv7-M 汇编。文件名是 `ReadMe.md`。话题含 `stm32` 与 `firmware`。编译和烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17321
- [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder)
  - 说明：给 ESP32 准备一套 Wi-Fi 和蓝牙工具，用来查看附近的无线环境。搜索描述是 “A suite of WiFi/Bluetooth offensive and defensive tools for the ESP32”。话题含 `esp32` 与 `firmware`，描述也含 `esp32`。手法不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：13672
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13541。这条来自嵌入式常青检索。
- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) — 见上方「嵌入式」新项目完整条目。领域：嵌入式 Embedded。总 star：12583。这条同时出现在嵌入式常青第 3 页。
- [esphome/esphome](https://github.com/esphome/esphome)
  - 说明：用配置文件去管 ESP32、ESP8266 一类的物联网设备，再接到家庭自动化系统里远程控制，而不必为每块板子单独写一套固件工程。搜索描述写的就是用简单而完整的配置文件控制这些芯片。README 几乎只有项目名、文档入口和赞助信息。话题含 `esp32`，描述也含 `esp32`。配置步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：12419
- [okalachev/flix](https://github.com/okalachev/flix) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：2684。这条来自自动控制常青检索，不在嵌入式本查询本页。
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：752。这条来自电力电子常青检索，不在嵌入式本查询本页。

### AI

- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行，让人按自己的工作流去加扩展和技能。搜索描述是 “AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI”。README 写 Pi 是一套最小、可扩展、可以改成自己的代理外壳，并写需要 Node.js 22.19 或更新。许可证写 MIT。话题为空，靠描述里的 `llm` 计入。描述里的 “AI agent” 是空格写法，不另计。安装命令不写入正文。
  - 领域：AI
  - 总 star：131079
- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
  - 说明：在编程代理旁边再跑一个记笔记的代理，把这次会话里做过的事压成下次还能用的上下文，免得新开会话又从零读文件。搜索描述写它压缩会话并在之后的会话里注入相关上下文。README 写它适用于 Claude Code、Codex、Cursor、OpenCode，以及另外 11 个代理；并写 Copilot CLI、Goose、Roo Code、Warp、Zed 和 Amp 只能搜索记忆，它们的会话不会被记录。版本徽章这次是 18.4.0。Node.js 要求写 20.x 这条线要 20.19 或更新，或者 22.12 或更新。许可证写 Apache 2.0。话题含 `ai-agents`。话题里的 `rag` 不是本次关键词。安装命令不写入正文。
  - 领域：AI
  - 总 star：124888
- [browser-use/browser-use](https://github.com/browser-use/browser-use)
  - 说明：给 AI 代理一套能自己开网页、点按钮、填表的浏览器环境，让代理按人的方式把网站上的步骤做完。搜索描述写的是 “Stealth browser infrastructure for AI agents.” README 写 2026-12-08 的 Stealth Bench V2 是 97.6%，并写 2026-12-07 的 BrowserArena 是 91%。安装仍钉 `browser-use==1.0.12`。这些是 README 的数字，不是本次实测。许可证写 MIT。话题含 `llm` 与 `ai-agents`。绕过检测的做法不写入正文。
  - 领域：AI
  - 总 star：124844
- [MRPT/mrpt](https://github.com/MRPT/mrpt) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：2192。这条来自自动控制常青检索，不在 AI 本查询本页。
- [artivis/manif](https://github.com/artivis/manif) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：1837。这条来自自动控制常青检索，不在 AI 本查询本页。

### 功率器件 Power Devices

本日无以功率器件为最贴近领域的完整常青条目。本页规则留下的 `epilys/sic` 经人工剔除后，`DIY-LiFePO4-UPS` 在电力电子一节完整展开，这里一行带过。

- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS) — 见下方「电力电子电源」完整条目。话题含 mosfet，此处不展开。领域：功率器件 Power Devices。总 star：19。这条来自功率器件常青检索。

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：在 Home Assistant 里经局域网或 Wi-Fi 上的 Modbus 本地控制阳光电源的逆变器、电池和充电桩，不必把数据交到厂家云上。搜索描述写的就是本地控制、不需要云。README 写支持混合逆变器和组串逆变器，电池包单独成设备，充电桩只读；并写需要 Home Assistant 2026.11 或更新。许可证写 MIT。话题含 `inverter`，所以完整条目放在电力电子；话题含 `modbus`，嵌入式一节一行带过。配置步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：752
- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS)
  - 说明：用 12 V 磷酸铁锂电池给家里的 Home Assistant 主机和有线调制解调器做直流不间断电源，电网断电时继续供电，并在电池快耗尽前让主机关机。搜索描述写的是 MOSFET 理想二极管切换、18 V 升压轨、ESPHome 库仑计，以及主机自动关机；同一句仍引用 2026-09-15 的一次满放：1 小时 30 分、2.53 Ah / 31.8 Wh，并写容量短缺还在查。README 写 2026 年 9 月以前的续航和容量数字对应已经换掉的电池包和负载；2026-09-15 测到 2.5331 Ah / 31.821 Wh，比 2026-05-06 的 4.179 Ah 低 39.4%。同一页写状态日期是 2026-10-16，容量仍明显低于 2026 年 5 月。这些是 README 的数字，不是本次实测。许可证徽章是 MIT。话题含 `power-supply`，所以完整条目放在电力电子；话题含 `mosfet`，描述也含 `mosfet`，功率器件一节一行带过。搜索描述和话题都没有 `esp32`，不跨到嵌入式。装配和接线步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：19

### 自动控制 Control

- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己组装的家用扫地机器人，用二维激光雷达建图并自己导航，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能按物料单装出来，今天只能跑仿真。许可证徽章是 Apache-2.0。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。它来自嵌入式常青检索，不在自动控制本页。装配步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13541
- [okalachev/flix](https://github.com/okalachev/flix)
  - 说明：用通用零件从零做一台基于 ESP32 的四旋翼，给飞行控制的教学和研究一个能飞的最小系统。搜索描述是 “Making an ESP32-based quadcopter from scratch”。README 写固件大约 2000 行 Arduino，通信用 MAVLink，走 Wi-Fi 或 ESP-NOW；机架文件名是 flix-frame-1.1，写明用 3D 打印。话题含 `flight-controller`，所以完整条目放在自动控制；话题含 `esp32` 与 `firmware`，嵌入式一节一行带过。物料表里写了 MOSFET，分类不看 README 正文，搜索描述和话题都没有 `mosfet`，不跨到功率器件。焊接和接线不写入正文。
  - 领域：自动控制 Control
  - 总 star：2684
- [MRPT/mrpt](https://github.com/MRPT/mrpt)
  - 说明：给移动机器人提供一套定位、建图和运动估计的 C++ 库，让研究代码不必从粒子滤波和地图结构写起。搜索描述是 “The Mobile Robot Programming Toolkit (MRPT)”。README 写 MRPT 3 用现代 C++17，平台表里列了 ROS 2 Humble、Jazzy、Kilted、Lyrical 和 Rolling。搜索话题没有 `ros2`。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2192
- [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
  - 说明：用一套可以换算法的 Python 仿真和一本公开教材，把定位、建图、规划和跟踪串成同一辆自学车，而不是每个算法各看各的例子。搜索描述写的就是按章长出来的自动驾驶系统。README 写定位一节已经能让 EKF、UKF 和粒子滤波在同一条路线上并排跑，本地安装要求 Python 3.14.x。DOI 是 10.5281/zenodo.24722072。许可证写的是 MIT。话题含 `slam` 与 `kalman-filter`。话题里的 `model-predictive-control` 不等于 `mpc`，不另计。这是一套仿真加教材，不是外部公开课清单，正文保留。运行命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：2108
- [artivis/manif](https://github.com/artivis/manif)
  - 说明：给机器人状态估计准备一个只含头文件的 C++ 库，把旋转、位姿和带速度的位姿写成李群，而不必每个项目自己推一遍流形上的加减。搜索描述是 “A small C++11 header-only library for Lie theory.” README 写它面向机器人里的状态估计，并提供 Python 3 包装；当前群包括 SO(2)、SE(2)、SO(3)、SE(3) 等。许可证写 MIT。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。示例代码不写入正文。
  - 领域：自动控制 Control
  - 总 star：1837

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 Tesla-P4CAN-Ultra（嵌入式完整，电力电子新项目一行）、RT-AGV（自动控制完整，嵌入式新项目一行）、oomwoo（自动控制完整，嵌入式常青一行）、flix（自动控制完整，嵌入式常青一行）、Sungrow（电力电子完整，嵌入式常青一行）、DIY-LiFePO4-UPS（电力电子完整，功率器件常青一行）、mrpt（自动控制完整，AI 常青一行）、manif（自动控制完整，AI 常青一行）。同一领域不再写第二行。`jonathanmuller/NoModem` 同时出现在嵌入式新项目和嵌入式常青，两处都是嵌入式，不另开领域节。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`。下列 40 个仓库 HTTP 200：`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`Het-Bhavsar/loop0`、`Keven-Crick/esp32-space-observatory`、`HeroesLament/newmodem`、`lipanlp/Tesla-P4CAN-Ultra`、`ACE-Music/ACE-Music-V1-Flash`、`future-agi/omega`、`Bndrwe/bob`、`sickerine/sic`、`Manas-H13/SIC-Ecommerce-MVK`、`yandanshu/AA-LIO`、`Skeegan123/bloodspatial`、`userjia123/RT-AGV`、`flipperdevices/flipperzero-firmware`、`justcallmekoko/ESP32Marauder`、`makerspet/oomwoo`、`esphome/esphome`、`earendil-works/pi`、`thedotmack/claude-mem`、`browser-use/browser-use`、`epilys/sic`、`wkcollis1-eng/DIY-LiFePO4-UPS`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`okalachev/flix`、`MRPT/mrpt`、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`、`artivis/manif`、`SicuWave/SicuSDK`、`wtfdivyansh/sick-ui`、`ChongYep/sicnu-edu-toolkit`、`neo954/sichuan-cookbook`、`JacobJandon/Sicry`、`BouKiCHi/HuSIC`、`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`、`addyosmani/agent-skills`、`nexu-io/open-design`、`wrong-nebula/sculta`、`MMNT-ai/CMOS-Analog-Design-Cadence`、`opendatalab/MinerU`。其中 `flipperdevices/flipperzero-firmware` 的文件名是 `ReadMe.md`，其余路径都是 `README.md`。另 131 次仓库 API 读取 HTTP 200。`chukwudiwhite/platformio`、`vinodsite8596/melodics-ultimate`、`bluestonepatch98/espressif-esptool`、`Craftloophill/3df-zephyr`、`Agarwal60/stm32cubeide`、`linhhidayat/zed-rules` 的仓库 API 是 HTTP 404，正文按本次搜索结果处理，不补昨日星数。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`esp32-space-observatory` 的频率、烧录和接入步骤未写入正文。`newmodem` 的烧录、频点和接入步骤未写入正文。`loop0`、`bob`、`ACE-Music`、`omega`、`AA-LIO`、`bloodspatial`、`RT-AGV`、`flipperzero-firmware`、`esphome`、`pi`、`claude-mem`、`browser-use`、`Sungrow`、`DIY-LiFePO4-UPS`、`oomwoo`、`flix`、`mrpt`、教材仓库、`manif` 的安装、烧录、装配、配网或运行步骤未写入正文。`Tesla-P4CAN-Ultra` 的解锁、注入、刷写和接线步骤未写入正文。`ESP32Marauder` 的手法未写入正文。`zword` 的逆向步骤未写入正文。`shannon` 的手法未写入正文。`nv-uefi-unlocker` 的解锁步骤未写入正文。`maigret` 的采集步骤未写入正文。`lumix-s5m2x-ai-af` 的刷写步骤未写入正文。`Sicry` 的检索步骤未写入正文。`yetone/alma`、`sai2fast/zword`、`Phamjie/klanghelm-dc1a`、`proxy-client-server/klanghelm-dc8c-3`、`Mut9u/dcent-os`、`1RHorizon/lumix-s5m2x-ai-af`、`nicholaslocascio/glassvoice`、`Sixxxb/Afterfield`、`postgrespro/rum`、`dcs-liberation/dcs_liberation` 未读取 README，按搜索描述和名称词边界判断。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 15 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 15 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 15 条，仓库集合和顺序相同。stars today 全部不变。总 star 有两条变化：`physicsdolphin/nv-uefi-unlocker` 9494→9493，`NVIDIA/SkillEvaluator` 5836→5837。正文用第一次解析的数字。今日页面本身有 15 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`physicsdolphin/nv-uefi-unlocker`（9494，1568；UEFI 预驱动里的显卡解锁工具。解锁步骤不写入正文）、`mattpocock/skills`（364765，1052；工程师技能目录，没有领域关键词）、`firecrawl/firecrawl`（228306，912；给代理接上网的知识库，描述没有领域关键词）、`soxoj/maigret`（43725，683；按用户名从大量网站收集档案。采集步骤不写入正文）、`KeygraphHQ/shannon`（56438，450；面向网站和接口的自主渗透测试代理。手法不写入正文）、`DavidHDev/react-bits`（56657，374；动画 React 组件库，描述里的 AI agents 是空格写法）、`OpenBMB/MiniCPM-o`（28362，365；能看、能听、能说的多模态模型，没有领域关键词）、`hatchet-dev/hatchet`（9121，313；后台任务编排引擎，描述里的 AI agents 是空格写法）、`unslothai/unsloth`（86579，244；在本机跑和训练模型。描述里的 “LLMs” 是复数，词边界不等于 `llm`；`diffusion` 不在强特征描述词里）、`huggingface/speech-to-speech`（14735，225；用开源模型做语音代理，描述没有领域关键词）、`LadybirdBrowser/ladybird`（73598，168；独立网页浏览器，没有领域关键词）、`t8y2/motty`（6884，160；SSH、SFTP 和远程桌面窗口，描述里的 AI assistant 是弱词）、`google/osv-scanner`（12615，160；漏洞扫描器，没有领域关键词）、`NVIDIA/SkillEvaluator`（5836，153；评估代理技能的框架，“AI agent skills” 不等于 `ai-agents`）、`AlexsJones/llmfit`（42452，37；按硬件挑选能跑的模型。名称 `llmfit` 里 llm 后面还有字母，词边界不等于 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。昨日热度里的领域命中是 1 条，`opendatalab/MinerU` 昨日 Trending 总 star 是 90547，stars today 是 971。今日它不在这 15 条里。仓库 API 的 `stargazers_count` 是 90999。这是仓库 API 的总 star，没有今日页面的 stars today，不把差值写成今日新增。昨日未命中列表里的 `0x0funky/agent-sprite-forge`、`shinyobjectz/raea`、`bytedance/deer-flow` 这次不在这 15 条里。仓库 API 的 `stargazers_count` 分别是 16678、10282、88601。`Panniantong/Agent-Reach` 昨日也不在热度页，仓库 API 的 `stargazers_count` 是 132188。

### B. 领域新项目（`created:>=2026-12-03 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-12-03 stars:>2`。HTTP 200。`total_count=587`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。正文保留 `jonathanmuller/NoModem`（12583）、`whstudio123/ChipCell`（1361）、`Het-Bhavsar/loop0`（820）、`Keven-Crick/esp32-space-observatory`（816）、`HeroesLament/newmodem`（597）。窗口起点从 2026-12-02 移到 2026-12-03。昨日这几条里，NoModem、ChipCell、loop0、observatory、newmodem 的 `created_at` 都不早于 2026-12-03，仍在结果里。昨日搜索总 star 是 NoModem 12536、ChipCell 1353、loop0 811、observatory 776、newmodem 596。今日是 12583、1361、820、816、597。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`boraiks/circuitplan.com` 的 `created_at` 是 `2026-12-02T18:56:07Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 451。`TKasperczyk/jarvis-arc` 的 `created_at` 是 `2026-12-16T17:27:52Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 318。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 313。`chukwudiwhite/platformio`、`bluestonepatch98/espressif-esptool`、`Craftloophill/3df-zephyr`、`Agarwal60/stm32cubeide` 本次仓库 API 是 HTTP 404。另有 1 条完整条目来自电力电子新项目：`lipanlp/Tesla-P4CAN-Ultra`（102）。它不在本查询本页。昨日搜索总 star 是 100，今日是 102。这是两次搜索的总 star，没有 24 小时字段。README 写当前版本仍是 `v3.48.10-Ultra`。另有 1 条一行来自自动控制新项目：`userjia123/RT-AGV`（45，话题含 stm32）。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-12-03 stars:>2`。HTTP 200。`total_count=3531`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 27。正文保留 `ACE-Music/ACE-Music-V1-Flash`（9198）、`future-agi/omega`（8626）、`Bndrwe/bob`（5684）。昨日搜索总 star 是 ACE-Music 8775、omega 8441。今日是 9198、8626。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`wrong-nebula/sculta` 的 `created_at` 是 `2026-12-02T18:09:07Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 43659。昨日搜索总 star 是 43083。两处来源不同，不把差值写成今日新增。`alesha-pro/llm.asm` 的 `created_at` 是 `2026-11-25T07:28:51Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 10028。`nexu-io/opengame` 的 `created_at` 是 `2026-11-25T10:35:45Z`，同样早于本次窗口。仓库 API 的 `stargazers_count` 是 8339。`clipy-recorder/clipy` 的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 6670。`bob` 新进入返回的 5 条。
  - 未命中：`yetone/alma`（总 star 8600；描述是 “AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android”。“AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。`sai2fast/zword`（总 star 7544；描述是 “The reverse engineering engine built for AI agents. Decompile whole binaries in seconds; every answer is backed by the original bytes.”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。逆向步骤不写入正文。昨日搜索总 star 是 alma 8470、zword 7458。今日是 8600、7544。这是两次搜索的总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-12-03 stars:>2`。HTTP 200。`total_count=10`，返回 5，规则保留 2，未命中 3。剩余配额 25。`total_count=10`，第 6 到第 10 条未返回，不猜测。规则留下的 `sickerine/sic` 和 `SIC-Ecommerce-MVK` 经人工剔除后，正文无新项目。按总 star，本页含 `SicuWave/SicuSDK`（6）、`wtfdivyansh/sick-ui`（6）、`sickerine/sic`（4）、`Manas-H13/SIC-Ecommerce-MVK`（4）、`ChongYep/sicnu-edu-toolkit`（4）。两条 6 星和三条 4 星各自星数相同，脚本把命中和未命中拆开保存，同星条目的接口先后没有完整保留，未补查。昨日 `total_count` 是 8，本次是 10。`MMNT-ai/CMOS-Analog-Design-Cadence` 这次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 4，`created_at` 是 `2026-12-24T20:39:00Z`，仍在窗口内。`MONader30NK/SICXE_OnePass_Assembler` 的 `created_at` 是 `2026-12-07T20:16:06Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 3。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`sickerine/sic`（总 star 4；名称命中 `sic`）。搜索描述是用 Blood 从零写的实验性搜索引擎，带全文、向量和混合检索。README 标题是 sic，写的是按词、按意思或两者一起搜，目标是做成 Meilisearch 的替换，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-26T21:01:38Z`。昨日搜索总 star 是 3，今日是 4。这是两次搜索的总 star，没有 24 小时字段。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。README 标题是 SICUWAVE Python SDK）、`sick-ui`（6；名称 `sick` 里 sic 后面还有字母，不等于 `sic`。搜索描述是给 Tailwind CSS 的 React 组件，与碳化硅无关）、`sicnu-edu-toolkit`（4；名称 `sicnu` 里 sic 后面还有字母，不等于 `sic`。搜索描述是四川师范大学课表和教务 PDF 工具，与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-12-03 stars:>2`。HTTP 200。`total_count=116`，返回 5，规则保留 1，未命中 2，另有 2 条只命中其他领域。剩余配额 23。正文没有以电力电子为最贴近领域的完整条目；`Tesla-P4CAN-Ultra` 在嵌入式一节完整展开，这里一行带过。按总 star，本页顺序是 `proxy-client-server/klanghelm-dc8c-3`（695）、`Phamjie/klanghelm-dc1a`（694）、`Mut9u/dcent-os`（111）、`lipanlp/Tesla-P4CAN-Ultra`（102）、`1RHorizon/lumix-s5m2x-ai-af`（95）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-12-02 移到 2026-12-03。昨日搜索总 star 是 klanghelm-dc1a 590、klanghelm-dc8c-3 590。今日是 694、695。这是两次搜索的总 star，没有 24 小时新增字段。`klanghelm-dc8c-3` 今日总 star 高于 `klanghelm-dc1a`，排序对调。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`klanghelm-dc8c-3`（695）是压缩效果器，名称里的 dc 不等于 `dc-dc`。`klanghelm-dc1a`（694）是压缩效果器的模型，名称里的 dc 不等于 `dc-dc`。`dcent-os`（111）的名称 `dcent` 里 dc 后面还有字母；脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。`lumix-s5m2x-ai-af`（95）的描述里 Lumix DC-S5M2X 是相机型号，不等于 `dc-dc`；脚本匹配是 AI 的 `topic:computer-vision` 与 `topic:pytorch`，不在 AI 新项目前 5，不跨节。刷写步骤不写入正文。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-12-03 stars:>2`。HTTP 200。`total_count=87`，返回 5，规则保留 3，未命中 2。剩余配额 21。正文保留 `yandanshu/AA-LIO`（53）、`Skeegan123/bloodspatial`（52）、`userjia123/RT-AGV`（45）。按总 star，本页顺序是 `nicholaslocascio/glassvoice`（147）、`Sixxxb/Afterfield`（74）、`yandanshu/AA-LIO`（53）、`Skeegan123/bloodspatial`（52）、`userjia123/RT-AGV`（45）。窗口起点从 2026-12-02 移到 2026-12-03。`tum-vision/OrthoSLAM` 的 `created_at` 是 `2026-12-02T15:24:52Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 55。昨日 `total_count` 是 90。昨日搜索总 star 是 glassvoice 132、Afterfield 74、AA-LIO 53、bloodspatial 52。今日是 147、74、53、52。这是两次搜索的总 star，没有 24 小时字段。`RT-AGV` 新进入返回的 5 条。`vinodsite8596/melodics-ultimate` 与 `linhhidayat/zed-rules` 的仓库 API 仍是 HTTP 404。
  - 名称和 topics 未命中：`nicholaslocascio/glassvoice`（总 star 147；名称没有 `slam`。搜索描述写的是由肌肉和神经网络控制的三维声道模型，“motor network” 不等于 `motor-control`）。`Sixxxb/Afterfield`（总 star 74；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-26 stars:>3`，`sort=stars`，`per_page=5`，`page=3`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-26 stars:>3`。HTTP 200。`total_count=1741`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=3`、`per_page=5`，本页是总结果里按总 star 排序后的第 11 到第 15 条。本查询正文：`flipperdevices/flipperzero-firmware`（17321）、`justcallmekoko/ESP32Marauder`（13672）、`makerspet/oomwoo`（13541，一行，完整条目在自动控制）、`jonathanmuller/NoModem`（12583）、`esphome/esphome`（12419）。上次第 3 页写在 2026-12-28 的报告里，当时推送窗口是 `pushed:>=2026-12-21`，正文是 flipperzero-firmware 17271、ESP32Marauder 13583、oomwoo 13485、esphome 12366、NoModem 12074。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`flipperzero-firmware` 的文件名是 `ReadMe.md`。`ESP32Marauder` 只记是 Wi-Fi/蓝牙工具，手法不写入正文。另有 1 条一行来自自动控制常青：`okalachev/flix`（2684，话题含 esp32）。它不在本查询本页。另有 1 条一行来自电力电子常青：`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（752，话题含 modbus）。它不在本查询本页。`ruvnet/RuView` 的仓库 API `pushed_at` 是 `2027-01-01T18:10:33Z`，满足本次窗口；`stargazers_count` 是 111059，高于本页最高搜索总 star 17321，所以不在第 11 到第 15 条里。`wled/WLED` 的仓库 API `pushed_at` 是 `2026-12-31T02:24:42Z`，满足本次窗口；`stargazers_count` 是 19406，同样高于本页最高。`xinnan-tech/xiaozhi-esp32-server` 的仓库 API `pushed_at` 是 `2027-01-01T09:05:00Z`，满足本次窗口；`stargazers_count` 是 11767，低于本页最低搜索总 star 12419。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-26 stars:>3`。HTTP 200。`total_count=11439`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 26。正文保留 `earendil-works/pi`（131079）、`thedotmack/claude-mem`（124888）、`browser-use/browser-use`（124844）。`page=3` 是总结果里的第 11 到第 15 条。按总 star，本页顺序是 pi、agent-skills、claude-mem、browser-use、open-design。`pi` 靠描述里的 LLM，话题为空。`claude-mem` 靠话题 `ai-agents`。`browser-use` 靠话题 `llm` 与 `ai-agents`。上次第 3 页（2026-12-28，推送窗口 `pushed:>=2026-12-21`）的正文是 Agent-Reach 126608、browser-use 124509、claude-mem 124336、LLMs-from-scratch 110598。`Panniantong/Agent-Reach` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-28T09:25:09Z`，满足本次推送窗口；`stargazers_count` 是 132188，高于本页最高搜索总 star 131079，所以不在第 11 到第 15 条里。`rasbt/LLMs-from-scratch` 的仓库 API `pushed_at` 是 `2026-12-29T17:26:30Z`，满足本次窗口；`stargazers_count` 是 110914，低于本页最低搜索总 star 124844。`DietrichGebert/ponytail` 的仓库 API `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次 `pushed:>=2026-12-26`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 223847，话题仍含 `llm` 与 `ai-agents`。`huggingface/transformers` 的仓库 API 星数是 170619，`langgenius/dify` 是 164088，`Comfy-Org/ComfyUI` 是 154286，都高于本页最高，应在更前页。`claude-mem` 的版本徽章这次是 18.4.0；2026-12-28 写的是 17.21.0。`browser-use` 的 README 仍写 2026-12-08 的 97.6%，安装仍钉 `browser-use==1.0.12`。`pi` 的 README 仍写需要 Node.js 22.19 或更新。另有 1 条一行来自自动控制常青：`MRPT/mrpt`（2192，话题含 computer-vision）。另有 1 条一行来自自动控制常青：`artivis/manif`（1837，话题含 computer-vision）。
  - 未命中：`addyosmani/agent-skills`（总 star 127887；描述是 “Production-grade engineering skills for AI coding agents.”。“AI coding agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 pi 和 claude-mem 之间。`nexu-io/open-design`（总 star 114346；描述是 “The 1st Collaborative AI Design Agent Workspace”，后面还有 “with your team and AI agents”。“AI Design Agent” 和空格分开的 “AI agents” 都不等于 `ai-agents`，也没有 `llm`）。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-26 stars:>3`。HTTP 200。`total_count=43`，返回 5，规则保留 2，未命中 2，另有 1 条只命中其他领域或名称词边界未计入功率器件，排除清单 0。剩余配额 24。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条，不是失败。规则留下的 `epilys/sic` 经人工剔除后，本页没有以功率器件为最贴近领域的完整条目；`DIY-LiFePO4-UPS` 在电力电子一节完整展开，这里一行带过。按总 star，本页顺序是 `neo954/sichuan-cookbook`（39）、`epilys/sic`（29）、`JacobJandon/Sicry`（23）、`BouKiCHi/HuSIC`（21）、`wkcollis1-eng/DIY-LiFePO4-UPS`（19）。星数各不相同，顺序由总 star 决定。上次第 3 页（2026-12-28，推送窗口 `pushed:>=2026-12-21`）返回的是 libresidfp 17、My-Web-Intelligence-v2 16、SICTIC-AI 14、SickGear.Docker 13、docker-sickgear 12，`total_count` 当时是 30。`total_count` 本次是 43。`source-academy/sicp` 的仓库 API `pushed_at` 是 `2027-01-01T19:24:04Z`，满足本次窗口；`stargazers_count` 是 1027，高于本页最高 39，应在更前页。`SickChill/sickchill` 的仓库 API 星数是 2446。`epilys/sic` 的仓库 API `pushed_at` 是 `2026-12-28T06:36:53Z`，满足本次窗口。`libsidplayfp/libresidfp` 的仓库 API `pushed_at` 是 `2026-12-28T19:26:47Z`，满足本次窗口；`stargazers_count` 是 17，低于本页最低 19。`OpenVVVF/Hardware` 的仓库 API `pushed_at` 是 `2026-12-24T00:09:36Z`，早于本次 `pushed:>=2026-12-26`。仓库 API 的 `stargazers_count` 是 32。`w1213ph/virtuoso-circuit-skills` 的仓库 API `pushed_at` 是 `2026-12-28T02:40:26Z`，满足本次窗口；`stargazers_count` 是 10。`SubhashUFlorida/SiC-MLIP` 的仓库 API `pushed_at` 是 `2026-12-24T23:14:59Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 7。
  - 人工剔除：`epilys/sic`（总 star 29；名称和描述命中 `sic`）。搜索描述是按标签组织的链接聚合社区。README 标题是 sic 链接聚合，写的是无 JavaScript 的论坛，不是碳化硅器件。正文不收。
  - 名称词边界未命中：`sichuan-cookbook`（39；名称 `sichuan` 里 sic 后面还有字母，不等于 `sic`。搜索描述是四川菜谱。README 写这是 1972 年成都饮食公司出版的菜谱数字化，不是碳化硅器件）、`Sicry`（23；名称 `Sicry` 里 sic 后面还有字母，不等于 `sic`。搜索描述是让 AI 程序搜索和阅读 Tor 站点的引擎。脚本匹配是 AI 的 `topic:llm` 与 `topic:ai-agents`，不在 AI 常青本页，不跨节。检索步骤不写入正文）、`HuSIC`（21；名称 `HuSIC` 里 sic 前面还有字母，不等于 `sic`。搜索描述是 PC-Engine / TG16 的声音工具）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-26 stars:>3`。HTTP 200。`total_count=464`，返回 5，规则保留 1，未命中 4。剩余配额 22。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。本查询完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（752）。按总 star，本查询本页顺序是 `postgrespro/rum`（849）、`dcs-liberation/dcs_liberation`（813）、Sungrow（752）、`proxy-client-server/klanghelm-dc8c-3`（695）、`Phamjie/klanghelm-dc1a`（694）。星数各不相同，顺序由总 star 决定。上次第 3 页（2026-12-28）的完整条目是 Sungrow 746、BYDMate 623、ha-solarman 571。Sungrow 两处都是总 star，没有 24 小时字段。`AndyShaman/BYDMate` 的仓库 API `pushed_at` 是 `2026-12-28T16:39:01Z`，满足本次窗口；`stargazers_count` 是 629，低于本页最低搜索总 star 694，所以不在第 11 到第 15 条里。`davidrapan/ha-solarman` 的仓库 API `pushed_at` 是 `2026-12-21T10:23:08Z`，早于本次 `pushed:>=2026-12-26`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 573。`fl4p/batmon-ha` 的仓库 API `pushed_at` 是 `2026-12-31T15:13:03Z`，满足本次窗口；`stargazers_count` 是 540。`syssi/esphome-jk-bms` 的仓库 API `pushed_at` 是 `2026-12-30T18:32:55Z`，满足本次窗口；`stargazers_count` 是 1084，高于本页最高 849，应在更前页。`dalathegreat/Battery-Emulator` 的仓库 API 星数是 3111，`tbnobody/OpenDTU` 是 2226，都高于本页最高。`hypery11/flipper-tesla-fsd` 的仓库 API `pushed_at` 是 `2026-12-23T18:17:54Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 2071。另有 1 条完整条目来自功率器件常青：`wkcollis1-eng/DIY-LiFePO4-UPS`（19）。它不在本查询本页。
  - 名称和搜索描述未命中电力电子：`rum`（849；描述里的 inverted 不等于 `inverter`。搜索描述是 PostgreSQL 的倒排索引访问方法）、`dcs_liberation`（813；名称里的 dc 不等于 `dc-dc`。搜索描述是 DCS World 的动态战役）、`klanghelm-dc8c-3`（695；名称里的 dc 不等于 `dc-dc`。搜索描述是压缩效果器）、`klanghelm-dc1a`（694；名称里的 dc 不等于 `dc-dc`。搜索描述是压缩效果器的模型）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-26 stars:>3`。HTTP 200。`total_count=269`，返回 5，规则保留 4，排除清单 1，未命中 0。剩余配额 29。正文保留 `okalachev/flix`（2684）、`MRPT/mrpt`（2192）、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`（2108）、`artivis/manif`（1837）。另有 1 条完整条目来自嵌入式常青第 3 页：`makerspet/oomwoo`（13541，话题含 ros2 与 slam）。它不在本查询本页。按总 star，本查询本页顺序是 flix、mrpt、awesome-NeRF-and-3DGS-SLAM、教材、manif。`page=3` 是总结果里的第 11 到第 15 条。上次第 3 页（2026-12-28）的正文是 oomwoo 13485、mrpt 2189、教材 2080、mujoco_mpc 1802。`google-deepmind/mujoco_mpc` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-23T14:51:30Z`，早于本次 `pushed:>=2026-12-26`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 1803。`introlab/rtabmap` 的仓库 API `pushed_at` 是 `2026-12-22T01:16:19Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 4194。`NVIDIA-ISAAC-ROS/isaac_ros_visual_slam` 的仓库 API `pushed_at` 是 `2026-12-22T00:24:17Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 1519。`AtsushiSakai/PythonRobotics` 的仓库 API 星数是 31294，`betaflight/betaflight` 是 12007，`MichaelGrupp/evo` 是 4395，`RainerKuemmerle/g2o` 是 3492，`luigifreda/pyslam` 是 3467，都高于本页最高搜索总 star 2684，应在更前页。`vedderb/bldc` 的仓库 API 星数是 3654；描述 “motor control” 是空格写法，名称 `bldc` 不在控制关键词表的仓库名一侧。mrpt 与教材两处都是总 star，没有 24 小时字段。`flix` 与 `manif` 新进入本页。`MRPT` 与 `manif` 同时命中 AI 的 computer-vision，完整条目在这里。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单排除：`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`（总 star 2177；话题含 `slam`，但是 awesome 合集）。
