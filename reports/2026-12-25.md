# GitHub 领域日报 · 2026-12-25

生成时间：2026-12-25 07:37（北京时间）。数据拉取开始于 2026-12-25 07:31:53（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-25（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-18 及之后有推送、总 star > 3。轮换页 `page = (当年第 359 天 mod 4) + 1 = 4`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 16 到第 20 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [alibaba/open-code-review](https://github.com/alibaba/open-code-review) 读 Git 差异，把改动交给可配置的大模型代理，生成能对到具体行的评审意见。领域：AI。总 star 60831，24 小时新增 star 440。它是今日热度里星数新增最高的领域命中。
2. [earendil-works/pi](https://github.com/earendil-works/pi) 是一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行。领域：AI。总 star 129377，24 小时新增 star 424。
3. [HeroesLament/newmodem](https://github.com/HeroesLament/newmodem) 用 Rust 把 ESP32-S3 做成一台 5G NR 手机，接在 NoModem 把板上 Wi-Fi 射频拿来当蜂窝电台的思路后面。领域：嵌入式 Embedded。总 star 377，没有 24 小时新增数据。它新进入嵌入式新项目前 5。README 写发射需要执照或屏蔽室。

今日热度页解析到 18 条，领域命中 3 条。页面上 24 小时新增最高的是 [stablyai/orca](https://github.com/stablyai/orca)，stars today 3015；描述是用自己的订阅跑一组机器人，没有领域关键词。其次是 [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)，stars today 1654；描述是桌面、浏览器和终端上的计算机使用代理，没有 `llm`，也不等于 `ai-agents`。新项目窗口起点从 2026-11-24 移到 2026-11-25，常青推送窗口从 2026-12-17 移到 2026-12-18，常青页从第 3 页换到第 4 页。[alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 的 `created_at` 是 `2026-11-25T07:28:51Z`，仍满足本次 `created:>=2026-11-25`。[nexu-io/opengame](https://github.com/nexu-io/opengame) 的 `created_at` 是 `2026-11-25T10:35:45Z`，也仍在窗口内。昨日嵌入式新项目里的 [TKasperczyk/jarvis-arc](https://github.com/TKasperczyk/jarvis-arc) 仍在窗口内，但不在本次返回的前 5。昨日搜索总 star 是 303。仓库 API 的 `stargazers_count` 是 309，两处来源不同，不把差值写成今日新增，也不猜它现在的搜索总 star。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 11025，今日是 11312。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 18 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 3 条。清单类排除 0 条。页面顺序不是严格按 stars today 降序，正文已重排。

### AI

- [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
  - 说明：读 Git 差异，把改动交给可配置的大模型代理，生成能对到具体行的评审意见，用来在合入前找出缺陷，而不只看表面 diff。搜索描述写的是确定性流水线加大模型代理、精确到行的评论。README 写它来自阿里巴巴内部的代码评审助手，`ocr scan` 还可以审没有有意义差异的整份文件。许可证写 Apache-2.0。页面没有 topics，靠描述里的 LLM 计入。安装和扫描命令不写入正文。
  - 领域：AI
  - 总 star：60831
  - 24 小时新增 star：440
- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行，让工作流去适应这个外壳，而不是反过来。搜索描述是 “AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI”。README 写它默认不带子代理和计划模式，需要 Node.js 22.19 或更新。页面没有 topics，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：129377
  - 24 小时新增 star：424
- [BerriAI/litellm](https://github.com/BerriAI/litellm)
  - 说明：给调用方一个统一的 OpenAI 格式入口，去接一百多家大模型服务，而不必为每一家各写一套 SDK、鉴权和报错处理。搜索描述是 “The fastest, litest AI Gateway”，并写可以按 OpenAI 或各家原生格式调用 100 多个 LLM 接口，带费用跟踪、护栏、负载均衡和日志。README 写它可以当 Python SDK 用，也可以把代理服务器部署成团队共用的网关；并写在每秒 1000 次请求时 P95 延迟是 8 毫秒。这些是 README 的说法，不是本次实测。页面没有 topics，靠描述里的 LLM 计入。安装和密钥配置不写入正文。
  - 领域：AI
  - 总 star：65771
  - 24 小时新增 star：80

嵌入式、功率器件、电力电子电源、自动控制在这 18 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的 UDP 和 TCP。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 写任意 ESP32-S3 都应能用，框架是 ESP-IDF 6.1.1；默认固件是只收的扫描器，构建会检查它不含发射代码。接入网络那一侧，README 写最近一轮 24 次里 24 次都用 SoftSIM 签入、拿到运营商地址，并做了 DNS、UDP 和 TCP；射频一侧始终是接到运营商核心网的实验室小区，不是公共基站。同一页写这些跑的是第一份公开版本，10 MHz 代码改过之后只在自己的测试小区、经电缆再跑过，普通小区上的新一轮还没做。同一页写 LTE 频率是许可频段，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试小区。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。完整条目也出现在下方嵌入式常青；两处总 star 都是 11312，常青节不写 24 小时新增。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：11312
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。README 把 NoModem 列为手机一侧的相关项目。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1165
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、108 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证写的是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：404
- [HeroesLament/newmodem](https://github.com/HeroesLament/newmodem)
  - 说明：用一份不依赖操作系统、运行时也不用堆和浮点的 Rust 程序，把 ESP32-S3 或一台电脑做成 5G NR 手机，从找小区、登记到发出数据包，而不必另加一块调制解调器芯片。搜索描述是 “Rust 5G NR phone (UE) for the ESP32-S3, an iteration on NoModem”。README 标题写的是 nrwave，并写它在仿真里、以及在带自己射频的 ESP32-S3 上隔空，都能对一个 OCUDU 小区完成登记和 ping，还能按小区的命令、根据自己的测量报告在两个小区之间切换。同一页写这是单独的 Rust 实现，和 NoModem、esp-sdr 不共享代码，只从它们那里了解过硬件事实；开发板是 Waveshare ESP32-S3 工业控制器，任何在 Wi-Fi 口接了天线的 ESP32-S3 都应能用。发射之前那一节写这是实验，在某个频段上发送需要执照或屏蔽室。这些是 README 的说法，不是本次实测。许可证写 MIT 或 Apache-2.0，可任选。话题为空，靠描述里的 `esp32` 计入。烧录、频点和接入步骤不写入正文。`created_at` 为 `2026-12-20T21:00:27Z`。
  - 领域：嵌入式 Embedded
  - 总 star：377
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：9492。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述仍为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题这次写本机命令行、大约 2.96 MB 的 WASM，以及四工具的 MCP 服务。对照表把本机体积写成大约 5.7–7.2 MB，把 WASM 写成 2.96 MB，并写对照的是 953 MB 的 Blender 5.3。同一张表里的冷启动、内存和通过率数字都是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。搜索描述里的 1.2 MB 和 README 这次写出的体积不一致，正文以 README 为准。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：37520
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行和 04 到 06 行的体积列这次不展开。许可证徽章是 MITNC-1.0。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：9492
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。配图替代文字写 2026 年 12 月 3 日 Artificial Analysis 人声榜上，托管的 ACE Music v1 排第一、Elo 1158。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：8015
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。页首另写托管工作室可以不装 Node.js；本地运行仍要求 Node.js 22.18 及以上。许可证徽章写 Apache 2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：7634
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：836。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：从连续进来的彩色图像里在线估计相机位姿和稠密几何，用来边走边建三维，并压低长轨迹上的漂移。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 写本仓库提供技术报告里的几何流式基座模型，不含 GCR，按因果在线流式训练。对照表写序列平均、按 Sim(3) 对齐的绝对轨迹误差：KITTI 上 V1 流式 24.07 米、2.0 在线流式 17.56 米；VBR 是 31.12 对 17.01；Oxford Spires 是 8.25 对 6.17。表注写这些数来自技术报告表 2，覆盖全部 11 条 KITTI、7 条 VBR 和 10 条 Oxford Spires 全时长轨迹。这些是 README 的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。推理命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：836

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 4 页，本页是各查询按总 star 排序后的第 16 到第 20 条。推送窗口是 2026-12-18 及之后，和 2026-12-21 那次第 4 页用的 2026-12-14 不是同一批候选。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.” README 写默认固件是只收的扫描器，发射默认关闭。话题为空，靠描述里的 `esp32` 计入。它也出现在领域新项目，那里写了创建时间和 README 限制；本节只写总 star。烧录、扫频和接入步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：11312
- [francescopace/espectre](https://github.com/francescopace/espectre)
  - 说明：把一块 ESP32 变成只在本地判断有没有人走动的传感器，依据是人走动时 Wi-Fi 信道状态信息会变，不必再加摄像头、麦克风或雷达。搜索描述写的是 ESP32 上的 Wi-Fi 运动感知平台，带 C++ SDK、ESPHome、原生和 Matter 前端。README 写支持 ESP32-C6、ESP32-C5、ESP32-C3、ESP32-S3、ESP32-S2 和经典 ESP32，网络是 2.4 GHz 的 Wi-Fi 4。它写明一块板覆盖一个区域，检测的是无线电环境变化，不识别人、不数人数、也不证明房间是空的。Matter 一节写配对和占用更新在 Google Home、Apple Home 和 Home Assistant 上试过，Amazon Alexa 和 Samsung SmartThings 还没测。许可证写一方代码是 GPLv3，闭源固件可以另谈商业许可，但 ESPHome 前端仍只按 GPLv3。话题含 `embedded`，描述里有 `esp32`。话题 `esp-32` 中间有连字符，不等于 `esp32`，不另计。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：10057
- [platformio/platformio-core](https://github.com/platformio/platformio-core)
  - 说明：给嵌入式固件一套跨平台的构建、调试和库管理入口，让同一套工程不必为每一种单片机再手写一套工具链脚本。搜索描述是 “Your Gateway to Embedded Software Development Excellence”。README 写许可证是 Apache 2.0，并写遥测默认打开。话题含 `embedded`、`esp32`、`firmware`、`risc-v`；`zephyr-rtos` 按词边界计入 `zephyr`，也计入 `rtos`。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9729
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader)
  - 说明：给几款墨水屏阅读器换上一套可改的开源固件，用来读 EPUB、做划线和词典查询，而不被原厂功能表卡住。搜索描述是 “Open-source e-reader firmware”。README 写目前跑在基于 ESP32-C3 的 Xteink X4 和 X3、基于 ESP32-S3 的 X4Pro、X4Classic、Seeed reTerminal Sticky、M5PaperMono、Metalio E-Ink 4、EEGOREAD A4、Boox Picco 和 Waveshare ESP32-S3-ePaper-3.97，以及基于 ESP32-C61 的 OnePage Reader。阅读引擎写了 EPUB 2/3，界面语言写了 34 种。话题含 `esp32` 与 `firmware`。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9387

### AI

- [pytorch/pytorch](https://github.com/pytorch/pytorch)
  - 说明：给 Python 一套能在 GPU 上算张量、又能按计算磁带反传梯度的库，让研究和训练不必从自动求导写起。搜索描述是 “Tensors and Dynamic neural networks in Python with strong GPU acceleration”。README 把这两件事写成包的两项高层能力，许可证写成 BSD 风格。靠仓库名里的 `pytorch` 计入。话题里没有 `llm`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：106326
- [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)
  - 说明：在本机开一个模型网关，让多个编程工具共用同一套免费渠道、已有账号或自己的 API Key，而不必每个工具各配一遍。搜索描述写安装即可免费使用若干前沿模型，并写复用各家客户端登录态。README 标题是 Our Free Model，写免费车道和 Kilo 免费池无需账号或 Key，并写免费不等于无限、也不等于私有，上游可能限流、收费或下线。许可证徽章是 MIT，状态徽章是 beta。话题含 `llm` 与 `ai-agents`。搜索描述里的 170+ 和「完全免费不限量」以 README 的渠道说明和网络与隐私一节为准，不把搜索描述里的句子改写成实测。安装命令和账号接入步骤不写入正文。
  - 领域：AI
  - 总 star：101580
- [vllm-project/vllm](https://github.com/vllm-project/vllm)
  - 说明：把大模型推理做成可以持续接请求的服务，用分页去管注意力的键值缓存，免得每来一个请求就整段预留显存。搜索描述是 “A high-throughput and memory-efficient inference and serving engine for LLMs”。README 写 PagedAttention、连续批处理，并写支持 200 种以上的模型结构，贡献者超过 2000 人。论文链接是 arXiv 2309.06180。名称 `vllm` 里 `llm` 前面还有字母，描述里的 LLMs 后面还有 s，都不等于 `llm`；计入靠话题 `llm`、`pytorch` 与 `transformer`。安装命令不写入正文。
  - 领域：AI
  - 总 star：99539
- [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)
  - 说明：让编程代理按一条制作流水线把一句普通话做成完整视频，从脚本、素材到配音和成片，而不是只吐回一段单独的镜头。搜索描述写的是从脚本、动画、配音、剪辑到成片。本次搜索描述没有写流水线条数。README 写 10 条以上制作流水线，流水线表有 11 行，许可证徽章是 AGPLv3。话题里的 `stable-diffusion` 按词边界计入 `diffusion`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：90871
- [pypose/pypose](https://github.com/pypose/pypose) — 见下方「自动控制」完整条目。话题含 pytorch，此处不展开。领域：AI。总 star：1630。这条来自自动控制常青检索，不在 AI 本查询本页。

### 功率器件 Power Devices

- [SubhashUFlorida/SiC-MLIP](https://github.com/SubhashUFlorida/SiC-MLIP)
  - 说明：给碳化硅准备一套机器学习原子间势，让分子动力学不必每次都回到第一性原理去算碳和硅之间的力。搜索描述是 “An ultra fast force field for silicon carbide”。README 写这是碳-硅体系的 UF3 机器学习势，势文件是 `CSi.uf3`，并写 UF3 已经接到官方 LAMMPS 里。仓库还写了训练脚本、模型文件，以及一块碳终止的 SiC-3C 表面的 VASP 弛豫。这些是 README 的说法，不是本次实测。话题为空，靠仓库名里的 `sic` 计入。训练和调用步骤不写入正文。
  - 领域：功率器件 Power Devices
  - 总 star：7
- [Samarth030312/arduino-water-level-control-lab](https://github.com/Samarth030312/arduino-water-level-control-lab) — 见下方「自动控制」完整条目。话题含 mosfet，此处不展开。领域：功率器件 Power Devices。总 star：9。这条在功率器件常青本页。

### 电力电子电源 Power Supply

本页没有可写入正文的仓库。返回的 5 条里，没有以电力电子为归类的完整条目。

### 自动控制 Control

- [google-deepmind/mujoco_mpc](https://github.com/google-deepmind/mujoco_mpc)
  - 说明：在 MuJoCo 里做实时预测控制，让人可以交互着编写并求解机器人任务，而不是只回放一段已经算好的轨迹。搜索描述是 “Real-time behaviour synthesis with MuJoCo, using Predictive Control”。README 写它由 Google DeepMind 开发，基于打靶的规划器里，要导数的方法包括 iLQG 和梯度下降，不要导数的方法包括 Predictive Sampling。论文预印本是 arXiv 2212.00541。许可证写 Apache 2.0。话题含 `mpc` 与 `motor-control`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1802
- [pypose/pypose](https://github.com/pypose/pypose)
  - 说明：在 PyTorch 上把深度感知和基于物理的优化接在一起，让机器人学习能用李群、卡尔曼滤波和调节器，而不必为每一种几何自己再包一层。搜索描述是 “A library for differentiable robotics on manifolds.”。README 写滤波器包括 EKF、UKF 和粒子滤波，并写了 LQR 和 IMU 预积分。话题含 `slam` 与 `kalman-filter`，所以完整条目放在自动控制；话题含 `pytorch`，AI 一节一行带过。话题里单独的 `control` 不等于 `control-systems`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1630
- [NVIDIA-ISAAC-ROS/isaac_ros_visual_slam](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam)
  - 说明：给 ROS 2 机器人一套用立体相机、可选再加惯性测量单元的视觉定位与建图，在没有卫星定位的室内也能估出相对起点的运动。搜索描述是 “Visual SLAM/odometry package based on NVIDIA-accelerated cuVSLAM”。README 写它用一块或多块立体相机，并可选用 IMU，给地面机器人和无人机提供里程计；特征不够时改用 IMU 做视觉惯性里程计，并在再次看到同一区域时做回环。KITTI 表写在 Jetson AGX Xavier 上运行时间 0.007 秒、平移误差 0.94%、旋转误差 0.0019 deg/m。页尾写 2026-12-18 为 Isaac ROS 5.2.0 做了兼容和集成更新。这些是 README 的数字，不是本次实测。描述里的 cuVSLAM 不等于 `slam`，计入靠话题 `ros2` 与 `slam`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1516
- [Samarth030312/arduino-water-level-control-lab](https://github.com/Samarth030312/arduino-water-level-control-lab)
  - 说明：用 Arduino 给一只水箱做开关控制和比例积分控制，让水泵按液位开关，并在溢流、干转和传感器失效时停下来。搜索描述写的是超声波液位、固态继电器或 MOSFET 驱动的直流泵，以及 MATLAB 和 Simulink。README 写实验台是 Arduino Uno、HC-SR04，市电泵走固态继电器，直流泵走 MOSFET 做 PWM；并写 2026-10-26 在真台上测过四次开关控制，当时罐子还没有排水口。这些是 README 的说法，不是本次实测。许可证徽章是 MIT。话题含 `control-systems` 与 `pid`，所以完整条目放在自动控制；话题和描述都含 `mosfet`，功率器件一节一行带过。它来自功率器件常青检索，不在自动控制本查询本页。话题里的 `arduino` 不是本次嵌入式关键词，不跨到嵌入式。装配和接线步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：9

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）、pypose（自动控制完整，AI 常青一行）、arduino-water-level-control-lab（自动控制完整，功率器件常青一行）。同一领域不再写第二行。`jonathanmuller/NoModem` 同时出现在嵌入式新项目和嵌入式常青，两处都是嵌入式，不另开领域节。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200：`alibaba/open-code-review`、`earendil-works/pi`、`BerriAI/litellm`、`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`boraiks/circuitplan.com`、`noahrojas/corel-particleshop`、`HeroesLament/newmodem`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`ACE-Music/ACE-Music-V1-Flash`、`nexu-io/opengame`、`Manas-H13/SIC-Ecommerce-MVK`、`MONader30NK/SICXE_OnePass_Assembler`、`Robbyant/lingbot-map-v2`、`vinodsite8596/melodics-ultimate`、`linhhidayat/zed-rules`、`francescopace/espectre`、`platformio/platformio-core`、`crosspoint-reader/crosspoint-reader`、`pytorch/pytorch`、`Ebony-Vinyl/dsh-our-free-model`、`vllm-project/vllm`、`OpenMontageInc/OpenMontage`、`SubhashUFlorida/SiC-MLIP`、`Samarth030312/arduino-water-level-control-lab`、`google-deepmind/mujoco_mpc`、`pypose/pypose`、`Vincentqyw/cv-arxiv-daily`、`NVIDIA-ISAAC-ROS/isaac_ros_visual_slam`、`nhivp/Awesome-Embedded`。另十七次仓库 API 读取都是 HTTP 200：`TKasperczyk/jarvis-arc`、`cyyself/freeEUICC-HW`、`meshtastic/firmware`、`google-gemini/gemini-cli`、`NVIDIA/garak`、`clipy-recorder/clipy`、`rileydeacon/s5-unlocker`、`flipperdevices/flipperzero-firmware`、`makerspet/oomwoo`、`esphome/esphome`、`xinnan-tech/xiaozhi-esp32-server`、`browser-use/browser-use`、`thedotmack/claude-mem`、`rasbt/LLMs-from-scratch`、`nvidia-isaac/cuVSLAM`、`SteveMacenski/slam_toolbox`、`DietrichGebert/ponytail`。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`newmodem` 的烧录、频点和接入步骤未写入正文。`llm.asm` 的 00 行和 04 到 06 行体积未展开。`open-code-review`、`pi`、`litellm`、`circuitplan`、`sculta`、`opengame`、`ACE-Music`、`lingbot-map-v2`、`espectre`、`platformio-core`、`crosspoint-reader`、`pytorch`、`dsh-our-free-model`、`vllm`、`OpenMontage`、`SiC-MLIP`、`mujoco_mpc`、`pypose`、`isaac_ros_visual_slam`、水位实验仓库的安装、烧录、装配、配网或运行步骤未写入正文。`SicuWave/SicuSDK`、`SicTerm/sicterm`、`plushcollard/Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC`、`sai2fast/zword`、`career-ops-hq/career-ops`、`LumiMod/Luminol`、`Phamjie/klanghelm-dc1a`、`Oleg-walker/cherry-audio-dco-106`、`proxy-client-server/klanghelm-dc8c-3`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`3dcitydb/3dcitydb`、`dcnetio/web-dc-api`、`DCS-Skunkworks/dcs-bios`、`dc-ai-projects/DC-Gen`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield`、`ChrisBeeti/Sichere-Netzwerke-Lab`、`ufoptg/MuSicX`、`siconos/siconos-tutorials`、`Awesome-Image-Registration-Organization/awesome-image-registration` 未读取 README，按搜索描述和名称词边界判断。`Sickly-Days` 那条的解锁和资源步骤未写入正文。`Luminol` 的解锁步骤未写入正文。`zword` 的逆向步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 18 条，规则命中 3 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 18 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 18 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`nextlevelbuilder/ui-ux-pro-max-skill` 169954→169952，`google-gemini/demolab` 9357→9356，`NVIDIA/NOCA` 12250→12249，`stablyai/orca` 210692→210691，`f/prompts.chat` 181084→181083，`pingdotgg/t3code` 110949→110948。正文用第一次解析的数字。今日页面本身有 18 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`stablyai/orca`（210692，3015；用自己的订阅跑一组机器人，没有领域关键词）、`NVIDIA/NOCA`（12250，1654；计算机使用代理，没有 `llm`，也不等于 `ai-agents`）、`kalil0321/reverse-api-engineer`（9934，1391；把网站收成带类型的接口客户端，没有领域关键词）、`nextlevelbuilder/ui-ux-pro-max-skill`（169954，1267；界面设计技能，描述里的 AI 是弱词）、`pingdotgg/t3code`（110949，1050；从电脑或手机控制编程代理，没有领域关键词）、`google-gemini/demolab`（9357，550；演示用的技能和脚本，没有领域关键词）、`hacksider/Deep-Live-Cam`（101875，447；单张图换脸，描述里没有领域关键词）、`anthropics/sandbox-runtime`（8343，429；进程沙箱）、`anthropics/skills`（211858，417；代理技能仓库，描述里的 Agent Skills 不等于 `ai-agents`）、`fastrepl/anarlog`（14145，378；本地会议笔记，描述里的 AI 是弱词）、`Thysrael/Horizon`（16905，360；新闻雷达，描述里的 AI 是弱词）、`google/skills`（27420，265；Google 产品的代理技能，描述里的 Agent Skills 不等于 `ai-agents`）、`f/prompts.chat`（181084，146；提示词合集，描述写以前叫 Awesome ChatGPT Prompts，名称没有 awesome，也没有领域关键词）、`pydantic/monty`（9844，124；Python 沙箱，描述里的 AI 是弱词）、`x119/OpenIHU`（225，37；沃尔沃相关控制，没有领域关键词）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。昨日热度里的 `NVIDIA/garak` 这次不在这 18 条里。仓库 API 的 `stargazers_count` 是 13015，昨日仓库 API 是 12912，两处都是仓库 API，不把差值写成今日新增。昨日热度里的 `earendil-works/pi` 与 `alibaba/open-code-review` 今日仍在页上。昨日 Trending 总 star 是 pi 128952、open-code-review 60339，今日是 129377、60831。这是两次页面上的总 star，24 小时新增只采用今日页面的 stars today。

### B. 领域新项目（`created:>=2026-11-25 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-25 stars:>2`。HTTP 200。`total_count=485`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `corel-particleshop` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（11312）、`whstudio123/ChipCell`（1165）、`boraiks/circuitplan.com`（404）、`HeroesLament/newmodem`（377）。窗口起点从 2026-11-24 移到 2026-11-25。昨日这几条里，NoModem、ChipCell、circuitplan 的 `created_at` 都不早于 2026-11-25，仍在结果里。昨日搜索总 star 是 NoModem 11025、ChipCell 1065、circuitplan 397。今日是 11312、1165、404。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`TKasperczyk/jarvis-arc` 昨日在返回的 5 条里，搜索总 star 是 303；它的 `created_at` 是 `2026-12-16T17:27:52Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 309。两处来源不同，不把差值写成今日新增，也不猜它现在的搜索总 star。`newmodem` 新进入返回的 5 条。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 280，昨日仓库 API 是 278，两处都是仓库 API，不把差值写成今日新增，也不猜它现在的搜索总 star。另有 1 条一行：`alesha-pro/llm.asm`（9492，话题含 bare-metal，来自 AI 检索）。它不在本查询前 5。
  - 人工剔除：`noahrojas/corel-particleshop`（总 star 394；话题含 `esp32`）。搜索描述是 Windows 上给照片编辑器用的粒子笔刷插件。README 标题是 Corel Particleshop，写的是 PaintShop Pro 和 Photoshop 一类宿主里的笔刷，页首类型徽章是 Reference。全文没有 ESP32。话题里同时堆了 `arkit`、`gps-data`、`skyhook`，和正文对不上。话题里的 `esp32` 是话题堆砌。正文不收。`created_at` 为 `2026-12-15T23:08:59Z`。昨日搜索总 star 是 394，本次仍是 394。两处都是搜索总 star，没有 24 小时字段。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-25 stars:>2`。HTTP 200。`total_count=3275`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（37520）、`alesha-pro/llm.asm`（9492）、`ACE-Music/ACE-Music-V1-Flash`（8015）、`nexu-io/opengame`（7634）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 36824、llm.asm 9442、ACE-Music 6941、opengame 7540。今日是 37520、9492、8015、7634。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`ACE-Music` 今日总 star 高于 `opengame`，排序对调。`clipy-recorder/clipy` 的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 5371，话题仍含 `ai-agents`。`llm.asm` 的 `created_at` 是 `2026-11-25T07:28:51Z`，仍满足本次窗口。`sculta` 的搜索描述仍写 1.2 MB；README 这次写本机大约 5.7–7.2 MB、WASM 2.96 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行和 04 到 06 行的体积列这次不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（836，话题含 computer-vision）。它不在本查询前 5。
  - 未命中：`sai2fast/zword`（总 star 6377；描述是 “The reverse engineering engine built for AI agents”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。逆向步骤不写入正文。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-25 stars:>2`。HTTP 200。`total_count=5`，返回 5，规则保留 2，未命中 3。剩余配额 25。规则留下的 `SIC-Ecommerce-MVK` 和 `SICXE_OnePass_Assembler` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `SicuWave/SicuSDK`（6）、`Manas-H13/SIC-Ecommerce-MVK`（4）、`SicTerm/sicterm`（4）、`MONader30NK/SICXE_OnePass_Assembler`（3）、`plushcollard/Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC`（3）。两条 4 星和两条 3 星各自星数相同，脚本把命中和未命中拆开保存，同星条目的接口先后没有完整保留，未补查。昨日 `total_count` 是 5，本次仍是 5。SicuSDK、sicterm、SIC-Ecommerce-MVK、SICXE 两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`MONader30NK/SICXE_OnePass_Assembler`（总 star 3；描述命中 `sic`）。搜索描述是 “One-pass SIC/XE assembler in Python”。README 标题是 One-Pass SIC/XE Assembler，写的是教学用 SIC/XE 机器的一遍汇编器，不是碳化硅器件。描述里的 `SIC/XE` 按词边界撞上 `sic`。正文不收。`created_at` 为 `2026-12-07T20:16:06Z`。话题含 `sicxe`，`sicxe` 不等于 `sic`，命中来自描述而不是这个话题。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）、`Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC`（3；名称 `Sickly` 里 sic 后面还有字母，不等于 `sic`。搜索描述是一款游戏的模组页，与碳化硅无关。解锁步骤不写入正文）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-25 stars:>2`。HTTP 200。`total_count=107`，返回 5，规则保留 0，未命中 4，另有 1 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（396）、`Phamjie/klanghelm-dc1a`（201）、`Oleg-walker/cherry-audio-dco-106`（199）、`proxy-client-server/klanghelm-dc8c-3`（197）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（165）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-24 移到 2026-11-25。昨日搜索总 star 是 Luminol 389、lumix 163。今日是 396、165。这是两次搜索的总 star，没有 24 小时新增字段。昨日这页上的 `gibletto/cvs2-naomi-dc`、`Mut9u/dcent-os`、`Lida-V/3DCharaMakeStudio` 本次不在返回的 5 条里，不猜它们现在的总 star。`klanghelm-dc1a`、`cherry-audio-dco-106`、`klanghelm-dc8c-3` 新进入本页。`rileydeacon/s5-unlocker` 的 `created_at` 是 `2026-11-23T23:58:52Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 187。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（396）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。解锁步骤不写入正文。`klanghelm-dc1a`（201）是压缩效果器的模型，名称里的 dc 不等于 `dc-dc`。`cherry-audio-dco-106`（199）是合成器仿真，名称里的 dco 不等于 `dc-dc`。`klanghelm-dc8c-3`（197）是压缩效果器，名称里的 dc 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（165；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-25 stars:>2`。HTTP 200。`total_count=91`，返回 5，规则保留 3，未命中 2。剩余配额 21。规则留下的 `melodics-ultimate` 和 `zed-rules` 经人工剔除后，正文保留 `Robbyant/lingbot-map-v2`（836）。`lingbot-map-v2` 昨日搜索是 834，本次是 836。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（836）、`vinodsite8596/melodics-ultimate`（387）、`Patchsite8/klevgrand-slammer`（352）、`linhhidayat/zed-rules`（199）、`Sixxxb/Afterfield`（65）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-24 移到 2026-11-25。昨日 `total_count` 是 95。昨日搜索总 star 是 melodics-ultimate 387、klevgrand-slammer 233、zed-rules 62、Afterfield 65。今日是 387、352、199、65。这是两次搜索的总 star，没有 24 小时字段。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 387；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 387，本次仍是 387。两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`linhhidayat/zed-rules`（总 star 199；话题含 `slam`）。搜索描述是 “Validates and applies business rule policies to datasets and workflows using Zed Rules.” README 标题是 Zed Rules - Business Rule Validation Engine on Windows 10/11，写的是物流公司里校验出货记录的规则编辑器，页首类型徽章是 Reference。全文没有定位建图，也没有 Stereolabs 的 ZED 相机。话题里同时堆了 `point-cloud`、`stereolabs`、`zed-camera`、`cursor`，和正文对不上。话题里的 `slam` 是话题堆砌。正文不收。`created_at` 为 `2026-12-22T23:44:11Z`。昨日搜索总 star 是 62，本次是 199。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 352；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 65；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-18 stars:>3`，`sort=stars`，`per_page=5`，`page=4`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-18 stars:>3`。HTTP 200。`total_count=1573`，返回 5，规则保留 4，清单类排除 1，未命中 0。剩余配额 28。`page=4`、`per_page=5`，本页是总结果里按总 star 排序后的第 16 到第 20 条。本查询正文：`jonathanmuller/NoModem`（11312）、`francescopace/espectre`（10057）、`platformio/platformio-core`（9729）、`crosspoint-reader/crosspoint-reader`（9387）。按总 star，本页顺序是 NoModem、espectre、platformio-core、Awesome-Embedded、crosspoint-reader。上次第 4 页写在 2026-12-21 的报告里，当时推送窗口是 `pushed:>=2026-12-14`，正文是 espectre 10021、platformio-core 9714、crosspoint-reader 9333、meshtastic/firmware 8765。`meshtastic/firmware` 这次不在本页。仓库 API 的 `pushed_at` 是 `2026-12-24T22:23:41Z`，满足本次推送窗口；`stargazers_count` 是 8773，低于本页返回的最低总 star 9387，所以不在第 16 到第 20 条里。2026-12-21 的搜索总 star 是 8765。两处来源不同，不把差值写成 24 小时新增。`NoModem` 新进入本页。espectre、platformio-core、crosspoint-reader 两处都是总 star，没有 24 小时字段。`platformio` 的话题 `zephyr-rtos` 按词边界计入 zephyr。`flipperdevices/flipperzero-firmware` 的仓库 API `pushed_at` 是 `2026-12-24T20:14:59Z`，满足本次窗口；`stargazers_count` 是 17250，高于本页最高搜索总 star 11312，所以不在第 16 到第 20 条里，也不猜它现在排在第几页。
  - 清单类排除：`nhivp/Awesome-Embedded`（总 star 9456；名称命中 awesome。搜索描述是 “A curated list of awesome embedded programming.” README 写这是一份嵌入式资源清单。脚本已标成清单类，正文不收）。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-18 stars:>3`。HTTP 200。`total_count=11407`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `pytorch/pytorch`（106326）、`Ebony-Vinyl/dsh-our-free-model`（101580）、`vllm-project/vllm`（99539）、`OpenMontageInc/OpenMontage`（90871）。按总 star，本页顺序是 pytorch、dsh-our-free-model、vllm、OpenMontage、career-ops。`page=4` 是总结果里的第 16 到第 20 条。`pytorch` 靠仓库名。`dsh-our-free-model` 靠话题 `llm` 与 `ai-agents`。`vllm` 的名称不等于 `llm`，描述里的 LLMs 也不等于 `llm`，靠话题 `llm`、`pytorch` 与 `transformer`。`OpenMontage` 靠话题 `stable-diffusion`。上次第 4 页（2026-12-21，推送窗口 `pushed:>=2026-12-14`）的正文是 gemini-cli 110141、pytorch 106204、dsh-our-free-model 100260、vllm 99206、OpenMontage 90017。`google-gemini/gemini-cli` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-24T01:27:37Z`，满足本次推送窗口；`stargazers_count` 是 110232，高于本页最高搜索总 star 106326，所以不在第 16 到第 20 条里。2026-12-21 的搜索总 star 是 110141。两处来源不同，不把差值写成 24 小时新增。pytorch、dsh、vllm、OpenMontage 两处都是总 star，没有 24 小时字段。`rasbt/LLMs-from-scratch` 的仓库 API `pushed_at` 是 `2026-12-17T03:22:48Z`，早于本次 `pushed:>=2026-12-18`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 110477。`DietrichGebert/ponytail` 的仓库 API `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 219295。另有 1 条一行来自自动控制常青：`pypose/pypose`（1630，话题含 pytorch）。它不在本查询本页。
  - 未命中：`career-ops-hq/career-ops`（总 star 90494；描述是 “Open-source AI job search agent and job finder”。“AI” 是弱词，空格分开的 “job search agent” 不等于 `ai-agents`，也没有 `llm`）。它的总 star 排在本页最后。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-18 stars:>3`。HTTP 200。`total_count=28`，返回 5，规则保留 2，未命中 3，排除清单 0。剩余配额 24。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条，不是失败。本页完整条目是 `SubhashUFlorida/SiC-MLIP`（7）。`arduino-water-level-control-lab`（9）在自动控制一节完整展开，这里一行带过。按总 star，本页顺序是 `Sichere-Netzwerke-Lab`（11）、`MuSicX`（10）、水位实验（9）、`siconos-tutorials`（8）、`SiC-MLIP`（7）。星数各不相同，顺序由总 star 决定。上次第 4 页（2026-12-21）返回的是技能镜像与 sicher、Sichere、水位实验、MuSicX，`total_count` 当时是 32。`total_count` 本次是 28。`SiC-MLIP` 新进入本页。水位实验 2026-12-21 搜索总 star 是 9，本次仍是 9。两处都是总 star，没有 24 小时字段。
  - 名称词边界未命中：`Sichere-Netzwerke-Lab`（11；名称 `Sichere` 里 sic 后面还有字母。搜索描述为空）、`MuSicX`（10；名称 `MuSicX` 里 sic 前后都有字母。搜索描述是 YouTube Music 客户端）、`siconos-tutorials`（8；名称 `siconos` 里 sic 后面还有字母。搜索描述是 siconos 仿真平台的教程和例子）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-18 stars:>3`。HTTP 200。`total_count=442`，返回 5，规则保留 0，未命中 5。剩余配额 22。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条。正文无完整条目。按总 star，本查询本页顺序是 `3dcitydb/3dcitydb`（497）、`dcnetio/web-dc-api`（469）、`DCS-Skunkworks/dcs-bios`（446）、`dc-ai-projects/DC-Gen`（437）、`LumiMod/Luminol`（396）。星数各不相同，顺序由总 star 决定。上次第 4 页（2026-12-21）的完整条目也是空的，当时本页是 consul-replicate 526、dcm4chee-arc-light 509、3dcitydb 495、web-dc-api 469、dcs-bios 446。`hashicorp/consul-replicate` 与 `dcm4che/dcm4chee-arc-light` 这次不在本页，不猜它们现在的总 star。`DC-Gen` 与 `Luminol` 新进入本页。3dcitydb、web-dc-api、dcs-bios 两处都是总 star，没有 24 小时字段。
  - 名称和搜索描述未命中电力电子：`3dcitydb`（497；名称里的 dc 不等于 `dc-dc`，描述是 CityGML 数据库）、`web-dc-api`（469；名称里的 dc 不等于 `dc-dc`，描述是去中心化 Web 开发 SDK）、`dcs-bios`（446；名称里的 dc 不等于 `dc-dc`，描述是 DCS 的数据导出工具）、`DC-Gen`（437；名称里的 DC 不等于 `dc-dc`。话题含 `diffusion`，脚本匹配是 AI。它不在 AI 常青本页，不跨节）、`Luminol`（396；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。解锁步骤不写入正文）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-18 stars:>3`。HTTP 200。`total_count=296`，返回 5，规则保留 4，排除清单 1，未命中 0。剩余配额 29。规则留下的 `cv-arxiv-daily` 经人工剔除后，正文保留 `google-deepmind/mujoco_mpc`（1802）、`pypose/pypose`（1630）、`NVIDIA-ISAAC-ROS/isaac_ros_visual_slam`（1516）。另有 1 条完整条目来自功率器件常青第 4 页：`Samarth030312/arduino-water-level-control-lab`（9，话题含 control-systems 与 pid）。它不在本查询本页。按总 star，本查询本页顺序是 mujoco_mpc、pypose、awesome-image-registration、cv-arxiv-daily、isaac_ros_visual_slam。`page=4` 是总结果里的第 16 到第 20 条。上次第 4 页（2026-12-21）的正文是 mujoco_mpc 1798、pypose 1629。同一批里仍在本页的 mujoco_mpc、pypose 两处都是总 star，没有 24 小时字段。`isaac_ros_visual_slam` 重新进入本页。2026-11-23 第 4 页给它的搜索总 star 是 1500，本次是 1516。两处都是总 star，没有 24 小时字段。`nvidia-isaac/cuVSLAM` 这次不在本页。仓库 API 的 `pushed_at` 是 `2026-12-23T22:40:37Z`，满足本次推送窗口；`stargazers_count` 是 1958，高于本页最高搜索总 star 1802，所以不在第 16 到第 20 条里。名称 `cuVSLAM` 里 slam 前面还有字母，即使出现在本页也不按名称计入。`SteveMacenski/slam_toolbox` 的仓库 API `pushed_at` 是 `2026-12-16T20:14:28Z`，早于本次窗口。仓库 API 的 `stargazers_count` 是 2828。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Vincentqyw/cv-arxiv-daily`（总 star 1526；话题含 `slam`。搜索描述是用 GitHub Actions 每天自动更新计算机视觉论文。README 是按年份和关键词排列的论文归档，更新标记写 2026.12.21。这是每日论文清单，不是定位建图项目。正文不收）。
  - 清单类排除：`Awesome-Image-Registration-Organization/awesome-image-registration`（总 star 1561；仓库名含 awesome，话题含 `slam`。搜索描述写的是图像配准相关的书、论文、视频和工具箱。脚本已标成清单类，正文不收。本次没有读取 README）。
