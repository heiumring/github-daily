# GitHub 领域日报 · 2026-12-20

生成时间：2026-12-20 07:38（北京时间）。数据拉取开始于 2026-12-20 07:35:07（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-20（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-13 及之后有推送、总 star > 3。轮换页 `page = (当年第 354 天 mod 4) + 1 = 3`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 11 到第 15 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 用一块大约 5 美元的 ESP32-S3，在没有调制解调器芯片和实体 SIM 卡的情况下，把板上的 Wi-Fi 射频做成软件无线电，去接 LTE。领域：嵌入式 Embedded。总 star 5323，没有 24 小时新增数据。它仍是本次嵌入式新项目前 5 里星数最高的仓库。
2. [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) 在自己的电脑上把一句描述写成整首歌，边生成边出声，不必把歌曲生成只留在云端。领域：AI。总 star 5415，没有 24 小时新增数据。
3. [SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset](https://github.com/SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset) 用多份工艺库仿真出来的电流和电容曲线，给 MOSFET 紧凑模型一个可对照的数据集。领域：功率器件 Power Devices。总 star 19，没有 24 小时新增数据。它是这次功率器件常青页里按器件本身留下的完整条目。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)，stars today 1319；描述是编程代理导演的发布影片，没有 `llm`，也不等于 `ai-agents`。其次是 [mattpocock/skills](https://github.com/mattpocock/skills)，stars today 1170；描述是工程师用的技能目录，没有 `llm`。窗口起点从 2026-11-19 移到 2026-11-20。昨日 AI 新项目里的 [PopostAI/popost](https://github.com/PopostAI/popost) 的 `created_at` 是 `2026-11-19T07:20:33Z`，早于本次窗口起点，因此不在本次检索里，昨日搜索总 star 是 4721，不猜它现在的总 star。昨日自动控制新项目里的 [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation) 的 `created_at` 是 `2026-11-19T09:25:59Z`，同样早于本次窗口起点，昨日搜索总 star 是 69，不猜。

## A. 今日热度

Trending 页面解析到 14 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 1 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 14 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的 UDP 和 TCP。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 写任意 ESP32-S3 都应能用，框架是 ESP-IDF 6.1.1；默认固件是只收的扫描器，构建会检查它不含发射代码。接入网络那一侧，README 写最近一轮 24 次里 24 次都用 SoftSIM 签入、拿到运营商地址，并做了 DNS、UDP 和 TCP；射频一侧始终是接到运营商核心网的实验室小区，不是公共基站。同一页写 LTE 频率是许可频段，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试小区。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：5323
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、105 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证写的是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：338
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏。VirusTotal 徽章仍写 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。设置里的语言是英语或土耳其语。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`，正好落在本次窗口起点当天。
  - 领域：嵌入式 Embedded
  - 总 star：307
- [cyyself/freeEUICC-HW](https://github.com/cyyself/freeEUICC-HW)
  - 说明：把一块 ESP32-S3 或 ESP32-C6 做成测试用的 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上，让本机配置文件管理器按 eSIM 的流程下载、启用、停用和删除配置，启用后的配置仍按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 开头写这个项目以前叫 esp32-euicc。规范写的是 GSMA SGP.22 v2.2.2，卡上带的是公开的 SGP.26 测试证书；运营商的生产 SM-DP+ 不接受这张卡，所以装不上运营商发给普通 eSIM 手机的正式配置。要求写的是 ESP-IDF v6.1，并写 ESP32 只有 3.3 V。许可证是 MIT。话题为空，靠描述里的 `esp32` 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：263
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：9018。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：33149
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行这次表格里写了体积，正文不展开这三行。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：9018
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上。许可证徽章写 Apache 2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：7269
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。配图替代文字写 2026 年 12 月 3 日 Artificial Analysis 人声榜上，托管的 ACE Music v1 排第一、Elo 1158。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：5415
- [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)
  - 说明：录一段屏幕或一段已有视频，在本机做出带转写、关键时刻和截图的纯文本记录，让编程代理能读到刚才发生了什么，而不必自己去看画面。搜索描述写开源的 AI 原生录屏，并写 Claude Code、Codex 和 Cursor 能拿到转写、关键时刻和截图。README 写转写在本机做：macOS 用 Apple 语音，其它系统用 Parakeet 或 Whisper，YouTube 和 Loom 也可以用现成字幕。关键时刻先按本机规则找高亮、点击和指针停留，需要时再加一个模型。输出格式写的是 AREC 1.4。要求 Node.js 18.17 及以上。许可证徽章是 Apache-2.0。话题含 `ai-agents`。话题里的 `mcp-server` 不是本次 AI 关键词。安装命令不写入正文。`created_at` 为 `2026-11-22T16:08:49Z`。
  - 领域：AI
  - 总 star：4262
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：785。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：对着一路陆续进来的彩色图像，在线估计相机位姿和稠密几何，用来压长轨迹上的漂移，而不必先把整段视频收齐再离线重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 写本仓库给的是技术报告里的几何流式基座模型，不含 GCR，按因果在线流式训练。新闻写 2026-11-21 放出了流式推理代码。许可证徽章是 CC BY-NC 4.0。arXiv 编号 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。运行命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：785

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 3 页，本页是各查询按总 star 排序后的第 11 到第 15 条。推送窗口是 2026-12-13 及之后，和 2026-12-16 那次第 3 页用的 2026-12-09 不是同一批候选。

### 嵌入式 Embedded

- [flipperdevices/flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware)
  - 说明：Flipper Zero 的官方固件源码，给这台掌上多功能工具维护可编译的系统程序。搜索描述是 “Flipper Zero firmware source code”。README 把仓库写成官方固件，并指向用户文档和开发文档。文件名是 `ReadMe.md`。话题含 `stm32` 与 `firmware`。射频和近场的具体用法不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17214
- [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder)
  - 说明：ESP32 上的一套 Wi-Fi / 蓝牙工具。搜索描述写的就是这个用途。手法不写入正文。话题含 `esp32`、`esp32-c5`、`esp32-s2` 与 `firmware`。烧录步骤不写入正文。本次没有读取它的 README。
  - 领域：嵌入式 Embedded
  - 总 star：13489
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13441。这条在嵌入式常青本页，不在自动控制本页。
- [esphome/esphome](https://github.com/esphome/esphome)
  - 说明：用一份配置文件描述 ESP32、ESP8266、BK72xx 和 RP2040 上的传感器与开关，再由 Home Assistant 远程控制，而不必为每块板另写一套固件。搜索描述写的就是这个配置系统。README 页首是项目标识和文档链接，并标了 Open Home Foundation。话题含 `esp32`。配置示例不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：12324
- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)
  - 说明：给开源语音硬件 xiaozhi-esp32 配一个后端，让设备按同一套通信协议对话，并接上声纹和知识库。搜索描述写的是帮助搭建 ESP32 设备控制服务器。README 写实现用 Python、Java 和 Vue，并写支持 MQTT+UDP 和 Websocket。许可证徽章是 MIT。话题含 `esp32`。话题里的 `mcp-server` 不是本次 AI 关键词。搜索描述和话题没有 `llm`，不跨到 AI。部署步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：11642
- [okalachev/flix](https://github.com/okalachev/flix) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：2629。这条来自自动控制常青检索，不在嵌入式本查询本页。
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：738。这条来自电力电子常青检索，不在嵌入式本查询本页。

### AI

- [browser-use/browser-use](https://github.com/browser-use/browser-use)
  - 说明：给 AI 代理一套能自己开网页、点按钮、填表的浏览器环境，让代理按人的方式把网站上的步骤做完。搜索描述仍写 90.5%，并写 Stealth Bench V2 上 7 家里排第一。README 这次写 2026-12-08 的 Stealth Bench V2 是 97.6%，并写 BrowserArena 91%、ComputeSDK 受保护站点 97%。安装仍钉 `browser-use==1.0.12`。这些是 README 的数字，不是本次实测。话题含 `llm` 与 `ai-agents`。绕过检测的做法不写入正文。
  - 领域：AI
  - 总 star：123926
- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
  - 说明：在编程代理旁边再跑一个记笔记的代理，把这次会话里做过的事压成下次还能用的上下文，免得新开会话又从零读文件。搜索描述写它压缩会话并在之后的会话里注入相关上下文。README 写它适用于 Claude Code、Codex、Cursor、OpenCode，以及另外 11 个代理；并写 Copilot CLI、Goose、Roo Code、Warp、Zed 和 Amp 只能搜索记忆，它们的会话不会被记录。版本徽章这次是 17.15.0。Node.js 要求写 20.x 这条线要 20.19 或更新，或者 22.12 或更新。话题含 `ai-agents`。话题里的 `rag` 不是本次关键词。安装命令不写入正文。
  - 领域：AI
  - 总 star：123466
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  - 说明：这本书的配套代码，用 PyTorch 从头实现一个类似 GPT 的模型，并带上预训练和微调。搜索描述写的就是一步步实现。README 写 ISBN 9781633437166。这是一本书自己的代码仓库，不是外部公开课清单，正文保留。话题含 `llm` 与 `pytorch`。
  - 领域：AI
  - 总 star：110209
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
  - 说明：把 Gemini 放进终端，当作一个开源的命令行代理来用；仓库现在把维护范围收在企业版代码助手上。搜索描述仍是 “An open-source AI agent that brings the power of Gemini directly into your terminal”。README 写免费的个人访问和 Google AI Pro / Ultra 已在 2026-06-18 转到 Antigravity CLI，并写本仓库面向持有 Gemini Code Assist Standard / Enterprise 或 Code Assist for GitHub 的组织。同一页还写它没有按 Gemini 4 系列调过，也不要用它给模型做基准测试。许可证写 Apache 2.0。话题含 `ai-agents`。话题里的 `mcp-client` 与 `mcp-server` 不是本次 AI 关键词。安装命令不写入正文。
  - 领域：AI
  - 总 star：110099
- [MRPT/mrpt](https://github.com/MRPT/mrpt) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：2185。这条来自自动控制常青检索，不在 AI 本查询本页。

### 功率器件 Power Devices

- [SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset](https://github.com/SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset)
  - 说明：把多份工艺库里 MOSFET 的电流和电容仿真曲线收成一套数据集，用来对照紧凑模型算得准不准，而不是再发一块开发板。搜索描述是 “MESD MOSFET Electrical Simulation Dataset”。README 写覆盖的是 I-V 和 C-V，模型是伯克利短沟道 IGFET 模型，工艺节点从 3 nm 到 350 nm；正文写 11 个 PDK、44 种器件。下面的表有 12 行，NMOS 与 PMOS 两列加总是 46，和正文的 11 与 44 对不上，这里不把其中一处改成另一处。文件按 PDK 和器件命名，工艺名做过替换，避免带出代工厂信息。许可证是 CC BY 4.0。话题为空，靠仓库名和描述里的 `mosfet` 计入。Spectre 和 HSPICE 的网表例子不写入正文。
  - 领域：功率器件 Power Devices
  - 总 star：19
- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS) — 见下方「电力电子电源」完整条目。话题含 mosfet，此处不展开。领域：功率器件 Power Devices。总 star：17。这条在功率器件常青本页。

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：用一份 YAML 配置，让 Home Assistant 经 Modbus 读到几款阳光电源逆变器的发电和电池状态，而不必先等官方集成。搜索描述写的是 SH*RT、SHx.RS、SH*K 和 SxT 几组型号。README 写正式的 Home Assistant 集成仍在 `proper-ha-integration` 分支上做，目标仍是 2026 年 12 月，并写这份 YAML 包在集成齐备之前继续维护。描述里的 `inverters` 是复数，不等于 `inverter`；话题含 `inverter`，所以计入。话题含 `modbus`，嵌入式一节一行带过。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：738
- [AndyShaman/BYDMate](https://github.com/AndyShaman/BYDMate)
  - 说明：在比亚迪 DiLink 车机上直接读电池管理系统的数据，把行车电脑低估的电耗补成实际消耗，并记下行程和充电。搜索描述写分屏、仪表导航、盲区摄像头，以及真实的 BMS 消耗。README 写原厂电脑把消耗低估 10% 到 30%，BYDMate 从 BMS 的 energydata 读数；并写从 3.0.0 起直接走车辆系统服务，不再需要第三方应用 D+。SoH 写明在豹 3 和 DiLink 3.0（元 UP）上确认过，其它车型的健康卡片没有这个字段。搜索描述里的 “voice AI agent” 是空格写法，不等于 `ai-agents`。话题里的 `ai` 不是本次关键词，不跨到 AI。靠描述里的 `bms` 计入。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：609
- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS)
  - 说明：给 Home Assistant 主机和有线调制解调器做一台 12 V 磷酸铁锂不间断电源，停电时撑住设备，并在电池见底前把主机关机。搜索描述仍写第一次完整停电验证是 2026-05-06，交流断开 217 分钟，送出 4.18 Ah / 53.3 Wh。README 写 2026-09-15 从放电开始到低压断开测得 2.5331 Ah / 31.821 Wh，并写 2026 年 9 月以前的运行时间和容量数字，包括原先引用的约 4.18 Ah，描述的是已经不存在的电池包和负载。这些是 README 和搜索描述里的数字，不是本次实测。话题含 `power-supply`，所以完整条目放在电力电子；话题含 `mosfet`，功率器件一节一行带过。它来自功率器件常青检索，不在电力电子本查询本页。XIAO ESP32-C3 不在搜索话题里，不跨到嵌入式。装配和接线不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：17

### 自动控制 Control

- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己组装的家用扫地机器人，用二维激光雷达建图并自己导航，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能按物料单装出来，今天只能跑仿真，组装说明要等第一份物料单在真机上核对之后。许可证徽章是 Apache-2.0。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。它来自嵌入式常青检索，不在自动控制本页。装配步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13441
- [SteveMacenski/slam_toolbox](https://github.com/SteveMacenski/slam_toolbox)
  - 说明：给平面激光雷达做可以跨会话续建的 SLAM，把已经扫过的大地图存下来接着用，而不是每次开机都从空白地图重来。搜索描述是 “Slam Toolbox for lifelong mapping and localization in potentially massive maps with ROS”。README 写它是当前仍在维护的 ROS 2 SLAM 库，底层是改过的 `open_karto`。话题为空，靠仓库名里的 `slam` 计入。建图参数不写入正文。
  - 领域：自动控制 Control
  - 总 star：2821
- [okalachev/flix](https://github.com/okalachev/flix)
  - 说明：用通用零件从零做一台基于 ESP32 的四旋翼，给飞行控制的教学和研究一个能飞的最小系统。搜索描述是 “Making an ESP32-based quadcopter from scratch”。README 写固件大约 2000 行 Arduino，通信用 MAVLink，走 Wi-Fi 或 ESP-NOW；机架文件名是 flix-frame-1.1，写明用 3D 打印。话题含 `flight-controller`，所以完整条目放在自动控制；话题含 `esp32` 与 `firmware`，嵌入式一节一行带过。物料表里写了 MOSFET，分类不看 README 正文，搜索描述和话题都没有 `mosfet`，不跨到功率器件。焊接和接线不写入正文。
  - 领域：自动控制 Control
  - 总 star：2629
- [MRPT/mrpt](https://github.com/MRPT/mrpt)
  - 说明：给移动机器人提供一套定位、建图和运动估计的 C++ 库，让研究代码不必从粒子滤波和地图结构写起。搜索描述是 “The Mobile Robot Programming Toolkit (MRPT)”。README 写 MRPT 3 用现代 C++17，平台表里列了 ROS 2 Humble、Jazzy、Kilted、Lyrical 和 Rolling。搜索话题没有 `ros2`。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2185
- [ROBOTIS-GIT/turtlebot3](https://github.com/ROBOTIS-GIT/turtlebot3)
  - 说明：TurtleBot3 的 ROS 软件包，给这台教学用移动机器人提供底盘、仿真和导航相关的现成代码。搜索描述是 “ROS packages for Turtlebot3”。README 列出相关仓库和官方文档入口，没有另写一段功能说明。话题含 `slam`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2115

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）、oomwoo（自动控制完整，嵌入式常青一行）、flix（自动控制完整，嵌入式常青一行）、MRPT（自动控制完整，AI 常青一行）、Sungrow（电力电子完整，嵌入式常青一行）、DIY-LiFePO4-UPS（电力电子完整，功率器件常青一行）。同一领域不再写第二行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200。除 `flipperdevices/flipperzero-firmware` 的文件名是 `ReadMe.md` 外，文件名都是 `README.md`：`jonathanmuller/NoModem`、`boraiks/circuitplan.com`、`melihkoray/phosphor`、`cyyself/freeEUICC-HW`、`noahrojas/corel-particleshop`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`ACE-Music/ACE-Music-V1-Flash`、`clipy-recorder/clipy`、`Manas-H13/SIC-Ecommerce-MVK`、`Robbyant/lingbot-map-v2`、`vinodsite8596/melodics-ultimate`、`flipperdevices/flipperzero-firmware`、`makerspet/oomwoo`、`esphome/esphome`、`xinnan-tech/xiaozhi-esp32-server`、`browser-use/browser-use`、`thedotmack/claude-mem`、`rasbt/LLMs-from-scratch`、`google-gemini/gemini-cli`、`SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset`、`wkcollis1-eng/DIY-LiFePO4-UPS`、`MyWebIntelligence/My-Web-Intelligence-v2`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`AndyShaman/BYDMate`、`SteveMacenski/slam_toolbox`、`okalachev/flix`、`MRPT/mrpt`、`ROBOTIS-GIT/turtlebot3`。`NoModem` 的烧录、扫频和接入步骤未写入正文。`freeEUICC-HW` 的接线、烧录和身份配置未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`browser-use` 绕过检测的做法未写入正文。`circuitplan`、`phosphor`、`sculta`、`opengame`、`ACE-Music`、`clipy`、`lingbot-map-v2`、`flipperzero-firmware`、`esphome`、`xiaozhi-esp32-server`、`claude-mem`、`LLMs-from-scratch`、`gemini-cli`、`MESD`、`DIY-LiFePO4-UPS`、`Sungrow`、`BYDMate`、`oomwoo`、`slam_toolbox`、`flix`、`mrpt`、`turtlebot3` 的烧录、安装、装配、配网、网表或运行步骤未写入正文。`justcallmekoko/ESP32Marauder`、`LumiMod/Luminol`、`rileydeacon/s5-unlocker`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`Mut9u/dcent-os`、`gibletto/cvs2-naomi-dc`、`glacierbasil1835/fake-sick-script-portable`、`SicuWave/SicuSDK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`、`BouKiCHi/HuSIC`、`vfat-io/sickle-public`、`decred/dcrd`、`hackthedev/dcts-shipping`、`ciribob/DCS-SimpleRadioStandalone`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield`、`tum-vision/OrthoSLAM`、`onlytailei/CppRobotics`、`nexu-io/open-design` 未读取 README，按搜索描述和名称词边界判断。`ESP32Marauder` 的手法未写入正文。`dcent-os` 的刷写和调参未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 14 条，规则命中 0 条，清单类排除 1 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 14 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 14 条，仓库集合和顺序相同，总 star 与 stars today 全部不变。正文用第一次解析的数字。今日页面本身有 14 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 清单排除：`sickn33/agentic-awesome-skills`（总 star 52131，stars today 83；名称命中 awesome，是技能合集。“AI agent skills” 也不等于 `ai-agents`）。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`Leonxlnx/cinetic`（5261，1319；编程代理导演的发布影片，没有 `llm`，也不等于 `ai-agents`）、`mattpocock/skills`（353035，1170；工程师用的技能目录，没有 `llm`，也不等于 `ai-agents`）、`fastrepl/anarlog`（11073，598；本机会议笔记，描述里的 AI 是弱词）、`google-gemini/gemini-skills`（7071，464；Gemini API 的技能目录。“model/agent interactions” 不等于 `ai-agents`，没有 `llm`）、`commaai/openpilot`（66191，383；描述是给机器人用的操作系统，并写它给 300 款以上的车升级驾驶辅助。名称和描述都没有 `ros2`、`slam`、`mpc`、`pid` 或 `flight-controller`）、`0x4m4/hexstrike-ai`（15714，334；“AI agents” 是空格写法，不等于 `ai-agents`。描述里的 MCP 不是本次关键词。手法不写入正文）、`google/GNM`（2907，329；参数化人体模型和感知栈）、`NVIDIA/physicsnemo`（4111，305；物理 AI 模型框架，描述里的 AI 是弱词）、`HKUDS/Vibe-Trading`（40676，241；“Trading Agent” 不等于 `ai-agents`）、`immich-app/immich`（122295，197；自托管照片和视频管理）、`seemoo-lab/openhaystack`（14935，189；用苹果查找网络跟踪个人蓝牙设备的框架）、`antirez/ds4`（24850，95；DeepSeek 4 的本机推理引擎。名称 `ds4` 没有 `llm`，描述也没有 `llm`）、`HiveForensics-AI/knolo-core`（442，12；“AI agents” 是空格写法，不等于 `ai-agents`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-20 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-20 stars:>2`。HTTP 200。`total_count=490`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `corel-particleshop` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（5323）、`boraiks/circuitplan.com`（338）、`melihkoray/phosphor`（307）、`cyyself/freeEUICC-HW`（263）。窗口起点从 2026-11-19 移到 2026-11-20。昨日这几条里，NoModem、circuitplan、phosphor、freeEUICC-HW 的 `created_at` 都不早于 2026-11-20，仍在结果里。昨日搜索总 star 是 NoModem 2236、circuitplan 322、phosphor 306、freeEUICC-HW 260。今日是 5323、338、307、263。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`phosphor` 的 `created_at` 为 `2026-11-20T00:25:22Z`，正好落在本次窗口起点当天。另有 1 条一行：`alesha-pro/llm.asm`（9018，话题含 bare-metal，来自 AI 检索）。它不在本查询前 5。
  - 人工剔除：`noahrojas/corel-particleshop`（总 star 390；话题含 `esp32`）。搜索描述是 Windows 上给照片编辑器用的粒子笔刷插件。README 标题是 Corel Particleshop，写的是 PaintShop Pro 和 Photoshop 一类宿主里的笔刷，页首类型徽章是 Reference。全文没有 ESP32。话题里同时堆了 `arkit`、`gps-data`、`skyhook`，和正文对不上。话题里的 `esp32` 是话题堆砌。正文不收。`created_at` 为 `2026-12-15T23:08:59Z`。昨日搜索总 star 是 257，本次是 390。两处都是搜索总 star，没有 24 小时字段。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-20 stars:>2`。HTTP 200。`total_count=3043`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（33149）、`alesha-pro/llm.asm`（9018）、`nexu-io/opengame`（7269）、`ACE-Music/ACE-Music-V1-Flash`（5415）、`clipy-recorder/clipy`（4262）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 32272、llm.asm 8920、opengame 7206、ACE-Music 4627。今日是 33149、9018、7269、5415。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`PopostAI/popost` 昨日在前 5，搜索总 star 是 4721；它的 `created_at` 早于本次窗口起点，本次不在返回的 5 条里，不猜它现在的总 star。`clipy-recorder/clipy` 重新进入返回的 5 条。2026-12-18 的报告写它当时搜索总 star 是 4014；2026-12-19 它不在前 5，不猜那天的总 star。4014 和今天的 4262 都是总 star，没有 24 小时字段。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行的体积列这次没有写出字节数。04 到 06 行表格里写了体积，正文不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（785，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-20 stars:>2`。HTTP 200。`total_count=8`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 25。`total_count=8`，接口只给了前 5 条，第 6 到第 8 条未猜测。昨日 `total_count` 也是 8。规则留下的 `SIC-Ecommerce-MVK` 经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 最高，其次是 6 星的 `SicuWave/SicuSDK`。其余三条都是 4 星：`SicTerm/sicterm`、`sichmesh/sich-firmware`、`Manas-H13/SIC-Ecommerce-MVK`。脚本把命中和未命中拆开保存，三条 4 星的接口先后没有保留，未补查。昨日搜索里 fake-sick、SicuSDK、sicterm、sich-firmware、SIC-Ecommerce-MVK 也是 19、6、4、4、4。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，搜索描述是便携游戏脚本，与碳化硅无关）、`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-20 stars:>2`。HTTP 200。`total_count=98`，返回 5，规则保留 0，未命中 3，另有 2 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（365）、`rileydeacon/s5-unlocker`（180）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（145）、`Mut9u/dcent-os`（110）、`gibletto/cvs2-naomi-dc`（103）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-19 移到 2026-11-20。昨日搜索总 star 是 Luminol 362、s5-unlocker 180、lumix 144、dcent-os 110、cvs2-naomi-dc 103。今日是 365、180、145、110、103。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（365）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。`rileydeacon/s5-unlocker`（180）是 Lumix DC-S5 / DC-S5D 的 WebUSB 解锁工具，描述里的 DC-S5 同样不等于 `dc-dc`。`gibletto/cvs2-naomi-dc`（103）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（145；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。`Mut9u/dcent-os`（110；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-20 stars:>2`。HTTP 200。`total_count=95`，返回 5，规则保留 2，未命中 3。剩余配额 21。规则留下的 `melodics-ultimate` 经人工剔除后，正文保留 `Robbyant/lingbot-map-v2`（785）。`lingbot-map-v2` 昨日搜索是 782，本次是 785。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（785）、`vinodsite8596/melodics-ultimate`（380）、`Patchsite8/klevgrand-slammer`（190）、`Sixxxb/Afterfield`（62）、`tum-vision/OrthoSLAM`（52）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-19 移到 2026-11-20。`walmfml88886666/go2-rule-based-inspection-navigation` 的 `created_at` 早于本次窗口起点，本次不在返回的 5 条里，昨日搜索总 star 是 69，不猜它现在的总 star。`total_count` 昨日是 97，本次是 95。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 380；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录，并写本页是独立参考页。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 251，本次是 380。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 190；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 62；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 52；名称 `OrthoSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述是 “OrthoSLAM: Aerial Localization and Mapping without a Surface Model”，同样没有独立的 `slam` 词。描述里的 SLAM 是空格写法，不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-13 stars:>3`，`sort=stars`，`per_page=5`，`page=3`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-13 stars:>3`。HTTP 200。`total_count=1511`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=3`、`per_page=5`，本页是总结果里按总 star 排序后的第 11 到第 15 条。本查询正文：`flipperdevices/flipperzero-firmware`（17214）、`justcallmekoko/ESP32Marauder`（13489）、`makerspet/oomwoo`（13441，一行，完整条目在自动控制）、`esphome/esphome`（12324）、`xinnan-tech/xiaozhi-esp32-server`（11642）。上次第 3 页写在 2026-12-16 的报告里，当时推送窗口是 `pushed:>=2026-12-09`，正文是 flipperzero-firmware 17186、ESP32Marauder 13448、oomwoo 13412、esphome 12292、xiaozhi-esp32-server 11611。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`flipperzero-firmware` 的文件名是 `ReadMe.md`。`ESP32Marauder` 只记是 Wi-Fi/蓝牙工具，手法不写入正文，本次没有读取 README。另有 1 条一行来自自动控制常青：`okalachev/flix`（2629，话题含 esp32）。它不在本查询本页。2026-12-16 第 3 页给它的一行是 2620，那也是当时的搜索总 star。另有 1 条一行来自电力电子常青：`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（738，话题含 modbus）。它不在本查询本页。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-13 stars:>3`。HTTP 200。`total_count=10919`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `browser-use/browser-use`（123926）、`thedotmack/claude-mem`（123466）、`rasbt/LLMs-from-scratch`（110209）、`google-gemini/gemini-cli`（110099）。按总 star，本页顺序是 browser-use、claude-mem、open-design、LLMs-from-scratch、gemini-cli。`page=3` 是总结果里的第 11 到第 15 条。`browser-use` 靠话题 `llm` 与 `ai-agents`。`claude-mem` 与 `gemini-cli` 靠话题 `ai-agents`。`LLMs-from-scratch` 靠话题 `llm` 与 `pytorch`。上次第 3 页（2026-12-16）的正文是 claude-mem 123027、Agent-Reach 120644、LLMs-from-scratch 110027、gemini-cli 110002。`Panniantong/Agent-Reach` 这次不在本页，不猜它现在的总 star。`browser-use` 新进入本页。claude-mem、LLMs-from-scratch、gemini-cli 两处都是总 star，没有 24 小时字段。`claude-mem` 的版本徽章这次是 17.15.0；2026-12-16 写的是 17.11.0。`browser-use` 的搜索描述仍写 90.5%，README 仍写 2026-12-08 的 97.6%，安装仍钉 `browser-use==1.0.12`。另有 1 条一行来自自动控制常青：`MRPT/mrpt`（2185，话题含 computer-vision）。它不在本查询本页。
  - 未命中：`nexu-io/open-design`（总 star 112816；描述是 “The 1st Collaborative AI Design Agent Workspace”。“AI Design Agent” 不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 claude-mem 和 LLMs-from-scratch 之间。2026-12-16 第 3 页它没有单独写出总 star，不补猜。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-13 stars:>3`。HTTP 200。`total_count=37`，返回 5，规则保留 3，未命中 2。剩余配额 24。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条，不是失败。本页完整条目是 `SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset`（19）；`DIY-LiFePO4-UPS`（17）在电力电子一节完整展开，这里一行带过。规则留下的 `My-Web-Intelligence-v2` 经人工剔除。按总 star，本页顺序是 `BouKiCHi/HuSIC`（21）、MESD 与 `vfat-io/sickle-public`（都是 19）、DIY（17）、My-Web-Intelligence-v2（16）。脚本把命中和未命中拆开保存，两条 19 星的接口先后没有保留，未补查。上次第 3 页（2026-12-16）返回的是 HuSIC 21、MESD 19、sickle 19、DIY 17、libresidfp 16。`libsidplayfp/libresidfp` 这次不在返回的 5 条里，不猜它现在的总 star。`MyWebIntelligence/My-Web-Intelligence-v2` 新进入返回的 5 条。MESD 与 DIY 两次都是 19 和 17。这是总 star，没有 24 小时字段。
  - 人工剔除：`MyWebIntelligence/My-Web-Intelligence-v2`（总 star 16；话题含 `sic`）。搜索描述是收集、鉴定和分析网页语料的可复现研究工具。README 写的是社会科学和传播研究里的数字方法，全文没有碳化硅。话题里的 `sic` 是撞名。正文不收。
  - 名称词边界未命中：`HuSIC`（21；名称 `HuSIC` 里 sic 前面还有字母，不等于 `sic`。搜索描述是 PC-Engine / TG16 的声音工具）、`sickle-public`（19；名称 `sickle` 里 sic 后面还有字母，不等于 `sic`。搜索描述是 Sickle 合约的公开仓库）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-13 stars:>3`。HTTP 200。`total_count=449`，返回 5，规则保留 2，未命中 3。剩余配额 22。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。本查询完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（738）和 `AndyShaman/BYDMate`（609）。另有 1 条完整条目来自功率器件常青第 3 页：`wkcollis1-eng/DIY-LiFePO4-UPS`（17，话题含 power-supply）。它不在本查询本页。按总 star，本查询本页顺序是 `decred/dcrd`（779）、Sungrow（738）、`hackthedev/dcts-shipping`（648）、BYDMate（609）、`ciribob/DCS-SimpleRadioStandalone`（572）。星数各不相同，顺序由总 star 决定。上次第 3 页（2026-12-16）的完整条目是 BYDMate 599、batmon-ha 540，当时本页另外是 dcts-shipping 648、DCS-SimpleRadioStandalone 571、consul-replicate 525。`fl4p/batmon-ha` 与 `hashicorp/consul-replicate` 这次不在本页，不猜它们现在的总 star。`dcrd` 与 Sungrow 新进入本页。BYDMate 昨日第 3 页搜索总 star 是 599，本次是 609。两处都是总 star，没有 24 小时字段。2026-12-16 的报告转述 2026-12-08 第 3 页时，Sungrow 的搜索总 star 是 729；2026-12-16 当天它不在第 3 页，不猜那天的总 star。729 和今天的 738 都是总 star，没有 24 小时字段。
  - 名称和搜索描述未命中电力电子：`dcrd`（779；名称里的 dc 不等于 `dc-dc`，描述是 Decred 守护进程）、`dcts-shipping`（648；名称里的 dc 不等于 `dc-dc`）、`DCS-SimpleRadioStandalone`（572；名称里的 dc 不等于 `dc-dc`，描述是 DCS 的独立电台）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-13 stars:>3`。HTTP 200。`total_count=298`，返回 5，规则保留 4，未命中 1。剩余配额 29。正文保留 `SteveMacenski/slam_toolbox`（2821）、`okalachev/flix`（2629）、`MRPT/mrpt`（2185）、`ROBOTIS-GIT/turtlebot3`（2115）。另有 1 条完整条目来自嵌入式常青第 3 页：`makerspet/oomwoo`（13441，话题含 ros2 与 slam）。它不在本查询本页。按总 star，本查询本页顺序是 slam_toolbox、flix、CppRobotics、mrpt、turtlebot3。`page=3` 是总结果里的第 11 到第 15 条。上次第 3 页（2026-12-16）的正文是 slam_toolbox 2818、flix 2620、vipe 2245、mrpt 2184。`nv-tlabs/vipe` 这次不在本页，不猜它现在的总 star。`turtlebot3` 重新进入本页。2026-12-12 第 3 页给它的搜索总 star 是 2115，本次仍是 2115。slam_toolbox、flix、mrpt 两处都是总 star，没有 24 小时字段。`flix` 物料表里的 MOSFET 不跨到功率器件。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 未命中：`onlytailei/CppRobotics`（总 star 2250；搜索描述写 localization、mapping、SLAM、path planning and control。“SLAM” 是空格写法，不在强特征描述词里，名称也没有 `slam`。正文不收）。
