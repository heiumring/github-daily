# GitHub 领域日报 · 2026-12-19

生成时间：2026-12-19 07:36（北京时间）。数据拉取开始于 2026-12-19 07:33:33（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-19（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-12 及之后有推送、总 star > 3。轮换页 `page = (当年第 353 天 mod 4) + 1 = 2`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 6 到第 10 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 用一块大约 5 美元的 ESP32-S3，在没有调制解调器芯片和实体 SIM 卡的情况下，把板上的 Wi-Fi 射频做成软件无线电，去接 LTE。领域：嵌入式 Embedded。总 star 2236，没有 24 小时新增数据。它是本次嵌入式新项目前 5 里新进来、星数最高的仓库。
2. [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) 在自己的电脑上把一句描述写成整首歌，边生成边出声，不必把歌曲生成只留在云端。领域：AI。总 star 4627，没有 24 小时新增数据。
3. [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware) 公开一套大功率三相电压源逆变器的硬件设计，给交流传动用，并带独立的安全协处理器和隔离栅极驱动。领域：电力电子电源 Power Supply。总 star 30，没有 24 小时新增数据。它出现在功率器件常青第 2 页。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [mattpocock/skills](https://github.com/mattpocock/skills)，stars today 1242；描述是工程师用的技能目录，没有 `llm`。其次是 [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)，stars today 1179；“agentic engineering” 不等于 `ai-agents`，没有 `llm`。窗口起点从 2026-11-18 移到 2026-11-19。昨日嵌入式新项目里的 [M-Abozaid/airusb](https://github.com/M-Abozaid/airusb) 与 [chukwudiwhite/platformio](https://github.com/chukwudiwhite/platformio) 的 `created_at` 都不早于本次窗口起点，但不在本次前 5。昨日搜索总 star 分别是 225 和 191，不猜它们现在的总 star。昨日 AI 新项目里的 [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) 同样仍在窗口内、不在本次前 5，昨日搜索总 star 是 4014，不猜。

## A. 今日热度

Trending 页面解析到 13 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 13 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的 UDP 和 TCP。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 写任意 ESP32-S3 都应能用，框架是 ESP-IDF 6.1.1；默认固件是只收的扫描器，构建会检查它不含发射代码。接入网络那一侧，README 写最近一轮 24 次里 24 次都用 SoftSIM 签入、拿到运营商地址，并做了 DNS、UDP 和 TCP；射频一侧始终是接到运营商核心网的实验室小区，不是公共基站。同一页写 LTE 频率是许可频段，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试小区。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：2236
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、105 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证写的是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：322
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏。VirusTotal 徽章仍写 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。设置里的语言是英语或土耳其语。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：306
- [cyyself/freeEUICC-HW](https://github.com/cyyself/freeEUICC-HW)
  - 说明：把一块 ESP32-S3 或 ESP32-C6 做成测试用的 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上，让本机配置文件管理器按 eSIM 的流程下载、启用、停用和删除配置，启用后的配置仍按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 开头写这个项目以前叫 esp32-euicc。规范写的是 GSMA SGP.22 v2.2.2，卡上带的是公开的 SGP.26 测试证书；运营商的生产 SM-DP+ 不接受这张卡，所以装不上运营商发给普通 eSIM 手机的正式配置。要求写的是 ESP-IDF v6.1，并写 ESP32 只有 3.3 V。许可证是 MIT。话题为空，靠描述里的 `esp32` 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：260
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：8920。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：32272
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行这次表格里写了体积，正文不展开这三行。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：8920
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上。许可证徽章写 Apache 2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：7206
- [PopostAI/popost](https://github.com/PopostAI/popost)
  - 说明：把一条社交平台上的视频或图文链接交给编程代理，按原来的结构和节奏重做一条自己的成片，并留下还能继续改的工程，而不必从空白时间线重剪。搜索描述写 10 个以上平台、200 个以上模板、20 个以上代理。README 写支持 Codex、Claude Code、DSH 和 WorkBuddy 等 20 个以上代理，平台名单点了 Instagram、TikTok、YouTube、小红书、抖音等。要求 Node.js `^20.19.0 || >=22.12.0`；做视频还要 FFmpeg 和 Chrome/Chromium。话题含 `ai-agents`。安装命令不写入正文。`created_at` 为 `2026-11-19T07:20:33Z`。
  - 领域：AI
  - 总 star：4721
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。配图替代文字写 2026 年 12 月 3 日 Artificial Analysis 人声榜上，托管的 ACE Music v1 排第一、Elo 1158。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：4627
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：782。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：对着一路陆续进来的彩色图像，在线估计相机位姿和稠密几何，用来压长轨迹上的漂移，而不必先把整段视频收齐再离线重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 写本仓库给的是技术报告里的几何流式基座模型，不含 GCR，按因果在线流式训练。新闻写 2026-11-21 放出了流式推理代码。和 V1 比的表用的是技术报告表 2 的序列平均、Sim(3) 对齐 ATE（米，越低越好）：KITTI 上 V1 是 24.07、2.0 在线是 17.56；VBR 上 V1 是 31.12、2.0 是 17.01；Oxford Spires 上 V1 是 8.25、2.0 是 6.17。表注写这是 11 条 KITTI、7 条 VBR、10 条 Oxford Spires 全时段轨迹。这些是 README 转述的报告数字，不是本次实测。许可证徽章是 CC BY-NC 4.0。arXiv 编号 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。运行命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：782
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：给 Unitree Go2 EDU 一条按规则走的室内外巡检路线，用已经测过的地图选观察点，并留下当时的轨迹和照片。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 写监督流程用的是测得的 LIO-SAM 地图、两层几何约束和 Dijkstra 路线。页首徽章写现场栈是 ROS 2 Humble。同一段室内回放写，把 IMU 轴旋转和横滚俯仰融合权重一起改掉之后，估计轨迹的垂直跨度从 5.97 米降到 0.89 米；这段对照用的是同一段 1040 秒室内记录。室内回放的标题写 22/22 次采集；室外仿真的标题写 8/8 个巡检停靠并返回。这些是 README 的说法，不是本次实测。许可证文件写的是权利与署名说明，并写它不授予修改或再分发这些材料的一般权利。话题含 `slam`。路线参数和运行步骤不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 2 页，本页是各查询按总 star 排序后的第 6 到第 10 条。

### 嵌入式 Embedded

- [wled/WLED](https://github.com/wled/WLED)
  - 说明：用 ESP32 经 Wi-Fi 控制可寻址的彩色灯带、二维灯阵和 HUB75 面板。搜索描述写控制 WS2812B 等数字 RGB 灯。README 写有 200 多种内置效果。文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。话题含 `esp32`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：19270
- [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo)
  - 说明：把 Go 程序编译到单片机、WebAssembly 和体积更小的命令行工具上。搜索描述写基于 LLVM。话题含 `esp32` 与 `stm32`。示例代码不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：18251
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)
  - 说明：让 Arduino 的写法和库能用在乐鑫 ESP32 系列芯片上。搜索描述是 “Arduino core for the ESP32 family of SoCs”。README 的芯片表把 ESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-H2、ESP32-P4、ESP32-S2、ESP32-S3、ESP32-S31 标成稳定支持；ESP32-C2 和 ESP32-C61 也支持，但要换成另一种构建方式。构建步骤不写入正文。话题含 `esp32`。
  - 领域：嵌入式 Embedded
  - 总 star：18017
- [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)
  - 说明：给 RepRap 一类的 3D 打印机提供固件，同一套代码兼顾 8 位和 32 位控制板。搜索描述写很多商品打印机出厂就带 Marlin。README 写 2.1 支持 32 位 ARM 和 8 位 AVR，最多 9 个联动轴、8 个挤出机，并写明当前这个分支是 2.1.x 的补丁分支，标题下写 “Not for production use. Use with caution!”。话题含 `esp32` 与 `firmware`。配置步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17709
- [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr)
  - 说明：面向资源受限设备的实时操作系统，从简单传感器做到物联网网关。搜索描述写它是可扩展、面向安全的 RTOS。README 写内核覆盖 ARM Cortex-A、Cortex-R、Cortex-M，以及 Intel x86、ARC、Xtensa、RISC-V、SPARC 和 MIPS。文件名是 `README.rst`。话题含 `embedded`、`rtos`、`zephyr` 与 `mcu`。构建步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17385
- [sascha432/trailing_edge_dimmer](https://github.com/sascha432/trailing_edge_dimmer) — 见下方「功率器件」完整条目。话题含 firmware，此处不展开。领域：嵌入式 Embedded。总 star：32。这条来自功率器件常青检索，不在嵌入式本查询前 5。

### AI

- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  - 说明：给编程代理一套做公司网站的技能，用同一套版式、真实照片和浏览器检查，避免交上一页看不出行业的通用落地页。搜索描述写的是艺术方向、参考图和浏览器检查。README 写当前发行是 v2.6.0，并在页首放了 TasteCode：把这项技能做成带设计代理的桌面程序。检查器表写在无头 Chrome 里按 1440、1024、820、768 和 390 渲染。这些宽度是 README 的说法。话题含 `ai-agents`。安装命令不写入正文。
  - 领域：AI
  - 总 star：131005
- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行。搜索描述是 “AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI”。README 写需要 Node.js 22.19 或更新。话题为空，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：127688
- [browser-use/browser-use](https://github.com/browser-use/browser-use)
  - 说明：给代理准备一套浏览器基础设施，让它在真实页面上完成任务，而不必为每个网站另写一套点击脚本。搜索描述写 Stealth Bench V2 上 90.5%、7 家里排第 1。README 写 2026-12-08 的同一基准是 97.6%，并另写 BrowserArena 91%、ComputeSDK 97%。这些是仓库自己的说法，不是本次实测。安装说明把版本钉成 `browser-use==1.0.12`。话题含 `llm` 与 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。绕过检测的做法不写入正文。
  - 领域：AI
  - 总 star：123851

### 功率器件 Power Devices

- [sascha432/trailing_edge_dimmer](https://github.com/sascha432/trailing_edge_dimmer)
  - 说明：给市电灯具做一套后沿或前沿调光固件，用 MOSFET、晶体管或可控硅在过零点附近切出很多档亮度，并带原理图和电路板。搜索描述写的是 “trailing/leading edge MOSFET/BJT/TRIAC dimmer”，并写包含原理图和 PCB。README 写 60 Hz 有 16666 档、50 Hz 有 20000 档，最多 8 个通道，50/60 Hz 自动判断，后沿和前沿可以改、不必重刷固件；可控硅只能做前沿。变更记录指向 v2.2.3。Wi-Fi 更新那一节写用的是 ATmega328P、8 MHz，由另一份 ESP8266 固件经 STK500v1 去编程。README 后文把器件写成 MOSFETs、IGBTs、BJTs 和 TRIACs；IGBTs 是复数，不等于 `igbt`，分类靠话题 `mosfet` 和搜索描述里的 MOSFET。话题含 `firmware`，嵌入式一节一行带过。话题里的 `esp8266` 不等于 `esp32`，不因此再开一节。补丁和烧录步骤不写入正文。
  - 领域：功率器件 Power Devices
  - 总 star：32
- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware) — 见下方「电力电子电源」完整条目。话题含 igbt，此处不展开。领域：功率器件 Power Devices。总 star：30。

### 电力电子电源 Power Supply

- [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms)
  - 说明：用 ESPHome 经 UART-TTL 或蓝牙去监视一块极空（Jikong）电池管理板，把电芯和保护状态接到家里的自动化里，而不必只用厂家自己的上位机。搜索描述写的就是 UART-TTL 或 BLE。README 写软件版本 `>=6.0` 的 JK-BMS 走同一套已实现协议，应当都能用；`JK02_24S` 和 `JK02_32S` 选的是帧格式，不是电池串数。话题含 `jikong-bms` 与 `jkbms`，按词边界计入 `bms`。配置步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：1078
- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware)
  - 说明：公开一套大功率三相电压源逆变器的硬件，给交流电机传动用，控制板带独立安全协处理器、全隔离栅极驱动和两路隔离 CAN，调制和控制策略可以按节点图生成，而不绑死在标量压频比上。搜索描述写的是高功率三相 VSI、独立安全协处理器和隔离栅极驱动。README 写当前 Chassis Size 2 是 200–450 V 档，连续 465 A、峰值 600 A 维持 60 秒；功率级是三只 Mitsubishi CM600DY 半桥，推荐 600 V 的 CM600DY-13T。主控写 STM32H723ZG，安全协处理器写 STM32G474RCTx。同一页写这些电流数字里，连续值是按直流母线电解电容纹波额定作出的保守分析上界，满载测功验证还没做完。硬件许可写 CERN Open Hardware Licence。这些是 README 的说法，不是本次实测。页末写高压大电流可能造成严重伤害或死亡。话题含 `traction-inverter`，按词边界计入 `inverter`，所以完整条目放在电力电子；话题含 `igbt`，功率器件一节一行带过。话题还含 `motor-control`，同一仓库最多出现在 2 个领域节，自动控制不再单列。装配、测试和运行步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：30

### 自动控制 Control

- [introlab/rtabmap](https://github.com/introlab/rtabmap)
  - 说明：做同时定位与建图的库，也可以当成独立程序跑。搜索描述是 “RTAB-Map library and standalone application”。README 写 ROS 的用法在另一个仓库 rtabmap_ros：ROS 2 的文档和演示在 `ros2` 分支，ROS 1（Noetic）在 `master` 分支。发行表里列了 Humble、Iron（EOL）、Jazzy、Kilted、Lyrical 和 Rolling。话题含 `ros2` 与 `slam`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：4173
- [RainerKuemmerle/g2o](https://github.com/RainerKuemmerle/g2o)
  - 说明：用一个可扩展的 C++ 框架去优化能画成图的非线性误差，给 SLAM 和光束法平差这类问题提供现成解，而不必每个新问题都重写一套求解器。搜索描述是 “g2o: A General Framework for Graph Optimization”。README 写当前实现覆盖若干种 SLAM 和 BA。话题含 `slam`。示例代码不写入正文。
  - 领域：自动控制 Control
  - 总 star：3487
- [luigifreda/pyslam](https://github.com/luigifreda/pyslam)
  - 说明：在一套 Python 环境里串起视觉 SLAM，单目、双目和 RGB-D 都能跑，并换用不同的局部特征、回环和稠密重建，用来试流水线而不是只跑一个固定算法。搜索描述写的就是这条混合 Python/C++ 流水线。README 标题是 v2.16.0。话题含 `slam`。安装和数据集路径不写入正文。
  - 领域：自动控制 Control
  - 总 star：3458

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）、trailing_edge_dimmer（功率器件完整，嵌入式常青一行）、OpenVVVF/Hardware（电力电子完整，功率器件常青一行；话题还含 motor-control，自动控制不再单列）。同一领域不再写第二行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200。除 `wled/WLED` 的文件名是 `readme.md`、`zephyrproject-rtos/zephyr` 的文件名是 `README.rst` 外，文件名都是 `README.md`：`jonathanmuller/NoModem`、`boraiks/circuitplan.com`、`melihkoray/phosphor`、`cyyself/freeEUICC-HW`、`noahrojas/corel-particleshop`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`PopostAI/popost`、`ACE-Music/ACE-Music-V1-Flash`、`Manas-H13/SIC-Ecommerce-MVK`、`Robbyant/lingbot-map-v2`、`vinodsite8596/melodics-ultimate`、`walmfml88886666/go2-rule-based-inspection-navigation`、`wled/WLED`、`tinygo-org/tinygo`、`espressif/arduino-esp32`、`MarlinFirmware/Marlin`、`zephyrproject-rtos/zephyr`、`Leonxlnx/taste-skill`、`earendil-works/pi`、`browser-use/browser-use`、`sascha432/trailing_edge_dimmer`、`OpenVVVF/Hardware`、`syssi/esphome-jk-bms`、`introlab/rtabmap`、`RainerKuemmerle/g2o`、`luigifreda/pyslam`、`rmingon/Cogless`、`vedderb/bldc`。`NoModem` 的烧录、扫频和接入步骤未写入正文。`freeEUICC-HW` 的接线、烧录和身份配置未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`browser-use` 绕过检测的做法未写入正文。`circuitplan`、`phosphor`、`sculta`、`opengame`、`popost`、`ACE-Music`、`lingbot-map-v2`、`go2`、`WLED`、`tinygo`、`arduino-esp32`、`Marlin`、`zephyr`、`taste-skill`、`pi`、`trailing_edge_dimmer`、`esphome-jk-bms`、`OpenVVVF/Hardware`、`rtabmap`、`g2o`、`pyslam` 的烧录、安装、装配、配网或运行步骤未写入正文。`LumiMod/Luminol`、`rileydeacon/s5-unlocker`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`Mut9u/dcent-os`、`gibletto/cvs2-naomi-dc`、`glacierbasil1835/fake-sick-script-portable`、`SicuWave/SicuSDK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`、`hexlet-volunteers/hexlet-sicp`、`urbanogilson/SICAR`、`pnoker/iot-dc3`、`rordenlab/dcm2niix`、`wlcrs/huawei_solar`、`DCMTK/dcmtk`、`Shubhamsaboo/awesome-llm-apps`、`pbakaus/impeccable`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield`、`jslee02/awesome-robotics-libraries` 未读取 README，按搜索描述和名称词边界判断。`dcent-os` 的刷写和调参未写入正文。`Cogless` 读了 README 以确认 MOSFET 是复数，原理图和固件步骤未写入正文。`bldc` 读了 README，确认它是 VESC 电机控制固件；名称 `bldc` 不在归类用的仓库名词表里，描述里的 “motor control” 中间是空格，不等于 `motor-control`，按规则不计入。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 13 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 13 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 13 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`mattpocock/skills` 352008→352010，`Leonxlnx/cinetic` 3971→3972，`openai/plugins` 11976→11977，`google-gemini/gemini-skills` 6558→6559，`shanraisshan/claude-code-best-practice` 73527→73528，`fastrepl/anarlog` 10541→10542。`php/php-src`（41977，41）、`commaai/openpilot`（65824，715）、`obra/superpowers`（340418，715）、`unitycatalog/unitycatalog`（3996，112）、`aquasecurity/trivy`（41086，320）、`vllm-project/vllm-ascend`（3506，30）、`NVIDIA/physicsnemo`（3803，37）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 13 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`mattpocock/skills`（352008，1242；工程师用的技能目录，没有 `llm`，也不等于 `ai-agents`）、`shanraisshan/claude-code-best-practice`（73527，1179；“agentic engineering” 不等于 `ai-agents`，没有 `llm`）、`openai/plugins`（11976，1117；OpenAI Plugins，没有 `llm`）、`Leonxlnx/cinetic`（3971，768；编程代理导演的发布影片，没有 `llm`，也不等于 `ai-agents`）、`commaai/openpilot`（65824，715）与 `obra/superpowers`（340418，715；两者 stars today 都是 715，并列；页面上 openpilot 出现在 superpowers 之前。openpilot 的描述是给机器人用的操作系统，并写它给 300 款以上的车升级驾驶辅助。名称和描述都没有 `ros2`、`slam`、`mpc`、`pid` 或 `flight-controller`。superpowers 的 “agentic skills framework” 不等于 `ai-agents`，没有 `llm`）、`google-gemini/gemini-skills`（6558，711；Gemini API 的技能目录。“model/agent interactions” 不等于 `ai-agents`，没有 `llm`）、`aquasecurity/trivy`（41086，320；容器和代码仓库的漏洞扫描）、`unitycatalog/unitycatalog`（3996，112；数据和 AI 的目录，描述里的 AI 是弱词）、`php/php-src`（41977，41；PHP 解释器）、`NVIDIA/physicsnemo`（3803，37；物理 AI 模型框架，描述里的 AI 是弱词）、`vllm-project/vllm-ascend`（3506，30；名称 `vllm-ascend` 里 llm 前面还有字母，不等于 `llm`。描述是华为昇腾上的 vLLM 插件）、`fastrepl/anarlog`（10541，16；本机会议笔记，描述里的 AI 是弱词）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-19 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-19 stars:>2`。HTTP 200。`total_count=486`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `corel-particleshop` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（2236）、`boraiks/circuitplan.com`（322）、`melihkoray/phosphor`（306）、`cyyself/freeEUICC-HW`（260）。窗口起点从 2026-11-18 移到 2026-11-19。昨日这几条里，circuitplan、phosphor、freeEUICC-HW 的 `created_at` 都不早于 2026-11-19，仍在结果里。昨日搜索总 star 是 circuitplan 320、phosphor 306、freeEUICC-HW 254。今日是 322、306、260。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`M-Abozaid/airusb` 与 `chukwudiwhite/platformio` 昨日在前 5，搜索总 star 是 225 和 191；本次不在返回的 5 条里，不猜它们现在的总 star。`NoModem` 与 `corel-particleshop` 新进入返回的 5 条。另有 1 条一行：`alesha-pro/llm.asm`（8920，话题含 bare-metal，来自 AI 检索）。它不在本查询前 5。
  - 人工剔除：`noahrojas/corel-particleshop`（总 star 257；话题含 `esp32`）。搜索描述是 Windows 上给照片编辑器用的粒子笔刷插件。README 标题是 Corel Particleshop，写的是 PaintShop Pro 和 Photoshop 一类宿主里的笔刷，页首类型徽章是 Reference。全文没有 ESP32。话题里同时堆了 `arkit`、`gps-data`、`skyhook`，和正文对不上。话题里的 `esp32` 是话题堆砌。正文不收。`created_at` 为 `2026-12-15T23:08:59Z`。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-19 stars:>2`。HTTP 200。`total_count=3069`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（32272）、`alesha-pro/llm.asm`（8920）、`nexu-io/opengame`（7206）、`PopostAI/popost`（4721）、`ACE-Music/ACE-Music-V1-Flash`（4627）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 31247、llm.asm 8855、opengame 7116、ACE-Music 3749。今日是 32272、8920、7206、4627。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`clipy-recorder/clipy` 昨日在前 5，搜索总 star 是 4014；本次不在返回的 5 条里，不猜它现在的总 star。`PopostAI/popost` 新进入返回的 5 条，`created_at` 为 `2026-11-19T07:20:33Z`，正好落在本次窗口起点当天。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行的体积列这次没有写出字节数。04 到 06 行表格里写了体积，正文不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（782，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-19 stars:>2`。HTTP 200。`total_count=8`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 25。`total_count=8`，接口只给了前 5 条，第 6 到第 8 条未猜测。昨日 `total_count` 是 9。规则留下的 `SIC-Ecommerce-MVK` 经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 最高，其次是 6 星的 `SicuWave/SicuSDK`。其余三条都是 4 星：`SicTerm/sicterm`、`sichmesh/sich-firmware`、`Manas-H13/SIC-Ecommerce-MVK`。脚本把命中和未命中拆开保存，三条 4 星的接口先后没有保留，未补查。昨日搜索里 fake-sick、SicuSDK、sicterm、sich-firmware 也是 19、6、4、4。这是两次搜索的总 star，没有 24 小时新增字段。`SlashSci/slashsci-library` 昨日在返回的 5 条里，搜索总 star 是 4；本次不在返回的 5 条里，不猜它现在的总 star。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，搜索描述是便携游戏脚本，与碳化硅无关）、`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-19 stars:>2`。HTTP 200。`total_count=102`，返回 5，规则保留 0，未命中 3，另有 2 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（362）、`rileydeacon/s5-unlocker`（180）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（144）、`Mut9u/dcent-os`（110）、`gibletto/cvs2-naomi-dc`（103）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-18 移到 2026-11-19。昨日搜索总 star 是 Luminol 350、s5-unlocker 175、lumix 140、dcent-os 110、cvs2-naomi-dc 102。今日是 362、180、144、110、103。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（362）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。`rileydeacon/s5-unlocker`（180）是 Lumix DC-S5 / DC-S5D 的 WebUSB 解锁工具，描述里的 DC-S5 同样不等于 `dc-dc`。`gibletto/cvs2-naomi-dc`（103）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（144；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。`Mut9u/dcent-os`（110；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-19 stars:>2`。HTTP 200。`total_count=97`，返回 5，规则保留 3，未命中 2。剩余配额 21。规则留下的 `melodics-ultimate` 经人工剔除后，正文保留 `Robbyant/lingbot-map-v2`（782）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）。`lingbot-map-v2` 昨日搜索是 781，本次是 782。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（782）、`vinodsite8596/melodics-ultimate`（251）、`Patchsite8/klevgrand-slammer`（190）、`go2-rule-based-inspection-navigation`（69）、`Sixxxb/Afterfield`（62）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-18 移到 2026-11-19。`go2` 的 `created_at` 为 `2026-11-19T09:25:59Z`，仍落在本次窗口内。`total_count` 昨日是 103，本次是 97。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 251；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录，并写本页是独立参考页。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 119，本次是 251。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 190；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 62；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-12 stars:>3`，`sort=stars`，`per_page=5`，`page=2`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-12 stars:>3`。HTTP 200。`total_count=1492`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=2`、`per_page=5`，本页是总结果里按总 star 排序后的第 6 到第 10 条。本查询正文：`wled/WLED`（19270）、`tinygo-org/tinygo`（18251）、`espressif/arduino-esp32`（18017）、`MarlinFirmware/Marlin`（17709）、`zephyrproject-rtos/zephyr`（17385）。上次第 2 页写在 2026-12-15 的报告里，当时推送窗口是 `pushed:>=2026-12-08`，正文是 WLED 19226、tinygo 18234、arduino-esp32 17999、Marlin 17709、zephyr 17349。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`WLED` 的文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。`zephyr` 的文件名是 `README.rst`。另有 1 条一行来自功率器件常青：`sascha432/trailing_edge_dimmer`（32，话题含 firmware）。它不在本查询前 5。2026-12-15 第 2 页给它的一行是 31，那也是当时的搜索总 star。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-12 stars:>3`。HTTP 200。`total_count=10925`，返回 5，规则保留 3，未命中 1，排除清单 1。剩余配额 26。正文保留 `Leonxlnx/taste-skill`（131005）、`earendil-works/pi`（127688）、`browser-use/browser-use`（123851）。按总 star，本页顺序是 awesome-llm-apps、taste-skill、impeccable、pi、browser-use。`page=2` 是总结果里的第 6 到第 10 条。`taste-skill` 靠话题 `ai-agents`。`pi` 靠描述里的 LLM，话题为空。`browser-use` 靠话题 `llm` 与 `ai-agents`。上次第 2 页（2026-12-15）的正文是 taste-skill 129307、pi 127154、browser-use 123478。同一批三份仓库，两处都是总 star，没有 24 小时字段。`taste-skill` 的 README 这次写当前发行是 v2.6.0；2026-12-15 写的是 tasteskill 2.5.1。`browser-use` 的搜索描述仍写 90.5%，README 仍写 2026-12-08 的 97.6%，安装仍钉 `browser-use==1.0.12`。
  - 清单排除：`Shubhamsaboo/awesome-llm-apps`（总 star 148508；名称命中 `llm`，但是 awesome 合集）。
  - 未命中：`pbakaus/impeccable`（总 star 128146；描述是 “The design vocabulary for your coding agent”。“coding agent” 不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 taste-skill 和 pi 之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-12 stars:>3`。HTTP 200。`total_count=35`，返回 5，规则保留 2，未命中 2，另有 1 条命中嵌入式和自动控制、不命中功率器件。剩余配额 24。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条，不是失败。本页完整条目是 `sascha432/trailing_edge_dimmer`（32）；`OpenVVVF/Hardware`（30）在电力电子一节完整展开，这里一行带过。按总 star，本页顺序是 `hexlet-volunteers/hexlet-sicp`（113）、`urbanogilson/SICAR`（104）、`rmingon/Cogless`（36）、`trailing_edge_dimmer`（32）、`OpenVVVF/Hardware`（30）。星数各不相同，顺序由总 star 决定。上次第 2 页（2026-12-15）返回的是 siconos 189、hexlet-sicp 113、SICAR 104、Cogless 35、trailing_edge_dimmer 31。`siconos` 这次不在返回的 5 条里，不猜它现在的总 star。`OpenVVVF/Hardware` 新进入返回的 5 条。hexlet-sicp、SICAR 两处都是总 star，没有 24 小时字段。Cogless 昨日 35、本次 36，trailing_edge_dimmer 昨日 31、本次 32，同样是两次搜索的总 star。
  - 名称词边界未命中：`hexlet-sicp`（113；名称 `hexlet-sicp` 里 sic 后面还有字母，不等于 `sic`。搜索描述是 SICP 教材的学习服务）、`SICAR`（104；名称 `SICAR` 里 sic 后面还有字母，不等于 `sic`。搜索描述是读取 SICAR 文件的工具）。
  - 只命中嵌入式和自动控制、不在这两节常青前 5，不跨节：`rmingon/Cogless`（36；搜索描述写 six MOSFETs，MOSFETs 是复数，不等于 `mosfet`。README 同样写 six MOSFETs。脚本匹配是嵌入式的 `topic:risc-v` 与 `desc:risc-v`，以及自动控制的 `topic:foc`、`topic:motor-control` 与 `desc:foc`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-12 stars:>3`。HTTP 200。`total_count=455`，返回 5，规则保留 1，未命中 2，另有 2 条只命中其它领域。剩余配额 22。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。本查询完整条目是 `syssi/esphome-jk-bms`（1078）。按总 star，本页顺序是 `pnoker/iot-dc3`（1271）、`rordenlab/dcm2niix`（1216）、`esphome-jk-bms`（1078）、`wlcrs/huawei_solar`（960）、`DCMTK/dcmtk`（924）。星数各不相同，顺序由总 star 决定。上次第 2 页（2026-12-15）的完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（734），当时本页另外是 dcmtk 923、DCGM 830、dcrd 778、web-dc-api 749。Sungrow、DCGM、dcrd、web-dc-api 这次不在返回的 5 条里，不猜它们现在的总 star。`iot-dc3`、`dcm2niix`、`esphome-jk-bms`、`huawei_solar` 新进入返回的 5 条。dcmtk 昨日第 2 页搜索总 star 是 923，本次是 924。两处都是总 star，没有 24 小时字段。2026-12-18 第 1 页不在本页；当时仓库 API 读到的 `esphome-jk-bms` 总 star 是 1078，本次搜索总 star 也是 1078。两处来源不同，不把它们写成互相校验后的新增。`OpenVVVF/Hardware` 来自功率器件常青检索，不在本查询前 5，完整条目仍写在本节。
  - 名称和搜索描述未命中电力电子：`iot-dc3`（1271；名称里的 dc3 不等于 `dc-dc`。描述是工业物联网运行时。话题含 `modbus` 与 `ai-agents`，分别命中嵌入式和 AI，但不在这两节常青前 5，不跨节）、`dcm2niix`（1216；名称里的 dc 不等于 `dc-dc`，描述是 DICOM 转到 NIfTI）、`dcmtk`（924；名称里的 dc 不等于 `dc-dc`，描述是 DCMTK 的官方镜像）、`huawei_solar`（960；描述里的 `inverters` 是复数，不等于 `inverter`。描述写的是经 Modbus 接入华为太阳能逆变器。话题含 `modbus`，命中嵌入式，但不在嵌入式常青前 5，不跨节）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-12 stars:>3`。HTTP 200。`total_count=291`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `introlab/rtabmap`（4173）、`RainerKuemmerle/g2o`（3487）、`luigifreda/pyslam`（3458）。按总 star，本查询本页顺序是 rtabmap、bldc、g2o、pyslam、awesome-robotics-libraries。`page=2` 是总结果里的第 6 到第 10 条。上次第 2 页（2026-12-15）的正文是 evo 4388、rtabmap 4166、pyslam 3456。`MichaelGrupp/evo` 这次不在返回的 5 条里，不猜它现在的总 star。rtabmap 与 pyslam 两处都是总 star，没有 24 小时字段。`g2o` 新进入本页。`OpenVVVF/Hardware` 的话题含 motor-control，但同一仓库已在电力电子和功率器件出现，自动控制不再单列。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单排除：`jslee02/awesome-robotics-libraries`（总 star 3145；话题含 `slam`，但是 awesome 合集）。
  - 未命中：`vedderb/bldc`（总 star 3628；名称 `bldc` 不在归类词表的仓库名一侧。搜索描述是 “The VESC motor control firmware”。“motor control” 中间是空格，不等于 `motor-control`。README 写它是 VESC 的直流、无刷和 FOC 控制器固件。正文不收）。
