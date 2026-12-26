# GitHub 领域日报 · 2026-12-27

生成时间：2026-12-27 07:37（北京时间）。数据拉取开始于 2026-12-27 07:34:04（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-27（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-20 及之后有推送、总 star > 3。轮换页 `page = (当年第 361 天 mod 4) + 1 = 2`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 6 到第 10 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [future-agi/future-agi](https://github.com/future-agi/future-agi) 把代理的追踪、评估和模拟收成可自托管的闭环，用来找出失败、试改动，再决定能不能上线。领域：AI。总 star 6461，24 小时新增 star 698。它是今日热度里星数新增最高的领域命中。
2. [alibaba/open-code-review](https://github.com/alibaba/open-code-review) 读 Git 差异，把改动交给可配置的大模型代理，生成能对到具体行的评审意见。领域：AI。总 star 61870，24 小时新增 star 437。
3. [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE。领域：嵌入式 Embedded。总 star 11896，没有 24 小时新增数据。README 写发射只在实验室测试小区里做，默认扫描器不含发射代码。

今日热度页解析到 15 条，领域命中 3 条。页面上 24 小时新增最高的是 [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)，stars today 1377；描述是把网站收成带类型的接口客户端，没有领域关键词。其次是 [Thysrael/Horizon](https://github.com/Thysrael/Horizon)，stars today 1295；描述里的 AI 是弱词。新项目窗口起点从 2026-11-26 移到 2026-11-27，常青推送窗口从 2026-12-19 移到 2026-12-20，常青页从第 1 页换到第 2 页。[Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次 `created:>=2026-11-27`，不在新项目检索里。仓库 API 的 `stargazers_count` 是 842。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 11668，今日是 11896。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 15 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 3 条。清单类排除 0 条。页面顺序不是严格按 stars today 降序，正文已重排。

### AI

- [future-agi/future-agi](https://github.com/future-agi/future-agi)
  - 说明：把代理每一次真实运行记下来，打分、用模拟用户重放失败，再决定改动能不能上线，用来持续改代理，而不是只换一个更大的模型。搜索描述写的是评估、观察和改进 LLM 与 AI 代理应用，覆盖追踪、评估、模拟、数据集、网关和护栏，可自托管。README 写它把追踪、评估和模拟收成围绕代理的闭环：先逐步记录真实运行，再说明通过或失败的原因，用模拟用户重放失败，Epoch 试改动并丢掉会弄坏已通过用例的改动，最后由网关和护栏守住线上流量。许可证徽章是 Apache 2.0。同一页写核心是 Apache 2.0，名为 `ee/` 的目录另有企业许可；自托管安装默认会发送部署遥测。这些是 README 的说法，不是本次实测。页面没有 topics，靠描述里的 LLM 计入。安装和遥测开关步骤不写入正文。
  - 领域：AI
  - 总 star：6461
  - 24 小时新增 star：698
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
  - 说明：读 Git 差异，把改动交给可配置的大模型代理，生成能对到具体行的评审意见，用来在合入前找出缺陷，而不只看表面 diff。搜索描述写的是确定性流水线加大模型代理、精确到行的评论。README 写它来自阿里巴巴内部的代码评审助手，`ocr scan` 还可以审没有有意义差异的整份文件。许可证写 Apache-2.0。页面没有 topics，靠描述里的 LLM 计入。安装和扫描命令不写入正文。
  - 领域：AI
  - 总 star：61870
  - 24 小时新增 star：437
- [opendatalab/MinerU](https://github.com/opendatalab/MinerU)
  - 说明：把复杂的 PDF、扫描件和 Office 文档收成可供大模型使用的 Markdown 或结构化 JSON，抽出正文、表格、公式和插图，而不必先手工拆页。搜索描述写的就是把这类文档变成 LLM-ready 的 markdown/JSON。README 写当前是 MinerU 4.5，并写 Standard 在 OmniDocBench 1.6 上是 95.71，在 Real5-OmniDocBench 上是 95.07，在 Wild-OmniDocBench 上是 91.85。这些是 README 的数字，不是本次实测。许可证写基于 Apache 2.0，另有附加条件。页面没有 topics，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：86282
  - 24 小时新增 star：51

嵌入式、功率器件、电力电子电源、自动控制在这 15 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的 UDP 和 TCP。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 写任意 ESP32-S3 都应能用，框架是 ESP-IDF 6.1.1；默认固件是只收的扫描器，扫描器不含发射代码。接入网络那一侧，README 写最近一轮 24 次里 24 次都用 SoftSIM 签入、拿到运营商地址，并做了 DNS、UDP 和 TCP；射频一侧始终是接到运营商核心网的实验室小区，不是公共基站。同一页写这些跑的是第一份公开版本，10 MHz 代码改过之后只在自己的测试小区、经电缆再跑过，普通小区上的新一轮还没做。同一页写 LTE 频率是许可频段，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试小区。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：11896
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。README 把 NoModem 列为手机一侧的相关项目。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1240

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述仍为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题这次写本机命令行、大约 2.96 MB 的 WASM，以及四工具的 MCP 服务。对照表把本机体积写成大约 5.7–7.2 MB，把 WASM 写成 2.96 MB，并写对照的是 953 MB 的 Blender 5.3。同一张表里的冷启动、内存和通过率数字都是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。搜索描述里的 1.2 MB 和 README 这次写出的体积不一致，正文以 README 为准。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：39512
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：8204
- [future-agi/omega](https://github.com/future-agi/omega)
  - 说明：给要连续跑几个小时、跨过崩溃、还能组成小队的代理准备一套 TypeScript 框架，让人交出目标和工具之后，代理按日程和事件自己往下做，而不是一轮问答就结束。搜索描述是 “Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams”。README 写代理、工具和团队用 TypeScript 定义，需要 Node.js 22.18 或更新；Python 一侧用客户端去调用已经起来的服务。同一页写它面向一直在线的代理：可以按 webhook、日程和睡眠时段的记忆整理醒来，并用持久工作流跨过崩溃。许可证徽章是 Apache-2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。README 里的内部评测数字写明不是独立审计，正文不把它们写成实测。安装命令不写入正文。`created_at` 为 `2026-12-10T07:24:56Z`。
  - 领域：AI
  - 总 star：6289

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

轮换页是第 2 页，本页是各查询按总 star 排序后的第 6 到第 10 条。推送窗口是 2026-12-20 及之后，和 2026-12-23 那次第 2 页用的 2026-12-16 不是同一批候选。

### 嵌入式 Embedded

- [wled/WLED](https://github.com/wled/WLED)
  - 说明：用 ESP32 经 Wi-Fi 控制可寻址的彩色灯带、二维灯阵和 HUB75 面板。搜索描述写控制 WS2812B 等数字 RGB 灯。README 写有 200 多种内置效果，并写 ESP32 全系列含原版、S2、S3 和 C3。文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。许可证写 EUPL v1.2。话题含 `esp32`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：19339
- [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo)
  - 说明：把 Go 程序编译到单片机、WebAssembly 和体积更小的命令行工具上。搜索描述写基于 LLVM。README 写同一份闪灯示例可以不改就跑在 Arduino Uno、Circuit Playground Express 和 XIAO-ESP32S3 上。许可证写 BSD 3-clause。话题含 `esp32` 与 `stm32`。示例代码不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：18277
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)
  - 说明：让 Arduino 的写法和库能用在乐鑫 ESP32 系列芯片上。搜索描述是 “Arduino core for the ESP32 family of SoCs”。README 的芯片表把 ESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-H2、ESP32-P4、ESP32-S2、ESP32-S3、ESP32-S31 标成稳定支持；ESP32-C2 和 ESP32-C61 也支持，但要换成另一种构建方式。构建步骤不写入正文。话题含 `esp32`。
  - 领域：嵌入式 Embedded
  - 总 star：18055
- [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)
  - 说明：给 RepRap 一类的 3D 打印机提供固件，同一套代码兼顾 8 位和 32 位控制板。搜索描述写很多商品打印机出厂就带 Marlin。README 写 2.1 支持 32 位 ARM 和 8 位 AVR，最多 9 个联动轴、8 个挤出机，并写明当前这个分支是 2.1.x 的补丁分支，标题下写 “Not for production use. Use with caution!”。话题含 `esp32` 与 `firmware`。配置步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17716
- [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr)
  - 说明：面向资源受限设备的实时操作系统，从简单传感器做到物联网网关。搜索描述写它是可扩展、面向安全的 RTOS。README 写内核覆盖 ARM Cortex-A、Cortex-R、Cortex-M，以及 Intel x86、ARC、Xtensa、RISC-V、SPARC 和 MIPS。文件名是 `README.rst`。话题含 `embedded`、`rtos`、`zephyr` 与 `mcu`。构建步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17428
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：744。这条来自电力电子常青检索，不在嵌入式本查询本页。
- [okalachev/flix](https://github.com/okalachev/flix) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：2655。这条来自自动控制常青检索，不在嵌入式本查询本页。

### AI

- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  - 说明：给编程代理一套做网站、作品集和看板的技能，用同一套版式、文案和浏览器检查，避免交上一页看不出行业的通用页面。搜索描述写的是艺术方向、参考图和浏览器检查。README 写当前是 Taste Skill 2.6，发行包指向 v2.6.0，并在页首放了 TasteCode：把这项技能做成带设计代理的桌面程序。检查器表写在无头 Chrome 里按 1440、1024、820、768 和 390 渲染。这些宽度是 README 的说法。许可证写 MIT。话题含 `ai-agents`。安装命令不写入正文。
  - 领域：AI
  - 总 star：133886
- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行。搜索描述是 “AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI”。README 写需要 Node.js 22.19 或更新。话题为空，靠描述里的 LLM 计入。它这次不在今日热度的 15 条里。安装命令不写入正文。
  - 领域：AI
  - 总 star：129838

### 功率器件 Power Devices

- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware) — 见下方「电力电子电源」完整条目。话题含 igbt，此处不展开。领域：功率器件 Power Devices。总 star：31。这条来自功率器件常青检索，不在电力电子本查询本页。

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：在 Home Assistant 里经局域网或 Wi-Fi 上的 Modbus 本地控制阳光电源的逆变器、电池和充电桩，不必把数据交到厂家云上。搜索描述写的就是本地控制、不需要云。README 写支持混合逆变器和组串逆变器，电池包单独成设备，充电桩只读；并写需要 Home Assistant 2026.11 或更新。许可证写 MIT。话题含 `inverter`，所以完整条目放在电力电子；话题含 `modbus`，嵌入式一节一行带过。配置步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：744
- [AndyShaman/BYDMate](https://github.com/AndyShaman/BYDMate)
  - 说明：在比亚迪 DiLink 车机上直接读电池管理系统的数据，把行车电脑低估的电耗补成实际消耗，并记下行程和充电。搜索描述写分屏、仪表导航、盲区摄像头，以及真实的 BMS 消耗。README 写原厂电脑把消耗低估 10% 到 30%，BYDMate 从 BMS 的 energydata 读数；并写从 3.0.0 起直接走车辆系统服务，不再需要第三方应用 D+。SoH 写明在豹 3 和 DiLink 3.0（元 UP）上确认过，其它车型的健康卡片没有这个字段。搜索描述里的 “voice AI agent” 是空格写法，不等于 `ai-agents`。话题里的 `ai` 不是本次关键词，不跨到 AI。靠描述里的 `bms` 计入。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：620
- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware)
  - 说明：公开一套三相电压源逆变器的硬件设计，给电机驱动提供带独立安全协处理器和隔离栅极驱动的功率级，而不必从零画功率板。搜索描述写的是开源高功率三相 VSI，固件、RTE 和遥测在另一个仓库。README 写这是三相交流驱动用的电压源逆变器，控制板是双 MCU，带独立安全协处理器、全隔离栅极驱动和传感，以及双隔离 CAN；并写 C2 机箱的分析额定是连续 465 A、60 秒峰值 600 A，当前这套用 200 V 铝电解电容组。同一页写功率级是三相两电平 IGBT 桥，C2 推荐 600 V 的 CM600DY-13T。这些是 README 的说法，不是本次实测。话题含 `traction-inverter`（按词边界计入 `inverter`），所以完整条目放在电力电子；话题含 `igbt`，功率器件一节一行带过。话题还含 `motor-control`，同一仓库最多两节，自动控制不再单列。装配、放电和高压步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：31

### 自动控制 Control

- [RainerKuemmerle/g2o](https://github.com/RainerKuemmerle/g2o)
  - 说明：用一个可扩展的 C++ 框架去优化能画成图的非线性误差，给 SLAM 和光束法平差这类问题提供现成解，而不必每个新问题都重写一套求解器。搜索描述是 “g2o: A General Framework for Graph Optimization”。README 写当前实现覆盖若干种 SLAM 和 BA。许可证写 BSD，部分库另有 LGPL 或 GPL。话题含 `slam`。示例代码不写入正文。
  - 领域：自动控制 Control
  - 总 star：3489
- [luigifreda/pyslam](https://github.com/luigifreda/pyslam)
  - 说明：在一套 Python 环境里串起视觉 SLAM，单目、双目和 RGB-D 都能跑，并换用不同的局部特征、回环和稠密重建，用来试流水线而不是只跑一个固定算法。搜索描述写的就是这条混合 Python/C++ 流水线。README 标题是 v2.16.2。许可证写 GPLv3。话题含 `slam`。安装和数据集路径不写入正文。
  - 领域：自动控制 Control
  - 总 star：3462
- [okalachev/flix](https://github.com/okalachev/flix)
  - 说明：用通用零件从零做一台基于 ESP32 的四旋翼，给飞行控制的教学和研究一个能飞的最小系统。搜索描述是 “Making an ESP32-based quadcopter from scratch”。README 写固件大约 2000 行 Arduino，通信用 MAVLink，走 Wi-Fi 或 ESP-NOW；机架文件名是 flix-frame-1.1，写明用 3D 打印。话题含 `flight-controller`，所以完整条目放在自动控制；话题含 `esp32` 与 `firmware`，嵌入式一节一行带过。物料表里写了 MOSFET，分类不看 README 正文，搜索描述和话题都没有 `mosfet`，不跨到功率器件。焊接和接线不写入正文。
  - 领域：自动控制 Control
  - 总 star：2655

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 Sungrow（电力电子完整，嵌入式常青一行）、flix（自动控制完整，嵌入式常青一行）、OpenVVVF/Hardware（电力电子完整，功率器件常青一行；自动控制因最多两节不再单列）。同一领域不再写第二行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200。除 `wled/WLED` 的文件名是 `readme.md`、`zephyrproject-rtos/zephyr` 的文件名是 `README.rst` 外，文件名都是 `README.md`：`future-agi/future-agi`、`alibaba/open-code-review`、`opendatalab/MinerU`、`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`Craftloophill/3df-zephyr`、`Agarwal60/stm32cubeide`、`chukwudiwhite/platformio`、`wrong-nebula/sculta`、`ACE-Music/ACE-Music-V1-Flash`、`future-agi/omega`、`Manas-H13/SIC-Ecommerce-MVK`、`MMNT-ai/CMOS-Analog-Design-Cadence`、`MONader30NK/SICXE_OnePass_Assembler`、`linhhidayat/zed-rules`、`vinodsite8596/melodics-ultimate`、`wled/WLED`、`tinygo-org/tinygo`、`espressif/arduino-esp32`、`MarlinFirmware/Marlin`、`zephyrproject-rtos/zephyr`、`Leonxlnx/taste-skill`、`earendil-works/pi`、`OpenVVVF/Hardware`、`epilys/sic`、`libsidplayfp/libresidfp`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`AndyShaman/BYDMate`、`RainerKuemmerle/g2o`、`luigifreda/pyslam`、`okalachev/flix`。另四十次仓库 API 读取里，三十九次 HTTP 200：`BerriAI/litellm`、`Robbyant/lingbot-map-v2`、`boraiks/circuitplan.com`、`HeroesLament/newmodem`、`TKasperczyk/jarvis-arc`、`cyyself/freeEUICC-HW`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`ruvnet/RuView`、`huggingface/transformers`、`langgenius/dify`、`Comfy-Org/ComfyUI`、`AtsushiSakai/PythonRobotics`、`makerspet/oomwoo`、`betaflight/betaflight`、`introlab/rtabmap`、`hypery11/flipper-tesla-fsd`、`flipperdevices/flipperzero-firmware`、`source-academy/sicp`、`DietrichGebert/ponytail`、`rasbt/LLMs-from-scratch`、`microsoft/Sico`、`browser-use/browser-use`、`syssi/esphome-jk-bms`、`MyWebIntelligence/My-Web-Intelligence-v2`、`clipy-recorder/clipy`、`NVIDIA/garak`、`earendil-works/pi`、`alibaba/open-code-review`、`SicuWave/SicuSDK`、`pbakaus/impeccable`、`addyosmani/agent-skills`、`Shubhamsaboo/awesome-llm-apps`、`vedderb/bldc`、`jslee02/awesome-robotics-libraries`、`wlcrs/huawei_solar`、`mjbots/moteus`、`rordenlab/dcm2niix`、`fl4p/batmon-ha`。一次仓库 API 读取 `ha-solar/ha-solarman` 返回 HTTP 404，该路径不是本次正文仓库，未改用其它名字补查。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`future-agi`、`open-code-review`、`MinerU`、`sculta`、`ACE-Music`、`omega`、`CMOS-Analog-Design-Cadence`、`WLED`、`tinygo`、`arduino-esp32`、`Marlin`、`zephyr`、`taste-skill`、`pi`、`Sungrow`、`BYDMate`、`OpenVVVF`、`g2o`、`pyslam`、`flix` 的安装、烧录、装配、配网、焊接或运行步骤未写入正文。`SicuSDK`、`zword`、`alma`、`impeccable`、`agent-skills`、`awesome-llm-apps`、`HuSIC`、`sickle-public`、`klanghelm-dc1a`、`klanghelm-dc8c-3`、`Luminol`、`cherry-audio-dco-106`、`lumix-s5-all-in-one`、`huawei_solar`、`dcmtk`、`dcs_liberation`、`klevgrand-slammer`、`Afterfield`、`OrthoSLAM`、`bldc`、`awesome-robotics-libraries`、`Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC` 未读取 README，按搜索描述和名称词边界判断。`Luminol` 的解锁步骤未写入正文。`zword` 的逆向步骤未写入正文。`Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC` 的解锁步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 15 条，规则命中 3 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 15 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 15 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`Thysrael/Horizon` 19553→19555，`0x0funky/agent-sprite-forge` 8011→8014，`nextlevelbuilder/ui-ux-pro-max-skill` 172952→172953，`google/or-tools` 15287→15289，`kalil0321/reverse-api-engineer` 12839→12840，`anthropics/claude-code-action` 11006→11007，`thesysdev/openui` 26763→26764，`alibaba/open-code-review` 61870→61871，`future-agi/future-agi` 6461→6462，`RxinnotRstar/Rxinns-video-museum` 6307→6308，`agegr/pi-web` 9294→9296。正文用第一次解析的数字。今日页面本身有 15 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`kalil0321/reverse-api-engineer`（12839，1377；把网站收成带类型的接口客户端，没有领域关键词）、`Thysrael/Horizon`（19553，1295；新闻雷达，描述里的 AI 是弱词）、`nextlevelbuilder/ui-ux-pro-max-skill`（172952，1280；界面设计技能，描述里的 AI 是弱词）、`thesysdev/openui`（26763，910；生成式界面标准，没有领域关键词）、`RxinnotRstar/Rxinns-video-museum`（6307，851；视频收录页，没有领域关键词）、`google-gemini/demolab`（10763，736；演示用的技能和脚本，没有领域关键词）、`0x0funky/agent-sprite-forge`（8011，519；把请求做成二维游戏素材的代理技能。“Agent skills” 不等于 `ai-agents`）、`anthropics/claude-code-action`（11006，251；页面描述为空，名称没有领域词）、`google/or-tools`（15287，247；运筹优化工具，没有领域关键词）、`meta/astryx`（37822，230；设计系统，描述里的 agent ready 不等于 `ai-agents`）、`sergebulaev/linkedin-skills`（7252，214；LinkedIn 写作技能，没有领域关键词）、`agegr/pi-web`（9294，126；pi 编程代理的网页界面，描述没有 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。昨日热度里的 `alibaba/open-code-review` 今日仍在页上。昨日热度里的 `BerriAI/litellm` 这次不在这 15 条里。仓库 API 的 `stargazers_count` 是 66194，昨日 Trending 总 star 是 66038，两处来源不同，不把差值写成今日新增。昨日 Trending 总 star 是 open-code-review 61253，今日是 61870。这是两次页面上的总 star，24 小时新增只采用今日页面的 stars today。`earendil-works/pi` 这次也不在热度页上。仓库 API 的 `stargazers_count` 是 129838，与本次 AI 常青搜索总 star 相同。

### B. 领域新项目（`created:>=2026-11-27 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-27 stars:>2`。HTTP 200。`total_count=503`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `3df-zephyr`、`stm32cubeide` 和 `platformio` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（11896）、`whstudio123/ChipCell`（1240）。窗口起点从 2026-11-26 移到 2026-11-27。昨日这几条里，NoModem、ChipCell 的 `created_at` 都不早于 2026-11-27，仍在结果里。昨日搜索总 star 是 NoModem 11668、ChipCell 1200。今日是 11896、1240。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`boraiks/circuitplan.com` 的 `created_at` 是 `2026-12-02T18:56:07Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 430。`HeroesLament/newmodem` 的 `created_at` 是 `2026-12-20T21:00:27Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 492。两处来源不同，不把差值写成今日新增，也不猜它们现在的搜索总 star。`TKasperczyk/jarvis-arc` 的 `created_at` 是 `2026-12-16T17:27:52Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 310。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 287，昨日仓库 API 是 282，两处都是仓库 API，不把差值写成今日新增，也不猜它现在的搜索总 star。`stm32cubeide` 与 `platformio` 新进入返回的 5 条。
  - 人工剔除：`Craftloophill/3df-zephyr`（总 star 532；话题含 `zephyr`，描述也含 `zephyr`）。搜索描述是 Windows 上把三维模型转成可打印格式的应用。README 标题是 3df Zephyr，写的是 3Dflow 的网格修补、掏空和导出，页首类型徽章是 Reference。全文没有 Zephyr RTOS。话题里同时堆了 `photogrammetry`、`3df-zephyr-cfd`、`windows`。话题和描述里的 `zephyr` 是三维软件名，不是实时操作系统。正文不收。`created_at` 为 `2026-12-13T02:54:55Z`。昨日搜索总 star 是 413，本次是 532。两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`Agarwal60/stm32cubeide`（总 star 526；话题含 `embedded` 与 `stm32`，描述含 `stm32`）。搜索描述是在 Windows IDE 里配置和调试 STM32 固件。README 标题是 Stm32cubeide - STM32 Firmware IDE and Debugger on Windows 10/11，页首类型徽章是 Reference，正文是 Windows 上的用法说明，并写软件由 STMicroelectronics 按其许可条款分发。这不是意法半导体的官方代码仓库。正文不收。`created_at` 为 `2026-12-13T14:08:49Z`。
  - 人工剔除：`chukwudiwhite/platformio`（总 star 524；话题含 `esp32` 与 `stm32`）。搜索描述是 Windows 上的跨平台嵌入式开发环境。README 标题是 Platformio - Cross-Platform Embedded IDE on Windows 10/11，页首类型徽章是 Reference，并写本页是独立指南，不隶属于、也不代表 PlatformIO Labs。这不是 PlatformIO Labs 的代码仓库。正文不收。`created_at` 为 `2026-12-13T02:22:42Z`。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-27 stars:>2`。HTTP 200。`total_count=3262`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（39512）、`ACE-Music/ACE-Music-V1-Flash`（8204）、`future-agi/omega`（6289）。昨日搜索总 star 是 sculta 38411、ACE-Music 8096、omega 5779。今日是 39512、8204、6289。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`alesha-pro/llm.asm` 的 `created_at` 是 `2026-11-25T07:28:51Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 9637，话题仍含 `llm` 与 `transformer`。`nexu-io/opengame` 的 `created_at` 是 `2026-11-25T10:35:45Z`，同样早于本次窗口。仓库 API 的 `stargazers_count` 是 7801。`clipy-recorder/clipy` 的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 6002。`Robbyant/lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 842，话题仍含 `computer-vision` 与 `slam`。`sculta` 的搜索描述仍写 1.2 MB；README 这次写本机大约 5.7–7.2 MB、WASM 2.96 MB。
  - 未命中：`sai2fast/zword`（总 star 6707；描述是 “The reverse engineering engine built for AI agents”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。逆向步骤不写入正文。`yetone/alma`（总 star 6130；描述是 “AI agent harness”。“AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-27 stars:>2`。HTTP 200。`total_count=5`，返回 5，规则保留 3，未命中 2。剩余配额 25。`total_count=5`，接口给了全部 5 条。规则留下的 `SIC-Ecommerce-MVK` 和 `SICXE_OnePass_Assembler` 经人工剔除后，正文保留 `MMNT-ai/CMOS-Analog-Design-Cadence`（4）。按总 star，本页顺序是 `SicuWave/SicuSDK`（6）、`Manas-H13/SIC-Ecommerce-MVK`（4）、`MMNT-ai/CMOS-Analog-Design-Cadence`（4）、`MONader30NK/SICXE_OnePass_Assembler`（3）、`plushcollard/Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC`（3）。两条 4 星和两条 3 星各自星数相同，脚本把命中和未命中拆开保存，同星条目的接口先后没有完整保留，未补查。昨日 `total_count` 是 6，本次是 5。SicuSDK、SIC-Ecommerce-MVK、CMOS、SICXE 两处都是搜索总 star，没有 24 小时字段。昨日搜索总 star 是 CMOS 4，本次仍是 4。`Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC` 新进入返回的 5 条。解锁步骤不写入正文。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`MONader30NK/SICXE_OnePass_Assembler`（总 star 3；描述命中 `sic`）。搜索描述是 “One-pass SIC/XE assembler in Python”。README 标题是 One-Pass SIC/XE Assembler，写的是教学用 SIC/XE 机器的一遍汇编器，不是碳化硅器件。描述里的 `SIC/XE` 按词边界撞上 `sic`。正文不收。`created_at` 为 `2026-12-07T20:16:06Z`。话题含 `sicxe`，`sicxe` 不等于 `sic`，命中来自描述而不是这个话题。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC`（3；名称 `Sickly` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是游戏模组资源页，与碳化硅无关。解锁步骤不写入正文）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-27 stars:>2`。HTTP 200。`total_count=116`，返回 5，规则保留 0，未命中 4，另有 1 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `proxy-client-server/klanghelm-dc8c-3`（407）、`Phamjie/klanghelm-dc1a`（403）、`LumiMod/Luminol`（401）、`Oleg-walker/cherry-audio-dco-106`（399）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（169）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-26 移到 2026-11-27。昨日搜索总 star 是 klanghelm-dc8c-3 259、klanghelm-dc1a 259、Luminol 398、cherry-audio-dco-106 254、lumix 166。今日是 407、403、401、399、169。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`klanghelm-dc8c-3`（407）是压缩效果器，名称里的 dc 不等于 `dc-dc`。`klanghelm-dc1a`（403）是压缩效果器的模型，名称里的 dc 不等于 `dc-dc`。`LumiMod/Luminol`（401）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。解锁步骤不写入正文。`cherry-audio-dco-106`（399）是合成器仿真，名称里的 dco 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（169；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-27 stars:>2`。HTTP 200。`total_count=94`，返回 5，规则保留 2，未命中 3。剩余配额 21。规则留下的 `zed-rules` 和 `melodics-ultimate` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `Patchsite8/klevgrand-slammer`（519）、`linhhidayat/zed-rules`（405）、`vinodsite8596/melodics-ultimate`（387）、`Sixxxb/Afterfield`（65）、`tum-vision/OrthoSLAM`（53）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-26 移到 2026-11-27。昨日 `total_count` 是 93。昨日搜索总 star 是 klevgrand-slammer 404、zed-rules 259、melodics-ultimate 387、Afterfield 65。今日是 519、405、387、65。这是两次搜索的总 star，没有 24 小时字段。`Robbyant/lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次窗口起点，不在新项目检索里。昨日搜索总 star 是 839。仓库 API 的 `stargazers_count` 是 842。两处来源不同，不把差值写成今日新增。`OrthoSLAM` 新进入返回的 5 条。
  - 人工剔除：`linhhidayat/zed-rules`（总 star 405；话题含 `slam`）。搜索描述是 “Validates and applies business rule policies to datasets and workflows using Zed Rules.” README 标题是 Zed Rules - Business Rule Validation Engine on Windows 10/11，写的是业务规则校验，页首类型徽章是 Reference。全文没有定位建图，也没有 Stereolabs 的 ZED 相机。话题里同时堆了 `point-cloud`、`stereolabs`、`zed-camera`、`cursor`，和正文对不上。话题里的 `slam` 是话题堆砌。正文不收。`created_at` 为 `2026-12-22T23:44:11Z`。昨日搜索总 star 是 259，本次是 405。两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 387；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 387，本次仍是 387。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 519；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 65；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 53；名称 `OrthoSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述是 “OrthoSLAM: Aerial Localization and Mapping without a Surface Model”，没有连字符词 `slam`）。正文不收。

### C. 领域常青（`pushed:>=2026-12-20 stars:>3`，`sort=stars`，`per_page=5`，`page=2`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-20 stars:>3`。HTTP 200。`total_count=1612`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=2`、`per_page=5`，本页是总结果里按总 star 排序后的第 6 到第 10 条。本查询正文：`wled/WLED`（19339）、`tinygo-org/tinygo`（18277）、`espressif/arduino-esp32`（18055）、`MarlinFirmware/Marlin`（17716）、`zephyrproject-rtos/zephyr`（17428）。上次第 2 页写在 2026-12-23 的报告里，当时推送窗口是 `pushed:>=2026-12-16`，正文是 WLED 19299、tinygo 18267、arduino-esp32 18032、Marlin 17715、zephyr 17415。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`WLED` 的文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。`zephyr` 的文件名是 `README.rst`。另有 1 条一行来自电力电子常青：`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（744，话题含 modbus）。它不在本查询本页。2026-12-23 第 2 页给它的一行是 741，那也是当时的搜索总 star。另有 1 条一行来自自动控制常青：`okalachev/flix`（2655，话题含 esp32）。它不在本查询本页。2026-12-24 第 3 页给它的一行是 2639，那也是当时的搜索总 star。`ruvnet/RuView` 的仓库 API `pushed_at` 是 `2026-12-26T18:09:54Z`，满足本次窗口；`stargazers_count` 是 110512，高于本页最高搜索总 star 19339，所以不在第 6 到第 10 条里。`flipperdevices/flipperzero-firmware` 的仓库 API `pushed_at` 是 `2026-12-24T20:14:59Z`，满足本次窗口；`stargazers_count` 是 17261，低于本页最低搜索总 star 17428，所以不在第 6 到第 10 条里。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-20 stars:>3`。HTTP 200。`total_count=11606`，返回 5，规则保留 2，未命中 2，排除清单 1。剩余配额 26。正文保留 `Leonxlnx/taste-skill`（133886）、`earendil-works/pi`（129838）。按总 star，本页顺序是 awesome-llm-apps、taste-skill、impeccable、pi、agent-skills。`page=2` 是总结果里的第 6 到第 10 条。`taste-skill` 靠话题 `ai-agents`。`pi` 靠描述里的 LLM，话题为空。上次第 2 页（2026-12-23，推送窗口 `pushed:>=2026-12-16`）的正文是 taste-skill 132448、pi 128506。同一批仓库，两处都是总 star，没有 24 小时字段。`browser-use/browser-use` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-26T16:58:17Z`，满足本次推送窗口；`stargazers_count` 是 124432，低于本页返回的最低总 star 126891，所以不在第 6 到第 10 条里。`taste-skill` 的 README 这次仍写 Taste Skill 2.6，发行包指向 v2.6.0。`pi` 的 README 仍写需要 Node.js 22.19 或更新。`DietrichGebert/ponytail` 的仓库 API `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次 `pushed:>=2026-12-20`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 220087，话题仍含 `llm` 与 `ai-agents`。`rasbt/LLMs-from-scratch` 的仓库 API `pushed_at` 是 `2026-12-17T03:22:48Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 110554。
  - 清单排除：`Shubhamsaboo/awesome-llm-apps`（总 star 149506；名称命中 `llm`，但是 awesome 合集）。
  - 未命中：`pbakaus/impeccable`（总 star 131268；描述是 “The design vocabulary for your coding agent”。“coding agent” 不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 taste-skill 和 pi 之间。`addyosmani/agent-skills`（总 star 126891；描述是 “Production-grade engineering skills for AI coding agents”。“AI coding agents” 不等于 `ai-agents`，也没有 `llm`）。它的总 star 排在本页最后。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-20 stars:>3`。HTTP 200。`total_count=30`，返回 5，规则保留 3，未命中 2。剩余配额 24。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条，不是失败。规则留下的 `epilys/sic` 和 `libresidfp` 经人工剔除后，本页没有以功率器件为最贴近领域的完整条目；`OpenVVVF/Hardware` 在电力电子一节完整展开，这里一行带过。按总 star，本页顺序是 `OpenVVVF/Hardware`（31）、`epilys/sic`（27）、`BouKiCHi/HuSIC`（20）、`vfat-io/sickle-public`（19）、`libsidplayfp/libresidfp`（17）。星数各不相同，顺序由总 star 决定。上次第 2 页（2026-12-23，推送窗口 `pushed:>=2026-12-16`）返回的是 epilys/sic 27、sickle-public 20、libresidfp 17、My-Web-Intelligence-v2 16、SICTIC-AI 14，`total_count` 当时是 29。`total_count` 本次是 30。epilys/sic、sickle-public、libresidfp 两处都是总 star，没有 24 小时字段。`OpenVVVF/Hardware` 与 `HuSIC` 新进入本页。`MyWebIntelligence/My-Web-Intelligence-v2` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-23T07:51:10Z`，满足本次推送窗口；`stargazers_count` 是 16，低于本页最低搜索总 star 17。`source-academy/sicp` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-26T21:41:31Z`，满足本次推送窗口；`stargazers_count` 是 1026，高于本页最高搜索总 star 31，所以不在第 6 到第 10 条里。`microsoft/Sico` 的仓库 API `pushed_at` 是 `2026-12-12T17:13:35Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 339。
  - 人工剔除：`epilys/sic`（总 star 27；名称和描述命中 `sic`）。搜索描述是按标签组织的链接聚合社区。README 标题是 sic 链接聚合，写的是无 JavaScript 的论坛，不是碳化硅器件。正文不收。
  - 人工剔除：`libsidplayfp/libresidfp`（总 star 17；话题含 `mosfet`）。搜索描述是 “Cycle exact SID emulation”。README 写的是 Commodore 64 的 SID 芯片仿真，6581 和 8580 两种型号，不是功率 MOSFET。话题里的 `mosfet` 是 SID 仿真用语。正文不收。
  - 名称词边界未命中：`HuSIC`（20；名称 `HuSIC` 里 sic 前面还有字母，不等于 `sic`。搜索描述是 PC-Engine / TG16 的声音工具）、`sickle-public`（19；名称 `sickle` 里 sic 后面还有字母。搜索描述是 Sickle 合约的公开仓库）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-20 stars:>3`。HTTP 200。`total_count=442`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 22。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。本查询完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（744）、`AndyShaman/BYDMate`（620）。另有 1 条完整条目来自功率器件常青：`OpenVVVF/Hardware`（31，话题含 traction-inverter）。它不在本查询本页。按总 star，本查询本页顺序是 `wlcrs/huawei_solar`（965）、`DCMTK/dcmtk`（924）、`dcs-liberation/dcs_liberation`（810）、`Sungrow`（744）、`BYDMate`（620）。星数各不相同，顺序由总 star 决定。上次第 2 页（2026-12-23）的完整条目是 Sungrow 741，当时本页另外是 moteus 1425、dcm2niix 1219、huawei_solar 963、dcmtk 924。`mjbots/moteus` 与 `rordenlab/dcm2niix` 这次不在返回的 5 条里。仓库 API 的 `stargazers_count` 分别是 1432、1218，两处来源不同，不把差值写成 24 小时新增，也不猜它们现在排在第几。huawei_solar、dcmtk 两处都是搜索总 star，没有 24 小时字段。2026-12-23 第 2 页的 Sungrow 搜索总 star 是 741，本次是 744。2026-12-24 第 3 页的 BYDMate 搜索总 star 是 616，本次是 620。两处都是总 star，没有 24 小时字段。`Sungrow` 同时命中嵌入式的 modbus，完整条目在这里。`BYDMate` 新进入本页。`syssi/esphome-jk-bms` 的仓库 API `pushed_at` 是 `2026-12-14T09:10:02Z`，早于本次 `pushed:>=2026-12-20`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 1084。`fl4p/batmon-ha` 的仓库 API `pushed_at` 是 `2026-12-26T11:45:32Z`，满足本次窗口；`stargazers_count` 是 540，低于本页最低搜索总 star 620，所以不在第 6 到第 10 条里。
  - 名称和搜索描述未命中电力电子：`huawei_solar`（965；描述里的 “inverters” 是复数，词边界不等于 `inverter`。它是经 Modbus 接入华为太阳能逆变器的 Home Assistant 集成。话题含 `modbus`，命中嵌入式，但不在嵌入式常青本页，不跨节）、`dcmtk`（924；名称里的 dc 不等于 `dc-dc`，描述是 DCMTK 的官方镜像）、`dcs_liberation`（810；名称里的 dc 不等于 `dc-dc`。搜索描述是 DCS World 动态战役）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-20 stars:>3`。HTTP 200。`total_count=276`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `RainerKuemmerle/g2o`（3489）、`luigifreda/pyslam`（3462）、`okalachev/flix`（2655）。按总 star，本查询本页顺序是 bldc、g2o、pyslam、awesome-robotics-libraries、flix。`page=2` 是总结果里的第 6 到第 10 条。上次第 2 页（2026-12-23）的正文是 rtabmap 4176、g2o 3489、pyslam 3458。`introlab/rtabmap` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-22T01:16:19Z`，满足本次推送窗口；`stargazers_count` 是 4179，高于本页最高搜索总 star 3647，所以不在第 6 到第 10 条里。g2o 两处都是总 star，没有 24 小时字段。pyslam 昨日第 2 页是 3458，本次是 3462。`flix` 新进入本页。`pyslam` 的 README 标题这次仍是 v2.16.2。`flix` 同时命中嵌入式的 esp32，完整条目在这里。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单排除：`jslee02/awesome-robotics-libraries`（总 star 3153；话题含 `slam`，但是 awesome 合集）。
  - 未命中：`vedderb/bldc`（总 star 3647；名称 `bldc` 不在归类词表的仓库名一侧。搜索描述是 “The VESC motor control firmware”。“motor control” 中间是空格，不等于 `motor-control`。正文不收。本次没有另读 README）。
