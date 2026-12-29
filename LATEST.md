# GitHub 领域日报 · 2026-12-30

生成时间：2026-12-30 07:41（北京时间）。数据拉取开始于 2026-12-30 07:36:09（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-30（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-23 及之后有推送、总 star > 3。轮换页 `page = (当年第 364 天 mod 4) + 1 = 1`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 1 到第 5 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 给编程代理一套三维建模程序，用短脚本做出带检查的网格和 CAD 文件。领域：AI。总 star 41878，没有 24 小时新增数据。它仍排在 AI 新项目第一。
2. [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 让一块 ESP32-S3 在没有调制解调器芯片的情况下接入移动网络。领域：嵌入式 Embedded。总 star 12348，没有 24 小时新增数据。它仍排在嵌入式新项目第一。日报只写用途和限制。
3. [Keven-Crick/esp32-space-observatory](https://github.com/Keven-Crick/esp32-space-observatory) 用一块只收不发的 ESP32-C6 去听卫星和附近基站公开广播的系统信息。领域：嵌入式 Embedded。总 star 693，没有 24 小时新增数据。它新进入嵌入式新项目前 5。

今日热度页解析到 11 条，领域命中 0 条。页面上 24 小时新增最高的是 [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)，stars today 2514；描述是红队用的自主代理，没有领域关键词。手法不写入正文。其次是 [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)，stars today 2028；“Agent skills” 不等于 `ai-agents`。新项目窗口起点从 2026-11-29 移到 2026-11-30，常青推送窗口从 2026-12-22 移到 2026-12-23，常青页从第 4 页换回第 1 页。[cyyself/freeEUICC-HW](https://github.com/cyyself/freeEUICC-HW) 的 `created_at` 是 `2026-11-29T17:10:29Z`，早于本次 `created:>=2026-11-30`，不在新项目检索里。仓库 API 的 `stargazers_count` 是 308。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 12232，今日是 12348。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 11 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。页面顺序不是严格按 stars today 降序，未命中列表已重排。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 11 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发蜂窝信号，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的套接字。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 标题写成 4G 和 5G；任意 ESP32-S3 都应能用，框架徽章是 ESP-IDF 6.1.1；默认固件是只收的扫描器，扫描器不含发射代码。同一页写实验室 20 MHz 基站上，4G 手机示例在 10 次各 10 分钟的运行里有 8 次保住了地址，379 次域名查询里 363 次有应答。同一页写移动频率属于运营商，未经许可发射几乎到处都违法，支持的用法是屏蔽实验室里接到有权使用的测试基站。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：12348
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1325
- [Het-Bhavsar/loop0](https://github.com/Het-Bhavsar/loop0)
  - 说明：做一条没有屏幕的开源腕带，把脉搏光、心电、运动和皮肤温度的原始数据留在带子上，再经蓝牙按公开格式交给佩戴者，而不只交出厂商算好的分数。搜索描述写的就是这块腕带，以及板子、外壳、固件和 SDK。README 写处理器是 Ambiq Apollo4 Blue Plus，固件目录写带子一侧用 Zephyr；并写原始信号按计算大约能存 23 天。同一页写这是研究用途，不是医疗器械。进度表写原理图已完成，板子还没有厂家确认，固件在电脑上对着芯片模型通过测试并能编译，但从未在真芯片上跑过；第一只带子还没有做出来。台架表写用 Analog Devices 评估板在作者手腕上测到干净脉搏，和作者的 WHOOP 相差不到 2 bpm，并写这是一个人、一次对照，用的也不是 LOOPØ 自己的传感器板。这些是 README 的说法，不是本次实测。硬件和结构写 CERN-OHL-S v2，固件、SDK、协议和手机应用写 Apache 2.0。话题含 `zephyr`。烧录和佩戴步骤不写入正文。`created_at` 为 `2026-12-24T21:01:54Z`。
  - 领域：嵌入式 Embedded
  - 总 star：760
- [Keven-Crick/esp32-space-observatory](https://github.com/Keven-Crick/esp32-space-observatory)
  - 说明：用一块便宜的 ESP32-C6、一张贴纸天线和一扇窗，只收不发地听卫星和附近基站向所有手机公开广播的系统信息，并在本机页面上画出头顶的天空，而不能去解通话、短信或其他加密的私人流量。搜索描述写的是用 6 美元的 ESP32-C6 和贴纸天线听卫星，并写固件只收不发。README 写这是被动扫描：测无线电能量，读公开、未加密的广播，首先是每个小区发给所有手机的系统信息；并写任何版本都不会加入发射。同一页写没有本地运营商开通相应卫星直连服务的地方，同一块板仍可扫附近的 LTE、5G、蓝牙、Wi-Fi 和频谱。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0，Linux 模块是 GPL-2.0。话题含 `esp32`，描述也含 `esp32`。频率、烧录和接入步骤不写入正文。`created_at` 为 `2026-12-25T23:05:16Z`。
  - 领域：嵌入式 Embedded
  - 总 star：693
- [lipanlp/Tesla-P4CAN-Ultra](https://github.com/lipanlp/Tesla-P4CAN-Ultra)
  - 说明：给特斯拉准备一套跑在 ESP32-P4 上的三路 CAN 固件，用来在车上查看电池健康和行车状态，而不必另买一套专用诊断盒。搜索描述写的是 ESP32-P4 三路原生 CAN 增强固件，并点了双环电池健康看板和中文 CAN 抓包。README 写当前版本是 `v3.48.9-Ultra`，电池健康体检是双环只读；并写固件和实验性车控只供封闭场地与台架研究，涉及辅助驾驶、召唤和自动泊车的功能要求驾驶员全程接管。许可证写 GPL-3.0。话题含 `esp32` 与 `can-bus`，所以完整条目放在嵌入式；话题含 `bms`，电力电子一节一行带过。这条来自电力电子新项目检索，不在嵌入式本查询前 5。解锁、注入、刷写和接线步骤不写入正文。`created_at` 为 `2026-12-06T05:46:37Z`。
  - 领域：嵌入式 Embedded
  - 总 star：94

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一套三维建模程序，用几行文字描述零件，得到经过检查的模型和 CAD 文件，而不必为这些步骤启动 Blender，也不需要 GPU。搜索描述仍为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 写本机程序各不到 9 MB，或 3 MB 的 WebAssembly；许可证徽章是 MIT。同一页写更早一版用 12 个模型测过，三试之内通过率 95.5%，对照 Blender 的 Python 接口是 79.1%。这些是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。搜索描述里的 1.2 MB 和 README 写出的体积不一致，正文以 README 为准。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：41878
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：8385
- [future-agi/omega](https://github.com/future-agi/omega)
  - 说明：给要连续跑几个小时、跨过崩溃、还能组成小队的代理准备一套 TypeScript 框架，让人交出目标和工具之后，代理按日程和事件自己往下做，而不是一轮问答就结束。搜索描述是 “Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)”。README 写代理、工具和团队用 TypeScript 定义，需要 Node.js 22.18 或更新；Python 一侧用客户端去调用已经起来的服务。同一页写它面向一直在线的代理：可以按 webhook、日程和睡眠时段的记忆整理醒来，并用持久工作流跨过崩溃。许可证徽章是 Apache-2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。README 里的内部评测数字写明不是独立审计，正文不把它们写成实测。安装命令不写入正文。`created_at` 为 `2026-12-10T07:24:56Z`。
  - 领域：AI
  - 总 star：7777

### 功率器件 Power Devices

- [MMNT-ai/CMOS-Analog-Design-Cadence](https://github.com/MMNT-ai/CMOS-Analog-Design-Cadence)
  - 说明：用 Cadence Virtuoso 做一套模拟 CMOS 课程作业，先对照两只 NMOS 的阈值和本征增益，再搭差分对和共源共栅放大器，用来把器件特性和放大器指标放在同一份仿真记录里。搜索描述写的是 MOS 器件表征、差分对放大器（20.5 dB、共模抑制比 53 dB）和共源共栅放大器（增益 37.25 dB、带宽 1.04 MHz）。README 写差分对仿真增益是 20.5 dB、共模抑制比 53 dB；共源共栅在 1 pF 负载、1 MHz 带宽约束下，仿真增益 37.25 dB、带宽 1.041 MHz；再用一种直流和交流阻值不同的负载想法，增益到 45 dB。这些是 README 的数字，不是本次实测。许可证写 MIT。话题含 `mosfet`。打开原理图库需要同一套 PDK 的 Virtuoso，步骤不写入正文。`created_at` 为 `2026-12-24T20:39:00Z`。
  - 领域：功率器件 Power Devices
  - 总 star：4

### 电力电子电源 Power Supply

- [lipanlp/Tesla-P4CAN-Ultra](https://github.com/lipanlp/Tesla-P4CAN-Ultra) — 见上方「嵌入式」完整条目。话题含 bms，此处不展开。领域：电力电子电源 Power Supply。总 star：94。这条来自电力电子新项目检索。

### 自动控制 Control

- [yandanshu/AA-LIO](https://github.com/yandanshu/AA-LIO)
  - 说明：给高速、几何退化、车流又密的公路隧道准备一套只在 CPU 上跑的激光雷达惯性里程计，进隧道后改按隧道轴线来估姿态，并把动态车辆从单帧里拿掉，而不让高度在长距离上漂走。搜索描述是 “AA-LIO: Axis-Aware LiDAR-Inertial Odometry for Dynamic and Geometrically Degenerate Road Tunnels”。README 写它在进入隧道后打开轴线感知分支：用轻量卷积网络判断是否在隧道里，估局部圆弧轴线，再在横截面上去掉动态交通，并把激光残差按轴向和非轴向分开归一。基准表写 GEODE 上三维绝对位姿误差 20.27–70.70 m、每帧 9.25 ms，HK-MEMS 上平均二维绝对位姿误差 24.28 m、每帧 17.62 ms。这些是 README 的数字，不是本次实测。许可证徽章是 BSD 3-Clause。话题含 `slam`。依赖写的是 ROS Noetic，话题里的 `ros` 不等于 `ros2`。编译和运行步骤不写入正文。`created_at` 为 `2026-12-14T13:57:18Z`。
  - 领域：自动控制 Control
  - 总 star：50

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 1 页，本页是各查询按总 star 排序后的第 1 到第 5 条。推送窗口是 2026-12-23 及之后，和 2026-12-26 那次第 1 页用的 2026-12-19 不是同一批候选。

### 嵌入式 Embedded

- [ruvnet/RuView](https://github.com/ruvnet/RuView)
  - 说明：用普通 Wi-Fi 的反射做不用摄像头的空间感知，用来判断房间里有没有人、粗看姿态和生命体征，而不是再装一套视频监控。搜索描述写的是把商品 Wi-Fi 信号变成实时空间智能、生命体征和存在检测。README 写一张 9 美元的 ESP32 读反射，存在检测用的 v2 编码器是留出时间三元组准确率 82.3%；旧的 100% presence 是单类录音，已经撤回。设备端第一版姿态模型写 PCK@20 为 3.0%，并写实时路径仍是 `confidence=0` 的占位；MM-Fi 上的躯干 PCK@20 写单模型 82.69%、三模型集成 83.59%，README 写这是另一份已发布的基准，不是这块板上正在跑的模型。这些是 README 的数字，不是本次实测。许可证徽章是 MIT。话题含 `esp32` 与 `firmware`。话题里的 `mcp` 是裸 mcp，不是本次 AI 关键词。话题里的 `wifi-security` 不是本次领域词。烧录和标定步骤不写入正文。入侵检测相关做法不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：110812
- [raysan5/raylib](https://github.com/raysan5/raylib)
  - 说明：给游戏和图形原型提供一个小的 C 库，让嵌入式和教学项目不用先搭一套完整引擎就能画图、处理输入。搜索描述是 “A simple and easy-to-use library to enjoy videogames programming”。README 写它适合原型、工具、图形应用、嵌入式系统和教学。许可证是未经修改的 zlib/libpng。话题含 `embedded` 与 `esp32`。话题里的 `riscv` 不等于 `risc-v`。提交徽章指向的标签是 6.2。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：36172
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
  - 说明：在 ESP32 一类智能硬件上做实时语音和多模态交互，把说话接到云端代理，并用设备侧能力去控灯、电机和屏幕，而不是只在手机应用里对话。搜索描述写的是面向智能硬件的实时语音与多模态交互，以及开源 ESP32 实现和通信协议。README 写设备负责离线唤醒、采音、回声消除和本地外设控制，云端负责理解和生成；默认连官方服务，也可以按公开协议接到自己的后端。同一页写现在要求 ESP-IDF v6.0.1 或更新，推荐 `release/v6.1`，5.x 不再支持；ESP32-S31 构建要 IDF 6.1 或更新。个人用户可注册后使用 Qwen 实时模型。许可证徽章是 MIT。话题含 `esp32`，描述也含 `esp32`，所以完整条目放在嵌入式；话题含 `llm`，AI 一节一行带过。话题里的 `mcp` 不是本次 AI 关键词。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：35368
- [lvgl/lvgl](https://github.com/lvgl/lvgl)
  - 说明：给小 MCU 和带 3D 能力的 MPU 做一套嵌入式界面库，用来在自己的板上画控件，而不必为每块屏重写一套 UI。搜索描述写这是给小 MCU 和带 3D 能力的 MPU 用的嵌入式界面库。README 写一个典型界面大约要 100 kB RAM 和 200–300 kB 闪存，库本身按 MIT 分发；并写 LVGL Pro 的商业使用要另付许可。这些是 README 的说法，不是本次实测。话题含 `embedded-ui`（按词边界计入 `embedded`）、`esp32`、`stm32` 与 `zephyr`。集成步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25511
- [arendst/Tasmota](https://github.com/arendst/Tasmota)
  - 说明：给 ESP8266 和 ESP32 的现成智能家居设备换一套本地固件，用网页、定时器和规则做自动化，而不把控制交到云上。搜索描述写的就是网页配置、OTA、MQTT、HTTP、串口或 KNX。README 写了 Modbus，也写 ESP32 可以不经 MQTT 直接做 Matter。搜索话题没有 `modbus`，不另开一节。许可证写 GPL-3.0-only。话题含 `esp32` 与 `firmware`，描述也含 `esp32`。刷写步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25137
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13515。这条来自自动控制常青检索，不在嵌入式本查询前 5。
- [hypery11/flipper-tesla-fsd](https://github.com/hypery11/flipper-tesla-fsd)
  - 说明：给 Flipper Zero 和 ESP32 做一套特斯拉 CAN 总线工具，用来在车上读诊断和电池管理数据，而不必另买一套专用诊断盒。搜索描述写的是 Flipper Zero 与 ESP32 上的特斯拉改装，并点了 BMS 仪表和 CAN 采集。README 写这是开源的特斯拉 CAN 工具，覆盖 Model 3、Model Y、Model S 和 Model X，并写非订阅功能包括电池管理仪表和诊断。许可证徽章是 GPL-3.0。话题含 `can-bus`，描述里有 `esp32` 与 `bms`，所以完整条目放在嵌入式；电力电子一节一行带过。这条来自电力电子常青检索，不在嵌入式本查询前 5。解锁、注入和接线步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：2054

### AI

- [huggingface/transformers](https://github.com/huggingface/transformers)
  - 说明：用同一套模型定义去加载、推理和训练文本、视觉、音频和多模态模型，免得每个新模型都重写一遍训练和推理脚手架。搜索描述写的就是这个框架。README 写每个模型在 PyTorch 里定义一次，训练和推理都用这份定义。许可证是 Apache 2.0。话题含 `llm`、`pytorch` 与 `transformer`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：170501
- [langgenius/dify](https://github.com/langgenius/dify)
  - 说明：把智能体工作流、模型接入和工具调用放在一个可以自托管的工作台里，让原型不用推倒重来就能接到生产。搜索描述写的是在云、VPC 或自托管环境里搭工作流。README 写可以用可视化编辑器把模型、工具和数据接起来，再发布成网页应用或接口。许可证写 Apache 2.0。话题含 `llm`。话题里的 `mcp` 不是额外的 AI 关键词。描述里的 RAG 不参与归类。安装步骤不写入正文。
  - 领域：AI
  - 总 star：163945
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
  - 说明：用节点图把扩散模型的推理和生成串起来，让图像、视频、音频和三维的每一步参数都能单独换，而不是只给一个黑盒按钮。搜索描述写它是模块化的扩散模型界面和后端。README 写节点图覆盖图像、视频、三维、音频和文本，并写重点是本地消费级硬件。搜索描述里的 “fastest” 和 README 里的 “most optimized” 都是仓库自己的说法，不是本次实测。话题含 `pytorch` 与 `stable-diffusion`（按词边界计入 `diffusion`）。安装步骤不写入正文。
  - 领域：AI
  - 总 star：153812
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) — 见上方「嵌入式」完整条目。话题含 llm，此处不展开。领域：AI。总 star：35368。这条来自嵌入式常青检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本页没有以功率器件为归类的完整条目。

### 电力电子电源 Power Supply

- [hypery11/flipper-tesla-fsd](https://github.com/hypery11/flipper-tesla-fsd) — 见上方「嵌入式」完整条目。描述含 bms，此处不展开。领域：电力电子电源 Power Supply。总 star：2054。这条来自电力电子常青检索。

### 自动控制 Control

- [AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics)
  - 说明：用可运行的 Python 示例配一本在线教材，把定位、建图、SLAM、路径规划和路径跟踪这些机器人算法放在一起对照，而不是只给公式。搜索描述是 “Python sample codes and textbook for robotics algorithms.”。这是算法示例加教材，不是公开课清单，正文保留。README 写本地安装要求 Python 3.13.x，License 一节写 MIT。话题含 `slam`。话题里单独的 `control` 不等于 `control-systems`。运行步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：31254
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己打印、自己装的扫地机器人，用二维激光建图并在家里自己走，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能装出来，今天只能在仿真里跑，组装说明要等第一份物料单在真机上核对之后；清单里已经有一份粗略物料单。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。组装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13515
- [betaflight/betaflight](https://github.com/betaflight/betaflight)
  - 说明：给竞速、花飞、影视、长航时、微型机和固定翼这些无人机提供开源飞控固件，让不同厂家的飞控板用同一套飞控逻辑。搜索描述是 “Open Source Flight Controller Firmware”。README 写支持 STM32 F4、F7、G4、H5 和 H7，另有开发者预览的 C5 和 N6，以及 AT32F435、APM32、RP2350，还有实验性的 ESP32 和 X32。搜索话题没有这些词，不跨到嵌入式。许可证徽章是 GPL v3。话题含 `flight-controller`。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：11994
- [MichaelGrupp/evo](https://github.com/MichaelGrupp/evo)
  - 说明：用一个 Python 包去对齐、量误差和对照里程计与 SLAM 吐出来的轨迹，免得每换一个数据集就重写一套评测脚本。搜索描述是 “Python package for the evaluation of odometry and SLAM”。README 写支持 TUM 轨迹、KITTI 位姿、EuRoC 的 csv，以及带位姿或里程计话题的 ROS 和 ROS 2 bag；并写它不是某一个数据集协议的一对一复刻。要求 Python 3.11 及以上。许可证写 GPL-3.0 或更新。话题含 `ros2` 与 `slam`。安装命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：4392

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 Tesla-P4CAN-Ultra（嵌入式完整，电力电子新项目一行）、xiaozhi-esp32（嵌入式完整，AI 常青一行）、oomwoo（自动控制完整，嵌入式常青一行）、flipper-tesla-fsd（嵌入式完整，电力电子常青一行）。同一领域不再写第二行。`jonathanmuller/NoModem` 只出现在嵌入式新项目。搜索总 star 是 12348，低于嵌入式常青本页最低 25137，本次常青第 1 页没有它。`infiniflow/ragflow` 出现在今日热度页：热度页没有 topics，描述里的 RAG 是弱词，`agent-native` 不等于 `ai-agents`，也没有 `llm`。仓库 API 的话题含 `ai-agents`，但 A 块不按仓库 API 的话题补计。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`。下列 30 个仓库 HTTP 200：`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`Het-Bhavsar/loop0`、`Keven-Crick/esp32-space-observatory`、`bluestonepatch98/espressif-esptool`、`wrong-nebula/sculta`、`ACE-Music/ACE-Music-V1-Flash`、`future-agi/omega`、`Manas-H13/SIC-Ecommerce-MVK`、`MMNT-ai/CMOS-Analog-Design-Cadence`、`sickerine/sic`、`lipanlp/Tesla-P4CAN-Ultra`、`vinodsite8596/melodics-ultimate`、`yandanshu/AA-LIO`、`ruvnet/RuView`、`raysan5/raylib`、`78/xiaozhi-esp32`、`lvgl/lvgl`、`arendst/Tasmota`、`huggingface/transformers`、`langgenius/dify`、`Comfy-Org/ComfyUI`、`foresterre/imagineer`、`hypery11/flipper-tesla-fsd`、`AtsushiSakai/PythonRobotics`、`makerspet/oomwoo`、`betaflight/betaflight`、`Aleksoid1978/MPC-BE`、`MichaelGrupp/evo`、`opendatalab/MinerU`。其中 `Aleksoid1978/MPC-BE` 的路径是 `docs/README.md`，接口返回的文件名仍是 `README.md`；其余路径都是 `README.md`。`Craftloophill/3df-zephyr` 与 `Agarwal60/stm32cubeide` 的 README 读取是 HTTP 404。另 102 次仓库 API 读取 HTTP 200。`Craftloophill/3df-zephyr`、`Agarwal60/stm32cubeide`、`linhhidayat/zed-rules` 的仓库 API 是 HTTP 404，正文按本次搜索结果处理，不补昨日星数。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`esp32-space-observatory` 的频率、烧录和接入步骤未写入正文。`loop0`、`sculta`、`ACE-Music`、`omega`、`CMOS-Analog-Design-Cadence`、`AA-LIO`、`RuView`、`raylib`、`xiaozhi-esp32`、`lvgl`、`Tasmota`、`transformers`、`dify`、`ComfyUI`、`PythonRobotics`、`oomwoo`、`betaflight`、`evo` 的安装、烧录、装配、配网或运行步骤未写入正文。`Tesla-P4CAN-Ultra` 与 `flipper-tesla-fsd` 的解锁、注入、刷写和接线步骤未写入正文。`RuView` 的入侵检测做法未写入正文。`SicuWave/SicuSDK`、`ChongYep/sicnu-edu-toolkit`、`sai2fast/zword`、`yetone/alma`、`msitarzewski/agency-agents`、`langflow-ai/langflow`、`Phamjie/klanghelm-dc1a`、`proxy-client-server/klanghelm-dc8c-3`、`Mut9u/dcent-os`、`1RHorizon/lumix-s5m2x-ai-af`、`SickChill/sickchill`、`source-academy/sicp`、`SickGear/SickGear`、`siconos/siconos`、`dalathegreat/Battery-Emulator`、`tbnobody/OpenDTU`、`mjbots/moteus`、`pnoker/iot-dc3`、`nicholaslocascio/glassvoice`、`Sixxxb/Afterfield`、`tum-vision/OrthoSLAM` 未读取 README，按搜索描述和名称词边界判断。`zword` 的逆向步骤未写入正文。`Decepticon` 的手法未写入正文。`Agent-Reach` 的采集步骤未写入正文。`lumix-s5m2x-ai-af` 的刷写步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 11 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 11 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 11 条，仓库集合和顺序相同。stars today 全部不变。总 star 有几条比第一次多 1 到 5：`agent-sprite-forge` 12947、`Horizon` 23735、`Agent-Reach` 130204、`skills` 360742、`everything` 17410。正文用第一次解析的数字。今日页面本身有 11 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`BitterSecurity/Decepticon`（30327，2514；红队用的自主代理。手法不写入正文）、`0x0funky/agent-sprite-forge`（12946，2028；把请求做成二维游戏素材的代理技能。“Agent skills” 不等于 `ai-agents`）、`thisnick/agent-wechat`（5098，1875；开源微信客户端，描述里的 AI agents 是空格写法）、`Panniantong/Agent-Reach`（130199，1682；给代理读和搜索若干网站。页面没有 topics，描述里的 “AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`。采集步骤不写入正文）、`Thysrael/Horizon`（23732，1223；新闻雷达，描述里的 AI 是弱词）、`mattpocock/skills`（360739，1073；工程师技能目录，没有领域关键词）、`HeyPuter/everything`（17407，865；重做并开源一批软件，没有领域关键词）、`pbakaus/impeccable`（132974，528；给编程代理的设计用语，描述里的 AI 是弱词）、`NousResearch/hermes-agent`（277486，365；会跟着人一起长的代理，描述没有领域关键词）、`infiniflow/ragflow`（96647，273；代理原生的检索库。描述里的 RAG 是弱词，`agent-native` 不等于 `ai-agents`）、`shinyobjectz/raea`（7732，222；按描述生成视频、三维和游戏，描述里的 AI 是弱词）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。昨日热度里的 `opendatalab/MinerU` 今日不在这 11 条里。仓库 API 的 `stargazers_count` 是 89032。昨日 Trending 总 star 是 88277。这是页面总 star 和仓库 API 星数，来源不同，不把差值写成今日新增。昨日未命中列表里的 `lusor-ai/lusor`、`sergebulaev/linkedin-skills`、`NVIDIA/warp`、`google/or-tools`、`yushui2022/Moltskin-Browser` 这次不在这 11 条里。仓库 API 的 `stargazers_count` 分别是 3071、9401、8939、16887、2118。

### B. 领域新项目（`created:>=2026-11-30 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-30 stars:>2`。HTTP 200。`total_count=562`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `espressif-esptool` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（12348）、`whstudio123/ChipCell`（1325）、`Het-Bhavsar/loop0`（760）、`Keven-Crick/esp32-space-observatory`（693）。窗口起点从 2026-11-29 移到 2026-11-30。昨日这几条里，NoModem、ChipCell、loop0 的 `created_at` 都不早于 2026-11-30，仍在结果里。昨日搜索总 star 是 NoModem 12232、ChipCell 1298、loop0 720。今日是 12348、1325、760。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`esp32-space-observatory` 新进入本页。`boraiks/circuitplan.com` 的 `created_at` 是 `2026-12-02T18:56:07Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 443。`HeroesLament/newmodem` 的 `created_at` 是 `2026-12-20T21:00:27Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 586。`TKasperczyk/jarvis-arc` 的 `created_at` 是 `2026-12-16T17:27:52Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 315。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 308。`chukwudiwhite/platformio` 本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 671。`Craftloophill/3df-zephyr` 与 `Agarwal60/stm32cubeide` 昨日还在检索结果里，本次仓库 API 是 HTTP 404。另有 1 条完整条目来自电力电子新项目：`lipanlp/Tesla-P4CAN-Ultra`（94）。它不在本查询本页。
  - 人工剔除：`bluestonepatch98/espressif-esptool`（总 star 688；描述含 `esp32`）。搜索描述写 Espressif 把 Esptool 作为给 ESP32 和 ESP8266 烧录固件的官方命令行工具。README 标题是 Espressif Esptool - Serial Bootloader Flashing Utility on Windows 10/11，页首类型徽章是 Reference，并写这一页记录的是 Windows 二进制的命令用法，许可证和版本历史要看官方仓库。这不是乐鑫的官方代码仓库。正文不收。烧录步骤不写入正文。`created_at` 为 `2026-12-13T03:21:46Z`。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-30 stars:>2`。HTTP 200。`total_count=3469`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（41878）、`ACE-Music/ACE-Music-V1-Flash`（8385）、`future-agi/omega`（7777）。昨日搜索总 star 是 sculta 41192、ACE-Music 8497、omega 7257。今日是 41878、8385、7777。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。ACE-Music 的今日搜索总 star 低于昨日，仍按今日搜索接口原样记录。`alesha-pro/llm.asm` 的 `created_at` 是 `2026-11-25T07:28:51Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 9888。`nexu-io/opengame` 的 `created_at` 是 `2026-11-25T10:35:45Z`，同样早于本次窗口。仓库 API 的 `stargazers_count` 是 8031。`clipy-recorder/clipy` 的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 6528。`Robbyant/lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 851。`sculta` 的搜索描述仍写 1.2 MB；README 写本机各不到 9 MB、WASM 3 MB，许可证徽章是 MIT。
  - 未命中：`yetone/alma`（总 star 8030；描述是 “AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android”。“AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。`sai2fast/zword`（总 star 7239；描述是 “The reverse engineering engine built for AI agents”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。逆向步骤不写入正文。昨日搜索总 star 是 alma 7660、zword 7115。今日是 8030、7239。这是两次搜索的总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-30 stars:>2`。HTTP 200。`total_count=8`，返回 5，规则保留 3，未命中 2。剩余配额 25。`total_count=8`，第 6 到第 8 条未返回，不猜测。规则留下的 `SIC-Ecommerce-MVK` 和 `sickerine/sic` 经人工剔除后，正文保留 `MMNT-ai/CMOS-Analog-Design-Cadence`（4）。按总 star，本页顺序是 `SicuWave/SicuSDK`（6）、`Manas-H13/SIC-Ecommerce-MVK`（4）、`ChongYep/sicnu-edu-toolkit`（4）、`MMNT-ai/CMOS-Analog-Design-Cadence`（4）、`sickerine/sic`（3）。三条 4 星的接口先后没有完整保留，未补查。昨日 `total_count` 是 6，本次是 8。昨日搜索总 star 是 CMOS 4，本次仍是 4。`MONader30NK/SICXE_OnePass_Assembler` 的 `created_at` 是 `2026-12-07T20:16:06Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 3。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`sickerine/sic`（总 star 3；名称命中 `sic`）。搜索描述是用 Blood 从零写的、兼容 Meilisearch 的实验性搜索引擎。README 标题是 sic，写的是按词、按意思或两者一起搜，目标是做成 Meilisearch 的替换，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-26T21:01:38Z`。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicnu-edu-toolkit`（4；名称 `sicnu` 里 sic 后面还有字母，不等于 `sic`。搜索描述是四川师范大学课表和教务 PDF 工具，与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-30 stars:>2`。HTTP 200。`total_count=116`，返回 5，规则保留 1，未命中 2，另有 2 条只命中其他领域。剩余配额 23。正文没有以电力电子为最贴近领域的完整条目；`Tesla-P4CAN-Ultra` 在嵌入式一节完整展开，这里一行带过。按总 star，本页顺序是 `Phamjie/klanghelm-dc1a`（503）、`proxy-client-server/klanghelm-dc8c-3`（495）、`Mut9u/dcent-os`（111）、`lipanlp/Tesla-P4CAN-Ultra`（94）、`1RHorizon/lumix-s5m2x-ai-af`（85）。窗口起点从 2026-11-29 移到 2026-11-30。昨日搜索总 star 是 klanghelm-dc1a 472、klanghelm-dc8c-3 472。今日是 503、495。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`klanghelm-dc1a`（503）是压缩效果器的模型，名称里的 dc 不等于 `dc-dc`。`klanghelm-dc8c-3`（495）是压缩效果器，名称里的 dc 不等于 `dc-dc`。`dcent-os`（111）的名称 `dcent` 里 dc 后面还有字母；脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。`lumix-s5m2x-ai-af`（85）的描述里 Lumix DC-S5M2X 是相机型号，不等于 `dc-dc`；脚本匹配是 AI 的 `topic:computer-vision` 与 `topic:pytorch`，不在 AI 新项目前 5，不跨节。刷写步骤不写入正文。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-30 stars:>2`。HTTP 200。`total_count=95`，返回 5，规则保留 2，未命中 3。剩余配额 21。规则留下的 `melodics-ultimate` 经人工剔除后，正文保留 `yandanshu/AA-LIO`（50）。按总 star，本页顺序是 `vinodsite8596/melodics-ultimate`（463）、`nicholaslocascio/glassvoice`（97）、`Sixxxb/Afterfield`（74）、`tum-vision/OrthoSLAM`（53）、`yandanshu/AA-LIO`（50）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-29 移到 2026-11-30。昨日 `total_count` 是 94。昨日搜索总 star 是 melodics-ultimate 428、glassvoice 88、Afterfield 73。今日是 463、97、74。这是两次搜索的总 star，没有 24 小时字段。`linhhidayat/zed-rules` 昨日还在控制新项目结果里，本次仓库 API 是 HTTP 404。`Robbyant/lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次窗口起点，不在新项目检索里。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 463；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录，页首类型徽章是 Reference。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 428，本次是 463。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`nicholaslocascio/glassvoice`（总 star 97；名称没有 `slam`。搜索描述写的是由肌肉和神经网络控制的三维声道模型，“motor network” 不等于 `motor-control`）。`Sixxxb/Afterfield`（总 star 74；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 53；名称 `OrthoSLAM` 里 slam 前面还有字母，词边界不等于 `slam`。描述也没有连字符 `slam`）。正文不收。

### C. 领域常青（`pushed:>=2026-12-23 stars:>3`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-23 stars:>3`。HTTP 200。`total_count=1645`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=1`、`per_page=5`，本页是总结果里按总 star 排序后的第 1 到第 5 条。本查询正文：`ruvnet/RuView`（110812）、`raysan5/raylib`（36172）、`78/xiaozhi-esp32`（35368）、`lvgl/lvgl`（25511）、`arendst/Tasmota`（25137）。上次第 1 页写在 2026-12-26 的报告里，当时推送窗口是 `pushed:>=2026-12-19`，正文是 RuView 110455、raylib 36120、xiaozhi-esp32 35074、lvgl 25475、Tasmota 25114。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`RuView` 的设备端姿态模型仍写 PCK@20 为 3.0%，并写实时路径仍是 `confidence=0` 的占位；82.69% 与 83.59% 仍标明是 MM-Fi 上的另一份基准。`raylib` 的话题 `riscv` 不等于 `risc-v`。`lvgl` 的话题 `embedded-ui` 按词边界计入 `embedded`。README 这次写库本身是 MIT，LVGL Pro 的商业使用要另付许可。`xiaozhi-esp32` 的话题含 `llm`，完整条目放在嵌入式。`Tasmota` 的 README 写了 Modbus，也写了 Matter；搜索话题没有 `modbus`，不另开节。`jonathanmuller/NoModem` 这次不在返回的 5 条里。搜索总 star 是 12348，低于本页最低 25137。`flipperdevices/flipperzero-firmware` 的仓库 API `pushed_at` 是 `2026-12-24T20:14:59Z`，满足本次窗口；`stargazers_count` 是 17300，低于本页最低搜索总 star 25137，所以不在第 1 到第 5 条里。另有 1 条一行来自自动控制常青：`makerspet/oomwoo`（13515，话题含 esp32）。它不在本查询本页。另有 1 条完整条目来自电力电子常青：`hypery11/flipper-tesla-fsd`（2054，话题含 can-bus，描述含 esp32 与 bms）。它不在本查询本页。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-23 stars:>3`。HTTP 200。`total_count=11552`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 26。正文保留 `huggingface/transformers`（170501）、`langgenius/dify`（163945）、`Comfy-Org/ComfyUI`（153812）。`page=1` 是总结果里的第 1 到第 5 条。`transformers` 靠话题 `llm`、`pytorch` 与 `transformer`。`dify` 靠话题 `llm`。`ComfyUI` 靠话题 `pytorch` 与 `stable-diffusion`。上次第 1 页（2026-12-26，推送窗口 `pushed:>=2026-12-19`）的正文是 transformers 170293、dify 163714、ComfyUI 153047。两处都是总 star，没有 24 小时字段。`DietrichGebert/ponytail` 的仓库 API `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次 `pushed:>=2026-12-23`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 221867，话题仍含 `llm` 与 `ai-agents`。`msitarzewski/agency-agents` 与 `langflow-ai/langflow` 的搜索总 star 分别是 178956、157582，高于本页保留条目，但规则未命中，所以不进正文。`rasbt/LLMs-from-scratch` 的仓库 API `pushed_at` 是 `2026-12-29T17:26:30Z`，满足本次窗口；`stargazers_count` 是 110743，低于本页最低搜索总 star 153812。另有 1 条一行来自嵌入式常青：`78/xiaozhi-esp32`（35368，话题含 llm）。它不在本查询本页。
  - 未命中：`msitarzewski/agency-agents`（总 star 178956；描述是 “A complete AI agency at your fingertips”。“AI agency” 不等于 `ai-agents`，也没有 `llm`。仓库 API 的话题为空）。`langflow-ai/langflow`（总 star 157582；描述是 “building and deploying AI-powered agents and workflows”。“AI-powered agents” 是空格写法，不等于 `ai-agents`。仓库 API 的话题含 `large-language-models`，不等于 `llm`，也不含本次检索用的 `topic:llm`）。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-23 stars:>3`。HTTP 200。`total_count=37`，返回 5，规则保留 1，未命中 4，排除清单 0。剩余配额 24。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。规则留下的 `imagineer` 经人工剔除后，本页没有以功率器件为归类的完整条目。按总 star，本页顺序是 `SickChill/sickchill`（2447）、`source-academy/sicp`（1027）、`SickGear/SickGear`（811）、`foresterre/imagineer`（226）、`siconos/siconos`（189）。上次第 1 页（2026-12-26）剔除撞名后也是空的。`source-academy/sicp` 2026-12-26 报告写仓库 API 星数是 1026，本次搜索总 star 是 1027。两处来源不同，不把差值写成今日新增。`w1213ph/virtuoso-circuit-skills` 的仓库 API `pushed_at` 是 `2026-12-28T02:40:26Z`，满足本次窗口；`stargazers_count` 是 8，低于本页最低搜索总 star 189。`SubhashUFlorida/SiC-MLIP` 的仓库 API `pushed_at` 是 `2026-12-24T23:14:59Z`，满足本次窗口；`stargazers_count` 是 7。`OpenVVVF/Hardware` 的仓库 API `pushed_at` 是 `2026-12-24T00:09:36Z`，满足本次窗口；`stargazers_count` 是 31。`epilys/sic` 的仓库 API `pushed_at` 是 `2026-12-28T06:36:53Z`，满足本次窗口；`stargazers_count` 是 29。
  - 人工剔除：`foresterre/imagineer`（总 star 226；话题含 `sic`，描述也含 `sic`）。搜索描述写这是终端里的图像处理和转换，并写 Formerly 'sic'。README 写 `imagineer` 以前叫 `sic`，原意是 simple image cli，现在是 image-rs 的命令行前端，不是碳化硅器件。话题和描述里的 `sic` 是旧项目名。正文不收。
  - 名称词边界未命中：`sickchill`（2447；名称 `SickChill` 里 sic 后面还有字母。搜索描述是 “Less rage, more chill.”）、`sicp`（1027；名称 `sicp` 里 sic 后面还有字母。搜索描述是 SICP 的 XML 源）、`SickGear`（811；名称 `SickGear` 里 sic 后面还有字母。搜索描述是电视订阅下载工具）、`siconos`（189；名称 `siconos` 里 sic 后面还有字母。搜索描述是非光滑动力系统仿真框架）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-23 stars:>3`。HTTP 200。`total_count=440`，返回 5，规则保留 1，未命中 2，另有 2 条只命中其他领域。剩余配额 22。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。正文没有以电力电子为最贴近领域的完整条目；`flipper-tesla-fsd` 在嵌入式一节完整展开，这里一行带过。按总 star，本查询本页顺序是 `dalathegreat/Battery-Emulator`（3100）、`tbnobody/OpenDTU`（2223）、`hypery11/flipper-tesla-fsd`（2054）、`mjbots/moteus`（1437）、`pnoker/iot-dc3`（1282）。星数各不相同，顺序由总 star 决定。上次第 1 页（2026-12-26）剔除 Finbuckle 之后也没有完整条目，当时本页是 Battery-Emulator 3096、OpenDTU 2221、flipper-tesla-fsd 2034、Finbuckle 1639、moteus 1430。Battery-Emulator、OpenDTU、flipper-tesla-fsd、moteus 两处都是总 star，没有 24 小时字段。`iot-dc3` 新进入本页。`davidrapan/ha-solarman` 的仓库 API `pushed_at` 是 `2026-12-21T10:23:08Z`，早于本次 `pushed:>=2026-12-23`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 572。`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant` 的仓库 API `pushed_at` 是 `2026-12-29T16:57:20Z`，满足本次窗口；`stargazers_count` 是 748，低于本页最低搜索总 star 1282，所以不在第 1 到第 5 条里。名称里的 `Inverter` 能按词边界计入，但不在本页。`AndyShaman/BYDMate` 的仓库 API `pushed_at` 是 `2026-12-28T16:39:01Z`，满足本次窗口；`stargazers_count` 是 627。`syssi/esphome-jk-bms` 的仓库 API `pushed_at` 是 `2026-12-14T09:10:02Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 1084。`fl4p/batmon-ha` 的仓库 API `pushed_at` 是 `2026-12-29T10:13:22Z`，满足本次窗口；`stargazers_count` 是 540。
  - 名称和搜索描述未命中电力电子：`Battery-Emulator`（3100；描述里的 “solar inverters” 是复数，词边界不等于 `inverter`。它是把电动车电池包转去配光伏逆变器做固定储能的软件，规则未计入）、`OpenDTU`（2223；描述 “Inverters” 是复数，不等于 `inverter`。脚本匹配是嵌入式的 `topic:esp32` 与 `desc:esp32`，不在嵌入式常青前 5，不跨节）、`moteus`（1437；描述是 “Brushless DC motor controller”。“motor controller” 是空格写法，不等于 `motor-control`；名称和描述也没有 `bms`、`inverter`、`dc-dc`）、`iot-dc3`（1282；名称 `dc3` 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:modbus` 与 AI 的 `topic:ai-agents`，不在这两个领域常青前 5，不跨节）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-23 stars:>3`。HTTP 200。`total_count=262`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `MPC-BE` 经人工剔除后，正文保留 `AtsushiSakai/PythonRobotics`（31254）、`makerspet/oomwoo`（13515）、`betaflight/betaflight`（11994）、`MichaelGrupp/evo`（4392）。按总 star，本查询本页顺序是 PythonRobotics、oomwoo、betaflight、MPC-BE、evo。`page=1` 是总结果里的第 1 到第 5 条。上次第 1 页（2026-12-26）的正文是 PythonRobotics 31193、oomwoo 13472、betaflight 11965、rtabmap 4179。PythonRobotics、oomwoo、betaflight 两处都是总 star，没有 24 小时字段。`evo` 重新进入本页。2026-12-22 第 1 页的搜索总 star 是 4389，本次是 4392。`introlab/rtabmap` 这次不在返回的 5 条里，本次没有另读它的仓库 API，不猜它现在的星数。`google-deepmind/mujoco_mpc` 的仓库 API `pushed_at` 是 `2026-12-23T14:51:30Z`，满足本次推送窗口；`stargazers_count` 是 1801，低于本页最低搜索总 star 4392。`NVIDIA-ISAAC-ROS/isaac_ros_visual_slam` 的仓库 API `pushed_at` 是 `2026-12-22T00:24:17Z`，早于本次 `pushed:>=2026-12-23`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 1519。`oomwoo` 同时命中嵌入式，完整条目在这里。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Aleksoid1978/MPC-BE`（总 star 4908；名称命中 `mpc`）。搜索描述是 Windows 上的音视频播放器。README 写 MPC-BE 是 Windows 的音视频播放器，基于 Media Player Classic。名称里的 `mpc` 是播放器缩写，不是模型预测控制。正文不收。
