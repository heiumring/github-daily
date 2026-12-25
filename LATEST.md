# GitHub 领域日报 · 2026-12-26

生成时间：2026-12-26 07:38（北京时间）。数据拉取开始于 2026-12-26 07:34:08（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-26（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-19 及之后有推送、总 star > 3。轮换页 `page = (当年第 360 天 mod 4) + 1 = 1`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 1 到第 5 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [alibaba/open-code-review](https://github.com/alibaba/open-code-review) 读 Git 差异，把改动交给可配置的大模型代理，生成能对到具体行的评审意见。领域：AI。总 star 61253，24 小时新增 star 455。它是今日热度里星数新增最高的领域命中。
2. [BerriAI/litellm](https://github.com/BerriAI/litellm) 给调用方一个统一的 OpenAI 格式入口，去接一百多家大模型服务。领域：AI。总 star 66038，24 小时新增 star 267。
3. [future-agi/omega](https://github.com/future-agi/omega) 给要跑几个小时、跨过崩溃、还能组成小队的代理准备一套 TypeScript 框架，而不是只做一轮问答。领域：AI。总 star 5779，没有 24 小时新增数据。它新进入 AI 新项目前 5。

今日热度页解析到 15 条，领域命中 2 条。页面上 24 小时新增最高的是 [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)，stars today 2386；描述是把编程代理装进口袋，没有领域关键词。其次是 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)，stars today 1963；描述里的 AI 是弱词。新项目窗口起点从 2026-11-25 移到 2026-11-26，常青推送窗口从 2026-12-18 移到 2026-12-19，常青页从第 4 页换回第 1 页。[alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 的 `created_at` 是 `2026-11-25T07:28:51Z`，早于本次 `created:>=2026-11-26`，不在新项目检索里。仓库 API 的 `stargazers_count` 是 9542。[nexu-io/opengame](https://github.com/nexu-io/opengame) 的 `created_at` 是 `2026-11-25T10:35:45Z`，同样早于本次窗口。仓库 API 的 `stargazers_count` 是 7740。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 11312，今日是 11668。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 15 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 2 条。清单类排除 0 条。页面顺序不是严格按 stars today 降序，正文已重排。

### AI

- [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
  - 说明：读 Git 差异，把改动交给可配置的大模型代理，生成能对到具体行的评审意见，用来在合入前找出缺陷，而不只看表面 diff。搜索描述写的是确定性流水线加大模型代理、精确到行的评论。README 写它来自阿里巴巴内部的代码评审助手，`ocr scan` 还可以审没有有意义差异的整份文件。许可证写 Apache-2.0。页面没有 topics，靠描述里的 LLM 计入。安装和扫描命令不写入正文。
  - 领域：AI
  - 总 star：61253
  - 24 小时新增 star：455
- [BerriAI/litellm](https://github.com/BerriAI/litellm)
  - 说明：给调用方一个统一的 OpenAI 格式入口，去接一百多家大模型服务，而不必为每一家各写一套 SDK、鉴权和报错处理。搜索描述是 “The fastest, litest AI Gateway”，并写可以按 OpenAI 或各家原生格式调用 100 多个 LLM 接口，带费用跟踪、护栏、负载均衡和日志。README 写它可以当 Python SDK 用，也可以把代理服务器部署成团队共用的网关；并写在每秒 1000 次请求时 P95 延迟是 8 毫秒。这些是 README 的说法，不是本次实测。页面没有 topics，靠描述里的 LLM 计入。安装和密钥配置不写入正文。
  - 领域：AI
  - 总 star：66038
  - 24 小时新增 star：267

嵌入式、功率器件、电力电子电源、自动控制在这 15 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的 UDP 和 TCP。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 写任意 ESP32-S3 都应能用，框架是 ESP-IDF 6.1.1；默认固件是只收的扫描器，扫描器不含发射代码。接入网络那一侧，README 写最近一轮 24 次里 24 次都用 SoftSIM 签入、拿到运营商地址，并做了 DNS、UDP 和 TCP；射频一侧始终是接到运营商核心网的实验室小区，不是公共基站。同一页写这些跑的是第一份公开版本，10 MHz 代码改过之后只在自己的测试小区、经电缆再跑过，普通小区上的新一轮还没做。同一页写 LTE 频率是许可频段，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试小区。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：11668
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。README 把 NoModem 列为手机一侧的相关项目。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1200
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、108 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证写的是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：419
- [HeroesLament/newmodem](https://github.com/HeroesLament/newmodem)
  - 说明：用一份不依赖操作系统、运行时也不用堆和浮点的 Rust 程序，把 ESP32-S3 或一台电脑做成 5G NR 手机，从找小区、登记到发出数据包，而不必另加一块调制解调器芯片。搜索描述是 “Rust 5G NR phone (UE) for the ESP32-S3, an iteration on NoModem”。README 标题写的是 nrwave，并写它在仿真里、以及在带自己射频的 ESP32-S3 上隔空，都能对一个 OCUDU 小区完成登记和 ping，还能按小区的命令、根据自己的测量报告在两个小区之间切换。同一页写这是单独的 Rust 实现，和 NoModem、esp-sdr 不共享代码，只从它们那里了解过硬件事实；开发板是 Waveshare ESP32-S3 工业控制器，任何在 Wi-Fi 口接了天线的 ESP32-S3 都应能用。发射之前那一节写这是实验，在某个频段上发送需要执照或屏蔽室。这些是 README 的说法，不是本次实测。许可证写 MIT 或 Apache-2.0，可任选。话题为空，靠描述里的 `esp32` 计入。烧录、频点和接入步骤不写入正文。`created_at` 为 `2026-12-20T21:00:27Z`。
  - 领域：嵌入式 Embedded
  - 总 star：412

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述仍为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题这次写本机命令行、大约 2.96 MB 的 WASM，以及四工具的 MCP 服务。对照表把本机体积写成大约 5.7–7.2 MB，把 WASM 写成 2.96 MB，并写对照的是 953 MB 的 Blender 5.3。同一张表里的冷启动、内存和通过率数字都是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。搜索描述里的 1.2 MB 和 README 这次写出的体积不一致，正文以 README 为准。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：38411
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。配图替代文字写 2026 年 12 月 3 日 Artificial Analysis 人声榜上，托管的 ACE Music v1 排第一、Elo 1158。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：8096
- [future-agi/omega](https://github.com/future-agi/omega)
  - 说明：给要连续跑几个小时、跨过崩溃、还能组成小队的代理准备一套 TypeScript 框架，让人交出目标和工具之后，代理按日程和事件自己往下做，而不是一轮问答就结束。搜索描述是 “Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams”。README 写代理、工具和团队用 TypeScript 定义，需要 Node.js 22.18 或更新；Python 一侧用客户端去调用已经起来的服务。同一页写它面向一直在线的代理：可以按 webhook、日程和睡眠时段的记忆整理醒来，并用持久工作流跨过崩溃。许可证徽章是 Apache-2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。README 里的内部评测数字写明不是独立审计，正文不把它们写成实测。安装命令不写入正文。`created_at` 为 `2026-12-10T07:24:56Z`。
  - 领域：AI
  - 总 star：5779
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：839。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

- [MMNT-ai/CMOS-Analog-Design-Cadence](https://github.com/MMNT-ai/CMOS-Analog-Design-Cadence)
  - 说明：用 Cadence Virtuoso 做一套模拟 CMOS 课程作业，先对照两只 NMOS 的阈值和本征增益，再搭差分对和共源共栅放大器，用来把器件特性和放大器指标放在同一份仿真记录里。搜索描述写的是 MOS 器件表征、差分对放大器（20.5 dB、共模抑制比 53 dB）和共源共栅放大器（增益 37.25 dB、带宽 1.04 MHz）。README 写差分对仿真增益是 20.5 dB、共模抑制比 53 dB；共源共栅在 1 pF 负载、1 MHz 带宽约束下，仿真增益 37.25 dB、带宽 1.041 MHz；再用一种直流和交流阻值不同的负载想法，增益到 45 dB。这些是 README 的数字，不是本次实测。许可证写 MIT。话题含 `mosfet`。打开原理图库需要同一套 PDK 的 Virtuoso，步骤不写入正文。`created_at` 为 `2026-12-24T20:39:00Z`。
  - 领域：功率器件 Power Devices
  - 总 star：4

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：从连续进来的彩色图像里在线估计相机位姿和稠密几何，用来边走边建三维，并压低长轨迹上的漂移。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 写本仓库提供技术报告里的几何流式基座模型，不含 GCR，按因果在线流式训练。对照表写序列平均、按 Sim(3) 对齐的绝对轨迹误差：KITTI 上 V1 流式 24.07 米、2.0 在线流式 17.56 米；VBR 是 31.12 对 17.01；Oxford Spires 是 8.25 对 6.17。表注写这些数来自技术报告表 2，覆盖全部 11 条 KITTI、7 条 VBR 和 10 条 Oxford Spires 全时长轨迹。这些是 README 的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。推理命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：839

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 1 页，本页是各查询按总 star 排序后的第 1 到第 5 条。推送窗口是 2026-12-19 及之后，和 2026-12-22 那次第 1 页用的 2026-12-15 不是同一批候选。

### 嵌入式 Embedded

- [ruvnet/RuView](https://github.com/ruvnet/RuView)
  - 说明：用普通 Wi-Fi 的反射做不用摄像头的空间感知，用来判断房间里有没有人、粗看姿态和生命体征，而不是再装一套视频监控。搜索描述写的是把商品 Wi-Fi 信号变成实时空间智能、生命体征和存在检测。README 写一张 9 美元的 ESP32 读反射，存在检测用的 v2 编码器是留出时间三元组准确率 82.3%；旧的 100% presence 是单类录音，已经撤回。设备端第一版姿态模型写 PCK@20 为 3.0%，并写实时路径仍是 `confidence=0` 的占位；MM-Fi 上的躯干 PCK@20 写单模型 82.69%、三模型集成 83.59%，README 写这是另一份已发布的基准，不是这块板上正在跑的模型。这些是 README 的数字，不是本次实测。话题含 `esp32` 与 `firmware`。话题里的 `mcp` 是裸 mcp，不是本次 AI 关键词。烧录和标定步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：110455
- [raysan5/raylib](https://github.com/raysan5/raylib)
  - 说明：给游戏和图形原型提供一个小的 C 库，让嵌入式和教学项目不用先搭一套完整引擎就能画图、处理输入。搜索描述是 “A simple and easy-to-use library to enjoy videogames programming”。README 写它适合原型、工具、图形应用、嵌入式系统和教学。许可证是未经修改的 zlib/libpng。话题含 `embedded` 与 `esp32`。话题里的 `riscv` 不等于 `risc-v`。提交徽章指向的标签是 6.2。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：36120
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
  - 说明：在 ESP32 上做一只语音聊天机器人，把说话接到大模型，并用 MCP 去控别的端，而不是只在手机 App 里对话。搜索描述是 “An MCP-based chatbot”。README 点名 Qwen 和 DeepSeek，要求 ESP-IDF v6.0.1 或更新，推荐 `release/v6.1`，并写 5.x 不再支持；矩阵是 138 个板级目录、171 个变体，ESP32-S31 要 IDF 6.1。这些模型名不在搜索描述和话题里，话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题含 `esp32`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：35074
- [lvgl/lvgl](https://github.com/lvgl/lvgl)
  - 说明：给小 MCU 和带 3D 能力的 MPU 做一套嵌入式界面库，用来在自己的板上画控件，而不必为每块屏重写一套 UI。搜索描述写可以直接用 C，也可以用 LVGL XML 做声明式界面。README 写一个典型界面大约要 100 kB RAM 和 200–300 kB 闪存，库本身按 MIT 分发；并写 LVGL Pro 的商业使用要另付许可。这些是 README 的说法，不是本次实测。话题含 `embedded-ui`（按词边界计入 `embedded`）、`esp32`、`stm32` 与 `zephyr`。集成步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25475
- [arendst/Tasmota](https://github.com/arendst/Tasmota)
  - 说明：给 ESP8266 和 ESP32 的现成智能家居设备换一套本地固件，用网页、定时器和规则做自动化，而不把控制交到云上。搜索描述写的就是网页配置、OTA、MQTT、HTTP、串口或 KNX。README 写了 Modbus，也写 ESP32 可以不经 MQTT 直接做 Matter。搜索话题没有 `modbus`，不另开一节。许可证写 GPL-3.0-only。话题含 `esp32` 与 `firmware`。刷写步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25114
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13472。这条来自自动控制常青检索，不在嵌入式本查询前 5。
- [hypery11/flipper-tesla-fsd](https://github.com/hypery11/flipper-tesla-fsd)
  - 说明：给 Flipper Zero 和 ESP32 做一套特斯拉 CAN 总线工具，用来在车上读诊断和电池管理数据，而不必另买一套专用诊断盒。搜索描述写的是 Flipper Zero 与 ESP32 上的特斯拉改装，并点了 BMS 仪表和 CAN 采集。README 写这是开源的特斯拉 CAN 工具，覆盖 Model 3、Model Y、Model S 和 Model X，并写非订阅功能包括电池管理仪表和诊断。许可证徽章是 GPL-3.0。话题含 `can-bus`，描述里有 `esp32` 与 `bms`，所以完整条目放在嵌入式；电力电子一节一行带过。解锁、注入和接线步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：2034

### AI

- [huggingface/transformers](https://github.com/huggingface/transformers)
  - 说明：用同一套模型定义去加载、推理和训练文本、视觉、音频和多模态模型，免得每个新模型都重写一遍训练和推理脚手架。搜索描述写的就是这个框架。README 写每个模型在 PyTorch 里定义一次，训练和推理都用这份定义。许可证是 Apache 2.0。话题含 `llm`、`pytorch` 与 `transformer`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：170293
- [langgenius/dify](https://github.com/langgenius/dify)
  - 说明：把智能体工作流、模型接入和工具调用放在一个可以自托管的工作台里，让原型不用推倒重来就能接到生产。搜索描述写的是在云、VPC 或自托管环境里搭工作流。README 写可以用可视化编辑器把模型、工具和数据接起来，再发布成网页应用或接口。许可证写基于 Apache 2.0，另有附加条件。话题含 `llm`。话题里的 `mcp` 不是额外的 AI 关键词。描述里的 RAG 不参与归类。安装步骤不写入正文。
  - 领域：AI
  - 总 star：163714
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
  - 说明：用节点图把扩散模型的推理和生成串起来，让图像、视频、音频和三维的每一步参数都能单独换，而不是只给一个黑盒按钮。搜索描述写它是模块化的扩散模型界面和后端。README 写节点图覆盖图像、视频、三维、音频和文本，并写重点是本地消费级硬件。搜索描述里的 “fastest” 和 README 里的 “most optimized” 都是仓库自己的说法，不是本次实测。话题含 `pytorch` 与 `stable-diffusion`（按词边界计入 `diffusion`）。安装步骤不写入正文。
  - 领域：AI
  - 总 star：153047

### 功率器件 Power Devices

本页没有以功率器件为归类的完整条目。

### 电力电子电源 Power Supply

- [hypery11/flipper-tesla-fsd](https://github.com/hypery11/flipper-tesla-fsd) — 见上方「嵌入式」完整条目。描述含 bms，此处不展开。领域：电力电子电源 Power Supply。总 star：2034。这条来自电力电子常青检索，不在嵌入式本查询前 5。

### 自动控制 Control

- [AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics)
  - 说明：用可运行的 Python 示例配一本在线教材，把定位、建图、SLAM、路径规划和路径跟踪这些机器人算法放在一起对照，而不是只给公式。搜索描述是 “Python sample codes and textbook for robotics algorithms.”。这是算法示例加教材，不是公开课清单，正文保留。README 写本地安装要求 Python 3.13.x，License 一节写 MIT。话题含 `slam`。话题里单独的 `control` 不等于 `control-systems`。运行步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：31193
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己打印、自己装的扫地机器人，用二维激光建图并在家里自己走，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能装出来，今天只能在仿真里跑，组装说明要等第一份物料单在真机上核对之后。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。组装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13472
- [betaflight/betaflight](https://github.com/betaflight/betaflight)
  - 说明：给竞速、花飞、影视、长航时、微型机和固定翼这些无人机提供开源飞控固件，让不同厂家的飞控板用同一套飞控逻辑。搜索描述是 “Open Source Flight Controller Firmware”。README 写支持 STM32 F4、F7、G4、H5 和 H7，另有开发者预览的 C5 和 N6，以及 AT32F435、APM32、RP2350，还有实验性的 ESP32 和 X32。搜索话题没有这些词，不跨到嵌入式。许可证徽章是 GPL v3。话题含 `flight-controller`。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：11965
- [introlab/rtabmap](https://github.com/introlab/rtabmap)
  - 说明：用一套基于外观的回环检测做实时定位与建图，让机器人或手持设备在再次看到同一处时把地图合上，而不是只靠里程计往前推。搜索描述是 “RTAB-Map library and standalone application”。README 写它可以当库用，也可以当独立程序用；接到 ROS 时，ROS 2 文档在 `rtabmap_ros` 的 `ros2` 分支。许可证徽章是 BSD。话题含 `ros2` 与 `slam`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：4179

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 lingbot-map-v2（自动控制完整，AI 新项目一行）、oomwoo（自动控制完整，嵌入式常青一行）、flipper-tesla-fsd（嵌入式完整，电力电子常青一行）。同一领域不再写第二行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200：`alibaba/open-code-review`、`BerriAI/litellm`、`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`boraiks/circuitplan.com`、`Craftloophill/3df-zephyr`、`HeroesLament/newmodem`、`wrong-nebula/sculta`、`ACE-Music/ACE-Music-V1-Flash`、`future-agi/omega`、`Manas-H13/SIC-Ecommerce-MVK`、`MMNT-ai/CMOS-Analog-Design-Cadence`、`MONader30NK/SICXE_OnePass_Assembler`、`Robbyant/lingbot-map-v2`、`vinodsite8596/melodics-ultimate`、`linhhidayat/zed-rules`、`ruvnet/RuView`、`raysan5/raylib`、`78/xiaozhi-esp32`、`lvgl/lvgl`、`arendst/Tasmota`、`huggingface/transformers`、`langgenius/dify`、`Comfy-Org/ComfyUI`、`hypery11/flipper-tesla-fsd`、`Finbuckle/Finbuckle.MultiTenant`、`AtsushiSakai/PythonRobotics`、`makerspet/oomwoo`、`betaflight/betaflight`、`Aleksoid1978/MPC-BE`、`introlab/rtabmap`、`noahrojas/corel-particleshop`。另二十八次仓库 API 读取都是 HTTP 200：`alesha-pro/llm.asm`、`nexu-io/opengame`、`earendil-works/pi`、`TKasperczyk/jarvis-arc`、`cyyself/freeEUICC-HW`、`clipy-recorder/clipy`、`NVIDIA/garak`、`rileydeacon/s5-unlocker`、`flipperdevices/flipperzero-firmware`、`meshtastic/firmware`、`google-gemini/gemini-cli`、`pytorch/pytorch`、`vllm-project/vllm`、`rasbt/LLMs-from-scratch`、`DietrichGebert/ponytail`、`browser-use/browser-use`、`thedotmack/claude-mem`、`esphome/esphome`、`xinnan-tech/xiaozhi-esp32-server`、`francescopace/espectre`、`platformio/platformio-core`、`crosspoint-reader/crosspoint-reader`、`Ebony-Vinyl/dsh-our-free-model`、`OpenMontageInc/OpenMontage`、`huangserva/3DCellForge`、`dcm4che/dcm4che`、`source-academy/sicp`、`microsoft/Sico`。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`newmodem` 的烧录、频点和接入步骤未写入正文。`open-code-review`、`litellm`、`circuitplan`、`sculta`、`ACE-Music`、`omega`、`CMOS-Analog-Design-Cadence`、`lingbot-map-v2`、`RuView`、`raylib`、`xiaozhi-esp32`、`lvgl`、`Tasmota`、`transformers`、`dify`、`ComfyUI`、`PythonRobotics`、`oomwoo`、`betaflight`、`rtabmap`、`flipper-tesla-fsd` 的安装、烧录、装配、配网、解锁、注入或运行步骤未写入正文。`SicuWave/SicuSDK`、`SicTerm/sicterm`、`sai2fast/zword`、`yetone/alma`、`msitarzewski/agency-agents`、`langflow-ai/langflow`、`LumiMod/Luminol`、`Phamjie/klanghelm-dc1a`、`proxy-client-server/klanghelm-dc8c-3`、`Oleg-walker/cherry-audio-dco-106`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`SickChill/sickchill`、`SickGear/SickGear`、`siconos/siconos`、`hexlet-volunteers/hexlet-sicp`、`DavidVentura/motion-sickness-app`、`dalathegreat/Battery-Emulator`、`tbnobody/OpenDTU`、`mjbots/moteus`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield` 未读取 README，按搜索描述和名称词边界判断。`Luminol` 的解锁步骤未写入正文。`zword` 的逆向步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 15 条，规则命中 2 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 15 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 15 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`ccch1mneyyy/dsh-Go` 77561→77563，`nextlevelbuilder/ui-ux-pro-max-skill` 171715→171719，`kalil0321/reverse-api-engineer` 11465→11467，`pydantic/monty` 10196→10197，`thesysdev/openui` 25964→25967，`0x0funky/agent-sprite-forge` 7385→7386，`pingdotgg/t3code` 112207→112209。正文用第一次解析的数字。今日页面本身有 15 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`ccch1mneyyy/dsh-Go`（77561，2386；把编程代理装进口袋，没有领域关键词）、`nextlevelbuilder/ui-ux-pro-max-skill`（171715，1963；界面设计技能，描述里的 AI 是弱词）、`kalil0321/reverse-api-engineer`（11465，1522；把网站收成带类型的接口客户端，没有领域关键词）、`pingdotgg/t3code`（112207，1283；从电脑或手机控制编程代理，没有领域关键词）、`Thysrael/Horizon`（17991，1026；新闻雷达，描述里的 AI 是弱词）、`google-gemini/demolab`（10161，882；演示用的技能和脚本，没有领域关键词）、`armanlife/arman-vpn-client`（2467，396；非官方 Firefox VPN 客户端，没有领域关键词）、`thesysdev/openui`（25964，301；生成式界面标准，没有领域关键词）、`Gamer92000/echo-dot-assist`（3744，293；把 Echo 改成本地 Home Assistant 语音卫星。描述里的 firmware 不是强特征词，名称也没有 `esp32`）、`pydantic/monty`（10196，281；Python 沙箱，描述里的 AI 是弱词）、`0x0funky/agent-sprite-forge`（7385，127；把请求做成二维游戏素材的代理技能。“Agent skills” 不等于 `ai-agents`）、`mlflow/mlflow`（30295，95；描述里的 LLMs 后面还有 s，不等于 `llm`）、`ccch1mneyyy/dsh-TUI`（9647，55；DSH 的终端界面插件，没有领域关键词）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。昨日热度里的 `earendil-works/pi` 这次不在这 15 条里。仓库 API 的 `stargazers_count` 是 129680，昨日仓库 API 没有单独记它，昨日 Trending 总 star 是 129377，两处来源不同，不把差值写成今日新增。昨日热度里的 `alibaba/open-code-review` 与 `BerriAI/litellm` 今日仍在页上。昨日 Trending 总 star 是 open-code-review 60831、litellm 65771，今日是 61253、66038。这是两次页面上的总 star，24 小时新增只采用今日页面的 stars today。

### B. 领域新项目（`created:>=2026-11-26 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-26 stars:>2`。HTTP 200。`total_count=496`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `3df-zephyr` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（11668）、`whstudio123/ChipCell`（1200）、`boraiks/circuitplan.com`（419）、`HeroesLament/newmodem`（412）。窗口起点从 2026-11-25 移到 2026-11-26。昨日这几条里，NoModem、ChipCell、circuitplan、newmodem 的 `created_at` 都不早于 2026-11-26，仍在结果里。昨日搜索总 star 是 NoModem 11312、ChipCell 1165、circuitplan 404、newmodem 377。今日是 11668、1200、419、412。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`TKasperczyk/jarvis-arc` 的 `created_at` 是 `2026-12-16T17:27:52Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 310。两处来源不同，不把差值写成今日新增，也不猜它现在的搜索总 star。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 282，昨日仓库 API 是 280，两处都是仓库 API，不把差值写成今日新增，也不猜它现在的搜索总 star。`3df-zephyr` 新进入返回的 5 条。
  - 人工剔除：`Craftloophill/3df-zephyr`（总 star 413；话题含 `zephyr`，描述也含 `zephyr`）。搜索描述是 Windows 上把三维模型转成可打印格式的应用。README 标题是 3df Zephyr，写的是 3Dflow 的网格修补、掏空和导出，页首类型徽章是 Reference。全文没有 Zephyr RTOS。话题里同时堆了 `photogrammetry`、`3df-zephyr-cfd`、`windows`。话题和描述里的 `zephyr` 是三维软件名，不是实时操作系统。正文不收。`created_at` 为 `2026-12-13T02:54:55Z`。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-26 stars:>2`。HTTP 200。`total_count=3275`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（38411）、`ACE-Music/ACE-Music-V1-Flash`（8096）、`future-agi/omega`（5779）。昨日搜索总 star 是 sculta 37520、ACE-Music 8015。今日是 38411、8096。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`omega` 新进入返回的 5 条。`alesha-pro/llm.asm` 的 `created_at` 是 `2026-11-25T07:28:51Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 9542，话题仍含 `llm` 与 `transformer`。`nexu-io/opengame` 的 `created_at` 是 `2026-11-25T10:35:45Z`，同样早于本次窗口。仓库 API 的 `stargazers_count` 是 7740。`clipy-recorder/clipy` 的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 5784。`sculta` 的搜索描述仍写 1.2 MB；README 这次写本机大约 5.7–7.2 MB、WASM 2.96 MB。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（839，话题含 computer-vision）。它不在本查询前 5。
  - 未命中：`sai2fast/zword`（总 star 6557；描述是 “The reverse engineering engine built for AI agents”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。逆向步骤不写入正文。`yetone/alma`（总 star 4797；描述是 “AI agent harness”。“AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-26 stars:>2`。HTTP 200。`total_count=6`，返回 5，规则保留 3，未命中 2。剩余配额 25。`total_count=6`，接口只给了前 5 条，第 6 条未猜测。规则留下的 `SIC-Ecommerce-MVK` 和 `SICXE_OnePass_Assembler` 经人工剔除后，正文保留 `MMNT-ai/CMOS-Analog-Design-Cadence`（4）。按总 star，本页顺序是 `SicuWave/SicuSDK`（6）、`Manas-H13/SIC-Ecommerce-MVK`（4）、`SicTerm/sicterm`（4）、`MMNT-ai/CMOS-Analog-Design-Cadence`（4）、`MONader30NK/SICXE_OnePass_Assembler`（3）。三条 4 星星数相同，脚本把命中和未命中拆开保存，同星条目的接口先后没有完整保留，未补查。昨日 `total_count` 是 5，本次是 6。SicuSDK、sicterm、SIC-Ecommerce-MVK、SICXE 两处都是搜索总 star，没有 24 小时字段。`CMOS-Analog-Design-Cadence` 新进入返回的 5 条。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`MONader30NK/SICXE_OnePass_Assembler`（总 star 3；描述命中 `sic`）。搜索描述是 “One-pass SIC/XE assembler in Python”。README 标题是 One-Pass SIC/XE Assembler，写的是教学用 SIC/XE 机器的一遍汇编器，不是碳化硅器件。描述里的 `SIC/XE` 按词边界撞上 `sic`。正文不收。`created_at` 为 `2026-12-07T20:16:06Z`。话题含 `sicxe`，`sicxe` 不等于 `sic`，命中来自描述而不是这个话题。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-26 stars:>2`。HTTP 200。`total_count=111`，返回 5，规则保留 0，未命中 4，另有 1 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（398）、`Phamjie/klanghelm-dc1a`（259）、`proxy-client-server/klanghelm-dc8c-3`（259）、`Oleg-walker/cherry-audio-dco-106`（254）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（166）。两条 259 星相同，脚本把未命中按返回顺序以外的方式拆开保存，同星条目的接口先后没有完整保留，未补查。窗口起点从 2026-11-25 移到 2026-11-26。昨日搜索总 star 是 Luminol 396、klanghelm-dc1a 201、klanghelm-dc8c-3 197、cherry-audio-dco-106 199、lumix 165。今日是 398、259、259、254、166。这是两次搜索的总 star，没有 24 小时新增字段。`rileydeacon/s5-unlocker` 的 `created_at` 是 `2026-11-23T23:58:52Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 188。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（398）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。解锁步骤不写入正文。`klanghelm-dc1a`（259）是压缩效果器的模型，名称里的 dc 不等于 `dc-dc`。`klanghelm-dc8c-3`（259）是压缩效果器，名称里的 dc 不等于 `dc-dc`。`cherry-audio-dco-106`（254）是合成器仿真，名称里的 dco 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（166；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-26 stars:>2`。HTTP 200。`total_count=93`，返回 5，规则保留 3，未命中 2。剩余配额 21。规则留下的 `melodics-ultimate` 和 `zed-rules` 经人工剔除后，正文保留 `Robbyant/lingbot-map-v2`（839）。`lingbot-map-v2` 昨日搜索是 836，本次是 839。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（839）、`Patchsite8/klevgrand-slammer`（404）、`vinodsite8596/melodics-ultimate`（387）、`linhhidayat/zed-rules`（259）、`Sixxxb/Afterfield`（65）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-25 移到 2026-11-26。昨日 `total_count` 是 91。昨日搜索总 star 是 melodics-ultimate 387、klevgrand-slammer 352、zed-rules 199、Afterfield 65。今日是 387、404、259、65。这是两次搜索的总 star，没有 24 小时字段。`lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，仍满足本次窗口。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 387；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 387，本次仍是 387。两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`linhhidayat/zed-rules`（总 star 259；话题含 `slam`）。搜索描述是 “Validates and applies business rule policies to datasets and workflows using Zed Rules.” README 标题是 Zed Rules - Business Rule Validation Engine on Windows 10/11，写的是业务规则校验，页首类型徽章是 Reference。全文没有定位建图，也没有 Stereolabs 的 ZED 相机。话题里同时堆了 `point-cloud`、`stereolabs`、`zed-camera`、`cursor`，和正文对不上。话题里的 `slam` 是话题堆砌。正文不收。`created_at` 为 `2026-12-22T23:44:11Z`。昨日搜索总 star 是 199，本次是 259。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 404；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 65；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-19 stars:>3`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-19 stars:>3`。HTTP 200。`total_count=1572`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=1`、`per_page=5`，本页是总结果里按总 star 排序后的第 1 到第 5 条。本查询正文：`ruvnet/RuView`（110455）、`raysan5/raylib`（36120）、`78/xiaozhi-esp32`（35074）、`lvgl/lvgl`（25475）、`arendst/Tasmota`（25114）。上次第 1 页写在 2026-12-22 的报告里，当时推送窗口是 `pushed:>=2026-12-15`，正文是 RuView 108278、raylib 36070、xiaozhi-esp32 34901、lvgl 25438、Tasmota 25102。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`RuView` 的设备端姿态模型仍写 PCK@20 为 3.0%，并写实时路径仍是 `confidence=0` 的占位；82.69% 与 83.59% 仍标明是 MM-Fi 上的另一份基准。`raylib` 的话题 `riscv` 不等于 `risc-v`。`lvgl` 的话题 `embedded-ui` 按词边界计入 `embedded`。README 这次写库本身是 MIT，LVGL Pro 的商业使用要另付许可。`xiaozhi-esp32` 的话题 `mcp` 不是 AI 关键词，README 里的模型名不跨到 AI。`Tasmota` 的 README 写了 Modbus，也写了 Matter；搜索话题没有 `modbus`，不另开节。另有 1 条一行来自自动控制常青：`makerspet/oomwoo`（13472，话题含 esp32）。它不在本查询前 5。2026-12-22 第 1 页给它的一行是 13456，那也是当时的搜索总 star。另有 1 条完整条目来自电力电子常青：`hypery11/flipper-tesla-fsd`（2034，话题含 can-bus，描述含 esp32）。它不在本查询前 5。`flipperdevices/flipperzero-firmware` 的仓库 API `pushed_at` 是 `2026-12-24T20:14:59Z`，满足本次窗口；`stargazers_count` 是 17252，低于本页最低搜索总 star 25114，所以不在第 1 到第 5 条里。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-19 stars:>3`。HTTP 200。`total_count=11442`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 26。正文保留 `huggingface/transformers`（170293）、`langgenius/dify`（163714）、`Comfy-Org/ComfyUI`（153047）。按总 star，本页顺序是 agency-agents、transformers、dify、langflow、ComfyUI。`page=1` 是总结果里的第 1 到第 5 条。`transformers` 靠话题 `llm`、`pytorch` 与 `transformer`。`dify` 靠话题 `llm`。`ComfyUI` 靠话题 `pytorch` 与 `stable-diffusion`。上次第 1 页（2026-12-22，推送窗口 `pushed:>=2026-12-15`）的正文是 transformers 170099、dify 163476、ComfyUI 152357，未命中的 agency-agents 是 177174、langflow 是 157415。同一批仓库，两处都是总 star，没有 24 小时字段。`DietrichGebert/ponytail` 的仓库 API `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次 `pushed:>=2026-12-19`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 219719。`rasbt/LLMs-from-scratch` 的仓库 API `pushed_at` 是 `2026-12-17T03:22:48Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 110511。
  - 未命中：`msitarzewski/agency-agents`（总 star 178056；名称 `agency-agents` 不等于 `ai-agents`，描述是 “A complete AI agency”，没有 `llm`）。它的总 star 排在本页第一。2026-12-22 第 1 页它是 177174。两处都是总 star，没有 24 小时字段。`langflow-ai/langflow`（总 star 157502；描述是 “AI-powered agents and workflows”，不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 dify 和 ComfyUI 之间。2026-12-22 第 1 页它是 157415。两处都是总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-19 stars:>3`。HTTP 200。`total_count=30`，返回 5，规则保留 0，未命中 5。剩余配额 24。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条，不是失败。返回的 5 条按总 star 是 `SickChill/sickchill`（2449）、`SickGear/SickGear`（811）、`siconos/siconos`（189）、`hexlet-volunteers/hexlet-sicp`（113）、`DavidVentura/motion-sickness-app`（82）。星数各不相同，顺序由总 star 决定。名称词边界都没有命中 `sic`，本页没有以功率器件为最贴近领域的完整条目。上次第 1 页（2026-12-22，推送窗口 `pushed:>=2026-12-15`）返回的是 sicp 1026、SickGear 811、siconos 189、hexlet-sicp 113、motion-sickness-app 79，`total_count` 当时是 30。`total_count` 本次仍是 30。SickGear、siconos、hexlet-sicp、motion-sickness-app 两处都是总 star，没有 24 小时字段。`sickchill` 新进入返回的 5 条。`source-academy/sicp` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-24T10:05:48Z`，满足本次推送窗口；`stargazers_count` 是 1026，高于本页第二名搜索总 star 811。搜索结果和仓库 API 不一致，正文不收，也不把 API 星数写进常青列表，也不猜它现在排在第几。`microsoft/Sico` 的仓库 API `pushed_at` 是 `2026-12-12T17:13:35Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 339。
  - 名称词边界未命中：`sickchill`（2449；名称 `Sick` 里 sic 后面还有字母。搜索描述是 “Less rage, more chill.”）、`SickGear`（811；名称 `Sick` 里 sic 后面还有字母。搜索描述是电视剧管理）、`siconos`（189；名称 `siconos` 里 sic 后面还有字母。搜索描述是非光滑动力系统仿真）、`hexlet-sicp`（113；名称里的 sicp 不等于 `sic`。搜索描述是 SICP 学习进度服务）、`motion-sickness-app`（82；名称 `sickness` 里 sic 后面还有字母。搜索描述是 “stop motion sickness”）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-19 stars:>3`。HTTP 200。`total_count=444`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 22。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。规则留下的 `Finbuckle.MultiTenant` 经人工剔除后，正文没有以电力电子为最贴近领域的完整条目；`flipper-tesla-fsd` 在嵌入式一节完整展开，这里一行带过。按总 star，本查询本页顺序是 `dalathegreat/Battery-Emulator`（3096）、`tbnobody/OpenDTU`（2221）、`hypery11/flipper-tesla-fsd`（2034）、`Finbuckle/Finbuckle.MultiTenant`（1639）、`mjbots/moteus`（1430）。星数各不相同，顺序由总 star 决定。上次第 1 页（2026-12-22）剔除 Finbuckle 之后也没有完整条目，当时本页是 Battery-Emulator 3092、3DCellForge 2718、OpenDTU 2222、Finbuckle 1638、dcm4che 1470。Battery-Emulator、OpenDTU、Finbuckle 两处都是搜索总 star，没有 24 小时字段。`huangserva/3DCellForge` 的仓库 API `pushed_at` 是 `2026-12-17T12:26:43Z`，早于本次 `pushed:>=2026-12-19`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 2718。`dcm4che/dcm4che` 的仓库 API `pushed_at` 是 `2026-12-16T16:26:39Z`，同样早于本次窗口。仓库 API 的 `stargazers_count` 是 1470。`flipper-tesla-fsd` 与 `moteus` 新进入本页。
  - 人工剔除：`Finbuckle/Finbuckle.MultiTenant`（总 star 1639）。搜索描述末尾是 “Finbuckle LLC”，不是谐振变换器。README 版本标记是 11.0.3，并写本发行支持 .NET 11。正文不收。`pushed_at` 为 `2026-12-24T19:22:24Z`。
  - 名称和搜索描述未命中电力电子：`Battery-Emulator`（3096；描述里的 “solar inverters” 是复数，词边界不等于 `inverter`。它是把电动车电池包转去配光伏逆变器做固定储能的软件，规则未计入）、`OpenDTU`（2221；描述 “Inverters” 是复数，不等于 `inverter`。脚本匹配是嵌入式的 `topic:esp32` 与 `desc:esp32`，不在嵌入式常青前 5，不跨节）、`moteus`（1430；描述是 “Brushless DC motor controller”。“motor controller” 是空格写法，不等于 `motor-control`；名称和描述也没有 `bms`、`inverter`、`dc-dc`）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-19 stars:>3`。HTTP 200。`total_count=277`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。人工剔除播放器之后，正文保留 `AtsushiSakai/PythonRobotics`（31193）、`makerspet/oomwoo`（13472）、`betaflight/betaflight`（11965）、`introlab/rtabmap`（4179）。按总 star，本查询本页顺序是 PythonRobotics、oomwoo、betaflight、MPC-BE、rtabmap。`page=1` 是总结果里的第 1 到第 5 条。上次第 1 页（2026-12-22）的正文是 PythonRobotics 31164、oomwoo 13456、betaflight 11933、evo 4389，人工剔除的 MPC-BE 当时是 4863。同一批里仍在本页的 PythonRobotics、oomwoo、betaflight 两处都是总 star，没有 24 小时字段。`rtabmap` 新进入本页。`MichaelGrupp/evo` 这次不在返回的 5 条里，不猜它现在的总 star。`oomwoo` 同时命中嵌入式的 esp32，完整条目在这里。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Aleksoid1978/MPC-BE`（总 star 4884；名称命中 `mpc`）。搜索描述写的是 Windows 上的通用音视频播放器。README 正文是 Media Player Classic - Black Edition，并写代码许可证是 GPL v3。这不是模型预测控制。正文不收。
