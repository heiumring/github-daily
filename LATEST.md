# GitHub 领域日报 · 2026-12-23

生成时间：2026-12-23 07:40（北京时间）。数据拉取开始于 2026-12-23 07:30:46（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-23（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-16 及之后有推送、总 star > 3。轮换页 `page = (当年第 357 天 mod 4) + 1 = 2`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 6 到第 10 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [NVIDIA/garak](https://github.com/NVIDIA/garak) 用来检查接了大模型的应用会不会以不想要的方式失败，覆盖幻觉、数据泄漏和提示注入这类问题。领域：AI。总 star 12501，24 小时新增 star 1024。它是今日热度里星数新增最高的领域命中。
2. [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE。领域：嵌入式 Embedded。总 star 10571，没有 24 小时新增数据。README 写发射只在实验室测试小区里做，默认扫描器不含发射代码。
3. [earendil-works/pi](https://github.com/earendil-works/pi) 是一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行。领域：AI。总 star 128506，24 小时新增 star 310。它同时出现在今日热度和 AI 常青第 2 页。

今日热度页解析到 20 条，领域命中 3 条。页面上 24 小时新增最高的是 [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)，stars today 2494；描述是桌面、浏览器和终端上的计算机使用代理，没有 `llm`，也不等于 `ai-agents`。其次是 [google/GNM](https://github.com/google/GNM)，stars today 2300。新项目窗口起点从 2026-11-22 移到 2026-11-23，常青推送窗口从 2026-12-15 移到 2026-12-16，常青页从第 1 页换到第 2 页。昨日 AI 新项目里的 [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) 的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次窗口起点，不在新项目检索里。昨日搜索总 star 是 4949。仓库 API 的 `stargazers_count` 是 5150，两处来源不同，不把差值写成今日新增。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 9478，今日是 10571。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 20 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 3 条。清单类排除 0 条。

### AI

- [NVIDIA/garak](https://github.com/NVIDIA/garak)
  - 说明：检查一个接了大模型的应用会不会以不想要的方式失败，从裸模型测到带护栏和工具的完整应用。搜索描述是 “the LLM vulnerability scanner”。README 写它是生成式 AI 的红队和评估套件，探针超过 190 个，覆盖幻觉、数据泄漏、提示注入、虚假信息、有毒输出和越狱等失败类型；静态、动态和自适应探针可以组合。许可证徽章是 Apache 2.0。arXiv 徽章指向 2406.11036。页面没有 topics，靠描述里的 `llm` 计入。探针用法不写入正文。
  - 领域：AI
  - 总 star：12501
  - 24 小时新增 star：1024
- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行，让工作流去适应这个外壳，而不是反过来。搜索描述是 “AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI”。README 写它默认不带子代理和计划模式，需要 Node.js 22.19 或更新。页面没有 topics，靠描述里的 LLM 计入。安装命令不写入正文。完整条目也出现在下方 AI 常青；两处总 star 都是 128506，常青节不写 24 小时新增。
  - 领域：AI
  - 总 star：128506
  - 24 小时新增 star：310
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
  - 说明：读 Git 差异，把改动交给可配置的大模型代理，生成能对到具体行的评审意见，用来在合入前找出缺陷，而不只看表面 diff。搜索描述写的是确定性流水线加大模型代理、精确到行的评论。README 写它来自阿里巴巴内部的代码评审助手，`ocr scan` 还可以审没有有意义差异的整份文件。许可证写 Apache-2.0。页面没有 topics，靠描述里的 LLM 计入。安装和扫描命令不写入正文。
  - 领域：AI
  - 总 star：59972
  - 24 小时新增 star：55

嵌入式、功率器件、电力电子电源、自动控制在这 20 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的 UDP 和 TCP。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 写任意 ESP32-S3 都应能用，框架是 ESP-IDF 6.1.1；默认固件是只收的扫描器，构建会检查它不含发射代码。接入网络那一侧，README 写最近一轮 24 次里 24 次都用 SoftSIM 签入、拿到运营商地址，并做了 DNS、UDP 和 TCP；射频一侧始终是接到运营商核心网的实验室小区，不是公共基站。同一页写 LTE 频率是许可频段，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试小区。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：10571
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。README 把 NoModem 列为手机一侧的相关项目。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：927
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、105 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证写的是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：380
- [TKasperczyk/jarvis-arc](https://github.com/TKasperczyk/jarvis-arc)
  - 说明：给一块 Waveshare ESP32-S3 圆屏徽章准备固件和配套研究笔记，用来做语音交互和桌面侧的参考实现，而不是一份装上就能用的成品。搜索描述是 “ESP32-S3 voice & USB Windows overtake firmware + OpenAI Skydive protocol research and WebRTC tooling”。README 写仓库里有徽章固件、Windows 辅助脚本、Hyprland/Sway 上的电脑操作接口，以及一份协议研究笔记和可运行的语音概念验证；并写个人家用语音后端和主机侧协调程序不在这个仓库里，应把它当作参考代码。同一页写只应在自己拥有或获准控制的机器上使用。许可证写原创代码和研究笔记是 MIT。话题为空，靠描述里的 `esp32` 计入。描述里的 MCP 不是本次 AI 关键词，不跨到 AI。烧录、接管和接入步骤不写入正文。`created_at` 为 `2026-12-16T17:27:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：291
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：9398。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：36070
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行和 04 到 06 行的体积列这次不展开。许可证徽章是 MITNC-1.0。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：9398
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。配图替代文字写 2026 年 12 月 3 日 Artificial Analysis 人声榜上，托管的 ACE Music v1 排第一、Elo 1158。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：7648
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上。许可证徽章写 Apache 2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：7472
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：828。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：从连续进来的彩色图像里在线估计相机位姿和稠密几何，用来边走边建三维，并压低长轨迹上的漂移。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 写本仓库提供技术报告里的几何流式基座模型，不含 GCR，按因果在线流式训练。对照表写序列平均、按 Sim(3) 对齐的绝对轨迹误差：KITTI 上 V1 流式 24.07 米、2.0 在线流式 17.56 米；VBR 是 31.12 对 17.01；Oxford Spires 是 8.25 对 6.17。表注写这些数来自技术报告表 2，覆盖全部 11 条 KITTI、7 条 VBR 和 10 条 Oxford Spires 全时长轨迹。这些是 README 的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。推理命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：828

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 2 页，本页是各查询按总 star 排序后的第 6 到第 10 条。

### 嵌入式 Embedded

- [wled/WLED](https://github.com/wled/WLED)
  - 说明：用 ESP32 经 Wi-Fi 控制可寻址的彩色灯带、二维灯阵和 HUB75 面板。搜索描述写控制 WS2812B 等数字 RGB 灯。README 写有 200 多种内置效果，并写 ESP32 全系列含原版、S2、S3 和 C3。文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。许可证写 EUPL v1.2。话题含 `esp32`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：19299
- [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo)
  - 说明：把 Go 程序编译到单片机、WebAssembly 和体积更小的命令行工具上。搜索描述写基于 LLVM。README 写同一份闪灯示例可以不改就跑在 Arduino Uno、Circuit Playground Express 和 XIAO-ESP32S3 上。许可证写 BSD 3-clause。话题含 `esp32` 与 `stm32`。示例代码不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：18267
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)
  - 说明：让 Arduino 的写法和库能用在乐鑫 ESP32 系列芯片上。搜索描述是 “Arduino core for the ESP32 family of SoCs”。README 的芯片表把 ESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-H2、ESP32-P4、ESP32-S2、ESP32-S3、ESP32-S31 标成稳定支持；ESP32-C2 和 ESP32-C61 也支持，但要换成另一种构建方式。构建步骤不写入正文。话题含 `esp32`。
  - 领域：嵌入式 Embedded
  - 总 star：18032
- [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)
  - 说明：给 RepRap 一类的 3D 打印机提供固件，同一套代码兼顾 8 位和 32 位控制板。搜索描述写很多商品打印机出厂就带 Marlin。README 写 2.1 支持 32 位 ARM 和 8 位 AVR，最多 9 个联动轴、8 个挤出机，并写明当前这个分支是 2.1.x 的补丁分支，标题下写 “Not for production use. Use with caution!”。话题含 `esp32` 与 `firmware`。配置步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17715
- [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr)
  - 说明：面向资源受限设备的实时操作系统，从简单传感器做到物联网网关。搜索描述写它是可扩展、面向安全的 RTOS。README 写内核覆盖 ARM Cortex-A、Cortex-R、Cortex-M，以及 Intel x86、ARC、Xtensa、RISC-V、SPARC 和 MIPS。文件名是 `README.rst`。话题含 `embedded`、`rtos`、`zephyr` 与 `mcu`。构建步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17415
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：741。这条来自电力电子常青检索，不在嵌入式本查询前 5。

### AI

- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  - 说明：给编程代理一套做网站、作品集和看板的技能，用同一套版式、文案和浏览器检查，避免交上一页看不出行业的通用页面。搜索描述写的是艺术方向、参考图和浏览器检查。README 写当前是 Taste Skill 2.6，发行包指向 v2.6.0，并在页首放了 TasteCode：把这项技能做成带设计代理的桌面程序。检查器表写在无头 Chrome 里按 1440、1024、820、768 和 390 渲染。这些宽度是 README 的说法。许可证写 MIT。话题含 `ai-agents`。安装命令不写入正文。
  - 领域：AI
  - 总 star：132448
- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行。搜索描述是 “AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI”。README 写需要 Node.js 22.19 或更新。话题为空，靠描述里的 LLM 计入。它也出现在今日热度，那里写了 24 小时新增 star 310；本节只写总 star。安装命令不写入正文。
  - 领域：AI
  - 总 star：128506

### 功率器件 Power Devices

本页没有以功率器件为归类的完整条目。

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：在 Home Assistant 里经局域网或 Wi-Fi 上的 Modbus 本地控制阳光电源的逆变器、电池和充电桩，不必把数据交到厂家云上。搜索描述写的就是本地控制、不需要云。README 写支持混合逆变器和组串逆变器，电池包单独成设备，充电桩只读；并写需要 Home Assistant 2026.11 或更新。许可证写 MIT。话题含 `inverter`，所以完整条目放在电力电子；话题含 `modbus`，嵌入式一节一行带过。配置步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：741

### 自动控制 Control

- [introlab/rtabmap](https://github.com/introlab/rtabmap)
  - 说明：做同时定位与建图的库，也可以当成独立程序跑。搜索描述是 “RTAB-Map library and standalone application”。README 写 ROS 的用法在另一个仓库 rtabmap_ros：ROS 2 的文档和演示在 `ros2` 分支，ROS 1（Noetic）在 `master` 分支。发行表里列了 Humble、Iron（EOL）、Jazzy、Kilted、Lyrical 和 Rolling。话题含 `ros2` 与 `slam`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：4176
- [RainerKuemmerle/g2o](https://github.com/RainerKuemmerle/g2o)
  - 说明：用一个可扩展的 C++ 框架去优化能画成图的非线性误差，给 SLAM 和光束法平差这类问题提供现成解，而不必每个新问题都重写一套求解器。搜索描述是 “g2o: A General Framework for Graph Optimization”。README 写当前实现覆盖若干种 SLAM 和 BA。话题含 `slam`。示例代码不写入正文。
  - 领域：自动控制 Control
  - 总 star：3489
- [luigifreda/pyslam](https://github.com/luigifreda/pyslam)
  - 说明：在一套 Python 环境里串起视觉 SLAM，单目、双目和 RGB-D 都能跑，并换用不同的局部特征、回环和稠密重建，用来试流水线而不是只跑一个固定算法。搜索描述写的就是这条混合 Python/C++ 流水线。README 标题是 v2.16.2。话题含 `slam`。安装和数据集路径不写入正文。
  - 领域：自动控制 Control
  - 总 star：3458

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）、Sungrow（电力电子完整，嵌入式常青一行）。同一领域不再写第二行。`earendil-works/pi` 同时出现在今日热度和 AI 常青，两处都是 AI，不另开领域节。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200。除 `wled/WLED` 的文件名是 `readme.md`、`zephyrproject-rtos/zephyr` 的文件名是 `README.rst` 外，文件名都是 `README.md`：`NVIDIA/garak`、`earendil-works/pi`、`alibaba/open-code-review`、`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`noahrojas/corel-particleshop`、`boraiks/circuitplan.com`、`TKasperczyk/jarvis-arc`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`ACE-Music/ACE-Music-V1-Flash`、`nexu-io/opengame`、`Manas-H13/SIC-Ecommerce-MVK`、`MONader30NK/SICXE_OnePass_Assembler`、`Robbyant/lingbot-map-v2`、`vinodsite8596/melodics-ultimate`、`wled/WLED`、`tinygo-org/tinygo`、`espressif/arduino-esp32`、`MarlinFirmware/Marlin`、`zephyrproject-rtos/zephyr`、`Leonxlnx/taste-skill`、`epilys/sic`、`libsidplayfp/libresidfp`、`MyWebIntelligence/My-Web-Intelligence-v2`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`introlab/rtabmap`、`RainerKuemmerle/g2o`、`luigifreda/pyslam`、`vedderb/bldc`。另五次仓库 API 读取都是 HTTP 200：`clipy-recorder/clipy`、`browser-use/browser-use`、`syssi/esphome-jk-bms`、`cyyself/freeEUICC-HW`、`DietrichGebert/ponytail`。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`jarvis-arc` 的烧录、接管和接入步骤未写入正文。`llm.asm` 的 00 行和 04 到 06 行体积未展开。`garak` 的探针用法未写入正文。`open-code-review`、`circuitplan`、`sculta`、`opengame`、`ACE-Music`、`lingbot-map-v2`、`WLED`、`tinygo`、`arduino-esp32`、`Marlin`、`zephyr`、`taste-skill`、`pi`、`Sungrow`、`rtabmap`、`g2o`、`pyslam` 的安装、烧录、装配、配网或运行步骤未写入正文。`SicuWave/SicuSDK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`、`LumiMod/Luminol`、`rileydeacon/s5-unlocker`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`Mut9u/dcent-os`、`gibletto/cvs2-naomi-dc`、`vfat-io/sickle-public`、`ducroo/SICTIC-AI`、`mjbots/moteus`、`rordenlab/dcm2niix`、`wlcrs/huawei_solar`、`DCMTK/dcmtk`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield`、`tum-vision/OrthoSLAM`、`sai2fast/zword`、`Shubhamsaboo/awesome-llm-apps`、`pbakaus/impeccable`、`addyosmani/agent-skills`、`jslee02/awesome-robotics-libraries` 未读取 README，按搜索描述和名称词边界判断。`dcent-os` 的刷写和调参未写入正文。`OpenHack` 的手法未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 20 条，规则命中 3 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 20 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 20 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`deepseek-ai/3FS` 12111→12110，`HKUDS/Vibe-Trading` 42384→42383，`twbs/bootstrap` 175373→175372，`hacksider/Deep-Live-Cam` 100616→100615。正文用第一次解析的数字。今日页面本身有 20 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`NVIDIA/NOCA`（8622，2494；计算机使用代理，没有 `llm`，也不等于 `ai-agents`）、`google/GNM`（8173，2300；参数化人体模型和感知栈）、`Leonxlnx/cinetic`（10389，1932；编程代理导演的发布影片，没有 `llm`，也不等于 `ai-agents`）、`openhackai/OpenHack`（4944，1088；开源渗透测试框架，没有领域关键词。手法不写入正文）、`MengTo/Skills`（13136，918；给设计和建造用的代理技能。“AI coding agents” 不等于 `ai-agents`，没有 `llm`）、`HKUDS/Vibe-Trading`（42384，829；“Trading Agent” 不等于 `ai-agents`，没有 `llm`）、`fastrepl/anarlog`（13235，803；本机会议笔记，描述里的 AI 是弱词）、`deepseek-ai/3FS`（12111，568；面向 AI 训练和推理的分布式文件系统，描述里没有 `llm`）、`google-research/harness2`（32385，516；搜索描述为空）、`kalil0321/reverse-api-engineer`（7737，457；把网站收成带类型的接口客户端，没有领域关键词）、`nextlevelbuilder/ui-ux-pro-max-skill`（167269，415；界面设计技能，描述里的 AI 是弱词）、`hacksider/Deep-Live-Cam`（100616，412；实时换脸，没有领域关键词）、`1jehuang/jcode`（23725，336；Rust 写的编程代理外壳，“coding agent” 不等于 `ai-agents`）、`Jakubantalik/transitions.dev`（7434，298；界面动效库，描述里的 agent 不等于 `ai-agents`）、`vitejs/vite`（84770，158；前端工具链）、`google/skills`（26707，109；Google 产品的代理技能。“Agent Skills” 不等于 `ai-agents`，没有 `llm`）、`twbs/bootstrap`（175373，16；前端框架）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-23 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-23 stars:>2`。HTTP 200。`total_count=486`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `corel-particleshop` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（10571）、`whstudio123/ChipCell`（927）、`boraiks/circuitplan.com`（380）、`TKasperczyk/jarvis-arc`（291）。窗口起点从 2026-11-22 移到 2026-11-23。昨日这几条里，NoModem、ChipCell、circuitplan、jarvis-arc 的 `created_at` 都不早于 2026-11-23，仍在结果里。昨日搜索总 star 是 NoModem 9478、ChipCell 524、circuitplan 363、jarvis-arc 275。今日是 10571、927、380、291。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 274，昨日搜索总 star 是 265，两处来源不同，不把差值写成今日新增，也不猜它现在的搜索总 star。另有 1 条一行：`alesha-pro/llm.asm`（9398，话题含 bare-metal，来自 AI 检索）。它不在本查询前 5。
  - 人工剔除：`noahrojas/corel-particleshop`（总 star 394；话题含 `esp32`）。搜索描述是 Windows 上给照片编辑器用的粒子笔刷插件。README 标题是 Corel Particleshop，写的是 PaintShop Pro 和 Photoshop 一类宿主里的笔刷，页首类型徽章是 Reference。全文没有 ESP32。话题里同时堆了 `arkit`、`gps-data`、`skyhook`，和正文对不上。话题里的 `esp32` 是话题堆砌。正文不收。`created_at` 为 `2026-12-15T23:08:59Z`。昨日搜索总 star 是 394，本次仍是 394。两处都是搜索总 star，没有 24 小时字段。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-23 stars:>2`。HTTP 200。`total_count=3174`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（36070）、`alesha-pro/llm.asm`（9398）、`ACE-Music/ACE-Music-V1-Flash`（7648）、`nexu-io/opengame`（7472）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 35247、llm.asm 9337、ACE-Music 7083、opengame 7392。今日是 36070、9398、7648、7472。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`ACE-Music` 今日总 star 高于 `opengame`，排序对调。`clipy-recorder/clipy` 昨日在返回的 5 条里，搜索总 star 是 4949；它的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次 `created:>=2026-11-23`，所以不在本次新项目结果里。仓库 API 的 `stargazers_count` 是 5150，话题仍含 `ai-agents`。两处来源不同，不把差值写成 24 小时新增。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行和 04 到 06 行的体积列这次不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（828，话题含 computer-vision）。它不在本查询前 5。
  - 未命中：`sai2fast/zword`（总 star 5218；描述是 “The reverse engineering engine built for AI agents”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。逆向步骤不写入正文。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-23 stars:>2`。HTTP 200。`total_count=6`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 25。`total_count=6`，接口只给了前 5 条，第 6 条未猜测。昨日 `total_count` 也是 6。规则留下的 `SIC-Ecommerce-MVK` 和 `SICXE_OnePass_Assembler` 经人工剔除后，正文无新项目。按总 star，6 星的 `SicuWave/SicuSDK` 最高。三条都是 4 星：`Manas-H13/SIC-Ecommerce-MVK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`。`MONader30NK/SICXE_OnePass_Assembler` 是 3 星。脚本把命中和未命中拆开保存，三条 4 星的接口先后没有完整保留，未补查。昨日返回的 5 条同样是 SicuSDK 6、sicterm 4、sich-firmware 4、SIC-Ecommerce-MVK 4、SICXE 3。SicuSDK、sicterm、sich-firmware、SIC-Ecommerce-MVK、SICXE 两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`MONader30NK/SICXE_OnePass_Assembler`（总 star 3；描述命中 `sic`）。搜索描述是 “One-pass SIC/XE assembler in Python”。README 标题是 One-Pass SIC/XE Assembler，写的是教学用 SIC/XE 机器的一遍汇编器，不是碳化硅器件。描述里的 `SIC/XE` 按词边界撞上 `sic`。正文不收。`created_at` 为 `2026-12-07T20:16:06Z`。话题含 `sicxe`，`sicxe` 不等于 `sic`，命中来自描述而不是这个话题。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-23 stars:>2`。HTTP 200。`total_count=106`，返回 5，规则保留 0，未命中 3，另有 2 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（383）、`rileydeacon/s5-unlocker`（185）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（160）、`Mut9u/dcent-os`（111）、`gibletto/cvs2-naomi-dc`（103）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-22 移到 2026-11-23。昨日搜索总 star 是 Luminol 378、s5-unlocker 183、lumix 156、dcent-os 111、cvs2-naomi-dc 103。今日是 383、185、160、111、103。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（383）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。`rileydeacon/s5-unlocker`（185）是 Lumix DC-S5 / DC-S5D 的 WebUSB 解锁工具，描述里的 DC-S5 同样不等于 `dc-dc`。`gibletto/cvs2-naomi-dc`（103）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（160；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。`Mut9u/dcent-os`（111；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-23 stars:>2`。HTTP 200。`total_count=96`，返回 5，规则保留 2，未命中 3。剩余配额 21。规则留下的 `melodics-ultimate` 经人工剔除后，正文保留 `Robbyant/lingbot-map-v2`（828）。`lingbot-map-v2` 昨日搜索是 824，本次是 828。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（828）、`vinodsite8596/melodics-ultimate`（387）、`Patchsite8/klevgrand-slammer`（190）、`Sixxxb/Afterfield`（65）、`tum-vision/OrthoSLAM`（53）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-22 移到 2026-11-23。昨日 `total_count` 是 93。昨日搜索总 star 是 melodics-ultimate 387、klevgrand-slammer 190、Afterfield 63、OrthoSLAM 53。今日是 387、190、65、53。这是两次搜索的总 star，没有 24 小时字段。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 387；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录，并写 Melodics 是 Melodics Limited 的商标、本页是独立参考页。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 387，本次仍是 387。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 190；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 65；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 53；名称 `OrthoSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述是 “OrthoSLAM: Aerial Localization and Mapping without a Surface Model”，同样没有独立的 `slam` 词。描述里的 SLAM 是空格写法，不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-16 stars:>3`，`sort=stars`，`per_page=5`，`page=2`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-16 stars:>3`。HTTP 200。`total_count=1543`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=2`、`per_page=5`，本页是总结果里按总 star 排序后的第 6 到第 10 条。本查询正文：`wled/WLED`（19299）、`tinygo-org/tinygo`（18267）、`espressif/arduino-esp32`（18032）、`MarlinFirmware/Marlin`（17715）、`zephyrproject-rtos/zephyr`（17415）。上次第 2 页写在 2026-12-19 的报告里，当时推送窗口是 `pushed:>=2026-12-12`，正文是 WLED 19270、tinygo 18251、arduino-esp32 18017、Marlin 17709、zephyr 17385。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`WLED` 的文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。`zephyr` 的文件名是 `README.rst`。另有 1 条一行来自电力电子常青：`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（741，话题含 modbus）。它不在本查询前 5。2026-12-15 第 2 页给它的一行是 734，那也是当时的搜索总 star。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-16 stars:>3`。HTTP 200。`total_count=11163`，返回 5，规则保留 2，未命中 2，排除清单 1。剩余配额 26。正文保留 `Leonxlnx/taste-skill`（132448）、`earendil-works/pi`（128506）。按总 star，本页顺序是 awesome-llm-apps、taste-skill、impeccable、pi、agent-skills。`page=2` 是总结果里的第 6 到第 10 条。`taste-skill` 靠话题 `ai-agents`。`pi` 靠描述里的 LLM，话题为空。上次第 2 页（2026-12-19，推送窗口 `pushed:>=2026-12-12`）的正文是 taste-skill 131005、pi 127688、browser-use 123851。taste-skill 与 pi 两处都是总 star，没有 24 小时字段。`browser-use/browser-use` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-21T11:25:57Z`，满足本次推送窗口；`stargazers_count` 是 124135，低于本页返回的最低总 star 126284，所以不在第 6 到第 10 条里。2026-12-19 的搜索总 star 是 123851。两处来源不同，不把差值写成 24 小时新增，也不在 AI 常青留一行。`taste-skill` 的 README 这次写 Taste Skill 2.6，发行包指向 v2.6.0。`pi` 的 README 仍写需要 Node.js 22.19 或更新。`DietrichGebert/ponytail` 的仓库 API `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次 `pushed:>=2026-12-16`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 218325，话题仍含 `llm` 与 `ai-agents`。
  - 清单排除：`Shubhamsaboo/awesome-llm-apps`（总 star 148922；名称命中 `llm`，但是 awesome 合集）。
  - 未命中：`pbakaus/impeccable`（总 star 129732；描述是 “The design vocabulary for your coding agent”。“coding agent” 不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 taste-skill 和 pi 之间。`addyosmani/agent-skills`（总 star 126284；描述是 “Production-grade engineering skills for AI coding agents”。“AI coding agents” 不等于 `ai-agents`，也没有 `llm`）。它的总 star 排在本页最后。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-16 stars:>3`。HTTP 200。`total_count=29`，返回 5，规则保留 3，未命中 2。剩余配额 24。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条，不是失败。规则留下的 `epilys/sic`、`libresidfp` 和 `My-Web-Intelligence-v2` 经人工剔除后，本页没有以功率器件为最贴近领域的完整条目。按总 star，本页顺序是 `epilys/sic`（27）、`vfat-io/sickle-public`（20）、`libsidplayfp/libresidfp`（17）、`MyWebIntelligence/My-Web-Intelligence-v2`（16）、`ducroo/SICTIC-AI`（14）。星数各不相同，顺序由总 star 决定。上次第 2 页（2026-12-19，推送窗口 `pushed:>=2026-12-12`）返回的是 hexlet-sicp 113、SICAR 104、Cogless 36、trailing_edge_dimmer 32、OpenVVVF/Hardware 30，`total_count` 是 35。`total_count` 本次是 29。那 5 条这次都不在返回的 5 条里，不猜它们现在的总 star。
  - 人工剔除：`epilys/sic`（总 star 27；名称和描述命中 `sic`）。搜索描述是按标签组织的链接聚合社区。README 标题是 sic 链接聚合，写的是无 JavaScript 的论坛，不是碳化硅器件。正文不收。
  - 人工剔除：`libsidplayfp/libresidfp`（总 star 17；话题含 `mosfet`）。搜索描述是 “Cycle exact SID emulation”。README 写的是 Commodore 64 的 SID 芯片仿真，6581 和 8580 两种型号，不是功率 MOSFET。话题里的 `mosfet` 是 SID 仿真用语。正文不收。
  - 人工剔除：`MyWebIntelligence/My-Web-Intelligence-v2`（总 star 16；话题含 `sic`）。搜索描述是收集、鉴定和分析网页语料的可复现研究工具。README 写的是社会科学和传播学里的数字方法工具，话题 `sic` 不是碳化硅。正文不收。
  - 名称词边界未命中：`sickle-public`（20；名称 `sickle` 里 sic 后面还有字母。搜索描述是 Sickle 合约的公开仓库）、`SICTIC-AI`（14；名称 `SICTIC` 里 sic 后面还有字母。搜索描述是瑞士商业天使俱乐部 SICTIC 的 AI 引擎）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-16 stars:>3`。HTTP 200。`total_count=443`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 22。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。本查询完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（741）。按总 star，本页顺序是 `mjbots/moteus`（1425）、`rordenlab/dcm2niix`（1219）、`wlcrs/huawei_solar`（963）、`DCMTK/dcmtk`（924）、`Sungrow`（741）。星数各不相同，顺序由总 star 决定。上次第 2 页（2026-12-19）的完整条目是 `syssi/esphome-jk-bms`（1078），当时本页另外是 iot-dc3 1271、dcm2niix 1216、huawei_solar 960、dcmtk 924。`esphome-jk-bms` 的仓库 API `pushed_at` 是 `2026-12-14T09:10:02Z`，早于本次 `pushed:>=2026-12-16`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 1080。2026-12-19 的搜索总 star 是 1078。两处来源不同，不把差值写成 24 小时新增。`iot-dc3` 这次不在返回的 5 条里，不猜它现在的总 star。dcm2niix、huawei_solar、dcmtk 两处都是搜索总 star，没有 24 小时字段。2026-12-15 第 2 页的 Sungrow 搜索总 star 是 734，本次是 741。两处都是总 star，没有 24 小时字段。`Sungrow` 同时命中嵌入式的 modbus，完整条目在这里。
  - 名称和搜索描述未命中电力电子：`moteus`（1425；搜索描述是 “Brushless DC motor controller”。“motor controller” 中间是空格，不等于 `motor-control`。描述里的 DC 不等于 `dc-dc`）、`dcm2niix`（1219；名称里的 dc 不等于 `dc-dc`，描述是 DICOM 转到 NIfTI）、`dcmtk`（924；名称里的 dc 不等于 `dc-dc`，描述是 DCMTK 的官方镜像）、`huawei_solar`（963；描述里的 `inverters` 是复数，不等于 `inverter`。描述写的是经 Modbus 接入华为太阳能逆变器。话题含 `modbus`，命中嵌入式，但不在嵌入式常青前 5，不跨节）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-16 stars:>3`。HTTP 200。`total_count=305`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `introlab/rtabmap`（4176）、`RainerKuemmerle/g2o`（3489）、`luigifreda/pyslam`（3458）。按总 star，本查询本页顺序是 rtabmap、bldc、g2o、pyslam、awesome-robotics-libraries。`page=2` 是总结果里的第 6 到第 10 条。上次第 2 页（2026-12-19）的正文是 rtabmap 4173、g2o 3487、pyslam 3458。同一批仓库，两处都是总 star，没有 24 小时字段。`pyslam` 的 README 标题这次是 v2.16.2；2026-12-19 写的是 v2.16.0。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单排除：`jslee02/awesome-robotics-libraries`（总 star 3147；话题含 `slam`，但是 awesome 合集）。
  - 未命中：`vedderb/bldc`（总 star 3640；名称 `bldc` 不在归类词表的仓库名一侧。搜索描述是 “The VESC motor control firmware”。“motor control” 中间是空格，不等于 `motor-control`。README 写它是 VESC 的直流、无刷和 FOC 控制器固件。正文不收）。
