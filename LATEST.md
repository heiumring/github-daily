# GitHub 领域日报 · 2026-12-29

生成时间：2026-12-29 07:37（北京时间）。数据拉取开始于 2026-12-29 07:32:12（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-29（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-22 及之后有推送、总 star > 3。轮换页 `page = (当年第 363 天 mod 4) + 1 = 4`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 16 到第 20 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [opendatalab/MinerU](https://github.com/opendatalab/MinerU) 把复杂的 PDF、扫描件和 Office 文档收成可供大模型使用的 Markdown 或结构化 JSON。领域：AI。总 star 88277，24 小时新增 star 1076。它是今日热度里唯一的领域命中。
2. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 给编程代理一套三维建模程序，用短脚本做出带检查的网格和 CAD 文件。领域：AI。总 star 41192，没有 24 小时新增数据。它仍排在 AI 新项目第一。README 这次写许可证是 MIT，本机程序各不到 9 MB，WebAssembly 是 3 MB。
3. [Sguan-ZhouQing/SguanFOC_Library](https://github.com/Sguan-ZhouQing/SguanFOC_Library) 给永磁同步电机一套可拆开再拼回去的磁场定向控制库，电流环、速度环和位置环都按积木配置。领域：自动控制 Control。总 star 1295，没有 24 小时新增数据。它同时命中嵌入式，完整条目放在自动控制常青。

今日热度页解析到 11 条，领域命中 1 条。页面上 24 小时新增最高的是 [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)，stars today 2228；页面没有 topics，描述里的 “AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`。采集步骤不写入正文。其次是 [Thysrael/Horizon](https://github.com/Thysrael/Horizon)，stars today 1851；描述里的 AI 是弱词。新项目窗口起点从 2026-11-28 移到 2026-11-29，常青推送窗口从 2026-12-21 移到 2026-12-22，常青页从第 3 页换到第 4 页。[cyyself/freeEUICC-HW](https://github.com/cyyself/freeEUICC-HW) 的 `created_at` 是 `2026-11-29T17:10:29Z`，仍满足本次 `created:>=2026-11-29`，但不在嵌入式新项目前 5。仓库 API 的 `stargazers_count` 是 306。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 12074，今日是 12232。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 11 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条。清单类排除 0 条。页面顺序不是严格按 stars today 降序，正文已重排。

### AI

- [opendatalab/MinerU](https://github.com/opendatalab/MinerU)
  - 说明：把复杂的 PDF、扫描件和 Office 文档收成可供大模型使用的 Markdown 或结构化 JSON，抽出正文、表格、公式和插图，而不必先手工拆页。搜索描述写的就是把这类文档变成 LLM-ready 的 markdown/JSON。README 写当前是 MinerU 4.5，并写 Standard 在 OmniDocBench 1.6 上是 95.71，在 Real5-OmniDocBench 上是 95.07，在 Wild-OmniDocBench 上是 91.85。这些是 README 的数字，不是本次实测。许可证写基于 Apache 2.0，另有附加条件。页面没有 topics，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：88277
  - 24 小时新增 star：1076

嵌入式、功率器件、电力电子电源、自动控制在这 11 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发蜂窝信号，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的套接字。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 标题这次写成 4G 和 5G；任意 ESP32-S3 都应能用，框架徽章是 ESP-IDF 6.1.1；默认固件是只收的扫描器，扫描器不含发射代码。同一页写实验室 20 MHz 基站上，4G 手机示例在 10 次各 10 分钟的运行里有 8 次保住了地址，379 次域名查询里 363 次有应答。同一页写移动频率属于运营商，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试基站。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：12232
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。README 把 NoModem 列为手机一侧的相关项目。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1298
- [Het-Bhavsar/loop0](https://github.com/Het-Bhavsar/loop0)
  - 说明：做一条没有屏幕的开源腕带，把脉搏光、心电、运动和皮肤温度的原始数据留在带子上，再经蓝牙按公开格式交给佩戴者，而不只交出厂商算好的分数。搜索描述写的就是这块腕带，以及板子、外壳、固件和 SDK。README 写处理器是 Ambiq Apollo4 Blue Plus，固件目录写带子一侧用 Zephyr；并写原始信号按计算大约能存 23 天。同一页写这是研究用途，不是医疗器械。进度表写原理图已完成，板子还没有厂家确认，固件在电脑上对着芯片模型通过测试并能编译，但从未在真芯片上跑过；第一只带子还没有做出来。台架表写用 Analog Devices 评估板在作者手腕上测到干净脉搏，和作者的 WHOOP 相差不到 2 bpm，并写这是一个人、一次对照，用的也不是 LOOPØ 自己的传感器板。这些是 README 的说法，不是本次实测。硬件和结构写 CERN-OHL-S v2，固件、SDK、协议和手机应用写 Apache 2.0。话题含 `zephyr`。烧录和佩戴步骤不写入正文。`created_at` 为 `2026-12-24T21:01:54Z`。
  - 领域：嵌入式 Embedded
  - 总 star：720

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一套三维建模程序，用几行文字描述零件，得到经过检查的模型和 CAD 文件，而不必为这些步骤启动 Blender，也不需要 GPU。搜索描述仍为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 这次写本机程序各不到 9 MB，或 3 MB 的 WebAssembly；许可证徽章是 MIT。同一页写更早一版用 12 个模型测过，三试之内通过率 95.5%，对照 Blender 的 Python 接口是 79.1%。这些是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。搜索描述里的 1.2 MB、以及昨日 README 写的 GPL-3.0-or-later 和大约 5.7–7.2 MB，都和 README 这次写出的体积、许可证不一致，正文以这次 README 为准。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：41192
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：8497
- [future-agi/omega](https://github.com/future-agi/omega)
  - 说明：给要连续跑几个小时、跨过崩溃、还能组成小队的代理准备一套 TypeScript 框架，让人交出目标和工具之后，代理按日程和事件自己往下做，而不是一轮问答就结束。搜索描述是 “Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams”。README 写代理、工具和团队用 TypeScript 定义，需要 Node.js 22.18 或更新；Python 一侧用客户端去调用已经起来的服务。同一页写它面向一直在线的代理：可以按 webhook、日程和睡眠时段的记忆整理醒来，并用持久工作流跨过崩溃。许可证徽章是 Apache-2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。README 里的内部评测数字写明不是独立审计，正文不把它们写成实测。安装命令不写入正文。`created_at` 为 `2026-12-10T07:24:56Z`。
  - 领域：AI
  - 总 star：7257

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

轮换页是第 4 页，本页是各查询按总 star 排序后的第 16 到第 20 条。推送窗口是 2026-12-22 及之后，和 2026-12-25 那次第 4 页用的 2026-12-18 不是同一批候选。

### 嵌入式 Embedded

- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)
  - 说明：给开源的小智 ESP32 语音硬件准备一套可自己部署的后端，让设备不必绑在别人已经搭好的服务上。搜索描述写的就是为 xiaozhi-esp32 提供后端、帮助快速搭建 ESP32 设备控制服务器。README 写按小智通信协议用 Python、Java、Vue 实现，支持 MQTT+UDP、Websocket、MCP 接入点、声纹识别和知识库；并写需要配合 ESP32 硬件。许可证徽章是 MIT。话题含 `esp32`，描述也含 `esp32`。话题里的 mcp 不是本次关键词。部署步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：11741
- [francescopace/espectre](https://github.com/francescopace/espectre)
  - 说明：把一块 ESP32 变成只在本地判断有没有人走动的传感器，依据是人走动时 Wi-Fi 信道状态信息会变，不必再加摄像头、麦克风或雷达。搜索描述写的是 ESP32 上的 Wi-Fi 运动感知平台，带 C++ SDK、ESPHome、原生和 Matter 前端。README 写支持 ESP32-C6、ESP32-C5、ESP32-C3、ESP32-S3、ESP32-S2 和经典 ESP32，网络是 2.4 GHz 的 Wi-Fi 4。它写明检测的是无线电环境变化，不识别人、不数人数、也不证明房间是空的。Matter 一节写配对和占用更新在 Google Home、Apple Home 和 Home Assistant 上试过，Amazon Alexa 和 Samsung SmartThings 还没测。许可证写一方代码是 GPLv3，闭源固件可以另谈商业许可，但 ESPHome 前端仍只按 GPLv3。话题含 `embedded`，描述里有 `esp32`。话题 `esp-32` 中间有连字符，不等于 `esp32`，不另计。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：10097
- [platformio/platformio-core](https://github.com/platformio/platformio-core)
  - 说明：给嵌入式固件一套跨平台的构建、调试和库管理入口，让同一套工程不必为每一种单片机再手写一套工具链脚本。搜索描述是 “Your Gateway to Embedded Software Development Excellence”。README 写许可证是 Apache 2.0，并写遥测默认打开。话题含 `embedded`、`esp32`、`firmware`、`risc-v`；`zephyr-rtos` 按词边界计入 `zephyr`，也计入 `rtos`。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9745
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader)
  - 说明：给几款墨水屏阅读器换上一套可改的开源固件，用来读 EPUB、做划线和词典查询，而不被原厂功能表卡住。搜索描述是 “Open-source e-reader firmware”。README 写目前跑在基于 ESP32-C3 的 Xteink X4 和 X3、基于 ESP32-S3 的 X4Pro、X4Classic、Seeed reTerminal Sticky、M5PaperMono、Metalio E-Ink 4、EEGOREAD A4、Boox Picco 和 Waveshare ESP32-S3-ePaper-3.97，以及基于 ESP32-C61 的 OnePage Reader。阅读引擎写了 EPUB 2/3，界面语言写了 34 种。话题含 `esp32` 与 `firmware`。安装步骤不写入正文。部分设备的解锁步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9451
- [meshtastic/firmware](https://github.com/meshtastic/firmware)
  - 说明：给 Meshtastic 设备提供官方固件，让一块带 LoRa 的板子在没有互联网和蜂窝网的地方组成网状网络，用来发短信、位置和遥测。搜索描述是 “The official firmware for Meshtastic, an open-source, off-grid mesh communication system.” README 写这是官方设备固件，支持 ESP32、nRF52、RP2040/RP2350 和基于 Linux 的设备。话题含 `esp32` 与 `stm32`，仓库名含 `firmware`。构建和烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：8799
- [Sguan-ZhouQing/SguanFOC_Library](https://github.com/Sguan-ZhouQing/SguanFOC_Library) — 见下方「自动控制」完整条目。话题含 embedded 与 mcu，此处不展开。领域：嵌入式 Embedded。总 star：1295。这条来自自动控制常青检索，不在嵌入式本查询本页。

### AI

- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
  - 说明：在终端里跑一个开源的 Gemini 代理，让已经有企业许可的团队直接在命令行里改代码、查仓库，而不必另开一套网页工作台。搜索描述是 “An open-source AI agent that brings the power of Gemini directly into your terminal.” README 页首写：这个仓库面向 Gemini Code Assist Standard / Enterprise 以及 Google Cloud 上的 Code Assist for GitHub；免费个人入口和 Google AI Pro / Ultra 已在 2026-06-18 转到 Antigravity CLI；并写它没有按 Gemini 4 系列调过，也不适合拿来给模型打基准分。许可证写 Apache 2.0。话题含 `ai-agents`。安装命令不写入正文。
  - 领域：AI
  - 总 star：110360
- [pytorch/pytorch](https://github.com/pytorch/pytorch)
  - 说明：给 Python 一套能在 GPU 上算张量、又能按计算磁带反传梯度的库，让研究和训练不必从自动求导写起。搜索描述是 “Tensors and Dynamic neural networks in Python with strong GPU acceleration”。README 把这两件事写成包的两项高层能力，许可证写成 BSD 风格。靠仓库名里的 `pytorch` 计入。话题里没有 `llm`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：106529
- [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)
  - 说明：在本机开一个模型网关，让多个编程工具共用同一套免费渠道、已有账号或自己的 API Key，而不必每个工具各配一遍。搜索描述写安装即可免费使用若干前沿模型，并写复用各家客户端登录态。README 标题是 Our Free Model，写免费车道和 Kilo 免费池无需账号或 Key，并写免费不等于无限、也不等于私有，上游可能限流、收费或下线。许可证徽章是 MIT，状态徽章是 beta。话题含 `llm` 与 `ai-agents`。搜索描述里的 170+ 和「完全免费不限量」以 README 的渠道说明和网络与隐私一节为准，不把搜索描述里的句子改写成实测。安装命令和账号接入步骤不写入正文。
  - 领域：AI
  - 总 star：102655
- [vllm-project/vllm](https://github.com/vllm-project/vllm)
  - 说明：把大模型推理做成可以持续接请求的服务，用分页去管注意力的键值缓存，免得每来一个请求就整段预留显存。搜索描述是 “A high-throughput and memory-efficient inference and serving engine for LLMs”。README 写 PagedAttention、连续批处理，并写支持 200 种以上的模型结构，贡献者超过 2000 人。论文链接是 arXiv 2309.06180。名称 `vllm` 里 `llm` 前面还有字母，描述里的 LLMs 后面还有 s，都不等于 `llm`；计入靠话题 `llm`、`pytorch` 与 `transformer`。安装命令不写入正文。
  - 领域：AI
  - 总 star：99781
- [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)
  - 说明：让编程代理按一条制作流水线把一句普通话做成完整视频，从脚本、素材到配音和成片，而不是只吐回一段单独的镜头。搜索描述写的是从脚本、动画、配音、剪辑到成片。本次搜索描述没有写流水线条数。README 写 10 条以上制作流水线，流水线表有 11 行，许可证徽章是 AGPLv3。话题里的 `stable-diffusion` 按词边界计入 `diffusion`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：91658
- [w1213ph/virtuoso-circuit-skills](https://github.com/w1213ph/virtuoso-circuit-skills) — 见下方「功率器件」完整条目。话题含 ai-agents，此处不展开。领域：AI。总 star：8。这条来自功率器件常青检索，不在 AI 本查询本页。

### 功率器件 Power Devices

- [w1213ph/virtuoso-circuit-skills](https://github.com/w1213ph/virtuoso-circuit-skills)
  - 说明：给 Cadence Virtuoso 里的模拟和混合信号设计准备一套代理技能，从指标或论文出发选拓扑、按 PDK 给器件定尺寸，并留下可改的原理图和测试台，而不必每次从空白原理图开始。搜索描述写的就是用 AI 代理在 Virtuoso 里做这类芯片，描述里有 MOSFET。README 写当前流程覆盖原理图和版图前验证；OTA 一例写用了 8688 个仿真工作点给八个候选定尺寸，最低功耗那一档的最小带载增益是 81.97 dB。这些是 README 的数字，不是本次实测。许可证写 GPL-3.0。描述里的 `mosfet` 计入功率器件，所以完整条目放在这里；话题含 `ai-agents`，AI 一节一行带过。连接 Virtuoso 的步骤不写入正文。
  - 领域：功率器件 Power Devices
  - 总 star：8

### 电力电子电源 Power Supply

本页没有可写入正文的仓库。返回的 5 条里，没有以电力电子为归类的完整条目。

### 自动控制 Control

- [NVIDIA-ISAAC-ROS/isaac_ros_visual_slam](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam)
  - 说明：给 ROS 2 机器人一套用立体相机、可选再加惯性测量单元的视觉定位与建图，在没有卫星定位的室内也能估出相对起点的运动。搜索描述是 “Visual SLAM/odometry package based on NVIDIA-accelerated cuVSLAM”。README 写它用一块或多块立体相机，并可选用 IMU，给地面机器人和无人机提供里程计。KITTI 表写在 Jetson AGX Xavier 上运行时间 0.007 秒、平移误差 0.94%、旋转误差 0.0019 deg/m。页尾写 2026-12-18 为 Isaac ROS 5.2.0 做了兼容和集成更新。这些是 README 的数字，不是本次实测。描述里的 cuVSLAM 不等于 `slam`，计入靠话题 `ros2` 与 `slam`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1519
- [amap-cvlab/ABot-Recon](https://github.com/amap-cvlab/ABot-Recon)
  - 说明：只用一段视频做长时间的三维重建，每一步只保留前面 11 帧的局部上下文，再把相邻位姿串成全局轨迹和点云，而不把整段历史都留在模型状态里。搜索描述是 “Streaming 3D reconstruction from only video input: Revisiting Local Context for Long-Horizon Streaming 3D Reconstruction”。README 写 Oxford Spires 上相机位姿 ATE 是 4.35 m、RPE-R 是 0.12°，设定是只用流式模型、没有回环；KITTI-02 上在 H100、504×280 输入时是 24.45 FPS、6.71 GiB。新闻写 2026-12-25 起默认打开 CUDA Graph 和异步 CPU 卸载，并写 A100 上 31 FPS、H100 上 52 FPS。这些是 README 的数字，不是本次实测。许可证徽章是 Apache-2.0。话题含 `slam`。安装命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：1467
- [MyoHub/myosuite](https://github.com/MyoHub/myosuite)
  - 说明：给肌肉骨骼模型准备一套 MuJoCo 环境和任务，让生物力学、神经科学和康复研究能在同一套接口上训练控制策略，而不必各自从肌肉模型写起。搜索描述写的就是这些环境和任务，并写用 MuJoCo 仿真、包在 OpenAI gym API 里。README 写 MyoSuite 3 可以在一块 GPU 上并行开几千个环境，同一 `env_id` 能走 CPU 的 Gymnasium、mjlab 的 GPU 训练，以及仍属实验的 MJX 路径；并写 2.x 及更早的策略可能需要重训。话题含 `motor-control`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1342
- [Sguan-ZhouQing/SguanFOC_Library](https://github.com/Sguan-ZhouQing/SguanFOC_Library)
  - 说明：给有传感器或无传感器的永磁同步电机一套纯 C 的磁场定向控制库，把电机参数、硬件接口、控制链路和算法拆成积木，换电机或换数值格式时改配置即可。搜索描述写的就是有/无传感器 PMSM 的 FOC，以及位置环、速度环、电流环和面向嵌入式的 PID、LADRC。README 标题是 SguanFOC v4，写四层解耦，一行宏决定 1 路还是 6 路电机，另一行宏切换 float、double、Q15 或 Q31；并写电流环、速度环、位置环、SMO/HFI 无感、LADRC、SMC、RLS 辨识等常用链路已在实物上跑过。v4 许可证写 Apache-2.0，v3 保持 MIT。这些是 README 的说法，不是本次实测。话题含 `foc`、`motor-control` 与 `pid`，所以完整条目放在自动控制；话题含 `embedded` 与 `mcu`，嵌入式一节一行带过。移植和接线步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1295

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 SguanFOC（自动控制完整，嵌入式常青一行）、virtuoso-circuit-skills（功率器件完整，AI 常青一行）。同一领域不再写第二行。`jonathanmuller/NoModem` 只出现在嵌入式新项目，不在本次常青第 4 页。`Panniantong/Agent-Reach` 出现在今日热度页：热度页没有 topics，未计入领域命中。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200，文件名都是 `README.md`：`opendatalab/MinerU`、`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`Het-Bhavsar/loop0`、`Craftloophill/3df-zephyr`、`Agarwal60/stm32cubeide`、`wrong-nebula/sculta`、`ACE-Music/ACE-Music-V1-Flash`、`future-agi/omega`、`Manas-H13/SIC-Ecommerce-MVK`、`MMNT-ai/CMOS-Analog-Design-Cadence`、`MONader30NK/SICXE_OnePass_Assembler`、`linhhidayat/zed-rules`、`vinodsite8596/melodics-ultimate`、`xinnan-tech/xiaozhi-esp32-server`、`francescopace/espectre`、`platformio/platformio-core`、`crosspoint-reader/crosspoint-reader`、`meshtastic/firmware`、`google-gemini/gemini-cli`、`pytorch/pytorch`、`Ebony-Vinyl/dsh-our-free-model`、`vllm-project/vllm`、`OpenMontageInc/OpenMontage`、`w1213ph/virtuoso-circuit-skills`、`Vincentqyw/cv-arxiv-daily`、`NVIDIA-ISAAC-ROS/isaac_ros_visual_slam`、`amap-cvlab/ABot-Recon`、`MyoHub/myosuite`、`Sguan-ZhouQing/SguanFOC_Library`。另八十七次仓库 API 读取全部 HTTP 200：`Panniantong/Agent-Reach`、`Thysrael/Horizon`、`HeyPuter/everything`、`0x0funky/agent-sprite-forge`、`sergebulaev/linkedin-skills`、`google/or-tools`、`google-gemini/demolab`、`openai/whisper`、`yushui2022/Moltskin-Browser`、`NVIDIA/warp`、`agegr/pi-web`、`lusor-ai/lusor`、`opendatalab/MinerU`、`future-agi/future-agi`、`alibaba/open-code-review`、`BerriAI/litellm`、`earendil-works/pi`、`boraiks/circuitplan.com`、`HeroesLament/newmodem`、`TKasperczyk/jarvis-arc`、`cyyself/freeEUICC-HW`、`chukwudiwhite/platformio`、`Robbyant/lingbot-map-v2`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`clipy-recorder/clipy`、`flipperdevices/flipperzero-firmware`、`justcallmekoko/ESP32Marauder`、`makerspet/oomwoo`、`esphome/esphome`、`browser-use/browser-use`、`thedotmack/claude-mem`、`rasbt/LLMs-from-scratch`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`AndyShaman/BYDMate`、`davidrapan/ha-solarman`、`MRPT/mrpt`、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`、`google-deepmind/mujoco_mpc`、`fl4p/batmon-ha`、`xinnan-tech/xiaozhi-esp32-server`、`ruvnet/RuView`、`francescopace/espectre`、`platformio/platformio-core`、`crosspoint-reader/crosspoint-reader`、`meshtastic/firmware`、`google-gemini/gemini-cli`、`pytorch/pytorch`、`Ebony-Vinyl/dsh-our-free-model`、`vllm-project/vllm`、`OpenMontageInc/OpenMontage`、`SubhashUFlorida/SiC-MLIP`、`NVIDIA-ISAAC-ROS/isaac_ros_visual_slam`、`pypose/pypose`、`nvidia-isaac/cuVSLAM`、`DietrichGebert/ponytail`、`syssi/esphome-jk-bms`、`source-academy/sicp`、`OpenVVVF/Hardware`、`epilys/sic`、`microsoft/Sico`、`libsidplayfp/libresidfp`、`MyWebIntelligence/My-Web-Intelligence-v2`、`SicuWave/SicuSDK`、`shx2005/sichuan-university-cv-template`、`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`Het-Bhavsar/loop0`、`wrong-nebula/sculta`、`ACE-Music/ACE-Music-V1-Flash`、`future-agi/omega`、`MMNT-ai/CMOS-Analog-Design-Cadence`、`Manas-H13/SIC-Ecommerce-MVK`、`MONader30NK/SICXE_OnePass_Assembler`、`Craftloophill/3df-zephyr`、`Agarwal60/stm32cubeide`、`Sguan-ZhouQing/SguanFOC_Library`、`w1213ph/virtuoso-circuit-skills`、`amap-cvlab/ABot-Recon`、`MyoHub/myosuite`、`Vincentqyw/cv-arxiv-daily`、`3dcitydb/3dcitydb`、`dcnetio/web-dc-api`、`Samarth030312/arduino-water-level-control-lab`、`nhivp/Awesome-Embedded`、`thisnick/agent-wechat`、`BitterSecurity/Decepticon`。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`loop0`、`MinerU`、`sculta`、`ACE-Music`、`omega`、`CMOS-Analog-Design-Cadence`、`xiaozhi-esp32-server`、`espectre`、`platformio-core`、`crosspoint-reader`、`meshtastic/firmware`、`gemini-cli`、`pytorch`、`dsh-our-free-model`、`vllm`、`OpenMontage`、`virtuoso-circuit-skills`、`isaac_ros_visual_slam`、`ABot-Recon`、`myosuite`、`SguanFOC` 的安装、烧录、装配、配网或运行步骤未写入正文。`crosspoint-reader` 的设备解锁步骤未写入正文。`SicuWave/SicuSDK`、`shx2005/sichuan-university-cv-template`、`sai2fast/zword`、`yetone/alma`、`LumiMod/Luminol`、`Phamjie/klanghelm-dc1a`、`Oleg-walker/cherry-audio-dco-106`、`proxy-client-server/klanghelm-dc8c-3`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`3dcitydb/3dcitydb`、`dcnetio/web-dc-api`、`Patchsite8/klevgrand-slammer`、`nicholaslocascio/glassvoice`、`Sixxxb/Afterfield`、`ducroo/SICTIC-AI`、`linuxserver/docker-sickgear`、`ufoptg/MuSicX`、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills` 未读取 README，按搜索描述和名称词边界判断。`Luminol` 的解锁步骤未写入正文。`zword` 的逆向步骤未写入正文。`Decepticon` 的手法未写入正文。`Moltskin-Browser` 的检测规避做法未写入正文。`Agent-Reach` 的采集步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 11 条，规则命中 1 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 11 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 11 条，仓库集合和顺序相同，总 star 和 stars today 全部不变。正文用第一次解析的数字。今日页面本身有 11 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`Panniantong/Agent-Reach`（128579，2228；给代理读和搜索若干网站。页面没有 topics，描述里的 “AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`。采集步骤不写入正文）、`Thysrael/Horizon`（22616，1851；新闻雷达，描述里的 AI 是弱词）、`BitterSecurity/Decepticon`（28147，1547；红队用的自主代理。手法不写入正文）、`0x0funky/agent-sprite-forge`（10662，1490；把请求做成二维游戏素材的代理技能。“Agent skills” 不等于 `ai-agents`）、`lusor-ai/lusor`（2568，922；把代理部署到云上的真机，描述没有领域关键词）、`sergebulaev/linkedin-skills`（8899，911；LinkedIn 写作技能，没有领域关键词）、`thisnick/agent-wechat`（3462，873；开源微信客户端，描述里的 AI agents 是空格写法）、`NVIDIA/warp`（8671，680；GPU 仿真与机器学习框架，没有领域关键词）、`google/or-tools`（16511，604；运筹优化工具，没有领域关键词）、`yushui2022/Moltskin-Browser`（1670，532；指纹浏览器，描述里的 AI agents 是空格写法。检测规避做法不写入正文）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。昨日热度里的 `opendatalab/MinerU` 今日仍在页上。昨日 Trending 总 star 是 87129，今日是 88277。这是两次页面上的总 star，24 小时新增只采用今日页面的 stars today。昨日未命中列表里的 `HeyPuter/everything`、`google-gemini/demolab`、`openai/whisper`、`agegr/pi-web` 这次不在这 11 条里。仓库 API 的 `stargazers_count` 分别是 16075、11664、116686、9720。`future-agi/future-agi`、`alibaba/open-code-review`、`BerriAI/litellm`、`earendil-works/pi` 这次也不在热度页上。仓库 API 的 `stargazers_count` 分别是 7391、62260、66310、130253。

### B. 领域新项目（`created:>=2026-11-29 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-29 stars:>2`。HTTP 200。`total_count=542`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `3df-zephyr` 和 `stm32cubeide` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（12232）、`whstudio123/ChipCell`（1298）、`Het-Bhavsar/loop0`（720）。窗口起点从 2026-11-28 移到 2026-11-29。昨日这几条里，NoModem、ChipCell、loop0 的 `created_at` 都不早于 2026-11-29，仍在结果里。昨日搜索总 star 是 NoModem 12074、ChipCell 1279、loop0 642。今日是 12232、1298、720。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`boraiks/circuitplan.com` 的 `created_at` 是 `2026-12-02T18:56:07Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 439。`HeroesLament/newmodem` 的 `created_at` 是 `2026-12-20T21:00:27Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 574。两处来源不同，不把差值写成今日新增，也不猜它们现在的搜索总 star。`TKasperczyk/jarvis-arc` 的 `created_at` 是 `2026-12-16T17:27:52Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 314。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 306，昨日仓库 API 是 303，两处都是仓库 API，不把差值写成今日新增，也不猜它现在的搜索总 star。`chukwudiwhite/platformio` 昨日不在返回的 5 条里，本次也不在。仓库 API 的 `stargazers_count` 是 651。
  - 人工剔除：`Craftloophill/3df-zephyr`（总 star 671；话题含 `zephyr`，描述也含 `zephyr`）。搜索描述是 Windows 上把三维模型转成可打印格式的应用。README 标题是 3df Zephyr，写的是 3Dflow 的网格修补、掏空和导出，页首类型徽章是 Reference。全文没有 Zephyr RTOS。话题里同时堆了 `photogrammetry`、`3df-zephyr-cfd`、`windows`。话题和描述里的 `zephyr` 是三维软件名，不是实时操作系统。正文不收。`created_at` 为 `2026-12-13T02:54:55Z`。昨日搜索总 star 是 630，本次是 671。两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`Agarwal60/stm32cubeide`（总 star 657；话题含 `embedded` 与 `stm32`，描述含 `stm32`）。搜索描述是在 Windows IDE 里配置和调试 STM32 固件。README 标题是 Stm32cubeide - STM32 Firmware IDE and Debugger on Windows 10/11，页首类型徽章是 Reference，正文是 Windows 上的用法说明，并写软件由 STMicroelectronics 按其许可条款分发。这不是意法半导体的官方代码仓库。正文不收。`created_at` 为 `2026-12-13T14:08:49Z`。昨日搜索总 star 是 624，本次是 657。两处都是搜索总 star，没有 24 小时字段。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-29 stars:>2`。HTTP 200。`total_count=3394`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（41192）、`ACE-Music/ACE-Music-V1-Flash`（8497）、`future-agi/omega`（7257）。昨日搜索总 star 是 sculta 40349、ACE-Music 8365、omega 6765。今日是 41192、8497、7257。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`alesha-pro/llm.asm` 的 `created_at` 是 `2026-11-25T07:28:51Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 9808，话题仍含 `llm` 与 `transformer`。`nexu-io/opengame` 的 `created_at` 是 `2026-11-25T10:35:45Z`，同样早于本次窗口。仓库 API 的 `stargazers_count` 是 7962。`clipy-recorder/clipy` 的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 6372。`Robbyant/lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次窗口起点。仓库 API 的 `stargazers_count` 是 846，话题仍含 `computer-vision` 与 `slam`。`sculta` 的搜索描述仍写 1.2 MB；README 这次写本机各不到 9 MB、WASM 3 MB，许可证徽章是 MIT。
  - 未命中：`yetone/alma`（总 star 7660；描述是 “AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android”。“AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。`sai2fast/zword`（总 star 7115；描述是 “The reverse engineering engine built for AI agents”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。逆向步骤不写入正文。昨日搜索总 star 是 alma 6851、zword 6897。今日是 7660、7115。这是两次搜索的总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-29 stars:>2`。HTTP 200。`total_count=6`，返回 5，规则保留 3，未命中 2。剩余配额 25。`total_count=6`，第 6 条未返回，不猜测。规则留下的 `SIC-Ecommerce-MVK` 和 `SICXE_OnePass_Assembler` 经人工剔除后，正文保留 `MMNT-ai/CMOS-Analog-Design-Cadence`（4）。按总 star，本页顺序是 `SicuWave/SicuSDK`（6）、`Manas-H13/SIC-Ecommerce-MVK`（4）、`MMNT-ai/CMOS-Analog-Design-Cadence`（4）、`MONader30NK/SICXE_OnePass_Assembler`（3）、`shx2005/sichuan-university-cv-template`（3）。两条 4 星和两条 3 星各自星数相同，脚本把命中和未命中拆开保存，同星条目的接口先后没有完整保留，未补查。昨日 `total_count` 是 6，本次仍是 6。SicuSDK、SIC-Ecommerce-MVK、CMOS、SICXE 两处都是搜索总 star，没有 24 小时字段。昨日搜索总 star 是 CMOS 4，本次仍是 4。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`MONader30NK/SICXE_OnePass_Assembler`（总 star 3；描述命中 `sic`）。搜索描述是 “One-pass SIC/XE assembler in Python”。README 标题是 One-Pass SIC/XE Assembler，写的是教学用 SIC/XE 机器的一遍汇编器，不是碳化硅器件。描述里的 `SIC/XE` 按词边界撞上 `sic`。正文不收。`created_at` 为 `2026-12-07T20:16:06Z`。话题含 `sicxe`，`sicxe` 不等于 `sic`，命中来自描述而不是这个话题。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sichuan-university-cv-template`（3；名称 `sichuan` 里 sic 后面还有字母，不等于 `sic`。搜索描述是四川大学中文简历模板，与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-29 stars:>2`。HTTP 200。`total_count=115`，返回 5，规则保留 0，未命中 4，另有 1 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `Phamjie/klanghelm-dc1a`（472）、`proxy-client-server/klanghelm-dc8c-3`（472）、`Oleg-walker/cherry-audio-dco-106`（463）、`LumiMod/Luminol`（420）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（175）。两条 472 星的先后按接口返回记录。窗口起点从 2026-11-28 移到 2026-11-29。昨日搜索总 star 是 klanghelm-dc1a 440、cherry-audio-dco-106 436、klanghelm-dc8c-3 435、Luminol 417、lumix 173。今日是 472、472、463、420、175。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`klanghelm-dc1a`（472）是压缩效果器的模型，名称里的 dc 不等于 `dc-dc`。`klanghelm-dc8c-3`（472）是压缩效果器，名称里的 dc 不等于 `dc-dc`。`cherry-audio-dco-106`（463）是合成器仿真，名称里的 dco 不等于 `dc-dc`。`LumiMod/Luminol`（420）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。解锁步骤不写入正文。`Lucas-Qh-Lai/lumix-s5-all-in-one`（175；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-29 stars:>2`。HTTP 200。`total_count=94`，返回 5，规则保留 2，未命中 3。剩余配额 21。规则留下的 `zed-rules` 和 `melodics-ultimate` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `Patchsite8/klevgrand-slammer`（659）、`linhhidayat/zed-rules`（470）、`vinodsite8596/melodics-ultimate`（428）、`nicholaslocascio/glassvoice`（88）、`Sixxxb/Afterfield`（73）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-28 移到 2026-11-29。昨日 `total_count` 是 93。昨日搜索总 star 是 klevgrand-slammer 626、zed-rules 435、melodics-ultimate 387、glassvoice 76、Afterfield 68。今日是 659、470、428、88、73。这是两次搜索的总 star，没有 24 小时字段。`Robbyant/lingbot-map-v2` 的 `created_at` 是 `2026-11-26T10:17:03Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 846。
  - 人工剔除：`linhhidayat/zed-rules`（总 star 470；话题含 `slam`）。搜索描述是 “Validates and applies business rule policies to datasets and workflows using Zed Rules.” README 标题是 Zed Rules - Business Rule Validation Engine on Windows 10/11，写的是业务规则校验，页首类型徽章是 Reference。全文没有定位建图，也没有 Stereolabs 的 ZED 相机。话题里同时堆了 `point-cloud`、`stereolabs`、`zed-camera`、`cursor`，和正文对不上。话题里的 `slam` 是话题堆砌。正文不收。`created_at` 为 `2026-12-22T23:44:11Z`。昨日搜索总 star 是 435，本次是 470。两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 428；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 387，本次是 428。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 659；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`nicholaslocascio/glassvoice`（总 star 88；名称没有 `slam`。搜索描述写的是由肌肉和神经网络控制的三维声道模型，“motor network” 不等于 `motor-control`）。`Sixxxb/Afterfield`（总 star 73；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-22 stars:>3`，`sort=stars`，`per_page=5`，`page=4`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-22 stars:>3`。HTTP 200。`total_count=1637`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=4`、`per_page=5`，本页是总结果里按总 star 排序后的第 16 到第 20 条。本查询正文：`xinnan-tech/xiaozhi-esp32-server`（11741）、`francescopace/espectre`（10097）、`platformio/platformio-core`（9745）、`crosspoint-reader/crosspoint-reader`（9451）、`meshtastic/firmware`（8799）。上次第 4 页写在 2026-12-25 的报告里，当时推送窗口是 `pushed:>=2026-12-18`，正文是 NoModem 11312、espectre 10057、platformio-core 9729、crosspoint-reader 9387。espectre、platformio-core、crosspoint-reader 两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`jonathanmuller/NoModem` 这次不在返回的 5 条里。搜索总 star 是 12232，高于本页最高 11741，所以不在第 16 到第 20 条里。`meshtastic/firmware` 重新进入本页。2026-12-21 第 4 页的搜索总 star 是 8765，本次是 8799。`xiaozhi-esp32-server` 新进入本页。昨日报告写它的仓库 API 星数是 11725，低于当时第 3 页最低 12074；本次搜索总 star 是 11741。两处来源不同，不把差值写成今日新增。`platformio` 的话题 `zephyr-rtos` 按词边界计入 zephyr。`flipperdevices/flipperzero-firmware` 的仓库 API `pushed_at` 是 `2026-12-24T20:14:59Z`，满足本次窗口；`stargazers_count` 是 17285，高于本页最高搜索总 star 11741，所以不在第 16 到第 20 条里。`ruvnet/RuView` 的仓库 API `pushed_at` 是 `2026-12-28T19:14:44Z`，满足本次窗口；`stargazers_count` 是 110710，同样高于本页最高。`nhivp/Awesome-Embedded` 的仓库 API `pushed_at` 是 `2026-12-19T02:50:04Z`，早于本次 `pushed:>=2026-12-22`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 9470。另有 1 条一行来自自动控制常青：`Sguan-ZhouQing/SguanFOC_Library`（1295，话题含 embedded 与 mcu）。它不在本查询本页。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-22 stars:>3`。HTTP 200。`total_count=11706`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 26。正文保留 `google-gemini/gemini-cli`（110360）、`pytorch/pytorch`（106529）、`Ebony-Vinyl/dsh-our-free-model`（102655）、`vllm-project/vllm`（99781）、`OpenMontageInc/OpenMontage`（91658）。`page=4` 是总结果里的第 16 到第 20 条。`gemini-cli` 靠话题 `ai-agents`。`pytorch` 靠仓库名。`dsh-our-free-model` 靠话题 `llm` 与 `ai-agents`。`vllm` 的名称不等于 `llm`，描述里的 LLMs 也不等于 `llm`，靠话题 `llm`、`pytorch` 与 `transformer`。`OpenMontage` 靠话题 `stable-diffusion`。上次第 4 页（2026-12-25，推送窗口 `pushed:>=2026-12-18`）的正文是 pytorch 106326、dsh-our-free-model 101580、vllm 99539、OpenMontage 90871。pytorch、dsh、vllm、OpenMontage 两处都是总 star，没有 24 小时字段。`gemini-cli` 重新进入本页。2026-12-21 第 4 页的搜索总 star 是 110141，本次是 110360。`DietrichGebert/ponytail` 的仓库 API `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次 `pushed:>=2026-12-22`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 221168，话题仍含 `llm` 与 `ai-agents`。`rasbt/LLMs-from-scratch` 的仓库 API `pushed_at` 是 `2026-12-28T19:08:35Z`，满足本次窗口；`stargazers_count` 是 110674，高于本页最高搜索总 star 110360，所以不在第 16 到第 20 条里。另有 1 条一行来自功率器件常青：`w1213ph/virtuoso-circuit-skills`（8，话题含 ai-agents）。它不在本查询本页。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-22 stars:>3`。HTTP 200。`total_count=33`，返回 5，规则保留 1，未命中 3，排除清单 1。剩余配额 24。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条，不是失败。本页完整条目是 `w1213ph/virtuoso-circuit-skills`（8）。按总 star，本页顺序是 `ducroo/SICTIC-AI`（14）、`linuxserver/docker-sickgear`（12）、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（12）、`ufoptg/MuSicX`（10）、`w1213ph/virtuoso-circuit-skills`（8）。两条 12 星的接口先后没有完整保留，未补查。上次第 4 页（2026-12-25，推送窗口 `pushed:>=2026-12-18`）的完整条目是 `SiC-MLIP` 7，另有水位实验一行。`SubhashUFlorida/SiC-MLIP` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-24T23:14:59Z`，满足本次推送窗口；`stargazers_count` 是 7，低于本页最低搜索总 star 8，所以不在第 16 到第 20 条里。`Samarth030312/arduino-water-level-control-lab` 的仓库 API `pushed_at` 是 `2026-12-19T15:03:09Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 10。`source-academy/sicp` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-28T17:14:32Z`，满足本次推送窗口；`stargazers_count` 是 1026，高于本页最高搜索总 star 14。`OpenVVVF/Hardware` 的仓库 API `pushed_at` 是 `2026-12-24T00:09:36Z`，满足本次窗口；`stargazers_count` 是 31，同样高于本页最高。`epilys/sic` 的仓库 API `pushed_at` 是 `2026-12-28T06:36:53Z`，满足本次窗口；`stargazers_count` 是 29。`microsoft/Sico` 的仓库 API `pushed_at` 是 `2026-12-12T17:13:35Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 344。`virtuoso-circuit-skills` 新进入本页。它同时命中 AI，完整条目在这里。
  - 清单类排除：`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（总 star 12；仓库名含 awesome。脚本已标成清单类，正文不收。本次没有读取 README）。
  - 名称词边界未命中：`SICTIC-AI`（14；名称 `SICTIC` 里 sic 后面还有字母，不等于 `sic`。搜索描述是瑞士商业天使俱乐部 SICTIC 的 AI 引擎）、`docker-sickgear`（12；名称 `SickGear` 里 sic 后面还有字母。搜索描述为空）、`MuSicX`（10；名称 `MuSicX` 里 sic 前后都有字母。搜索描述是 YouTube Music 客户端）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-22 stars:>3`。HTTP 200。`total_count=451`，返回 5，规则保留 0，未命中 5。剩余配额 22。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条。正文无完整条目。按总 star，本查询本页顺序是 `3dcitydb/3dcitydb`（499）、`Phamjie/klanghelm-dc1a`（472）、`proxy-client-server/klanghelm-dc8c-3`（472）、`dcnetio/web-dc-api`（471）、`Oleg-walker/cherry-audio-dco-106`（463）。两条 472 星的先后按接口返回记录。上次第 4 页（2026-12-25）的完整条目也是空的，当时本页是 3dcitydb 497、web-dc-api 469、dcs-bios 446、DC-Gen 437、Luminol 396。3dcitydb、web-dc-api 两处都是总 star，没有 24 小时字段。`klanghelm-dc1a`、`klanghelm-dc8c-3`、`cherry-audio-dco-106` 新进入本页。`davidrapan/ha-solarman` 的仓库 API `pushed_at` 是 `2026-12-21T10:23:08Z`，早于本次 `pushed:>=2026-12-22`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 572。`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant` 的仓库 API `pushed_at` 是 `2026-12-28T16:58:30Z`，满足本次窗口；`stargazers_count` 是 747，高于本页最高搜索总 star 499，所以不在第 16 到第 20 条里。`AndyShaman/BYDMate` 的仓库 API `pushed_at` 是 `2026-12-28T16:39:01Z`，满足本次窗口；`stargazers_count` 是 625，同样高于本页最高。`syssi/esphome-jk-bms` 的仓库 API `pushed_at` 是 `2026-12-14T09:10:02Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 1083。`fl4p/batmon-ha` 的仓库 API `pushed_at` 是 `2026-12-27T09:00:38Z`，满足本次窗口；`stargazers_count` 是 540，高于本页最高。
  - 名称和搜索描述未命中电力电子：`3dcitydb`（499；名称里的 dc 不等于 `dc-dc`，描述是 CityGML 数据库）、`klanghelm-dc1a`（472；名称里的 dc 不等于 `dc-dc`，描述是压缩效果器）、`klanghelm-dc8c-3`（472；名称里的 dc 不等于 `dc-dc`，描述是压缩效果器）、`web-dc-api`（471；名称里的 dc 不等于 `dc-dc`，描述是去中心化 Web 开发 SDK）、`cherry-audio-dco-106`（463；名称里的 dco 不等于 `dc-dc`，描述是合成器仿真）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-22 stars:>3`。HTTP 200。`total_count=263`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `cv-arxiv-daily` 经人工剔除后，正文保留 `NVIDIA-ISAAC-ROS/isaac_ros_visual_slam`（1519）、`amap-cvlab/ABot-Recon`（1467）、`MyoHub/myosuite`（1342）、`Sguan-ZhouQing/SguanFOC_Library`（1295）。按总 star，本查询本页顺序是 cv-arxiv-daily、isaac_ros_visual_slam、ABot-Recon、myosuite、SguanFOC。`page=4` 是总结果里的第 16 到第 20 条。上次第 4 页（2026-12-25）的正文是 mujoco_mpc 1802、pypose 1630、isaac_ros_visual_slam 1516。`google-deepmind/mujoco_mpc` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-23T14:51:30Z`，满足本次推送窗口；`stargazers_count` 是 1801，高于本页最高搜索总 star 1526，所以不在第 16 到第 20 条里。`pypose/pypose` 的仓库 API `pushed_at` 是 `2026-12-18T16:11:31Z`，早于本次 `pushed:>=2026-12-22`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 1631。isaac_ros_visual_slam 2026-12-25 搜索总 star 是 1516，本次是 1519。两处都是总 star，没有 24 小时字段。`ABot-Recon`、`myosuite`、`SguanFOC` 新进入本页。`nvidia-isaac/cuVSLAM` 这次不在本页。仓库 API 的 `pushed_at` 是 `2026-12-23T22:40:37Z`，满足本次推送窗口；`stargazers_count` 是 1958，高于本页最高。名称 `cuVSLAM` 里 slam 前面还有字母，即使出现在本页也不按名称计入。`SguanFOC` 同时命中嵌入式，完整条目在这里。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Vincentqyw/cv-arxiv-daily`（总 star 1526；话题含 `slam`。搜索描述是用 GitHub Actions 每天自动更新计算机视觉论文。README 是按年份和关键词排列的论文归档，更新标记写 2026.12.28。这是每日论文清单，不是定位建图项目。正文不收）。
