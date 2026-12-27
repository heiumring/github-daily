# GitHub 领域日报 · 2026-12-28

生成时间：2026-12-28 07:35（北京时间）。数据拉取开始于 2026-12-28 07:31:00（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-28（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-21 及之后有推送、总 star > 3。轮换页 `page = (当年第 362 天 mod 4) + 1 = 3`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 11 到第 15 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [opendatalab/MinerU](https://github.com/opendatalab/MinerU) 把复杂的 PDF、扫描件和 Office 文档收成可供大模型使用的 Markdown 或结构化 JSON。领域：AI。总 star 87129，24 小时新增 star 962。它是今日热度里唯一的领域命中。
2. [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE。领域：嵌入式 Embedded。总 star 12074，没有 24 小时新增数据。它同时出现在嵌入式新项目和嵌入式常青第 3 页。README 写发射默认关闭，默认扫描器不含发射代码。
3. [Het-Bhavsar/loop0](https://github.com/Het-Bhavsar/loop0) 做一条没有屏幕的开源腕带，把脉搏光、心电、运动和皮肤温度的原始数据留在带子上交给佩戴者。领域：嵌入式 Embedded。总 star 642，没有 24 小时新增数据。README 写第一只带子还没有做出来，固件还没有在真芯片上跑过。

今日热度页解析到 13 条，领域命中 1 条。页面上 24 小时新增最高的是 [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)，stars today 1925；页面没有 topics，描述里的 “AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`。它出现在 AI 常青第 3 页，那里靠话题 `llm-tools` 计入。其次是 [Thysrael/Horizon](https://github.com/Thysrael/Horizon)，stars today 1578；描述里的 AI 是弱词。新项目窗口起点从 2026-11-27 移到 2026-11-28，常青推送窗口从 2026-12-20 移到 2026-12-21，常青页从第 2 页换到第 3 页。[Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次 `created:>=2026-11-28`，不在新项目检索里。仓库 API 的 `stargazers_count` 是 845。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 11896，今日是 12074。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 13 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条。清单类排除 0 条。页面顺序不是严格按 stars today 降序，正文已重排。

### AI

- [opendatalab/MinerU](https://github.com/opendatalab/MinerU)
  - 说明：把复杂的 PDF、扫描件和 Office 文档收成可供大模型使用的 Markdown 或结构化 JSON，抽出正文、表格、公式和插图，而不必先手工拆页。搜索描述写的就是把这类文档变成 LLM-ready 的 markdown/JSON。README 写当前是 MinerU 4.5，并写 Standard 在 OmniDocBench 1.6 上是 95.71，在 Real5-OmniDocBench 上是 95.07，在 Wild-OmniDocBench 上是 91.85。这些是 README 的数字，不是本次实测。许可证写基于 Apache 2.0，另有附加条件。页面没有 topics，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：87129
  - 24 小时新增 star：962

嵌入式、功率器件、电力电子电源、自动控制在这 13 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的 UDP 和 TCP。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 写任意 ESP32-S3 都应能用，框架徽章是 ESP-IDF 6.1.1；默认固件是只收的扫描器，扫描器不含发射代码。同一页写实验室 20 MHz 基站上，4G 手机示例 10 次里 10 次走完步骤；更长时间里链路仍会偶尔断开再重新签入，299 次域名查询里 90% 有应答。同一页写 LTE 频率是许可频段，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试小区。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：12074
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。README 把 NoModem 列为手机一侧的相关项目。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1279
- [Het-Bhavsar/loop0](https://github.com/Het-Bhavsar/loop0)
  - 说明：做一条没有屏幕的开源腕带，把脉搏光、心电、运动和皮肤温度的原始数据留在带子上，再经蓝牙按公开格式交给佩戴者，而不只交出厂商算好的分数。搜索描述写的就是这块腕带，以及板子、外壳、固件和 SDK。README 写处理器是 Ambiq Apollo4 Blue Plus，固件目录写带子一侧用 Zephyr；并写原始信号按计算大约能存 23 天，没有账号、云和会员。同一页写这是研究用途，不是医疗器械。进度表写原理图已完成，板子还没有厂家确认，固件在电脑上对着芯片模型通过测试并能编译，但从未在真芯片上跑过；第一只带子还没有做出来。台架表写用 Analog Devices 评估板在作者手腕上测到干净脉搏，和作者的 WHOOP 相差不到 2 bpm，并写这是一个人、一次对照，用的也不是 LOOPØ 自己的传感器板。这些是 README 的说法，不是本次实测。硬件和结构写 CERN-OHL-S v2，固件、SDK、协议和手机应用写 Apache 2.0。话题含 `zephyr`。烧录和佩戴步骤不写入正文。`created_at` 为 `2026-12-24T21:01:54Z`。
  - 领域：嵌入式 Embedded
  - 总 star：642

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述仍为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题这次写本机命令行、大约 2.96 MB 的 WASM，以及四工具的 MCP 服务。对照表把本机体积写成大约 5.7–7.2 MB，把 WASM 写成 2.96 MB，并写对照的是 953 MB 的 Blender。同一张表里的冷启动、内存和通过率数字都是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。搜索描述里的 1.2 MB 和 README 这次写出的体积不一致，正文以 README 为准。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：40349
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：8365
- [future-agi/omega](https://github.com/future-agi/omega)
  - 说明：给要连续跑几个小时、跨过崩溃、还能组成小队的代理准备一套 TypeScript 框架，让人交出目标和工具之后，代理按日程和事件自己往下做，而不是一轮问答就结束。搜索描述是 “Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams”。README 写代理、工具和团队用 TypeScript 定义，需要 Node.js 22.18 或更新；Python 一侧用客户端去调用已经起来的服务。同一页写它面向一直在线的代理：可以按 webhook、日程和睡眠时段的记忆整理醒来，并用持久工作流跨过崩溃。许可证徽章是 Apache-2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。README 里的内部评测数字写明不是独立审计，正文不把它们写成实测。安装命令不写入正文。`created_at` 为 `2026-12-10T07:24:56Z`。
  - 领域：AI
  - 总 star：6765

### 功率器件 Power Devices

- [MMNT-ai/CMOS-Analog-Design-Cadence](https://github.com/MMNT-ai/CMOS-Analog-Design-Cadence)
  - 说明：用 Cadence Virtuoso 做一套模拟 CMOS 课程作业，先对照两只 NMOS 的阈值和本征增益，再搭差分对和共源共栅放大器，用来把器件特性和放大器指标放在同一份仿真记录里。搜索描述写的是 MOS 器件表征、差分对放大器（20.5 dB、共模抑制比 53 dB）和共源共栅放大器（增益 37.25 dB、带宽 1.04 MHz）。README 写差分对仿真增益是 20.5 dB、共模抑制比 53 dB；共源共栅在 1 pF 负载、1 MHz 带宽约束下，仿真增益 37.25 dB、带宽 1.041 MHz；再用一种直流和交流阻值不同的负载想法，增益到 45 dB。这些是 README 的数字，不是本次实测。许可证写 MIT。话题含 `mosfet`。打开原理图库需要同一套 PDK 的 Virtuoso，步骤不写入正文。`created_at` 为 `2026-12-24T20:39:00Z`。
  - 领域：功率器件 Power Devices
  - 总 star：4

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

本日无新项目。

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 3 页，本页是各查询按总 star 排序后的第 11 到第 15 条。推送窗口是 2026-12-21 及之后，和 2026-12-24 那次第 3 页用的 2026-12-17 不是同一批候选。

### 嵌入式 Embedded

- [flipperdevices/flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware)
  - 说明：Flipper Zero 的官方固件源码，给这台便携设备提供系统和应用的可改代码。搜索描述是 “Flipper Zero firmware source code”。README 写固件用 C 写成，另有一部分 C++ 和 armv7m 汇编。文件名是 `ReadMe.md`。话题含 `stm32` 与 `firmware`。构建和烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17271
- [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder)
  - 说明：ESP32 上的一套 Wi-Fi / 蓝牙工具。搜索描述写的就是这个用途。手法不写入正文。话题含 `esp32`、`esp32-c5`、`esp32-s2` 与 `firmware`。烧录步骤不写入正文。本次没有读取它的 README。
  - 领域：嵌入式 Embedded
  - 总 star：13583
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13485。这条在嵌入式常青本页，不在自动控制本页。
- [esphome/esphome](https://github.com/esphome/esphome)
  - 说明：用一份配置文件描述 ESP32、ESP8266、BK72xx 和 RP2040 上的传感器与开关，再由 Home Assistant 远程控制，而不必为每块板另写一套固件。搜索描述写的就是这个配置系统。README 页首是项目标识和文档链接，并标了 Open Home Foundation。话题含 `esp32`。配置示例不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：12366
- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.” README 写默认固件是只收的扫描器，发射默认关闭。话题为空，靠描述里的 `esp32` 计入。它也出现在领域新项目，那里写了创建时间和 README 限制；本节只写总 star。烧录、扫频和接入步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：12074
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：746。这条来自电力电子常青检索，不在嵌入式本查询本页。
- [davidrapan/ha-solarman](https://github.com/davidrapan/ha-solarman) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：571。这条来自电力电子常青检索，不在嵌入式本查询本页。

### AI

- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
  - 说明：给编程代理一条命令行，让它去读和搜索自己原本打不开的几个网站，而不必为每个站点单独接一家收费接口。搜索描述写的是 Twitter、Reddit、YouTube、GitHub、Bilibili 和 XiaoHongShu，并写零 API 费用。README 中文标题写的是让代理读懂小红书、B 站、YouTube 和 Reddit。要求写 Python 3.10 及以上，许可证徽章是 MIT。话题是 `llm-tools`，按词边界计入 `llm`，不是单独的 `llm` 话题；话题里的 `ai-agent` 是单数，不等于 `ai-agents`。话题里的 mcp 不是本次关键词。它也出现在今日热度页，那里没有 topics，描述没有强特征词，所以热度一节没有把它算进领域命中。采集和绕过站点限制的做法不写入正文。
  - 领域：AI
  - 总 star：126608
- [browser-use/browser-use](https://github.com/browser-use/browser-use)
  - 说明：给 AI 代理一套能自己开网页、点按钮、填表的浏览器环境，让代理按人的方式把网站上的步骤做完。搜索描述写的是 “Stealth browser infrastructure for AI agents.” README 写 2026-12-08 的 Stealth Bench V2 是 97.6%，并写 2026-12-07 的 BrowserArena 是 91%。安装仍钉 `browser-use==1.0.12`。这些是 README 的数字，不是本次实测。话题含 `llm` 与 `ai-agents`。绕过检测的做法不写入正文。
  - 领域：AI
  - 总 star：124509
- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
  - 说明：在编程代理旁边再跑一个记笔记的代理，把这次会话里做过的事压成下次还能用的上下文，免得新开会话又从零读文件。搜索描述写它压缩会话并在之后的会话里注入相关上下文。README 写它适用于 Claude Code、Codex、Cursor、OpenCode，以及另外 11 个代理；并写 Copilot CLI、Goose、Roo Code、Warp、Zed 和 Amp 只能搜索记忆，它们的会话不会被记录。版本徽章这次是 17.21.0。Node.js 要求写 20.x 这条线要 20.19 或更新，或者 22.12 或更新。话题含 `ai-agents`。话题里的 `rag` 不是本次关键词。安装命令不写入正文。
  - 领域：AI
  - 总 star：124336
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  - 说明：这本书的配套代码，用 PyTorch 从头实现一个类似 GPT 的模型，并带上预训练和微调。搜索描述写的就是一步步实现。README 写 ISBN 9781633437166。这是一本书自己的代码仓库，不是外部公开课清单，正文保留。话题含 `llm` 与 `pytorch`。
  - 领域：AI
  - 总 star：110598
- [MRPT/mrpt](https://github.com/MRPT/mrpt) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：2189。这条来自自动控制常青检索，不在 AI 本查询本页。

### 功率器件 Power Devices

本页没有以功率器件为归类的完整条目。

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：在 Home Assistant 里经局域网或 Wi-Fi 上的 Modbus 本地控制阳光电源的逆变器、电池和充电桩，不必把数据交到厂家云上。搜索描述写的就是本地控制、不需要云。README 写支持混合逆变器和组串逆变器，电池包单独成设备，充电桩只读；并写需要 Home Assistant 2026.11 或更新。许可证写 MIT。话题含 `inverter`，所以完整条目放在电力电子；话题含 `modbus`，嵌入式一节一行带过。配置步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：746
- [AndyShaman/BYDMate](https://github.com/AndyShaman/BYDMate)
  - 说明：在比亚迪 DiLink 车机上直接读电池管理系统的数据，把行车电脑低估的电耗补成实际消耗，并记下行程和充电。搜索描述写分屏、仪表导航、盲区摄像头，以及真实的 BMS 消耗。README 写原厂电脑把消耗低估 10% 到 30%，BYDMate 从 BMS 的 energydata 读数；并写从 3.0.0 起直接走车辆系统服务，不再需要第三方应用 D+。SoH 写明在豹 3 和 DiLink 3.0（元 UP）上确认过，其它车型的健康卡片没有这个字段。搜索描述里的 “voice AI agent” 是空格写法，不等于 `ai-agents`。话题里的 `ai` 不是本次关键词，不跨到 AI。靠描述里的 `bms` 计入。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：623
- [davidrapan/ha-solarman](https://github.com/davidrapan/ha-solarman)
  - 说明：让 Home Assistant 经 Solarman 棒状记录器读到逆变器一侧的发电数据，而不必先把各品牌的采集棒拆开各写一套。搜索描述是 “Solarman Stick Logger integration for Home Assistant”。README 写它建立在异步的 pysolarmanv5 上，并支持 Modbus TCP。文件名是 `readme.md`。话题含 `inverter`，所以完整条目放在电力电子；话题含 `modbus`，嵌入式一节一行带过。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：571

### 自动控制 Control

- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己组装的家用扫地机器人，用二维激光雷达建图并自己导航，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能按物料单装出来，今天只能跑仿真；物料单条目写已有一份粗版。许可证徽章是 Apache-2.0。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。它来自嵌入式常青检索，不在自动控制本页。装配步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13485
- [MRPT/mrpt](https://github.com/MRPT/mrpt)
  - 说明：给移动机器人提供一套定位、建图和运动估计的 C++ 库，让研究代码不必从粒子滤波和地图结构写起。搜索描述是 “The Mobile Robot Programming Toolkit (MRPT)”。README 写 MRPT 3 用现代 C++17，平台表里列了 ROS 2 Humble、Jazzy、Kilted、Lyrical 和 Rolling。搜索话题没有 `ros2`。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2189
- [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
  - 说明：用一套可以换算法的 Python 仿真和一本公开教材，把定位、建图、规划和跟踪串成同一辆自学车，而不是每个算法各看各的例子。搜索描述写的就是按章长出来的自动驾驶系统。README 写定位一节已经能让 EKF、UKF 和粒子滤波在同一条路线上并排跑，本地安装要求 Python 3.14.x。DOI 徽章是 10.5281/zenodo.24722072。许可证写的是 MIT。话题含 `slam` 与 `kalman-filter`。话题里的 `model-predictive-control` 不等于 `mpc`，不另计。这是一套仿真加教材，不是外部公开课清单，正文保留。运行命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：2080
- [google-deepmind/mujoco_mpc](https://github.com/google-deepmind/mujoco_mpc)
  - 说明：在 MuJoCo 仿真里做实时预测控制，用交互程序和软件框架去合成动作，而不必先把整套控制器从零写起。搜索描述是 “Real-time behaviour synthesis with MuJoCo, using Predictive Control”。README 写这是 Google DeepMind 做的交互应用和软件框架，并写 Python 接口仍是实验性的。许可证写其余内容是 Apache License 2.0。话题含 `mpc` 与 `motor-control`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1802

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 oomwoo（自动控制完整，嵌入式常青一行）、MRPT（自动控制完整，AI 常青一行）、Sungrow（电力电子完整，嵌入式常青一行）、ha-solarman（电力电子完整，嵌入式常青一行）。同一领域不再写第二行。`jonathanmuller/NoModem` 同时出现在嵌入式新项目和嵌入式常青，两处都是嵌入式，不另开领域节。`Panniantong/Agent-Reach` 同时出现在今日热度和 AI 常青：热度页没有 topics，未计入领域命中；常青靠话题计入。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200。除 `flipperdevices/flipperzero-firmware` 的文件名是 `ReadMe.md`、`davidrapan/ha-solarman` 的文件名是 `readme.md` 外，文件名都是 `README.md`：`opendatalab/MinerU`、`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`Het-Bhavsar/loop0`、`Craftloophill/3df-zephyr`、`Agarwal60/stm32cubeide`、`chukwudiwhite/platformio`、`wrong-nebula/sculta`、`ACE-Music/ACE-Music-V1-Flash`、`future-agi/omega`、`Manas-H13/SIC-Ecommerce-MVK`、`MMNT-ai/CMOS-Analog-Design-Cadence`、`MONader30NK/SICXE_OnePass_Assembler`、`linhhidayat/zed-rules`、`vinodsite8596/melodics-ultimate`、`flipperdevices/flipperzero-firmware`、`makerspet/oomwoo`、`esphome/esphome`、`Panniantong/Agent-Reach`、`browser-use/browser-use`、`thedotmack/claude-mem`、`rasbt/LLMs-from-scratch`、`libsidplayfp/libresidfp`、`MyWebIntelligence/My-Web-Intelligence-v2`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`AndyShaman/BYDMate`、`davidrapan/ha-solarman`、`MRPT/mrpt`、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`、`google-deepmind/mujoco_mpc`。另七十次仓库 API 读取全部 HTTP 200：`future-agi/future-agi`、`alibaba/open-code-review`、`opendatalab/MinerU`、`BerriAI/litellm`、`earendil-works/pi`、`boraiks/circuitplan.com`、`HeroesLament/newmodem`、`TKasperczyk/jarvis-arc`、`cyyself/freeEUICC-HW`、`chukwudiwhite/platformio`、`Robbyant/lingbot-map-v2`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`xinnan-tech/xiaozhi-esp32-server`、`fl4p/batmon-ha`、`wled/WLED`、`tinygo-org/tinygo`、`espressif/arduino-esp32`、`MarlinFirmware/Marlin`、`zephyrproject-rtos/zephyr`、`Leonxlnx/taste-skill`、`ruvnet/RuView`、`DietrichGebert/ponytail`、`huggingface/transformers`、`langgenius/dify`、`Comfy-Org/ComfyUI`、`AtsushiSakai/PythonRobotics`、`betaflight/betaflight`、`introlab/rtabmap`、`RainerKuemmerle/g2o`、`luigifreda/pyslam`、`okalachev/flix`、`ROBOTIS-GIT/turtlebot3`、`source-academy/sicp`、`epilys/sic`、`OpenVVVF/Hardware`、`microsoft/Sico`、`syssi/esphome-jk-bms`、`hypery11/flipper-tesla-fsd`、`vedderb/bldc`、`NVIDIA/garak`、`clipy-recorder/clipy`、`justcallmekoko/ESP32Marauder`、`SicuWave/SicuSDK`、`shx2005/sichuan-university-cv-template`、`ducroo/SICTIC-AI`、`SickGear/SickGear.Docker`、`linuxserver/docker-sickgear`、`nexu-io/open-design`、`sai2fast/zword`、`yetone/alma`、`nvidia-isaac/cuVSLAM`、`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`LumiMod/Luminol`、`Patchsite8/klevgrand-slammer`、`nicholaslocascio/glassvoice`、`Sixxxb/Afterfield`、`tum-vision/OrthoSLAM`、`whstudio123/ChipCell`、`jonathanmuller/NoModem`、`wrong-nebula/sculta`、`ACE-Music/ACE-Music-V1-Flash`、`future-agi/omega`、`MMNT-ai/CMOS-Analog-Design-Cadence`、`Manas-H13/SIC-Ecommerce-MVK`、`MONader30NK/SICXE_OnePass_Assembler`、`Craftloophill/3df-zephyr`、`Agarwal60/stm32cubeide`、`Het-Bhavsar/loop0`。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`loop0`、`MinerU`、`sculta`、`ACE-Music`、`omega`、`CMOS-Analog-Design-Cadence`、`flipperzero-firmware`、`esphome`、`Agent-Reach`、`browser-use`、`claude-mem`、`LLMs-from-scratch`、`Sungrow`、`BYDMate`、`ha-solarman`、`oomwoo`、`mrpt`、教材仓库、`mujoco_mpc` 的安装、烧录、装配、配网或运行步骤未写入正文。`justcallmekoko/ESP32Marauder`、`sai2fast/zword`、`yetone/alma`、`SicuWave/SicuSDK`、`shx2005/sichuan-university-cv-template`、`ducroo/SICTIC-AI`、`SickGear/SickGear.Docker`、`linuxserver/docker-sickgear`、`nexu-io/open-design`、`nvidia-isaac/cuVSLAM`、`LumiMod/Luminol`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`Patchsite8/klevgrand-slammer`、`nicholaslocascio/glassvoice`、`Sixxxb/Afterfield`、`AAFOptimus/AAFFamilyDCHAudio`、`ciribob/DCS-SimpleRadioStandalone` 未读取 README，按搜索描述和名称词边界判断。`ESP32Marauder` 的手法未写入正文。`zword` 的逆向步骤未写入正文。`Luminol` 的解锁步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 13 条，规则命中 1 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 13 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 13 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`0x0funky/agent-sprite-forge` 8925→8927，`Panniantong/Agent-Reach` 126608→126612，`sergebulaev/linkedin-skills` 8013→8014，`opendatalab/MinerU` 87129→87130，`yushui2022/Moltskin-Browser` 1125→1127，`HeyPuter/everything` 14371→14372，`lusor-ai/lusor` 1694→1695。正文用第一次解析的数字。今日页面本身有 13 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`Panniantong/Agent-Reach`（126608，1925；给代理读和搜索若干网站。页面没有 topics，描述里的 “AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`。采集步骤不写入正文）、`Thysrael/Horizon`（20977，1578；新闻雷达，描述里的 AI 是弱词）、`HeyPuter/everything`（14371，1465；重做并开源一批软件，没有领域关键词）、`0x0funky/agent-sprite-forge`（8925，770；把请求做成二维游戏素材的代理技能。“Agent skills” 不等于 `ai-agents`）、`sergebulaev/linkedin-skills`（8013，679；LinkedIn 写作技能，没有领域关键词）、`google/or-tools`（15937，645；运筹优化工具，没有领域关键词）、`google-gemini/demolab`（11281，505；演示用的技能和脚本，没有领域关键词）、`openai/whisper`（116267，249；语音识别，描述没有 `llm`）、`yushui2022/Moltskin-Browser`（1125，227；指纹浏览器，描述里的 AI agents 是空格写法。检测规避做法不写入正文）、`NVIDIA/warp`（8060，208；GPU 仿真与机器学习框架，没有领域关键词）、`agegr/pi-web`（9508，196；pi 编程代理的网页界面，描述没有 `llm`）、`lusor-ai/lusor`（1694，46；把代理部署到云上的真机，描述没有领域关键词）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。昨日热度里的 `future-agi/future-agi` 与 `alibaba/open-code-review` 这次不在这 13 条里。仓库 API 的 `stargazers_count` 分别是 7014、62137，昨日 Trending 总 star 是 6461、61870，两处来源不同，不把差值写成今日新增。昨日热度里的 `opendatalab/MinerU` 今日仍在页上。昨日 Trending 总 star 是 86282，今日是 87129。这是两次页面上的总 star，24 小时新增只采用今日页面的 stars today。`BerriAI/litellm` 这次也不在热度页上。仓库 API 的 `stargazers_count` 是 66243。`earendil-works/pi` 这次也不在热度页上。仓库 API 的 `stargazers_count` 是 129995。

### B. 领域新项目（`created:>=2026-11-28 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-28 stars:>2`。HTTP 200。`total_count=515`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `3df-zephyr` 和 `stm32cubeide` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（12074）、`whstudio123/ChipCell`（1279）、`Het-Bhavsar/loop0`（642）。窗口起点从 2026-11-27 移到 2026-11-28。昨日这几条里，NoModem、ChipCell 的 `created_at` 都不早于 2026-11-28，仍在结果里。昨日搜索总 star 是 NoModem 11896、ChipCell 1240。今日是 12074、1279。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`boraiks/circuitplan.com` 的 `created_at` 是 `2026-12-02T18:56:07Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 433。`HeroesLament/newmodem` 的 `created_at` 是 `2026-12-20T21:00:27Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 553。两处来源不同，不把差值写成今日新增，也不猜它们现在的搜索总 star。`TKasperczyk/jarvis-arc` 的 `created_at` 是 `2026-12-16T17:27:52Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 311。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 303，昨日仓库 API 是 287，两处都是仓库 API，不把差值写成今日新增，也不猜它现在的搜索总 star。`chukwudiwhite/platformio` 昨日在返回的 5 条里，本次不在。仓库 API 的 `stargazers_count` 是 623。`loop0` 新进入返回的 5 条。
  - 人工剔除：`Craftloophill/3df-zephyr`（总 star 630；话题含 `zephyr`，描述也含 `zephyr`）。搜索描述是 Windows 上把三维模型转成可打印格式的应用。README 标题是 3df Zephyr，写的是 3Dflow 的网格修补、掏空和导出，页首类型徽章是 Reference。全文没有 Zephyr RTOS。话题里同时堆了 `photogrammetry`、`3df-zephyr-cfd`、`windows`。话题和描述里的 `zephyr` 是三维软件名，不是实时操作系统。正文不收。`created_at` 为 `2026-12-13T02:54:55Z`。昨日搜索总 star 是 532，本次是 630。两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`Agarwal60/stm32cubeide`（总 star 624；话题含 `embedded` 与 `stm32`，描述含 `stm32`）。搜索描述是在 Windows IDE 里配置和调试 STM32 固件。README 标题是 Stm32cubeide - STM32 Firmware IDE and Debugger on Windows 10/11，页首类型徽章是 Reference，正文是 Windows 上的用法说明，并写软件由 STMicroelectronics 按其许可条款分发。这不是意法半导体的官方代码仓库。正文不收。`created_at` 为 `2026-12-13T14:08:49Z`。昨日搜索总 star 是 526，本次是 624。两处都是搜索总 star，没有 24 小时字段。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-28 stars:>2`。HTTP 200。`total_count=3264`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（40349）、`ACE-Music/ACE-Music-V1-Flash`（8365）、`future-agi/omega`（6765）。昨日搜索总 star 是 sculta 39512、ACE-Music 8204、omega 6289。今日是 40349、8365、6765。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`alesha-pro/llm.asm` 的 `created_at` 是 `2026-11-25T07:28:51Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 9731，话题仍含 `llm` 与 `transformer`。`nexu-io/opengame` 的 `created_at` 是 `2026-11-25T10:35:45Z`，同样早于本次窗口。仓库 API 的 `stargazers_count` 是 7860。`clipy-recorder/clipy` 的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 6014。`Robbyant/lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 845，话题仍含 `computer-vision` 与 `slam`。`sculta` 的搜索描述仍写 1.2 MB；README 这次写本机大约 5.7–7.2 MB、WASM 2.96 MB。
  - 未命中：`sai2fast/zword`（总 star 6897；描述是 “The reverse engineering engine built for AI agents”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。逆向步骤不写入正文。`yetone/alma`（总 star 6851；描述是 “AI agent harness”。“AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-28 stars:>2`。HTTP 200。`total_count=6`，返回 5，规则保留 3，未命中 2。剩余配额 25。`total_count=6`，第 6 条未返回，不猜测。规则留下的 `SIC-Ecommerce-MVK` 和 `SICXE_OnePass_Assembler` 经人工剔除后，正文保留 `MMNT-ai/CMOS-Analog-Design-Cadence`（4）。按总 star，本页顺序是 `SicuWave/SicuSDK`（6）、`Manas-H13/SIC-Ecommerce-MVK`（4）、`MMNT-ai/CMOS-Analog-Design-Cadence`（4）、`MONader30NK/SICXE_OnePass_Assembler`（3）、`shx2005/sichuan-university-cv-template`（3）。两条 4 星和两条 3 星各自星数相同，脚本把命中和未命中拆开保存，同星条目的接口先后没有完整保留，未补查。昨日 `total_count` 是 5，本次是 6。SicuSDK、SIC-Ecommerce-MVK、CMOS、SICXE 两处都是搜索总 star，没有 24 小时字段。昨日搜索总 star 是 CMOS 4，本次仍是 4。`sichuan-university-cv-template` 新进入返回的 5 条。昨日返回的 `Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC` 这次不在返回的 5 条里，不猜它现在的总 star。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`MONader30NK/SICXE_OnePass_Assembler`（总 star 3；描述命中 `sic`）。搜索描述是 “One-pass SIC/XE assembler in Python”。README 标题是 One-Pass SIC/XE Assembler，写的是教学用 SIC/XE 机器的一遍汇编器，不是碳化硅器件。描述里的 `SIC/XE` 按词边界撞上 `sic`。正文不收。`created_at` 为 `2026-12-07T20:16:06Z`。话题含 `sicxe`，`sicxe` 不等于 `sic`，命中来自描述而不是这个话题。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sichuan-university-cv-template`（3；名称 `sichuan` 里 sic 后面还有字母，不等于 `sic`。搜索描述是四川大学中文简历模板，与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-28 stars:>2`。HTTP 200。`total_count=114`，返回 5，规则保留 0，未命中 4，另有 1 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `Phamjie/klanghelm-dc1a`（440）、`Oleg-walker/cherry-audio-dco-106`（436）、`proxy-client-server/klanghelm-dc8c-3`（435）、`LumiMod/Luminol`（417）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（173）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-27 移到 2026-11-28。昨日搜索总 star 是 klanghelm-dc8c-3 407、klanghelm-dc1a 403、Luminol 401、cherry-audio-dco-106 399、lumix 169。今日是 435、440、417、436、173。这是两次搜索的总 star，没有 24 小时新增字段。`klanghelm-dc1a` 今日总 star 高于 `klanghelm-dc8c-3`，排序对调。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`klanghelm-dc1a`（440）是压缩效果器的模型，名称里的 dc 不等于 `dc-dc`。`cherry-audio-dco-106`（436）是合成器仿真，名称里的 dco 不等于 `dc-dc`。`klanghelm-dc8c-3`（435）是压缩效果器，名称里的 dc 不等于 `dc-dc`。`LumiMod/Luminol`（417）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。解锁步骤不写入正文。`Lucas-Qh-Lai/lumix-s5-all-in-one`（173；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-28 stars:>2`。HTTP 200。`total_count=93`，返回 5，规则保留 2，未命中 3。剩余配额 21。规则留下的 `zed-rules` 和 `melodics-ultimate` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `Patchsite8/klevgrand-slammer`（626）、`linhhidayat/zed-rules`（435）、`vinodsite8596/melodics-ultimate`（387）、`nicholaslocascio/glassvoice`（76）、`Sixxxb/Afterfield`（68）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-27 移到 2026-11-28。昨日 `total_count` 是 94。昨日搜索总 star 是 klevgrand-slammer 519、zed-rules 405、melodics-ultimate 387、Afterfield 65。今日是 626、435、387、68。这是两次搜索的总 star，没有 24 小时字段。`Robbyant/lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次窗口起点，不在新项目检索里。昨日搜索总 star 是 839。仓库 API 的 `stargazers_count` 是 845。两处来源不同，不把差值写成今日新增。`tum-vision/OrthoSLAM` 昨日在返回的 5 条里，搜索总 star 是 53；本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 53。`glassvoice` 新进入返回的 5 条。
  - 人工剔除：`linhhidayat/zed-rules`（总 star 435；话题含 `slam`）。搜索描述是 “Validates and applies business rule policies to datasets and workflows using Zed Rules.” README 标题是 Zed Rules - Business Rule Validation Engine on Windows 10/11，写的是业务规则校验，页首类型徽章是 Reference。全文没有定位建图，也没有 Stereolabs 的 ZED 相机。话题里同时堆了 `point-cloud`、`stereolabs`、`zed-camera`、`cursor`，和正文对不上。话题里的 `slam` 是话题堆砌。正文不收。`created_at` 为 `2026-12-22T23:44:11Z`。昨日搜索总 star 是 405，本次是 435。两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 387；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 387，本次仍是 387。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 626；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`nicholaslocascio/glassvoice`（总 star 76；名称没有 `slam`。搜索描述写的是由肌肉和神经网络控制的三维声道模型，“motor network” 不等于 `motor-control`）。`Sixxxb/Afterfield`（总 star 68；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-21 stars:>3`，`sort=stars`，`per_page=5`，`page=3`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-21 stars:>3`。HTTP 200。`total_count=1624`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=3`、`per_page=5`，本页是总结果里按总 star 排序后的第 11 到第 15 条。本查询正文：`flipperdevices/flipperzero-firmware`（17271）、`justcallmekoko/ESP32Marauder`（13583）、`makerspet/oomwoo`（13485，一行，完整条目在自动控制）、`esphome/esphome`（12366）、`jonathanmuller/NoModem`（12074）。上次第 3 页写在 2026-12-24 的报告里，当时推送窗口是 `pushed:>=2026-12-17`，正文是 ESP32Marauder 13517、oomwoo 13465、esphome 12347、xiaozhi-esp32-server 11672、NoModem 11025。ESP32Marauder、oomwoo、esphome、NoModem 两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`xinnan-tech/xiaozhi-esp32-server` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-25T08:37:07Z`，满足本次推送窗口；`stargazers_count` 是 11725，低于本页最低搜索总 star 12074，所以不在第 11 到第 15 条里。`flipperzero-firmware` 重新进入本页。它的文件名是 `ReadMe.md`。`ESP32Marauder` 只记是 Wi-Fi/蓝牙工具，手法不写入正文，本次没有读取 README。另有 1 条一行来自电力电子常青：`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（746，话题含 modbus）。它不在本查询本页。2026-12-27 第 2 页给它的一行是 744，那也是当时的搜索总 star。另有 1 条一行来自电力电子常青：`davidrapan/ha-solarman`（571，话题含 modbus）。它不在本查询本页。2026-12-24 第 3 页给它的一行是 570，那也是当时的搜索总 star。`ruvnet/RuView` 的仓库 API `pushed_at` 是 `2026-12-27T18:09:52Z`，满足本次窗口；`stargazers_count` 是 110591，高于本页最高搜索总 star 17271，所以不在第 11 到第 15 条里。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-21 stars:>3`。HTTP 200。`total_count=11680`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `Panniantong/Agent-Reach`（126608）、`browser-use/browser-use`（124509）、`thedotmack/claude-mem`（124336）、`rasbt/LLMs-from-scratch`（110598）。按总 star，本页顺序是 Agent-Reach、browser-use、claude-mem、open-design、LLMs-from-scratch。`page=3` 是总结果里的第 11 到第 15 条。`Agent-Reach` 靠话题 `llm-tools` 的词边界。`browser-use` 靠话题 `llm` 与 `ai-agents`。`claude-mem` 靠话题 `ai-agents`。`LLMs-from-scratch` 靠话题 `llm` 与 `pytorch`。上次第 3 页（2026-12-24，推送窗口 `pushed:>=2026-12-17`）的正文是 browser-use 124213、claude-mem 123972、Agent-Reach 123204、LLMs-from-scratch 110430。同一批仓库，两处都是总 star，没有 24 小时字段。`Agent-Reach` 今日总 star 高于 `browser-use`，排序对调。`claude-mem` 的版本徽章这次是 17.21.0；2026-12-24 写的是 17.20.0。`browser-use` 的 README 仍写 2026-12-08 的 97.6%，安装仍钉 `browser-use==1.0.12`。`DietrichGebert/ponytail` 的仓库 API `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次 `pushed:>=2026-12-21`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 220557，话题仍含 `llm` 与 `ai-agents`。`rasbt/LLMs-from-scratch` 的仓库 API `pushed_at` 是 `2026-12-27T21:32:41Z`，满足本次窗口。另有 1 条一行来自自动控制常青：`MRPT/mrpt`（2189，话题含 computer-vision）。它不在本查询本页。
  - 未命中：`nexu-io/open-design`（总 star 113735；描述是 “The 1st Collaborative AI Design Agent Workspace”，后面还有 “with your team and AI agents”。“AI Design Agent” 和空格分开的 “AI agents” 都不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 claude-mem 和 LLMs-from-scratch 之间。2026-12-24 第 3 页它是 113262。两处都是总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-21 stars:>3`。HTTP 200。`total_count=30`，返回 5，规则保留 2，未命中 3。剩余配额 24。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条，不是失败。规则留下的 `libresidfp` 和 `My-Web-Intelligence-v2` 经人工剔除后，本页没有以功率器件为最贴近领域的完整条目。按总 star，本页顺序是 `libsidplayfp/libresidfp`（17）、`MyWebIntelligence/My-Web-Intelligence-v2`（16）、`ducroo/SICTIC-AI`（14）、`SickGear/SickGear.Docker`（13）、`linuxserver/docker-sickgear`（12）。星数各不相同，顺序由总 star 决定。上次第 3 页（2026-12-24，推送窗口 `pushed:>=2026-12-17`）返回的是 SickGear.Docker 13、docker-sickgear 12、antigravity-awesome-skills 12、Sichere-Netzwerke-Lab 11、MuSicX 10，`total_count` 当时是 28。`total_count` 本次是 30。SickGear.Docker、docker-sickgear 两处都是总 star，没有 24 小时字段。`libresidfp` 与 `My-Web-Intelligence-v2` 重新进入本页。`source-academy/sicp` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-27T21:48:31Z`，满足本次推送窗口；`stargazers_count` 是 1026，高于本页最高搜索总 star 17，所以不在第 11 到第 15 条里。`OpenVVVF/Hardware` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-24T00:09:36Z`，满足本次推送窗口；`stargazers_count` 是 31，高于本页最高搜索总 star 17。`epilys/sic` 的仓库 API `pushed_at` 是 `2026-12-27T12:40:18Z`，满足本次窗口；`stargazers_count` 是 29，同样高于本页最高。`microsoft/Sico` 的仓库 API `pushed_at` 是 `2026-12-12T17:13:35Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 342。
  - 人工剔除：`libsidplayfp/libresidfp`（总 star 17；话题含 `mosfet`）。搜索描述是 “Cycle exact SID emulation”。README 写的是 Commodore 64 的 SID 芯片仿真，6581 和 8580 两种型号，不是功率 MOSFET。话题里的 `mosfet` 是 SID 仿真用语。正文不收。
  - 人工剔除：`MyWebIntelligence/My-Web-Intelligence-v2`（总 star 16；话题含 `sic`）。搜索描述是可复现的数字方法研究工具。README 写的是社会科学和传播学里收集、整理和分析网页语料，不是碳化硅器件。话题里的 `sic` 是数字方法研究用语。正文不收。
  - 名称词边界未命中：`SICTIC-AI`（14；名称 `SICTIC` 里 sic 后面还有字母，不等于 `sic`。搜索描述是瑞士商业天使俱乐部 SICTIC 的 AI 引擎）、`SickGear.Docker`（13；名称 `SickGear` 里 sic 后面还有字母。搜索描述是 SickGear 容器）、`docker-sickgear`（12；名称同样不等于 `sic`。搜索描述为空）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-21 stars:>3`。HTTP 200。`total_count=453`，返回 5，规则保留 3，未命中 2。剩余配额 22。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。本查询完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（746）、`AndyShaman/BYDMate`（623）、`davidrapan/ha-solarman`（571）。按总 star，本查询本页顺序是 Sungrow（746）、BYDMate（623）、`AAFOptimus/AAFFamilyDCHAudio`（611）、`ciribob/DCS-SimpleRadioStandalone`（573）、ha-solarman（571）。星数各不相同，顺序由总 star 决定。上次第 3 页（2026-12-24）的完整条目是 BYDMate 616、ha-solarman 570、batmon-ha 540。`fl4p/batmon-ha` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-27T09:00:38Z`，满足本次推送窗口；`stargazers_count` 是 540，低于本页最低搜索总 star 571，所以不在第 11 到第 15 条里。BYDMate 2026-12-24 第 3 页搜索总 star 是 616，本次是 623。ha-solarman 2026-12-24 是 570，本次是 571。两处都是总 star，没有 24 小时字段。`Sungrow` 重新进入本页。2026-12-27 第 2 页的搜索总 star 是 744，本次是 746。`Sungrow` 与 `ha-solarman` 同时命中嵌入式的 modbus，完整条目在这里。`syssi/esphome-jk-bms` 的仓库 API `pushed_at` 是 `2026-12-14T09:10:02Z`，早于本次 `pushed:>=2026-12-21`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 1084。
  - 名称和搜索描述未命中电力电子：`AAFFamilyDCHAudio`（611；名称里的 dc 不等于 `dc-dc`。搜索描述是 Realtek 音频驱动）、`DCS-SimpleRadioStandalone`（573；搜索描述是 DCS 的独立电台，名称里的 DC 不等于 `dc-dc`）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-21 stars:>3`。HTTP 200。`total_count=267`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `MRPT/mrpt`（2189）、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`（2080）、`google-deepmind/mujoco_mpc`（1802）。另有 1 条完整条目来自嵌入式常青第 3 页：`makerspet/oomwoo`（13485，话题含 ros2 与 slam）。它不在本查询本页。按总 star，本查询本页顺序是 mrpt、awesome-NeRF-and-3DGS-SLAM、教材、cuVSLAM、mujoco_mpc。`page=3` 是总结果里的第 11 到第 15 条。上次第 3 页（2026-12-24）的正文是 flix 2639、mrpt 2189、turtlebot3 2122、教材 1994。`okalachev/flix` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-26T11:55:34Z`，满足本次推送窗口；`stargazers_count` 是 2656，高于本页最高搜索总 star 2189，所以不在第 11 到第 15 条里。`ROBOTIS-GIT/turtlebot3` 的仓库 API `pushed_at` 是 `2026-12-18T07:39:02Z`，早于本次 `pushed:>=2026-12-21`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 2129。mrpt 两处都是总 star，没有 24 小时字段。教材 2026-12-24 是 1994，本次是 2080。`mujoco_mpc` 新进入本页。`MRPT` 同时命中 AI 的 computer-vision，完整条目在这里。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单排除：`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`（总 star 2177；话题含 `slam`，但是 awesome 合集）。
  - 未命中：`nvidia-isaac/cuVSLAM`（总 star 1957；名称 `cuVSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述是 “CUDA-accelerated visual odometry and SLAM library for fast, accurate, low-latency camera tracking”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。正文不收。本次没有另读 README。
